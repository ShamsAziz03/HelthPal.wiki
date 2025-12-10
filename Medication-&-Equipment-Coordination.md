# Equipment Management System

The Equipment module manages the listing, tracking, distribution, and maintenance of medical equipment within the HealthPal platform.
Equipment entries come from NGOs, clinics, hospitals, and verified partners.

This ensures transparency, coordination, and efficient allocation of critical medical tools such as oxygen tanks, wheelchairs, generators, dialysis machines, and more.

---

## Equipment Entity

Represents a physical medical item that can be requested, donated, distributed, or tracked.

### Attributes

| Field | Description |
|-------|-------------|
| **equipmentId (PK)** | Unique identifier. |
| **name** | Equipment name (e.g., “Oxygen Tank”). |
| **type** | Category/type (respiratory, mobility, surgical, etc.). |
| **location** | Current storage or usage location. |
| **status** | available, in-use, reserved, expired, damaged. |
| **ngoId (FK)** | Managing NGO. |
| **quantity** | Number of units. |
| **expirationDate** | Optional expiration date. |

---

## Equipment Service (Model Methods)
This model is connecting with database, it has all queries to database to handle requests.

### Core Methods

- **create(data)**  
- **findAll()**  
- **findById(equipmentId)**  
- **search(filters)**  
- **findByNGOId(ngoId)**  
- **findByNGOName(orgName)**  
- **findByNGOAndStatus(filters)**  
- **updateStatusQnt(equipmentId, status, quantity)**  
- **update(equipmentId, updateData)**  
- **delete(equipmentId)**  
- **getStatistics()**
  - Total equipment count  
  - Count by type  
  - Count by status  

- **getExpiringEquipment(days)**  
- **getAvailableCountByType()**

---

## Equipment Controller

Handles validation, authorization, formatting, and connecting the client to the service layer, also it connect with model which is connecting with DB.

---
# Equipment Endpoints
1. **Create Equipment**

   **Endpoint:** **POST /api/equipment/create**  
   **Roles:** **Admin, NGO**  
   **Description:** **Creates a new equipment record.**

2. **Get All Equipment**

   **Endpoint:** **GET /api/equipment/getAll**  
   **Roles:** **Admin, Doctor, NGO**  
   **Description:** **Returns the full list of equipment.**

3. **Search Equipment**

   **Endpoint:** **GET /api/equipment/search?field=value**  
   **Roles:** **Admin, Doctor, NGO**  
   **Description:** **Filtered search by type, status, location, etc.**

4. **Get Equipment by ID**

   **Endpoint:** **GET /api/equipment/getEquipment/:equipmentId**  
   **Roles:** **Admin, NGO**  
   **Description:** **Get equipment info by equipment ID.**

5. **Get Equipment by NGO ID**

   **Endpoint:** **GET /api/equipment/getEquipmentByNGOId/:ngoId**  
   **Roles:** **Admin**  
   **Description:** **Get all equipment provided by a specific NGO using the NGO ID.**

6. **Get Equipment by NGO Name**

   **Endpoint:** **GET /api/equipment/getEquipmentByNGOName/:orgName**  
   **Roles:** **Admin**  
   **Description:** **Get all equipment provided by a specific NGO using the NGO name.**

7. **Get Equipment by NGO + Status**

   **Endpoint:** **GET /api/equipment/getEquipmentByNGOAndStatus?status=...**  
   **Roles:** **Admin, NGO**  
   **Description:** **Filter equipment based on NGO and status, e.g., available, in-use, or reserved.**

8. **Equipment Statistics**

   **Endpoint:** **GET /api/equipment/getStatistics**  
   **Roles:** **Admin, Doctor**  
   **Description:** **Provides aggregated counts of equipment by type and status.**

9. **Get Expiring Equipment**

   **Endpoint:** **GET /api/equipment/getExpiringEquipment?days=30**  
   **Roles:** **Admin, Doctor, NGO**  
   **Description:** **Returns equipment nearing expiration within the given timeframe.**

10. **Available Equipment Counts**

      **Endpoint:** **GET /api/equipment/getAvailableEquipments**  
      **Roles:** **Admin, Doctor, NGO**  
      **Description:** **Returns grouped counts of available equipment by type.**

11. **Update Equipment Status / Quantity**
  
      **Endpoint:** **PUT /api/equipment/updateEquipmentStatusQnt/:equipmentId**  
      **Roles:** **Admin**  
      **Description:** **Updates equipment’s availability status and/or quantity. Used when stock changes, items are restocked, depleted, reserved, or moved to a different state.**

12. **Update Equipment**

      **Endpoint:** **PUT /api/equipment/updateEquipment/:equipmentId**  
      **Roles:** **Admin**  
      **Description:** **Updates any editable field of an existing equipment record, such as name, type, location, expiration date, or metadata.**

13. **Delete Equipment**

      **Endpoint:** **DELETE /api/equipment/deleteEquipment/:equipmentId**  
      **Roles:** **Admin**  
      **Description:** **Deletes the equipment record permanently from the system. Used when equipment is no longer valid, removed, destroyed, or should no longer appear in the inventory.**


# Medication & Equipment Coordination 
<html>
<body>
<!--StartFragment--><h1 data-start="225" data-end="252">Medication Request System</h1>
<p data-start="254" data-end="512">The Medication Request module handles how patients request essential medicines and how NGOs, clinics, and volunteers respond to those requests. It supports listing, tracking, fulfillment, and status updates for medication needs across the HealthPal platform.</p>
<p data-start="514" data-end="676">This allows faster coordination, reduces delays in access to treatment, and connects patients with NGOs or medical partners who can supply or deliver medications.</p>
<hr data-start="678" data-end="681">
<h2 data-start="683" data-end="711">Medication Request Entity</h2>
<p data-start="713" data-end="844">Represents a single request for medicine made by a patient. Each request can be reviewed, accepted, fulfilled, or closed by an NGO.</p>


### **Attributes**

| Field         | Description                                                                 |
|---------------|-----------------------------------------------------------------------------|
| requestId (PK) | Unique identifier for the medication request.                              |
| patientId (FK) | The patient who submitted the request.                                     |
| medicationName | Name of the medication requested.                                          |
| quantity       | Number of units needed.                                                    |
| urgency        | Priority level of the request (Low, Medium, High).                         |
| status         | Current status of the request (e.g., pending, approved, delivered).        |
| requestDate    | Date and time the request was created.                                     |
| ngoId (FK)     | The NGO assigned to handle the request. Set to NULL if NGO is removed.     |


</div>
<hr data-start="1512" data-end="1515">
<h2 data-start="1517" data-end="1554">Medication Service (Model Methods)</h2>
<p data-start="1556" data-end="1630">The service layer handles all database operations for medication requests.</p>
<h3 data-start="1632" data-end="1648">Core Methods</h3>
<ul data-start="1650" data-end="2790">
<li data-start="1650" data-end="1723">
<p data-start="1652" data-end="1723"><strong data-start="1652" data-end="1685">createMedicationRequest(data)</strong><br data-start="1685" data-end="1688">
Creates a new medication request.</p>
</li>
<li data-start="1725" data-end="1794">
<p data-start="1727" data-end="1794"><strong data-start="1727" data-end="1757">getAllMedicationRequests()</strong><br data-start="1757" data-end="1760">
Returns all medication requests.</p>
</li>
<li data-start="1796" data-end="1887">
<p data-start="1798" data-end="1887"><strong data-start="1798" data-end="1837">getMedicationRequestById(requestId)</strong><br data-start="1837" data-end="1840">
Fetches request details using the request ID.</p>
</li>
<li data-start="1889" data-end="1992">
<p data-start="1891" data-end="1992"><strong data-start="1891" data-end="1936">getMedicationRequestsByPatient(patientId)</strong><br data-start="1936" data-end="1939">
Lists all requests submitted by a specific patient.</p>
</li>
<li data-start="1994" data-end="2095">
<p data-start="1996" data-end="2095"><strong data-start="1996" data-end="2037">getMedicationRequestsByStatus(status)</strong><br data-start="2037" data-end="2040">
Filter requests by pending, approved, delivered, etc.</p>
</li>
<li data-start="2097" data-end="2189">
<p data-start="2099" data-end="2189"><strong data-start="2099" data-end="2136">getMedicationRequestsByNGO(ngoId)</strong><br data-start="2136" data-end="2139">
Shows all requests assigned to a particular NGO.</p>
</li>
<li data-start="2191" data-end="2312">
<p data-start="2193" data-end="2312"><strong data-start="2193" data-end="2247">getMedicationRequestsByNGOandStatus(ngoId, status)</strong><br data-start="2247" data-end="2250">
Useful for dashboards such as “Pending Requests for My NGO.”</p>
</li>
<li data-start="2314" data-end="2418">
<p data-start="2316" data-end="2418"><strong data-start="2316" data-end="2351">handleRequestByNGO(requestData)</strong><br data-start="2351" data-end="2354">
NGO takes action on a request (approve, reject, update notes).</p>
</li>
<li data-start="2420" data-end="2544">
<p data-start="2422" data-end="2544"><strong data-start="2422" data-end="2474">updateMedicationRequestStatus(requestId, status)</strong><br data-start="2474" data-end="2477">
Updates the status when a request moves through different stages.</p>
</li>
<li data-start="2546" data-end="2713">
<p data-start="2548" data-end="2610"><strong data-start="2548" data-end="2577">getMedicationStatistics()</strong><br data-start="2577" data-end="2580">
Provides breakdowns such as:</p>
<ul data-start="2613" data-end="2713">
<li data-start="2613" data-end="2650">
<p data-start="2615" data-end="2650">Total number of medication requests</p>
</li>
<li data-start="2653" data-end="2671">
<p data-start="2655" data-end="2671">Counts by status</p>
</li>
<li data-start="2674" data-end="2689">
<p data-start="2676" data-end="2689">Counts by NGO</p>
</li>
<li data-start="2692" data-end="2713">
<p data-start="2694" data-end="2713">Daily/weekly trends</p>
</li>
</ul>
</li>
<li data-start="2715" data-end="2790">
<p data-start="2717" data-end="2790"><strong data-start="2717" data-end="2755">deleteMedicationRequest(requestId)</strong><br data-start="2755" data-end="2758">
Removes a request permanently.</p>
</li>
</ul>
<hr data-start="2792" data-end="2795">
<h2 data-start="2797" data-end="2821">Medication Controller</h2>
<p data-start="2823" data-end="2926">Handles validation, permissions, response formatting, and links frontend requests to the service layer.</p>
<hr data-start="2928" data-end="2931">
<h2 data-start="2933" data-end="2956">Medication Endpoints</h2>
<h3 data-start="2958" data-end="2987">Create Medication Request</h3>
<p data-start="2988" data-end="3093"><strong data-start="2988" data-end="3036">POST /api/medication/createMedicationRequest</strong><br data-start="3036" data-end="3039">
<strong data-start="3039" data-end="3049">Roles:</strong> Patient<br data-start="3057" data-end="3060">
Creates a new medication request.</p>
<hr data-start="3095" data-end="3098">
<h3 data-start="3100" data-end="3131">Get All Medication Requests</h3>
<p data-start="3132" data-end="3252"><strong data-start="3132" data-end="3180">GET /api/medication/getAllMedicationRequests</strong><br data-start="3180" data-end="3183">
<strong data-start="3183" data-end="3193">Roles:</strong> Admin, NGO<br data-start="3204" data-end="3207">
Returns the full list of medication requests.</p>
<hr data-start="3254" data-end="3257">
<h3 data-start="3259" data-end="3291">Get Medication Request by ID</h3>
<p data-start="3292" data-end="3429"><strong data-start="3292" data-end="3351">GET /api/medication/getMedicationRequestById/:requestId</strong><br data-start="3351" data-end="3354">
<strong data-start="3354" data-end="3364">Roles:</strong> Admin, NGO, Patient<br data-start="3384" data-end="3387">
Fetches details of one medication request.</p>
<hr data-start="3431" data-end="3434">
<h3 data-start="3436" data-end="3463">Get Requests by Patient</h3>
<p data-start="3464" data-end="3615"><strong data-start="3464" data-end="3529">GET /api/medication/getMedicationRequestsByPatient/:patientId</strong><br data-start="3529" data-end="3532">
<strong data-start="3532" data-end="3542">Roles:</strong> Admin, Doctor, NGO<br data-start="3561" data-end="3564">
Shows all requests submitted by a specific patient.</p>
<hr data-start="3617" data-end="3620">
<h3 data-start="3622" data-end="3648">Get Requests by Status</h3>
<p data-start="3649" data-end="3800"><strong data-start="3649" data-end="3710">GET /api/medication/getMedicationRequestsByStatus/:status</strong><br data-start="3710" data-end="3713">
<strong data-start="3713" data-end="3723">Roles:</strong> Admin, NGO<br data-start="3734" data-end="3737">
Filter requests by status such as pending, delivered, rejected.</p>
<hr data-start="3802" data-end="3805">
<h3 data-start="3807" data-end="3830">Get Requests by NGO</h3>
<p data-start="3831" data-end="3958"><strong data-start="3831" data-end="3888">GET /api/medication/getMedicationRequestsByNGO/:ngoId</strong><br data-start="3888" data-end="3891">
<strong data-start="3891" data-end="3901">Roles:</strong> Admin, NGO<br data-start="3912" data-end="3915">
Lists all requests assigned to a given NGO.</p>
<hr data-start="3960" data-end="3963">
<h3 data-start="3965" data-end="3997">Get Requests by NGO + Status</h3>
<p data-start="3998" data-end="4144"><strong data-start="3998" data-end="4072">GET /api/medication/getMedicationRequestsByNGOAndStatus/:ngoId/:status</strong><br data-start="4072" data-end="4075">
<strong data-start="4075" data-end="4085">Roles:</strong> Admin, NGO<br data-start="4096" data-end="4099">
Filters requests for one NGO based on status.</p>
<hr data-start="4146" data-end="4149">
<h3 data-start="4151" data-end="4176">Medication Statistics</h3>
<p data-start="4177" data-end="4292"><strong data-start="4177" data-end="4224">GET /api/medication/getMedicationStatistics</strong><br data-start="4224" data-end="4227">
<strong data-start="4227" data-end="4237">Roles:</strong> Admin<br data-start="4243" data-end="4246">
Provides aggregated statistics for dashboards.</p>
<hr data-start="4294" data-end="4297">
<h3 data-start="4299" data-end="4324">NGO Handles a Request</h3>
<p data-start="4325" data-end="4461"><strong data-start="4325" data-end="4372">PUT /api/medication/handleMedicationRequest</strong><br data-start="4372" data-end="4375">
<strong data-start="4375" data-end="4385">Roles:</strong> NGO<br data-start="4389" data-end="4392">
Used when an NGO approves, rejects, or updates progress on a request.</p>
<hr data-start="4463" data-end="4466">
<h3 data-start="4468" data-end="4504">Update Medication Request Status</h3>
<p data-start="4505" data-end="4658"><strong data-start="4505" data-end="4569">PUT /api/medication/updateMedicationRequestStatus/:requestId</strong><br data-start="4569" data-end="4572">
<strong data-start="4572" data-end="4582">Roles:</strong> NGO<br data-start="4586" data-end="4589">
Updates the request’s workflow status (in-progress, delivered, etc.).</p>
<hr data-start="4660" data-end="4663">
<h3 data-start="4665" data-end="4694">Delete Medication Request</h3>
<p data-start="4695" data-end="4819"><strong data-start="4695" data-end="4756">DELETE /api/medication/deleteMedicationRequest/:requestId</strong><br data-start="4756" data-end="4759">
<strong data-start="4759" data-end="4769">Roles:</strong> Admin<br data-start="4775" data-end="4778">
Permanently removes a medication request.</p>
<!--EndFragment-->
</body>
</html>