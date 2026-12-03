# Jaewoo Kim

Backend & AI Platform Engineer in Tokyo · 15 years in payments and platform backends.
I design engineering environments where coding agents ship production-grade changes safely:
explicit rules, one verification gate, and human checkpoints where they matter.

### Featured

**[jaypay-rs](https://github.com/chrysaor/jaypay-rs)** — wallet payment platform in Rust, rewritten from [the Java version](https://github.com/chrysaor/JayPay) with coding agents
- 8 Rust services in a hexagonal layout on axum and sqlx; sagas, deadlines, outbox and inbox on PostgreSQL in place of Axon; Kafka, Keycloak, OpenTelemetry
- The eight services use 21 MiB of memory where the Java ones used 2738 MiB, and their images are 68 MB instead of 300 MB
- Runs on Docker Compose and on Kubernetes (Helm, Argo CD), AWS in Terraform
- Agents work issue → test → PR under `CLAUDE.md`; `make verify` gates migrations, docs, charts and dependencies
- 40+ merged PRs, decision records, and a retrospective for every bug that slipped through

**[oncalendar](https://github.com/chrysaor/oncalendar)** — Rust parser for systemd `OnCalendar=` expressions

### Experience

- **Mobilus** (Tokyo) — Backend Developer · 2026–
- **Growth xPartners** (Tokyo) — Software Engineer · 2025–2026
- **Neosapience** (Seoul, AI voice) — Senior Software Engineer · 2022–2025
- **Influential** — Senior SWE · microservice backend, recommendation system and data pipelines
- **KOLON BENIT** — microservice backend and payment integration for an O2O service in China
- **SK planet** — ONE store in-app purchase platform, Android security platform
- Patent: mobile payment processing system · AWS SAA

### Stack

Java/Spring · Python/FastAPI · Rust · Kafka · PostgreSQL · Kubernetes · Terraform · Claude Code

📫 [LinkedIn](https://www.linkedin.com/in/jaewoo-kim-84b1a327)
