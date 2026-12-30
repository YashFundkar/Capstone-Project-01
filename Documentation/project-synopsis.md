# Project Synopsis

## Title of the Project

**Silent Soul – Smart Animal Rescue and Welfare Management System**

---

## Introduction

**Silent Soul** is a web-based platform built to make rescuing, sheltering, treating, and adopting stray or injured animals faster and easier. Right now, animal rescue depends on scattered phone calls and social media posts, which often causes delays. Our system brings **citizens, rescuers, NGOs (animal welfare organizations), and administrators** together in one place. It allows people to report animals in distress in real time, track the rescue status live, manage shelter resources, and help animals find safe homes.

---

## Objectives

* To provide a simple platform where anyone can report injured, stray, abandoned, or missing animals with photos and location.
* To automatically assign rescue tasks to nearby and available rescuers or NGO teams.
* To maintain a clear database of rescued animals, their medical treatment, vaccination records, and recovery status.
* To track shelter resources such as capacity, food, and medicine.
* To enable smooth, real-time communication between citizens, rescuers, NGOs, and administrators.
* To support transparent animal adoptions, lost-and-found matching, and online donations.

---

## Scope of the Project

This project is designed for **NGOs, animal welfare organizations, rescue volunteers, and the general public**. It enables:

* **Better Coordination:** Connects citizens, rescuers, NGOs, and admins on separate, easy-to-use dashboards.
* **Transparency:** Lets users track every rescue from the moment it is reported until the animal is safe or adopted.
* **Quick Emergency Response:** Uses live maps and priority alerts to reach critical cases faster.
* **Proper Record-Keeping:** Stores complete rescue histories, medical treatments, vaccinations, and donation records safely in one database.

---

## Software and Hardware Requirements

### Hardware

* **Processor:** Intel Core i3 or higher
* **RAM:** Minimum 4 GB (8 GB recommended for smooth development)
* **Hard Disk:** Minimum 100 GB free space
* **Additional:** Internet connection and a smartphone/PC with a browser (for GPS location and photo uploads)

### Software

* **Front End:** React (Vite), HTML, CSS, JavaScript, Tailwind CSS, shadcn/ui
* **Back End:** Node.js, Express.js, Socket.IO (for real-time chat and alerts)
* **Database:** MongoDB (with Mongoose)
* **Other Tools & Services:** JWT & bcrypt (login security), Leaflet & OpenStreetMap (maps), Cloudinary & Multer (photo uploads), Nodemailer (emails), Razorpay Test Mode (donations)
* **Operating System:** Windows / Linux / macOS
* **Browser:** Google Chrome, Microsoft Edge, or Mozilla Firefox

---

## Modules of the System

1. **User Registration & Login:** Secure sign-up and login for citizens, rescuers, NGOs, and admins with role-based access (rescuers and NGOs require admin approval).
2. **Animal Rescue Reporting:** Allows users to report animals in distress by uploading photos/videos, adding a description, and pinning the location on a map.
3. **Smart Task Assignment:** Suggests and assigns rescue tasks to nearby, available rescuers based on location, skills, and workload.
4. **Animal Medical & Shelter Records:** Stores treatment history, vaccination schedules, health updates, and shelter intake details.
5. **Resource & Inventory Management:** Tracks available shelter space, food supplies, and medicines.
6. **Real-Time Communication & Tracking:** Sends live status updates, notifications, and role-based chat messages using Socket.IO.
7. **Adoption, Lost & Found, and Donations:** Lets users adopt recovered animals, search/post missing pets, and donate to verified NGOs.
8. **Reports & Analytics:** Generates simple summaries and reports on rescue numbers, shelter usage, adoptions, and donations for admins and NGOs.

---

## Conclusion

**Silent Soul** bridges the gap between people who want to help animals and the organizations that rescue them. By replacing manual coordination with a simple, transparent, and real-time web system, the project helps rescue teams respond faster, care for animals better, and encourage more community involvement in saving and protecting animal lives.