[← Back to Sprint 0](Sprint-0)

# User Interaction Flows

## Purpose

This page describes the main interaction flows between Brevetto and its primary users.

The flows represent the main user interactions identified for document registration, automatic classification, document management, renewal, and external document submission.

---

## Flow 1 — Administrative Staff Processes a New Document


```mermaid
flowchart TD

    A1([Login as Coltebienes]) --> A2[Document Records Dashboard]
    A2 --> A3[Register Documents<br/>Batch Upload]
    A3 --> A4{Automatic Classification}
    A4 -->|High confidence| A6[Document Registered<br/>and Associated with Electronic Record]
    A4 -->|Low confidence| A5[Minimal Validation]
    A5 --> A7{Classification Result}
    A7 -->|Confirm| A6
    A7 -->|Assign Manually| A8[Manual Contract Assignment]
    A8 --> A6
    A4 -->|No Match| A8
```

### Description

The tenant company logs into the external web portal and views the status of its documents.

Documents can be identified according to their current status, including valid, approaching expiration, or expired.

The user can select a specific document to view its details.

From the document details, the user can download the document or upload a new document when renewal is required.

A renewed document remains pending validation by Coltebienes administrative staff.

---

## Flow 2 — Tenant Company Consults and Renews a Document


```mermaid
flowchart TD

    B1([Login as Tenant Company]) --> B2[Portal Home]
    B2 --> B3[View Document Status]
    B3 --> B4[Select Document]
    B4 --> B5[View Document Details]
    B5 --> B6{Action}
    B6 -->|Renew| B7[Upload New Document]
    B6 -->|Download| B8[Download Document]
    B7 --> B9[Document Pending<br/>Coltebienes Validation]
```

### Description

The tenant company logs into the external web portal and views the status of its documents.

Documents can be identified according to their current status, including valid, approaching expiration, or expired.

The user can select a specific document to view its details.

From the document details, the user can download the document or upload a new document when renewal is required.

A renewed document remains pending validation by Coltebienes administrative staff.

---

## Flow 3 — Third Party Submits a Document through the External Portal


```mermaid
flowchart TD

    C1([Access External Portal]) --> C2[Enter Contract Number]
    C2 --> C3[Select Document Type]
    C3 --> C4[Upload Document]
    C4 --> C5[Submit Document]
    C5 --> C6[Receive Registration Number<br/>Confirmation]
```

### Description

A third party accesses the external document submission portal to submit a document associated with a contract.

The user enters the contract number, selects the document type, and uploads the corresponding file.

After the document is submitted, the system generates a registration number as confirmation of the submission.

---

Flow Relationships

The three flows represent complementary interactions within the Brevetto document management process.


```mermaid
flowchart LR

    F3["Flow 3<br/>External Document Submission"]
    F1["Flow 1<br/>Administrative Document Processing"]
    F2["Flow 2<br/>Tenant Document Management"]
    F3 -->|"Submitted document enters<br/>the document management process"| F1
    F2 -->|"Renewed document requires<br/>administrative validation"| F1
```

These relationships show how documents submitted through external interactions can enter the administrative document processing workflow.

They also show how documents renewed by tenant companies can require subsequent validation by Coltebienes administrative staff.

---

## Interaction Summary

| Flow | Primary Actor | Main Interaction | Result |
|---|---|---|---|
| Flow 1 | Coltebienes Administrative Staff | Register, classify, validate, and associate documents | Document becomes part of the corresponding electronic record |
| Flow 2 | Tenant Companies | Consult, download, and renew documents | Renewed document is submitted for Coltebienes validation |
| Flow 3 | External Users / Third Parties | Submit a document through the external portal | Document receives a registration number as confirmation |