# ⚡ PROMPT BATTLE — GDGoC DevFest Gaza 2026

### Interactive AI Prompt Engineering Arena & Real-Time Cloud Leaderboard

[![GDGoC](https://img.shields.io/badge/GDGoC-Al--Aqsa%20University-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://github.com/GDGoC-AL-AQSA) [![Event](https://img.shields.io/badge/DevFest-Gaza%202026-EA4335?style=for-the-badge&logo=googlecloud&logoColor=white)](https://github.com/GDGoC-AL-AQSA) [![Database](https://img.shields.io/badge/Database-Supabase%20Cloud-34A853?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com) [![Architecture](https://img.shields.io/badge/Architecture-Client--Side%20SPA-FBBC04?style=for-the-badge&logo=javascript&logoColor=black)](#) [![Deployment](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-22c55e?style=for-the-badge&logo=github&logoColor=white)](https://gdgoc-al-aqsa.github.io/Prompt-Battle/)

---

## 📖 Overview

**Prompt Battle** is an interactive, gamified software platform designed and developed exclusively for **DevFest Gaza 2026**, organized by **Google Developer Groups on Campus (GDGoC) at Al-Aqsa University**.

The platform turns prompt engineering from a passive concept into a competitive technical arena. Competitors are given real-world technical problems and a strict **3-minute countdown** to craft precision-engineered prompts. An automated **AI Evaluator Agent** grades their input across core software engineering standards and streams results live to a cloud-synced **Supabase Leaderboard**.

---

## 🔄 Interactive Workflow

> ### 1️⃣ Arena Entry & Registration 🌐
>
> Competitor enters their nickname and joins the challenge lobby.
>
>     ⬇️

> ### 2️⃣ Challenge Mode Selection 🎯
>
> Competitor unlocks their mission through one of two modes:
>
> * **🎲 Spin the Wheel:** Randomized track selection via high-DPI Retina Canvas.
> * **🎯 Manual Choice:** Direct selection from 6 specialized university tracks.
>
>     ⬇️

> ### 3️⃣ Mission Briefing 📋
>
> The system unlocks specific engineering problem details, required features, and grading constraints.
>
>     ⬇️

> ### 4️⃣ The 3-Minute Battle Arena ⏱️
>
> Active prompt drafting against a strict 180-second countdown with native Web Audio sound effects.
>
>     ⬇️

> ### 5️⃣ Automated AI Agent Evaluation ⚡
>
> The heuristic engine audits the submitted prompt across 4 strict pillars (0–100 Pts):
>
> * **Anti-Gibberish Check:** Random or short text (< 5 words) ➔ `Score: 0 Pts`
> * **Role & Context (25 Pts)** + **Specs (25 Pts)** + **Constraints (25 Pts)** + **Output Format (25 Pts)**
>
>     ⬇️

> ### 6️⃣ Supabase Cloud Persistence ☁️
>
> Verified scores and feedback are streamed instantly to the cloud PostgreSQL database and tagged with the active round.
>
>     ⬇️

> ### 7️⃣ Real-Time Leaderboard 🏆
>
> Cross-device live score updates with instant toggle between:
>
> * **🎯 Current Round View:** Shows only contenders in the active batch.
> * **🌍 All-Time Standings:** Shows top scores from the entire festival day.

---

## 📸 Visual Showcase

<div align="center">

### 1. Main Lobby & High-DPI Retina Wheel

<img src="IMG1.jpg" alt="Main Lobby" width="85%" /><br> <img src="IMG3.jpg" alt="High-DPI Retina Wheel" width="85%" /><br> <sub><em>Main lobby featuring the high-resolution vector canvas wheel for randomized track selection.</em></sub>

---

### 2. Multi-Disciplinary Manual Track Selector

<img src="IMG2.jpg" alt="Manual Track Selection" width="85%" /><br> <sub><em>Manual track cards tailored for diverse university faculties.</em></sub>

---

### 3. The 3-Minute Battle Arena & Dynamic Timer

<img src="IMG4.jpg" alt="Battle Arena View 1" width="85%" /><br> <img src="IMG5.jpg" alt="Battle Arena View 2" width="85%" /><br> <img src="IMG7.jpg" alt="Battle Arena View 3" width="85%" /><br> <sub><em>Real-time countdown timer, live character counter, and prompt workspace.</em></sub>

---

### 4. AI Agent Evaluation & Strict Rubric Breakdown

<img src="IMG8.jpg" alt="Score Breakdown" width="85%" /><br> <sub><em>Objective scoring out of 100, anti-gibberish detection, and technical feedback.</em></sub>

---

### 5. Real-Time Cloud-Synced Leaderboard

<img src="IMG10.jpg" alt="Live Leaderboard" width="85%" /><br> <sub><em>Instant cross-device score display powered by Supabase Cloud.</em></sub>

---

### 6. PIN-Protected Admin Panel & Rounds Management

<img src="IMG9.jpg" alt="Admin Dashboard View 1" width="85%" /><br> <img src="IMG6.jpg" alt="Admin Dashboard View 2" width="85%" /><br> <sub><em>Secret organizer modal for managing tournament rounds without data loss.</em></sub>

---

### 7. Supabase Cloud Database Architecture

<img src="IMG11.jpg" alt="Supabase Database" width="85%" /><br> <sub><em>Relational <code>leaderboard</code> table schema with round tracking.</em></sub>

---

### 8. Full Mobile Responsiveness & Instant Bilingual Toggle

<img src="IMG12.jpg" alt="Mobile & Language Toggle" width="85%" /><br> <sub><em>Seamless switching between English (LTR) and Arabic (RTL) interfaces.</em></sub>

</div>

---

## 🌟 Key Technical Features

### 1. Real-Time Cloud Database Integration (Supabase)

* **Live Cross-Device Sync:** Powered by **Supabase PostgreSQL** via official REST endpoints. Scores submitted from attendee smartphones or kiosk laptops appear instantly across all projector screens.
* **Offline-First Resilience:** Engineered with a fault-tolerant fallback mechanism. If venue internet drops, the system seamlessly routes score persistence to browser `localStorage` without interruption.
* **Client-Side Security:** Built using the public anonymous publishable key (`sb_publishable_...`) with open insert/read policies, eliminating the need to expose private server secrets.

### 2. Non-Destructive Rounds Management (Soft-Reset System)

* **Zero Data Loss:** Traditional systems clear screens by executing destructive database `DELETE` queries. Prompt Battle introduces an enterprise **Rounds Architecture**.
* **Batch Segmentation:** Organizers can trigger `Start Next Round` via the admin dashboard. The active round counter increments (`round = round + 1`), clearing the active display for the next batch of students while keeping past records safely archived in the cloud.
* **Dual-View Leaderboard:**
  * **Current Round View (`🎯`):** Displays only players in the active tournament batch.
  * **All-Time Standings (`🌍`):** Aggregates and ranks every competitor from the entire day to determine grand prize winners.
* **Protected Admin Modal:** Restricted via secure PIN code (`gdg2026`) directly from the UI.

### 3. Strict Heuristic AI Evaluator & Anti-Gibberish Engine

* **True Zero Baseline:** Starts grading at 0 points. Random text (e.g., `asdasdasd`) or submissions under 5 words are immediately flagged, resulting in a strict zero score.
* **Standardized 4-Pillar Engineering Rubric (100 Pts Total):**
  * `Role & Persona (25 Pts)`: Detects senior engineering personas and contextual definitions.
  * `Task & Specifications (25 Pts)`: Evaluates depth, clarity, and feature requirements.
  * `Constraints & Security (25 Pts)`: Rewards explicit security handling (SQLi, sanitization), responsiveness, and edge-case boundaries.
  * `Output Format (25 Pts)`: Audits explicit constraints on delivery format (JSON, single-file HTML, markdown).

### 4. Zero-Asset Sound Synthesizer (Web Audio API)

* Uses the native browser **Web Audio API** to synthesize all sound effects mathematically in real-time.
* Generates crisp wheel tick sounds, tactile button clicks, and celebration chimes without loading external `.mp3` files, ensuring 100% offline audio reliability.

### 5. Multi-Disciplinary Mission Bank

Supports 6 diverse university tracks:

1. 🤖 **AI & Autonomous Agents:** Building Python pipelines and research agents.
2. 🛡️ **Cybersecurity:** Auditing login scripts against SQL Injection and data leaks.
3. 🏛️ **Architecture & Sustainable Design:** Designing climate-resilient, solar-efficient concepts.
4. 💊 **Pharmacy & Clinical Health:** Building drug-to-drug interaction checkers.
5. 💼 **Business & Freelance Proposals:** Engineering high-converting proposals for Upwork/Fiverr.
6. 🎓 **Education & Gamified Learning:** Developing gamified STEM lesson plans.

### 6. Full Bilingual Architecture (English & Arabic)

* Features an instant top-nav language toggle.
* Automatically mirrors the entire layout and typography between **English (LTR)** and **Arabic (RTL)** with specialized typography (Cairo & Plus Jakarta Sans).

---

## 🛠️ Architecture & Tech Stack

```
┌─────────────────────────────────────────────────────────────┐
│                    PROMPT BATTLE SPA                        │
│                                                             │
│   ┌───────────────┐   ┌─────────────────┐   ┌───────────┐   │
│   │    HTML5      │   │ Pure Inline CSS │   │ VanillaJS │   │
│   │  (Semantic)   │   │  (Zero-CDN CSS) │   │  (ES6+)   │   │
│   └───────────────┘   └─────────────────┘   └───────────┘   │
│                                                             │
│   ┌─────────────────────────┐   ┌───────────────────────┐   │
│   │   Web Audio API Engine  │   │  Canvas Confetti Engine│  │
│   └─────────────────────────┘   └───────────────────────┘   │
└──────────────────────────────┬──────────────────────────────┘
                               │ HTTPS REST
                               ▼
               ┌───────────────────────────────┐
               │    Supabase Cloud Backend     │
               │  - PostgreSQL Realtime Table  │
               │  - Schema: id, name, score,   │
               │    track, round, created_at   │
               └───────────────────────────────┘
```

| Component | Technology | Rationale & Functionality |
| :--- | :--- | :--- |
| **Core Structure** | HTML5 Semantic Elements | Accessible and responsive foundation |
| **Styling Engine** | Self-Contained CSS3 | Pure embedded styling guaranteeing zero render failures offline |
| **Logic & State** | Vanilla JavaScript (ES6+) | Fast client-side execution without build-step overhead |
| **Database** | Supabase (PostgreSQL) | Low-latency cloud persistence and real-time score streaming |
| **Sound Engine** | Web Audio API | Zero-download mathematical waveform sound synthesis |
| **Visual Canvas** | HTML5 Canvas (Retina 2x) | Sharp vector-rendered spinning wheel calibrated for high-DPI screens |

---

## 🚀 How to Run & Deploy

### Local Development:

1. Clone the repository:

   ```bash
   git clone https://github.com/GDGoC-AL-AQSA/Prompt-Battle.git
   ```
2. Navigate to the project folder:

   ```bash
   cd Prompt-Battle
   ```
3. Open `index.html` in your browser, or launch it with the VS Code **Live Server** extension.

### Cloud Deployment (GitHub Pages):

1. Push `index.html` and your screenshots to your public repository on GitHub.
2. In your repo, go to **Settings** ➡️ **Pages**.
3. Under **Branch**, select `main` and root directory `/`, then click **Save**.
4. Your application will be live at:

   ```
   https://gdgoc-al-aqsa.github.io/Prompt-Battle/
   ```

---

## 👩‍💻 Lead Developer & Project Leadership

Designed, engineered, and maintained by:

<div align="left">

### **Eng. Deema AL-Maqadma**

* **Role:** Technical Team Lead & Core Team Member
* **Organization:** Google Developer Groups on Campus (GDGoC) — Al-Aqsa University
* **GitHub Profile:** [👉 @Deema-AL-Maqadma](https://github.com/Deema-AL-Maqadma)

</div>

---

<div align="center"> <sub>Built with passion to empower the student developer community in Gaza 💙🇵🇸</sub><br> <sub>DevFest Gaza 2026 — Google Developer Groups on Campus Al-Aqsa University</sub> </div>
