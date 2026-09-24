# Build & Store Deployment Guide

This guide details the release engineering pipeline, EAS Build profiles, web build compilation, App Store / Google Play regulatory criteria, and reviewer test credentials for deploying FOREWORK Mobile to production.

---

## 🚀 Public Release Information

- **Current Version**: `v1.0.0`
- **Release Name**: `🚀 FOREWORK Mobile v1.0.0 — Initial Public Release`
- **GitHub Release**: [v1.0.0 Tagged Release](https://github.com/Jashan-randhawa/FOREWORK-mobile/releases/tag/v1.0.0)
- **Detailed Release Notes**: [RELEASE_NOTES.md](https://github.com/Jashan-randhawa/FOREWORK-mobile/blob/main/RELEASE_NOTES.md)
- **Live Web Deployment**: [forework-mobile.vercel.app](https://forework-mobile.vercel.app)

---

## 🌐 Web Export & Vercel Continuous Deployment

FOREWORK Mobile is compiled into a Single Page Application (SPA) for web preview and production hosting on Vercel:

```bash
# 1. Build and export static assets for web
npm run build
# Compiles React Native Web bundle to the `dist/` directory via `expo export --platform web`

# 2. Vercel Configuration (`vercel.json`)
# Configured with clean rewrites routing all requests to /index.html for client-side Expo Router execution
```

### Web Scroll & Viewport Assurance
- Standardized `<SafeAreaView style={{ flex: 1 }}>` across all 26 routes prevents root height collapse.
- Full desktop mouse wheel and mobile touch drag support configured via CSS containment in `global.css`.

---

## 🏗️ EAS Build Configuration (`eas.json`)

FOREWORK Mobile utilizes **Expo Application Services (EAS)** for reproducible cloud and local builds. The build configuration defines three operational environments:

```json
{
  "cli": {
    "version": ">= 15.0.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      },
      "ios": {
        "simulator": true
      }
    },
    "production": {
      "autoIncrement": true,
      "android": {
        "buildType": "app-bundle"
      },
      "ios": {
        "buildConfiguration": "Release"
      }
    }
  },
  "submit": {
    "production": {}
  }
}
```

### Build Commands

```bash
# Install EAS CLI globally
npm install -g eas-cli

# Log in to Expo account
eas login

# 1. Preview APK for direct Android device testing
eas build --profile preview --platform android

# 2. Production Android App Bundle (.aab) for Google Play Console
eas build --profile production --platform android

# 3. Production iOS Archive (.ipa) for Apple TestFlight / App Store
eas build --profile production --platform ios

# 4. Automated Dual-Platform Store Submission
eas submit --platform all
```

---

## 🛡️ App Store Review & Regulatory Compliance

### Apple App Store Reviewer Guideline 5.1.1(v) — Account Deletion
- **Policy**: If an app supports account creation, it must allow users to initiate deletion of their account from within the app, including all associated personal data.
- **FOREWORK Implementation**:
  - Located in the app: `Profile Screen` $\to$ `Account Actions & Danger Zone` $\to$ `Delete Account & Personal Data`.
  - Component: `src/components/profile/DeleteAccountModal.tsx`.
  - Endpoint: `DELETE /api/user/account`.
  - Cascading Cleanup: Deletes user document, resumes, job applications, ATS scan histories, saved jobs, alerts, and tokens.
- **Reviewer Note Response**:
  > *"Account deletion is accessible directly in the mobile app by navigating to the Profile tab -> Account Actions -> Delete Account. The user confirms deletion by typing DELETE, which immediately and permanently purges all user records, applications, resumes, and credentials on the server and client."*

### Google Play Data Safety Disclosures
- **Personal Information Collected**:
  - Name, Email, Phone Number, KYC Identifiers (PAN/Aadhaar).
- **Files Collected**:
  - Resumes and CVs (PDF, DOCX, TXT) used strictly for application submission and ATS compatibility scoring.
- **Data Sharing**: Data is strictly shared with prospective employers when the user explicitly applies for a position. Data is never sold to third-party advertisers.
- **Public Account Deletion URL**: `https://forework.vercel.app/privacy-policy#section-8`

---

## 🧪 Pre-Configured Store Reviewer Demo Accounts

When submitting release builds to Apple and Google Play review teams, provide the following active test credentials:

| Persona | Role | Email | Password | Seeded State |
|---|---|---|---|---|
| **Candidate Reviewer** | `Student` | `candidate.review@forework.dev` | `ForeworkDemo@2026` | Has sample resume, saved jobs, and submitted applications. |
| **Recruiter Reviewer** | `Recruiter` | `recruiter.review@forework.dev` | `ForeworkDemo@2026` | Has registered company profile, active vacancies, and applicant pipeline. |

---

## ✅ Pre-Submission Quality Assurance Checklist

- [x] **Dual-Auth Backend Verification**: Mobile requests function with Bearer JWT tokens; web requests function with HTTP-only cookies.
- [x] **Zero DOM Elements**: No `<div>`, `<span>`, or `window` references present in mobile bundle.
- [x] **Universal Scroll Engine**: Verified across iOS, Android, and Web (`forework-mobile.vercel.app`).
- [x] **Account Deletion Verification**: Tested and confirmed with cascading purge across client and database.
- [x] **Role Guard Verification**: `RecruiterGuard` verified via automated tests.
- [x] **ATS Calculation Determinism**: Verified across 100-point rubric with automated test coverage.
- [x] **Deep Linking Manifest**: Custom scheme and Android intent filters active in `app.json`.
- [x] **Automated Test Suite**: 100% pass rate (39 tests across 8 suites).
