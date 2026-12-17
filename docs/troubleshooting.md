# Troubleshooting

### Deployment fails at Terraform apply

**Issue**: Authentication error

**Solution**: 
- Verify API tokens are correct in `terraform.tfvars`
- Check token permissions (Hetzner: Read & Write, Cloudflare: DNS Edit)

### Cannot SSH to server

**Issue**: Connection timeout or "Permission denied"

**Solution**:
- Wait 2-3 minutes after deployment for server to initialize
- Verify you're using the correct SSH key: `ssh -i id_rsa root@<server_ip>`
- Check SSH key permissions: `ls -la id_rsa` (should be `-rw-------` / 600)
- Fix permissions if needed: `chmod 600 id_rsa`
- Verify the public key in `terraform.tfvars` matches `id_rsa.pub`: `cat id_rsa.pub`
- Verify firewall allows port 22: `cd terraform && terraform show | grep firewall`

### SSL certificate not provisioning

**Issue**: HTTPS shows certificate error

**Solution**:
- Wait 3-5 minutes (Caddy needs time to request certificate)
- Verify DNS is correctly pointed: `dig n8n.yourdomain.com`
- Check Caddy logs: `ssh root@<ip> "docker compose logs caddy"`

### n8n won't start

**Issue**: Container keeps restarting

**Solution**:
```bash
# SSH to server
ssh -i id_rsa root@<server_ip>

# Check logs
docker compose logs n8n

# Common fixes:
# 1. Check environment variables
cat /root/.env

# 2. Verify PostgreSQL is healthy
docker compose ps

# 3. Restart stack
docker compose down && docker compose up -d
```

### Lost encryption key

**Issue**: Cannot decrypt credentials after server rebuild

**Solution**: 
- **Prevention is key**: Backup `/home/node/.n8n` volume (done automatically)
- Encryption key must match original - never regenerate
- Restore from backup that includes n8n data volume

