[← Back to Sprint 0](Sprint-0)

# UI Prototype

## Purpose

This page presents the interactive user interface prototype designed for the Brevetto platform.

The prototype provides an initial representation of the main interfaces, interactions, and workflows of the system. It is intended to support the visualization of the proposed solution and provide a basis for the initial user acceptance testing.

The prototype represents the proposed interface and does not necessarily reflect the final implementation of the system.

---

## Prototype Overview

The prototype represents the main interfaces involved in the document management workflow.

The current prototype covers the following areas:

- User access.
- Client document management.
- Contract record consultation.
- Document registration and filing.
- Automatic document classification.
- External document submission.
- Client document validation.
- Document traceability and consultation.

The interfaces are divided into two main perspectives:

- **Client perspective:** focused on document submission, consultation, renewal, download, and document validity.
- **Administrative perspective:** focused on contract records, document filing, classification, and client document validation.

---

## Interactive Prototype

The complete interactive prototype is available through the following link:

[Open Brevetto Interactive Prototype](https://github.com/user-attachments/files/30985303/Mockup1_proyecto2.html)

This link points to the HTML mockup stored in the project and allows the proposed interfaces and workflows to be explored interactively.

---

## Prototype Screens

### Login

The login interface provides the entry point to the Brevetto platform.

Users specify the type of user attempting to access the platform. The prototype currently distinguishes between two user types:

- **Administrative User:** responsible for managing and organizing documents and contractual records.
- **Client User:** represents individuals or companies that have a contractual relationship with Coltebienes.

<img width="1347" height="720" alt="image" src="https://github.com/user-attachments/assets/7e873522-13c6-4fcf-b1fa-e57f9f3d7bb6" />

---

### Client Home

The client home page provides an overview of the status of the client's required documents.

The interface allows users to identify:

- Documents that need to be submitted.
- Documents that require renewal.
- Document expiration dates.
- The remaining validity of each document.
- Deadlines associated with required documents.

This interface provides the client with a centralized view of the current status of their documentation and helps them identify which documents require action.

<img width="1361" height="713" alt="image" src="https://github.com/user-attachments/assets/34a1edc9-69e0-4980-b999-ce1fd5e1baba" />

---

### Document View

The document view provides detailed information about a document required from the client.

For each document, the interface displays information such as:

- The user who uploaded the document.
- Upload date.
- Last update.
- Expiration date.
- Remaining days until expiration.

The interface also provides the following actions:

- **Renew Document:** allows the client to submit an updated version when the document is approaching expiration, has expired, or its information has changed.
- **Download Document:** allows the client to download a copy of the document stored in the system.

These functions allow clients to maintain and retrieve their documentation without requiring physical access to the Coltebienes offices.

<img width="1302" height="645" alt="image" src="https://github.com/user-attachments/assets/752a047c-ab08-44fa-92c9-2bd505835a90" />

---

### Administrative Home

The administrative home page provides an overview of the company's active contractual records.

Administrators can review information such as:

- Client or company name.
- Number of required documents.
- Document status.
- Missing documents.
- Other relevant information associated with the contractual record.

The interface also provides a **Create New File** option, which allows administrators to create a new record for an incoming contract and provide the corresponding space within the system.

<img width="1361" height="719" alt="image" src="https://github.com/user-attachments/assets/d35963ce-e849-48e0-8d79-659244c97cf1" />

---

### Contract File View

The contract file view represents the digital record associated with a contract.

At the top of the interface, the prototype displays information such as:

- Client name.
- Contract number.
- Contract type.
- Contract start date.

The digital file consolidates the documents associated with the contract, replacing the previous approach of maintaining the contractual record as a manually assembled PDF.

#### Document History

The left side of the interface presents the document history chronologically.

Documents are organized by month, and each entry displays its reference number and received date.

This allows users to review the history of a contractual record without manually searching through a large PDF document.

#### Document Type Filters

The interface provides filters based on document type.

Examples include:

- Invoices.
- Emails.
- Requests.
- Letters.

These filters allow users to narrow the documents displayed in the contractual record.

#### Document Preview

When a document is selected from the history, a preview is displayed on the right side of the interface.

The prototype includes an **Automatically Classified** indicator to communicate that the system has automatically identified the contractual record associated with the document.

The document preview also includes a filing stamp containing:

- Filing number.
- Registration date.
- Registration time.

The filing stamp represents a digital version of the physical stamp used in the current document management process.

The interface also provides additional actions for:

- Uploading a new document to the contractual record.
- Reviewing the audit history of the document.

The audit history allows authorized users to review relevant actions performed on the document, such as viewing, downloading, or modifying the document.

<img width="1338" height="713" alt="image" src="https://github.com/user-attachments/assets/29ca078c-5bb2-42ad-b8c6-76aa286770a6" />

---

### Document Filing

The document filing interface represents the bulk registration and classification of scanned or digital documents.

The interface supports the submission of multiple documents for processing and classification, with up to **50 documents per batch**.

Users can upload documents through the interface by using the upload function or by dragging and dropping the files.

The documents may originate from scanned physical documents or from documents that were already received digitally.

#### Automatic Processing

The system automatically processes each submitted document using **OCR and AI-assisted document analysis**.

For each processed document, the prototype displays information such as:

- Detected contract.
- Document type.
- Filing number.
- Classification confidence percentage.

The filing number is automatically generated for each document and includes the registration date and time.

#### Classification Confidence

The classification result includes a **Classification Confidence Score** that indicates the system's confidence in the detected classification.

When the system is unable to determine the contract or document type with sufficient confidence, the document is flagged for **Minimal Validation**.

The administrative user can then review the suggested result and confirm or correct the classification instead of performing the entire classification process manually.

This interface represents the transition from a fully manual classification process toward automated document classification with human validation.

<img width="1342" height="707" alt="image" src="https://github.com/user-attachments/assets/849b9ab7-a9da-49ed-a10b-c2e697cca439" />

---

### External Document Portal

The external document portal provides an interface for external users to submit documents directly to the system.

The portal provides a simple interface where the user can:

1. Enter the contract number.
2. Select the document type.
3. Upload the document.
4. Submit the document.

The submitted document is automatically associated with the selected contract.

After the submission, the user receives a confirmation containing the corresponding filing number.

This interface represents the web-based document registration process and reduces the need for an internal employee to receive and manually process documents submitted by external users.

<img width="1340" height="692" alt="image" src="https://github.com/user-attachments/assets/cb1cebf8-ed08-4681-893c-fd76b5543213" />

---

### Client Document Validation

The client document validation interface provides administrators with a view for supervising and managing the document status of a client or tenant company.

The administrator can select a company and review its required legal documents and their current status.

The prototype represents document statuses such as:

- Valid.
- Expiring soon.
- Expired.
- Missing.

Examples of required documentation may include:

- Identification documents.
- RUT / DIAN documentation.
- Chamber of Commerce certificate.
- Insurance policies.
- Other required contractual documentation.

For each document, the administrative user can perform actions such as:

- **Validate**
- **Reject**
- **Request Renewal**

#### Automatic Reminders

The interface also represents automatic reminders associated with document expiration.

Administrators can enable or disable automatic reminders using the corresponding control.

When enabled, the system automatically sends notifications to the client:

- 30 days before expiration.
- 15 days before expiration.
- 7 days before expiration.
- On the expiration date.

A manual reminder can also be sent by an administrator when necessary.

This functionality reduces the need for employees to manually monitor document expiration dates and supports the maintenance of up-to-date client documentation.

<img width="1350" height="664" alt="image" src="https://github.com/user-attachments/assets/714f055b-27e5-4101-8bd8-c59f3933f542" />

---

## Main Interactions

The prototype represents the following main interactions:

| Interaction | Description |
|---|---|
| User Access | Allows users to enter the platform according to their user type. |
| Document Consultation | Allows clients to review the status and information of their documents. |
| Document Renewal | Allows clients to submit an updated version of a document. |
| Document Download | Allows users to retrieve a stored document. |
| Contract File Consultation | Allows administrators to review the digital record associated with a contract. |
| Document Filtering | Allows users to filter documents by document type. |
| Document Filing | Allows administrators to submit and process multiple documents for registration and classification. |
| Automatic Classification | Allows the system to analyze documents and suggest the corresponding contract and document type. |
| Minimal Validation | Allows an authorized user to review and correct classifications when automatic classification does not provide sufficient confidence. |
| External Submission | Allows external users to submit documents through the web portal. |
| Document Validation | Allows administrators to validate, reject, or request renewal of client documents. |
| Automatic Reminders | Allows the system to notify clients about approaching or reached document expiration dates. |
| Audit History | Allows authorized users to review the history of relevant actions associated with documents. |

---

## Prototype Scope

The prototype focuses on the main interactions required to represent the proposed Brevetto document management workflow.

The current scope includes:

- User access.
- Client document management.
- Contractual record consultation.
- Document registration and filing.
- Automatic document classification.
- Human validation of classification results.
- External document submission.
- Client document validation.
- Automatic document expiration reminders.
- Document traceability and audit history.

The prototype is intended for interface and workflow validation. It does not represent the final technical implementation of the system.

Changes to the interface or workflows may be introduced based on the results obtained during prototype validation.

---

## References

- [Sprint 0](Sprint-0)
- [Product Overview](Product-Overview)
- [Functional Requirements](Functional-Requirements)
- [User Story Mapping](User-Story-Mapping)