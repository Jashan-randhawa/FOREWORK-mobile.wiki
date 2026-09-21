# Candidate Experience & Job Seeker Workflow

The Candidate Experience in FOREWORK Mobile is engineered to maximize employment discoverability, streamline resume compatibility matching, and eliminate friction during the job application process.

---

## 📱 Core Candidate Navigation & Screens

```
Candidate Experience
├── Tab 1: Home (app/(tabs)/index.tsx)
│   ├── Search Bar & Quick Tags
│   ├── Platform Pillars
│   ├── High-Demand Specializations
│   └── Latest Openings Carousel
│
├── Tab 2: Jobs (app/(tabs)/jobs.tsx)
│   ├── Keyword & Role Search
│   ├── Filter Sheet Modal (src/components/jobs/FilterModal.tsx)
│   ├── Sorting & Virtualized FlatList
│   └── Job Item Cards (src/components/jobs/JobCard.tsx)
│
├── Tab 3: Browse (app/(tabs)/browse.tsx)
│   ├── Technology Domains
│   └── Targeted Discovery Lists
│
├── Tab 4: Profile (app/(tabs)/profile.tsx)
│   ├── Profile Strength Progress Meter (0-100%)
│   ├── Resume Viewer & Status
│   ├── Skills & Contact Overview
│   ├── Edit Profile Modal (src/components/profile/EditProfileModal.tsx)
│   └── Account Danger Zone (Delete Account Modal)
│
└── Supplemental Candidate Screens
    ├── Job Details (app/description/[id].tsx)
    │   ├── Full Opportunity Description
    │   ├── Pre-Application ATS Diagnostic Check (JobDetailATSCheck.tsx)
    │   ├── One-Click Apply Button
    │   └── Share Sheet Integration
    ├── Applied Jobs Telemetry (app/applications.tsx)
    ├── Saved Jobs / Bookmarks (app/saved-jobs.tsx)
    ├── Job Alerts Engine (app/job-alerts.tsx)
    └── Notification Center (app/notifications.tsx)
```

---

## 🔍 Feature Deep Dive

### 1. Home Feed & Discovery (`app/(tabs)/index.tsx`)
- **Hero Search Dispatch**: Instant search initiation that syncs query parameters with the global Redux `jobSlice` state and navigates directly to the Jobs tab.
- **Platform Pillars**: Visually explains the core value propositions: Verified Openings, Automated ATS Match, and Direct Recruiter Connect.
- **Top Specializations**: 1-tap discovery tags for Frontend, Backend, Fullstack, AI/ML, DevOps, and Data Science.
- **Latest Vacancies**: Virtualized feed displaying recently published openings with company logo avatars, compensation ranges, location tags, and bookmark shortcuts.

### 2. Parametric Job Search & Filter Modal (`app/(tabs)/jobs.tsx`)
- **Instant Keyword Filtering**: Search across job title, required skill sets, and company name.
- **Advanced Filter Drawer (`src/components/jobs/FilterModal.tsx`)**:
  - *Location*: Remote, Onsite, Hybrid, or specific cities.
  - *Job Type*: Full-Time, Part-Time, Contract, Internship.
  - *Experience Level*: Numeric ranges ($0-1$ yrs, $1-3$ yrs, $3-5$ yrs, $5+$ yrs).
  - *Salary Bands*: Minimum and maximum compensation slider/inputs.
  - *Technology Stack*: Multi-select tags.
- **Sorting Modes**: Sort listings by Most Recent, Highest Salary, or Most Relevant.
- **Virtualized Performance**: Utilizes React Native `FlatList` with optimized windowing for smooth 60 FPS scrolling even with extensive vacancy datasets.

### 3. Job Details & Pre-Application Diagnostic (`app/description/[id].tsx`)
- **Comprehensive Position Breakdown**: Role description, responsibilities, prerequisites, company overview, work mode, and compensation structure.
- **Embedded ATS Compatibility Check (`src/components/ats/JobDetailATSCheck.tsx`)**:
  - Before applying, candidates can run a pre-application diagnostic check comparing their profile resume directly against the job requirements.
  - Displays instant **Job Match Fit %** and **ATS Parseability %**.
  - Highlights matching skills and identifies critical missing competencies, giving candidates the opportunity to tailor their application before submission.
- **One-Click Apply Flow**:
  - Submits the candidate's active profile resume and contact details via `POST /api/application/apply/:id`.
  - Button state transitions dynamically to `"✓ Already Applied"` upon completion.
  - Immediate state reflection across Redux store and local component state.
- **Native Share Sheet**: Allows sharing job opportunities via standard OS share dialogs (WhatsApp, SMS, LinkedIn, Mail).

### 4. Application Tracking & Telemetry Dashboard (`app/applications.tsx`)
- **Status Lifecycle Tracking**:
  - 🟡 `Pending`: Under review by hiring team.
  - 🔵 `In Review`: Shortlisted / undergoing ATS inspection.
  - 🟢 `Accepted`: Advanced to interview stage / offered.
  - 🔴 `Rejected`: Application archived.
- **Interview Launch Integration**:
  - When an applicant is invited to an interview, the scheduled date and time appear directly on their application card.
  - A prominent **"Join Video Room ↗"** button opens the video conference (Google Meet, Zoom, MS Teams) directly in the device's native browser or conferencing application.

### 5. Bookmarks & Saved Jobs (`app/saved-jobs.tsx`)
- Candidates can bookmark job listings from any feed or card.
- Saved jobs are stored in Redux and synchronized with the backend.
- Dedicated saved jobs view allows quick comparison and immediate unsaving.

### 6. Custom Job Alerts Manager (`app/job-alerts.tsx`)
- Enables candidates to configure push alerts based on criteria such as:
  - Alert Title (e.g., "Senior React Developer Remote")
  - Target Keywords
  - Preferred Location
  - Delivery Frequency (Daily, Weekly, Instant)
- Complete CRUD operations: create new subscriptions, toggle active status, and remove alerts.

### 7. In-App Notification Center (`app/notifications.tsx`)
- Real-time alerts for application status updates, interview invitations, and recruiter messages.
- Filter toggle for "Unread Only".
- 1-tap "Mark All Read" action and individual swipe-to-delete support.

### 8. Dynamic Profile Strength Meter (`app/(tabs)/profile.tsx`)
- **Completeness Gauge ($0-100\%$)**: Calculates strength score based on:
  - Personal Information & Contact Details (20%)
  - Bio & Professional Summary (20%)
  - Uploaded Resume Document (30%)
  - Added Technical & Soft Skills (20%)
  - KYC Identity Verification (10%)
- **Edit Profile Modal (`src/components/profile/EditProfileModal.tsx`)**: Easily update bio, phone number, and skills list with seamless Redux synchronization and backend persistence (`POST /api/user/profile/update`).
