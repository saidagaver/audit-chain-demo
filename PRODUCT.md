# Product Description

## Commercial Description

AuditChain is a licensed Python library that gives any application a
tamper-evident audit log in about five lines of integration code. It
is not a SaaS platform, not a dashboard, and not a logging framework
replacement — it is a narrow, deliberately small component that does
one thing a compliance or security review actually asks about: *can
you prove this record wasn't altered after the fact.*

## Target Industries

- **B2B SaaS** (especially companies pursuing or holding SOC 2 Type II)
- **Fintech / payments** (transaction and approval trails)
- **Healthtech** (HIPAA-relevant access logs)
- **Legal tech / document management** (chain-of-custody requirements)
- **Government contractors and public-safety software vendors**
  (evidentiary-grade logging requirements)
- **Internal platform/security teams** at any company large enough to
  have a dedicated security review process

## Typical Customers

- A Series A–C SaaS company preparing for its first SOC 2 audit and
  discovering their audit log is "just a table."
- A fintech engineering team whose compliance officer has asked "prove
  no one edited the approval log" and the honest current answer is
  "we can't."
- A security engineering team at a mid-size company doing an internal
  build-vs-buy evaluation for tamper-evident logging, ahead of a
  larger observability/SIEM investment.
- A government-adjacent software vendor (see the parent platform's own
  [Buyer Analysis](../../docs/product/due-diligence/03-buyer-analysis.md))
  that needs this specific capability without licensing an entire
  enforcement platform to get it.

## Pain Points This Solves

1. "Our audit log is just a database table — anyone with DB access
   could edit it, and we'd never know."
2. "Our SOC 2 auditor asked how we guarantee log integrity, and our
   honest answer is access control policy, not a technical control."
3. "We don't want to build and maintain hash-chaining and immutability
   triggers ourselves — it's a small amount of code, but it's exactly
   the kind of small amount of code that's easy to get subtly wrong."
4. "We need this for one specific compliance-sensitive subsystem, not
   a company-wide logging platform migration."

## Business Value

- Converts "we have access controls" into "we have a technical control
  that is independently verifiable, including against our own admins,"
  which is a materially stronger answer in an audit, a security
  questionnaire, or a legal proceeding.
- Costs less, in money and integration time, than building the same
  guarantee in-house — and is far less likely to be gotten subtly
  wrong, which is the actual risk of a DIY implementation (see
  [VALUE.md](VALUE.md) for the build-vs-buy cost comparison).
- Adds no operational dependency: no external service, no message
  queue, no separate database to run — it lives inside the
  application's existing database.

## Competitive Advantages

- **Zero required dependencies** — a five-minute integration, not a
  new infrastructure component to operate.
- **Two independent protection layers**, not one — most DIY or
  competing approaches implement only application-layer checks
  (defeated by direct DB access) or only a hash chain (which detects
  tampering after the fact but doesn't prevent the easy case). See
  [competitive comparison](sales-assets/competitive-comparison.md).
- **The claims are directly, immediately verifiable.** A buyer's own
  engineer can run `examples/tamper_demo.py` and watch both protection
  layers fail an actual attack attempt, in under a minute, before any
  purchase conversation happens.

## Maturity

This is a young, narrowly-scoped commercial product extracted from a
larger platform's proven internal implementation (the same hash-chain
and immutability-trigger pattern secures the audit log in the
[Intelligent National Traffic Enforcement Platform](../../README.md),
where it has passed that platform's full automated test suite — see
that project's own
[due-diligence audit](../../docs/product/due-diligence/01-technical-audit.md)
for the independent verification). As a standalone package, AuditChain
itself is new: no external production deployments yet, no
certifications, no reference customers. It is small and simple enough
that this maturity gap matters much less than it would for a large
platform — a buyer's own engineer can read the entire core
implementation (`src/auditchain/core.py`, under 200 lines) in a single
sitting, which is itself the trust-building mechanism for a product
this size, not a substitute for a track record but a meaningfully
faster path to one.

## Commercial Readiness

Ready to license today for the SQLite path (zero dependencies, fully
tested). The PostgreSQL backend is implemented and follows the same
pattern proven in the parent platform, but has less standalone test
coverage than the SQLite path as of this release — see
[ROADMAP.md](ROADMAP.md) and disclose this honestly to any buyer
evaluating the PostgreSQL backend specifically.
