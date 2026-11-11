[← Back to Business Description](Business-Description)  
[← Back to Sprint 3](Sprint-3)

# Section 6. Project Feasibility

## Purpose

This section presents the final feasibility assessment for the Brevetto project. It integrates the business need, the MVP scope, the financial estimates, the identified risks, the implemented product, and the available usability evidence.

The assessment answers two questions:

1. Is Brevetto technically feasible as a working MVP?
2. Is Brevetto operationally and financially viable for a controlled pilot with Coltebienes?

The conclusions distinguish between what has already been demonstrated in the repository and what must still be completed before a production deployment with real company information.

---

## 1. Feasibility criteria and evidence

| Dimension | Evidence reviewed | Assessment |
|---|---|---|
| Technical feasibility | MVP scope, implemented backend and frontend, automated tests, Docker configuration, CI workflow, and deployment guide | The core MVP is implemented and testable. Public production deployment remains pending. |
| Operational feasibility | Administrative and client portals, integrated user manual, usability sessions, and identified user needs | The workflows are understandable and useful to the administrative users who participated. A broader pilot is still required, especially with tenants. |
| Financial feasibility | [Financial Analysis](Financial-Analysis) and the operating scenarios described below | The estimated operating cost is low under the stated assumptions. The conclusion depends on Coltebienes' existing cloud infrastructure and the final AI usage cost. |
| Security and legal feasibility | [Risk Analysis](Risk-Analysis), authentication, access control, audit trail, temporary download URLs, and data protection risks | The product includes important technical controls, but legal approval and production data-processing conditions must be confirmed before the pilot. |
| Client adoption feasibility | [Business Description](Business-Description) and [Usability Testing Results – Sprint 3](Usability-Testing-Results-Sprint-3) | Initial feedback is positive, but the evidence is limited to two administrative participants. Tenant adoption has not yet been validated. |

---

## 2. Technical feasibility analysis

### 2.1 Functional feasibility

Brevetto addresses the central problem identified by Coltebienes: documents arrive through several channels, their classification and follow-up depend heavily on one person, and the completion of a tenant file can take more than one week.

The implemented MVP covers the principal workflow identified in the initial scope:

- Client and contract management.
- Individual and batch document registration.
- Unique filing numbers and document traceability.
- AI-assisted extraction and classification.
- Mandatory Human-in-the-Loop validation before definitive filing.
- Digital records organized by contract.
- Secure document viewing and downloading.
- Global and document-level audit history.
- Client portal for document submission and consultation.
- Customer requests with status, assignment, responses, chat, and attachments.
- Integrated user assistance through the `/ayuda` route.

The MVP scope is documented in [MVP Scope](MVP-Scope). The final implementation and the Sprint 3 user stories are represented in the source repository through the Django backend, Next.js frontend, API tests, acceptance tests, and Playwright end-to-end tests.

### 2.2 Architecture and infrastructure feasibility

The selected architecture is technically suitable for the expected MVP:

- Next.js and React provide the web interfaces.
- Django and Django REST Framework provide the API and business rules.
- PostgreSQL stores relational and audit data.
- Redis and Celery handle asynchronous document processing.
- S3-compatible storage holds the original files.
- Gemini provides optional AI-assisted extraction and classification.
- Docker Compose packages the local and production services.
- Caddy provides HTTPS termination in the proposed production configuration.

The project includes automated checks for backend behavior, acceptance scenarios, code quality, and browser workflows. The deployment configuration is documented in `deploy/README.md`, `docker-compose.prod.yml`, and the files under `deploy/`.

### 2.3 AI dependency and fallback feasibility

AI classification improves automation but is not a single point of failure for the document workflow. The system applies a confidence threshold and requires human validation. When the AI service is unavailable, no API key is configured, or a document does not reach the confidence threshold, the document is routed to manual review instead of being silently filed.

This design makes the MVP technically feasible even when automatic classification is unavailable. It does not eliminate the need to verify the Gemini model, pricing, data-handling terms, quotas, and production credentials before using real client documents.

### 2.4 Technical conclusion

The evidence supports the following conclusion:

> **Brevetto is technically feasible as an MVP and its principal workflows are implemented and testable.** The technical feasibility of a public production service is conditional on completing the real cloud deployment, configuring production secrets, enabling backups and monitoring, and validating the deployment with non-sensitive test data before onboarding real users.

---

## 3. Operational feasibility analysis

### 3.1 Fit with the client's operation

Brevetto matches the needs described by Coltebienes because it centralizes documents, reduces dependence on a single document manager, supports follow-up of requests and expirations, and provides an audit trail for administrative, legal, accounting, and compliance activities.

The administrative portal supports the staff workflows. The client portal gives tenants a separate channel for submitting and consulting documents without exposing the internal administrative interface. The integrated manual provides guidance for both types of users.

### 3.2 Usability evidence

Two real usability sessions were conducted with Coltebienes accounting personnel during Sprint 3. Both participants expressed a positive perception of the platform and valued the filters, audit history, client information, reminders, and reliability of the document records.

The sessions also identified improvements related to:

- Making NIT search more visible.
- Showing a third party's contact information together with contracts, documents, and requests.
- Relating properties, contracts, and owners through a property code.
- Clarifying future tax-threshold and RUT notifications.

The current evidence is useful but limited. The sessions were guided explorations rather than the complete timed protocol. The participants were administrative users; no tenant participated, and task times, errors, assistance, and numeric satisfaction scores were not recorded. Therefore, the results support the usefulness of the concept but do not yet prove complete adoption by all intended user groups.

### 3.3 Operational conditions for a pilot

Before a pilot with real users, the following conditions should be met:

1. Train the document manager and at least one backup staff member.
2. Define who is responsible for reviewing AI suggestions and resolving requests.
3. Agree on the document types, expiration rules, and notification responsibilities.
4. Test the client portal with at least one representative tenant profile.
5. Define a support channel and an escalation process for failed uploads or incorrect metadata.
6. Establish a process for correcting records without losing the audit history.
7. Confirm the retention, backup, and recovery procedures with Coltebienes.

### 3.4 Operational conclusion

> **Brevetto is operationally feasible for a controlled pilot.** The product fits the documented business process and received positive initial feedback from administrative users. Operational viability for a full rollout remains conditional on tenant testing, user training, documented responsibilities, and completion of the missing usability measurements.

---

## 4. Financial feasibility analysis

The [Financial Analysis](Financial-Analysis) estimates a pre-operational project cost of **COP 7,010,920**. The largest component is the academic development effort, estimated at COP 6,720,000 for 320 team hours. The estimate assumes that Coltebienes already has cloud infrastructure available and that the project uses open-source tools where possible.

The estimated monthly operating costs are:

| Scenario | Active files | Estimated monthly cost | Estimated annual cost |
|---|---:|---:|---:|
| Low | 50 | COP 170,900 | COP 2,050,800 |
| Medium | 500 | COP 197,000 | COP 2,364,000 |
| High | 2,000 | COP 284,000 | COP 3,408,000 |

The model estimates approximately **COP 58 per AI-classified document** under the stated token and exchange-rate assumptions. These values are planning estimates, not invoices or measurements from Coltebienes. They must be updated with the final Google pricing, document volume, cloud plan, email provider, backup cost, and support agreement.

The client reports that registering, classifying, and filing a file currently takes approximately one to three hours of effective work, while the complete process can take more than one week because of missing documents and follow-up. The project does not yet have enough operational data to calculate a validated return on investment. Nevertheless, the estimated operating costs are low compared with the manual effort and delay that the platform is intended to reduce.

### Financial conclusion

> **Brevetto is financially viable under the documented assumptions.** The estimated recurring cost is manageable for a pilot, particularly if Coltebienes provides the cloud infrastructure and corporate email. A final production decision should use real document volumes and confirmed supplier prices rather than the academic estimates alone.

---

## 5. Security, legal, and risk feasibility

The product includes technical controls that reduce the most relevant risks:

- JWT authentication for staff access.
- Separate client authentication and portal permissions.
- Role and permission checks on protected operations.
- Temporary signed URLs for document viewing and downloading.
- Immutable audit history and traceability of document actions.
- SHA-256 hashes for uploaded documents.
- Human validation before an AI suggestion becomes a definitive association.
- Fictitious data for development and testing.
- Docker and environment variables for deployment configuration rather than hard-coded secrets.
- Automated tests and static checks to reduce regressions.

The principal unresolved conditions are not only technical. The client must approve the handling of personal, financial, and contractual data, including the use of an external AI provider. Before real data is processed, the project must confirm data retention, data location, training use, access permissions, backup ownership, incident response, and applicable Colombian data-protection obligations.

The risk inventory identifies personal-data exposure and loss of stored documents as high-impact risks. Those risks require production backups, access review, monitoring, recovery tests, and a documented data-processing agreement or equivalent approval from Coltebienes.

### Security and legal conclusion

> **Security feasibility is acceptable for an MVP and controlled pilot, but production approval is conditional.** The existing controls reduce technical exposure, yet they do not replace legal review, client authorization, secure production configuration, or an operational backup and recovery procedure.

---

## 6. Overall viability conclusion

Based on the technical implementation, the financial estimates, the business need, the risk mitigations, and the available user feedback, the final assessment is:

> **Brevetto is viable as a functional academic MVP and as a controlled pilot for Coltebienes.** The project solves a real and documented document-management problem, implements the main workflows required by the MVP, has a manageable estimated operating cost, and received positive initial feedback from administrative users.

The conclusion is **not yet equivalent to approval for unrestricted production use**. Before a public launch or processing real company information, the project must complete the following conditions:

- Deploy the application to the agreed public cloud environment and record the real URL in the Wiki and the repository `README.md`.
- Configure production secrets, email, storage, database backups, monitoring, and HTTPS.
- Validate the deployment end to end with fictitious data.
- Obtain Coltebienes' approval for data protection, external AI processing, retention, access, and recovery procedures.
- Execute the complete usability protocol with representative administrative and tenant participants.
- Record task times, errors, assistance, satisfaction scores, consent, and session evidence.
- Train the operational users and define support and incident procedures.
- Recalculate the financial model using the actual cloud, AI, storage, email, and support costs.

### Final decision matrix

| Question | Final decision | Reason |
|---|---|---|
| Can the MVP be implemented and demonstrated? | **Yes** | The principal workflows, tests, interfaces, and supporting infrastructure are present. |
| Can Coltebienes run a controlled pilot? | **Yes, subject to conditions** | The product fits the documented need, but training, tenant validation, data approval, and deployment preparation are required. |
| Is unrestricted production operation currently demonstrated? | **No** | A public deployment URL, complete usability evidence, and formal production data approval are still pending. |

---

## 7. References

- [Business Description](Business-Description)
- [MVP Scope](MVP-Scope)
- [Financial Analysis](Financial-Analysis)
- [Risk Analysis](Risk-Analysis)
- [Usability Testing Protocol](Usability-Testing-Protocol)
- [Usability Testing Results – Sprint 3](Usability-Testing-Results-Sprint-3)
- [Sprint 3](Sprint-3)
- Brevetto source repository: https://github.com/ESTEBAN557/Brevetto

