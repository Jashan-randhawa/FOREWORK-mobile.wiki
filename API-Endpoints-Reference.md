# API Endpoints Reference

This document provides a comprehensive reference of all backend REST API endpoints consumed by the FOREWORK Mobile application.

All mobile requests automatically include the following HTTP headers via `src/utils/axiosInstance.ts`:
- `X-Client: mobile`
- `Authorization: Bearer <token>` (when authenticated)

---

## 🔑 1. User & Authentication Endpoints (`/api/user`)

| Method | Endpoint | Description | Auth Required |
|---|---|---|:---:|
| `POST` | `/api/user/register` | Register new Candidate or Recruiter with KYC fields | No |
| `POST` | `/api/user/login` | Log in user, issue 30-day mobile Bearer JWT | No |
| `GET` | `/api/user/logout` | Terminate user session and clear cookies | Yes |
| `GET` | `/api/user/profile` | Bootstrap current user session profile data | Yes |
| `POST` | `/api/user/profile/update` | Update user bio, contact details, and skill tags | Yes |
| `POST` | `/api/user/forgot-password` | Send password reset token to candidate email | No |
| `POST` | `/api/user/reset-password/:token` | Complete password reset using verification token | No |
| `GET` | `/api/user/verify-email` | Verify user email address with query token | No |
| `DELETE`| `/api/user/account` | Apple/Google compliant cascading account deletion | Yes |

---

## 💼 2. Job Vacancies Endpoints (`/api/job`)

| Method | Endpoint | Description | Auth Required |
|---|---|---|:---:|
| `GET` | `/api/job/get` | Search and filter public job vacancies with pagination | No |
| `GET` | `/api/job/get/:id` | Fetch single vacancy details by ID | No |
| `POST` | `/api/job/post` | Post new vacancy (Recruiter only) | Yes (Recruiter) |
| `GET` | `/api/job/getadminjobs` | Get all vacancies posted by authenticated recruiter | Yes (Recruiter) |
| `PUT` | `/api/job/:id/status` | Update vacancy lifecycle (`published`, `paused`, `closed`) | Yes (Recruiter) |
| `GET` | `/api/job/:id/stats` | Retrieve impressions, views, conversion rate analytics | Yes (Recruiter) |
| `POST` | `/api/job/alert` | Create custom candidate job alert subscription | Yes |
| `GET` | `/api/job/alerts` | List all active job alerts for authenticated candidate | Yes |
| `DELETE`| `/api/job/alert/:id` | Delete existing job alert subscription | Yes |

---

## 🏢 3. Companies Endpoints (`/api/company`)

| Method | Endpoint | Description | Auth Required |
|---|---|---|:---:|
| `POST` | `/api/company/register` | Register new company organization (Step 1) | Yes (Recruiter) |
| `GET` | `/api/company/get` | Get all companies created by authenticated recruiter | Yes (Recruiter) |
| `GET` | `/api/company/get/:id` | Retrieve company profile by ID | Yes |
| `PUT` | `/api/company/update/:id` | Update company profile details, logo, website | Yes (Owner) |

---

## 📄 4. Applications Endpoints (`/api/application`)

| Method | Endpoint | Description | Auth Required |
|---|---|---|:---:|
| `POST` | `/api/application/apply/:id` | Submit one-click job application with profile resume | Yes (Candidate) |
| `GET` | `/api/application/get` | Retrieve all applications submitted by candidate | Yes (Candidate) |
| `GET` | `/api/application/:id/applicants`| Retrieve all applicants for a vacancy (Recruiter CRM)| Yes (Recruiter) |
| `POST` | `/api/application/status/:id/update` | Update candidate status (`Accepted`, `Rejected`) | Yes (Recruiter) |
| `POST` | `/api/application/:id/schedule` | Schedule video interview with date/time and meeting URL | Yes (Recruiter) |
| `POST` | `/api/application/:id/notes` | Append internal private recruiter evaluation note | Yes (Recruiter) |

---

## 🧠 5. ATS Resume Intelligence Endpoints (`/api/ats`)

| Method | Endpoint | Description | Auth Required |
|---|---|---|:---:|
| `POST` | `/api/ats/analyze` | Run full 100-point deterministic ATS compatibility scan | Yes |
| `GET` | `/api/ats/history` | Fetch previous ATS scan history for user | Yes |
| `GET` | `/api/ats/application/:id` | Recruiter view of candidate ATS compatibility report | Yes (Recruiter) |

---

## 🔔 6. Notifications Endpoints (`/api/notification`)

| Method | Endpoint | Description | Auth Required |
|---|---|---|:---:|
| `GET` | `/api/notification/get` | Fetch all in-app notifications for authenticated user | Yes |
| `PUT` | `/api/notification/read-all` | Mark all notifications as read | Yes |
| `DELETE`| `/api/notification/:id` | Delete notification item | Yes |
