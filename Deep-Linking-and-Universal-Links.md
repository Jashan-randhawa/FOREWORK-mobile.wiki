# Deep Linking & Universal Links

FOREWORK Mobile supports both custom URI schemes and verified Universal / App Links, allowing external links from websites, emails, push notifications, and messaging apps to navigate directly to targeted in-app destinations.

---

## 🔗 Supported Protocol Schemes

| Mechanism | Identifier / Domain | Supported Platforms | Configuration Location |
|---|---|---|---|
| **Custom URI Scheme** | `forework://` | Android & iOS | `app.json` (`expo.scheme`) |
| **Android App Links** | `https://forework.vercel.app` | Android 6.0+ | `app.json` (`android.intentFilters`) |
| **iOS Universal Links**| `applinks:forework.vercel.app`| iOS 9.0+ | `app.json` (`ios.associatedDomains`) |

---

## 📍 Route Mapping Specifications

The application uses Expo Router's file-based routing to resolve incoming deep links:

### 1. Job Vacancy Opportunities (`/description/:id`)
- **URI Examples**:
  - `forework://description/64f8b912a4b89c0012345678`
  - `https://forework.vercel.app/description/64f8b912a4b89c0012345678`
- **Destination**: `app/description/[id].tsx`
- **Behavior**: Extracts the `id` parameter, fetches the full job description from `GET /api/job/get/:id`, and renders the job view with the embedded ATS pre-check.

### 2. Job Marketplace (`/jobs`)
- **URI Examples**:
  - `forework://jobs`
  - `https://forework.vercel.app/jobs`
- **Destination**: `app/(tabs)/jobs.tsx`
- **Behavior**: Navigates to the interactive jobs search feed.

### 3. ATS Resume Intelligence Studio (`/ats`)
- **URI Examples**:
  - `forework://ats`
  - `https://forework.vercel.app/ats`
- **Destination**: `app/ats.tsx`
- **Behavior**: Opens the standalone ATS Resume Analyzer.

### 4. Auth Verification & Password Reset
- **Email Verification**:
  - `https://forework.vercel.app/verify-email?token=<verification_token>`
  - Destination: `app/(auth)/verify-email.tsx`
  - Automatically validates the token and activates the account.
- **Password Reset**:
  - `https://forework.vercel.app/reset-password/<reset_token>`
  - Destination: `app/(auth)/reset-password.tsx`
  - Opens the new password entry screen pre-loaded with the reset token.

---

## ⚙️ Configuration Setup in `app.json`

```json
{
  "expo": {
    "scheme": "forework",
    "ios": {
      "bundleIdentifier": "com.forework.app",
      "associatedDomains": [
        "applinks:forework.vercel.app"
      ]
    },
    "android": {
      "package": "com.forework.app",
      "intentFilters": [
        {
          "action": "VIEW",
          "autoVerify": true,
          "data": [
            { "scheme": "https", "host": "forework.vercel.app", "pathPrefix": "/verify-email" },
            { "scheme": "https", "host": "forework.vercel.app", "pathPrefix": "/reset-password" },
            { "scheme": "https", "host": "forework.vercel.app", "pathPrefix": "/description" },
            { "scheme": "https", "host": "forework.vercel.app", "pathPrefix": "/jobs" },
            { "scheme": "https", "host": "forework.vercel.app", "pathPrefix": "/ats" }
          ],
          "category": [
            "BROWSABLE",
            "DEFAULT"
          ]
        }
      ]
    }
  }
}
```

---

## 🧪 Testing Deep Links

You can test deep link resolution using the Expo CLI or Android ADB:

```bash
# Test custom URI scheme on Android
npx uri-scheme open "forework://description/64f8b912a4b89c0012345678" --android

# Test custom URI scheme on iOS Simulator
npx uri-scheme open "forework://description/64f8b912a4b89c0012345678" --ios

# Test Android App Link via ADB
adb shell am start -a android.intent.action.VIEW -d "https://forework.vercel.app/description/64f8b912a4b89c0012345678" com.forework.app
```
