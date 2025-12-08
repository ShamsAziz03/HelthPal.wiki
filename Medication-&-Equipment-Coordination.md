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
