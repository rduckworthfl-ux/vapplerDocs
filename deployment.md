# Deployment Guide

**Date:** 2026-01-21  
**Author:** Jack (Backend Engineering)  
**Status:** Production Ready

***

## Overview

This guide covers production deployment of the Vappler vulnerability management platform using Docker Compose with secure secret management.

***

## Pre-Deployment Checklist

### Infrastructure Requirements

- [ ] Docker Engine 20.10+ installed
- [ ] Docker Compose 2.0+ installed
- [ ] Supabase instance configured (production)
- [ ] Redis instance available (or will use Docker Redis)
- [ ] Minimum 4GB RAM allocated to Docker
- [ ] 20GB disk space available

### Security Requirements

- [ ] All secrets stored in external secret manager (AWS Secrets Manager, etc.)
- [ ] TLS certificates obtained for production domain
- [ ] Firewall rules configured (ports 5001, 5555 restricted)
- [ ] Network security groups configured
- [ ] Backup strategy in place

### Configuration Requirements

- [ ] `secrets/` directory populated with all 9 secret files
- [ ] `docker-compose.yml` configured for production
- [ ] Environment-specific configuration verified
- [ ] Database migrations tested in staging

***

## Deployment Environments

### Development
- **Host:** `localhost`
- **Supabase:** Local instance
- **Purpose:** Feature development and testing
- **Secrets:** Can use `.env` or `secrets/`

### Staging
- **Host:** `staging.vappler.internal`
- **Supabase:** Staging cloud instance
- **Purpose:** Integration testing and QA
- **Secrets:** `secrets/` directory (required)

### Production
- **Host:** `app.vappler.com`
- **Supabase:** Production cloud instance
- **Purpose:** Live customer-facing application
- **Secrets:** External secret manager (required)

***

## Production Deployment Procedure

### 🚀 Automated Deployment (Recommended)

**NEW (Jan 2026):** Use the master deployment script for SOC 2 compliant deployments.

```bash
# Run the master deployment script
./scripts/deploy_prod.sh
```

This script handles:
1. **Pre-flight Checks**: Verifies dependencies and breaking changes.
2. **Backups**: Creates full and schema-only backups.
3. **Migrations**: Applied in correct order (Transactional Schema → Concurrent Indexes).
4. **Audit Logging**: Generates SHA-256 hashed deployment logs in `audit_logs/`.
5. **Rebuild**: Rebuilds containers with latest security patches.

---

### Manual Deployment Procedure (Legacy)

### Step 1: Pre-Deployment Verification

```bash
# 1. Verify Docker version
docker --version  # Should be 20.10+
docker compose version  # Should be 2.0+

# 2. Verify system resources
docker system df
free -h  # Check available RAM

# 3. Verify network connectivity
ping supabase.co
curl -I https://api.supabase.io
```

### Step 2: Fetch Secrets from Secret Manager

**AWS Secrets Manager:**
```bash
cd ~/vappler
mkdir -p secrets

# Fetch Supabase credentials
aws secretsmanager get-secret-value \
    --secret-id vappler/prod/supabase_url \
    --query SecretString --output text > secrets/supabase_url.txt

aws secretsmanager get-secret-value \
    --secret-id vappler/prod/supabase_anon_key \
    --query SecretString --output text > secrets/supabase_anon_key.txt

aws secretsmanager get-secret-value \
    --secret-id vappler/prod/supabase_service_key \
    --query SecretString --output text > secrets/supabase_service_key.txt

# Fetch worker credentials
aws secretsmanager get-secret-value \
    --secret-id vappler/prod/worker_auth_secret \
    --query SecretString --output text > secrets/worker_auth_secret.txt

# Fetch executor token
aws secretsmanager get-secret-value \
    --secret-id vappler/prod/nmap_executor_token \
    --query SecretString --output text > secrets/nmap_executor_token.txt

# Fetch optional secrets
aws secretsmanager get-secret-value \
    --secret-id vappler/prod/nvd_api_key \
    --query SecretString --output text > secrets/nvd_api_key.txt

aws secretsmanager get-secret-value \
    --secret-id vappler/prod/flower_basic_auth \
    --query SecretString --output text > secrets/flower_basic_auth.txt

aws secretsmanager get-secret-value \
    --secret-id vappler/prod/pgadmin_email \
    --query SecretString --output text > secrets/pgadmin_email.txt

aws secretsmanager get-secret-value \
    --secret-id vappler/prod/pgadmin_password \
    --query SecretString --output text > secrets/pgadmin_password.txt

# Set permissions
chmod 600 secrets/*.txt
```

**Azure Key Vault:**
```bash
# Login to Azure
az login

# Fetch secrets
az keyvault secret show --vault-name vappler-prod \
    --name supabase-url --query value -o tsv > secrets/supabase_url.txt

# Repeat for all secrets...
chmod 600 secrets/*.txt
```

### Step 3: Validate Secrets

```bash
cd ~/vappler

# Run validation script
./scripts/validate-secrets.sh

# Expected output:
# ✅ All required secrets are valid
# Ready for deployment ✅
```

### Step 4: Pull Latest Code

```bash
# Pull from production branch
git fetch origin
git checkout production
git pull origin production

# Verify commit
git log -1 --oneline
git status  # Should be clean
```

### Step 5: Build Containers

```bash
cd ~/vappler

# Build all services
docker compose build --no-cache

# Verify images built
docker images | grep vappler

# Expected output:
# vappler-api         latest    ...
# vappler-worker      latest    ...
```

### Step 6: Run Database Migrations

> [!IMPORTANT]
> **Migration Filename Format**: Supabase requires strict 14-character timestamps (YYYYMMDDHHMMSS).
> - ✅ Correct: `20260128180000_name.sql`
> - ❌ Incorrect: `20260128_05_name.sql` or `20260128_name.sql`


```bash
# Apply migrations to production database
# NOTE: Test in staging first!

docker compose run --rm api python -c "
from app.db import run_migrations
run_migrations()
print('✅ Migrations applied')
"

# Verify migrations
docker compose run --rm api python -c "
from app.db import get_migration_version
version = get_migration_version()
print(f'Current migration version: {version}')
"
```

### Step 7: Start Services

```bash
cd ~/vappler

# Start core services (no monitoring tools)
docker compose up -d api worker beat enrichment-worker nmap-executor redis

# Wait for services to start
sleep 10

# Verify all services running
docker ps --filter "name=vappler-"
```

### Step 8: Health Checks

```bash
# Check API health
curl -f http://localhost:5001/health || echo "❌ API health check failed"

# Check nmap-executor health
docker exec vappler-api curl -f http://nmap-executor:8081/health || echo "❌ Executor health check failed"

# Check Redis
docker exec vappler-redis redis-cli ping

# Check worker is processing
docker logs vappler-worker --tail 50 | grep "ready"

# Check beat scheduler
docker logs vappler-beat --tail 20 | grep "beat"
```

### Step 9: Verify Database Connectivity

```bash
# Test Supabase connection from API
docker exec vappler-api python -c "
from app.utils.secrets import SUPABASE_URL
from supabase import create_client, Client
client = create_client(SUPABASE_URL, 'anon_key_placeholder')
print('✅ Supabase connection successful')
"

# Run database query
docker compose run --rm api python -c "
from app.db import execute_query
result = execute_query('SELECT COUNT(*) FROM scans')
print(f'Total scans in database: {result}')
"
```

### Step 10: Start Monitoring Tools (Optional)

```bash
# Start pgAdmin and Flower for monitoring
docker compose --profile tools --profile ops up -d

# Verify monitoring tools
curl -I http://localhost:5050  # pgAdmin
curl -I http://localhost:5555  # Flower

echo "📊 Monitoring Tools:"
echo "   pgAdmin: http://localhost:5050"
echo "   Flower:  http://localhost:5555"
```

***

## Post-Deployment Verification

### Functional Tests

```bash
# 1. Test scan creation
curl -X POST http://localhost:5001/api/scans \
    -H "Content-Type: application/json" \
    -d '{
        "name": "deployment-test-scan",
        "target": "scanme.nmap.org",
        "scan_type": "discovery"
    }'

# 2. Verify scan queued
docker logs vappler-worker --tail 20 | grep "Received task"

# 3. Wait for scan completion
sleep 30

# 4. Check scan results
curl http://localhost:5001/api/scans | jq '.[] | select(.name=="deployment-test-scan")'
```

### Log Verification

```bash
# Check for errors in logs
docker logs vappler-api --tail 100 | grep -i error
docker logs vappler-worker --tail 100 | grep -i error
docker logs vappler-beat --tail 50 | grep -i error

# Check for successful startups
docker logs vappler-api | grep "Running on"
docker logs vappler-worker | grep "ready"
```

### Security Verification

```bash
# 1. Verify secrets not exposed in environment
docker exec vappler-api env | grep SECRET
# Should show: WORKER_AUTH_SECRET_FILE=/run/secrets/worker_auth_secret (NOT the value)

# 2. Verify secrets mounted correctly
docker exec vappler-api ls -lh /run/secrets/

# 3. Verify no secrets in docker inspect
docker inspect vappler-api | grep -i "supabase.*key" | wc -l
# Should be 0

# 4. Verify file permissions
docker exec vappler-api stat -c "%a %n" /run/secrets/supabase_service_key
# Should be: 600 or 400
```

***

## Rollback Procedure

### Emergency Rollback

```bash
# 1. Stop all services immediately
docker compose --profile tools --profile ops down

# 2. Checkout previous stable version
git log --oneline -10  # Find stable commit
git checkout <stable-commit-hash>

# 3. Rebuild containers
docker compose build --no-cache

# 4. Restart services
docker compose up -d

# 5. Verify rollback successful
curl -f http://localhost:5001/health
docker ps | grep vappler
```

### Database Rollback

```bash
# Rollback database migrations (if needed)
docker compose run --rm api python -c "
from app.db import rollback_migration
rollback_migration()
print('✅ Migration rolled back')
"
```

***

## Monitoring & Maintenance

### Log Rotation

```bash
# Configure Docker log rotation in /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}

# Restart Docker daemon
sudo systemctl restart docker
```

### Backup Procedures

```bash
# Backup Redis data
docker exec vappler-redis redis-cli BGSAVE

# Export backup
docker cp vappler-redis:/data/dump.rdb ./backups/redis-$(date +%Y%m%d).rdb

# Backup secrets (encrypted)
tar -czf secrets-backup-$(date +%Y%m%d).tar.gz secrets/
gpg --encrypt --recipient admin@aspidasecurity.io secrets-backup-$(date +%Y%m%d).tar.gz
```

### Health Monitoring

```bash
# Create monitoring script
cat > scripts/health-check.sh << 'HEALTHCHECK'
#!/bin/bash
API_URL="http://localhost:5001"
EXECUTOR_URL="http://localhost:8081"

# Check API
curl -sf $API_URL/health >/dev/null || echo "❌ API down"

# Check containers
docker ps | grep vappler-api || echo "❌ API container down"
docker ps | grep vappler-worker || echo "❌ Worker container down"

echo "✅ Health check complete"
HEALTHCHECK

chmod +x scripts/health-check.sh

# Run via cron every 5 minutes
# */5 * * * * /path/to/vappler/scripts/health-check.sh
```

***

## Scaling Recommendations

### Horizontal Scaling

**Worker Scaling:**
```yaml
# docker-compose.yml
worker:
  deploy:
    replicas: 3  # Scale to 3 workers
    resources:
      limits:
        cpus: '1.0'
        memory: 1G
```

**Load Balancing:**
```bash
# Use nginx or HAProxy in front of API
# Example nginx config:
upstream vappler_api {
    server 127.0.0.1:5001;
    server 127.0.0.1:5002;
    server 127.0.0.1:5003;
}
```

### Vertical Scaling

**Resource Limits:**
```yaml
services:
  api:
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
        reservations:
          cpus: '0.5'
          memory: 512M
```

***

## Troubleshooting

### Common Deployment Issues

**Issue:** Containers fail to start
```bash
# Check logs
docker logs vappler-api
docker logs vappler-worker

# Check resource usage
docker stats

# Check disk space
df -h
```

**Issue:** Secrets not found
```bash
# Validate secrets
./scripts/validate-secrets.sh

# Check mounts
docker exec vappler-api ls -lh /run/secrets/
```

**Issue:** Database connection fails
```bash
# Test connectivity
docker exec vappler-api python -c "from app.utils.secrets import SUPABASE_URL; print(SUPABASE_URL)"

# Check network
docker network inspect vappler-net
```

***

## Security Hardening

### Production Checklist

- [ ] Change all default passwords
- [ ] Disable debug mode (`FLASK_DEBUG=False`)
- [ ] Enable TLS/SSL for all connections
- [ ] Restrict API to internal network only
- [ ] Configure firewall rules (iptables/ufw)
- [ ] Enable Docker Content Trust
- [ ] Run vulnerability scans on containers
- [ ] Configure fail2ban for brute force protection
- [ ] Enable audit logging
- [ ] Implement rate limiting

### Container Hardening

```bash
# Run containers as non-root
# Add to Dockerfile:
USER vappler:vappler

# Drop unnecessary capabilities
# Already configured in docker-compose.yml

# Use read-only root filesystem (where possible)
# Add to docker-compose.yml:
read_only: true
tmpfs:
  - /tmp
```

***

## Support & Contact

For deployment issues:
- **Email:** admin@aspidasecurity.io
- **Email:** support@aspidasecurity.io
- **On-call:** PagerDuty rotation

For security incidents:
- **Email:** security@aspidasecurity.io
- **Emergency:** +1-XXX-XXX-XXXX

***

## Related Documentation

- [Environment Configuration](environment-configuration.md)
- [Docker Secrets Migration](docker-secrets-migration.md)
- [Architecture Overview](architecture.md)
- [Troubleshooting Guide](troubleshooting.md)

