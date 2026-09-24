# Architecture & Tech Stack

FOREWORK Mobile is engineered with modern mobile development standards, focusing on type safety, deterministic rendering performance, zero DOM dependencies, universal cross-platform scroll compatibility, and clean unidirectional data flow.

---

## 🛠️ Technology Stack Breakdown

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| **Core Framework** | **React Native** | `0.86.3` | Cross-platform native runtime for iOS, Android, and Web. |
| **Tooling & Engine** | **Expo SDK** | `~57.0.24` | Modern managed workflow, native module bindings, and EAS integration. |
| **Language** | **TypeScript** | `~6.0.3` | Strict type checking and interface safety. |
| **Navigation** | **Expo Router** | `^57.0.22` | File-system-based routing with native screen transition animations. |
| **Styling & Design**| **NativeWind** | `^4.2.7` | Tailwind CSS v3 compiled into native StyleSheet objects. |
| **Design System** | **Signature Purple** | `v1.0.0` | Primary `#6B3AC2` palette with floating pill tab navigation. |
| **State Management**| **Redux Toolkit** | `^2.12.0` | Centralized state slices for Auth, Jobs, Companies, and Applications. |
| **Persistence** | **redux-persist** + **AsyncStorage** | `^6.0.0` / `^3.1.1` | Offline state hydration with job search cache blacklist. |
| **Secure Secrets** | **expo-secure-store**| `^57.0.4` | Hardware-backed keystore/keychain storage for auth tokens. |
| **HTTP Client** | **Axios** | `^1.20.0` | HTTP requests with request/response interceptors and error parsers. |
| **Gestures & UI** | **Reanimated** & **Gesture Handler** | `^4.7.0` / `^3.3.0` | Native 60 FPS gesture handling and fluid animations. |
| **Testing** | **Jest** & **React Native Testing Library** | `^29.7.0` / `^12.4.0` | Automated unit and integration testing suites (39 tests). |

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
│   │   ├── _layout.tsx                # Bottom tab bar definitions with floating pill active state
│   │   ├── index.tsx                  # Home discovery feed with purple hero & trust strip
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
│   ├── about.tsx / creator.tsx        # Reorganised 6-section About & Maintainer Hub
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
│   │   │   └── JobCard.tsx            # Redesigned vacancy card with accent bar & CTA
│   │   ├── navigation/
│   │   │   └── TabBarIcon.tsx         # Floating pill active navigation icons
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
│   │   ├── companySlice.js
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
├── global.css                         # CSS custom properties and design tokens
├── tailwind.config.js                 # Theme colors, CSS tokens, and font styles
└── package.json                       # Dependencies and build scripts
```

---

## 🎨 Signature Purple Design System (`global.css`)

FOREWORK Mobile features a unified visual design language defined via Tailwind CSS custom properties in `global.css`:

```css
@layer base {
  :root {
    --background: 250 33% 98%;          /* Soft lilac-tinted white surface */
    --foreground: 262 25% 11%;          /* High-contrast deep purple-black */
    --card: 0 0% 100%;
    --card-foreground: 262 25% 11%;
    --primary: 263 60% 48%;             /* Signature FOREWORK Purple (#6B3AC2) */
    --primary-foreground: 0 0% 100%;
    --secondary: 263 20% 94%;
    --secondary-foreground: 263 40% 20%;
    --muted-foreground: 262 12% 42%;
    --border: 263 20% 88%;
    --radius: 0.75rem;                  /* 12px default corner curve */
  }
  .dark {
    --background: 262 30% 6%;           /* Deep obsidian-purple backdrop */
    --foreground: 263 15% 95%;
    --card: 262 25% 9%;
    --card-foreground: 263 15% 95%;
    --primary: 263 65% 65%;
    --border: 263 20% 18%;
  }
}
```

---

## 📱 Universal Cross-Platform Scroll & Viewport Architecture

When React Native applications are compiled for the web via `react-native-web` (such as the live deployment at [forework-mobile.vercel.app](https://forework-mobile.vercel.app)), container height resolution differs fundamentally from native iOS/Android flex layout engines. 

FOREWORK Mobile applies strict architectural standards to guarantee 100% reliable scrolling across all 26 screens:

### 1. Zero-Collapse `<SafeAreaView>` Standard
In standard NativeWind, `<SafeAreaView className="flex-1">` compiles to CSS `flex: 1 1 0%`. In React Native Web, without explicit DOM height inheritance, this can cause the root container to collapse to zero height, freezing all scroll interaction.
- **Enforced Pattern**: All screens explicitly define `<SafeAreaView className="flex-1 bg-background" style={{ flex: 1 }}>`.

### 2. ScrollView & FlatList Content Padding
Applying bottom padding directly to the `<ScrollView className="pb-12">` container causes content to clip before reaching the bottom of the viewport.
- **Enforced Pattern**: All scrollable views pass vertical padding via `contentContainerStyle={{ paddingBottom: 48 }}` (or `60` on long screens), ensuring floating bottom action buttons, navigation pills, and system home bars never obstruct content.

### 3. Keyboard Dismissal & Tap Persistence
Mobile keyboards often intercept taps when candidate forms or search inputs are active.
- **Enforced Pattern**: All `<ScrollView>` and `<FlatList>` components include `keyboardShouldPersistTaps="handled"` and `keyboardDismissMode="on-drag"`, allowing users to tap submit buttons or navigate without requiring an explicit keyboard dismissal gesture first.

---

## 🚫 Zero DOM & HTML API Compliance

Mobile platforms do not have a DOM tree or Web APIs (`window`, `document`, `localStorage`). FOREWORK Mobile strictly adheres to native primitives:

- **No HTML Elements**: Fully eliminates `<div>`, `<span>`, `<p>`, `<input>`, `<button>`, and `<a>`. All layouts use native primitives: `<View>`, `<Text>`, `<TextInput>`, `<Pressable>`, `<ScrollView>`, `<FlatList>`, and `<Modal>`.
- **No Web Storage**: Replaces `localStorage` and `sessionStorage` with `AsyncStorage` (for Redux hydration) and `SecureStore` (for encrypted auth tokens).
- **Native Safe Areas**: Uses `react-native-safe-area-context` to guarantee consistent layout rendering across notches, Dynamic Island, and home indicators.
