# AuditChain

> **Cryptographically verifiable, tamper-evident audit logging for Python applications.**

AuditChain is an enterprise audit integrity library that allows organizations to prove their audit records have not been modified after creation.

Unlike traditional audit logs that rely only on database permissions, AuditChain combines **database-level immutability** with **cryptographic hash chaining** to detect unauthorized changes and provide verifiable audit history.

---

# The Problem

Most audit logs are simple database tables.

If a privileged user, compromised account, or malicious administrator modifies historical records, traditional systems often cannot prove that the data was changed.

AuditChain solves this problem by creating audit records that can be independently verified.

---

# How AuditChain Works

AuditChain uses two independent protection layers:

## 1. Database-Level Immutability

Audit records are protected against modification and deletion using database triggers.

Even direct database operations cannot silently rewrite existing audit history.

## 2. Cryptographic Hash Chaining

Each audit record contains a cryptographic hash linked to the previous record.

If any historical record is modified, the chain becomes invalid and verification detects the exact point of failure.

---

# Key Features

- 🔒 Immutable audit records
- 🔗 SHA-256 hash chain integrity protection
- ✅ Cryptographic tamper detection
- 🗄 SQLite support
- 🐘 Optional PostgreSQL support
- ⚡ Zero required runtime dependencies
- 🧩 Framework independent design
- 📦 Lightweight Python integration
- 🛡 Designed for compliance and forensic scenarios

---

# Example

```python
from auditchain import AuditChain

chain = AuditChain("audit.db")

chain.log(
    "alice",
    "invoice.approve",
    "Invoice #4471 approved"
)

is_valid, broken_record = chain.verify()

print(is_valid)