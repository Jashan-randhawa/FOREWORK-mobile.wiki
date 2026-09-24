# Features Overview

FOREWORK Mobile encapsulates an end-to-end recruitment marketplace and career intelligence ecosystem inside a single native mobile application. The application provides dedicated, role-tailored user interfaces for both **Candidates** and **Recruiters**, underpinned by an **Automated ATS Resume Analyzer**, a **v1.0.0 Signature Purple Design System**, and enterprise security standards.

---

## 📊 Feature Capability Matrix

| Feature Area | Candidate Persona (`Student`) | Recruiter Persona (`Recruiter`) | Unauthenticated Guest |
|---|:---:|:---:|:---:|
| **Job Feed & Discovery** | Full Access | Full Access | View Only |
| **Search & Advanced Filters** | Full Access | Full Access | View Only |
| **Pre-Apply ATS Check** | Full Access | N/A | Auth Required |
| **One-Click Application** | Full Access | N/A | Auth Required |
| **Application Tracking & Status** | Full Access | N/A | N/A |
| **Video Interview Launch** | Direct 1-Tap Join | Direct 1-Tap Join | N/A |
| **Saved Jobs / Bookmarking** | Full Access | N/A | Auth Required |
| **Job Alerts Subscription** | Full Access | N/A | Auth Required |
| **ATS Resume Intelligence Studio** | Full Access | Full Access | Auth Required |
| **Interactive About & Creator Hub** | Full Access | Full Access | Full Access |
| **Cross-Platform Web Responsive** | Full Access | Full Access | Full Access |
| **Recruiter KPI Dashboard** | Restricted | Full Access | Restricted |
| **Company Registration & Profile** | Restricted | Full Access | Restricted |
| **Post / Edit Job Vacancies** | Restricted | Full Access | Restricted |
| **Vacancy Lifecycle Toggle** | Restricted | Full Access | Restricted |
| **Applicant Pipeline & Decision CRM**| Restricted | Full Access | Restricted |
| **Candidate ATS Evaluation** | Personal Only | All Applicants | Restricted |
| **Interview Scheduling** | View & Join | Full Scheduling | Restricted |
| **Internal Candidate Notes** | Restricted | Full Access | Restricted |
| **Account Deletion (Self-Service)**| Full Access | Full Access | N/A |

---

## 💼 Core Platform Modules

### 🎨 1. Modern Design System & Ergonomics (v1.0.0)
- **Signature Purple Brand Identity**: Cohesive palette featuring primary purple (`#6B3AC2`), warm lilac background surfaces (`#F9F7FF`), and dark mode contrast (`hsl(262, 30%, 6%)`).
- **Floating Pill Bottom Navigation**: Active tab screens highlight icon and label inside an elevated `#EDE9FF` pill with shadow depth, leaving inactive icons clean and minimal.
- **Redesigned JobCard**: Featuring a top purple accent bar, 46×46 organization branding logos, color-coded status badges, an **"Apply Now →"** primary button, and 🔥 New flags.
- **Trust Metric Strip**: Live home telemetry banner highlighting 100% Verified Openings, < 48h Response Time, and 0% Ghosting.
- **Interactive About & Creator Spotlight (`app/about.tsx`)**: 6-section company and maintainer overview with live impact metrics, principles, interactive dual-persona journey switcher, and developer profile for Jashanpreet Singh.

### 👤 2. Candidate Career Hub
- **Dynamic Job Feed**: Curated vacancy recommendations, high-demand specializations, and verified company openings.
- **Search & Parametric Filtering**: Search by job title, technology stack, geographic location, employment type (Full-time, Part-time, Contract, Internship), salary bands, and experience brackets.
- **Interactive Job Details**: Rich vacancy overview including compensation, requirements list, company bio, direct application submission, and share links.
- **Instant ATS Pre-Application Diagnostics**: Real-time compatibility verification widget directly embedded on job listing pages.
- **Telemetry & Application Tracking**: Live status badges (`Pending`, `In Review`, `Accepted`, `Rejected`) and interview meeting links.
- **Job Alerts Engine**: Automated alerts notifying users of new positions matching their custom criteria.
- **Profile Strength Meter**: Dynamic visual progress indicator guiding candidates toward profile completeness ($0-100\%$).

### 🏢 3. Recruiter Management Cockpit
- **Role Security Barrier**: Protected by `RecruiterGuard`, strictly preventing candidate accounts from accessing recruiter tooling.
- **Executive KPI Dashboard**: Instant aggregation of active job postings, total applicant volume, vacancy views, and pending candidate reviews.
- **Company Management**: Seamless creation and setup of employer profiles, logos, verification status, and headquarters information.
- **Job Vacancy Publishing**: Structured job creator supporting compensation packages, requirements enumeration for ATS indexing, and vacancy settings.
- **Lifecycle Management**: Real-time vacancy status switching (`published`, `paused`, `closed`) with instant marketplace synchronization.
- **Performance Analytics**: Visual funnel diagrams showing candidate impressions, applications, and conversion percentages.
- **Applicant Pipeline & Decision Engine**: Candidate screening CRM with 1-tap Accept/Reject decisions, resume links, and automatic candidate notification.
- **Video Interview Scheduler**: Schedule virtual interviews with automated candidate calendar notifications and video meeting URL integration.
- **Evaluation Notes**: Internal notes log with timestamping and author attribution.

### 🧠 4. ATS Resume Intelligence Studio
- **Dual Analytical Metric Discs**: Simultaneous presentation of **ATS Parseability** (file formatting, font hygiene, layout readability) and **Job Match Fit** (keyword density, skill alignment).
- **100-Point Deterministic Rubric**:
  1. *Parseability* (20 pts)
  2. *Job Alignment* (30 pts)
  3. *Experience Relevance* (20 pts)
  4. *Structure & Sections* (10 pts)
  5. *Qualifications* (10 pts)
  6. *Evidence & Quality* (10 pts)
- **Categorized Skill Gap Badges**: 3-way toggle filtering (`All`, `Matched`, `Missing`) highlighting matched skills, missing mandatory requirements, and preferred competencies.
- **Layout & Formatting Risk Detection**: Automated audit identifying parseability risks categorized by severity (`CRITICAL`, `HIGH`, `MEDIUM`, `NOTICE`).
- **Targeted Action Recommendations**: Actionable guidance for improving resume ranking.
- **"Why is my score X/100?" Modal**: Mathematical explanation modal demystifying the score derivation.
- **Flexible Resume Sources**: Analyze either profile-stored resumes or pasted plain text against active vacancies or custom job descriptions.
- **Historical Scans**: Fast historical scan retrieval and 1-tap re-hydration.

### 🛡️ 5. Enterprise Security & Privacy Compliance
- **Dual-Auth Protocol**: Fully integrated with the backend dual-auth architecture, supporting 30-day mobile Bearer JWT tokens via `X-Client: mobile`.
- **Encrypted Local Storage**: Sensitive auth tokens stored securely via `expo-secure-store`.
- **KYC Verification**: Client-side validation and backend encryption for PAN and Aadhaar identity numbers.
- **Apple Guideline 5.1.1(v) Compliant Account Deletion**: Dedicated native deletion modal requiring explicit typing of `"DELETE"`, triggering cascading erasure of applications, resumes, scans, alerts, and credentials across client and MongoDB.
- **Universal Viewport Compatibility**: Guaranteed responsive layout and smooth scrolling across iOS, Android, and web via unified `SafeAreaView` and `ScrollView` standards.
