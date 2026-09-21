<p align="center">
  <img src="https://raw.githubusercontent.com/Jashan-randhawa/FOREWORK-mobile/main/assets/banner.svg" alt="FOREWORK Mobile Banner" width="100%">
</p>

# Welcome to the FOREWORK Mobile Wiki

> **Official Documentation & Technical Knowledge Base for the FOREWORK React Native Mobile Application**  
> **Repository**: [Jashan-randhawa/FOREWORK-mobile](https://github.com/Jashan-randhawa/FOREWORK-mobile)  
> **App Stack**: Expo SDK 57 • React Native 0.86 • Expo Router • NativeWind v4 • Redux Toolkit • TypeScript  

---

## 🌟 Executive Overview

**FOREWORK Mobile** is a full-featured, enterprise-grade mobile recruitment and career acceleration platform built with **React Native** and **Expo**. Engineered as a high-performance cross-platform mobile counterpart to the FOREWORK web ecosystem, FOREWORK Mobile delivers a native, responsive experience tailored specifically for **Job Seekers (Candidates)** and **Employers (Recruiters)**.

At its core, FOREWORK Mobile bridges the divide between job search and application success through an integrated **Deterministic ATS (Applicant Tracking System) Resume Intelligence Engine**, role-gated recruiter management suites, seamless application telemetry, and regulatory-grade privacy compliance.

---

## 🗺️ Wiki Navigation & Architecture Guide

Explore the detailed technical documentation across the following sections:

| Documentation Page | Description | Key Modules Covered |
|---|---|---|
| **[[Features-Overview]]** | High-level catalog of all platform capabilities | Feature matrix, candidate vs. recruiter comparison |
| **[[Candidate-Experience]]** | End-to-end candidate workflow & mobile screens | Home feed, job search, filter drawer, 1-click apply, saved jobs, alerts, telemetry |
| **[[Recruiter-Suite]]** | Employer management cockpit & applicant CRM | `RecruiterGuard`, company setup, job posting, status lifecycle, applicant ATS triage, interview scheduling, internal notes |
| **[[ATS-Resume-Intelligence]]** | 100-Point Deterministic ATS Evaluation Engine | Dual gauge discs, 6-metric rubric, skill gap matching, layout risk detection, "Why?" derivation modal, pre-apply check |
| **[[Authentication-and-Security]]** | Dual-auth mobile security architecture | `X-Client: mobile` header, 30-day Bearer JWT, `expo-secure-store`, KYC verification, Apple Guideline 5.1.1(v) account deletion |
| **[[Architecture-and-Tech-Stack]]** | Architectural patterns, dependencies & folder tree | Expo SDK 57, Expo Router v4, NativeWind v4, Redux Toolkit, Redux Persist (AsyncStorage), zero-DOM compliance |
| **[[Deep-Linking-and-Universal-Links]]** | URL schemes & App Link routing | `forework://`, `applinks:forework.vercel.app`, Android intent filters for jobs, ATS, auth verification |
| **[[Build-and-Store-Deployment]]** | Production release & app store readiness | EAS Build profiles, preview APKs, production AAB/IPA, store submission guidelines, reviewer demo credentials |
| **[[API-Endpoints-Reference]]** | Exhaustive REST API contract | Complete catalog of mobile endpoints across User, Jobs, Companies, Applications, ATS, and Notifications |

---

## 🚀 Key Feature Highlights

```
                          ┌────────────────────────┐
                          │    FOREWORK Mobile     │
                          │     (Expo SDK 57)      │
                          └───────────┬────────────┘
                                      │
           ┌──────────────────────────┼──────────────────────────┐
           ▼                          ▼                          ▼
┌────────────────────┐     ┌────────────────────┐     ┌────────────────────┐
│     Candidate      │     │     Recruiter      │     │    ATS Resume      │
│     Experience     │     │     Management     │     │    Intelligence    │
├────────────────────┤     ├────────────────────┤     ├────────────────────┤
│ • Modern Feed      │     │ • Role Security    │     │ • 100-Pt Rubric    │
│ • Filter Drawer    │     │ • KPI Cockpit      │     │ • Dual Score Gauges│
│ • 1-Click Apply    │     │ • Company Manager  │     │ • Skill Gap Badges │
│ • Saved Bookmarks  │     │ • Vacancy Deployer │     │ • Formatting Risks │
│ • Custom Alerts    │     │ • Applicant CRM    │     │ • "Why?" Derivation│
│ • Telemetry Track  │     │ • Video Interviews │     │ • Embedded Pre-App │
│ • Video Room Link  │     │ • Candidate Notes  │     │ • History Reload   │
└────────────────────┘     └────────────────────┘     └────────────────────┘
```

### 🎯 1. Seamless Dual-Persona Workflows
- **Candidate Journey**: Explore open vacancies with multi-dimensional filtering (experience, salary, job type, location), run pre-application ATS compatibility checks before applying, submit one-click applications with stored profile resumes, monitor status telemetry, and launch scheduled video interviews directly from their dashboard.
- **Recruiter Journey**: Fully guarded with `RecruiterGuard`. Recruiters access a centralized KPI dashboard, register and brand hiring organizations, publish and control vacancy lifecycles (`published`, `paused`, `closed`), triage applicant pipelines, inspect automated ATS scorecards, schedule live video interviews, and write internal candidate evaluation notes.

### 🧠 2. Standalone & Embedded ATS Resume Intelligence
- **100-Point Deterministic Rubric**: Evaluates resumes across Parseability (20 pts), Job Alignment (30 pts), Experience Relevance (20 pts), Structure & Sections (10 pts), Qualifications (10 pts), and Evidence & Quality (10 pts).
- **Dual Visual Score Gauges**: Simultaneously visualizes **ATS Parseability** and **Job Match Fit** with deterministic color-coded tiers (Emerald $\ge 80$, Amber $60-79$, Rose $< 60$).
- **Embedded Diagnostic Widget**: Candidates can evaluate match compatibility directly on any job description screen prior to application submission.

### 🛡️ 3. Regulatory Compliance & Enterprise Security
- **Dual-Auth Architecture**: Employs mobile Bearer JWT tokens stored inside hardware-backed `expo-secure-store` with automatic 30-day mobile token issuance (`X-Client: mobile`).
- **Apple Guideline 5.1.1(v) Compliant Account Deletion**: Dedicated native modal requiring strict `"DELETE"` typing confirmation, instantly triggering cascading data deletion across applications, resumes, scans, alerts, and credentials on both client and MongoDB backend.
- **KYC Verification**: Identity document support (PAN Card & Aadhaar) with client validation and backend encryption.

---

## ⚡ Quick Start for Developers

### Prerequisites
- Node.js 18.x or 20.x
- Expo CLI (`npm install -g expo-cli eas-cli`)
- Physical device with Expo Go, iOS Simulator (macOS), or Android Emulator

### Installation & Execution
```bash
# 1. Clone repository
git clone https://github.com/Jashan-randhawa/FOREWORK-mobile.git
cd FOREWORK-mobile

# 2. Install dependencies
npm install

# 3. Setup environment variables
cp .env.example .env
# Configure EXPO_PUBLIC_API_URL to point to your FOREWORK backend

# 4. Run automated test suite (39 tests across 8 suites)
npm test

# 5. Start Expo development server
npx expo start
```

---

## 👥 Creator & Maintainers
- **Author & Lead Engineer**: Jashanpreet Singh ([GitHub Profile](https://github.com/Jashan-randhawa))
- **Project**: FOREWORK Recruitment Ecosystem
- **Repository**: [FOREWORK-mobile](https://github.com/Jashan-randhawa/FOREWORK-mobile)
