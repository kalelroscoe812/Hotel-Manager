# Project Vision, Requirements, and Design Document

## Hotel Manager Enterprise Property Management System

**Prepared by:**
- Kalel Roscoe
- Shanterrian Walker
- OBrien White
- Jonathan Porter
- KeiShaun Mortis
- Silas Erving

**Academic Metadata:**
- **Institution:** Morehouse College
- **Course Name & Number:** HCSC 460-01 (Senior Capstone)
- **Section & Group:** Group 3
- **Semester:** Fall 2026
- **Date Created:** November 11, 2026
- **Code-Freeze Audit Date:** December 1, 2026
- **Document Version:** 1.1.0 (Code-Freeze Baseline)

---

## Table of Contents
1. [Revision History](#revision-history)
2. [1. Project Vision and Business Requirements](#1-project-vision-and-business-requirements)
   - [1.1 Background and Business Opportunity](#11-background-and-business-opportunity)
   - [1.2 Business Objectives and Success Criteria](#12-business-objectives-and-success-criteria)
   - [1.3 Project Risks](#13-project-risks)
3. [2. Vision and Scope of the Solution](#2-vision-and-scope-of-the-solution)
   - [2.1 Vision Statement](#21-vision-statement)
   - [2.2 Major Features](#22-major-features)
   - [2.3 Assumptions and Dependencies](#23-assumptions-and-dependencies)
   - [2.4 Scope of Final Code-Freeze Release (v1.1.0)](#24-scope-of-final-code-freeze-release-v110)
   - [2.5 Limitations and Exclusions](#25-limitations-and-exclusions)
4. [3. Business Context](#3-business-context)
   - [3.1 Stakeholder Profiles](#31-stakeholder-profiles)
     - [3.1.1 Business Owner](#311-business-owner)
     - [3.1.2 System Users](#312-system-users)
   - [3.2 Project Schedule](#32-project-schedule)
5. [4. Requirements](#4-requirements)
   - [4.1 User Stories](#41-user-stories)
   - [4.2 Use Case Diagram](#42-use-case-diagram)
   - [4.3 Written Use Cases](#43-written-use-cases)
6. [5. Preliminary and Detailed Design](#5-preliminary-and-detailed-design)
   - [5.1 Project Environment](#51-project-environment)
     - [5.1.1 Operating Environment](#511-operating-environment)
     - [5.1.2 System Interactions and Information Flow](#512-system-interactions-and-information-flow)
   - [5.2 Software Modules and Components](#52-software-modules-and-components)
   - [Software Stack](#software-stack)
   - [5.3 Database Design and Schema](#53-database-design-and-schema)
   - [5.4 UML Activity Diagrams](#54-uml-activity-diagrams)
   - [5.5 UML Class Diagrams](#55-uml-class-diagrams)
   - [5.6 Wireframe and UI Architecture Layouts](#56-wireframe-and-ui-architecture-layouts)
7. [6. Appendices](#6-appendices)
   - [6.1 Meeting Minutes](#61-meeting-minutes)
   - [6.2 Other Supporting Documents](#62-other-supporting-documents)

---

## Revision History

| Name | Date | Reason For Changes | Version |
|---|---|---|---|
| Kalel Roscoe & Group 3 | 2026-09-15 | Initial Project Proposal, Core Vision, and Problem Statement | v0.1.0 |
| Shanterrian Walker & OBrien White | 2026-10-10 | Added Room Inventory Domain Model and Alembic Migration Baseline | v0.2.0 |
| Jonathan Porter & KeiShaun Mortis | 2026-10-27 | Implemented Role-Based Access Control, API Endpoints, and Pytest Suite | v0.3.0 |
| Silas Erving & Kalel Roscoe | 2026-11-04 | Added Resend Email integration, Authentication Layer, and Guest Portal | v0.4.0 |
| Group 3 (All Members) | 2026-11-11 | Finalized Architecture to PostgreSQL 16, Complete Requirements & Design Document | v1.0.0 |
| Kalel Roscoe & Silas Erving | 2026-11-23 | Added HTTP Request Logging Middleware, Vitest Component Suite, AI Agent Specs, Guest Location/Price Filtering & Admin Room Price/Type Editing | v1.1.0 |
| Group 3 (All Members) | 2026-12-01 | Code-Freeze Rubric Audit Alignment, Database/API Reference Verification, Fixed Diagrams & Schedule | v1.1.0-freeze |

---

# 1. Project Vision and Business Requirements

## 1.1 Background and Business Opportunity

The modern hospitality industry spans independent boutique hotels, historic bed-and-breakfasts, and regional hotel chains. While multinational mega-chains rely on multi-million-dollar proprietary property management suites, independent operators face a stark dilemma:
1. **Bloated Legacy Software:** Systems designed decades ago require expensive on-premises servers, rigid multi-year enterprise contracts, and extensive staff onboarding.
2. **Fragmented Niche Tools:** Independent operators often juggle separate applications for front-desk reservations, facility repairs, staff rostering, and utility accounting.
3. **Unmonitored Utility Costs:** Heating, Ventilation, and Air Conditioning (HVAC) accounts for over 60% of a commercial hotel's total energy expenditure. In traditional setups, energy consumption is only discovered at the end of the billing cycle on a consolidated commercial utility bill, making it impossible to identify inefficient rooms, faulty thermal seals, or malfunctioning HVAC compressors in real time.

**Hotel Manager** bridges this divide by delivering a unified, lightweight, and cloud-native **Enterprise Property Management System (PMS)**. By pairing core operational functions (multi-hotel provisioning, instant front-desk turnover, and facilities maintenance dispatch) with an integrated **room-level electricity submetering telemetry engine**, Hotel Manager gives property owners operational clarity, prevents energy waste, and provides guests with a seamless digital booking experience.

## 1.2 Business Objectives and Success Criteria

The primary business objective is to deliver an enterprise-grade, cost-effective PMS that streamlines operational overhead and monitors utility efficiency across multiple properties.

### Quantitative Business Objectives:
- **Turnover Latency Reduction:** Reduce guest check-in and check-out turnaround times by at least **35%**, completing room state transitions in under **2 seconds**.
- **Utility Energy Overhead Savings:** Provide room-level electricity telemetry that enables operators to identify anomalous energy consumption patterns, targeting a **15% to 22% reduction** in unmonitored HVAC energy waste per occupied room.
- **Transactional Reliability:** Maintain **99.9% uptime** for critical operational services with zero data loss, backed by **PostgreSQL 16** ACID transactions and relational foreign key constraints.
- **Low API Latency:** Ensure 95th-percentile (p95) API response times below **100 milliseconds** for standard front-desk queries, room searches, and inventory updates.
- **Code Quality and Automated Verification:** Maintain **100% passing automated tests** across all core service modules, authentication flows, API endpoints, and React UI components (**53 out of 53 Pytest backend tests** — 5 isolated business-layer unit tests achieving **94% coverage** on `services.py` and 48 integration tests — plus **12 out of 12 Vitest frontend component tests** passing across 4 component test suites).

### Success Criteria:
- **Deployment Velocity:** Zero-downtime, automated database schema evolution managed through **Alembic** migrations (`0001` through `0005`) targeting PostgreSQL 16 (with automatic SQLite fallback for local development).
- **Role Isolation:** Multi-tier separation enforced via PBKDF2-HMAC-SHA256 password hashing, HMAC-SHA256 signed bearer tokens verified on `/auth/me`, public self-signup restriction to the default `FRONT_DESK` role, and role-guarded client consoles for Administrator, Front Desk, Property Manager, Maintenance Engineer, and Guest.
- **User Adoption:** New front desk and maintenance personnel can operate the platform with fewer than **15 minutes of onboarding**, due to responsive percentage-based layout design, clear visual state indicators, and human-readable operational workflows.

## 1.3 Project Risks

| Risk ID | Description | Severity | Likelihood | Mitigation Strategy |
|---|---|---|---|---|
| **RSK-01** | **Multi-Tenant / Property Cross-Talk:** Accidental leakage of guest or room records across distinct hotel properties. | High | Low | Enforce mandatory `hotel_id` foreign keys, `hotel_users` bindings, and query-level filtering (`hotel_id` query parameters) in `SQLAlchemy 2.0`. |
| **RSK-02** | **Telemetry Ingestion Bottlenecks:** High-frequency meter updates overwhelming backend database connection pools. | Medium | Medium | Implemented unique 1:1 room-to-meter constraints, targeted upsert semantics (`POST /meters`), and PostgreSQL connection pooling with pre-ping validation (`pool_pre_ping=True`). |
| **RSK-03** | **Unauthorized Privilege Escalation:** Unauthenticated or non-administrative callers attempting to register privileged accounts or access admin workflows. | High | Low | Public `/auth/signup` locks new self-registered accounts to `FRONT_DESK`; privileged role assignment (`ADMIN`, `PROPERTY_MANAGER`, `MAINTENANCE_ENGINEER`, `GUEST`) is isolated to Administrator workflows (`POST /users`, `PUT /users/{id}`) and role-guarded React views in `App.tsx`. *(Post-capstone hardening: add FastAPI `Depends` role decorators directly on resource routers.)* |
| **RSK-04** | **Third-Party Email Delivery Downtime:** Outages in external transactional email services delaying staff onboarding or welcome notifications. | Low | Medium | Encapsulate email dispatching within resilient try-except blocks using the **Resend SDK** (with automatic local simulation fallback when `RESEND_API_KEY` is omitted), ensuring operational failures never abort core database transactions. |
| **RSK-05** | **Database Migration Inconsistencies:** Divergence between application ORM models and live PostgreSQL schema tables. | High | Low | Strict schema synchronization; all schema mutations tracked as incremental Alembic revisions (`0001` through `0005`), supplemented by startup compatibility guards in `main.py`. |

---

# 2. Vision and Scope of the Solution

## 2.1 Vision Statement

> **"For multi-property hospitality operators, facility engineers, front desk staff, and guests who require frictionless property administration and sustainable operations, Hotel Manager is an integrated, full-stack Property Management System. Unlike fragmented, expensive legacy hospitality platforms, Hotel Manager unites real-time room inventory turnover, multi-hotel administrative provisioning, role-isolated operational consoles, and electrical submetering telemetry within a unified, high-performance web platform."**

## 2.2 Major Features

1. **Multi-Property Provisioning & Administration:**
   - Centralized management of hotel properties across multiple cities, states/provinces, and countries (`AdminView.tsx` with 5-property pagination and live search).
   - Dynamic hotel capacity tracking, staff roster assignment, and user editing (names, usernames, roles, and password resets).
   - Full **Room Inventory & Pricing Management** (`EditRoomModal` + `Add Room` tab) enabling Administrators to edit nightly rates (`nightly_price`), room types (`Standard`, `Deluxe`, `Suite`, `Executive`, `Penthouse`), floor numbers, and operational statuses via `PUT /rooms/{id}`.
2. **Authenticated Role-Based Access Control (RBAC):**
   - Secure credential hashing using **PBKDF2-HMAC-SHA256** (100,000 iterations with random 16-byte hex salts).
   - Tamper-proof HMAC SHA-256 session access tokens (7-day expiry) verified via `/auth/me` and transmitted on client requests via `Authorization: Bearer`.
   - Public `/auth/signup` enforces default role `FRONT_DESK` to prevent self-service privilege escalation, while `ADMIN` users provision and assign all five roles (`Administrator`, `Front Desk`, `Property Manager`, `Maintenance Engineer`, and `Guest`) via the Staff Management console.
3. **Rapid Front-Desk Room Turnover:**
   - Real-time room status matrix (`available`, `OCCUPIED`, `Maintenance`).
   - One-click check-in, check-out, and maintenance clearance workflows with immediate visual state feedback.
4. **Room Inventory & Multivariable Filtering:**
   - Support for floor numbers, validated decimal nightly room pricing (`NUMERIC(10, 2)`), room types (trimmed and normalized to lowercase in PostgreSQL, e.g., `standard`, `deluxe`, `suite`, `executive`, `penthouse`), and operational status.
   - Composable multi-parameter backend search API (`GET /rooms`) with inclusive price range bounds (`min_price`, `max_price`) and pagination (`page`, `page_size`).
5. **Electricity Submeter Telemetry & Utility Accounting:**
   - 1:1 association between guest rooms and dedicated electricity submeters (`electricity_meters`).
   - In-app telemetry logging console with quick-add increments (`+1`, `+5`, `+10`, `+25`, `+50` kWh), active/inactive status toggles, and zero-friction initialization ("Setup Meter") for unmetered rooms.
6. **Facilities & Maintenance Work Order Queue:**
   - Automated routing of rooms flagged as `Maintenance` to engineering staff (`MaintenanceEngineerView`).
   - Electricity meter diagnostics on flagged units and one-click repair resolution returning rooms to `available`.
7. **Enhanced Guest Discovery & Self-Service Reservation Portal:**
   - Dedicated booking portal accessible strictly for authenticated guest accounts (`GuestView.tsx`).
   - **Multi-Dimensional Filtering Engine:** Dynamic location dropdown (`City, State`), property selector, room type filter, quick budget preset pills (`All`, `< $150`, `$150 - $250`, `$250 - $400`, `$400+`), custom Min/Max price inputs, keyword search, availability toggle, and multi-parameter sorting (`Featured`, `Price: Low to High`, `Price: High to Low`, `Room Number`, `Hotel Name`).
   - Dismissible active filter chips, live matching counter (`Showing X of Y rooms`), and restorative empty-state reset button.
   - Real-time stay calculation, PostgreSQL room locking (`OCCUPIED`), confirmation code generation (`HM-XXXXXX`), and "My Bookings" self-service cancellation.
8. **Transactional Email Connectivity:**
   - Direct integration with **Resend SDK** (`src/hotel_manager/email_service.py`) for onboarding notifications and diagnostic test verification (`POST /email/send-test`), with structured simulation logging when offline.
9. **Observability & HTTP Request Logging Middleware:**
   - Asynchronous FastAPI `@app.middleware("http")` interceptor logging every inbound HTTP method, path, client IP, completion status code, and execution latency in milliseconds.
10. **AI Engineering Agent Specifications:**
    - Structured backend and frontend architectural agent playbooks under `.github/agents/` and `.opencode/agents/` enforcing stack, testing, security, and UI guidelines.

### Feature Decomposition Tree

```mermaid
graph TD
    HM[Hotel Manager Platform]
    
    HM --> ADM[Administration]
    ADM --> ADM_H[Hotel Provisioning & Pagination]
    ADM --> ADM_S[Staff Onboarding & Password Resets]
    ADM --> ADM_R[Room Pricing & Room Type Editor]
    
    HM --> AUTH[Security & Observability]
    AUTH --> AUTH_H[PBKDF2-HMAC-SHA256 & HMAC Tokens]
    AUTH --> AUTH_L[HTTP Request Logging Middleware]
    AUTH --> AUTH_R[5-Tier Role UI Isolation]
    
    HM --> OPS[Operations & Front Desk]
    OPS --> OPS_CI[1-Click Guest Check-In]
    OPS --> OPS_CO[1-Click Guest Check-Out]
    OPS --> OPS_ST[Live Room Status Synchronization]
    
    HM --> TEL[Telemetry & Facilities]
    TEL --> TEL_M[Electricity Meter In-App Logging]
    TEL --> TEL_E[Sensible Heat & Energy Calculations]
    TEL --> TEL_WO[Maintenance Work Order Queue]
    
    HM --> GST[Guest Discovery Portal]
    GST --> GST_F[Location, Price & Sort Filters]
    GST --> GST_C[Instant HM Confirmation Codes]
    GST --> GST_R[My Bookings & Cancellation]
```

## 2.3 Assumptions and Dependencies

### System Assumptions:
1. **Primary Relational Database Engine:** Production and staging deployments target **PostgreSQL 16** via `DATABASE_URL`; for zero-friction local startup without an active PostgreSQL socket on port `5432`, `database.py` includes an automatic SQLite (`hotel_manager.db`) fallback, and automated tests use isolated in-memory SQLite fixtures.
2. **Submeter Ingestion Units:** All electric submeter readings are ingested and stored as non-negative floating-point values representing cumulative **kilowatt-hours (kWh)**.
3. **Room Dimensions and HVAC Constants:** Standard sensible heat load equations assume standard sea-level air density ($1.08 \text{ BTU}/(\text{hr} \cdot \text{CFM} \cdot ^\circ\text{F})$).

### Technical Dependencies:
- **Backend Runtime:** Python 3.14+ (supports 3.11+ syntax)
- **API Framework:** FastAPI 0.141+
- **ORM & Data Layer:** SQLAlchemy 2.0.43+ with Psycopg 3 (`postgresql+psycopg`)
- **Database Engine:** PostgreSQL 16 (executed via Docker Compose or managed cloud database)
- **Database Migrations:** Alembic 1.20+ (`0001` through `0005`)
- **Email Gateway:** Resend Python SDK 2.53+
- **Frontend Framework:** React 19, TypeScript 5.7+
- **Bundler & Tooling:** Vite 6.2+
- **CSS Architecture:** Tailwind CSS v4 with CSS Flex wrapping and percentage-based sizing
- **Testing Frameworks:** Pytest 9.1+ (53 backend unit & integration tests) and Vitest 5.1+ / React Testing Library (12 frontend component tests)
- **Iconography:** Lucide React

### Mathematical & Engineering Telemetry Models:

For rooms undergoing thermodynamic and electrical audits, sensible heat gain ($Q_s$) and associated electrical cooling costs are calculated using standard ASHRAE thermodynamic equations:

#### Sensible Heat Gain Formula:
$$Q_s [\text{BTU/hr}] = 1.08 \times (\text{CFM}) \times \Delta T$$

Where:
- $\Delta T = T_f - T_0$ is the temperature difference between outdoor ambient temperature ($T_0$) and desired indoor room temperature ($T_f$) in degrees Fahrenheit ($^\circ\text{F}$).
- $\text{CFM}$ (Cubic Feet per Minute) represents the room volume airflow rate:

$$\text{CFM} = (l \times w \times h) \times 60 \frac{\text{min}}{\text{hr}}$$

where $l, w, h$ are the room's length, width, and ceiling height in feet.

#### Energy Cost Conversion:
Using the thermodynamic conversion factor $1 \text{ BTU/hr} = 0.000293071 \text{ kW}$:

$$\text{Cost/hr} = Q_s [\text{BTU/hr}] \times 0.000293071 \left[\frac{\text{kW}}{\text{BTU/hr}}\right] \times \text{Cost per kWh} [\$]$$

$$\text{Cost/day} = \text{Cost/hr} \times 24 \frac{\text{hr}}{\text{day}}$$

These formulas provide the analytical baseline for comparing theoretical HVAC energy demand against empirical electricity submeter readings stored in the `electricity_meters` database table.

## 2.4 Scope of Final Code-Freeze Release (v1.1.0)

The frozen capstone release (`v1.1.0` / Code Freeze December 1, 2026) delivers:
- Multi-hotel provisioning with State/Province tracking, room inventory management, and searchable/paginated hotel directory.
- Administrator room pricing (`nightly_price`) and room type (`room_type`) editor (`EditRoomModal`) and configurable room creation.
- PBKDF2-secured user signup and login portal with HMAC bearer token generation and role-guarded console routing across all 5 personas.
- Dedicated operational dashboards for Administrators, Front Desk Staff, Property Managers, and Maintenance Engineers.
- Dedicated Guest Discovery & Booking Portal featuring location filtering, budget price presets & custom bounds, multi-parameter sorting, active filter chips, confirmation receipts (`HM-XXXXXX`), and cancellation.
- In-app modal for electricity submeter logging, status switching, and rapid increment adjustments.
- Transactional email dispatch via Resend SDK and HTTP request logging middleware (`log_requests_middleware`).
- Containerized PostgreSQL 16 deployment via Docker Compose, 5 Alembic migrations, 53 passing Pytest tests, and 12 passing Vitest component tests.

## 2.5 Limitations and Exclusions

The following capabilities are deliberately excluded from the capstone release and slated for future milestone releases:
- **Payment Processing Gateways:** Direct credit card tokenization or merchant processing (e.g., Stripe, Adyen). Guest bookings lock room availability in PostgreSQL (`OCCUPIED`) and store itinerary receipts locally (`localStorage`) without processing monetary charges.
- **Physical Keycard Hardware Interfacing:** Direct communication with on-premises RFID door lock encoders (e.g., ASSA ABLOY, Dormakaba).
- **Automated IoT Hardware Ingestion:** Real-time BACnet or MQTT sensor streaming; electricity readings are logged via the Property Manager telemetry console.
- **Per-Route Backend RBAC Dependencies:** Session bearer verification is active on `/auth/me` and public signup restricts new users to `FRONT_DESK`; enforcing Fine-Grained FastAPI role dependencies (`Depends`) on every CRUD route is queued for post-capstone security hardening.
- **Multi-Language Internationalization (i18n):** The release interface is localized in US English.

---

# 3. Business Context

## 3.1 Stakeholder Profiles

### 3.1.1 Business Owner
- **Role:** Hotel Owner, Hospitality Franchisee, General Manager.
- **Primary Concerns:** Operational visibility across hotel properties, reduction of overhead costs (specifically utility and energy bills), maximizing room occupancy rates, and preventing duplicate bookings or unaddressed maintenance issues.
- **Expectations:** A centralized web interface requiring zero local server maintenance, offering instant multi-property oversight and reliable data persistence.

### 3.1.2 System Users

| User Persona | Role Identifier | Operational Responsibilities | Primary Interface Needs |
|---|---|---|---|
| **System Administrator** | `ADMIN` | Provisions new hotel properties, assigns addresses and states, manages staff credentials, edits room types and nightly rates. | High-density paginated tables, modal forms, searchable hotel directory, staff password resets, Edit Room modal. |
| **Front Desk Staff** | `FRONT_DESK` | Manages day-to-day guest arrivals, departures, and room availability. | Clean, visual room status grid (`available`, `OCCUPIED`, `Maintenance`), one-click check-in/out buttons. |
| **Property Manager** | `PROPERTY_MANAGER` | Audits property occupancy percentages, inspects utility consumption, logs room electricity meter readings. | Occupancy summary cards, meter reading modal with rapid increment buttons, telemetry audit log. |
| **Maintenance Engineer** | `MAINTENANCE_ENGINEER` | Diagnoses mechanical and electrical issues in guest rooms, executes repair orders. | Dedicated work order backlog, room equipment status, one-click repair sign-off. |
| **Hotel Guest** | `GUEST` | Browses room availability across hotels, filters by location/price/type, books stays, cancels reservations. | Self-service booking portal with location dropdown, budget pills & custom min/max inputs, sort selector, and confirmation receipts. |

## 3.2 Project Schedule

```mermaid
gantt
    title Hotel Manager Engineering Schedule
    dateFormat YYYY-MM-DD
    section Phase 1 Inception
    Requirements and Problem Formulation     :done, p1, 2026-09-01, 2026-09-20
    Architecture Design and Stack Selection  :done, p2, 2026-09-21, 2026-09-30
    section Phase 2 Core Engine
    PostgreSQL Baseline and Alembic Setup    :done, p3, 2026-10-01, 2026-10-15
    FastAPI Core CRUD and Room Inventory     :done, p4, 2026-10-16, 2026-10-27
    section Phase 3 Operations and UI
    React 19 and Tailwind Responsive UI      :done, p5, 2026-10-28, 2026-11-03
    Role Access Control and PBKDF2 Auth      :done, p6, 2026-11-04, 2026-11-07
    section Phase 4 Integrations
    Resend Email Service Connectivity        :done, p7, 2026-11-08, 2026-11-09
    Guest Portal and Meter Logging           :done, p8, 2026-11-09, 2026-11-11
    section Phase 5 Rubric and Release
    Request Logging, Agent Specs and Vitest  :done, p9, 2026-11-13, 2026-11-23
    Guest Filters and Admin Room Pricing     :done, p10, 2026-11-23, 2026-11-24
    Code Freeze Audit and Final Demo Prep    :milestone, p11, 2026-12-01, 1d
```

---

# 4. Requirements

## 4.1 User Stories

### Administrator Stories
- **US-ADM-01:** *As an Administrator, I want to create a new hotel with state/province, city, and room capacity details, so that my business can onboard new properties into the PMS.*
- **US-ADM-02:** *As an Administrator, I want to onboard staff members and guests with designated roles (`FRONT_DESK`, `PROPERTY_MANAGER`, `MAINTENANCE_ENGINEER`, `ADMIN`, `GUEST`) and initial passwords, so that users access their role-specific workflows.*
- **US-ADM-03:** *As an Administrator, I want to edit existing staff user accounts (names, roles, email, and reset passwords), so that staffing changes are maintained accurately.*
- **US-ADM-04:** *As an Administrator, I want to add rooms and edit existing room nightly prices (`nightly_price`), room types (`Standard`, `Deluxe`, `Suite`, `Executive`, `Penthouse`), floors, and statuses, so that inventory and pricing stay accurate across properties.*

### Front Desk Stories
- **US-FD-01:** *As a Front Desk Agent, I want to see a live visual grid of all rooms in my assigned hotel, so that I can immediately determine which rooms are available, occupied, or undergoing maintenance.*
- **US-FD-02:** *As a Front Desk Agent, I want to check in an arriving guest with a single click, so that room turnover latency is minimized during peak arrival windows.*
- **US-FD-03:** *As a Front Desk Agent, I want to check out a departing guest, so that the room is immediately freed for cleaning or made available for subsequent reservations.*

### Property Manager Stories
- **US-PM-01:** *As a Property Manager, I want to view live occupancy rates across my property, so that I can evaluate daily business performance.*
- **US-PM-02:** *As a Property Manager, I want to record electricity meter readings in kWh using quick increment buttons, so that utility telemetry can be logged without data-entry friction.*
- **US-PM-03:** *As a Property Manager, I want to initialize electricity submeters on unmetered rooms directly from the interface, so that telemetry tracking covers all physical units.*

### Maintenance Engineer Stories
- **US-MNT-01:** *As a Maintenance Engineer, I want a dedicated queue showing only rooms flagged with `Maintenance`, so that my team can prioritize urgent facility repairs.*
- **US-MNT-02:** *As a Maintenance Engineer, I want to inspect electricity meter status on flagged rooms, so that I can diagnose electrical or HVAC equipment anomalies.*
- **US-MNT-03:** *As a Maintenance Engineer, I want to click a single "Mark Repairs Complete" button to return a room to `available`, so that the front desk knows the room is ready for occupancy.*

### Guest Stories
- **US-GST-01:** *As a Guest, I want to filter available rooms by location (`City, State`), hotel property, room type, budget presets or custom min/max nightly rate, and sort order, so that I can find an ideal stay quickly.*
- **US-GST-02:** *As a Guest, I want to book a room for my specified dates and receive an instant confirmation code (`HM-XXXXXX`), so that my reservation is verified.*
- **US-GST-03:** *As a Guest, I want to view my active bookings and cancel a reservation if my travel plans change, so that room availability updates immediately.*

## 4.2 Use Case Diagram

```mermaid
flowchart LR
    subgraph Actors
        Admin((Administrator))
        FD((Front Desk Staff))
        PM((Property Manager))
        ME((Maintenance Engineer))
        Guest((Guest))
    end

    subgraph Hotel Manager System
        UC1[Provision Hotel & Assign State]
        UC2[Onboard & Edit Staff]
        UC3[Manage Room Inventory & Pricing]
        UC4[Check-in / Check-out Turnover]
        UC5[Monitor Occupancy Rates]
        UC6[Log Electricity Meter Telemetry]
        UC7[Resolve Maintenance Work Orders]
        UC8[Browse Availability & Book Room]
        UC9[Cancel Reservation]
        UC10[Authenticate & Manage Session]
    end

    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC10

    FD --> UC4
    FD --> UC10

    PM --> UC5
    PM --> UC6
    PM --> UC10

    ME --> UC7
    ME --> UC10

    Guest --> UC8
    Guest --> UC9
    Guest --> UC10
```

## 4.3 Written Use Cases

### Use Case UC-01: Multi-Hotel Provisioning, Staff Onboarding & Room Pricing
- **Primary Actor:** Administrator
- **Preconditions:** Administrator is logged in with valid session token and `role == 'ADMIN'`.
- **Trigger:** Administrator clicks "Create Hotel", "Manage" ➔ "Add Staff", or "Manage" ➔ "Edit" on a room.
- **Main Success Scenario:**
  1. Administrator completes the hotel registration form including Hotel Name, Address, City, State/Province, and Country.
  2. System validates payload against `HotelCreate` Pydantic schema (`CreateHotelModal.tsx` also validates client-side).
  3. Backend inserts row into `hotels` table in PostgreSQL and returns HTTP 201 Created.
  4. Administrator opens the Manage Property modal (`AdminView.tsx`) and selects "Add Staff" to onboard `FRONT_DESK`, `PROPERTY_MANAGER`, `MAINTENANCE_ENGINEER`, `ADMIN`, or `GUEST` users via `POST /users` with an initial password (triggering Resend welcome email dispatch).
  5. Under "Add Room" or "Property Info" ➔ "Edit" (`EditRoomModal`), Administrator sets or updates room number, floor, room type (`Standard`, `Deluxe`, `Suite`, `Executive`, `Penthouse`), nightly price (`$`), and status (`PUT /rooms/{id}`).
- **Extensions:**
  - *Duplicate Username or Email:* Backend returns HTTP `409 Conflict` with descriptive error message; modal preserves inputs and alerts user.
  - *Room with Attached Electricity Meter:* `DELETE /rooms/{id}` from Admin UI passes `delete_meter=true` (while direct API calls without `delete_meter=true` safely return `409 Conflict`).

### Use Case UC-02: Guest Check-in & Rapid Room Turnover
- **Primary Actor:** Front Desk Staff
- **Preconditions:** User is authenticated with `role == 'FRONT_DESK'` and assigned to the active hotel.
- **Trigger:** Guest arrives at front desk to check in or depart.
- **Main Success Scenario:**
  1. Front Desk staff views the live room status grid for their property.
  2. For check-in: Staff locates an `available` room and clicks "Check In Guest".
  3. System issues `PUT /rooms/{id}` with `status: "OCCUPIED"`.
  4. Backend executes update within a transaction and returns updated room record.
  5. Room badge transitions dynamically to blue (`OCCUPIED`).
  6. For check-out: Staff clicks "Check Out (Set Available)"; status transitions to `available`.
- **Extensions:**
  - *Room Requires Maintenance:* When flagged as `Maintenance` by Engineering, the room is removed from available inventory and routed to the Maintenance Engineer queue.

### Use Case UC-03: Electricity Submeter Telemetry Logging
- **Primary Actor:** Property Manager
- **Preconditions:** User is authenticated with `role == 'PROPERTY_MANAGER'`.
- **Trigger:** Property Manager audits room electricity consumption or performs daily utility checks.
- **Main Success Scenario:**
  1. Property Manager views the property dashboard (`PropertyManagerView.tsx`) showing live occupancy percentage and telemetry table.
  2. Manager clicks "Setup Meter" (for unmetered rooms) or "Log Reading" (for active meters) to open the in-app **Log Electricity Meter** modal.
  3. Modal displays current reading in kWh and meter status (`Active` / `Inactive`).
  4. Property Manager enters updated cumulative reading or uses quick-increment buttons (`+1`, `+5`, `+10`, `+25`, `+50` kWh).
  5. Property Manager submits reading via `POST /meters`.
  6. Backend verifies room existence, performs an atomic upsert on `electricity_meters` in PostgreSQL, and returns HTTP 200 OK.
  7. Client updates the room telemetry row immediately.

### Use Case UC-04: Maintenance Work Order Resolution
- **Primary Actor:** Maintenance Engineer
- **Preconditions:** User is authenticated with `role == 'MAINTENANCE_ENGINEER'`.
- **Trigger:** Facilities team member logs in to inspect daily repair backlog.
- **Main Success Scenario:**
  1. System renders the Maintenance Work Orders cards filtered for `room.status === 'Maintenance'`.
  2. Engineer reviews room number and associated electrical submeter reading (`kWh` and status).
  3. Engineer physically repairs room facilities (HVAC, plumbing, electrical).
  4. Engineer clicks "Mark Repairs Complete (Set Available)" (or toggles any room via "Flag Repair" / "Ready").
  5. System sends `PUT /rooms/{id}` setting `status` to `available`.
  6. Room disappears from work order queue and reappears on the Front Desk grid and Guest Portal as available inventory.

### Use Case UC-05: Guest Discovery Filtering, Room Reservation & Cancellation
- **Primary Actor:** Guest
- **Preconditions:** User is authenticated with `role == 'GUEST'`.
- **Trigger:** Guest navigates to the Guest Portal (`GuestView.tsx`).
- **Main Success Scenario:**
  1. Guest filters available rooms using any combination of **Location** (`City, State`), **Property**, **Room Type** (`Standard`, `Deluxe`, `Suite`, `Executive`, `Penthouse`), **Budget Preset Pills** (`All`, `< $150`, `$150 - $250`, `$250 - $400`, `$400+`) or custom **Min/Max Price**, keyword search, and **Sort Order** (`Price: Low to High`, `High to Low`, `Room Number`, `Hotel Name`).
  2. Guest clicks **Book Now** on a matching room card, fills in check-in date, nights, contact info, and special requests; modal computes live estimated stay total.
  3. Guest submits booking (`Confirm Reservation`).
  4. System locks the room in PostgreSQL via `PUT /rooms/{id}` (`status: "OCCUPIED"`) and generates a persistent booking receipt (`HM-` + 6-digit confirmation code stored in client `localStorage` itinerary).
  5. Confirmation receipt modal presents complete booking details, and reservation appears under **"My Bookings"**.
  6. If guest clicks **"Cancel"** / **"Your Booking"**, system confirms intent, frees the room back to `available` via `PUT /rooms/{id}`, and clears the local booking record.

---

# 5. Preliminary and Detailed Design

## 5.1 Project Environment

### 5.1.1 Operating Environment
- **Distribution:** Distributed client-server web architecture. The backend API is hosted in containerized Linux environments (Docker / Cloud VM), while the client application runs on modern standards-compliant web browsers (Chrome, Firefox, Safari, Edge).
- **Time Zones & Concurrency:** All internal system timestamps are stored in UTC ISO 8601 format. Optimistic and row-level locking in PostgreSQL ensures zero data corruption during simultaneous front-desk check-ins.
- **Data Protection & Security:**
  - Password credentials hashed with salt via PBKDF2-HMAC-SHA256 (100,000 rounds).
  - Bearer access tokens signed with HMAC SHA-256 containing expiration, user ID, role, and assigned hotel ID.
  - Foreign key constraints with `ON DELETE RESTRICT` on rooms with meters to prevent accidental orphaned telemetry records.

### 5.1.2 System Interactions and Information Flow

```mermaid
flowchart TD
    subgraph Client Tier
        UI_A[Admin Console]
        UI_F[Front Desk View]
        UI_P[Property Manager View]
        UI_M[Maintenance View]
        UI_G[Guest Portal]
    end

    subgraph API Tier: FastAPI
        GATE[FastAPI Application Gateway]
        AUTH_SVC[Auth & Security Module]
        HOTEL_SVC[Hotel Management Router]
        ROOM_SVC[Room & Inventory Router]
        METER_SVC[Electricity Meter Telemetry Router]
        EMAIL_SVC[Resend Email Service]
    end

    subgraph Data Tier: PostgreSQL 16
        DB[(PostgreSQL Database)]
        T_HOTELS[(hotels)]
        T_ROOMS[(rooms)]
        T_USERS[(users)]
        T_HU[(hotel_users)]
        T_METERS[(electricity_meters)]
    end

    UI_A & UI_F & UI_P & UI_M & UI_G -->|HTTP / JSON via api.ts| GATE
    GATE --> AUTH_SVC
    GATE --> HOTEL_SVC
    GATE --> ROOM_SVC
    GATE --> METER_SVC
    AUTH_SVC --> EMAIL_SVC

    HOTEL_SVC -->|SQLAlchemy 2.0 ORM| T_HOTELS
    ROOM_SVC -->|SQLAlchemy 2.0 ORM| T_ROOMS
    AUTH_SVC -->|SQLAlchemy 2.0 ORM| T_USERS & T_HU
    METER_SVC -->|SQLAlchemy 2.0 ORM| T_METERS
```

### Room Lifecycle State Chart

```mermaid
stateDiagram-v2
    [*] --> available : Room Created in Hotel
    available --> OCCUPIED : Guest Check-in (Front Desk / Guest Portal)
    OCCUPIED --> available : Guest Check-out (Room Ready)
    OCCUPIED --> Maintenance : Damage or Equipment Failure Flagged
    available --> Maintenance : Scheduled Preventive Maintenance
    Maintenance --> available : Maintenance Engineer Resolves Repair
```

## 5.2 Software Modules and Components

```mermaid
graph TD
    subgraph Frontend Architecture: React 19 + TypeScript
        App[App.tsx: State & Role Routing]
        LP[LoginPage.tsx: Auth & Signup]
        Nav[Navbar.tsx: Navigation & Role Badge]
        AV[AdminView.tsx: Property, Staff & Room Pricing CRUD]
        FDV[FrontDeskView.tsx: Check-in/out Turnover]
        PMV[PropertyManagerView.tsx: Meter Modal & Occupancy]
        MEV[MaintenanceEngineerView.tsx: Repair Work Orders]
        GV[GuestView.tsx: Location/Price Filtering & Booking]
        API_TS[api.ts: Typed HTTP Client]
        
        App --> LP
        App --> Nav
        App --> AV
        App --> FDV
        App --> PMV
        App --> MEV
        App --> GV
        AV & FDV & PMV & MEV & GV & LP --> API_TS
    end

    subgraph Backend Architecture: FastAPI + SQLAlchemy
        MAIN[main.py: App Init & Logging Middleware]
        AUTH_PY[auth.py: PBKDF2 & HMAC Tokens]
        ROOMS_PY[rooms.py: Room Inventory Endpoints]
        METERS_PY[meters.py: Telemetry Endpoints]
        SERVICES_PY[services.py: Business Layer]
        MODELS_PY[models.py: SQLAlchemy Mappings]
        SCHEMAS_PY[schemas.py: Pydantic Schemas]
        EMAIL_PY[email_service.py: Resend SDK]
        DB_PY[database.py: Engine & Fallback]

        MAIN --> AUTH_PY & ROOMS_PY & METERS_PY
        ROOMS_PY & METERS_PY & MAIN --> SERVICES_PY
        SERVICES_PY --> MODELS_PY & SCHEMAS_PY & DB_PY
        MAIN --> EMAIL_PY
    end
```

## Software Stack

| Tier / Component | Technology | Version | Purpose |
|---|---|---|---|
| **Database** | PostgreSQL | 16.x | Primary relational database with ACID guarantees, foreign keys, and indexes (with local SQLite fallback). |
| **Backend Framework** | FastAPI | 0.141+ | High-performance REST API framework with HTTP request logging middleware. |
| **ORM Layer** | SQLAlchemy | 2.0.43+ | Object-relational mapping, transaction control, parameterized query safety. |
| **DB Driver** | Psycopg 3 | 3.2.10+ | Native high-speed PostgreSQL driver (`postgresql+psycopg`). |
| **Schema Migrations** | Alembic | 1.20+ | Version-controlled declarative database schema migrations (`0001`–`0005`). |
| **Validation** | Pydantic | v2.9+ | Strict input validation, decimal formatting, and serialization schemas. |
| **Authentication** | PBKDF2 / HMAC | SHA-256 | 100,000-round salted password hashing and signed bearer access tokens. |
| **Email Service** | Resend SDK | 2.53+ | Cloud transactional email delivery for onboarding and test diagnostics. |
| **Backend Testing** | Pytest / TestClient | 9.1+ | 53 automated tests (5 isolated unit tests w/ 94% `services.py` coverage + 48 integration tests). |
| **Frontend Framework** | React | 19.x | Declarative component UI library across 5 role-based views. |
| **Language** | TypeScript | 5.7.3 | End-to-end static type safety and API contract enforcement. |
| **Build Tool** | Vite | 6.2+ | Modern frontend development server (`/api` proxy) and production bundler. |
| **Frontend Testing** | Vitest / Testing Library | 5.1.1 | 12 automated component tests across 4 UI suites (`Navbar`, `CreateHotelModal`, `AdminView`, `GuestView`). |
| **Styling** | Tailwind CSS | 4.x | Fluid percentage-based layout, flex-wrapped control bars, utility CSS. |
| **Icons** | Lucide React | 0.475+ | Consistent modern UI iconography. |

## 5.3 Database Design and Schema

```mermaid
erDiagram
    hotels ||--o{ rooms : "contains (1:N)"
    hotels ||--o{ hotel_users : "assigns (1:N)"
    users ||--o{ hotel_users : "assigned to (1:N)"
    rooms ||--o| electricity_meters : "submetered by (1:1)"

    hotels {
        int id PK
        string name "NOT NULL"
        string address "NOT NULL"
        string city "Nullable"
        string state "Nullable, State/Province"
        string country "Nullable"
        string contact_number "Nullable"
        int total_rooms "NOT NULL, Default 0"
        string logo "Nullable"
    }

    rooms {
        int id PK
        int hotel_id FK "NOT NULL"
        int room_number "NOT NULL"
        string status "NOT NULL, Enum: available, OCCUPIED, Maintenance"
        int floor "Nullable"
        numeric nightly_price "Nullable, 10 digits 2 decimals"
        string room_type "Nullable, lowercase max 50"
    }

    users {
        int id PK
        string username "NOT NULL, UNIQUE"
        string email "Nullable"
        string password_hash "Nullable"
        string first_name "NOT NULL"
        string last_name "NOT NULL"
        string other_info "Nullable"
        string role "NOT NULL, Enum: ADMIN, FRONT_DESK, PROPERTY_MANAGER, MAINTENANCE_ENGINEER, GUEST"
    }

    hotel_users {
        int id PK
        int hotel_id FK "NOT NULL"
        int user_id FK "NOT NULL"
    }

    electricity_meters {
        int id PK
        int room_id FK "NOT NULL, UNIQUE"
        float current_reading "NOT NULL, Default 0.0"
        string status "NOT NULL, Default 'Active'"
    }
```

### Database Tables and Column Definitions:

1. **`hotels` Table:**
   - `id`: `INTEGER`, Primary Key, Auto-increment.
   - `name`: `VARCHAR(150)`, Not Null. Legal trade name of hotel.
   - `address`: `VARCHAR(250)`, Not Null. Physical street address.
   - `city`: `VARCHAR(100)`, Nullable. Municipality.
   - `state`: `VARCHAR(100)`, Nullable. Added via Migration `0005` to capture US states or international provinces.
   - `country`: `VARCHAR(100)`, Nullable. Country name.
   - `contact_number`: `VARCHAR(50)`, Nullable. Central front desk telephone.
   - `total_rooms`: `INTEGER`, Not Null, Default 0. Total physical room count.
   - `logo`: `VARCHAR(500)`, Nullable. Optional URL or asset path to brand logo.

2. **`rooms` Table:**
   - `id`: `INTEGER`, Primary Key, Auto-increment.
   - `hotel_id`: `INTEGER`, Foreign Key referencing `hotels.id`, Not Null.
   - `room_number`: `INTEGER`, Not Null.
   - `status`: `VARCHAR(50)`, Not Null, Constrained to `'available'`, `'OCCUPIED'`, `'Maintenance'`.
   - `floor`: `INTEGER`, Nullable. Added via Migration `0002`.
   - `nightly_price`: `NUMERIC(10, 2)`, Nullable. Added via Migration `0002`.
   - `room_type`: `VARCHAR(50)`, Nullable (stored normalized lowercase). Added via Migration `0002`.

3. **`users` Table:**
   - `id`: `INTEGER`, Primary Key, Auto-increment.
   - `username`: `VARCHAR(100)`, Not Null, Unique index.
   - `email`: `VARCHAR(255)`, Nullable. Added via Migration `0004`.
   - `password_hash`: `VARCHAR(255)`, Nullable. PBKDF2 hash. Added via Migration `0004`.
   - `first_name`: `VARCHAR(100)`, Not Null.
   - `last_name`: `VARCHAR(100)`, Not Null.
   - `other_info`: `VARCHAR(255)`, Nullable.
   - `role`: `VARCHAR(50)`, Not Null. Enforced via `UserRole` Enum (`ADMIN`, `FRONT_DESK`, `PROPERTY_MANAGER`, `MAINTENANCE_ENGINEER`, `GUEST`).

4. **`hotel_users` Table:**
   - `id`: `INTEGER`, Primary Key, Auto-increment.
   - `hotel_id`: `INTEGER`, Foreign Key referencing `hotels.id`, Not Null.
   - `user_id`: `INTEGER`, Foreign Key referencing `users.id`, Not Null.

5. **`electricity_meters` Table:**
   - `id`: `INTEGER`, Primary Key, Auto-increment.
   - `room_id`: `INTEGER`, Foreign Key referencing `rooms.id`, Not Null, Unique constraint.
   - `current_reading`: `FLOAT`, Not Null, Default 0.0. Cumulative kWh consumption.
   - `status`: `VARCHAR`, Not Null, Default `'Active'`. Constrained to `'Active'` or `'Inactive'`.

## 5.4 UML Activity Diagrams

### Front Desk Check-in / Check-out Activity Flow

```mermaid
flowchart TD
    Start([Staff Initiates Turnover]) --> SelectHotel[Select Assigned Hotel]
    SelectHotel --> FetchRooms[GET /rooms?hotel_id=X]
    FetchRooms --> DisplayGrid[Render Room Status Grid]
    DisplayGrid --> Decision{Action Requested?}
    
    Decision -->|Check-In| CheckInRoom[Click 'Check In' on Available Room]
    CheckInRoom --> SendOccupied[PUT /rooms/id with status=OCCUPIED]
    SendOccupied --> DBUpdate[PostgreSQL Commits Transaction]
    DBUpdate --> UpdateUI[Badge turns Blue: OCCUPIED]
    UpdateUI --> End([Turnover Complete])
    
    Decision -->|Check-Out| CheckOutRoom[Click 'Check Out' on Occupied Room]
    CheckOutRoom --> SendAvailable[PUT /rooms/id with status=available]
    SendAvailable --> DBUpdate
    
    Decision -->|Flag Issue| FlagMaint[Click 'Flag Maintenance']
    FlagMaint --> SendMaint[PUT /rooms/id with status=Maintenance]
    SendMaint --> DBUpdate
```

### Electricity Submeter In-App Telemetry Flow

```mermaid
flowchart TD
    Start([Manager Audits Telemetry]) --> ViewCards[View Property Room Cards]
    ViewCards --> ClickLog[Click 'Log Meter' on Room]
    ClickLog --> FetchMeter{Meter Exists?}
    
    FetchMeter -->|No| PromptSetup[Display 'Setup Submeter' Button]
    PromptSetup --> InitMeter[POST /meters with Initial 0.0 kWh]
    InitMeter --> OpenModal[Display Reading Modal]
    
    FetchMeter -->|Yes| OpenModal
    OpenModal --> UserInput[Input Reading or Click +1, +5, +10, +25, +50 kWh]
    UserInput --> ToggleStatus[Optionally Toggle Active / Inactive]
    ToggleStatus --> Submit[POST /meters payload]
    Submit --> AtomicUpsert[PostgreSQL Upsert in electricity_meters]
    AtomicUpsert --> Refresh[Refresh Telemetry Card with Timestamp]
    Refresh --> Done([Telemetry Logged])
```

## 5.5 UML Class Diagrams

```mermaid
classDiagram
    class Hotel {
        +int id
        +string name
        +string address
        +string city
        +string state
        +string country
        +string contact_number
        +int total_rooms
        +string logo
        +rooms: List~Room~
        +users: List~User~
    }

    class Room {
        +int id
        +int hotel_id
        +int room_number
        +RoomStatus status
        +int floor
        +Decimal nightly_price
        +string room_type
        +hotel: Hotel
        +meter: ElectricityMeter
    }

    class User {
        +int id
        +string username
        +string email
        +string password_hash
        +string first_name
        +string last_name
        +string other_info
        +UserRole role
        +hotels: List~Hotel~
    }

    class ElectricityMeter {
        +int id
        +int room_id
        +float current_reading
        +string status
        +room: Room
    }

    class RoomStatus {
        <<enumeration>>
        available
        OCCUPIED
        Maintenance
    }

    class UserRole {
        <<enumeration>>
        ADMIN
        FRONT_DESK
        PROPERTY_MANAGER
        MAINTENANCE_ENGINEER
        GUEST
    }

    Hotel "1" *-- "0..*" Room : contains
    Hotel "1" o-- "0..*" User : employs
    Room "1" -- "0..1" ElectricityMeter : monitored by
    Room --> RoomStatus : status
    User --> UserRole : role
```

## 5.6 Wireframe and UI Architecture Layouts

The frontend utilizes a modern, percentage-based responsive layout with flex wrapping to maintain fixed container geometries across varying viewport resolutions:

### 1. Authentication Portal (`/login`)
```text
+------------------------------------------------------------------+
|                      [ HOTEL MANAGER PMS ]                       |
|           Sign in to access your hotel management workspace      |
+------------------------------------------------------------------+
|  [       Sign In       ]    [     Create Account     ]           |
+------------------------------------------------------------------+
|  [ Username or Connected Email: ________________________ ]       |
|  [ Password:                    ________________________ ]       |
|                                                                  |
|  [              Sign In to Portal  ->                    ]       |
+------------------------------------------------------------------+
|  Note: Public self-registration creates standard Front Desk      |
|  accounts; Admins provision specific roles via Property Manager. |
+------------------------------------------------------------------+
```

### 2. Administrator Console (`AdminView`)
```text
+------------------------------------------------------------------+
| HOTEL MANAGER | Admin Console | Logged in as: admin  | [Log Out] |
+------------------------------------------------------------------+
| Property Directory (Page 1 of N)         [ + Create New Hotel ]  |
| Search: [ Search hotel by name, city, state...   ]               |
+------------------------------------------------------------------+
| Hotel Name       | Address & Location | Total Rooms | Actions    |
+------------------+--------------------+-------------+------------+
| Grand Azure      | Miami, FL          | 4 rooms     | [ Manage ] |
+------------------------------------------------------------------+
| [Manage Modal]: Property Info | Add Staff | Add Room | Update    |
|   Staff Roster:                                                  |
|   - Jane Doe (@frontdesk_jane)   [ Edit ] [ Send Test Email ]    |
|   Rooms in this Property:                                        |
|   - Room 101 [available] Standard | $185/night  [Edit] [Delete]  |
|   - Room 201 [Maintenance] Suite  | $350/night  [Edit] [Delete]  |
+------------------------------------------------------------------+
```

### 3. Front Desk Operations (`FrontDeskView`)
```text
+------------------------------------------------------------------+
| HOTEL MANAGER | Front Desk | Property: Grand Azure   | [Log Out] |
+------------------------------------------------------------------+
| Quick Stats: [ Ready ]   [ Occupied ]   [ Maintenance ]          |
+------------------------------------------------------------------+
| Filter: [ All ] [ Available ] [ Occupied ] [ Maintenance ]       |
+------------------------------------------------------------------+
| [ Room 101 ]       | [ Room 102 ]       | [ Room 201 ]           |
| Rate: $185/night   | Rate: $220/night   | Rate: $350/night       |
| Status: available  | Status: OCCUPIED   | Status: Maintenance    |
| [ Check In Guest ] | [ Check Out ]      | [ Cleared from Maint ] |
+------------------------------------------------------------------+
```

### 4. Property Manager Telemetry & Occupancy (`PropertyManagerView`)
```text
+------------------------------------------------------------------+
| HOTEL MANAGER | Property Manager | Grand Azure       | [Log Out] |
+------------------------------------------------------------------+
| Occupancy Rate: 33%    | Electricity Meters: 3 Active            |
+------------------------------------------------------------------+
| [ Room 101 ] | available | 142.5 kWh [Active]  | [ Log Reading ] |
| [ Room 102 ] | OCCUPIED  | 310.2 kWh [Active]  | [ Log Reading ] |
|                                                                  |
|   +----------------------------------------------------+         |
|   | Log Electricity Meter - Room 101                   |         |
|   | Reading (kWh): [ 142.5 ]                           |         |
|   | Quick Add: [ +1 ] [ +5 ] [ +10 ] [ +25 ] [ +50 ]   |         |
|   | Status: Active (Normal Operation)                  |         |
|   | [ Cancel ]                        [ Save Reading ] |         |
|   +----------------------------------------------------+         |
+------------------------------------------------------------------+
```

### 5. Dedicated Guest Discovery & Self-Service Portal (`GuestView`)
```text
+------------------------------------------------------------------+
| HOTEL MANAGER | Guest Portal | @guest_user           | [Log Out] |
+------------------------------------------------------------------+
| [ Browse Rooms ]                     [ My Bookings (1) ]         |
+------------------------------------------------------------------+
| Search: [ Hotel, city, state, room ]                             |
| [ Location: All ▼ ] [ Property: All ▼ ] [ Type: All ▼ ] [Sort ▼] |
| Price: [All] [< $150] [$150-$250] [$250-$400] [$400+] Min$-Max$  |
| Active: [Location: Miami, FL x] [Rate: $150-$250 x]  [ Reset ]   |
+------------------------------------------------------------------+
| [STANDARD]                            [● Available]              |
| Room 101 — The Grand Azure Resort (Miami, FL)                    |
| $185/night                                      [ Book Now ]     |
+------------------------------------------------------------------+
| Confirmation Modal: HM-XXXXXX | Stay Total Calculator & Receipt  |
+------------------------------------------------------------------+
```

---

# 6. Appendices

## 6.1 Meeting Minutes

### Group 3 Meeting 1: Inception and Architecture Selection
- **Date & Location:** September 15, 2026 – Morehouse College Computer Science Laboratory (Room 214)
- **Attendees:** Kalel Roscoe, Shanterrian Walker, OBrien White, Jonathan Porter, KeiShaun Mortis, Silas Erving.
- **Agenda:** Capstone project ideation, domain analysis, technology stack election.
- **Discussion Summary:** The team reviewed conventional property management pain points and identified the absence of real-time electricity telemetry as a major unsolved problem for independent hotels. The team elected Python (FastAPI) for high performance and typing ergonomics, paired with PostgreSQL 16 for ACID compliance and React 19 for a modular user interface.
- **Action Items:**
  - Kalel & Shanterrian: Outline core database schema and draft Alembic migration baseline.
  - Jonathan & OBrien: Scaffold FastAPI application and Pydantic schemas.
  - KeiShaun & Silas: Research ASHRAE thermodynamic equations for sensible heat gain telemetry.

### Group 3 Meeting 2: Inventory Schema & Migration Engineering
- **Date & Location:** October 10, 2026 – Virtual Sync (Google Meet)
- **Attendees:** Kalel Roscoe, Shanterrian Walker, OBrien White, Jonathan Porter, KeiShaun Mortis, Silas Erving.
- **Agenda:** Room inventory domain extension, floor tracking, nightly pricing decimal validation, and Alembic versioning.
- **Discussion Summary:** Finalized migration `0002` adding `floor`, `nightly_price`, and `room_type` to `rooms`. Resolved decimal rounding constraints by storing currency in `NUMERIC(10, 2)` and serializing values as exact JSON strings to prevent floating-point inaccuracies.
- **Action Items:**
  - Shanterrian & OBrien: Author Alembic migration scripts and add integration tests for combined filtering.
  - Kalel & Jonathan: Implement multi-filter search queries with inclusive bounds.

### Group 3 Meeting 3: Security Hardening, Resend Email & Guest Portal
- **Date & Location:** November 04, 2026 – Morehouse College Library Study Suite 3B
- **Attendees:** Kalel Roscoe, Shanterrian Walker, OBrien White, Jonathan Porter, KeiShaun Mortis, Silas Erving.
- **Agenda:** Replacing unauthenticated mock logins with PBKDF2 hashing, integrating Resend for transactional email, building dedicated Guest portal.
- **Discussion Summary:** Replaced legacy instant access shortcuts with an authenticated login and signup workflow. Created `hotel_manager.auth` with PBKDF2-HMAC-SHA256 and HMAC token verification. Created `hotel_manager.email_service` backed by the Resend SDK. Designed `GuestView.tsx` exclusively for users with role `GUEST`.
- **Action Items:**
  - Silas & KeiShaun: Connect Resend SDK with API endpoints, require configured `SECRET_KEY`, and lock public signup role defaults.
  - Kalel & Group: Verify automated backend tests and update project documentation.

### Group 3 Meeting 4: Rubric Remediation, Guest Discovery Engine & Admin Pricing
- **Date & Location:** November 23, 2026 – Morehouse College Computer Science Study Lab
- **Attendees:** Kalel Roscoe, Shanterrian Walker, OBrien White, Jonathan Porter, KeiShaun Mortis, Silas Erving.
- **Agenda:** Capstone rubric alignment, request logging middleware, frontend component testing, guest filtering, and admin room pricing controls.
- **Discussion Summary:** Added asynchronous HTTP request logging middleware (`log_requests_middleware`), `.github/agents/` and `.opencode/agents/` AI specification playbooks, `.env.example`, and `tests/conftest.py`. Expanded `tests/test_services.py` to 5 isolated unit tests (94% coverage on `services.py`). Configured Vitest with React Testing Library (12 passing tests across 4 files). Implemented enhanced guest discovery (location selector, price preset pills, custom min/max range, sorting, active filter chips) and admin `EditRoomModal` for nightly price and room type editing.
- **Action Items:**
  - Kalel & Group: Finalize all functional work for December 1st code freeze and prepare demo presentation.

### Group 3 Meeting 5: Code-Freeze Audit & Final Presentation Rehearsal
- **Date & Location:** December 01, 2026 – Morehouse College Senior Capstone Sync
- **Attendees:** Kalel Roscoe, Shanterrian Walker, OBrien White, Jonathan Porter, KeiShaun Mortis, Silas Erving.
- **Agenda:** Final code-freeze audit against 210-point rubric, documentation verification, and PowerPoint demo preparation.
- **Discussion Summary:** Verified clean git state on `main` (`70001c6`) with 53/53 backend Pytest tests passing and 12/12 frontend Vitest component tests passing. Audited every rubric criterion, flagged minor version/README drift items for disclosure, finalized Vision/Requirements/Design v1.1.0, and built the executive PowerPoint demo deck for the 30-minute presentation + 15-minute Q&A.
- **Action Items:**
  - All 6 Members: Rehearse 5-role live walkthrough and Q&A talking points ahead of final grading.

## 6.2 Other Supporting Documents

### Complete API Surface Reference (27 Endpoints)

*Note on Enforcement Architecture:* `GET /auth/me` verifies the HMAC-SHA256 `Authorization: Bearer` header server-side, `POST /auth/signup` restricts public self-registration to `FRONT_DESK`, and `frontend/api.ts` transmits the bearer token while `App.tsx` isolates each view by `session.role`.

| Method | Path | Frontend / Security Role Scope | Description |
|---|---|---|---|
| `GET` | `/` | Public | Service health & Resend configuration check (`{"service": "hotel-manager", "status": "ok"}`) |
| `POST` | `/auth/signup` | Public (Forced `FRONT_DESK`) | Register self-service account with PBKDF2 hash & welcome email |
| `POST` | `/auth/login` | Public | Authenticate with username/email & password; returns HMAC bearer token |
| `GET` | `/auth/me` | Bearer Token Verified | Verify JWT-style HMAC token & retrieve active user session profile |
| `POST` | `/login` | Public (Legacy) | Compatibility login endpoint issuing signed session response |
| `POST` | `/hotels` | Admin Console (`ADMIN`) | Provision new hotel record (includes `state` / province) |
| `GET` | `/hotels` | Authenticated SPA (`page`, `page_size`) | Paginated hotel directory listing |
| `GET` | `/hotels/{hotel_id}` | Authenticated SPA | Retrieve specific hotel metadata (`404` if missing) |
| `PUT` | `/hotels/{hotel_id}` | Admin Console (`ADMIN`) | Update hotel metadata (name, address, city, state, contact, capacity) |
| `DELETE` | `/hotels/{hotel_id}` | Admin Console (`ADMIN`) | Remove hotel and cascade-delete associated rooms, meters & bindings |
| `POST` | `/rooms` | Admin Console (`ADMIN`) | Add room to hotel inventory (`floor`, `nightly_price`, `room_type`, `status`) |
| `GET` | `/rooms` | Authenticated SPA (`page`, `page_size`) | Multi-variable room search (`hotel_id`, `status`, `floor`, `room_type`, `min_price`, `max_price`) |
| `GET` | `/rooms/{room_id}` | Authenticated SPA | Retrieve specific room record (`404` if missing) |
| `PUT` | `/rooms/{room_id}` | `ADMIN`, `FRONT_DESK`, `MAINTENANCE_ENGINEER`, `GUEST` | Edit room pricing/type/floor (`AdminView`) or transition room status |
| `DELETE` | `/rooms/{room_id}` | Admin Console (`ADMIN`) | Delete room (`409` if metered unless `delete_meter=true` query param is passed) |
| `POST` | `/users` | Admin Console (`ADMIN`) | Create user of any role with PBKDF2 password hash & optional hotel binding |
| `GET` | `/users` | Admin Console (`ADMIN`) | Paginated user roster with optional `role` filter |
| `PUT` | `/users/{user_id}` | Admin Console (`ADMIN`) | Update user details, change roles, or reset password (`409` on conflict) |
| `DELETE` | `/users/{user_id}` | Admin Console (`ADMIN`) | Remove user record and hotel bindings (`204 No Content`) |
| `POST` | `/users/{user_id}/connect-email` | Admin Console (`ADMIN`) | Connect user email address & dispatch Resend welcome email |
| `POST` | `/hotels/{hotel_id}/users/{user_id}/bind` | Admin Console (`ADMIN`) | Bind user to specific hotel property |
| `GET` | `/hotels/{hotel_id}/users/{user_id}` | Authenticated SPA | Verify and retrieve user assigned to specific hotel (`404` if unbound) |
| `POST` | `/meters` | `ADMIN`, `PROPERTY_MANAGER` | Create or upsert cumulative electricity meter reading (kWh) & status |
| `GET` | `/meters` | Authenticated SPA | List all active and inactive electricity submeters |
| `GET` | `/rooms/{room_id}/meter` | Authenticated SPA | Retrieve current electricity telemetry reading for a room (`404` if missing) |
| `DELETE` | `/meters/{meter_id}` | Admin Console (`ADMIN`) | Delete electricity meter record (`204 No Content`) |
| `POST` | `/email/send-test` | Admin Console (`ADMIN`) | Dispatch test notification via Resend SDK (or simulate in logs) |

### Local PostgreSQL & Development Deployment Guide

To deploy the application locally:

```bash
# 1. Configure environment variables
cp .env.example .env

# 2. (Optional for PostgreSQL persistence) Start PostgreSQL 16 container
# Note: database.py automatically falls back to local SQLite if port 5432 is unavailable.
docker compose -f local/postgres/docker-compose.yml up -d
docker exec capstone-postgres pg_isready -U capstone -d capstone

# 3. Synchronize Python virtual environment (use --link-mode=copy on Windows/OneDrive)
uv sync --link-mode=copy

# 4. Apply all declarative database migrations (0001 -> 0005)
PYTHONPATH=src uv run --no-sync alembic upgrade head

# 5. Start the FastAPI application server (default seeded accounts: admin / admin123, frontdesk_jane / password123)
uv run --no-sync uvicorn hotel_manager.main:app --app-dir src --host 127.0.0.1 --port 8000

# 6. In a separate terminal, install dependencies & launch the React 19 frontend
npm install
npm run dev

# 7. Verification test suites
uv run --no-sync pytest      # Backend: 53 tests passing (5 unit + 48 integration)
npm test                     # Frontend: 12 component tests passing across 4 Vitest suites
```

The web application is accessible at `http://localhost:3000` with interactive API documentation available at `http://127.0.0.1:8000/docs`.
