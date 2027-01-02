[English](./README.md) | [ภาษาไทย](./README.th.md)

# Hi, I'm Nuttawut Suratin (Boom)

**Cloud & Applied AI Engineer · Founder, [StudioFlow Cloud](https://studioflowcloud.com)** · [nuttawut.com](https://nuttawut.com)

Former photographer (**BOOM STUDIOs**) who builds resilient serverless systems and AI-assisted software workflows. Using an AI-first engineering process, I designed, launched, and operate **StudioFlow Cloud** (a multi-product SaaS platform). **Launched in two months. Peak daily traffic reached 685K requests** across 16 Cloudflare Workers.

My focus: **edge caching, database query & index optimization, safe migration checks, cloud FinOps, and disciplined review of AI-generated code.**

---

## Engineering Highlights

Sanitized write-ups and standalone tooling (*no proprietary source code, secrets, raw billing invoices, or customer data*).

| Project | Focus | Outcome |
| :--- | :--- | :--- |
| **[d1-zero-downtime-guard](https://github.com/nuttawut-suratin/d1-zero-downtime-guard)** | Zero-dependency MIT CLI for Cloudflare D1 migrations (`v1.1.0`) | Flags selected risky SQL patterns, detects net row-count decreases, and checks tracked row keys/column invariants *(does not verify untracked rows or uptime)* |
| **[01 · D1 Read Reduction (`~98%`)](https://github.com/nuttawut-suratin/case-study-d1-98pct-read-reduction)** | Edge/KV caching + selective indexes + hot/cold separation | **2,292.4M → 46.5M** rows read/day (`-97.97%`)<br>**1,278 → 42** rows/query (`-96.71%`) |
| **[02 · GCP Cost Optimization (`~50%` est.)](https://github.com/nuttawut-suratin/case-study-gcp-cost-optimization)** | Ops Agent telemetry cleanup + Cloud Run Tier 1 migration | **Index 100 → ~45** *(estimated GCP-only monthly cost; zero planned downtime)* |
| **[AI-to-Production Playbook](https://github.com/nuttawut-suratin/ai-to-production-playbook)** | Field notes on reviewing AI SQL, invariants & diffs | #01 ([EN](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/01-three-lessons-shipping-commercial-ai-saas.md) · [TH](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/01-three-lessons-shipping-commercial-ai-saas.th.md)) · #02 ([EN](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/02-why-row-count-checks-miss-silent-data-corruption.md) · [TH](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/02-why-row-count-checks-miss-silent-data-corruption.th.md)) · #03 ([EN](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/03-five-minute-ai-diff-review-six-red-flags.md) · [TH](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/03-five-minute-ai-diff-review-six-red-flags.th.md)) |

---

## Technical Stack & Focus

- **Edge & Serverless:** Cloudflare Workers, Pages, D1 (SQLite at the edge), R2, KV, Edge Caching
- **Cloud & FinOps:** Google Cloud Platform (Cloud Run, Compute Engine, Observability, Cost Control)
- **Applied AI & Engineering Discipline:** AI-First Development Workflows, Automated Safety Checks, Code Verification & Review
- **Reliability:** Additive Migrations, Row-Count Parity Checks, Multi-Product Isolation

---

## Work Together

**Open to full-time Cloud & Applied AI Engineering roles** (serverless architecture, reliability, FinOps, and AI-enabled engineering workflows). Secondary availability for **AI Enablement / Coaching** and **Technical Consulting**.

- **Personal Portfolio & AI Coaching:** [nuttawut.com](https://nuttawut.com)
- **SaaS Platform:** [studioflowcloud.com](https://studioflowcloud.com)

<sub>Note: Production source code for StudioFlow Cloud is maintained privately. Public repositories contain sanitized architecture documentation, synthetic examples, and standalone MIT utilities only.</sub>
