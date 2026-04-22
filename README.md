# Case Invoice Generation System

> **Internship project** — built during a software engineering internship at a legal tech company. No proprietary code is shared here; this is a case study of the problem, solution, and impact.

---

Automated a 3–4 day manual invoicing process into a 1-day workflow, 4x'ing finance team productivity and laying the foundation for a customer-facing billing feature.

## The Problem

The finance team's workflow to generate customer case receipts was a long, tedious process that required 3–4 days per case. This workflow was error-prone, unscalable, and blocked the company from offering self-service billing to customers.

## The Solution

Built the complete data infrastructure and internal tooling to automate invoice generation end-to-end.

### Pricing Database (PostgreSQL)
- Migrated customer pricing data from scattered spreadsheets to a single source of truth
- Designed schema: contract dates, cost-per-credit, monthly minimums, deal metadata
- Created a `credit_per_case_type` lookup table to support complex pricing logic

### Internal Admin Application
- Full CRUD interface: search by company name, ID, or deal ID via Retool
- Inline editing with confirmation dialogs and real-time database sync
- Multi-deal management per company with sorted contract history

### Business Logic Foundation
- Mapped database tables for invoice calculations (jobs, documents, companies)
- Designed credit-to-dollar conversion formulas
- Integrated Stripe API for customer billing data
- Documented handoff plan for PDF generation layer

## Impact

| Metric | Result |
|---|---|
| Invoice generation time | **3–4 days → 1 day (4x faster)** |
| Spreadsheet errors | **Eliminated** |
| Database growth since launch | **4x** |
| Status | **Foundation still in daily production use** |

## Technical Highlights

- **PostgreSQL schema design** balancing flexibility with data integrity
- **Retool advanced patterns** — changesetObject manipulation, custom validators, bulk operations
- **Complex SQL joins** across multiple internal databases
- **Thorough handoff documentation** enabling seamless transition to the engineering team

## Tech Stack

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Retool](https://img.shields.io/badge/Retool-3D3D3D?style=flat&logo=retool&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-008CDD?style=flat&logo=stripe&logoColor=white)

---

**Role:** Sole developer — built foundational infrastructure end-to-end
**Process:** 6-week iterative build with finance team feedback loops
**Outcome:** System in daily production use; enabled a customer-facing billing roadmap feature
