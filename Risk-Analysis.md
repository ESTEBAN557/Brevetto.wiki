[← Back to Sprint 2](Sprint-2)

# Risk Analysis

## Purpose

This page presents Section 5 (Risks) of the second version of the Brevetto business case. It identifies the risks associated with the development and operation of Brevetto, evaluates them in a probability and impact matrix, assigns responsibilities through a RACI matrix, and defines a mitigation strategy for each risk.

Several risks are based on facts observed during the project: the answers given by Coltebienes to the project questionnaire, the retirement of earlier Gemini models in 2026, and a test that started failing in Sprint 2 because it depended on a fixed date.

---

## 1. Risk Inventory

| Code | Risk | Description | Type |
|---|---|---|---|
| R1 | AI misclassification | Gemini suggests the wrong document type or associates the document with the wrong contract, and the document is filed in the wrong record. | Technical |
| R2 | AI service unavailable or model retired | The Gemini API fails, reaches its usage limits, or the configured model is retired (models 1.5 and 2.x were retired in 2026), so documents cannot be classified automatically. | Technical |
| R3 | Personal data leak | Unauthorized access exposes tenants' personal, financial, or contractual information. | Security |
| R4 | Non-compliance with data protection law | Sending documents to an external AI provider without the guarantees required by Law 1581 of 2012, including international data transfer, retention, and no use of data for model training. | Legal |
| R5 | Loss or corruption of stored documents | Documents in object storage are deleted, overwritten, or corrupted and cannot be recovered. | Technical |
| R6 | Server or infrastructure failure | The server, database, or task queue stops working and the platform is unavailable for a period of time. | Technical |
| R7 | Limited team availability | With about 4 hours per week per member, academic workload causes delays in the committed user stories. | Project |
| R8 | Scope growth | New requirements identified with the client (expiration alerts, missing-document checklist, role-based access, SAGRILAFT evidence) exceed the team's capacity. | Project |
| R9 | Member absence or withdrawal | A member leaves the project or misses a sprint review. Missing a review results in a grade of 0.0 for that member. | Project |
| R10 | Low tenant adoption of the portal | Tenants keep sending documents by email or WhatsApp because of habit, passwords, or distrust about uploading financial data. | Client / Users |
| R11 | Integration failure with existing tools | Brevetto cannot be connected with Coltebienes' leasing software or its existing upload link. | Technical |
| R12 | Increase in AI costs | Gemini prices rise or document volume grows more than expected, increasing the operating cost. | Financial |
| R13 | Undetected regressions | Changes break existing functionality without being detected, because automated tests do not yet run on every pull request. Example: a test failed in Sprint 2 because it used a fixed contract end date. | Quality |
| R14 | Delays in client feedback | Coltebienes takes long to validate deliverables or share information, delaying decisions and usability tests. | Client / Users |

---

## 2. Probability and Impact Matrix

### Evaluation of each risk

| Code | Risk | Probability | Impact | Level |
|---|---|---|---|---|
| R1 | AI misclassification | Possible | Critical | 🟨 **Moderate** |
| R2 | AI service unavailable or model retired | Possible | Moderate | 🟨 **Moderate** |
| R3 | Personal data leak | Unlikely | Catastrophic | 🟧 **High** |
| R4 | Non-compliance with data protection law | Possible | Critical | 🟨 **Moderate** |
| R5 | Loss or corruption of stored documents | Rare | Catastrophic | 🟧 **High** |
| R6 | Server or infrastructure failure | Unlikely | Moderate | 🟩 **Low** |
| R7 | Limited team availability | Very likely | Moderate | 🟨 **Moderate** |
| R8 | Scope growth | Very likely | Moderate | 🟨 **Moderate** |
| R9 | Member absence or withdrawal | Unlikely | Critical | 🟨 **Moderate** |
| R10 | Low tenant adoption of the portal | Possible | Moderate | 🟨 **Moderate** |
| R11 | Integration failure with existing tools | Possible | Marginal | 🟩 **Low** |
| R12 | Increase in AI costs | Unlikely | Marginal | 🟩 **Low** |
| R13 | Undetected regressions | Very likely | Marginal | 🟩 **Low** |
| R14 | Delays in client feedback | Possible | Moderate | 🟨 **Moderate** |

### Justification of the evaluation

- **R1:** the confidence threshold (0.85) and mandatory human validation reduce the chance that an error reaches the record, but a filing error has legal consequences for the client.
- **R2:** it already happened during the project: Gemini 1.5 and 2.x were retired in 2026 and the configuration had to be updated.
- **R3:** the platform uses authentication and temporary download links, but a leak of tenant financial data would seriously damage the client's reputation and legal position.
- **R4:** Coltebienes explicitly asked for guarantees about data location, retention, and model training before any pilot.
- **R5:** object storage is reliable, but losing the original documents would be irreversible.
- **R7 and R8:** the team works about 4 hours per week, and the client's answers added new functional needs to the backlog.
- **R13:** it already happened in Sprint 2 (a date-dependent test started failing), and there is no CI pipeline yet.

### Matrix

Legend: 🟥 Extreme · 🟧 High · 🟨 Moderate · 🟩 Low · ⬜ Minimal

| Probability \ Impact | Negligible | Marginal | Moderate | Critical | Catastrophic |
|---|---|---|---|---|---|
| **Certain** | 🟩 Low | 🟨 Moderate | 🟧 High | 🟥 Extreme | 🟥 Extreme |
| **Very likely** | ⬜ Minimal | 🟩 Low<br>**R13** | 🟨 Moderate<br>**R7, R8** | 🟨 Moderate | 🟥 Extreme |
| **Possible** | ⬜ Minimal | 🟩 Low<br>**R11** | 🟨 Moderate<br>**R2, R10, R14** | 🟨 Moderate<br>**R1, R4** | 🟧 High |
| **Unlikely** | ⬜ Minimal | 🟩 Low<br>**R12** | 🟩 Low<br>**R6** | 🟨 Moderate<br>**R9** | 🟧 High<br>**R3** |
| **Rare** | ⬜ Minimal | ⬜ Minimal | 🟩 Low | 🟨 Moderate | 🟧 High<br>**R5** |

### Summary by level

| Level | Risks | Count |
|---|---|---|
| 🟥 Extreme | — | 0 |
| 🟧 High | R3, R5 | 2 |
| 🟨 Moderate | R1, R2, R4, R7, R8, R9, R10, R14 | 8 |
| 🟩 Low | R6, R11, R12, R13 | 4 |
| ⬜ Minimal | — | 0 |

No risk is extreme. The two high risks (R3 and R5) are related to protecting the client's information and receive the strongest mitigation strategies.

---

## 3. RACI Matrix

**R:** Responsible (performs the activity) · **A:** Accountable (answers for the result; only one per activity) · **C:** Consulted · **I:** Informed

| Risk management activity | Product Owner | Scrum Master (Esteban Alvarez) | Tech Lead / Software Architect (Felipe Giraldo) | Backend Developer (Juan David Ortiz) | Frontend Developer (Isabella Bejarano) | QA Engineer (Santiago Sanchez) | Stakeholder (Coltebienes) |
|---|---|---|---|---|---|---|---|
| 1. Identify risks | A | R | C | C | C | C | I |
| 2. Evaluate probability and impact | A | R | C | C | C | C | I |
| 3. Define mitigation strategies | A | R | R | C | C | C | C |
| 4. Implement technical mitigations (security, backups, AI fallback) | I | I | A | R | R | C | I |
| 5. Implement quality controls (automated tests, CI, static analysis) | I | I | A | R | R | R | — |
| 6. Monitor risks in each sprint | I | A | C | C | C | R | I |
| 7. Communicate risks to the client | A | R | C | I | I | I | I |
| 8. Approve scope changes and accepted risks | A | C | C | I | I | I | C |
| 9. Update the risk inventory in the wiki | I | A | C | C | C | R | — |

---

## 4. Mitigation Strategies

| Code | Level | Strategy type | Mitigation strategy | Owner |
|---|---|---|---|---|
| R3 | 🟧 High | Mitigate | JWT authentication and role-based access; temporary download links (15 minutes); encrypted connections; no real client data in development or testing; access review before the pilot. | Tech Lead |
| R5 | 🟧 High | Mitigate / Transfer | Automatic backups and object versioning in Coltebienes' cloud; append-only audit log of every action on each document; the original file is never modified during processing. | Tech Lead |
| R1 | 🟨 Moderate | Mitigate | Mandatory human validation (Human-in-the-Loop) of every AI suggestion; documents below the 0.85 confidence threshold go to manual review; corrections are recorded in the audit log. | Backend Developer |
| R2 | 🟨 Moderate | Mitigate | Fallback model configured (`GEMINI_FALLBACK_MODEL`); automatic retries; if no AI response is available, the document goes to manual review so the process never stops; the model name is a configuration variable. | Backend Developer |
| R4 | 🟨 Moderate | Avoid / Mitigate | Before the pilot, document how Google handles data (retention, location, no training on customer data) and present it to Coltebienes for approval; send to the AI only what is needed for classification; use fictitious data during development. | Product Owner |
| R7 | 🟨 Moderate | Mitigate | Commit only what fits in the sprint capacity (about 20 team hours per week: 5 members × 4 hours); prioritize "Must" stories; review progress weekly and redistribute work early. | Scrum Master |
| R8 | 🟨 Moderate | Mitigate | Every new requirement enters the Product Backlog and is prioritized by the Product Owner; no change enters a sprint once it has started without agreement. | Product Owner |
| R9 | 🟨 Moderate | Mitigate | Shared documentation in the wiki and repository so any member can continue another's work; pair work on critical components; all members confirm attendance to reviews in advance. | Scrum Master |
| R10 | 🟨 Moderate | Mitigate | Mobile-first portal, passwordless secure links, clear checklist of missing documents, data protection messages; validate with tenants in the Sprint 3 usability tests. | Frontend Developer |
| R14 | 🟨 Moderate | Mitigate | Agree on response times with the client contact; send short summaries with specific questions; schedule review dates at the start of each sprint. | Scrum Master |
| R6 | 🟩 Low | Transfer / Accept | Infrastructure runs on Coltebienes' cloud provider; Docker Compose allows the services to be restarted quickly; health-check endpoint for monitoring. | Tech Lead |
| R11 | 🟩 Low | Mitigate | Define a simple import/export format (CSV or API) with the client before building the integration; keep Brevetto usable without the integration. | Backend Developer |
| R12 | 🟩 Low | Accept / Mitigate | Monitor the number of AI calls per month; keep the model configurable to switch to a cheaper one; even doubling AI costs keeps the operation under COP 400,000 per month in the high scenario (see [Financial Analysis](Financial-Analysis)). | Product Owner |
| R13 | 🟩 Low | Mitigate | Run the automated tests on every pull request with GitHub Actions and block merges when they fail; avoid fixed dates in tests; track code coverage (98% in the backend in Sprint 2). | QA Engineer |

---

## Sources

| Source | What it provides |
|---|---|
| Coltebienes S.A.S. — answers to the project questionnaire, October 2026 (confidential, academic use) | Data protection requirements, adoption barriers, integration needs |
| Brevetto repository — `backend/config/settings.py` | AI model configuration, fallback model, confidence threshold |
| Brevetto repository — backend test suite (Sprint 2 execution) | Coverage and the date-dependent test failure |
| [Financial Analysis](Financial-Analysis) | Operating cost scenarios used in R12 |
| [Project Team](Project-Team) | Roles used in the RACI matrix |
