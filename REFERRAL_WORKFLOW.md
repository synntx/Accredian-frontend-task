# Refer & Earn Workflow Documentation

This document outlines the complete workflow for the Refer & Earn feature, covering the frontend user experience, API interactions, and backend processing.

## System Architecture

The application follows a client-server architecture:
- **Frontend**: React SPA built with Vite and Tailwind CSS.
- **Backend**: Express.js server using Prisma ORM with a MySQL database.
- **Email Service**: Gmail SMTP via Nodemailer and Google OAuth2.

---

## 1. User Flow

1.  **Landing Page**: The user lands on the Refer & Earn page and clicks the **"Start Referring Now"** button.
2.  **Referral Modal**: A modal opens containing a form with fields for:
    - Referrer Name & Email
    - Referee Name & Email
    - Target Course Selection
3.  **Validation**:
    - The frontend validates that all fields are filled.
    - Email addresses must follow a valid format.
4.  **Submission**: Upon clicking submit, the data is sent to the backend.
5.  **Feedback**: 
    - A loading spinner is shown during submission.
    - On success, a success message appears, and the modal auto-closes after 2 seconds.
    - On failure, an error message is displayed to the user.

---

## 2. API Interaction

### Create Referral
Sends referral details from the frontend to the backend.

- **Endpoint**: `POST /api/referrals`
- **Request Body**:
  ```json
  {
    "referrerName": "string",
    "referrerEmail": "string",
    "refereeName": "string",
    "refereeEmail": "string",
    "course": "string"
  }
  ```
- **Success Response (201 Created)**:
  ```json
  {
    "message": "Referral created successfully",
    "referral": {
      "id": 1,
      "referrerName": "...",
      "referrerEmail": "...",
      "refereeName": "...",
      "refereeEmail": "...",
      "course": "...",
      "createdAt": "2024-07-18T..."
    }
  }
  ```

---

## 3. Backend Workflow

When the `POST /api/referrals` endpoint is hit:

1.  **Request Validation**: The backend uses **Zod** to validate the incoming request body against the `referralSchema`.
2.  **Database Persistence**: 
    - If valid, the **Prisma** client is used to create a new record in the `Referral` table of the MySQL database.
3.  **Notification (Side Effect)**:
    - The `referralService` calls the email utility.
    - An email is sent to the **referee** using **Nodemailer** with **Google OAuth2** credentials.
    - *Note: Email failures are logged but do not prevent the successful response if the DB record was created.*
4.  **Response**: The server returns the created referral object or a validation error.

---

## 4. Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Database
    participant EmailService

    User->>Frontend: Opens Referral Modal
    User->>Frontend: Fills form and clicks Submit
    Frontend->>Frontend: Validates input (react-hook-form)
    Frontend->>Backend: POST /api/referrals (JSON)
    Backend->>Backend: Validates input (Zod)
    Backend->>Database: prisma.referral.create()
    Database-->>Backend: Referral Record
    Backend->>EmailService: sendReferralEmail()
    EmailService-->>Backend: SMTP Success/Failure
    Backend-->>Frontend: 201 Created (JSON)
    Frontend->>User: Display Success Message
    Frontend->>Frontend: Close Modal (after 2s)
```

---

## 5. Environment Configuration

### Frontend
- `VITE_BASE_URL`: The URL of the backend API (e.g., `http://localhost:3000`).

### Backend
- `DATABASE_URL`: MySQL connection string.
- `EMAIL_USER`: The Gmail address used to send emails.
- `GOOGLE_CLIENT_ID`: OAuth2 Client ID.
- `GOOGLE_CLIENT_SECRET`: OAuth2 Client Secret.
- `REFRESH_TOKEN`: OAuth2 Refresh Token for Gmail.
