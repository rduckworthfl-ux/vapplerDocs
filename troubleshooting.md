# Troubleshooting Guide

**Date:** 2026-01-21  
**Author:** Jack (Backend Engineering)  
**Status:** Production Ready

***

## Common Issues

### 1. Containers Won't Start

**Symptoms:**
- `docker compose up` fails
- Containers immediately exit
- "container XYZ is unhealthy"

**Diagnosis:**
```bash
# Check container status
docker compose ps

# Check logs for errors
docker compose logs api
docker compose logs worker

# Check resource usage
docker stats
df -h  # Check disk space
free -h  # Check memory
```

**Solutions:**

**Issue: Out of disk space**
```bash
# Clean up Docker resources
docker system prune -a --volumes

# Remove old images
docker image prune -a
```

**Issue: Port already in use**
```bash
# Find process using port 5001
lsof -i :5001

# Kill process or change port in docker-compose.yml
```

**Issue: Memory exhausted**
```bash
# Increase Docker memory limit
# Docker Desktop: Settings → Resources → Memory (increase to 4GB+)

# Check current limits
docker system info | grep Memory
```

***

### 2. Secrets Not Found

**Symptoms:**
- `ValueError: Secret 'supabase_url' not found`
- Containers start but crash immediately
- "Secret file not found" in logs

**Diagnosis:**
```bash
# Validate secrets exist
./scripts/validate-secrets.sh

# Check secrets directory
ls -lh secrets/

# Check container mounts
docker exec vappler-api ls -lh /run/secrets/
```

**Solutions:**

**Issue: secrets/ directory missing**
```bash
# Create directory
mkdir -p secrets

# Populate secrets (request from team lead)
echo "http://host.docker.internal:63321" > secrets/supabase_url.txt
# ... (populate all 9 files)

# Set permissions
chmod 600 secrets/*.txt

# Validate
./scripts/validate-secrets.sh
```

**Issue: Empty secret files**
```bash
# Check file sizes
du -h secrets/*

# Re-populate empty files
# Request values from team lead
```

**Issue: Wrong permissions**
```bash
# Fix permissions
chmod 600 secrets/*.txt

# Verify
ls -la secrets/
```

***

### 3. Database Connection Fails

**Symptoms:**
- "Connection refused" errors
- "Could not connect to Supabase"
- API returns 500 errors

**Diagnosis:**
```bash
# Test Supabase URL
docker exec vappler-api python -c "from app.utils.secrets import SUPABASE_URL; print(SUPABASE_URL)"

# Test connectivity
docker exec vappler-api curl -I $(cat secrets/supabase_url.txt)

# Check database logs (if local Supabase)
docker logs supabase-db
```

**Solutions:**

**Issue: Wrong Supabase URL**
```bash
# Verify URL format
cat secrets/supabase_url.txt
# Should be: http://host.docker.internal:63321 (local)
#         or: https://xxx.supabase.co (cloud)

# Fix URL
echo "http://host.docker.internal:63321" > secrets/supabase_url.txt
```

**Issue: Supabase not running (local)**
```bash
# Start Supabase
cd ~/supabase
docker compose up -d

# Verify Supabase running
curl http://localhost:63321/rest/v1/
```

**Issue: Network connectivity**
```bash
# Check Docker network
docker network inspect vappler-net

# Restart network
docker compose down
docker compose up -d
```

***

### 4. Worker Not Processing Tasks

**Symptoms:**
- Scans stuck in "pending" status
- Worker logs show "ready" but no tasks
- Celery shows 0 tasks processed

**Diagnosis:**
```bash
# Check worker status
docker logs vappler-worker | tail -50

# Check Celery queues
docker exec vappler-worker celery -A tasks.celery_app inspect active

# Check Redis
docker exec vappler-redis redis-cli INFO | grep connected_clients
```

**Solutions:**

**Issue: Worker not connected to Redis**
```bash
# Check Redis connectivity
docker exec vappler-worker python -c "from tasks import celery_app; print(celery_app.broker_connection())"

# Restart worker
docker compose restart worker
```

**Issue: Worker crashed**
```bash
# Check for errors in logs
docker logs vappler-worker | grep -i error

# Restart worker
docker compose restart worker

# Check status
docker logs vappler-worker | tail -20
```

**Issue: Wrong queue**
```bash
# Verify worker listening to correct queues
docker logs vappler-worker | grep "queues"
# Should show: celery, scans, discovery

# If wrong, restart worker
docker compose restart worker
```

***

### 5. Nmap Executor Errors

**Symptoms:**
- Scans fail with "executor error"
- "Authentication failed" in logs
- "Max concurrent scans reached"

**Diagnosis:**
```bash
# Check executor health
docker exec vappler-api curl http://nmap-executor:8081/health

# Check executor logs
docker logs nmap-executor | tail -50

# Verify token
docker exec vappler-worker python -c "from app.utils.secrets import NMAP_EXECUTOR_TOKEN; print(NMAP_EXECUTOR_TOKEN[:10])"
```

**Solutions:**

**Issue: Token mismatch**
```bash
# Verify token matches between worker and executor
cat secrets/nmap_executor_token.txt

# Regenerate if needed (must match in both services)
uuidgen > secrets/nmap_executor_token.txt

# Restart services
docker compose restart worker nmap-executor
```

**Issue: Executor not running**
```bash
# Check executor status
docker ps | grep nmap-executor

# Restart executor
docker compose restart nmap-executor

# Verify health
docker exec vappler-api curl http://nmap-executor:8081/health
```

**Issue: Rate limit reached**
```bash
# Check current scans
docker logs nmap-executor | grep "concurrent scans"

# Wait for scans to complete or increase limit
# Edit docker-compose.yml: MAX_CONCURRENT_SCANS=8

# Restart executor
docker compose restart nmap-executor
```

***

### 6. Frontend Can't Connect to API

**Symptoms:**
- "Network Error" in browser console
- API calls return CORS errors
- Frontend shows "Loading..." indefinitely

**Diagnosis:**
```bash
# Check API is running
curl http://localhost:5001/health

# Check CORS configuration
docker logs vappler-api | grep CORS

# Check browser console (F12) for errors
```

**Solutions:**

**Issue: API not running**
```bash
# Start API
docker compose up -d api

# Verify running
curl http://localhost:5001/health
```

**Issue: CORS error**
```bash
# Check CORS origins in docker-compose.yml
grep CORS_ORIGINS docker-compose.yml

# Should include frontend URL
# Update if needed:
# CORS_ORIGINS=http://localhost:4028,http://localhost:5173

# Restart API
docker compose restart api
```

**Issue: Wrong API URL in frontend**
```bash
# Check frontend .env
cat ../vappler-frontend/.env

# Should have:
# VITE_API_URL=http://localhost:5001

# Update and restart frontend
cd ../vappler-frontend
npm run dev
```

***

### 7. Enrichment Not Working

**Symptoms:**
- Vulnerabilities missing CVSS scores
- `is_kev` always false
- Enrichment worker not processing

**Diagnosis:**
```bash
# Check enrichment worker status
docker logs vappler-enrichment-worker | tail -50

# Check NVD API key
docker exec vappler-enrichment-worker python -c "from app.utils.secrets import NVD_API_KEY; print('Key exists' if NVD_API_KEY else 'Key missing')"

# Check enrichment queue
docker exec vappler-enrichment-worker celery -A enrichment_tasks.enrichment_app inspect active
```

**Solutions:**

**Issue: Missing NVD API key**
```bash
# Get API key from https://nvd.nist.gov/developers/request-an-api-key
# Add to secrets
echo "YOUR_NVD_API_KEY" > secrets/nvd_api_key.txt

# Restart enrichment worker
docker compose restart enrichment-worker
```

**Issue: Rate limit hit**
```bash
# Check logs for rate limit errors
docker logs vappler-enrichment-worker | grep "rate limit"

# With API key: 50 requests per 30 seconds
# Without API key: 5 requests per 30 seconds

# Wait for rate limit to reset or add API key
```

**Issue: KEV sync not running**
```bash
# Check beat scheduler
docker logs vappler-beat | grep KEV

# Manually trigger KEV sync
docker exec vappler-enrichment-worker python -c "
from enrichment_tasks import sync_kev_catalog
sync_kev_catalog.apply_async()
print('KEV sync triggered')
"
```

***

### 8. Dashboard Shows Wrong Data

**Symptoms:**
- Critical count is 0
- Vulnerability counts incorrect
- Materialized views not refreshing

**Diagnosis:**
```bash
# Check materialized view data
docker compose run --rm api python -c "
from app.db import execute_query
result = execute_query('SELECT * FROM mv_dashboard_summary')
print(result)
"

# Check last refresh time
docker compose run --rm api python -c "
from app.db import execute_query
result = execute_query(\"\"\"
SELECT schemaname, matviewname, last_refresh 
FROM pg_matviews 
WHERE matviewname = 'mv_dashboard_summary'
\"\"\")
print(result)
"
```

**Solutions:**

**Issue: Stale materialized views**
```bash
# Manually refresh materialized views
docker compose run --rm api python -c "
from app.db import execute_query
execute_query('REFRESH MATERIALIZED VIEW CONCURRENTLY mv_dashboard_summary')
execute_query('REFRESH MATERIALIZED VIEW CONCURRENTLY mv_risk_trends')
print('✅ Materialized views refreshed')
"

# Verify data updated
docker compose run --rm api python -c "
from app.db import execute_query
result = execute_query('SELECT total_critical FROM mv_dashboard_summary')
print(f'Critical count: {result}')
"
```

**Issue: CVSS scale mismatch**
```bash
# Verify CVSS scores are 0.0-10.0 (not 0-100)
docker compose run --rm api python -c "
from app.db import execute_query
result = execute_query('SELECT MAX(cvss_score) FROM vulnerabilities')
print(f'Max CVSS: {result}')
# Should be ≤ 10.0, not 100
"

# If showing old scale, run migration
# See CHANGELOG.md for migration scripts
```

**Issue: Frontend caching**
```bash
# Clear browser cache
# Chrome: F12 → Network tab → Disable cache → Hard refresh (Ctrl+Shift+R)

# Or force cache clear in frontend
cd ../vappler-frontend
rm -rf .vite dist
npm run dev
```

---

### 9. Permission Denied Errors

**Symptoms:**
- "Permission denied" reading secret files
- Docker can't mount volumes
- "Operation not permitted"

**Diagnosis:**
```bash
# Check file permissions
ls -la secrets/

# Check Docker user
docker exec vappler-api whoami
docker exec vappler-api id
```

**Solutions:**

**Issue: Secret files too restrictive**
```bash
# Fix permissions (600 is correct)
chmod 600 secrets/*.txt

# Verify owner
ls -la secrets/

# If wrong owner, fix:
sudo chown $(whoami):$(whoami) secrets/*.txt
```

**Issue: SELinux/AppArmor blocking**
```bash
# Check SELinux status
sestatus

# If enforcing, add context
chcon -Rt svirt_sandbox_file_t secrets/

# Or disable SELinux (not recommended for production)
sudo setenforce 0
```

**Issue: Docker socket permissions**
```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Log out and back in, then verify
groups | grep docker
```

---

### 10. High Memory Usage

**Symptoms:**
- Docker using >4GB RAM
- System slowdown
- OOM killer terminating containers

**Diagnosis:**
```bash
# Check container memory usage
docker stats

# Check system memory
free -h

# Check for memory leaks
docker logs vappler-worker | grep -i memory
```

**Solutions:**

**Issue: Workers consuming too much memory**
```bash
# Reduce worker concurrency in docker-compose.yml
# Change: --concurrency=4
# To:     --concurrency=2

# Restart workers
docker compose restart worker enrichment-worker
```

**Issue: Redis memory growth**
```bash
# Check Redis memory usage
docker exec vappler-redis redis-cli INFO memory

# Set maxmemory limit in docker-compose.yml:
# command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru

# Restart Redis
docker compose restart redis
```

**Issue: Too many containers**
```bash
# Stop monitoring tools if not needed
docker compose --profile tools --profile ops down

# Remove unused containers
docker container prune

# Remove unused images
docker image prune -a
```

---

### 11. SSL/TLS Certificate Errors

**Symptoms:**
- "SSL certificate verify failed"
- "CERTIFICATE_VERIFY_FAILED"
- API calls to NVD/Vulners fail

**Diagnosis:**
```bash
# Test SSL connectivity
docker exec vappler-worker curl -I https://nvd.nist.gov

# Check certificate bundle
docker exec vappler-worker python -c "import certifi; print(certifi.where())"
```

**Solutions:**

**Issue: Outdated certificate bundle**
```bash
# Update certificates in Dockerfile
# Add to Dockerfile:
# RUN apt-get update && apt-get install -y ca-certificates
# RUN update-ca-certificates

# Rebuild containers
docker compose build --no-cache
```

**Issue: Corporate proxy/firewall**
```bash
# Add proxy to docker-compose.yml
# environment:
#   - HTTP_PROXY=http://proxy.corp.com:8080
#   - HTTPS_PROXY=http://proxy.corp.com:8080

# Restart services
docker compose up -d
```

---

### 12. KEV Pipeline Issues

**Symptoms:**
- Dashboard shows "KEV Risks: 0" despite critical vulnerabilities
- `kev_pipeline_status` shows 0 catalog entries
- `/health/kev` returns status "degraded"

**Diagnosis:**
```bash
# Check KEV Pipeline Health
curl http://localhost:5001/health/kev
# Healthy example:
# {
#     "status": "healthy",
#     "kev_catalog_count": 1400+,
#     "kev_flagged_vulns": 5,
#     "workspaces_with_kev": 1
# }

# Check database view directly
docker compose run --rm api python -c "
from app.db import execute_query
print(execute_query('SELECT * FROM kev_pipeline_status'))
"
```

**Solutions:**

**Issue: Empty KEV Catalog**
```bash
# Manually run KEV sync
docker exec vappler-worker python scripts/sync_kev_catalog.py

# Check logs
docker logs vappler-worker | grep "KEV"
```

**Issue: Vulnerabilities not flagged**
```bash
# Force pipeline finalization for a scan
# (Replace SCAN_ID with actual scan ID)
docker compose run --rm api python -c "
from app.db import execute_query
execute_query(\"SELECT finalize_scan_pipeline('SCAN_ID')\")
execute_query('SELECT refresh_workspace_risk()')
"
```

---

### 13. RLS Circular Dependency / Infinite Recursion

**Symptoms:**
- 500 errors on ALL authenticated pages (Dashboard, Assets, Vulnerabilities, Scans)
- PostgreSQL error: `infinite recursion detected in policy for relation "workspace_users"` (42P17)
- Application appears to have "lost all data" but data is intact

**Diagnosis:**
```bash
# Check for recursion error in logs
docker logs supabase_db_vappler 2>&1 | grep -i "recursion"

# Test RLS directly
docker exec -i supabase_db_vappler psql -U postgres -d postgres -c "
SELECT COUNT(*) FROM public.workspace_users LIMIT 1;
"
# If this fails with "infinite recursion", RLS policies are broken
```

**Root Cause:**
RLS policies on `workspace_users` check workspace ownership via subquery that triggers `workspaces` RLS, which then checks `workspace_users` → infinite loop.

**Solutions:**

**Issue: Circular dependency between workspace_users and workspaces**
```bash
# Apply the RLS fix migration
docker exec -i supabase_db_vappler psql -U postgres -d postgres < \
  supabase/migrations/20260129180000_fix_rls_circular_dependency.sql

# Verify fix worked
docker exec -i supabase_db_vappler psql -U postgres -d postgres -c "
SELECT COUNT(*) AS row_count FROM public.workspace_users;
"
# Should return count without error
```

**Prevention:**
- Never create RLS policies that check other RLS-protected tables
- Use direct ownership checks: `workspace_id IN (SELECT id FROM workspaces WHERE owner_id = auth.uid())`
- Always test RLS queries after migration: `SELECT * FROM table LIMIT 1`

See [RLS_CIRCULAR_DEPENDENCY_FIX_WALKTHROUGH.md](RLS_CIRCULAR_DEPENDENCY_FIX_WALKTHROUGH.md) for full details.

---

## Emergency Procedures

### Complete System Reset

**WARNING: This will delete ALL data including scans and vulnerabilities**

```bash
cd ~/vappler

# 1. Stop all services
docker compose --profile tools --profile ops down

# 2. Remove all volumes (DATA LOSS!)
docker volume rm $(docker volume ls -q | grep vappler)

# 3. Remove all containers
docker rm -f $(docker ps -aq --filter "name=vappler")

# 4. Remove all images
docker rmi -f $(docker images -q --filter "reference=vappler*")

# 5. Clean Docker system
docker system prune -a --volumes -f

# 6. Rebuild from scratch
docker compose build --no-cache

# 7. Start services
docker compose up -d

# 8. Verify
curl http://localhost:5001/health
docker ps | grep vappler
```

### Database Reset

**WARNING: This will delete ALL scan data**

```bash
# Connect to Supabase and drop/recreate tables
docker compose run --rm api python -c "
from app.db import execute_query

# Drop tables (DANGEROUS!)
execute_query('DROP TABLE IF EXISTS vulnerabilities CASCADE')
execute_query('DROP TABLE IF EXISTS assets CASCADE')
execute_query('DROP TABLE IF EXISTS services CASCADE')
execute_query('DROP TABLE IF EXISTS ports CASCADE')
execute_query('DROP TABLE IF EXISTS scans CASCADE')

print('✅ Tables dropped')
"

# Re-run migrations
docker compose run --rm api python -c "
from app.db import run_migrations
run_migrations()
print('✅ Migrations applied')
"
```

---

## Diagnostic Commands Reference

### Quick Health Check

```bash
#!/bin/bash
# Save as: scripts/quick-health-check.sh

echo "🏥 Vappler Health Check"
echo ""

# API
curl -sf http://localhost:5001/health && echo "✅ API" || echo "❌ API"

# Nmap Executor
docker exec vappler-api curl -sf http://nmap-executor:8081/health && echo "✅ Executor" || echo "❌ Executor"

# Redis
docker exec vappler-redis redis-cli ping | grep -q PONG && echo "✅ Redis" || echo "❌ Redis"

# Worker
docker ps | grep -q vappler-worker && echo "✅ Worker" || echo "❌ Worker"

# Secrets
./scripts/validate-secrets.sh >/dev/null 2>&1 && echo "✅ Secrets" || echo "❌ Secrets"

echo ""
```

### Full Diagnostic Report

```bash
#!/bin/bash
# Save as: scripts/diagnostic-report.sh

echo "=========================================="
echo "Vappler Diagnostic Report"
echo "Date: $(date)"
echo "=========================================="
echo ""

echo "## System Info"
uname -a
docker --version
docker compose version
echo ""

echo "## Container Status"
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
echo ""

echo "## Resource Usage"
docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
echo ""

echo "## Disk Space"
df -h /var/lib/docker
docker system df
echo ""

echo "## Recent Errors (API)"
docker logs vappler-api --tail 50 | grep -i error
echo ""

echo "## Recent Errors (Worker)"
docker logs vappler-worker --tail 50 | grep -i error
echo ""

echo "## Secrets Status"
./scripts/validate-secrets.sh
echo ""

echo "## Database Connectivity"
docker exec vappler-api python -c "from app.utils.secrets import SUPABASE_URL; print(f'Supabase: {SUPABASE_URL[:30]}...')"
echo ""

echo "## Celery Status"
docker exec vappler-worker celery -A tasks.celery_app inspect active
echo ""
```

---

## Getting Help

### Before Requesting Support

1. ✅ Check this troubleshooting guide
2. ✅ Review logs: `docker logs vappler-api` and `docker logs vappler-worker`
3. ✅ Run health checks: `./scripts/quick-health-check.sh`
4. ✅ Generate diagnostic report: `./scripts/diagnostic-report.sh`
5. ✅ Check recent changes: `git log --oneline -10`

### Support Channels

**For Development Issues:**
- Email: support@aspidasecurity.io
- Email: support@aspidasecurity.io

**For Production Issues:**
- PagerDuty: On-call rotation
- Email: support@aspidasecurity.io (urgent)
- Email: admin@aspidasecurity.io

**For Security Issues:**
- Email: security@aspidasecurity.io
- Emergency: +1-XXX-XXX-XXXX

### Information to Provide

When requesting support, include:

1. **Environment:** Development / Staging / Production
2. **Symptoms:** What's not working?
3. **Logs:** Output from `docker logs <container>`
4. **Diagnostic Report:** Output from `./scripts/diagnostic-report.sh`
5. **Recent Changes:** Recent commits or configuration changes
6. **Reproduction Steps:** How to reproduce the issue

---

## Related Documentation

- [Environment Configuration](environment-configuration.md)
- [Deployment Guide](deployment.md)
- [Architecture Overview](architecture.md)
- [Docker Secrets Migration](docker-secrets-migration.md)

