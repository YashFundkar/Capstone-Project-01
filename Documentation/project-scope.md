# Project Scope: Silent Soul

**Smart Animal Rescue and Welfare Management System**

## 1. Project Overview

**Silent Soul** is a full-stack MERN web platform that connects **Citizens (Users)**, **Animal Rescuers**, **Animal Welfare NGOs**, and **Administrators** on a single system. It replaces scattered phone calls and social media posts with a centralized workflow for reporting, rescuing, treating, and adopting animals.

## 2. Project Objectives

* Enable fast, location-based reporting of injured, stray, abandoned, abused, trapped, and missing animals.
* Coordinate field rescuers and NGOs with real-time assignment, tracking, and handover workflows.
* Digitize shelter intake, veterinary medical records, vaccination reminders, and adoption processes.
* Provide transparent fundraising/donations and role-based dashboards powered by a central MongoDB database.

## 3. In-Scope (What We Are Building)

* **Public Website:** Home, About, Services, Report an Animal, Adopt an Animal, Lost & Found, NGO Directory, Donation Campaigns, Rescue Stories, Animal Care Articles, and FAQ.
* **Authentication & Security:** JWT login/registration, bcrypt password hashing, email verification/password recovery (Nodemailer), and role-based access control (`admin`, `user`, `rescuer`, `ngo`). NGOs and rescuers require admin verification; admin accounts cannot self-register.
* **Four Separate Dashboards:**
  * **Admin:** Analytics, user/rescuer/NGO verification, rescue assignment override, content/FAQ management, complaints, audit logs, and PDF/Excel reports.
  * **User:** Animal reporting (photos/video/GPS), live tracking timeline, adoption applications, lost & found posts, donations, chat, and ratings.
  * **Rescuer:** Profile & ID verification, availability/service area, dispatch queue, status updates, rescue proof uploads, NGO handover, and live navigation.
  * **NGO:** Shelter capacity, intake confirmation, animal & medical records, vaccination reminders, adoption & volunteer management, fundraising, and food/medicine inventory.
* **Smart & Real-Time Features:**
  * Interactive maps & rescue heatmaps (Leaflet + OpenStreetMap).
  * Real-time alerts and role-based chat (Socket.IO).
  * Assistive AI species suggestions, smart rescuer assignment (distance, skills, workload), priority triage, and lost-and-found matching.
* **External Integrations:** Cloudinary (media/document uploads), Razorpay test mode (donations & receipts), and Nodemailer (email notifications).

## 4. Out-of-Scope (What We Are NOT Building)

* Automated drone or hardware-based animal rescue.
* Commercial livestock, farming, or agricultural animal management.
* Automated veterinary prescriptions or guaranteed medical diagnoses (AI outputs are suggestions only).
* Live production banking/payment processing (using Razorpay test mode only).
* Native iOS/Android mobile apps (responsive web application only).

## 5. Key Assumptions & Constraints

* Users and rescuers access the platform using internet-enabled devices with modern browsers.
* If GPS, AI services, or third-party APIs are unavailable, manual fallbacks (e.g., manual map pin drop, manual species selection) will be used.
* All data is persisted in MongoDB; no mock or hardcoded data is used for permanent records.