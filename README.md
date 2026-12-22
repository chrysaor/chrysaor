# Jaewoo Kim

Backend & AI Platform Engineer in Tokyo · 15 years in payments and platform backends.
I design engineering environments where coding agents ship production-grade changes safely:
explicit rules, one verification gate, and human checkpoints where they matter.

### Featured

**[jaypay-rs](https://github.com/chrysaor/jaypay-rs)** — wallet payment platform in Rust, rewritten from [the Java version](https://github.com/chrysaor/JayPay) with coding agents
- 8 Rust services in a hexagonal layout on axum and sqlx; sagas, deadlines, outbox and inbox on PostgreSQL in place of Axon; Kafka, Keycloak, OpenTelemetry
- The eight services use 21 MiB of memory where the Java ones used 2738 MiB, and their images are 68 MB instead of 300 MB
- Runs on Docker Compose and on Kubernetes (Helm, Argo CD), AWS in Terraform
- Agents work issue → test → PR under `CLAUDE.md`; `make verify` gates migrations, docs, charts and dependencies; a retrospective for every bug that slipped through

**[Yuzuriha](https://github.com/chrysaor/yuzuriha)** · [crates.io](https://crates.io/crates/yuzuriha) — Rust library for sharing outbound concurrency across tenants in Tokio
- Busy tenants can borrow idle slots. Returning tenants regain priority as calls finish, without interrupting work in flight.
- A separate [TypeScript and V8 experiment](https://github.com/chrysaor/yuzuriha/tree/main/engine) tests deadlines, tool permissions and worker recovery with reviewed code.

**[outlast](https://github.com/chrysaor/outlast)** — Rust library for the outbox, inbox, deadlines, sagas and an event store on PostgreSQL
- For services that run as several processes that can stop at any time: every write commits or rolls back with your own transaction
- Each guarantee names the test that shows it, and the limits are written down; on [crates.io](https://crates.io/crates/outlast)

**[revgate](https://github.com/chrysaor/revgate)** — Rust CLI that gates a Kubernetes rollout for agents and CI
- Compares the HTTP 5xx rate and the p95 latency of two revisions from OpenTelemetry traces, read from ClickHouse, Grafana Tempo or IMBH
- Answers with one JSON verdict, a confidence interval and the failing traces as evidence

**[oncalendar](https://github.com/chrysaor/oncalendar)** — Rust parser for systemd `OnCalendar=` expressions

### Open source contributions

**[Asterisk](https://github.com/asterisk/asterisk)** — open source telephony server
- Reported and fixed two regressions of `res_aeap` since 20.21.0: a crash on disconnect when the read thread errors out ([#2351](https://github.com/asterisk/asterisk/pull/2351)), and every disconnect logged as an unrecoverable read error ([#2353](https://github.com/asterisk/asterisk/pull/2353))
- Reproduced both under load, 100 concurrent calls, and both are merged to master and to the release branches 20 to 24

### Experience

- **Mobilus** (Tokyo) — Backend Developer · 2026– · voice AI agents for enterprise customers: speech pipeline, LLM agents with guardrails, RAG
- **Growth xPartners** (Tokyo) — Software Engineer · 2025–2026
- **Neosapience** (Seoul, AI voice) — Senior Software Engineer · 2022–2025
- **Influential** — Senior SWE · microservice backend, recommendation system and data pipelines
- **KOLON BENIT** — microservice backend and payment integration for an O2O service in China
- **SK planet** — ONE store in-app purchase platform, Android security platform
- Patent: mobile payment processing system · AWS SAA

### Stack

Java/Spring · Python/FastAPI · Rust · Kafka · PostgreSQL · Kubernetes · AWS · Terraform · LLM agents · RAG · MCP · Claude Code

📫 [LinkedIn](https://www.linkedin.com/in/jaewoo-kim-84b1a327)
