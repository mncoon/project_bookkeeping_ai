# Phase 1: Foundation - Tools and Software Checklist

**Version:** 1.0
**Date:** January 2026
**Duration:** 6 weeks
**Focus:** Infrastructure, basic document processing, Odoo module scaffold

---

## Quick Reference

| Category | Estimated Setup Time | Priority |
|----------|---------------------|----------|
| Development Environment | 2-4 hours | Week 1 |
| Infrastructure & Containers | 4-8 hours | Week 1 |
| Backend Services | 2-4 hours | Week 1-2 |
| Database & Storage | 2-4 hours | Week 1 |
| Document Processing | 1-2 hours | Week 3-5 |
| API & Authentication | 2-4 hours | Week 2 |
| Odoo Development | 4-8 hours | Week 1, 6 |
| Monitoring & Logging | 2-4 hours | Week 2 |
| CI/CD & Version Control | 2-4 hours | Week 1 |
| External Services | 1-2 hours | Week 1 |

---

## 1. Development Environment

### IDEs and Editors

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **VS Code** | Latest | Primary IDE for Python/FastAPI development | Direct download or `brew install --cask visual-studio-code` | Free |
| **PyCharm Professional** | 2024.x+ | Alternative IDE with better Odoo support | JetBrains Toolbox or direct download | Paid ($199/year) or Free (Community) |

**VS Code Required Extensions:**
- Python (Microsoft)
- Pylance (Microsoft)
- Docker (Microsoft)
- GitLens
- REST Client or Thunder Client
- XML Tools
- PostgreSQL (ckolkman)

### Python Setup

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Python** | 3.11+ (3.11.x recommended) | Runtime for FastAPI and Odoo | `brew install python@3.11` or pyenv | Free |
| **pyenv** | Latest | Python version management | `brew install pyenv` | Free |
| **Poetry** | 1.7+ | Dependency management, virtual environments | `curl -sSL https://install.python-poetry.org \| python3 -` | Free |
| **pip** | Latest | Package installation (Poetry primary) | Bundled with Python | Free |

**Verification Commands:**
```bash
python3 --version  # Should show 3.11.x
poetry --version   # Should show 1.7+
```

### Local Development Tools

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Homebrew** | Latest | macOS package manager | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` | Free |
| **Git** | 2.40+ | Version control | `brew install git` | Free |
| **curl** | Latest | API testing | Pre-installed on macOS | Free |
| **jq** | Latest | JSON processing in terminal | `brew install jq` | Free |
| **HTTPie** | Latest | Human-friendly HTTP client | `brew install httpie` | Free |
| **direnv** | Latest | Environment variable management | `brew install direnv` | Free |

---

## 2. Infrastructure & Containers

### Container Runtime

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Docker Desktop** | 4.25+ | Container runtime, Docker Compose | `brew install --cask docker` | Free (personal) / Paid (business >250 employees) |
| **Docker Compose** | V2 (included in Desktop) | Multi-container orchestration | Included with Docker Desktop | Free |
| **Colima** | Latest | Alternative to Docker Desktop (optional) | `brew install colima` | Free |

**Docker Desktop Configuration (Recommended):**
- Memory: 8GB minimum
- CPUs: 4+
- Disk: 60GB+
- Enable Kubernetes (optional for Phase 1)

### Container Images (Pull During Setup)

| Image | Tag | Purpose in Phase 1 | Pull Command |
|-------|-----|-------------------|--------------|
| `python` | 3.11-slim | Base image for services | `docker pull python:3.11-slim` |
| `postgres` | 15-alpine | Database | `docker pull postgres:15-alpine` |
| `redis` | 7-alpine | Cache and task broker | `docker pull redis:7-alpine` |
| `minio/minio` | latest | S3-compatible storage | `docker pull minio/minio` |
| `traefik` | v2.10 | API Gateway | `docker pull traefik:v2.10` |

### Network Tools

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Postman** | Latest | API testing, collection management | `brew install --cask postman` | Free (basic) / Paid (teams) |
| **Bruno** | Latest | Open-source Postman alternative | `brew install --cask bruno` | Free |
| **ngrok** | Latest | Expose local services for webhook testing | `brew install ngrok` | Free (limited) / Paid |

---

## 3. Backend Services (Python Packages)

### Core Framework

| Package | Version | Purpose in Phase 1 | Installation | Cost |
|---------|---------|-------------------|--------------|------|
| **fastapi** | 0.109+ | Web framework | `poetry add fastapi` | Free |
| **uvicorn[standard]** | 0.27+ | ASGI server | `poetry add "uvicorn[standard]"` | Free |
| **pydantic** | 2.5+ | Data validation, settings | `poetry add pydantic` | Free |
| **pydantic-settings** | 2.1+ | Environment configuration | `poetry add pydantic-settings` | Free |

### Async & HTTP

| Package | Version | Purpose in Phase 1 | Installation | Cost |
|---------|---------|-------------------|--------------|------|
| **httpx** | 0.26+ | Async HTTP client | `poetry add httpx` | Free |
| **aiofiles** | 23.2+ | Async file operations | `poetry add aiofiles` | Free |

### Task Queue

| Package | Version | Purpose in Phase 1 | Installation | Cost |
|---------|---------|-------------------|--------------|------|
| **celery** | 5.3+ | Async task processing | `poetry add celery` | Free |
| **redis** | 5.0+ | Redis client (Celery broker) | `poetry add redis` | Free |
| **flower** | 2.0+ | Celery monitoring UI | `poetry add flower` | Free |

### Database

| Package | Version | Purpose in Phase 1 | Installation | Cost |
|---------|---------|-------------------|--------------|------|
| **sqlalchemy** | 2.0+ | ORM, database toolkit | `poetry add sqlalchemy` | Free |
| **asyncpg** | 0.29+ | Async PostgreSQL driver | `poetry add asyncpg` | Free |
| **alembic** | 1.13+ | Database migrations | `poetry add alembic` | Free |
| **psycopg2-binary** | 2.9+ | Sync PostgreSQL driver | `poetry add psycopg2-binary` | Free |

### Object Storage

| Package | Version | Purpose in Phase 1 | Installation | Cost |
|---------|---------|-------------------|--------------|------|
| **boto3** | 1.34+ | S3/MinIO client | `poetry add boto3` | Free |
| **aioboto3** | 12.0+ | Async S3 client | `poetry add aioboto3` | Free |

### Security

| Package | Version | Purpose in Phase 1 | Installation | Cost |
|---------|---------|-------------------|--------------|------|
| **python-jose[cryptography]** | 3.3+ | JWT handling | `poetry add "python-jose[cryptography]"` | Free |
| **passlib[bcrypt]** | 1.7+ | Password hashing | `poetry add "passlib[bcrypt]"` | Free |
| **python-multipart** | 0.0.6+ | Form data parsing | `poetry add python-multipart` | Free |

### Development & Testing

| Package | Version | Purpose in Phase 1 | Installation | Cost |
|---------|---------|-------------------|--------------|------|
| **pytest** | 8.0+ | Testing framework | `poetry add --group dev pytest` | Free |
| **pytest-asyncio** | 0.23+ | Async test support | `poetry add --group dev pytest-asyncio` | Free |
| **pytest-cov** | 4.1+ | Coverage reporting | `poetry add --group dev pytest-cov` | Free |
| **httpx** | 0.26+ | Test client for FastAPI | Already in main deps | Free |
| **ruff** | 0.1+ | Linting and formatting | `poetry add --group dev ruff` | Free |
| **mypy** | 1.8+ | Static type checking | `poetry add --group dev mypy` | Free |
| **pre-commit** | 3.6+ | Git hooks management | `poetry add --group dev pre-commit` | Free |

---

## 4. Database & Storage

### PostgreSQL

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **PostgreSQL** | 15+ | Primary database (via Docker) | Docker image (see Section 2) | Free |
| **pgAdmin 4** | Latest | Database administration GUI | `brew install --cask pgadmin4` | Free |
| **DBeaver** | Latest | Universal database tool (alternative) | `brew install --cask dbeaver-community` | Free |

**Database Configuration (docker-compose.yml):**
```yaml
postgres:
  image: postgres:15-alpine
  environment:
    POSTGRES_USER: bookkeeping_ai
    POSTGRES_PASSWORD: dev_password_change_me
    POSTGRES_DB: bookkeeping_ai
  ports:
    - "5432:5432"
  volumes:
    - postgres_data:/var/lib/postgresql/data
```

### Redis

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Redis** | 7+ | Cache, Celery broker (via Docker) | Docker image (see Section 2) | Free |
| **RedisInsight** | Latest | Redis GUI | `brew install --cask redisinsight` | Free |
| **redis-cli** | Latest | Command-line client | `brew install redis` (includes CLI) | Free |

**Redis Configuration (docker-compose.yml):**
```yaml
redis:
  image: redis:7-alpine
  ports:
    - "6379:6379"
  volumes:
    - redis_data:/data
```

### MinIO (S3-Compatible Storage)

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **MinIO** | Latest | Document storage (via Docker) | Docker image (see Section 2) | Free |
| **MinIO Client (mc)** | Latest | CLI for MinIO | `brew install minio/stable/mc` | Free |

**MinIO Configuration (docker-compose.yml):**
```yaml
minio:
  image: minio/minio
  command: server /data --console-address ":9001"
  environment:
    MINIO_ROOT_USER: minioadmin
    MINIO_ROOT_PASSWORD: minioadmin
  ports:
    - "9000:9000"
    - "9001:9001"
  volumes:
    - minio_data:/data
```

---

## 5. Document Processing

### PDF Processing

| Package | Version | Purpose in Phase 1 | Installation | Cost |
|---------|---------|-------------------|--------------|------|
| **PyMuPDF (fitz)** | 1.23+ | PDF text extraction, rendering | `poetry add pymupdf` | Free (AGPL) |
| **pdfplumber** | 0.10+ | Table extraction from PDFs | `poetry add pdfplumber` | Free |
| **pdf2image** | 1.17+ | PDF to image conversion (for OCR) | `poetry add pdf2image` | Free |
| **Pillow** | 10.2+ | Image preprocessing | `poetry add pillow` | Free |

**System Dependency (for pdf2image):**
```bash
brew install poppler  # Required for pdf2image
```

### XML Processing

| Package | Version | Purpose in Phase 1 | Installation | Cost |
|---------|---------|-------------------|--------------|------|
| **lxml** | 5.1+ | XML/XPath parsing | `poetry add lxml` | Free |
| **defusedxml** | 0.7+ | Safe XML parsing (prevents XXE) | `poetry add defusedxml` | Free |
| **xmltodict** | 0.13+ | XML to dict conversion | `poetry add xmltodict` | Free |

### OCR Integration (Azure Document Intelligence)

| Package | Version | Purpose in Phase 1 | Installation | Cost |
|---------|---------|-------------------|--------------|------|
| **azure-ai-documentintelligence** | 1.0+ | Azure DI client (new SDK) | `poetry add azure-ai-documentintelligence` | Free (SDK) |
| **azure-core** | 1.29+ | Azure core library | Installed as dependency | Free |

**Alternative OCR (if Azure not preferred):**

| Package | Version | Purpose | Installation | Cost |
|---------|---------|---------|--------------|------|
| **boto3** | 1.34+ | AWS Textract client | Already in deps | Free (SDK) |
| **pytesseract** | 0.3+ | Open-source OCR (fallback) | `poetry add pytesseract` | Free |

**Tesseract System Dependency (optional fallback):**
```bash
brew install tesseract tesseract-lang  # Includes German language pack
```

### ZUGFeRD/XRechnung Schemas

| Resource | Purpose in Phase 1 | Source | Cost |
|----------|-------------------|--------|------|
| **ZUGFeRD 2.1 XSD** | Schema validation | https://www.ferd-net.de/standards/zugferd-2.1/zugferd-2.1.html | Free |
| **XRechnung XSD** | Schema validation | https://xeinkauf.de/xrechnung/ | Free |
| **EN 16931 Schematron** | Business rule validation | CEN TC 434 | Free |

---

## 6. API & Authentication

### API Gateway (Traefik)

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Traefik** | v2.10+ | Routing, rate limiting, TLS | Docker image (see Section 2) | Free |

**Traefik Configuration (docker-compose.yml):**
```yaml
traefik:
  image: traefik:v2.10
  command:
    - "--api.insecure=true"
    - "--providers.docker=true"
    - "--entrypoints.web.address=:80"
  ports:
    - "80:80"
    - "8080:8080"  # Dashboard
  volumes:
    - "/var/run/docker.sock:/var/run/docker.sock:ro"
```

**Alternative: Kong**

| Tool | Version | Purpose | Installation | Cost |
|------|---------|---------|--------------|------|
| **Kong Gateway** | 3.5+ | Enterprise-grade API gateway | Docker image `kong:3.5` | Free (OSS) / Paid (Enterprise) |
| **Konga** | Latest | Kong admin UI | Docker image `pantsel/konga` | Free |

### Authentication Libraries (in Python packages - Section 3)

Already covered:
- `python-jose[cryptography]` - JWT handling
- `passlib[bcrypt]` - Password hashing

### API Documentation

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Swagger UI** | Auto-generated | API documentation | Built into FastAPI at `/docs` | Free |
| **ReDoc** | Auto-generated | Alternative API docs | Built into FastAPI at `/redoc` | Free |
| **Stoplight Studio** | Latest | OpenAPI editor (optional) | `brew install --cask stoplight-studio` | Free |

---

## 7. Odoo Development

### Odoo Installation

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Odoo V19** | 19.0 | Target ERP system | Docker or source install | Free (Community) |
| **PostgreSQL** | 15+ | Odoo database | Shared with AI service or separate | Free |

**Odoo Docker Setup:**
```yaml
odoo:
  image: odoo:19.0
  depends_on:
    - odoo-db
  ports:
    - "8069:8069"
  volumes:
    - odoo_data:/var/lib/odoo
    - ./addons:/mnt/extra-addons
  environment:
    - HOST=odoo-db
    - USER=odoo
    - PASSWORD=odoo

odoo-db:
  image: postgres:15-alpine
  environment:
    - POSTGRES_USER=odoo
    - POSTGRES_PASSWORD=odoo
    - POSTGRES_DB=postgres
  volumes:
    - odoo_pgdata:/var/lib/postgresql/data
```

**Alternative: Source Installation (for development):**
```bash
# Clone Odoo 19
git clone https://github.com/odoo/odoo.git --depth 1 --branch 19.0 ~/odoo-19

# Install Python dependencies
cd ~/odoo-19
pip install -r requirements.txt

# Run Odoo
./odoo-bin -c odoo.conf
```

### Odoo Development Tools

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Odoo Debug Mode** | Built-in | Enable developer features | Activate via Settings | Free |
| **Odoo Shell** | Built-in | Interactive Python shell with Odoo ORM | `./odoo-bin shell -d <database>` | Free |
| **Odoo Scaffold** | Built-in | Generate module skeleton | `./odoo-bin scaffold <module_name> /path/to/addons` | Free |

### Odoo VS Code Extensions

| Extension | Publisher | Purpose | Cost |
|-----------|-----------|---------|------|
| **Odoo** | trinhanhngoc | Odoo development support | Free |
| **Odoo Snippets** | mstuttgart | Code snippets for Odoo | Free |
| **XML Tools** | Josh Johnson | XML editing for views | Free |

### Odoo Python Dependencies (for module development)

| Package | Version | Purpose in Phase 1 | Installation | Cost |
|---------|---------|-------------------|--------------|------|
| **requests** | 2.31+ | HTTP client for IAP calls | Standard Odoo dependency | Free |
| **werkzeug** | 2.0+ | WSGI utilities | Standard Odoo dependency | Free |

---

## 8. Monitoring & Logging

### Metrics

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Prometheus** | 2.48+ | Metrics collection | Docker image `prom/prometheus` | Free |
| **Grafana** | 10.2+ | Dashboards and visualization | Docker image `grafana/grafana` | Free |

**Prometheus Configuration (prometheus.yml):**
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'fastapi'
    static_configs:
      - targets: ['document-service:8000']
  - job_name: 'traefik'
    static_configs:
      - targets: ['traefik:8080']
```

### Logging

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Loki** | 2.9+ | Log aggregation | Docker image `grafana/loki` | Free |
| **Promtail** | 2.9+ | Log shipping to Loki | Docker image `grafana/promtail` | Free |

**Alternative: ELK Stack**

| Tool | Version | Purpose | Installation | Cost |
|------|---------|---------|--------------|------|
| **Elasticsearch** | 8.11+ | Log storage/search | Docker image | Free (basic) |
| **Logstash** | 8.11+ | Log processing | Docker image | Free |
| **Kibana** | 8.11+ | Log visualization | Docker image | Free |

### Python Logging Libraries

| Package | Version | Purpose in Phase 1 | Installation | Cost |
|---------|---------|-------------------|--------------|------|
| **structlog** | 24.1+ | Structured logging | `poetry add structlog` | Free |
| **python-json-logger** | 2.0+ | JSON log formatting | `poetry add python-json-logger` | Free |
| **prometheus-client** | 0.19+ | Expose Prometheus metrics | `poetry add prometheus-client` | Free |
| **prometheus-fastapi-instrumentator** | 6.1+ | FastAPI metrics middleware | `poetry add prometheus-fastapi-instrumentator` | Free |

### Application Performance Monitoring (APM)

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Sentry** | Latest | Error tracking | `poetry add sentry-sdk[fastapi]` | Free (5K events/mo) / Paid |
| **OpenTelemetry** | 1.22+ | Distributed tracing (optional Phase 1) | `poetry add opentelemetry-api opentelemetry-sdk` | Free |

---

## 9. CI/CD & Version Control

### Version Control

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **Git** | 2.40+ | Source control | `brew install git` | Free |
| **GitHub** | N/A | Repository hosting, CI/CD | Web service | Free (public) / Paid (teams) |
| **GitLab** | N/A | Alternative repository hosting | Web service or self-hosted | Free / Paid |

### CI/CD Pipeline

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **GitHub Actions** | N/A | CI/CD automation | Built into GitHub | Free (2000 min/mo) |
| **GitLab CI** | N/A | Alternative CI/CD | Built into GitLab | Free / Paid |

**GitHub Actions Workflow (.github/workflows/ci.yml):**
```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
      redis:
        image: redis:7
        ports:
          - 6379:6379

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - name: Install Poetry
        run: pip install poetry
      - name: Install dependencies
        run: poetry install
      - name: Run linting
        run: poetry run ruff check .
      - name: Run tests
        run: poetry run pytest --cov
```

### Container Registry

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **GitHub Container Registry** | N/A | Docker image hosting | Built into GitHub | Free (public) / Paid |
| **Docker Hub** | N/A | Alternative registry | Web service | Free (1 private repo) / Paid |

### Code Quality

| Tool | Version | Purpose in Phase 1 | Installation | Cost |
|------|---------|-------------------|--------------|------|
| **SonarQube** | Community | Code quality analysis (optional) | Docker or cloud | Free (Community) |
| **CodeClimate** | N/A | Code quality (alternative) | Web service | Free (OSS) / Paid |

---

## 10. External Services & Accounts

### Required Accounts (Create Before Week 1)

| Service | Purpose in Phase 1 | Signup URL | Cost |
|---------|-------------------|------------|------|
| **Anthropic (Claude API)** | LLM for complex predictions (Phase 2, but set up now) | https://console.anthropic.com | Pay-per-use (~$0.01-0.03/1K tokens) |
| **Azure (Document Intelligence)** | OCR for scanned invoices | https://portal.azure.com | Pay-per-use (~$1.50/1000 pages) |
| **GitHub** | Repository, CI/CD | https://github.com | Free / Paid |

### Optional Accounts (Nice to Have)

| Service | Purpose | Signup URL | Cost |
|---------|---------|------------|------|
| **AWS (Textract)** | Alternative OCR | https://aws.amazon.com | Pay-per-use |
| **OpenAI** | Embeddings (alternative to Claude) | https://platform.openai.com | Pay-per-use |
| **Sentry** | Error tracking | https://sentry.io | Free tier available |
| **ngrok** | Webhook testing | https://ngrok.com | Free tier available |

### API Keys to Obtain

| Key | Service | Environment Variable | When Needed |
|-----|---------|---------------------|-------------|
| Claude API Key | Anthropic | `ANTHROPIC_API_KEY` | Phase 2 (get early) |
| Azure DI Key | Azure | `AZURE_DI_KEY` | Week 4 |
| Azure DI Endpoint | Azure | `AZURE_DI_ENDPOINT` | Week 4 |

---

## Complete Docker Compose File (Phase 1)

Save as `docker-compose.yml` in project root:

```yaml
version: '3.8'

services:
  # AI Service
  document-service:
    build:
      context: ./services/document
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://bookkeeping_ai:dev_password@postgres:5432/bookkeeping_ai
      - REDIS_URL=redis://redis:6379/0
      - MINIO_ENDPOINT=minio:9000
      - MINIO_ACCESS_KEY=minioadmin
      - MINIO_SECRET_KEY=minioadmin
    depends_on:
      - postgres
      - redis
      - minio
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.document.rule=PathPrefix(`/api/v1/documents`)"

  # Celery Worker
  celery-worker:
    build:
      context: ./services/document
      dockerfile: Dockerfile
    command: celery -A app.tasks worker --loglevel=info
    environment:
      - DATABASE_URL=postgresql://bookkeeping_ai:dev_password@postgres:5432/bookkeeping_ai
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - postgres
      - redis

  # API Gateway
  traefik:
    image: traefik:v2.10
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--entrypoints.web.address=:80"
    ports:
      - "80:80"
      - "8080:8080"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"

  # Database
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: bookkeeping_ai
      POSTGRES_PASSWORD: dev_password
      POSTGRES_DB: bookkeeping_ai
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  # Cache & Queue Broker
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  # Object Storage
  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio_data:/data

  # Odoo (Development)
  odoo:
    image: odoo:19.0
    depends_on:
      - odoo-db
    ports:
      - "8069:8069"
    volumes:
      - odoo_data:/var/lib/odoo
      - ./odoo-addons:/mnt/extra-addons
    environment:
      - HOST=odoo-db
      - USER=odoo
      - PASSWORD=odoo

  odoo-db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: odoo
      POSTGRES_PASSWORD: odoo
      POSTGRES_DB: postgres
    volumes:
      - odoo_pgdata:/var/lib/postgresql/data

  # Monitoring
  prometheus:
    image: prom/prometheus:v2.48.0
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus

  grafana:
    image: grafana/grafana:10.2.0
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana

  # Logging
  loki:
    image: grafana/loki:2.9.0
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/local-config.yaml

  # Celery Monitoring
  flower:
    image: mher/flower:2.0
    command: celery --broker=redis://redis:6379/0 flower
    ports:
      - "5555:5555"
    depends_on:
      - redis

volumes:
  postgres_data:
  redis_data:
  minio_data:
  odoo_data:
  odoo_pgdata:
  prometheus_data:
  grafana_data:
```

---

## Setup Checklist

### Week 0: Pre-Project Setup

- [ ] **Development Environment**
  - [ ] Install Homebrew
  - [ ] Install Python 3.11 via pyenv
  - [ ] Install Poetry
  - [ ] Install VS Code with extensions
  - [ ] Install Docker Desktop
  - [ ] Install Git and configure credentials

- [ ] **External Accounts**
  - [ ] Create GitHub organization/repository
  - [ ] Sign up for Azure account
  - [ ] Request Azure Document Intelligence access
  - [ ] Sign up for Anthropic Claude API (optional, for Phase 2)

- [ ] **Repository Setup**
  - [ ] Clone repository
  - [ ] Run `poetry install`
  - [ ] Configure pre-commit hooks
  - [ ] Verify `docker compose up` works

### Week 1: Sprint 0 Verification

- [ ] `docker compose up -d` starts all services
- [ ] FastAPI docs accessible at `http://localhost:8000/docs`
- [ ] Traefik dashboard at `http://localhost:8080`
- [ ] Odoo accessible at `http://localhost:8069`
- [ ] PostgreSQL accessible via pgAdmin
- [ ] MinIO console at `http://localhost:9001`
- [ ] Grafana at `http://localhost:3000`
- [ ] First API call from Odoo to FastAPI service successful

---

## Cost Summary (Monthly Estimates)

### Development Phase (Phase 1)

| Category | Tool/Service | Monthly Cost |
|----------|--------------|--------------|
| IDE | VS Code | Free |
| Infrastructure | Docker Desktop (local) | Free |
| Azure DI | ~100 test documents | ~$5 |
| GitHub | Free tier | Free |
| **Total** | | **~$5/month** |

### MVP/Pilot Phase (Post Phase 1)

| Category | Tool/Service | Monthly Cost |
|----------|--------------|--------------|
| Cloud Infrastructure | VMs, managed DB | ~$300 |
| Azure DI | 1000 documents | ~$150 |
| Claude API | ~100K tokens | ~$50-100 |
| **Total** | | **~$500-550/month** |

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01 | AI Project Manager | Initial tools list for Phase 1 |

---

*This document serves as the definitive checklist for Phase 1 setup. Update as tools are added or versions change.*
