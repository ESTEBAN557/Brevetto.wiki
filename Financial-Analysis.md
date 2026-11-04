[← Back to Sprint 2](Sprint-2)

# Financial Analysis

## Purpose

This page presents Section 4 (Finances) of the second version of the Brevetto business case. It estimates:

1. The **pre-operational budget**: what it costs to develop Brevetto until it is ready to be used by Coltebienes.
2. The **operational budget**: the monthly fixed and variable costs of keeping Brevetto running once it is in use.

All values are in Colombian pesos (COP) unless stated otherwise.

---

## 1. Assumptions

| Item | Value | Basis |
|---|---|---|
| Project duration | 16 weeks (one academic semester, about 4 months) | Team schedule |
| Team | 5 members | [Project Team](Project-Team) |
| Dedication | 4 hours per week per member → **320 hours** in total (5 × 4 × 16) | Team estimate |
| Hourly rate | **COP 21,000** for all roles | Average monthly salary of a software developer in Colombia of about COP 3,800,000 (Magneto, see Sources), divided by about 180 working hours per month. The same rate is used for all roles because all members are students at the same level. No reference rate was provided by the course. |
| Cloud infrastructure | **COP 0** | Coltebienes already pays for cloud services. Brevetto runs on that existing infrastructure, so it does not create a new cost for the project. |
| AI model | Google Gemini 3.5 Flash | Model configured in the project (`GEMINI_MODEL` in `backend/config/settings.py`) |
| Gemini price | USD 1.50 per 1M input tokens · USD 9.00 per 1M output tokens | PricePerToken, July 2026 (see Sources). To be verified against Google's official pricing page. |
| Exchange rate | COP 3,200 per USD | Reference value for October 2026 (Portafolio, see Sources) |

### Cost of one AI classification

Each time Brevetto classifies a document, it sends the instructions and the document to Gemini and receives a structured JSON answer.

| Concept | Estimated tokens | Calculation | Cost (USD) |
|---|---|---|---|
| Input (instructions + document of about 5 pages) | ~3,000 | 3,000 × 1.50 / 1,000,000 | 0.0045 |
| Output (JSON answer, including model reasoning) | ~1,500 | 1,500 × 9.00 / 1,000,000 | 0.0135 |
| **Total per document** | | | **≈ 0.018 USD ≈ COP 58** |

This unit cost is used both in the pre-operational budget (development and testing) and in the variable costs of the operation.

---

## 2. Pre-Operational Budget

Cost of developing Brevetto during the semester, until it is ready for operation.

| Category | Unit | Unit cost (COP) | Quantity | Subtotal (COP) |
|---|---|---|---|---|
| **Personnel** — 5 members (Scrum Master, Software Architect, Backend Developer, Frontend Developer, QA Engineer), 4 h/week for 16 weeks | Hour | 21,000 | 320 | 6,720,000 |
| **Equipment** — depreciation of 5 personal laptops | Hour of use | 500 | 320 | 160,000 |
| **Licenses and digital assets** — Gemini API for development and testing | AI call | 58 | 1,000 | 58,000 |
| **Licenses and digital assets** — cloud infrastructure | — | 0 | — | 0 *(covered by Coltebienes' existing cloud)* |
| **Licenses and digital assets** — GitHub, Docker, Django, Next.js, PostgreSQL, Redis, MinIO | — | 0 | — | 0 *(free or open-source)* |
| **Transportation** — client meeting, public transport (3 members, round trip) | Fare | 3,820 | 6 | 22,920 |
| **Transportation** — client meeting, car (2 cars, fuel and parking, round trip) | Car | 25,000 | 2 | 50,000 |
| **Intellectual property registration** — software registration | Registration | 0 | 1 | 0 *(registration before the National Copyright Directorate is free)* |
| **Advertising** | — | 0 | — | 0 *(not applicable: the product is built for a specific client)* |
| **TOTAL** | | | | **7,010,920** |

### How each value was calculated

- **Personnel:** 320 hours × COP 21,000.
- **Equipment (depreciation):** a laptop of about COP 3,000,000 lasts about 3 years, or about 6,000 hours of use. Each hour of use costs 3,000,000 ÷ 6,000 = COP 500. The project uses 320 hours of laptop time. Only the part of the equipment consumed by the project is charged, because the laptops belong to the members and are used for other activities.
- **Gemini API:** about 1,000 calls during development, testing, and demos × COP 58.
- **Transportation:** one face-to-face meeting with Coltebienes to present the proposal. Three members travel by public transport (metro/bus fare of COP 3,820 in 2026, see Sources) and two travel by car. The car cost is an estimate.

### Budget composition

| Category | Subtotal (COP) | Share |
|---|---|---|
| Personnel | 6,720,000 | 95.8% |
| Equipment | 160,000 | 2.3% |
| Transportation | 72,920 | 1.0% |
| Licenses and digital assets | 58,000 | 0.8% |
| Intellectual property and advertising | 0 | 0.0% |
| **Total** | **7,010,920** | **100%** |

Personnel accounts for almost the entire budget, which is typical for a software development project. The use of open-source tools and of Coltebienes' existing cloud keeps the remaining costs low.

---

## 3. Operational Budget

Cost of keeping Brevetto running each month once Coltebienes uses it.

### 3.1 Fixed costs

Costs that do not depend on the number of documents or files processed.

| Item | Monthly value (COP) | Basis |
|---|---|---|
| Support and maintenance (8 hours per month × COP 21,000) | 168,000 | Bug fixes, dependency and security updates, AI model updates. |
| Cloud infrastructure (backend, PostgreSQL, Redis, object storage, backups) | 0 | Covered by Coltebienes' existing cloud services. |
| Email delivery for expiration alerts | 0 | Sent through Coltebienes' existing corporate email. |
| Domain and SSL certificate | 0 | Uses Coltebienes' existing domain. |
| **Total fixed costs** | **168,000 per month** | |

### 3.2 Variable costs

Costs that grow with the number of documents processed.

| Item | Value per unit (COP) | Basis |
|---|---|---|
| AI classification of one document (Gemini 3.5 Flash) | 58 per document | See "Cost of one AI classification" |
| AI cost per tenant file | ≈ 58 per file per month | A file receives about 12 documents per year (onboarding documents plus yearly renewals of insurance policies and KYC information), which is about 1 document per month. |
| Document storage | 0 | Covered by Coltebienes' existing cloud services. |

### 3.3 Monthly cost by scenario

Coltebienes does not share its operating volumes. As agreed in the [Market Research](Market-Research), costs are presented by scenario and per file. The volumes below are **modeling assumptions**, not company data.

| Scenario | Active files | Documents per month | Fixed costs (COP) | Variable costs (COP) | **Total per month (COP)** | Cost per file per month (COP) |
|---|---|---|---|---|---|---|
| Low | 50 | 50 | 168,000 | 2,900 | **170,900** | 3,418 |
| Medium | 500 | 500 | 168,000 | 29,000 | **197,000** | 394 |
| High | 2,000 | 2,000 | 168,000 | 116,000 | **284,000** | 142 |

| Scenario | Total per year (COP) |
|---|---|
| Low | 2,050,800 |
| Medium | 2,364,000 |
| High | 3,408,000 |

### Interpretation

- Most of the operating cost is fixed (maintenance). The AI cost is low compared with the value of the time saved: the client reports 1 to 3 hours of effective work per file today (see [Business Description](Business-Description)).
- The cost per file drops sharply as volume grows, from about COP 3,400 to about COP 140 per file per month. Brevetto therefore scales well from tens to thousands of files, which is what Coltebienes asked for.
- The main cost risk is a change in Gemini's prices. Even if the AI cost doubled, the high scenario would rise only from COP 284,000 to COP 400,000 per month (see [Risk Analysis](Risk-Analysis), risk R12).

---

## Sources

| Source | Date | What it provides | Link |
|---|---|---|---|
| Magneto — Software developer salary in Colombia | Accessed Oct 2026 | Average salary used for the hourly rate | https://www.magneto365.com/co/preguntas-frecuentes/desarrollador-software/cual-es-salario-de-un-desarrollador-de-software-en-colombia |
| PricePerToken — Google Gemini 3.5 Flash | Jul 2026 | Price per 1M input and output tokens | https://pricepertoken.com/pricing-page/model/google-gemini-3.5-flash |
| Portafolio — Dollar exchange rate in Colombia | Oct 2026 | Reference exchange rate | https://www.portafolio.co/economia/finanzas/precio-del-dolar-hoy-en-colombia-la-divisa-inicia-cerca-de-3-160-este-21-de-octubre-504832 |
| Publimetro — Medellín public transport fares 2026 | Jan 2026 | Metro/bus fare | https://www.publimetro.co/noticias/2026/01/09/asi-quedaron-las-tarifas-de-transporte-publico-en-medellin-pasaje-del-metro-subio-a-3820-pesos/ |
| Brevetto repository — `backend/config/settings.py` | 2026 | AI model used by the project | https://github.com/ESTEBAN557/Brevetto |

