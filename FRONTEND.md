# Frontend Architecture & Components

## 1. Project Overview

**Refer & Earn** is a single-page landing page application that allows users to refer friends to online courses and earn rewards. Built with **React 18.3**, **TypeScript**, **Vite 5.3**, and **Tailwind CSS 3.4**, the app features a hero section, benefits display, a referral tracking table, and a referral submission modal with form validation.

Key characteristics:

- **Single-page application (SPA)** — no client-side routing; one page composed of multiple sections
- **Component-driven** — small, focused components with clear responsibilities
- **API-connected** — communicates with a backend REST API to submit referrals via native `fetch`

---

## 2. Tech Stack

| Category | Technology | Version | Notes |
|---|---|---|---|
| **UI Library** | React | 18.3.1 | Component-based UI with hooks |
| **Language** | TypeScript | 5.2.2 | Strict mode enabled |
| **Build Tool** | Vite | 5.3.4 | Fast HMR, ESM-native bundler |
| **CSS Framework** | Tailwind CSS | 3.4.6 | Utility-first styling, no CSS modules |
| **Form Handling** | react-hook-form | 7.52.1 | Performant form validation |
| **Animations** | framer-motion | 11.3.7 | Installed but not actively used in current code |
| **Linting** | ESLint | 8.57.0 | With TypeScript and React Hooks plugins |
| **PostCSS** | postcss + autoprefixer | 8.4.39 / 10.4.19 | PostCSS pipeline for Tailwind |
| **Vite Plugin** | @vitejs/plugin-react | 4.3.1 | React Fast Refresh support |

---

## 3. Directory Structure

```
/
├── index.html                  — Vite HTML entry point, mounts #root div
├── package.json                — Dependencies and scripts
├── vite.config.ts              — Vite configuration (React plugin)
├── tailwind.config.js          — Tailwind content paths and theme
├── postcss.config.js           — PostCSS plugins (tailwindcss + autoprefixer)
├── tsconfig.json               — Root TypeScript config (project references)
├── tsconfig.app.json           — App TypeScript config (strict, ES2020, react-jsx)
├── tsconfig.node.json          — Node TypeScript config (for Vite config)
├── .eslintrc.cjs               — ESLint rules (TS + React Hooks recommended)
├── .env.sample                 — Environment variable template
├── public/
│   ├── refer.svg               — Hero section illustration
│   └── vite.svg                — Favicon
└── src/
    ├── main.tsx                — React entry point (ReactDOM.createRoot, StrictMode) — 10 lines
    ├── App.tsx                 — Root component, renders ReferAndEarnPage — 12 lines
    ├── index.css               — Tailwind directives + Inter font import — 13 lines
    ├── vite-env.d.ts           — Vite client type declarations
    ├── assets/
    │   └── react.svg           — React logo asset
    ├── components/
    │   ├── Hero.tsx            — Full page layout (header, hero, benefits, table, CTA, footer) — 235 lines
    │   ├── ReferralModal.tsx   — Modal form with validation and submission — 188 lines
    │   └── icons.tsx           — Custom SVG icon components — 194 lines
    └── hooks/
        └── useReferralSubmit.ts — Custom hook for API submission logic — 45 lines
```

---

## 4. Component Hierarchy & Details

```
main.tsx
└── <React.StrictMode>
    └── <App />                          (src/App.tsx)
        └── <div className="min-h-screen bg-gray-100">
            └── <ReferAndEarnPage />     (src/components/Hero.tsx)
                └── <ReferralModal />    (src/components/ReferralModal.tsx)
                    └── <FormField />    (inline sub-component)
```

### `ReferAndEarnPage` — `src/components/Hero.tsx` (235 lines)

The main page component that renders the entire application layout. It has no props and serves as the top-level page.

**State:**

| State | Type | Purpose |
|---|---|---|
| `isModalOpen` | `boolean` | Controls referral modal visibility |
| `isTableExpanded` | `boolean` | Controls whether all table rows are shown |

**Page Sections:**

| Section | Description |
|---|---|
| **Header** | Sticky top navigation with "Accredian" brand text (`text-blue-600`) and a "Sign In" button |
| **Hero** | Two-column grid — headline ("Let's Learn & Earn"), subtitle, and "Start Referring Now" CTA button; right column has the `refer.svg` illustration with a floating "New!" badge |
| **Benefits** | "Why Refer?" heading with 3 cards in a responsive grid |
| **Referral Table** | "Your Referrals" heading with a data table; initially shows 2 rows with a "Show More" toggle |
| **Call to Action** | Blue (`bg-blue-600`) banner with "Ready to Start Earning?" heading and "Get Started Now" button |
| **Footer** | Copyright notice and links (Privacy Policy, Terms of Service, Contact Us) |

**Benefits Cards:**

| Card | Icon Component | Color | Description |
|---|---|---|---|
| Earn Rewards | `BitcoinCircleIcon` | `text-yellow-400` | "Get up to $5,000 for successful referrals" |
| Help Friends | `UserMultiple02Icon` | `text-blue-500` | "Support your network in their learning journey" |
| Easy Process | `CheckmarkCircle01Icon` | `text-green-500` | "Simple steps to refer and track your earnings" |

**Referral Table (Hardcoded Sample Data):**

| Name | Course | Status | Reward |
|---|---|---|---|
| Harsh | Web Development | Enrolled | $100 |
| Raman | Data Science | Completed | $200 |
| Alisha | UX Design | In Progress | $150 |

**Status Badge Colors:**

| Status | Badge Style |
|---|---|
| Enrolled | `bg-blue-100 text-blue-800` |
| Completed | `bg-green-100 text-green-800` |
| In Progress | `bg-yellow-100 text-yellow-800` |

Both CTA buttons ("Start Referring Now" and "Get Started Now") trigger `handleOpenModal` to open the `ReferralModal`.

---

### `ReferralModal` — `src/components/ReferralModal.tsx` (188 lines)

A modal overlay component that renders a referral submission form with validation.

**Props:**

| Prop | Type | Description |
|---|---|---|
| `open` | `boolean` | Whether the modal is visible |
| `onClose` | `() => void` | Callback to close the modal |

**Behavior:**

- Returns `null` when `open` is `false` (no DOM rendered)
- Renders a full-screen overlay (`fixed inset-0`) with a centered white card
- Close button (top-right) uses `Cancel01Icon`
- Form managed by `react-hook-form` with `useForm<FormData>()`
- Submission delegated to the `useReferralSubmit` custom hook

**Form Fields:**

| Field | Label | Type | Validation |
|---|---|---|---|
| `referrerName` | Your Name | text input | Required |
| `referrerEmail` | Your Email | text input | Required + email pattern (`/\S+@\S+\.\S+/`) |
| `refereeName` | Friend's Name | text input | Required |
| `refereeEmail` | Friend's Email | text input | Required + email pattern (`/\S+@\S+\.\S+/`) |
| `course` | Course | `<select>` dropdown | Required |

**Available Courses:**

- Web Development
- Data Science
- UX Design
- Machine Learning
- Mobile App Development

**Submission States:**

| State | UI Behavior |
|---|---|
| Idle | "Submit Referral" button shown |
| Submitting | `Loading03Icon` spinner with "Submitting..." text; button disabled |
| Success | Green success message: "Referral submitted successfully!" — modal auto-closes after 2 seconds |
| Error | Red error message: "An error occurred. Please try again." |

**`FormField` Sub-component (inline):**

A reusable presentational component defined within `ReferralModal.tsx` for DRY form field rendering.

```typescript
interface FormFieldProps {
  id: keyof FormData;
  label: string;
  register: any;
  errors: any;
  validationRules: any;
}
```

Renders a `<label>`, `<input>` with `react-hook-form` registration, and conditional error message.

---

### Icon Components — `src/components/icons.tsx` (194 lines)

All icons are exported as named React components that accept `React.SVGProps<SVGSVGElement>`. They render inline SVGs with `currentColor` stroke and default dimensions of 20×20.

| Component | Usage |
|---|---|
| `ArrowDownDoubleIcon` | "Show More" button in the referral table |
| `BitcoinCircleIcon` | "Earn Rewards" benefit card icon |
| `UserMultiple02Icon` | "Help Friends" benefit card icon |
| `CheckmarkCircle01Icon` | "Easy Process" benefit card icon |
| `Cancel01Icon` | Modal close button (top-right corner) |
| `Loading03Icon` | Form submission spinner (animated with `animate-spin`) |

---

## 5. Custom Hooks

### `useReferralSubmit` — `src/hooks/useReferralSubmit.ts` (45 lines)

Encapsulates all referral submission logic, keeping the modal component focused on presentation.

**Parameters:**

| Parameter | Type | Purpose |
|---|---|---|
| `reset` | `() => void` | `react-hook-form` reset function to clear the form |
| `onClose` | `() => void` | Callback to close the modal |

**Returns:**

| Property | Type | Description |
|---|---|---|
| `submitReferral` | `(data: Referral) => Promise<void>` | Async function that POSTs referral data to the API |
| `isSubmitting` | `boolean` | Whether a submission is in progress |
| `submitStatus` | `"idle" \| "success" \| "error"` | Current submission result status |

**Referral Data Shape:**

```typescript
interface Referral {
  referrerName: string;
  referrerEmail: string;
  refereeName: string;
  refereeEmail: string;
  course: string;
}
```

**Flow:**

1. Sets `isSubmitting` to `true`
2. Sends `POST` request to `${VITE_BASE_URL}/api/referrals` with JSON body using native `fetch`
3. **On success:** Sets `submitStatus` to `"success"`, calls `reset()` to clear the form, then after a 2-second delay calls `onClose()` and resets status to `"idle"`
4. **On error:** Logs to console, sets `submitStatus` to `"error"`
5. Sets `isSubmitting` to `false` in the `finally` block (always runs)

---

## 6. State Management

The application uses **local React state only** — no global state management library (Redux, Zustand, Context, etc.).

| State | Location | Mechanism | Scope |
|---|---|---|---|
| Modal open/close | `Hero.tsx` | `useState<boolean>` | Page-level |
| Table expansion | `Hero.tsx` | `useState<boolean>` | Page-level |
| Form field values | `ReferralModal.tsx` | `react-hook-form` (`useForm`) | Modal-level |
| Form validation errors | `ReferralModal.tsx` | `react-hook-form` (`formState.errors`) | Modal-level |
| Submission loading | `useReferralSubmit.ts` | `useState<boolean>` | Hook-level |
| Submission status | `useReferralSubmit.ts` | `useState<"idle" \| "success" \| "error">` | Hook-level |

---

## 7. Styling Approach

- **Tailwind CSS utility classes exclusively** — no CSS modules, styled-components, or inline style objects
- **Global styles** defined in `src/index.css`:
  - Tailwind directives (`@tailwind base; @tailwind components; @tailwind utilities;`)
  - Inter font imported from Google Fonts
  - Base body styles (`font-family: "Inter"`, `background-color: #f5f5f5`)
- **Color scheme:**
  - Primary: `blue-600` / `blue-700` (buttons, links, brand)
  - Background gradient: `from-blue-50 to-white`
  - Status badges: green (Completed), yellow (In Progress), blue (Enrolled)
  - Text: `gray-900` (headings), `gray-600` (body), `gray-500` (muted)
  - Accents: `yellow-400` (rewards icon, "New!" badge), `green-500` / `green-600` (success, rewards)
- **Responsive design** using Tailwind breakpoints:
  - `sm:` — Small screens (e.g., `sm:text-6xl`, `sm:px-6`)
  - `md:` — Medium screens (e.g., `md:grid-cols-2`, `md:grid-cols-3`)
  - `lg:` — Large screens (e.g., `lg:px-8`)
- **Interactions:**
  - Hover effects: `hover:bg-blue-700`, `hover:shadow-xl`, `hover:-translate-y-1`, `hover:scale-105`
  - Transitions: `transition duration-300` applied throughout
  - Animations: `animate-bounce` on "New!" badge, `animate-spin` on loading spinner

---

## 8. Environment Variables

| Variable | Description | Example |
|---|---|---|
| `VITE_BASE_URL` | Backend API base URL | `http://localhost:3000` |

- Accessed via `import.meta.env.VITE_BASE_URL` (Vite convention)
- **Must** be prefixed with `VITE_` to be exposed to client-side code
- Template provided in `.env.sample`

---

## 9. Setup & Development Commands

### Prerequisites

- Node.js (compatible with ES2020+)
- npm

### Installation & Configuration

```bash
# Install dependencies
npm install

# Configure environment variables
cp .env.sample .env
# Edit .env and set VITE_BASE_URL to your backend URL (default: http://localhost:3000)
```

### Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start Vite development server with Hot Module Replacement (HMR) |
| `npm run build` | Run TypeScript compiler (`tsc -b`) then Vite production build → `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint on `.ts` and `.tsx` files with zero warnings policy |

---

## 10. Coding Conventions

### Naming

| Element | Convention | Examples |
|---|---|---|
| Components | PascalCase | `ReferralModal`, `ReferAndEarnPage`, `FormField` |
| Component files | PascalCase `.tsx` | `Hero.tsx`, `ReferralModal.tsx` |
| Hooks | `use` prefix, camelCase | `useReferralSubmit` |
| Hook files | camelCase `.ts` | `useReferralSubmit.ts` |
| Icon components | PascalCase with `Icon` suffix | `Cancel01Icon`, `Loading03Icon`, `BitcoinCircleIcon` |
| Props interfaces | Descriptive with `Props` suffix | `ReferralModalProps`, `FormFieldProps` |

### TypeScript

- **Strict mode** enabled (`strict: true` in `tsconfig.app.json`)
- Components typed as `React.FC` or `React.FC<Props>`
- Form data typed via explicit `interface FormData`
- Icon components accept `React.SVGProps<SVGSVGElement>`
- ES2020 target with ESNext modules and bundler module resolution

### Component Patterns

- **Page-level component** (`Hero.tsx`) acts as a layout, managing top-level state and composing sections
- **Modal component** (`ReferralModal.tsx`) is self-contained with its own form logic
- **Inline sub-components** (e.g., `FormField`) defined in the same file for co-located, DRY rendering
- **Custom hooks** extract complex async/stateful logic out of components
- **Named exports** for hooks and icons; **default exports** for page/modal components

### API Communication

- Uses the **native `fetch` API** (no axios or other HTTP libraries)
- JSON request body with `Content-Type: application/json` header
- Single endpoint: `POST ${VITE_BASE_URL}/api/referrals`
- Error handling: non-OK responses throw, caught in try/catch with status state updates
