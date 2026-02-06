# Audit Logger

The audit logger provides HIPAA-compliant logging of all data operations. It is used by platform projects (Nebulus Edge, Nebulus Prime) to maintain compliance audit trails.

## API Reference

### AuditEventType Enum

```python
from nebulus_core.intelligence.core.audit import AuditEventType

class AuditEventType(Enum):
    # Data operations
    DATA_UPLOAD = "data_upload"
    DATA_DELETE = "data_delete"
    DATA_EXPORT = "data_export"

    # Query operations
    QUERY_SQL = "query_sql"
    QUERY_NATURAL = "query_natural"
    QUERY_SEMANTIC = "query_semantic"

    # Access operations
    DATA_VIEW = "data_view"
    SCHEMA_VIEW = "schema_view"

    # Knowledge operations
    KNOWLEDGE_UPDATE = "knowledge_update"
    KNOWLEDGE_VIEW = "knowledge_view"

    # Security events
    PII_DETECTED = "pii_detected"
    ACCESS_DENIED = "access_denied"
    VALIDATION_FAILED = "validation_failed"
```

### AuditEvent Dataclass

```python
from nebulus_core.intelligence.core.audit import AuditEvent

@dataclass
class AuditEvent:
    event_type: AuditEventType     # Required - type of event
    timestamp: datetime             # Required - when it happened
    user_id: str | None = None     # Who performed the action
    session_id: str | None = None  # Session/conversation ID
    ip_address: str | None = None  # Client IP address
    resource: str | None = None    # What was accessed (table name, etc.)
    action: str | None = None      # Human-readable action description
    details: dict | None = None    # Additional context (JSON-serializable)
    success: bool = True           # Whether the operation succeeded
    error_message: str | None = None  # Error details if failed
```

**Important:** The `timestamp` field is required and has no default. Always provide it explicitly:

```python
from datetime import datetime

event = AuditEvent(
    event_type=AuditEventType.DATA_UPLOAD,
    timestamp=datetime.now(),  # Required!
    user_id="admin",
    resource="sales_data",
    action="upload_csv",
    details={"rows": 150, "columns": 5},
)
```

### AuditLogger Class

```python
from pathlib import Path
from nebulus_core.intelligence.core.audit import AuditLogger

# Constructor requires a Path object, NOT a string
logger = AuditLogger(db_path=Path("path/to/audit.db"))
```

**Important API notes:**
- `db_path` must be a `Path` object, not a string
- The logger auto-creates the SQLite database and table on initialization
- The table is named `audit_log` (not `audit_events`)

#### Logging Events

```python
# Log a single event
logger.log(event)

# The log() method takes an AuditEvent object, NOT keyword arguments
# WRONG: logger.log(event_type=..., user_id=...)
# RIGHT: logger.log(AuditEvent(event_type=..., timestamp=..., user_id=...))
```

#### Querying Events

```python
# Get events with filtering
events = logger.get_events(
    event_type=AuditEventType.DATA_UPLOAD,  # Optional filter
    user_id="admin",                         # Optional filter
    start_time=datetime(2026, 1, 1),        # Optional filter
    end_time=datetime(2026, 12, 31),        # Optional filter
    limit=100,                               # Max results
)

# Note: The method is get_events(), NOT query()
```

#### Exporting Events

```python
# Export to CSV
csv_path = logger.export_csv(
    output_path=Path("audit_export.csv"),
    start_time=datetime(2026, 1, 1),
    end_time=datetime(2026, 2, 1),
)
```

#### Purging Old Events

```python
# Remove events older than retention period
deleted_count = logger.purge(retention_days=2555)  # 7 years
```

## Common Pitfalls

These are documented from real integration experience with Nebulus Edge:

| Pitfall | Wrong | Right |
|---------|-------|-------|
| Constructor argument | `AuditLogger(db_path="path")` | `AuditLogger(db_path=Path("path"))` |
| Logging method | `logger.log(event_type=..., user_id=...)` | `logger.log(AuditEvent(...))` |
| Timestamp field | `AuditEvent(event_type=...)` | `AuditEvent(event_type=..., timestamp=datetime.now())` |
| Query method | `logger.query(...)` | `logger.get_events(...)` |
| Table name | `audit_events` | `audit_log` |

## Storage

- **Database**: SQLite 3 (built into Python, no extra dependencies)
- **Table**: `audit_log`
- **Indices**: `timestamp`, `event_type`, `user_id` (fast filtering)
- **Retention**: Configurable via `purge()`, default 2555 days (7 years) for HIPAA

## Integration with Platform Projects

### Nebulus Edge Integration

Edge uses a hybrid middleware + dependency injection pattern:

1. **Middleware** (automatic): Enriches every request with audit context (user_id, IP, session, SHA-256 hashes)
2. **Route-level logging** (explicit): Routes call `logger.log()` with business context

```python
# In intelligence/server.py (lifespan setup)
from pathlib import Path
from nebulus_core.intelligence.core.audit import AuditLogger

audit_db_path = Path("intelligence/storage/audit/audit.db")
audit_logger = AuditLogger(db_path=audit_db_path)
app.state.audit_logger = audit_logger

# In route handlers
from nebulus_core.intelligence.core.audit import AuditEvent, AuditEventType

event = AuditEvent(
    event_type=AuditEventType.DATA_UPLOAD,
    timestamp=datetime.now(),
    user_id=getattr(request.state, "user_id", "unknown"),
    session_id=getattr(request.state, "session_id", None),
    ip_address=getattr(request.state, "ip_address", None),
    resource=table_name,
    action="upload_csv",
    details={
        "rows_imported": row_count,
        "columns": column_list,
        "request_hash": getattr(request.state, "request_hash", None),
    },
    success=True,
)
request.app.state.audit_logger.log(event)
```

## Compliance Features

### HIPAA Compliance

- **7-year retention**: Default `AUDIT_RETENTION_DAYS=2555`
- **Immutable logging**: Middleware ensures all requests are captured
- **SHA-256 hashing**: Request/response integrity without storing sensitive data
- **Tamper-proof exports**: HMAC-SHA256 signed CSV exports
- **PII detection events**: Automatic logging when PII is found in uploaded data

### Export for Auditors

Nebulus Edge provides a CLI tool for compliance exports:

```bash
# Export last 30 days
python scripts/audit_export.py export \
  --db-path intelligence/storage/audit/audit.db \
  --output audit_report.csv \
  --days 30

# Verify export integrity
python scripts/audit_export.py verify \
  --csv audit_report.csv
```

Exports produce three files:
- `audit_report.csv` — The audit records
- `audit_report.csv.sig` — HMAC-SHA256 signature
- `audit_report.csv.meta.json` — Export metadata (timestamp, record count, file hash)

## Related Documentation

- [Intelligence Layer](Intelligence-Layer)
- [Architecture Overview](Architecture-Overview)
- [Nebulus Edge Audit Logging](https://github.com/jlwestsr/nebulus-edge/wiki/Audit-Logging)

---

**Last Updated**: February 6, 2026
**Version**: 0.1.0
