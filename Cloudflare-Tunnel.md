# Cloudflare Tunnel & Remote Access

## Overview

The Raspberry Pi sits behind NAT/CGNAT with no public IP and no open ports. All remote access is provided via **Cloudflare Tunnel**, which establishes an outbound connection from the Pi to Cloudflare's edge network. Combined with **Cloudflare Access (Zero Trust)**, this provides identity-based authentication for all services.

## Architecture

```
Client (MacBook / Browser)
   │
   │  SSH / HTTPS (port 443)
   ▼
Cloudflare Edge (Zero Trust)
   │
   │  Encrypted Tunnel (QUIC)
   ▼
Raspberry Pi
   ├─ Traefik (port 80)  →  K8s Services (Finance Tracker)
   └─ SSHD (port 22)     →  Remote Administration
```

**Key properties:**
- No open inbound ports on the Pi or router
- No public IP or dynamic DNS needed
- TLS termination at Cloudflare edge
- Identity-based access via Cloudflare Access
- Audit logs for all connections

## Exposed Services

| Hostname | Internal Target | Purpose |
|----------|----------------|---------|
| `dev.chrispicloud.dev` | `http://localhost:80` (Traefik) | Dev environment (Finance Tracker) |
| `chrispicloud.dev` | `http://localhost:80` (Traefik) | Prod environment (Finance Tracker) |
| `ssh.chrispicloud.dev` | `ssh://localhost:22` | Remote SSH access |

Traefik (K3s built-in ingress) handles the routing from port 80 to the individual K8s services. See [[Infrastructure]] for Traefik routing rules.

## Tunnel Configuration

### Config File

Located on the Pi at `~/.cloudflared/config.yml`:

```yaml
tunnel: <tunnel-id>
credentials-file: /home/<user>/.cloudflared/<tunnel-id>.json

ingress:
  - hostname: dev.chrispicloud.dev
    service: http://localhost:80
  - hostname: chrispicloud.dev
    service: http://localhost:80
  - hostname: ssh.chrispicloud.dev
    service: ssh://localhost:22
  - service: http_status:404
```

### Ingress Rules Explained

| Rule | Protocol | Description |
|------|----------|-------------|
| `dev.chrispicloud.dev` → `http://localhost:80` | HTTP | Forwards to Traefik, which routes to K8s services |
| `chrispicloud.dev` → `http://localhost:80` | HTTP | Same as above, for production namespace |
| `ssh.chrispicloud.dev` → `ssh://localhost:22` | TCP/SSH | Native SSH protocol forwarding (no HTTP) |
| `http_status:404` | — | Catch-all fallback for unknown hostnames |

### Credentials

- **`cert.pem`** — Origin certificate for the Tunnel API (created during `cloudflared tunnel login`). Authorizes the host to manage tunnel resources in the Cloudflare account. This is *not* a TLS web certificate.
- **`<tunnel-id>.json`** — Tunnel credentials that authenticate *this specific host* to Cloudflare.

Both files are stored in `~/.cloudflared/` on the Pi.

## Tunnel Process

The tunnel runs as a **systemd service** on the Pi:

```bash
# Check status
sudo systemctl status cloudflared

# View logs
sudo journalctl -u cloudflared -f

# Restart
sudo systemctl restart cloudflared

# Enable on boot
sudo systemctl enable cloudflared
```

## DNS Configuration

Each hostname is a CNAME record in Cloudflare DNS pointing to the tunnel endpoint:

| Type | Name | Target |
|------|------|--------|
| CNAME | `dev` | `<tunnel-id>.cfargotunnel.com` |
| CNAME | `@` (root) | `<tunnel-id>.cfargotunnel.com` |
| CNAME | `ssh` | `<tunnel-id>.cfargotunnel.com` |

DNS records point to **Cloudflare's tunnel endpoint**, not to the Pi's IP address. These can be created via:

```bash
cloudflared tunnel route dns <tunnel-name> <hostname>
```

## Cloudflare Access (Zero Trust)

### Application

- **Type:** Self-hosted
- **Application Type:** SSH
- **Name:** `remote-ssh-pi`
- **Hostname:** `ssh.chrispicloud.dev`

### Policy

- **Action:** Allow
- **Include:** Email (authorized Cloudflare identity)
- **Session Duration:** Configurable (default: 24h)

This provides:
- MFA-capable authentication
- Session duration control
- Full audit logs of all access attempts

## SSH Remote Access

### Prerequisites (Client)

`cloudflared` must be installed on the client machine:

```bash
# macOS
brew install cloudflared

# Verify
cloudflared --version
```

### SSH Config

Add to `~/.ssh/config` on the client:

```
# Local network (direct)
Host raspberrypi
    HostName 192.168.0.168
    User <user>
    IdentityFile ~/.ssh/id_rsa

# Remote via Cloudflare Tunnel
Host pi-cf
    HostName ssh.chrispicloud.dev
    User <user>
    ProxyCommand cloudflared access ssh --hostname %h
    IdentityFile ~/.ssh/id_rsa
    ServerAliveInterval 15
```

### Connecting

```bash
# Remote (from any network)
ssh pi-cf

# Local network (direct, faster)
ssh raspberrypi
```

On first connection via `pi-cf`:
1. A browser window opens for Cloudflare Access login
2. After authentication, a token is issued and cached locally
3. Subsequent connections reuse the cached token until it expires

### Troubleshooting SSH

| Problem | Check |
|---------|-------|
| `cloudflared` not found | `which cloudflared` — install via `brew install cloudflared` |
| Browser login doesn't appear | Check if `cloudflared` version is up to date |
| Connection timeout | Verify tunnel is running on Pi: `sudo systemctl status cloudflared` |
| Host key mismatch | `ssh-keygen -R ssh.chrispicloud.dev` to clear old key |
| Token expired | Browser login will re-trigger automatically |

## Accessing Finance Tracker

### Dev Environment
Open in browser: `https://dev.chrispicloud.dev/financetracker/`

### Prod Environment
Open in browser: `https://chrispicloud.dev/financetracker/`

### API (Dev)
- Scalar API Docs: `https://dev.chrispicloud.dev/financetracker/api/scalar/v1` (Development mode only)
- API Base: `https://dev.chrispicloud.dev/financetracker/api/`

## Security Properties

- No open inbound ports on the Pi or router
- No direct internet exposure of any service
- Identity-based authentication via Cloudflare Access
- TLS encryption from client to Cloudflare edge
- Encrypted QUIC tunnel from Cloudflare to Pi
- Audit logs and access policies via Cloudflare Zero Trust dashboard
- SSH key authentication required in addition to Cloudflare Access

## Operations Checklist

### Regular Maintenance

```bash
# SSH into the Pi
ssh pi-cf

# Check K3s cluster status
kubectl get nodes
kubectl get pods -A

# Check tunnel status
sudo systemctl status cloudflared
sudo journalctl -u cloudflared --since "1 hour ago"

# Check Flux sync
flux get kustomizations

# System health
htop
df -h
free -m
```

### Update Cloudflared

```bash
# On the Pi
curl -L --output cloudflared.deb \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64.deb
sudo dpkg -i cloudflared.deb
sudo systemctl restart cloudflared
```

### If Tunnel Is Down

1. SSH via local network if possible: `ssh raspberrypi`
2. Check cloudflared: `sudo systemctl status cloudflared`
3. Check logs: `sudo journalctl -u cloudflared -n 50`
4. Restart: `sudo systemctl restart cloudflared`
5. If credentials are corrupt: re-run `cloudflared tunnel login` and recreate
