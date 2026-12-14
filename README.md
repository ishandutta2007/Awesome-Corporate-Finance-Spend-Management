# Awesome-Corporate-Finance-Spend-Management

## Top Corporate Finance & Spend Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Spend Control, AP Automation & Self-Hosted Financial Operations*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Corporate Finance & Spend Management**. These tools help finance teams control spending, automate accounts payable, and close the books faster—covering everything from all-in-one commercial platforms with free tiers to open-source ERP and procurement systems that handle purchasing, invoicing, and budget enforcement on your own infrastructure.

**Examples** include Ramp, Brex, NetSuite, Coupa, ERPNext, and Apache OFBiz (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted spend management, open-source ERP financials, and community-driven procurement tooling—ideal for organizations seeking data sovereignty, avoiding per-user or per-invoice SaaS fees, and maintaining full control over approval workflows and financial data. The open-source landscape is genuinely mature: **ERPNext** provides a 100% open-source ERP with full accounting and purchasing , **Apache OFBiz** handles the complete procure-to-pay cycle , and **agent-bouncer** enforces spending guardrails for AI agents with tamper-evident audit trails .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Ramp](https://ramp.com/)** | Spend control, close automation, and deep ERP coverage. | **$0/user/month** (Free); **$15/user/month** + platform fee (Plus). | **Free forever plan:** Unlimited virtual/physical cards, QuickBooks/Xero sync, bill pay, and treasury. Requires U.S. entity & ≥$25,000 in linked U.S. bank account. | **$60B** valuation (~$2B ARR) |
| **[Rippling Finance Cloud](https://www.rippling.com/)** | Corporate cards, expense management, and bill pay unified with HR & IT. | Starts at **$8/employee/month** (Spend add-on) + ~$8/employee/month core platform + ~$40+/month base fee. | **No free tier or self-serve free trial:** Requires a custom sales demo and paid contract to access. | **$16.8B** valuation (~$1B+ ARR) |
| **[NetSuite](https://www.netsuite.com/)** | Enterprise cloud ERP with general ledger, AP/AR, budgeting, and multi-subsidiary consolidation. | Starts at **$999–$1,500+/month** base fee + **$100–$200+/user/month** (Starter editions); $25k–$150k+ implementation. | **No permanent free tier or self-serve trial:** Guided product tours and time-bound, sample-data sandbox evaluations are available only via sales. | **$9.3B** (acquired by Oracle) |
| **[Coupa](https://www.coupa.com/)** | Enterprise business spend management for procurement, invoicing, expenses, and contracts. | Starts at **~$20,000–$50,000/year** (single-module); median contract ~$94,000/year; $25k+ implementation. | **No free tier or free trial for buyers:** Requires a paid enterprise contract (suppliers get a limited free network tier). | **$8.0B** (acquired by Thoma Bravo; ~$818M ARR) |
| **[Brex](https://www.brex.com/)** | Corporate cards, cash management, bill pay, and travel on one platform. | **$0/user/month** (Essentials); **$12/user/month** (Premium). | **Free forever plan (Essentials):** 1 local card program, up to 2 entities (1 global), standard accounting sync, and bill pay. Requires U.S. EIN/incorporation & equity funding or >$500k annual revenue. | **$5.15B** (acquired by Capital One; ~$700M ARR) |
| **[Spendesk](https://www.spendesk.com/)** | European spend management platform with smart corporate cards, AP, and expense workflows. | **€299/month** base platform fee (example for 100 transactions) + variable transaction fees; $0 per active user. | **No free tier or self-serve free trial:** Requires a sales demo and paid contract to access. | **$1.1B–$1.5B** valuation (~$50M–$110M ARR) |

## Open-Source GitHub Projects

- **[ERPNext](https://github.com/frappe/erpnext)**  
  **The most complete 100% open-source ERP with full accounting and purchasing.** **GPL-3.0**, Python/Frappe Framework . **Accounting**: recording transactions, summarizing, and analyzing financial reports . **Order Management**: track inventory, manage sales orders, customers, suppliers, shipments, and fulfillment . **Purchasing cycle**: suppliers, purchase orders, receiving, invoices, and payments . **Projects**: track tasks, timesheets, and profitability by project . **Self-hosted via Docker** (`docker compose -f pwd.yml up -d`) or managed via Frappe Cloud . **Best for SMBs and growing businesses** wanting a complete ERP with accounting, purchasing, and inventory without per-user licensing.

- **[Apache OFBiz](https://github.com/apache/ofbiz-framework)**  
  **The most comprehensive open-source procure-to-pay cycle.** **Apache 2.0 licensed**, Java-based . **Full purchasing workflow**: supplier setup, supplier prices, supplier agreements, quotes, purchase orders, receiving (full/partial/no PO), supplier invoices, payments (single/partial/multiple), returns to suppliers, and dropship . **MRP integration**: creating purchase orders from MRP recommendations and setting minimum stock/reorder quantities . **Best for organizations wanting a proven, Apache-backed ERP** with deep procurement functionality—especially manufacturers and distributors .

- **[agent-bouncer](https://pypi.org/project/agent-bouncer/)**  
  **The most security-focused open-source spend control gateway for AI agents.** **Policy enforcement point** that sits between an agent and any payment rail, blocks transactions violating a declarative policy, and writes a **tamper-evident, signed audit log** of every decision . **Never custodies funds**—emits a signed authorization . **Mandatory per-transaction cap**; **denylist always wins**; **currency mismatch is denied** . **Approval thresholds** with role-based approvers (`finance`) . **CONNECT tunnels denied by default** . **Best for teams deploying AI agents** that need enforceable spending limits and audit trails before letting agents transact autonomously.

- **[Quarter](https://github.com/quarterso/quarter)**  
  **Pre-release open-source spend control gateway for AI agents.** **Holds worst-case cost of a call**, checks against caps, forwards with the agent's own vendor key (never stored), records real cost per agent/task/customer, and gives finance a dashboard, approvals, and a month-end journal . **Spending caps** with configurable limits (default $100/month) . **Human approvals** for over-cap or payee-rule matches . **Tamper-evident ledger** . **Shadow mode** logs `would_hold` rows without blocking . **Critical caveat**: without agent keys, the gateway refuses to listen beyond localhost . **Best for teams wanting a self-hosted spend gateway** with a path to production—but validate pre-release stability first .

- **[SpendSync](https://github.com/topics/dlq?l=typescript&o=desc&s=stars)**  
  **The most production-oriented open-source pipeline for corporate card → ledger → ERP sync.** **TypeScript**, receives **real-time corporate card transaction webhooks**, creates **auditable double-entry journal entries** in a local PostgreSQL ledger, and **asynchronously syncs to Odoo 17 ERP** via BullMQ job queues . **Built-in retry logic and dead letter queue (DLQ) alerting** for failed syncs . **Best as a reference architecture** for teams building custom spend reconciliation pipelines .

### Additional Strong Open-Source Options

- **ExpenseTrace** (MIT) — **Privacy-focused expense tracking** with local SQLite storage, CSV/JSON import, and regex-based auto-categorization . **No bank connections required**; all data stays local . **Best for individuals and small teams** wanting local-first expense management without cloud dependency .
- **Firefly III** (AGPL-3.0) — **Mature self-hosted personal finance manager** with double-entry bookkeeping, rich reporting, and a large community (24,000 GitHub stars, 27 million Docker pulls) . **Strictly single-user**; **AGPL network clause** requires publishing modifications if offered as a service . **Best for individuals** wanting rigorous transaction management—not a multi-user corporate spend tool .
- **Actual Budget** (MIT) — **Local-first personal finance tool** with envelope budgeting, multi-device sync, and no bank connections required . **Best for individuals** wanting a free YNAB alternative—not corporate spend management .

**Frameworks for building custom systems**: Choose **ERPNext** for a complete open-source ERP with accounting and purchasing, **Apache OFBiz** for deep procure-to-pay workflows, and **agent-bouncer** for AI agent spending guardrails. For card-to-ERP reconciliation, **SpendSync** provides a production-oriented reference architecture.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Corporate finance and spend management platforms handle payment credentials, employee PII, and financial transactions; enforce PCI DSS compliance, least-privilege access, and **never store raw card numbers**—agent-bouncer explicitly refuses to custody funds .
- **The corporate card itself cannot be open-sourced.** Issuing cards requires banking partnerships and regulatory compliance—Ramp, Brex, and Stripe Issuing provide the rails. **Open-source projects handle the layers around the card**: ERP financials (ERPNext, OFBiz), AI agent spending guardrails (agent-bouncer, Quarter), and card-to-ERP reconciliation (SpendSync). **Pricing varies significantly**: Ramp Free is $0/user with unlimited cards but requires **$25K in a linked U.S. bank account** , Brex Essentials is $0 with U.S. incorporation requirements , and Quarter is pre-release . **Validate whether you need a managed card platform (Ramp, Brex) or open-source financial layers (ERPNext, agent-bouncer)** before committing.

---

**Made for finance teams, operations leaders, and developers building spend control infrastructure.**  
Let's make corporate finance and spend management more open, auditable, and cost-predictable.
