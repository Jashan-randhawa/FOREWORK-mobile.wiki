# Recruiter Management Cockpit

The Recruiter Suite in FOREWORK Mobile provides employers with a comprehensive hiring command center directly on mobile devices. It empowers recruiters to manage company branding, deploy vacancies, monitor pipeline funnels, evaluate candidates with automated ATS insights, schedule video interviews, and record internal feedback.

---

## 🏢 Architecture & Screen Hierarchy

```
Recruiter Suite (Guarded by RecruiterGuard.tsx)
├── Recruiter Cockpit Dashboard (app/recruiter/dashboard.tsx)
│   ├── KPI Performance Cards (Active Jobs, Applicants, Views, Pending)
│   ├── Quick Action Shortcuts (Post Vacancy, Register Company)
│   ├── Recent Vacancies List & Quick Status Controls
│   └── Upcoming Scheduled Interviews with Direct Meeting Launch
│
├── Company Management
│   ├── Companies Directory (app/recruiter/companies.tsx)
│   ├── Step 1: Create Company (app/recruiter/create-company.tsx)
│   └── Company Profile Setup & Ownership (app/recruiter/company/[id].tsx)
│
├── Vacancy Publishing & Management
│   ├── Vacancy Post Form (app/recruiter/create-job.tsx)
│   ├── Vacancy Listing & Controls (app/recruiter/jobs.tsx)
│   ├── Lifecycle State Toggle (JobLifecycleBadge.tsx)
│   └── Vacancy Analytics Funnel Modal (src/components/recruiter/JobAnalyticsModal.tsx)
│
└── Candidate Pipeline CRM (app/recruiter/job/[id]/applicants.tsx)
    ├── Applicant Cards (Contact Details, Applied Date, Resume Link)
    ├── ATS Resume Inspection Modal (src/components/recruiter/ATSApplicantModal.tsx)
    ├── 1-Tap Pipeline Decisions (Accept / Reject / Reset)
    ├── Video Interview Scheduler Modal (src/components/recruiter/ScheduleInterviewModal.tsx)
    └── Internal Recruiter Notes Modal (src/components/recruiter/RecruiterNotesModal.tsx)
```

---

## 🛡️ Security & Role Guarding (`RecruiterGuard.tsx`)

Every recruiter screen is protected at the top level by `<RecruiterGuard>`:
1. **Authentication Check**: Verifies that an authenticated user session is active.
2. **Role Verification**: Validates that `user.role === "Recruiter"`.
3. **Access Enforcement**: If a candidate (`Student`) or unauthenticated user attempts to navigate directly to `/recruiter/*`, the guard intercepts execution, renders a secure "Recruiter Access Required" notice, and offers a button to switch accounts or return to the main feed.

---

## 📈 Detailed Features

### 1. Executive Cockpit Dashboard (`app/recruiter/dashboard.tsx`)
- **Real-Time KPI Cards**:
  - 💼 **Active Vacancies**: Count of currently published positions.
  - 👥 **Total Applications**: Lifetime applications received across all postings.
  - 👁️ **Candidate Views**: Impression telemetry showing vacancy reach.
  - ⏳ **Pending Review**: Unprocessed candidate applications awaiting recruiter triage.
- **Quick Action Speed Dial**: Rapid shortcuts to "Post New Vacancy" and "Register Company".
- **Upcoming Scheduled Interviews**: Shows upcoming candidate interviews, candidate contact info, date/time, and a **"Join Video Room"** button to start calls immediately from mobile.

### 2. Company Registration & Branding (`app/recruiter/company/[id].tsx`)
- **Step 1 Registration (`create-company.tsx`)**: Quick registration requiring only company name (`POST /api/company/register`).
- **Profile Customization (`company/[id].tsx`)**:
  - Official company description and mission statement.
  - Corporate website URL.
  - Headquarters location.
  - Verification badge status.
  - Company logo avatar URL.
- **Ownership Guard**: Ensures recruiters can only modify companies they personally registered (`user._id === company.userId`).

### 3. Vacancy Deployment (`app/recruiter/create-job.tsx`)
- **Structured Vacancy Creator**:
  - Job Title and Role Description.
  - Company Selector (from the recruiter's registered companies).
  - Employment Type (Full-time, Part-time, Contract, Internship).
  - Experience Requirements (Minimum / Maximum years).
  - Compensation Package (CTC/Salary range).
  - Geographic Location and Work Mode (Remote, Onsite, Hybrid).
  - Requirements Tagging: Comma-separated technical prerequisites used directly by the ATS matching engine.
- Deploys immediately to the marketplace via `POST /api/job/post`.

### 4. Vacancy Lifecycle Management (`app/recruiter/jobs.tsx`)
- **Lifecycle States (`JobLifecycleBadge.tsx`)**:
  - 🟢 `Published`: Active in search feed; open for candidate applications.
  - 🟡 `Paused`: Temporarily unlisted from public discovery; existing applications preserved.
  - 🔴 `Closed`: Hiring completed; applications disabled.
- **1-Tap Status Switcher**: Recruiters can cycle or toggle states dynamically via `PUT /api/job/:id/status`.

### 5. Performance Analytics Modal (`JobAnalyticsModal.tsx`)
- Triggered by tapping "Analytics" on any job card:
  - Total impressions / views.
  - Total applicant count and conversion rate percentage.
  - Accepted candidates count.
  - **Funnel Visualization**: Visual breakdown of candidate drop-off and conversion rates across stages (Views $\to$ Applied $\to$ In Review $\to$ Accepted).

### 6. Applicant Pipeline CRM (`app/recruiter/job/[id]/applicants.tsx`)
- Lists all applicants for a vacancy with:
  - Candidate full name, email, and phone number.
  - Submission timestamp.
  - Resume document link.
  - Current application status badge.
- **Pipeline Decision Actions**:
  - **Accept (Green)**: Advances applicant to accepted/shortlisted status.
  - **Reject (Red)**: Moves applicant to rejected status.
  - Automatically dispatches candidate in-app notifications and email telemetry.

### 7. Candidate ATS Resume Inspection (`ATSApplicantModal.tsx`)
- Allows recruiters to instantly view how an applicant's resume scored against the specific vacancy requirements:
  - Overall ATS Parseability & Job Match Fit scores.
  - Extracted matched keywords vs missing required competencies.
  - Formatting and readability risks identified by the engine.

### 8. Virtual Interview Scheduler (`ScheduleInterviewModal.tsx`)
- Empowers recruiters to schedule interviews directly from the applicant CRM:
  - Date and Time picker.
  - Video Meeting URL input (Google Meet, Zoom, MS Teams).
  - Additional candidate instructions/notes.
- Triggers backend calendar invitations and push alerts to the candidate via `POST /api/application/:id/schedule`.

### 9. Internal Evaluation Notes (`RecruiterNotesModal.tsx`)
- Recruiter-only collaboration tool:
  - Append private evaluation feedback for each applicant (`POST /api/application/:id/notes`).
  - Threaded view displaying author name, timestamp, and evaluation text.
  - Securely hidden from candidates.
