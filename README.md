# CareFlow OS — Healthcare Operations & Workflow Automation Platform

**CareFlow OS** is an end-to-end, role-based **Healthcare Operations & EHR Orchestration Platform** developed by **[Nuvora.One](https://nuvora.one)**.

It streamlines front-desk intake, appointment scheduling, insurance eligibility and claims scrubbing, ambient clinical documentation, lab routing, and facility operations in a single responsive command center protected by 8-tier authenticated RBAC.

> **Live Demo**: [careflow.nuvora.one](https://careflow.nuvora.one) • **API**: [careflow-api.nuvora.one](https://careflow-api.nuvora.one) • **Built by**: [Nuvora.One](https://nuvora.one)

---

## Live Platform Video Walkthrough

Watch the full authenticated walkthrough (Login Portal → Super Admin Command Center → Front Desk RBAC Masking → Intake & OCR → Pre-Check-In → Scheduling & Rostering → Billing Scrubber → Clinical SOAP & Lab Routing → Bed Operations → Grouped Authority Matrix):

- **[Watch / Download `CareFlow_OS_Live_Demo.mp4`](demo/CareFlow_OS_Live_Demo.mp4)** *(1440×900 H.264, 1m 16s, 1.72 MB)*

---

## System Architecture & Core Capabilities

```mermaid
flowchart LR
    L[Authenticated Login & 8-Tier RBAC] --> A[Patient Pre-Check-In & OCR Scan]
    A --> B[Intake & HL7 FHIR R4 Sync]
    B --> C[Scheduling, Reminders & Shift Rostering]
    C --> D[X12 Eligibility & Claims Scrubbing]
    D --> E[Ambient Clinical Scribe & Lab Triage]
    E --> F[Bed Turnover, Pharmacy & Facility Ops]
    B & C & D & E & F --> G[Unified Live Operations Command Center]
```

### Core Operational Suites

1. **Digital Patient Intake & OCR Registration**
   - Mobile-first pre-check-in for demographics, allergies, medications, and digital canvas consent signatures (`HIPAA`, `Treatment`, `Financial Responsibility`).
   - Automated photo ID & insurance card extraction (`RapidOCR`) with confidence scoring and inline verification.
   - Maps patient intake, coverage, allergies, and signed consents directly into an **HL7 FHIR R4** bundle.

2. **Appointment Scheduling, Waitlist & Staff Rostering**
   - Two-way SMS/WhatsApp reminders (`CONFIRM`, `CANCEL`, `RESCHEDULE`) with automatic waitlist backfilling when slots open.
   - Dynamic doctor & nurse shift rostering matched to predicted patient volume, certifications, and overtime caps, plus automated shift-swap validation.
   - Resilient `Promise.allSettled` loading with clear live/empty/error states.

3. **Revenue Cycle & Insurance Billing**
   - Automated 48-hour pre-visit **X12 270/271** eligibility verification checking coverage, copays, and deductibles.
   - AI-assisted **ICD-10-CM** & **CPT** code suggestions, modifier/prior-auth claims scrubbing (`-25`, `-95`, `-LT/-RT`), and 1-click claim repair before submission.

4. **Clinical Documentation & Critical Lab Triage**
   - Consultation speech-to-text scribing generating structured **SOAP notes** and patient discharge summaries for physician sign-off.
   - Automated lab routing that escalates critical values immediately to physicians while releasing normal results cleanly to the patient portal.

5. **Supply Chain, Bed Turnover & Facility Compliance**
   - Automated par-level inventory replenishment purchase orders, discharge-to-housekeeping (**EVS**) bed sanitization triggers, and continuous cold-chain/utility excursion alerts.

6. **8-Tier Authenticated Authority & RBAC Matrix (`L10` → `L100`)**
   - Role-verified authentication via **email, username, or Patient ID (MRN)** automatically enforces authority levels—no manual role switching.
   - Distinct tiers from **Patient Self-Service (`L10`)**, **Front Desk Registrar (`L20`)**, **Billing Specialist (`L30`)**, **Triage Nurse (`L40`)**, **Attending Physician (`L50`)**, and **Facility Ops Admin (`L80`)** up to **CMIO (`L90`)** and **Super Admin (`L100`)**, with hierarchy-enforced user management.
   - **Patient Portal Auto-Provisioning & Emergency Walk-In Access**: Pre-check-in automatically creates a patient login (emailed via `n8n` with forced password update), while emergency/walk-in patients receive MRN-based credentials manageable from the Front Desk Registrar console and self-service Account page.
   - **Grouped Sticky Matrix UI**: Color-coded permission categories (`Data Visibility`, `Intake & Scheduling`, `Billing & RCM`, `Clinical & Labs`, `Facility Ops & Admin`) with sticky role and column headers.

---

## System Screenshots & Walkthrough

### Authenticated Login Portal & System Hub

| CareFlow OS Login Portal | CareFlow OS Command Center |
| :---: | :---: |
| ![Login Portal](screenshots/00_login_portal.png) | ![System Hub](screenshots/01_system_hub.png) |

### Unified Live Operations Dashboard (Super Admin vs. Front Desk RBAC)

| Super Admin View (`L100`) | Front Desk Authority-Masked View (`L20`) |
| :---: | :---: |
| ![Live Dashboard Super Admin](screenshots/02_live_dashboard_super_admin.png) | ![Live Dashboard Front Desk Masked](screenshots/03_live_dashboard_front_desk_masked.png) |

---

### Patient Intake, HIPAA Consents & RapidOCR Scanning

| Intake & OCR Scanner Console | Mobile Patient Pre-Check-In |
| :---: | :---: |
| ![Intake OCR](screenshots/04_module1_intake_ocr.png) | ![Mobile Check-In](screenshots/05_module1_mobile_checkin.png) |

---

### Patient Reminders & Dynamic Staff Shift Rostering

| Automated Appointment Reminders | Dynamic Doctor & Nurse Shift Rostering |
| :---: | :---: |
| ![Scheduling Reminders](screenshots/06_module2_scheduling_reminders.png) | ![Shift Rostering](screenshots/07_module2_shift_rostering.png) |

---

### Revenue Cycle Billing, Clinical SOAP & Lab Routing

| Eligibility & AI Claims Scrubber | Ambient Clinical SOAP Scribing |
| :---: | :---: |
| ![Billing Scrubber](screenshots/08_module3_billing_scrubber.png) | ![Clinical SOAP](screenshots/09_module4_clinical_soap.png) |

| Critical Lab & Diagnostic Routing | Beds, Inventory & Facility Ops |
| :---: | :---: |
| ![Lab Routing](screenshots/10_module4_lab_routing.png) | ![Operations Beds](screenshots/11_module5_operations_beds.png) |

---

### 8-Tier Grouped RBAC Authority Matrix

![Authority RBAC Matrix](screenshots/12_authority_rbac_matrix.png)

---

## EHR & Enterprise Integrations

CareFlow OS integrates as an orchestration layer alongside existing healthcare systems:
- **HL7 FHIR R4**: Syncs `/Patient`, `/Coverage`, `/AllergyIntolerance`, `/Consent`, and `DocumentReference` bundles.
- **HL7 v2 / Interface Engines**: Connects with Mirth Connect, Rhapsody, or Cloverleaf (`ADT^A04`, `SIU^S12`, `ORU^R01`, `ADT^A03`).
- **Clearinghouses & Messaging**: X12 `270/271`, `278`, and `837` billing workflows plus SMS/WhatsApp patient notifications and credential emails via `n8n`.

---

## Interested in Deploying CareFlow OS?

Visit **[nuvora.one](https://nuvora.one)** or email **[info@nuvora.one](mailto:info@nuvora.one)** to schedule a guided workflow audit and live demo.
