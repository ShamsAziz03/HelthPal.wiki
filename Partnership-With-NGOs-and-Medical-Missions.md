# Partnership With NGOs and Medical Missions
---

This module manages collaborations between NGOs, shared missions, and scheduling medical operations or international volunteer availability.
It includes NGO profiles, NGO-to-NGO collaboration requests, doctor availability for missions, and mission listings.

---
## NGO management
It allows administrators to register new NGOs, verify existing ones, delete inactive or invalid entries, and retrieve NGO records using various filters and metrics.

### Table

|**Attribute**           | **Description** |
|-- | -- |
|NGO id             | A unique identifier assigned to each NGO in the system |
|user id     | The ID of the user who created or manages the NGO record. This links each NGO to a system account |
|organization name  | The official name of the NGO |
|registration number | The legally issued registration number used to validate and identify the NGO |
|contact person   | The primary representative or point of contact for the NGO |
|service areas     | The sectors or geographical areas in which the NGO operates (e.g., healthcare, education, humanitarian aid) |

### Model Methods

- `add(NGO data)` : add new NGO
- `delete(id)` : delete existing one
- `getAll` : retrieve all NGOs
- `getById(id)` : get NGO by its ID
- `getByName(name)` : get NGO by its ID
- `getByRegNumber(regNum)` : get NGO by its ID
- `getVerifiedNGOs` : retrieve only verified NGOs
- `verifyNgo(id, regNum)` : to verify unverified NGO

### Endpoints

|**Endpoint** | **Method** | **Roles** | **Description** |
|-- | -- | -- | -- |
|`/add` | POST | Admin | Register a new NGO record in the system.|
|`/delete/:id` | DELETE | Admin | Delete an existing NGO record based on its ID.|
|`/verify/:id` | PUT | Admin | Verify an unverified NGO and update its verification status.|
|`/getAll` | GET | All roles | Retrieve all NGO records stored in the system.|
|`/getById/:id` | GET | All roles | Retrieve a specific NGO record using its unique ID.|
|`/search` | GET | All roles | Search for NGO records by name, registration number, or other criteria.|
|`/verified` | GET | All roles | Retrieve a list of only the verified NGOs.|

*In this model we used external API called ReliefWeb that is used to check whether the added NGO is globally verified*

---

## NGO-to-NGO collaboration
This module manages the requests and agreements for partnership between two distinct, verified NGOs. 

### Table

|**Attribute** | **Description**|
|-- | -- |
|collaborationId | A unique identifier for the collaboration record. |
|ngoId | The ID of the originating NGO (the one making the request). |
|partnerNgoId | The ID of the NGO being requested to partner. |
|status | The current state of the collaboration request. Possible values are: 'Active', 'Pending', 'Rejected'. |

### Model Methods

- `add(data)` : Add a new collaboration request.
- `updateStatus(id, newStatus)` : Update the status of an existing collaboration.
- `delete(id)` : Delete a collaboration record.
- `getAll` : Retrieve all collaboration records.
- `getById(id)` : Get a collaboration record by its ID.
- `validateStatus(status)` : Validate the input status value.

### Endpoints

|**Endpoint** | **Method** | **Roles** | **Description** |
|-- | -- | -- | -- |
|`/add` | POST | Admin, NGO | Create a new collaboration request between two verified NGOs.|
|`/updateStatus` | POST | Admin, NGO | Update the status (Active, Pending, Rejected) of an existing collaboration request.|
|`/` | GET | All roles | Retrieve all collaboration records in the system.|
|`/:id` | GET | All roles | Retrieve a specific collaboration record using its unique ID.|
|`/delete/:id` | DELETE | Admin, NGO | Delete a collaboration record based on its ID.|

---

## Doctor Availability for Missions
This module manages doctor availability for international medical missions and volunteer operations. It allows doctors to register their available time slots, administrators to manage these slots, and NGOs to view available medical professionals for mission planning.

### Table

|**Attribute** | **Description**|
|-- | --|
|availabilityId | A unique identifier assigned to each availability slot|
|doctorId | The ID of the doctor who is registering their availability|
|startTime | The beginning date and time of the availability period|
|endTime | The ending date and time of the availability period|
|status | The current state of the availability slot. Possible values are: 'Available', 'Requested', 'Booked', 'Blocked'|

### Model Methods

- `add(data)` : Add a new doctor availability slot with validation for doctor existence, time validity, and overlap checking
- `getAll()` : Retrieve all doctor availability records
- `getByDr(id)` : Get all availability slots for a specific doctor
- `getAvailable(id)` : Retrieve all availability slots with 'Available' status
- `getByDate(date)` : Get availability slots for a specific date, ordered by start time
- `getByStatus(status)` : Retrieve availability slots filtered by status
- `updateStatus(availabilityId, newStatus)` : Update the status of an existing availability slot
- `delete(availabilityId)` : Delete an availability slot and reset auto-increment
- `getAvailableDoctors()` : Retrieve a comprehensive list of available doctors with their profile information and availability details

### Endpoints

|**Endpoint** | **Method** | **Roles** | **Description** |
|-- | -- | -- | -- |
|`/add` | POST | Admin, Doctor | Register a new availability slot for a doctor with automatic validation for overlaps and time conflicts.|
|`/getAll` | GET | All roles | Retrieve all doctor availability records in the system.|
|`/getByDr/:id` | GET | All roles | Retrieve all availability slots for a specific doctor by their ID.|
|`/getAvailable` | GET | All roles | Retrieve all availability slots that are currently marked as 'Available'.|
|`/getByDate` | GET | All roles | Get availability slots for a specific date, useful for mission planning.|
|`/getByStatus/:status` | GET | Admin, Doctor | Retrieve availability slots filtered by their status (Available, Requested, Booked, Blocked).|
|`/updateStatus` | POST | Admin, Doctor | Update the status of an existing availability slot.|
|`/delete/:id` | DELETE | Admin, Doctor | Delete an availability slot.|

---

## Booking Request
This module manages booking requests from patients for medical mission appointments. It allows patients to request appointments, doctors to review and accept/reject requests, and administrators to oversee all booking operations.

### Table

|**Attribute** | **Description**|
|-- | --|
|id | A unique identifier for the booking request.|
|patient_id | The ID of the patient who submitted the request. |
|availability_id | The ID of the doctor availability slot being requested. |
|description | Details or notes regarding the booking request (e.g., reason for consultation).|
|status | The current state of the request. Allowed values are: 'Pending', 'Accepted', 'Rejected'.|
|type_of_req | The type of request being made (e.g., 'consultation').|

### Model Methods

- `add(data)` : Add a new booking request by a patient for an available slot.
- `getAll` : Retrieve all booking requests across all patients and doctors.
- `getByPatient(patient_id)`: Retrieve all booking requests for a specific patient.
- `updateStatus(id, newStatus)` : Update the status of an existing booking request (done by Doctor/Admin).
- `delete(id)` : Delete a booking request and reset the corresponding slot status to 'Available'.

### Endpoints

|**Endpoint** | **Method** | **Roles** | **Description** |
|-- | -- | -- | -- |
|`/add` | POST | Admin, Patient | Submit a new booking request for an available doctor slot.|
|`/getAll` | GET | Admin | Retrieve all booking requests in the system.|
|`/getByPatient/:patientId` | GET | Admin | Retrieve all booking requests made by a specific patient.|
|`/updateStatus` | POST | Doctor | Accept or reject a pending booking request and update the availability slot status accordingly.|
|`/delete/:id` | DELETE | Admin | Delete a booking request and revert the slot status to 'Available'.|

---

## Missions Tracker
This module allows Administrators and NGOs to create, manage, and track detailed records of international medical missions or shared humanitarian projects.

### Table

|**Attribute** | **Description**|
|-- | --|
|id | A unique identifier for the mission.|
|title | The short, descriptive name of the mission.|
|description | A detailed overview of the mission's goals and scope.|
|location | The primary geographical area or country where the mission will take place.|
|start_at | The planned start date and time of the mission.|
|end_at | The planned end date and time of the mission.|

### Model Methods

- `add(data)` : Create a new mission record, ensuring the start date is before the end date.
- `getAll` : Retrieve all mission records.
- `getById(id)` : Get a specific mission record by its ID.
- `updateTitle(id, newTitle)` : Update the title of an existing mission.
- `updateDescription(id, newDescription)` : Update the description of an existing mission.
- `updateLocation(id, newLocation)` : Update the location of an existing mission.
- `updateDates(id, start_at, end_at)` : Update the start and end dates of a mission, validating date order.
- `delete(id)` : Delete a mission record by its ID.

### Endpoints

|**Endpoint** | **Method** | **Roles** | **Description** |
|-- | -- | -- | -- |
|`/add` | POST | Admin, NGO | Create a new medical/humanitarian mission listing.|
|`/getAll` | GET | Admin | Retrieve all missions in the system.|
|`/getById/:id` | GET | Admin | Retrieve a specific mission record by its ID.|
|`/updateTitle/:id` | POST | Admin | Update the title of the mission identified by :id.|
|`/updateDescription/:id` | POST | Admin | Update the description of the mission identified by :id.|
|`/updateLocation/:id` | POST | Admin | Update the location of the mission identified by :id.|
|`/updateDates/:id` | POST | Admin | Update the start and end dates of the mission identified by :id.|
|`/delete/:id` | DELETE | Admin | Delete a mission record by its ID.|
