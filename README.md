# Accredian Refer & Earn Landing Page

A modern, responsive landing page for the Accredian "Refer & Earn" program. Users can refer their friends to various courses and earn rewards. This project features a seamless referral submission flow with real-time validation and a backend integration for data persistence and email notifications.

## 🚀 Project Overview

The Refer & Earn application allows users to:
- View program benefits and rewards.
- Submit referrals via a user-friendly modal form.
- Track common referral statuses in a dynamic table.
- Receive instant feedback on referral submissions.

**🔗 Workflow Documentation**: For a detailed breakdown of the frontend, backend, and API processes, see the [Referral Workflow Guide](./REFERRAL_WORKFLOW.md).

## 🛠 Tech Stack

- **Framework**: [React 18](https://reactjs.org/)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Form Handling**: [react-hook-form](https://react-hook-form.com/)
- **Icons**: Custom SVG components

## 📂 Directory Structure

```text
src/
├── assets/             # Static assets like images and global SVGs
├── components/         # Reusable UI components
│   ├── Hero.tsx        # Main landing page layout and hero section
│   ├── ReferralModal.tsx # Form modal for submitting referrals
│   └── icons.tsx       # Custom SVG icon components
├── hooks/              # Custom React hooks
│   └── useReferralSubmit.ts # Logic for API submission and status handling
├── App.tsx             # Root component
├── main.tsx            # Application entry point
└── index.css           # Global styles and Tailwind directives
```

## 🔑 Key Components

### `Hero.tsx`
The primary page component that orchestrates the landing page layout. It includes:
- **Navigation Bar**: Sticky header with branding.
- **Hero Section**: Call-to-action that triggers the referral modal.
- **Benefits Section**: Visual cards explaining the rewards program.
- **Referral Table**: A mock tracking table with expandable rows.

### `ReferralModal.tsx`
A robust modal component containing the referral form.
- **Form Validation**: Uses `react-hook-form` to ensure all fields (names and emails) are valid before submission.
- **Dynamic Selection**: Allows users to choose from a list of available courses.
- **Submission Logic**: Integrated with `useReferralSubmit` hook for API communication.

## ⚙️ Setup & Installation

### Prerequisites
- [Node.js](https://nodejs.org/) (v16+ recommended)
- npm or yarn

### 1. Clone the repository
```bash
git clone https://github.com/synntx/Accredian-frontend-task.git
cd Accredian-frontend-task
```

### 2. Install dependencies
```bash
npm install
```

### 3. Environment Configuration
Create a `.env` file in the root directory and set the backend API URL:
```env
VITE_BASE_URL=http://localhost:3000
```
*(Refer to `.env.sample` for reference)*

### 4. Run Development Server
```bash
npm run dev
```
The application will be available at `http://localhost:5173`.

### 5. Build for Production
```bash
npm run build
```

## 📬 Contact
For any queries regarding this project, please reach out to the project maintainers.
