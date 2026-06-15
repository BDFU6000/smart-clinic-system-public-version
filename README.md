# SmartClinic System

<div align="center">

![System Logo](assets/logo/System_Logo.png)

![Flutter](https://img.shields.io/badge/Flutter-3.6.0-blue?logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.6.0-blue?logo=dart)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase)
![Tables](https://img.shields.io/badge/Database-70+_tables-blue)
![Roles](https://img.shields.io/badge/User_Roles-11-green)
![Languages](https://img.shields.io/badge/Languages-7_(RTL)-orange)
![AI](https://img.shields.io/badge/AI-Growth_Advisor-8A2BE2)
![License](https://img.shields.io/badge/License-Proprietary-red)

**A comprehensive multi-tenant SaaS clinic management ERP system**

### 🌐 [Live Demo → smart-clinic-system-m8c2.vercel.app](https://smart-clinic-system-m8c2.vercel.app/)

*Currently deployed on Vercel (temporary) — a custom domain will replace this once development is complete.*

[Architecture](lib/ARCHITECTURE.md) | [Setup Guide](SETUP_GUIDE.md) | [Database Schema](supabase/README.md)

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [User Roles & Use Cases](#user-roles--use-cases)
3. [Visual Use Case Diagrams](#visual-use-case-diagrams)
4. [Tech Stack](#tech-stack)
5. [Project Structure](#project-structure)
6. [Database Schema](#database-schema)
7. [Getting Started](#getting-started)
8. [Architecture](#architecture)
9. [Development Status](#development-status)
10. [Contributing](#contributing)
11. [Security](#security)
12. [License](#license)
13. [Support](#support)

---

## Overview

SmartClinic System is a full-featured **Enterprise Resource Planning (ERP)** application designed for multi-tenant clinic management. Built with **Flutter** and powered by **Supabase** (PostgreSQL), it provides a complete solution for managing medical practices, from appointments and patient records to HR, billing, and inventory.

### Key Features

- **Multi-Tenant SaaS Architecture** - System Owner manages multiple clinics with subscription plans
- **11 User Roles** - Comprehensive role-based access control for all stakeholders
- **70+ Database Tables** - Complete data model across clinical, financial, HR, inventory, and AI/analytics domains
- **AI Growth Advisor** - LLM-powered, page-scoped insights that detect problems and recommend concrete actions to grow the clinic
- **7 Languages + RTL** - Full localization (English, German, French, Turkish, Russian, Belarusian, Arabic) with right-to-left support
- **Multi-Currency** - View every business figure in any of 10 regional currencies with user-set exchange rates (USD-base)
- **Clean Architecture** - Maintainable, testable, and scalable codebase (Riverpod + GoRouter + repositories + `dartz` Either)
- **Printable Documents** - On-device PDF generation for prescriptions, payment receipts/invoices, and inventory reports

---

## Recent Major Upgrades

The platform has grown well beyond a basic clinic CRUD app. The capabilities below were built on top of the original foundation:

### AI Growth Advisor Engine
- **Problem detection → recommendation pipeline**: a SQL layer detects operational/financial issues from aggregate snapshots (cancellation spikes, profit decline, churn risk, low satisfaction, overdue debt, low stock, and more), retrieves similar past resolutions, and feeds a de-identified payload to an LLM.
- **Pluggable LLM backend**: works with any OpenAI-compatible endpoint (Ollama Cloud, self-hosted, etc.) configured purely via environment variables — no code change to swap models.
- **Page-scoped, action-oriented advice**: each admin page (Finance, Patients, Team, Inventory, Dashboard) gets growth-focused actions based on *only* that page's relevant data.
- **Multi-language & multi-currency aware**: insights are written in the user's selected language and present money in the user's region currency.
- **Learning loop & peer benchmarks**: outcomes are evaluated over time, successful resolutions become reusable knowledge cases, and clinics are compared against de-identified platform medians (cached for O(1) reads).
- **AI pricing review**: on the session-price editor, the AI assesses whether a price is healthy and suggests margin improvements.

### Session Pricing & Cost Sheets
- Per-doctor session/service pricing with an itemized **cost sheet** (materials × cost, staff × minutes × rate, doctor commission cut) and computed margin.
- **Approval workflow**: creator → Accountant review → Clinic Admin final approval; only approved sessions are bookable, with the price locked onto the appointment.

### Inventory & QR Stock Control
- **QR scan-to-withdraw**: print a QR label per item/equipment, scan with a phone camera, and withdraw/restock stock — every movement is logged (who/what/how much/when).
- **Approval rationing** when a withdrawal would cross the reorder level; full audit log and role-based visibility of quantities.
- **Box vs. piece costing**, equipment expiry/calibration dates, and role-based printable PDF reports (full list, low stock, expiring, movements, suppliers, POs).
- Full CRUD across inventory, equipment, suppliers, and purchase orders.

### Clinical Workflow
- **Prescription builder** for doctors: add medications from the clinic catalogue or free-typed external pharmacy products, save to the database, and print an A4 prescription PDF (with a Google Maps clinic-location QR) repeatedly.
- **Doctor-scoped views**: doctors see only their own patients and appointments.
- **Appointments redesign**: month calendar heatmap, duplicate-booking guard with reschedule, auto-cancel of past appointments, searchable patient/doctor/session pickers, and inline new-patient registration.

### Billing & Payments
- **In-row payments**: record a payment against an appointment with a chosen method, mark it paid, and print an **A4 receipt or thermal-style invoice**.
- Multi-currency display across the Accounting and Inventory modules (amounts stored in USD-base, converted on display, converted back on save).

### Patient Communication
- **Broadcast messaging** to smart patient segments (tomorrow's sessions, a doctor's patients on a date, or all) via WhatsApp / SMS / Telegram.
- One-tap **call / WhatsApp / SMS / Telegram** from patient records.

---

## User Roles & Use Cases

SmartClinic serves **11 distinct user roles**, each with specific responsibilities and access permissions:

| # | Role | Primary Responsibilities | Key Modules |
|---|------|-------------------------|-------------|
| 1 | **System Owner** | Platform management, clinic verification, subscription oversight | System, Clinic, Analytics |
| 2 | **Clinic Admin** | Clinic settings, staff management, subscriptions, financial reports | Clinic, HR, Billing |
| 3 | **Doctor** | Patient consultations, medical records, prescriptions, appointments | Medical, Appointments |
| 4 | **Nurse** | Patient vitals, treatment assistance, appointment coordination | Medical, Appointments |
| 5 | **Receptionist** | Appointment scheduling, patient check-in, basic inquiries | Appointments, Patients |
| 6 | **Pharmacist** | Prescription dispensing, medication inventory, POS operations | Pharmacy, Inventory |
| 7 | **Lab Technician** | Lab requests, test results, sample tracking | Laboratory |
| 8 | **Accountant** | Invoices, payments, expenses, financial reporting | Billing, Finance |
| 9 | **HR Manager** | Employee management, attendance, leave requests, training | HR, Employees |
| 10 | **Inventory Manager** | Stock management, purchase orders, supplier relations | Inventory, Suppliers |
| 11 | **Patient** | Self-service portal for appointments, records, billing | Patient Portal |

---

## Visual Use Case Diagrams

### Complete System Use Case Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                              SMARTCLINIC SYSTEM - COMPLETE USE CASE DIAGRAM                                           │
│                                          11 Roles | 8 Modules | 100+ Use Cases                                        │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘

                                            ┌───────────────────────────────────────────────────────────────────────────┐
                                            │                         SMARTCLINIC SYSTEM                              │
                                            │                                                                           │
    ┌───────────────────────────────────────┤                                                                           ├───────────────────────────────────────┐
    │                                       │                                                                           │                                       │
    │  ┌─────────────────┐                  │  ┌─────────────────────────────────────────────────────────────────────┐  │                  ┌─────────────────┐  │
    │  │  SYSTEM OWNER   │                  │  │                      CORE MODULE                                     │  │                  │  CLINIC ADMIN   │  │
    │  │  ─────────────  │─────────────────►│  │  ────────────────                                                    │  │◄─────────────────│  ─────────────  │  │
    │  │ • Manage all    │                  │  │ • Authenticate users                                                  │  │                  │ • Manage clinic │  │
    │  │   clinics       │                  │  │ • Verify clinics                                                      │  │                  │   settings      │  │
    │  │ • Verify clinics│                  │  │ • Manage subscriptions                                                │  │                  │ • Manage staff  │  │
    │  │ • Override      │                  │  │ • Send notifications                                                  │  │                  │ • View financial│  │
    │  │   decisions     │                  │  └─────────────────────────────────────────────────────────────────────┘  │                  │   reports       │  │
    │  │ • System config │                  │                                                                           │                  │ • Manage subs.  │  │
    │  └─────────────────┘                  │                                                                           │                  └─────────────────┘  │
    │                                       │                                                                           │                                       │
    │  ┌─────────────────┐                  │  ┌─────────────────────────────────────────────────────────────────────┐  │                  ┌─────────────────┐  │
    │  │     DOCTOR      │                  │  │                     MEDICAL MODULE                                   │  │                  │     NURSE       │  │
    │  │  ─────────────  │                  │  │  ────────────────                                                    │  │                  │  ─────────────  │  │
    │  │ • View appts.   │─────────────────►│  │ • Manage appointments                                                 │  │◄─────────────────│ • Take vitals   │  │
    │  │ • Consultations │                  │  │ • Create medical records                                              │  │                  │ • Assist doctor │  │
    │  │ • Create records│                  │  │ • Write prescriptions                                                 │  │                  │ • Prepare rooms │  │
    │  │ • Write Rx      │                  │  │ • Request lab tests                                                   │  │                  │ • Patient care  │  │
    │  │ • Request labs  │                  │  │ • View patient history                                                │  │                  │ • Update charts │  │
    │  └─────────────────┘                  │  └─────────────────────────────────────────────────────────────────────┘  │                  └─────────────────┘  │
    │                                       │                                                                           │                                       │
    │  ┌─────────────────┐                  │  ┌─────────────────────────────────────────────────────────────────────┐  │                  ┌─────────────────┐  │
    │  │  RECEPTIONIST   │                  │  │                  APPOINTMENT & PATIENT MODULE                        │  │                  │    PATIENT      │  │
    │  │  ─────────────  │                  │  │  ─────────────────────────                                           │  │                  │  ─────────────  │  │
    │  │ • Schedule appt.│─────────────────►│  │ • Schedule appointments                                               │  │◄─────────────────│ • Book appt.    │  │
    │  │ • Check-in      │                  │  │ • Patient registration                                                │  │                  │ • View records  │  │
    │  │ • Register pts. │                  │  │ • Check-in/out                                                        │  │                  │ • Pay bills     │  │
    │  │ • Answer calls  │                  │  │ • Send reminders                                                      │  │                  │ • Request Rx    │  │
    │  │ • Basic info    │                  │  │ • Manage waitlist                                                     │  │                  │ • Message staff │  │
    │  └─────────────────┘                  │  └─────────────────────────────────────────────────────────────────────┘  │                  └─────────────────┘  │
    │                                       │                                                                           │                                       │
    │  ┌─────────────────┐                  │  ┌─────────────────────────────────────────────────────────────────────┐  │                  ┌─────────────────┐  │
    │  │   PHARMACIST    │                  │  │                    PHARMACY MODULE                                   │  │                  │  LAB TECHNICIAN │  │
    │  │  ─────────────  │                  │  │  ───────────────                                                     │  │                  │  ────────────── │  │
    │  │ • View Rx       │─────────────────►│  │ • Dispense medications                                                │  │◄─────────────────│ • View requests │  │
    │  │ • Dispense meds │                  │  │ • Manage drug inventory                                               │  │                  │ • Enter results │  │
    │  │ • Inventory mgmt│                  │  │ • Process insurance                                                   │  │                  │ • Upload files  │  │
    │  │ • Process ins.  │                  │  │ • Print labels                                                        │  │                  │ • Track samples │  │
    │  │ • Patient counseling               │  │ • Drug interaction check                                              │  │                  │ • Notify doctor │  │
    │  └─────────────────┘                  │  └─────────────────────────────────────────────────────────────────────┘  │                  └─────────────────┘  │
    │                                       │                                                                           │                                       │
    │  ┌─────────────────┐                  │  ┌─────────────────────────────────────────────────────────────────────┐  │                  ┌─────────────────┐  │
    │  │   ACCOUNTANT    │                  │  │                     BILLING MODULE                                   │  │                  │    HR MANAGER   │  │
    │  │  ─────────────  │                  │  │  ───────────────                                                     │  │                  │  ─────────────  │  │
    │  │ • Create invoice│─────────────────►│  │ • Generate invoices                                                   │  │◄─────────────────│ • Manage emp.   │  │
    │  │ • Process paymts│                  │  │ • Process payments                                                    │  │                  │ • Approve leave │  │
    │  │ • Track expenses│                  │  │ • Insurance claims                                                    │  │                  │ • View attendance│ │
    │  │ • Financial rep.│                  │  │ • Expense tracking                                                    │  │                  │ • Manage training│ │
    │  │ • Tax reports   │                  │  │ • Financial reports                                                   │  │                  │ • Certifications│  │
    │  └─────────────────┘                  │  └─────────────────────────────────────────────────────────────────────┘  │                  └─────────────────┘  │
    │                                       │                                                                           │                                       │
    │  ┌─────────────────┐                  │  ┌─────────────────────────────────────────────────────────────────────┐  │
    │  │INVENTORY MANAGER│                  │  │                   INVENTORY MODULE                                   │  │
    │  │  ─────────────  │                  │  │  ───────────────                                                     │  │
    │  │ • Manage stock  │─────────────────►│  │ • Track inventory levels                                              │  │
    │  │ • Purchase orders│                 │  │ • Create purchase orders                                              │  │
    │  │ • Supplier mgmt │                  │  │ • Manage suppliers                                                    │  │
    │  │ • Stock alerts  │                  │  │ • Handle adjustments                                                  │  │
    │  │ • Receiving     │                  │  │ • Expiry tracking                                                     │  │
    │  └─────────────────┘                  │  └─────────────────────────────────────────────────────────────────────┘  │
    │                                       │                                                                           │
    └───────────────────────────────────────┤                                                                           ├───────────────────────────────────────┘
                                            │                         ANALYTICS MODULE                                 │
                                            │  ─────────────────                                                         │
                                            │  • System-wide dashboards                                                 │
                                            │  • Clinic performance metrics                                             │
                                            │  • Revenue analytics                                                      │
                                            │  • Utilization reports                                                    │
                                            │  • Predictive insights                                                    │
                                            └───────────────────────────────────────────────────────────────────────────┘
```

---

### Role-Specific Use Case Details

#### 1. System Owner Use Cases

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           SYSTEM OWNER USE CASES                                │
│                           ──────────────────────                                │
└─────────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │                              SYSTEM OWNER                                   │
    │                              ─────────────                                  │
    └─────────────────────────────────────────────────────────────────────────────┘
                                      │
              ┌───────────────────────┼───────────────────────┐
              │                       │                       │
              ▼                       ▼                       ▼
    ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
    │  Clinic Mgmt    │     │ Subscription    │     │  System Config  │
    │  ─────────────  │     │  ─────────────  │     │  ─────────────  │
    │ • View all      │     │ • Create plans  │     │ • Global settings│
    │   clinics       │     │ • Update pricing│     │ • Feature flags │
    │ • Verify new    │     │ • Monitor revenue│    │ • System owner  │
    │   clinics       │     │ • Track usage   │     │   management    │
    │ • Suspend       │     │ • Handle billing│     │ • Audit logs    │
    │   clinics       │     │   disputes      │     │ • Backup/restore│
    │ • Reactivate    │     │ • Generate      │     │ • API key mgmt  │
    │   clinics       │     │   invoices      │     └─────────────────┘
    └─────────────────┘     └─────────────────┘
              │
              ▼
    ┌─────────────────┐     ┌─────────────────┐
    │   Analytics     │     │  Support &      │
    │  ─────────────  │     │  ─────────────  │
    │ • System-wide   │     │ • Override      │
    │   dashboard     │     │   decisions     │
    │ • Performance   │     │ • Escalated     │
    │   metrics       │     │   support       │
    │ • Growth        │     │ • Clinic        │
    │   tracking      │     │   assistance    │
    └─────────────────┘     └─────────────────┘

    Primary Tables: system_owners, clinics, subscription_plans, insight_cases
    Primary Screens: SystemOwnerDashboard, ClinicListScreen, SubscriptionPlanScreen
```

---

#### 2. Clinic Admin Use Cases

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           CLINIC ADMIN USE CASES                                │
│                           ──────────────────────                                │
└─────────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │                              CLINIC ADMIN                                   │
    │                              ──────────────                                 │
    └─────────────────────────────────────────────────────────────────────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │             │               │               │             │
        ▼             ▼               ▼               ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│Staff Mgmt   │ │Clinic Setup │ │Subscription │ │Financial    │ │Reports      │
│──────────── │ │────────────  │ │──────────── │ │──────────── │ │──────────── │
│• Hire staff │ │• Configure  │ │• View plan  │ │• Revenue    │ │• Staff      │
│• Assign     │ │  clinic     │ │  details    │ │  dashboard  │ │  performance│
│  roles      │ │• Set working│ │• Upgrade/   │ │• Expense    │ │• Financial  │
│• Manage     │ │  hours      │ │  downgrade  │ │  tracking   │ │  statements │
│  schedules  │ │• Set        │ │• Handle     │ │• Payment    │ │• Patient    │
│• Performance│ │  services   │ │  renewals   │ │  monitoring │ │  statistics │
│  reviews    │ │• Configure  │ │• Contact    │ │• Invoice    │ │• Operational│
│• Terminate  │ │  rooms      │ │  support    │ │  generation │ │  metrics    │
│  employees  │ │• Set pricing│ │             │ │• Tax prep   │ │• Export     │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

    Primary Tables: clinic_admins, clinics, employees, invoices, subscription_*
    Primary Screens: ClinicAdminDashboard, StaffManagementScreen, FinancialReportsScreen
```

---

#### 3. Doctor Use Cases

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              DOCTOR USE CASES                                   │
│                              ──────────────                                     │
└─────────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │                                 DOCTOR                                      │
    │                                ───────                                      │
    └─────────────────────────────────────────────────────────────────────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │             │               │               │             │
        ▼             ▼               ▼               ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│Appointment  │ │Consultation │ │Medical      │ │Prescription │ │Lab Requests │
│Management   │ │──────────── │ │Records      │ │──────────── │ │──────────── │
│──────────── │ │• View       │ │──────────── │ │• Create new │ │• Order tests│
│• View daily │ │  patient    │ │• Create new │ │  Rx         │ │• View       │
│  schedule   │ │  history    │ │  record     │ │• Review     │ │  results    │
│• Confirm    │ │• Take       │ │• Update     │ │  active Rx  │ │• Approve    │
│  appts.     │ │  history    │ │  existing   │ │• Refill     │ │  reports    │
│• Reschedule │ │• Physical   │ │  records    │ │  medications│ │• Track      │
│• Cancel     │ │  exam       │ │• Add        │ │• Check drug │ │  status     │
│• No-show    │ │• Diagnosis  │ │  diagnoses  │ │  interactions│ │• Print     │
│  follow-up  │ │• Treatment  │ │• Add        │ │• Print Rx   │ │  requisitions│
│             │ │  planning   │ │  allergies  │ │             │ │             │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

    Primary Tables: doctors, appointments, medical_records, prescriptions, lab_requests
    Primary Screens: DoctorDashboard, AppointmentCalendarScreen, ConsultationScreen, PatientRecordScreen
```

---

#### 4. Nurse Use Cases

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                               NURSE USE CASES                                   │
│                               ─────────────                                     │
└─────────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │                                 NURSE                                       │
    │                                ───────                                      │
    └─────────────────────────────────────────────────────────────────────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │             │               │               │             │
        ▼             ▼               ▼               ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│Vital Signs  │ │Appointment  │ │Patient Care │ │Treatment    │ │Documentation│
│──────────── │ │Support      │ │──────────── │ │Assistance   │ │──────────── │
│• Record     │ │──────────── │ │• Prepare    │ │──────────── │ │• Update     │
│  vitals     │ │• Room       │ │  examination│ │• Administer │ │  nursing    │
│• Update     │ │  preparation│ │  rooms      │ │  medications│ │  notes      │
│  growth     │ │• Patient    │ │• Assist     │ │• Wound care │ │• Care plan  │
│  charts     │ │  escort     │ │  during     │ │• IV         │ │  updates    │
│• Flag       │ │• Queue      │ │  procedures │ │  management │ │• Incident    │
│  abnormal   │ │  management │ │• Patient    │ │• Catheter   │ │  reports    │
│  readings   │ │• Waitlist   │ │  education  │ │  care       │ │• Shift      │
│• Pain       │ │  coordination│ │• Discharge  │ │• Specimen   │ │  handoff    │
│  assessment │ │             │ │  planning   │ │  collection │ │             │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

    Primary Tables: employees (nurse), appointments, medical_records
    Primary Screens: NurseDashboard, VitalsEntryScreen, AppointmentSupportScreen
```

---

#### 5. Receptionist Use Cases

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           RECEPTIONIST USE CASES                                │
│                           ──────────────────────                                │
└─────────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │                              RECEPTIONIST                                   │
    │                              ──────────────                                 │
    └─────────────────────────────────────────────────────────────────────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │             │               │               │             │
        ▼             ▼               ▼               ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│Appointment  │ │Patient      │ │Check-in/    │ │Communication│ │Administrative│
│Scheduling   │ │Registration │ │Check-out    │ │──────────── │ │────────────  │
│──────────── │ │────────────  │ │──────────── │ │• Answer     │ │• File       │
│• Book new   │ │• Register   │ │• Verify     │ │  phone calls│ │  management │
│  appts.     │ │  new        │ │  insurance  │ │• Transfer   │ │• Data entry │
│• Reschedule │ │  patients   │ │• Collect    │ │  calls      │ │• Report     │
│• Cancel     │ │• Update     │ │  co-pays    │ │• Take       │ │  generation │
│  appts.     │ │  patient    │ │• Issue      │ │  messages   │ │• Phone      │
│• Waitlist   │ │  info       │ │  receipts   │ │• Handle     │ │  directory  │
│  management │ │• Verify     │ │• Schedule   │ │  complaints │ │• Mail       │
│• Reminder   │ │  identity   │ │  follow-ups │ │• FAQ        │ │  handling   │
│  calls      │ │             │ │             │ │  answers    │ │             │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

    Primary Tables: appointments, patients, payments
    Primary Screens: ReceptionistDashboard, AppointmentSchedulerScreen, PatientCheckInScreen
```

---

#### 6. Pharmacist Use Cases

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                            PHARMACIST USE CASES                                 │
│                            ─────────────────────                                │
└─────────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │                               PHARMACIST                                    │
    │                               ────────────                                  │
    └─────────────────────────────────────────────────────────────────────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │             │               │               │             │
        ▼             ▼               ▼               ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│Prescription │ │Dispensing   │ │Inventory    │ │Insurance    │ │Patient      │
│Processing   │ │──────────── │ │Management   │ │Processing   │ │Counseling   │
│──────────── │ │• Verify Rx  │ │──────────── │ │──────────── │ │──────────── │
│• Receive    │ │  accuracy   │ │• Monitor    │ │• Process    │ │• Medication │
│  e-Rx       │ │• Check for  │ │  drug stock │ │  insurance  │ │  counseling │
│• Review Rx  │ │  allergies  │ │• Order      │ │  claims     │ │• Side effect│
│  for safety │ │• Label      │ │  restocks   │ │• Handle     │ │  education  │
│• Check drug │ │  medications│ │• Track      │ │  rejections │ │• Dosage     │
│  interactions│ │• Dispense  │ │  expirations│ │• Process    │ │  instructions│
│• Contact    │ │  to patient │ │• Conduct    │ │  co-pays    │ │• OTC        │
│  prescriber │ │• Document   │ │  inventory  │ │• Billing    │ │  recommendations│
│  for issues │ │  dispensing │ │  counts     │ │             │ │             │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

    Primary Tables: prescriptions, medicines, inventory_items, employees (pharmacist)
    Primary Screens: PharmacistDashboard, PrescriptionQueueScreen, DispensingScreen
```

---

#### 7. Lab Technician Use Cases

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         LAB TECHNICIAN USE CASES                                │
│                         ────────────────────────                                │
└─────────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │                             LAB TECHNICIAN                                  │
    │                             ────────────────                                │
    └─────────────────────────────────────────────────────────────────────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │             │               │               │             │
        ▼             ▼               ▼               ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│Test Request │ │Sample       │ │Test         │ │Results      │ │Equipment &  │
│Management   │ │Collection   │ │Performance  │ │Entry        │ │Quality      │
│──────────── │ │────────────  │ │──────────── │ │──────────── │ │──────────── │
│• View       │ │• Patient    │ │• Perform    │ │• Enter test │ │• Equipment  │
│  incoming   │ │  identification│  lab tests  │ │  results    │ │  maintenance│
│  requests   │ │• Sample     │ │• Operate    │ │• Upload     │ │• Quality    │
│• Prioritize │ │  collection │ │  lab        │ │  images/    │ │  control    │
│  by urgency │ │• Label      │ │  equipment  │ │  files      │ │  checks     │
│• Print      │ │  specimens  │ │• Calibrate  │ │• Verify     │ │• Reagent    │
│  requisition│ │• Track      │ │  instruments│ │  accuracy   │ │  management │
│  forms      │ │  chain of   │ │• Follow     │ │• Flag       │ │• Safety     │
│• Schedule   │ │  custody    │ │  SOPs       │ │  critical   │ │  compliance │
│  tests      │ │• Prepare    │ │• Document   │ │  values     │ │• Waste      │
│             │ │  samples    │ │  procedures │ │• Release    │ │  disposal   │
│             │ │             │ │             │ │  results    │ │             │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

    Primary Tables: lab_requests, employees (lab tech), medical_records
    Primary Screens: LabDashboard, TestRequestScreen, ResultsEntryScreen
```

---

#### 8. Accountant Use Cases

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           ACCOUNTANT USE CASES                                  │
│                           ─────────────────────                                 │
└─────────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │                               ACCOUNTANT                                    │
    │                               ────────────                                  │
    └─────────────────────────────────────────────────────────────────────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │             │               │               │             │
        ▼             ▼               ▼               ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│Accounts     │ │Accounts     │ │Payment      │ │Financial    │ │Tax &        │
│Receivable   │ │Payable      │ │Processing   │ │Reporting    │ │Compliance   │
│──────────── │ │────────────  │ │──────────── │ │──────────── │ │──────────── │
│• Generate   │ │• Process    │ │• Receive    │ │• Daily      │ │• Prepare    │
│  patient    │ │  vendor     │ │  payments   │ │  revenue    │ │  tax        │
│  invoices   │ │  payments   │ │• Reconcile  │ │  reports    │ │  documents  │
│• Track      │ │• Record     │ │  transactions│ │• Monthly    │ │• File       │
│  outstanding│ │  expenses   │ │• Handle     │ │  closing    │ │  returns    │
│  balances   │ │• Manage     │ │  refunds    │ │• Annual     │ │• Audit      │
│• Send       │ │  accounts   │ │• Process    │ │  financial  │ │  support    │
│  payment    │ │  payable    │ │  insurance  │ │  statements │ │• Compliance │
│  reminders  │ │  aging      │ │  payments   │ │• Budget     │ │  reporting  │
│• Write-off  │ │• Verify     │ │• Deposit    │ │  vs actual │ │• Regulatory │
│  bad debts  │ │  expense    │ │  receipts   │ │  analysis   │ │  filings    │
│             │ │  reports    │ │             │ │             │ │             │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

    Primary Tables: invoices, payments, expenses, insurance_claims
    Primary Screens: AccountantDashboard, InvoiceManagementScreen, FinancialReportsScreen
```

---

#### 9. HR Manager Use Cases

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                            HR MANAGER USE CASES                                 │
│                            ─────────────────────                                │
└─────────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │                               HR MANAGER                                    │
    │                               ────────────                                  │
    └─────────────────────────────────────────────────────────────────────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │             │               │               │             │
        ▼             ▼               ▼               ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│Recruitment  │ │Employee     │ │Attendance   │ │Leave        │ │Training &   │
│& Onboarding │ │Records Mgmt │ │Management   │ │Management   │ │Development  │
│──────────── │ │────────────  │ │──────────── │ │──────────── │ │──────────── │
│• Post       │ │• Maintain   │ │• Monitor    │ │• Review     │ │• Identify   │
│  positions  │ │  employee   │ │  daily      │ │  leave      │ │  training   │
│• Screen     │ │  files      │ │  attendance │ │  requests   │ │  needs      │
│  candidates │ │• Update     │ │• Approve/   │ │• Approve/   │ │• Schedule   │
│• Conduct    │ │  personal   │ │  reject     │ │  reject     │ │  training   │
│  interviews │ │  info       │ │  timesheets │ │  absences   │ │  sessions   │
│• Process    │ │• Manage     │ │• Track      │ │• Monitor    │ │• Track      │
│  new hires  │ │  job titles │ │  overtime   │ │  balances   │ │  completions│
│• Orientation│ │• Handle     │ │• Generate   │ │• Track      │ │• Manage     │
│  coordination│ │  promotions │ │  attendance │ │  accruals   │ │  certifications│
│• Document   │ │• Process    │ │  reports    │ │• Generate   │ │• Tuition    │
│  verification│ │  transfers  │ │• Export     │ │  leave      │ │  reimbursement│
│             │ │• Termination│ │  for payroll│ │  reports    │ │             │
│             │ │  processing │ │             │ │             │ │             │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

    Primary Tables: employees, attendance, leave_requests, leave_balances, certifications, trainings
    Primary Screens: HRDashboard, EmployeeManagementScreen, AttendanceScreen, LeaveApprovalScreen
```

---

#### 10. Inventory Manager Use Cases

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        INVENTORY MANAGER USE CASES                              │
│                        ─────────────────────────────                            │
└─────────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │                            INVENTORY MANAGER                                │
    │                            ─────────────────────                            │
    └─────────────────────────────────────────────────────────────────────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │             │               │               │             │
        ▼             ▼               ▼               ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│Stock        │ │Purchase     │ │Supplier     │ │Inventory    │ │Receiving &  │
│Management   │ │Orders       │ │Management   │ │Control      │ │Shipping     │
│──────────── │ │────────────  │ │──────────── │ │──────────── │ │──────────── │
│• Monitor    │ │• Create     │ │• Maintain   │ │• Conduct    │ │• Receive    │
│  stock      │ │  purchase   │ │  supplier   │ │  cycle      │ │  shipments  │
│  levels     │ │  orders     │ │  database   │ │  counts     │ │• Inspect    │
│• Set        │ │• Track      │ │• Negotiate  │ │• Investigate│ │  goods      │
│  reorder    │ │  order      │ │  contracts  │ │  variances  │ │• Update     │
│  points     │ │  status     │ │• Evaluate   │ │• Process    │ │  inventory  │
│• Handle     │ │• Receive    │ │  supplier   │ │  adjustments│ │  records    │
│  stock      │ │  goods      │ │  performance│ │• Manage     │ │• Process    │
│  transfers  │ │• Verify     │ │• Process    │ │  returns    │ │  returns to │
│• Identify   │ │  invoices   │ │  supplier   │ │• Handle     │ │  suppliers  │
│  slow-moving│ │• Coordinate │ │  payments   │ │  damaged    │ │• Ship       │
│  items      │ │  deliveries │ │             │ │  goods      │ │  outgoing   │
│             │ │             │ │             │ │             │ │  shipments  │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

    Primary Tables: inventory_items, suppliers, purchase_orders, inventory_adjustments
    Primary Screens: InventoryDashboard, StockManagementScreen, PurchaseOrderScreen, SupplierScreen
```

---

#### 11. Patient Use Cases

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                             PATIENT USE CASES                                   │
│                             ─────────────────                                   │
└─────────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │                                PATIENT                                      │
    │                                ───────                                      │
    └─────────────────────────────────────────────────────────────────────────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │             │               │               │             │
        ▼             ▼               ▼               ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│Appointment  │ │Medical      │ │Billing &    │ │Prescription │ │Communication│
│Booking      │ │Records      │ │Payments     │ │Management   │ │──────────── │
│──────────── │ │────────────  │ │──────────── │ │──────────── │ │• Message    │
│• Book       │ │• View       │ │• View       │ │• View active│ │  doctors    │
│  appointment│ │  medical    │ │  invoices   │ │  prescriptions│ │• Receive    │
│• Reschedule │ │  history    │ │• Make       │ │• Request    │ │  reminders  │
│  appointment│ │• View       │ │  payments   │ │  refills    │ │• Health     │
│• Cancel     │ │  lab results│ │• Update     │ │• Medication │ │  education  │
│  appointment│ │• Download   │ │  insurance  │ │  reminders  │ │• Complete   │
│• View       │ │  records    │ │  info       │ │• Set        │ │  forms      │
│  doctor's   │ │• Share      │ │• Insurance  │ │  pharmacy   │ │• Provide    │
│  schedule   │ │  records    │ │  claims     │ │  preference │ │  feedback   │
│• Receive    │ │             │ │  tracking   │ │             │ │             │
│  reminders  │ │             │ │             │ │             │ │             │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

    Primary Tables: patients, appointments, medical_records, payments, patient_insurances
    Primary Screens: PatientPortalDashboard, AppointmentBookingScreen, MedicalRecordsScreen, BillingScreen
```

---

## Role Interaction Flow

```mermaid
sequenceDiagram
    participant P as 👤 Patient
    participant R as 📞 Receptionist
    participant D as 👨‍⚕️ Doctor
    participant N as 🩺 Nurse
    participant PH as 💊 Pharmacist
    participant A as 💰 Accountant

    Note over P,A: 🏥 Patient Journey - Multi-Role Interaction

    P->>R: 📅 Book Appointment
    R-->>P: ✅ Confirm Appointment
    
    P->>R: 🚪 Check-in
    R->>D: 🔔 Notify Patient Arrived
    D->>N: 🏥 Prepare Room
    P->>D: 🩺 Arrive for Consultation
    
    D->>N: 📋 Take Vitals
    N-->>D: 📊 Vitals Readings
    D->>N: 📝 Create Medical Record
    D->>PH: 💊 Write Prescription
    D->>A: 🧪 Request Lab Work
    
    P->>A: 💳 Pay Bill
    A-->>P: 🧾 Receipt
    P->>PH: 💊 Get Medications
    PH-->>P: ✅ Medications Dispensed
```

---

## Tech Stack

### Frontend
- **Flutter** 3.6.0+ - Cross-platform UI framework
- **Riverpod** 2.5.1 - Reactive state management
- **GoRouter** 14.2.0 - Declarative navigation
- **Freezed** 2.5.2 - Code generation for immutable models

### Backend
- **Supabase** - Backend-as-a-Service (PostgreSQL)
- **Real-time subscriptions** - Live data updates
- **Row Level Security (RLS)** - Data access control
- **Edge Functions (Deno/TS)** - Serverless functions for OTP/auth, AI insight generation, and AI pricing review
- **Pluggable LLM** - Any OpenAI-compatible endpoint (Ollama Cloud / self-hosted) for the AI Growth Advisor

### Key Packages

| Package | Purpose |
|---------|---------|
| `supabase_flutter` | Backend connectivity |
| `flutter_riverpod` | State management |
| `go_router` | Navigation & routing |
| `dartz` | Functional programming (Either type) |
| `equatable` | Value equality |
| `google_fonts` | Typography |
| `flutter_animate` | Animations |
| `flutter_localizations` + `intl` | 7-language localization & RTL (gen-l10n / ARB) |
| `pdf` + `printing` | PDF generation (prescriptions, receipts, reports) |
| `qr_flutter` + `mobile_scanner` | QR label generation & camera scanning (stock control) |
| `url_launcher` | Call / WhatsApp / SMS / Telegram launching |
| `excel` | Excel export |
| `flutter_secure_storage` | Secure token storage |

---

## Project Structure

```
smart_clinic_system/
├── lib/
│   ├── main.dart                      # App entry point
│   ├── app/                           # App-level configuration
│   │   ├── app.dart                   # Root widget
│   │   └── router/
│   │       └── app_router.dart        # GoRouter setup
│   │
│   ├── core/                          # Core functionality
│   │   ├── config/                    # Configuration
│   │   │   ├── app_config.dart
│   │   │   └── supabase_config.dart
│   │   ├── constants/                 # Constants & Enums
│   │   │   ├── app_constants.dart
│   │   │   ├── enums.dart
│   │   │   └── user_roles.dart
│   │   ├── errors/                    # Error handling
│   │   │   ├── exceptions.dart
│   │   │   └── failures.dart
│   │   ├── utils/                     # Utilities
│   │   │   ├── logger.dart
│   │   │   ├── date_utils.dart
│   │   │   └── validators.dart
│   │   └── theme/                     # Theme configuration
│   │       ├── app_colors.dart
│   │       └── app_typography.dart
│   │
│   ├── data/                          # Data layer
│   │   ├── models/                    # 18 data models
│   │   │   ├── appointment_model.dart
│   │   │   ├── clinic_model.dart
│   │   │   ├── doctor_model.dart
│   │   │   ├── patient_model.dart
│   │   │   ├── employee_model.dart
│   │   │   ├── medical_record_model.dart
│   │   │   ├── prescription_model.dart
│   │   │   ├── invoice_model.dart
│   │   │   └── ...
│   │   └── repositories/              # 11 repositories
│   │       ├── auth_repository.dart
│   │       ├── clinic_repository.dart
│   │       ├── appointment_repository.dart
│   │       └── ...
│   │
│   ├── features/                      # Feature modules
│   │   ├── auth/                      # Authentication
│   │   ├── analytics/                 # Dashboards & insights
│   │   ├── billing/                   # Invoices & payments
│   │   ├── hr/                        # Employee management
│   │   ├── inventory/                 # Stock management
│   │   ├── medical/                   # Clinical operations
│   │   └── system_owner/              # Platform administration
│   │
│   └── shared/                        # Shared code
│       ├── widgets/                   # Reusable widgets
│       │   ├── custom_button.dart
│       │   ├── custom_text_field.dart
│       │   ├── empty_state.dart
│       │   ├── status_badge.dart
│       │   └── ...
│       └── theme/
│           └── app_theme.dart
│
├── supabase/                          # Database schema
│   ├── README.md                      # Complete schema documentation with ERD
│   ├── tables/                        # Legacy monolithic schema
│   │   └── tables.schem
│   └── modules/                       # Modular SQL files
│       ├── core/                      # Authentication & System
│       ├── clinic/                    # Clinic Management
│       ├── medical/                   # Medical Operations
│       ├── hr/                        # Human Resources
│       ├── billing/                   # Billing & Insurance
│       ├── inventory/                 # Inventory Management
│       ├── legal/                     # Contracts & Legal
│       └── analytics/                 # Business Intelligence
│
├── assets/                            # Static resources
│   ├── images/
│   ├── icons/
│   ├── logo/
│   └── fonts/
│
└── test/                              # Unit & widget tests
```

---

## Database Schema

The system uses **70+ PostgreSQL tables** organized into the modules below:

| Module | Description |
|--------|-------------|
| 🔐 **Core** | System owners, clinic admins, OTP, password resets |
| 🏥 **Clinic** | Clinics, subscriptions, usage tracking |
| 🩺 **Medical** | Doctors (as employees), patients, appointments, records, prescriptions, labs |
| 👥 **HR** | Employees, attendance, leave requests, certifications, training |
| 💰 **Billing** | Payments, invoices, expenses, insurance |
| 💵 **Session Pricing** | Per-doctor session prices with cost sheets and approval state |
| 📦 **Inventory** | Items, suppliers, purchase orders, adjustments, stock movements (QR) |
| 📜 **Legal** | Contracts, templates, analysis |
| 🤖 **AI / Analytics** | KPI/health/economics snapshots, churn & debt records, insight cases, AI insights cache, learning-outcome log, peer-benchmark cache |
| 🌐 **Localization** | Currencies & exchange rates |

> **Note:** Doctors are not a standalone table — they are onboarded as staff in the `employees` table with `role = 'Doctor'`.

For complete database documentation with ERD, see [supabase/README.md](supabase/README.md)

---

## Getting Started

### Prerequisites

- Flutter SDK 3.6.0 or higher
- Dart SDK 3.6.0 or higher
- Supabase account and project
- Android Studio / VS Code with Flutter extensions

### Installation

1. **Clone the repository**
   ```bash
   cd D:\smart_clinic_system
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure Supabase**

   Edit `lib/core/config/supabase_config.dart`:
   ```dart
   static const String _supabaseUrl = 'YOUR_SUPABASE_URL';
   static const String _supabaseAnonKey = 'YOUR_SUPABASE_ANON_KEY';
   ```

4. **Run code generation** (if using freezed/json_serializable)
   ```bash
   flutter pub run build_runner build --delete-conflicting-outputs
   ```

5. **Run the application**
   ```bash
   flutter run
   ```

### Available Commands

```bash
# Install dependencies
flutter pub get

# Generate code (models, providers)
flutter pub run build_runner build --delete-conflicting-outputs

# Run tests
flutter test

# Analyze code
flutter analyze

# Build APK
flutter build apk --release

# Build for Web
flutter build web --release
```

---

## Architecture

SmartClinic follows **Clean Architecture** principles:

### Layers

1. **Presentation Layer** (`features/*/presentation/`)
   - Screens, widgets, and Riverpod providers
   - No business logic, only UI and state display

2. **Domain Layer** (`features/*/domain/`)
   - Pure business logic (use cases)
   - Repository interfaces
   - Entities (business objects)

3. **Data Layer** (`data/`)
   - Repository implementations
   - Data models (DTOs)
   - Remote (Supabase) and local data sources

### State Management

Using **Riverpod** with multiple provider types:

```dart
@riverpod
Future<List<PatientModel>> patients(PatientsRef ref) async {
  final repository = ref.read(patientRepositoryProvider);
  final result = await repository.getAllPatients();
  return result.fold(
    (failure) => throw Exception(failure.message),
    (patients) => patients,
  );
}
```

### Error Handling

Functional error handling with `dartz` Either type:

```dart
Future<Either<Failure, SuccessType>> operation() async {
  try {
    final result = await repository.doSomething();
    return Right(result);
  } catch (e) {
    return Left(Failure(message: 'Error occurred: $e'));
  }
}
```

---

## Development Status

### Completed

- [x] Core configuration and Supabase setup
- [x] Data models and repository layer
- [x] Authentication flow with OTP
- [x] System Owner & Clinic Admin dashboards
- [x] Live, real-data dashboards for Doctor, Receptionist, and Accountant roles
- [x] Billing and invoicing module + in-row payments with printable receipts/invoices
- [x] HR management screens
- [x] Inventory management (full CRUD, QR scan-to-withdraw, box/piece costing, expiry, PDF reports)
- [x] Medical records and prescription builder (clinic + external meds, printable PDF with maps QR)
- [x] Session pricing with cost sheets and approval workflow
- [x] **AI Growth Advisor** engine (detection → retrieval → LLM → cached insights, page-scoped)
- [x] **Multi-language support (i18n)** — 7 languages with RTL Arabic
- [x] **Multi-currency** display with user-set exchange rates
- [x] Appointment calendar heatmap, duplicate guard, and auto-cancel of past appointments
- [x] Patient broadcast messaging (WhatsApp / SMS / Telegram)
- [x] Export to PDF for prescriptions, receipts, and inventory reports

### In Progress

- [ ] Remaining role dashboards still on placeholder data (System Owner, Nurse, Pharmacist, Lab Tech, HR, Inventory, Employee, Patient)
- [ ] Localization of the Session Pricing screens (last untranslated area)
- [ ] Pharmacy/POS dispensing depth
- [ ] Clinic-scoped inventory (items currently not filtered by `clinic_id`)

### Planned

- [ ] **Re-enable and harden Row Level Security (RLS)** for true multi-tenant isolation
- [ ] Automated test coverage
- [ ] Offline-first architecture
- [ ] Push notifications
- [ ] Dark mode theme

---

## Testing

```bash
# Run all tests
flutter test

# Run with coverage
flutter test --coverage

# Generate coverage report
genhtml coverage/lcov.info -o coverage/html
```

---

## Documentation

- **[Architecture Documentation](lib/ARCHITECTURE.md)** - Detailed architecture and patterns
- **[Setup Guide](SETUP_GUIDE.md)** - Step-by-step setup instructions
- **[Database Schema](supabase/README.md)** - Complete table documentation with ERD
- **[API Reference](https://supabase.com/docs)** - Supabase documentation

---

## Contributing

This is a proprietary project. For internal development:

1. Create a feature branch from `develop`
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. Make your changes and write tests

3. Follow coding standards:
   - Files: snake_case (`app_router.dart`)
   - Classes: PascalCase (`AppRouter`)
   - Variables/Functions: camelCase (`currentUser`)

4. Submit a pull request

---

## Security

- **Environment Variables**: Never commit sensitive data
- **Supabase RLS**: Row Level Security for data access
- **Secure Storage**: Tokens stored in `flutter_secure_storage`
- **Input Validation**: All user inputs validated

---

## License

**Proprietary Software** - All rights reserved.

This software and associated documentation files are the property of the copyright holders. Unauthorized copying, distribution, or use is strictly prohibited.

---

## Support

For questions or issues:
- Check the [Setup Guide](SETUP_GUIDE.md)
- Review [Architecture Documentation](lib/ARCHITECTURE.md)
- Contact the development team

**WhatsApp:** +218918474887

**Facebook:** [SmartClinic System](https://www.facebook.com/profile.php?id=61571117210592)

---

<div align="center">

**Smart Clinic System** - Empowering healthcare management

Built with Flutter and Supabase

</div>
