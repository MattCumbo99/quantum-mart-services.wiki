# Sample Table Documentation Format
When a new table is created and used, it should be documented in the repository. This is the template that should be used and followed:
```md
# Sample Table

----
## Table of Contents
- [Schema](#Schema)
- [Purpose](#purpose)
- [Lifecycle](#lifecycle)
    - [Row Creation](#row-creation)
    - [Row Updates](#row-updates)
    - [Row Deletion](#row-deletion)
- [Important Columns](#important-columns)
- [Relationships](#relationships)
- [Invariants](#invariants)
- [Access Patterns](#access-patterns)
- [Operational Notes](#operational-notes)

## 📄Schema
- Table name: `(table name)`

| Column Name  | Datatype   | Nullable  | Default              | Description                |
|--------------|------------|-----------|----------------------|----------------------------|
| column_name  | `DATATYPE` | Yes/No    | (default or nothing) | Explanation of the column. |

## 🎯Purpose
Explain what this table represents in the domain and why it exists.

## ⏱️Lifecycle
### ➕Row Creation
Describe what event or action creates a row.

### 🔄Row Updates
Describe which fields change and under what conditions.

### 🗑️Row Deletion
Explain whether rows are permanent, soft-deleted, or cleaned up.

## 📌Important Columns
- **id** — Primary key and how it’s used.
- **<column>** — Domain meaning.
- **<column>** — Domain meaning.
(Add only the columns that matter conceptually.)

## 🤝Relationships
- Belongs to: <parent_table> (explain why)
- Has many: <child_table> (explain why)
- Optional relationships or special cases

## 🔒Invariants
- Rule that must always hold.
- Another rule that must always hold.
- State machine constraints if applicable.

## 🔍Access Patterns
- Typical read queries.
- Typical write/update patterns.
- Any performance considerations.

## ⚙️Operational Notes
- Indexing considerations.
- Cleanup jobs or TTL behavior.
- Historical quirks or migration notes.
```