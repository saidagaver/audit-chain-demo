# Architecture

## Design Goal

Give an application a technical (not merely policy-based) guarantee
that its audit records were not altered after being written — without
adding an operational dependency (no separate service, no message
queue, no external database).

## Why Two Layers, Not One

**Triggers alone are not enough.** A database trigger stops a normal
`UPDATE`/`DELETE` statement, but it does not stop an attacker who has
enough privilege to modify the schema itself — drop the trigger, edit
the row, and (if they're careful) nothing in the row's own data
reveals the change.

**A hash chain alone is not enough either.** If application code (or
an attacker with ordinary write access) can freely `UPDATE` a row and
its `record_hash`/`previous_hash` columns together, they can also
recompute a consistent-looking chain from that point forward — the
tampering would be invisible to `verify()`.

**Together, they cover both cases.** The trigger stops the easy attack
(a normal `UPDATE`/`DELETE`) outright. If an attacker has enough
privilege to remove the trigger too, they can edit the row's content
columns, but doing so without also recomputing every subsequent
record's `previous_hash` (a much larger, much more detectable
operation, and one this library gives the *victim* the tool to check
via `verify()`) leaves the chain broken at exactly the edited record.
Neither layer alone defends against a privileged attacker; both
together raise the cost of an undetected edit from "one `UPDATE`
statement" to "rewrite the entire tail of the log consistently, hope
no one runs `verify()` in the meantime, and hope no independent copy
of the log exists anywhere else."

## Data Flow

```
application code
     |
     |  chain.log(actor, action, details, metadata)
     v
AuditChain.log()
     |  1. reads the last record's hash (previous_hash)
     |  2. computes record_hash = SHA256(ts|actor|action|details|metadata|previous_hash)
     |  3. INSERTs the new row
     v
AuditChainLog table  <---- BEFORE UPDATE / BEFORE DELETE triggers reject any write
     |
     |  chain.verify()
     v
walks every row in id order, recomputes each record_hash from its own
stored fields and the previous row's record_hash, and compares against
what's stored — returns (True, None) or (False, id_of_first_mismatch)
```

## Why Hashes Are Computed From Stored Fields, Not Trusted Blindly

`verify()` never trusts a row's own `record_hash` at face value — it
recomputes it independently from that row's `ts`/`actor`/`action`/
`details`/`metadata` and the *previous* row's `record_hash`, then
compares. This is what makes an isolated single-row edit detectable:
changing `details` on row N without also changing `record_hash` on row
N (and `previous_hash` on row N+1, and so on down the chain) causes the
very next `verify()` call to fail exactly at row N.

## Backend Parity

`AuditChain` (SQLite) and `PostgresAuditChain` (PostgreSQL) expose an
identical method surface and identical hashing logic (`_sha256_hex` is
shared code, not reimplemented per backend), so application code that
calls `log()`/`verify()`/`history()` does not need to change when
switching backends. The two backends' SQL schemas
(`schema.sql`/`schema_postgres.sql`) are hand-verified to produce the
same immutability behavior, expressed in each database's own trigger
syntax (`RAISE(ABORT, ...)` for SQLite, a PL/pgSQL trigger function for
PostgreSQL) — this pattern is not new for this release; it mirrors a
dual-backend audit table already proven inside the parent platform
this library was extracted from (see that project's own
[due-diligence audit](../../docs/product/due-diligence/01-technical-audit.md)
for independent verification of the source pattern).

## Performance

`log()` is O(1): one `SELECT ... ORDER BY id DESC LIMIT 1` plus one
`INSERT`. `verify()` is O(n) in the number of records — a full
recomputation. For most applications, run `verify()` on a schedule
(hourly/daily) or on-demand (before a compliance export, before an
audit) rather than after every write. If your audit volume is high
enough that a full O(n) `verify()` becomes a bottleneck, see
[ROADMAP.md](ROADMAP.md) for planned checkpoint/incremental
verification support.

## Known Limitation: Whole-File Rollback

The hash chain proves *internal consistency* — that the records
present are unmodified relative to each other. It does not, by itself,
prove that the database file you're looking at is the *most recent*
one. An attacker capable of silently restoring an entire earlier,
internally-consistent backup (rather than editing a row within the
current file) would produce a chain that verifies as intact, simply
truncated. Defending against that specific threat requires an
external, independent record of the chain's latest hash at a point in
time (e.g., periodically publishing or externally timestamping the
current head hash) — see [ROADMAP.md](ROADMAP.md) for the planned
attestation option. Disclose this explicitly to any buyer relying on
AuditChain for legal-evidentiary purposes rather than internal
compliance/security review.

## What This Is Deliberately Not

Not a SIEM, not a log-aggregation platform, not a general-purpose
logging framework, and not a replacement for structured application
logging (`logging`, `structlog`, etc.) — it is a narrow, auditable
component for the specific subset of events where "prove this wasn't
altered" matters. Most applications should log far more than they
write to an `AuditChain` instance; write to it only for the
security/compliance-relevant subset.
