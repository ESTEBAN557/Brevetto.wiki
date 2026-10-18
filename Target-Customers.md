# Target Customers

> **Source labels:** **[Client]** = written answers from Coltebienes S.A.S., October 2026 (C1, question number in parentheses). **[Internal]** = project backlog (user stories US-xxx). **[Own conclusion]** = team interpretation.
>
> Target customers come from the segments defined in [Market Segmentation](Market-Segmentation).

---

## 1. Target customers

### 1.1 Document management staff (S2)

| Question | Answer | Source |
|---|---|---|
| Who are they? | The person in charge of the document management area. | C1-Q5, Q17 |
| Characteristics | Spends more than half of the workday on documents, with peaks; uses email, office tools, cloud storage, and leasing software daily. | C1-Q17, Q34 |
| Problem | Everyone depends on them to find documents; manual follow-up of missing and expiring documents. | C1-Q9, Q33 |
| Need | Complete files with less time spent requesting and chasing documents. | C1-Q8 |
| Current solution | Centralized storage, spreadsheets for expirations, email notifications. | C1-Q9, Q31 |
| Difficulties | 1–3 h of work per file and more than one week until the file is complete. | C1-Q18 |
| Expectations | An intuitive tool that saves work from the first use and includes training. | C1-Q34 |
| Decision factors | Ease of use and immediate time savings. | C1-Q34 |
| Benefits from Brevetto | Automatic classification suggestions, expiration alerts, a checklist of missing documents, complete history. | C1-Q8, Q10 |
| Relevant features | AI suggestion with confidence score and human validation (US-015), registration number (US-001), audit history (US-023), expiration alerts *(no user story yet)*. | Internal |

### 1.2 Internal consulting areas: commercial, legal, accounting (S3)

| Question | Answer | Source |
|---|---|---|
| Who are they? | Commercial (receives applications), legal (study, contract, follow-up), accounting (collections and invoicing). | C1-Q5 |
| Problem | They must ask the document manager to find documents or know the status of a file. | C1-Q9, Q17 |
| Need | Consult a file directly, with the right permissions. | C1-Q10 |
| Benefits from Brevetto | Self-service access; faster answers to tenants, owners, and audits. | C1-Q10 |
| Relevant features | File search (US-018), viewing and filters (US-019, US-022), download (US-020), role-based access *(to be defined)*. | Internal |

### 1.3 Corporate tenant (S4)

| Question | Answer | Source |
|---|---|---|
| Who are they? | A company leasing a warehouse, typically in logistics, distribution, or manufacturing. Most common profile. | C1-Q37 |
| Required documents (legal entity) | Chamber of Commerce certificate (≤ 90 days), updated RUT, legal representative's ID, last year's financial statements signed by an accountant, 3 months of bank statements, commercial and bank references, insurer form. | C1-Q28 |
| During the contract | Contract and amendments, handover inventory, yearly insurance policies (e.g., civil liability), yearly KYC update. Warehouses add technical/industrial use conditions, civil liability or all-risk policies, technical inventory, and permits when applicable. | C1-Q26, Q28 |
| Current channel | Mainly email. | C1-Q29 |
| Difficulties | Internal approval processes (legal, purchasing) lengthen times; the person who holds the documents is not always the one managing the lease. | C1-Q27, Q39 |
| Expectations | Agile, digital process; know the status without calling. | C1-Q13, Q30 |
| Benefits from Brevetto | Visibility of what is missing; reminders before expiration; online renewal. | C1-Q10 |
| Relevant features | Client Portal (US-026, US-027) with checklist and status; secure link that can be forwarded internally. | Internal; C1-Q39 |

### 1.4 Small merchant or individual tenant (S5)

| Question | Answer | Source |
|---|---|---|
| Who are they? | A small business or natural person, usually leasing commercial premises. | C1-Q25, Q26 |
| Required documents (natural person) | ID enlarged to 150%, latest pay stub or employment letter, tax return (if applicable) or income certificate, 3 months of bank statements, personal and commercial references, insurer form. | C1-Q28 |
| Difficulties | Less formal financial information; harder to gather updated documents. Hardest profile to manage. | C1-Q27, Q37 |
| Adoption barriers | Habit, passwords, distrust about uploading financial data, poor mobile experience. | C1-Q39 |
| Benefits from Brevetto | Knowing exactly what to submit; submitting without going to the office. | C1-Q10, Q13 |
| Relevant features | Mobile-first portal, step-by-step checklist, passwordless link, clear data-protection messages, support options. | C1-Q32, Q39 |

### 1.5 Coltebienes as buyer (S1)

| Question | Answer | Source |
|---|---|---|
| Decision-maker | General Management, with document management, technology, legal, and compliance. | C1-Q35 |
| Criteria | Security and data protection; ease of use; integration with current tools; total cost and ROI; vendor support and continuity. | C1-Q35 |
| AI requirements | Know what data is processed, where it is stored, and for how long; contractual guarantee that data is not used to train models; compliance with Law 1581 of 2012, including international transfers; access control, encryption, audit logs, and sub-processors; deletion and export at the end of the service; human review of AI output. | C1-Q36 |
| Development condition | No real personal, financial, or contractual data; tests only with fictitious or anonymized data. | C1-Q36 |
| Expectations | Centralized files; less time requesting, reviewing, and filing; early expiration alerts; traceability; high security standards. | C1-Q8 |

---

## 2. Buyer Personas

> ⚠️ **Hypothetical Buyer Personas.** Names, ages, and personal details are **fictional**. Roles, tasks, problems, and expectations are based on Coltebienes' written answers (C1). They have not yet been validated through interviews; the company offered interviews with staff and a voluntary anonymous survey of tenants (C1-Q38).

### Persona 1 — "Marcela", document manager

| Field | Description |
|---|---|
| Name / age | Marcela, 30–40 (fictional) |
| Role | The only person in charge of document management at Coltebienes (C1-Q17). |
| Context | Receives documents by email, WhatsApp, in person, and through the web link; tracks expirations in a spreadsheet; spends more than half her day on documents (C1-Q16, Q17, Q31). |
| Needs | Stop chasing missing documents; know what will expire before it does. |
| Problems | Colleagues interrupt her to find files; peaks at signings and renewals; audits require gathering supports manually (C1-Q20). |
| Motivations | Complete files, fewer repeated requests, more time for higher-value work (C1-Q10). |
| Behaviors | Comfortable with daily digital tools; open to change (C1-Q34). |
| Preferences | Intuitive tool, immediate time savings, training included (C1-Q34). |
| Frustrations | Following up on missing or expired documents (C1-Q33). |
| Expects from Brevetto | Automatic alerts, a checklist per file, and AI suggestions she can confirm in one click. |

### Persona 2 — "Andrés", legal analyst (internal consultant)

| Field | Description |
|---|---|
| Name / age | Andrés, 28–45 (fictional) |
| Role | Legal staff who reviews applications, drafts contracts, and answers insurer and audit requests (C1-Q5, Q20). |
| Needs | Immediate access to a complete, up-to-date file. |
| Problems | Depends on Marcela to find documents or know a file's status (C1-Q9). |
| Frustrations | Waiting when Marcela is busy or absent (C1-Q20). |
| Expects from Brevetto | Search a tenant and see the full file and its history without asking anyone. |

### Persona 3 — "Jorge", administrative coordinator at a logistics company (corporate tenant)

| Field | Description |
|---|---|
| Name / age | Jorge, 35–50 (fictional) |
| Context | His company leases a warehouse; he must renew insurance policies and KYC information every year (C1-Q28). The financial statements are held by another area (C1-Q39). |
| Needs | Know what is missing and what is about to expire. |
| Problems | Internal approvals delay submissions; he doesn't know the status of his process (C1-Q27, Q30). |
| Behaviors | Uses email as his default channel (C1-Q29). |
| Preferences | A link he can forward to the area that holds the documents (C1-Q39). |
| Frustrations | Calling to ask whether documents were received or what is missing (C1-Q30). |
| Expects from Brevetto | A clear "submitted / pending / expiring" list and reminders before deadlines. |

### Persona 4 — "Luz", owner of a small store (individual tenant)

| Field | Description |
|---|---|
| Name / age | Luz, 30–55 (fictional) |
| Context | Leases commercial premises as a natural person or small merchant (C1-Q25, Q26). |
| Needs | Clear instructions on what to submit. |
| Problems | Lacks formal financial information; finds it hard to gather updated documents (C1-Q27, Q37). |
| Behaviors | Uses WhatsApp and her phone (C1-Q29). |
| Frustrations | Creating accounts and passwords; doubts about uploading financial information (C1-Q39). |
| Expects from Brevetto | A step-by-step mobile upload, no password, plain language, and someone to contact if she gets stuck. |

### Persona 5 — General Manager (decision-maker)

| Field | Description |
|---|---|
| Role | General Management; decides with technology, legal, compliance, and document management (C1-Q35). |
| Priorities | Traceability and compliance first (C1-Q11); security and data protection as the first criterion (C1-Q35). |
| Frustrations | Dependence on a single person for critical information (C1-Q9). |
| Expects from Brevetto | A realistic and scalable proposal (C1-Q8), clear answers on how the AI provider handles data (C1-Q36), and return on investment per file or scenario (C1-Q15). |

---

## 3. Customer Insights

| # | 1. Data found | 2. Interpretation | 3. Insight |
|---|---|---|---|
| 1 | Documents are stored in one place, but managing and finding them depends on one person (C1-Q9, Q17, Q20). | The pain is less disorder and more a **knowledge bottleneck**. | **Brevetto's first value is making files accessible to the whole authorized team**, not only classifying them. Role-based search should be a core feature. |
| 2 | The slowest task is requesting and following up on missing or expired documents; a file takes more than a week, with only 1–3 h of effective work. Expirations are tracked in spreadsheets (C1-Q18, Q31, Q33). | Most time is lost **waiting and chasing**, not filing. | **Expiration alerts and missing-document checklists may deliver more value than AI classification.** They should be added to the backlog as a priority. |
| 3 | Client priority: 1) traceability and compliance, 2) errors, 3) time, 4) tenant service (C1-Q11). SAGRILAFT requires evidence of each verification (C1-Q19). | The buyer looks at the solution mainly through **risk and compliance**. | **Brevetto should be presented to management first as a compliance and traceability tool**, with efficiency as a consequence. |
| 4 | The client requires human review of AI output and has specific concerns about the AI provider; tests must use fictitious data (C1-Q36). | Trust in AI depends on governance, not only on accuracy. | **Human validation is a requirement, not an option.** The team needs a documented answer on how Gemini handles data before any pilot. |
| 5 | Tenants send documents mainly by email; barriers include habit, passwords, and distrust (C1-Q29, Q39). | Forcing a new channel would reduce adoption. | **Meet tenants where they are:** passwordless links, a mobile-first portal, and email still accepted as a channel that feeds the same file. |
| 6 | Corporate tenants and small merchants have different difficulties (C1-Q27, Q37). | A single generic experience will not fit both. | **Design the portal for the hardest profile (small merchant)**; corporate tenants also benefit from clarity and links they can forward. |
| 7 | Coltebienes already has an in-house upload link and leasing software not integrated with document management (C1-Q7, Q21, Q22). | Brevetto enters an existing ecosystem. | **Integration (import/export, file–contract link) and reuse of the existing link are conditions for adoption.** |

---

## Sources

| ID | Source | Date | Link |
|---|---|---|---|
| C1 | Coltebienes S.A.S. — *Investigación de mercadeo, Proyecto Brevetto. Respuestas de Coltebienes S.A.S.* (confidential, academic use) | Oct 2026 | Not public |
| I | Brevetto repository — user stories US-001 to US-027 | Aug 2026 | https://github.com/ESTEBAN557/Brevetto/issues |
