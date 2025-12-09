# HealthPal
# Welcome to the HealthPal wiki!
---
# Overview
A comprehensive digital healthcare platform providing Palestinians with access to medical support, remote consultations, medicine coordination, and donation-driven treatment sponsorships.
# Key Objectives:
1. Expand access to healthcare through remote consultations and verified medical support.
2.Enable transparent medical sponsorships with real-time updates for donors.
Coordinate medications and equipment between patients, NGOs, and volunteers efficiently.
3.Provide mental health support through therapy sessions and trauma-focused services.
4.Strengthen collaboration between doctors, donors, NGOs, and patients on one secure platform.
---
# Technology Stack
## Backend Technologies
* Node.js - JavaScript runtime for server-side development
* MySQL 3.15.3 - MySQL client for Node.js with promise support
* JWT (jsonwebtoken 9.0.2) - Secure token-based authentication and authorization
* bcryptjs 3.0.3 - Password hashing and cryptographic security
* Axios 1.13.2 - HTTP client for external API integrations
* UUID 8.3.2 - Unique identifier generation
* dotenv 17.2.3 - Environment variable management
* Nodemon 3.1.10 - Development server with auto-reload capability
## Database
* MySQL - Relational database management system for data persistence
---
# Key Features
### For Patients
- **Remote Medical Consultations**: Book virtual appointments with qualified doctors across multiple specialties
- **Low-Bandwidth Support**: Audio-only calls and asynchronous messaging for areas with limited connectivity
- **Medical Translation**: Integrated Arabic ↔ English translation for international doctor-patient communication
- **Treatment Sponsorship**: Access crowdfunded medical treatments including surgeries, cancer care, dialysis, and rehabilitation
- **Medication Coordination**: Request critical medications with delivery matching from NGOs and volunteers
- **Health Education**: Access localized health guides, public alerts, and educational content
- **Mental Health Support**: Trauma counseling, support groups, and anonymous therapy chat services

### For Doctors
- **Professional Profile**: Showcase expertise, certifications, and specializations
- **Consultation Management**: Schedule and conduct virtual consultations with patients
- **Medical Records Access**: View patient histories and medical information securely
- **Transparent Feedback**: Provide detailed consultation notes and treatment recommendations

### For Donors
- **Treatment Sponsorship**: Fund specific medical cases with full transparency
- **Donation Dashboard**: Track where contributions are allocated with invoices and receipts
- **Patient Impact**: Receive updates on patient recovery and treatment progress
- **Verified Cases**: Access verified patient profiles with complete medical history

### For NGOs & Medical Missions
- **Organization Dashboard**: Manage medical missions, equipment registries, and volunteer coordination
- **Equipment Tracking**: Maintain inventory of oxygen tanks, wheelchairs, dialysis machines, and other medical equipment
- **Crowdsourced Resources**: Share surplus medicines and tools from hospitals and pharmacies
- **Mission Scheduling**: Coordinate surgical camps and specialist visits
- **Volunteer Management**: Register international doctors and coordinate availability

### For Administrators
- **Platform Management**: Oversee user verification, doctor credentials, and NGO partnerships
- **Quality Control**: Monitor consultations, user feedback, and safety compliance
- **Analytics & Reporting**: Generate comprehensive usage reports and platform statistics
- **Content Management**: Manage health education resources, guidelines, and public health alerts

---
# System Architecture

HealthPal follows a **RESTful API Architecture** with a layered design pattern for optimal separation of concerns and scalable communication:

**API Layer**: Node.js server handling HTTP requests and implementing RESTful endpoints for all platform features.

- **Routes**: Organize endpoints by feature (consultations, donations, medications, missions, mental health, etc.)
- **Controllers**: Handle incoming requests, validate inputs, and orchestrate business logic
- **Services**: Encapsulate business logic, database operations, and external API integrations
- **Middleware**: Authentication (JWT), error handling, request validation, and logging
- **Database Layer**: MySQL with structured schemas for users, consultations, donations, medical records, and more

---
# Why Node.js & a Layered Architecture?

We chose Node.js because it’s fast, lightweight, and great at handling many requests at the same time , perfect for a platform like HealthPal where patients, doctors, and NGOs interact constantly. It also lets our team work with one language across the entire project, making development faster and smoother.

Using a layered architecture keeps everything clean and organized. Each part of the system has its own job, which makes the code easier to understand, update, and scale as HealthPal grows. This structure helps us build new features without breaking old ones and ensures the platform stays reliable for everyone who depends on it.
---
## Project Structure

```
healthpal/
├── node_modules/                # Project dependencies
├── routes/                       # API route definitions
│   ├── userRoutes.js
│   ├── bookingRoutes.js
│   ├── ngoRoutes.js
│   ├── missionRoutes.js
│   ├── healtheducationRoutes.js
│   ├── equipmentRoutes.js
│   ├── medicationRoutes.js
│   ├── publicHealthAlertRoutes.js
│   ├── collaborationRoutes.js
│   ├── supportGroupRoutes.js
│   ├── drAvailabilityRoutes.js
│   │
│   ├── medicalSponsorshipSystem/
│   │   ├── sponsorshipRoutes.js
│   │   ├── medicalRecordRoutes.js
│   │   ├── invoiceRoutes.js
│   │   ├── transactionRoutes.js
│   │   ├── patientUpdateRoutes.js
│   │   └── patientFeedbackRoutes.js
│   │
│   ├── remoteMedicalConsultations/
│   │   ├── consultaionRoutes.js
│   │   ├── bookingRequestRoutes.js
│   │   ├── sessionRoutes.js
│   │   ├── doctorConsultationRoutes.js
│   │   ├── chatConsultationRoutes.js
│   │   └── translationRoutes.js
│   │
│   └── MentalHealth&TraumaSupport/
│       ├── therapySessionRoutes.js
│       └── therapyChattingRoutes.js
│
├── services/
│   └── ngoVerifyService.js        # Business logic for NGO verification
│
├── .env                           # Environment variables (not in git)
├── .env.example                   # Example environment file
├── .gitignore                     # Git ignore rules
├── package.json                   # Project dependencies
├── server.js                      # Application entry point
└── README.md
```
## root directory
* Contains the main configuration and startup files for HealthPal:
* server.js starts the Express server.
* package.json manages dependencies and scripts.
* .env / .env.example store and document environment variables.
* node_modules/ holds all installed NPM packages.
* README.md provides project documentation.

## routes/
This is the core folder for all API endpoints. Each subfolder or file represents a feature area of HealthPal. Routes only define what endpoints exist; the logic is delegated to services or future controllers.

### General API Routes
Handles core features such as users, doctor availability, bookings, NGOs, health education, medications, equipment, public health alerts, support groups, and collaborations.

### medicalSponsorshipSystem/
Contains all routes related to the medical sponsorship workflow, including sponsorships, invoices, medical records, patient updates, transactions, and feedback.
### remoteMedicalConsultations/
Groups all API routes for virtual consultations: session management, chat consultations, doctor–patient interactions, translation support, and booking requests.
### MentalHealth&TraumaSupport/
Focused on mental health features, including therapy sessions and chat-based trauma support.

## services/
Contains backend business logic.
Currently includes:
ngoVerifyService — handles NGO verification, validation, and related operations.
Services help keep the code modular and prevent routes from becoming too large or complex.
### Other important root items
* .gitignore: Specifies which files Git should ignore.

* server.js: Entry point that initializes Express, middleware, and routes.

* package.json: Dependency definitions and project scripts.
---
# List of APIs
The API is fully tested using Postman. You can explore the complete API through the following Postman collections once the backend is running:

## Community & Mental Health API Collection
(Partnerships, NGO missions, doctor availability, collaborations, bookings, mental health, therapy sessions, support groups, and more)  
[Access the Community & Mental Health API Collection](https://www.postman.com/aya888/team-workspace/collection/43107483-4ec6fb86-2a8a-4b51-93bb-a0fd90689264?action=share&creator=43107483)

## Medical & User Management API Collection
(Medication requests, equipment, health alerts, health education, remote consultations, medical sponsorship system, users, and more)  
[Access the Medical & User Management API Collection](https://eng-yara-s-team.postman.co/workspace/Team-Workspace~a2164a9f-dfd3-41f4-8542-1584c188a27d/folder/47929313-0184389d-1049-461b-a73b-00896b96fe03?action=share&creator=49958309&ctx=documentation)


# UML Diagram 
<img width="1400" height="600" alt="0F999926-82F7-4A97-A711-A16AD0659DCC" src="https://github.com/user-attachments/assets/9cabfbd1-75ec-45b9-8fda-7a16fa5d3613" />
