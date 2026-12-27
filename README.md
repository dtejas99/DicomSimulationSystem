# DICOM Mini-PACS

A Java-based Mini-PACS (Picture Archiving and Communication System) project that demonstrates DICOM metadata processing, patient registration, radiology workflow management, and role-based access through a Spring Boot backend. The repository also contains a React-based workflow dashboard.

> **Project status:** Academic/demo implementation. The backend contains DICOM file parsing and a DICOM C-STORE sender workflow. The React dashboard currently manages its workflow data in client-side React context and includes simulated scan previews; it is not yet fully integrated with the backend APIs.

## Overview

The application models a basic medical imaging workflow:

1. Reception staff register a patient.
2. A neurologist reviews the patient and records clinical notes and scan requirements.
3. A radiologist handles the scan request and initiates DICOM upload/transfer.
4. The backend reads DICOM attributes, associates imaging data with patient information, and stores metadata in MySQL.
5. The neurologist can retrieve DICOM records associated with a patient.

The backend uses **dcm4che** to read and write DICOM datasets and invokes the dcm4che `storescu` utility to send a DICOM file to a Storage SCP.

## Key Features

- Patient registration and workflow status management.
- Separate backend endpoints for STAFF, NEUROLOGIST, and RADIOLOGIST roles.
- Spring Security HTTP Basic authentication and method-level role checks.
- DICOM dataset parsing using dcm4che.
- Extraction of patient and study attributes such as Patient Name, Patient ID, Patient Age, Patient Sex, Study Date, and Modality.
- Creation of a DICOM dataset populated with patient/RIS information.
- DICOM C-STORE transmission through the dcm4che `storescu` command-line utility.
- Persistence of patient, DICOM metadata, and user records using Spring Data JPA and MySQL.
- React dashboard pages for registration, neurologist review, radiologist workflow, and scan viewing.

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | Java 17, Spring Boot 4.0.3 |
| REST API | Spring Boot Web |
| Persistence | Spring Data JPA, Hibernate |
| Database | MySQL |
| DICOM processing | dcm4che 5.34.2 |
| Security | Spring Security, HTTP Basic authentication |
| Frontend | React 19, React Router 7 |
| Frontend tooling | Vite 8, JavaScript, CSS |
| Build tools | Maven, npm |

## Architecture

```text
React Dashboard
      |
      | REST requests (backend API)
      v
Spring Boot Backend
      |
      +-- Controller Layer
      |      DicomController
      |
      +-- Service Layer
      |      RisDicomService
      |      DicomService
      |      ScuService
      |      CustomUserDetailsService
      |
      +-- Repository Layer
      |      RisRepository
      |      DicomRepository
      |      UserRepository
      |
      +-- Spring Data JPA / Hibernate
      |      |
      |      v
      |    MySQL (dicom_db)
      |
      +-- dcm4che storescu
             |
             | DICOM C-STORE
             v
        Storage SCP
        (configured as STORESCP@localhost:11112)
```

The repository has separate `backend` and `frontenddicom/my-app` directories. The frontend currently uses a React context (`PatientContext`) for its interactive workflow state. Backend integration should be completed before treating the dashboard as a live client of the Spring Boot API.

## Repository Structure

```text
Dicomfinalproject/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/dicom/backend/
│   │   │   │   ├── config/
│   │   │   │   │   └── SecurityConfig.java
│   │   │   │   ├── controller/
│   │   │   │   │   └── DicomController.java
│   │   │   │   ├── DTO/
│   │   │   │   ├── model/
│   │   │   │   │   ├── DicomData.java
│   │   │   │   │   ├── RisPatient.java
│   │   │   │   │   └── User.java
│   │   │   │   ├── repository/
│   │   │   │   ├── service/
│   │   │   │   ├── BackendApplication.java
│   │   │   │   └── DicomRunner.java
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   ├── test/
│   │   ├── pom.xml
│   │   └── Viewer.html
│   └── ...
├── frontenddicom/
│   └── my-app/
│       ├── src/
│       │   ├── components/
│       │   ├── context/
│       │   ├── pages/
│       │   ├── App.jsx
│       │   └── main.jsx
│       ├── package.json
│       └── vite.config.js
└── README.md
```

## Backend Workflow

### 1. Patient registration

The STAFF role registers a patient through the receptionist endpoint. The backend sets the initial workflow status to `REGISTERED`.

### 2. Neurologist review

The NEUROLOGIST role retrieves patients assigned to the neurologist and updates clinical notes, modality, age, and gender as applicable. The workflow status is changed to `SCAN_REQUESTED`.

### 3. Radiologist DICOM processing

The RADIOLOGIST role retrieves pending scan requests and submits a patient ID with a local DICOM file path.

The backend then:

1. Looks up the patient in the RIS patient table.
2. Reads the supplied DICOM dataset.
3. Updates selected DICOM attributes using the patient/RIS record.
4. Generates a new SOP Instance UID.
5. Writes the updated dataset to a new `.dcm` file.
6. Calls dcm4che `storescu` to transmit the file to the configured Storage SCP.
7. On successful transfer, processes the generated file and saves its metadata in the database.
8. Updates the patient workflow status to `DICOM_UPLOADED`.

### 4. DICOM retrieval

The NEUROLOGIST role can retrieve DICOM metadata records for a specific patient using the patient-specific endpoint.

## REST API

All controller endpoints use the `/dicom` base path.

| Method | Endpoint | Required role | Purpose |
|---|---|---|---|
| POST | `/dicom/receptionist/register` | STAFF | Register a patient |
| GET | `/dicom/neurologist/patients` | NEUROLOGIST | Retrieve neurologist patient queue |
| POST | `/dicom/neurologist/update` | NEUROLOGIST | Update clinical details and request a scan |
| GET | `/dicom/radiologist/pending` | RADIOLOGIST | Retrieve pending scan requests |
| POST | `/dicom/radiologist/upload` | RADIOLOGIST | Process and send a DICOM file |
| GET | `/dicom/neurologist/dicom/{patientId}` | NEUROLOGIST | Retrieve DICOM metadata for a patient |

### Example requests

**Register a patient**

`POST /dicom/receptionist/register`

```json
{
  "patientId": "P1001",
  "patientName": "Sample Patient",
  "patientAge": 35,
  "patientGender": "M",
  "studyDate": "20261227",
  "modality": "MR",
  "assignedDoctor": "Neurologist"
}
```

**Update neurologist details**

`POST /dicom/neurologist/update`

```json
{
  "patientId": "P1001",
  "notes": "Clinical notes for the scan request",
  "modality": "MR",
  "patientAge": 35,
  "patientGender": "M"
}
```

**Submit a DICOM file for processing**

`POST /dicom/radiologist/upload`

```json
{
  "patientId": "P1001",
  "filePath": "C:/dicom-files/sample.dcm"
}
```

The upload endpoint accepts a **server-side file path** in JSON; it is not a multipart file-upload endpoint.

For protected endpoints, configure HTTP Basic credentials for a user whose database role matches the required role. The user entity stores `username`, `password`, and `role`.

## Database

Create the MySQL database before starting the backend:

```sql
CREATE DATABASE dicom_db;
```

The backend maps the following entity types:

| Entity | Table | Purpose |
|---|---|---|
| `RisPatient` | `ris_patient` | Patient/RIS information and workflow status |
| `DicomData` | `dicom_data` | Extracted DICOM metadata and file path |
| `User` | `users` | User credentials and role |

The application currently uses `spring.jpa.hibernate.ddl-auto=update`, so Hibernate updates the mapped schema at startup. For a production deployment, use controlled database migrations instead.

## Prerequisites

Install the following:

- JDK 17
- MySQL Server
- Maven (or use the included Maven wrapper)
- Node.js and npm
- dcm4che 5.34.2 distribution, including the `storescu` utility
- A DICOM Storage SCP reachable at the configured host, port, and AE Title

## Setup and Run

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Dicomfinalproject
```

### 2. Configure MySQL

Create the database:

```sql
CREATE DATABASE dicom_db;
```

Open:

`backend/src/main/resources/application.properties`

Update the database credentials for your local MySQL installation:

```properties
spring.application.name=backend

spring.datasource.url=jdbc:mysql://localhost:3306/dicom_db
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Do not commit real database passwords or other secrets. Use environment variables or an external configuration for shared deployments.

### 3. Configure dcm4che paths and Storage SCP

The current source contains machine-specific Windows paths. Before running the DICOM workflow, update the paths in:

- `DicomService.java` — DICOM storage directory.
- `RisDicomService.java` — output directory for generated DICOM files.
- `ScuService.java` — location of `storescu.bat`.

Also ensure that a Storage SCP is running and listening with the AE Title `STORESCP` on `localhost:11112`, or change the destination in `ScuService.java` to match your environment.

The dcm4che `storescu` utility acts as the SCU (sender); it does not start the receiving SCP.

### 4. Run the backend

From the `backend` directory:

**Windows**

```powershell
.\mvnw.cmd spring-boot:run
```

**macOS/Linux**

```bash
./mvnw spring-boot:run
```

Alternatively, use an installed Maven version:

```bash
mvn spring-boot:run
```

> **Startup note:** `DicomRunner` implements `CommandLineRunner` and waits for console input to send DICOM files. This interactive runner is part of the current source. If you want to run the backend as a normal API service without a console prompt, disable or refactor this runner before startup.

### 5. Run the frontend

Open a second terminal:

```bash
cd frontenddicom/my-app
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`).

Build the frontend for production:

```bash
npm run build
```

## Security Notes

This repository is a learning/demo implementation and should not be deployed with real patient data in its current form.

- `SecurityConfig` currently uses `NoOpPasswordEncoder`, which does not securely hash passwords. Replace it with a strong password encoder such as BCrypt before deployment.
- Configure credentials through environment variables or a secrets manager; do not commit passwords.
- Review and restrict CORS, CSRF, transport security, and endpoint authorization before exposing the application.
- The DICOM and generated-file paths are currently hard-coded and should be externalized into configuration.
- Use synthetic or de-identified DICOM files for development and demonstrations. Medical data is sensitive.

## Current Limitations

- The frontend workflow state is held in React context; the UI is not yet wired end-to-end to the Spring Boot REST endpoints.
- The radiologist dashboard creates a demo image preview for DICOM files rather than decoding the actual DICOM pixel data in the browser.
- The backend DICOM upload endpoint receives a local file path rather than accepting a file upload.
- DICOM sender, storage directories, and SCP destination use machine-specific configuration that must be updated.
- The current security configuration is suitable only for local experimentation, not production use.
- The included test source does not currently provide a comprehensive automated test suite.

## Future Enhancements

- Connect the React frontend to the Spring Boot APIs.
- Implement multipart DICOM upload and configurable storage management.
- Externalize DICOM networking settings (calling/called AE Titles, host, and port).
- Add a managed Storage SCP service and transfer-status monitoring.
- Replace demo scan previews with actual DICOM image decoding and viewing.
- Introduce secure password hashing and more comprehensive authorization tests.
- Add validation, exception handling, logging, and automated integration tests.
- Add database migration management and deployment configuration.

## Disclaimer

This project is developed for educational and demonstration purposes. It is not a certified medical device or a production-ready PACS. It must not be used for clinical diagnosis, treatment decisions, or storage of identifiable patient data.

---

**Note:** Replace `<YOUR_GITHUB_REPOSITORY_URL>` with your repository URL after creating the GitHub repository.
