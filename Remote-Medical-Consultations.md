## Remote Medical Consultation 

The Remote Medical Consultation module manages online doctor-patient interactions, including booking requests, consultations, chat messaging, video/audio sessions, and translations. Each core feature is organized into its own section.

---

## 1. Booking Requests

Handles patient requests for consultations or missions.

### Database Table: `bookrequests`

| Field | Type | Description |
|-------|------|-------------|
| **id (PK)** | int AI | Unique booking request ID. |
| **patient_id (FK)** | varchar(50) | References the patient. |
| **availability_id (FK)** | int | References doctor availability slot. |
| **description** | text | Patient’s issue or request. |
| **status** | enum('pending','accepted','rejected') | Current request status. |
| **created_at** | timestamp | Creation timestamp. |
| **type_of_req** | enum('mission','consultation') | Type of request. |

### Model Methods

- `addBookReqForConsultation(data)` – Add a new booking request.  
- `getBookReqInfo(filter)` – Retrieve requests with optional filters(bookReqId, bookReqStatus, patientId, typeOfReq).  
- `delete(bookReqId)` – Delete a booking request.  
- `getDoctorBooks(doctorId)` – Get all bookings for a doctor.  
- `updateStatus(bookReqId, newStatus)` – Accept/reject a request.

### Endpoints

| Endpoint | Method | Roles | Description |
|----------|--------|-------|-------------|
| `/addBookRequestConsultation` | POST | Patient, NGO | Submit a booking request. |
| `/getBookReqInfo` | GET | Admin, Patient, Doctor | Retrieve booking requests. |
| `/deleteBookReq/:bookReqId` | DELETE | Patient, Doctor | Delete a booking request. |
| `/getDoctorBooks/:doctorId` | GET | Admin, Patient, Doctor | Get doctor-specific bookings. |
| `/changeBookReqStatus` | PUT | Doctor | Accept or reject a request. |

---

## 2. Consultations

Handles doctor-patient consultations.

### Database Table: `consultation`

| Field | Type | Description |
|-------|------|-------------|
| **consultationId (PK)** | varchar(50) | Unique consultation ID. |
| **status** | enum('Scheduled','Completed','Cancelled') | Current consultation status. |
| **consultationType** | enum('Video','Audio','Chat') | Type of consultation. |
| **notes** | text | Doctor notes. |
| **prescription** | text | Prescription details. |
| **bookRequestId (FK)** | int | Linked booking request. |

### Model Methods

- `addConsultation(data)` – Create a new consultation.  
- `deleteConsultation(consultationId)` – Delete consultation.  
- `updateConsultationStatus(consultationId, status)` – Update status.  
- `addNotes(consultationId, notes)` – Add doctor notes.  
- `addPrescription(consultationId, prescription)` – Add prescription.  
- `getConsultationDetails(consultationId)` – Get consultation info.  
- `getPatientConsultations(patientId)` – Get all patient consultations.  
- `getDoctorConsultations(doctorId)` – Get all doctor consultations.  
- `updateConsultationType(consultationId, type)` – Update type.

### Endpoints

| Endpoint | Method | Roles | Description |
|----------|--------|-------|-------------|
| `/deleteConsultation/:consultationId` | DELETE | Doctor | Delete a consultation. |
| `/updateConsultationStatus` | PUT | Doctor | Update consultation status. |
| `/updateConsultationNotes` | PUT | Patient, Doctor | Add/update notes. |
| `/updateConsultationPrescription` | PUT | Doctor | Add/update prescription. |
| `/getConsultationInfo/:consultationId` | GET | Admin, Patient, Doctor | Get consultation details. |
| `/getPatientConsultations/:patientId` | GET | Admin, Patient | Get all patient consultations. |
| `/getDoctorConsultations/:doctorId` | GET | Admin, Patient, Doctor | Get all doctor consultations. |
| `/updateConsultationType` | PUT | Doctor | Update consultation type. |

---

## 3. Chat

Handles messaging between doctors and patients.

### Database Table: `chatting`

| Field | Type | Description |
|-------|------|-------------|
| **chatId (PK)** | varchar(50) | Unique chat message ID. |
| **senderId** | varchar(50) | Message sender ID. |
| **receivers** | json | Array of recipient IDs. |
| **messageTime** | datetime | Message timestamp. |
| **message** | text | Message text. |
| **consultationId (FK)** | varchar(50) | Associated consultation ID. |
| **groupId** | int | Optional group chat ID. |

### Model Methods

- `sendConsultationChatMsg(senderId, receiverId, message, consultationId)` – Send a message.  
- `getConsultationChatMsgs(consultationId)` – Retrieve all messages for a consultation.

### Endpoints

| Endpoint | Method | Roles | Description |
|----------|--------|-------|-------------|
| `/sendMsg` | POST | Patient, Doctor | Send a chat message. |
| `/getConsultationMsgs/:consultationId` | GET | Patient, Doctor | Get messages for a consultation. |

---

## 4. Doctor & Availability

### Doctor Table: `doctor`

| Field | Type | Description |
|-------|------|-------------|
| **doctorId (PK)** | varchar(50) | Unique doctor ID. |
| **userId (FK)** | varchar(50) | User account ID. |
| **specialty** | varchar(100) | Medical specialty. |
| **licenseNumber** | varchar(50) | License ID. |
| **languages** | json | Spoken languages. |
| **yearsOfExperience** | int | Years of experience. |
| **isVerified** | tinyint(1) | Verification status. |
| **rating** | float | Average patient rating. |

### Availability Table: `doctoravailability`

| Field | Type | Description |
|-------|------|-------------|
| **availabilityId (PK)** | int AI | Unique slot ID. |
| **doctorId (FK)** | varchar(50) | Doctor linked to slot. |
| **startTime** | datetime | Slot start time. |
| **endTime** | datetime | Slot end time. |
| **status** | enum('Available','Requested','Booked') | Slot status. |
| **createdAt** | timestamp | Creation timestamp. |

### Model Methods

- `getAllDrs()` – Retrieve all doctors.  
- `searchDrsByNameId(filters)` – Search by name/ID.  
- `searchDrsByStatusSepcialityNameDate(filters)` – Advanced search- filters(drName, drStatus, drSpeciality, date).  
- `getDrSchedule(doctorId)` – Get schedule.  
- `getAvailableDoctors()` – List available doctors.  
- `add(data)` – Add availability- data object has: doctorId, startTime, endTime, status. 
- `delete(drAvailabilityId)` – Delete availability.  
- `updateStatus(availabilityId, newStatus)` – Update slot status('Available', 'Requested', 'Booked').

### Endpoints

| Endpoint | Method | Roles | Description |
|----------|--------|-------|-------------|
| `/getAllDrs` | GET | Admin, Patient, Doctor | List all doctors. |
| `/searchDoctorByNameId` | GET | Admin, Patient, Doctor | Search doctors. |
| `/searchDrByStatusSepcialityNameDate` | GET | Admin, Patient | Advanced search. |
| `/getDoctorSchedule/:doctorId` | GET | Admin, Patient, Doctor | Get doctor schedule. |
| `/getAvailableDoctors` | GET | Admin, Patient, Doctor | Get available doctors. |
| `/addDoctorAvailableTime` | POST | Doctor | Add availability. |
| `/deleteDoctorAppointment/:drAvailabilityId` | DELETE | Doctor | Delete availability. |
| `/updateAppointmentSatatus` | PUT | Doctor | Update status of slot. |

---

## 5. Session (Video/Audio Calls)

### Database Table: `sessions`

| Field | Type | Description |
|-------|------|-------------|
| **session_id (PK)** | int AI | Unique session ID. |
| **consultation_id (FK)** | varchar(50) | Associated consultation. |
| **meeting_url** | varchar(500) | Video/audio call URL. |
| **provider** | varchar(50) | Provider name (Daily.co). |
| **created_at** | timestamp | Session creation time. |

### Model Methods

- `getSessionInfo(sessionId)` – Get session info. 
- `deleteSession(sessionId)` – Delete session.  
- `checkConsultation(consultationId)` – Check if consultation with this id is booked then check its type if it is video or audio.  
- `logSessionInfo(consultationId, url)` – Insert session info into database.  

### Controller Methods

- `getRoom(roomName)` – Check if room exists in Daily.co website, by sending GET request using external API.
- `createRoom(roomName)` – To create new room in Daily.co website, by check consultation and its type, then check if room  exist, by using getRoom function, if room doesn't exist then Send POST request to create new one and add new session.  

### Endpoints

| Endpoint | Method | Roles | Description |
|----------|--------|-------|-------------|
| `/createRoom` | GET | Admin, Doctor | Create video/audio room. |
| `/getSessionInfo/:sessionId` | GET | Admin, Patient, Doctor | Retrieve session info. |
| `/deleteSession/:sessionId` | DELETE | Admin, Doctor | Delete session. |

---

## 6. Translation

### Database Table: `translation_log`

| Field | Type | Description |
|-------|------|-------------|
| **translation_id (PK)** | int AI | Unique ID. |
| **chat_id (FK)** | varchar(50) | Chat message ID. |
| **original_text** | text | Original message. |
| **translated_text** | text | Translated message. |
| **source_lang** | varchar(10) | Source language code. |
| **target_lang** | varchar(10) | Target language code. |
| **translated_at** | timestamp | Timestamp of translation. |

### Model Methods

- `addLogTranslate(chatId, original, translated, sourceLang, targetLang)` – Log translations into DB.  
- `getChatTranslationHistory(chatId)` – Get translation logs for Chat between patient and doctor, after checking if chat exsit.  

### Controller Methods

- `translateMsg(originalLanguage, targetLanguage, msg, chatId)` – Translate message via external API from Rapid APIs.

### Endpoints

| Endpoint | Method | Roles | Description |
|----------|--------|-------|-------------|
| `/translateMsg` | GET | Patient, Doctor | Translate a message. |
| `/chatTraslateHistory/:chatId` | GET | Patient, Doctor | Get translation history for a chat. |
