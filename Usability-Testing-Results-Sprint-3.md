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
| Session duration (P1) | About 60 minutes |
| Evaluation type | Real usability evaluation with Coltebienes personnel |
| Number of participants | 1 completed (P1); further sessions pending |
| User profiles | Administrative personnel |
| Evaluation method | Guided exploration with think-aloud, followed by a short interview |
| Test data | Demonstration data (`seed_demo_data`, `seed_client_portal_demo`) and sample PDF files marked "DOCUMENTO DE PRUEBA". No real company or client data was used. |
| AI configuration | No Gemini API key. Uploaded documents go directly to human review. |
| Facilitator | Isabella Bejarano |

**Deviation from the protocol:** the session with P1 was conducted as a guided exploration of both portals instead of the full timed task sequence. As a result, task times, error counts, and the 1–5 satisfaction rating were not recorded for P1. The session provides qualitative findings. Timed tasks will be applied in the following sessions.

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

### P2 – *Pending*

To be completed after the next session.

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

### 5.2 Participant P2

*Pending.*

## 6. AI Classification Results

Not evaluated in the session with P1. The test environment had no Gemini API key, so uploaded documents go directly to human review. AI classification results are documented in the automated test reports.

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

### Qualitative satisfaction

Although no numeric score was recorded, P1's general comment expresses a **clearly positive perception** of the platform. P1 described Brevetto as "very necessary and practical", highlighted the automation of processes the company currently performs manually, and valued the client portal and the expiration and renewal reminders.

## 8. Consolidated Results

| Participant | Session type | Observations | Positive findings | Visibility problems | New needs |
|---|---|---:|---:|---:|---:|
| P1 | Guided exploration and interview | 5 | 2 | 1 | 2 |

### Summary

- Real sessions completed: 1.
- Observations recorded: 5.
- Features valued by the participant: filters, global audit log, client information, client portal, expiration and renewal reminders.
- Features requested that do not exist yet: third-party directory and property code linked to contracts and owners.

## 9. Usability Hypotheses

| ID | Hypothesis | Assessment after P1 | Evidence |
|---|---|---|---|
| H-A | The label "Validación HITL" is difficult to understand. | Not yet evaluated | The validation task was not executed. |
| H-B | Customers have difficulty finding code-based login. | Not yet evaluated | No customer participant yet. |
| H-C | Customers confuse public document submission with Mi Portal. | Not yet evaluated | No customer participant yet. |
| H-D | "Requerimientos" is not an intuitive label for reporting problems. | Not yet evaluated | The request task was not executed. |
| H-E | The expression "85% threshold" is technical terminology. | Not yet evaluated | The validation task was not executed. |
| H-F *(new)* | Users notice that search fields accept NIT as well as company name. | Not supported by P1 | P1 asked whether search by NIT was possible, although the feature already exists (P1-01). |

## 10. Identified Improvement Opportunities

### 10.1 Improvements based on real observations

| ID | Improvement | Origin | Type | Priority |
|---|---|---|---|---|
| IMP-01 | Make NIT search more visible: label search fields as "Razón social o NIT" or add a help text under the search box. | P1-01 | Simple interface adjustment (before final delivery) | Medium |
| IMP-02 | Create a third-party directory that shows a client's contact data together with their contracts, documents, and requests. | P1-03 | New user story (Sprint 4) | Medium |
| IMP-03 | Register properties with their own code and relate them to contracts and owners, so the contract number can be validated against the property. | P1-04 | New user story (Sprint 4) | High |
| IMP-04 | Allow exporting the filtered audit history for accounting use. *(Check first whether the audit explorer already supports export.)* | P1-02 | New user story (Sprint 4) | Low |

### 10.2 Proposed user stories for a hypothetical Sprint 4

| ID | User story | Origin |
|---|---|---|
| US-S4-01 | **Third-party directory.** As Coltebienes personnel, I want to look up a client or third party and see their contact information, contracts, documents, and requests in one place, so that I can contact them quickly in an urgent situation. | IMP-02 |
| US-S4-02 | **Property code.** As Coltebienes personnel, I want to register each property with its own code and link its contracts and owners to it, so that I can validate that a contract number belongs to the correct property, since one property can have several contracts and one owner several properties. | IMP-03 |
| US-S4-03 | **Audit export.** As accounting personnel, I want to export the filtered audit history, so that I can use it in reconciliations and reports. | IMP-04 |

### 10.3 Improvements proposed before the sessions (pending validation)

The earlier pre-analysis suggested the following improvements. They have not yet been confirmed or rejected with real users and will be checked in the next sessions:

1. Explain the AI confidence percentage and the 85% threshold in plain language.
2. Use a more descriptive label for the human validation section.
3. Make the customer request section ("Requerimientos") easier to identify.
4. Highlight the filing number after a successful document submission.
5. Clarify the difference between the public submission portal and Mi Portal.

## 11. Conclusions

The first real session confirms that Coltebienes personnel perceive Brevetto as **a necessary and practical tool**, mainly because the company currently performs these processes without automation.

The participant from the accounting area valued features beyond document management, especially **filters, the global audit log, and client information**, which shows that Brevetto is useful for more than one area of the company.

The most important gaps found are related to the **relationship between properties, contracts, and owners**, and to **quick access to a third party's contact information**. Both are proposed as user stories for a future sprint.

One problem was found in an existing feature: **search by NIT already works but is not visible enough**. This can be fixed with a simple interface adjustment before the final delivery.

## 12. Limitations

- Only one session has been completed so far.
- The facilitator explained the application for 20–25 minutes before the exploration, so P1's exploration was not fully unaided.
- The session with P1 was exploratory: task times, errors, assistance, and the numeric satisfaction score were not recorded.
- No customer or tenant has participated yet, so hypotheses H-B and H-C cannot be evaluated.
- AI classification was not tested in the session because the environment had no Gemini API key.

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

