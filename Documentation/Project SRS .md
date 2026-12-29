# Software Requirements Specification (SRS)

## Silent Soul – Smart Animal Rescue and Welfare Management System


**Project Type:** Final-Year Capstone Project (MERN Stack)\
**Team Members:** Ujwal Tayde, Yash Fundkar , Harsh Bhosale, Shubham Wagh, 

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) defines the functional, non-functional, interface, and data requirements for **Silent Soul – Smart Animal Rescue and Welfare Management System**. It serves as the primary baseline for the development team, college mentor/evaluators, and testers to ensure a shared understanding of what the system must deliver.

### 1.2 Scope

**Silent Soul** is a full-stack web platform connecting **Citizens**, **Animal Rescuers**, **Animal Welfare NGOs**, and **Administrators**. It replaces fragmented phone calls and social media posts with a centralized workflow for reporting animals in distress, coordinating field rescues, managing shelter intake and medical records, facilitating adoptions, and tracking donations.

**Out of Scope:**

* Automated drone or hardware-based rescue mechanisms.
* Commercial livestock, farming, or agricultural animal management.
* Automated veterinary prescriptions or guaranteed medical diagnoses (AI features are assistive suggestions only).
* Live production banking/payment processing (uses **Razorpay test mode** only).
* Native iOS/Android mobile applications (responsive web application only).

### 1.3 Definitions, Acronyms, and Abbreviations

| Term / Acronym | Definition |
| :--- | :--- |
| **RBAC** | Role-Based Access Control (`admin`, `user`, `rescuer`, `ngo`). |
| **JWT** | JSON Web Token used for stateless authentication and protected routes. |
| **NGO** | Non-Governmental Organization / animal shelter managing intake, care, and adoptions. |
| **GPS** | Global Positioning System used to capture animal incident coordinates. |
| **SLA** | Service Level Agreement / expected response priority timing. |
| **OSM** | OpenStreetMap (used alongside Leaflet.js for interactive maps). |
| **MERN** | MongoDB, Express.js, React (Vite), Node.js. |
| **PII** | Personally Identifiable Information (email, phone, ID proofs, addresses). |

### 1.4 References

* IEEE Std 830-1998: *Recommended Practice for Software Requirements Specifications*
* ISO/IEC/IEEE 29148: *Systems and Software Engineering — Requirements Engineering*
* Project Scope Document (`docs/PROJECT_SCOPE.md`)
* Project Objectives Document (`docs/OBJECTIVES.md`)

### 1.5 Document Overview

Section 2 provides an overall description of the product, user classes, constraints, and assumptions. Section 3 details functional requirements across roles and workflows. Section 4 defines external interfaces. Section 5 specifies non-functional quality attributes.

---

## 2. Overall Description

### 2.1 Product Perspective

Silent Soul is a standalone, database-driven web application designed to replace manual, unstructured rescue coordination. It integrates with external cloud services for media storage (Cloudinary), mapping (Leaflet/OSM), email delivery (Nodemailer), and test-mode donations (Razorpay).

### 2.2 Product Functions

* Public portal for reporting animals, browsing adoption listings, lost-and-found posts, NGO directories, donation campaigns, care articles, and FAQs.
* Secure authentication, email verification/password recovery, and admin approval workflows for rescuers and NGOs.
* Four dedicated role dashboards (Admin, User, Rescuer, NGO).
* End-to-end 22-step rescue lifecycle with status tracking, handover confirmation, and duplicate-assignment guards.
* Real-time notifications and role-based chat via Socket.IO.
* Shelter management including medical records, vaccination reminders, inventory tracking, volunteer management, and adoption workflows.
* Assistive AI species suggestions, priority triage, smart rescuer assignment recommendations, and lost-and-found matching.

### 2.3 User Classes and Characteristics

| User Class | Role Key | Description & Access Level |
| :--- | :--- | :--- |
| **Public Visitor** | Unauthenticated | Can browse home, about, adoption listings, lost & found, NGO directory, campaigns, articles, and FAQs. |
| **Citizen / User** | `user` | Can report animals, track rescue progress, post lost & found items, apply for adoption, donate, chat, and rate rescues. |
| **Animal Rescuer** | `rescuer` | Requires admin verification. Manages availability/service area, accepts dispatches, updates status, uploads rescue proof, and hands over animals to NGOs. |
| **NGO / Shelter** | `ngo` | Requires admin verification. Manages shelter capacity, intake confirmations, medical records, vaccinations, adoptions, volunteers, campaigns, and inventory. |
| **Administrator** | `admin` | Cannot self-register. Oversees platform analytics, verifies rescuers/NGOs, overrides assignments, manages content/FAQs, reviews complaints, and exports reports. |

### 2.4 Operating Environment

* **Client:** Modern evergreen web browsers (Chrome, Edge, Firefox, Safari) on desktop, tablet, and mobile viewports.
* **Backend:** Node.js runtime with Express.js REST API and Socket.IO server.
* **Database:** MongoDB (Atlas or local instance) managed via Mongoose ODM.
* **Frontend Stack:** React (Vite), Tailwind CSS, shadcn/ui, Leaflet.js / OpenStreetMap.

### 2.5 Design and Implementation Constraints

* Must use the agreed MERN stack with JWT authentication and bcrypt password hashing.
* Admin accounts cannot be created via public registration.
* Permanent application data must be persisted in MongoDB (no mock or hardcoded operational data).
* All secrets and third-party API keys must be stored in environment variables (`.env`) and excluded from version control.

### 2.6 Assumptions and Dependencies

* Users have internet-enabled devices with modern browsers.
* External services (MongoDB Atlas, Cloudinary, Nodemailer, Razorpay test mode, OpenStreetMap tiles) are available during normal operation.
* When GPS, AI services, or third-party APIs fail or permissions are denied, the system provides manual fallbacks (e.g., manual map pin drop, manual species selection).

---

## 3. Functional Requirements (Simple Summary)

* **FR-01 | Accounts & Login:** Users can sign up as a Citizen, Rescuer, or NGO and log in securely. Admins cannot sign up publicly.
* **FR-02 | Verification & Access:** Admins must approve Rescuers and NGOs before they can take full actions. Each role only sees its own dashboard.
* **FR-03 | Report an Animal:** Citizens can report injured, stray, or missing animals with a photo, short note, and map location (manual pin works if GPS is off).
* **FR-04 | Rescue Tracking:** Rescuers can accept a nearby case, update its status step by step, upload proof photos, and hand the animal over to an NGO. Only one rescuer can claim a case at a time.
* **FR-05 | Live Alerts & Chat:** Users, rescuers, NGOs, and admins get instant updates and can chat inside a rescue case.
* **FR-06 | Shelter & Care (NGO):** NGOs can manage animal intake, medical records, vaccination reminders, and food/medicine stock alerts.
* **FR-07 | Adoption & Lost/Found:** Citizens can post lost or found animals and apply to adopt pets listed by NGOs.
* **FR-08 | Donations:** Citizens can donate to campaigns using Razorpay test mode and get a digital receipt.
* **FR-09 | Admin Control:** Admins can view analytics, handle complaints, manage FAQs/articles, override assignments, and export reports.

---

## 4. External Interface Requirements

### 4.1 User Interfaces

* Responsive layouts tailored for desktop and mobile browsers using React (Vite), Tailwind CSS, and shadcn/ui.
* Four separate role-specific dashboards with clear navigation, status badges, loading states, and accessible form errors.

### 4.2 Hardware Interfaces

* Optional access to device **GPS / Geolocation API** for reporting and navigation.
* Optional access to device **camera / file picker** for uploading animal photos, rescue proofs, and verification documents.

### 4.3 Software Interfaces

* **Database:** MongoDB via Mongoose ODM (including `2dsphere` geospatial indexes for rescue coordinates).
* **Media Storage:** Cloudinary API for storing uploaded images, videos, and ID proofs.
* **Mapping:** Leaflet.js consuming OpenStreetMap tile layers.
* **Email Service:** Nodemailer (SMTP) for verification, resets, and alerts.
* **Payments:** Razorpay Test Mode API for simulated donation transactions.

### 4.4 Communication Interfaces

* **REST API:** JSON over HTTPS (`Authorization: Bearer <JWT>` for protected endpoints).
* **Real-Time:** WebSocket / Socket.IO with JWT-authenticated handshakes and room-based event broadcasting.

---

## 5. Non-Functional Requirements (Simple Summary)

* **NFR-01 | Speed:** Pages and normal actions should load quickly without long waits. Large lists use pagination.
* **NFR-02 | Security & Privacy:** Passwords are hidden (encrypted), secrets stay in `.env`, and private ID proofs are only visible to authorized roles.
* **NFR-03 | Reliability:** If GPS, AI, or a third-party service fails, the app keeps working with simple manual options instead of crashing.
* **NFR-04 | Easy to Use:** Clean screens, readable text, clear status labels, and works smoothly on both phones and computers.
* **NFR-05 | Easy to Maintain:** Code is neatly organized into separate folders so the team can easily fix bugs or add new features later.