# Architecture & Tech Stack

FOREWORK Mobile is engineered with modern mobile development standards, focusing on type safety, deterministic rendering performance, zero DOM dependencies, and clean unidirectional data flow.

---

## 🛠️ Technology Stack Breakdown

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| **Core Framework** | **React Native** | `0.86.3` | Cross-platform native runtime for iOS and Android. |
| **Tooling & Engine** | **Expo SDK** | `~57.0.24` | Modern managed workflow, native module bindings, and EAS integration. |
| **Language** | **TypeScript** | `~6.0.3` | Strict type checking and interface safety. |
| **Navigation** | **Expo Router** | `^57.0.22` | File-system-based routing with native screen transition animations. |
| **Styling & Design**| **NativeWind** | `^4.2.7` | Tailwind CSS v3 compiled into native StyleSheet objects. |
| **State Management**| **Redux Toolkit** | `^2.12.0` | Centralized state slices for Auth, Jobs, Companies, and Applications. |
| **Persistence** | **redux-persist** + **AsyncStorage** | `^6.0.0` / `^3.1.1` | Offline state hydration with job search cache blacklist. |
| **Secure Secrets** | **expo-secure-store**| `^57.0.4` | Hardware-backed keystore/keychain storage for auth tokens. |
| **HTTP Client** | **Axios** | `^1.20.0` | HTTP requests with request/response interceptors and error parsers. |
| **Gestures & UI** | **Reanimated** & **Gesture Handler** | `^4.7.0` / `^3.3.0` | Native 60 FPS gesture handling and fluid animations. |
| **Testing** | **Jest** & **React Native Testing Library** | `^29.7.0` / `^12.4.0` | Automated unit and integration testing suites. |

---

## 📁 Repository Directory Structure

```
forework-native/
├── app/                               # File-based navigation routes (Expo Router)
│   ├── _layout.tsx                    # Root layout (Redux Provider, PersistGate, Auth bootstrap)
│   ├── (auth)/                        # Authentication route group
│   │   ├── _layout.tsx
│   │   ├── login.tsx                  # Login screen with role switching
│   │   ├── register.tsx               # Candidate/Recruiter registration with KYC
│   │   ├── forgot-password.tsx        # Password reset request
│   │   ├── reset-password.tsx         # Password reset fulfillment
│   │   └── verify-email.tsx           # Email verification screen
│   ├── (tabs)/                        # Candidate tab bar navigation
│   │   ├── _layout.tsx                # Bottom tab bar definitions
│   │   ├── index.tsx                  # Home discovery feed
│   │   ├── jobs.tsx                   # Job search, filters & virtualized list
│   │   ├── browse.tsx                 # Category/domain exploration
│   │   └── profile.tsx                # Candidate profile & strength meter
│   ├── description/[id].tsx           # Dynamic job detail screen with pre-apply ATS check
│   ├── applications.tsx               # Application status tracking & video links
│   ├── saved-jobs.tsx                 # Bookmarked opportunities
│   ├── job-alerts.tsx                 # Custom job alert subscriptions
│   ├── notifications.tsx              # In-app notification center
│   ├── ats.tsx                        # Standalone ATS Resume Intelligence Studio
│   ├── suspended.tsx                  # Restricted account notice
│   ├── privacy-policy.tsx             # Legal privacy documentation
│   ├── terms-of-service.tsx           # Legal terms of service
│   ├── about.tsx / creator.tsx        # Creator spotlight and platform overview
│   └── recruiter/                     # Recruiter Suite (Guarded by RecruiterGuard)
│       ├── dashboard.tsx              # Recruiter KPI cockpit
│       ├── companies.tsx              # Registered companies list
│       ├── create-company.tsx         # Company registration form
│       ├── company/[id].tsx           # Company profile setup & verification
│       ├── jobs.tsx                   # Recruiter vacancies & lifecycle controls
│       ├── create-job.tsx             # Job vacancy deployment form
│       └── job/[id]/applicants.tsx    # Candidate pipeline CRM & interview scheduler
│
├── src/                               # Shared application source code
│   ├── components/
│   │   ├── ats/                       # ATS Resume Studio modular components
│   │   │   ├── ATSScoreGauge.tsx      # Dual metric score discs (parseability + match)
│   │   │   ├── ScoreBreakdownView.tsx # 6-metric 100-pt deterministic rubric
│   │   │   ├── SkillMatchView.tsx     # Categorized skill badges (All/Matched/Missing)
│   │   │   ├── FormattingIssuesView.tsx# Layout risk classification & fix advice
│   │   │   ├── RecommendationsView.tsx# Prioritized optimization tips
│   │   │   ├── ATSExplanationModal.tsx# Mathematical "Why?" score rationale modal
│   │   │   └── JobDetailATSCheck.tsx  # Pre-application diagnostic widget
│   │   ├── common/
│   │   │   └── Icon.tsx               # Cross-platform SVG icon wrapper
│   │   ├── jobs/
│   │   │   ├── FilterModal.tsx        # Parametric filter sheet drawer
│   │   │   └── JobCard.tsx            # Virtualized vacancy card
│   │   ├── navigation/
│   │   │   └── TabBarIcon.tsx         # Active/inactive bottom tab icons
│   │   ├── profile/
│   │   │   ├── EditProfileModal.tsx   # Bio, phone, and skills updater
│   │   │   └── DeleteAccountModal.tsx # Apple Guideline 5.1.1(v) account deletion
│   │   └── recruiter/
│   │       ├── RecruiterGuard.tsx     # Role-based security barrier
│   │       ├── JobLifecycleBadge.tsx  # Vacancy status badge (published/paused/closed)
│   │       ├── JobAnalyticsModal.tsx  # Funnel analytics modal
│   │       ├── ScheduleInterviewModal.tsx # Interview date/time & video link modal
│   │       ├── RecruiterNotesModal.tsx# Internal applicant notes modal
│   │       └── ATSApplicantModal.tsx  # Candidate ATS score review modal
│   ├── hooks/                         # Custom data fetching hooks
│   │   ├── useGetAllJobs.ts
│   │   ├── useGetAllAdminJobs.ts
│   │   ├── useGetAllCompanies.ts
│   │   ├── useGetCompanyById.ts
│   │   └── useGetAllAppliedJobs.ts
│   ├── lib/
│   │   └── errors.js                  # Standardized API error parser
│   ├── redux/                         # Centralized Redux Toolkit state
│   │   ├── authSlice.js
│   │   ├── jobSlice.js
│   │   ├── companyslice.js
│   │   ├── applicationSlice.js
│   │   └── store.js                   # Redux store with AsyncStorage & blacklist
│   ├── services/
│   │   └── http.ts                    # unwrapList / unwrapItem / unwrapPagination
│   └── utils/
│       ├── axiosInstance.ts           # Axios client with SecureStore Bearer interceptor
│       ├── endpoints.ts               # Single source of truth for API routes
│       └── filterConstants.js         # Standardized filter categories and options
│
├── __tests__/                         # QA test suites (Redux, ATS, Auth, Interceptors)
├── app.json                           # Expo application manifest, deep links, splash
├── eas.json                           # EAS Build profiles (development, preview, production)
├── tailwind.config.js                 # Theme colors, CSS tokens, and font styles
└── package.json                       # Dependencies and build scripts
```

---

## 🚫 Zero DOM & HTML API Compliance

Mobile platforms do not have a DOM tree or Web APIs (`window`, `document`, `localStorage`). FOREWORK Mobile strictly adheres to native primitives:

- **No HTML Elements**: Fully eliminates `<div>`, `<span>`, `<p>`, `<input>`, `<button>`, and `<a>`. All layouts use native primitives: `<View>`, `<Text>`, `<TextInput>`, `<Pressable>`, `<ScrollView>`, `<FlatList>`, and `<Modal>`.
- **No Web Storage**: Replaces `localStorage` and `sessionStorage` with `AsyncStorage` (for Redux hydration) and `SecureStore` (for encrypted auth tokens).
- **Native Safe Areas**: Uses `react-native-safe-area-context` to guarantee consistent layout rendering across notches, Dynamic Island, and home indicators.
