# Referral Workflow — End-to-End Documentation

This document describes the complete referral process in the **Accredian Refer & Earn** application, from the moment a user clicks a call-to-action button on the frontend to the referee receiving an email notification. It ties together the React single-page application (frontend) and the Express/Prisma API (backend).

---

## Table of Contents

1. [Workflow Overview](#1-workflow-overview)
2. [Step-by-Step Referral Flow](#2-step-by-step-referral-flow)
3. [Data Flow Diagram](#3-data-flow-diagram)
4. [Validation Layers](#4-validation-layers)
5. [Error Handling Flow](#5-error-handling-flow)
6. [System Architecture Diagram](#6-system-architecture-diagram)
7. [Environment Configuration](#7-environment-configuration)

---

## 1. Workflow Overview

The referral workflow is a linear, request/response flow that spans two services:

> **User opens referral modal → fills form → submits → frontend POSTs to backend → backend validates with Zod → stores in MySQL via Prisma → sends email to referee via Gmail OAuth2 → returns 201 → frontend shows success message → 2-second delay → modal auto-closes.**

The system has **no authentication**. Referrals are open to anyone visiting the page. The frontend performs client-side validation before submission, and the backend performs independent server-side validation before persisting data.

---

## 2. Step-by-Step Referral Flow

### Visual Flow Diagram

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant F as React Frontend
    participant B as Express Backend
    participant DB as MySQL Database
    participant E as Gmail (SMTP)

    U->>F: Clicks "Start Referring Now" or "Get Started Now"
    F->>F: Opens ReferralModal (isModalOpen = true)
    U->>F: Fills form & clicks Submit
    F->>F: react-hook-form validates fields
    alt Client validation fails
        F-->>U: Shows inline error messages
    else Client validation passes
        F->>F: useReferralSubmit sets isSubmitting = true
        F->>B: POST /api/referrals (JSON body)
        B->>B: Zod schema.safeParse(req.body)
        alt Server validation fails
            B-->>F: 400 { message: "Validation error", errors: [...] }
            F-->>U: Shows red error message
        else Server validation passes
            B->>DB: prisma.referral.create({ data })
            DB-->>B: Created referral row (id, createdAt)
            B->>E: sendReferralEmail (OAuth2 + Nodemailer)
            alt Email succeeds
                E-->>B: { success: true, messageId }
            else Email fails
                E-->>B: { success: false, error } (logged, not thrown)
            end
            B-->>F: 201 { message: "Referral created successfully", referral }
            F->>F: submitStatus = "success", reset form
            F-->>U: Shows green success message
            F->>F: setTimeout(2000ms) → onClose() + status = "idle"
            F-->>U: Modal closes, returns to main page
        end
    end
```

---

### Step 1: User Initiates Referral

The user lands on the **Refer & Earn** page, rendered by the `ReferAndEarnPage` component in `src/components/Hero.tsx`. Two call-to-action buttons can open the referral modal:

| Button Label | Location | Section |
|---|---|---|
| **Start Referring Now** | Hero section (top of page) | Main CTA |
| **Get Started Now** | Bottom CTA section | Secondary CTA |

Both buttons trigger the same handler:

```tsx
// src/components/Hero.tsx
const [isModalOpen, setIsModalOpen] = useState(false);
const handleOpenModal = () => setIsModalOpen(true);
```

The `ReferralModal` component receives `open={isModalOpen}` as a prop and conditionally renders when `open` is `true`. When `open` is `false`, the component returns `null`.

---

### Step 2: Form Completion

The modal displays a form with **5 fields**, managed by `react-hook-form`:

| Field ID | Label | Type | Validation | Error Message |
|---|---|---|---|---|
| `referrerName` | Your Name | Text input | `required` | "Your name is required" |
| `referrerEmail` | Your Email | Text input | `required` + `pattern: /\S+@\S+\.\S+/` | "Your email is required" / "Please enter a valid email" |
| `refereeName` | Friend's Name | Text input | `required` | "Friend's name is required" |
| `refereeEmail` | Friend's Email | Text input | `required` + `pattern: /\S+@\S+\.\S+/` | "Friend's email is required" / "Please enter a valid email for your friend" |
| `course` | Course | Select dropdown | `required` | "Please select a course" |

**Available courses** (hardcoded in `ReferralModal.tsx`):
- Web Development
- Data Science
- UX Design
- Machine Learning
- Mobile App Development

Each field is rendered via the `FormField` inline sub-component, which displays the label, input, and any validation error message from `react-hook-form`'s `errors` object.

The **Submit button** is disabled while `isSubmitting === true`, preventing duplicate submissions.

---

### Step 3: Client-Side Submission

When the user clicks **Submit Referral**, the following occurs:

1. `react-hook-form`'s `handleSubmit(onSubmit)` triggers validation against the rules defined in Step 2.
2. **If validation fails**: Inline error messages appear beneath the relevant fields. The form is **not** submitted.
3. **If validation passes**: The `onSubmit` callback invokes `submitReferral(data)` from the `useReferralSubmit` custom hook.

The hook (`src/hooks/useReferralSubmit.ts`) then:

1. Sets `isSubmitting = true` — the submit button shows a loading spinner (`Loading03Icon` with Tailwind's `animate-spin`).
2. Sends a `POST` request via the native `fetch` API:

```typescript
const response = await fetch(`${import.meta.env.VITE_BASE_URL}/api/referrals`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(data),
});
```

**Request body shape:**
```json
{
  "referrerName": "Jane Doe",
  "referrerEmail": "jane@example.com",
  "refereeName": "John Smith",
  "refereeEmail": "john@example.com",
  "course": "Data Science"
}
```

---

### Step 4: Backend Receives Request

The Express server (`src/index.ts`) receives the request at `POST /api/referrals`:

1. **Express middleware** parses the JSON body (`express.json()`) and applies CORS (`cors()` with default settings — all origins allowed).
2. **Route** (`src/routes/referralRoutes.ts`) maps `POST /referrals` to the `createReferralHandler` controller.
3. **Controller** (`src/controllers/referralController.ts`) validates the request body:

```typescript
const result = referralSchema.safeParse(req.body);

if (!result.success) {
  return res.status(400).json({
    message: "Validation error",
    errors: result.error.errors,
  });
}
```

- **If Zod validation fails**: Returns `400 Bad Request` with structured error details.
- **If Zod validation passes**: Delegates to the service layer with `createReferral(result.data)`.

---

### Step 5: Database Persistence

The service layer (`src/services/referralService.ts`) creates a new record in the MySQL database via Prisma ORM:

```typescript
const referral = await prisma.referral.create({ data });
```

This inserts a row into the `Referral` table with the following schema:

```prisma
model Referral {
  id            Int      @id @default(autoincrement())
  referrerName  String
  referrerEmail String
  refereeName   String
  refereeEmail  String
  course        String
  createdAt     DateTime @default(now())
}
```

The database auto-generates:
- `id` — Auto-incrementing integer primary key
- `createdAt` — Timestamp set to the current time

---

### Step 6: Email Notification

After the database insert, the service calls the email utility:

```typescript
await sendReferralEmail(data.refereeEmail, data.referrerName, data.refereeName, data.course);
```

The `sendReferralEmail` function (`src/utils/email.ts`) performs these steps:

1. **OAuth2 Token Refresh**: Calls `oAuth2Client.getAccessToken()` to obtain a fresh access token using the stored refresh token.
2. **SMTP Transport Creation**: Creates a Nodemailer transport configured for Gmail:
   - Host: `smtp.gmail.com`
   - Port: `465` (secure/TLS)
   - Auth type: `OAuth2`
3. **Email Composition & Sending**:
   - **From**: `"Harsh Yadav <harsh@harsh.com>"`
   - **To**: The referee's email address
   - **Subject**: `"You have been referred to a course"`
   - **Body** (plain text):
     ```
     Hi {refereeName},

     {referrerName} has referred you to the course: {course}.

     Best Regards,
     Your Team
     ```

**Resilience**: The email function wraps everything in a `try/catch` block and returns a result object rather than throwing:
- **Success**: `{ success: true, messageId: "..." }`
- **Failure**: `{ success: false, error: "..." }` — logged to console via `console.error`

> **Important**: Email send failures do **NOT** prevent the referral from being created. The service function still returns the created referral, and the client receives a `201` success response regardless of email delivery status.

---

### Step 7: Response to Frontend

The controller sends the response back to the frontend:

**Success (201 Created):**
```json
{
  "message": "Referral created successfully",
  "referral": {
    "id": 1,
    "referrerName": "Jane Doe",
    "referrerEmail": "jane@example.com",
    "refereeName": "John Smith",
    "refereeEmail": "john@example.com",
    "course": "Data Science",
    "createdAt": "2024-07-18T16:35:43.000Z"
  }
}
```

If an unhandled error occurs during service execution, the controller's `catch` block calls `next(error)`, which forwards to the global error handler middleware (`src/middlewares/errorHandler.ts`). This logs the stack trace and returns `500 Internal Server Error`.

---

### Step 8: Frontend Success Handling

Back in the `useReferralSubmit` hook, the response is evaluated:

**On success (`response.ok === true`):**
1. `submitStatus` is set to `"success"`
2. `reset()` is called to clear all form fields
3. A green success message is displayed: **"Referral submitted successfully!"**
4. A `setTimeout` of **2000ms (2 seconds)** is started
5. After the delay, `onClose()` is called to close the modal and `submitStatus` resets to `"idle"`
6. The user returns to the main page

**On error (`response.ok === false` or network failure):**
1. The error is logged to the browser console
2. `submitStatus` is set to `"error"`
3. A red error message is displayed: **"An error occurred. Please try again."**
4. The user can modify the form and retry submission

In both cases, `isSubmitting` is set back to `false` in the `finally` block, re-enabling the submit button.

---

## 3. Data Flow Diagram

The referral data maintains a consistent shape as it flows through the entire system:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           DATA FLOW                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────────┐  │
│  │  Frontend Form    │    │  JSON Request     │    │  Zod Validated      │  │
│  │  (react-hook-form)│───▶│  Body (fetch)     │───▶│  Data (safeParse)   │  │
│  │                   │    │                   │    │                      │  │
│  │  referrerName     │    │  referrerName     │    │  referrerName        │  │
│  │  referrerEmail    │    │  referrerEmail    │    │  referrerEmail       │  │
│  │  refereeName      │    │  refereeName      │    │  refereeName         │  │
│  │  refereeEmail     │    │  refereeEmail     │    │  refereeEmail        │  │
│  │  course           │    │  course           │    │  course              │  │
│  └──────────────────┘    └──────────────────┘    └──────────┬───────────┘  │
│                                                              │              │
│                                                              ▼              │
│  ┌──────────────────────────────┐    ┌───────────────────────────────────┐ │
│  │  MySQL Row (Referral table)   │◀───│  Prisma Model (create)           │ │
│  │                               │    │                                   │ │
│  │  id          (auto-increment) │    │  referrerName   ──────────┐      │ │
│  │  referrerName                 │    │  referrerEmail  ──────────┤      │ │
│  │  referrerEmail                │    │  refereeName    ──────────┤      │ │
│  │  refereeName                  │    │  refereeEmail   ──────────┤      │ │
│  │  refereeEmail                 │    │  course         ──────────┘      │ │
│  │  course                       │    │                                   │ │
│  │  createdAt   (auto-timestamp) │    │  + id (auto)                     │ │
│  └──────────────────────────────┘    │  + createdAt (auto)               │ │
│                                       └───────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Field Mapping Summary

| Field | Frontend Type | JSON Type | Zod Rule | Prisma Type | MySQL Column |
|---|---|---|---|---|---|
| `referrerName` | `string` | `string` | `z.string().min(1)` | `String` | `VARCHAR` |
| `referrerEmail` | `string` | `string` | `z.string().email()` | `String` | `VARCHAR` |
| `refereeName` | `string` | `string` | `z.string().min(1)` | `String` | `VARCHAR` |
| `refereeEmail` | `string` | `string` | `z.string().email()` | `String` | `VARCHAR` |
| `course` | `string` | `string` | `z.string().min(1)` | `String` | `VARCHAR` |
| `id` | — | `number` (response only) | — | `Int @id` | `INT AUTO_INCREMENT` |
| `createdAt` | — | `string` (response only) | — | `DateTime` | `DATETIME` |

All five user-provided fields share the same name and type across every layer — no transformations or renaming occur at any point.

---

## 4. Validation Layers

The application uses **dual-layer validation** to ensure data integrity:

| Layer | Technology | File | When It Runs |
|---|---|---|---|
| **Client-side** | react-hook-form | `src/components/ReferralModal.tsx` | On form submit, before fetch |
| **Server-side** | Zod | `src/validations/referralValidation.ts` | On request receipt, before DB insert |

### Client-Side Validation Rules

| Field | Rule | Pattern |
|---|---|---|
| `referrerName` | Required | — |
| `referrerEmail` | Required + email pattern | `/\S+@\S+\.\S+/` |
| `refereeName` | Required | — |
| `refereeEmail` | Required + email pattern | `/\S+@\S+\.\S+/` |
| `course` | Required | — |

### Server-Side Validation Rules (Zod)

```typescript
export const referralSchema = z.object({
  referrerName: z.string().min(1, 'Referrer name is required'),
  referrerEmail: z.string().email('Invalid email address'),
  refereeName: z.string().min(1, 'Referee name is required'),
  refereeEmail: z.string().email('Invalid email address'),
  course: z.string().min(1, 'Course name is required'),
});
```

### Validation Strictness Comparison

| Check | Client (react-hook-form) | Server (Zod) |
|---|---|---|
| Empty string | `required` rejects empty | `min(1)` rejects empty |
| Email format | Simple regex `/\S+@\S+\.\S+/` | Zod's `.email()` — stricter RFC-based |
| Type checking | HTML input types (implicit) | Zod `z.string()` ensures type |

> **Note**: The client-side email regex is more permissive than Zod's `.email()` validator. An email like `a@b.c` would pass client validation but might fail server validation depending on Zod's implementation. This dual-layer approach ensures the server is the authoritative validator while the client provides a fast feedback loop.

---

## 5. Error Handling Flow

Errors can occur at multiple points in the workflow. Here is how each failure scenario is handled:

### Failure Point Map

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        ERROR HANDLING BY STAGE                           │
├──────────────────┬───────────────────────────────────────────────────────┤
│ Failure Point    │ Behavior                                              │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Client           │ Inline error messages shown per field.                │
│ validation       │ Form is NOT submitted. No network request made.       │
│ fails            │ User corrects fields and retries.                     │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Network /        │ fetch() throws → caught in useReferralSubmit catch.   │
│ connection       │ Error logged to console.                              │
│ error            │ submitStatus = "error".                               │
│                  │ Red message: "An error occurred. Please try again."   │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Server           │ Backend returns 400 with validation errors.           │
│ validation       │ response.ok === false → throws in hook.               │
│ fails (400)      │ Same "error" handling as network failure above.       │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Database         │ Prisma throws → caught by controller's try/catch.     │
│ error            │ next(error) → global errorHandler → 500 response.     │
│                  │ Frontend sees non-OK response → "error" status.       │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Email send       │ Caught INSIDE sendReferralEmail (does NOT throw).     │
│ failure          │ Error logged server-side via console.error.           │
│                  │ Returns { success: false, error: "..." }.             │
│                  │ Referral IS still created in database.                │
│                  │ 201 response returned to frontend.                    │
│                  │ User sees SUCCESS message (email failure is silent).  │
├──────────────────┼───────────────────────────────────────────────────────┤
│ Unhandled        │ Express global errorHandler catches via next(error).  │
│ server error     │ Logs stack trace. Returns 500 with error object.      │
│ (500)            │ Frontend treats same as any non-OK response.          │
└──────────────────┴───────────────────────────────────────────────────────┘
```

### Frontend Error State Machine

```
     submit()
        │
        ▼
    ┌───────┐     response.ok     ┌─────────┐    2s timeout    ┌──────┐
    │ idle  │ ──────────────────▶ │ success │ ────────────────▶ │ idle │
    └───────┘                     └─────────┘                   └──────┘
        │                                                           ▲
        │     !response.ok                                          │
        │     or catch(error)     ┌─────────┐    user retries       │
        └───────────────────────▶ │  error  │ ──────────────────────┘
                                  └─────────┘
```

---

## 6. System Architecture Diagram

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         BROWSER                                      │
│                                                                      │
│   ┌──────────────────────────────────────────────────────────────┐  │
│   │                    React SPA (Vite)                           │  │
│   │                                                              │  │
│   │   main.tsx → App.tsx → Hero.tsx ──┐                          │  │
│   │                                    ├── ReferralModal.tsx     │  │
│   │                                    │    (react-hook-form)    │  │
│   │                                    │         │               │  │
│   │                                    │         ▼               │  │
│   │                                    └── useReferralSubmit.ts  │  │
│   │                                             │                │  │
│   └─────────────────────────────────────────────┼────────────────┘  │
│                                                  │                   │
└──────────────────────────────────────────────────┼───────────────────┘
                                                   │
                                    POST /api/referrals
                                     (JSON over HTTP)
                                                   │
                                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│                      EXPRESS SERVER (Node.js)                         │
│                                                                      │
│   ┌────────────┐   ┌──────────────────┐   ┌─────────────────────┐  │
│   │   Routes    │──▶│   Controller      │──▶│   Service            │  │
│   │ /api/*      │   │ (Zod validation)  │   │ (business logic)     │  │
│   └────────────┘   └──────────────────┘   └──────────┬──────────┘  │
│                                                       │     │        │
│   ┌────────────────────┐                              │     │        │
│   │  Error Handler MW   │◀── next(error) ─────────────┘     │        │
│   └────────────────────┘                                    │        │
│                                                              │        │
└──────────────────────────────────────────────────────────────┼────────┘
                                                               │
                              ┌─────────────────┬──────────────┘
                              │                 │
                              ▼                 ▼
                   ┌──────────────────┐  ┌──────────────────────┐
                   │   MySQL Database  │  │   Gmail SMTP          │
                   │                   │  │   (OAuth2 / 465)      │
                   │   ┌────────────┐  │  │                       │
                   │   │  Referral  │  │  │   Sends notification  │
                   │   │  table     │  │  │   email to referee    │
                   │   └────────────┘  │  │                       │
                   └──────────────────┘  └──────────────────────┘
                      (Prisma ORM)          (Nodemailer)
```

### Backend Layered Architecture

```
Request Flow:

  POST /api/referrals
         │
         ▼
  ┌─────────────────────────────┐
  │  referralRoutes.ts          │  Route layer — maps URL to handler
  │  router.post("/referrals")  │
  └────────────┬────────────────┘
               │
               ▼
  ┌─────────────────────────────────┐
  │  referralController.ts          │  Controller — validates & delegates
  │  referralSchema.safeParse()     │
  │  → 400 if invalid              │
  │  → createReferral(data)        │
  └────────────┬────────────────────┘
               │
               ▼
  ┌─────────────────────────────────┐
  │  referralService.ts             │  Service — business logic
  │  prisma.referral.create()       │  ← DB insert
  │  sendReferralEmail()            │  ← email side effect
  └────────────┬────────────────────┘
               │
        ┌──────┴──────┐
        ▼             ▼
  ┌───────────┐  ┌────────────┐
  │  Prisma   │  │  email.ts  │  Utility — Gmail OAuth2 + Nodemailer
  │  MySQL    │  │  (no throw)│
  └───────────┘  └────────────┘
```

---

## 7. Environment Configuration

Both repositories require environment variables to connect with each other and with external services.

### Frontend (`accredian-frontend-task`)

| Variable | Description | Default | File |
|---|---|---|---|
| `VITE_BASE_URL` | Backend API base URL | `http://localhost:3000` | `.env` (from `.env.sample`) |

- Must be prefixed with `VITE_` (Vite convention)
- Accessed in code via `import.meta.env.VITE_BASE_URL`
- Used in `useReferralSubmit.ts` to construct the API endpoint URL

### Backend (`accredian-backend-task`)

| Variable | Description | Example | File |
|---|---|---|---|
| `DATABASE_URL` | MySQL connection string | `mysql://user:pass@host:3306/db` | `.env` (from `.env.sampl`) |
| `PORT` | Server listen port | `3000` (default in code) | `.env` |
| `EMAIL_USER` | Gmail address for sending | `you@gmail.com` | `.env` |
| `GOOGLE_CLIENT_ID` | Google OAuth2 client ID | `xxxx.apps.googleusercontent.com` | `.env` |
| `GOOGLE_CLIENT_SECRET` | Google OAuth2 client secret | `GOCSPX-xxxx` | `.env` |
| `REFRESH_TOKEN` | Google OAuth2 refresh token | `1//xxxx` | `.env` |

### Connection Diagram

```
┌──────────────────────┐         ┌──────────────────────────┐
│  Frontend Dev Server  │         │  Backend Express Server   │
│  (Vite, port 5173)   │────────▶│  (Node.js, port 3000)    │
│                       │  HTTP   │                           │
│  VITE_BASE_URL=       │         │  DATABASE_URL=            │
│  http://localhost:3000│         │  mysql://...              │
└──────────────────────┘         │  EMAIL_USER=              │
                                  │  GOOGLE_CLIENT_ID=        │
                                  │  GOOGLE_CLIENT_SECRET=    │
                                  │  REFRESH_TOKEN=           │
                                  └─────────┬────────┬────────┘
                                            │        │
                                            ▼        ▼
                                  ┌──────────┐  ┌──────────┐
                                  │  MySQL    │  │  Gmail   │
                                  │  Database │  │  SMTP    │
                                  └──────────┘  └──────────┘
```

### Setup Checklist

1. **Backend**: Copy `.env.sampl` → `.env`, fill in all variables
2. **Backend**: Run `npx prisma migrate dev` then `npx prisma generate`
3. **Backend**: Start with `npm run dev` (listens on port 3000)
4. **Frontend**: Copy `.env.sample` → `.env`, set `VITE_BASE_URL=http://localhost:3000`
5. **Frontend**: Start with `npm run dev` (Vite serves on port 5173)
6. **Verify**: Open `http://localhost:5173`, click a CTA, submit a referral

---

## Appendix: Key Source Files Reference

| Layer | File | Repository | Purpose |
|---|---|---|---|
| Entry (FE) | `src/main.tsx` | frontend | React root render |
| App Shell | `src/App.tsx` | frontend | Root component |
| Page | `src/components/Hero.tsx` | frontend | Full page layout, modal trigger |
| Modal | `src/components/ReferralModal.tsx` | frontend | Referral form with validation |
| Icons | `src/components/icons.tsx` | frontend | SVG icon components |
| Submit Hook | `src/hooks/useReferralSubmit.ts` | frontend | API call, state management |
| Entry (BE) | `src/index.ts` | backend | Express app setup |
| Routes | `src/routes/referralRoutes.ts` | backend | HTTP endpoint definitions |
| Controller | `src/controllers/referralController.ts` | backend | Request handling, Zod validation |
| Service | `src/services/referralService.ts` | backend | DB insert + email trigger |
| Validation | `src/validations/referralValidation.ts` | backend | Zod schema definition |
| Email | `src/utils/email.ts` | backend | Gmail OAuth2 email sender |
| DB Schema | `prisma/schema.prisma` | backend | Prisma/MySQL model definition |
| Error MW | `src/middlewares/errorHandler.ts` | backend | Global Express error handler |
| DB Client | `src/config/client.ts` | backend | Prisma client singleton |
