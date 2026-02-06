# Intelligence Layer

The intelligence layer is the data processing powerhouse of Nebulus Core. It consists of 13 specialized engines that handle everything from CSV ingestion to semantic search to compliance auditing.

## Engine Overview

| Engine | Module | Purpose |
|--------|--------|---------|
| **Orchestrator** | `orchestrator.py` | Workflow coordination across engines |
| **DataIngestor** | `ingest.py` | CSV parsing, schema detection, multi-source ingestion |
| **Classifier** | `classifier.py` | Domain and question classification |
| **PII Detector** | `pii.py` | Detect emails, SSNs, credit cards, phone numbers |
| **Security** | `security.py` | SQL injection prevention, input sanitization |
| **SQL Engine** | `sql_engine.py` | SQLite-based structured queries |
| **Vector Engine** | `vector_engine.py` | ChromaDB semantic search |
| **Insights** | `insights.py` | Statistical analysis and summarization |
| **Scoring** | `scoring.py` | Entity ranking and relevance scoring |
| **Refinement** | `refinement.py` | LLM-powered answer enhancement |
| **Feedback** | `feedback.py` | User feedback tracking and learning |
| **Knowledge** | `knowledge.py` | Domain knowledge management |
| **Audit** | `audit.py` | HIPAA-compliant audit logging |

## Data Ingestion

The `DataIngestor` handles CSV file processing:

```python
from nebulus_core.intelligence.core.ingest import DataIngestor

ingestor = DataIngestor(storage_path="path/to/storage")
result = ingestor.ingest_csv(file_path="data.csv", table_name="sales")
# Returns: table_name, row_count, columns, pii_detected
```

**Capabilities:**
- Automatic schema detection (column types, names)
- Multi-source CSV support
- PII scanning during ingestion
- SQLite storage for structured queries
- Vector embedding generation for semantic search

## PII Detection

The PII detector scans data for personally identifiable information:

**Detected patterns:**
- Email addresses
- Social Security Numbers (SSN)
- Credit card numbers
- Phone numbers
- Names (contextual detection)

PII detection runs automatically during data ingestion and generates audit events for compliance tracking.

## Query Processing

### Natural Language Queries

```
User: "What are the total sales by product?"
    |
    v
Classifier --> Determines query type (aggregation, lookup, comparison)
    |
    v
SQL Engine --> Generates and executes: SELECT product, SUM(amount) FROM sales GROUP BY product
    |
    v
Insights --> Adds statistical context
    |
    v
Refinement --> LLM enhances the response with natural language
```

### SQL Queries

Direct SQL execution with safety controls:

```python
from nebulus_core.intelligence.core.sql_engine import SQLEngine

engine = SQLEngine(db_path="path/to/db.sqlite")
result = engine.execute_safe("SELECT * FROM sales WHERE amount > 1000")
```

The security module prevents SQL injection and limits destructive operations.

### Semantic Search

Vector-based similarity search via ChromaDB:

```python
from nebulus_core.intelligence.core.vector_engine import VectorEngine

engine = VectorEngine(chroma_settings={"mode": "embedded", "path": "vectors/"})
results = engine.search("high value customers", table_name="sales", n_results=10)
```

## Audit Logging

The audit module provides HIPAA-compliant logging. See [Audit Logger](Audit-Logger) for the full API reference.

**Key features:**
- SQLite storage with indexed queries
- 11+ predefined event types
- 7-year default retention (HIPAA compliance)
- Query, filter, export, and purge capabilities

## Domain Templates

Templates provide industry-specific configuration:

### Template Structure

```
intelligence/templates/
+-- base.py              # Abstract base template
+-- dealership/
|   +-- config.yaml      # Domain terminology, PII rules
|   +-- questions.yaml   # Common question patterns
|   +-- knowledge.yaml   # Industry knowledge base
+-- medical/
|   +-- config.yaml
|   +-- questions.yaml
|   +-- knowledge.yaml
+-- legal/
    +-- config.yaml
    +-- questions.yaml
    +-- knowledge.yaml
```

### Available Templates

| Template | Industry | Key Features |
|----------|----------|--------------|
| **Medical** | Healthcare | PHI detection, HIPAA terminology, clinical workflows |
| **Legal** | Law firms | Attorney-client privilege, case management, discovery |
| **Dealership** | Automotive | Inventory analysis, sales forecasting, customer PII |
| **Accounting** | Finance | Financial data patterns, GLBA terminology |

### Template Usage

Templates are activated based on data characteristics or explicit configuration. The classifier engine detects the domain and loads the appropriate template.

## Orchestrator

The orchestrator coordinates multi-engine workflows:

```
Query received
    |
    v
Orchestrator
    +---> Route to appropriate engine(s)
    +---> Collect results
    +---> Merge and rank
    +---> Apply domain template
    +---> Return enriched response
```

## Testing

All engines have comprehensive test coverage. The `testing/` module provides:

- **Mock fixtures**: `MockLLMClient`, `MockVectorClient`, `MockAdapter`
- **Test factories**: Generate test `Entity`, `Relation`, `MemoryItem` objects
- **No external dependencies**: Tests run without ChromaDB, LLM servers, or network

```bash
# Run intelligence tests
pytest tests/test_intelligence/

# Run with verbose output
pytest tests/test_intelligence/ -v
```

## Related Documentation

- [Architecture Overview](Architecture-Overview)
- [Audit Logger](Audit-Logger)
- [Vector Client](Vector-Client)
- [Template System](Template-System)

---

**Last Updated**: February 6, 2026
**Version**: 0.1.0
