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
