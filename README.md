# Angular 21 Auth Boilerplate

A full-featured authentication boilerplate built with **Angular 21.2.7**, including:

- ✅ Email sign up with verification
- ✅ JWT authentication with refresh tokens (15-min access / 7-day refresh)
- ✅ Role-based authorization (Admin & User roles)
- ✅ Forgot password & reset password flow
- ✅ View & update profile
- ✅ Admin section to manage all accounts
- ✅ Fully in-browser fake backend (no server required)
- ✅ Bootstrap 5 styling

---

## Getting Started

### Prerequisites

- Node.js 18+ and npm

### Install & Run

```bash
npm install
npm start
```

Open [http://localhost:4200](http://localhost:4200) in your browser.

---

## How the Fake Backend Works

The app ships with a **fake backend interceptor** (`src/app/_helpers/fake-backend.ts`) that intercepts all HTTP calls and returns simulated responses — no server needed.

Because it can't send real emails, it displays **"email" messages on screen** as alert banners:

1. **Register** → a verification link is shown on screen — click it to verify the account
2. **Forgot Password** → a password reset link is shown on screen — click it to reset

### First account is Admin

The **first account registered** is assigned the `Admin` role. All subsequent accounts are `User`. Admins can access `/admin` and manage all accounts.

---

## Folder Structure

```
src/app/
├── _components/        # Shared components (AlertComponent)
├── _helpers/           # Guards, interceptors, validators, fake backend
├── _models/            # TypeScript models and enums
├── _services/          # AccountService, AlertService
├── account/            # Login, Register, Verify Email, Forgot/Reset Password
├── admin/
│   └── accounts/       # Admin account management (list, add, edit)
├── home/               # Home page
├── profile/            # Profile details & update
├── app.component.*     # Root component with nav bar
├── app.module.ts       # Root module
└── app-routing.module.ts
```

---

## Key Architecture Points

### JWT + Refresh Tokens
- On login the API returns a short-lived JWT (15 min) and sets a refresh token cookie (7 days)
- The app automatically refreshes the JWT 1 minute before expiry (silent refresh)
- On app startup, `appInitializer` attempts a silent refresh so previously-logged-in users stay logged in

### Lazy Loaded Feature Modules
The `account`, `admin`, `profile`, and `home` feature modules are all lazy-loaded via the app router.

### TypeScript Path Aliases
`@app/*` maps to `src/app/` and `@environments/*` maps to `src/environments/` — configured in `tsconfig.json`.

### Barrel Files
`index.ts` files in `_models`, `_services`, `_helpers`, and `_components` group exports for cleaner imports.

---

## Switching to a Real Backend

To use a real backend API, remove the fake backend provider from `app.module.ts`:

```typescript
// Remove these lines from app.module.ts providers:
import { fakeBackendProvider } from './_helpers';
// and in providers array:
fakeBackendProvider
```

Then point `environment.apiUrl` to your real API URL. Compatible backends from the tutorial author:
- .NET API
- Node.js + MongoDB API
- Node.js + MySQL API

---

## Available Routes

| Route | Access | Description |
|-------|--------|-------------|
| `/` | Authenticated | Home page |
| `/account/login` | Public | Login |
| `/account/register` | Public | Register new account |
| `/account/verify-email` | Public | Email verification (via token) |
| `/account/forgot-password` | Public | Request password reset |
| `/account/reset-password` | Public | Reset password (via token) |
| `/profile` | Authenticated | View profile |
| `/profile/update` | Authenticated | Update profile / delete account |
| `/admin` | Admin only | Admin overview |
| `/admin/accounts` | Admin only | Manage all accounts |
| `/admin/accounts/add` | Admin only | Add new account |
| `/admin/accounts/edit/:id` | Admin only | Edit an account |
