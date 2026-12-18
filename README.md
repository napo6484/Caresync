# 💚 Caresync - Personal Health Routine Companion

**Capstone Project - Group 2 | Sector: Healthcare Technology**

Caresync helps people organise medication routines, health notes, and appointment preparation in one simple place.

> **Important:** Caresync is an organisational aid only. It does not diagnose, advise on treatment or dosage, or replace a clinician. Marking a reminder as Done does not prove medicine was taken.

## 🎯 Problem Statement (From Product Management)

Many people struggle to stay consistent with personal health routines. They forget to take medication on time, forget how they felt before a doctor visit, and arrive at appointments without their questions or recent symptoms organised.

This leads to missed doses, poor preparation for remote consultations, and important health information being lost between visits.

There is no simple, personal tool that combines:
1. Routine reminders with repeat days
2. Quick health notes / symptom logging
3. Appointment preparation in one view

Caresync solves this as a personal health routine companion.

## 👥 Target Personas (From Product Management)

### 1. The Routine Juggler
- Takes medication or does a health routine daily, often at different times
- Busy with work, school, or family and easily forgets
- Needs: Simple reminders, repeat days, Done / Snooze / Pause, and a clear view of what is left today
- Pain point: Forgetting doses and not knowing if they already took it

### 2. The Appointment Preparer
- Has regular doctor visits or remote consultations
- Forgets what symptoms they had and what questions they wanted to ask
- Needs: Quick health notes (under 60 seconds), appointment saving with questions, and a preparation summary to show the doctor
- Pain point: Arriving unprepared and forgetting key details

## ✅ Solution - Caresync MVP

Caresync lets users:
- Create routine / medication reminders with time and repeat days
- Mark Done, Snooze, Pause, Edit, or Delete reminders
- Log health notes / symptoms with optional severity 1-5
- Save appointments with date, time, and questions for the doctor
- Generate a preparation view with appointment + recent notes
- See a weekly view and full chronological history
- Control their data: edit, delete, export, or delete account

## ✨ Key Features Implemented (Must-Have from PM)

**1. Onboarding + Disclaimer**
- Welcome screen with acknowledgement checkbox
- Clear message: Not medical advice, Done is not proof of taking medicine

**2. Dashboard Overview**
- Greeting with user name
- Next action today
- Active reminders, Done this week, upcoming appointments

**3. Routine / Medication Reminders**
- Name, time, repeat days (Mon-Sun)
- Done, Snooze, Pause / Resume, Edit, Delete with confirmation

**4. Health Notes / Symptom Logging**
- Symptom / observation, optional severity 1-5, note
- Designed to be completed in under 60 seconds
- Edit and Delete

**5. Appointment Preparation**
- Title, date/time, questions / notes for doctor
- Default reminder logic: 3 days before, 1 day before, morning of (1 week extra if more than 7 days away)
- Preparation view: appointment + questions + recent notes in one place

**6. Notification Preferences**
- In-app, Push, Email toggles
- Push permission request with fallback message if not supported

**7. History View**
- Chronological view of reminders, health notes, and appointments

**8. Data Control and Privacy**
- Edit / Delete any entry with confirmation
- Delete account removes all data
- Export shareable summary
- MVP data stored on device via LocalStorage

**9. Weekly View**
- Count of Done activity this week with progress bar
- Labelled as app activity, not proof of medication intake

## 🚫 Out of Scope for MVP
Diagnosis, treatment or dosage advice, prescriptions, clinician messaging, hospital records, wearables / device integration, multi-user accounts

## 🛠️ Tech Stack - Frontend Developer
- **HTML5:** Structure, semantic layout, forms
- **CSS3:** Responsive styling, mobile-first health theme
- **JavaScript (Vanilla JS):** Dashboard logic, form validation, state management
- **LocalStorage API:** MVP data persistence (Backend-ready)
- **Fetch API:** Ready for backend integration
    - GET /api/reminders
    - POST /api/reminders
    - GET /api/health-notes
    - POST /api/health-notes
    - GET /api/appointments
    - POST /api/appointments
- **GitHub Pages:** Live deployment

## 🚀 How to Run
1. Download `index.html`
2. Open it in any modern browser
3. No installation needed

## 🔗 Links
- **Repo:** https://github.com/napo6484/HealthPal
- **Live Demo:** https://napo6484.github.io/HealthPal/

## 👥 Team - Group 2
- **Product Management:** Problem statement, personas, MVP scope
- **Frontend Developer:** Moses Kwasi - Dashboard, forms, reminders, health notes, appointment prep
- **Backend Developer:** API endpoints (in progress)
- **UI/UX Designer:** User flows
- **Project Manager:** Documentation and coordination

Built for Capstone Project - Healthcare TechnologyTechnology
