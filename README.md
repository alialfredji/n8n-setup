# n8n Self-Hosted Setup

Terraform and Docker Compose files to self-host [n8n](https://n8n.io) on a Hetzner Cloud server.

- For people who want their own n8n instance instead of n8n Cloud.
- Terraform creates the server, firewall and Cloudflare DNS record.
- The server runs n8n, PostgreSQL 17 and Caddy (automatic HTTPS with Let's Encrypt).
- Daily database and data backups run on the server at 2 AM.
- Costs about 10 EUR a month on a Hetzner CX23 server.

Status: personal setup, last updated March 2026. Read the files before you deploy and adapt them to your own domain.

## Quick start

You need Terraform 1.0 or newer, Docker, an SSH client and OpenSSL.
You also need a Hetzner Cloud API token and a Cloudflare API token with DNS edit access for your domain.

1. Clone and copy the templates:
   ```bash
   git clone https://github.com/alialfredji/n8n-setup.git
   cd n8n-setup
   cp .env.example .env
   cp terraform/terraform.tfvars.example terraform/terraform.tfvars
   ```
2. Create secrets and put them in `.env` and `terraform/terraform.tfvars`:
   ```bash
   openssl rand -hex 32     # N8N_ENCRYPTION_KEY and N8N_USER_MANAGEMENT_JWT_SECRET
   openssl rand -base64 32  # passwords
   ```
3. Create an SSH key in the repo root (it is git-ignored) and paste `id_rsa.pub` into `terraform.tfvars`:
   ```bash
   ssh-keygen -t rsa -b 4096 -f ./id_rsa -C "your_email@example.com"
   ```
4. Try it locally at http://localhost:5678:
   ```bash
   docker compose up -d
   ```
5. Deploy to Hetzner:
   ```bash
   ./scripts/deploy.sh
   ```
6. Wait a few minutes for the certificate, then open `https://n8n.yourdomain.com` and log in with the basic auth user from `terraform.tfvars`.

Full steps, with every `terraform.tfvars` setting: [docs/setup.md](docs/setup.md).

## Usage

- `./scripts/validate.sh`: check the project files before you deploy.
- `./scripts/deploy.sh`: run Terraform, set up the server and start the stack.
- `ssh -i id_rsa root@<server_ip>`: log in to the server (`terraform output server_ip` gives the IP).
- `docker compose pull && docker compose up -d` on the server: update n8n.
- `/root/backup.sh` on the server: run a backup by hand.

Note: this repo also carries the owner's own extra `linkedin-analytics` service.
It shows up in `deploy.sh` (GHCR login and image pull), in `terraform/main.tf` (a DNS record) and in `deployment/` (hard-coded domains).
Remove or change those parts for your own setup.

## How it works

```
Caddy (ports 80, 443, auto SSL)
└── n8n
    └── PostgreSQL 17
```

Terraform (`terraform/`) creates the server and runs `cloud-init.yaml` to install Docker, the firewall, fail2ban and the backup cron job.
`cloud-init.yaml` also writes the production `docker-compose.yml` and `Caddyfile` on the server.
`deployment/` holds copies of the production files. The root `docker-compose.yml` is for local testing.

## Docs

- [docs/setup.md](docs/setup.md): prerequisites and full setup and deploy steps.
- [docs/operations.md](docs/operations.md): project layout, logs, updates, backup and restore, adding services.
- [docs/security.md](docs/security.md): security measures and cost estimate.
- [docs/troubleshooting.md](docs/troubleshooting.md): common problems and fixes.
- [docs/quickstart.md](docs/quickstart.md): short command reference.
- [docs/commands.md](docs/commands.md): full command reference.
- [docs/setup-complete.md](docs/setup-complete.md): notes on what was built and versions used.

n8n itself is licensed under the [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md).
