# MaaAi (माई) — Voice-First AI Maternal Health Companion
 
> **Because motherhood deserves a caring voice.**
 
A voice-first, multilingual AI companion that delivers trusted maternal and child health guidance to pregnant women, new mothers, and families in underserved India — from pregnancy through infant care (0–2 years).
 
🔗 **Live MVP:** [maaai.in](https://www.maaai.in/) 🔗 **Demo Video:** [Demo](https://drive.google.com/file/d/1xTYQ9Q8MBi329I_A2QPEiAWhtXJJ6WlH/view?usp=sharing)
 
> **Product Management Capstone Project** · BITS School of Management (BITSoM) · 2026
 
---
 
## The Problem
 
In India, thousands of women face preventable risks during pregnancy and early motherhood — not because healthcare doesn't exist, but because reliable, timely, understandable information doesn't reach them.
 
- Health guidance is shared verbally, often mixed with myths and fear.
- Medical instructions are complex, text-heavy, and in unfamiliar languages.
- Access to doctors is limited, and ASHA workers are overburdened (1 worker per ~400–1,200 women).
- Family decisions are often made by elders who may lack accurate information.
The result: danger signs are ignored, checkups are missed, and help is sought too late. India's Maternal Mortality Ratio (~97 per 100,000 live births) still sits above the SDG target of <70 by 2030.
 
---
 
## The Solution
 
MaaAi is a voice + text AI companion delivering personalized, government-aligned maternal and child health guidance in local languages. It meets women where they are — through the channel India already trusts: **voice.**
 
**Pregnancy → Delivery → Postpartum → Infant Care (0–2 years)**
> Scope: education, reminders, and triage only — **no diagnosis or prescription.**
 
---
 
## Key Features (MVP)
 
| Feature | What it does |
|---|---|
| 🗣️ **Voice Maternal Health Guidance** | Pregnancy-stage-specific audio guidance in local languages, replayable and low-literacy friendly |
| 💬 **AI Chatbot Q&A** | Two-way conversational answers to maternal and newborn health questions, grounded in an approved knowledge base |
| 🩺 **AI Symptom Triage** | Educational symptom guidance and escalation recommendations — identifies danger signs, never diagnoses |
| 📅 **Smart Reminders** | ANC appointments, vaccinations, and medication/supplement nudges linked to pregnancy stage |
| 🤰 **Pregnancy Weekly Tracker** | Week-by-week updates on baby development and what to expect |
| 📂 **Medical Records + Offline Access** | Locally stored records and essential content available in low-connectivity areas |
| 👩‍⚕️ **Role-Based Access for ASHA Workers** | Dedicated permissions so frontline workers can support mothers during home visits |
| 🚨 **SOS & Nearest Facility** | Emergency contact alerts, GPS, and nearby hospital discovery |
 
---
 
## Tech Stack
 
| Layer | Technology |
|---|---|
| **Frontend / Hosting** | Vite · Vercel Serverless · TypeScript |
| **AI / LLM** | Google AI Studio (Gemini) with search grounding + enforced JSON schemas |
| **Voice (TTS/STT)** | ElevenLabs |
| **Maps** | Google Maps (nearest facility) |
| **Design** | Figma (WCAG 2.1 AA accessibility) |
| **QA / AI Safety** | Promptfoo adversarial evals · TypeScript lint/type gates · CI/CD via GitHub → Vercel |
| **Delivery** | Agile / Scrum · Jira · Confluence |
 
**Safety-first architecture:** server-side API key injection, model failover with exponential backoff, and clinician-approved static fallbacks when the AI is rate-limited or offline.
 
---
 
## Market Opportunity
 
| Segment | Definition | Users | Revenue Potential |
|---|---|---|---|
| **TAM** | Total pregnancies in India | ~25M | ₹3,750 Cr |
| **SAM** | Rural + urban-slum focus regions | ~16M | ₹2,400 Cr |
| **SOM** (3–5 yrs) | Realistic capture via partnerships | ~1.6M | ₹240 Cr |
 
**Business model:** B2G / B2NGO subscription at **₹150/user/year** (~₹10–15/month per mother), validated against the government's Kilkari programme (12.2M maternal-health subscribers).
 
**North Star Metric:** % of women receiving timely, actionable guidance before a preventable health complication occurs.
 
---
 
## Responsible AI & Ethics
 
- **Non-diagnostic by design** — no diagnosis, no prescriptions, no dosages.
- **Mandatory escalation** — red-flag symptoms (bleeding, severe headache, reduced fetal movement) bypass conversation and direct users to immediate care.
- **Human-in-the-loop** — positioned as a companion to ASHA workers and clinicians, not a replacement.
- **DPDP-compliant** — sensitive health data stays local unless explicit consent is given.
- **Culturally neutral** — plain language, multi-dialect support, empathetic voice pacing.
---
 
## My Contributions
 
As a core contributor on a 5-member team, I owned:
 
- **Research & discovery** — problem signals, ideation, and PRD authoring
- **Market & feasibility** — TAM/SAM/SOM, demand forecasting, funding/cost estimation, unit-of-sale
- **Users & experience** — personas, user stories, user journeys, wireframes, and Jira backlog ownership
- **Strategy & brand** — STP, brand positioning, logo design, risk & mitigation, and success metrics
---
 
## Team
 
Anish Raut · Grusha Madhrani · Praneet Parameshwar · Pragya Tiwari · Shalini Das
 
---
 
## Disclaimer
 
MaaAi is an educational strategy-and-design capstone project. It is **not a medical device** and does not provide diagnosis, prescriptions, or treatment. Always consult a qualified healthcare professional.
