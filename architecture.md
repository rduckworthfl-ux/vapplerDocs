# Vappler Architecture Overview

**Date:** 2026-01-21  
**Author:** Jack (Backend Engineering)  
**Status:** Production Ready

***

## System Architecture

Vappler is a distributed vulnerability management platform built on microservices architecture with Docker Compose orchestration.

```
┌─────────────────────────────────────────────────────────────────┐
│                         Vappler Platform                        │
└─────────────────────────────────────────────────────────────────┘
                                 │
                ┌────────────────┼────────────────┐
                │                │                │
         ┌──────▼──────┐  ┌──────▼──────┐  ┌──────▼──────┐
         │   Frontend  │  │  Flask API  │  │   Supabase  │
         │   (React)   │  │  (Python)   │  │ (Postgres)  │
         └─────────────┘  └─────────────┘  └─────────────┘
                                 │
                ┌────────────────┼────────────────┐
                │                │                │
         ┌──────▼──────┐  ┌──────▼─────┐  ┌───────▼──────┐
         │   Celery    │  │   Redis    │  │   Nmap       │
         │   Workers   │  │  (Broker)  │  │  Executor    │
         └─────────────┘  └────────────┘  └──────────────┘
                │
        ┌───────┼───────┐
        │       │       │
    ┌───▼───┐ ┌─▼──┐ ┌──▼─────────┐
    │ Scan  │ │Beat│ │Enrichment  │
    │Worker │ │    │ │  Worker    │
    └───────┘ └────┘ └────────────┘
```

***

## Component Overview

### Frontend (React/Vite)
- **Purpose:** User interface for vulnerability management
- **Port:** 4028 (dev), 5173 (Vite)
- **Tech Stack:** React, TailwindCSS, Recharts
- **Repository:** `vappler-frontend/`

### Backend API (Flask)
- **Purpose:** REST API for frontend and external integrations
- **Port:** 5001
- **Tech Stack:** Python 3.11, Flask, Gunicorn
- **Repository:** `vappler/` (root)
- **Key Files:**
  - `app.py` - Flask application entry point
  - `api.py` - API endpoints
  - `mapper.py` - Data transformation
  - `app/utils/secrets.py` - Secret management

### Database (Supabase/PostgreSQL)
- **Purpose:** Primary data store for scans, vulnerabilities, assets
- **Port:** 63322 (local)
- **Tech Stack:** PostgreSQL 15, Supabase, PostgREST
- **Key Features:**
  - Row-Level Security (RLS)
  - Real-time subscriptions
  - Edge Functions (Deno)
  - Materialized views for dashboards

### Message Broker (Redis)
- **Purpose:** Task queue for Celery workers
- **Port:** 6379 (internal only)
- **Tech Stack:** Redis 7 Alpine
- **Configuration:**
  - AOF persistence enabled
  - Internal network only (not exposed to host)
  - Health checks enabled

### Celery Workers
- **Purpose:** Asynchronous task processing
- **Queues:**
  - `celery` - General tasks
  - `scans` - Scan execution
  - `discovery` - Discovery scans
  - `enrichment` - CVE metadata enrichment
- **Tech Stack:** Celery 5.3, Python 3.11
- **Worker Types:**
  1. **Scan Worker** - Executes Nmap scans
  2. **Beat Scheduler** - Periodic tasks (KEV updates)
  3. **Enrichment Worker** - NVD API enrichment
  4. **Exploit Worker** - War Room verification tasks (Arsenal)

### Arsenal Engine (Python Framework)
- **Purpose:** Active exploitation verification framework
- **Location:** `scanner/arsenal/` package in worker container
- **Architecture:** 
  - Registry-based exploit module loading (`registry.py`)
  - Standardized `ExploitResult` interface
  - Safe execution sandbox with hard timeouts
  - **Supported Modules**: LFI, RCE, SQLi verification modules

### Nmap Executor (Go Sidecar)
- **Purpose:** Isolated privileged Nmap execution
- **Port:** 8081 (internal only)
- **Tech Stack:** Go 1.21, Nmap 7.93
- **Security:**
  - Only component with NET_RAW/NET_ADMIN capabilities
  - Token-based authentication
  - Rate limiting (4 concurrent scans max)
  - Timeout enforcement (120s max)

***

## Data Flow

### Scan Execution Flow

```
User (Frontend) → API (/api/scans POST)
                    ↓
                API creates scan record in Supabase
                    ↓
                API queues task to Celery (scans queue)
                    ↓
            Celery Worker receives task
                    ↓
        Worker requests Nmap execution from Executor
                    ↓
            Executor runs Nmap scan (privileged)
                    ↓
            Executor returns XML results to Worker
                    ↓
        Worker parses XML and extracts vulnerabilities
                    ↓
        Worker stores results in Supabase
                    ↓
        Worker triggers enrichment task (enrichment queue)
                    ↓
    Enrichment Worker fetches CVE metadata from NVD API
                    ↓
    Enrichment Worker updates vulnerabilities in Supabase
                    ↓
        Frontend receives real-time update via Supabase subscriptions
```

### KEV Enrichment Flow (Scheduled)

```
Beat Scheduler (every 6 hours)
                ↓
        Trigger KEV sync task
                ↓
    Enrichment Worker fetches CISA KEV catalog
                ↓
    Worker matches vulnerabilities to KEV entries
                ↓
    Worker updates is_kev flag in Supabase
                ↓
    Materialized views refreshed automatically
```

### War Room Verification Flow

```
User (Frontend) → API (/api/war-room/launch POST)
                    ↓
                API verifies safety/auth & creates pending execution
                    ↓
                API queues task (run_war_room_verification)
                    ↓
            Celery Scan Worker loads Exploit Module from Registry
                    ↓
            Worker executes exploit against Target IP
                    ↓
            Worker captures evidence & result
                    ↓
            Worker calls RPC confirm_exploit_success()
                    ↓
        Frontend receives Realtime update (compromised/failed)
```

***

## Security Architecture

### Secrets Management

**Dual-Source Strategy:**
- **Development:** `.env` file (gitignored)
- **Production:** Docker secrets mounted at `/run/secrets/`

**Secret Files:**
- `supabase_url.txt`
- `supabase_anon_key.txt`
- `supabase_service_key.txt`
- `worker_auth_secret.txt` (HMAC-SHA256)
- `nmap_executor_token.txt` (UUID)
- `nvd_api_key.txt` (optional)
- `flower_basic_auth.txt` (monitoring)
- `pgadmin_email.txt` (tools)
- `pgadmin_password.txt` (tools)

### Authentication & Authorization

**API → Supabase:**
- Uses Supabase service role key
- Bypasses RLS for backend operations

**Worker → API:**
- HMAC-SHA256 signature authentication
- Shared secret: `worker_auth_secret`
- Prevents unauthorized task finalization

**Worker → Nmap Executor:**
- Bearer token authentication
- Token: `nmap_executor_token` (UUID)
- Prevents unauthorized scan execution

**Frontend → API:**
- CORS enabled for localhost:4028, localhost:5173
- Production: Restricted to frontend domain

### Network Isolation

**Internal-Only Services:**
- Redis (no host port mapping)
- Nmap Executor (accessed via Docker network only)

**Localhost-Only Services:**
- pgAdmin (`127.0.0.1:5050`)
- Flower (`127.0.0.1:5555`)

**Publicly Accessible:**
- API (port 5001)
- Frontend (port 4028)

***

## Database Schema

### Core Tables

**scans**
- `id` (UUID, PK)
- `target` (TEXT) - Target host/IP
- `scan_type` (ENUM) - discovery, vulnerability, full
- `status` (ENUM) - pending, running, completed, failed
- `created_at` (TIMESTAMP)
- `completed_at` (TIMESTAMP)

**vulnerabilities**
- `id` (UUID, PK)
- `scan_id` (UUID, FK → scans)
- `cve_id` (TEXT) - CVE-2024-XXXXX
- `cvss_score` (NUMERIC) - 0.0 to 10.0
- `cvss_vector` (TEXT) - CVSS:3.1/AV:N/AC:L/...
- `severity` (ENUM) - critical, high, medium, low, info
- `is_kev` (BOOLEAN) - CISA Known Exploited Vulnerability
- `description` (TEXT)
- `solution` (TEXT)

**assets**
- `id` (UUID, PK)
- `scan_id` (UUID, FK → scans)
- `ip_address` (INET)
- `hostname` (TEXT)
- `os_family` (TEXT)
- `os_accuracy` (INTEGER)

**services**
- `id` (UUID, PK)
- `asset_id` (UUID, FK → assets)
- `port` (INTEGER)
- `protocol` (ENUM) - tcp, udp
- `service_name` (TEXT)
- `product` (TEXT)
- `version` (TEXT)

**ports**
- `id` (UUID, PK)
- `scan_id` (UUID, FK → scans)
- `asset_id` (UUID, FK → assets)
- `port_number` (INTEGER)
- `state` (ENUM) - open, closed, filtered

**system_audit_logs**
- `id` (UUID, PK)
- `event_type` (TEXT) - e.g., 'MIGRATION', 'SECURITY_POLICY_CHANGE'
- `description` (TEXT) - Detailed description of the event
- `executed_by` (TEXT) - Database role or user
- `executed_at` (TIMESTAMPTZ) - Timestamp of execution

**exploit_executions**
- `id` (UUID, PK)
- `workspace_id` (UUID, FK)
- `asset_id` (UUID, FK)
- `cve_id` (TEXT) - e.g. CVE-2025-68645
- `status` (ENUM) - pending, running, compromised, resistant, failed
- `evidence` (TEXT) - Proof of compromise (stdout/file content)
- `executed_by` (UUID, FK) - User ID
- `execution_time_ms` (INTEGER)


### Materialized Views

**mv_dashboard_summary** (Refreshed every 5 minutes)
- Total scans
- Total vulnerabilities
- Severity distribution
- KEV count

**mv_risk_trends** (Historical snapshot)
- Daily risk score aggregates
- Severity trends over time
- Asset growth

***

## Monitoring & Observability

### Health Checks

**API Health Endpoint:**
```bash
GET /health
Response: {"status": "healthy", "version": "1.0.0"}
```

**Nmap Executor Health:**
```bash
GET http://nmap-executor:8081/health
Response: {"status": "ok"}
```

**Redis Health:**
```bash
docker exec vappler-redis redis-cli ping
Response: PONG
```

### Monitoring Tools

**Flower (Celery Monitoring)**
- URL: `http://localhost:5555`
- Features: Task monitoring, worker status, task history
- Auth: Basic auth from `flower_basic_auth.txt`

**pgAdmin (Database Management)**
- URL: `http://localhost:5050`
- Features: Query editor, table viewer, performance stats
- Auth: Email/password from secrets

### Logging

**Log Levels:**
- **Development:** DEBUG
- **Staging:** INFO
- **Production:** WARN

**Log Locations:**
- Docker logs: `docker logs <container>`
- Celery logs: `docker logs vappler-worker`
- API logs: `docker logs vappler-api`

***

## Performance Characteristics

### Capacity

- **Concurrent scans:** 4 (nmap-executor limit)
- **Worker concurrency:** 4 (default Celery)
- **Enrichment concurrency:** 2 (NVD rate limits)
- **API requests/sec:** ~100 (Flask + Gunicorn)

### Latency

- **API response time:** <100ms (avg)
- **Discovery scan:** 30-60s (depends on target)
- **Vulnerability scan:** 2-5 minutes (depends on target)
- **Enrichment:** 1-2s per CVE (NVD API)

### Resource Usage

- **API:** 256MB RAM, 0.5 CPU
- **Worker:** 512MB RAM, 1.0 CPU
- **Redis:** 128MB RAM, 0.1 CPU
- **Nmap Executor:** 512MB RAM, 1.0 CPU

***

## Deployment Topology

### Development
```
Laptop/Workstation
├── Docker Compose (all services)
├── Local Supabase (port 63321)
└── secrets/ directory
```

### Staging
```
Staging Server (AWS EC2)
├── Docker Compose (all services)
├── Supabase Cloud (staging project)
└── secrets/ directory (populated from AWS Secrets Manager)
```

### Production
```
Production Cluster (AWS ECS/EKS)
├── API (3 replicas, load balanced)
├── Workers (5 replicas, autoscaling)
├── Redis (ElastiCache)
├── Supabase Cloud (production project)
└── Secrets from AWS Secrets Manager
```

***

## Technology Stack Summary

| Component | Technology | Version |
|-----------|------------|---------|
| **Backend** | Python Flask | 3.11 / 2.3.0 |
| **Frontend** | React Vite | 18.2 / 4.3.0 |
| **Database** | PostgreSQL (Supabase) | 15 |
| **Task Queue** | Celery | 5.3.0 |
| **Message Broker** | Redis | 7 Alpine |
| **Scanner** | Nmap | 7.93 |
| **Executor** | Go | 1.21 |
| **Container** | Docker | 20.10+ |
| **Orchestration** | Docker Compose | 2.0+ |

***

## Related Documentation

- [Deployment Guide](deployment.md)
- [Environment Configuration](environment-configuration.md)
- [API Reference](api-reference.md) (TODO)
- [Troubleshooting](troubleshooting.md)

