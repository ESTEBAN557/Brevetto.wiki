# Functional Requirements

The functional requirements of the Brevetto platform are defined based on the current manual document management process and the objective of automating document intake, classification, storage, consultation, and traceability.

## 1. Automatic Document Classification

**FR-01 – Batch Document Scanning**
The system shall allow multiple physical documents to be scanned and processed in a single operation.

**FR-02 – Document Data Extraction**
The system shall extract relevant information from documents using technologies such as OCR, barcodes, QR codes, artificial intelligence, or predefined business rules.

**FR-03 – Contract and Client Identification**
The system shall automatically identify the client or contract associated with each document based on the information extracted from the document.

**FR-04 – Automatic Document Classification**
The system shall classify each document according to its document type and associated client or contract.

**FR-05 – Automatic Document Assignment**
The system shall automatically assign and store each document in the corresponding digital contract file.

**FR-06 – Manual Validation**
The system shall allow an authorized user to review and validate documents when the automatic classification or contract identification cannot be performed with sufficient confidence.

## 2. Digital Contract File Management

**FR-07 – Digital Contract File Creation**
The system shall provide a digital file for each contract containing all documents associated with that contract.

**FR-08 – Document Organization**
The system shall organize documents within each contract file chronologically and by document type.

**FR-09 – Document Storage**
The system shall securely store digital documents and maintain their association with the corresponding contract and client.

**FR-10 – Document Viewing**
The system shall allow authorized users to view documents contained within a contract's digital file.

**FR-11 – Document Download**
The system shall allow authorized users to download documents from the digital contract file.

**FR-12 – Document Printing**
The system shall allow authorized users to print documents from the digital contract file.

## 3. Document Radication

**FR-13 – Automatic Radication Number**
The system shall automatically generate a unique radication number for each document received.

**FR-14 – Radication Registration**
The system shall record the date, time, user, document information, and associated contract or client when a document is radicated.

**FR-15 – Physical Document Radication**
The system shall allow documents received physically to be registered and incorporated into the digital document management process.

**FR-16 – Digital Document Radication**
The system shall allow digitally received documents to be registered and radicated in the system.

## 4. Web-Based Document Submission

**FR-17 – External Document Upload**
The system shall provide a web portal through which authorized external users can upload documents directly to the platform.

**FR-18 – Contract Association During Upload**
The system shall allow external users to associate an uploaded document with the corresponding contract.

**FR-19 – Web Document Validation**
The system shall validate documents submitted through the web portal before incorporating them into the corresponding digital contract file.

## 5. Document Search and Consultation

**FR-20 – Contract Search**
The system shall allow users to search for digital contract files using the contract number.

**FR-21 – Client Search**
The system shall allow users to search for digital contract files using client information.

**FR-22 – Advanced Document Search**
The system shall allow users to search for documents using additional available criteria and metadata.

**FR-23 – Document Filtering**
The system shall allow users to filter documents within a contract file by document type and other relevant criteria.

**FR-24 – Document History Consultation**
The system shall allow authorized users to consult the complete history of a contract file and its associated documents.

## 6. Traceability and Audit

**FR-25 – Document Traceability**
The system shall maintain a record of the actions performed on each document throughout its lifecycle.

**FR-26 – User Activity Registration**
The system shall record which user performed each relevant action on a document.

**FR-27 – Date and Time Registration**
The system shall record the date and time associated with relevant document operations.

**FR-28 – Modification History**
The system shall maintain a history of modifications made to documents and their associated information.

**FR-29 – Document Versioning**
The system shall maintain different versions of a document when the document is modified or replaced.

**FR-30 – Consultation History**
The system shall record relevant document consultation or access events for auditing purposes.

## 7. Process Integration

**FR-31 – End-to-End Document Processing**
The system shall support the complete document management process, from document reception and radication through classification, storage, consultation, and auditing.

**FR-32 – Automated Workflow**
The system shall minimize manual intervention by automatically processing, classifying, associating, and storing documents whenever sufficient information is available.

**FR-33 – Exception Handling**
The system shall identify documents that cannot be automatically classified or associated and send them for manual review.

## Summary

These functional requirements address the main problems identified in the current manual process. The proposed platform will automate document reception, data extraction, classification, contract association, radication, storage, consultation, and auditing.

The system will therefore reduce manual intervention, minimize classification errors, improve document traceability, and ensure that each contract's digital file remains organized, complete, and up to date.

