# VitalSync

> **Unified Electronic Health Record (EHR) & Hospital Management Dashboard** — connecting doctors and patients with conflict-free scheduling, longitudinal medical timelines, prescription lifecycle tracking, and real-time availability.

[![Track](https://img.shields.io/badge/Track-Fullstack%20(Java%20FSD)-0F766E?style=flat-square)](#designated-track)
[![Frontend](https://img.shields.io/badge/Frontend-React%2018%20%2B%20Vite-3B82F6?style=flat-square)](#tech-stack)
[![Backend](https://img.shields.io/badge/Backend-Java%2021%20%2B%20Spring%20Boot%203-16A34A?style=flat-square)](#tech-stack)
[![Database](https://img.shields.io/badge/Database-MongoDB%20Atlas-10B981?style=flat-square)](#tech-stack)
[![Realtime](https://img.shields.io/badge/Realtime-WebSocket%20(STOMP)-7C3AED?style=flat-square)](#tech-stack)
[![Status](https://img.shields.io/badge/Phase-Module%201%20Blueprint-F59E0B?style=flat-square)](#5-week-capstone-roadmap)

**Repository:** `prodesk-capstone-vitalsync`  
**Designated Track:** Fullstack (Java FSD)

---

## Table of Contents

- [High-Level Description](#high-level-description)
- [Problem Statement & Target Users](#problem-statement--target-users)
- [Designated Track](#designated-track)
- [Tech Stack](#tech-stack)
- [Prioritized Core Features](#prioritized-core-features)
- [User Roles & Permission Matrix](#user-roles--permission-matrix)
- [Planned REST API Endpoints](#planned-rest-api-endpoints)
- [UI/UX Design & Wireframes](#uiux-design--wireframes)
- [System Architecture & Database Schema](#system-architecture--database-schema)
- [5-Week Capstone Roadmap](#5-week-capstone-roadmap)
- [Repository Structure](#repository-structure)

---

## High-Level Description

**VitalSync** is a fullstack Healthcare EHR (Electronic Health Record) and hospital management dashboard designed to streamline clinical workflows and patient engagement. It provides role-isolated portals for **Doctors** and **Patients**, enforcing strict appointment conflict detection, presenting chronological patient medical history timelines, tracking prescription lifecycles (`Active`, `Completed`, `Expired`, `Cancelled`), and broadcasting live doctor availability over WebSockets.

---

## Problem Statement & Target Users

### Problem Statement
Small-to-mid-sized clinics and outpatient departments frequently rely on fragmented spreadsheets, disconnected scheduling tools, and static paper records. This fragmentation leads to:
1. **Double-booked appointments** due to lack of atomic conflict checks.
2. **Incomplete clinical context** when patient visit notes, vitals, and diagnoses are scattered across systems.
3. **Prescription ambiguity** where patients and providers lack clear visibility into whether a medication is currently active, completed, expired, or cancelled.
4. **Opaque provider availability**, forcing patients and staff to make manual calls to check whether a doctor is currently available, in consultation, or offline.

### Target Users

| User Persona | Primary Goals | Key Pain Points Addressed |
| :--- | :--- | :--- |
| **Doctor** | Manage daily appointments, review longitudinal patient history before consultations, issue/update prescriptions, and toggle live availability status. | Eliminates schedule collisions, surfaces complete patient context in one timeline, and automates prescription state management. |
| **Patient** | Discover available doctors in real time, book non-conflicting appointment slots, inspect personal medical history, and track active/past prescriptions. | Prevents wasted trips from outdated availability, provides 24/7 self-service access to clinical records, and clarifies medication status. |

---

## Designated Track

- **Track:** Fullstack (Java FSD)
- **Scope:** End-to-end architecture spanning a React 18 SPA frontend, a Spring Boot 3 REST + STOMP WebSocket backend, MongoDB Atlas persistence, JWT-based stateless security, and cloud deployment across Vercel and Render.

---

## Tech Stack

| Layer | Technology | One-Line Justification |
| :--- | :--- | :--- |
| **Frontend** | React 18 + Vite | Provides fast HMR development and a component-driven SPA architecture for responsive clinical dashboards. |
| **Styling** | Tailwind CSS | Enables rapid, consistent utility-first UI styling with clean design-token control. |
| **Animations** | Framer Motion | Delivers smooth, accessible transitions for timeline expansions, modals, and status indicators. |
| **Data Visualization** | Recharts | Renders lightweight, declarative SVG charts for vitals trends, appointment volume, and prescription analytics. |
| **Routing** | React Router | Handles declarative client-side routing with role-guarded private routes for Doctor and Patient views. |
| **State Management** | Zustand | Offers minimal-boilerplate global state for auth sessions, live availability, and UI filters. |
| **Backend Language** | Java 21 | Supplies modern LTS language features (records, pattern matching, virtual threads support) with strong type safety. |
| **Backend Framework** | Spring Boot 3 (Web, Security, Validation) | Accelerates production-grade REST APIs, declarative request validation, and filter-chain security. |
| **ODM / Persistence** | Spring Data MongoDB | Simplifies repository abstractions and document mapping for flexible EHR and timeline schemas. |
| **Authentication** | JWT Auth | Enables stateless, role-scoped authentication across REST endpoints and WebSocket handshakes. |
| **Boilerplate Reduction** | Lombok | Eliminates repetitive getters, builders, and constructors in Java domain models and DTOs. |
| **Build Tool** | Maven | Standardizes dependency resolution, build lifecycles, and multi-environment packaging. |
| **Database** | MongoDB Atlas | Stores semi-structured clinical timelines, prescriptions, and schedules in a managed, scalable cloud cluster. |
| **Real-Time** | Spring WebSocket (STOMP) | Pushes live doctor availability updates (`AVAILABLE`, `IN_CONSULTATION`, `OFFLINE`) to connected clients without polling. |
| **Frontend Hosting** | Vercel | Provides zero-config CI/CD previews and edge-cached static delivery for the Vite build. |
| **Backend Hosting** | Render | Hosts containerized/Maven Spring Boot services with managed TLS and environment variable injection. |
| **Design & Diagrams** | Figma, dbdiagram.io / Draw.io | Supports collaborative UI wireframing in Figma and clear entity-relationship/architecture diagramming. |

---

## Prioritized Core Features

### P0 — Must-Have (MVP Foundation)
1. **Role-Based Access Control (Doctor & Patient)**
   - *Acceptance Criteria:* Users can register and log in via `/api/auth/*`; JWT tokens carry role claims (`ROLE_DOCTOR` / `ROLE_PATIENT`); unauthorized access to role-restricted endpoints returns `403 Forbidden`; frontend routes redirect unauthenticated or wrong-role users appropriately.
2. **Appointment Scheduling with Conflict Detection**
   - *Acceptance Criteria:* Patients can book an available time slot with a selected doctor; backend rejects overlapping bookings for the same doctor within the requested time window with `409 Conflict` (no double-booking); doctors and patients can view and cancel/update their own appointments.
3. **Medical History Timeline per Patient**
   - *Acceptance Criteria:* Each patient has a chronological timeline of clinical encounters (date, attending doctor, diagnosis, vitals, clinical notes); doctors can append new encounter entries for their patients; patients can view their own timeline in read-only mode.

### P1 — High-Priority (Core Clinical & Real-Time Experience)
4. **Prescription Viewing & Lifecycle States**
   - *Acceptance Criteria:* Prescriptions display medication name, dosage, frequency, start/end dates, prescribing doctor, and one of four explicit states: `Active`, `Completed`, `Expired`, or `Cancelled`; doctors can issue prescriptions and transition states; patients can filter and view their prescriptions by state.
5. **Real-Time Doctor Availability Tracking**
   - *Acceptance Criteria:* Doctors can toggle their live status (`AVAILABLE`, `IN_CONSULTATION`, `OFFLINE`); changes persist and broadcast immediately over Spring WebSocket (STOMP `/topic/availability`) so patient dashboards update without page refresh.

### P2 — Polish & Analytics (Dashboard Insights)
6. **Clinical & Operational Analytics Widgets**
   - *Acceptance Criteria:* Doctor dashboard displays appointment counts by status and daily schedule load using Recharts; Patient dashboard surfaces vitals trends (e.g., BP/heart rate across timeline entries) and active prescription reminders.

---

## User Roles & Permission Matrix

| Capability / Resource | Doctor (`ROLE_DOCTOR`) | Patient (`ROLE_PATIENT`) |
| :--- | :---: | :---: |
| Register / Login / Refresh Profile | ✅ | ✅ |
| View Live Doctor Availability | ✅ | ✅ |
| Update Own Availability Status | ✅ | ❌ |
| Book Appointment | ❌ *(or on behalf if extended)* | ✅ (Self only) |
| View Appointments | ✅ (Own schedule) | ✅ (Own bookings) |
| Update Appointment Status (Confirm / Complete / Cancel) | ✅ (Own schedule) | ✅ (Cancel own only) |
| View Patient Medical History Timeline | ✅ (Assigned / consulted patients) | ✅ (Self only, read-only) |
| Add Medical History / Encounter Entry | ✅ | ❌ |
| View Prescriptions | ✅ (Issued by self / patient chart) | ✅ (Self only) |
| Create / Update Prescription State (`Active`, `Completed`, `Expired`, `Cancelled`) | ✅ | ❌ |

---

## Planned REST API Endpoints

> **Base URL:** `/api/v1`  
> **Real-Time WebSocket Endpoint:** `/ws` (STOMP broker topic: `/topic/availability`, app prefix: `/app`)

### Authentication & Users
| Method | Path | Role | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/register` | Public | Register a new Doctor or Patient account |
| `POST` | `/api/v1/auth/login` | Public | Authenticate credentials and issue JWT |
| `GET` | `/api/v1/auth/me` | Doctor, Patient | Retrieve currently authenticated user profile |
| `GET` | `/api/v1/doctors` | Doctor, Patient | List doctors with specialty and current availability |
| `PATCH` | `/api/v1/doctors/availability` | Doctor | Update authenticated doctor's availability status |

### Appointments (Conflict-Safe)
| Method | Path | Role | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/appointments` | Patient | Book a new appointment (validates no slot overlap) |
| `GET` | `/api/v1/appointments` | Doctor, Patient | List appointments scoped to the authenticated user |
| `GET` | `/api/v1/appointments/{id}` | Doctor, Patient | Get details for a specific appointment |
| `PATCH` | `/api/v1/appointments/{id}/status` | Doctor, Patient | Update appointment status (e.g., `CONFIRMED`, `COMPLETED`, `CANCELLED`) |

### Medical History Timeline
| Method | Path | Role | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/patients/{patientId}/timeline` | Doctor, Patient *(self)* | Fetch chronological medical history entries for a patient |
| `POST` | `/api/v1/patients/{patientId}/timeline` | Doctor | Append a new clinical encounter / vitals entry |
| `GET` | `/api/v1/patients/{patientId}/timeline/{entryId}` | Doctor, Patient *(self)* | Retrieve a single medical history entry |

### Prescriptions
| Method | Path | Role | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/prescriptions` | Doctor | Issue a new prescription (initial state: `Active`) |
| `GET` | `/api/v1/prescriptions` | Doctor, Patient | List prescriptions (filterable by state: `Active`, `Completed`, `Expired`, `Cancelled`) |
| `GET` | `/api/v1/prescriptions/{id}` | Doctor, Patient *(self)* | Get detailed prescription record |
| `PATCH` | `/api/v1/prescriptions/{id}/status` | Doctor | Transition prescription state (`Completed`, `Expired`, `Cancelled`) |

---

## UI/UX Design & Wireframes

**Design Direction:** *"Medical glassmorphism meets aurora"* — deep navy/ink base (`#0B1020`), teal-to-violet aurora gradients, frosted glass cards (`backdrop-filter: blur(18px)`), soft active glows, and full Dark/Light mode support.
- **Typography:** `Plus Jakarta Sans` (headings) + `Inter` (body)
- **Micro-Interactions:** Pulsing live doctor availability dots, card hover lift, smooth transitions, and shimmering skeleton loaders
- **Responsive Breakpoints:** Desktop (`1440px`) and Mobile (`390px`)
- **Design System Spec:** [`docs/wireframes/DESIGN_SYSTEM.md`](docs/wireframes/DESIGN_SYSTEM.md)
- **Figma Prototype:** [https://www.figma.com/design/EsSu1otfVvZGfLD59QAnnA/VitalSync---UI-UX?node-id=2-1683&t=OsIePBS7jaHUQfYD-1]

### High-Fidelity HTML/CSS Wireframes
| Screen | File | Highlights |
| :--- | :--- | :--- |
| **Auth (Login / Register)** | [`docs/wireframes/01-auth.html`](docs/wireframes/01-auth.html) | Split layout, animated aurora & ECG pulse-line motif, Doctor/Patient role toggle |
| **Doctor Dashboard** | [`docs/wireframes/02-doctor-dashboard.html`](docs/wireframes/02-doctor-dashboard.html) | Today's appointments, patient queue, live availability toggle, stat cards, weekly chart |
| **Patient Dashboard** | [`docs/wireframes/03-patient-dashboard.html`](docs/wireframes/03-patient-dashboard.html) | Upcoming appointments, active prescriptions, health summary, quick-book CTA |
| **Appointment Scheduling** | [`docs/wireframes/04-appointment-scheduling.html`](docs/wireframes/04-appointment-scheduling.html) | Calendar + doctor slot picker with live pulsing availability dots & conflict states |
| **Patient Detail & Timeline** | [`docs/wireframes/05-patient-detail.html`](docs/wireframes/05-patient-detail.html) | Vertical medical history timeline, 4 prescription states (`Active`, `Completed`, `Expired`, `Cancelled`), vitals chart |

---

## System Architecture & Database Schema

- **Figma Wireframes & Design System:** [https://www.figma.com/design/EsSu1otfVvZGfLD59QAnnA/VitalSync---UI-UX?node-id=2-1683&t=OsIePBS7jaHUQfYD-1]
- **Architecture Sources:** [`docs/architecture.mmd`](docs/architecture.mmd) · [`docs/erd.dbml`](docs/erd.dbml) · [`docs/erd.mmd`](docs/erd.mmd) · [`docs/erd.svg`](docs/erd.svg)

### High-Level System Architecture

![System Architecture](docs/architecture.png)

### JWT + RBAC Security Filter Chain Flow
1. **Authentication:** Client submits credentials to `POST /api/v1/auth/login`; `AuthController` verifies BCrypt password hashes against `Users` and issues a signed stateless **JWT** containing `sub` (userId), `role` (`ROLE_DOCTOR` or `ROLE_PATIENT`), and `exp`.
2. **Stateless Request Filtering:** Every protected REST call (and `/ws` STOMP handshake) passes through `CorsFilter` → `JwtAuthenticationFilter`, which validates the `Authorization: Bearer <JWT>` signature/expiry and populates `SecurityContextHolder`.
3. **Role-Based Access Control (RBAC):** Spring Security enforces route-level rules and method-level `@PreAuthorize("hasRole('DOCTOR')")` / `@PreAuthorize("hasRole('PATIENT')")` checks, returning `401 Unauthorized` for missing/invalid tokens and `403 Forbidden` for cross-role access.

### Entity-Relationship Diagram (ERD)

![ERD](docs/erd.png)

### MongoDB Collections Summary

| Collection | Key Fields & Indexes | Relationship Strategy (Reference vs. Embedded) |
| :--- | :--- | :--- |
| **`Users`** | `_id`, `email` *(unique)*, `passwordHash`, `fullName`, `role`, `isActive` | **Root Identity:** Referenced 1:1 by profile collections to isolate credentials from clinical data. |
| **`DoctorProfiles`** | `_id`, `userId` *(unique)*, `licenseNumber` *(unique)*, `specialty`, `liveStatus` (`AVAILABLE`/`IN_CONSULTATION`/`OFFLINE`) | **Referenced (`userId`):** Keeps provider metadata and live status separate from auth records. |
| **`PatientProfiles`** | `_id`, `userId` *(unique)*, `patientCode` *(unique)*, `bloodGroup`, `allergies[]`, `emergencyContact{}` | **Hybrid:** References `Users` 1:1; **embeds** `allergies` & `emergencyContact` as bounded per-patient subdocuments. |
| **`AvailabilitySlots`** | `_id`, `doctorId`, `slotDate`, `startTime`, `endTime`, `isBooked`; **Unique:** `(doctorId, startTime, endTime)` | **Referenced (`doctorId`):** Enforces atomic conflict-free slot locking without mutating large doctor documents. |
| **`Appointments`** | `_id`, `patientId`, `doctorId`, `slotId` *(unique)*, `startTime`, `endTime`, `status`; **Idx:** `(doctorId, startTime, endTime)` | **Referenced:** Connects `PatientProfiles`, `DoctorProfiles`, and `AvailabilitySlots` for fast overlap conflict queries. |
| **`MedicalRecords`** | `_id`, `patientId`, `doctorId`, `appointmentId`, `visitDate`, `diagnosis`, `vitals{}`, `attachments[]`; **Idx:** `(patientId, visitDate)` | **Hybrid:** Top-level collection (referenced by `patientId`) to avoid 16MB doc limits; **embeds** point-in-time `vitals` snapshot. |
| **`Prescriptions`** | `_id`, `patientId`, `doctorId`, `medicalRecordId`, `medicationName`, `state` (`Active`\|`Completed`\|`Expired`\|`Cancelled`) | **Referenced:** Decoupled from `MedicalRecords` so patients/doctors can filter and transition states independently. |
| **`Notifications`** | `_id`, `userId`, `type`, `title`, `isRead`, `referenceId`; **TTL Index:** `createdAt` (90 days) | **Referenced (`userId`):** High-volume alert stream kept separate from `Users` with automatic TTL cleanup. |

### Spring Boot Backend Package Structure
Located under `backend/src/main/java/com/vitalsync/ehr/`:
- `config/` — MongoDB auditing, CORS, OpenAPI/Swagger, and WebSocket STOMP broker configuration.
- `controller/` — REST endpoints (`AuthController`, `DoctorController`, `AppointmentController`, `MedicalRecordController`, `PrescriptionController`).
- `dto/` — Request/response records and Jakarta Bean Validation payloads.
- `exception/` — Global `@RestControllerAdvice` handler and domain exceptions (e.g., `SlotConflictException` → `409 Conflict`).
- `model/` — `@Document` entities, embedded subdocuments, and enums (`Role`, `PrescriptionState`, `AvailabilityStatus`).
- `repository/` — `MongoRepository` interfaces with custom overlap and timeline queries.
- `security/` — `SecurityFilterChain`, `JwtTokenProvider`, `JwtAuthenticationFilter`, and `UserDetailsServiceImpl`.
- `service/` — Business logic, atomic appointment conflict detection, prescription state transitions, and timeline assembly.
- `websocket/` — STOMP message publisher broadcasting live doctor availability to `/topic/availability`.

---

## 5-Week Capstone Roadmap

| Week | Module / Milestone | Key Deliverables |
| :--- | :--- | :--- |
| **Week 1** | **Module 1: Blueprint & Repo Setup** | Repository skeleton (`/docs`, `/backend`, `/frontend`), `.gitignore`, comprehensive PRD `README.md`, `PROMPTS.md`, Figma wireframes, and ERD diagram (`docs/erd.png`). |
| **Week 2** | **Module 2: Backend Core & Security** | Spring Boot 3 project initialization, MongoDB Atlas connection, domain models, JWT authentication, RBAC (`ROLE_DOCTOR`, `ROLE_PATIENT`), and `/auth` endpoints. |
| **Week 3** | **Module 3: Scheduling, Timeline & Prescriptions API** | Appointment conflict-detection engine, medical history timeline endpoints, prescription lifecycle CRUD/state transitions, and WebSocket STOMP availability broadcaster. |
| **Week 4** | **Module 4: Frontend UI & Real-Time Integration** | React 18 + Vite app with Tailwind CSS, Zustand stores, role-protected routes, Doctor/Patient dashboards, interactive timeline, Recharts analytics, and STOMP client integration. |
| **Week 5** | **Module 5: Testing, Polish & Deployment** | End-to-end integration testing, Framer Motion polish, environment hardening, Vercel (frontend) & Render (backend) deployments, and final demo readiness. |

---

## Repository Structure

```text
prodesk-capstone-vitalsync/
├── .gitignore
├── PROMPTS.md
├── README.md
├── docs/                           # Architecture diagrams, ERD (erd.png), API specs
├── backend/                        # Spring Boot 3 (Java 21 + Maven) skeleton
│   └── src/
│       ├── main/
│       │   ├── java/com/vitalsync/ehr/
│       │   │   ├── config/
│       │   │   ├── controller/
│       │   │   ├── dto/
│       │   │   ├── exception/
│       │   │   ├── model/
│       │   │   ├── repository/
│       │   │   ├── security/
│       │   │   ├── service/
│       │   │   └── websocket/
│       │   └── resources/
│       └── test/
│           └── java/com/vitalsync/ehr/
└── frontend/                       # React 18 + Vite + Tailwind CSS placeholder
    └── README.md
```
