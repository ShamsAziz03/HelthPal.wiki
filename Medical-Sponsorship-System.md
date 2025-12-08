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
1. A verified **Patient **with **consentGiven **has a **Sponsorship **campaign created for them.
2. A **Donor **browses sponsorships and decides to contribute.
3. The donor makes a payment, creating a **Transaction**. The transaction amount is converted to the system's base currency.
4. The **Sponsorship **record is updated, increasing its **currentAmount**.
5. A medical provider submits an **Invoice **for the patient's treatment.
6. The funds from the sponsorship are used to pay the invoice. This link is recorded.
7. A **PatientUpdate **is posted to the sponsorship page, informing donors of recovery progress.
8. The donor can view their **DonorHistory **and the **FullSponsorshipReport **for the campaign, seeing their transaction and the paid invoice.
9. After treatment, the patient provides **PatientFeedback**.

***
## API Endpoints
### 1. Sponsorship API

<html>
<body>
<!--StartFragment--><html><head></head><body>
Endpoint | Method | Roles | Description
-- | -- | -- | --
/api/sponsorships/ | GET | Admin | Get all sponsorships
/api/sponsorships/:sponsorshipId | GET | Admin, Donor, Doctor | Get a sponsorship by ID
/api/sponsorships/patient/:patientId | GET | Admin, Patient, Doctor | Get sponsorships linked to a patient
/api/sponsorships/ | POST | Admin | Create a new sponsorship
/api/sponsorships/:sponsorshipId | PUT | Admin | Update a sponsorship
/api/sponsorships/:sponsorshipId/progress | PUT | Admin | Update sponsorship progress
/api/sponsorships/:sponsorshipId/goal | GET | Admin, Donor | Check if the sponsorship goal is reached
/api/sponsorships/:sponsorshipId | DELETE | Admin | Delete a sponsorship

</body></html><!--EndFragment-->
</body>
</html>

***
### 2. Transaction API

<html>
<body>
<!--StartFragment--><html><head></head><body>
Endpoint | Method | Roles | Description
-- | -- | -- | --
/api/transactions/ | POST | Admin | Create a new transaction (donation)
/api/transactions/ | GET | Admin | Get all transactions
/api/transactions/:transactionId | GET | Admin, Donor | Get transaction details by ID
/api/transactions/transaction/:sponsorshipId | GET | Admin, Donor | Get all transactions for a sponsorship
/api/transactions/donor/:donorId/history | GET | Admin, Donor | Get donation history of a donor
/api/transactions/sponsorship/:sponsorshipId/report | GET | Admin | Get a full sponsorship financial report
/api/transactions/:transactionId | DELETE | Admin | Delete a transaction

</body></html><!--EndFragment-->
</body>
</html>

***
### 3. Medical Records API

<html>
<body>
<!--StartFragment--><html><head></head><body>
|Endpoint | Method | Roles | Description|
|-- | -- | -- | --|
|/api/medical-records/ | GET | Admin, Doctor | Get all medical records|
|/api/medical-records/patient/:patientId | GET | Admin, Doctor, Patient | Get medical records for a patient|
|/api/medical-records/:recordId | GET | Admin, Doctor, Patient | Get a medical record by ID|
|/api/medical-records/ | POST | Admin, Doctor | Create a new medical record|
|/api/medical-records/:recordId | PUT | Admin, Doctor | Update a medical record|
|/api/medical-records/:recordId | DELETE | Admin | Delete a medical record|

</body></html><!--EndFragment-->
</body>
</html>

***
### 4. Patient Updates API

<html>
<body>
<!--StartFragment--><html><head></head><body>
Endpoint | Method | Roles | Description
-- | -- | -- | --
/api/patient-updates/ | GET | Admin, Doctor | Get all patient updates
/api/patient-updates/:updateId | GET | Admin, Doctor, Donor | Get a patient update by ID
/api/patient-updates/patient/:patientId | GET | Admin, Doctor, Patient | Get updates for a patient
/api/patient-updates/sponsorship/:sponsorshipId | GET | Admin, Doctor, Donor | Get updates for a sponsorship
/api/patient-updates/ | POST | Admin, Doctor | Create a new patient update
/api/patient-updates/:updateId | PUT | Admin, Doctor | Update a patient update
/api/patient-updates/:updateId | DELETE | Admin | Delete a patient update

</body></html><!--EndFragment-->
</body>
</html>

***
### 5. Invoice API

<html>
<body>
<!--StartFragment--><html><head></head><body>
Endpoint | Method | Roles | Description
-- | -- | -- | --
/api/invoices/ | POST | Admin | Create an invoice
/api/invoices/ | GET | Admin | Get all invoices
/api/invoices/:invoiceId | GET | Admin, Donor, Patient | Get invoice by ID
/api/invoices/:invoiceId | DELETE | Admin | Delete an invoice

</body></html><!--EndFragment-->
</body>
</html>

***
 ### 6. Patient Feedback API

<html>
<body>
<!--StartFragment--><html><head></head><body>
Endpoint | Method | Roles | Description
-- | -- | -- | --
/api/feedbacks/ | GET | Admin | Get all feedback entries
/api/feedbacks/:feedbackId | GET | Admin, Patient, Doctor, Donor | Get feedback by ID
/api/feedbacks/ | POST | Patient | Submit feedback
/api/feedbacks/sponsorship/:sponsorshipId | GET | (No restriction) | Get feedback for a sponsorship
/api/feedbacks/:feedbackId | DELETE | Admin | Delete feedback

</body></html><!--EndFragment-->
</body>
</html>