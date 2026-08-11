# Login page
<img width="1347" height="720" alt="image" src="https://github.com/user-attachments/assets/7e873522-13c6-4fcf-b1fa-e57f9f3d7bb6" />

In the login section, users are asked to specify what type of user is trying to access the platform. At the moment, we have two types of users: the **administrative user**, who is responsible for managing and organizing all the documents, and the **client user**, which refers to the individuals or companies that have a lease agreement with the company.


# Custome home page
<img width="1361" height="713" alt="image" src="https://github.com/user-attachments/assets/34a1edc9-69e0-4980-b999-ce1fd5e1baba" />

On the client’s home page, users have a clear overview of the validity of their legal documents. They can see which documents they need to upload and which ones require regular renewal based on their expiration dates.

The interface makes it easy for users to understand what type of document they need to provide. It also gives them a clear view of the deadlines for submitting the required documents, as well as the validity and expiration dates of each document.


# Documents page
<img width="1302" height="645" alt="image" src="https://github.com/user-attachments/assets/752a047c-ab08-44fa-92c9-2bd505835a90" />

Here, we are inside a document that is required from the client. In this example, we are looking at an ID document. We also have some additional information, such as who uploaded the document, the upload date, the last update, the expiration date, and the number of days remaining until the document expires.

At the bottom, we have the **“Renew Document”** section. This option can be used when the document is about to expire and needs to be renewed, or when some information has changed and the client needs to update the document.
The second option, **“Download Document,”** was designed so that if the user loses the original document they uploaded, they can easily download a copy directly from the database.



# Company home page
<img width="1361" height="719" alt="image" src="https://github.com/user-attachments/assets/d35963ce-e849-48e0-8d79-659244c97cf1" />

On the administrative side, the home page provides a general overview of the company’s active contracts. Administrators can quickly see important information, such as the number of documents required for each company, the company’s name, the status of the documents, which documents are still missing, and other relevant information.

We also have the option to **“Create a New File,”** which allows administrators to easily and quickly create a new record for an incoming contract and make space for the new contract within the system.

# File View
<img width="1338" height="713" alt="image" src="https://github.com/user-attachments/assets/29ca078c-5bb2-42ad-b8c6-76aa286770a6" />

“This is the view of an individual file — in this case, the **Aguas del Oriente** contract. At the top, we can see the client’s name, the contract number, the type of contract, and the date from which it has been active. This is the **digital folder** that replaces the PDF file that used to be created manually.

On the left, we have the complete history of the file, organized chronologically by month — August, July, and so on going back in time. Each document shows its reference number and the exact date when it was received. This directly solves the problem we identified at the beginning: users no longer have to open a huge PDF and search through it page by page.

**About the document type filters:**

At the top of the timeline, we added filters by document type — invoices, emails, requests, letters, and so on. If someone only needs to see the invoices related to this contract, they don’t have to go through the entire history; they can simply apply the corresponding filter.

**About the document viewer on the right:**

When we click on any document in the timeline, a preview opens on the right. At the top, we can see the **“Automatically Classified”** label. This is important because it shows the user that the system automatically identified which contract the document belongs to, without anyone having to classify it manually.

At the bottom right of the document, we can see the **filing stamp**, which includes the reference number, the date, and the exact time when the document was registered. This works as a digital version of the physical stamp they already use.

From this section, users can also upload a new document directly to the file or review the **audit history**, where they can see who viewed, downloaded, or modified each document. This is the next screen I’m going to show you.”

# Document Filing
<img width="1342" height="707" alt="image" src="https://github.com/user-attachments/assets/849b9ab7-a9da-49ed-a10b-c2e697cca439" />

This is the screen where the system handles the bulk upload of scanned or digital documents. It replaces the current manual process of scanning documents, reviewing them one by one, and manually deciding which contract each document belongs to.

**How it works:**

* The user can drag and drop or upload a batch of documents, with up to 50 documents per batch, either scanned or digital.
* The system automatically processes each document using OCR and AI. For each document, it displays the **detected contract**, the **document type** — such as an invoice, request, letter, etc. — and an automatically generated **filing number**, including the date and time.
* Each result also includes a **confidence percentage** for the automatic classification. If the confidence is high, for example 98%, the document is classified without human intervention. If the confidence is low or the system cannot identify the contract, the document is flagged for **minimal manual review**. The user only needs to confirm or correct the result instead of classifying the document from scratch.

This screen directly addresses the main objective of the project: moving from a **100% manual classification process to an automated process with minimal human validation**.

# External Portal
<img width="1340" height="692" alt="image" src="https://github.com/user-attachments/assets/cb1cebf8-ed08-4681-893c-fd76b5543213" />

This is the entry point for **third parties**, such as clients, suppliers, and external entities, to upload their documents directly into the system without depending on someone at Coltebienes to receive, scan, and classify them.

**How it works:**

* It provides a simple and accessible interface where the user enters the contract number, selects the document type, and uploads the file.
* Once submitted, the document is **automatically filed** and associated with the selected contract. The system does not require an internal employee to process it first.
* The user receives a confirmation with the corresponding filing number.

This eliminates an important bottleneck in the current process: today, every external document has to go through a Coltebienes employee before it reaches the corresponding file.

# Client Validation
<img width="1350" height="664" alt="image" src="https://github.com/user-attachments/assets/714f055b-27e5-4101-8bd8-c59f3933f542" />

This is the view where Coltebienes, as the administrator, supervises and manages the document status of each tenant company. It works as the counterpart to the client portal: while the client can view and upload documents, the administrator is responsible for **validating** them.

**How it works:**

* The administrator selects a company and can see a list of its required legal documents, such as an ID, RUT/DIAN, Chamber of Commerce certificate, and others, along with their current status: **valid, expiring soon, expired, or missing**.
* For each document, Coltebienes can **Validate**, **Reject**, or **Request Renewal**.
* The system also includes **automatic reminders**. These can be enabled or disabled with a toggle, and the system automatically sends notifications to the client 30, 15, and 7 days before the document expires, as well as on the expiration date. This means that employees do not have to manually keep track of expiration dates. A manual reminder can also be sent if necessary.

This screen directly supports the project’s goal of improving **traceability and reducing errors**, since the process no longer depends on someone remembering to manually check document expiration dates.



### In the mockup, we focused on the initial sections, where we can see what the user interaction with the website would look like, as well as how the website would look from the administrative side.
To begin with, we have a login page where users have to specify who is accessing the platform: either an administrator or a client. The idea is to have different mockups depending on the type of user accessing the platform.
### For the client side, we have:
Required documents: A section where clients can see which documents they need to submit in order to keep all their paperwork and required documentation up to date.
Deadlines: A section that shows the relevant deadlines. The idea is for clients to have a clear overview of when their documents are due, since some of these documents may take time to obtain. This allows them to keep track of the maximum deadlines for submitting the required documents and know exactly when each document needs to be submitted.

