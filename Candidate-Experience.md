# Candidate Experience & Job Seeker Workflow

The Candidate Experience in FOREWORK Mobile is engineered to maximize employment discoverability, streamline resume compatibility matching, and eliminate friction during the job application process.

---

## 📱 Core Candidate Navigation & Screens

```
Candidate Experience
├── Tab 1: Home (app/(tabs)/index.tsx)
│   ├── Signature Purple Hero & Search Bar
│   ├── Platform Trust Metric Strip (100% Verified, < 48h, 0% Ghosting)
│   ├── Platform Advantages Carousel
│   ├── High-Demand Specializations
│   └── Latest Openings Virtualized Feed
│
├── Tab 2: Jobs (app/(tabs)/jobs.tsx)
│   ├── Keyword & Role Search
│   ├── Parametric Filter Sheet Modal (src/components/jobs/FilterModal.tsx)
│   ├── Sorting & Virtualized FlatList
│   └── Redesigned Job Item Cards (src/components/jobs/JobCard.tsx)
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
│   └── Account Danger Zone (DeleteAccountModal.tsx)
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
    ├── Notification Center (app/notifications.tsx)
    └── About & Maintainer Hub (app/about.tsx & app/creator.tsx)
```

---

## 🔍 Feature Deep Dive

### 1. Home Feed & Discovery (`app/(tabs)/index.tsx`)
- **Signature Purple Hero Header**: Immersive full-width purple header block (`#6B3AC2`) featuring a prominent search input with drop shadow, real-time keyboard handling, and quick-filter trending pills (`#Full Stack`, `#Frontend`, `#Remote`, etc.).
- **Platform Trust Metric Strip**: Three-quadrant trust banner positioned directly below the hero section:
  - **100% Verified Jobs** (zero scam / ghost postings)
  - **< 48h Response Time** (rapid recruiter turnaround)
  - **0% Recruitment Ghosting** (telemetry tracking for every applicant)
- **Platform Advantages**: Carousel detailing Verified Employers, Transparent Telemetry, and Direct Video Interviews.
- **Top Specializations**: 1-tap discovery tags for Frontend Developer, Backend Developer, Full Stack Developer, DevOps Engineer, AI/ML Engineer, and Mobile Developer.
- **Latest Vacancies**: Virtualized feed displaying recently published openings with company logo avatars, compensation ranges, location tags, and bookmark shortcuts.

### 2. Redesigned Job Item Cards (`src/components/jobs/JobCard.tsx`)
- **Top Accent Bar**: Vibrant 4px purple brand indicator at the top of every card.
- **46×46 Brand Avatar**: High-resolution company logo display with fallback monogram initials on soft purple containers (`#EDE9FF`).
- **Color-Coded Badges**:
  - *Job Type*: Lilac badge (`#EDE9FF` with `#6B3AC2` text).
  - *Compensation*: Emerald badge (`#ECFDF5` with `#059669` text) showing `₹X LPA` or `Competitive`.
  - *Openings*: Sky blue badge (`#F0F9FF` with `#0284C7` text).
  - *Recency*: Orange badge (`#FFF7ED` with `#EA580C` text) displaying **🔥 New** for jobs posted today.
- **Actionable Call-to-Action**: Solid purple **"Apply Now →"** button for immediate candidate conversion alongside native bookmarking and share sheet triggers.

### 3. Floating Pill Bottom Navigation (`src/components/navigation/TabBarIcon.tsx`)
- **Dynamic Active Pill**: When a tab is selected, it expands into a rounded purple pill (`#EDE9FF`) displaying both the emoji glyph and bold label side-by-side.
- **Sleek Inactive States**: Non-selected tabs render a clean, muted emoji glyph without text clutter.
- **Ergonomic Touch Targets**: 76px tab bar height with purple drop shadow elevation (`shadowColor: #6B3AC2`) for superior touch responsiveness.

### 4. Parametric Job Search & Filter Modal (`app/(tabs)/jobs.tsx`)
- **Instant Keyword Filtering**: Search across job title, required skill sets, and company name.
- **Advanced Filter Drawer (`src/components/jobs/FilterModal.tsx`)**:
  - *Location*: Remote, Onsite, Hybrid, or specific cities.
  - *Job Type*: Full-Time, Part-Time, Contract, Internship.
  - *Experience Level*: Numeric ranges ($0-1$ yrs, $1-3$ yrs, $3-5$ yrs, $5+$ yrs).
  - *Salary Bands*: Minimum and maximum compensation slider/inputs.
  - *Technology Stack*: Multi-select tags.
- **Sorting Modes**: Sort listings by Most Recent, Highest Salary, or Most Relevant.
- **Virtualized Performance**: Utilizes React Native `FlatList` with optimized windowing, `keyboardDismissMode="on-drag"`, and bottom padding for smooth 60 FPS scrolling.

### 5. Job Details & Pre-Application Diagnostic (`app/description/[id].tsx`)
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

### 6. Application Tracking & Telemetry Dashboard (`app/applications.tsx`)
- **Status Lifecycle Tracking**:
  - 🟡 `Pending`: Under review by hiring team.
  - 🔵 `In Review`: Shortlisted / undergoing ATS inspection.
  - 🟢 `Accepted`: Advanced to interview stage / offered.
  - 🔴 `Rejected`: Application archived.
- **Interview Launch Integration**:
  - When an applicant is invited to an interview, the scheduled date and time appear directly on their application card.
  - A prominent **"Join Video Room ↗"** button opens the video conference (Google Meet, Zoom, MS Teams) directly in the device's native browser or conferencing application.

### 7. Bookmarks & Saved Jobs (`app/saved-jobs.tsx`)
- Candidates can bookmark job listings from any feed or card.
- Saved jobs are stored in Redux and synchronized with the backend.
- Dedicated saved jobs view allows quick comparison and immediate unsaving.

### 8. Custom Job Alerts Manager (`app/job-alerts.tsx`)
- Enables candidates to configure push alerts based on criteria such as:
  - Alert Title (e.g., "Senior React Developer Remote")
  - Target Keywords
  - Preferred Location
  - Delivery Frequency (Daily, Weekly, Instant)
- Complete CRUD operations: create new subscriptions, toggle active status, and remove alerts.

### 9. About FOREWORK & Maintainer Hub (`app/about.tsx` & `app/creator.tsx`)
- Fully redesigned 6-section platform hub:
  1. *Hero Section*: Value proposition and direct link to explore open vacancies.
  2. *Impact Stats Grid*: 4-quadrant verified metrics (`100% Verified`, `< 48h Turnaround`, `0% Ghosting`, `24/7 Reliability`).
  3. *Core Principles*: Detailed cards for Transparency, Intelligent Matchmaking, Vetted Employers, and Modern Recruiter Cockpit.
  4. *Dual Journey Flow*: Interactive tab switching between **👤 For Job Seekers** and **🏢 For Recruiters** with step-by-step guidance.
  5. *Maintainer Spotlight*: Bio and credentials for lead engineer **Jashanpreet Singh**, active maintainer indicators, 10 technology stack tags, and repository links.
  6. *Account Creation CTA*: High-contrast conversion banner.
