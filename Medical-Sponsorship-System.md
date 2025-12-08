# Overview
The Medical Sponsorship System is a comprehensive feature designed to connect donors with patients in need of financial assistance for medical treatments. It provides a transparent, secure, and user-centric platform for funding specific medical cases, tracking progress, and ensuring accountability.
***
# Core Features
The system is built around three main features that work together to create a reliable and integrated experience for all parties involved.
## Sponsor a Treatment
Donors can directly fund specific, verified medical needs. The system is built to manage the entire lifecycle of a sponsorship, from its creation to its completion.
* Browse & Fund: Donors can view a list of active sponsorship campaigns, each detailing the patient's story (with consent), the medical procedure required, and the funding goal.
* Direct Impact: Contributions are tied to a specific sponsorship, ensuring funds are allocated to the intended patient and treatment.
* Progress Tracking: The system automatically updates the **currentAmount** raised for a sponsorship with each new transaction, allowing everyone to see the progress toward the **goalAmount**. The status of a sponsorship is dynamically tracked (e.g., pending, Active, completed).

***
## Patient Profiles
Patient profiles are the heart of the system, providing donors with the necessary information to make an informed decision while respecting patient privacy.
* Verification & Consent: Before a sponsorship can be created for a patient, the system verifies that the patient exists and has provided explicit consent (**consentGiven**). This is a critical privacy and security check to ensure data is shared only when permitted.
* Medical History: The system manages detailed **MedicalRecord **entries for each patient. With consent, relevant and verified medical history is displayed on the patient's profile to provide context for the required treatment.
* Donation Goals: Each sponsorship has a clear **goalAmount **and tracks the **currentAmount **raised, showing the funding status in real-time.
* Recovery Updates: The **PatientUpdate **feature allows care providers or patients to post regular updates on the treatment and recovery process. These updates are linked to the specific sponsorship and are visible to interested parties, keeping donors connected to the impact of their contribution.

***
## Transparency Dashboard
Transparency is a cornerstone of the Medical Sponsorship System, building trust between donors, patients, and the platform.

* Transaction Tracking: Every donation is recorded as a Transaction, linked to the donor and the specific sponsorship. The system even handles currency conversion into a base currency (ILS) for consistent accounting.
* Invoice Management: Medical providers can upload Invoices for services rendered. These invoices are linked to the sponsorship, patient, and donor, creating a clear financial trail.
* Complete Reporting: The system can generate a **FullSponsorshipReport **for any given sponsorship. This report provides a comprehensive view of all associated transactions and invoices, showing exactly where donor money went.
* Patient Feedback: After a sponsorship is complete, the **PatientFeedback **feature allows patients to leave a rating and a message. This closes the loop, providing a personal confirmation of the treatment's impact and fostering a sense of community and trust. This action also respects the patient's **consentGiven **status.

***
### Example Data Flow for a Donation:
1. A verified **Patient** with **consentGiven** has a **Sponsorship** campaign created for them.
2. A **Donor** browses sponsorships and decides to contribute.
3. The donor makes a payment, creating a **Transaction**. The transaction amount is converted to the system's base currency.
4. The **Sponsorship **record is updated, increasing its **currentAmount**.
5. A medical provider submits an **Invoice** for the patient's treatment.
6. The funds from the sponsorship are used to pay the invoice. This link is recorded.
7. A **PatientUpdate** is posted to the sponsorship page, informing donors of recovery progress.
8. The donor can view their **DonorHistory** and the **FullSponsorshipReport** for the campaign, seeing their transaction and the paid invoice.
9. After treatment, the patient provides **PatientFeedback**.

***
## 1. Sponsorship
### Database Table `Sponsorship`.
|Field | Type | Description|
|-- | -- | --|
|sponsorshipId | VARCHAR(50) (Primary Key) | Unique identifier for each sponsorship record.|
|patientId | VARCHAR(50) | ID of the patient who is receiving sponsorship.|
|treatmentType | VARCHAR(100) | The type of medical treatment the sponsorship covers.|
|goalAmount | FLOAT | Total amount of money required for the treatment.|
|currentAmount | FLOAT | Amount of money collected so far.|
|status | ENUM('Active','Completed','Pending','Overfunded') | Current state of the sponsorship.|
|createdAt | DATETIME | Timestamp when the sponsorship record was created.|

### Model Methods
|Method | Description|
|-- | --|
|create(sponsorshipData) | Creates a new sponsorship record with a generated UUID and timestamp, then saves it to the database.|
|findAll() | Retrieves all sponsorship records from the database.|
|findById(sponsorshipId) | Fetches a single sponsorship record using its unique sponsorshipId.|
|findByPatientId(patientId) | Retrieves all sponsorships belonging to a specific patient and returns the patient's name (joined from the user table).|
|update(sponsorshipId, data) | Updates an existing sponsorship’s currentAmount and status.|
|updateProgress(sponsorshipId, amount) | Increases currentAmount by a given donation amount and automatically updates the sponsorship status (Active, Completed, Overfunded).|
|checkGoal(sponsorshipId) | Returns the goalAmount and currentAmount for a specific sponsorship to monitor goal progress.|
|delete(sponsorshipId) | Deletes a sponsorship record from the database by its sponsorshipId.|

### API Endpoints
|Endpoint | Method | Roles | Description|
|-- | -- | -- | --|
|`/api/sponsorships/` | GET | Admin | Get all sponsorships|
|`/api/sponsorships/:sponsorshipId` | GET | Admin, Donor, Doctor | Get a sponsorship by ID|
|`/api/sponsorships/patient/:patientId` | GET | Admin, Patient, Doctor | Get sponsorships linked to a patient|
|`/api/sponsorships/` | POST | Admin | Create a new sponsorship|
|`/api/sponsorships/:sponsorshipId` | PUT | Admin | Update a sponsorship|
|`/api/sponsorships/:sponsorshipId/progress` | PUT | Admin | Update sponsorship progress|
|`/api/sponsorships/:sponsorshipId/goal` | GET | Admin, Donor | Check if sponsorship goal is reached|
|`/api/sponsorships/:sponsorshipId` | DELETE | Admin | Delete a sponsorship|

***
## 2. Transaction
### Database Table `Transaction`.
|Field | Type | Description|
|-- | -- | --|
|transactionId | VARCHAR(50) (Primary Key) | Unique identifier for the transaction.|
|donorId | VARCHAR(50) | ID of the donor who made the payment.|
|sponsorshipId | VARCHAR(50) | ID of the sponsorship this transaction contributes to.|
|amount | FLOAT | Donated amount in the original currency.|
|transactionDate | DATETIME | Date and time when the transaction occurred.|
|paymentMethod | VARCHAR(50) | Payment method used (e.g., Stripe, PayPal, Cash).|
|receipt | VARCHAR(255) | File path or URL to the payment receipt.|
|currency | VARCHAR(10) | The currency in which the payment was made (e.g., USD, ILS).|
|amountILS | DECIMAL(10,2) | Donation amount converted to Israeli Shekel (ILS).|

### Model Methods
|Method | Description|
|-- | --|
|create(transactionData) | Creates a new transaction with a UUID, saves it to the database, updates the sponsorship progress, and increases the donor’s |totalDonated and sponsorshipsCount.|
|findAll() | Retrieves all transactions from the database.|
|findById(transactionId) | Retrieves a single transaction record using its transactionId.|
|findBySponsorshipId(sponsorshipId) | Returns all transactions related to a specific sponsorship.|
|getDonorHistory(donorId) | Generates a full donation history for the donor, including donor name, patient name, and treatment details.|
|getFullSponsorshipReport(sponsorshipId) | Provides a full transparency report for a sponsorship, including all donors, amount donated, and treatment details, ordered by date.|
|delete(transactionId) | Deletes a transaction record from the database using its transactionId.|

### API Endpoints
|Endpoint | Method | Roles | Description|
|-- | -- | -- | --|
|`/api/transactions/` | POST | Admin | Create a new transaction (donation)|
|`/api/transactions/` | GET | Admin | Get all transactions|
|`/api/transactions/:transactionId` | GET | Admin, Donor | Get transaction details by ID|
|`/api/transactions/transaction/:sponsorshipId` | GET | Admin, Donor | Get all transactions for a sponsorship|
|`/api/transactions/donor/:donorId/history` | GET | Admin, Donor | Get donation history of a donor|
|`/api/transactions/sponsorship/:sponsorshipId/report` | GET | Admin | Get a full sponsorship financial report|
|`/api/transactions/:transactionId`| DELETE | Admin | Delete a transaction|

***
## 3. Medical Records
### Database Table `medicalrecord`.
|Field | Type | Description|
|-- | -- | --|
|recordId | VARCHAR(50) (Primary Key) | Unique identifier for the medical record.|
|patientId | VARCHAR(50) | The patient associated with this medical record.|
|doctorId | VARCHAR(50) | The doctor who created or owns the medical record.|
|diagnosis | TEXT | The doctor’s diagnosis of the patient's condition.|
|treatment | TEXT | Treatment plan or medication details.|
|attachments | JSON | Array of files/images/documents attached to the record.|
|recordDate | DATETIME | Date and time of the record creation.|

### Model Methods
|Method | Description|
|-- | --|
|create(medicalRecordData) | Creates a new medical record with UUID, saves attachments as JSON, and inserts it into the database.|
|findAll() | Retrieves all medical records from the database.|
|findByPatientId(patientId) | Fetches all medical records associated with a specific patient.|
|findById(recordId) | Retrieves detailed info about a medical record, including linked patient and doctor user IDs.|
|update(recordId, data) | Updates diagnosis, treatment, and attachments for a specific medical record.|
|delete(recordId) | Deletes a medical record from the database.|

### API Endpoints
|Endpoint | Method | Roles | Description|
|-- | -- | -- | --|
|`/api/medical-records/` | GET | Admin, Doctor | Get all medical records|
|`/api/medical-records/patient/:patientId` | GET | Admin, Doctor, Patient | Get medical records for a patient|
|`/api/medical-records/:recordId` | GET | Admin, Doctor, Patient | Get a medical record by ID|
|`/api/medical-records/` | POST | Admin, Doctor | Create a new medical record|
|`/api/medical-records/:recordId` | PUT | Admin, Doctor | Update a medical record|
|`/api/medical-records/:recordId` | DELETE | Admin | Delete a medical record|

***
## 4. Patient Updates
### Database Table `patient_updates`.
|Field | Type | Description|
|-- | -- | --|
|updateId | VARCHAR(50) (Primary Key) | Unique identifier for the update entry.|
|sponsorshipId | VARCHAR(50) | The sponsorship this update is related to.|
|patientId | VARCHAR(50) | The patient who posted or is associated with the update.|
|updateText | TEXT | Description or progress update from the patient.|
|updateDate | DATETIME | Timestamp of when the update was created.|

### Model Methods
|Method | Description|
|-- | --|
|create(updateData) | Creates a new patient update. Validates sponsorship existence and ensures the patientId matches the sponsorship’s patient.|
|findAll() | Retrieves all patient updates from the database.|
|findById(updateId) | Retrieves a specific patient update by its ID.|
|getBySponsorship(sponsorshipId) | Gets all updates linked to a specific sponsorship, ordered by newest first.|
|getByPatient(patientId) | Gets all updates associated with a specific patient, ordered by newest first.|
|update(updateId, updateData) | Updates the text content of a patient update entry.|
|delete(updateId) | Deletes a patient update from the database.|

### API Endpoints
|Endpoint | Method | Roles | Description|
|-- | -- | -- | --|
|`/api/patient-updates/` | GET | Admin, Doctor | Get all patient updates|
|`/api/patient-updates/:updateId` | GET | Admin, Doctor, Donor | Get a patient update by ID|
|`/api/patient-updates/patient/:patientId` | GET | Admin, Doctor, Patient | Get updates for a patient|
|`/api/patient-updates/sponsorship/:sponsorshipId` | GET | Admin, Doctor, Donor | Get updates for a sponsorship|
|`/api/patient-updates/` | POST | Admin, Doctor | Create a new patient update|
|`/api/patient-updates/:updateId` | PUT | Admin, Doctor | Update a patient update|
|`/api/patient-updates/:updateId` | DELETE | Admin | Delete a patient update|

***
## 5. Invoice
### Database Table `invoices`.
|Field | Type | Description|
|-- | -- | --|
|invoiceId | VARCHAR(50) (Primary Key) | Unique identifier for the invoice.|
|sponsorshipId | VARCHAR(50) | The sponsorship associated with the invoice.|
|patientId | VARCHAR(50) | The patient receiving the treatment or service being billed.|
|donorId | VARCHAR(50) | The donor who funded the sponsorship related to this invoice.|
|amount | DECIMAL(10,2) | The amount billed in the invoice. Cannot exceed the donor’s transaction amount.|
|description | VARCHAR(255) | A short explanation of what the invoice covers.|
|invoiceFile | VARCHAR(255) | File path or filename of the uploaded invoice document.|
|issuedAt | DATETIME | Date and time the invoice was issued.|

### Model Methods
|Method | Description|
|-- | --|
|create(invoiceData) | Creates a new invoice. Validates sponsorship existence, donor transaction, patient–sponsorship match, donor–transaction match, and |ensures invoice amount does not exceed the donor’s transaction amount.|
|findAll() | Retrieves all invoices from the database.|
|findById(invoiceId) | Retrieves a specific invoice by its ID.|
|delete(invoiceId) | Deletes an invoice record from the database.|

### API Endpoints
|Endpoint | Method | Roles | Description|
|-- | -- | -- | --|
|`/api/invoices/` | POST | Admin | Create an invoice|
|`/api/invoices/` | GET | Admin | Get all invoices|
|`/api/invoices/:invoiceId` | GET | Admin, Donor, Patient | Get invoice by ID|
|`/api/invoices/:invoiceId` | DELETE | Admin | Delete an invoice|

***
## 6. Patient Feedback
### Database Table `patient_feedback`.
|Field | Type | Description|
|-- | -- | --|
|feedbackId | VARCHAR(50) (Primary Key) | Unique identifier for the feedback entry.|
|patientId | VARCHAR(50) | The patient who provided the feedback.|
|sponsorshipId | VARCHAR(50) | The sponsorship this feedback is related to.|
|rating | INT | Numerical rating given by the patient (e.g., 1–5).|
|message | TEXT | Optional message describing the patient’s experience.|
|createdAt | DATETIME | Timestamp of when the feedback was submitted.|

### Model Methods
|Method | Description|
|-- | --|
|create(data) | Creates a new patient feedback entry. Validates sponsorship existence and ensures the patientId matches the sponsorship’s patient.|
|getFeedbacksBySponsorshipId(sponsorshipId) | Retrieves all feedback entries associated with a specific sponsorship.|
|getAllFeedbacks() | Retrieves all patient feedback entries from the database.|
|findById(feedbackId) | Retrieves a specific feedback entry by its ID.|
|delete(feedbackId) | Deletes a feedback entry from the database.|

### API Endpoints
|Endpoint | Method | Roles | Description|
|-- | -- | -- | --|
|`/api/feedbacks/` | GET | Admin | Get all feedback entries|
|`/api/feedbacks/:feedbackId` | GET | Admin, Patient, Doctor, Donor | Get feedback by ID|
|`/api/feedbacks/` | POST | Patient | Submit feedback|
|`/api/feedbacks/sponsorship/:sponsorshipId` | GET | (No restriction) | Get feedback for a sponsorship|
|`/api/feedbacks/:feedbackId` | DELETE | Admin | Delete feedback|