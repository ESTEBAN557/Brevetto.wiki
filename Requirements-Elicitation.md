[← Back to Sprint 0](Sprint-0)

# Requirements Elicitation

## Purpose

The requirements for the Brevetto platform were identified by analyzing the current document management process and the needs of the people responsible for receiving, classifying, registering, storing, and consulting contract documentation.

The elicitation process focused on identifying the main problems in the current manual workflow and translating them into functional needs for the proposed platform.

---

## Elicitation Methods

### 1. Current Process Analysis

The current document management workflow was analyzed from the moment a document is received until it is incorporated into the corresponding electronic record.

The analysis identified the following main activities:

1. Reception of physical documents and digital information.
2. Printing of relevant emails and digital communications when necessary.
3. Scanning of physical documents.
4. Manual identification of the corresponding client or contract.
5. Classification of the document.
6. Addition of the document to the corresponding electronic record.
7. Physical archiving of the original document.
8. Consultation of documents when required.

This analysis revealed that several activities depend heavily on manual intervention and may generate delays, repetitive work, and classification errors.

---

### 2. Stakeholder and User Identification

The requirements analysis considered the users and stakeholders involved in the document management process.

The main groups identified are:

* **Coltebienes Administrative Staff:** Responsible for receiving, registering, scanning, classifying, organizing, and consulting documents associated with contracts.
* **Tenant Companies:** External users responsible for submitting and maintaining the documentation required for their contractual relationship.
* **Regulatory Entities and Third Parties:** External stakeholders whose requests, communications, or documents may become part of an electronic record but who do not directly interact with the Brevetto platform.

These groups provide the basis for defining the system's main interaction flows and functional requirements.

---

### 3. Problem Identification

The analysis of the current process identified the following main problems:

* High dependence on manual document classification.
* Time consumed identifying the correct contract or client.
* Possibility of assigning documents to the wrong contract.
* Repetitive scanning and filing activities.
* Difficulty quickly locating specific documents.
* Limited automation in document reception and registration.
* Need to maintain both physical and digital records.
* Difficulty maintaining complete traceability of document operations.

These problems were used to determine the main functional capabilities required by the proposed solution.

---

### 4. User Needs

Based on the process and stakeholder analysis, the following main needs were identified:

* Automate the classification of documents.
* Identify the contract or client associated with a document.
* Reduce manual intervention in document processing.
* Maintain an organized electronic record for every contract.
* Generate a unique registration number for received documents.
* Allow documents to be submitted through a web portal.
* Search and retrieve documents efficiently.
* Maintain a history of relevant document operations.
* Reduce classification errors and processing time.
* Keep contract documentation complete and up to date.
* Allow users to identify documents that are approaching expiration or have expired.
* Allow external users to renew required documentation through the web portal.

---

### 5. Requirement Validation

The identified requirements were validated by comparing them against the current document management process, identified user needs, product definition, and expected system behavior.

A requirement was considered relevant when it contributed directly to at least one of the following objectives:

* Reducing manual work.
* Reducing document classification errors.
* Improving document retrieval.
* Improving document traceability.
* Automating document reception and processing.
* Maintaining an updated electronic record.
* Supporting document submission and renewal through the web portal.

The resulting requirements were organized into the following functional areas:

* Document processing and classification.
* Electronic record management.
* Document registration.
* Web-based document submission.
* Document search and consultation.
* Document status and renewal.
* Traceability and audit.
* Access control.
* Automated processing and exception handling.

---

## Requirements Derivation

The requirements were derived by translating the problems and needs identified during the analysis into system capabilities.

| Identified Problem or Need | Resulting Functional Capability |
|---|---|
| Manual document classification | Automatic Document Classification |
| Difficulty identifying the correct contract or client | Contract and Client Identification |
| Repetitive document filing | Automatic Document Association |
| Manual registration of received documents | Registration Number Generation |
| Difficulty maintaining organized contract documentation | Electronic Record Management |
| Difficulty locating documents | Document Search and Consultation |
| Need to submit documents remotely | Web-Based Document Submission |
| Documents approaching expiration | Document Status and Renewal |
| Need to know who performed an action | User Activity Registration |
| Difficulty reconstructing document history | Traceability and Audit |
| Documents that cannot be automatically classified | Minimal Validation and Manual Review |
| Different access needs for internal and external users | Role-Based Access Control |

---

## Elicitation Result

The requirements elicitation process resulted in a set of functional requirements that describe the expected behavior of the Brevetto platform.

The resulting requirements provide the functional basis for the user stories, product backlog, user interaction flows, and subsequent system design.

They ensure that the proposed solution addresses the main limitations identified in the current manual document management process while supporting automated processing, organized electronic records, remote document submission, document consultation, and traceability.

---

## Evidence

The requirements elicitation process is supported by the project analysis and documentation used to define the Brevetto solution.

The following evidence is included as part of the Sprint 0 requirements analysis:

![Requirements Elicitation Evidence](https://github.com/user-attachments/assets/d42391e8-1e57-470d-8b0b-d97ef33a009a)

<img width="1600" height="865" alt="0cd352a4-2059-4853-8bb0-bc6200de2186" src="https://github.com/user-attachments/assets/d42391e8-1e57-470d-8b0b-d97ef33a009a" />

