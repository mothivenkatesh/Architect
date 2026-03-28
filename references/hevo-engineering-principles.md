# Real-World Architecture Principles (from Hevo Data Engineering)

Extracted from 15 engineering blog posts at Hevo Data (ships 150Bn+ events/month).

## Database Scaling

**DB-1: Classify data by access pattern before choosing a store.**
Ask: "Is this data read/written only by one node?" If yes → embedded store (RocksDB, SQLite). Only cross-node data belongs in MySQL/Postgres. Hevo moved tracking tables to RocksDB, immediately reducing MySQL CPU and connections.

**DB-2: Deadlocks are a code problem, not a database problem.**
InnoDB detects and resolves deadlocks automatically. The fix: enforce consistent, deterministic lock acquisition order across all code paths touching the same rows.

**DB-3: Database scaling is a data architecture problem first, hardware second.**
Reclassifying data (node-local → embedded, archival → cold storage, hot set → cache) is higher-leverage than adding read replicas.

**DB-4: A database table is a legitimate queue at moderate scale.**
MySQL row-locking + bounded job execution windows is a valid distributed work queue. Don't add Redis/SQS before your queue semantics actually require it.

## Kafka Patterns

**KF-1: Decouple ingestion from processing. Always.**
Ingestion rate and processing rate are never symmetric. Kafka between them prevents slow destinations from blocking fast sources (head-of-line blocking).

**KF-2: Kafka's producer buffer is NOT durable. Use a WAL.**
Messages in Kafka's in-memory producer buffer are lost on crash. Write to a local Write-Ahead Log (memory-mapped files, e.g., BigQueue) before the Kafka buffer. Overhead: microseconds. Guarantee: at-least-once.

**KF-3: Per-customer partitioning provides isolation.**
Sharing topics across customers = noisy-neighbor problems. Per-customer topics/partition sets allow independent lag monitoring, consumer scaling, and isolation.

**KF-4: Time-bounded job execution with "disown" prevents partition starvation.**
Bound processing time (e.g., 1 hour max) and require explicit partition release regardless of success/failure. Prevents hung jobs from starving others.

## Error Handling

**EH-1: Centralize error semantics.**
Map raw error strings → semantic types → user messages centrally. Distributed error-handling code is a smell.

**EH-2: Push-based config distribution, not polling.**
Error classifications need to propagate to all cluster nodes with low latency. Push-based sync beats polling.

**EH-3: Error messages are a product surface.**
The error a user sees determines if they can self-serve the fix. Investing in error classification = investing in customer success + support deflection.

## Schema Management

**SM-1: Schema enforcement must be recoverable, not a failure mode.**
Don't drop events on schema violations. Sideline (quarantine) them with context for human review. Recoverable workflow > hard failure.

**SM-2: Push schema metadata toward a centralized registry.**
Embedding full schema in every Kafka message couples schema management to throughput. Centralized registry decouples them.

**SM-3: Pre-define schemas for external SaaS sources.**
SaaS APIs change without warning. Maintain explicit ERDs for each source to detect deviations before they corrupt destination data.

## AWS Infrastructure

**AWS-1: Replacing managed with self-managed inherits operational burden.**
AWS NAT Gateway handles bandwidth scaling, monitoring, failover. A t3.small NAT instance does not. Every managed→self-managed migration needs: explicit sizing with headroom, bandwidth monitoring, pre-saturation alerts, throttling runbook.

**AWS-2: Instrument self-managed infra to the same level as AWS managed services.**
AWS publishes CloudWatch metrics. Your self-managed substitutes publish nothing by default. Monitor CPU, network throughput, PPS, queue depth. Flat-lining network graphs under load = pre-crash signal.

**AWS-3: Geographic clusters provide performance + compliance.**
Separate regional clusters keep data in appropriate jurisdictions and reduce latency. Worth the operational overhead once you have global customers.

## Testing at Scale

**TS-1: Abstract the data layer in test frameworks.**
Source-agnostic tests compose across hundreds of connectors. Tests describe data contracts, not connection behavior.

**TS-2: Data integrity is the first-class test objective for ETL.**
Primary failure mode is silent data corruption. Structure tests around integrity assertions first, then performance, then edge cases.

## Engineering Culture

**CX-1: Customer feedback loops are technical infrastructure.**
Session recordings, open Slack channels, request tracking = observability for your product.

**CX-2: Engineers own problem scope, not just implementation.**
Give problem statements, not specs. Better outcomes, less back-and-forth.

**CX-3: Audit trails for internal tooling are critical.**
At 100+ customers with multiple operators: maker-checker workflows + full audit logs. Build before an incident forces you.

**CX-4: Enforce explicit tech stack discipline.**
"All technology decisions are discussed and deliberated." KISS is explicit. Prevent the "cool technology" tax. (Hevo CTO: Java, Kafka, MySQL, Redis, RocksDB, React, Angular — that's it.)
