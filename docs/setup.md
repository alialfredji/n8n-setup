# Setup and deployment

## Prerequisites

### Required Tools
- [Terraform](https://www.terraform.io/downloads) >= 1.0
- [Docker](https://docs.docker.com/get-docker/)
- SSH client
- OpenSSL (for generating secrets)

### Required Accounts & Credentials
1. **Hetzner Cloud**
   - Account with API token
   - [Create token here](https://console.hetzner.cloud/)

2. **Cloudflare**
   - Account with API token (DNS edit permissions)
   - Domain with DNS managed by Cloudflare
   - [Create token here](https://dash.cloudflare.com/profile/api-tokens)

3. **SSH Key Pair**
   - Generate if needed: `ssh-keygen -t rsa -b 4096 -f ./id_rsa -C "your_email@example.com"`
   - This creates `id_rsa` (private key) and `id_rsa.pub` (public key) in the repo root
   - Both files are automatically git-ignored for security

## Quick Start

### 1. Clone and Configure

```bash
# Clone the repository
git clone <your-repo-url>
cd n8n-setup

# Copy environment templates
cp .env.example .env
cp terraform/terraform.tfvars.example terraform/terraform.tfvars
```

### 2. Generate Secrets

```bash
# Generate n8n encryption keys
openssl rand -hex 32  # Use for N8N_ENCRYPTION_KEY
openssl rand -hex 32  # Use for N8N_USER_MANAGEMENT_JWT_SECRET

# Generate secure passwords (or use password manager)
openssl rand -base64 32  # For PostgreSQL and basic auth passwords
```

### 3. Configure Local Environment

Edit `.env`:
```bash
N8N_ENCRYPTION_KEY=<generated_key>
N8N_USER_MANAGEMENT_JWT_SECRET=<generated_key>
POSTGRES_PASSWORD=<secure_password>
```

### 4. Test Local Development

```bash
# Start local stack
docker compose up -d

# Check status
docker compose ps

# View logs
docker compose logs -f

# Access n8n
open http://localhost:5678
```

Stop local stack when done:
```bash
docker compose down
```

### 5. Configure Terraform

Edit `terraform/terraform.tfvars`:

```hcl
# Hetzner Cloud API Token
hcloud_token = "your_hetzner_api_token"

# Cloudflare Configuration
cloudflare_api_token = "your_cloudflare_api_token"
cloudflare_zone_id   = "your_cloudflare_zone_id"

# Domain Configuration
domain = "n8n.yourdomain.com"

# SSH Configuration (paste content from id_rsa.pub)
ssh_public_key = "ssh-rsa AAAAB3NzaC1yc2E..."

# Server Configuration
server_name     = "n8n-server"
server_type     = "cx23"
server_location = "nbg1"  # Nuremberg, Germany

# n8n Configuration (use generated keys)
n8n_encryption_key      = "<generated_key>"
n8n_jwt_secret          = "<generated_key>"
n8n_basic_auth_user     = "admin"
n8n_basic_auth_password = "<secure_password>"

# PostgreSQL Configuration
postgres_db       = "n8n"
postgres_user     = "n8n"
postgres_password = "<secure_password>"
```

### 6. Deploy to Production

```bash
# Run deployment script
./scripts/deploy.sh
```

The script will:
1. Initialize Terraform
2. Validate configuration
3. Show deployment plan
4. Ask for confirmation
5. Provision infrastructure
6. Configure server
7. Deploy Docker stack
8. Show access information

**Deployment takes ~5-10 minutes** (server provisioning, Docker installation, SSL certificate generation).

### 7. Access n8n

After deployment completes:

1. Wait 2-3 minutes for SSL certificate provisioning
2. Visit `https://n8n.yourdomain.com`
3. Use basic auth credentials from `terraform.tfvars`
