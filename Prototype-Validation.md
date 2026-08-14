[← Back to Sprint 0](Sprint-0)

# Prototype Validation

## Purpose

This page documents the initial validation of the Brevetto interactive prototype.

The purpose of the validation was to verify that the proposed interfaces, navigation, and main user interactions are understandable and aligned with the expected document management workflow.

The validation covers the main interactions available in the prototype from the client, administrative, and external user perspectives.

---

## Validation Session

### Session Information

| Field | Value |
|---|---|
| Date | 12/08/2026 |
| Participants | Brevetto project team and project stakeholders |
| Prototype Version | Initial interactive prototype |
| Validation Method | Interactive prototype testing |
| Result | Accepted with changes |

---

## Test Cases

The following test cases were defined to validate the main interactions represented in the prototype.

---

### TC-001 — User Login

**Objective:**  
Validate that users can access the platform according to their user type.

**Initial Condition:**  
The user is on the Brevetto login interface.

**Steps:**

1. Open the login interface.
2. Select the appropriate user type.
3. Continue to the corresponding platform interface.

**Expected Result:**  
The prototype allows the user to access the corresponding client or administrative interface according to the selected user type.

**Observed Result:**  
The login interaction correctly represents the two available user perspectives: Administrative User and Client User.

During validation, the **"¿No tienes cuenta? Regístrate aquí"** option was identified as unnecessary because the current prototype does not define a self-registration process for users.

The registration option was therefore removed from the login interface.

**Status:**  
Passed

---

### TC-002 — Client Home Document Overview

**Objective:**  
Validate that a client can review the status of their required documentation.

**Initial Condition:**  
The user has accessed the client interface.

**Steps:**

1. Access the client home page.
2. Review the list of required documents.
3. Review document status, expiration dates, and remaining validity.

**Expected Result:**  
The client can identify which documents are required, which documents need renewal, and which documents are approaching or have reached expiration.

**Observed Result:**  
The client home page provides a centralized overview of the required documentation and its current status.

**Status:**  
Passed

---

### TC-003 — Client Document Consultation

**Objective:**  
Validate that a client can view the details of a required document.

**Initial Condition:**  
The client is viewing the list of required documents.

**Steps:**

1. Select a document.
2. Open the document details.
3. Review the available document information.

**Expected Result:**  
The interface displays information such as the uploader, upload date, last update, expiration date, and remaining days until expiration.

**Observed Result:**  
The document view displays the expected document information.

**Status:**  
Passed

---

### TC-004 — Document Renewal

**Objective:**  
Validate that a client can initiate the renewal of a document.

**Initial Condition:**  
The client is viewing a document that requires renewal or updating.

**Steps:**

1. Open the document details.
2. Select **Renew Document**.
3. Initiate the submission of the updated document.

**Expected Result:**  
The interface provides an action that allows the client to submit an updated version of the document.

**Observed Result:**  
The **Renew Document** action is available and represents the expected document renewal interaction.

**Status:**  
Passed

---

### TC-005 — Document Download

**Objective:**  
Validate that a client can retrieve a stored copy of a document.

**Initial Condition:**  
The client is viewing the details of a stored document.

**Steps:**

1. Open the document details.
2. Select **Download Document**.
3. Initiate the document download.

**Expected Result:**  
The interface provides the user with an option to retrieve a copy of the stored document.

**Observed Result:**  
The **Download Document** action is available in the document view.

**Status:**  
Passed

---

### TC-006 — Administrative Home Consultation

**Objective:**  
Validate that an administrator can review the active contractual records managed by the company.

**Initial Condition:**  
The administrative user has accessed the administrative interface.

**Steps:**

1. Open the administrative home page.
2. Review the list of active contractual records.
3. Review client information, document status, and missing documentation.

**Expected Result:**  
The administrator can obtain an overview of the active contractual records and their document status.

**Observed Result:**  
The administrative home page provides the expected overview of client companies, required documents, document status, and missing documents.

**Status:**  
Passed

---

### TC-007 — Create New File

**Objective:**  
Validate that an administrator can initiate the creation of a new contractual record.

**Initial Condition:**  
The administrator is on the administrative home page.

**Steps:**

1. Select **Create New File**.
2. Initiate the creation of a new record.
3. Review the new contractual record interface.

**Expected Result:**  
The prototype provides an interaction for creating a new record associated with an incoming contract.

**Observed Result:**  
The **Create New File** option is available in the administrative interface.

**Status:**  
Passed

---

### TC-008 — Contract File Consultation

**Objective:**  
Validate that an administrator can consult the digital record associated with a contract.

**Initial Condition:**  
The administrator has access to the list of contractual records.

**Steps:**

1. Select a contractual record.
2. Open the contract file.
3. Review the contract information and associated documents.

**Expected Result:**  
The interface displays the client name, contract number, contract type, start date, and associated document history.

**Observed Result:**  
The contract file view provides the expected contract information and document history.

**Status:**  
Passed

---

### TC-009 — Document History Consultation

**Objective:**  
Validate that users can review the chronological history of documents associated with a contract.

**Initial Condition:**  
The user is viewing a contract file.

**Steps:**

1. Review the document history.
2. Navigate through the documents organized by month.
3. Select a document from the history.

**Expected Result:**  
Documents are presented chronologically with their reference numbers and received dates.

**Observed Result:**  
The prototype displays the document history chronologically and allows individual documents to be selected.

**Status:**  
Passed

---

### TC-010 — Document Type Filtering

**Objective:**  
Validate that users can filter the documents within a contractual record by document type.

**Initial Condition:**  
The user is viewing a contract file containing multiple document types.

**Steps:**

1. Open the document type filters.
2. Select a document type.
3. Review the resulting document list.

**Expected Result:**  
The interface displays only the documents corresponding to the selected document type.

**Observed Result:**  
The prototype provides document type filters for categories such as invoices, emails, requests, and letters.

**Status:**  
Passed

---

### TC-011 — Document Preview and Automatic Classification

**Objective:**  
Validate that a user can preview a document and identify that it was automatically classified.

**Initial Condition:**  
The user is viewing the document history of a contract file.

**Steps:**

1. Select a document from the history.
2. Review the document preview.
3. Review the classification indicator and filing information.

**Expected Result:**  
The document preview displays the document and indicates that the system automatically classified it. The filing stamp displays the filing number, date, and time.

**Observed Result:**  
The prototype provides the document preview, **Automatically Classified** indicator, and filing stamp.

**Status:**  
Passed

---

### TC-012 — Upload Document to Contract File

**Objective:**  
Validate that an administrator can initiate the upload of a new document directly from a contract file.

**Initial Condition:**  
The administrator is viewing a contract file.

**Steps:**

1. Open the contract file.
2. Select the option to upload a new document.
3. Initiate the document upload.

**Expected Result:**  
The interface provides an option to upload a new document directly to the contractual record.

**Observed Result:**  
The upload interaction is available from the contract file view.

**Status:**  
Passed

---

### TC-013 — Audit History Consultation

**Objective:**  
Validate that users can access the audit history associated with a document.

**Initial Condition:**  
The user is viewing a document within a contract file.

**Steps:**

1. Select the document.
2. Open the audit history.
3. Review the available historical actions.

**Expected Result:**  
The interface provides access to the document's audit history, including relevant actions such as viewing, downloading, or modifying the document.

**Observed Result:**  
The prototype provides an audit history interaction associated with the document.

**Status:**  
Passed

---

### TC-014 — Bulk Document Filing

**Objective:**  
Validate that an administrator can submit multiple documents for registration and classification.

**Initial Condition:**  
The administrator is on the document filing interface.

**Steps:**

1. Open the Document Filing interface.
2. Upload or drag and drop a batch of documents.
3. Review the documents submitted for processing.

**Expected Result:**  
The interface allows multiple scanned or digital documents to be submitted in a single batch.

**Observed Result:**  
The prototype represents the bulk document filing process and supports the submission of multiple documents.

**Status:**  
Passed

---

### TC-015 — Automatic Document Classification

**Objective:**  
Validate that the document filing interface represents automatic document classification.

**Initial Condition:**  
Documents have been submitted through the Document Filing interface.

**Steps:**

1. Submit a batch of documents.
2. Review the processing results.
3. Review the detected contract, document type, filing number, and confidence percentage.

**Expected Result:**  
The prototype displays the information generated by the automatic classification process.

**Observed Result:**  
The prototype displays the detected contract, document type, filing number, and classification confidence.

**Status:**  
Passed

---

### TC-016 — Classification Confidence and Minimal Validation

**Objective:**  
Validate the interaction for documents that cannot be classified with sufficient confidence.

**Initial Condition:**  
A document has been processed by the automatic classification process.

**Steps:**

1. Review the classification confidence.
2. Identify documents requiring additional review.
3. Open the document for minimal manual validation.
4. Confirm or correct the suggested classification.

**Expected Result:**  
Documents with insufficient classification confidence are identified for manual review, allowing an authorized user to confirm or correct the suggested result.

**Observed Result:**  
The prototype represents classification confidence and the minimal validation process for uncertain results.

**Status:**  
Passed

---

### TC-017 — External Document Submission

**Objective:**  
Validate that an external user can submit a document through the external portal.

**Initial Condition:**  
The external user is on the external document portal.

**Steps:**

1. Enter the contract number.
2. Select the document type.
3. Upload the document.
4. Submit the document.

**Expected Result:**  
The document is associated with the selected contract and the user receives a confirmation containing the corresponding filing number.

**Observed Result:**  
The external portal represents the complete document submission process and filing confirmation.

**Status:**  
Passed

---

### TC-018 — Client Document Validation

**Objective:**  
Validate that an administrator can review and manage the status of client documentation.

**Initial Condition:**  
The administrator is viewing the client document validation interface.

**Steps:**

1. Select a client or tenant company.
2. Review the required documents and their status.
3. Select an available document action.

**Expected Result:**  
The administrator can identify document statuses such as valid, expiring soon, expired, or missing, and can perform actions such as Validate, Reject, or Request Renewal.

**Observed Result:**  
The prototype provides the expected document statuses and administrative actions.

**Status:**  
Passed

---

### TC-019 — Automatic Document Reminders

**Objective:**  
Validate the configuration and representation of automatic reminders for expiring documents.

**Initial Condition:**  
The administrator is viewing the client document validation interface.

**Steps:**

1. Review the automatic reminder control.
2. Enable or disable automatic reminders.
3. Review the configured reminder schedule.
4. Review the option to send a manual reminder.

**Expected Result:**  
The interface allows administrators to enable or disable automatic reminders. The reminder schedule represents notifications 30, 15, and 7 days before expiration and on the expiration date. A manual reminder can also be sent when necessary.

**Observed Result:**  
The prototype represents the automatic reminder configuration and manual reminder interaction.

**Status:**  
Passed

---

## User Feedback

The validation of the prototype confirmed that the main interfaces and workflows were understandable and aligned with the proposed document management process.

The following observations were identified:

- The separation between administrative and client interfaces provides a clear distinction between internal document management and external document submission.
- The client interface provides a clear overview of required documents and their expiration status.
- The digital contract file provides a more organized alternative to the previous manually assembled PDF record.
- Document type filters facilitate the consultation of specific documents within a contractual record.
- The automatic classification interface clearly represents the transition from manual classification to AI-assisted classification.
- The classification confidence indicator helps identify documents that require additional human validation.
- The external portal provides a direct mechanism for submitting documents without requiring internal staff to receive them manually.
- The client validation interface centralizes document status management and renewal actions.
- Automatic reminders reduce the need for administrators to manually monitor document expiration dates.
- The login interface initially included a self-registration option that was not supported by the defined user access model. The **"¿No tienes cuenta? Regístrate aquí"** option was therefore removed.

---

## Design Acceptance

### User Acceptance

**Status:** Accepted with changes

The proposed interface and main interactions were accepted after applying the changes identified during prototype validation.

The prototype was considered sufficient to represent the main document management processes required for the initial scope.

### Required Changes

The following change was identified during validation:

- Remove the **"¿No tienes cuenta? Regístrate aquí"** option from the login interface because the current prototype does not define a self-registration workflow.

The change was applied to maintain consistency between the login interface, defined user roles, and current prototype scope.

> No additional blocking changes were identified during the initial validation session.

---

## Validation Results

| Test Case | Result | Observation |
|---|---|---|
| TC-001 | Passed | User access and user type selection are represented. The unnecessary self-registration option was identified and removed. |
| TC-002 | Passed | Client document status and expiration information are displayed. |
| TC-003 | Passed | Document details are available for consultation. |
| TC-004 | Passed | Document renewal interaction is available. |
| TC-005 | Passed | Document download interaction is available. |
| TC-006 | Passed | Administrative contractual overview is represented. |
| TC-007 | Passed | New contractual record creation is represented. |
| TC-008 | Passed | Contract file information and associated documents are available. |
| TC-009 | Passed | Document history is organized chronologically. |
| TC-010 | Passed | Documents can be filtered by document type. |
| TC-011 | Passed | Document preview, automatic classification indicator, and filing information are represented. |
| TC-012 | Passed | New document upload from a contract file is represented. |
| TC-013 | Passed | Audit history consultation is represented. |
| TC-014 | Passed | Bulk document filing is represented. |
| TC-015 | Passed | Automatic classification results are represented. |
| TC-016 | Passed | Classification confidence and minimal validation are represented. |
| TC-017 | Passed | External document submission and filing confirmation are represented. |
| TC-018 | Passed | Client document validation and status management are represented. |
| TC-019 | Passed | Automatic and manual document reminders are represented. |

---

## Validation Coverage

The validation covers the main interactions represented in the prototype:

| Area | Covered |
|---|---|
| User Access | Yes |
| Client Home | Yes |
| Document Consultation | Yes |
| Document Renewal | Yes |
| Document Download | Yes |
| Administrative Home | Yes |
| New Contract File Creation | Yes |
| Contract File Consultation | Yes |
| Document History | Yes |
| Document Type Filtering | Yes |
| Document Preview | Yes |
| Automatic Classification | Yes |
| Classification Confidence | Yes |
| Minimal Validation | Yes |
| Document Filing | Yes |
| External Document Submission | Yes |
| Client Document Validation | Yes |
| Automatic Reminders | Yes |
| Audit History | Yes |

---

## Conclusion

The prototype validation covered the main interactions and workflows represented in the Brevetto interactive prototype.

The validation confirmed that the prototype provides a coherent representation of:

- User access.
- Client document management.
- Contractual record consultation.
- Document registration and filing.
- Automatic document classification.
- Classification confidence and human validation.
- External document submission.
- Client document validation.
- Automatic document expiration reminders.
- Document traceability and audit history.

One adjustment was identified and applied during validation: the removal of the self-registration option from the login interface, as this interaction is not part of the current Brevetto user access model.

Based on the validation results and the applied adjustment, the prototype was **accepted with changes for the current Sprint 0 scope**.

The validated prototype provides the initial interface and workflow reference for the subsequent implementation and development activities.