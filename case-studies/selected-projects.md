# Megan M. Small | Selected Project Case Studies

Business systems, revenue operations, software implementation, and AI-assisted full-stack development.

---

## Power BI Revenue & Operations Portfolio

Business analytics and data modeling on real operating data.

- **Live overview:** https://megan.mlinx.studio/#data
- **Repository:** https://github.com/msmall2691-eng/powerbi-portfolio

### Business need

Turn raw operational exports (invoices, visits, git activity, tool inventories, and academic schedules) into version-controlled semantic models that answer executive questions around revenue mix, client concentration, retention cohorts, and seasonality.

### What the project includes

Four text-based Power BI Projects (`PBIP/TMDL`) built with star schemas, Power Query (M), Python anonymization/prep, and **68 documented DAX measures**:

1. **Maine Cleaning Co Operations:** Models **3,113 anonymized invoices** and **188 clients** (Mar 2023–Oct 2026). Highlights commercial revenue concentration (**41% of revenue from 5% of clients**, 2.7× average residential ticket), top-10 client concentration (**51% of revenue**), repeat booking cohorts (**63% booked 2+ times**), and summer short-term rental peaks (**34% of annual turnovers in July–August**).
2. **GitHub Dev Portfolio:** Tracks **2,412 commits** and **1,274 pull requests** across 160 active days (feature-to-fix ratio ~1.7:1).
3. **Software Stack:** Audits **31 business tools** and documents consolidating **Jobber, Connecteam, and custom Twenty CRM workflows** into BrightBase.
4. **USM Academic Progress:** Tracks degree milestones and term workload across 73 deadlines.

### Technologies

Power BI Desktop (`PBIP/TMDL`), DAX, Power Query (M), Star-Schema Modeling, Python, Git.

---

## BrightBase

End-to-end field-service operations platform *(private production repository)*.

- **Architecture walkthrough:** https://megan.mlinx.studio/work/brightbase

### Business need

Coordinate incoming customer requests, quotes, recurring schedules, crew dispatch, checklists, invoicing, subcontractor payouts, and client communications without duplicate entry or lost handoffs across disconnected SaaS tools.

### My contribution

Evaluated 10+ field-service and CRM platforms, gathered requirements from office staff and field crews, designed the relational schema and business rules, built and iterated on the platform using AI-assisted development, authored acceptance criteria, led staff UAT, and executed a phased cutover with a full pay period run in parallel.

### What the project includes

- **71 related PostgreSQL tables** (SQLAlchemy + Alembic migrations) and **4,100+ automated tests**
- Request intake with duplicate detection, staff-reviewed quoting, and quote-to-job scheduling
- Recurring-job generation, rental turnover calendar sync, native crew dispatch, and completion checklists/photos
- Draft invoice automation, Stripe payment validation, subcontractor payout rules, and Twilio/email communications
- AI-assisted drafting workflows gated by explicit human approval

### Technologies

Python, FastAPI, SQLAlchemy, Alembic, React, Vite, PostgreSQL, Docker, Railway, Stripe, Twilio, Google Cloud Console.

---

## Custom Twenty CRM Extension

Modular CRM extension for recurring field-service operations *(private repository)*.

### Business need

Adapt an open-source general-purpose CRM (`Twenty`) to handle recurring property-based service agreements, weekly crew dispatch, and multi-channel customer messaging.

### What the project includes

- **7 custom objects** (`ServiceLocation`, `ServicePlan`, `Job`, `Crew`, and supporting entities)
- **Idempotent nightly cron scheduler** generating an 8-week rolling schedule using unique `<planId>:<date>` keys to guarantee zero duplicate visits on re-runs
- **Weekly crew dispatch board** color-coded by crew
- **Signature-verified omni-channel inbox** unifying Twilio SMS (with phone-level `STOP` opt-out enforcement), Meta Messenger/Instagram webhooks, and Gmail sync, backed by automated unit tests

### Technologies

TypeScript, Twenty CRM, PostgreSQL, REST/Webhooks, Twilio, Meta Webhooks, Gmail API, Vitest, Docker.

---

## Turn Board (`CleanLinx`)

Airbnb & VRBO cleaning-turnover scheduler.

- **Live app:** https://turn-board.app
- **Repository:** https://github.com/msmall2691-eng/CleanLinx

### Business need

Eliminate hundreds of manual owner-to-cleaner texts whenever short-term rental bookings shift by converting Airbnb/VRBO iCal feeds into a live turnover board with shareable cleaner links.

### Operational edge cases solved

- Treats iCal `DTEND` as exclusive checkout day so cleans never schedule a day early
- Distinguishes guest check-ins from owner blocks so owner blocks never trigger false same-day turn rushes
- Treats initial feed polls as a baseline (preventing false change alerts) and preserves last-good state if an upstream feed temporarily fails
- Supports both **multi-tenant hosted SaaS mode** (accounts, roles, Stripe subscriptions) and **single-tenant self-hosted mode**

### Technologies

Node.js, JavaScript/TypeScript, iCal parsing, Stripe, Docker.

---

## The Maine Cleaning Company

Customer website, instant pricing engine, and lead intake pipeline.

- **Live site:** https://www.maineclean.co/

### Business need

Give residential and short-term rental prospects transparent instant estimates based on property specs and scope of work—eliminating routine manual walkthroughs so leadership could focus on commercial contract scoping, quality assurance, and manager training.

### What the project includes

A live service website featuring a dynamic instant-estimate calculator, unified intake pipeline, online booking flow, and client-portal access connected to operational workflows.

### Technologies

React, TypeScript, Express, Drizzle ORM, PostgreSQL, Framer Motion, Railway.

---

## MLinx Studio & Client Web Delivery

Websites, migrations, and practical browser utilities for small service businesses.

- **Live tools:** https://mlinx.studio/tools

### What the project includes

- **8 free browser utilities** (instant quotes, invoice maker, email signatures, digital cards, QR codes, tracked links, website checker, and manual-work cost calculator)
- **Client web builds & migrations** across commercial construction, masonry, childcare, and administrative-services sectors (described by sector for client privacy)—including a zero-loss Wix migration via 301 redirects and Google Search Console verification, HubSpot intake pipelines, an interactive in-browser 3D masonry configurator, and non-technical handoff guides so clients own every account

### Technologies

Next.js, React, TypeScript, Tailwind CSS v4, Supabase, Vercel, HubSpot.
