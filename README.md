# DoctorOnCall — Online Doctor Appointment & Clinic Management Platform

**A full-stack web application where patients book visits, doctors manage schedules and prescriptions, and admins oversee clinic operations — all in one place.**

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features and Functionality](#features-and-functionality)
- [Technologies Used](#technologies-used)
- [Application Architecture](#application-architecture)
- [Setup and Installation Instructions](#setup-and-installation-instructions)
- [Instructions to Run the Application](#instructions-to-run-the-application)
- [Screenshots and Demonstration](#screenshots-and-demonstration)
- [AI Development Experience (Code0)](#ai-development-experience-code0)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

---

## Project Overview

**DoctorOnCall** is a clinic and appointment management platform designed to streamline healthcare scheduling and patient-doctor interactions:

- **Patients** can search and filter doctors by specialty, book available time slots, track appointment status using a unique **tracking ID**, and view prescriptions and invoices.
- **Doctors** can manage their profile and clinic details, configure available **time slots**, review upcoming appointments, write **prescriptions**, publish health blogs, and respond to patient reviews.
- **Admins** have system-wide visibility across doctors, patients, appointments, reviews, and transactions, including support for **read-only demo admin** accounts (`isDemo = true`) for safe showcases.

---

## Features and Functionality

| Role | Capabilities |
|------|--------------|
| **Visitors** | Browse Home, About, Services, Blogs, and Contact pages; search and filter doctors; book appointments. |
| **Patients** | Sign up / sign in, manage profile, save favourite doctors, view appointment history, download/print invoices and prescriptions, and **track appointments** by tracking ID. |
| **Doctors** | Sign up with email verification, view dashboard analytics, manage appointments and patient records, configure **DoctorTimeSlot** schedules, issue prescriptions, manage reviews, and publish blog posts. |
| **Admins** | Oversee platform statistics, manage appointments, doctors, patients, reviews, and transactions. Supports **Demo Admins** (`isDemo = true` in `Auth`) who can view all data while mutating API requests are blocked. |

**Additional Capabilities**
- **Email Notifications & Verification:** Account verification and password-reset flows powered by Nodemailer and Handlebars templates.
- **Media Management:** Profile, clinic, and blog image uploads integrated with Cloudinary.
- **Structured Logging & Validation:** Request validation with Zod and structured application logging with Winston.

---

## Technologies Used

| Layer | Technologies |
|-------|--------------|
| **Frontend** | React 18, Redux Toolkit, React Router v6, Ant Design, React Bootstrap, Axios, React Hook Form, Recharts, Ant Design Charts, React-to-Print, SweetAlert, React Hot Toast |
| **Backend** | Node.js (>= 20), Express, TypeScript, Zod, JSON Web Tokens (JWT), Bcrypt, Nodemailer, Handlebars, Winston |
| **Database & ORM** | PostgreSQL (hosted on [Supabase](https://supabase.com/)), Prisma ORM |
| **Media & Email** | Cloudinary, Gmail SMTP (App Password) |

---

## Application Architecture

DoctorOnCall follows a **modular three-tier client–server architecture**:

```mermaid
flowchart LR
    Client["React 18 + Redux Toolkit Frontend\n(Ant Design / React Router / Axios)"]
    API["Express + TypeScript REST API\n(/api/v1/* modular routes, Zod, JWT)"]
    Prisma["Prisma ORM"]
    DB[("PostgreSQL\n(Supabase)")]
    Ext["External Services\n(Cloudinary & Gmail SMTP)"]

    Client -->|"HTTPS / JSON + JWT"| API
    API --> Prisma
    Prisma --> DB
    API -->|"Image Upload / Email"| Ext
```

### Project Layout

```text
Doctor-Appointment/               # React frontend (run from root)
├── public/                       # Static assets
├── src/
│   ├── components/               # UI modules (Home, Doctor, Booking, TrackAppointment, Admin, Shared, etc.)
│   ├── redux/                    # Redux Toolkit store, slices, and API services
│   ├── service/                  # API client helpers
│   └── utils/                    # Frontend utilities
├── .env                          # Frontend environment config (REACT_APP_API_BASE_URL)
├── package.json                  # Frontend dependencies and scripts
└── api/                          # Express + TypeScript backend
    ├── prisma/
    │   └── schema.prisma         # Database models (Auth, Patient, Doctor, Appointments, DoctorTimeSlot, Prescription, Reviews, Blogs, Favourites)
    ├── src/
    │   ├── app/
    │   │   ├── modules/          # Feature modules (auth, appointment, doctor, doctorTimeSlot, patient, prescription, medicines, reviews, blog, contact, favourites)
    │   │   └── routes/           # Central /api/v1 route registration
    │   ├── config/               # Environment configuration
    │   ├── errors/               # Custom ApiError and global error handler
    │   ├── helpers/              # JWT, file upload, pagination, and email helpers
    │   ├── app.ts                # Express app setup and middleware
    │   └── server.ts             # Server entry point
    ├── .env.example              # Backend environment template
    └── package.json              # Backend dependencies and scripts
```

---

## Setup and Installation Instructions

### Prerequisites

1. **[Node.js](https://nodejs.org/)** (v20+ LTS recommended) with `npm`.
2. A **PostgreSQL** database (e.g., a free **[Supabase](https://supabase.com/)** project).
3. Optional (for full media and email features):
   - A **[Cloudinary](https://cloudinary.com/)** account for image uploads.
   - A **Google** account with a [Gmail App Password](https://support.google.com/accounts/answer/185833) for verification and notification emails.

### 1. Clone the Repository

```bash
git clone https://github.com/PREETOMKUMARSAHU/Doc_Appointment.git
cd Doc_Appointment
```

### 2. Provision PostgreSQL on Supabase

1. Sign in to [supabase.com](https://supabase.com/) and create a **New Project**.
2. Go to **Project Settings → Database → Connection string** and select **URI**.
3. Copy the PostgreSQL connection string and replace `[YOUR-PASSWORD]` with your database password (append `?sslmode=require` if required by your environment).

### 3. Configure and Install the Backend (`api/`)

```bash
cd api
cp .env.example .env
```

Update `api/.env` with your credentials:

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL / Supabase connection URI |
| `PORT` | Backend server port (e.g. `5050`) |
| `NODE_ENV` | `development` or `production` |
| `BACKEND_LOCAL_URL` | Local auth callback base URL (e.g. `http://localhost:5050/api/v1/auth/`) |
| `BACKEND_LIVE_URL` | Production auth callback base URL |
| `JWT_SCRET`, `JWT_EXPIRED_IN`, `JWT_REFRESH_SECRET`, `JWT_SCRET_SALT_ROUND` | JWT signing secrets, expiration (e.g. `30d`), and bcrypt salt rounds (`10`) |
| `CLOUND_NAME`, `API_KEY`, `API_SECRET` | Cloudinary credentials for image uploads |
| `EMAIL_PASS`, `GMAIL_APP_EMAIL`, `ADMIN_EMAIL` | Gmail App Password and sender/admin email addresses |

Install backend dependencies and push the Prisma schema to your database:

```bash
npm install
npx prisma generate
npx prisma db push
```

*(If you are using Prisma migration history instead of `db push`, run `npx prisma migrate dev`.)*

### 4. Configure and Install the Frontend (Root)

Return to the project root and create or update `.env`:

```bash
cd ..
```

Add the backend API origin to `.env`:

```env
REACT_APP_API_BASE_URL=http://localhost:5050
```

Install frontend dependencies:

```bash
npm install
```

---

## Instructions to Run the Application

1. **Start the Backend API** (from `api/`):

   ```bash
   cd api
   npm start
   ```

   This runs `ts-node-dev` and starts the API on `http://localhost:5050` (or the `PORT` defined in `api/.env`).

2. **Start the Frontend App** (in a new terminal, from the project root):

   ```bash
   npm start
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

3. **Admin Access Note:**
   - Patients and doctors register through the UI.
   - Admin accounts are created directly in the `Auth` database table with `role = 'admin'`.
   - Set `isDemo = true` on an admin row to enable a read-only demo admin account that can inspect dashboards without modifying database records.

---


## AI Development Experience (Code0)

During the development and refinement of **DoctorOnCall**, **Code0** was used as an AI coding assistant to accelerate full-stack implementation, navigate a multi-module TypeScript/React codebase, and maintain consistency between the database schema, REST API, and frontend UI. Instead of manually boilerplate-coding repetitive CRUD layers or hunting across files for state mismatches, Code0 helped inspect existing patterns, propose targeted edits, and verify configuration details quickly.

### Specific Tasks Where Code0 Was Used

1. **Database Modeling & Prisma Schema Alignment (`api/prisma/schema.prisma`)**
   - Used Code0 to review and extend relational models (`Auth`, `Patient`, `Doctor`, `Appointments`, `DoctorTimeSlot`, `Prescription`, `Reviews`, and `Favourites`) and ensure foreign keys, enums (`UserRole`, `Gender`), and fields like `isDemo` stayed aligned with backend services.

2. **Modular REST API & Validation Scaffolding (`api/src/app/modules/*`)**
   - Used Code0 to structure and update Express route handlers, service layers, Zod validation schemas, and centralized error handling (`api/src/app.ts` and `api/src/errors/apiError.ts`) across modules such as `appointment`, `doctorTimeSlot`, and `prescription`.

3. **Role-Based Authentication & Demo Admin Safeguards**
   - Used Code0 to trace JWT token generation, `bcrypt` password hashing, email verification flows, and read-only `isDemo` admin enforcement so demo accounts can safely browse admin dashboards without mutating production/demo data.

4. **Frontend–Backend Integration & State Management (`src/redux/` & `src/components/`)**
   - Used Code0 to connect React + Ant Design views (doctor search, appointment booking, tracking ID lookup, and dashboards) with Redux Toolkit API slices and verify environment variable wiring (`REACT_APP_API_BASE_URL`).

5. **Documentation & Developer Onboarding (`README.md`)**
   - Used Code0 to audit environment templates (`api/.env.example`), `package.json` scripts, and setup steps so the documentation accurately reflects the actual commands and configuration required to run the app.

---

## Troubleshooting

| Problem | What to Check |
|---------|---------------|
| **Frontend cannot reach API** | Verify `REACT_APP_API_BASE_URL` in root `.env` matches the running backend port (default `http://localhost:5050`) and restart `npm start`. |
| **Database connection failed** | Confirm `DATABASE_URL` in `api/.env` has the right password, `?sslmode=require` (if needed), and that the Supabase instance is active. |
| **Prisma client errors** | Run `npx prisma generate` followed by `npx prisma db push` inside `api/`. |
| **Email sending fails** | Ensure 2-Step Verification is enabled on your Google account and `EMAIL_PASS` is a valid Gmail App Password without spaces. |

---

## Contributing

1. Fork the repository and clone your fork.
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Test your changes locally (`npm start` in `api/` and `npm start` in root).
4. Commit your changes and open a Pull Request.
