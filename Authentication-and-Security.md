# Authentication & Security

FOREWORK Mobile utilizes a robust, enterprise-ready authentication and security infrastructure specifically designed for cross-platform mobile environments while maintaining full parity with the web ecosystem.

---

## 🔐 Mobile Dual-Auth Architecture

While web browsers primarily authenticate using HTTP-only cookies (`req.cookies.token`), mobile apps encounter strict cookie policy variations, OS sandboxing, and background execution limitations. FOREWORK implements a seamless **Dual-Auth Scheme**:

```
                    ┌─────────────────────────┐
                    │      Client Request     │
                    └────────────┬────────────┘
                                 │
                 ┌───────────────┴───────────────┐
                 ▼                               ▼
       ┌──────────────────┐            ┌──────────────────┐
       │   Mobile Client  │            │    Web Client    │
       │  (Expo / Native) │            │   (React / SPA)  │
       └─────────┬────────┘            └─────────┬────────┘
                 │                               │
                 │ Header:                       │ Cookie:
                 │ Authorization: Bearer <jwt>   │ token=<jwt>
                 │ X-Client: mobile              │
                 │                               │
                 └───────────────┬───────────────┘
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │ isAuthenticated Backend │
                    │        Middleware       │
                    └────────────┬────────────┘
                                 │
                 ┌───────────────┴───────────────┐
                 │ 1. Check req.cookies.token    │
                 │ 2. Fallback to Bearer header  │
                 │ 3. Verify JWT & Account State │
                 └───────────────────────────────┘
```

### 1. The `X-Client: mobile` Handshake
When logging in via the mobile application (`app/(auth)/login.tsx`):
- The login request dispatches with header: `X-Client: mobile`.
- The backend controller (`Backend/controllers/user.controller.js`) detects this header and:
  - Generates a long-lived **30-Day JWT Session** (compared to the 1-day cookie lifespan on web).
  - Explicitly returns the signed JWT in the JSON response body (`res.data.token`).

### 2. Secure Local Storage (`expo-secure-store`)
- In `forework-native`, auth tokens are **never** stored in unencrypted storage (`AsyncStorage` or `localStorage`).
- Tokens are encrypted using the device's hardware-backed keystore:
  - **iOS**: Apple Keychain Services.
  - **Android**: Android Keystore Provider with AES-256 GCM encryption.
- Stored under the key constant: `TOKEN_KEY = "forework_token"`.

### 3. Axios Interceptor & Bearer Header Injection
In `src/utils/axiosInstance.ts`:
- **Request Interceptor**: Automatically pulls the token from `SecureStore` and appends `Authorization: Bearer <token>` and `X-Client: mobile` to all outgoing requests.
- **401 Response Interceptor**:
  - Catches HTTP 401 Unauthorized responses.
  - Skips error loops for auth routes (`/login`, `/register`, `/forgot-password`).
  - For all other protected endpoints, automatically purges `TOKEN_KEY` from `SecureStore`, resets Redux state via `setUser(null)`, and redirects the user to `/(auth)/login`.

---

## 🪪 KYC Identity Verification

FOREWORK enforces identity accountability to prevent recruiter fraud and spam applicant accounts:
- **KYC Fields**: Supports **PAN Card** (Permanent Account Number) and **Aadhaar Number** collection during registration.
- **Format Validation**:
  - PAN: Strict regex validation (`/^[A-Z]{5}[0-9]{4}[A-Z]{1}$/`).
  - Aadhaar: 12-digit numeric validation.
- **Security & Privacy**: KYC documents and numbers are stripped from persistent client-side Redux caches via `authTransform` and stored encrypted in the database with blindIndex hashes to guarantee privacy.

---

## 🚫 Account Suspension Enforcement

Accounts flagged for violations or compliance checks are marked with `isSuspended: true`:
- The backend middleware immediately returns HTTP 403 Forbidden on protected routes.
- The mobile app intercepts this state and routes the user to `app/suspended.tsx`, preventing marketplace access and providing direct links to platform compliance support.

---

## 🗑️ Regulatory Account Deletion Compliance (Apple Guideline 5.1.1(v) & Google Play)

Both Apple App Store and Google Play require applications with user registration to provide an unambiguous, self-service account deletion mechanism that permanently deletes all personal data.

### Implementation Architecture
```
User navigates to Profile -> Danger Zone
             │
             ▼
Opens DeleteAccountModal.tsx
             │
             ▼
User must explicitly type "DELETE" into confirmation input
             │
             ▼
Taps "Permanently Delete Account"
             │
             ▼
Dispatches DELETE /api/user/account (Bearer Token Auth)
             │
             ├── Backend deletes Candidate Applications
             ├── Backend deletes ATS Scan Records
             ├── Backend deletes Saved Jobs & Job Alerts
             ├── Backend deletes Notifications & Preferences
             ├── Backend deletes KYC Data & User Document
             └── Backend clears server session cookies
             │
             ▼
Client purges TOKEN_KEY from SecureStore
             │
             ▼
Client clears Redux store (setUser(null))
             │
             ▼
Redirects user to /(auth)/login with success banner
```

### Safety Features
- **Strict Input Validation**: The "Permanently Delete" button is disabled until the user enters the exact word `"DELETE"`.
- **Complete Cascading Purge**: Zero orphaned records or KYC data retained in MongoDB.
- **Session Liquidation**: Purges local SecureStore tokens and clears Redux state immediately upon server confirmation.
