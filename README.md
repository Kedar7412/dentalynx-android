<p align="center">
  <img src="dentalynx-logo.jpg" alt="DENTALYNX logo" width="140" />
</p>

<h1 align="center">DENTALYNX</h1>
<p align="center"><b>Practice-management software for dental clinics, built by a practising dentist.</b><br/>
Android app · web dashboard · admin console · Firebase backend</p>

<p align="center">
  <a href="https://github.com/Kedar7412/dentalynx-android/releases/latest/download/dentalynx.apk">⬇️ Download the Android app</a> ·
  <a href="https://www.dentalynx.online">🌐 dentalynx.online</a>
  · <a href="#demo">▶️ 2-minute demo</a>
</p>

> This repository hosts the app's installer and a public overview of how DENTALYNX is built.
> The source code is private because the app handles patient data.
> **Recruiters and reviewers:** I'm happy to give read access or walk you through the code on a call.
> Contact: kedar1pathak@gmail.com

## Install (for clinics)

1. On your Android phone, tap **[Download dentalynx.apk](https://github.com/Kedar7412/dentalynx-android/releases/latest/download/dentalynx.apk)** (latest version).
2. Open the downloaded file. If Android asks, allow your browser to install unknown apps (the app is installed from here, not the Play Store).
3. Open DENTALYNX and sign in with your clinic account. New clinic? Create one at https://www.dentalynx.online/signup

Install help: https://www.dentalynx.online/download · Support: support@dentalynx.online

---

## Why I built it

I'm a dentist (BDS, Maharashtra State Dental Council). Small clinics in India still run on paper registers, WhatsApp and memory,
and the software that exists is built for large chains. DENTALYNX is the tool I wanted in my own clinic. It's fast at the
chair, it works offline, and it handles recalls and reminders on WhatsApp, which is how Indian patients actually communicate.

## Demo

<!-- TODO(kedar): replace [DEMO_VIDEO_URL] with the YouTube/Loom link and add screenshots/demo-thumbnail.png (1280x720 frame from the video). -->
<p align="center">
  <a href="[DEMO_VIDEO_URL]">
    <img src="screenshots/demo-thumbnail.png" alt="Watch the 2-minute DENTALYNX demo" width="640" />
  </a>
  <br/><sub>2 minutes: book an appointment, chart a tooth, plan treatment, take payment, send a WhatsApp reminder.</sub>
</p>

## Screenshots

<!-- TODO(kedar): add the images below to screenshots/. Phone shots are portrait (1080x2400 or similar), shown at 200px wide. -->

**Android app**

| Dashboard | Patient chart | Tooth photo gallery | Treatment plan |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/dashboard.png" alt="Clinic dashboard" width="200" /> | <img src="screenshots/patient.png" alt="Patient chart" width="200" /> | <img src="screenshots/tooth-gallery.png" alt="Per-tooth photo gallery" width="200" /> | <img src="screenshots/treatment.png" alt="Treatment plan" width="200" /> |
| **Appointments** | **Finance** | **WhatsApp inbox** | **Kiosk mode** |
| <img src="screenshots/appointments.png" alt="Appointments" width="200" /> | <img src="screenshots/finance.png" alt="Finance charts" width="200" /> | <img src="screenshots/whatsapp-inbox.png" alt="Shared WhatsApp inbox" width="200" /> | <img src="screenshots/kiosk.png" alt="Patient self check-in kiosk" width="200" /> |

**Web dashboard**

<p align="center">
  <img src="screenshots/web-dashboard.png" alt="Clinic web dashboard" width="800" />
</p>

<sub>All screenshots use a demo clinic with made-up patients. No real patient data is shown.</sub>

## What it does

**At the chair**
- Patient records, documents and a per-tooth photo gallery
- Treatment plans and procedures, with reusable procedure and medication presets
- Prescriptions, lab orders and digital consent forms with a custom form builder
- **Kiosk mode:** patients fill their own intake and consent on a tablet in the waiting room

**Running the clinic**
- Appointments, clinic hours, recalls and reminders
- Payments, expenses, finance charts and per-doctor revenue reports for associate dentists
- Inventory tracking
- Team management with owner and staff roles, and per-staff accounts
- PDF and CSV export

**Patient communication**
- WhatsApp reminders, a daily digest and campaigns, with a shared WhatsApp inbox

**Business**
- Subscription plans billed through Razorpay on the web, with a free trial
- English and Hindi interface

**Security & privacy**
- Data is offline-first on the device and synced to the cloud
- PIN and biometric app lock
- Each clinic's data is isolated by server-side security rules
- In-app account and data deletion, plus privacy, terms and refund policies

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    A["Android app<br/>React Native · Expo Router<br/>SQLite + Drizzle (offline)"]
    W["Clinic web dashboard<br/>Next.js · Tailwind"]
    AD["Admin console<br/>Next.js · Google sign-in<br/>allowlist + audit log"]
  end
  subgraph Firebase
    AU[Auth]
    FS[("Firestore<br/>multi-tenant rules")]
    ST[("Storage<br/>patient documents")]
    CF["Cloud Functions<br/>billing · entitlements · staff accounts<br/>WhatsApp · scheduled reminders and recalls"]
  end
  RZ[Razorpay]
  WA[WhatsApp Business API]

  A --> AU & FS & ST
  W --> AU & FS
  AD -->|Admin SDK, server-side only| CF
  A & W -->|callable functions| CF
  CF --> FS
  RZ -->|signed webhooks| CF
  CF --> WA
```

**Key design decisions**
- **Tenant isolation is enforced on the server, not trusted from the client.** Firestore and Storage rules check clinic membership
  and role (owner or staff) on every read and write. The rules have their own test suite.
- **Billing state is server-owned.** Clients cannot write trial or plan fields. Razorpay webhooks are signature-verified and
  reconciled in Cloud Functions, and an entitlement trigger keeps each clinic's plan in sync.
- **The Admin SDK never ships in a user-facing bundle.** Platform admin is a separate Next.js app, and every privileged action is audit-logged.
- **Offline-first.** Clinic Wi-Fi is unreliable, so the app reads and writes locally through SQLite and Drizzle and syncs when it can.

## Engineering practice

| | |
|---|---|
| Codebase | ~51k lines of TypeScript across the mobile app, web dashboard, admin console and Cloud Functions |
| History | 208 commits, 100+ merged pull requests (May–Nov 2026) |
| CI (GitHub Actions) | Typecheck, lint and Jest unit tests for the app and functions, plus Playwright end-to-end smoke tests for the web, on every PR |
| Tests | Unit tests, Firestore security-rules tests, function tests, end-to-end smoke tests |
| Quality gates | ESLint, Prettier, Husky + lint-staged pre-commit hooks, strict TypeScript |
| Security | A full audit found two high-severity webhook issues (a fail-open signature check and an under-validated payment webhook). Both are fixed with regression tests, and HTTP security headers were added |

**How I build:** I use AI coding tools (Claude Code, Cursor) inside a normal engineering loop: a branch and PR for every change,
CI must pass, tests for every bug fix, and a written plan for anything large. My job is to own the product decisions, the data model,
the security model and the review.

## Tech stack

**Mobile:** React Native, Expo (Router, SQLite, Notifications, Local Authentication, Print), Zustand, Drizzle ORM, i18next, react-native-chart-kit<br/>
**Web:** Next.js (App Router), Tailwind CSS, Playwright<br/>
**Backend:** Firebase Auth, Firestore, Storage, Cloud Functions (Node 22, TypeScript)<br/>
**Integrations:** Razorpay subscriptions, WhatsApp Business API<br/>
**Tooling:** Jest, Testing Library, ESLint, Prettier, Husky, GitHub Actions, EAS Build

## Roadmap
- [ ] iOS build
<!-- - [ ] add your next 2–3 planned features -->

## About me

**Dr. Kedar Pathak**, dentist and product engineer. I also build AI voice agents (Pipecat) and clinic tools such as an intraoral camera capture app.
More on my GitHub: [@Kedar7412](https://github.com/Kedar7412). Email: kedar1pathak@gmail.com
