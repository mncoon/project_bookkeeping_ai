# Bookkeeping AI for Odoo V19 - Technical Architecture

**Version:** 1.0
**Date:** December 2025
**Target:** German SMEs (Mittelstand)
**Standards:** HGB, SKR03/SKR04, GoBD, UStG

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Technology Stack](#2-technology-stack)
3. [High-Level System Architecture](#3-high-level-system-architecture)
4. [Component Breakdown](#4-component-breakdown)
5. [AI/ML Model Strategy](#5-aiml-model-strategy)
6. [API Design](#6-api-design)
7. [Data Flow Diagrams](#7-data-flow-diagrams)
8. [Odoo V19 Integration Strategy](#8-odoo-v19-integration-strategy)
9. [Security and Compliance](#9-security-and-compliance)
10. [Phased Implementation Roadmap](#10-phased-implementation-roadmap)
11. [Appendices](#11-appendices)

---

## 1. Executive Summary

### Project Vision

Build a webservice-based Bookkeeping AI that integrates with Odoo V19 to automate German accounting tasks for SMEs. The system follows Odoo's In-App Purchase (IAP) architectural pattern, providing AI-powered services consumed via JSON APIs.

### Core Value Propositions

1. **Document Intelligence**: Automated extraction from scanned invoices (OCR) and e-invoices (ZUGFeRD, XRechnung)
2. **Predictive Accounting**: AI-driven journal entry suggestions based on historical patterns and document content
3. **Automated Reconciliation**: Intelligent bank statement matching with tolerance handling
4. **Asset Lifecycle Management**: Automated depreciation and accrual handling per HGB standards
5. **Period Closing Assistance**: Guided monthly and yearly closing workflows

### Design Principles

- **API-First**: All functionality exposed via well-documented JSON APIs
- **Stateless Services**: Horizontal scalability through stateless microservices
- **Human-in-the-Loop**: AI augments accountants; critical decisions require human approval
- **German Compliance**: Built for HGB, GoBD, SKR03/04 from the ground up
- **Incremental Adoption**: Modular design allows phased rollout

---

## 2. Technology Stack

### 2.1 Backend Services

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Runtime** | Python 3.11+ | Odoo compatibility, ML ecosystem, team familiarity |
| **Web Framework** | FastAPI | Async performance, automatic OpenAPI docs, type hints |
| **Task Queue** | Celery + Redis | Async processing for OCR, batch predictions |
| **Database** | PostgreSQL 15+ | Odoo compatibility, JSON support, full-text search |
| **Cache** | Redis | Session cache, rate limiting, prediction caching |
| **Object Storage** | MinIO / S3-compatible | Document storage (PDFs, images), GoBD-compliant archival |

### 2.2 AI/ML Infrastructure

| Component | Technology | Rationale |
|-----------|------------|-----------|
| **LLM Provider** | Claude API (Anthropic) | Strong reasoning, structured output, German language support |
| **OCR Engine** | Azure Document Intelligence / AWS Textract | Production-ready invoice OCR with German support |
| **Embeddings** | `text-embedding-3-large` (OpenAI) or Claude embeddings | Vector similarity for historical matching |
| **Vector Database** | pgvector (PostgreSQL extension) | Simplicity, single database, sufficient for SME scale |
| **ML Framework** | scikit-learn, XGBoost | Classification models for account prediction |
| **Prompt Management** | LangChain / Custom | Prompt versioning, templating, output parsing |

### 2.3 Document Processing

| Component | Technology | Rationale |
|-----------|------------|-----------|
| **PDF Parsing** | PyMuPDF (fitz), pdfplumber | Text extraction, layout analysis |
| **XML Processing** | lxml, defusedxml | ZUGFeRD/XRechnung parsing with security |
| **PDF Generation** | WeasyPrint, ReportLab | Create PDFs from XML invoices |
| **Image Processing** | Pillow, pdf2image | Pre-processing for OCR |

### 2.4 Infrastructure

| Component | Technology | Rationale |
|-----------|------------|-----------|
| **Container Runtime** | Docker | Reproducible deployments |
| **Orchestration** | Kubernetes / Docker Compose | Production: K8s; Development: Compose |
| **API Gateway** | Kong / Traefik | Rate limiting, authentication, routing |
| **Monitoring** | Prometheus + Grafana | Metrics, alerting |
| **Logging** | Loki / ELK Stack | Centralized logging |
| **Secrets Management** | HashiCorp Vault / K8s Secrets | Secure credential storage |

### 2.5 Odoo Integration

| Component | Technology | Rationale |
|-----------|------------|-----------|
| **Odoo Module** | Python (Odoo ORM) | Native integration |
| **Communication** | REST API (JSON-RPC fallback) | IAP-style architecture |
| **Authentication** | API Keys + JWT | Secure service-to-service auth |

---

## 3. High-Level System Architecture

### 3.1 Architecture Overview

```
+------------------------------------------------------------------+
|                         ODOO V19 INSTANCE                         |
|  +------------------------------------------------------------+  |
|  |                    Bookkeeping AI Module                    |  |
|  |  - UI Components (Wizards, Views, Reports)                 |  |
|  |  - IAP Client (API calls to Bookkeeping AI Service)        |  |
|  |  - Webhook Receivers (async results)                       |  |
|  |  - Configuration & Credentials Management                  |  |
|  +------------------------------------------------------------+  |
+------------------------------------------------------------------+
                              |
                              | HTTPS/JSON API
                              v
+------------------------------------------------------------------+
|                      API GATEWAY (Kong/Traefik)                   |
|  - Rate Limiting                                                  |
|  - Authentication (API Key + JWT Validation)                      |
|  - Request Routing                                                |
|  - TLS Termination                                                |
+------------------------------------------------------------------+
                              |
         +--------------------+--------------------+
         |                    |                    |
         v                    v                    v
+----------------+   +----------------+   +------------------+
|   Document     |   |  Prediction    |   |  Reconciliation  |
|   Processing   |   |   Service      |   |    Service       |
|   Service      |   |                |   |                  |
+----------------+   +----------------+   +------------------+
         |                    |                    |
         v                    v                    v
+------------------------------------------------------------------+
|                      SHARED INFRASTRUCTURE                        |
|  +------------+  +------------+  +------------+  +-------------+ |
|  | PostgreSQL |  |   Redis    |  |   MinIO    |  | Task Queue  | |
|  | + pgvector |  |   Cache    |  |  Storage   |  |  (Celery)   | |
|  +------------+  +------------+  +------------+  +-------------+ |
+------------------------------------------------------------------+
                              |
         +--------------------+--------------------+
         |                    |                    |
         v                    v                    v
+----------------+   +----------------+   +------------------+
| Claude API     |   | Azure Doc      |   | Embedding        |
| (Anthropic)    |   | Intelligence   |   | Service          |
+----------------+   +----------------+   +------------------+
```

### 3.2 Deployment Topology

```
Production Environment (Kubernetes)
+------------------------------------------------------------------+
| Namespace: bookkeeping-ai                                         |
|                                                                   |
|  +------------------+  +------------------+  +------------------+ |
|  | document-svc     |  | prediction-svc   |  | reconciliation-  | |
|  | Replicas: 2-5    |  | Replicas: 2-5    |  | svc Replicas: 2  | |
|  | (HPA enabled)    |  | (HPA enabled)    |  |                  | |
|  +------------------+  +------------------+  +------------------+ |
|                                                                   |
|  +------------------+  +------------------+  +------------------+ |
|  | celery-worker    |  | celery-beat      |  | api-gateway      | |
|  | Replicas: 3-10   |  | Replicas: 1      |  | Replicas: 2      | |
|  +------------------+  +------------------+  +------------------+ |
|                                                                   |
|  +------------------+  +------------------+  +------------------+ |
|  | postgresql       |  | redis            |  | minio            | |
|  | (StatefulSet)    |  | (StatefulSet)    |  | (StatefulSet)    | |
|  +------------------+  +------------------+  +------------------+ |
+------------------------------------------------------------------+
```

---

## 4. Component Breakdown

### 4.1 Document Processing Service

**Responsibility**: Extract structured data from invoices (PDF, images, XML)

#### Subcomponents

```
Document Processing Service
|
+-- Ingestion Controller
|   +-- File validation (type, size, format)
|   +-- Virus scanning (ClamAV integration)
|   +-- Storage management (MinIO upload)
|
+-- OCR Pipeline
|   +-- Image preprocessing (deskew, denoise, contrast)
|   +-- OCR engine integration (Azure DI / Textract)
|   +-- Post-processing (text normalization, confidence scoring)
|
+-- XML Parser
|   +-- ZUGFeRD 2.1 handler (Factur-X, EN 16931)
|   +-- XRechnung handler (German CIUS for EN 16931)
|   +-- Peppol BIS handler (optional, EU-wide)
|   +-- Validation against XSD schemas
|
+-- PDF Generator
|   +-- XML to human-readable PDF conversion
|   +-- Template management (invoice layouts)
|   +-- Branding/customization support
|
+-- Entity Extractor
|   +-- Field extraction (vendor, amounts, dates, line items)
|   +-- VAT ID validation (format + EU VIES check)
|   +-- German-specific patterns (USt-IdNr, Steuernummer)
|
+-- Confidence Scorer
|   +-- Per-field confidence calculation
|   +-- Overall document quality score
|   +-- Threshold-based routing (auto vs manual review)
```

#### Key Interfaces

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/documents/process` | POST | Submit document for processing |
| `/documents/{id}/status` | GET | Check processing status |
| `/documents/{id}/result` | GET | Retrieve extracted data |
| `/documents/batch` | POST | Submit multiple documents |

#### Output Schema (Extracted Invoice)

```json
{
  "document_id": "uuid",
  "extraction_timestamp": "ISO8601",
  "confidence_score": 0.95,
  "document_type": "invoice_incoming",
  "vendor": {
    "name": "Lieferant GmbH",
    "street": "Musterstraße 123",
    "city": "München",
    "postal_code": "80331",
    "country": "DE",
    "vat_id": "DE123456789",
    "vat_id_valid": true
  },
  "invoice_data": {
    "invoice_number": "RE-2025-001234",
    "invoice_date": "2025-01-15",
    "due_date": "2025-02-14",
    "payment_terms": "30 Tage netto",
    "currency": "EUR"
  },
  "amounts": {
    "subtotal": 1000.00,
    "vat_details": [
      {"rate": 19, "base": 800.00, "amount": 152.00},
      {"rate": 7, "base": 200.00, "amount": 14.00}
    ],
    "total_vat": 166.00,
    "total": 1166.00
  },
  "line_items": [
    {
      "description": "Büromaterial",
      "quantity": 10,
      "unit": "Stück",
      "unit_price": 80.00,
      "vat_rate": 19,
      "total": 800.00
    }
  ],
  "payment_info": {
    "iban": "DE89370400440532013000",
    "bic": "COBADEFFXXX",
    "payment_reference": "RE-2025-001234"
  },
  "raw_text": "...",
  "source_format": "pdf_ocr | zugferd | xrechnung"
}
```

---

### 4.2 Account Move Prediction Service

**Responsibility**: Predict journal entries (Buchungssaetze) based on document content

#### Subcomponents

```
Account Move Prediction Service
|
+-- Context Builder
|   +-- Historical booking lookup (similar documents)
|   +-- Vendor/partner profile (default accounts)
|   +-- Product/expense category mapping
|   +-- Cost center inference
|
+-- Embedding Service
|   +-- Document embedding (description, line items)
|   +-- Vector similarity search (pgvector)
|   +-- Candidate retrieval (top-k similar bookings)
|
+-- ML Predictor
|   +-- Account classification model (SKR03/04 accounts)
|   +-- Tax code prediction (19%, 7%, 0%, reverse charge)
|   +-- Cost center prediction
|   +-- Confidence scoring
|
+-- LLM Reasoner (Claude)
|   +-- Complex case handling
|   +-- Multi-line entry generation
|   +-- Explanation generation (audit trail)
|   +-- German accounting rules application
|
+-- Prediction Aggregator
|   +-- Multi-model ensemble
|   +-- Conflict resolution
|   +-- Final confidence calculation
|
+-- Validation Engine
|   +-- Double-entry balance check
|   +-- VAT consistency validation
|   +-- Account type compatibility
|   +-- German compliance rules (GoBD)
```

#### Prediction Workflow

```
Document Data
     |
     v
+------------------+
| Context Builder  |  <-- Query historical data
+------------------+       - Same vendor bookings
     |                     - Similar descriptions
     v                     - Partner defaults
+------------------+
| Embedding Search |  <-- Find similar past entries
+------------------+       via vector similarity
     |
     +------------+
     |            |
     v            v
+----------+  +------------+
| ML Model |  | LLM (Claude)|
| (Fast)   |  | (Complex)   |
+----------+  +------------+
     |            |
     +-----+------+
           |
           v
+------------------+
| Ensemble/Merge   |  <-- Combine predictions
+------------------+       weighted by confidence
     |
     v
+------------------+
| Validation       |  <-- Verify accounting rules
+------------------+
     |
     v
Prediction Result
```

#### Key Interfaces

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/predict/account-move` | POST | Predict journal entry for document |
| `/predict/batch` | POST | Batch prediction for multiple documents |
| `/predict/feedback` | POST | Submit correction for model learning |
| `/predict/explain` | POST | Get detailed explanation for prediction |

#### Output Schema (Account Move Prediction)

```json
{
  "prediction_id": "uuid",
  "document_id": "uuid",
  "confidence": 0.92,
  "requires_review": false,
  "predicted_move": {
    "journal_code": "BILL",
    "ref": "RE-2025-001234",
    "date": "2025-01-15",
    "partner_id_hint": "Lieferant GmbH | DE123456789",
    "lines": [
      {
        "account_code": "3400",
        "account_name": "Wareneingang 19% VSt",
        "name": "Büromaterial",
        "debit": 800.00,
        "credit": 0.00,
        "tax_code": "VSt19",
        "analytic_account": "100-Verwaltung",
        "confidence": 0.94
      },
      {
        "account_code": "3300",
        "account_name": "Wareneingang 7% VSt",
        "name": "Bürobedarf 7%",
        "debit": 200.00,
        "credit": 0.00,
        "tax_code": "VSt7",
        "analytic_account": "100-Verwaltung",
        "confidence": 0.88
      },
      {
        "account_code": "1576",
        "account_name": "Abziehbare Vorsteuer 19%",
        "name": "Vorsteuer",
        "debit": 152.00,
        "credit": 0.00,
        "tax_code": null,
        "confidence": 0.99
      },
      {
        "account_code": "1571",
        "account_name": "Abziehbare Vorsteuer 7%",
        "name": "Vorsteuer 7%",
        "debit": 14.00,
        "credit": 0.00,
        "tax_code": null,
        "confidence": 0.99
      },
      {
        "account_code": "1600",
        "account_name": "Verbindlichkeiten aus LuL",
        "name": "Lieferant GmbH",
        "debit": 0.00,
        "credit": 1166.00,
        "partner_type": "supplier",
        "confidence": 0.99
      }
    ]
  },
  "alternatives": [
    {
      "confidence": 0.78,
      "lines": [...]
    }
  ],
  "explanation": "Basierend auf 47 früheren Buchungen für Lieferant GmbH, typischerweise Wareneinkauf Konto 3400. Zwei Steuersätze erkannt: 800 EUR mit 19% und 200 EUR mit 7% USt.",
  "similar_bookings": [
    {"move_id": 12345, "date": "2024-11-20", "similarity": 0.96},
    {"move_id": 12201, "date": "2024-10-15", "similarity": 0.94}
  ]
}
```

---

### 4.3 Bank Reconciliation Service

**Responsibility**: Match bank statement lines to open invoices/payments

#### Subcomponents

```
Bank Reconciliation Service
|
+-- Statement Parser
|   +-- MT940 parser (SWIFT standard)
|   +-- CAMT.053 parser (ISO 20022)
|   +-- CSV parser (bank-specific formats)
|   +-- Normalization layer
|
+-- Matching Engine
|   +-- Rule-based matcher
|   |   +-- Invoice number extraction from reference
|   |   +-- Amount exact match
|   |   +-- Partner IBAN lookup
|   +-- Fuzzy matcher
|   |   +-- Amount tolerance (+/- configurable)
|   |   +-- Date range matching
|   |   +-- Text similarity (payment reference)
|   +-- ML matcher
|   |   +-- Pattern recognition for recurring payments
|   |   +-- Anomaly detection (unusual transactions)
|
+-- Difference Handler
|   +-- Skonto calculator (German discount handling)
|   +-- Write-off suggester (small differences)
|   +-- Partial payment handler
|   +-- Exchange rate difference handler
|
+-- Reconciliation Proposer
|   +-- Match proposal generation
|   +-- Confidence scoring
|   +-- Multi-invoice matching (batch payments)
|
+-- Learning Feedback
|   +-- Correction ingestion
|   +-- Rule refinement
|   +-- Model retraining triggers
```

#### Matching Algorithm Flow

```
Bank Statement Line
        |
        v
+-------------------+
| Rule-Based Match  |  <-- Exact matches
+-------------------+      - Invoice number in reference
        |                  - Exact amount + partner
   Match found?
    /        \
  Yes         No
   |           |
   v           v
MATCH    +-------------------+
         | Fuzzy Match       |  <-- Approximate matches
         +-------------------+      - Amount tolerance (skonto)
                |                   - Similar reference text
           Match found?
            /        \
          Yes         No
           |           |
           v           v
   +---------------+  +-------------------+
   | Diff Handler  |  | ML Pattern Match  |  <-- Historical patterns
   +---------------+  +-------------------+
           |                   |
           v                   v
   Skonto/Write-off    Pattern-based proposal
   Proposal                    |
           |                   |
           +--------+----------+
                    |
                    v
           Reconciliation Proposal
           (with confidence score)
```

#### Key Interfaces

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/reconcile/statement` | POST | Submit bank statement for reconciliation |
| `/reconcile/line/{id}` | POST | Reconcile single statement line |
| `/reconcile/proposals/{statement_id}` | GET | Get match proposals |
| `/reconcile/confirm` | POST | Confirm/reject proposals |
| `/reconcile/feedback` | POST | Submit correction for learning |

#### Output Schema (Reconciliation Proposal)

```json
{
  "statement_id": "uuid",
  "line_id": "uuid",
  "transaction": {
    "date": "2025-01-20",
    "amount": 9700.00,
    "partner_name": "Kunde AG",
    "reference": "RE-2025-000123 Zahlung",
    "iban": "DE89370400440532013000"
  },
  "proposals": [
    {
      "confidence": 0.95,
      "match_type": "invoice_payment",
      "matched_items": [
        {
          "type": "invoice",
          "invoice_number": "RE-2025-000123",
          "original_amount": 10000.00,
          "open_amount": 10000.00,
          "partner": "Kunde AG"
        }
      ],
      "difference": {
        "amount": -300.00,
        "suggested_handling": "skonto",
        "skonto_percentage": 3.0,
        "booking_suggestion": {
          "debit_account": "8736",
          "debit_amount": 252.10,
          "debit_name": "Gewährte Skonti",
          "vat_account": "1776",
          "vat_amount": 47.90,
          "vat_name": "Umsatzsteuer auf Skonto"
        }
      },
      "explanation": "Zahlung mit 3% Skonto erkannt. Rechnungsbetrag 10.000 EUR, Zahlung 9.700 EUR, Differenz 300 EUR entspricht Skontoabzug."
    }
  ],
  "unmatched_handling": {
    "suggested_account": "1590",
    "suggested_name": "Durchlaufende Posten / Klärungskonto"
  }
}
```

---

### 4.4 Asset and Accrual Management Service

**Responsibility**: Manage fixed assets, depreciation, and accruals per HGB

#### Subcomponents

```
Asset & Accrual Service
|
+-- Asset Manager
|   +-- Asset creation from invoice
|   +-- Depreciation schedule generator
|   |   +-- Linear depreciation (AfA-Tabellen)
|   |   +-- Declining balance (degressive AfA)
|   |   +-- GWG handling (up to 800 EUR, pool 250-1000 EUR)
|   +-- Disposal handler
|   +-- Revaluation processor
|
+-- Accrual Manager
|   +-- Deferred revenue (Rechnungsabgrenzungsposten passiv)
|   +-- Deferred expense (Rechnungsabgrenzungsposten aktiv)
|   +-- Accrual schedule generator
|   +-- Recognition trigger (period-based)
|
+-- Recognition Engine
|   +-- Automatic detection (keywords, amounts, periods)
|   +-- Period allocation rules
|   +-- Multi-year handling
|
+-- Booking Generator
|   +-- Depreciation entries
|   +-- Accrual release entries
|   +-- Disposal entries
|
+-- Compliance Checker
|   +-- HGB conformity validation
|   +-- AfA-Tabellen compliance
|   +-- Documentation generator
```

#### Key Interfaces

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/assets/analyze` | POST | Analyze if invoice should create asset |
| `/assets/depreciation-schedule` | POST | Generate depreciation schedule |
| `/assets/period-entries` | GET | Get depreciation entries for period |
| `/accruals/analyze` | POST | Analyze for accrual requirements |
| `/accruals/schedule` | POST | Generate accrual schedule |
| `/accruals/period-entries` | GET | Get accrual entries for period |

---

### 4.5 Period Closing Service

**Responsibility**: Assist with monthly and yearly closing procedures

#### Subcomponents

```
Period Closing Service
|
+-- Checklist Manager
|   +-- Standard closing checklist (monthly)
|   +-- Extended checklist (yearly)
|   +-- Custom checklist support
|   +-- Progress tracking
|
+-- Validation Engine
|   +-- Balance sheet checks
|   +-- P&L validation
|   +-- VAT reconciliation (UStVA preparation)
|   +-- Intercompany reconciliation
|   +-- Cut-off checks (period assignment)
|
+-- Closing Entry Generator
|   +-- Accrual entries
|   +-- Depreciation entries
|   +-- Inventory adjustments
|   +-- Currency revaluation
|   +-- Provision calculations
|
+-- Reconciliation Checker
|   +-- Bank account balances
|   +-- Intercompany balances
|   +-- VAT accounts
|   +-- Payroll reconciliation
|
+-- Report Generator
|   +-- Trial balance (Saldenliste)
|   +-- Open items report (OP-Liste)
|   +-- VAT report preparation
|   +-- Management reports
```

#### Key Interfaces

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/closing/checklist` | GET | Get closing checklist with status |
| `/closing/validate` | POST | Run validation checks |
| `/closing/suggestions` | GET | Get suggested closing entries |
| `/closing/execute` | POST | Execute closing entries (after approval) |

---

## 5. AI/ML Model Strategy

### 5.1 Model Selection Philosophy

| Use Case | Primary Approach | Fallback | Rationale |
|----------|------------------|----------|-----------|
| OCR | Azure Doc Intelligence | AWS Textract | Production-ready, German invoice support, no training needed |
| Account Prediction | Hybrid (ML + LLM) | Rule-based | ML for speed, LLM for complex cases, rules for safety |
| Bank Matching | Rule-based + ML | Rule-based only | Rules are sufficient for 80%, ML enhances edge cases |
| Asset Detection | LLM (Claude) | Keyword rules | Requires reasoning about context and German tax law |
| Closing Validation | Rule-based | - | Deterministic checks, no AI needed |

### 5.2 Account Prediction Model Details

#### 5.2.1 Fast Path: XGBoost Classification

**Purpose**: Handle simple, repetitive bookings with low latency

**Features**:
- Vendor ID (encoded)
- Invoice amount buckets
- Line item text TF-IDF vectors (top 500 terms)
- Historical account distribution for vendor
- Product category (if available)
- VAT rate

**Target**: Multi-label classification (debit account, credit account, tax code)

**Training**:
- Historical bookings from customer (fine-tuned per tenant)
- Bootstrapped with general German accounting patterns
- Retrained weekly on corrections

**Performance Target**: <100ms inference, >85% accuracy for top prediction

#### 5.2.2 Complex Path: Claude LLM

**Purpose**: Handle complex cases, multi-line entries, edge cases

**Trigger Conditions**:
- ML confidence < 70%
- New vendor (no history)
- Complex invoice (many line items, mixed VAT)
- Unusual amount patterns
- Specific keywords (Anzahlung, Gutschrift, Storno)

**Prompt Engineering Strategy**:

```
System Prompt:
Du bist ein erfahrener deutscher Bilanzbuchhalter (IHK).
Du erstellst Buchungssätze nach HGB für ein Odoo V19 System.
Kontenrahmen: {SKR03 oder SKR04}
Mandant: {Branche, Rechtsform, USt-Pflicht}

Regeln:
1. Jede Buchung muss ausgeglichen sein (Soll = Haben)
2. Vorsteuer bei Eingangsrechnungen beachten (Konto 1576/1571)
3. Bei Reverse-Charge: § 13b UStG prüfen
4. Bei Rechnungen > 250 EUR: Vollständige Pflichtangaben nach § 14 UStG prüfen
...

Ausgabeformat: JSON nach Schema {...}
```

**Output Parsing**: Structured JSON with validation

#### 5.2.3 RAG for Company-Specific Knowledge

**Vector Store**: pgvector in PostgreSQL

**Indexed Content**:
- Past journal entries (anonymized amounts)
- Chart of accounts with descriptions
- Company-specific booking rules
- Vendor/product mappings

**Retrieval Strategy**:
1. Embed incoming invoice description
2. Retrieve top-5 similar past entries
3. Include in LLM context as examples
4. Apply few-shot learning

### 5.3 Bank Reconciliation Model

#### 5.3.1 Reference Extraction (NER/Regex)

**Patterns**:
```regex
# German invoice number patterns
RE[-/]?\d{4}[-/]?\d{4,8}
Rechnung\s*(?:Nr\.?|Nummer)?\s*:?\s*(\d+)
RG\s*[-/]?\s*(\d+)
```

**NER Model**: Fine-tuned spaCy for German financial entities

#### 5.3.2 Similarity Matching

**Features**:
- Amount similarity (normalized)
- Date proximity (days between invoice and payment)
- Text embedding similarity (reference vs invoice number)
- Partner match score

**Model**: Logistic regression on feature vector, threshold-based

### 5.4 Model Governance

| Aspect | Approach |
|--------|----------|
| Versioning | MLflow for model versioning, A/B testing support |
| Monitoring | Prediction confidence distribution, accuracy drift detection |
| Retraining | Weekly batch on corrections, immediate rules for critical issues |
| Explainability | SHAP values for ML, LLM explanations captured |
| Audit Trail | All predictions logged with inputs, outputs, confidence |

---

## 6. API Design

### 6.1 IAP-Style Architecture

Following Odoo's In-App Purchase pattern:

```
Odoo Instance                    Bookkeeping AI Service
+----------------+               +----------------------+
|                |   Request     |                      |
| Odoo Module    | ------------> | API Gateway          |
| (IAP Client)   |   + API Key   |                      |
|                |   + Payload   +----------------------+
|                |                         |
|                |               +----------------------+
|                | <------------ | Microservices        |
|                |   Response    | (Document, Predict,  |
|                |   + Credits   |  Reconcile, etc.)    |
+----------------+               +----------------------+
```

### 6.2 Authentication and Authorization

**API Key Structure**:
```
bkai_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx  (Production)
bkai_test_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx  (Sandbox)
```

**JWT Claims** (for internal service-to-service):
```json
{
  "sub": "tenant_uuid",
  "iss": "bookkeeping-ai",
  "exp": 1234567890,
  "scopes": ["document:write", "predict:read", "reconcile:write"]
}
```

### 6.3 API Versioning

**URL Pattern**: `/api/v1/...`

**Versioning Strategy**: URL-based major versions, header-based minor versions

**Header**: `X-API-Version: 1.2`

### 6.4 Rate Limiting

| Tier | Requests/min | Burst | Documents/month |
|------|-------------|-------|-----------------|
| Free | 10 | 20 | 100 |
| Starter | 60 | 120 | 1,000 |
| Professional | 300 | 600 | 10,000 |
| Enterprise | 1000 | 2000 | Unlimited |

### 6.5 Error Handling

**Standard Error Response**:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid invoice format",
    "details": [
      {"field": "invoice_date", "issue": "Date is in the future"}
    ],
    "request_id": "uuid",
    "documentation_url": "https://docs.bookkeeping-ai.com/errors/VALIDATION_ERROR"
  }
}
```

**Error Codes**:
| Code | HTTP Status | Description |
|------|-------------|-------------|
| AUTHENTICATION_ERROR | 401 | Invalid or missing API key |
| AUTHORIZATION_ERROR | 403 | Insufficient permissions |
| VALIDATION_ERROR | 400 | Invalid request payload |
| RATE_LIMIT_EXCEEDED | 429 | Too many requests |
| PROCESSING_ERROR | 500 | Internal processing failure |
| SERVICE_UNAVAILABLE | 503 | Temporary outage |

### 6.6 Complete API Specification

See Appendix A for full OpenAPI 3.0 specification.

---

## 7. Data Flow Diagrams

### 7.1 Invoice Processing Flow

```
                                    Bookkeeping AI Service
                                    +--------------------------------------------------+
+-------------+                     |                                                  |
| User        |                     |  +------------+     +------------+               |
| uploads     |                     |  |            |     |            |               |
| invoice     |                     |  | Document   |     | Prediction |               |
| in Odoo     |                     |  | Processing |     | Service    |               |
+------+------+                     |  |            |     |            |               |
       |                            |  +-----+------+     +-----+------+               |
       v                            |        |                  |                      |
+-------------+    POST             |        v                  |                      |
| Odoo        | /documents/process  |  +------------+           |                      |
| Bookkeeping | ------------------> |  | OCR/Parse  |           |                      |
| AI Module   |    {pdf_base64}     |  +-----+------+           |                      |
+------+------+                     |        |                  |                      |
       |                            |        v                  |                      |
       |                            |  +------------+           |                      |
       |                            |  | Extract    |           |                      |
       |                            |  | Entities   |           |                      |
       |                            |  +-----+------+           |                      |
       |                            |        |                  |                      |
       |                            |        v                  |                      |
       |                            |  +------------+    POST   |                      |
       |                            |  | Store      | --------> |                      |
       |                            |  | Extracted  |           v                      |
       |                            |  | Data       |    +------------+                |
       |                            |  +-----+------+    | Predict    |                |
       |                            |        |           | Account    |                |
       |                            |        |           | Move       |                |
       |                            |        |           +-----+------+                |
       |                            |        |                 |                       |
       |                            |        |                 v                       |
       |                            |        |           +------------+                |
       |                            |        |           | LLM/ML     |                |
       |                            |        |           | Inference  |                |
       |                            |        |           +-----+------+                |
       |                            |        |                 |                       |
       |                            |        v                 v                       |
       |         Response           |  +---------------------------+                   |
       | <------------------------- |  | Combine: Extracted Data   |                   |
       |    {extracted_data,        |  |        + Prediction       |                   |
       |     prediction,            |  +---------------------------+                   |
       |     confidence}            |                                                  |
       |                            +--------------------------------------------------+
       v
+-------------+
| Display     |
| in Odoo:    |
| - Draft     |
|   account   |
|   move      |
| - Confidence|
|   indicator |
| - Approve/  |
|   Edit UI   |
+-------------+
```

### 7.2 Bank Reconciliation Flow

```
+------------------+
| Bank Statement   |
| (MT940/CAMT.053) |
+--------+---------+
         |
         v
+------------------+     +-----------------------------------------+
| Odoo             |     | Bookkeeping AI Service                  |
| l10n_de_bank     |     |                                         |
| module imports   |     |  +------------------+                   |
| statement        |     |  | Statement Parser |                   |
+--------+---------+     |  +--------+---------+                   |
         |               |           |                             |
         | POST          |           v                             |
         | /reconcile/   |  +------------------+                   |
         | statement     |  | Normalize Lines  |                   |
         | ------------> |  +--------+---------+                   |
         |               |           |                             |
         |               |           v                             |
         |               |  +------------------+  +-------------+  |
         |               |  | For each line:   |  | Open Items  |  |
         |               |  |                  |  | from Odoo   |  |
         |               |  | 1. Rule match    |  | (passed in  |  |
         |               |  | 2. Fuzzy match   |  |  request)   |  |
         |               |  | 3. ML pattern    |  +-------------+  |
         |               |  +--------+---------+                   |
         |               |           |                             |
         |               |           v                             |
         |               |  +------------------+                   |
         |               |  | Generate         |                   |
         |               |  | Proposals        |                   |
         |               |  +--------+---------+                   |
         |               |           |                             |
         |  Response     |           |                             |
         | <------------------------+                              |
         |  {proposals}  |                                         |
         |               +-----------------------------------------+
         v
+------------------+
| Odoo displays    |
| proposals in     |
| reconciliation   |
| wizard           |
+--------+---------+
         |
         | User reviews,
         | confirms/edits
         v
+------------------+
| Odoo creates     |
| account.move     |
| entries          |
+------------------+
         |
         | POST /reconcile/feedback
         | (if user made corrections)
         v
+-----------------------------------------+
| Bookkeeping AI learns from feedback     |
+-----------------------------------------+
```

### 7.3 Periodic Closing Flow

```
+------------------+       +---------------------------------------+
| Accountant       |       | Bookkeeping AI Service                |
| initiates        |       |                                       |
| month-end close  |       |                                       |
+--------+---------+       |                                       |
         |                 |                                       |
         v                 |                                       |
+------------------+       |                                       |
| Odoo Closing     | GET   |  +------------------+                 |
| Wizard           | ----> |  | Checklist        |                 |
|                  | /closing/| Manager          |                 |
|                  | checklist +--------+---------+                |
+--------+---------+       |           |                           |
         |                 |           v                           |
         | <--------------------------+                            |
         | {checklist_items}|                                      |
         v                 |                                       |
+------------------+       |                                       |
| Show checklist   |       |                                       |
| in Odoo          |       |                                       |
+--------+---------+       |                                       |
         |                 |                                       |
         | User completes  |                                       |
         | items, then:    |                                       |
         |                 |                                       |
         v                 |                                       |
+------------------+ POST  |  +------------------+                 |
| Request          | ----> |  | Validation       |                 |
| Validation       | /closing/| Engine           |                 |
|                  | validate +--------+---------+                 |
+--------+---------+       |           |                           |
         |                 |           v                           |
         |                 |  +------------------+                 |
         |                 |  | Run checks:      |                 |
         |                 |  | - Balances       |                 |
         |                 |  | - VAT recon      |                 |
         |                 |  | - Cut-off        |                 |
         |                 |  +--------+---------+                 |
         |                 |           |                           |
         | <--------------------------+                            |
         | {validation_results,       |                            |
         |  suggested_entries}        |                            |
         v                 |                                       |
+------------------+       |                                       |
| Review results,  |       |                                       |
| approve entries  |       |                                       |
+--------+---------+       |                                       |
         |                 |                                       |
         | POST /closing/execute (approved entries)                |
         | ----> |  +------------------+                           |
         |       |  | Execute entries  |                           |
         |       |  | in Odoo via API  |                           |
         |       |  +--------+---------+                           |
         |                 |           |                           |
         | <--------------------------+                            |
         | {execution_result}         |                            |
         v                 +---------------------------------------+
+------------------+
| Period closed    |
| in Odoo          |
+------------------+
```

---

## 8. Odoo V19 Integration Strategy

### 8.1 Odoo Module Architecture

```
bookkeeping_ai/
|-- __init__.py
|-- __manifest__.py
|-- models/
|   |-- __init__.py
|   |-- res_config_settings.py     # Configuration
|   |-- account_move.py            # Extended account.move
|   |-- account_bank_statement.py  # Extended bank statement
|   |-- bookkeeping_ai_document.py # Document tracking
|   |-- bookkeeping_ai_prediction.py # Prediction records
|
|-- wizards/
|   |-- __init__.py
|   |-- document_process_wizard.py
|   |-- prediction_review_wizard.py
|   |-- reconciliation_wizard.py
|   |-- closing_wizard.py
|
|-- services/
|   |-- __init__.py
|   |-- api_client.py              # IAP-style API client
|   |-- document_service.py
|   |-- prediction_service.py
|   |-- reconciliation_service.py
|
|-- controllers/
|   |-- __init__.py
|   |-- webhook_controller.py      # Receive async results
|
|-- views/
|   |-- res_config_settings_views.xml
|   |-- account_move_views.xml
|   |-- document_views.xml
|   |-- wizard_views.xml
|   |-- menus.xml
|
|-- security/
|   |-- ir.model.access.csv
|   |-- bookkeeping_ai_security.xml
|
|-- data/
|   |-- default_mappings.xml       # Default account mappings
|
|-- static/
|   |-- description/
|   |   |-- icon.png
|   |   |-- index.html
|   |-- src/
|       |-- js/
|       |-- xml/
|       |-- scss/
```

### 8.2 Key Integration Points

#### 8.2.1 Document Upload Integration

**Trigger**: User uploads invoice attachment to `account.move` or via dedicated wizard

**Integration Code** (simplified):

```python
# models/account_move.py
class AccountMove(models.Model):
    _inherit = 'account.move'

    ai_prediction_id = fields.Many2one('bookkeeping.ai.prediction')
    ai_confidence = fields.Float(related='ai_prediction_id.confidence')
    ai_status = fields.Selection([
        ('pending', 'Pending'),
        ('processing', 'Processing'),
        ('completed', 'Completed'),
        ('failed', 'Failed'),
    ], default='pending')

    def action_process_with_ai(self):
        """Send document to Bookkeeping AI for processing."""
        self.ensure_one()
        service = self.env['bookkeeping.ai.service']

        for attachment in self.attachment_ids.filtered(
            lambda a: a.mimetype in ['application/pdf', 'application/xml']
        ):
            result = service.process_document(
                document=attachment.datas,
                document_type=attachment.mimetype,
                move_id=self.id,
            )

            if result.get('async'):
                self.ai_status = 'processing'
            else:
                self._apply_ai_prediction(result)

    def _apply_ai_prediction(self, prediction):
        """Apply AI prediction to the invoice."""
        # Create draft lines from prediction
        # User reviews and confirms
        pass
```

#### 8.2.2 Bank Reconciliation Integration

**Trigger**: Bank statement imported, user opens reconciliation wizard

```python
# wizards/reconciliation_wizard.py
class AIReconciliationWizard(models.TransientModel):
    _name = 'bookkeeping.ai.reconciliation.wizard'

    statement_line_ids = fields.Many2many('account.bank.statement.line')
    proposal_ids = fields.One2many('bookkeeping.ai.reconciliation.proposal', 'wizard_id')

    def action_get_ai_proposals(self):
        """Fetch AI reconciliation proposals."""
        service = self.env['bookkeeping.ai.service']

        # Gather open items for matching
        open_items = self._get_open_items()

        # Call AI service
        proposals = service.get_reconciliation_proposals(
            statement_lines=self._prepare_statement_lines(),
            open_items=open_items,
        )

        # Create proposal records
        for proposal in proposals:
            self.env['bookkeeping.ai.reconciliation.proposal'].create({
                'wizard_id': self.id,
                'statement_line_id': proposal['line_id'],
                'matched_move_ids': [(6, 0, proposal['matched_moves'])],
                'confidence': proposal['confidence'],
                'difference_handling': proposal['difference'],
            })
```

#### 8.2.3 API Client Service

```python
# services/api_client.py
import requests
from odoo import models, api, _
from odoo.exceptions import UserError

class BookkeepingAIService(models.AbstractModel):
    _name = 'bookkeeping.ai.service'
    _description = 'Bookkeeping AI API Client'

    @api.model
    def _get_api_config(self):
        """Get API configuration from settings."""
        params = self.env['ir.config_parameter'].sudo()
        return {
            'base_url': params.get_param('bookkeeping_ai.api_url'),
            'api_key': params.get_param('bookkeeping_ai.api_key'),
            'timeout': int(params.get_param('bookkeeping_ai.timeout', 30)),
        }

    def _make_request(self, method, endpoint, **kwargs):
        """Make API request with error handling."""
        config = self._get_api_config()

        headers = {
            'Authorization': f"Bearer {config['api_key']}",
            'Content-Type': 'application/json',
            'X-Odoo-DB': self.env.cr.dbname,
        }

        url = f"{config['base_url']}/{endpoint}"

        try:
            response = requests.request(
                method, url,
                headers=headers,
                timeout=config['timeout'],
                **kwargs
            )
            response.raise_for_status()
            return response.json()
        except requests.exceptions.Timeout:
            raise UserError(_("Bookkeeping AI service timeout. Please try again."))
        except requests.exceptions.HTTPError as e:
            error_data = e.response.json().get('error', {})
            raise UserError(_(
                "Bookkeeping AI error: %(message)s",
                message=error_data.get('message', str(e))
            ))

    def process_document(self, document, document_type, move_id=None):
        """Submit document for processing."""
        import base64

        payload = {
            'document': base64.b64encode(document).decode('utf-8'),
            'document_type': document_type,
            'reference_id': move_id,
            'chart_of_accounts': self._get_chart_type(),
            'callback_url': self._get_webhook_url('document_processed'),
        }

        return self._make_request('POST', 'api/v1/documents/process', json=payload)

    def get_prediction(self, extracted_data, context=None):
        """Get account move prediction."""
        payload = {
            'extracted_data': extracted_data,
            'context': context or {},
            'chart_of_accounts': self._get_chart_type(),
            'include_alternatives': True,
        }

        return self._make_request('POST', 'api/v1/predict/account-move', json=payload)
```

### 8.3 Webhook Handling

```python
# controllers/webhook_controller.py
from odoo import http
from odoo.http import request
import hmac
import hashlib

class BookkeepingAIWebhook(http.Controller):

    @http.route('/bookkeeping-ai/webhook/document', type='json', auth='public', csrf=False)
    def document_webhook(self, **kwargs):
        """Handle document processing completion."""
        # Verify webhook signature
        if not self._verify_signature(request):
            return {'error': 'Invalid signature'}

        data = request.jsonrequest

        # Find related document/move
        move = request.env['account.move'].sudo().browse(data.get('reference_id'))
        if move.exists():
            move._apply_ai_prediction(data.get('prediction'))

        return {'status': 'ok'}

    def _verify_signature(self, req):
        """Verify webhook signature using HMAC."""
        signature = req.httprequest.headers.get('X-Webhook-Signature')
        secret = request.env['ir.config_parameter'].sudo().get_param(
            'bookkeeping_ai.webhook_secret'
        )

        payload = req.httprequest.get_data()
        expected = hmac.new(
            secret.encode(), payload, hashlib.sha256
        ).hexdigest()

        return hmac.compare_digest(signature, expected)
```

### 8.4 User Interface Extensions

#### Prediction Confidence Indicator

```xml
<!-- views/account_move_views.xml -->
<record id="view_move_form_ai" model="ir.ui.view">
    <field name="name">account.move.form.ai</field>
    <field name="model">account.move</field>
    <field name="inherit_id" ref="account.view_move_form"/>
    <field name="arch" type="xml">
        <xpath expr="//header" position="inside">
            <button name="action_process_with_ai"
                    string="Process with AI"
                    type="object"
                    class="btn-primary"
                    invisible="move_type not in ('in_invoice', 'in_refund')"/>
        </xpath>

        <xpath expr="//sheet" position="before">
            <div class="alert alert-info"
                 invisible="not ai_prediction_id">
                <strong>AI Prediction</strong>
                <span invisible="ai_confidence &lt; 0.8" class="badge bg-success">
                    High Confidence (<field name="ai_confidence" widget="percentage"/>)
                </span>
                <span invisible="ai_confidence &gt;= 0.8 or ai_confidence &lt; 0.5"
                      class="badge bg-warning">
                    Medium Confidence (<field name="ai_confidence" widget="percentage"/>)
                </span>
                <span invisible="ai_confidence &gt;= 0.5" class="badge bg-danger">
                    Low Confidence (<field name="ai_confidence" widget="percentage"/>)
                </span>
                <button name="action_view_prediction_details" type="object"
                        string="View Details" class="btn-link"/>
            </div>
        </xpath>
    </field>
</record>
```

---

## 9. Security and Compliance

### 9.1 Data Security

| Layer | Measure |
|-------|---------|
| Transport | TLS 1.3 mandatory, certificate pinning optional |
| At Rest | AES-256 encryption for stored documents |
| API Keys | Hashed storage, automatic rotation support |
| PII Handling | Minimal retention, anonymization for ML training |

### 9.2 GoBD Compliance

| Requirement | Implementation |
|-------------|----------------|
| Unveraenderbarkeit | Immutable document storage, hash verification |
| Nachvollziehbarkeit | Complete audit trail of AI decisions |
| Ordnung | Systematic filing with timestamps |
| Zeitgerechtheit | Processing timestamps recorded |
| Richtigkeit | Human approval for posted entries |

### 9.3 GDPR Considerations

- **Data Minimization**: Only process necessary invoice data
- **Right to Erasure**: Support document deletion with audit trail
- **Data Portability**: Export functionality for all stored data
- **Processing Records**: Maintain records of all AI processing

### 9.4 Audit Trail

Every AI action is logged:

```json
{
  "timestamp": "2025-01-15T10:30:00Z",
  "action": "prediction_generated",
  "document_id": "uuid",
  "model_version": "v1.2.3",
  "input_hash": "sha256:...",
  "output_hash": "sha256:...",
  "confidence": 0.92,
  "user_action": "approved",
  "user_id": "user@company.de",
  "modifications": []
}
```

---

## 10. Phased Implementation Roadmap

### Phase 1: Foundation

**Objective**: Establish core infrastructure and basic document processing

**Deliverables**:
- [ ] Infrastructure setup (Kubernetes, PostgreSQL, Redis, MinIO)
- [ ] API Gateway configuration with authentication
- [ ] Document Processing Service MVP
  - [ ] PDF text extraction
  - [ ] Basic OCR integration (single provider)
  - [ ] ZUGFeRD/XRechnung XML parsing
- [ ] Odoo module scaffold
  - [ ] Configuration settings
  - [ ] API client service
  - [ ] Document upload wizard
- [ ] Basic extracted data display in Odoo

**Success Criteria**:
- Can upload PDF invoice to Odoo and see extracted fields
- API authentication and rate limiting functional
- Basic monitoring and logging operational

---

### Phase 2: Intelligent Prediction

**Objective**: Implement account move prediction with ML and LLM

**Deliverables**:
- [ ] Prediction Service implementation
  - [ ] Vector database setup (pgvector)
  - [ ] Historical booking embeddings
  - [ ] XGBoost classification model (baseline)
  - [ ] Claude integration for complex cases
- [ ] RAG pipeline for company-specific knowledge
- [ ] Odoo integration
  - [ ] Prediction display with confidence
  - [ ] One-click approval for high confidence
  - [ ] Edit interface for corrections
  - [ ] Feedback loop to service
- [ ] SKR03 and SKR04 support

**Success Criteria**:
- >80% accuracy on standard invoices (known vendors)
- <3 second prediction latency for simple cases
- Correction feedback captured and stored

---

### Phase 3: Bank Reconciliation

**Objective**: Automated bank statement matching

**Deliverables**:
- [ ] Statement Parser (MT940, CAMT.053)
- [ ] Rule-based matching engine
- [ ] Fuzzy matching with tolerance
- [ ] Skonto handling (German discount patterns)
- [ ] Odoo reconciliation wizard integration
- [ ] Proposal display with explanations
- [ ] Batch confirmation support

**Success Criteria**:
- >70% of statement lines matched automatically
- Skonto detection accuracy >90%
- User can process statement 5x faster than manual

---

### Phase 4: Asset and Accrual Management

**Objective**: Automated asset and accrual detection/processing

**Deliverables**:
- [ ] Asset detection logic (LLM-based)
- [ ] AfA-Tabellen integration (German depreciation tables)
- [ ] GWG handling (low-value assets)
- [ ] Depreciation schedule generation
- [ ] Accrual detection (subscriptions, prepayments)
- [ ] Multi-period allocation
- [ ] Integration with Odoo `account_asset` module

**Success Criteria**:
- Asset detection precision >85%
- Depreciation schedules HGB-compliant
- Accrual detection for common patterns (insurance, rent)

---

### Phase 5: Period Closing Assistant

**Objective**: Guided monthly and yearly closing

**Deliverables**:
- [ ] Closing checklist engine
- [ ] Validation rules (balance checks, cut-off, VAT recon)
- [ ] Automated closing entry suggestions
- [ ] UStVA data preparation
- [ ] Closing wizard in Odoo
- [ ] Progress tracking and reporting

**Success Criteria**:
- Complete monthly closing checklist coverage
- Validation catches common errors
- 50% reduction in closing time

---

### Phase 6: Advanced Features and Optimization

**Objective**: Performance, scale, and advanced capabilities

**Deliverables**:
- [ ] Model performance optimization
- [ ] Multi-tenant architecture refinements
- [ ] Advanced analytics dashboard
- [ ] Custom rule engine for tenant-specific logic
- [ ] Expanded document type support
- [ ] DATEV export integration
- [ ] ELSTER integration (UStVA submission)

**Success Criteria**:
- <1 second prediction for cached/similar cases
- Support 100+ concurrent tenants
- DATEV export functional for Steuerberater handoff

---

## 11. Appendices

### Appendix A: OpenAPI Specification (Excerpt)

```yaml
openapi: 3.0.3
info:
  title: Bookkeeping AI API
  version: 1.0.0
  description: AI-powered bookkeeping services for Odoo V19

servers:
  - url: https://api.bookkeeping-ai.com/v1
    description: Production

security:
  - BearerAuth: []

paths:
  /documents/process:
    post:
      summary: Process a document (invoice)
      operationId: processDocument
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DocumentProcessRequest'
      responses:
        '202':
          description: Processing started
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DocumentProcessResponse'
        '400':
          $ref: '#/components/responses/ValidationError'
        '401':
          $ref: '#/components/responses/AuthenticationError'

  /predict/account-move:
    post:
      summary: Predict journal entry
      operationId: predictAccountMove
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PredictionRequest'
      responses:
        '200':
          description: Prediction result
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PredictionResponse'

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: API Key

  schemas:
    DocumentProcessRequest:
      type: object
      required:
        - document
        - document_type
      properties:
        document:
          type: string
          format: byte
          description: Base64-encoded document
        document_type:
          type: string
          enum: [application/pdf, application/xml, image/png, image/jpeg]
        chart_of_accounts:
          type: string
          enum: [SKR03, SKR04]
        callback_url:
          type: string
          format: uri
```

### Appendix B: SKR03/SKR04 Account Mapping

| Category | SKR03 | SKR04 | Description |
|----------|-------|-------|-------------|
| Bank | 1200 | 1800 | Bank accounts |
| Receivables | 1400 | 1200 | Trade receivables |
| Payables | 1600 | 3300 | Trade payables |
| Input VAT 19% | 1576 | 1406 | Vorsteuer 19% |
| Input VAT 7% | 1571 | 1401 | Vorsteuer 7% |
| Output VAT 19% | 1776 | 3806 | Umsatzsteuer 19% |
| Output VAT 7% | 1771 | 3801 | Umsatzsteuer 7% |
| Goods Receipt 19% | 3400 | 5400 | Wareneingang 19% |
| Goods Receipt 7% | 3300 | 5300 | Wareneingang 7% |
| Office Supplies | 4930 | 6815 | Burobedarf |
| Bank Fees | 4970 | 6855 | Nebenkosten Geldverkehr |

### Appendix C: German Accounting Terms Glossary

| German | English | Context |
|--------|---------|---------|
| Buchungssatz | Journal Entry | The basic accounting record |
| Soll | Debit | Left side of T-account |
| Haben | Credit | Right side of T-account |
| Vorsteuer | Input VAT | VAT paid on purchases |
| Umsatzsteuer | Output VAT | VAT collected on sales |
| Skonto | Cash Discount | Early payment discount |
| Offene Posten (OP) | Open Items | Unpaid invoices |
| Rechnungsabgrenzung | Accruals/Deferrals | Period-end adjustments |
| Abschreibung (AfA) | Depreciation | Asset value reduction |
| GWG | Low-value asset | Geringwertige Wirtschaftsguter (<800 EUR) |
| Jahresabschluss | Annual Closing | Year-end financial statements |
| Bilanz | Balance Sheet | Statement of financial position |
| GuV | Income Statement | Profit and Loss statement |

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-12 | AI Project Manager | Initial architecture |

---

*This document serves as the technical blueprint for the Bookkeeping AI project. It should be reviewed and updated as the project evolves and new requirements emerge.*
