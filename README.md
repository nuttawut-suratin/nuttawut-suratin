[English](./README.md) | [ภาษาไทย](./README.th.md)

# Hi, I'm Nuttawut Suratin (Boom)

**System Builder, AI Educator & Founder of [StudioFlow Cloud](https://studioflowcloud.com)** · [nuttawut.com](https://nuttawut.com)

Photographer (**BOOM STUDIOs**) turned multi-product SaaS builder. Using an AI-first engineering workflow, I architected, shipped, and operated **StudioFlow Cloud** — a multi-product web, API, and cloud platform for photography studios — from zero to production in **2 months**.

I focus on practical serverless engineering: **edge caching, database read/storage optimization, zero-data-loss migrations, cloud cost control, and applied AI workflows.**

---

## Production Scale (Selected Metrics)

| Metric | Production Figure |
| :--- | :--- |
| **Platform Suite** | Multi-product SaaS (**Gallery · QR Live · NAS · Booking · StoryFrame · Wish**) |
| **Studios Served** | **464+** studios |
| **PRO Albums** | **1,700+** albums |
| **Traffic & Delivery** | **150K+** album views · **312K+** photo downloads |
| **Peak Load** | **685K** requests / day |
| **Edge Reliability** | **0 errors** across **16/16** Cloudflare Workers |

---

## Featured Engineering Case Studies

Public architecture write-ups with before/after benchmarks and diagrams (*no proprietary source code, secrets, or customer data*).

| Case Study | Problem → Solution | Verified Impact |
| :--- | :--- | :--- |
| **[01 · D1 Read Reduction (`-98%`)](https://github.com/nuttawut-suratin/case-study-d1-98pct-read-reduction)** | Hot read paths scanning wide tables on every request → Cache layering + hot/cold schema separation | **2,292.4M → 46.5M** rows read/day (`-98.0%`)<br>**1,278 → 42** rows/query (`-96.7%`) |
| **[02 · GCP Cost Optimization (`~50%`)](https://github.com/nuttawut-suratin/case-study-gcp-cost-optimization)** | Unexpected monthly cloud spend creep → Ops Agent monitoring root-cause fix + Cloud Run Tier 1 migration | **฿2,324 → ~฿1,050 / mo** (`~50%` reduction) |

<sub>**Additional Internal Benchmarks *(architecture kept private)*:** Binary index offload from SQLite/D1 to R2 (**1.36 GB** migrated safely; DB **1,482 MB → 124 MB**, `-91.6%`, zero data loss) · Controlled parallel batching for nested cloud storage APIs (**9.85s → 3.26s**, `3.0×` faster across **2,418 items / 14 nested folders**).</sub>

---

## Technical Stack & Architecture Focus

- **Edge & Serverless:** Cloudflare Workers, Pages, D1 (SQLite at the edge), R2 (Object Storage), KV, Edge Caching
- **Cloud & Compute:** Google Cloud Platform (Cloud Run, Compute Engine, Observability & FinOps)
- **Applied AI & Verification:** Applied AI Systems & Workflows, Automated Payment Verification, AI-First Engineering Workflows
- **Reliability & Data Safety:** Zero-Data-Loss Additive Migrations, Multi-Product Tenant Isolation, Automated Pre/Post-Deploy Safety Gates

---

## Open-Source Utilities

Small, standalone operational tools distilled from production lessons (100% clean-room, MIT licensed):
- **[d1-zero-downtime-guard](https://github.com/nuttawut-suratin/d1-zero-downtime-guard)** — Zero-dependency pre/post-deploy safety gate for Cloudflare D1 migrations that blocks destructive SQL and prevents data loss in AI-assisted workflows.
- `d1-row-budget-audit` *(Planned)* — Query plan & read-budget checker to catch full-table scans early.
- `gcp-cloudrun-cost-audit` *(Planned)* — Read-only GCP audit script for Ops Agent, region tier, and idle instance cost leaks.

---

## Writing & Field Notes

- **[01 · From Photographer to Solo AI SaaS Builder: 3 Production Lessons](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/01-three-lessons-shipping-commercial-ai-saas.md)** *(Also in [ภาษาไทย](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/01-three-lessons-shipping-commercial-ai-saas.th.md))* — Practical notes on zero-data-loss deploy gates, edge DB read scaling, and cloud FinOps.

---

## Work Together

Open to **Full-time Tech / Applied AI Engineering roles**, **AI Enablement / Coaching for Teams**, and **Technical Consulting** (Cloudflare Workers/D1 cost & performance audits, serverless SaaS architecture, GCP FinOps, and AI-first shipping workflows).

- **Personal Portfolio & AI Coaching:** [nuttawut.com](https://nuttawut.com)
- **SaaS Platform:** [studioflowcloud.com](https://studioflowcloud.com)

<sub>Note: Production source code for StudioFlow Cloud is maintained privately. Public repositories contain sanitized architecture documentation, aggregate benchmarks, and standalone utilities only.</sub>
