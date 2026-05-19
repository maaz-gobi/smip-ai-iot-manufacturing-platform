# SMIP — Frequently Asked Questions

Real questions from real evaluations. Honest answers.

## What is SMIP?

SMIP (Smart Manufacturing Intelligence Platform) is a unified, AI-augmented, IoT-ready operations dashboard for manufacturers. It combines what would traditionally require a Manufacturing Execution System (MES), an Enterprise Resource Planning (ERP) layer, an Industrial IoT (IIoT) gateway, a Warehouse Management System (WMS), and a lightweight CRM into a single coherent platform with real-time updates and an AI co-pilot.

## Who built SMIP?

[Advenno](https://advenno.com) — an engineering team specializing in real-time data platforms, AI integration, and IoT-ready systems for manufacturing and operations-heavy businesses. Lead engineers Muhammad Tanveer and Muhammad Maaz.

## Is SMIP open source?

No. SMIP is **proprietary, licensed per-deployment**. The source code lives in a private repository. This GitHub page is a public showcase for marketing and evaluation.

## What does it cost?

Standard MVP build pricing depends on scope. Typical engagements are $12k–$25k for the four-week MVP, with optional Phase-2 add-ons (predictive maintenance ML, dealer portal, computer vision QC, etc.) priced separately. Self-hosted, so no recurring SaaS subscription — you own the infrastructure and the code. [Contact us](../README.md#contact--demo) for a quote against your specific operation.

## What industries does SMIP work in?

Any factory operation. Discrete (electronics, automotive parts, fitness equipment, furniture, industrial equipment). Process (food & beverage, pharmaceutical, chemicals, cosmetics). Job-shop (metal fabrication, CNC, welding, plastics). Textile & apparel. See [`use-cases.md`](use-cases.md) for industry-specific examples.

## Do I need to buy specific IoT hardware?

No. SMIP is vendor-agnostic — it supports eight industrial IoT protocols natively (MQTT, REST, CSV, Modbus TCP, OPC-UA, Siemens S7, Webhook, Simulated). Bring your own sensors, PLCs, or hardware vendor; SMIP integrates with them. The integration spec is a one-page document any competent IoT vendor can implement against in days.

## Can SMIP run without IoT?

Yes. The platform is fully functional without any IoT sensors connected — production data, inventory, sales, dispatch, accounts, QR tracking, and AI insights all work on manually-entered or imported data. The IoT layer is **additive** — when you turn on sensors, the dashboards light up with real-time machine telemetry.

## What AI does SMIP use?

Anthropic's Claude (Sonnet for routine work, Opus for complex reasoning). Used for:
- AI-authored daily executive briefings
- Natural-language query translation (English → safe SQL)
- Summarization of long-form operational notes

Plus classical ML (Facebook Prophet, XGBoost, scikit-learn) for time-series forecasting where LLMs aren't the right tool.

## How does SMIP prevent AI hallucinations?

Five layers of guardrails:
1. **Schema-aware prompts** — Claude only sees a curated view of what exists; cannot invent tables
2. **Structured output validation** — every AI response is Zod-validated JSON
3. **SQL allowlist parser** — generated SQL must pass a strict whitelist (SELECT only, no DDL/DML, no UNION ALL, query timeout, row limit)
4. **Read-only database role** — even if a destructive query slipped past parsing, the DB refuses it
5. **Canned fallback** — when Claude API is unavailable or confidence is low, the platform shows a deterministic answer rather than hallucinating

Every AI query is logged and auditable.

## Where does SMIP run?

Your cloud account. AWS, Azure, GCP, DigitalOcean, Hetzner — your choice. SMIP deploys to a single VPS or scales horizontally behind a load balancer. **You own the data, the code, the database, the infrastructure bill.** No SaaS lock-in. No vendor hostage.

## Can I run SMIP on-premise (air-gapped)?

Yes. SMIP runs on-prem with no internet dependency for the core platform. The only optional internet dependency is the Claude API for AI features — if your operation requires fully air-gapped deployment, AI features can be disabled or swapped for a self-hosted LLM (Llama-3, Mistral, etc.).

## How does SMIP compare to SAP or Oracle?

For most small-to-mid factories (under $50M revenue), SMIP is a leaner, more modern alternative. It delivers the operational dashboards, IoT layer, AI co-pilot, and traceability that mid-market manufacturers actually use — without the seven-figure enterprise tag. For Fortune 500 manufacturers already on SAP / Oracle, SMIP integrates as an operational layer.

| | SMIP | SAP S/4HANA | Oracle ERP Cloud |
|---|---|---|---|
| Target market | $1M–$50M revenue manufacturers | $500M+ enterprises | $500M+ enterprises |
| Typical deployment | 4 weeks | 12–24 months | 12–24 months |
| Total cost | $12k–$50k MVP + your hosting | $1M–$10M+ | $1M–$10M+ |
| IoT integration | Native, 8 protocols | Add-on (Leonardo / SAP IIoT) | Add-on |
| AI co-pilot | Native (Claude) | Add-on (Joule) | Add-on (Oracle AI) |
| Self-hosted | Yes, your cloud | SaaS or on-prem | SaaS or on-prem |
| Source code ownership | Yes (licensed per deployment) | No | No |

## How does SMIP compare to MES tools (Tulip, Plex, MachineMetrics)?

| | SMIP | Tulip | MachineMetrics |
|---|---|---|---|
| Scope | Full ERP + MES + IIoT + AI | MES (operator-facing) | IIoT + analytics |
| AI co-pilot | Native (Claude) | No | No |
| QR per-unit traceability | Native | Add-on | No |
| Sales / CRM / Invoicing | Native | No | No |
| Dispatch / logistics | Native | No | No |
| Self-hosted | Yes | SaaS only | SaaS only |
| Per-month cost | None | $1.2k–$3k+/mo | $500–$2k+/mo |

SMIP is broader (sales + dispatch + accounts in scope) and AI-native.

## Does SMIP replace QuickBooks / Xero?

No. The Accounts module is a **finance-visibility layer** showing AR aging, AP, daily P&L from the operational data. Tax-grade accounting still belongs in QuickBooks / Xero / NetSuite. SMIP exports cleanly to those systems so your accountant continues working in their preferred tool.

## How is data secured?

- TLS 1.3 end-to-end (UI, API, IoT, internal services)
- AES-256 encryption at rest (database, backups, object storage)
- Multi-factor authentication (TOTP) mandatory for CEO and Admin roles
- Role-based access control enforced at the API layer (not just UI)
- Audit log of every privileged action, immutable
- Per-IoT-device credentials, revocable individually
- GDPR-compatible data handling
- Recommended at 6 months post-launch: independent penetration test and SOC 2 Type 1 readiness assessment

## How do you handle backups?

Daily encrypted full backups to a separate cloud account / region, with 30-day retention by default (configurable). Point-in-time recovery for the business database. Backup keys rotated quarterly via HashiCorp Vault or AWS KMS. Quarterly restore drills documented in the runbook delivered at handover.

## How long does deployment take?

Standard MVP rollout is 4 weeks: Week 1 = discovery + foundation; Weeks 2-3 = module build; Week 4 = polish, training, handover. Real IoT sensor integration usually adds 2-4 weeks depending on your hardware vendor. Twice-weekly demos from end of Week 1 onwards.

## What's the technology stack?

- **Frontend**: Vite + React 19 + TypeScript + Tailwind CSS + shadcn/ui + Recharts
- **Backend**: Hono (Node.js) + TypeScript + Drizzle ORM
- **Database**: PostgreSQL 16 + TimescaleDB (for IoT time-series) + Redis (cache + pub/sub)
- **AI**: Claude API (Anthropic) for language; Python + Prophet + XGBoost for forecasting
- **IoT**: MQTT (HiveMQ Cloud / Mosquitto), REST endpoints, Modbus/OPC-UA/S7 via specialized libraries
- **Real-time**: Server-Sent Events for one-way push
- **Hosting**: AWS / Azure / GCP / DigitalOcean / Hetzner — your account
- **Monitoring**: OpenTelemetry + Grafana Cloud + Sentry

## What happens if Advenno disappears?

You own the source code, the database, the architecture documentation, and the runbook. Any competent engineer can pick it up. We deliberately use mainstream technologies (Node.js, PostgreSQL, React) for exactly this reason. We also document the architecture explicitly in the handover runbook.

## Can multiple factories share one SMIP deployment?

Yes. The data model is multi-tenant-ready from day one — every business record carries a `factory_id`. Adding a factory is configuration (new factory entry + IoT topic prefix), not code.

## Is there a mobile app?

The platform is a Progressive Web App (PWA) — installable from any modern browser, mobile-responsive, touch-optimized. The public QR scan page is mobile-first. A native iOS / Android app is available as a Phase-2 add-on if your operation needs offline-first workflows.

## What's NOT included in the standard MVP?

Listed explicitly so expectations are crisp:

- ❌ IoT sensor hardware / installation / electrical work (your hardware vendor handles this)
- ❌ Marketing services (we refer specialist partners)
- ❌ On-site visits during the MVP build (fully remote engagement)
- ❌ Native iOS / Android mobile apps (Phase 2 add-on)
- ❌ Migration of large legacy datasets (one-off CSV import included; bespoke ETL is a Change Request)
- ❌ Multi-language UI (English only in MVP; i18n is Phase 2)
- ❌ Replacement of QuickBooks / Xero — SMIP integrates, not replaces, tax-grade accounting

## How do I see SMIP running live?

[Contact us](../README.md#contact--demo) for a 30-minute Zoom demo. We show the platform on a real seeded dataset (gym equipment manufacturer scenario) and discuss how it maps to your operation. No sales pressure; we'd rather tell you SMIP isn't a fit than waste your time.
