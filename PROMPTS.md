# Prompt Log — VitalSync (`prodesk-capstone-vitalsync`)

This file records the planning and architectural prompts used during the Capstone Planning Sprint.

---

## Module 1 — Repository Setup & PRD Blueprint

**Date:** 2026-12-15  
**Role:** Principal Software Architect  
**Scope:** Module 1 only (Repository setup, folder skeletons, `.gitignore`, and PRD `README.md` — no functional application code).

### Prompt

```text
ROLE
You are a Principal Software Architect. I am a Fullstack-track intern in the Capstone Planning Sprint. Do NOT write any functional application code. Today is Module 1 only: Repository setup and the PRD README.

PROJECT
Name: VitalSync
Repo name: prodesk-capstone-vitalsync
Description: A Healthcare EHR (Electronic Health Record) and hospital management dashboard.
Track: Fullstack (Java FSD)

TECH STACK (justify each choice in one line)
- Frontend: React 18 + Vite, Tailwind CSS, Framer Motion, Recharts, React Router, Zustand
- Backend: Java 21, Spring Boot 3 (Web, Security, Validation), Spring Data MongoDB, JWT auth, Lombok, Maven
- Database: MongoDB Atlas
- Real-time: Spring WebSocket (STOMP) for live doctor availability
- Deployment: Vercel (frontend), Render (backend)
- Design/diagram tools: Figma, dbdiagram.io / Draw.io

CORE FEATURES
- Role-Based Access Control: Doctor and Patient (Spring Security + JWT)
- Appointment scheduling with conflict detection (no double-booking)
- Medical history timeline per patient
- Prescription viewing with states: Active, Completed, Expired, Cancelled
- Real-time doctor availability tracking

TASKS
1. Create this folder structure: /docs, /backend (empty Spring Boot package folders only), /frontend (placeholder README), README.md, .gitignore (Java, Node, IDE files, .env).
2. Write a comprehensive README.md that acts as the PRD, with these sections:
   - Project name, tagline, high-level description
   - Problem statement and target users (Doctor, Patient)
   - Designated Track: Fullstack
   - Complete tech stack table with one-line justifications
   - Prioritized Core Features (P0 / P1 / P2) with short acceptance criteria
   - User roles and permission matrix (table)
   - Planned REST API endpoint list (method, path, role, purpose)
   - 5-week capstone roadmap (Week 1 = this blueprint)
   - Placeholder: Figma link -> [FIGMA_LINK_HERE]
   - Placeholder: ERD image -> ![ERD](docs/erd.png)
3. Make the README polished: badges, clean headings, tables, sparing emoji.
4. Create PROMPTS.md and log this prompt in it.

RULES
- Docs and folder skeletons only. No application logic.
- Finish with a short summary and the exact git commands for my first commit (message: "docs: add project structure and PRD README").
```

---

## Module 2 — UI/UX Design System & High-Fidelity Wireframes

**Date:** 2026-12-16  
**Role:** Senior Product Designer and UI Engineer  
**Scope:** Module 2 only (Design system tokens, Figma guide, and 5 standalone responsive HTML/CSS wireframes — no functional app or backend logic).

### Prompt

```text
ROLE
You are a Senior Product Designer and UI engineer. I'm continuing the VitalSync capstone blueprint (prodesk-capstone-vitalsync, Healthcare EHR dashboard, Fullstack track, Java Spring Boot + React). Module 1 (repo + README PRD) is already done. Today is Module 2 only: UI/UX design. Do NOT build the functional app.

DESIGN DIRECTION (unique, modern, eye-catching, not a generic template)
- "Medical glassmorphism meets aurora": deep navy/ink base (#0B1020), teal-to-violet gradients, frosted glass cards with blur, soft glow on active elements
- Dark and light mode
- Fonts: Plus Jakarta Sans (headings) + Inter (body)
- Micro-interactions: pulsing "doctor online" dot, smooth page transitions, card hover lift, skeleton loaders
- Responsive: desktop 1440px and mobile 390px

TASKS
1. Create /docs/wireframes/DESIGN_SYSTEM.md: color tokens, type scale, spacing, radius, shadows, component list (buttons, inputs, cards, badges, timeline item, calendar slot, prescription card, sidebar), plus a guide for recreating it in Figma (frames, auto-layout, variables, component naming).
2. Design 5 high-fidelity screens as standalone HTML/CSS files in /docs/wireframes/ (I will screenshot them and rebuild/import into Figma):
   - 01-auth.html: split layout, animated gradient side with pulse-line motif, Doctor/Patient role toggle, login/register
   - 02-doctor-dashboard.html: today's appointments, patient queue, availability toggle, stat cards, weekly chart
   - 03-patient-dashboard.html: upcoming appointments, active prescriptions, health summary, quick-book button
   - 04-appointment-scheduling.html: calendar + doctor slot picker with live availability dots
   - 05-patient-detail.html: vertical medical history timeline, prescription states, vitals chart
3. Add a short "UI/UX" section to README.md listing the screens and design principles (keep the Figma placeholder).
4. Append this prompt to PROMPTS.md.

RULES
- Wireframe/design files only. No backend, no real logic.
- Finish with a summary and git commit command (message: "design: add UI/UX wireframes and design system").
- Give me a short checklist for building the Figma file from these screens and making the link public.
```

---

## Module 3 — System Architecture & MongoDB ERD

**Date:** 2026-12-16  
**Role:** Principal Software Architect  
**Scope:** Module 3 only (MongoDB data model, ERD exports, high-level system architecture, JWT + RBAC flow, and README updates — no functional application code).

### Prompt

```text
ROLE
You are a Principal Software Architect. I'm continuing the VitalSync capstone blueprint (prodesk-capstone-vitalsync, Healthcare EHR dashboard, Fullstack track, Java 21 + Spring Boot 3 + Spring Data MongoDB + React). Modules 1 (PRD README) and 2 (wireframes) are done. Today is Module 3 only: System architecture and ERD. Do NOT write functional application code.

TASKS
1. Design the MongoDB data model with at least these collections: Users, DoctorProfiles, PatientProfiles, Appointments, MedicalRecords (timeline entries), Prescriptions, AvailabilitySlots, Notifications.
   For each: fields, types, required/unique, indexes, and relationships (reference vs embedded, with a one-line reason). Include appointment conflict-detection support and prescription state enum (Active, Completed, Expired, Cancelled).
2. Output the ERD in these forms:
   - /docs/erd.dbml (ready to paste into dbdiagram.io)
   - /docs/erd.mmd (Mermaid ER diagram)
   - /docs/erd.svg, plus a PNG export (/docs/erd.png) if tooling allows
3. Create a high-level system architecture diagram: React -> Spring Boot (REST + WebSocket/STOMP) -> MongoDB Atlas, showing the JWT auth flow and role-based security filter chain. Save as /docs/architecture.mmd and an exported image /docs/architecture.png.
4. Update README.md:
   - Embed erd.png and architecture.png
   - Add the Spring Boot package structure (controller, service, repository, model, dto, config, security, exception)
   - Add a short JWT + RBAC flow explanation
   - Add a collections summary table
5. Append this prompt to PROMPTS.md.

RULES
- Diagrams and docs only.
- Finish with a summary, the git commit command (message: "docs: add ERD and system architecture diagrams"), and a final submission checklist: public repo link, Figma public link pasted in README, ERD image embedded, 3+ viewports present.
```

---

## Interactive Prototype Logic & CSS Refinement (AI-Assisted)

**Date:** 2026-12-16  
**AI Usage Disclosure:** AI was used to generate and refine the CSS styling ("Medical glassmorphism meets aurora", Dark/Light theme tokens, responsive layouts) and interactive client-side JavaScript logic (`localStorage`-backed appointment scheduling, conflict detection, real-time doctor availability sync, dual patient/doctor booking notifications, and prescription state filtering).

### Prompt

```text
Schedule appointment is not working properly for the patient fix this make it full working each and every section and the patient and doctor gets the notification when appointment booked and doctor get notifiied make it according to the requirement full working and edit promptmd that i used ai for logic and css and remove the unnecessary lines of code and comments in the project
```
