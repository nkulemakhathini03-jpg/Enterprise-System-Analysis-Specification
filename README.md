# Enterprise IT Ticketing & SLA Management System Blueprint

## 1. Project Objective
This blueprint outlines the complete System Requirement Specification (SRS) and architecture mapping for an Enterprise IT Ticketing Support application. Designed to streamline corporate help desk workflows, enforce Service Level Agreements (SLAs), and optimize ticket escalation handling.

## 2. System Architecture & Requirements
### Functional Requirements (FR)
* **FR-1:** Users must be able to log a support request with a specific priority level (Low, Medium, High, Critical).
* **FR-2:** The system must automatically assign unassigned tickets to available Tier 1 Support agents using round-robin distribution.
* **FR-3:** Trigger automated email alerts if an SLA deadline breach reaches a threshold of 85%.

### Non-Functional Requirements (NFR)
* **NFR-1 (Security):** Data encryption at rest and in transit using TLS 1.3 to comply with POPIA compliance standards.
* **NFR-2 (Availability):** High system availability target of 99.9% uptime within core business operations hours.

## 3. Structured Data Flow (DFD Level 0)
* **Step 1:** The **User/Client** submits a "Log Ticket Request" into the system.
* **Step 2:** The **SAD Ticketing System Engine** processes the priority level and triggers the SLA clock.
* **Step 3:** The engine routes and assigns the scheduled "SLA Task" directly to an available **IT Support Agent**.

## 4. Agile Project Management Roadmap (SDLC Lifecycle)
* **Phase 1: Requirements Gathering & Analysis (Week 1-2):** Stakeholder workshops, use-case mapping, and gap analysis matrix creation.
* **Phase 2: System Design & Prototyping (Week 3-4):** ERD generation, relational UI modeling, and object-oriented sequence diagrams.
* **Phase 3: Development & Iteration (Week 5-8):** Sprint cycles focusing on backend DB implementation and core operational routing engine.
