# Operations

## Project Structure

```
n8n-setup/
├── .gitignore                    # Git ignore rules
├── .env.example                  # Local env template
├── docker-compose.yml            # Local development stack
├── README.md                     # This file
├── id_rsa                        # SSH private key (git-ignored)
├── id_rsa.pub                    # SSH public key (git-ignored)
│
├── terraform/
│   ├── provider.tf               # Terraform providers
│   ├── variables.tf              # Variable definitions
│   ├── outputs.tf                # Outputs (IP, domain, etc.)
│   ├── main.tf                   # Main resources
│   ├── cloud-init.yaml           # Server bootstrap script
│   ├── terraform.tfvars.example  # Terraform config template
│   └── terraform.tfvars          # Your config (git-ignored)
│
├── deployment/
│   ├── docker-compose.yml        # Production stack
│   ├── Caddyfile                 # Caddy reverse proxy config
│   ├── backup.sh                 # Backup script
│   └── .env.example              # Production env template
│
└── scripts/
    └── deploy.sh                 # Deployment automation
```

## Management

### SSH Access

```bash
# Get server IP
cd terraform
terraform output server_ip

# SSH to server (using the SSH key from repo root)
ssh -i id_rsa root@<server_ip>
```

**Note**: The deploy script automatically uses the `id_rsa` key from the repo root. For manual SSH access, use the `-i id_rsa` flag as shown above.

### View Logs

```bash
# SSH to server first
ssh -i id_rsa root@<server_ip>

# View all logs
docker compose logs -f

# View specific service logs
docker compose logs -f n8n
docker compose logs -f postgres
docker compose logs -f caddy
```

### Update n8n

```bash
# SSH to server
ssh -i id_rsa root@<server_ip>

# Pull latest images
cd /root
docker compose pull

# Restart services
docker compose up -d
```

### Manual Backup

```bash
# SSH to server
ssh -i id_rsa root@<server_ip>

# Run backup script
/root/backup.sh
```

Automated backups run daily at 2 AM via cron.

### Restore from Backup

```bash
# SSH to server
ssh -i id_rsa root@<server_ip>

# Stop n8n
docker compose stop n8n

# Restore database
zcat /root/backups/n8n_backup_TIMESTAMP.sql.gz | docker exec -i n8n_postgres psql -U n8n -d n8n

# Restore n8n data
docker run --rm -v n8n_data:/data -v /root/backups:/backup alpine tar xzf /backup/n8n_data_TIMESTAMP.tar.gz -C /data

# Start n8n
docker compose start n8n
```

## Adding Additional Services

The architecture supports multiple services behind Caddy:

1. **Add to `deployment/docker-compose.yml`**:
```yaml
services:
  # ... existing services ...
  
  newservice:
    image: your-service:latest
    container_name: newservice
    restart: unless-stopped
    networks:
      - app-network
```

2. **Update `deployment/Caddyfile`**:
```caddyfile
n8n.yourdomain.com {
    reverse_proxy n8n:5678
}

newservice.yourdomain.com {
    reverse_proxy newservice:PORT
}
```

3. **Add DNS record in Terraform**:
```hcl
resource "cloudflare_record" "newservice" {
  zone_id = var.cloudflare_zone_id
  name    = "newservice"
  content = hcloud_server.n8n.ipv4_address
  type    = "A"
  ttl     = 1
  proxied = false
}
```

## Useful Commands

```bash
# Local development
docker compose up -d              # Start
docker compose down               # Stop
docker compose ps                 # Status
docker compose logs -f            # Logs

# Terraform
cd terraform
terraform plan                    # Preview changes
terraform apply                   # Apply changes
terraform destroy                 # Destroy infrastructure
terraform output                  # Show outputs

# Production management
ssh -i id_rsa root@<ip>           # SSH to server
docker compose ps                 # Check status
docker compose logs -f            # View logs
docker compose pull && docker compose up -d  # Update
/root/backup.sh                   # Manual backup
```

## Support & Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community](https://community.n8n.io/)
- [Hetzner Cloud Docs](https://docs.hetzner.com/cloud/)
- [Caddy Documentation](https://caddyserver.com/docs/)
- [Terraform Documentation](https://www.terraform.io/docs)

## License note

This project is provided as-is for self-hosting n8n.

n8n itself is licensed under the [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md).
