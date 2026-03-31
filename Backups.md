# Backups

## Overview

CHOAM uses automated PostgreSQL backups with a two-tier strategy:

1. **Local backup** — `pg_dump` to the external HDD on the Raspberry Pi
2. **Remote backup** — Upload to Cloudflare R2 (S3-compatible object storage)

Backups run daily at **03:00 UTC** via a Kubernetes CronJob in each namespace (`choam-dev`, `choam-prod`).

---

## Backup Strategy

| Property | Local (HDD) | Remote (R2) |
|----------|-------------|-------------|
| **Location** | `/mnt/storage/backups/choam/{dev,prod}/` | Cloudflare R2 bucket `choam-backups` |
| **Retention** | 7 days (auto-deleted by CronJob) | 15 days (R2 lifecycle rule) |
| **Format** | Gzipped SQL (`pg_dump \| gzip`) | Same file, uploaded after local dump |
| **Schedule** | Daily 03:00 UTC | Immediately after local dump |

### Why two tiers?

- **Local backup** enables fast restores without internet access. If the database needs a quick rollback, the dump is right on the same disk.
- **Remote backup** protects against hardware failure (HDD dies, Pi breaks, SD card corrupts). Even if the Pi is completely lost, the database can be restored from R2.

---

## How It Works

### CronJob

A Kubernetes CronJob (`postgres-backup`) runs in each namespace. It uses the same `postgres:16-alpine` image as the database itself to ensure `pg_dump` version compatibility.

The CronJob executes these steps in order:

1. **Dump** — `pg_dump -h postgres -U $POSTGRES_USER $POSTGRES_DB | gzip > /backups/<db>-<timestamp>.sql.gz`
2. **Prune local** — Delete local backups older than 7 days
3. **Install AWS CLI** — `apk add aws-cli` (needed for S3-compatible R2 upload)
4. **Upload to R2** — `aws --endpoint-url $R2_ENDPOINT s3 cp <file> s3://$R2_BUCKET/<file>`

If the R2 upload fails, the local dump is still preserved. The CronJob will show as failed, alerting you that the remote backup did not complete.

### Configuration

The CronJob is defined in:

```
homelab/deploy/k8s/apps/choam/base/backup-cronjob.yaml
```

Each overlay patches the `hostPath` to a namespace-specific directory:

```
homelab/deploy/k8s/apps/choam/overlays/dev/backup-patch.yaml   → /mnt/storage/backups/choam/dev
homelab/deploy/k8s/apps/choam/overlays/prod/backup-patch.yaml  → /mnt/storage/backups/choam/prod
```

### Secrets

The CronJob reads from two secrets per namespace:

| Secret | Keys | Purpose |
|--------|------|---------|
| `postgres-credentials` | `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Database connection |
| `r2-credentials` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `R2_ENDPOINT`, `R2_BUCKET` | R2 upload |

Both are created by `scripts/create-secrets.sh`.

---

## Setup (Fresh Cluster)

### 1. Create backup directories on the Pi

```bash
sudo mkdir -p /mnt/storage/backups/choam/{dev,prod}
sudo chown 999:999 /mnt/storage/backups/choam/{dev,prod}
```

UID 999 is the `postgres` user inside the `postgres:16-alpine` container.

### 2. Create Cloudflare R2 bucket

1. Cloudflare Dashboard → R2 → **Create Bucket** → Name: `choam-backups`
2. Bucket Settings → **Object lifecycle** → Add rule: "Delete objects after 15 days"
3. R2 → **Overview** → **Manage R2 API Tokens** → **Create Account API token**
   - Permissions: Object Read & Write
   - Bucket scope: `choam-backups` only
   - Note the **Access Key ID** and **Secret Access Key**
4. Note the **S3 API URL** from bucket settings (format: `https://<account-id>.r2.cloudflarestorage.com`)

### 3. Create Kubernetes secrets

Run `scripts/create-secrets.sh` on the Pi. It will prompt for the R2 credentials.

### 4. Deploy

The CronJob is part of the Kustomize base and deploys automatically via Flux when the homelab repo is pushed.

---

## Restore

### From local backup

On the Pi, find the backup file:

```bash
ls -la /mnt/storage/backups/choam/prod/
```

Restore into the running PostgreSQL pod:

```bash
# Get the pod name
kubectl -n choam-prod get pods -l app=postgres

# Copy the backup into the pod
kubectl -n choam-prod cp /mnt/storage/backups/choam/prod/<filename>.sql.gz postgres-0:/tmp/

# Restore
kubectl -n choam-prod exec -it postgres-0 -- bash -c \
  'gunzip -c /tmp/<filename>.sql.gz | psql -U ft_dbadmin -d financedb_prod'
```

### From R2 (remote)

If the local backup is not available, download from R2 first:

```bash
# Install AWS CLI on the Pi (if not available)
sudo apt install awscli

# Configure credentials
aws configure
# Enter: R2 Access Key ID, Secret Access Key, region: auto

# Download
aws --endpoint-url https://<account-id>.r2.cloudflarestorage.com \
  s3 cp s3://choam-backups/<filename>.sql.gz /tmp/

# Then restore as above
kubectl -n choam-prod cp /tmp/<filename>.sql.gz postgres-0:/tmp/
kubectl -n choam-prod exec -it postgres-0 -- bash -c \
  'gunzip -c /tmp/<filename>.sql.gz | psql -U ft_dbadmin -d financedb_prod'
```

### Full database reset

If you need to drop and recreate the database before restoring:

```bash
kubectl -n choam-prod exec -it postgres-0 -- bash -c \
  'dropdb -U ft_dbadmin financedb_prod && createdb -U ft_dbadmin financedb_prod'
```

Then run the restore command above.

---

## Monitoring

### Check CronJob status

```bash
# Recent jobs
kubectl -n choam-prod get jobs --sort-by=.metadata.creationTimestamp

# CronJob schedule
kubectl -n choam-prod get cronjob postgres-backup

# Logs of the last backup
kubectl -n choam-prod logs job/$(kubectl -n choam-prod get jobs --sort-by=.metadata.creationTimestamp -o jsonpath='{.items[-1].metadata.name}')
```

### Manual backup trigger

To run a backup immediately without waiting for the schedule:

```bash
kubectl -n choam-prod create job --from=cronjob/postgres-backup manual-backup-$(date +%s)
```

---

## Files

| File | Purpose |
|------|---------|
| `homelab/deploy/k8s/apps/choam/base/backup-cronjob.yaml` | CronJob definition |
| `homelab/deploy/k8s/apps/choam/overlays/dev/backup-patch.yaml` | Dev hostPath patch |
| `homelab/deploy/k8s/apps/choam/overlays/prod/backup-patch.yaml` | Prod hostPath patch |
| `homelab/scripts/create-secrets.sh` | Creates all secrets including R2 credentials |
