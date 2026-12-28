# H2O OMS — Akshaya Center Management Software & CRM

> **Run the whole centre. Not just the queue.**

**Live Website:** [https://www.happy2organise.in/](https://www.happy2organise.in/)  
**Full Feature Tour:** [https://www.happy2organise.in/oms.html](https://www.happy2organise.in/oms.html)  
**Queue Management Walkthrough Video:** [Watch Demo Video (`H2O_OMS_Reel_Final_Master_EN.mp4`)](https://drive.google.com/file/d/1-_BSo1A0gfFfIrlPvNE5DVMgQEs7ZuHk/view?usp=drivesdk)  
**Field Deployment:** Live daily at **Akshaya Centre Kodannur, Thrissur, Kerala** *(first version started as a desktop software; now migrated to a live web app since Jan 2026, with dedicated hardware token terminal live since Jun 2026)*  
**Source Availability:** Private Repository *(proprietary & client security)*

> **Note for Founders, Recruiters & Technical Interviewers:**  
> All production source code and internal architecture details are intentionally kept private because H2O OMS is proprietary software running live at an active government service center.  
> **Private contributions are enabled on my GitHub profile** so my real commit activity is visible. For deeper technical discussions or a live walkthrough, I’m happy to cover them in a meet.

---

## Overview

**H2O OMS (Happy 2 Organise)** is a practical, budget-friendly **hardware + software operations system** built for Kerala Akshaya Centres. The **first version was built as a desktop application**, and it has since been **migrated to a live web platform** unifying entrance token hardware, a privacy-safe Live Lobby TV, remote Malayalam voice announcements, a 1-click Malayalam / English counter desk, 115+ government portal shortcuts, clean fee-split billing, and ~45-second daily closing — running on existing Windows PCs and shop printers.

---

## At a Glance (Public Product Metrics)

| Metric | Detail |
| :--- | :--- |
| **`< 1s` Token Print** | Offline thermal token issuance with sequential tracking & Malayalam voice |
| **`115+` Portals** | Verified Kerala & central government portals in 1 click *(e-District, K-SMART, Sevana, Ration, Aadhaar, etc.)* |
| **`~45s` Day-Close** | Automated daily closing replacing **`30+ min`** of manual evening cash tallying |
| **`5` Honest Outcomes** | `Completed`, `Wrong Docs`, `Portal Down`, `Absent`, or `Revisit` (with token re-open) |
| **`5s` Enquiry Log** | Fast capture for non-paying citizen enquiries to track local service demand |
| **`18` Capabilities** | Core system + optional add-on modules tailored per centre setup |

---

## How It Works

1. **Citizen Intake & Offline Token Terminal (`< 1s`)**
   - Compact 2-button tactile entrance box (e.g., `General` / `Aadhaar` + `Senior Citizen Priority` lane) printing thermal slips in under 1 second.
   - Works **100% offline** when internet drops and syncs automatically when connectivity returns — zero duplicate tokens.
   - Clear **Malayalam voice speaker** callouts for elderly and low-literacy visitors.
   - Includes **Emergency Digital Kiosk Fallback** (browser/tablet) during paper reloads or servicing.

2. **Bilingual Counter Desk & 1-Click Portals (`ML / EN`)**
   - Instant **1-click Malayalam / English** desk switch with clean shift hygiene.
   - **115+ verified government portal shortcuts** with live portal status visibility.
   - **Portal Password Manager** with controlled staff access and reveal logs.
   - **2-click billing** separating statutory **Govt Fee** vs **Service Charge**, self-expanding service database, multi-service billing under one token, and quick walk-ins.
   - **5 honest closing outcomes** + token re-open (notes & history intact) + skip/out-of-order alerts.

3. **~45s Day-Close, Remote Control & Citizen CRM**
   - Payment buckets across Cash, UPI/GPay, Card, Net Banking, petty expenses, deposits, and midday portal checking.
   - **Privacy-Safe Live Lobby TV** (shows active counters, current tokens & waiting counts — never names or phone numbers).
   - **Remote Speaker Health & Voice Announcements** (check volume/status remotely, send custom Malayalam or English messages).
   - **Searchable Citizen Directory** (past services, repeat visits, pending follow-ups) and **5s non-paying enquiry log**.
   - **Optional Add-On Modules:** PC print vs. glass-bed photocopy audit, commercial photocopy sub-unit, document verification checklists, per-staff performance insights, automated **WhatsApp A4 closing PDFs**, ready alerts, Google review invites & scheme broadcasts.

---

## Technology Stack (High-Level)

| Layer | Technologies |
| :--- | :--- |
| **Web Frontend** | Next.js 14, React 18, TypeScript, Tailwind CSS, Recharts |
| **Backend & API** | Node.js 20+, Express, TypeScript, Prisma 6, PostgreSQL, Zod, Joi |
| **Voice, PDF & Messaging** | Edge TTS (Malayalam & English), PDFKit, WhatsApp Integration (`Baileys`), QR Code |
| **Hardware & Desktop** | C++ (token terminal firmware), C# (Windows desktop monitoring agent) |
| **Testing & Observability** | Playwright, Supertest, Sentry, Pino / Winston, Docker, GitHub Actions CI |

*(Listed at category level only — internal architecture, schemas, security configurations, and proprietary logic remain private.)*

---

## Supported Shop Hardware

Works with existing centre equipment: **Windows PCs**, standard office printers (**Canon, Epson, HP, Brother**), any **Smart TV / HDMI monitor**, regular **desk/wall speakers**, and the **H2O 2-Button Offline Token Box**.

---

## Founders

- **Abhinav Sujil** — Founder & Systems Builder *(B.E. CSE, MVJCE Bengaluru; DRDO–STARC & CrackVerbal / CyborgMindset.AI experience)*
- **Prakalp Raghav** — Co-Founder & Hardware Reliability *(B.E. ECE, MVJCE Bengaluru; ISRO RRSC & IISc-incubated Windranger Tech experience)*

---

## Related Public Work

- **AI Shop Keeper (“Lakshmi”) — Working Voice AI Prototype:** [github.com/abhinavsujil/ai-shopkeeper](https://github.com/abhinavsujil/ai-shopkeeper)

---

## Live Demo & Contact

- **Website:** [https://www.happy2organise.in/](https://www.happy2organise.in/)
- **Queue Management Demo Video:** [Watch Video](https://drive.google.com/file/d/1-_BSo1A0gfFfIrlPvNE5DVMgQEs7ZuHk/view?usp=drivesdk)
- **Live Site:** Akshaya Centre Kodannur, Thrissur, Kerala
- **Email:** `abhinavsujil1231@gmail.com`
- **Phone / WhatsApp:** `+91 89211 62898`
- **LinkedIn:** [linkedin.com/in/abhinav-sujil](https://www.linkedin.com/in/abhinav-sujil)
