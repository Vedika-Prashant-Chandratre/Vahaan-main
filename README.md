# 🚌 VAAHAN – Institutional Campus Bus Facility & Fleet Tracking System

**VAAHAN** is a modern, real-time campus transit and institutional bus facility management platform designed to streamline transportation operations for **students, drivers, and transport administrators**.

The platform integrates live GPS tracking, digital bus passes, route management, online payments, real-time notifications, and emergency SOS monitoring into a unified transportation ecosystem.

---

## 🌟 Key Features

### 🎓 1. Student Portal

- **Student Registration & Transport Allocation:** Multi-step registration wizard with PRN validation, shift selection, official route selection, designated pickup stop allocation, and fee receipt upload.
- **Pass Expiry & Razorpay Renewal:** Real-time bus pass status tracking, validity expiry reminders, and ₹1.00 test-mode pass renewals powered by Razorpay and Supabase Edge Functions.
- **Live GPS Bus Tracking:** Interactive Leaflet / OpenStreetMap transit map displaying moving bus positions, road curvature interpolation, designated pickup stop highlights (★), current/next stop telemetry, and sequential Stop Progress Timeline.
- **Real-Time Notifications:** Push alerts for important transit events:
  - Driver Ready
  - Trip Started
  - Approaching Stop
  - Stop Reached
  - Trip Completed
  - Pass Expiry

### 🚌 2. Driver Portal

- **Route & Shift Trip Initialization:** Outbound (`TO_COLLEGE`) and inbound (`RETURNING_HOME`) trip dispatching with bus capacity checks and student manifest previews.
- **Dual Telemetry Modes:** Real-time hardware GPS streaming or realistic simulated demonstration runs along official road geometries.
- **Sequential Stop Check-In:** Ordered stop progression tracking while preserving circular routes and repeated junction stops, such as Dwarka Stop on CIDCO.
- **Driver SOS Emergency Beacon:** Instant emergency signal dispatch with:
  - Accidental-click confirmation.
  - Emergency reason classification.
  - Live device coordinates.
  - Real-time administrator acknowledgment.
  - Resolution feedback.

### 🛡️ 3. Admin Transport Control

- **Student Verification & Approvals:** Review student registrations, inspect fee receipts, verify PRNs, and grant transportation access.
- **Pass Expiry & Renewals Management:** Monitor active passes, identify expiring or expired students, and track digital payment logs.
- **Active Trips Live Fleet Map:** Multi-bus live monitoring across Morning and General shifts.
- **Official Routes & Stops:** Management of 5 official college routes with 1-based sequential stop ordering and pickup eligibility toggles.
- **Driver & Fleet Management:** Institutional driver credentials, license records, and bus fleet maintenance operations.

### 🚨 4. SOS Emergency Triage Dashboard

A dedicated emergency monitoring system for transport administrators.

- **High-Visibility Emergency Alerts:** Instantly identify active driver SOS signals.
- **One-Click Direct Phone Dialer:** Contact drivers directly using the `tel:` protocol.
- **Live Location Tracking:** View emergency coordinates through an interactive map location pin modal.
- **Emergency Acknowledgment:** Administrators can acknowledge incoming emergency signals.
- **Resolution Workflow:** Complete acknowledge/resolve audit workflow for emergency management.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| **Frontend** | React 19, TypeScript, Vite |
| **Styling & UI** | TailwindCSS v4, Motion, Lucide Icons |
| **Mapping & Geolocation** | Leaflet, OpenStreetMap |
| **Map Visualization** | Custom SVG Markers, Dynamic Road Curvature Interpolation |
| **Backend & Database** | Supabase, PostgreSQL |
| **Database Security** | Row Level Security (RLS) |
| **Real-Time Communication** | Supabase Realtime Subscriptions |
| **Database Operations** | Database Functions / RPCs |
| **Serverless Functions** | Deno, Supabase Edge Functions |
| **Payment Integration** | Razorpay Standard Checkout SDK |
| **Deployment** | Vercel |

---

## 🚀 Getting Started

Follow these instructions to set up and run VAAHAN locally.

### Prerequisites

Ensure you have the following installed:

- **Node.js** (v18 or later recommended)
- **npm, pnpm, or yarn**
- **Supabase Project Credentials**

### 1. Clone the Repository

```bash
git clone https://github.com/pra77a8/Vaahan.git

cd Vaahan
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Copy the environment template:

```bash
cp .env.example .env
```

Open the `.env` file and configure your Supabase credentials:

```env
VITE_SUPABASE_URL=https://<your-project-ref>.supabase.co
VITE_SUPABASE_ANON_KEY=<your-publishable-anon-key>
```

**Note:** Replace the placeholders with your actual Supabase project URL and publishable key.

### 4. Run the Development Server

```bash
npm run dev
```

Open your browser and navigate to:

```text
http://localhost:3000
```

### 5. Build for Production

```bash
npm run build
```

---

## ☁️ Deployment on Vercel

VAAHAN can be deployed using **Vercel**.

1. Push your project repository to GitHub.
2. Open the [Vercel Dashboard](https://vercel.com/dashboard).
3. Select **Add New Project**.
4. Import the **Vaahan** GitHub repository.
5. Configure the following environment variables:

| Variable | Description |
|---|---|
| `VITE_SUPABASE_URL` | Supabase Project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase Publishable / Anon Key |

6. Click **Deploy**.

Vercel will automatically build the project using Vite and apply the included `vercel.json` rewrite configuration.

---

## 🗄️ Database & Migrations

All PostgreSQL migrations and Supabase Edge Functions are organized inside the `supabase/` directory.

### Project Structure

```text
supabase/
│
├── migrations/
│   ├── 001_*.sql
│   ├── 002_*.sql
│   ├── ...
│   └── 025_*.sql
│
└── functions/
    ├── create-driver-account/
    ├── create-razorpay-order/
    └── verify-razorpay-payment/
```

### Database Migrations

The migration files contain:

- Complete PostgreSQL database schema.
- Official route and stop seed data.
- Row Level Security (RLS) policies.
- Database triggers.
- RPC functions.
- Supporting database operations.

### Supabase Edge Functions

The serverless functions handle:

- **Driver Account Creation:** `create-driver-account`
- **Razorpay Order Generation:** `create-razorpay-order`
- **Payment Signature Verification:** `verify-razorpay-payment`

These functions run on the **Deno runtime** using Supabase Edge Functions.

---

## 💳 Payment Integration

VAAHAN integrates **Razorpay Standard Checkout** for digital bus pass renewals.

The payment workflow uses:

1. Razorpay order generation through Supabase Edge Functions.
2. Razorpay Checkout SDK for payment processing.
3. Server-side payment signature verification.
4. Supabase database integration for payment records and pass management.

**Testing Note:** The ₹1.00 renewal amount mentioned in the project represents a test-mode payment configuration, not a production payment amount.

---

## 🗺️ Mapping & Fleet Tracking

The platform uses **Leaflet and OpenStreetMap** to provide an interactive transportation experience.

Key capabilities include:

- Real-time bus location visualization.
- Dynamic road curvature interpolation.
- Custom SVG bus markers.
- Official pickup stop highlighting.
- Current and upcoming stop telemetry.
- Sequential route progress tracking.
- Multi-bus fleet monitoring for administrators.

---

## 🔐 Security & Access Management

VAAHAN uses Supabase capabilities to support secure application operations:

- **PostgreSQL:** Centralized relational data management.
- **Row Level Security (RLS):** Database-level access policies.
- **Supabase Authentication & Database Functions:** Supporting role-based workflows.
- **Edge Functions:** Server-side payment processing and verification.

---

## 📄 License

**Educational Institutional License**

Developed for **K.K. Wagh Education Society & E-Yantra**.

---

## 👩‍💻 Project Repository

**GitHub:** https://github.com/pra77a8/Vaahan

**VAAHAN – Making Campus Transportation Smarter, Safer & More Connected.** 🚌
