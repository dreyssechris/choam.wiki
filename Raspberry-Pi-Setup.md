# Raspberry Pi Setup

## System

| Property | Value |
|----------|-------|
| **Hardware** | Raspberry Pi |
| **OS** | Ubuntu Server 24.04 LTS (arm64) |
| **Purpose** | Hosting Finance Tracker (dev & prod) |
| **Orchestration** | K3s (lightweight Kubernetes) |
| **GitOps** | Flux CD v2 |
| **Access** | SSH via Cloudflare Tunnel |

## Base Installation

### 1. Flash Ubuntu Server

- Ubuntu Server 24.04 LTS (64-bit ARM) with Raspberry Pi Imager
- Enable SSH during initial setup
- Configure WLAN/Ethernet

### 2. Initial Connection & Configuration

```bash
# SSH (initial via local network)
ssh <user>@<pi-ip>

# Update system
sudo apt update && sudo apt upgrade -y

# Set hostname
sudo hostnamectl set-hostname chrispi
```

### 3. SSH Key Setup

```bash
# On the client: generate key (if not existing)
ssh-keygen -t ed25519 -C "pi-access"

# Copy public key to Pi
ssh-copy-id -i ~/.ssh/id_ed25519.pub <user>@<pi-ip>

# Disable password auth (recommended)
sudo nano /etc/ssh/sshd_config
# PasswordAuthentication no
sudo systemctl restart sshd
```

## K3s Installation

### Install K3s

```bash
# Install K3s (single-node cluster)
curl -sfL https://get.k3s.io | sh -

# Verify installation
sudo k3s kubectl get nodes

# Copy kubeconfig for non-root usage
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
chmod 600 ~/.kube/config
```

K3s comes with **Traefik** as the built-in ingress controller — no separate installation needed.

### Create Namespaces

```bash
kubectl create namespace financetracker-dev
kubectl create namespace financetracker-prod
```

### Create Secrets

Secrets are managed manually (not stored in git):

```bash
# GHCR image pull credentials (GitHub Personal Access Token with read:packages)
kubectl create secret docker-registry ghcr-credentials \
  --docker-server=ghcr.io \
  --docker-username=<github-user> \
  --docker-password=<github-pat> \
  -n financetracker-dev

kubectl create secret docker-registry ghcr-credentials \
  --docker-server=ghcr.io \
  --docker-username=<github-user> \
  --docker-password=<github-pat> \
  -n financetracker-prod

# PostgreSQL credentials
kubectl create secret generic postgres-credentials \
  --from-literal=POSTGRES_USER=ft_dbadmin \
  --from-literal=POSTGRES_PASSWORD=<password> \
  --from-literal=POSTGRES_DB=financedb_dev \
  -n financetracker-dev

kubectl create secret generic postgres-credentials \
  --from-literal=POSTGRES_USER=ft_dbadmin \
  --from-literal=POSTGRES_PASSWORD=<password> \
  --from-literal=POSTGRES_DB=financedb_prod \
  -n financetracker-prod

# App secrets (connection strings)
kubectl create secret generic app-secrets \
  --from-literal=ConnectionStrings__DefaultConnection="Host=postgres;Port=5432;Database=financedb_dev;Username=ft_dbadmin;Password=<password>" \
  -n financetracker-dev

kubectl create secret generic app-secrets \
  --from-literal=ConnectionStrings__DefaultConnection="Host=postgres;Port=5432;Database=financedb_prod;Username=ft_dbadmin;Password=<password>" \
  -n financetracker-prod
```

## Flux CD Bootstrap

### Install Flux CLI

```bash
curl -s https://fluxcd.io/install.sh | sudo bash
```

### Bootstrap Flux

```bash
export GITHUB_TOKEN=<personal-access-token>

flux bootstrap github \
  --owner=dreyssechris \
  --repository=finance-tracker \
  --branch=main \
  --path=deploy/k8s/flux \
  --personal
```

This:
1. Installs Flux controllers in `flux-system` namespace
2. Creates a deploy key on the GitHub repo
3. Creates GitRepository and Kustomization resources
4. Commits Flux manifests to `deploy/k8s/flux/`

### Create Flux Kustomizations

```bash
# Dev environment
flux create kustomization financetracker-dev \
  --source=flux-system \
  --path="deploy/k8s/overlays/dev" \
  --prune=true \
  --interval=1m

# Prod environment
flux create kustomization financetracker-prod \
  --source=flux-system \
  --path="deploy/k8s/overlays/prod" \
  --prune=true \
  --interval=1m
```

### Verify Flux

```bash
# Check Flux components
flux check

# Check kustomization status
flux get kustomizations

# Check git source
flux get sources git
```

## Cloudflare Tunnel

### Install Cloudflared

```bash
curl -L --output cloudflared.deb \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64.deb
sudo dpkg -i cloudflared.deb
```

### Create Tunnel

```bash
# Authenticate with Cloudflare
cloudflared tunnel login

# Create tunnel
cloudflared tunnel create financetracker

# Create config
nano ~/.cloudflared/config.yml
```

**config.yml:**
```yaml
tunnel: <tunnel-id>
credentials-file: /home/<user>/.cloudflared/<tunnel-id>.json

ingress:
  - hostname: dev.chrispicloud.dev
    service: http://localhost:80    # Traefik
  - hostname: chrispicloud.dev
    service: http://localhost:80    # Traefik
  - hostname: ssh.chrispicloud.dev
    service: ssh://localhost:22
  - service: http_status:404
```

### Create DNS Records

```bash
cloudflared tunnel route dns financetracker dev.chrispicloud.dev
cloudflared tunnel route dns financetracker chrispicloud.dev
cloudflared tunnel route dns financetracker ssh.chrispicloud.dev
```

### Run as System Service

```bash
sudo cloudflared service install
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
```

## SSH via Cloudflare Tunnel

For remote SSH access without port forwarding:

**Client configuration** (`~/.ssh/config`):
```
Host pi
    HostName ssh.chrispicloud.dev
    ProxyCommand cloudflared access ssh --hostname %h
    User <user>
```

Then: `ssh pi`

> **Prerequisite:** `cloudflared` must be installed on the client machine as well.

## Monitoring

### Quick Health Checks

```bash
# K3s node status
kubectl get nodes

# All pods across namespaces
kubectl get pods -A

# Finance Tracker pods
kubectl get pods -n financetracker-dev
kubectl get pods -n financetracker-prod

# Pod logs
kubectl logs -f deploy/api -n financetracker-dev

# Flux sync status
flux get kustomizations

# System resources
htop
df -h
free -m
```

### Troubleshooting

```bash
# Describe a failing pod
kubectl describe pod <pod-name> -n financetracker-dev

# Check events
kubectl get events -n financetracker-dev --sort-by='.lastTimestamp'

# Force Flux reconciliation
flux reconcile kustomization financetracker-dev --with-source

# Check Traefik ingress
kubectl get ingress -n financetracker-dev
```

## Docker Cleanup (Optional)

If Docker was previously installed (before K3s migration):

```bash
# Stop and remove all Docker containers
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)

# Remove Docker (optional, only if fully migrated to K3s)
sudo apt remove docker-ce docker-ce-cli containerd.io
```

> **Note:** Docker Compose is still used for local development on the dev machine, not on the Pi.
