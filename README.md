# Cotton SMUN ’26 — Registration & Admin Platform

Official conference portal, delegate registration system, and admin dashboard built for **Bishop Cotton Boys' School Model United Nations (CoMUN) 2026**, Bengaluru.

**Live Site:** https://www.cottonsmun26.com/  
**Production Metrics:** 431 individual & 11 delegation registrations · ₹8.68 lakh in fees (₹1.68 lakh online, ₹7.0 lakh offline)

---

## Problem & Solution

School-scale MUN conferences require separate workflows for individual (single/double) delegates and school delegations, duplicate-entry prevention, document/payment-proof uploads, committee resource publishing, and transparent audit trails for faculty organizers.

Cotton SMUN ’26 consolidates public registration, Cloudflare R2 file handling, online (NEFT/UTR) and offline desk payment tracking, Excel/PDF exports, and role-scoped administration (`ADMIN` and `SUPER_ADMIN`) into one full-stack web application.

---

## Screenshots

| | |
|---|---|
| ![Cotton SMUN Screenshot 1](docs/screenshots/1.png) | ![Cotton SMUN Screenshot 2](docs/screenshots/2.png) |
| ![Cotton SMUN Screenshot 3](docs/screenshots/3.png) | ![Cotton SMUN Screenshot 4](docs/screenshots/4.png) |
| ![Cotton SMUN Screenshot 5](docs/screenshots/5.png) | ![Cotton SMUN Screenshot 6](docs/screenshots/6.png) |
| ![Cotton SMUN Screenshot 7](docs/screenshots/7.png) | ![Cotton SMUN Screenshot 8](docs/screenshots/8.png) |

---

## Features

- **Individual & Institutional Registration**: Supports `SINGLE`/`DOUBLE` individual delegations with dual committee/portfolio preferences and school-level institutional delegations (`COMUN26-XXXXXX` application IDs).
- **Duplicate Prevention**: Database-level unique constraints on delegate email/phone and institutional teacher email/phone.
- **Online & Offline Payments**: Tracks `ONLINE` (NEFT/UTR reference + payment proof upload) and `OFFLINE` (pay-at-desk) submissions.
- **Cloudflare R2 Storage**: Presigned uploads/downloads via AWS SDK v3 for ID proofs, payment screenshots, delegation spreadsheets (`.csv`/`.xlsx`), and downloadable conference resources.
- **Admin & Super Admin Dashboard**: Registration analytics (Recharts), resource CMS (`ResourceCategory` / `Resource`), contact message inbox, Excel/ZIP exports (`xlsx`, `jszip`, `pdf-lib`), and full `LoginLog` / `ActivityLog` auditing.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, React Router v6, Framer Motion, Recharts, Lucide React |
| **Backend API** | Serverless API (`/api`), Node.js, JWT (`jsonwebtoken`), `bcryptjs`, Nodemailer / Google APIs |
| **Database** | PostgreSQL (Neon) via Prisma ORM 5 |
| **Object Storage** | Cloudflare R2 (`@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`) |
| **Exports & Documents** | `xlsx`, `jszip`, `pdf-lib`, `qrcode` |

---

## Project Structure

```text
├── api/                   # Serverless API handlers (admin, registration, uploads)
├── lib/                   # Auth helpers and shared Prisma client
├── prisma/                # PostgreSQL schema and seed script
├── public/                # Static assets
├── docs/screenshots/      # Application screenshots
└── src/                   # React + TypeScript frontend
    ├── components/        # Admin, registration, layout, and UI components
    ├── data/              # Static configurations and committee data
    ├── hooks/             # Custom React hooks
    ├── pages/             # Route-level pages
    ├── styles/            # Tailwind CSS styles
    ├── types/             # TypeScript definitions
    └── utils/             # API client and auth helpers
```

---

## Local Development

1. Install dependencies:
   ```bash
   npm install
   ```
2. Configure `.env` from `.env.example` (set `DATABASE_URL`, JWT secret, R2 credentials, and mail config).
3. Sync the database schema:
   ```bash
   npm run db:generate
   npm run db:push
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
   Runs locally at `http://localhost:5173`.

---

## License

Copyright (c) 2026 Sudeep J Shivashettar. **All Rights Reserved.**  
This repository is proprietary and not open source (built for **Bishop Cotton Boys' School, Bengaluru**). No permission is granted to copy, modify, distribute, or use any part of this code without explicit written authorization.
