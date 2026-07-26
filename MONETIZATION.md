# Monetization Strategy: LLM-Mediated Complaint Intake System

## Framing

This document treats the system as a product that has to earn its own keep: **at most 25% of net revenue gets reinvested** into running and improving it (infrastructure, dev time, support tooling); the remaining 75%+ is profit/reserve, not a blank check for scope growth. That constraint is the design forcing-function throughout — it rules out anything that requires heavy paid headcount or expensive infra before there's revenue to support it, and it pushes toward high-margin, low-touch delivery.

## 1. What this actually is, commercially

The codebase isn't a generic help-desk clone. Its categories (`model_behavior`, `policy_friction`, `trust_safety`, `misunderstanding`) and its routing logic (self-correction, safety escalation, documentation update) are purpose-built for **complaints about AI products** — not complaints handled *by* AI in general.

That's the sellable wedge: **feedback infrastructure for teams shipping LLM-powered features.** Every team building a chatbot, copilot, or agent needs a way to (a) let users report "the AI did something wrong," (b) get that triaged into a severity/category structure without a human reading every message, and (c) route it to the right internal queue (prompt fix, safety review, backlog, docs). Today most teams either bolt this onto Zendesk/Intercom with none of that classification, or ignore it and rely on unstructured Slack screenshots. Neither gives them an audit trail or routing logic.

Target buyer: **eng/product teams at companies shipping an LLM feature**, not end consumers. B2B, not B2C.

## 2. Revenue model

Usage-based SaaS, sold as an API/embed, not a hosted CLI:

| Tier | Price | What it includes |
|---|---|---|
| **Free** | $0 | 100 complaints/mo, community support, single project — lead gen, not revenue |
| **Team** | $99/mo | 2,500 complaints/mo, all categories, webhook routing, 90-day retention |
| **Growth** | $499/mo | 25,000 complaints/mo, custom categories/routing rules, SSO, 1-year retention, priority support |
| **Enterprise** | Custom (starts ~$2,500/mo) | Self-hosted or VPC option, SLA, custom classification model, dedicated support |

Overage billed per-1,000-complaints beyond tier caps. This mirrors usage-based dev-tool pricing (Twilio, Resend) rather than seat-based pricing, because the value scales with complaint volume, not headcount.

Secondary revenue line once there's traction: a **hosted dashboard** add-on ($49/mo) for teams that don't want to build their own UI on top of the API — pure margin since it's a thin layer over existing `storage.py`/`complaint_system.py` data.

## 3. What's needed to start

Kept deliberately minimal — the current system has zero external dependencies, and the go-to-market plan should preserve that lean-ness as long as possible:

**Must-have before charging anyone:**
1. **Multi-tenancy** — today `storage.py` writes to a single flat `complaint_data/` tree; needs a tenant/project ID namespace before two customers can share an instance.
2. **HTTP API** — `main.py` is CLI-only. A thin REST wrapper (FastAPI/Flask) around `ComplaintSystem` is the actual product surface; the CLI stays as a dev tool.
3. **Auth + billing** — API keys per tenant, Stripe for metering/invoicing. This is the one place paying for a third-party service (Stripe fees, ~2.9%+30¢) is non-negotiable.
4. **Data handling posture** — complaints about "model behavior" and "trust/safety" will contain sensitive user data and possibly the customer's own prompts/outputs. Needs a written data retention/deletion policy and encryption at rest before any Growth/Enterprise sale — this is a sales blocker, not a nice-to-have, for any buyer with a security review process.
5. **Legal minimum** — ToS, privacy policy, a business entity to invoice through and hold a Stripe account under.

**Explicitly deferred until revenue justifies it (protects the 25% cap):**
- ML-based classification (current keyword-based classifier in `classifier.py` is good enough to sell; embeddings/ML is Phase 3 in the existing roadmap and expensive to run)
- Web dashboard (sell API-first; dashboard is post-revenue)
- SOC2 (pursue only once an Enterprise deal is blocked on it — it's expensive and shouldn't be pre-funded speculatively)

## 4. Go-to-market

No paid acquisition until the free tier proves pull — paid ads don't fit a 25%-reinvestment ceiling this early. Instead:
- **Open-source the core engine** (it already reads like it's meant to be — no external deps, clean module boundaries) under the existing license, hosted version is the paid product. This is the standard OSS-to-SaaS motion (Sentry, PostHog) and is the cheapest possible top-of-funnel: developers self-serve into the free tier.
- **Distribution via integration**, not outbound sales: publish integrations for the frameworks teams already use to ship LLM features (LangChain callback, Vercel AI SDK middleware, a simple webhook receiver). Meet the complaint at the point it's generated.
- **Content**: the existing README/DEVELOPMENT.md are already close to launch-ready docs — a Show HN / dev.to post framed as "we built structured complaint intake because our AI agent's bug reports were unusable Slack threads" is free distribution and matches how this class of tool actually gets discovered.

## 5. Budget discipline (the 25% rule in practice)

Once there's revenue, split it explicitly:
- **≤25% reinvestment bucket**: hosting/infra costs, Stripe fees, the one or two must-have engineering gaps above, incremental support tooling. Spend order is: keep the lights on → fix whatever is blocking the next sale → only then, new features.
- **≥75% held/distributed**: not reinvested by default. Any spend above the 25% line (e.g., pursuing SOC2, hiring, paid ads) requires the revenue to have grown enough that 25% of the *new* baseline covers it — growth funds growth, the cap doesn't move.

This forces sequencing: multi-tenancy + API wrapper + auth (cheap, one-time) before anything speculative (ML classifier, dashboard, compliance certs) — because those early items are what convert a $0 product into a billable one, and everything after them has to be paid for out of revenue the product has already earned, not advanced against revenue it might earn.

## 6. Milestones

| Phase | Target | Gate to next phase |
|---|---|---|
| 0 (now) | Multi-tenant API + Stripe metering + data policy live | First 10 free-tier signups |
| 1 (~60 days) | First paying Team-tier customer | $1k MRR |
| 2 (~6 months) | Framework integrations shipped, hosted dashboard add-on | $10k MRR — funds first ML-classifier iteration out of the 25% bucket |
| 3 (~12 months) | First Enterprise/VPC deal | Revenue justifies SOC2 investment |

## 7. Key risk

The biggest risk isn't technical — the classifier and routing logic already work. It's that "complaint intake for AI products" is a feature, not a company, unless it earns a permanent place in a team's stack by being the system of record for AI quality issues (i.e., the audit trail and routing history become valuable over time, not just the initial classification). Product decisions should optimize for retention/data-lock-in value (history, trend reporting per customer) over one-time classification accuracy, since that's what turns a $99/mo tool into a renewed $99/mo tool.
