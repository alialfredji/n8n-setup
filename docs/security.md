# Security and cost

## Security

### Implemented Measures

- ✅ **Firewall**: Only ports 22 (SSH), 80 (HTTP), 443 (HTTPS) exposed
- ✅ **SSH**: Key-based authentication only, password auth disabled
- ✅ **Fail2ban**: Automatic IP banning after failed SSH attempts
- ✅ **Auto-Updates**: Unattended security updates enabled
- ✅ **SSL/TLS**: Automatic Let's Encrypt certificates via Caddy
- ✅ **Basic Auth**: n8n protected with username/password
- ✅ **Secrets**: All sensitive data in environment variables, never in code

### Best Practices

1. **Use strong passwords** (30+ characters, generated)
2. **Rotate secrets periodically** (every 90 days recommended)
3. **Keep backups secure** (consider encryption for offsite storage)
4. **Monitor logs regularly** (`/var/log/auth.log`, `/var/log/fail2ban.log`)
5. **Update regularly** (Docker images, OS packages)

## Cost Estimate

| Item | Monthly Cost |
|------|-------------|
| Hetzner CX23 Server | €10.00 |
| Hetzner Traffic (Included) | €0.00 |
| Total | **~€10.00/month** |

- First 20TB traffic included
- No extra charges for Cloudflare DNS

