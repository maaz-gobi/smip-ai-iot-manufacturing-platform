# SMIP Features — Complete Catalogue

Every capability shipped in the SMIP platform, organised by module.

## Module 01 — CEO Executive Dashboard

The single screen the CEO opens every morning. Designed for time-pressed executives.

- **AI-authored daily briefing** — Claude reads the prior 24 hours of operational data and writes a five-bullet executive briefing in plain English. Delivered at 7 AM in the user's timezone. Highlights what changed, what's at risk, what needs a decision today.
- **Live KPI strip** — units produced today vs target, cash position, open orders, active alerts. Every number drillable.
- **Production vs target chart** — 7-day rolling chart with target reference line. Bars turn from teal to amber when production falls below target.
- **Active alerts list** — open anomalies ranked by severity (critical → high → medium → low), with source-module attribution.
- **Machine status grid** — IoT health pills (online / idle / offline / error) updating in real time.
- **Recent activity feed** — last 8 events across scrap, dispatch, and traceability modules.
- **Reorder critical card** — top 3 stockout-risk items with AI-suggested order quantity.
- **Natural-language query bar** — type "compare units shipped to Equinox Q1 vs Q2" in plain English. Claude translates to safe, read-only SQL. Returns a structured answer card.

## Module 02 — Production

Real-time visibility of what's being made, where, by whom, at what rate.

- **Production overview** — units today, scrap rate, active work orders, 7-day QC pass rate
- **Work order kanban** — 4-column board (queued, in progress, paused, complete) with progress bars, operator attribution, plant/shift labels, due dates
- **BoM viewer** — versioned bill of materials per SKU, grouped by sub-assembly (drive, frame, console, finish, electronics, upholstery)
- **Quality checks** — log of every QC checkpoint with pass/fail result, threshold value, inspector attribution
- **Scrap log** — every scrapped unit with reason, cost, operator, work order, SKU, timestamp
- **Production events** — auto-attribution to operator, shift, and machine (when IoT live)
- **OEE-ready metrics** — availability × performance × quality calculated from live data

## Module 03 — Inventory

Real-time stock across raw materials, work-in-progress, and finished goods.

- **Inventory overview** — total SKUs, warehouses, suppliers, stock value, low-stock count
- **Stock balances** — every SKU × warehouse combination, on-hand vs reserved vs safety-stock
- **Multi-warehouse view** — per-warehouse SKU count, total units, value
- **Supplier scorecard** — performance ranking by on-time delivery %, defect rate, lead-time consistency (avg + P90), composite score 0-100
- **Reorder queue** — AI-flagged items ranked by stockout risk, with suggested order quantity, supplier, lead time
- **Stock movements audit** — every increment/decrement with who, what, why, when, source (production, receipt, dispatch, adjustment, transfer)
- **Auto-reorder logic** — forecast for lead-time window + safety stock − on-hand − on-order

## Module 04 — Sales & Dealers

Every dealer relationship, every order, every commission — in one place.

- **Sales overview** — active dealers, open orders, revenue (30d), outstanding AR
- **Dealer directory** — tier-coded (Platinum, Gold, Silver, Bronze) with revenue + order count per dealer
- **Pricing tiers** — automatic discount enforcement per dealer tier
- **Order management** — placed → confirmed → in-production → ready-to-ship → shipped → delivered
- **Invoice ledger** — draft / sent / partial / paid / overdue, with outstanding amount
- **Pipeline kanban** — 6-stage funnel (Lead → Qualified → Quoted → Negotiation → Won / Lost) with deal value and expected close date
- **Commission tracking** — auto-computed per salesperson, per dealer, per order, with accrued/paid status

## Module 05 — Dispatch & Logistics

Every shipment trackable from your dock to the dealer's door.

- **Dispatch board** — 4-column kanban (today, in transit, delivered, stuck)
- **Pick list generator** — auto-generated from confirmed orders, printable
- **Shipment tracking** — courier (FedEx Freight, XPO Logistics, Old Dominion, in-house), tracking number, dispatched/delivered timestamps, last known location
- **Stuck shipments** — items with no carrier update for N hours surface in their own column
- **ETA tracking** — courier-provided ETA + drift alerts
- **Webhook-ready** — scaffolding for FedEx, DHL, UPS courier event ingestion

## Module 06 — Accounts & Finance

Money in, money out, margin visible — without replacing your accountant.

- **Accounts overview** — AR outstanding, AP outstanding, revenue today, net today
- **AR aging buckets** — 0-30 / 31-60 / 61-90 / 90+ days with dollar amounts per bucket
- **Payables ledger** — supplier invoices with paid/partial/paid/overdue status
- **Receivables aging** — dealer invoices grouped by age bucket
- **Daily P&L** — revenue, COGS, gross margin, opex, net — last 90 days
- **P&L visualization** — area chart of revenue vs net over time
- **QuickBooks / Xero export** — one-click handoff for tax-grade accounting

## Module 07 — QR Unit Tracking

Every unit you ship becomes a traceable asset for its entire life.

- **Unit registry** — every manufactured unit with full provenance
- **Per-unit timeline** — manufactured → QA → dispatched → delivered → installed → serviced
- **Component traceability** — which supplier batch is inside each unit
- **QR code generation** — server-side PNG generation per unit, cached at CDN
- **Bulk QR export** — `pnpm qr:batch` produces all PNGs for sticker printing
- **Public scan page** — any phone camera, no app install, no login. Shows unit photo, model, manufactured date, warranty status, dealer, location, service history
- **Defect-recall query** — find every unit containing a flagged supplier batch in milliseconds. Composite-indexed for 10M+ units
- **Defect report submission** — customers report issues directly from the scan page

## Module 08 — AI Insights

Decision-support, not decision-maker. Five layers of hallucination guards.

- **Daily briefing history** — 30 days of Claude-authored CEO briefings, searchable
- **Natural-language query** — ask in English, get a structured answer. Claude translates to safe SQL, parser validates, read-only DB role executes
- **Anomaly log** — statistical baselines across all modules; ranked by severity; filterable by open/ack/resolved
- **Demand forecast** — per-SKU 30-day forecast using Facebook Prophet, with P10/P50/P90 confidence bands
- **Reorder intelligence** — combines forecast + supplier lead time + safety stock → recommended PO, ranked by urgency

**AI guardrails:**
1. Schema-aware prompts — Claude only sees what exists
2. Strict structured output (JSON validated by Zod)
3. SQL allowlist parser (SELECT-only)
4. Read-only database role at the DB layer
5. Canned fallback when AI is unavailable

## Module 09 — IoT Devices

The architectural showpiece. Vendor-agnostic by design.

- **Eight protocol adapters** registered out of the box:
  - **MQTT** — TLS-secured broker, industry standard for IoT
  - **REST API** — HTTPS POST or polled
  - **CSV / Excel** — manual data, transitional periods, backfills
  - **Modbus TCP** — legacy industrial PLCs
  - **OPC-UA** — modern industrial standard
  - **Siemens S7** — direct connection to SIMATIC S7-300/400/1200/1500
  - **Generic Webhook** — any device that can POST JSON, HMAC-signed
  - **Simulated** — synthetic telemetry for demos and pre-installation
- **Dynamic config-form wizard** — UI adapts per protocol from adapter schema
- **Metric mapping** — map raw payload paths to canonical metrics (temperature, RPM, power, pressure, vibration, counter)
- **Live telemetry** — Server-Sent Events stream updates to charts every 1.5s
- **Per-metric thresholds** — warning + critical with visual indicators
- **Device status pills** — online (pulsing) / idle / offline / error / pending
- **Adding a new protocol** — drop a file in `adapters/`, restart server, UI discovers it automatically

## Cross-cutting features

### Authentication & RBAC
- 9 personas built-in (CEO, Admin, Production Manager, Inventory Manager, Sales Manager, Dispatch Coordinator, Accountant, Floor Operator, Dealer)
- Sidebar navigation adapts per role
- Permissions enforced at API layer (not just UI)
- MFA-mandatory for CEO and Admin roles in production
- Audit log of every privileged action

### Real-time updates
- Server-Sent Events for one-way data push
- WebSocket-ready architecture for collaborative features
- Sub-2-second update latency from event to dashboard
- React Query caching with role-aware invalidation

### Mobile-responsive
- Progressive Web App (PWA) — installable from any browser
- Touch-optimized dashboards
- Public QR scan page is mobile-first

### Data & infrastructure
- PostgreSQL 16 (or libSQL/SQLite for smaller deployments) for business data
- TimescaleDB hypertables for IoT telemetry — billions of points handled
- Redis for cache + pub/sub + background job queue
- Daily encrypted backups with point-in-time recovery
- 30-day retention default, configurable to 1 year+

### Security
- TLS 1.3 end-to-end (UI, API, IoT, internal services)
- AES-256 encryption at rest (DB, backups, object storage)
- Per-IoT-device credentials (revocable)
- OWASP Top 10 mitigations
- GDPR-compatible data handling
- SOC 2 Type 1 readiness path at 6 months post-launch

### Observability
- OpenTelemetry traces + metrics
- Pino structured logging → Grafana Loki
- Sentry error tracking
- Custom dashboards for IoT freshness, API latency, AI usage
- Per-request correlation IDs across modules

### Deployment
- Runs on AWS, Azure, GCP, DigitalOcean, Hetzner — your account
- Docker-ready, no Kubernetes required (but supported)
- One-command deploy via Coolify, Railway, or Fly.io
- Stateless API tier — horizontal scale at will
