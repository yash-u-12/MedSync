# 🏥 MedSync AI — Complete Project Documentation
### HackNovate 2025 | Tech Champions

> **Read this file from top to bottom to understand every aspect of MedSync: what it is, how it was built, every API, every feature, every technology, and every design decision — explained in full detail.**

---

## 📋 Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Solution & Core Features Summary](#3-solution--core-features-summary)
4. [Tech Stack — Full Details](#4-tech-stack--full-details)
5. [Project Architecture](#5-project-architecture)
6. [Directory Structure — Every File Explained](#6-directory-structure--every-file-explained)
7. [Database — Schema, Models & Relationships](#7-database--schema-models--relationships)
8. [Authentication System — Clerk](#8-authentication-system--clerk)
9. [User Roles & Role-Based Access](#9-user-roles--role-based-access)
10. [Onboarding Flow](#10-onboarding-flow)
11. [Doctor Verification System](#11-doctor-verification-system)
12. [Credit & Wallet System](#12-credit--wallet-system)
13. [Payments — Stripe Integration](#13-payments--stripe-integration)
14. [Appointment Booking System](#14-appointment-booking-system)
15. [Video Call — Vonage WebRTC](#15-video-call--vonage-webrtc)
16. [AI Medical Assistant — RAG Pipeline](#16-ai-medical-assistant--rag-pipeline)
17. [QR Health Card System — Full Breakdown](#17-qr-health-card-system--full-breakdown)
18. [Emergency Access Paths](#18-emergency-access-paths)
19. [Temporary Access Token System](#19-temporary-access-token-system)
20. [Prescription System](#20-prescription-system)
21. [Admin Panel](#21-admin-panel)
22. [Doctor Earnings & Payout System](#22-doctor-earnings--payout-system)
23. [API Routes — Every Endpoint Explained](#23-api-routes--every-endpoint-explained)
24. [Server Actions — Business Logic Layer](#24-server-actions--business-logic-layer)
25. [Form Validation & Safety Guards](#25-form-validation--safety-guards)
26. [Full Project Flow — End-to-End Walkthrough](#26-full-project-flow--end-to-end-walkthrough)
27. [Environment Variables Reference](#27-environment-variables-reference)
28. [Deployment Guide](#28-deployment-guide)

---

## 1. Project Overview

**MedSync AI** is a full-stack, production-grade **telemedicine platform** and **emergency health access system** built for HackNovate 2025. It connects patients with verified doctors through a suite of tools:

- Secure video consultations powered by Vonage WebRTC
- AI-powered medical chatbot using Google Gemini + Pinecone RAG
- A digital QR Health Card for emergency medical data access
- Stripe-based credit wallet for seamless payments
- Role-based dashboards for Patients, Doctors, and Admins

**Project name:** `doctor-appointment` (internal), **MedSync AI** (public branding)  
**Framework:** Next.js 15 (App Router)  
**Language:** JavaScript / TypeScript  
**Database:** NeonDB (PostgreSQL, Serverless) via Prisma ORM  
**Hosted on:** Vercel (serverless deployment)

---

## 2. Problem Statement

Modern healthcare access suffers from three major pain points:

1. **Accessibility**: Patients in remote or underserved areas cannot easily reach qualified doctors.
2. **Emergency Information Gap**: In emergencies, first responders often don't know a patient's blood group, allergies, or emergency contact — wasting precious minutes.
3. **Fragmented Healthcare Journey**: Medical history, prescriptions, appointments, and consultations are scattered across multiple systems with no unified view.

---

## 3. Solution & Core Features Summary

MedSync AI solves all three problems with a unified platform:

| Feature | Description |
|---|---|
| 🎥 **Video Consultations** | Patients book and attend live video appointments with verified doctors |
| 🤖 **AI Medical Assistant** | RAG-powered chatbot that analyzes symptoms using real medical knowledge |
| 🪪 **Digital QR Health Card** | A scannable QR code that gives emergency responders instant access to critical data |
| 💳 **Credit Wallet + Stripe** | Buy consultation credits via Stripe; spend them to book appointments |
| 👨‍⚕️ **Doctor Verification** | Admin reviews and approves/rejects doctors before they can receive patients |
| 📋 **Live Prescription Sync** | Doctors type prescriptions during video calls; patients see them update in real-time |
| 📁 **Access Control Logs** | Patients see who viewed their QR health data and when |
| ⏱️ **Temporary Access Tokens** | 15-minute time-limited medical record access for non-doctor requesters |

---

## 4. Tech Stack — Full Details

### 4.1 Core Framework

**Next.js 15** (with Turbopack dev server)
- **Why**: Industry-leading React framework combining server-side rendering, API routes, and client interactivity in one codebase. The App Router enables powerful layout nesting and co-location of server actions with UI files.
- **How used**: All pages use the App Router (`app/` directory). Server Actions (`"use server"` directive) replace traditional REST API calls for form submissions and database writes. Pages that need dynamic data use `export const dynamic = "force-dynamic"` to bypass caching.

**React 19** — Used for all UI components, hooks, and state management.

**TailwindCSS 4** — Utility-first CSS. All styling uses Tailwind classes. Theme colors center on an emerald green palette to reflect the healthcare/medical branding.

**Radix UI (via shadcn/ui)** — Headless, accessible component primitives. Used for: Button, Card, Dialog, AlertDialog, Label, Select, Separator, Slider, Tabs.

---

### 4.2 Authentication — Clerk

**Package**: `@clerk/nextjs` v6.32.0

**What Clerk does:**
- Handles user sign-up, sign-in, OAuth, password reset, and session management
- Provides `clerkUserId` (a unique string per user) that MedSync uses as the bridge between Clerk and the database
- Exposes `auth()` server-side and `useAuth()` client-side hooks

**How it's integrated:**
- `middleware.js` uses `clerkMiddleware()` to protect all authenticated routes
- `lib/checkUser.js` syncs Clerk sessions into the Prisma database — on first login, a new User record is created with default 5000 credits
- Protected routes: `/doctors`, `/onboarding`, `/doctor`, `/admin`, `/video-call`, `/appointments`

---

### 4.3 Database — NeonDB + Prisma

**NeonDB**: A serverless PostgreSQL provider. Connection string uses the pooled Neon connection endpoint with SSL.

**Prisma ORM** (`@prisma/client` v6.7.0):
- Prisma provides type-safe database access
- Schema defined in `prisma/schema.prisma`
- `lib/prisma.js` exports a singleton Prisma client (prevents hot-reload connection leaks)
- Migrations managed via `prisma migrate deploy` / `prisma migrate dev`

**Why NeonDB (not Supabase):**  
NeonDB is a modern serverless PostgreSQL with automatic scaling, branching, and zero cold-start latency — ideal for Vercel deployments. The `.env` contains a Neon connection string.

---

### 4.4 Video Calls — Vonage Video API (OpenTok)

**Packages**: `@vonage/server-sdk`, `@vonage/auth`, `@vonage/video`, `opentok`

**What Vonage is:**  
Vonage (formerly TokBox/OpenTok) is a WebRTC cloud video platform. It manages the entire WebRTC infrastructure — STUN/TURN servers, media routing, session management — so MedSync doesn't need to set up its own video infrastructure.

**How it works in MedSync:**
1. When a patient books an appointment, the server calls `vonage.video.createSession({ mediaMode: "routed" })` to create a Vonage **Session ID**. This Session ID is stored in the `Appointment.videoSessionId` database field.
2. When both doctor and patient enter the video call page, the server generates a **Client Token** via `vonage.video.generateClientToken(sessionId, { role: "publisher", expireTime, data })`. The token embeds the user's name, role, and user ID as JSON connection data.
3. The client loads the Vonage JavaScript SDK from CDN (`opentok.js`), then calls `OT.initSession(appId, sessionId)` and `session.connect(token)` to join the video room.
4. Each participant publishes their video stream, and the SDK handles subscribing to the other participant's stream automatically.

**Why routed mode**: In "routed" mode, video streams go through Vonage's cloud servers (as opposed to "relayed" peer-to-peer). This improves reliability behind firewalls and NATs.

---

### 4.5 AI Medical Assistant — Google Gemini + Pinecone + Embeddings

**Packages**: `@google/generative-ai`, `@pinecone-database/pinecone`, `@xenova/transformers`

**Google Gemini API** (`gemini-2.0-flash`):
- The main large language model (LLM) that generates responses to patient symptom queries
- Called via `GoogleGenerativeAI` SDK with a carefully crafted system prompt
- Supports multi-model fallback: if `OPENAI_API_KEY` is set → uses GPT-4o-mini; if `GROQ_API_KEY` is set → uses Llama 3.3 70B (via Groq); if `OPENROUTER_API_KEY` is set → uses Llama 3 8B; otherwise → Gemini

**Pinecone Vector Database** (`@pinecone-database/pinecone` v6.1.2):
- A managed vector database storing medical knowledge as embeddings
- Index name: `medical-chatbot`
- Used for Retrieval-Augmented Generation (RAG): given a patient's question, we find the most similar medical reference texts from Pinecone and inject them as context into the AI prompt

**Custom Embedding Service** (`lib/embeddings.js`):
- Connects to a Hugging Face Space: `https://Sadiya025-MedSync-AI-Embedding.hf.space/embed`
- Sends the user's message text via POST and receives a vector embedding (array of floats)
- This embedding is then used to query Pinecone for the top-3 most relevant medical documents

**Why RAG instead of plain LLM:**  
Plain LLMs hallucinate on medical questions and lack specialized, real-time knowledge. RAG grounds the AI responses in actual indexed medical reference data, making it far more accurate and trustworthy.

---

### 4.6 Payments — Stripe

**Package**: `stripe` v18.5.0

**What Stripe does:**
- Handles credit card payments for purchasing MedSync consultation credits
- Currency: INR (Indian Rupees)
- Product: "X MedSync AI Credits" where X is the credit amount

**How payments work:**
1. Patient clicks "Buy Credits" on the pricing page
2. `lib/stripe.ts` creates a Stripe Checkout Session with `line_items` specifying the credit amount and price
3. Patient is redirected to Stripe's hosted checkout page
4. After successful payment, Stripe sends a webhook to `/api/webhook/stripe`
5. The webhook handler verifies the Stripe signature, extracts `client_reference_id` (the Clerk userId) and `metadata.credits`, and increments the patient's `credits` balance in the database

**Why credits, not direct payment:**  
Credits create a wallet abstraction that lets patients pre-purchase consultation bundles without paying per appointment in real-time. It also simplifies doctor payouts since doctors accumulate credits that are later converted to real money.

---

### 4.7 QR Code Generation

**Package**: `qrcode` v1.5.4 (server-side), `html5-qrcode` v2.3.8 (client-side scanner)

- **`qrcode`**: Node.js library. Used in `lib/qr.js` to generate QR code images as Base64 Data URLs. The QR code encodes a URL: `{APP_URL}/qr-access/{token}`
- **`html5-qrcode`**: Browser library. Used in the `/qr-access` scanner page to access the device camera and decode QR codes in real-time using `Html5QrcodeScanner`

---

### 4.8 File Storage — Base64 in Database

MedSync stores uploaded prescription files (PDF/images) as Base64 Data URLs directly in the PostgreSQL `prescriptionUrl` column.

**Why not a dedicated storage service?**  
Vercel's serverless functions have a read-only filesystem. Using Base64 storage in the database eliminates any dependency on a separate file storage service (like S3 or Supabase Storage), keeping the architecture simpler and reducing cold-start overhead.

---

### 4.9 Form Validation — Zod + React Hook Form + bad-words

**Packages**: `zod` v3.24.4, `react-hook-form` v7.56.3, `@hookform/resolvers` v5.0.1, `bad-words` v4.0.0

- **Zod**: TypeScript-first schema validation. Defines `patientFormSchema` and `doctorFormSchema` in `lib/schema.js`
- **React Hook Form**: Manages form state and integrates with Zod via `zodResolver`
- **bad-words**: Profanity filter applied to all text inputs (specialty, description, address, medical history, etc.) to prevent inappropriate content

---

### 4.10 UI & UX Libraries

| Library | Purpose |
|---|---|
| `lucide-react` | Icon library (500+ clean SVG icons) |
| `sonner` | Toast notification system |
| `date-fns` | Date manipulation (time slot generation, formatting) |
| `next-themes` | Dark/light mode theming |
| `react-spinners` | Loading spinners |
| `clsx` + `tailwind-merge` | Conditional and conflict-free CSS class merging |
| `class-variance-authority` | Creating type-safe component variants |

---

## 5. Project Architecture

```
User Browser
     │
     ▼
┌─────────────────────────────────────────┐
│         Next.js 15 (Vercel Serverless)   │
│                                          │
│  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │  Pages   │  │  API     │  │ Server │ │
│  │ (RSC/CSR)│  │  Routes  │  │Actions │ │
│  └────┬─────┘  └────┬─────┘  └───┬────┘ │
└───────┼─────────────┼────────────┼───────┘
        │             │            │
        ▼             ▼            ▼
  ┌─────────┐   ┌──────────┐  ┌─────────┐
  │  Clerk  │   │  Stripe  │  │  Prisma │
  │  Auth   │   │ Webhook  │  │   ORM   │
  └─────────┘   └──────────┘  └────┬────┘
                                    │
                              ┌─────▼─────┐
                              │  NeonDB   │
                              │(PostgreSQL)│
                              └───────────┘

External Services:
┌──────────┐  ┌──────────┐  ┌──────────┐
│  Vonage  │  │  Gemini  │  │ Pinecone │
│  Video   │  │    AI    │  │ Vector DB│
│   API    │  │   API    │  │          │
└──────────┘  └──────────┘  └──────────┘
```

---

## 6. Directory Structure — Every File Explained

```
Tech-Champions-HackNovate-2025-main/
│
├── .env                          # All secret keys and API credentials
├── middleware.js                 # Clerk auth guard for protected routes
├── next.config.mjs               # Next.js configuration
├── package.json                  # Dependencies and npm scripts
├── jsconfig.json                 # Path aliases (@/ = project root)
├── components.json               # shadcn/ui configuration
│
├── prisma/
│   ├── schema.prisma             # Database schema (all models, enums, relations)
│   └── migrations/               # SQL migration history files
│
├── lib/                          # Shared utility libraries
│   ├── checkUser.js              # Syncs Clerk session → Prisma DB user record
│   ├── data.js                   # Static content (features list, testimonials, benefits)
│   ├── embeddings.js             # Connects to HuggingFace embedding API
│   ├── pinecone.js               # Pinecone client singleton + vector query helper
│   ├── prisma.js                 # Prisma client singleton (prevents hot-reload leaks)
│   ├── qr.js                     # Token generator + QR code image creator
│   ├── schema.js                 # Zod validation schemas for all forms
│   ├── specialities.js           # List of medical specialties
│   ├── stripe.ts                 # Stripe client + createCheckoutSession function
│   └── utils.js                  # cn() utility for merging Tailwind classes
│
├── actions/                      # Next.js Server Actions (backend business logic)
│   ├── admin.js                  # Admin: doctor verification, payout approval
│   ├── appointments.js           # Book, cancel, video tokens, available slots
│   ├── credits.js                # Atomic credit deduction/addition transactions
│   ├── doctor.js                 # Doctor: profile update, availability, notes
│   ├── doctors-listing.js        # Fetch verified doctors list
│   ├── onboarding.js             # Role assignment: patient/doctor data save
│   ├── patient.js                # Patient profile update actions
│   └── payout.js                 # Doctor payout requests and earnings
│
├── app/
│   ├── layout.js                 # Root layout (Clerk provider, theme provider)
│   ├── page.js                   # Landing / Home page (Hero, Features, Testimonials)
│   ├── globals.css               # Global Tailwind styles, custom CSS variables
│   ├── favicon.ico
│   │
│   ├── (auth)/                   # Clerk authentication pages (sign-in, sign-up)
│   │
│   ├── (main)/                   # All authenticated app pages
│   │   ├── layout.jsx            # Shared layout with Header for all main pages
│   │   ├── admin/                # Admin panel: doctor management, payouts
│   │   ├── ai-assistant/         # AI chatbot UI (chat history, current chat)
│   │   │   ├── page.jsx          # Lists all past chat sessions
│   │   │   ├── chat/             # Start a new chat session
│   │   │   └── [chatId]/         # View/continue a specific chat session
│   │   ├── appointments/         # Patient's appointment list
│   │   ├── doctor/               # Doctor portal (availability, patients, earnings)
│   │   │   └── verification/     # Doctor profile + credential submission form
│   │   ├── doctors/              # Browse all verified doctors
│   │   │   └── [specialty]/[id]/ # Individual doctor profile & booking form
│   │   ├── health-card/          # Digital QR Health Card dashboard
│   │   ├── onboarding/           # Role selection + profile completion forms
│   │   ├── pricing/              # Buy credits page (Stripe checkout trigger)
│   │   ├── qr-access/            # QR code camera scanner interface
│   │   │   └── [token]/          # Post-scan landing page (show patient data)
│   │   ├── temp-records/         # Temporary access viewer
│   │   │   └── [accessToken]/    # View patient records via time-limited token
│   │   └── video-call/           # Video consultation interface
│   │       ├── page.jsx          # Server: validates appointment, fetches token
│   │       └── video-call-ui.jsx # Client: Vonage WebRTC UI + Prescription panel
│   │
│   └── api/                      # HTTP API Route Handlers
│       ├── access-logs/          # GET: fetch patient's access history logs
│       ├── access-request/       # GET: list requests | POST: approve/reject
│       ├── chat/                 # POST: RAG AI chat (Gemini + Pinecone)
│       │   ├── [chatId]/         # GET: fetch specific chat messages
│       │   ├── deduct-credits/   # POST: deduct credits per chat message
│       │   ├── history/          # GET: all chat sessions for user
│       │   └── messages/         # GET: all messages in a chat
│       ├── patient/              # Patient-specific API routes
│       │   └── my-qr/            # GET+POST: fetch/update QR token and settings
│       ├── qr/                   # QR scan handler
│       │   ├── [token]/          # GET: doctor scan — full record retrieval
│       │   └── emergency/        # GET: public emergency bypass info
│       ├── temp-access/          # GET: validate and return temp access records
│       ├── upload/               # POST: prescription file upload (→ Base64 DB)
│       ├── user/                 # GET: fetch current logged-in user
│       └── webhook/
│           └── stripe/           # POST: Stripe payment webhook handler
│
├── components/                   # Reusable React components
│   ├── ui/                       # shadcn/ui primitives (Button, Card, etc.)
│   ├── ai-chat.jsx               # Full chat window component
│   ├── appointment-card.jsx      # Appointment display card
│   ├── header.jsx                # Server-rendered navigation header
│   ├── header-client.jsx         # Client-side part of header (auth state)
│   ├── page-header.jsx           # Reusable page title banner
│   ├── PatientQRCard.jsx         # Printable patient QR health ID card
│   └── theme-provider.jsx        # next-themes dark/light mode wrapper
│
└── hooks/                        # Custom React hooks
```

---

## 7. Database — Schema, Models & Relationships

**Database provider**: PostgreSQL (NeonDB)  
**ORM**: Prisma Client v6.7.0

### 7.1 User Model

The single most important model. It stores **both patient and doctor data** in one unified table, differentiated by `role`.

```
User {
  id                String    (UUID, primary key)
  clerkUserId       String    (unique — Clerk's user ID)
  email             String    (unique)
  name              String?
  imageUrl          String?
  role              UserRole  (UNASSIGNED | PATIENT | DOCTOR | ADMIN)
  credits           Int       (default: 5000)
  
  // Patient fields
  age               Int?
  gender            String?
  address           String?
  allergies         String?
  food_habit        FoodHabit? (VEG | NON_VEG | BOTH)
  bp_sys            Int?       (systolic blood pressure)
  bp_dia            Int?       (diastolic blood pressure)
  sugar_fasting     Decimal?   (fasting blood sugar, mg/dL)
  sugar_pp          Decimal?   (post-prandial blood sugar)
  surgery           String?
  transfusion       String?
  accident          String?
  medical_history   String?
  
  // Emergency / QR fields
  bloodGroup          String?
  emergencyContact    String?
  qrToken             String?   (unique — 64-char hex token)
  emergencyAccessEnabled Boolean (default: true)
  
  // Doctor fields
  specialty           String?
  experience          Int?
  credentialUrl       String?
  description         String?
  verificationStatus  VerificationStatus? (PENDING | VERIFIED | REJECTED)
  
  // Relations
  patientAppointments  Appointment[]  (as patient)
  doctorAppointments   Appointment[]  (as doctor)
  availabilities       Availability[]
  transactions         CreditTransaction[]
  payouts              Payout[]
  chats                Chat[]
  patientRequests      AccessRequest[]
  patientTempAccess    TemporaryAccess[]
  patientAccessLogs    AccessLog[]
}
```

### 7.2 Appointment Model

```
Appointment {
  id                  String    (UUID)
  patientId           String    (→ User)
  doctorId            String    (→ User)
  startTime           DateTime
  endTime             DateTime
  status              AppointmentStatus (SCHEDULED | COMPLETED | CANCELLED)
  notes               String?   (doctor's prescription/notes)
  patientDescription  String?   (patient's symptom description)
  videoSessionId      String?   (Vonage session ID — unique)
  videoSessionToken   String?   (last generated Vonage token)
  prescriptionUrl     String?   (Base64 data URL of uploaded prescription file)
}
```

### 7.3 Availability Model

```
Availability {
  id         String     (UUID)
  doctorId   String     (→ User)
  startTime  DateTime   (availability window start)
  endTime    DateTime   (availability window end)
  status     SlotStatus (AVAILABLE | BOOKED | BLOCKED)
}
```

The slot generation algorithm reads this window and auto-generates 30-minute booking slots within it, excluding already-booked times.

### 7.4 CreditTransaction Model

Every credit change (purchase, deduction, refund) is recorded:

```
CreditTransaction {
  id        String          (UUID)
  userId    String          (→ User)
  amount    Int             (positive = credit, negative = debit)
  type      TransactionType (CREDIT_PURCHASE | APPOINTMENT_ADDITION |
                             APPOINTMENT_DEDUCTION | ADMIN_ADJUSTMENT)
  createdAt DateTime
}
```

### 7.5 Payout Model

```
Payout {
  id          String       (UUID)
  doctorId    String       (→ User)
  amount      Float        (total face value)
  credits     Int          (credits being cashed out)
  platformFee Float        (10% platform cut)
  netAmount   Float        (90% to doctor)
  paypalEmail String       (doctor's PayPal email)
  status      PayoutStatus (PROCESSING | PROCESSED)
  processedAt DateTime?
  processedBy String?      (admin user ID)
}
```

### 7.6 Chat & Message Models

```
Chat {
  id        String    (UUID)
  userId    String    (→ User)
  title     String    (first 30 chars of first message)
  messages  Message[]
}

Message {
  id        String  (UUID)
  chatId    String  (→ Chat)
  role      Role    (USER | ASSISTANT)
  content   String  (full text)
}
```

### 7.7 QR Access Control Models

Three models form the complete QR access control system:

```
AccessRequest {
  id             String  (UUID)
  patientId      String  (→ User)
  requesterName  String
  requesterPhone String
  requesterType  String  ("DOCTOR" | "FAMILY" | "OTHER")
  reason         String
  status         String  ("PENDING" | "APPROVED" | "REJECTED")
}

TemporaryAccess {
  id             String   (UUID)
  accessToken    String   (unique — crypto random token)
  patientId      String   (→ User)
  requesterName  String?
  requesterPhone String?
  expiresAt      DateTime (15 minutes from creation)
}

AccessLog {
  id            String   (UUID)
  patientId     String   (→ User)
  accessorName  String
  accessorRole  String   ("DOCTOR" | "EXTERNAL")
  accessType    String   ("DIRECT_DOCTOR_ACCESS" | "PATIENT_APPROVED_ACCESS")
  timestamp     DateTime
}
```

---

## 8. Authentication System — Clerk

### How Clerk is integrated:

**1. Root Layout** (`app/layout.js`):
```
ClerkProvider wraps the entire app
  └── ThemeProvider (dark/light mode)
       └── {children} (all pages)
```

**2. Middleware** (`middleware.js`):
- Uses `clerkMiddleware()` from `@clerk/nextjs/server`
- Defines protected routes using `createRouteMatcher`
- Unauthenticated access to protected routes → automatic redirect to Clerk sign-in page
- Protected routes: `/doctors/**`, `/onboarding/**`, `/doctor/**`, `/admin/**`, `/video-call/**`, `/appointments/**`

**3. User Sync** (`lib/checkUser.js`):
- Called at the top of protected server pages
- Calls `currentUser()` from Clerk to get the session
- Looks up the user in Prisma by `clerkUserId`
- If not found by clerkUserId, checks by email (for account linking)
- If still not found, creates a new User with `role: "UNASSIGNED"` and `credits: 5000`
- Returns the serialized user (converts Prisma Decimal types to plain numbers)

**4. Server Actions**: All server actions use `auth()` from `@clerk/nextjs/server` to get `userId`, then cross-reference with Prisma to get the full user object.

---

## 9. User Roles & Role-Based Access

MedSync has 4 roles defined in the `UserRole` enum:

| Role | Access |
|---|---|
| `UNASSIGNED` | New users who haven't chosen a role yet → redirected to `/onboarding` |
| `PATIENT` | Can browse doctors, book appointments, use AI assistant, view health card, join video calls |
| `DOCTOR` | Can set availability, view booked appointments, join video calls, write prescriptions, request payouts |
| `ADMIN` | Can verify/reject doctors, approve doctor payouts, view all transactions |

**Role enforcement in `app/page.js`:**
```javascript
if (user?.role === "DOCTOR") redirect("/doctor");
else if (user?.role === "ADMIN") redirect("/admin");
// Otherwise shows landing page (for patients and guests)
```

**Role enforcement in Server Actions:**  
Every action queries the database to confirm the user's role before allowing the operation:
```javascript
const doctor = await db.user.findUnique({
  where: { clerkUserId: userId, role: "DOCTOR" }
});
if (!doctor) throw new Error("Doctor Not Found");
```

---

## 10. Onboarding Flow

**Route**: `/onboarding`  
**Server Action**: `actions/onboarding.js` → `setUserRole(formData)`

### Patient Onboarding

When a new user selects "I'm a Patient", they fill a detailed medical profile:

| Field | Type | Required? |
|---|---|---|
| Age | Number (1–120) | ✅ |
| Gender | String | ✅ |
| Address | String (min 5 chars) | ✅ |
| Food Habit | Enum (VEG/NON_VEG/BOTH) | ✅ |
| Allergies | String | Optional |
| Systolic BP | Number (70–200) | Optional |
| Diastolic BP | Number (40–120) | Optional |
| Fasting Sugar | Decimal | Optional |
| Post-Prandial Sugar | Decimal | Optional |
| Surgery History | String | Optional |
| Blood Transfusion | String | Optional |
| Accident History | String | Optional |
| Medical History | String | Optional |
| Blood Group | String | Optional |
| Emergency Contact | String | Optional |

**What happens on submit:**
1. Zod validates all fields against `patientFormSchema`
2. `crypto.randomBytes(32).toString("hex")` generates a unique 64-character QR token
3. All data + the QR token saved to the User record in Prisma
4. User redirected to `/doctors`

### Doctor Onboarding

| Field | Type | Required? |
|---|---|---|
| Specialty | String | ✅ |
| Experience (years) | Number (1–70) | ✅ |
| Credential URL | Valid URL | ✅ |
| Description | String (20–1000 chars) | ✅ |

**What happens on submit:**
1. Validated against `doctorFormSchema`
2. Profanity filtered on specialty and description
3. Saved to User record with `verificationStatus: "VERIFIED"` (auto-verified in development)
4. User redirected to `/doctor` dashboard

---

## 11. Doctor Verification System

In production, doctors go through a manual admin review:

**Statuses**: `PENDING` → `VERIFIED` or `REJECTED`

**Flow:**
1. Doctor submits credentials during onboarding
2. Admin sees them in the Admin Panel under "Pending Doctors"
3. Admin clicks "Verify" → `updateDoctorStatus(formData)` sets `verificationStatus: "VERIFIED"`
4. Admin clicks "Reject" → status set to `"REJECTED"`
5. Admin can also suspend a verified doctor back to `"PENDING"` using `updateDoctorActiveStatus()`

**Only `VERIFIED` doctors appear in the doctors listing and can receive appointment bookings.**

---

## 12. Credit & Wallet System

Every user has a `credits` integer field in the database.

### Credit Economics:
- **New user**: 5000 credits (gifted on registration)
- **Book appointment**: −500 credits (deducted from patient)
- **Receive appointment**: +500 credits (added to doctor)
- **Cancel appointment**: +500 credits (refunded to patient), −500 credits (deducted from doctor)
- **Buy credits**: +X credits (X = purchased amount via Stripe)
- **Doctor payout**: −credits (removed when admin approves payout)

### Atomic Transactions:
Credit operations use Prisma `$transaction` to ensure atomicity. If anything fails (e.g., network error mid-operation), the entire transaction rolls back:

```javascript
await db.$transaction(async (tx) => {
  // Step 1: Record patient deduction
  await tx.creditTransaction.create({ data: { userId: patientId, amount: -500, type: "APPOINTMENT_DEDUCTION" } });
  
  // Step 2: Record doctor addition
  await tx.creditTransaction.create({ data: { userId: doctorId, amount: 500, type: "APPOINTMENT_ADDITION" } });
  
  // Step 3: Decrement patient balance
  await tx.user.update({ where: { id: patientId }, data: { credits: { decrement: 500 } } });
  
  // Step 4: Increment doctor balance
  await tx.user.update({ where: { id: doctorId }, data: { credits: { increment: 500 } } });
});
```

---

## 13. Payments — Stripe Integration

**File**: `lib/stripe.ts`  
**Webhook**: `app/api/webhook/stripe/route.js`

### Checkout Session Creation:

```javascript
export async function createCheckoutSession(credits: number) {
  const { userId } = await auth(); // Clerk auth
  
  const session = await stripe.checkout.sessions.create({
    payment_method_types: ["card"],
    line_items: [{
      price_data: {
        currency: "inr",
        product_data: { name: `${credits} MedSync AI Credits` },
        unit_amount: credits * 100, // credits = amount in INR paise
      },
      quantity: 1,
    }],
    customer_creation: "always",
    mode: "payment",
    success_url: `${appUrl}/doctors`,
    cancel_url: `${appUrl}/pricing`,
    client_reference_id: userId, // used in webhook to identify the buyer
    metadata: { credits },
  });
  
  return redirect(session.url!);
}
```

### Webhook Handler (`/api/webhook/stripe`):

1. Verifies Stripe signature using `STRIPE_WEBHOOK_SECRET`
2. Listens for `checkout.session.completed` event
3. Extracts `client_reference_id` (Clerk userId) and `metadata.credits`
4. Finds user in Prisma by `clerkUserId`
5. Increments `credits` balance
6. Creates a `CreditTransaction` record with type `CREDIT_PURCHASE`

---

## 14. Appointment Booking System

**Server Action**: `actions/appointments.js` → `bookAppointment(formData)`

### Booking Process (Step by Step):

1. **Auth check**: Verify the user is a logged-in PATIENT
2. **Credit check**: Patient must have ≥ 500 credits
3. **Doctor validation**: Doctor must exist with `role: "DOCTOR"` and `verificationStatus: "VERIFIED"`
4. **Overlap check**: Query for any existing `SCHEDULED` appointment in the requested time window
5. **Create Vonage Video Session**: Call `vonage.video.createSession({ mediaMode: "routed" })` — returns a `sessionId`
6. **Atomic credit transfer**: Run `deductCreditsForAppointment(patientId, doctorId)`
7. **Save appointment**: Create `Appointment` record with status `SCHEDULED` and the `videoSessionId`

### Available Slots Generation:

`getAvailableTimeSlots(doctorId)` generates available 30-minute slots for the next 4 days:

1. Fetches the doctor's `Availability` record (their working hours window)
2. For each of the next 4 days, maps the working hours window to that date
3. Fetches all `SCHEDULED` appointments for those days
4. Iterates in 30-minute increments through the window, skipping any time blocked by existing appointments
5. Returns slots as `{ startTime, endTime, formatted, day }` objects
6. For today, starts from the current time rounded up to the nearest 5 minutes

### Cancellation:

`cancelAppointment(formData)` — can be called by either the doctor or the patient:
- Updates appointment status to `CANCELLED`
- Runs atomic transaction: refunds 500 credits to patient, deducts 500 from doctor
- Revalidates the page cache

---

## 15. Video Call — Vonage WebRTC

**Files**: `app/(main)/video-call/page.jsx` (server), `app/(main)/video-call/video-call-ui.jsx` (client)

### How the Video Call Works — Step by Step:

**Server side (page.jsx):**
1. Reads `appointmentId` from URL search params
2. Calls `generateVideoToken(formData)` — this validates the user is a participant, checks the appointment is `SCHEDULED` and that the start time has passed, then calls `vonage.video.generateClientToken(sessionId, { role: "publisher", expireTime, data })`
3. Passes `sessionId`, `token`, and `appointmentId` as props to the client component

**Client side (video-call-ui.jsx):**
1. Loads the Vonage JavaScript SDK from CDN via Next.js `<Script>` tag
2. On SDK load, calls `handleScriptLoad()` → `initializeSession()`
3. `initializeSession()`:
   - Creates session: `window.OT.initSession(appId, sessionId)`
   - Registers event listeners: `streamCreated`, `streamDestroyed`, `sessionConnected`, `sessionDisconnected`
   - Connects: `session.connect(token, callback)`
   - On `sessionConnected`: initializes the publisher (camera + mic) and calls `session.publish(publisher)`
   - On `streamCreated`: subscribes to the other participant's stream and renders it in the `#subscriber` div
4. Real-time presence tracking: reads `connection.data` JSON to know if the joining user is a DOCTOR or PATIENT, updates the "Joined/Not Joined" UI indicators
5. Controls: toggle camera (`publisherRef.current.publishVideo()`), toggle mic (`publisherRef.current.publishAudio()`), end call (`session.disconnect()`)
6. On end call: if both participants joined, calls `endAppointmentCall(sessionId)` to mark the appointment as `COMPLETED`

### Prescription Panel (Live Sync):

**Doctor's view (right panel):**
- Shows Patient File: name, age, gender, food habit, symptom description, allergies, medical history, BP, sugar levels
- Text area to type prescription/notes
- "Save & Send Prescription" button → calls `addAppointmentNotes()` server action
- File upload area → sends to `/api/upload` → stores Base64 prescription in DB

**Patient's view (right panel):**
- Shows "Consulting Doctor" card with doctor's name and specialty
- Live prescription viewer: displays whatever the doctor has typed
- Auto-polls `getAppointmentParticipants()` every 5 seconds to refresh notes
- If doctor uploads a file prescription: patient gets a Download button

---

## 16. AI Medical Assistant — RAG Pipeline

**Route**: `/ai-assistant`  
**API**: `POST /api/chat`

### What is RAG (Retrieval-Augmented Generation)?

RAG is a technique where instead of relying purely on the AI model's training data, we first **retrieve** relevant documents from a knowledge base and **inject** them into the AI's prompt. This grounds responses in real, indexed facts.

### Full Pipeline (Every Step):

**Step 1 — User sends a message**
```
Patient types: "I have chest tightness and headache since morning"
```

**Step 2 — Generate an embedding**  
`lib/embeddings.js` sends the text to the Hugging Face Space API:
```
POST https://Sadiya025-MedSync-AI-Embedding.hf.space/embed
Body: { "text": "I have chest tightness and headache since morning" }
Response: { "embedding": [0.023, -0.145, 0.871, ...] }  // 384-dimensional vector
```

**Step 3 — Query Pinecone**  
`lib/pinecone.js` searches the `medical-chatbot` index:
```javascript
const hits = await index.query({
  vector: queryEmbedding,
  topK: 3,
  includeMetadata: true,
});
// Returns top 3 medically relevant documents
```

**Step 4 — Fetch patient vitals from DB**  
The API fetches the user's full health profile (age, gender, allergies, BP, sugar, medical history, food habit, etc.)

**Step 5 — Build the compound prompt**
```
You are a Smart and Compassionate Medical Assistant...
[Safety guardrail: if emergency symptoms detected → recommend booking appointment]
[Language instruction: English or Telugu based on user setting]

User Details: { name, age, gender, allergies, bp_sys, bp_dia, sugar_fasting, ... }

Context (from Pinecone):
Source 1: [medical article about chest tightness causes...]
Source 2: [medical article about headache types...]
Source 3: [medical article about cardiovascular symptoms...]

Conversation History: [previous messages]

User: I have chest tightness and headache since morning
Assistant: [model generates response]
```

**Step 6 — Call AI model**  
Priority order (uses whichever API key is set):
1. OpenAI GPT-4o-mini (if `OPENAI_API_KEY` set)
2. Groq Llama 3.3 70B (if `GROQ_API_KEY` set)  
3. OpenRouter Llama 3 8B (if `OPENROUTER_API_KEY` set)
4. Google Gemini 2.0 Flash (default fallback)

**Step 7 — Save to database**  
Both user message and AI response are saved as `Message` records in the `Chat` session.

**Step 8 — Return response**
```json
{ "answer": "I understand you're experiencing chest tightness and a headache. Before I suggest anything, could you tell me...", "chatId": "uuid..." }
```

### Safety Guardrail:

The system prompt includes a **critical safety instruction**: If the AI detects emergency symptoms (chest pain, difficulty breathing, high fever, signs of stroke), it MUST immediately recommend booking a real doctor appointment and explicitly state it cannot replace human medical advice.

### Multilingual Support:
The chat supports English and Telugu (`te-IN`). The language selection is sent with each request, and the system prompt instructs the model to respond entirely in the selected language, including using Telugu script (తెలుగు లిపి) when Telugu is chosen.

---

## 17. QR Health Card System — Full Breakdown

### What is it?

Every patient gets a unique, scannable QR code that acts as their **Digital Medical Health Card**. In an emergency, a doctor or first responder scans this code and immediately sees critical patient information.

### QR Token Generation:

During onboarding, `actions/onboarding.js` generates a token:
```javascript
const qrToken = crypto.randomBytes(32).toString("hex");
// Result: 64-character hex string e.g. "a1b2c3d4e5f6..."
```

This token is stored in `User.qrToken` with a unique constraint.

### QR Code Image Generation:

`lib/qr.js` converts the token into a QR code image:
```javascript
export async function createQRCode(token, baseUrl) {
  const qrUrl = `${baseUrl}/qr-access/${token}`;
  return await QRCode.toDataURL(qrUrl); // Returns Base64 PNG image
}
```

The QR code URL points to: `https://your-app.com/qr-access/a1b2c3d4...`

### Health Card Dashboard (`/health-card`):

The patient's Health Card dashboard has:
1. **QR Code Display**: Shows their QR image via `PatientQRCard.jsx` component (printable card format)
2. **Emergency Settings form**: Blood group, emergency contact number, emergency access toggle
3. **Access Requests tab**: Pending and past requests from external parties
4. **Access History tab**: Timeline of all QR scans/accesses

The dashboard **auto-polls every 7 seconds** to show real-time incoming access requests.

---

## 18. Emergency Access Paths

When someone scans the patient's QR code, they land on `/qr-access/[token]`. The system then determines which access path to follow:

### Path A: Verified Doctor — Immediate Full Access

**API**: `GET /api/qr/[token]`

1. Checks if the scanning user is authenticated with Clerk
2. Queries their role from the database: must be `role: "DOCTOR"` and `verificationStatus: "VERIFIED"`
3. Fetches the patient's complete medical record
4. Creates an `AccessLog` record: `{ accessorName: doctorName, accessorRole: "DOCTOR", accessType: "DIRECT_DOCTOR_ACCESS" }`
5. Returns full patient data: name, age, gender, allergies, blood group, medical history, BP, sugar, emergency contact, surgeries, past appointments

### Path B: Public/Emergency Scan — Minimal Life-Saving Info

**API**: `GET /api/qr/emergency/[token]`

1. No authentication required
2. Checks `patient.emergencyAccessEnabled === true`
3. Returns **only** critical fields:
   - Patient name and age
   - Blood group
   - Allergies
   - Emergency contact name and phone
4. Logs an `AccessLog` with `accessType: "EMERGENCY_ACCESS"`

This allows anyone (paramedic, bystander, family member) to get life-saving information without needing an account.

### Path C: External Request → Temporary Access Token

For non-doctors who need full records:

1. Requester fills a form: name, phone, reason for access
2. `POST /api/access-request` creates a `PENDING` `AccessRequest` in the DB
3. Patient sees the request notification in their Health Card dashboard
4. Patient clicks **Approve** → `POST /api/access-request/approve`:
   - Updates request status to `APPROVED`
   - Generates a cryptographically random access token: `crypto.randomBytes(32).toString("hex")`
   - Creates a `TemporaryAccess` record with `expiresAt = now + 15 minutes`
5. The requester receives the access token and visits `/temp-records/[accessToken]`
6. `GET /api/temp-access/[accessToken]` validates the token hasn't expired, then returns the patient's full medical record
7. After 15 minutes, `expiresAt < now` causes the API to return an "access expired" error

---

## 19. Temporary Access Token System

**Model**: `TemporaryAccess`

The temporary access system is critical for scenarios like:
- Family member of an unconscious patient at a hospital
- Remote doctor requiring records for a second opinion
- Insurance adjuster needing medical documentation

**Token lifecycle:**
```
Created → expiresAt (now + 15 min) → Expired (auto)
```

No background job is needed to expire tokens — the API simply checks `expiresAt > new Date()` on every request.

**Access log on temp access:**  
When a temp access token is used, an `AccessLog` is created with `accessType: "PATIENT_APPROVED_ACCESS"` so the patient can see who used their temporary access.

---

## 20. Prescription System

### Digital Notes (Live Sync):

During video calls, doctors type prescriptions in a text area. "Save & Send" calls `addAppointmentNotes(formData)` which saves `notes` to the `Appointment` record.

The patient's view polls `getAppointmentParticipants(appointmentId)` every 5 seconds to show these notes live.

### Paper Prescription Upload:

Doctors can upload a physical prescription scan (PDF or image):

1. Doctor selects file via file input on the video call page
2. `handleFileUpload()` sends a `POST /api/upload` request with the file + appointmentId
3. The API (`app/api/upload/route.js`):
   - Verifies the requester is the consulting doctor
   - Reads the file as `ArrayBuffer` → converts to `Buffer` → encodes as Base64
   - Creates a Data URL: `data:image/png;base64,<encoded-data>`
   - Saves this Data URL to `Appointment.prescriptionUrl` in the database
4. The patient sees a "Download Prescription" button that triggers a download from the Data URL

**Why Base64 in DB:**  
Vercel serverless functions have no persistent local file system. Storing files as Base64 in PostgreSQL eliminates the need for an external object storage service.

---

## 21. Admin Panel

**Route**: `/admin`  
**Server Actions**: `actions/admin.js`

### Admin Functions:

| Function | Description |
|---|---|
| `verifyAdmin()` | Checks if current user has `role: "ADMIN"` — gates all admin operations |
| `getPendingDoctors()` | Fetches all doctors with `verificationStatus: "PENDING"` |
| `getVerifiedDoctors()` | Fetches all `VERIFIED` doctors |
| `updateDoctorStatus(formData)` | Sets doctor status to `VERIFIED` or `REJECTED` |
| `updateDoctorActiveStatus(formData)` | Suspends (→ PENDING) or re-activates (→ VERIFIED) a doctor |
| `getPendingPayouts()` | Fetches all payout requests with `status: "PROCESSING"` |
| `approvePayout(formData)` | Approves a payout: marks as `PROCESSED`, deducts credits from doctor, logs transaction |

**Setting a user as ADMIN:**  
There's no UI for this. An admin must be manually set in the database by updating `User.role` to `"ADMIN"` directly via Prisma Studio or SQL.

---

## 22. Doctor Earnings & Payout System

**Server Actions**: `actions/payout.js`

### How Doctors Earn:

Every completed appointment adds 500 credits to the doctor's balance. Credits accumulate until the doctor requests a payout.

### Payout Economics:

```
Credit value: 1 credit = ₹1 (INR)
Platform fee: 10% per credit
Doctor receives: 90% per credit

Example: 500 credits earned
  Total value: ₹500
  Platform fee: ₹50 (10%)
  Doctor receives: ₹450 (90%)
```

### Payout Request Flow:

1. Doctor goes to their dashboard, enters PayPal email and clicks "Request Payout"
2. `requestPayout(formData)` validates:
   - Doctor has credits > 0
   - No existing `PROCESSING` payout already pending
3. Creates a `Payout` record with status `PROCESSING`
4. Admin sees it in the Admin Panel under "Pending Payouts"
5. Admin clicks "Approve" → `approvePayout(formData)`:
   - Updates payout status to `PROCESSED`
   - Decrements doctor's credits by the payout credit amount
   - Creates a `CreditTransaction` record with type `ADMIN_ADJUSTMENT`
   - Records `processedAt` timestamp and `processedBy` admin ID

*Note: Actual money transfer to the PayPal email is handled manually by the admin outside the platform. The platform tracks the payout record for accountability.*

---

## 23. API Routes — Every Endpoint Explained

### `/api/chat` — AI Chat

| Method | Description |
|---|---|
| `POST` | Main chat endpoint. Accepts `{ message, chatId, messageHistory, language }`. Runs the full RAG pipeline (embed → Pinecone → AI) and returns the AI response. |

**Sub-routes:**
- `GET /api/chat/history` — Returns all chat sessions for the current user
- `GET /api/chat/[chatId]` — Returns messages for a specific chat
- `GET /api/chat/messages` — Returns messages (alternate endpoint)
- `POST /api/chat/deduct-credits` — Deducts credits per AI message used

---

### `/api/qr/[token]` — Doctor QR Scan

| Method | Description |
|---|---|
| `GET` | Validates doctor is authenticated + VERIFIED, returns full patient medical record, logs access |

### `/api/qr/emergency` — Public Emergency Scan

| Method | Description |
|---|---|
| `GET` | No auth required. Returns minimal emergency info (name, blood group, allergies, contact) if `emergencyAccessEnabled` is true |

---

### `/api/patient/my-qr` — Patient QR Management

| Method | Description |
|---|---|
| `GET` | Returns current patient's QR token, QR image, and emergency settings |
| `POST` | Updates blood group, emergency contact, and emergency access toggle |

---

### `/api/access-request` — Access Requests

| Method | Description |
|---|---|
| `GET` | Returns all pending/past access requests for the logged-in patient |
| `POST` | External requester submits a new access request (name, phone, reason) |

### `/api/access-request/approve` — Approve/Reject Request

| Method | Description |
|---|---|
| `POST` | Patient approves (creates 15-min temp token) or rejects a pending access request |

---

### `/api/access-logs` — Access History

| Method | Description |
|---|---|
| `GET` | Returns all access log entries for the current patient |

---

### `/api/temp-access/[accessToken]` — Temporary Access

| Method | Description |
|---|---|
| `GET` | Validates token, checks expiry, returns patient medical record if valid |

---

### `/api/upload` — Prescription Upload

| Method | Description |
|---|---|
| `POST` | Accepts multipart form data (file + appointmentId). Verifies requester is the consulting doctor. Converts to Base64 and saves to `Appointment.prescriptionUrl` |

---

### `/api/webhook/stripe` — Stripe Webhook

| Method | Description |
|---|---|
| `POST` | Verifies Stripe signature. On `checkout.session.completed` event: finds user by Clerk ID, increments credits, creates CreditTransaction |

---

### `/api/user` — User Info

| Method | Description |
|---|---|
| `GET` | Returns the current authenticated user's profile data |

---

## 24. Server Actions — Business Logic Layer

Server Actions in Next.js 15 are server-side functions that can be called directly from client components without writing API routes. They run on the server but are invoked from the browser.

### `actions/appointments.js`

| Function | Purpose |
|---|---|
| `bookAppointment(formData)` | Full booking flow: credit check → overlap check → Vonage session → DB insert |
| `generateVideoToken(formData)` | Validates appointment, generates Vonage token for the call participant |
| `getAppointmentParticipants(appointmentId)` | Returns full appointment data including patient vitals (for doctor's view during call) |
| `getDoctorById(doctorId)` | Fetches a verified doctor's details |
| `getAvailableTimeSlots(doctorId)` | Generates 30-min booking slots for next 4 days based on doctor's availability window |
| `endAppointmentCall(sessionId)` | Marks appointment status as `COMPLETED` |

### `actions/doctor.js`

| Function | Purpose |
|---|---|
| `updateDoctorProfile(formData)` | Doctor updates their specialty, experience, credentials |
| `setAvailabilitySlots(formData)` | Doctor sets their working hours window |
| `getDoctorAvailability()` | Returns current availability slots |
| `getDoctorAppointments()` | Returns all of the doctor's appointments with patient data |
| `cancelAppointment(formData)` | Either party can cancel; handles credit refund atomically |
| `addAppointmentNotes(formData)` | Doctor saves prescription text during/after consultation |

### `actions/credits.js`

| Function | Purpose |
|---|---|
| `deductCreditsForAppointment(userId, doctorId)` | Atomic transaction: deduct 500 from patient, add 500 to doctor, log both |

### `actions/payout.js`

| Function | Purpose |
|---|---|
| `requestPayout(formData)` | Doctor requests to cash out accumulated credits |
| `getDoctorPayouts()` | Returns payout history |
| `getDoctorEarnings()` | Calculates total earnings, monthly earnings, completed appointments count |

### `actions/admin.js`

| Function | Purpose |
|---|---|
| `verifyAdmin()` | Returns boolean: is the current user an ADMIN? |
| `getPendingDoctors()` | Fetch doctors awaiting review |
| `getVerifiedDoctors()` | Fetch approved doctors |
| `updateDoctorStatus(formData)` | Approve or reject a doctor |
| `updateDoctorActiveStatus(formData)` | Suspend or re-activate a doctor |
| `getPendingPayouts()` | Fetch payout requests awaiting admin action |
| `approvePayout(formData)` | Approve payout and deduct credits from doctor |

### `actions/onboarding.js`

| Function | Purpose |
|---|---|
| `setUserRole(formData)` | Sets user role to PATIENT or DOCTOR; saves all profile data; generates QR token |
| `getCurrentUser()` | Returns the current authenticated user from the database |

---

## 25. Form Validation & Safety Guards

### Zod Schemas (`lib/schema.js`)

**`patientFormSchema`**: Validates all patient onboarding fields with type safety, range checks (age 1–120, BP ranges, sugar ranges), and profanity filtering on all string fields.

**`doctorFormSchema`**: Validates specialty (profanity filtered), experience (1–70 years), credential URL (must be a valid URL), description (20–1000 chars, profanity filtered).

### Profanity Filter (`bad-words` library)

Applied to every user-written text field:
```javascript
const filter = new Filter();
const noProfanity = (val) => !filter.isProfane(val);

// Used in Zod schemas:
z.string().refine(noProfanity, { message: "Contains inappropriate language" })
```

This prevents users from entering offensive content in their profiles.

### AI Safety Guardrail

The AI chat system prompt contains a mandatory safety instruction that fires when emergency symptoms are detected:

> *"CRITICAL SAFETY GUARDRAIL: If the user's symptoms, question, or situation indicates a potential medical emergency (e.g., chest pain, difficulty breathing, high fever, severe bleeding, signs of stroke, etc.), or requires human/doctor intervention (such as prescription adjustments, complex diagnoses, or clinical decisions), you MUST immediately recommend booking an appointment with a real doctor..."*

---

## 26. Full Project Flow — End-to-End Walkthrough

### From New User to Completed Consultation:

```
1. USER VISITS THE SITE
   └── Landing page shows hero, features, testimonials, pricing info
   └── Unauthenticated users can browse, but cannot book

2. SIGN UP / SIGN IN
   └── Clerk handles authentication
   └── On first login: checkUser() creates a new User in DB
       with role=UNASSIGNED, credits=5000
   └── Redirected to /onboarding

3. ONBOARDING — CHOOSING ROLE
   ├── PATIENT path:
   │   ├── Fill health profile (age, vitals, allergies, etc.)
   │   ├── Server generates unique QR token
   │   ├── User record updated: role=PATIENT, qrToken=<hex>
   │   └── Redirected to /doctors
   │
   └── DOCTOR path:
       ├── Fill credentials (specialty, experience, URL, bio)
       ├── User record updated: role=DOCTOR, verificationStatus=PENDING
       └── Redirected to /doctor dashboard

4. BUYING CREDITS (Patient)
   ├── Patient visits /pricing
   ├── Selects credit package
   ├── createCheckoutSession() creates Stripe checkout
   ├── Patient pays on Stripe's hosted page
   ├── Stripe fires webhook to /api/webhook/stripe
   └── Patient's credits incremented in DB

5. BROWSING DOCTORS
   ├── Patient visits /doctors
   ├── Can filter by specialty
   └── Clicks on a doctor's profile → /doctors/[specialty]/[id]

6. BOOKING AN APPOINTMENT
   ├── Doctor's profile shows available 30-min slots for next 4 days
   ├── Patient selects a slot and submits booking form
   ├── bookAppointment() runs:
   │   ├── Validates 500+ credits
   │   ├── Checks for overlapping bookings
   │   ├── Creates Vonage video session → gets sessionId
   │   ├── Atomic credit transfer (−500 patient, +500 doctor)
   │   └── Saves Appointment record (status: SCHEDULED)
   └── Appointment appears in patient's /appointments list

7. VIDEO CONSULTATION (at the scheduled time)
   ├── Patient (and doctor) click "Start Call" from their appointments
   ├── Server validates timing, generates Vonage client token
   ├── video-call-ui.jsx loads:
   │   ├── Injects Vonage JS SDK
   │   ├── Initializes session with sessionId
   │   ├── Both parties publish their video streams
   │   └── Both parties subscribe to each other's streams
   │
   ├── DOCTOR sees:
   │   ├── Patient's vitals panel (BP, sugar, allergies, history)
   │   ├── Prescription text area
   │   └── File upload for paper prescription
   │
   ├── PATIENT sees:
   │   ├── Doctor's name and specialty
   │   ├── Live prescription viewer (polls every 5s)
   │   └── Download button when file prescription is uploaded
   │
   └── On call end:
       ├── endAppointmentCall() marks appointment COMPLETED
       └── Both parties redirected to /appointments

8. AI ASSISTANT (anytime)
   ├── Patient visits /ai-assistant
   ├── Types a symptom/question
   ├── API:
   │   ├── Embeds query → queries Pinecone → gets top 3 medical contexts
   │   ├── Fetches patient's vitals and history from DB
   │   ├── Builds comprehensive prompt
   │   └── Calls Gemini (or fallback) → returns response
   ├── Response saved to Chat/Message tables
   └── Patient continues conversation (asks one question at a time like a doctor)

9. QR HEALTH CARD (Patient)
   ├── Patient visits /health-card
   ├── Sees their printed QR code (PatientQRCard component)
   ├── Can set blood group, emergency contact, toggle emergency access
   └── Sees access request notifications and access history

10. QR SCAN (Doctor/Emergency)
    ├── Doctor visits /qr-access, scans patient's QR code
    ├── Decoded URL: /qr-access/{token}
    ├── API checks if scanner is verified doctor:
    │   ├── YES → Full medical record returned, access logged
    │   └── NO → Emergency info only (if enabled) or request form
    └── External requesters: submit form → patient approves → 15-min temp token
```

---

## 27. Environment Variables Reference

```
# Database
DATABASE_URL         PostgreSQL connection string (NeonDB pooler URL with SSL)

# Stripe Payments
STRIPE_SECRET_KEY    Stripe secret key (sk_test_... or sk_live_...)
STRIPE_WEBHOOK_SECRET Stripe webhook signing secret (whsec_...)
NEXT_PUBLIC_APP_URL  Your deployed app's base URL (for redirects and QR URLs)

# Pinecone Vector Database
PINECONE_API_KEY     Pinecone API key
PINECONE_INDEX       Index name ("medical-chatbot")

# AI Models
GEMINI_API_KEY       Google Gemini API key (fallback AI model)
GROQ_API_KEY         Groq API key (optional — uses Llama 3.3 70B)
OPENROUTER_API_KEY   OpenRouter API key (optional — uses Llama 3 8B free)
# OPENAI_API_KEY     OpenAI API key (optional — uses GPT-4o-mini, highest priority)

# Vonage Video API
NEXT_PUBLIC_VONAGE_APPLICATION_ID  Vonage application UUID (public — used in browser)
VONAGE_PRIVATE_KEY   RSA private key PEM content (used server-side for JWT signing)

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY  Clerk publishable key (pk_test_... or pk_live_...)
CLERK_SECRET_KEY     Clerk secret key (sk_test_... or sk_live_...)
```

**AI Model Priority Order** (uses the first one that has an API key set):
1. `OPENAI_API_KEY` → GPT-4o-mini
2. `GROQ_API_KEY` → Llama 3.3 70B Versatile
3. `OPENROUTER_API_KEY` → Llama 3 8B Instruct (free tier)
4. `GEMINI_API_KEY` → Gemini 2.0 Flash (default)

---

## 28. Deployment Guide

### Prerequisites
- Node.js 18+
- PostgreSQL database (NeonDB recommended)
- Accounts on: Clerk, Vonage, Stripe, Pinecone, Google AI Studio

### Step 1 — Database Setup (NeonDB)

1. Create a NeonDB project at [neon.tech](https://neon.tech)
2. Copy the **Pooler connection string** (not the direct connection)
3. Set as `DATABASE_URL` in `.env`
4. Run migrations:
   ```bash
   npx prisma migrate deploy
   npx prisma generate
   ```

### Step 2 — Authentication (Clerk)

1. Create an app at [clerk.com](https://clerk.com)
2. Get `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY`
3. In Clerk Dashboard → Configure allowed redirect URLs for your domain

### Step 3 — Video API (Vonage)

1. Create account at [developer.vonage.com](https://developer.vonage.com)
2. Create a **Video Application**
3. Copy the Application ID as `NEXT_PUBLIC_VONAGE_APPLICATION_ID`
4. Generate and download the **Private Key** PEM file
5. Paste the PEM content (with actual newlines) as `VONAGE_PRIVATE_KEY` in `.env`

### Step 4 — Pinecone Setup

1. Create account at [pinecone.io](https://pinecone.io)
2. Create an index named `medical-chatbot` with the correct vector dimension (matching your embedding model)
3. Populate with medical knowledge documents (using your embedding service)
4. Set `PINECONE_API_KEY` and `PINECONE_INDEX`

### Step 5 — Stripe

1. Create account at [stripe.com](https://stripe.com)
2. Get the Secret Key (`STRIPE_SECRET_KEY`)
3. Set up a Webhook endpoint pointing to `{your-app-url}/api/webhook/stripe`
4. Listen for: `checkout.session.completed`
5. Copy the Webhook Secret as `STRIPE_WEBHOOK_SECRET`

### Step 6 — AI (Google Gemini)

1. Get an API key at [aistudio.google.com](https://aistudio.google.com)
2. Set as `GEMINI_API_KEY`

### Step 7 — Deploy to Vercel

1. Push to GitHub
2. Import repository in [vercel.com](https://vercel.com)
3. Add all environment variables in Vercel Project Settings → Environment Variables
4. Set Build Command: `npm run build`
5. Set Install Command: `npm install` (runs `prisma generate` via `postinstall` script)
6. Deploy!

### Local Development

```bash
npm install
cp .env .env.local  # fill in all values
npx prisma migrate dev
npm run dev         # starts with Turbopack on http://localhost:3000
```

---

## Summary Table — All Technologies Used

| Category | Technology | Version | Why Used |
|---|---|---|---|
| Framework | Next.js | 15.3.8 | Full-stack React framework with App Router |
| Runtime | React | 19.1.1 | UI rendering engine |
| Styling | TailwindCSS | 4.1.7 | Utility-first CSS |
| Components | Radix UI (shadcn) | various | Accessible, headless UI primitives |
| Auth | Clerk | 6.32.0 | Production auth with session management |
| Database | NeonDB (PostgreSQL) | — | Serverless PostgreSQL |
| ORM | Prisma | 6.8.2 | Type-safe DB access and migrations |
| Video | Vonage (OpenTok) | 3.21.0 | WebRTC video infrastructure |
| AI Model | Google Gemini | 2.0 Flash | LLM for medical chatbot |
| AI Model (alt) | Groq Llama | 3.3 70B | Faster alternative LLM |
| Vector DB | Pinecone | 6.1.2 | Medical knowledge embeddings store |
| Embeddings | HuggingFace Space | — | Custom embedding service |
| Payments | Stripe | 18.5.0 | Credit purchase checkout |
| QR Generate | qrcode | 1.5.4 | Server-side QR image creation |
| QR Scan | html5-qrcode | 2.3.8 | Browser camera QR scanning |
| Validation | Zod | 3.24.4 | Form schema validation |
| Forms | React Hook Form | 7.56.3 | Form state management |
| Profanity | bad-words | 4.0.0 | Input content filtering |
| Dates | date-fns | 4.1.0 | Time slot generation |
| Icons | lucide-react | 0.510.0 | SVG icon library |
| Toasts | sonner | 2.0.3 | Notification system |
| Theming | next-themes | 0.4.6 | Dark/light mode |

---

*This document was generated for HackNovate 2025 — Tech Champions team.*  
*Project: MedSync AI — Smart Telemedicine Portal & Emergency QR Health Access*
