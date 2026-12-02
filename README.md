# GetPack — Case Study

![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat&logo=capacitor&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat&logo=socketdotio&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat&logo=firebase&logoColor=white)

**GetPack** is a logistics and commerce platform in production in Panama: package shipping and tracking, a local merchant marketplace, a driver network, a loyalty-points program and in-app payments.

> **This is a case study.** GetPack is a live product, so its source code is private. This page describes what the platform does, how it is built and the engineering decisions behind it. I work on it as a Full Stack Developer.

🌐 **Live:** [getpack.com.pa](https://getpack.com.pa/)

![GetPack marketplace](docs/marketplace.png)

---

## Admin panel

Web app (also packaged as an Android app) where the operations team runs the business day to day.

- **Shipments & packages** — tracking, status changes, invoices and driver assignment.
- **Coverage zones** — draw and edit delivery-zone polygons on a map (Terra Draw + Google Maps / Leaflet) that drive delivery pricing.
- **Marketplace** — merchants, products, promotions and coupons.
- **Drivers & users** — onboarding, documents, roles and permissions.
- **CRM, points and transactions** — customer lists, loyalty points and payment history.
- **Support chat** — real-time conversations with customers and drivers.
- **Mobile** — Capacitor build with push notifications (Firebase) and over-the-air updates.

**Stack:** React 19 · TypeScript · Vite · Tailwind CSS · React Router 7 · Axios · ApexCharts · Leaflet · Terra Draw · Capacitor · Firebase

---

# The platform

## At a glance

| | |
|---|---|
| **API modules** | 24 controllers · 40 services · ~14k lines of business logic |
| **Tests** | 123 integration tests against a real MariaDB, run in CI on every push |
| **Database** | 29 core tables · 49 versioned migrations |
| **Background jobs** | 7 scheduled jobs (settlements, reminders, suspensions, re-engagement) |
| **Clients** | Admin panel (web) · customer/merchant app and driver app (iOS & Android via Capacitor) |

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        A[Admin panel<br/>React + TypeScript]
        C[Customer & merchant app<br/>Capacitor]
        D[Driver app<br/>Capacitor]
    end

    subgraph API[Backend API · Node.js + Express]
        R[Routes] --> CT[Controllers] --> S[Services]
        RT[Socket.io<br/>real-time chat]
        J[Cron jobs]
    end

    A & C & D -->|HTTPS · JWT| R
    C & D <-->|WebSocket| RT
    S --> DB[(MariaDB)]
    J --> S
    S --> Y[Yappy<br/>payments]
    S --> F[Firebase<br/>auth & push]
    S --> M[Mailchimp<br/>email]
    Y -->|IPN webhook| R
```

The API follows a **routes → controllers → services** layering: routes only declare endpoints and middleware, controllers translate HTTP to calls, and all business rules live in services, which makes them testable without HTTP.

## Domain

- **Shipments & packages** — creation, tracking, invoices and the full driver flow (assignment → pickup → delivery).
- **Marketplace** — merchants, products with SEO slugs, promotions, coupons and delivery pricing by zone.
- **Drivers** — onboarding, document management with expiry tracking, ratings and automatic suspensions.
- **Affiliates & CRM** — partner businesses and customer lists for campaigns.
- **Loyalty points** — earning, redemption and reminders.
- **Support** — real-time chat between users, drivers and the support team.

## Engineering highlights

### 💳 Payments done safely
Integration with **Yappy** (Panama's main mobile payment method). The client-side "payment success" event is treated as optimistic UX only; an order is marked as paid **only when Yappy's server-to-server IPN webhook arrives and its hash is verified**.

### 💰 Weekly settlement model
Merchant earnings follow an ISO-week settlement: an order's net amount becomes withdrawable the Monday after its week closes, or immediately if the customer confirms receipt. A nightly job applies the rule.

### 🧪 Integration tests against a real database
123 tests run with Node's built-in test runner and Supertest against a **real MariaDB** — a Docker container locally and a service container in GitHub Actions. The database is reset before each run, so tests exercise real SQL, constraints and transactions instead of mocks.

A dedicated **security regression suite** locks in authorization rules, for example:
- a user cannot escalate their own role through the profile endpoint;
- a user cannot read another user's points balance;
- admin-only operations reject regular users.

### 🗄️ Versioned migrations with checksums
A custom migration runner applies pending SQL files in order, **each in its own transaction**, records them in a `schema_migrations` table and stores a checksum to detect migrations edited after being applied. It supports `--status` and `--dry-run`.

### 🔒 Security hardening
- Helmet security headers, CORS allow-list and rate limiting (stricter on auth routes)
- Password-reset tokens stored **hashed**
- **Soft deletes** (`is_deleted`, `deleted_at`) instead of physical deletion
- Uploaded invoices are only accessible to authenticated users
- All secrets loaded from environment variables

### 📱 Self-hosted over-the-air updates
The mobile apps are built with Capacitor. Instead of paying for a hosted service, the backend serves **OTA updates**: a publish script uploads the web build and its checksum, and each app checks for a newer version on launch and applies it without an app-store release.

### ⚙️ Background jobs
Seven `node-cron` jobs handle order settlement, driver document expiry and missing-document reminders, automatic lifting of suspensions, points reminders and re-engagement emails.

### 📈 Observability & SEO
Structured logging with **Pino**, image optimization with **Sharp**, dynamic sitemaps, Open Graph previews and **IndexNow** to notify search engines when marketplace content changes.

## Tech stack

| Area | Tools |
|---|---|
| Backend | Node.js, Express, mysql2, express-validator, JWT, bcrypt |
| Database | MariaDB 11, custom migration runner |
| Real time | Socket.io |
| Integrations | Yappy payments, Firebase Admin (auth & push), Mailchimp Transactional |
| Media | Multer, Sharp, Puppeteer |
| Quality | Node test runner, Supertest, GitHub Actions, Docker Compose |
| Security | Helmet, express-rate-limit, CORS allow-list |
| Frontend | React, TypeScript, Vite, Tailwind CSS, Capacitor |

## Related

- [express-audit-trail](https://github.com/Clizco/express-audit-trail) — open-source audit-log middleware I extracted from another production project

---

**Abraham Gonzalez** — Full Stack Developer · [GitHub](https://github.com/Clizco)
