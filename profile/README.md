# Accord ERP Automation

Production-minded ERPNext automation for warehouse operations, mobile workflows, scale integrations, Zebra printing, delivery processes, and operational back-office tooling.

We build the connective layer around ERPNext: fast backend services, mobile clients for field teams, read-only catalog APIs, and specialized modules that help Accord's operational systems move with less friction.

## Platform Map

```mermaid
flowchart LR
    ERP["ERPNext / MariaDB"] --> Read["Read-only catalog APIs"]
    ERP --> Bridge["Accord mobile bridge"]
    Read --> Mobile["Flutter mobile apps"]
    Bridge --> Mobile
    Scale["Scales and Zebra printers"] --> GScale["GScale platform"]
    GScale --> ERP
    GScale --> Bot["Telegram operations"]
    Custom["ERP custom fields"] --> Bridge
```

## Repositories

| Area | Repository | Stack | Purpose |
| --- | --- | --- | --- |
| Accord mobile backend | [`accord_mobile_server`](https://github.com/accord-erp-automation/accord_mobile_server) | Go | Bridge service connecting ERPNext with mobile clients and operational workflows. |
| Accord mobile app | [`accord_mobile`](https://github.com/accord-erp-automation/accord_mobile) | Flutter / Dart | Warehouse, delivery, and admin mobile workflows for ERPNext. |
| GScale backend | [`gscale-platform`](https://github.com/accord-erp-automation/gscale-platform) | Go | Scale, Zebra, mobile API, Telegram bot, archive, and ERPNext workflow orchestration. |
| GScale catalog API | [`gscale-erp-read`](https://github.com/accord-erp-automation/gscale-erp-read) | Go | Read-only ERPNext item, warehouse, and stock metadata API. |
| GScale catalog API | [`gscale-erp-read-rs`](https://github.com/accord-erp-automation/gscale-erp-read-rs) | Rust | Rust implementation of the read-only ERP catalog API. |
| GScale mobile app | [`gscale-mobile-app`](https://github.com/accord-erp-automation/gscale-mobile-app) | Flutter / Dart | Material 3 mobile client for the GScale platform. |
| ERPNext module | [`accord_erp_custom_field`](https://github.com/accord-erp-automation/accord_erp_custom_field) | Python | ERPNext custom field module for structured bridge-service communication. |

## Engineering Standards

- Clear service ownership and small, focused APIs.
- Read-only ERP access where mutation is not required.
- Mobile-first workflows for real operational staff.
- Hardware integrations treated as first-class production systems.
- Security reports handled privately and quickly through the organization security policy.

## Core Domains

- ERPNext workflow automation
- Warehouse and delivery operations
- Mobile workforce tooling
- Scale and Zebra printer orchestration
- Operational archive and audit trails
- Telegram-assisted operations

---

Built for pragmatic automation, reliable field workflows, and ERP systems that stay understandable as they grow.
