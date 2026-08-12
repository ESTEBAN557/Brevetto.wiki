[← Back to Sprint 0](Sprint-0)

# Project Overview

## Purpose

Brevetto is an AI-powered document Processing platform designed to modernize and automate the management of contract-related documentation.

The purpose of this project is to develop a document management platform for Coltebienes that automates the receipt, classification, filing, and consultation of documents associated with warehouse and commercial property lease agreements, reducing the reliance on manual processes currently carried out by administrative staff.


---

## Business Context

Coltebienes is a company specialized in the leasing and sale of warehouses and commercial properties. As part of its operations, each lease agreement requires the management of a considerable volume of legal and administrative documentation — both from the company and its tenants — which must be kept organized, up to date, and readily available for consultation and auditing at any time. This document management process is critical for ensuring legal compliance with the contracts and maintaining an effective operational relationship with each client.

## Business Problem

Currently, all documents related to a contract are managed manually: physical documents and emails are received, emails are printed, documents are scanned, and a person manually identifies which contract or client each document belongs to before adding it to the corresponding digital file.

This process:

* Depends entirely on human intervention at every step.
* Requires operational time that could otherwise be dedicated to other tasks.
* Increases the possibility of classification errors, creating the risk of a document being assigned to the wrong contract or getting lost.
* Does not provide clients (tenant companies) with direct visibility into the status of their legal documents or their expiration dates.

These limitations directly impact productivity, information quality, and operational efficiency.

---

## Current Process

The existing workflow follows a fully manual document management process.
```mermaid
flowchart TD
    A[Physical documents or emails are received] --> B[Documents are scanned]
    B --> C[Person manually identifies the contract or client]
    C --> D[Corresponding folder is opened]
    D --> E[Document is added to the contract PDF or digital file]
    E --> F[Physical document is archived]
```
The process depends entirely on human intervention for document identification, classification, and organization.

```mermaid
flowchart TD
    A[Documents or emails are received] --> B{Relevant information?}
    B -->|Yes - Email| C[Email is printed]
    B -->|Physical document| D[Document is scanned]
    C --> D
    D --> E[Manual identification of contract or client]
    E --> F[Open corresponding folder]
    F --> G[Add document to digital contract file]
    G --> H[Archive physical document]
```


The process depends entirely on human intervention for document identification, classification, and organization.




## Proposed Solution

Brevetto introduces an intelligent document management platform capable of automating the most critical stages of document processing.

The platform will centralize contract-related documentation into electronic records while providing automated document classification, digital registration, traceability, and efficient document retrieval.

The proposed solution includes capabilities such as:

- Automatic document classification.
- Electronic contract record management.
- Document registration with unique tracking numbers.
- Web-based document submission.
- Advanced document search and retrieval.
- Complete document audit trail.
- Version management when applicable.

The objective is to minimize manual intervention while maintaining human validation only when necessary.

A document management platform with two differentiated interfaces based on the type of user:

* **Administrative Portal (Coltebienes):** allows users to submit documents in batches with automatic classification (OCR/AI), access and manage files by contract, validate documents uploaded by clients, and review the audit history.
* **Client Portal (Tenant Company):** allows each tenant to check the status of their required legal documents, upload or renew them, and receive automatic reminders before they expire.

The system automatically classifies each incoming document, generates a filing number with the date, time, and user information, and stores it in the corresponding digital file. This minimizes manual intervention, limiting it to cases where the automatic classification does not have a sufficient confidence level.



## Project Objectives

The primary objectives of Brevetto are:

1. Automate the classification and filing of incoming documents, both physical and digital.
2. Consolidate the documents associated with each contract into a digital file, organized chronologically and by document type.
3. Enable an external portal for third parties to submit documents directly, without relying on internal staff.
4. Allow users to view, download, print, and filter documents within each file.
5. Maintain complete traceability and audit records of all actions performed on each document.
6. Automatically notify clients about documents that are approaching their expiration date or have already expired.


## Expected Benefits

The implementation of Brevetto is expected to provide the following benefits:

## Objectives and Expected Benefits

| # | Objective | Expected Benefit |
|---|-----------|------------------|
| 1 | Automate the classification and filing of incoming documents, both physical and digital. | Reduced operational time by eliminating manual document classification and filing. |
| 2 | Consolidate the documents associated with each contract into a digital file, organized chronologically and by document type. | Always up-to-date files, readily available for immediate access and consultation. |
| 3 | Enable an external portal for third parties to submit documents directly, without relying on internal staff. | Client self-service, reducing the need for clients to contact Coltebienes. |
| 4 | Allow users to view, download, print, and filter documents within each file. | Faster and easier access to contract documentation. |
| 5 | Maintain complete traceability and audit records of all actions performed on each document. | Traceability and legal support through a complete record of who performed each action, what was done, and when. |
| 6 | Automatically notify clients about documents that are approaching their expiration date or have already expired. | Proactive compliance through automatic expiration reminders. |

## Project Scope

The initial scope of the project focuses on developing an intelligent document management platform capable of:

- Receiving physical and digital documents.
- Automatically identifying the associated contract or client whenever possible.
- Registering every received document.
- Organizing documents within electronic contract records.
- Allowing external users to submit documents through a web portal.
- Providing document consultation and retrieval features.
- Recording complete audit information for every document operation.

The project does not seek to eliminate human supervision entirely but to significantly reduce repetitive manual tasks through intelligent automation.


## Success Criteria

The project will be considered successful if it achieves the following outcomes:

1. Measurable reduction in the average time between receiving a document and making it available in the digital file.
2. High percentage of documents classified automatically without the need for manual correction.
3. Zero loss or misplacement of documents throughout the digital workflow.
4. Active adoption of the external portal by third parties/clients for document submission.
5. Reduction in requests for expired documents thanks to automatic reminders.


## Related Pages

This page serves as the foundation for the following documentation:

- Problem Statement
- Stakeholders
- Target Audience
- Requirements Elicitation
- Functional Requirements
- Domain Model
- System Architecture
- MVP Scope

---

## References

- Sprint 0 – Product Definition
- Client meetings and project agreements
- Business process analysis