[← Back to Sprint 3](Sprint-3)

# Usability Testing Results – Sprint 3

## 1. Introduction

This document presents the results of the **real usability sessions** of the Brevetto platform, conducted with Coltebienes personnel during Sprint 3. It follows the [Usability Testing Protocol](Usability-Testing-Protocol) prepared during Sprint 2 and the Sprint 3 Usability Testing Registration Sheet.

The evaluation focuses on the main workflows available to administrative personnel and customers.

**Data classification:** All observations, comments, and findings in this document come from real participants. Participants are identified only by a code and their work area. Values that were not recorded during a session are marked as *Not recorded*; no values have been estimated or invented.

This version replaces the earlier simulated evaluation.

## 2. Testing Objectives

The main objectives are:

- Evaluate the ease of use of the Brevetto platform.
- Identify difficulties when registering documents.
- Evaluate the understanding of AI-assisted classification.
- Analyze the customer document submission process.
- Evaluate the creation and tracking of customer requests.
- Identify opportunities to improve the user interface.
- Evaluate the clarity of the integrated user manual.

## 3. Testing Environment

| Parameter | Description |
|---|---|
| Application | Brevetto |
| Version tested | `main` branch, commit of 2026-11-10 ("final product release") |
| Environment | Local, Docker Compose on the facilitator's laptop |
| Frontend URL | http://localhost:3000/ |
| Browser | Google Chrome |
| Location | Coltebienes offices |
| Session date | 2026-11-11 |
| Session duration | About 60 minutes per participant |
| Evaluation type | Real usability evaluation with Coltebienes personnel |
| Number of participants | 2 completed (P1, P2) |
| User profiles | Administrative personnel |
| Evaluation method | Guided exploration with think-aloud, followed by a short interview |
| Test data | Demonstration data (`seed_demo_data`, `seed_client_portal_demo`) and sample PDF files marked "DOCUMENTO DE PRUEBA". No real company or client data was used. |
| AI configuration | No Gemini API key. Uploaded documents go directly to human review. |
| Facilitator | Isabella Bejarano |

**Deviation from the protocol:** the sessions with P1 and P2 were conducted as guided explorations instead of the full timed task sequence. As a result, task times, error counts, and the 1–5 satisfaction rating were not recorded. The sessions provide qualitative findings.

## 4. Participant Profiles

### P1 – Administrative Personnel (Accounting)

| Attribute | Profile |
|---|---|
| Participant ID | P1 |
| Role | Administrative personnel |
| Area | Accounting |
| Organization | Coltebienes S.A.S. |
| Age | 26 |
| Digital experience | Not recorded |
| Computer usage | Not recorded |
| Document management experience | Works with company and client information as part of accounting tasks |
| Previous experience with Brevetto | No |

**Profile description:**

P1 is an employee of the accounting area who works with information about clients, owners, and contracts. Their perspective is especially relevant for traceability, filtering, and client data consultation.

### P2 – Administrative Personnel (Head Accountant)

| Attribute | Profile |
|---|---|
| Participant ID | P2 |
| Role | Administrative personnel |
| Area | Accounting (head accountant of the company) |
| Organization | Coltebienes S.A.S. |
| Age | 60 |
| Digital experience | Not recorded |
| Computer usage | Not recorded |
| Document management experience | Extensive: many years working at the company, with deep knowledge of its processes |
| Previous experience with Brevetto | No |

**Profile description:**

P2 is the company's head accountant and has worked at Coltebienes for many years. Their perspective is especially relevant for the reliability of commercial, legal, and tax information of tenants and owners, and for compliance with tax obligations.

## 5. Task Execution Results

### 5.1 Participant P1 – Administrative Personnel (Accounting)

| Task | Description | Result | Time | Errors | Help |
|---|---|---|---|---|---|
| UT-01 | Register a document | Not executed (exploratory session) | — | — | — |
| UT-02 | Validate an AI-suggested document | Not executed (exploratory session) | — | — | — |
| UT-05 | Handle a customer request | Not executed (exploratory session) | — | — | — |
| UT-06 | Use the user manual | Not executed (exploratory session) | — | — | — |
| Exploration | Free exploration of the administrative portal and the client portal | Completed | About 20 min | Not recorded | Not recorded |

#### Session timeline

| Phase | Duration | Description |
|---|---|---|
| Introduction and explanation of the application | 20–25 min | The facilitator explained the purpose of Brevetto, the two portals, and the main workflows. |
| Free exploration | About 20 min | P1 explored the administrative portal and the client portal on their own, thinking aloud. |
| Recommendations and general questions | About 15 min | P1 shared recommendations, questions, and an overall opinion of the tool. |
| **Total** | **About 60 min** | |

The introduction took more than a third of the session. This suggests that a first-time user needs some context about the purpose and structure of the application before using it, which supports the value of the integrated user manual and of a short onboarding for new users.

#### Observations during the exploration

| ID | What the participant said or asked | Screen / feature | Does the feature exist? | Finding type | Severity |
|---|---|---|---|---|---|
| P1-01 | Asked whether the company name (*razón social*) field can be searched by NIT when the company name is not known. | Contract, document, and client search | **Yes.** Searches already accept NIT, and the client picker says "Buscar cliente por nombre o NIT…". | Visibility problem: the feature exists but was not noticed. | Low |
| P1-02 | Showed interest in the global audit log and its filters, because they are useful for accounting work. | Audit explorer | **Yes.** Filters by user, action, date range, contract, filing number, and IP address. | Positive finding: value for the accounting area. | — |
| P1-03 | Would like to filter third-party information to know where a client's data is stored, in case urgent communication with the client is needed. | Clients / third parties | **Partially.** Each client has email and phone stored, but no screen shows a client's contact data together with all their contracts, documents, and requests. | New need. | Medium |
| P1-04 | Considered it important to validate the contract number against the property code, because one property can have several contracts and one owner can have several properties. | Contracts | **No.** The property is stored only as a free-text address in the contract. There is no property code or property–owner relationship. | New need affecting the data model. | High |
| P1-05 | Found the filter functions and the stored information about each person registered with the company very useful. | Filters, client records | **Yes.** | Positive finding. | — |

#### General comment (verbatim)

> "Herramienta muy necesaria y práctica, permite automatizar muchos procesos ya que la empresa no cuenta con automatización, permite la comunicación más directa con el propietario y permitirle tener una plataforma para desenvolverse. También muy amigable con el cliente, en donde le permite entender la situación en la que está y tener esos recordatorios en donde hay cosas que se les pueda olvidar, y tener ese recordatorio para el vencimiento y la renovación de contratos. Es una herramienta que le sirve mucho a la empresa para agilizar los procesos."

**Translation:** "A very necessary and practical tool. It automates many processes, since the company currently has no automation. It enables more direct communication with the owner and gives them a platform to work on. It is also very friendly to the client, letting them understand their situation and receive reminders for things they might forget, such as contract expiration and renewal. It is a tool that greatly helps the company speed up its processes."

### 5.2 Participant P2 – Administrative Personnel (Head Accountant)

| Task | Description | Result | Time | Errors | Help |
|---|---|---|---|---|---|
| UT-01 | Register a document | Not executed (exploratory session) | — | — | — |
| UT-02 | Validate an AI-suggested document | Not executed (exploratory session) | — | — | — |
| UT-05 | Handle a customer request | Not executed (exploratory session) | — | — | — |
| UT-06 | Use the user manual | Not executed (exploratory session) | — | — | — |
| Exploration | Exploration of the functions offered in the Coltebienes staff portal | Completed | Not recorded | Not recorded | Not recorded |

#### Session timeline

| Phase | Duration | Description |
|---|---|---|
| Minimal training | Not recorded | The facilitator gave a brief introduction to the main functions of the application. |
| Exploration of the staff portal | Not recorded | P2 focused on reviewing the functions offered in the Coltebienes staff portal. |
| Comments and questions | Not recorded | P2 shared an overall opinion from the accounting perspective. |
| **Total** | **About 60 min** | |

Unlike P1, P2 received only minimal training before exploring the application.

#### Observations during the exploration

| ID | What the participant said | Screen / feature | Does the feature exist? | Finding type | Severity |
|---|---|---|---|---|---|
| P2-01 | Found it very interesting that the information of the parties (tenants and owners) is automated, because it makes commercial, legal, and tax information reliable and timely. | Client records, digital files, expiration alerts | **Yes.** | Positive finding. | — |
| P2-02 | Stated that reliable and timely information prevents both parties from incurring penalties. | Expiration alerts, document traceability | **Yes.** | Positive finding: compliance value. | — |
| P2-03 | From the accounting perspective, valued the reliability of the documents and the possibility of keeping both parties informed about tax thresholds (*topes*) related to the RUT. | RUT documents and alerts | **Partially.** Brevetto stores the RUT and alerts on expiring documents, but it does not analyze tax thresholds or tax responsibilities. | New need (to be confirmed with the participant). | Medium |
| P2-04 | Wished the company would apply the tool for the operation of each of its processes. | Whole platform | — | Positive finding: intention to adopt. | — |

#### General comment

> "Le parece muy interesante porque el automatizar la información de los partícipes, inquilino o propietario, permite que la información comercial, legal y tributaria sea confiable y oportuna, lo que permite que no incurran en sanciones para ninguna de las partes. Ojalá lo aplicaran en la empresa para el funcionamiento de cada una de las cosas. Por la parte de contaduría se tiene una confiabilidad de los documentos en donde evita topes y se va informando a las dos partes en tema de topes en temas de RUT."

*(Comment recorded by the facilitator, close to the participant's words.)*

**Translation:** "It is very interesting because automating the information of the parties, tenant or owner, makes commercial, legal, and tax information reliable and timely, which prevents either party from incurring penalties. I wish the company would apply it to the operation of each of its processes. From the accounting side, the documents are reliable, which helps avoid issues with tax thresholds and keeps both parties informed about thresholds related to the RUT."

## 6. AI Classification Results

Not evaluated in the sessions with P1 and P2. The test environment had no Gemini API key, so uploaded documents go directly to human review. AI classification results are documented in the automated test reports.

## 7. Satisfaction Results

The protocol uses a scale from 1 to 5, where:

1 = Very difficult  
2 = Difficult  
3 = Neutral  
4 = Easy  
5 = Very easy

| Participant | Satisfaction score |
|---|---:|
| P1 – Administrative personnel (Accounting) | Not recorded |
| P2 – Administrative personnel (Head Accountant) | Not recorded |

### Qualitative satisfaction

Although no numeric score was recorded, both participants expressed a **clearly positive perception** of the platform:

- P1 described Brevetto as "very necessary and practical", highlighted the automation of processes the company currently performs manually, and valued the client portal and the expiration and renewal reminders.
- P2 found the automation of tenant and owner information "very interesting" because it makes commercial, legal, and tax information reliable and timely, and expressed the wish that the company would adopt the tool.

## 8. Consolidated Results

| Participant | Session type | Observations | Positive findings | Visibility problems | New needs |
|---|---|---:|---:|---:|---:|
| P1 | Guided exploration and interview | 5 | 2 | 1 | 2 |
| P2 | Minimal training, exploration of the staff portal, and interview | 4 | 3 | 0 | 1 |
| **Total** | | **9** | **5** | **1** | **3** |

### Summary

- Real sessions completed: 2, both with the accounting area (ages 26 and 60).
- Observations recorded: 9.
- Features valued by the participants: filters, global audit log, client information, client portal, expiration and renewal reminders, and the reliability of tenant and owner information.
- Features requested that do not exist yet: third-party directory, property code linked to contracts and owners, and information about tax thresholds related to the RUT.
- Both participants, with very different ages and seniority, were able to explore the staff portal and understand its value after a short introduction.

## 9. Usability Hypotheses

| ID | Hypothesis | Assessment after P1 | Evidence |
|---|---|---|---|
| H-A | The label "Validación HITL" is difficult to understand. | Not yet evaluated | The validation task was not executed. |
| H-B | Customers have difficulty finding code-based login. | Not yet evaluated | No customer participant yet. |
| H-C | Customers confuse public document submission with Mi Portal. | Not yet evaluated | No customer participant yet. |
| H-D | "Requerimientos" is not an intuitive label for reporting problems. | Not yet evaluated | The request task was not executed. |
| H-E | The expression "85% threshold" is technical terminology. | Not yet evaluated | The validation task was not executed. |
| H-F *(new)* | Users notice that search fields accept NIT as well as company name. | Not supported by P1 | P1 asked whether search by NIT was possible, although the feature already exists (P1-01). |
| H-G *(new)* | Coltebienes personnel perceive Brevetto as useful for compliance, not only for efficiency. | Supported by P2 | P2 linked reliable and timely information to avoiding penalties for both parties (P2-01, P2-02). |

## 10. Identified Improvement Opportunities

### 10.1 Improvements based on real observations

| ID | Improvement | Origin | Type | Priority |
|---|---|---|---|---|
| IMP-01 | Make NIT search more visible: label search fields as "Razón social o NIT" or add a help text under the search box. | P1-01 | Simple interface adjustment (before final delivery) | Medium |
| IMP-02 | Create a third-party directory that shows a client's contact data together with their contracts, documents, and requests. | P1-03 | New user story (Sprint 4) | Medium |
| IMP-03 | Register properties with their own code and relate them to contracts and owners, so the contract number can be validated against the property. | P1-04 | New user story (Sprint 4) | High |
| IMP-04 | Allow exporting the filtered audit history for accounting use. *(Check first whether the audit explorer already supports export.)* | P1-02 | New user story (Sprint 4) | Low |
| IMP-05 | Notify tenants, owners, and Coltebienes about RUT updates and related tax thresholds. *(Confirm the exact need with the accounting area.)* | P2-03 | New user story (Sprint 4) | Medium |

### 10.2 Proposed user stories for a hypothetical Sprint 4

| ID | User story | Origin |
|---|---|---|
| US-S4-01 | **Third-party directory.** As Coltebienes personnel, I want to look up a client or third party and see their contact information, contracts, documents, and requests in one place, so that I can contact them quickly in an urgent situation. | IMP-02 |
| US-S4-02 | **Property code.** As Coltebienes personnel, I want to register each property with its own code and link its contracts and owners to it, so that I can validate that a contract number belongs to the correct property, since one property can have several contracts and one owner several properties. | IMP-03 |
| US-S4-03 | **Audit export.** As accounting personnel, I want to export the filtered audit history, so that I can use it in reconciliations and reports. | IMP-04 |
| US-S4-04 | **RUT and tax threshold alerts.** As accounting personnel, I want tenants, owners, and Coltebienes to be notified when a RUT must be updated or a related tax threshold is reached, so that neither party incurs tax penalties. | IMP-05 |

### 10.3 Improvements proposed before the sessions (pending validation)

The earlier pre-analysis suggested the following improvements. They have not yet been confirmed or rejected with real users and will be checked in the next sessions:

1. Explain the AI confidence percentage and the 85% threshold in plain language.
2. Use a more descriptive label for the human validation section.
3. Make the customer request section ("Requerimientos") easier to identify.
4. Highlight the filing number after a successful document submission.
5. Clarify the difference between the public submission portal and Mi Portal.

## 11. Conclusions

The two real sessions confirm that Coltebienes personnel perceive Brevetto as **a necessary and practical tool**, mainly because the company currently performs these processes without automation. P2 explicitly expressed the wish that the company would adopt it.

Both participants come from the accounting area and valued features beyond document management, especially **filters, the global audit log, client information, and the reliability of tenant and owner information**. This shows that Brevetto is useful for more than one area of the company.

The head accountant highlighted a **compliance value**: reliable and timely commercial, legal, and tax information helps both parties avoid penalties. This matches Coltebienes' top priority in the business case: traceability and compliance.

Participants of very different ages (26 and 60) and seniority understood the staff portal after a short introduction.

The most important gaps found are related to the **relationship between properties, contracts, and owners**, **quick access to a third party's contact information**, and **information about tax thresholds related to the RUT**. They are proposed as user stories for a future sprint.

One problem was found in an existing feature: **search by NIT already works but is not visible enough**. This can be fixed with a simple interface adjustment before the final delivery.

## 12. Limitations

- Two sessions were completed, both with participants from the accounting area.
- The facilitator explained the application before each exploration (20–25 minutes for P1, minimal training for P2), so the explorations were not fully unaided.
- Both sessions were exploratory: task times, errors, assistance, and the numeric satisfaction score were not recorded.
- P2 explored only the staff portal.
- No customer or tenant has participated, so hypotheses H-B and H-C could not be evaluated.
- AI classification was not tested because the environment had no Gemini API key.

Pending activities:

- Sessions with further participants, applying the timed tasks UT-01 to UT-06.
- If possible, a session with a real tenant using the client portal.
- Recording of the 1–5 satisfaction score for each participant.
- Collection of consent and session evidence.

## 13. References

- [Sprint 2 – Usability Testing Protocol](Usability-Testing-Protocol).
- Sprint 3 – Usability Testing Registration Sheet.
- Brevetto source code repository: https://github.com/ESTEBAN557/Brevetto
- Sprint 3 – Product Final Master Document.
