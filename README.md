# HookBreak

**Break the scam hook before you pay.**

HookBreak is a free, privacy-first anti-scam web application built during the **PromptWars x Quad Bengaluru** 3-hour solo hackathon (Theme: *Fraud Shield: Fighting AI-Powered Scams*). It helps scared, non-tech-savvy users—including elderly parents, first-time smartphone users, and students—spot and stop phone and message scams in seconds during the psychological "hook" stage before money or personal data is lost.

**Live Demo:** https://karangoyal1975.github.io/Promptwars/

---

## The Problem

Modern phone scams—such as **"digital arrest,"** fake police/CBI/ED video calls, **"safe account"** money transfers, **parcel-with-drugs** customs threats, fake **KYC/SIM expiry** warnings, and **UPI refund/QR** traps—rely on fear, urgency, secrecy, and fake authority. Once a victim stays on the line for a few minutes, panic overrides judgment. HookBreak gives users an unmistakable, calm verdict and immediate action steps in under 5 seconds.

---

## Key Features

- **19-Language Scam & Language Detection Engine**
  - Automatically detects **11 Indian languages** (Hindi/Hinglish, Kannada/Kanglish, Tamil/Tanglish, Telugu/Tenglish, Gujarati/Gujlish, Bengali/Banglish, Marathi, Malayalam, Punjabi, Urdu, Indian English) and **8 European languages** (French, German, Spanish, Italian, Portuguese, Dutch, Polish, UK English).
  - Supports live **Web Speech API** voice dictation and generates localized read-aloud hang-up scripts alongside matching national cybercrime helplines.
- **Full-Screen Accessible Panic Mode**
  - One-tap emergency mode with 8 large, high-contrast tactic checkboxes (zero typing required), an instant full-bleed **HANG UP** or **BE CAREFUL** screen, a calm breath prompt, a read-aloud hang-up sentence, and 1-tap WhatsApp family alert sharing.
- **Direct Government of India Alert Hub**
  - One-tap calling for **1930** (National Cyber Crime Helpline) and **112** (Emergency).
  - Direct links to **cybercrime.gov.in** and **Sanchar Saathi (Chakshu)** for reporting suspected fraud communications.
  - **1-Click Copy Incident Report Packet Builder** that auto-populates scanned caller details, detected tactics, and timestamps for rapid Golden Hour reporting.
- **Fluid Liquid Glass UI**
  - Warm off-white/cream Liquid Glass aesthetic (`#FAF7F2`) with a Dark Liquid Glass theme toggle, animated liquid-particle canvas, zero-wrap live multilingual scam ticker, and WCAG AA contrast.
- **Dual-Channel SMS & Email OTP Account & Scan History**
  - Built-in signup/login flow with 6-digit SMS & Email OTP verification (including an interactive demo delivery inbox), personal scan history tracking, and automatic pre-filling of the Government Incident Report Packet.

---

## Privacy & Architecture

- **Zero-Backend Single-File Deployment:** Built in pure HTML5, CSS3, and vanilla JavaScript (`index.html`) with zero external build dependencies—runs instantly on GitHub Pages, Vercel, or Netlify.
- **Local-First & Zero Tracking:** All language detection, scam scoring, and session state run locally in the browser (`localStorage`). No user messages, phone numbers, or audio are sent to external servers or logged.

---

## Quick Start

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/karangoyal1975/Promptwars.git](https://github.com/karangoyal1975/Promptwars.git)
   cd Promptwars
