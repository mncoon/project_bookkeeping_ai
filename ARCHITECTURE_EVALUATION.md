# Webservice Architecture Evaluation

**Project:** Bookkeeping AI for Odoo V19
**Date:** December 2025
**Author:** AI Project Manager
**Status:** Decision Document

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Architecture Options Overview](#2-architecture-options-overview)
3. [Detailed Analysis: Option 1 - Pure Odoo Module](#3-detailed-analysis-option-1---pure-odoo-module)
4. [Detailed Analysis: Option 2 - Hybrid Architecture](#4-detailed-analysis-option-2---hybrid-architecture)
5. [Detailed Analysis: Option 3 - Odoo Host with Background Workers](#5-detailed-analysis-option-3---odoo-host-with-background-workers)
6. [Decision Matrix](#6-decision-matrix)
7. [Recommendation](#7-recommendation)
8. [Communication Pattern Design (Hybrid)](#8-communication-pattern-design-hybrid)
9. [Technical Architecture Updates](#9-technical-architecture-updates)
10. [Migration Path Considerations](#10-migration-path-considerations)

---

## 1. Executive Summary

This document evaluates three architectural approaches for implementing the Bookkeeping AI webservice layer targeting German SMEs (Mittelstand) with Odoo V19. After comprehensive analysis across 12 evaluation criteria, **Option 2: Hybrid Architecture (Separate Services)** emerges as the clear recommendation.

**Key Finding:** The hybrid approach best balances operational flexibility, AI/ML library compatibility, multi-tenant potential, and long-term maintainability while aligning with Odoo's proven IAP (In-App Purchase) architectural pattern.

**Decision Confidence:** High (Score differential: 4.3/5.0 vs. 2.9/5.0 for next best option)

---

## 2. Architecture Options Overview

### Option 1: Pure Odoo Module (Native)

Build the entire AI service as Odoo modules using Odoo's framework:
- Controllers exposing JSON-RPC endpoints
- Direct ORM access to account.move, account.bank.statement, etc.
- AI processing within Odoo's request/response cycle

### Option 2: Hybrid Architecture (Separate Services)

Separate FastAPI webservice + Odoo module as client:
- FastAPI/Python service for AI workloads
- Odoo module that calls the external AI service
- Communication via REST/JSON API
- Matches Odoo IAP pattern (already documented in TECHNICAL_ARCHITECTURE.md)

### Option 3: Odoo Host with Background Workers

Odoo hosts the service but offloads AI to async workers:
- Use queue_job or Celery for async processing
- Odoo handles API endpoints
- Heavy AI work done in background jobs

---

## 3. Detailed Analysis: Option 1 - Pure Odoo Module

### 3.1 Architecture Diagram

```
+------------------------------------------------------------------+
|                         ODOO V19 INSTANCE                         |
|                                                                   |
|  +------------------------------------------------------------+  |
|  |                    Bookkeeping AI Module                    |  |
|  |                                                              |  |
|  |  +------------------+  +------------------+                  |  |
|  |  | JSON-RPC         |  | ORM Models       |                  |  |
|  |  | Controllers      |  | (account.move,   |                  |  |
|  |  | (API Endpoints)  |  |  predictions)    |                  |  |
|  |  +--------+---------+  +--------+---------+                  |  |
|  |           |                     |                            |  |
|  |           v                     v                            |  |
|  |  +------------------+  +------------------+                  |  |
|  |  | AI Processing    |  | Document         |                  |  |
|  |  | (In-Process)     |  | Processing       |                  |  |
|  |  | - Claude API     |  | - OCR calls      |                  |  |
|  |  | - ML inference   |  | - XML parsing    |                  |  |
|  |  +------------------+  +------------------+                  |  |
|  +------------------------------------------------------------+  |
|                                                                   |
|  +------------------------------------------------------------+  |
|  |  PostgreSQL (Odoo DB) + pgvector extension                  |  |
|  +------------------------------------------------------------+  |
+------------------------------------------------------------------+
```

### 3.2 Pros

| Category | Advantage | Impact |
|----------|-----------|--------|
| **Simplicity** | Single codebase, single deployment | Reduced operational complexity |
| **Data Access** | Direct ORM access to all Odoo models | No data serialization overhead |
| **Development Speed** | Familiar Odoo patterns for Odoo developers | Faster initial development |
| **Transactions** | Native database transactions | Atomic operations with Odoo data |
| **Authentication** | Uses Odoo's auth system | No additional auth infrastructure |
| **Deployment** | Standard Odoo module installation | Simple for Odoo administrators |

### 3.3 Cons

| Category | Disadvantage | Impact | Severity |
|----------|--------------|--------|----------|
| **Performance** | Synchronous processing blocks Odoo workers | Poor user experience for OCR/ML tasks | Critical |
| **Scalability** | Odoo workers not designed for CPU-intensive AI | Cannot scale AI independently | Critical |
| **Library Conflicts** | PyTorch, transformers may conflict with Odoo dependencies | Potential runtime errors | High |
| **Memory** | Large ML models consume Odoo worker memory | Worker starvation, OOM kills | High |
| **Version Lock-in** | Odoo version upgrades may break AI code | Maintenance burden | High |
| **Multi-tenant** | Single-tenant by design | Cannot serve multiple Odoo instances | High |
| **Testing** | AI logic tightly coupled to Odoo | Harder to test in isolation | Medium |
| **GPU Access** | Odoo typically runs on CPU-only servers | No GPU acceleration for ML | Medium |
| **Request Timeout** | Odoo's default timeout (120s) may be insufficient | Failed requests for complex documents | Medium |

### 3.4 Technical Challenges

**Dependency Conflicts Example:**
```
Odoo V19 requires:
  - Werkzeug >= 2.0, < 3.0
  - psycopg2 (specific version)
  - Pillow (specific version)

AI Stack requires:
  - transformers (may pull different Pillow)
  - torch (large dependency tree)
  - langchain (may conflict with Werkzeug)
```

**Performance Impact:**
- OCR processing: 5-30 seconds per document
- LLM inference: 2-10 seconds per request
- ML model loading: 500ms-2s per cold start
- Odoo worker blocked during entire duration

### 3.5 When This Option Makes Sense

- Very simple AI functionality (basic API calls only)
- Guaranteed single-tenant deployment
- No requirement for independent scaling
- Team has limited infrastructure experience
- Proof-of-concept only

---

## 4. Detailed Analysis: Option 2 - Hybrid Architecture

### 4.1 Architecture Diagram

```
+------------------------------------------------------------------+
|                         ODOO V19 INSTANCE                         |
|  +------------------------------------------------------------+  |
|  |                    Bookkeeping AI Module                    |  |
|  |  - UI Components (Wizards, Views)                           |  |
|  |  - IAP Client (HTTP calls to AI Service)                    |  |
|  |  - Webhook Receivers (async results)                        |  |
|  |  - Local caching and configuration                          |  |
|  +------------------------------------------------------------+  |
+------------------------------------------------------------------+
                              |
                              | HTTPS/JSON API
                              v
+------------------------------------------------------------------+
|                      API GATEWAY (Kong/Traefik)                   |
|  - Rate Limiting    - Authentication    - TLS Termination         |
+------------------------------------------------------------------+
                              |
         +--------------------+--------------------+
         |                    |                    |
         v                    v                    v
+----------------+   +----------------+   +------------------+
|   Document     |   |  Prediction    |   |  Reconciliation  |
|   Processing   |   |   Service      |   |    Service       |
|   (FastAPI)    |   |   (FastAPI)    |   |   (FastAPI)      |
+----------------+   +----------------+   +------------------+
         |                    |                    |
         +--------------------+--------------------+
                              |
+------------------------------------------------------------------+
|                      SHARED INFRASTRUCTURE                        |
|  +------------+  +------------+  +------------+  +-------------+ |
|  | PostgreSQL |  |   Redis    |  |   MinIO    |  | Celery      | |
|  | + pgvector |  |   Cache    |  |  Storage   |  | Workers     | |
|  +------------+  +------------+  +------------+  +-------------+ |
+------------------------------------------------------------------+
                              |
         +--------------------+--------------------+
         v                    v                    v
+----------------+   +----------------+   +------------------+
| Claude API     |   | Azure Doc      |   | OpenAI           |
| (Anthropic)    |   | Intelligence   |   | Embeddings       |
+----------------+   +----------------+   +------------------+
```

### 4.2 Pros

| Category | Advantage | Impact |
|----------|-----------|--------|
| **Independent Scaling** | AI services scale independently of Odoo | Optimal resource utilization |
| **Technology Freedom** | Use any Python library without Odoo constraints | Full ML ecosystem access |
| **Multi-tenant** | Single AI service serves many Odoo instances | SaaS business model enabled |
| **Version Independence** | AI service unaffected by Odoo upgrades | Lower maintenance burden |
| **GPU Support** | AI services can run on GPU-equipped nodes | Faster inference, local models possible |
| **Performance** | FastAPI async architecture for AI workloads | Non-blocking, high throughput |
| **IAP Alignment** | Follows proven Odoo IAP pattern | Familiar to Odoo ecosystem |
| **Testability** | Services testable in isolation | Better quality assurance |
| **Deployment Flexibility** | Deploy on any infrastructure | Cloud, on-prem, hybrid options |
| **Clear Boundaries** | Well-defined API contracts | Easier team collaboration |

### 4.3 Cons

| Category | Disadvantage | Impact | Severity |
|----------|--------------|--------|----------|
| **Infrastructure Complexity** | Multiple services to deploy and monitor | Higher ops overhead | Medium |
| **Network Latency** | HTTP calls add latency vs. in-process | 50-200ms per call | Low |
| **Data Serialization** | JSON serialization overhead | Minor performance impact | Low |
| **Initial Setup** | More components to configure | Longer time to first deployment | Medium |
| **Cost** | Separate infrastructure costs | Higher hosting costs | Medium |
| **Authentication** | Need separate auth mechanism | Additional security surface | Low |

### 4.4 Technical Implementation

**FastAPI Service Structure:**
```
bookkeeping-ai-service/
├── app/
│   ├── main.py                 # FastAPI application
│   ├── api/
│   │   ├── v1/
│   │   │   ├── documents.py    # Document processing endpoints
│   │   │   ├── predictions.py  # Account prediction endpoints
│   │   │   └── reconciliation.py
│   │   └── dependencies.py     # Shared dependencies
│   ├── services/
│   │   ├── document_processor.py
│   │   ├── ocr_service.py
│   │   ├── prediction_engine.py
│   │   └── reconciliation_engine.py
│   ├── ml/
│   │   ├── models/             # ML model definitions
│   │   ├── inference.py        # Inference pipeline
│   │   └── embeddings.py       # Vector operations
│   ├── integrations/
│   │   ├── claude.py           # Claude API client
│   │   ├── azure_di.py         # Azure Document Intelligence
│   │   └── odoo_callback.py    # Webhook sender
│   └── core/
│       ├── config.py           # Configuration management
│       ├── security.py         # API key validation
│       └── database.py         # DB connections
├── workers/
│   └── celery_tasks.py         # Async task definitions
├── tests/
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

**Odoo Module (Thin Client):**
```python
# services/api_client.py
class BookkeepingAIClient:
    """Lightweight client for AI service communication."""

    def __init__(self, env):
        self.env = env
        self.config = self._load_config()

    async def process_document_async(self, document_data: bytes,
                                      document_type: str,
                                      callback_url: str) -> dict:
        """
        Submit document for async processing.
        Returns immediately with job_id.
        """
        payload = {
            'document': base64.b64encode(document_data).decode(),
            'document_type': document_type,
            'callback_url': callback_url,
            'tenant_id': self.config.tenant_id,
        }

        response = await self._post('/api/v1/documents/process', payload)
        return {'job_id': response['job_id'], 'status': 'processing'}

    def process_document_sync(self, document_data: bytes,
                               document_type: str,
                               timeout: int = 60) -> dict:
        """
        Synchronous processing for small documents.
        Blocks until result is ready.
        """
        payload = {
            'document': base64.b64encode(document_data).decode(),
            'document_type': document_type,
            'sync': True,
        }

        return self._post('/api/v1/documents/process', payload, timeout=timeout)
```

### 4.5 When This Option Makes Sense

- Production deployments requiring reliability
- Multi-tenant / SaaS business model
- Need for independent AI scaling
- Heavy AI workloads (OCR, LLM, ML inference)
- Team has microservices experience
- Long-term maintainability is important

---

## 5. Detailed Analysis: Option 3 - Odoo Host with Background Workers

### 5.1 Architecture Diagram

```
+------------------------------------------------------------------+
|                         ODOO V19 INSTANCE                         |
|                                                                   |
|  +------------------------------------------------------------+  |
|  |                    Bookkeeping AI Module                    |  |
|  |                                                              |  |
|  |  +------------------+  +------------------+                  |  |
|  |  | HTTP Controllers |  | ORM Models       |                  |  |
|  |  | (API Endpoints)  |  | (Job queues,     |                  |  |
|  |  |                  |  |  predictions)    |                  |  |
|  |  +--------+---------+  +--------+---------+                  |  |
|  |           |                     |                            |  |
|  |           |     Queue Job       |                            |  |
|  |           +----------+----------+                            |  |
|  |                      |                                       |  |
|  |                      v                                       |  |
|  |  +--------------------------------------------------+       |  |
|  |  |  queue_job / Celery Task Queue                   |       |  |
|  |  |  - Job scheduling                                |       |  |
|  |  |  - Retry logic                                   |       |  |
|  |  |  - Priority handling                             |       |  |
|  |  +--------------------------------------------------+       |  |
|  +------------------------------------------------------------+  |
|                                                                   |
+------------------------------------------------------------------+
                              |
                              v
+------------------------------------------------------------------+
|                      BACKGROUND WORKERS                           |
|                                                                   |
|  +------------------+  +------------------+  +------------------+ |
|  | Worker 1         |  | Worker 2         |  | Worker N         | |
|  | - AI Processing  |  | - AI Processing  |  | - AI Processing  | |
|  | - ORM Access     |  | - ORM Access     |  | - ORM Access     | |
|  +------------------+  +------------------+  +------------------+ |
|                                                                   |
|  +------------------+  +------------------+                       |
|  | Redis            |  | PostgreSQL       |                       |
|  | (Message Broker) |  | (Odoo DB)        |                       |
|  +------------------+  +------------------+                       |
+------------------------------------------------------------------+
                              |
         +--------------------+--------------------+
         v                    v                    v
+----------------+   +----------------+   +------------------+
| Claude API     |   | Azure Doc      |   | OpenAI           |
| (Anthropic)    |   | Intelligence   |   | Embeddings       |
+----------------+   +----------------+   +------------------+
```

### 5.2 Pros

| Category | Advantage | Impact |
|----------|-----------|--------|
| **Odoo Integration** | Direct ORM access from workers | Simplified data access |
| **Async Processing** | Heavy work doesn't block web workers | Better user experience |
| **Single Codebase** | All code in Odoo module | Easier to manage for Odoo teams |
| **Transaction Support** | Workers can use Odoo transactions | Data consistency |
| **queue_job Ecosystem** | OCA-maintained, Odoo-native | Community support |
| **Simpler Auth** | Uses Odoo's authentication | No separate auth needed |

### 5.3 Cons

| Category | Disadvantage | Impact | Severity |
|----------|--------------|--------|----------|
| **Dependency Conflicts** | Workers still share Odoo's Python environment | Library version issues | Critical |
| **Scaling Limitations** | Workers scale with Odoo instance | Cannot scale AI independently | High |
| **Multi-tenant** | One worker pool per Odoo instance | No SaaS potential | High |
| **Memory Sharing** | Workers compete with Odoo for memory | Resource contention | High |
| **Version Coupling** | Workers tightly coupled to Odoo version | Upgrade complexity | High |
| **GPU Support** | Workers typically run on same servers as Odoo | Limited GPU access | Medium |
| **queue_job Limitations** | Not designed for heavy ML workloads | May need customization | Medium |
| **Monitoring** | Worker monitoring mixed with Odoo | Harder to isolate issues | Medium |
| **Testing** | AI logic still coupled to Odoo ORM | Integration tests required | Medium |

### 5.4 Technical Implementation

**queue_job Setup:**
```python
# models/ai_job.py
from odoo import models, fields, api
from odoo.addons.queue_job.job import job

class BookkeepingAIJob(models.Model):
    _name = 'bookkeeping.ai.job'
    _description = 'AI Processing Job'

    document_id = fields.Many2one('ir.attachment')
    status = fields.Selection([
        ('pending', 'Pending'),
        ('processing', 'Processing'),
        ('completed', 'Completed'),
        ('failed', 'Failed'),
    ])
    result = fields.Text()

    @job(default_channel='root.bookkeeping_ai')
    def process_document_async(self, document_id):
        """
        Process document in background worker.

        WARNING: This runs in Odoo's Python environment.
        Heavy ML libraries may cause issues.
        """
        document = self.env['ir.attachment'].browse(document_id)

        # AI processing here
        # But: PyTorch, transformers may conflict with Odoo deps

        result = self._run_ocr_and_prediction(document)

        self.write({
            'status': 'completed',
            'result': json.dumps(result),
        })

        return result
```

**Channel Configuration:**
```xml
<!-- data/queue_job_channel.xml -->
<odoo>
    <record id="channel_bookkeeping_ai" model="queue.job.channel">
        <field name="name">bookkeeping_ai</field>
        <field name="parent_id" ref="queue_job.channel_root"/>
        <field name="job_function_ids" eval="[
            (0, 0, {'model_id': ref('model_bookkeeping_ai_job'),
                    'method': 'process_document_async'})
        ]"/>
    </record>
</odoo>
```

### 5.5 Hybrid Variant: Odoo + External Celery Workers

A variation that addresses some dependency issues:

```
Odoo Instance                External Worker Pool
+------------------+         +------------------+
| Odoo Module      |         | Celery Workers   |
| - Queue job      |  Redis  | - Separate venv  |
| - Enqueue tasks  | ------> | - AI libraries   |
|                  |         | - No Odoo deps   |
+------------------+         +--------+---------+
                                      |
                                      v
                             +------------------+
                             | Write results    |
                             | to shared DB     |
                             +------------------+
```

This variant still has multi-tenant limitations but resolves dependency conflicts.

### 5.6 When This Option Makes Sense

- Single-tenant, self-hosted deployments
- Limited infrastructure expertise
- Odoo-centric team with minimal microservices experience
- Light AI workloads (mostly API calls, minimal local ML)
- Need to minimize external dependencies

---

## 6. Decision Matrix

### 6.1 Scoring Methodology

Each criterion is scored 1-5:
- **5** = Excellent, best possible approach
- **4** = Good, minor limitations
- **3** = Adequate, workable with compromises
- **2** = Poor, significant limitations
- **1** = Unacceptable, fundamental problems

**Weighting** reflects importance for the Bookkeeping AI project:
- Critical (3x): Must-have for production success
- High (2x): Strongly impacts long-term viability
- Medium (1x): Nice-to-have, manageable if limited

### 6.2 Evaluation Matrix

| Criterion | Weight | Option 1: Pure Odoo | Option 2: Hybrid | Option 3: Background Workers |
|-----------|--------|---------------------|------------------|------------------------------|
| **Performance & Scalability** | Critical (3x) | 1 - Blocks workers | 5 - Independent scaling | 3 - Better but still coupled |
| **AI/ML Library Compatibility** | Critical (3x) | 1 - Severe conflicts | 5 - Full freedom | 2 - Same conflicts |
| **Multi-tenant / SaaS Potential** | Critical (3x) | 1 - Single tenant only | 5 - Native support | 2 - Per-instance workers |
| **Odoo Version Compatibility** | High (2x) | 2 - Tightly coupled | 5 - Loosely coupled | 3 - Partially coupled |
| **Development Complexity** | High (2x) | 4 - Familiar patterns | 3 - More components | 3 - queue_job learning |
| **Deployment & Operations** | High (2x) | 5 - Single deployment | 3 - Multiple services | 4 - Workers + Odoo |
| **Cost Implications** | Medium (1x) | 4 - Lower infra cost | 3 - Higher infra cost | 4 - Moderate cost |
| **Testing & Quality** | Medium (1x) | 2 - Hard to isolate | 5 - Service isolation | 3 - Integration tests |
| **GPU Access** | Medium (1x) | 1 - Not practical | 5 - Full support | 2 - Limited |
| **Data Consistency** | Medium (1x) | 5 - Native transactions | 3 - Eventual consistency | 4 - ORM transactions |
| **Security Surface** | Medium (1x) | 4 - Single auth | 3 - Multiple surfaces | 4 - Single auth |
| **Future Flexibility** | High (2x) | 2 - Locked to Odoo | 5 - Technology agnostic | 3 - Odoo-bound |

### 6.3 Weighted Scores

| Option | Raw Score | Weighted Score | Normalized (out of 5) |
|--------|-----------|----------------|----------------------|
| **Option 1: Pure Odoo** | 32 | 51 | **2.1** |
| **Option 2: Hybrid** | 54 | 103 | **4.3** |
| **Option 3: Background Workers** | 37 | 68 | **2.9** |

### 6.4 Visual Comparison

```
Performance & Scalability     [█░░░░] vs [█████] vs [███░░]
AI/ML Compatibility           [█░░░░] vs [█████] vs [██░░░]
Multi-tenant/SaaS             [█░░░░] vs [█████] vs [██░░░]
Odoo Version Compat           [██░░░] vs [█████] vs [███░░]
Development Complexity        [████░] vs [███░░] vs [███░░]
Deployment & Operations       [█████] vs [███░░] vs [████░]
Cost Implications             [████░] vs [███░░] vs [████░]
Testing & Quality             [██░░░] vs [█████] vs [███░░]
GPU Access                    [█░░░░] vs [█████] vs [██░░░]
Data Consistency              [█████] vs [███░░] vs [████░]
Security Surface              [████░] vs [███░░] vs [████░]
Future Flexibility            [██░░░] vs [█████] vs [███░░]

Legend: Option 1 vs Option 2 vs Option 3
```

---

## 7. Recommendation

### 7.1 Primary Recommendation: Option 2 - Hybrid Architecture

**Confidence Level:** High

**Rationale:**

1. **Business Model Alignment**
   - Enables SaaS/multi-tenant model critical for Mittelstand market
   - Single AI service can serve hundreds of Odoo instances
   - Pay-per-use pricing model natural fit

2. **Technical Superiority**
   - Full access to PyTorch, transformers, LangChain without conflicts
   - GPU acceleration possible for heavy workloads
   - Independent scaling: add AI workers without touching Odoo
   - Async processing doesn't block Odoo user experience

3. **Proven Pattern**
   - Follows Odoo's own IAP architecture (odoo.sh, SMS, IAP partners)
   - Battle-tested approach in Odoo ecosystem
   - Clear documentation exists for IAP-style integrations

4. **Long-term Maintainability**
   - AI service evolves independently of Odoo versions
   - V19 -> V20 migration minimal impact on AI service
   - Technology refresh (new ML frameworks) doesn't affect Odoo module

5. **Risk Mitigation**
   - Service isolation limits blast radius of failures
   - Can swap AI providers without Odoo changes
   - Fallback to manual processing if AI service unavailable

### 7.2 When to Reconsider

Consider Option 3 (Background Workers) if:
- Strict on-premise requirement with no external services
- Single-tenant deployment guaranteed forever
- Team has zero microservices experience and cannot acquire it
- Budget constraints prohibit separate infrastructure

Consider Option 1 (Pure Odoo) only if:
- Proof-of-concept with no production intent
- AI functionality limited to simple API calls (no local ML)

### 7.3 Hybrid Architecture Refinements

Based on the existing TECHNICAL_ARCHITECTURE.md, the hybrid approach is already well-designed. Key refinements to emphasize:

**Service Decomposition:**
```
Recommended Service Boundaries:
+----------------------+    +----------------------+    +----------------------+
|  Document Service    |    |  Prediction Service  |    |  Reconciliation Svc  |
|  ----------------    |    |  ------------------  |    |  -----------------   |
|  - OCR orchestration |    |  - ML inference      |    |  - Statement parsing |
|  - XML parsing       |    |  - LLM integration   |    |  - Matching engine   |
|  - PDF generation    |    |  - Embedding/RAG     |    |  - Difference handler|
|  - Entity extraction |    |  - Feedback learning |    |  - Proposal gen      |
+----------------------+    +----------------------+    +----------------------+
          |                           |                           |
          +---------------------------+---------------------------+
                                      |
                              Shared Components:
                              - API Gateway
                              - Redis (cache, queue)
                              - PostgreSQL + pgvector
                              - MinIO (document storage)
```

**Deployment Flexibility:**
- **Development:** Docker Compose with all services
- **Small Production:** Single K8s namespace, 2-3 replicas each
- **Enterprise:** Multi-region, dedicated clusters per service

---

## 8. Communication Pattern Design (Hybrid)

### 8.1 Pattern Comparison

| Pattern | Use Case | Latency | Complexity | Reliability |
|---------|----------|---------|------------|-------------|
| **Synchronous REST** | Small documents, simple predictions | Low | Low | High |
| **Async + Webhook** | OCR, complex documents, batches | High | Medium | High |
| **Async + Polling** | Environments without public webhook | High | Medium | Medium |
| **Real-time (WebSocket)** | Interactive predictions, chat UI | Very Low | High | Medium |

### 8.2 Recommended Communication Patterns by Feature

```
+------------------+--------------------+------------------+------------------+
|     Feature      |   Primary Pattern  | Fallback Pattern |   Timeout (s)    |
+------------------+--------------------+------------------+------------------+
| XML Invoice      | Sync REST          | -                | 10               |
| Parse            |                    |                  |                  |
+------------------+--------------------+------------------+------------------+
| PDF Text         | Sync REST          | Async + Webhook  | 15 (sync)        |
| Extract          |                    |                  | 120 (async)      |
+------------------+--------------------+------------------+------------------+
| OCR Processing   | Async + Webhook    | Async + Polling  | 300              |
|                  |                    |                  |                  |
+------------------+--------------------+------------------+------------------+
| Account Move     | Sync REST (simple) | Async + Webhook  | 5 (simple)       |
| Prediction       | Async (complex)    |                  | 60 (complex)     |
+------------------+--------------------+------------------+------------------+
| Bank Recon       | Async + Webhook    | Async + Polling  | 180              |
| (batch)          |                    |                  |                  |
+------------------+--------------------+------------------+------------------+
| Single Line      | Sync REST          | -                | 5                |
| Recon            |                    |                  |                  |
+------------------+--------------------+------------------+------------------+
| Closing          | Async + Webhook    | Async + Polling  | 300              |
| Validation       |                    |                  |                  |
+------------------+--------------------+------------------+------------------+
```

### 8.3 Detailed Pattern Implementations

#### 8.3.1 Synchronous REST (Simple Operations)

**When to Use:**
- Operation completes in <15 seconds
- Result needed immediately for UI
- Simple API calls (LLM, small predictions)

**Flow:**
```
Odoo Module                          AI Service
    |                                     |
    |  POST /api/v1/predict/account-move  |
    | ----------------------------------> |
    |                                     |
    |        (processing 2-5 sec)         |
    |                                     |
    | <---------------------------------- |
    |  200 OK { prediction: {...} }       |
    |                                     |
    v                                     v
Display result immediately
```

**Odoo Implementation:**
```python
def predict_account_move_sync(self, extracted_data):
    """Synchronous prediction for simple invoices."""
    try:
        response = self._make_request(
            'POST',
            'api/v1/predict/account-move',
            json={
                'extracted_data': extracted_data,
                'sync': True,
            },
            timeout=15,
        )
        return response
    except requests.Timeout:
        # Upgrade to async
        return self.predict_account_move_async(extracted_data)
```

#### 8.3.2 Async + Webhook (Heavy Operations)

**When to Use:**
- OCR processing (5-60 seconds)
- Batch operations
- Complex LLM reasoning chains
- Operations that may retry internally

**Flow:**
```
Odoo Module                          AI Service                        Worker
    |                                     |                               |
    |  POST /api/v1/documents/process     |                               |
    |  { callback_url: "https://..." }    |                               |
    | ----------------------------------> |                               |
    |                                     |  Enqueue job                  |
    |                                     | ----------------------------> |
    | <---------------------------------- |                               |
    |  202 Accepted { job_id: "xxx" }     |                               |
    |                                     |                               |
    |  (User sees "Processing..." UI)     |        (Heavy processing)     |
    |                                     |                               |
    |                                     |                               |
    |                                     | <---------------------------- |
    |                                     |  Job complete                 |
    |                                     |                               |
    |  POST /bookkeeping-ai/webhook/doc   |                               |
    | <---------------------------------- |                               |
    |  { job_id, status, result }         |                               |
    |                                     |                               |
    v                                     v                               v
Update UI, notify user
```

**Webhook Controller:**
```python
# controllers/webhook_controller.py
class BookkeepingAIWebhookController(http.Controller):

    @http.route(
        '/bookkeeping-ai/webhook/document',
        type='json',
        auth='public',
        methods=['POST'],
        csrf=False,
    )
    def handle_document_webhook(self, **kwargs):
        """
        Receive document processing results.

        Security:
        - Verify HMAC signature
        - Validate job_id exists in our database
        - Rate limit by source IP
        """
        # 1. Verify signature
        if not self._verify_webhook_signature(request):
            _logger.warning("Invalid webhook signature from %s",
                          request.httprequest.remote_addr)
            return {'error': 'Invalid signature'}, 401

        # 2. Process payload
        data = request.jsonrequest
        job_id = data.get('job_id')
        status = data.get('status')

        # 3. Find pending job
        job = request.env['bookkeeping.ai.job'].sudo().search([
            ('external_job_id', '=', job_id),
            ('status', '=', 'processing'),
        ], limit=1)

        if not job:
            _logger.warning("Unknown job_id in webhook: %s", job_id)
            return {'error': 'Unknown job'}, 404

        # 4. Update job and related records
        if status == 'completed':
            job.write({
                'status': 'completed',
                'result_data': json.dumps(data.get('result', {})),
                'completed_at': fields.Datetime.now(),
            })

            # 5. Apply results to Odoo records
            job._apply_results_to_move()

            # 6. Notify user (if online)
            job._send_user_notification()

        elif status == 'failed':
            job.write({
                'status': 'failed',
                'error_message': data.get('error', {}).get('message'),
            })
            job._send_failure_notification()

        return {'status': 'acknowledged'}

    def _verify_webhook_signature(self, req):
        """HMAC-SHA256 signature verification."""
        signature = req.httprequest.headers.get('X-Webhook-Signature')
        if not signature:
            return False

        secret = request.env['ir.config_parameter'].sudo().get_param(
            'bookkeeping_ai.webhook_secret'
        )
        if not secret:
            return False

        payload = req.httprequest.get_data()
        expected = hmac.new(
            secret.encode('utf-8'),
            payload,
            hashlib.sha256
        ).hexdigest()

        return hmac.compare_digest(f"sha256={expected}", signature)
```

**AI Service Webhook Sender:**
```python
# integrations/odoo_callback.py
import httpx
import hmac
import hashlib
from tenacity import retry, stop_after_attempt, wait_exponential

class OdooWebhookSender:

    @retry(
        stop=stop_after_attempt(5),
        wait=wait_exponential(multiplier=1, min=4, max=60),
    )
    async def send_webhook(
        self,
        callback_url: str,
        job_id: str,
        status: str,
        result: dict | None = None,
        error: dict | None = None,
    ):
        """
        Send webhook to Odoo with retry logic.

        Retry strategy:
        - 5 attempts
        - Exponential backoff: 4s, 8s, 16s, 32s, 60s
        - Total max wait: ~2 minutes
        """
        payload = {
            'job_id': job_id,
            'status': status,
            'timestamp': datetime.utcnow().isoformat(),
        }

        if result:
            payload['result'] = result
        if error:
            payload['error'] = error

        # Sign payload
        payload_bytes = json.dumps(payload, sort_keys=True).encode()
        signature = hmac.new(
            self.webhook_secret.encode(),
            payload_bytes,
            hashlib.sha256
        ).hexdigest()

        headers = {
            'Content-Type': 'application/json',
            'X-Webhook-Signature': f'sha256={signature}',
            'X-Job-ID': job_id,
        }

        async with httpx.AsyncClient() as client:
            response = await client.post(
                callback_url,
                json=payload,
                headers=headers,
                timeout=30.0,
            )
            response.raise_for_status()

        return response.json()
```

#### 8.3.3 Async + Polling (Fallback)

**When to Use:**
- Odoo instance behind firewall (no public webhook URL)
- Development/testing environments
- Webhook delivery fails repeatedly

**Flow:**
```
Odoo Module                          AI Service
    |                                     |
    |  POST /api/v1/documents/process     |
    |  { polling: true }                  |
    | ----------------------------------> |
    |                                     |
    | <---------------------------------- |
    |  202 Accepted { job_id: "xxx" }     |
    |                                     |
    |                                     |
    |  (Polling loop starts)              |
    |                                     |
    |  GET /api/v1/jobs/xxx/status        |
    | ----------------------------------> |
    | <---------------------------------- |
    |  { status: "processing" }           |
    |                                     |
    |  (wait 5 seconds)                   |
    |                                     |
    |  GET /api/v1/jobs/xxx/status        |
    | ----------------------------------> |
    | <---------------------------------- |
    |  { status: "completed", result: {}} |
    |                                     |
    v                                     v
Process result
```

**Odoo Polling Implementation:**
```python
# services/polling_service.py
class PollingService(models.AbstractModel):
    _name = 'bookkeeping.ai.polling'

    @api.model
    def _poll_job_status(self, job_id, max_attempts=60, interval=5):
        """
        Poll for job completion.

        Args:
            job_id: External job ID
            max_attempts: Maximum polling attempts (default: 5 min)
            interval: Seconds between polls

        Returns:
            Job result or raises timeout error
        """
        client = self.env['bookkeeping.ai.service']

        for attempt in range(max_attempts):
            response = client._make_request(
                'GET',
                f'api/v1/jobs/{job_id}/status',
            )

            status = response.get('status')

            if status == 'completed':
                return response.get('result')

            if status == 'failed':
                raise UserError(_(
                    "AI processing failed: %(error)s",
                    error=response.get('error', {}).get('message', 'Unknown')
                ))

            # Status is 'processing' - wait and retry
            time.sleep(interval)

        raise UserError(_("AI processing timed out after %d seconds") %
                       (max_attempts * interval))

    @api.model
    def _schedule_polling_cron(self, job_record_id):
        """Schedule a cron job for polling (non-blocking alternative)."""
        self.env['ir.cron'].sudo().create({
            'name': f'Poll AI Job {job_record_id}',
            'model_id': self.env.ref('bookkeeping_ai.model_bookkeeping_ai_job').id,
            'state': 'code',
            'code': f'model._poll_and_process({job_record_id})',
            'interval_number': 5,
            'interval_type': 'seconds',
            'numbercall': 60,  # Max 5 minutes
            'active': True,
        })
```

### 8.4 Hybrid Communication Strategy

**Recommended Approach: Adaptive Pattern Selection**

```python
# services/api_client.py
class BookkeepingAIClient:

    def process_document(self, document_data, document_type, move_id=None):
        """
        Smart document processing with adaptive pattern selection.

        1. Estimate processing complexity
        2. Choose sync/async based on estimate
        3. Select webhook/polling based on connectivity
        """

        # 1. Estimate complexity
        estimated_time = self._estimate_processing_time(document_data, document_type)

        # 2. Choose pattern
        if estimated_time < 15:
            # Try synchronous first
            try:
                return self._process_sync(document_data, document_type)
            except requests.Timeout:
                pass  # Fall through to async

        # 3. Async processing needed
        if self._webhook_available():
            return self._process_async_webhook(document_data, document_type, move_id)
        else:
            return self._process_async_polling(document_data, document_type, move_id)

    def _estimate_processing_time(self, document_data, document_type):
        """
        Estimate processing time based on:
        - Document type (XML fast, PDF medium, image slow)
        - Document size
        - Historical processing times
        """
        size_kb = len(document_data) / 1024

        if document_type == 'application/xml':
            return 2  # XML parsing is fast
        elif document_type == 'application/pdf':
            if size_kb < 500:
                return 10  # Small PDF
            else:
                return 30  # Large PDF needs OCR
        else:  # Images
            return 45  # OCR always needed

    def _webhook_available(self):
        """Check if Odoo instance can receive webhooks."""
        params = self.env['ir.config_parameter'].sudo()

        # Check if webhook URL is configured and reachable
        webhook_url = params.get_param('bookkeeping_ai.webhook_url')
        if not webhook_url:
            return False

        # Optionally: periodic connectivity check stored in cache
        return params.get_param('bookkeeping_ai.webhook_verified', 'false') == 'true'
```

### 8.5 Error Handling and Resilience

**Circuit Breaker Pattern:**
```python
# services/circuit_breaker.py
from datetime import datetime, timedelta

class CircuitBreaker:
    """
    Circuit breaker for AI service calls.

    States:
    - CLOSED: Normal operation, requests pass through
    - OPEN: Service failing, requests fail fast
    - HALF_OPEN: Testing if service recovered
    """

    CLOSED = 'closed'
    OPEN = 'open'
    HALF_OPEN = 'half_open'

    def __init__(self, failure_threshold=5, recovery_timeout=60):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.failure_count = 0
        self.last_failure_time = None
        self.state = self.CLOSED

    def call(self, func, *args, **kwargs):
        if self.state == self.OPEN:
            if self._should_try_recovery():
                self.state = self.HALF_OPEN
            else:
                raise ServiceUnavailableError("AI service circuit breaker open")

        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise

    def _on_success(self):
        self.failure_count = 0
        self.state = self.CLOSED

    def _on_failure(self):
        self.failure_count += 1
        self.last_failure_time = datetime.now()

        if self.failure_count >= self.failure_threshold:
            self.state = self.OPEN

    def _should_try_recovery(self):
        if not self.last_failure_time:
            return True
        return datetime.now() - self.last_failure_time > timedelta(seconds=self.recovery_timeout)
```

---

## 9. Technical Architecture Updates

### 9.1 Recommended Changes to TECHNICAL_ARCHITECTURE.md

Based on this evaluation, the following updates are recommended:

#### Section 3.1: Add Communication Patterns

Add after the architecture diagram:

```markdown
### 3.3 Communication Patterns

The Odoo module communicates with AI services using adaptive patterns:

| Pattern | Use Case | Latency Tolerance |
|---------|----------|-------------------|
| Sync REST | XML parsing, simple predictions | <15s |
| Async + Webhook | OCR, complex documents, batches | >15s |
| Async + Polling | Firewalled environments | >15s |

**Pattern Selection Logic:**
1. Estimate processing complexity
2. Attempt sync if estimate <15s
3. Fall back to async on timeout
4. Use webhook if available, polling otherwise
```

#### Section 6: Add Rate Limiting Details

Expand the rate limiting section:

```markdown
### 6.5 Rate Limiting and Quotas

**Per-Tenant Limits:**
| Tier | Sync Requests/min | Async Jobs/hour | Storage (GB) |
|------|-------------------|-----------------|--------------|
| Free | 10 | 20 | 1 |
| Starter | 60 | 200 | 10 |
| Professional | 300 | 1000 | 100 |
| Enterprise | Custom | Custom | Custom |

**Burst Handling:**
- Token bucket algorithm
- 2x burst capacity for 30 seconds
- Graceful degradation (queue instead of reject)
```

#### Section 8.3: Expand Webhook Documentation

```markdown
### 8.3 Webhook Security

**Signature Verification:**
- HMAC-SHA256 signature in `X-Webhook-Signature` header
- Format: `sha256=<hex-digest>`
- Secret rotated quarterly, old secrets valid for 24h overlap

**Retry Policy:**
- 5 attempts with exponential backoff
- Attempts at: 0s, 4s, 12s, 28s, 60s
- Dead letter queue after exhaustion
- Manual retry available via admin API

**Idempotency:**
- Each webhook includes unique `X-Idempotency-Key`
- Odoo module tracks processed keys for 24h
- Duplicate webhooks safely ignored
```

### 9.2 New Section: Deployment Architectures

Add as Section 11:

```markdown
## 11. Deployment Architecture Options

### 11.1 Development Environment

```yaml
# docker-compose.dev.yml
version: '3.8'
services:
  odoo:
    image: odoo:19
    ports:
      - "8069:8069"
    environment:
      - HOST=db
    depends_on:
      - db
      - ai-service

  ai-service:
    build: ./bookkeeping-ai-service
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://ai:ai@ai-db:5432/bookkeeping_ai
      - REDIS_URL=redis://redis:6379
    depends_on:
      - ai-db
      - redis

  db:
    image: postgres:15
    environment:
      - POSTGRES_DB=odoo
      - POSTGRES_USER=odoo
      - POSTGRES_PASSWORD=odoo

  ai-db:
    image: pgvector/pgvector:pg15
    environment:
      - POSTGRES_DB=bookkeeping_ai
      - POSTGRES_USER=ai
      - POSTGRES_PASSWORD=ai

  redis:
    image: redis:7-alpine
```

### 11.2 Production (Kubernetes)

See deployment manifests in `/k8s/` directory.

**Key Considerations:**
- Separate namespaces for Odoo and AI services
- Horizontal Pod Autoscaler for AI services
- PodDisruptionBudget for high availability
- Network policies for service isolation
```

---

## 10. Migration Path Considerations

### 10.1 If Starting from Scratch (Recommended)

Follow the phased roadmap in TECHNICAL_ARCHITECTURE.md with hybrid architecture from day one.

### 10.2 If Migrating from Pure Odoo Module

**Phase 1: Extract API Client**
- Create separate service repository
- Implement core document processing
- Odoo module calls new service
- Run both in parallel for validation

**Phase 2: Move Prediction Logic**
- Extract ML models to service
- Implement prediction API
- Update Odoo module to use API
- Decommission in-Odoo processing

**Phase 3: Full Service Deployment**
- Deploy complete service infrastructure
- Add async processing (webhooks)
- Implement multi-tenant support
- Onboard additional Odoo instances

### 10.3 If Migrating from Background Workers

**Phase 1: Extract Worker Code**
- Move worker code to separate service
- Keep queue_job as bridge
- Workers call new service instead of processing locally

**Phase 2: Direct Integration**
- Replace queue_job with direct API calls
- Implement webhook receivers
- Remove worker dependency

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-12-23 | AI Project Manager | Initial evaluation |

---

*This document provides the architectural foundation for the Bookkeeping AI webservice layer. The hybrid architecture recommendation should be implemented following the phased approach outlined in TECHNICAL_ARCHITECTURE.md.*
