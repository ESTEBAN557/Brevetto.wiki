[← Back to Sprint 0](Sprint-0)

# Glossary

## Purpose

This glossary defines the business and technical terminology used throughout the project documentation.

The objective is to establish a consistent vocabulary that ensures all stakeholders interpret key concepts in the same way. Every page in this Wiki should use the terminology defined here.

---

## Business Concepts

### Contract

**Category:** Business Entity

**Definition**

A contract is a formal agreement that represents the main business context to which documents managed by the platform are associated.

**Usage in this Project**

Contracts are used as the primary reference for organizing and consolidating the documents that belong to the same contractual relationship.

---

### Client

**Category:** Business Entity

**Definition**

A client is a person or organization associated with a contract and with the documents managed as part of that contractual relationship.

**Usage in this Project**

The client is one of the references used to identify and retrieve the corresponding contract and its associated documents.

---

### Document

**Category:** Business Entity

**Definition**

A document is any physical or digital piece of information managed by the system as part of a business process. Examples include contracts, invoices, official communications, requests, certificates, and supporting documents.

Each document contains metadata that allows it to be identified, classified, stored, retrieved, and traced throughout its lifecycle.

**Usage in this Project**

Documents represent the primary information assets managed by the platform. Each document becomes part of the electronic record associated with the corresponding contract.

---

### Digital Document

**Category:** Business Entity

**Definition**

A digital document is a document that exists in electronic form and can be stored, processed, retrieved, and consulted by the platform.

**Usage in this Project**

Digital documents can be registered in the system and associated with the corresponding contract record. They can also be submitted through the web portal.

---

### Physical Document

**Category:** Business Entity

**Definition**

A physical document is a document received in physical form that can be digitized and incorporated into the electronic record.

**Usage in this Project**

Physical documents are received, scanned, and processed as part of the document registration and classification process.

---

### Electronic Record

**Category:** Business Entity

**Definition**

An electronic record is a digital collection of documents associated with a contract, organized to consolidate the information and history related to that contractual relationship.

**Usage in this Project**

Each contract has an electronic record that consolidates its associated documents. Documents are organized chronologically and by document type.

---

### Document Type

**Category:** Business Concept

**Definition**

A document type is a category used to identify the nature or purpose of a document.

**Usage in this Project**

Document types are used to classify and organize documents within the electronic record associated with a contract.

---

## Document Management

### Document Registration

**Category:** Business Process

**Definition**

Document registration is the process of formally recording a document in the system and assigning the information required to identify and trace it.

**Usage in this Project**

The platform supports the registration of both physical and digital documents. The registration process records information such as the registration number, date, time, and user responsible for the registration.

---

### Registration Number

**Category:** Business Identifier

**Definition**

A registration number is a unique identifier generated for a document when it is registered in the system.

**Usage in this Project**

The registration number provides a reference for identifying a received document and supporting its traceability throughout the document lifecycle.

---

### Document Metadata

**Category:** Business Entity

**Definition**

Document metadata is information associated with a document that describes or identifies it separately from its actual content. Examples include date, sender, document type, contract, and the user who uploaded or registered the document.

**Usage in this Project**

Metadata supports document identification, classification, organization, search, retrieval, and traceability within the platform.

---

### Document Processing

**Category:** Business Process

**Definition**

Document processing is the set of activities performed on a document after it is received or submitted to the system.

**Usage in this Project**

Document processing includes activities such as digitization, information extraction, classification, association with a contract, storage, and registration.

---

### Document Classification

**Category:** Business Process

**Definition**

Document classification is the process of determining the appropriate category or type of a document and identifying the contract to which it belongs.

**Usage in this Project**

The platform uses information extracted from documents to support automatic classification and determine the appropriate contract and document type.

---

### Minimal Validation

**Category:** Business Process

**Definition**

Minimal validation is a brief human review performed when the system cannot automatically determine the correct classification of a document with sufficient confidence.

**Usage in this Project**

Minimal validation allows an authorized user to review and confirm the classification of a document when automatic processing requires human intervention.

---

### Classification Confidence Score

**Category:** Automated Processing

**Definition**

A classification confidence score is a percentage or value that represents how confident the system is in the result of an automatic document classification.

**Usage in this Project**

The classification confidence score supports the decision of whether a document can proceed through automatic processing or requires minimal human validation.

---

### Document Association

**Category:** Business Process

**Definition**

Document association is the process of linking a document to the contract or electronic record to which it belongs.

**Usage in this Project**

The platform uses information identified during document processing to associate each document with the corresponding contract and incorporate it into the appropriate electronic record.

---

### Document Lifecycle

**Category:** Business Process

**Definition**

The document lifecycle represents the sequence of activities and events that occur during the management of a document, from its receipt or submission through its subsequent processing and consultation.

**Usage in this Project**

The platform maintains information about the different actions and events associated with a document throughout its management, supporting its organization and traceability.

---

### Document Submission

**Category:** Business Process

**Definition**

Document submission is the process of sending or uploading a document to the platform for registration and subsequent processing.

**Usage in this Project**

The platform provides a web portal that allows external users to submit documents directly to the system and associate them with the corresponding contract.

---

## Search and Traceability

### Document Search

**Category:** System Functionality

**Definition**

Document search is the functionality that allows users to locate electronic records and their associated documents using defined search criteria.

**Usage in this Project**

Users can search for electronic records using criteria such as contract number, client, or other relevant information.

---

### Document Details

**Category:** System Information

**Definition**

Document details are the information associated with a document that allows users to identify, understand, and manage it within the platform.

**Usage in this Project**

The platform provides access to document information and allows users to view, download, and print documents from the corresponding electronic record.

---

### Audit History

**Category:** Control Mechanism

**Definition**

Audit history is the chronological record of actions and events associated with a document or electronic record.

**Usage in this Project**

The platform maintains an audit history that records relevant actions such as document uploads, modifications, consultations, and other operations performed on the document.

---

### Traceability

**Category:** Control Mechanism

**Definition**

Traceability is the ability to track the history of actions and events associated with a document throughout its lifecycle.

**Usage in this Project**

The platform maintains traceability information such as who registered or uploaded a document, when it was received, modifications performed, consultations, and document versions when applicable.

---

## Security and Access Control

### RBAC (Role-Based Access Control)

**Category:** Security

**Definition**

Role-Based Access Control (RBAC) is an access control model in which permissions and access to system functionality and information are determined according to the user's assigned role.

**Usage in this Project**

RBAC is used to differentiate the permissions and information available to different types of users, such as internal administrators and external users.

---

## Notifications and Monitoring

### Automatic Reminder

**Category:** System Functionality

**Definition**

An automatic reminder is a notification generated by the system without manual intervention when a relevant event or condition requires the user's attention.

**Usage in this Project**

Automatic reminders are used to notify users about documents that require attention, such as documents approaching or reaching their expiration date.

---

## Document Processing Technologies

### OCR (Optical Character Recognition)

**Category:** Technology

**Definition**

Optical Character Recognition (OCR) is a technology that converts text contained in scanned images or digital documents into machine-readable data.

**Usage in this Project**

OCR is used during document processing to extract relevant information that supports automatic document identification, classification, and indexing.

---

### Artificial Intelligence

**Category:** Technology

**Definition**

Artificial Intelligence (AI) refers to computational techniques that enable software systems to perform tasks that normally require human analysis or decision-making.

**Usage in this Project**

AI is one of the mechanisms that can support the automatic identification and classification of documents according to the information contained in them.

---

### Barcode

**Category:** Identification Technology

**Definition**

A barcode is a machine-readable representation of information that can be scanned and interpreted by a software system.

**Usage in this Project**

Barcodes can be used as an identification mechanism to extract information that helps determine the client or contract associated with a document.

---

### QR Code

**Category:** Identification Technology

**Definition**

A QR code is a two-dimensional machine-readable code that can store information and be interpreted using an appropriate scanning mechanism.

**Usage in this Project**

QR codes can be used as an identification mechanism to obtain information that supports the association of a document with the corresponding client or contract.