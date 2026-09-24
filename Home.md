<p align="center">
  <img src="https://raw.githubusercontent.com/Jashan-randhawa/FOREWORK-mobile/main/assets/banner.svg" alt="FOREWORK Mobile Banner" width="100%">
</p>

# Welcome to the FOREWORK Mobile Wiki

> **Official Documentation & Technical Knowledge Base for the FOREWORK React Native Mobile Application**  
> **Repository**: [Jashan-randhawa/FOREWORK-mobile](https://github.com/Jashan-randhawa/FOREWORK-mobile)  
> **Release**: [v1.0.0 Initial Public Release](https://github.com/Jashan-randhawa/FOREWORK-mobile/releases/tag/v1.0.0)  
> **Live Web Application**: [forework-mobile.vercel.app](https://forework-mobile.vercel.app)  
> **App Stack**: Expo SDK 57 • React Native 0.86 • Expo Router • NativeWind v4 • Redux Toolkit • TypeScript  

---

## 🌟 Executive Overview

**FOREWORK Mobile** is a full-featured, enterprise-grade mobile recruitment and career acceleration platform built with **React Native** and **Expo**. Engineered as a high-performance cross-platform mobile counterpart to the FOREWORK web ecosystem, FOREWORK Mobile delivers a native, responsive experience tailored specifically for **Job Seekers (Candidates)** and **Employers (Recruiters)**.

At its core, FOREWORK Mobile bridges the divide between job search and application success through an integrated **Deterministic ATS (Applicant Tracking System) Resume Intelligence Engine**, role-gated recruiter management suites, seamless application telemetry, universal cross-platform scroll compatibility, and regulatory-grade privacy compliance.

---

## 🗺️ Wiki Navigation & Architecture Guide

Explore the detailed technical documentation across the following sections:

| Documentation Page | Description | Key Modules Covered |
|---|---|---|
| **[[Features-Overview]]** | High-level catalog of all platform capabilities | Feature matrix, candidate vs. recruiter comparison, design system overview |
| **[[Candidate-Experience]]** | End-to-end candidate workflow & mobile screens | Home feed, job search, filter drawer, 1-click apply, saved jobs, alerts, telemetry, about screen |
| **[[Recruiter-Suite]]** | Employer management cockpit & applicant CRM | `RecruiterGuard`, company setup, job posting, status lifecycle, applicant ATS triage, interview scheduling, internal notes |
| **[[ATS-Resume-Intelligence]]** | 100-Point Deterministic ATS Evaluation Engine | Dual gauge discs, 6-metric rubric, skill gap matching, layout risk detection, "Why?" derivation modal, pre-apply check |
| **[[Authentication-and-Security]]** | Dual-auth mobile security architecture | `X-Client: mobile` header, 30-day Bearer JWT, `expo-secure-store`, KYC verification, Apple Guideline 5.1.1(v) account deletion |
| **[[Architecture-and-Tech-Stack]]** | Architectural patterns, dependencies & folder tree | Expo SDK 57, Expo Router v4, NativeWind v4, Redux Toolkit, Redux Persist (AsyncStorage), cross-platform scroll architecture |
| **[[Deep-Linking-and-Universal-Links]]** | URL schemes & App Link routing | `forework://`, `applinks:forework.vercel.app`, Android intent filters for jobs, ATS, auth verification |
| **[[Build-and-Store-Deployment]]** | Production release & app store readiness | EAS Build profiles, preview APKs, production AAB/IPA, web export on Vercel, store submission guidelines |
| **[[API-Endpoints-Reference]]** | Exhaustive REST API contract | Complete catalog of mobile endpoints across User, Jobs, Companies, Applications, ATS, and Notifications |

---

## 🚀 Key Feature Highlights

```
                          ┌────────────────────────┐
                          │    FOREWORK Mobile     │
                          │     (v1.0.0 Ready)     │
                          └───────────┬────────────┘
                                      │
           ┌──────────────────────────┼──────────────────────────┐
           ▼                          ▼                          ▼
┌────────────────────┐     ┌────────────────────┐     ┌────────────────────┐
│     Candidate      │     │     Recruiter      │     │    ATS Resume      │
│     Experience     │     │     Management     │     │    Intelligence    │
├────────────────────┤     ├────────────────────┤     ├────────────────────┤
│ • Modern Purple UI │     │ • Role Security    │     │ • 100-Pt Rubric    │
│ • Floating Pill Nav│     │ • KPI Cockpit      │     │ • Dual Score Gauges│
│ • Trust Stat Strip │     │ • Company Manager  │     │ • Skill Gap Badges │
│ • Bold JobCard     │     │ • Vacancy Deployer │     │ • Formatting Risks │
│ • Filter Drawer    │     │ • Applicant CRM    │     │ • "Why?" Derivation│
│ • 1-Click Apply    │     │ • Video Interviews │     │ • Embedded Pre-App │
│ • Telemetry Track  │     │ • Candidate Notes  │     │ • History Reload   │
│ • Video Room Link  │     │ • Web & Mobile Flex│     │ • Zero-DOM Scorer  │
└────────────────────┘     └────────────────────┘     └────────────────────┘
```

### 🎨 1. Modern Purple Design System & UI Overhaul (v1.0.0)
- **Signature Purple Palette**: Tailored brand identity with vibrant primary purple (`#6B3AC2` / `hsl(263, 60%, 48%)`), warm lilac-tinted surfaces (`#F9F7FF`), and rich dark mode (`hsl(262, 30%, 6%)`) ensuring high-contrast readability.
- **Floating Pill Bottom Navigation**: Redesigned tab bar (`app/(tabs)/_layout.tsx`) where active screens expand into a floating purple pill (`#EDE9FF`) displaying both emoji and bold label side-by-side with an elevated purple drop shadow.
- **Redesigned JobCard**: Enhanced card layout featuring a top purple accent bar, 46×46 rounded organization branding avatars, vivid multi-colored metadata badges (job type, salary, openings), a prominent **"Apply Now →"** solid button, and 🔥 New indicators.
- **Home Platform Impact Strip**: High-visibility trust telemetry strip directly beneath the search bar highlighting **100% Verified Jobs**, **< 48h Turnaround**, and **0% Recruitment Ghosting**.
- **Interactive About & Creator Spotlight (`app/about.tsx`)**: Rebuilt 6-section company and maintainer experience featuring live platform metrics, principles, interactive dual-persona journey switcher, and developer profile for Jashanpreet Singh with 10 tech stack tags.

### 🎯 2. Seamless Dual-Persona Workflows
- **Candidate Journey**: Explore open vacancies with multi-dimensional filtering (experience, salary, job type, location), run pre-application ATS compatibility checks before applying, submit one-click applications with stored profile resumes, monitor status telemetry, and launch scheduled video interviews directly from their dashboard.
- **Recruiter Journey**: Fully guarded with `RecruiterGuard`. Recruiters access a centralized KPI dashboard, register and brand hiring organizations, publish and control vacancy lifecycles (`published`, `paused`, `closed`), triage applicant pipelines, inspect automated ATS scorecards, schedule live video interviews, and write internal candidate evaluation notes.

### 🧠 3. Standalone & Embedded ATS Resume Intelligence
- **100-Point Deterministic Rubric**: Evaluates resumes across Parseability (20 pts), Job Alignment (30 pts), Experience Relevance (20 pts), Structure & Sections (10 pts), Qualifications (10 pts), and Evidence & Quality (10 pts).
- **Dual Visual Score Gauges**: Simultaneously visualizes **ATS Parseability** and **Job Match Fit** with deterministic color-coded tiers (Emerald $\ge 80$, Amber $60-79$, Rose $< 60$).
- **Embedded Diagnostic Widget**: Candidates can evaluate match compatibility directly on any job description screen prior to application submission.

### 📱 4. Universal Cross-Platform Scroll & Viewport Architecture
- **Zero-Collapse React Native Web Support**: All 26 application screens utilize `<SafeAreaView style={{ flex: 1 }}>` alongside NativeWind `flex-1` classes, eliminating the well-known web bug where container height collapses to 0 on mobile browsers.
- **Keyboard & Tap Responsiveness**: All forms, scroll views, and lists are equipped with `keyboardShouldPersistTaps="handled"` and `contentContainerStyle={{ paddingBottom: 48-60 }}` so bottom submit buttons and tab bars are never obscured.

### 🛡️ 5. Regulatory Compliance & Enterprise Security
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
npm install --legacy-peer-deps

# 3. Setup environment variables
cp .env.example .env
# Configure EXPO_PUBLIC_API_URL to point to your FOREWORK backend

# 4. Run automated test suite (39 tests across 8 suites)
npm test

# 5. Start Expo development server
npx expo start

# 6. Build and export for web deployment
npm run build
```

---

## 👥 Creator & Maintainers
- **Author & Lead Engineer**: Jashanpreet Singh ([GitHub Profile](https://github.com/Jashan-randhawa))
- **Project**: FOREWORK Recruitment Ecosystem
- **Repository**: [FOREWORK-mobile](https://github.com/Jashan-randhawa/FOREWORK-mobile)
- **Release Version**: [v1.0.0 Public Release](https://github.com/Jashan-randhawa/FOREWORK-mobile/releases/tag/v1.0.0)
