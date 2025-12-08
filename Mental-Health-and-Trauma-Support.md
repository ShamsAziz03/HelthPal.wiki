# Mental Health & Trauma Support
---

This module provides a comprehensive system for managing mental-health–related services within the platform, including therapy sessions, anonymous patient–therapist communication, and community-based support groups.

---

## Therapy Sessions Management
This module is responsible for recording and tracking individual therapy and counseling sessions between a patient and a therapist. It stores key details like timing, session type, and confidential notes.

### Table

|**Attribute** | **Description**|
|-- | -- |
|sessionId | A unique identifier (UUID) for the specific therapy session record.|
|patientId | The ID of the patient attending the session.|
|therapistId | The ID of the therapist conducting the session.|
|sessionTime | The exact date and time the session took place (or is scheduled for).|
|isAnonymous | Boolean flag (0 or 1) indicating if the session was conducted anonymously on the patient's side.|
|sessionType | The modality of the session (e.g., 'Video', 'Chat', 'In-person').|
|notes | Confidential notes recorded by the therapist regarding the session content and progress.|

### Model Methods

- `create(sessionData)` : Creates a new therapy session record, assigning a unique UUID.
- `findAll` : Retrieves all therapy session records.
- `findById(sessionId)` : Retrieves a specific session record using its ID.
- `updateNotes(sessionId, notes)` : Updates only the confidential notes for an existing session record.
- `findByTherapistId(therapistId)` : Retrieves all sessions conducted by a specific therapist.
- `findByPatientId(patientId)` : Retrieves all sessions attended by a specific patient.
- `delete(sessionId)` : Deletes a session record using its ID.

### Endpoints

|**Endpoint** | **Method** | **Roles** | **Description**|
|-- | -- | -- | --|
|`/` | POST | Admin, Doctor | Create a new therapy session record.|
|`/` | GET | Admin | Retrieve all therapy session records in the system.|
|`/:sessionId` | GET | Admin, Doctor, Patient | Retrieve a single session by its ID. (Patients can only view their own sessions; Doctor can view their own sessions/patients' sessions).|
|`/:sessionId` | PUT | Admin, Doctor | Update session details (e.g., notes).|
|`/therapist/:therapistId` | GET | Admin, Doctor | Retrieve all sessions conducted by a specific therapist.|
|`/patient/:patientId` | GET | Admin, Patient, Doctor | Retrieve all sessions attended by a specific patient.|
|`/:sessionId` | DELETE | Admin, Doctor | Delete a therapy session record.|

---

## Support Groups 
This module manages the creation, membership, and interaction within moderated support groups, allowing patients and families to connect and share experiences.

### Table: Support Group

|**Attribute**| **Description**|
|-- | -- |
|groupId | A unique identifier for the support group.|
|groupName | The display name of the support group.|
|description | A summary of the group's focus (e.g., chronic illness, grief, disability).|
|createdBy | The userId of the user who initially created the group. |

### Table: Group Membership

|**Attribute**| **Description**|
|-- | -- |
|memberId | A unique identifier for the membership record.|
|groupId | The ID of the group the user belongs to. |
|userId | The ID of the member.|

### Table: Chatting

|**Attribute**| **Description**|
|-- | -- |
|chatId | A unique identifier (UUID) for the specific message. |
|senderId | The userId of the message sender.|
|groupId | The ID of the support group (if a group message).|
|receivers | JSON array of userIds if the chat is one-to-one (e.g., Patient-Therapist).|
|message | The content of the sent message.|
|messageTime | Timestamp of when the message was sent.|
|consultationId | ID linking the message to a specific chat consultation (if applicable).|

### SupportGroup Methods (Group Management)

- `add(data)` : Create a new support group.
- `getAll` : Retrieve all support groups.
- `getById(id)` : Get a specific support group by its ID.
- `deleteById(id)` : Delete a support group.
- `updateDescription(id, newDescription)` : Update the group's description.
- `updateName(id, newName)` : Update the group's name.

### GroupMembers Methods (Membership Management)

- `addMember(data)` : Add a new user (member) to a support group.
- `getAllMembers` : Retrieve all groups and their respective members.
- `getGroupMembers(groupId)` : Retrieve all members belonging to a specific group.
- `removeMember(memberId)` : Remove a user from a group using the membership ID.

### Support Group Chat Methods

- `sendGroupMsg(data)` : Sends a message to a support group, verifying the sender is a member.
- `getGroupMsgs(groupId)` : Retrieves the chat history for a specific support group, ordered by time.
- `deleteGroupMsgs(groupId)` : Deletes all messages associated with a specific support group.

### Endpoints

|**Endpoint** | **Method** | **Roles** | **Description**|
|-- | -- | -- | --|
|`/addGroup` | POST | Admin, Patient | Create a new support group listing.|
|`/getGroups` | GET | Admin, Patient | Retrieve all support groups.|
|`/getGroupById/:id` | GET | Admin, Patient | Retrieve a specific support group by its ID.|
|`/deleteGroup/:id` | DELETE | Admin | Delete a support group.|
|`/updateName/:id` | POST | Admin, Patient | Update the name of a support group.|
|`/updateDescription/:id` | POST | Admin, Patient | Update the description of a support group.|
|`/joinGroup` | POST | Patient | Add the user to a specified support group.|
|`/getGroupMembers/:id` | GET | Admin, Patient | Retrieve the list of members for a specific group.|
|`/getAllMembers` | GET | Admin, Patient | Retrieve all groups and their members.|
|`/removeMember/:memberId` | DELETE | Admin | Remove a member from a group using their membership ID.|
|`/sendGroupMessage` | POST | Patient | Send a new message to a specific group chat.|
|`/getGroupMessages/:groupId` | GET | Patient | Retrieve the message history for a specific group.|
|`/deleteGroupMessages/:groupId` | DELETE | Admin | Delete all messages within a specific group.|

---

## Anonymous Therapy Chat
This feature enables secure, one-on-one communication between a Patient and a Therapist. It supports general private messaging and chats linked to specific consultations, with an option for the Patient to remain anonymous to protect their privacy.

(chatting table mentioned above)

### Therapist Chat Methods

- `sendTherpystMsg(data)` : Sends a message from a patient to a therapist (or vice-versa) for private therapy.
- `getTherapistMsgs(therapistId, patientId)` : Retrieves the chat history between a specific therapist and patient, handling patient anonymity if set.

### Endpoints

|**Endpoint** | **Method** | **Roles** | **Description**|
|-- | -- | -- | --|
|`/sendTherapistMsg` | POST | Patient | Send a private message to a therapist (used for anonymous or private sessions).|
|`/getTherapistMsgs` | GET | All roles | Retrieve the private chat history between a specified therapist and patient.|
