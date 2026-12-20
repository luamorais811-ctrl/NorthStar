<div align="center">
  <img src="./icons/icon-512.png" alt="NorthStar Official Logo" width="128" height="128" />
  <h1>
    <img src="./icons/icon-192.png" alt="NorthStar Icon" width="32" height="32" align="absmiddle" />
    NorthStar — Comfort Gold Edition v4.2
  </h1>
  <p>
    <strong>Offline-First Personal Operating System with AES-256-GCM Encrypted Vault</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Architecture-Offline--First%20PWA-0F172A?style=for-the-badge&logo=pwa&logoColor=D4AF37" alt="PWA" />
    <img src="https://img.shields.io/badge/Security-AES--256--GCM-1E3A8A?style=for-the-badge&logo=letsencrypt&logoColor=white" alt="AES-256-GCM" />
    <img src="https://img.shields.io/badge/i18n-PT%20%7C%20EN%20%7C%20ES%20%7C%20DE-D4AF37?style=for-the-badge&labelColor=0F172A" alt="4 Languages" />
    <img src="https://img.shields.io/badge/Zero%20Backend-100%25%20Client--Side-10B981?style=for-the-badge&labelColor=0F172A" alt="Zero Backend" />
  </p>

  <p>
    <a href="./README.md">🇧🇷 Português</a> · 🇺🇸 <strong>English</strong>
  </p>
</div>

---

## Executive Overview

**NorthStar — Comfort Gold Edition** is a Progressive Web App (**PWA**) designed to replace scattered spreadsheets, disconnected boards, and subscription tools with a **single strategic workspace** that is fast, refined, and 100% private.

Built on an **Offline-First** and **Zero-Knowledge** architecture, NorthStar runs seamlessly on desktop and mobile with no remote backend: **no financial record, goal, or note ever leaves your device**. All local persistence is secured with authenticated **AES-256-GCM** encryption via the browser's native Web Crypto API.

## The 6 Core Pillars

| Module | Purpose | Key Features (v4.2) |
| :--- | :--- | :--- |
| **⚡ Daily HQ** | Daily focus & execution hub | **1,095-quote engine** (3 years non-repeating), 3 motivational backdrops (*Aurora*, *Sunrise*, *Cosmos*), pinned personal mantra, **consistency Streak badge**, filtered priorities, Pomodoro timer (25/5m), and quick execution notes. |
| **🗂️ Projects** | Visual **Scrumban** management | **Drag & Drop** Kanban board (*Backlog → In Progress → Done*), **live per-project timer**, planned vs. logged hours progress bar, **Real Hourly Rate** calculation, and 1-click budget export to Finance. |
| **🧭 Market Radar** | Active prospecting & market intelligence | **30 commercial niches** (6 categories) with **daily or weekly automatic rotation**, **240 actionable improvements with recommended software** (8 per niche), free Google Maps search, consultative outreach scripts, and a Lead Pipeline. |
| **💎 Finance** | Executive financial dashboard | **Paid / Pending** status (*Actual Balance* vs. *Projected Balance*), **Donut expense chart**, **6-month cashflow bar chart**, **Monthly Category Budgets**, CSV export, and automatic country currency sync. |
| **🎯 Goals** | Achievement & milestone tracker | **Financial, Hours, or Units** targets with **circular Activity Rings**, time-horizon filters (*30d / Quarter / Year*), clickable **Intermediate Milestones**, and a **monthly pace simulator** forecasting the exact target month/year. |
| **✨ Gold-Tier Prompts** | AI workflow acceleration | **8 structured Master Prompts** (*Role, Context, Task, Constraints*), custom prompt library, and a **Quick Niche Prompt Generator** connected to all 30 niches across 4 languages. |

## Productivity & User Experience

* **Dark & Soft Daytime Light Themes:** instant toggle (`☀️ / 🌙`) on the vault gate, sidebar, and top bar, preserving visual comfort and crisp contrast.
* **Global Search (`Ctrl+K` / `Cmd+K`):** find any task, project, Radar niche, lead, financial entry, goal, or prompt in milliseconds and jump straight to it.
* **Monthly Executive PDF Report:** generates a clean, print-ready summary consolidating actual/projected balance, logged hours, goals progress, and consistency streak.
* **4 Languages with Country Flags & Auto Currency:** full localization in **Portuguese (`BRL / R$`)**, **English (`USD / $`)**, **Spanish (`EUR / €`)**, and **German (`EUR / €`)**, with manual currency override always available.
* **Responsive Navigation:** color-coded icon sidebar on desktop and a thumb-friendly bottom navigation bar on mobile.

## Security Architecture (Zero-Knowledge)

NorthStar uses **envelope encryption** (a random Data Encryption Key wrapped independently by your Master Password and your Recovery Key):

```text
[ Master Password ] ─────▶ PBKDF2 (SHA-256 · 150,000 iterations + 128-bit Salt) ──┐
                                                                                  ▼
[ Recovery Key ] ────────▶ PBKDF2 (SHA-256 · 150,000 iterations + 128-bit Salt) ─▶ [ DEK AES-256-GCM ]
                                                                                  │
                                                                                  ▼
                       [ JSON State ] ──▶ AES-256-GCM + 96-bit IV ──▶ localStorage / .json Backup
```

### Protection Layers

1. **Zero Server:** no remote database, no third-party APIs, and zero risk of cloud data breaches.
2. **Unique Recovery Key (`NS-XXXX-...`):** generated locally upon vault creation, allowing password resets without losing data.
3. **Inactivity Auto-Lock:** configurable under *Security & Backup* (`Disabled`, `10 min`, `15 min`, or `30 min`).
4. **Privacy Mode:** instantly blurs financial amounts and targets for safe use in public spaces.
5. **Hardening & Best Practices:** XSS output escaping, CSV formula-injection neutralization, and `.gitignore` rules blocking `*backup*.json` and `*vault*.json` from accidental commits.

> **Transparent security note:** no web application can protect data if the user's device is compromised by malware/keyloggers or malicious browser extensions. Use a strong master password (12+ characters) and store your Recovery Key offline.

## Project Structure

```text
northstar/
├── index.html          # Complete app (UI, Crypto Engine, 30 Niches, i18n)
├── manifest.json       # PWA Manifest (mobile/desktop installation)
├── sw.js               # Offline-First Service Worker (cache v4.2.0)
├── README.md           # Executive documentation (Portuguese)
├── README.en.md        # Executive documentation (English)
├── .gitignore          # Blocks local backups and temporary files
├── .nojekyll           # Direct GitHub Pages compatibility
└── icons/
    ├── apple-touch-icon.png
    ├── favicon-32.png
    ├── icon-192.png
    └── icon-512.png
```

## Running Locally

> **Important:** always serve over `http://localhost` or `HTTPS`. Opening via `file://` may restrict the Web Crypto API and Service Worker.

* **VS Code (Live Server):** open the `northstar` folder, right-click `index.html`, and choose **Open with Live Server**.
* **Node.js:** run `npx serve .` inside the project folder.
* **Python:** run `python -m http.server 8000` and visit `http://localhost:8000`.

## Installing as a PWA

   * **iOS (Safari):** open the link → **Share** → **Add to Home Screen**.
   * **Android (Chrome):** open the link → `⋮` menu → **Install app**.
   * **Desktop (Chrome/Edge):** click the install icon in the address bar.

---

<div align="center">
  <p>
    <strong>Developed by: <a href="https://www.linkedin.com/in/luana-morais-almeida/">Luana Morais de Almeida</a></strong>
  </p>
  <a href="https://www.linkedin.com/in/luana-morais-almeida/">
    <img src="https://img.shields.io/badge/LinkedIn-Luana%20Morais%20de%20Almeida-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</div>
