<div align="center">

# 🧠 Cortan v2.0

### Enterprise Multi-tenant AI SaaS Platform
*Plataforma Corporativa SaaS con Inteligencia Artificial*

**🌐 English** | [🇪🇸 Español](#-español)

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=18&pause=1000&color=A855F7&center=true&vCenter=true&width=700&lines=Multi-tenant+Architecture+%2B+AI+Agents;Offline+Vector+Sync+(pgvector);Granular+RBAC+%2B+God-Mode+System;WebAuthn+%2B+Stripe+%2B+Twilio+%2B+WhatsApp" alt="Typing SVG" />
</p>

[![Status](https://img.shields.io/badge/Status-In%20Development-A855F7?style=for-the-badge)](#)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](#)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](#)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](#)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](#)
[![License](https://img.shields.io/badge/Source%20Code-Private-red?style=for-the-badge&logo=github&logoColor=white)](#)

> ⚠️ **Showcase only — Source code is proprietary and private.**
> Contact me directly for a live demo or technical discussion.

</div>

---

## 🎯 What is Cortan?

**Cortan v2.0** is a production-grade multi-tenant SaaS platform for corporate environments. It provides an AI-powered operational dashboard that delegates complex workflows to autonomous agents, manages granular access control, and integrates deeply with payment, communication, and security systems.

Built entirely by a single 18-year-old developer. Every layer — from DB schema to UI — designed for enterprise scale.

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      CORTAN v2.0                            │
│                                                             │
│  ┌──────────────┐   ┌──────────────┐   ┌───────────────┐   │
│  │  Next.js 16  │   │   Supabase   │   │   Firebase    │   │
│  │  App Router  │◄─►│  PostgreSQL  │   │  Auth+Store   │   │
│  │  React 19    │   │  + pgvector  │   │  Firestore    │   │
│  └──────┬───────┘   └──────┬───────┘   └──────┬────────┘   │
│         │                  │                  │            │
│  ┌──────▼──────────────────▼──────────────────▼─────────┐  │
│  │                  AI AGENT LAYER                      │  │
│  │     Gemini AI · Local LLMs (Ollama) · pgvector       │  │
│  │         Autonomous Agents · God-Mode System          │  │
│  └──────────────────────────────────────────────────────┘  │
│         │                                                  │
│  ┌──────▼───────────────────────────────────────────────┐  │
│  │                  INTEGRATIONS                        │  │
│  │  Stripe · Twilio Voice · WhatsApp · WebAuthn         │  │
│  │  Google APIs · Resend · QStash · Playwright · rrweb  │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## ⚡ Core Features

### 🔐 Security & Access Control
- **Granular RBAC** — Role-Based Access Control with multi-tenant isolation per `taller_id`
- **God-Mode System** — Privileged `system-agent` role for full AI automation
- **WebAuthn** — Passwordless biometric authentication (fingerprint/face ID)
- **Row Level Security (RLS)** — Supabase policies enforced at the database layer

### 🤖 AI Integration
- **Autonomous Agent Orchestration** — Delegates corporate workflows to AI sub-agents
- **pgvector (offline sync)** — Vector embeddings for semantic search and persistent memory
- **Gemini AI SDK** — Multi-modal reasoning, document analysis, structured output
- **Local LLM fallback** — Ollama integration (`qwen2.5-coder`) for cost optimization

### 💼 Business Layer
- **Stripe** — Subscription management, webhook payment processing
- **Twilio** — Voice calls and SMS automation
- **WhatsApp Microservice** — Business messaging via Baileys
- **Resend + Nodemailer** — Transactional email system

### 📊 Data & Analytics
- **React Flow** — Visual workflow builder
- **Lightweight Charts** — Real-time financial dashboards
- **Three.js + R3F** — 3D data visualizations
- **rrweb** — Session recording for UX analytics and QA

---

## 🛠️ Full Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Frontend** | Next.js 16 (App Router), React 19, Framer Motion, Three.js |
| **Backend** | Next.js API Routes, Node.js, PostgreSQL (`pg`) |
| **Database** | Supabase (PostgreSQL + pgvector), Firebase (Firestore) |
| **AI** | Gemini AI SDK, Vercel AI SDK, Ollama (Local LLMs) |
| **Auth** | Firebase Auth, WebAuthn (SimpleWebAuthn), JWT |
| **Payments** | Stripe, Stripe Webhooks |
| **Comms** | Twilio Voice, WhatsApp (Baileys), Resend, Nodemailer |
| **Testing** | Vitest, Playwright, Testing Library |
| **DevOps** | Docker, Vercel, Firebase Hosting |

---

<details>
<summary>🇪🇸 Español</summary>

<br>

## 🎯 ¿Qué es Cortan?

**Cortan v2.0** es una plataforma SaaS multi-tenant de nivel de producción para entornos corporativos. Proporciona un dashboard operativo impulsado por IA que delega flujos de trabajo complejos a agentes autónomos, gestiona control de acceso granular, y se integra con sistemas de pagos, comunicaciones y seguridad.

Desarrollada completamente por un solo desarrollador de 18 años. Cada capa — desde el esquema de base de datos hasta la UI — diseñada para escala empresarial.

## 🏗️ Arquitectura

```
Next.js 16 (App Router) ←→ Supabase (PostgreSQL + pgvector) + Firebase
           ↓
    Capa de Agentes IA (Gemini, Ollama, God-Mode System)
           ↓
Integraciones: Stripe · Twilio · WhatsApp · WebAuthn · Google APIs
```

## ⚡ Características Principales

- 🔐 **RBAC Granular** — Control de acceso por roles con aislamiento multi-tenant
- 🤖 **Orquestación de Agentes IA** — Delega flujos de trabajo a sub-agentes autónomos
- 🧬 **pgvector (sync offline)** — Embeddings vectoriales para búsqueda semántica y memoria
- 💳 **Stripe** — Gestión de suscripciones y pagos con webhooks
- 📱 **WhatsApp Microservice** — Mensajería empresarial vía Baileys
- 🛡️ **WebAuthn** — Autenticación biométrica sin contraseña
- 📊 **Three.js + React Flow** — Visualizaciones 3D y constructores de flujos visuales

## 📫 Solicitar Demo

El código fuente es privado. Para demostraciones en vivo o discusiones técnicas:

[![Email](https://img.shields.io/badge/Contáctame-cortezurreajuanalberto%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:cortezurreajuanalberto@gmail.com)

</details>

---

## 📫 Request a Demo

[![Email](https://img.shields.io/badge/Email%20Me-cortezurreajuanalberto%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:cortezurreajuanalberto@gmail.com)
[![GitHub](https://img.shields.io/badge/Portfolio-Juan23456788977-000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Juan23456788977)
[![PasantConnect](https://img.shields.io/badge/See%20Also-PasantConnect-3ECF8E?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Juan23456788977/PasantConnect)

---

<div align="center">
  <i>Built by <strong>Juan Alberto Cortez Urrea</strong> — 18 y/o, Caracas, Venezuela 🇻🇪</i><br/>
  <i>"I don't follow roadmaps. I build them."</i>
</div>
