# Environment Configuration Guide

**Date:** 2026-01-21  
**Author:** Jack (Backend Engineering)  
**Status:** Production Ready

***

## Quick Reference

| Scenario | Use `.env`? | Use `secrets/`? | Command |
|----------|-------------|-----------------|---------|
| **Docker Compose** | ❌ | ✅ | `docker compose up -d` |
| **Local Python** | ✅ | ❌ | `python app.py` |
| **Production** | ❌ | ✅ | Deploy via CI/CD |
| **CI/CD** | ❌ | ❌ | Use GitHub Secrets |

### Secret Files Checklist

All 9 files must exist in `secrets/` directory:

```bash
# Verify all secrets exist
ls -1 secrets/
# Expected output:
# ├── supabase_url.txt
# ├── supabase_anon_key.txt
# ├── supabase_service_key.txt
# ├── nmap_executor_token.txt
# ├── nvd_api_key.txt
# ├── worker_auth_secret.txt
# ├── flower_basic_auth.txt
# ├── pgadmin_email.txt
# └── pgadmin_password.txt
```

**Validation:** Run `./scripts/validate-secrets.sh` to verify all secrets.

***

## Overview

Vappler uses a dual-source secret management strategy:
- **`.env`** - For local Python development (without Docker)
- **`secrets/`** - For Docker Compose and Docker Swarm deployments

This separation ensures:
1. Developers can run Python locally without Docker
2. Production deployments use Docker secrets (tmpfs-mounted)
3. No secrets are committed to Git
4. Secrets helper (`app/utils/secrets.py`) provides transparent fallback

***

## Directory Structure

```
~/vappler/
├── .env                      # Local Python config (gitignored)
├── .env.example              # Template (committed to Git)
├── .gitignore                # Protects .env and secrets/
├── secrets/                  # Docker secrets (gitignored)
│   ├── supabase_url.txt
│   ├── supabase_anon_key.txt
│   ├── supabase_service_key.txt
│   ├── nmap_executor_token.txt
│   ├── nvd_api_key.txt
│   ├── worker_auth_secret.txt
│   ├── flower_basic_auth.txt
│   ├── pgadmin_email.txt
│   └── pgadmin_password.txt
├── docker-compose.yml        # Mounts secrets from secrets/
├── app/utils/secrets.py      # Unified secrets API
└── scripts/
    └── validate-secrets.sh   # Secrets validation script
```

***

## For Developers

### Option A: Docker Compose (Recommended)

```bash
# 1. Ensure secrets directory is populated
ls -lh secrets/

# 2. Validate all secrets exist
./scripts/validate-secrets.sh

# 3. Start services
docker compose up -d

# 4. Verify secrets mounted
docker exec vappler-api ls -lh /run/secrets/
```

### Option B: Local Python (Without Docker)

```bash
# 1. Copy environment template
cp .env.example .env

# 2. Populate secrets in .env
nano .env
# Uncomment and add real values:
# SUPABASE_URL=http://localhost:63321
# SUPABASE_ANON_KEY=eyJ...

# 3. Run Python directly
python app.py
```

***

## For Onboarding New Developers

**Step 1:** Clone repository
```bash
git clone git@github.com:aspida-security/vappler.git
cd vappler
```

**Step 2:** Request secrets from team lead
- Secrets should be provided via secure channel (password manager, encrypted file)
- NEVER send secrets via email or Slack

**Step 3A:** For Docker users (recommended)
```bash
# Create secrets directory
mkdir -p secrets

# Populate files (request from team lead)
echo "http://host.docker.internal:63321" > secrets/supabase_url.txt
echo "<anon_key>" > secrets/supabase_anon_key.txt
# ... (populate all 9 files)

# Set permissions
chmod 600 secrets/*.txt

# Validate
./scripts/validate-secrets.sh

# Start services
docker compose up -d
```

**Step 3B:** For local Python users
```bash
# Copy template and populate
cp .env.example .env
nano .env  # Add secrets

# Install dependencies
pip install -r requirements.txt

# Run app
python app.py
```

***

## Secret Priority (Fallback Chain)

The secrets helper (`app/utils/secrets.py`) checks sources in this order:

1. **Docker Swarm/Compose:** `/run/secrets/{secret_name}`
2. **Docker Compose (env var):** `$SUPABASE_URL_FILE` → reads file path
3. **Local Python (.env):** `$SUPABASE_URL` → direct value

This allows the same codebase to work in:
- Local development (reads `.env`)
- Docker Compose (reads `secrets/`)
- Docker Swarm production (reads `/run/secrets/`)

***

## Environment-Specific Configuration

### Development
- **Supabase:** Local instance (`http://localhost:63321`)
- **CORS:** Relaxed origins (`http://localhost:4028,http://localhost:5173`)
- **Redis:** Local or Docker (`redis://localhost:6379/0`)
- **Logging:** DEBUG level
- **Secrets:** Can use `.env` or `secrets/`

### Staging
- **Supabase:** Staging instance (cloud)
- **CORS:** Restricted to staging frontend URL
- **Redis:** Staging Redis instance
- **Logging:** INFO level
- **Secrets:** MUST use `secrets/` directory

### Production
- **Supabase:** Production instance (cloud)
- **CORS:** Restricted to production frontend URL
- **Redis:** Production Redis cluster
- **Logging:** WARN level
- **Secrets:** MUST use external secret manager (AWS Secrets Manager, etc.)
- **TLS:** Required for all connections
- **Rate Limiting:** Enabled

***

## Security Best Practices

### ✅ DO:
- Keep `.env` and `secrets/` gitignored
- Use `secrets/` for all Docker deployments
- Rotate secrets every 90 days
- Use strong passwords (32+ characters)
- Restrict `secrets/` permissions: `chmod 600 secrets/*.txt`
- Use different secrets for dev/staging/prod
- Store production secrets in external secret manager
- Audit secret access regularly

### ❌ DON'T:
- Commit `.env` or `secrets/` to Git
- Share secrets via email/Slack
- Use the same secrets across environments
- Store secrets in unencrypted files on shared drives
- Put secrets in `docker-compose.yml` directly
- Log secret values
- Expose secrets in error messages

***

## Troubleshooting

### Error: "Secret 'supabase_url' not found"

**Cause:** Secret not found in any location

**Fix:**
```bash
# For Docker: Verify secrets/ directory
ls -lh secrets/

# Run validation script
./scripts/validate-secrets.sh

# For local Python: Verify .env
grep SUPABASE_URL .env
```

### Error: "Module 'app.utils.secrets' not found"

**Cause:** Python path incorrect

**Fix:**
```bash
# Ensure you're in project root
cd ~/vappler
python app.py
```

### Containers can't read secrets

**Cause:** Secrets not mounted or permissions incorrect

**Fix:**
```bash
# Check docker-compose.yml has secrets section
grep -A 5 "^secrets:" docker-compose.yml

# Verify files exist
./scripts/validate-secrets.sh

# Check container mounts
docker exec vappler-api cat /run/secrets/supabase_url
```

### Permission denied reading secret files

**Cause:** File permissions too restrictive

**Fix:**
```bash
# Set correct permissions
chmod 600 secrets/*.txt

# Verify owner
ls -la secrets/
```

***

## Adding a New Secret

### Step 1: Create secret file

```bash
# For Docker
echo "my_new_secret_value" > secrets/my_new_secret.txt
chmod 600 secrets/my_new_secret.txt
```

### Step 2: Update docker-compose.yml

```yaml
services:
  api:
    environment:
      - MY_NEW_SECRET_FILE=/run/secrets/my_new_secret
    secrets:
      - my_new_secret

secrets:
  my_new_secret:
    file: ./secrets/my_new_secret.txt
```

### Step 3: Update secrets.py (if needed for module-level)

```python
# In app/utils/secrets.py
MY_NEW_SECRET = read_secret("my_new_secret", "MY_NEW_SECRET", required=False)
```

### Step 4: Update .env.example

```bash
# Add to .env.example
# MY_NEW_SECRET=your_new_secret_value_here
```

### Step 5: Update validation script

```bash
# Add to scripts/validate-secrets.sh
check_secret "my_new_secret.txt"
```

***

## Production Deployment

For production, use external secret managers:
- **AWS:** AWS Secrets Manager
- **Azure:** Azure Key Vault
- **GCP:** Google Secret Manager
- **Self-hosted:** HashiCorp Vault

### Deployment Workflow

1. **Pre-deployment:** Fetch secrets from secret manager
   ```bash
   aws secretsmanager get-secret-value --secret-id vappler/prod/supabase_url \
     --query SecretString --output text > secrets/supabase_url.txt
   ```

2. **Deploy:** Start containers with secrets mounted
   ```bash
   docker compose up -d
   ```

3. **Post-deployment:** Verify secrets loaded
   ```bash
   docker exec vappler-api python -c "from app.utils.secrets import SUPABASE_URL; print('✅ Secrets loaded')"
   ```

4. **Cleanup:** Remove secrets after deployment (optional for ephemeral environments)
   ```bash
   rm -rf secrets/
   ```

**See:** [Deployment Guide](deployment.md) for complete production deployment instructions.

***

## Related Documentation

- [Deployment Guide](deployment.md) - Production deployment procedures
- [Docker Secrets Migration](docker-secrets-migration.md) - Migration from hardcoded secrets
- [Architecture Overview](architecture.md) - System architecture and components
- [Troubleshooting](troubleshooting.md) - Common issues and solutions


***

## Worker Authentication

HMAC-SHA256 authentication is used for worker-to-API communication to prevent unauthorized task finalization.

**Configuration:**
```bash
# Generate worker auth secret
openssl rand -hex 32 > secrets/worker_auth_secret.txt

# Set permissions
chmod 600 secrets/worker_auth_secret.txt
```

**How It Works:**
1. Worker computes HMAC-SHA256 signature of request payload
2. API verifies signature using shared secret
3. Prevents unauthorized finalization of scan tasks

**See Also:**
- [Environment Configuration](#environment-specific-configuration)
- [Deployment Guide](deployment.md)
