# Accord ERP Automation

Accord ERP Automation is a production engineering organization focused on
ERPNext-centered operational systems: warehouse execution, mobile workforce
flows, delivery processes, scale integrations, Zebra printing, read-optimized
ERP APIs, and automation layers that keep real operations measurable and
reliable.

The organization builds around a simple boundary: ERPNext remains the system of
record, while specialized services provide fast mobile APIs, deterministic
read models, hardware orchestration, notification flows, and operational tools
that are easier to test, benchmark, deploy, and evolve independently.

## Research Direction

The platform is developed as an engineering research program around practical
ERP performance and reliability:

- Preserve ERPNext business semantics while reducing operational latency.
- Use direct MariaDB reads only for deterministic read models and search.
- Keep mutations inside ERPNext REST so validations, hooks, permissions, and
  document side effects remain owned by ERPNext.
- Compare Go and Rust implementations with production-like datasets before
  declaring a replacement ready.
- Treat mobile users, warehouse staff, operators, scales, printers, and
  back-office workflows as one connected system instead of isolated apps.
- Prefer measured evidence over assumptions: benchmark first, optimize second,
  document the result.

## Platform Architecture

```mermaid
flowchart TB
    ERP["ERPNext<br/>Documents, permissions, hooks"]
    DB["MariaDB<br/>ERPNext read model source"]
    Custom["accord_erp_custom_field<br/>Structured bridge fields"]

    RustMobile["accord_mobile_server_rs<br/>Rust production mobile backend"]
    GoMobile["accord_mobile_server<br/>Legacy Go mobile backend"]
    Mobile["accord_mobile<br/>Flutter mobile app"]

    GScale["gscale-platform<br/>Scale, Zebra, Telegram, archive"]
    CatalogGo["gscale-erp-read<br/>Go read-only catalog API"]
    CatalogRust["gscale-erp-read-rs<br/>Rust read-only catalog API"]
    GScaleApp["gscale-mobile-app<br/>Flutter GScale client"]

    FCM["Firebase Cloud Messaging"]
    AI["Gemini Vision<br/>Werka image search"]
    Hardware["Scales and Zebra printers"]
    Telegram["Telegram operations"]

    ERP --> DB
    ERP --> Custom
    DB --> RustMobile
    DB --> CatalogGo
    DB --> CatalogRust
    Custom --> RustMobile
    RustMobile --> ERP
    RustMobile --> FCM
    RustMobile --> AI
    RustMobile --> Mobile
    GoMobile --> Mobile

    Hardware --> GScale
    GScale --> ERP
    GScale --> Telegram
    CatalogGo --> GScale
    CatalogRust --> GScale
    GScale --> GScaleApp
```

## Current Production Focus

The primary active migration is the Accord mobile backend replacement:

- Legacy implementation: [`accord_mobile_server`](https://github.com/accord-erp-automation/accord_mobile_server), Go.
- Production Rust implementation: [`accord_mobile_server_rs`](https://github.com/accord-erp-automation/accord_mobile_server_rs), Rust/Axum/Tokio.
- Mobile client contract: unchanged HTTP routes, auth order, status codes,
  JSON shapes, push behavior, and ERPNext side effects.
- Read strategy: direct MariaDB projections for read-heavy mobile views.
- Write strategy: ERPNext REST for all document mutations.
- Local state strategy: LMDB for sessions, profile preferences, push tokens,
  and admin operational state.

The Rust backend has a published production release:

- Latest release: [`accord_mobile_server_rs v1.1.0`](https://github.com/accord-erp-automation/accord_mobile_server_rs/releases/tag/v1.1.0)
- Production validation: Go vs Rust benchmark after LMDB migration, SQL
  pushdown, HTTP/healthz tuning, Hyper HTTP/1 accept-loop tuning, and
  FD-pressure fix.
- Verification baseline: `cargo fmt --check` and `cargo test --locked`.

## Evidence Snapshot

The Rust mobile backend is validated with production-like ERPNext data and
side-by-side Go/Rust benchmarks. Key final benchmark results:

| Workload | Rust | Go | Observation |
| --- | ---: | ---: | --- |
| Admin login, `5k/100` | `5313.61 RPS`, p95 `28ms` | `36.52 RPS`, p95 `5106ms` | Rust removes the JSON session bottleneck. |
| Push token write, `5k/100` | `5847.71 RPS`, p95 `21ms` | `500.24 RPS`, p95 `44ms` | Rust LMDB write path is substantially faster. |
| Werka summary read, `3k/100` | `2488.98 RPS`, p95 `55ms` | `2712.03 RPS`, p95 `73ms` | Go has slightly higher RPS; Rust has lower p95. |
| Werka home read, `3k/100` | `735.85 RPS`, p95 `194ms` | `662.19 RPS`, p95 `340ms` | Rust wins throughput and tail latency. |
| Health crash stress, `60k/1000` | `0` failed | `0` failed | Rust remains stable after FD-pressure fix. |
| Push crash stress, `20k/500` | `0` failed | `0` failed | Rust remains stable under write pressure. |

Production health after the benchmark stayed `{"ok":true}`, with
`NRestarts=0` and `LimitNOFILE=65535`.

Benchmark documentation lives in the Rust backend repository:

- [`2026-05-15-final-go-vs-rust-production-battle.md`](https://github.com/accord-erp-automation/accord_mobile_server_rs/blob/main/docs/benchmarks/2026-05-15-final-go-vs-rust-production-battle.md)
- [`2026-05-15-go-vs-rust-lmdb-default-battle.md`](https://github.com/accord-erp-automation/accord_mobile_server_rs/blob/main/docs/benchmarks/2026-05-15-go-vs-rust-lmdb-default-battle.md)
- [`2026-05-15-session-store-lmdb.md`](https://github.com/accord-erp-automation/accord_mobile_server_rs/blob/main/docs/benchmarks/2026-05-15-session-store-lmdb.md)
- [`2026-05-15-sql-pushdown.md`](https://github.com/accord-erp-automation/accord_mobile_server_rs/blob/main/docs/benchmarks/2026-05-15-sql-pushdown.md)

## Repository Map

| Domain | Repository | Stack | Role |
| --- | --- | --- | --- |
| Accord mobile backend | [`accord_mobile_server_rs`](https://github.com/accord-erp-automation/accord_mobile_server_rs) | Rust, Axum, Tokio, SQLx, LMDB | Production mobile backend with ERPNext REST mutations, direct MariaDB reads, FCM push, Gemini Vision, and Go-contract parity. |
| Accord mobile backend | [`accord_mobile_server`](https://github.com/accord-erp-automation/accord_mobile_server) | Go | Legacy mobile bridge and behavior reference for API parity. |
| Accord mobile app | [`accord_mobile`](https://github.com/accord-erp-automation/accord_mobile) | Flutter, Dart | Warehouse, delivery, supplier, customer, Werka, and admin mobile workflows. |
| ERPNext extension | [`accord_erp_custom_field`](https://github.com/accord-erp-automation/accord_erp_custom_field) | Python, Frappe | ERPNext custom fields required for structured bridge-service filtering and communication. |
| GScale backend | [`gscale-platform`](https://github.com/accord-erp-automation/gscale-platform) | Go | Scale/Zebra orchestration, mobile API, Telegram operations, archive storage, and ERPNext workflow integration. |
| GScale catalog API | [`gscale-erp-read`](https://github.com/accord-erp-automation/gscale-erp-read) | Go | Read-only ERPNext item, warehouse, and stock metadata API. |
| GScale catalog API | [`gscale-erp-read-rs`](https://github.com/accord-erp-automation/gscale-erp-read-rs) | Rust | Rust implementation of the read-only GScale ERP catalog API. |
| GScale mobile app | [`gscale-mobile-app`](https://github.com/accord-erp-automation/gscale-mobile-app) | Flutter, Dart | Mobile client for the GScale operational platform. |
| Organization metadata | [`.github`](https://github.com/accord-erp-automation/.github) | Markdown, GitHub config | Organization profile and community health files. |

## Engineering Principles

### ERPNext remains authoritative

Business mutations go through ERPNext REST. Direct database access is used only
for read models, lookup, search, aggregation, and projections where the result
can be proven equivalent to the mobile contract.

### Compatibility is a product requirement

Replacement services must preserve the mobile client contract: routes, query
defaults, auth order, error bodies, status codes, JSON shapes, push behavior,
and ERPNext side effects.

### Performance work must be measured

Optimization is accepted only with reproducible evidence: before/after
benchmarks, production-like datasets, failure counts, latency percentiles, CPU
and memory observations, and documented tradeoffs.

### Local state must fit the workload

Session, profile, push-token, and admin runtime state are small, hot,
persistent operational datasets. LMDB is used where full JSON rewrites create
latency amplification under login/session pressure.

### Operational staff define the UX

Search, filtering, mobile flows, printer integration, and notification behavior
are designed for real warehouse and delivery users, including staff with uneven
technical literacy. A fast system is not allowed to become less usable.

## Core Domains

- ERPNext workflow automation.
- Warehouse receiving, confirmation, return, and delivery operations.
- Supplier, customer, Werka, and admin mobile workflows.
- Scale and Zebra printer orchestration.
- Read-only ERP catalog APIs.
- Push notification and operational messaging flows.
- AI-assisted item/customer/supplier search.
- Archive, audit, and field-activity traceability.

## Security and Operations

- Keep ERPNext credentials, Firebase service accounts, and production secrets
  out of repositories.
- Report vulnerabilities privately through the organization security policy.
- Benchmark with production-like data, but avoid unsafe mutation stress against
  live ERPNext documents.
- Treat hardware integrations and mobile field workflows as production systems,
  not demos.
- Keep operational handoff documents current when architecture or performance
  behavior changes.

---

Accord ERP Automation exists to make ERPNext-backed operations faster,
observable, and safer without hiding the business system underneath.
