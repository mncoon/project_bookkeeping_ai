# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Bookkeeping AI for Odoo (targeting V19). A webservice-based system that automates accounting tasks through specialized AI agents.

## Core Components

### Document Processing
- **PDF/OCR Extraction**: Extract data from scanned/image-based invoices
- **XML Parsing**: Handle e-invoice standards (ZUGFeRD, Factur-X, XRechnung)
- **PDF Generation**: Create human-readable PDFs from XML invoices

### Account Move Prediction
- AI-powered prediction of journal entries based on extracted document content
- Uses both PDF text and structured XML data for accurate predictions

### Bank Reconciliation
- Automated bank statement matching
- Payment difference handling (write-offs, partial payments)

### Asset & Accrual Management
- Asset creation and depreciation handling
- Deferred revenue management
- Deferred expense management

### Period Closing
- Monthly closing assistance
- Yearly closing assistance

## API Design

JSON-based webservice API modeled after Odoo's In-App Purchase (IAP) architecture.

## Build & Development Commands

[To be added as the project is built]

## Architecture

Hybrid architecture with:
- **FastAPI AI Service**: Handles document processing, predictions, reconciliation
- **Odoo Connector Module**: Thin client module that integrates with Odoo V19

See detailed documentation:
- `TECHNICAL_ARCHITECTURE.md` - Full technical architecture
- `ARCHITECTURE_EVALUATION.md` - Architecture decision rationale
- `MODULE_UPDATE_DEPLOYMENT_STRATEGY.md` - Odoo module deployment and updates

## Module Update Scripts

Update scripts are located in `scripts/`:
- `update_bookkeeping_ai.sh` - Main update script for on-premise deployments
- `update_orchestrator.py` - Python orchestrator for SaaS rolling updates

Usage:
```bash
# On-premise single database update
./scripts/update_bookkeeping_ai.sh --version 19.0.1.2.0 --database mydb

# Multi-database update
./scripts/update_bookkeeping_ai.sh --version 19.0.1.2.0 --databases "db1,db2,db3"

# SaaS rolling update
python scripts/update_orchestrator.py --version 19.0.1.2.0 --management-db <url>
```
