[← Back to Sprint 1](Sprint-1)

# Product or Service Description

## Purpose

This page describes **Brevetto**, the proposed Intelligent Document Management System for **Coltebienes S.A.**, including its main capabilities and how the solution addresses the organization's current document management challenges.

## Product Overview

**Brevetto** is an **Intelligent Document Management System** designed to automate the ingestion, classification, registration, and filing of documents associated with commercial and warehouse lease contracts.

The solution addresses a document management process that is currently largely manual. Documents are received in physical or digital form, scanned when necessary, manually associated with the corresponding client or contract, added to the appropriate digital file, and physically archived. This process requires significant human intervention and increases the possibility of classification errors.

Brevetto introduces automation and intelligent assistance while maintaining human validation for cases that require review.

---

## Product Features

### 1. Document Registration

Brevetto provides a structured document registration process that assigns a unique registration number to each document.

The registration process provides traceability for documents from the moment they enter the system and supports their subsequent management within the document workflow.

### 2. AI-Assisted Document Extraction and Classification

The system uses **Google Gemini** to analyze document content and assist with:

* Content extraction.
* Document type identification.
* Contract association.
* Classification confidence assessment.

The AI-generated classification is treated as an assisted recommendation rather than an unconditional final decision.

### 3. Human-in-the-Loop Review

Documents that require additional validation can be sent to a manual review process.

The review interface allows users to inspect the document together with the AI-generated suggestions and validate or correct the proposed classification and contract association.

This approach combines automated processing with human validation for ambiguous cases.

### 4. Automated Document Filing

Once a document has been registered and classified, Brevetto supports its filing within the corresponding digital contract record.

The solution is intended to reduce the manual effort required to identify the appropriate contract and organize documents within its electronic file.

Each contract can maintain an electronic record containing its related documents, organized according to the document management process. This supports the project's objective of consolidating documents associated with each contract into a digital file.

### 5. Document Traceability and Audit

Brevetto maintains a traceable history of actions performed on documents.

The audit functionality records relevant document activities, such as:

* Document creation.
* Classification.
* Modifications.
* Views.
* Downloads.

This supports the project's requirement to maintain a history of actions performed on each document.

### 6. Dual Access Portals

Brevetto provides two access experiences:

#### Administrative Portal

The administrative portal supports internal users in activities such as:

* Document ingestion.
* Document classification and validation.
* Digital contract file consultation.
* Document management.
* Audit inspection.

#### Client / Tenant Portal

The external portal allows clients or tenants to interact with the document registration process through a web interface.

Users can validate their contract information and submit documents associated with the corresponding lease contract.

### 7. Digital Document Storage and Consultation

Documents are stored digitally and can be accessed through the document management system.

The solution supports the consultation of contract files and their associated documents, including capabilities such as:

* Document visualization.
* Document download.
* Document printing.
* Filtering by document type.
* Consultation of the document history.

These capabilities are aligned with the project's expected document consultation functionality.

---

## How the Product Solves the Customer Problem

The current document management process requires users to manually receive, scan, identify, classify, file, and archive documents. This dependence on manual intervention consumes operational time and increases the possibility of errors.

The current situation has been identified through the following operational indicators:

| Identified Pain (Current Situation)| How Brevetto Solves It|
| --- | --- |
| **40% of operational time lost** on manual tasks | Automates ingestion, extraction, and classification through AI-assisted processing and automated workflows. |
| **15–22% misclassification rate** | Uses AI-assisted classification with a confidence threshold and Human-in-the-Loop (HITL) review for ambiguous cases. |
| **0% immutable auditability** | Maintains an append-only `AuditLog` ledger that records relevant actions performed on documents. |

Brevetto therefore moves the organization from a predominantly manual document management process toward a more automated, traceable, and centrally managed digital workflow.

---

## Expected Benefits

The implementation of Brevetto is expected to provide the following business benefits:

* **Reduced manual effort** by automating repetitive document management activities.
* **Improved classification accuracy** through AI-assisted document analysis and human validation.
* **Greater traceability** through the registration of document-related activities.
* **Faster document consultation** through centralized digital contract files.
* **Improved document organization** by associating documents with their corresponding contracts and document types.
* **Greater accessibility** through web-based document management capabilities.
* **Better availability of contract information** through centralized and continuously updated digital files.

These benefits support the project's overall objective of reducing operational time, minimizing errors, facilitating information retrieval, and keeping each contract's digital file updated and available.

---

## Related Pages

* [Value Proposition](Value-Proposition)
* [Target Customers](Target-Customers)
* [Business Description](Business-Description)
