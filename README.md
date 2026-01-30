# Vappler Documentation

**Last Updated:** 2026-01-29  
**Version:** 1.4.3

---

## 📚 Documentation Index

### Getting Started
- **[Environment Configuration](environment-configuration.md)** - How to configure secrets and environment variables
  - Quick reference table
  - Docker Compose setup
  - Local Python setup
  - Secret validation
  - Onboarding guide

- **[Deployment Guide](deployment.md)** - Production deployment procedures
  - Pre-deployment checklist
  - Step-by-step deployment
  - Health checks
  - Rollback procedures
  - Scaling recommendations

### Architecture & Design
- **[Architecture Overview](architecture.md)** - System architecture and component design
  - Component overview
  - Data flow diagrams
  - Security architecture
  - Database schema
  - Technology stack

- **[Docker Secrets Migration](docker-secrets-migration.md)** - Migration from hardcoded secrets
  - Architecture changes
  - File-based secrets
  - Service configuration
  - Developer guide

- **[War Room (Active Exploitation)](war-room.md)** - Feature guide for active verification
  - Architecture & Components
  - Security Safety Controls
  - Arsenal Module Development
  - Testing Infrastructure

### Operations & Maintenance
- **[Troubleshooting Guide](troubleshooting.md)** - Common issues and solutions
  - Container issues
  - Secret management
  - Database connectivity
  - Worker problems
  - Nmap executor errors
  - RLS circular dependency
  - Emergency procedures

### Incident Walkthroughs
- **[RLS Circular Dependency Fix](RLS_CIRCULAR_DEPENDENCY_FIX_WALKTHROUGH.md)** - P1 hotfix for infinite recursion in RLS policies (Jan 29, 2026)

### Development
- **API Reference** (TODO) - REST API documentation
- **Contributing Guidelines** (TODO) - How to contribute to Vappler
- **Testing Guide** (TODO) - How to write and run tests

---

## 🚀 Quick Start

### For New Developers

1. **Clone repository**
   ```bash
   git clone git@github.com:aspida-security/vappler.git
   cd vappler
   ```

2. **Read environment configuration**
   - [Environment Configuration](environment-configuration.md)

3. **Setup secrets**
   ```bash
   mkdir -p secrets
   # Request secrets from team lead
   ./scripts/validate-secrets.sh
   ```

4. **Start services**
   ```bash
   docker compose up -d
   curl http://localhost:5001/health
   ```

### For Operations/DevOps

1. **Read deployment guide**
   - [Deployment Guide](deployment.md)

2. **Review architecture**
   - [Architecture Overview](architecture.md)

3. **Setup monitoring**
   ```bash
   docker compose --profile tools --profile ops up -d
   ```

4. **Configure backups**
   - See [Deployment Guide - Backup Procedures](deployment.md#backup-procedures)

---

## 📋 Document Status

| Document | Status | Last Updated | Author |
|----------|--------|--------------|--------|
| Environment Configuration | ✅ Complete | 2026-01-21 | Jack |
| Deployment Guide | ✅ Complete | 2026-01-28 | Jack |
| Architecture Overview | ✅ Complete | 2026-01-21 | Jack |
| Troubleshooting Guide | ✅ Complete | 2026-01-29 | Jack |
| Docker Secrets Migration | ✅ Complete | 2026-01-21 | Jack |
| RLS Circular Dependency Fix | ✅ Complete | 2026-01-29 | Jack |
| API Reference | 🚧 TODO | - | - |
| Contributing Guidelines | 🚧 TODO | - | - |
| Testing Guide | 🚧 TODO | - | - |

---

## 🔍 Finding Information

### By Topic

- **Secrets Management:** [Environment Configuration](environment-configuration.md) + [Docker Secrets Migration](docker-secrets-migration.md)
- **Deployment:** [Deployment Guide](deployment.md)
- **Troubleshooting:** [Troubleshooting Guide](troubleshooting.md)
- **System Design:** [Architecture Overview](architecture.md)

### By Role

**Developers:**
1. [Environment Configuration](environment-configuration.md)
2. [Architecture Overview](architecture.md)
3. [Troubleshooting Guide](troubleshooting.md)

**DevOps/Operations:**
1. [Deployment Guide](deployment.md)
2. [Environment Configuration](environment-configuration.md)
3. [Troubleshooting Guide](troubleshooting.md)

**Security Team:**
1. [Docker Secrets Migration](docker-secrets-migration.md)
2. [Architecture Overview - Security Architecture](architecture.md#security-architecture)
3. [Deployment Guide - Security Hardening](deployment.md#security-hardening)

**New Team Members:**
1. [Environment Configuration - Onboarding](environment-configuration.md#for-onboarding-new-developers)
2. [Architecture Overview](architecture.md)
3. [Troubleshooting Guide](troubleshooting.md)

---

## 🤝 Contributing to Documentation

### Adding New Documentation

1. Create file in `docs/` directory
2. Follow markdown format
3. Add entry to this index
4. Update related documents
5. Submit PR with `docs:` prefix

### Documentation Standards

- **Format:** Markdown (.md)
- **Structure:** Clear sections with headers (##, ###)
- **Code Blocks:** Use syntax highlighting (```bash)
- **Links:** Use relative links to other docs
- **Images:** Store in `docs/images/` (if needed)
- **Naming:** Use kebab-case (environment-configuration.md)

### Updating Existing Documentation

1. Update date in header
2. Add to changelog if major change
3. Update "Last Updated" in index
4. Submit PR with description of changes

---

## 📞 Documentation Support

For questions about documentation:
- **Email:** support@aspidasecurity.io
- **Issues:** GitHub Issues with `documentation` label

For urgent documentation errors:
- **Email:** support@aspidasecurity.io

---

## �� Documentation Metrics

- **Total Documents:** 5 complete, 3 planned
- **Total Pages:** ~50+ pages
- **Coverage:** 
  - ✅ Getting Started: 100%
  - ✅ Deployment: 100%
  - ✅ Architecture: 100%
  - ✅ Troubleshooting: 100%
  - 🚧 API Reference: 0%
  - 🚧 Contributing: 0%

---

## 🗂️ Document History

### 2026-01-29
- ✅ Added RLS Circular Dependency Fix walkthrough
- ✅ Updated troubleshooting guide with RLS recursion section

### 2026-01-28
- ✅ Updated deployment guide with migration naming convention

### 2026-01-21
- ✅ Created comprehensive documentation suite
- ✅ Added environment configuration guide
- ✅ Added deployment guide
- ✅ Added architecture overview
- ✅ Added troubleshooting guide
- ✅ Added Docker secrets migration guide

### Future Plans
- 📝 API reference documentation (Swagger/OpenAPI)
- 📝 Contributing guidelines
- 📝 Testing guide
- 📝 Frontend developer guide
- 📝 Database migration guide

