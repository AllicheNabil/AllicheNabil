# Dr Nabil (Chakib) Alliche

**Pediatrician & Neonatologist (MD, DES) · Physician-Developer · HealthTech & AI**

[LinkedIn](https://www.linkedin.com/in/nabil-alliche-818975197/) · [Email](mailto:allichenabilpediatric@gmail.com)

![C# / .NET](https://img.shields.io/badge/C%23-.NET%208-512BD4?style=flat-square)
![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?style=flat-square&logo=flutter&logoColor=white)
![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-AI%20Agents-1C3C3C?style=flat-square)
![Google Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?style=flat-square&logo=google&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-Cloud%20Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71?style=flat-square&logo=n8n&logoColor=white)

I am a consultant pediatrician and neonatologist with 15+ years of clinical experience — and a developer building medical software and AI agents around the real workflow of the physician. My work sits at the intersection of clinical practice, software engineering and applied AI.

🇫🇷 Version française : [README.fr.md](README.fr.md)

---

## Highlights

- **15+ years in pediatrics & neonatology** — newborn and neonatal care, pediatric emergencies, general pediatrics and pediatric oncology.
- **Founder & lead developer of EasyMed** — an end-to-end medical practice management platform with a native AI assistant.
- **Full-stack builder** — .NET 8 / C# backend, Flutter cross-platform app, Python/FastAPI AI agent, Google Cloud licensed Gemini proxy.
- **Safety-first medical AI** — physician-controlled plan → confirmation → execution workflow, deterministic allergy guardrails, external evaluation.
- **Applied AI & automation** — PubMed literature agent, OCR/medical data extraction agent, n8n workflows and an independent evaluation framework for AI coding agents.

---

## Featured project — EasyMed

![EasyMed](assets/easymed-banner.jpg)

**EasyMed** is a complete medical practice management platform for physicians and their assistants: patient records, consultations, prescriptions, lab and imaging results, appointments, waiting room, accounting and professional bilingual FR/AR PDF documents — with an integrated AI assistant.

### What it does

- **Patient records** — identity, medical/surgical/family history, allergies, growth and anthropometric data, consultations.
- **Care workflow** — prescriptions, lab tests, imaging requests, vaccinations, certificates, referrals and reports with PDF generation.
- **Practice management** — appointments, waiting room, accounting and revenue/expense tracking.
- **AI assistant** — understand a free-text clinical request, build a structured care plan, and execute only the actions confirmed by the physician.
- **Security** — encrypted local databases (SQLite/SQLCipher), per-physician licenses and token quotas managed in Firestore.

### Safety-first AI assistant

The assistant never writes to the patient record without explicit physician validation. The proposed plan stays in `PROPOSED` state until the doctor reviews, unchecks or confirms each action.

| Step 1 — Structured plan, no write before confirmation | Step 2 — Deterministic allergy guardrail |
|---|---|
| ![Plan proposed](assets/easymed-plan.jpg) | ![Allergy guardrail](assets/easymed-allergy-guardrail.jpg) |

![Physician confirmation](assets/easymed-confirmation.jpg)

**How it works**

- The physician's request (e.g. *"weight 15 kg, height 115 cm, fever with acute otitis media…"*) is turned into a structured action plan.
- **Deterministic server-side guardrails** detect conflicts such as a known allergy against a proposed prescription — before any write, with **0 LLM call** added.
- The physician sees every action as a checkable card, can remove any item, then explicitly executes the plan.
- All executed acts are traced in the patient record; nothing is prescribed or recorded behind the physician's back.

### Measured, not claimed

![Benchmarks](assets/easymed-benchmarks.jpg)

Demo scenarios evaluated externally by **agent-evaluator** (strict criteria, patient state checked before/after):

- **21/21** criteria PASS for structured care-plan generation
- **9/9** criteria PASS for confirmation & execution
- **0** LLM/tool errors, **100%** physician-validated actions

### Architecture

```mermaid
flowchart LR
    U[Physician] --> F[Flutter app<br/>Desktop / Web]
    F -->|REST JSON| S[EasyMedServer<br/>.NET 8 · C# · EF Core]
    F -->|POST /api/agent/chat| S
    S -->|POST /chat| A[EasyMedAgent<br/>Python FastAPI · LangGraph ReAct]
    A -->|MCP · stdio| M[MCP patient-server<br/>FastMCP tools]
    M -->|REST| S
    S --> DB[(SQLite / SQLCipher<br/>encrypted local databases)]
    S -->|licensed requests| P[Gemini Proxy<br/>FastAPI · Cloud Run]
    A --> P
    P --> FS[(Firestore<br/>licenses & token quotas)]
    P --> G[Gemini API]
```

- **EasyMedServer** — .NET 8 / C# REST API, Entity Framework Core, encrypted SQLite/SQLCipher, QuestPDF/ScottPlot documents.
- **medical_office_app** — Flutter/Dart desktop & web client, Clean Architecture, BLoC, `Either` error handling.
- **EasyMedAgent** — Python/FastAPI conversational agent using LangGraph ReAct and MCP tools (`open_patient`, `show_patients`, `print_document`, …).
- **Gemini Proxy** — FastAPI on Google Cloud Run: license validation, global token quota, prompt system injection, quota headers.
- **agent-evaluator** — standalone behavioral evaluation framework for AI agents (task delivery, tool usage, reliability, security, regression).

### Tech stack

| Area | Technologies |
|---|---|
| Backend | C#, .NET 8, ASP.NET Core, Entity Framework Core, SQLite/SQLCipher, REST APIs |
| Frontend | Flutter, Dart, BLoC, Clean Architecture; Next.js, React, TypeScript |
| AI & agents | Python, FastAPI, LangChain, LangGraph, Model Context Protocol (MCP), Google Gemini, prompt engineering |
| Cloud & automation | Google Cloud (Cloud Run, Cloud Functions, Firestore), n8n, Git |

---

## More AI & automation work

- **BibliographyApp — PubMed Medical Literature Agent**  
  Medical question → PubMed query (E-utilities) → relevance screening → structured evidence synthesis (PICO/PECO, key points, evidence per article, limits, conclusion) → Google Sheets export. Backend: Python/FastAPI + LangGraph + Gemini; frontend: Flutter desktop with Clean Architecture and BLoC.

- **ThesiEntry Agent — OCR & medical data extraction**  
  FastAPI + LangChain/LangGraph + Gemini agent for OCR and extraction of medical data from documents/images, fuzzy patient matching and automatic upsert into Google Sheets, with OAuth2 and n8n-compatible endpoints.

- **agent-evaluator — AI coding agent evaluation**  
  Independent, reproducible evaluator measuring observable agent behavior (task delivery, constraints, traces, artifacts, tool usage, reliability, security) with benchmarks and regression reports. Evaluates OpenCode through its JSON event stream and EasyMedAgent through its HTTP endpoint.

- **n8n automation suite & Flutter utilities**  
  Automation workflows for medical document scanning, email/photo processing, literature review and data extraction, with Flutter front ends and n8n/LangGraph orchestration.

- **Medical office website**  
  Next.js 16 / React 19 / TypeScript / Tailwind / Framer Motion website for the medical practice.

---

## Clinical background

- **Doctorate in General Medicine (MD)** — Faculty of Medicine, University of Algiers, 2007
- **DES in Pediatrics** — Faculty of Medicine, University of Algiers, 2008–2013
- **Pediatric residency** — Issad Hassani Teaching Hospital, Algiers (2008–2012): neonatal ICU, pediatric ICU, pediatric emergencies, general pediatrics, pediatric oncology
- **Pediatrician-Neonatologist** — El-Afroun Hospital, Blida (2013–2017)
- **General pediatrician** — private practice / outpatient clinic, Algiers (since 2017)

Core areas: newborn and neonatal care, pediatric emergencies, general pediatrics, vaccinations, growth and nutrition follow-up, pediatric oncology, parent education. Core procedures include neonatal endotracheal intubation, bag-mask ventilation, lumbar puncture, peripheral IV placement, pleural and ascitic aspiration, bladder catheterization.

Languages: **Arabic** (native) · **French** (fluent) · **English** (full professional).

---

## Source code & demos

The source code of EasyMed and the projects above is **private** — it is my own work. I am happy to give a live demo or walk through the architecture and code during an interview or on request.

All screenshots above use fictitious demonstration data only.

---

**Open to opportunities in pediatrics / neonatology as well as HealthTech, AI engineering and medical software development.**
