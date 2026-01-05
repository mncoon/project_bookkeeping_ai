# Odoo Module Update and Deployment Strategy

**Project:** Bookkeeping AI for Odoo V19
**Date:** December 2025
**Author:** AI Project Manager
**Status:** Architecture Document

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Module Strategy Confirmation](#2-module-strategy-confirmation)
3. [Update Script Architecture](#3-update-script-architecture)
4. [Deployment Scenarios](#4-deployment-scenarios)
5. [Script Implementation](#5-script-implementation)
6. [Version Management](#6-version-management)
7. [Rollback Procedures](#7-rollback-procedures)
8. [Health Checks and Monitoring](#8-health-checks-and-monitoring)
9. [Security Considerations](#9-security-considerations)
10. [Appendix: Complete Script Examples](#10-appendix-complete-script-examples)

---

## 1. Executive Summary

This document defines the update and deployment strategy for the Bookkeeping AI Odoo module(s). Following our hybrid architecture decision, we maintain a clear separation:

- **AI Service**: FastAPI-based microservices (updated independently)
- **Odoo Module**: Thin connector module(s) that integrate with Odoo V19

**Key Principles:**
1. Minimize disruption to customer operations during updates
2. Support both automated (SaaS) and manual (on-premise) deployment
3. Maintain backward compatibility within major versions
4. Enable rapid rollback if issues are detected
5. Leverage Odoo's native module upgrade mechanism

---

## 2. Module Strategy Confirmation

### 2.1 Thin Connector Module Approach

**Confirmed Strategy:** Create lightweight Odoo module(s) that:

| Responsibility | Implementation | Rationale |
|---------------|----------------|-----------|
| Extend existing models | Add fields to `account.move`, `account.bank.statement.line` | Store AI predictions, confidence scores, processing status |
| Add UI components | Wizards, views, buttons | User interaction for AI features |
| Handle API communication | Service classes with HTTP client | IAP-style communication with AI service |
| Process webhooks | Controller endpoints | Receive async results from AI service |
| Manage configuration | Settings model + views | API keys, preferences, feature flags |

### 2.2 Module Structure

```
bookkeeping_ai/
|-- __init__.py
|-- __manifest__.py
|
|-- models/
|   |-- __init__.py
|   |-- res_config_settings.py      # Configuration (API URL, keys, preferences)
|   |-- account_move.py             # Extended: ai_prediction_id, ai_confidence, ai_status
|   |-- account_move_line.py        # Extended: ai_suggested, ai_original_account
|   |-- account_bank_statement_line.py  # Extended: ai_match_proposals
|   |-- bookkeeping_ai_document.py  # Document tracking (uploaded docs, OCR status)
|   |-- bookkeeping_ai_prediction.py    # Prediction records (audit trail)
|   |-- bookkeeping_ai_job.py       # Async job tracking
|
|-- wizards/
|   |-- __init__.py
|   |-- document_upload_wizard.py   # Upload and process documents
|   |-- prediction_review_wizard.py # Review/approve AI predictions
|   |-- reconciliation_wizard.py    # AI-assisted bank reconciliation
|   |-- bulk_process_wizard.py      # Batch processing
|
|-- services/
|   |-- __init__.py
|   |-- api_client.py               # Core HTTP client (sync/async)
|   |-- document_service.py         # Document processing logic
|   |-- prediction_service.py       # Account prediction logic
|   |-- reconciliation_service.py   # Bank matching logic
|   |-- webhook_handler.py          # Webhook processing logic
|
|-- controllers/
|   |-- __init__.py
|   |-- main.py                     # Health check, version info
|   |-- webhook_controller.py       # Webhook endpoints
|
|-- views/
|   |-- res_config_settings_views.xml
|   |-- account_move_views.xml
|   |-- account_bank_statement_views.xml
|   |-- document_views.xml
|   |-- prediction_views.xml
|   |-- wizard_views.xml
|   |-- menus.xml
|
|-- security/
|   |-- ir.model.access.csv
|   |-- bookkeeping_ai_security.xml
|
|-- data/
|   |-- mail_templates.xml          # Notification templates
|   |-- cron_jobs.xml               # Scheduled tasks
|   |-- default_config.xml          # Default settings
|
|-- migrations/                     # Database migration scripts
|   |-- 19.0.1.1.0/
|   |   |-- pre-migrate.py
|   |   |-- post-migrate.py
|   |-- 19.0.1.2.0/
|       |-- pre-migrate.py
|       |-- post-migrate.py
|
|-- static/
|   |-- description/
|   |   |-- icon.png
|   |   |-- index.html
|   |-- src/
|       |-- js/
|       |   |-- ai_prediction_widget.js
|       |   |-- confidence_indicator.js
|       |-- xml/
|       |   |-- templates.xml
|       |-- scss/
|           |-- bookkeeping_ai.scss
|
|-- tests/
|   |-- __init__.py
|   |-- test_api_client.py
|   |-- test_prediction_flow.py
|   |-- test_webhook_handler.py
|
|-- i18n/
    |-- de.po                       # German translations
    |-- bookkeeping_ai.pot          # Translation template
```

### 2.3 Model Extensions (Minimal Footprint)

**account.move extensions:**
```python
class AccountMove(models.Model):
    _inherit = 'account.move'

    # AI Processing Fields
    ai_document_id = fields.Many2one(
        'bookkeeping.ai.document',
        string='AI Document',
        copy=False,
    )
    ai_prediction_id = fields.Many2one(
        'bookkeeping.ai.prediction',
        string='AI Prediction',
        copy=False,
    )
    ai_confidence = fields.Float(
        related='ai_prediction_id.confidence',
        string='AI Confidence',
        store=True,
    )
    ai_status = fields.Selection([
        ('none', 'Not Processed'),
        ('pending', 'Pending'),
        ('processing', 'Processing'),
        ('completed', 'Completed'),
        ('failed', 'Failed'),
        ('approved', 'Approved'),
        ('rejected', 'Rejected'),
    ], default='none', string='AI Status', copy=False)
    ai_processed_at = fields.Datetime(
        string='AI Processed At',
        copy=False,
    )
```

---

## 3. Update Script Architecture

### 3.1 Architecture Overview

```
+------------------------------------------------------------------+
|                       UPDATE ORCHESTRATOR                         |
|                                                                   |
|  +------------------+  +------------------+  +------------------+ |
|  | Pre-Update       |  | Core Update      |  | Post-Update      | |
|  | Checks           |  | Execution        |  | Validation       | |
|  +------------------+  +------------------+  +------------------+ |
|                                                                   |
+------------------------------------------------------------------+
         |                      |                      |
         v                      v                      v
+------------------+   +------------------+   +------------------+
| Health Check     |   | Backup Creation  |   | Smoke Tests      |
| Version Check    |   | Module Download  |   | Rollback Check   |
| Dependency Check |   | Odoo -u Execute  |   | Notification     |
| Disk Space       |   | Migration Scripts|   | Monitoring       |
+------------------+   +------------------+   +------------------+
```

### 3.2 Update Workflow

```
                            START
                              |
                              v
                    +------------------+
                    | 1. Pre-flight    |
                    |    Checks        |
                    +--------+---------+
                             |
            +----------------+----------------+
            |                                 |
            v                                 v
    [Checks Pass]                    [Checks Fail]
            |                                 |
            v                                 v
    +------------------+              +------------------+
    | 2. Create Backup |              | Abort & Report   |
    +--------+---------+              +------------------+
             |
             v
    +------------------+
    | 3. Download New  |
    |    Module Version|
    +--------+---------+
             |
             v
    +------------------+
    | 4. Run Pre-      |
    |    Migrate Hook  |
    +--------+---------+
             |
             v
    +------------------+
    | 5. Execute       |
    |    odoo -u       |
    +--------+---------+
             |
             v
    +------------------+
    | 6. Run Post-     |
    |    Migrate Hook  |
    +--------+---------+
             |
             v
    +------------------+
    | 7. Health Check  |
    +--------+---------+
             |
      +------+------+
      |             |
      v             v
  [Pass]        [Fail]
      |             |
      v             v
+----------+  +------------------+
| Complete |  | 8. Rollback      |
| & Notify |  +--------+---------+
+----------+           |
                       v
              +------------------+
              | 9. Restore       |
              |    Backup        |
              +--------+---------+
                       |
                       v
              +------------------+
              | 10. Alert &      |
              |     Escalate     |
              +------------------+
```

### 3.3 Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Update mechanism | Odoo native `-u` | Leverages Odoo's ORM migrations, tested path |
| Backup strategy | Full database + filestore | Complete state for rollback |
| Rollback method | Database restore | Fastest, most reliable recovery |
| Update trigger | Script (push) or API (pull) | Supports both SaaS and on-prem |
| Downtime model | Brief restart required | Odoo module updates require restart |

---

## 4. Deployment Scenarios

### 4.1 On-Premise Single Instance

**Characteristics:**
- Customer manages their own Odoo server
- Direct SSH/console access
- Manual or semi-automated updates

**Update Process:**
```bash
# Customer or partner executes:
./update_bookkeeping_ai.sh --version 1.2.0

# Script handles:
# 1. Download module from repository/package server
# 2. Backup database
# 3. Update module files
# 4. Run odoo -u bookkeeping_ai -d <database>
# 5. Validate and report
```

**Deployment Diagram:**
```
+------------------------------------------------------------------+
|                     CUSTOMER INFRASTRUCTURE                       |
|                                                                   |
|  +----------------------------------------------------------+    |
|  |                    ODOO SERVER                            |    |
|  |                                                            |    |
|  |  +------------------+  +------------------+                |    |
|  |  | Odoo V19         |  | PostgreSQL       |                |    |
|  |  | + bookkeeping_ai |  | (Odoo DB)        |                |    |
|  |  +--------+---------+  +------------------+                |    |
|  |           |                                                |    |
|  |           | HTTPS                                          |    |
|  +----------------------------------------------------------+    |
|              |                                                    |
+--------------+----------------------------------------------------+
               |
               v
+------------------------------------------------------------------+
|                    BOOKKEEPING AI SERVICE                         |
|                      (Cloud-hosted)                               |
+------------------------------------------------------------------+
```

### 4.2 Multi-Instance (Multiple Databases)

**Characteristics:**
- Customer has multiple Odoo databases (e.g., production, staging, test)
- Or multiple companies with separate databases
- Need to update all instances consistently

**Update Process:**
```bash
# Central update script with multi-DB support:
./update_bookkeeping_ai.sh \
    --version 1.2.0 \
    --databases "company_a,company_b,company_c" \
    --parallel 2  # Update 2 DBs at a time
```

**Update Sequence:**
```
+------------------+     +------------------+     +------------------+
|  Database A      |     |  Database B      |     |  Database C      |
|  (Production)    |     |  (Production)    |     |  (Staging)       |
+--------+---------+     +--------+---------+     +--------+---------+
         |                        |                        |
         |   Sequential or        |                        |
         |   Parallel Update      |                        |
         v                        v                        v
   +----------+            +----------+            +----------+
   | Update A |            | Update B |            | Update C |
   +----------+            +----------+            +----------+
         |                        |                        |
         +------------------------+------------------------+
                                  |
                                  v
                        +------------------+
                        | Consolidated     |
                        | Report           |
                        +------------------+
```

### 4.3 SaaS / Hosted Model

**Characteristics:**
- We host and manage Odoo instances for customers
- Centralized update deployment
- Minimal customer involvement

**Architecture:**
```
+------------------------------------------------------------------+
|                    MANAGEMENT PLANE                               |
|                                                                   |
|  +------------------+  +------------------+  +------------------+ |
|  | Update           |  | Monitoring       |  | Customer         | |
|  | Orchestrator     |  | Dashboard        |  | Portal           | |
|  +--------+---------+  +------------------+  +------------------+ |
|           |                                                       |
+-----------+-------------------------------------------------------+
            |
            v
+------------------------------------------------------------------+
|                    TENANT INFRASTRUCTURE                          |
|                                                                   |
|  +------------------+  +------------------+  +------------------+ |
|  | Tenant A         |  | Tenant B         |  | Tenant N         | |
|  | Odoo Instance    |  | Odoo Instance    |  | Odoo Instance    | |
|  | + bookkeeping_ai |  | + bookkeeping_ai |  | + bookkeeping_ai | |
|  +------------------+  +------------------+  +------------------+ |
|                                                                   |
+------------------------------------------------------------------+
            |
            v
+------------------------------------------------------------------+
|                    SHARED AI SERVICE                              |
|                                                                   |
|  +------------------+  +------------------+  +------------------+ |
|  | Document Svc     |  | Prediction Svc   |  | Reconciliation   | |
|  | (Multi-tenant)   |  | (Multi-tenant)   |  | Svc              | |
|  +------------------+  +------------------+  +------------------+ |
+------------------------------------------------------------------+
```

**Update Process:**
```
1. Schedule update window (e.g., Sunday 02:00-04:00 CET)
2. Notify affected customers 7 days in advance
3. For each tenant (in priority order):
   a. Enter maintenance mode
   b. Create backup (streamed to object storage)
   c. Pull new module version
   d. Execute update
   e. Run smoke tests
   f. Exit maintenance mode or rollback
4. Generate consolidated report
5. Send completion notifications
```

**Rolling Update Strategy:**
```python
# Pseudo-code for SaaS rolling update
def rolling_update(tenants: List[Tenant], new_version: str):
    """
    Update tenants in batches to minimize risk and blast radius.
    """
    # Sort tenants by priority (staging first, then small, then large)
    sorted_tenants = sort_by_update_priority(tenants)

    # Batch size depends on infrastructure capacity
    batch_size = 10

    for batch in chunked(sorted_tenants, batch_size):
        results = parallel_update(batch, new_version)

        # Check batch results
        failures = [r for r in results if r.status == 'failed']

        if len(failures) > batch_size * 0.2:  # >20% failure rate
            # Stop rollout, investigate
            pause_rollout()
            alert_oncall_team(failures)
            return

        # Rollback individual failures
        for failure in failures:
            rollback_tenant(failure.tenant)
            schedule_manual_review(failure)

    # All tenants updated successfully
    send_completion_report()
```

---

## 5. Script Implementation

### 5.1 Main Update Script (Bash)

**File: `scripts/update_bookkeeping_ai.sh`**

```bash
#!/bin/bash
#
# Bookkeeping AI Module Update Script
#
# Usage: ./update_bookkeeping_ai.sh [OPTIONS]
#
# Options:
#   --version VERSION     Target module version (required)
#   --database DB_NAME    Database name (default: from odoo.conf)
#   --databases DB_LIST   Comma-separated list of databases
#   --odoo-bin PATH       Path to odoo-bin (default: /opt/odoo/odoo-bin)
#   --config PATH         Path to odoo.conf (default: /etc/odoo/odoo.conf)
#   --addons-path PATH    Addons path (default: from odoo.conf)
#   --backup-dir PATH     Backup directory (default: /var/backups/odoo)
#   --module-source URL   Module package URL or local path
#   --skip-backup         Skip database backup (not recommended)
#   --skip-health-check   Skip post-update health check
#   --dry-run             Show what would be done without executing
#   --force               Force update even if version is same
#   --rollback-on-fail    Automatically rollback on failure (default: true)
#   --notify EMAIL        Send notification to email
#   --log-file PATH       Log file path (default: /var/log/bookkeeping_ai_update.log)
#   --verbose             Verbose output
#   --help                Show this help message
#

set -euo pipefail

# =============================================================================
# Configuration
# =============================================================================

SCRIPT_VERSION="1.0.0"
SCRIPT_NAME="$(basename "$0")"
SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"

# Defaults
DEFAULT_ODOO_BIN="/opt/odoo/odoo-bin"
DEFAULT_CONFIG="/etc/odoo/odoo.conf"
DEFAULT_BACKUP_DIR="/var/backups/odoo"
DEFAULT_LOG_FILE="/var/log/bookkeeping_ai_update.log"
MODULE_NAME="bookkeeping_ai"

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m' # No Color

# =============================================================================
# Logging Functions
# =============================================================================

log() {
    local level="$1"
    shift
    local message="$*"
    local timestamp
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')

    echo "[$timestamp] [$level] $message" >> "$LOG_FILE"

    case "$level" in
        INFO)  echo -e "${BLUE}[INFO]${NC} $message" ;;
        WARN)  echo -e "${YELLOW}[WARN]${NC} $message" ;;
        ERROR) echo -e "${RED}[ERROR]${NC} $message" ;;
        OK)    echo -e "${GREEN}[OK]${NC} $message" ;;
    esac
}

log_info()  { log "INFO" "$@"; }
log_warn()  { log "WARN" "$@"; }
log_error() { log "ERROR" "$@"; }
log_ok()    { log "OK" "$@"; }

# =============================================================================
# Utility Functions
# =============================================================================

die() {
    log_error "$@"
    exit 1
}

check_command() {
    command -v "$1" &> /dev/null || die "Required command not found: $1"
}

get_config_value() {
    local key="$1"
    local config_file="$2"
    grep -E "^${key}\s*=" "$config_file" | sed 's/.*=\s*//' | tr -d ' '
}

get_current_module_version() {
    local db_name="$1"
    local config="$2"

    # Query Odoo database for current module version
    local db_host db_port db_user db_password
    db_host=$(get_config_value "db_host" "$config")
    db_port=$(get_config_value "db_port" "$config")
    db_user=$(get_config_value "db_user" "$config")
    db_password=$(get_config_value "db_password" "$config")

    PGPASSWORD="$db_password" psql -h "${db_host:-localhost}" -p "${db_port:-5432}" \
        -U "$db_user" -d "$db_name" -t -c \
        "SELECT installed_version FROM ir_module_module WHERE name='$MODULE_NAME';" \
        2>/dev/null | tr -d ' '
}

# =============================================================================
# Pre-flight Checks
# =============================================================================

preflight_checks() {
    log_info "Running pre-flight checks..."

    # Check required commands
    check_command "psql"
    check_command "pg_dump"
    check_command "python3"

    # Check Odoo binary
    [[ -x "$ODOO_BIN" ]] || die "Odoo binary not found or not executable: $ODOO_BIN"

    # Check config file
    [[ -f "$CONFIG_FILE" ]] || die "Odoo config file not found: $CONFIG_FILE"

    # Check backup directory
    if [[ "$SKIP_BACKUP" != "true" ]]; then
        mkdir -p "$BACKUP_DIR" || die "Cannot create backup directory: $BACKUP_DIR"

        # Check disk space (need at least 2x database size)
        local available_space required_space
        available_space=$(df -B1 "$BACKUP_DIR" | tail -1 | awk '{print $4}')
        required_space=$((2 * 1024 * 1024 * 1024))  # 2GB minimum

        if (( available_space < required_space )); then
            die "Insufficient disk space in $BACKUP_DIR (need at least 2GB free)"
        fi
    fi

    # Check if Odoo is running
    if pgrep -f "odoo-bin\|odoo.py" > /dev/null; then
        log_warn "Odoo is currently running. It will be restarted during update."
    fi

    # Check database connectivity
    for db in "${DATABASES[@]}"; do
        log_info "Checking database connectivity: $db"
        local current_version
        current_version=$(get_current_module_version "$db" "$CONFIG_FILE")

        if [[ -z "$current_version" ]]; then
            log_warn "Module $MODULE_NAME not found in database $db (will be installed)"
        else
            log_info "Current module version in $db: $current_version"

            if [[ "$current_version" == "$TARGET_VERSION" && "$FORCE" != "true" ]]; then
                log_warn "Database $db already at version $TARGET_VERSION (use --force to update anyway)"
            fi
        fi
    done

    log_ok "Pre-flight checks passed"
}

# =============================================================================
# Backup Functions
# =============================================================================

create_backup() {
    local db_name="$1"
    local backup_path="$2"

    log_info "Creating backup for database: $db_name"

    local db_host db_port db_user db_password
    db_host=$(get_config_value "db_host" "$CONFIG_FILE")
    db_port=$(get_config_value "db_port" "$CONFIG_FILE")
    db_user=$(get_config_value "db_user" "$CONFIG_FILE")
    db_password=$(get_config_value "db_password" "$CONFIG_FILE")

    local backup_file="${backup_path}/${db_name}_$(date +%Y%m%d_%H%M%S).dump"

    log_info "Backup file: $backup_file"

    PGPASSWORD="$db_password" pg_dump \
        -h "${db_host:-localhost}" \
        -p "${db_port:-5432}" \
        -U "$db_user" \
        -Fc \
        -f "$backup_file" \
        "$db_name" \
        || die "Backup failed for database: $db_name"

    # Also backup filestore if exists
    local data_dir filestore_path
    data_dir=$(get_config_value "data_dir" "$CONFIG_FILE")
    filestore_path="${data_dir:-/var/lib/odoo}/filestore/${db_name}"

    if [[ -d "$filestore_path" ]]; then
        local filestore_backup="${backup_path}/${db_name}_filestore_$(date +%Y%m%d_%H%M%S).tar.gz"
        log_info "Backing up filestore: $filestore_path"
        tar -czf "$filestore_backup" -C "$(dirname "$filestore_path")" "$(basename "$filestore_path")" \
            || log_warn "Filestore backup failed (continuing)"
    fi

    log_ok "Backup completed: $backup_file"
    echo "$backup_file"
}

restore_backup() {
    local db_name="$1"
    local backup_file="$2"

    log_info "Restoring database $db_name from backup: $backup_file"

    local db_host db_port db_user db_password
    db_host=$(get_config_value "db_host" "$CONFIG_FILE")
    db_port=$(get_config_value "db_port" "$CONFIG_FILE")
    db_user=$(get_config_value "db_user" "$CONFIG_FILE")
    db_password=$(get_config_value "db_password" "$CONFIG_FILE")

    # Drop existing connections
    PGPASSWORD="$db_password" psql \
        -h "${db_host:-localhost}" \
        -p "${db_port:-5432}" \
        -U "$db_user" \
        -d "postgres" \
        -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname='$db_name';" \
        2>/dev/null || true

    # Drop and recreate database
    PGPASSWORD="$db_password" dropdb \
        -h "${db_host:-localhost}" \
        -p "${db_port:-5432}" \
        -U "$db_user" \
        "$db_name" 2>/dev/null || true

    PGPASSWORD="$db_password" createdb \
        -h "${db_host:-localhost}" \
        -p "${db_port:-5432}" \
        -U "$db_user" \
        "$db_name" \
        || die "Failed to create database for restore"

    # Restore from backup
    PGPASSWORD="$db_password" pg_restore \
        -h "${db_host:-localhost}" \
        -p "${db_port:-5432}" \
        -U "$db_user" \
        -d "$db_name" \
        --no-owner \
        "$backup_file" \
        || die "Restore failed for database: $db_name"

    log_ok "Database restored successfully: $db_name"
}

# =============================================================================
# Module Update Functions
# =============================================================================

download_module() {
    local source="$1"
    local target_dir="$2"

    log_info "Downloading module from: $source"

    local module_dir="${target_dir}/${MODULE_NAME}"

    # Remove old version
    if [[ -d "$module_dir" ]]; then
        log_info "Removing existing module directory"
        rm -rf "$module_dir"
    fi

    if [[ "$source" == http* ]]; then
        # Download from URL
        local temp_file
        temp_file=$(mktemp)

        curl -fsSL "$source" -o "$temp_file" \
            || die "Failed to download module from: $source"

        # Extract (assumes tar.gz or zip)
        if [[ "$source" == *.tar.gz ]]; then
            tar -xzf "$temp_file" -C "$target_dir"
        elif [[ "$source" == *.zip ]]; then
            unzip -q "$temp_file" -d "$target_dir"
        else
            die "Unknown archive format: $source"
        fi

        rm -f "$temp_file"
    else
        # Copy from local path
        cp -r "$source" "$target_dir/"
    fi

    # Verify module structure
    [[ -f "${module_dir}/__manifest__.py" ]] \
        || die "Invalid module: __manifest__.py not found"

    log_ok "Module downloaded successfully"
}

run_pre_migrate() {
    local db_name="$1"
    local target_version="$2"
    local addons_path="$3"

    local migration_dir="${addons_path}/${MODULE_NAME}/migrations/${target_version}"
    local pre_script="${migration_dir}/pre-migrate.py"

    if [[ -f "$pre_script" ]]; then
        log_info "Running pre-migration script: $pre_script"

        python3 "$pre_script" "$db_name" "$CONFIG_FILE" \
            || die "Pre-migration script failed"

        log_ok "Pre-migration completed"
    else
        log_info "No pre-migration script found for version $target_version"
    fi
}

run_post_migrate() {
    local db_name="$1"
    local target_version="$2"
    local addons_path="$3"

    local migration_dir="${addons_path}/${MODULE_NAME}/migrations/${target_version}"
    local post_script="${migration_dir}/post-migrate.py"

    if [[ -f "$post_script" ]]; then
        log_info "Running post-migration script: $post_script"

        python3 "$post_script" "$db_name" "$CONFIG_FILE" \
            || die "Post-migration script failed"

        log_ok "Post-migration completed"
    else
        log_info "No post-migration script found for version $target_version"
    fi
}

update_module() {
    local db_name="$1"

    log_info "Updating module in database: $db_name"

    # Stop Odoo if running via systemd
    if systemctl is-active --quiet odoo 2>/dev/null; then
        log_info "Stopping Odoo service..."
        systemctl stop odoo || log_warn "Failed to stop Odoo service"
    fi

    # Run Odoo update
    log_info "Executing: $ODOO_BIN -c $CONFIG_FILE -d $db_name -u $MODULE_NAME --stop-after-init"

    "$ODOO_BIN" \
        -c "$CONFIG_FILE" \
        -d "$db_name" \
        -u "$MODULE_NAME" \
        --stop-after-init \
        --log-level=warn \
        2>&1 | tee -a "$LOG_FILE"

    local exit_code=${PIPESTATUS[0]}

    if [[ $exit_code -ne 0 ]]; then
        log_error "Module update failed with exit code: $exit_code"
        return 1
    fi

    log_ok "Module updated successfully in database: $db_name"
}

# =============================================================================
# Health Check Functions
# =============================================================================

run_health_check() {
    local db_name="$1"

    log_info "Running health checks for database: $db_name"

    # Check 1: Module installed and version correct
    local installed_version
    installed_version=$(get_current_module_version "$db_name" "$CONFIG_FILE")

    if [[ "$installed_version" != "$TARGET_VERSION" ]]; then
        log_error "Version mismatch: expected $TARGET_VERSION, got $installed_version"
        return 1
    fi
    log_ok "Module version verified: $installed_version"

    # Check 2: Module state is 'installed'
    local db_host db_port db_user db_password
    db_host=$(get_config_value "db_host" "$CONFIG_FILE")
    db_port=$(get_config_value "db_port" "$CONFIG_FILE")
    db_user=$(get_config_value "db_user" "$CONFIG_FILE")
    db_password=$(get_config_value "db_password" "$CONFIG_FILE")

    local module_state
    module_state=$(PGPASSWORD="$db_password" psql \
        -h "${db_host:-localhost}" \
        -p "${db_port:-5432}" \
        -U "$db_user" \
        -d "$db_name" \
        -t -c "SELECT state FROM ir_module_module WHERE name='$MODULE_NAME';" \
        | tr -d ' ')

    if [[ "$module_state" != "installed" ]]; then
        log_error "Module state is not 'installed': $module_state"
        return 1
    fi
    log_ok "Module state verified: $module_state"

    # Check 3: No pending data migrations
    local pending_migrations
    pending_migrations=$(PGPASSWORD="$db_password" psql \
        -h "${db_host:-localhost}" \
        -p "${db_port:-5432}" \
        -U "$db_user" \
        -d "$db_name" \
        -t -c "SELECT COUNT(*) FROM ir_module_module WHERE state='to upgrade' OR state='to install';" \
        | tr -d ' ')

    if [[ "$pending_migrations" != "0" ]]; then
        log_warn "Pending module operations detected: $pending_migrations"
    fi

    # Check 4: Test API client connectivity (if module provides health endpoint)
    # This would call a custom endpoint in the Odoo module
    log_info "Health checks completed"

    return 0
}

# =============================================================================
# Notification Functions
# =============================================================================

send_notification() {
    local status="$1"
    local message="$2"

    if [[ -n "$NOTIFY_EMAIL" ]]; then
        log_info "Sending notification to: $NOTIFY_EMAIL"

        local subject="[Bookkeeping AI] Module Update: $status"
        local body="
Update Status: $status
Target Version: $TARGET_VERSION
Databases: ${DATABASES[*]}
Timestamp: $(date)

$message

Log file: $LOG_FILE
"
        echo "$body" | mail -s "$subject" "$NOTIFY_EMAIL" 2>/dev/null \
            || log_warn "Failed to send email notification"
    fi
}

# =============================================================================
# Main Update Process
# =============================================================================

main() {
    # Parse arguments
    parse_arguments "$@"

    log_info "=========================================="
    log_info "Bookkeeping AI Module Update Script v$SCRIPT_VERSION"
    log_info "Target Version: $TARGET_VERSION"
    log_info "Databases: ${DATABASES[*]}"
    log_info "=========================================="

    # Dry run mode
    if [[ "$DRY_RUN" == "true" ]]; then
        log_info "DRY RUN MODE - No changes will be made"
        preflight_checks
        log_info "Dry run completed successfully"
        exit 0
    fi

    # Pre-flight checks
    preflight_checks

    # Track results
    declare -A BACKUP_FILES
    declare -A UPDATE_RESULTS

    # Process each database
    for db_name in "${DATABASES[@]}"; do
        log_info "=========================================="
        log_info "Processing database: $db_name"
        log_info "=========================================="

        # Create backup
        if [[ "$SKIP_BACKUP" != "true" ]]; then
            BACKUP_FILES[$db_name]=$(create_backup "$db_name" "$BACKUP_DIR")
        fi

        # Download/update module files
        if [[ -n "$MODULE_SOURCE" ]]; then
            download_module "$MODULE_SOURCE" "$ADDONS_PATH"
        fi

        # Run pre-migration
        run_pre_migrate "$db_name" "$TARGET_VERSION" "$ADDONS_PATH"

        # Update module
        if update_module "$db_name"; then
            # Run post-migration
            run_post_migrate "$db_name" "$TARGET_VERSION" "$ADDONS_PATH"

            # Health check
            if [[ "$SKIP_HEALTH_CHECK" != "true" ]]; then
                if run_health_check "$db_name"; then
                    UPDATE_RESULTS[$db_name]="SUCCESS"
                    log_ok "Update completed successfully for: $db_name"
                else
                    UPDATE_RESULTS[$db_name]="HEALTH_CHECK_FAILED"
                    log_error "Health check failed for: $db_name"

                    if [[ "$ROLLBACK_ON_FAIL" == "true" && -n "${BACKUP_FILES[$db_name]:-}" ]]; then
                        log_info "Initiating rollback..."
                        restore_backup "$db_name" "${BACKUP_FILES[$db_name]}"
                        UPDATE_RESULTS[$db_name]="ROLLED_BACK"
                    fi
                fi
            else
                UPDATE_RESULTS[$db_name]="SUCCESS_NO_CHECK"
            fi
        else
            UPDATE_RESULTS[$db_name]="UPDATE_FAILED"
            log_error "Update failed for: $db_name"

            if [[ "$ROLLBACK_ON_FAIL" == "true" && -n "${BACKUP_FILES[$db_name]:-}" ]]; then
                log_info "Initiating rollback..."
                restore_backup "$db_name" "${BACKUP_FILES[$db_name]}"
                UPDATE_RESULTS[$db_name]="ROLLED_BACK"
            fi
        fi
    done

    # Restart Odoo if it was stopped
    if systemctl is-enabled --quiet odoo 2>/dev/null; then
        log_info "Starting Odoo service..."
        systemctl start odoo || log_warn "Failed to start Odoo service"
    fi

    # Summary
    log_info "=========================================="
    log_info "UPDATE SUMMARY"
    log_info "=========================================="

    local any_failed=false
    for db_name in "${!UPDATE_RESULTS[@]}"; do
        local result="${UPDATE_RESULTS[$db_name]}"
        log_info "$db_name: $result"

        if [[ "$result" != "SUCCESS" && "$result" != "SUCCESS_NO_CHECK" ]]; then
            any_failed=true
        fi
    done

    # Send notification
    if [[ "$any_failed" == "true" ]]; then
        send_notification "PARTIAL_FAILURE" "Some databases failed to update. See log for details."
        exit 1
    else
        send_notification "SUCCESS" "All databases updated successfully to version $TARGET_VERSION."
        exit 0
    fi
}

# =============================================================================
# Argument Parsing
# =============================================================================

parse_arguments() {
    TARGET_VERSION=""
    DATABASES=()
    ODOO_BIN="$DEFAULT_ODOO_BIN"
    CONFIG_FILE="$DEFAULT_CONFIG"
    ADDONS_PATH=""
    BACKUP_DIR="$DEFAULT_BACKUP_DIR"
    MODULE_SOURCE=""
    SKIP_BACKUP="false"
    SKIP_HEALTH_CHECK="false"
    DRY_RUN="false"
    FORCE="false"
    ROLLBACK_ON_FAIL="true"
    NOTIFY_EMAIL=""
    LOG_FILE="$DEFAULT_LOG_FILE"
    VERBOSE="false"

    while [[ $# -gt 0 ]]; do
        case "$1" in
            --version)
                TARGET_VERSION="$2"
                shift 2
                ;;
            --database)
                DATABASES+=("$2")
                shift 2
                ;;
            --databases)
                IFS=',' read -ra DATABASES <<< "$2"
                shift 2
                ;;
            --odoo-bin)
                ODOO_BIN="$2"
                shift 2
                ;;
            --config)
                CONFIG_FILE="$2"
                shift 2
                ;;
            --addons-path)
                ADDONS_PATH="$2"
                shift 2
                ;;
            --backup-dir)
                BACKUP_DIR="$2"
                shift 2
                ;;
            --module-source)
                MODULE_SOURCE="$2"
                shift 2
                ;;
            --skip-backup)
                SKIP_BACKUP="true"
                shift
                ;;
            --skip-health-check)
                SKIP_HEALTH_CHECK="true"
                shift
                ;;
            --dry-run)
                DRY_RUN="true"
                shift
                ;;
            --force)
                FORCE="true"
                shift
                ;;
            --rollback-on-fail)
                ROLLBACK_ON_FAIL="true"
                shift
                ;;
            --no-rollback)
                ROLLBACK_ON_FAIL="false"
                shift
                ;;
            --notify)
                NOTIFY_EMAIL="$2"
                shift 2
                ;;
            --log-file)
                LOG_FILE="$2"
                shift 2
                ;;
            --verbose)
                VERBOSE="true"
                shift
                ;;
            --help|-h)
                show_help
                exit 0
                ;;
            *)
                die "Unknown option: $1"
                ;;
        esac
    done

    # Validate required arguments
    [[ -n "$TARGET_VERSION" ]] || die "Target version is required (--version)"

    # Get databases from config if not specified
    if [[ ${#DATABASES[@]} -eq 0 ]]; then
        local db_name
        db_name=$(get_config_value "db_name" "$CONFIG_FILE")
        [[ -n "$db_name" ]] || die "No database specified and db_name not in config"
        DATABASES=("$db_name")
    fi

    # Get addons path from config if not specified
    if [[ -z "$ADDONS_PATH" ]]; then
        ADDONS_PATH=$(get_config_value "addons_path" "$CONFIG_FILE" | cut -d',' -f1)
        [[ -n "$ADDONS_PATH" ]] || die "Addons path not specified and not in config"
    fi

    # Initialize log file
    mkdir -p "$(dirname "$LOG_FILE")"
    touch "$LOG_FILE"
}

show_help() {
    head -50 "$0" | grep -E "^#" | sed 's/^# //' | sed 's/^#//'
}

# Run main
main "$@"
```

### 5.2 Python Update Orchestrator (for SaaS)

**File: `scripts/update_orchestrator.py`**

```python
#!/usr/bin/env python3
"""
Bookkeeping AI Module Update Orchestrator

This script manages rolling updates across multiple tenant instances
in a SaaS deployment model.
"""

import asyncio
import dataclasses
import json
import logging
import subprocess
import sys
from datetime import datetime
from enum import Enum
from pathlib import Path
from typing import Optional

import aiohttp
import asyncpg

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [%(levelname)s] %(message)s',
    handlers=[
        logging.StreamHandler(sys.stdout),
        logging.FileHandler('/var/log/bookkeeping_ai_orchestrator.log'),
    ]
)
logger = logging.getLogger(__name__)


class UpdateStatus(Enum):
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    FAILED = "failed"
    ROLLED_BACK = "rolled_back"
    SKIPPED = "skipped"


@dataclasses.dataclass
class Tenant:
    id: str
    name: str
    database_name: str
    database_host: str
    database_port: int
    odoo_url: str
    priority: int  # Lower = update first
    current_version: Optional[str] = None
    update_status: UpdateStatus = UpdateStatus.PENDING
    error_message: Optional[str] = None


@dataclasses.dataclass
class UpdateConfig:
    target_version: str
    module_source: str
    batch_size: int = 10
    failure_threshold: float = 0.2  # Stop if >20% of batch fails
    parallel_updates: int = 5
    backup_enabled: bool = True
    health_check_enabled: bool = True
    rollback_on_failure: bool = True
    dry_run: bool = False
    notification_webhook: Optional[str] = None


class UpdateOrchestrator:
    """Manages rolling updates across multiple tenant instances."""

    def __init__(self, config: UpdateConfig):
        self.config = config
        self.results: dict[str, UpdateStatus] = {}
        self.start_time: Optional[datetime] = None
        self.end_time: Optional[datetime] = None

    async def load_tenants(self, db_url: str) -> list[Tenant]:
        """Load tenant information from management database."""
        conn = await asyncpg.connect(db_url)
        try:
            rows = await conn.fetch("""
                SELECT
                    id, name, database_name, database_host, database_port,
                    odoo_url, update_priority
                FROM tenants
                WHERE is_active = true
                ORDER BY update_priority, name
            """)

            tenants = []
            for row in rows:
                tenant = Tenant(
                    id=str(row['id']),
                    name=row['name'],
                    database_name=row['database_name'],
                    database_host=row['database_host'],
                    database_port=row['database_port'],
                    odoo_url=row['odoo_url'],
                    priority=row['update_priority'],
                )
                tenants.append(tenant)

            logger.info(f"Loaded {len(tenants)} tenants for update")
            return tenants
        finally:
            await conn.close()

    async def check_current_versions(self, tenants: list[Tenant]) -> None:
        """Check current module version for each tenant."""
        async def check_version(tenant: Tenant) -> None:
            try:
                conn = await asyncpg.connect(
                    host=tenant.database_host,
                    port=tenant.database_port,
                    database=tenant.database_name,
                    user='odoo',  # Configure as needed
                    password='odoo',
                )
                try:
                    row = await conn.fetchrow("""
                        SELECT installed_version
                        FROM ir_module_module
                        WHERE name = 'bookkeeping_ai'
                    """)
                    tenant.current_version = row['installed_version'] if row else None
                finally:
                    await conn.close()
            except Exception as e:
                logger.warning(f"Failed to check version for {tenant.name}: {e}")
                tenant.current_version = None

        await asyncio.gather(*[check_version(t) for t in tenants])

    async def update_tenant(self, tenant: Tenant) -> UpdateStatus:
        """Update a single tenant instance."""
        logger.info(f"Starting update for tenant: {tenant.name}")
        tenant.update_status = UpdateStatus.IN_PROGRESS

        if self.config.dry_run:
            logger.info(f"[DRY RUN] Would update tenant: {tenant.name}")
            await asyncio.sleep(1)  # Simulate update time
            tenant.update_status = UpdateStatus.COMPLETED
            return UpdateStatus.COMPLETED

        try:
            # Build update command
            cmd = [
                "/opt/bookkeeping-ai/scripts/update_bookkeeping_ai.sh",
                "--version", self.config.target_version,
                "--database", tenant.database_name,
                "--module-source", self.config.module_source,
            ]

            if not self.config.backup_enabled:
                cmd.append("--skip-backup")
            if not self.config.health_check_enabled:
                cmd.append("--skip-health-check")
            if not self.config.rollback_on_failure:
                cmd.append("--no-rollback")

            # Execute update
            process = await asyncio.create_subprocess_exec(
                *cmd,
                stdout=asyncio.subprocess.PIPE,
                stderr=asyncio.subprocess.PIPE,
            )
            stdout, stderr = await process.communicate()

            if process.returncode == 0:
                logger.info(f"Update completed successfully for: {tenant.name}")
                tenant.update_status = UpdateStatus.COMPLETED
                return UpdateStatus.COMPLETED
            else:
                error_msg = stderr.decode() or stdout.decode()
                logger.error(f"Update failed for {tenant.name}: {error_msg}")
                tenant.update_status = UpdateStatus.FAILED
                tenant.error_message = error_msg[:500]  # Truncate
                return UpdateStatus.FAILED

        except Exception as e:
            logger.exception(f"Exception during update of {tenant.name}")
            tenant.update_status = UpdateStatus.FAILED
            tenant.error_message = str(e)
            return UpdateStatus.FAILED

    async def run_health_check(self, tenant: Tenant) -> bool:
        """Run health check on updated tenant."""
        try:
            async with aiohttp.ClientSession() as session:
                url = f"{tenant.odoo_url}/bookkeeping-ai/health"
                async with session.get(url, timeout=30) as response:
                    if response.status == 200:
                        data = await response.json()
                        return data.get('status') == 'healthy'
                    return False
        except Exception as e:
            logger.warning(f"Health check failed for {tenant.name}: {e}")
            return False

    async def update_batch(self, batch: list[Tenant]) -> dict[str, UpdateStatus]:
        """Update a batch of tenants with controlled parallelism."""
        semaphore = asyncio.Semaphore(self.config.parallel_updates)

        async def update_with_semaphore(tenant: Tenant) -> tuple[str, UpdateStatus]:
            async with semaphore:
                status = await self.update_tenant(tenant)
                return tenant.id, status

        tasks = [update_with_semaphore(t) for t in batch]
        results = await asyncio.gather(*tasks, return_exceptions=True)

        batch_results = {}
        for result in results:
            if isinstance(result, Exception):
                logger.error(f"Unexpected exception in batch update: {result}")
                continue
            tenant_id, status = result
            batch_results[tenant_id] = status

        return batch_results

    async def send_notification(self, message: str, status: str = "info") -> None:
        """Send notification via webhook."""
        if not self.config.notification_webhook:
            return

        try:
            payload = {
                "text": message,
                "status": status,
                "timestamp": datetime.utcnow().isoformat(),
                "target_version": self.config.target_version,
            }
            async with aiohttp.ClientSession() as session:
                await session.post(
                    self.config.notification_webhook,
                    json=payload,
                    timeout=10,
                )
        except Exception as e:
            logger.warning(f"Failed to send notification: {e}")

    async def run(self, management_db_url: str) -> dict[str, UpdateStatus]:
        """Execute the rolling update process."""
        self.start_time = datetime.utcnow()

        await self.send_notification(
            f"Starting module update to version {self.config.target_version}",
            "info"
        )

        try:
            # Load tenants
            tenants = await self.load_tenants(management_db_url)
            if not tenants:
                logger.warning("No tenants found for update")
                return {}

            # Check current versions
            await self.check_current_versions(tenants)

            # Filter tenants that need update
            tenants_to_update = [
                t for t in tenants
                if t.current_version != self.config.target_version
            ]

            if not tenants_to_update:
                logger.info("All tenants already at target version")
                return {t.id: UpdateStatus.SKIPPED for t in tenants}

            logger.info(
                f"Updating {len(tenants_to_update)} tenants "
                f"(skipping {len(tenants) - len(tenants_to_update)} already updated)"
            )

            # Process in batches
            batch_num = 0
            for i in range(0, len(tenants_to_update), self.config.batch_size):
                batch_num += 1
                batch = tenants_to_update[i:i + self.config.batch_size]

                logger.info(
                    f"Processing batch {batch_num} "
                    f"({len(batch)} tenants)"
                )

                batch_results = await self.update_batch(batch)
                self.results.update(batch_results)

                # Check failure rate
                failures = sum(
                    1 for s in batch_results.values()
                    if s in (UpdateStatus.FAILED, UpdateStatus.ROLLED_BACK)
                )
                failure_rate = failures / len(batch)

                if failure_rate > self.config.failure_threshold:
                    logger.error(
                        f"Batch failure rate ({failure_rate:.1%}) exceeds "
                        f"threshold ({self.config.failure_threshold:.1%}). "
                        "Pausing rollout."
                    )
                    await self.send_notification(
                        f"Rollout paused: Batch failure rate {failure_rate:.1%} "
                        f"exceeds threshold. {failures}/{len(batch)} failed.",
                        "error"
                    )
                    break

                # Small delay between batches
                if i + self.config.batch_size < len(tenants_to_update):
                    await asyncio.sleep(5)

            # Mark skipped tenants
            for tenant in tenants:
                if tenant.id not in self.results:
                    if tenant.current_version == self.config.target_version:
                        self.results[tenant.id] = UpdateStatus.SKIPPED
                    else:
                        self.results[tenant.id] = UpdateStatus.PENDING

            self.end_time = datetime.utcnow()

            # Generate summary
            summary = self._generate_summary()
            logger.info(summary)
            await self.send_notification(summary, "info")

            return self.results

        except Exception as e:
            logger.exception("Fatal error during update orchestration")
            await self.send_notification(f"Fatal error: {e}", "error")
            raise

    def _generate_summary(self) -> str:
        """Generate update summary."""
        status_counts = {}
        for status in UpdateStatus:
            status_counts[status] = sum(
                1 for s in self.results.values() if s == status
            )

        duration = (self.end_time - self.start_time).total_seconds()

        return f"""
Update Summary
==============
Target Version: {self.config.target_version}
Duration: {duration:.1f} seconds
Total Tenants: {len(self.results)}

Results:
  Completed: {status_counts[UpdateStatus.COMPLETED]}
  Failed: {status_counts[UpdateStatus.FAILED]}
  Rolled Back: {status_counts[UpdateStatus.ROLLED_BACK]}
  Skipped: {status_counts[UpdateStatus.SKIPPED]}
  Pending: {status_counts[UpdateStatus.PENDING]}
"""


async def main():
    """Main entry point."""
    import argparse

    parser = argparse.ArgumentParser(description="Bookkeeping AI Update Orchestrator")
    parser.add_argument("--version", required=True, help="Target module version")
    parser.add_argument("--module-source", required=True, help="Module package URL")
    parser.add_argument("--management-db", required=True, help="Management database URL")
    parser.add_argument("--batch-size", type=int, default=10, help="Batch size")
    parser.add_argument("--parallel", type=int, default=5, help="Parallel updates")
    parser.add_argument("--failure-threshold", type=float, default=0.2)
    parser.add_argument("--dry-run", action="store_true")
    parser.add_argument("--no-backup", action="store_true")
    parser.add_argument("--notification-webhook", help="Webhook URL for notifications")

    args = parser.parse_args()

    config = UpdateConfig(
        target_version=args.version,
        module_source=args.module_source,
        batch_size=args.batch_size,
        parallel_updates=args.parallel,
        failure_threshold=args.failure_threshold,
        dry_run=args.dry_run,
        backup_enabled=not args.no_backup,
        notification_webhook=args.notification_webhook,
    )

    orchestrator = UpdateOrchestrator(config)
    results = await orchestrator.run(args.management_db)

    # Exit with error if any failures
    if any(s == UpdateStatus.FAILED for s in results.values()):
        sys.exit(1)


if __name__ == "__main__":
    asyncio.run(main())
```

### 5.3 Migration Script Example

**File: `bookkeeping_ai/migrations/19.0.1.2.0/pre-migrate.py`**

```python
#!/usr/bin/env python3
"""
Pre-migration script for Bookkeeping AI module version 19.0.1.2.0

This script runs BEFORE Odoo's module update to prepare the database
for schema changes that might fail during normal ORM upgrade.
"""

import logging
import sys

import psycopg2
from psycopg2.extras import RealDictCursor

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def get_db_connection(db_name: str, config_file: str):
    """Create database connection from Odoo config."""
    config = {}
    with open(config_file) as f:
        for line in f:
            if '=' in line:
                key, value = line.strip().split('=', 1)
                config[key.strip()] = value.strip()

    return psycopg2.connect(
        host=config.get('db_host', 'localhost'),
        port=int(config.get('db_port', 5432)),
        database=db_name,
        user=config.get('db_user', 'odoo'),
        password=config.get('db_password', ''),
    )


def migrate(db_name: str, config_file: str):
    """Run pre-migration steps."""
    logger.info(f"Running pre-migration for database: {db_name}")

    conn = get_db_connection(db_name, config_file)

    try:
        with conn.cursor(cursor_factory=RealDictCursor) as cur:
            # Example: Add column if not exists (before ORM creates it)
            # This prevents potential conflicts with existing data

            logger.info("Checking for required schema preparations...")

            # Check if ai_status column exists
            cur.execute("""
                SELECT column_name
                FROM information_schema.columns
                WHERE table_name = 'account_move'
                AND column_name = 'ai_status'
            """)

            if cur.fetchone() is None:
                logger.info("Adding ai_status column to account_move...")
                cur.execute("""
                    ALTER TABLE account_move
                    ADD COLUMN IF NOT EXISTS ai_status VARCHAR(20) DEFAULT 'none'
                """)
                conn.commit()
                logger.info("Column added successfully")
            else:
                logger.info("ai_status column already exists")

            # Example: Migrate old field values to new format
            cur.execute("""
                SELECT COUNT(*) as count
                FROM account_move
                WHERE ai_status IS NULL OR ai_status = ''
            """)
            result = cur.fetchone()

            if result['count'] > 0:
                logger.info(f"Migrating {result['count']} records with empty ai_status...")
                cur.execute("""
                    UPDATE account_move
                    SET ai_status = 'none'
                    WHERE ai_status IS NULL OR ai_status = ''
                """)
                conn.commit()
                logger.info("Records migrated successfully")

            # Example: Create index for performance (if large table)
            cur.execute("""
                SELECT COUNT(*) as count FROM account_move
            """)
            row_count = cur.fetchone()['count']

            if row_count > 10000:
                logger.info("Large table detected, creating index...")
                cur.execute("""
                    CREATE INDEX CONCURRENTLY IF NOT EXISTS
                    idx_account_move_ai_status
                    ON account_move(ai_status)
                    WHERE ai_status != 'none'
                """)
                conn.commit()
                logger.info("Index created successfully")

        logger.info("Pre-migration completed successfully")
        return 0

    except Exception as e:
        logger.exception("Pre-migration failed")
        conn.rollback()
        return 1

    finally:
        conn.close()


if __name__ == "__main__":
    if len(sys.argv) != 3:
        print(f"Usage: {sys.argv[0]} <database_name> <config_file>")
        sys.exit(1)

    db_name = sys.argv[1]
    config_file = sys.argv[2]

    sys.exit(migrate(db_name, config_file))
```

**File: `bookkeeping_ai/migrations/19.0.1.2.0/post-migrate.py`**

```python
#!/usr/bin/env python3
"""
Post-migration script for Bookkeeping AI module version 19.0.1.2.0

This script runs AFTER Odoo's module update to perform any cleanup
or data transformations that require the new schema to be in place.
"""

import logging
import sys

import psycopg2
from psycopg2.extras import RealDictCursor

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def get_db_connection(db_name: str, config_file: str):
    """Create database connection from Odoo config."""
    config = {}
    with open(config_file) as f:
        for line in f:
            if '=' in line:
                key, value = line.strip().split('=', 1)
                config[key.strip()] = value.strip()

    return psycopg2.connect(
        host=config.get('db_host', 'localhost'),
        port=int(config.get('db_port', 5432)),
        database=db_name,
        user=config.get('db_user', 'odoo'),
        password=config.get('db_password', ''),
    )


def migrate(db_name: str, config_file: str):
    """Run post-migration steps."""
    logger.info(f"Running post-migration for database: {db_name}")

    conn = get_db_connection(db_name, config_file)

    try:
        with conn.cursor(cursor_factory=RealDictCursor) as cur:

            # Example: Update computed fields
            logger.info("Refreshing computed field values...")

            # Recalculate confidence scores from related predictions
            cur.execute("""
                UPDATE account_move am
                SET ai_confidence = bp.confidence
                FROM bookkeeping_ai_prediction bp
                WHERE am.ai_prediction_id = bp.id
                AND (am.ai_confidence IS NULL OR am.ai_confidence != bp.confidence)
            """)
            updated = cur.rowcount
            conn.commit()
            logger.info(f"Updated {updated} confidence values")

            # Example: Clean up orphaned records
            logger.info("Cleaning up orphaned job records...")
            cur.execute("""
                DELETE FROM bookkeeping_ai_job
                WHERE status = 'processing'
                AND create_date < NOW() - INTERVAL '7 days'
            """)
            deleted = cur.rowcount
            conn.commit()
            logger.info(f"Deleted {deleted} stale job records")

            # Example: Regenerate assets/views cache
            logger.info("Invalidating asset bundles...")
            cur.execute("""
                UPDATE ir_attachment
                SET checksum = NULL
                WHERE res_model = 'ir.ui.view'
                AND name LIKE 'web.assets%bookkeeping_ai%'
            """)
            conn.commit()

            # Example: Send migration event to AI service
            logger.info("Notifying AI service of migration...")
            # This would typically be an HTTP call to the AI service
            # to refresh any cached tenant data

        logger.info("Post-migration completed successfully")
        return 0

    except Exception as e:
        logger.exception("Post-migration failed")
        conn.rollback()
        return 1

    finally:
        conn.close()


if __name__ == "__main__":
    if len(sys.argv) != 3:
        print(f"Usage: {sys.argv[0]} <database_name> <config_file>")
        sys.exit(1)

    db_name = sys.argv[1]
    config_file = sys.argv[2]

    sys.exit(migrate(db_name, config_file))
```

---

## 6. Version Management

### 6.1 Module Versioning Strategy

**Version Format:** `{odoo_version}.{major}.{minor}.{patch}`

| Component | Description | Example |
|-----------|-------------|---------|
| odoo_version | Odoo major version | `19.0` |
| major | Breaking changes | `1` |
| minor | New features (backward compatible) | `2` |
| patch | Bug fixes | `3` |

**Example:** `19.0.1.2.3`

**Version Progression:**
```
19.0.1.0.0  Initial release for Odoo 19
19.0.1.0.1  Bug fix release
19.0.1.1.0  New feature: Asset detection
19.0.1.1.1  Bug fix for asset detection
19.0.1.2.0  New feature: Batch processing
19.0.2.0.0  Breaking change: API contract update
```

### 6.2 Compatibility Matrix

The Odoo module and AI service must maintain version compatibility:

```
+------------------------------------------------------------------+
|              COMPATIBILITY MATRIX                                 |
+------------------------------------------------------------------+
| Odoo Module  | AI Service Minimum | AI Service Maximum | Status   |
|--------------|--------------------|--------------------|----------|
| 19.0.1.0.x   | 1.0.0              | 1.x.x              | Active   |
| 19.0.1.1.x   | 1.1.0              | 1.x.x              | Active   |
| 19.0.1.2.x   | 1.2.0              | 2.x.x              | Active   |
| 19.0.2.0.x   | 2.0.0              | 2.x.x              | Planned  |
+------------------------------------------------------------------+
```

### 6.3 Compatibility Check Implementation

**In Odoo module:**
```python
# services/api_client.py
class BookkeepingAIClient:

    MODULE_VERSION = "19.0.1.2.0"
    MIN_SERVICE_VERSION = "1.2.0"
    MAX_SERVICE_VERSION = "2.0.0"

    def _check_compatibility(self):
        """Verify AI service version is compatible with this module."""
        try:
            response = self._make_request('GET', 'api/v1/health')
            service_version = response.get('version', '0.0.0')

            from packaging import version

            svc_ver = version.parse(service_version)
            min_ver = version.parse(self.MIN_SERVICE_VERSION)
            max_ver = version.parse(self.MAX_SERVICE_VERSION)

            if svc_ver < min_ver:
                raise UserError(_(
                    "AI service version %(service)s is too old. "
                    "Minimum required: %(minimum)s",
                    service=service_version,
                    minimum=self.MIN_SERVICE_VERSION,
                ))

            if svc_ver >= max_ver:
                _logger.warning(
                    "AI service version %s may not be fully compatible. "
                    "Module tested up to version %s",
                    service_version, self.MAX_SERVICE_VERSION,
                )

            return True

        except requests.RequestException as e:
            raise UserError(_(
                "Cannot verify AI service compatibility: %(error)s",
                error=str(e),
            ))
```

**In AI service:**
```python
# api/v1/health.py
from fastapi import APIRouter

router = APIRouter()

SERVICE_VERSION = "1.2.5"
MIN_CLIENT_VERSION = "19.0.1.0.0"


@router.get("/health")
async def health_check():
    return {
        "status": "healthy",
        "version": SERVICE_VERSION,
        "min_client_version": MIN_CLIENT_VERSION,
    }
```

### 6.4 Breaking Change Handling

**Pre-release Communication:**
```
Timeline for Breaking Changes (Major Version Bump):
-----------------------------------------------------
T-30 days:  Announce upcoming breaking change
            - Changelog with migration guide
            - Beta version available for testing

T-14 days:  Reminder notification
            - Highlight key changes
            - Support channel for questions

T-7 days:   Final reminder
            - Deprecation warnings enabled
            - Old API endpoints return warnings

T-0:        Release new major version
            - Old version remains supported for 90 days
            - Automatic update for SaaS customers

T+90 days:  End of support for old version
            - Old API endpoints return errors
            - On-premise customers must upgrade
```

**Deprecation in API:**
```python
# In AI service
from fastapi import Header, HTTPException
from packaging import version


def check_client_version(
    x_client_version: str = Header(None, alias="X-Client-Version")
):
    """Middleware to check client version and warn about deprecation."""
    if not x_client_version:
        return  # Allow but log

    client_ver = version.parse(x_client_version)

    # Deprecated version warning
    if client_ver < version.parse("19.0.1.2.0"):
        # Return warning header but allow request
        return {"X-Deprecation-Warning": "Client version is deprecated. Please upgrade."}

    # End-of-life version rejection
    if client_ver < version.parse("19.0.1.0.0"):
        raise HTTPException(
            status_code=426,  # Upgrade Required
            detail={
                "error": "UPGRADE_REQUIRED",
                "message": "Client version is no longer supported",
                "minimum_version": "19.0.1.0.0",
            }
        )
```

---

## 7. Rollback Procedures

### 7.1 Automatic Rollback

Triggered automatically when:
- Module update fails during `odoo -u`
- Post-update health check fails
- Post-migration script fails

**Rollback Process:**
```bash
# In update script
restore_backup() {
    local db_name="$1"
    local backup_file="$2"

    log_info "INITIATING ROLLBACK for $db_name"

    # 1. Stop Odoo
    systemctl stop odoo || true

    # 2. Restore database
    pg_restore --clean --no-owner -d "$db_name" "$backup_file"

    # 3. Restore filestore (if backed up)
    if [[ -f "${backup_file%.dump}_filestore.tar.gz" ]]; then
        tar -xzf "${backup_file%.dump}_filestore.tar.gz" \
            -C "/var/lib/odoo/filestore/"
    fi

    # 4. Restart Odoo
    systemctl start odoo

    # 5. Verify
    sleep 10
    if curl -s "http://localhost:8069/web/health" | grep -q "ok"; then
        log_ok "Rollback completed successfully"
    else
        log_error "Rollback verification failed - MANUAL INTERVENTION REQUIRED"
    fi
}
```

### 7.2 Manual Rollback

For situations requiring manual intervention:

```bash
#!/bin/bash
# Manual rollback script

# Usage: ./rollback.sh <database_name> <backup_file>

DB_NAME="$1"
BACKUP_FILE="$2"

echo "Manual rollback for $DB_NAME from $BACKUP_FILE"
echo "This will:"
echo "  1. Stop Odoo"
echo "  2. Drop and recreate database"
echo "  3. Restore from backup"
echo "  4. Restart Odoo"
echo ""
read -p "Are you sure? (yes/no): " CONFIRM

if [[ "$CONFIRM" != "yes" ]]; then
    echo "Aborted"
    exit 1
fi

# Stop Odoo
sudo systemctl stop odoo

# Drop connections
sudo -u postgres psql -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname='$DB_NAME';"

# Drop and recreate
sudo -u postgres dropdb "$DB_NAME"
sudo -u postgres createdb "$DB_NAME"

# Restore
sudo -u postgres pg_restore --no-owner -d "$DB_NAME" "$BACKUP_FILE"

# Restart Odoo
sudo systemctl start odoo

echo "Rollback complete. Please verify the system."
```

### 7.3 Rollback Decision Matrix

| Failure Type | Automatic Rollback | Manual Action |
|--------------|-------------------|---------------|
| Update script crash | Yes | Review logs |
| Health check fail | Yes | Investigate root cause |
| Partial update (some DBs) | Per-DB | Review batch status |
| Data corruption detected | Yes | Verify backup integrity |
| Performance degradation | No | Monitor, decide |
| User-reported issues | No | Assess severity |

---

## 8. Health Checks and Monitoring

### 8.1 Health Check Endpoint

**Add to Odoo module:**
```python
# controllers/main.py
from odoo import http
from odoo.http import request


class BookkeepingAIController(http.Controller):

    @http.route(
        '/bookkeeping-ai/health',
        type='json',
        auth='public',
        methods=['GET'],
    )
    def health_check(self):
        """
        Health check endpoint for monitoring and update verification.

        Returns module status, version, and service connectivity.
        """
        result = {
            'status': 'healthy',
            'module_version': self._get_module_version(),
            'checks': {},
        }

        # Check 1: Module installed
        try:
            module = request.env['ir.module.module'].sudo().search([
                ('name', '=', 'bookkeeping_ai'),
                ('state', '=', 'installed'),
            ], limit=1)

            result['checks']['module_installed'] = bool(module)
            result['module_state'] = module.state if module else 'not_found'
        except Exception as e:
            result['checks']['module_installed'] = False
            result['status'] = 'degraded'

        # Check 2: Database tables exist
        try:
            request.env.cr.execute("""
                SELECT EXISTS (
                    SELECT FROM information_schema.tables
                    WHERE table_name = 'bookkeeping_ai_prediction'
                )
            """)
            result['checks']['tables_exist'] = request.env.cr.fetchone()[0]
        except Exception as e:
            result['checks']['tables_exist'] = False
            result['status'] = 'degraded'

        # Check 3: AI service connectivity
        try:
            client = request.env['bookkeeping.ai.service'].sudo()
            service_health = client._make_request('GET', 'api/v1/health', timeout=5)
            result['checks']['ai_service'] = service_health.get('status') == 'healthy'
            result['ai_service_version'] = service_health.get('version')
        except Exception as e:
            result['checks']['ai_service'] = False
            result['ai_service_error'] = str(e)
            result['status'] = 'degraded'

        # Overall status
        if not all(result['checks'].values()):
            result['status'] = 'degraded'

        return result

    def _get_module_version(self):
        """Get installed module version."""
        try:
            module = request.env['ir.module.module'].sudo().search([
                ('name', '=', 'bookkeeping_ai'),
            ], limit=1)
            return module.installed_version if module else 'unknown'
        except:
            return 'unknown'
```

### 8.2 Monitoring Integration

**Prometheus metrics (in AI service):**
```python
# monitoring/metrics.py
from prometheus_client import Counter, Histogram, Gauge

# Module update metrics
module_update_total = Counter(
    'bookkeeping_ai_module_updates_total',
    'Total module update attempts',
    ['tenant_id', 'status']
)

module_update_duration = Histogram(
    'bookkeeping_ai_module_update_duration_seconds',
    'Module update duration',
    ['tenant_id']
)

module_version_info = Gauge(
    'bookkeeping_ai_module_version',
    'Current module version (as numeric)',
    ['tenant_id', 'version']
)

# Health check metrics
health_check_total = Counter(
    'bookkeeping_ai_health_checks_total',
    'Health check results',
    ['tenant_id', 'status']
)
```

**Alerting rules (Prometheus/Grafana):**
```yaml
# alerts.yml
groups:
  - name: bookkeeping_ai_module
    rules:
      - alert: ModuleUpdateFailed
        expr: increase(bookkeeping_ai_module_updates_total{status="failed"}[1h]) > 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Module update failed for tenant {{ $labels.tenant_id }}"
          description: "Module update has failed. Check logs and consider rollback."

      - alert: ModuleHealthDegraded
        expr: bookkeeping_ai_health_checks_total{status="degraded"} > 0
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Module health degraded for tenant {{ $labels.tenant_id }}"

      - alert: ModuleVersionMismatch
        expr: |
          count(bookkeeping_ai_module_version) by (version)
          > count(bookkeeping_ai_module_version) by (version) * 0.8
        for: 1h
        labels:
          severity: info
        annotations:
          summary: "Module version inconsistency across tenants"
```

---

## 9. Security Considerations

### 9.1 Update Script Security

```bash
# Secure update script practices

# 1. Run as dedicated user (not root)
ODOO_USER="odoo"
if [[ "$(whoami)" != "$ODOO_USER" ]]; then
    exec sudo -u "$ODOO_USER" "$0" "$@"
fi

# 2. Validate module source
validate_module_source() {
    local source="$1"

    # Only allow trusted sources
    case "$source" in
        https://releases.bookkeeping-ai.com/*)
            return 0
            ;;
        /opt/bookkeeping-ai/releases/*)
            return 0
            ;;
        *)
            die "Untrusted module source: $source"
            ;;
    esac
}

# 3. Verify module signature
verify_module_signature() {
    local module_path="$1"
    local signature_file="${module_path}.sig"

    if [[ ! -f "$signature_file" ]]; then
        die "Module signature not found: $signature_file"
    fi

    gpg --verify "$signature_file" "$module_path" \
        || die "Module signature verification failed"
}

# 4. Sanitize inputs
sanitize_db_name() {
    local db_name="$1"

    # Only allow alphanumeric, underscore, hyphen
    if [[ ! "$db_name" =~ ^[a-zA-Z0-9_-]+$ ]]; then
        die "Invalid database name: $db_name"
    fi

    echo "$db_name"
}
```

### 9.2 Backup Security

```bash
# Encrypted backup storage

create_encrypted_backup() {
    local db_name="$1"
    local backup_path="$2"

    local backup_file="${backup_path}/${db_name}_$(date +%Y%m%d_%H%M%S)"

    # Create backup
    pg_dump -Fc "$db_name" > "${backup_file}.dump"

    # Encrypt with GPG
    gpg --encrypt \
        --recipient "$BACKUP_GPG_KEY" \
        --output "${backup_file}.dump.gpg" \
        "${backup_file}.dump"

    # Remove unencrypted backup
    shred -u "${backup_file}.dump"

    echo "${backup_file}.dump.gpg"
}

restore_encrypted_backup() {
    local backup_file="$1"
    local db_name="$2"

    local temp_file=$(mktemp)

    # Decrypt
    gpg --decrypt \
        --output "$temp_file" \
        "$backup_file"

    # Restore
    pg_restore --no-owner -d "$db_name" "$temp_file"

    # Clean up
    shred -u "$temp_file"
}
```

### 9.3 Remote Update API Security

For SaaS deployments with remote-triggered updates:

```python
# api/update_trigger.py
from fastapi import APIRouter, Depends, HTTPException, Header
from pydantic import BaseModel
import hmac
import hashlib
import time

router = APIRouter()


class UpdateRequest(BaseModel):
    tenant_id: str
    target_version: str
    timestamp: int
    signature: str


def verify_update_signature(request: UpdateRequest, shared_secret: str) -> bool:
    """Verify update request signature using HMAC."""
    # Signature covers: tenant_id + target_version + timestamp
    message = f"{request.tenant_id}:{request.target_version}:{request.timestamp}"

    expected_signature = hmac.new(
        shared_secret.encode(),
        message.encode(),
        hashlib.sha256
    ).hexdigest()

    return hmac.compare_digest(request.signature, expected_signature)


@router.post("/api/v1/update/trigger")
async def trigger_update(
    request: UpdateRequest,
    x_api_key: str = Header(..., alias="X-API-Key"),
):
    """
    Trigger module update for a tenant.

    Security:
    - API key authentication
    - HMAC signature verification
    - Timestamp validation (replay protection)
    - Rate limiting (via API gateway)
    """

    # Verify API key
    if not verify_api_key(x_api_key):
        raise HTTPException(status_code=401, detail="Invalid API key")

    # Get shared secret for this API key
    shared_secret = get_shared_secret(x_api_key)

    # Verify signature
    if not verify_update_signature(request, shared_secret):
        raise HTTPException(status_code=401, detail="Invalid signature")

    # Check timestamp (must be within 5 minutes)
    current_time = int(time.time())
    if abs(current_time - request.timestamp) > 300:
        raise HTTPException(status_code=401, detail="Request expired")

    # Queue update job
    job_id = await queue_update_job(
        tenant_id=request.tenant_id,
        target_version=request.target_version,
    )

    return {
        "status": "queued",
        "job_id": job_id,
    }
```

---

## 10. Appendix: Complete Script Examples

### 10.1 Full Update Script Location

The complete update script is provided in Section 5.1. Key files:

| File | Purpose | Location |
|------|---------|----------|
| `update_bookkeeping_ai.sh` | Main update script | `scripts/update_bookkeeping_ai.sh` |
| `update_orchestrator.py` | SaaS orchestrator | `scripts/update_orchestrator.py` |
| `pre-migrate.py` | Pre-migration hooks | `migrations/{version}/pre-migrate.py` |
| `post-migrate.py` | Post-migration hooks | `migrations/{version}/post-migrate.py` |

### 10.2 Example: Complete On-Premise Update

```bash
# Step 1: Download update script (one-time setup)
wget https://releases.bookkeeping-ai.com/scripts/update_bookkeeping_ai.sh
chmod +x update_bookkeeping_ai.sh

# Step 2: Run update
./update_bookkeeping_ai.sh \
    --version 19.0.1.2.0 \
    --database production_db \
    --module-source https://releases.bookkeeping-ai.com/modules/bookkeeping_ai-19.0.1.2.0.tar.gz \
    --backup-dir /var/backups/odoo \
    --notify admin@company.com \
    --verbose

# Step 3: Verify (automatic, but can also run manually)
curl -s http://localhost:8069/bookkeeping-ai/health | python -m json.tool
```

### 10.3 Example: SaaS Rolling Update

```bash
# From management server
python update_orchestrator.py \
    --version 19.0.1.2.0 \
    --module-source https://releases.bookkeeping-ai.com/modules/bookkeeping_ai-19.0.1.2.0.tar.gz \
    --management-db postgresql://mgmt:pass@localhost/management \
    --batch-size 10 \
    --parallel 5 \
    --notification-webhook https://hooks.slack.com/services/xxx
```

### 10.4 Directory Structure for Deployment

```
/opt/bookkeeping-ai/
|-- scripts/
|   |-- update_bookkeeping_ai.sh
|   |-- update_orchestrator.py
|   |-- rollback.sh
|   `-- health_check.sh
|
|-- releases/
|   |-- bookkeeping_ai-19.0.1.0.0.tar.gz
|   |-- bookkeeping_ai-19.0.1.1.0.tar.gz
|   |-- bookkeeping_ai-19.0.1.2.0.tar.gz
|   `-- bookkeeping_ai-19.0.1.2.0.tar.gz.sig
|
|-- backups/
|   |-- production_20251220_020000.dump.gpg
|   `-- production_20251213_020000.dump.gpg
|
|-- logs/
|   |-- update_20251220.log
|   `-- orchestrator_20251220.log
|
`-- config/
    |-- update.conf
    `-- gpg/
        `-- backup_key.gpg
```

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-12-23 | AI Project Manager | Initial document |

---

*This document defines the module update and deployment strategy for Bookkeeping AI. It should be reviewed whenever deployment architecture changes or new deployment scenarios emerge.*
