# AuditChain

<<<<<<< HEAD
> **Cryptographically verifiable audit logging for Python applications.**
>
> AuditChain is a tamper-evident audit logging library that lets you prove your audit logs have never been modified — even by a compromised database administrator.

---

## Why AuditChain?

Most audit logs are just database tables.

If someone gains privileged database access, they can modify or delete audit records without leaving evidence.

AuditChain solves this by combining **database-level immutability** with **cryptographic hash chaining**, allowing you to detect any unauthorized modification.

### Key Features

- 🔒 Database-level immutable audit records
- 🔗 SHA-256 hash chain integrity protection
- ✅ Cryptographic tamper detection
- 🗄 SQLite support out of the box
- 🐘 Optional PostgreSQL backend
- ⚡ Zero required runtime dependencies
- 🧩 Framework agnostic
- 📦 Lightweight and easy to integrate
- 🛡 Built for compliance, security, and forensic use cases

---

# How It Works

```
Your Application
        │
        ▼
+------------------------+
|      AuditChain        |
|------------------------|
| SHA-256 Hash Chaining  |
| Immutable Audit Log    |
+------------------------+
        │
        ▼
+------------------------+
| SQLite / PostgreSQL    |
| Trigger-Protected      |
| Audit Table            |
+------------------------+
        │
        ▼
verify()

✔ Log Intact
or
❌ Tampering Detected
```

AuditChain protects audit logs with two independent security layers.

### 1. Database-Level Immutability

The audit table rejects **UPDATE** and **DELETE** operations using database triggers.

Even direct SQL access cannot silently modify existing audit records.

### 2. Cryptographic Verification

Every record contains the hash of the previous record.

If someone bypasses database protections and edits historical data, the hash chain immediately breaks.

Calling

```python
verify()
```

detects the exact record where tampering occurred.

---

# Why Not a Normal Audit Table?

Traditional audit logging relies on database permissions.

That means an administrator with sufficient privileges can modify history without leaving evidence.

AuditChain assumes privileged access may eventually be compromised.

Instead of trusting administrators, it provides cryptographic proof that audit history remains intact.

---

# Installation

SQLite backend:

```bash
pip install auditchain
```

PostgreSQL backend:

```bash
pip install "auditchain[postgres]"
```

---

# Quick Start
=======
**A tamper-evident, hash-chained, database-immutable audit log for
Python applications.**

Drop it into an existing app and get an audit trail that a compromised
admin account, a malicious insider, or a buggy migration cannot
silently rewrite — and that you can prove, cryptographically, was
never rewritten.

## What It Is

A small Python library (SQLite by default, PostgreSQL optional) that
replaces "we log to a table and hope nobody edits it" with two
independent, layered protections:

1. **Structural immutability.** `UPDATE`/`DELETE` against the audit
   table are rejected by database triggers — not by application code.
   Even a direct SQL session with full database credentials cannot
   alter a row.
2. **Cryptographic tamper-evidence.** Every record's hash incorporates
   the hash of the record before it. If someone bypasses the triggers
   entirely (drops them, then edits a row — the threat model of a
   fully compromised database superuser), the hash chain still breaks
   at that exact record, and `verify()` finds it.

Neither protection depends on trusting the attacker's access level.
See it happen in 10 seconds: `python examples/tamper_demo.py`.

## What Problem It Solves

Most application audit logs are a table with `INSERT`/`UPDATE`/`DELETE`
permissions no different from any other table. That means "our audit
log proves what happened" is really "our audit log proves what
happened, unless someone with DB access edited it — which we have no
way to detect." That gap is exactly what auditors, security reviewers,
and opposing counsel probe first. AuditChain closes it with about five
lines of integration code.

## Who Should Buy This

Any team that needs to answer "can you prove this log wasn't altered?"
with more than "we trust our own access controls" — typically because
a SOC 2 auditor, a HIPAA compliance officer, a PCI assessor, an
internal security review, or a legal/evidentiary requirement is asking
the question. See [BUYER.md](BUYER.md) for a detailed breakdown by
industry and company type.

## Architecture

```
Your application
      |
      |  chain.log(actor, action, details, metadata=...)
      v
+---------------------------+
|  AuditChain / PostgresAuditChain   |
|  - computes SHA-256 hash chain      |
|  - one INSERT per record            |
+---------------------------+
      |
      v
+---------------------------+
|  AuditChainLog table               |
|  - UPDATE trigger -> rejected       |
|  - DELETE trigger -> rejected       |
+---------------------------+
      |
      | chain.verify()
      v
Recomputes every record's hash top-to-bottom;
returns (True, None) or (False, first_broken_id)
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for the full design rationale,
including why triggers *and* hashing are both necessary (neither alone
is sufficient — see that document for why).

## Installation

```bash
pip install auditchain              # SQLite backend, zero dependencies
pip install "auditchain[postgres]"  # + PostgreSQL backend
```

See [INSTALL.md](INSTALL.md) for source installs, offline/air-gapped
installs, and the PostgreSQL backend setup.

## Quick Start
>>>>>>> 8ca9e80238cb3878962b484cd08a5e2569ae1930

```python
from auditchain import AuditChain

chain = AuditChain("audit.db")

<<<<<<< HEAD
chain.log(
    actor="alice",
    action="invoice.approve",
    details="Invoice #4471 ($12,000)"
)

is_valid, broken_record = chain.verify()

assert is_valid
```

---

# Try the Tamper Demo

See AuditChain detect a forged audit log in seconds.

```bash
python examples/tamper_demo.py
```

The demo:

- creates an audit log
- attempts to modify history
- verifies the chain
- reports the exact record where tampering occurred

---

# Typical Use Cases

AuditChain is designed for applications requiring trustworthy audit trails, including:

- SaaS platforms
- Financial services
- Healthcare software
- Government systems
- Enterprise applications
- Internal security tooling
- Compliance platforms
- Identity & Access Management
- Digital evidence systems
- Forensic logging

---

# Project Structure

```
src/
tests/
examples/
sales-assets/

README.md
API.md
INSTALL.md
ARCHITECTURE.md
FAQ.md
ROADMAP.md
BUYER.md
PRODUCT.md
SALES.md
VALUE.md
```

---

# Documentation

| Document | Description |
|----------|-------------|
| INSTALL.md | Installation Guide |
| API.md | API Reference |
| ARCHITECTURE.md | Internal Design |
| FAQ.md | Frequently Asked Questions |
| ROADMAP.md | Future Development |
| BUYER.md | Target Customers |
| PRODUCT.md | Product Overview |
| SALES.md | Commercial Information |
| VALUE.md | Business Value |

---

# Design Goals

AuditChain was designed around five principles.

- Security first
- Simple integration
- Minimal dependencies
- Transparent verification
- Production-ready architecture

---

# Commercial Licensing

AuditChain is commercial software.

Commercial licenses, OEM licensing, enterprise support, and white-label agreements are available.

See:

- COMMERCIAL_LICENSE.md
- SALES.md

for licensing options.

---

# Roadmap

Current version includes:

- SQLite backend
- PostgreSQL backend
- Immutable database triggers
- SHA-256 hash chaining
- Integrity verification
- Integration examples

Planned future work:

- MySQL support
- SQL Server support
- REST API
- Dashboard
- Additional integrations

See ROADMAP.md for details.

---

# Support

Commercial support is available for enterprise customers.

Questions:

- Sales
- OEM Licensing
- Enterprise Integration
- Technical Support

See SALES.md.

---

# AuditChain

**Trust your audit logs because you can verify them — not because you trust whoever has database access.**
=======
chain.log("alice", "invoice.approve", "invoice #4471, $12,000.00")

is_intact, broken_id = chain.verify()
assert is_intact
```

Run it yourself: `python examples/quickstart.py`. See
[examples/](examples/) for the tamper-detection demo and a
framework-agnostic integration pattern (decorator + explicit-call
styles), and [API.md](API.md) for the full method reference.

## Dependencies

**Core library: none.** Pure Python 3.9+ standard library (`sqlite3`,
`hashlib`, `json`, `datetime`). The PostgreSQL backend is an optional
extra requiring `psycopg2` only if you use it.

## License

Commercial software — see [LICENSE_TEMPLATE.md](LICENSE_TEMPLATE.md)
for licensing structure and [SALES.md](SALES.md) /
[../commercial-products/Audit-Chain](.) for pricing.

## Roadmap

See [ROADMAP.md](ROADMAP.md).
>>>>>>> 8ca9e80238cb3878962b484cd08a5e2569ae1930
