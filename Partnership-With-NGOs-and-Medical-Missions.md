# Partnership With NGOs and Medical Missions
---
This module manages collaborations between NGOs, shared missions, and scheduling medical operations or international volunteer availability.
It includes NGO profiles, NGO-to-NGO collaboration requests, doctor availability for missions, and mission listings.
---
## NGO management
It allows administrators to register new NGOs, verify existing ones, delete inactive or invalid entries, and retrieve NGO records using various filters and metrics.

### Table

|**Attribute**           | Description |
|-- | -- |
|**NGO id**             | A unique identifier assigned to each NGO in the system |
|**user id**       | The ID of the user who created or manages the NGO record. This links each NGO to a system account |
|**organization name**   | The official name of the NGO |
|**registration number** | The legally issued registration number used to validate and identify the NGO |
|**contact person  **    | The primary representative or point of contact for the NGO |
|**service areas**       | The sectors or geographical areas in which the NGO operates (e.g., healthcare, education, humanitarian aid) |

### Model Methods

- add(NGO data) : add new NGO
- delete(id) : delete existing one
- getAll : retrieve all NGOs
- getById(id) : get NGO by its ID
- getByName(name) : get NGO by its ID
- getByRegNumber(regNum) : get NGO by its ID
- getVerifiedNGOs : retrieve only verified NGOs
- verifyNgo(id, regNum) : to verify unverified NGO

### Endpoints

|Endpoint | Method | Roles | Description |
|-- | -- | -- | -- |
|/add | POST | Admin | Register a new NGO record in the system.|
|/delete/:id | DELETE | Admin | Delete an existing NGO record based on its ID.|
|/verify/:id | PUT | Admin | Verify an unverified NGO and update its verification status.|
|/getAll | GET | All roles | Retrieve all NGO records stored in the system.|
|/getById/:id | GET | All roles | Retrieve a specific NGO record using its unique ID.|
|/search | GET | All roles | Search for NGO records by name, registration number, or other criteria.|
|/verified | GET | All roles | Retrieve a list of only the verified NGOs.|

