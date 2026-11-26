<div align="center">

# Hi, I'm Marco 👋

### Software Engineer — .NET & React, building distributed systems that stay standing in production

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Marco_Willian_Bailer-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/marcowillianbailer/)
[![Email](https://img.shields.io/badge/Email-marcowcandido%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:marcowcandido@gmail.com)
[![Open to remote](https://img.shields.io/badge/Open_to-Remote-2ea44f)](#)

</div>

---

## About me

I'm a Software Engineer with 5+ years shipping distributed .NET/C# and React systems end-to-end — from architecture decisions to what's actually running in production, most of it inside regulated, high-transaction environments like point-of-sale, tax compliance, and controlled-substance tracking, where "close enough" isn't an option.

I care as much about what happens after git push as before it — deploying, watching logs, knowing when a metric quietly drifting is the first sign of a problem nobody's reported yet. That instinct is also what keeps maintenance fast: I'd rather understand why something breaks than patch around it, which usually means the fix doesn't come back in three weeks.

None of this replaces curiosity, though — most of what's in this profile exists because I wanted to know how the piece actually worked underneath, not because a project required it.

> I may not know how to do it yet, but I know how to dig around.

---

## Skills

**Backend & Auth**

![.NET / C#](https://img.shields.io/badge/.NET_%2F_C%23-9%2F10-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-9%2F10-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Entity Framework](https://img.shields.io/badge/Entity_Framework-9%2F10-512BD4?style=flat-square)
![OAuth2 / OIDC / OpenIddict](https://img.shields.io/badge/OAuth2_%2F_OIDC_%2F_OpenIddict-9%2F10-F78C40?style=flat-square&logo=openid&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-7%2F10-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Python / FastAPI](https://img.shields.io/badge/Python_%2F_FastAPI-6%2F10-3776AB?style=flat-square&logo=python&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-8%2F10-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-8%2F10-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-8%2F10-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-7%2F10-61DAFB?style=flat-square&logo=react&logoColor=black)
![Flutter](https://img.shields.io/badge/Flutter-6%2F10-02569B?style=flat-square&logo=flutter&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-7%2F10-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-8%2F10-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-8%2F10-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-6%2F10-47A248?style=flat-square&logo=mongodb&logoColor=white)

**Cloud, DevOps & Infra**

![Docker](https://img.shields.io/badge/Docker-8%2F10-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-8%2F10-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-6%2F10-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-5%2F10-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-7%2F10-009639?style=flat-square&logo=nginx&logoColor=white)

**Architecture & Practices**

![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-8%2F10-6E4C1E?style=flat-square)
![Microservices](https://img.shields.io/badge/Microservices-8%2F10-6E4C1E?style=flat-square)
![SOLID](https://img.shields.io/badge/SOLID-9%2F10-6E4C1E?style=flat-square)
![xUnit / Jest](https://img.shields.io/badge/xUnit_%2F_Jest-7%2F10-25A162?style=flat-square)

*(Scale: 1 = basic exposure, 10 = production-grade, would teach it.)*

---

## What I'm building

These are independent services, not a monolith split into pieces — each one runs on its own, and none of them needs another to boot. sharklock is the one exception in terms of usage: it doesn't depend on anything else, but every other service depends on it for authentication. Beyond that, nutra stands on its own and nutra-app consumes it; text-voice-api stands on its own and voice-app consumes it. A separate nginx project sits in front of all of them as the reverse proxy that puts everything behind one domain.

```
                         ┌────────────────┐
                         │    sharklock   │
                         │ (identity IdP) │
                         └────────┬───────┘
                    every service below trusts
                        its tokens independently
              ┌──────────────────┴──────────────────┐
              ▼                                     ▼
      ┌───────────────┐                     ┌────────────────┐
      │     nutra     │                     │ text-voice-api │
      │     (API)     │                     │  (voice AI)    │
      └───────▲───────┘                     └────────▲───────┘
              │ consumed by              consumed by │
      ┌───────┴────────┐                 ┌───────────┴────┐
      │   nutra-app    │                 │   voice-app    │
      │   (client)     │                 │   (client)     │
      └────────────────┘                 └────────────────┘

                    ┌───────────────────────────┐
                    │   nginx (reverse proxy)   │
                    │  routes all of the above  │
                    │      behind one domain    │
                    └───────────────────────────┘
```

**ALL CURRENTLY OFF**

### 🔐 [sharklock](https://github.com/MarcoBailer/shark-lock)
Multi-tenant identity server — OAuth 2.0 / OIDC, social login per customer, 2FA, audit trail, admin panel. The auth layer every other project here trusts instead of reimplementing.
`.NET 9` `OpenIddict` `PostgreSQL` `Blazor`

### 🥗 [nutra](https://github.com/MarcoBailer/nutra-api)
Nutrition API for Brazilian food — ~70k foods searched across 4 sources in parallel, BMR calculators with literature citations (Mifflin-St Jeor, Harris-Benedict, Katch-McArdle), meal plans and clinical assessments for dietitians.
`.NET 9` `EF Core` `PostgreSQL` `OIDC`

### 📟 [nutra-app](https://github.com/MarcoBailer/nutra-frontend)
The client for nutra — a Fallout Pip-Boy-styled nutrition tracker where patient and dietitian share the same data. BFF proxy keeps the access token server-side, never in the browser.
`Next.js 16` `React 19` `Tailwind` `Auth.js`

### 🗣️ [text-voice-api](https://github.com/MarcoBailer/text_voice_api)
Self-hosted voice AI pipeline — TTS via Coqui XTTSv2, STT via faster-whisper, voice cloning from a handful of samples, and conversation via Gemini, all running on my own GPU with tiered credits and rate limiting.
`Python` `FastAPI` `PyTorch` `CUDA`

### 🎙️ [voice-app](https://github.com/MarcoBailer/voice-synth-frontend)
The interface for text-voice-api — chat with audio replies, in-browser voice cloning, visible credits, and errors that actually explain what went wrong.
`Next.js 16` `React 19` `React Compiler` `Auth.js`

### 🌐 [web-curriculo](https://github.com/MarcoBailer/web-curriculo)
My personal website/CV, built to be the front door to everything above.

---

## Experience

| Role | Company | When |
|---|---|---|
| Software Engineer | **ClickMenos** | Jul 2022 – Present |
| Software Engineer | **Zetti Tech** (parallel) | Jun 2025 – Oct 2025 |
| Software Engineer | **Consult&Tech** (parallel) | Feb 2024 – Oct 2024 |
| Engineer Intern | **Sittax Inteligência Tributária** | Mar 2021 – Jul 2021 |

At ClickMenos I'm the team's technical reference point — architecture calls, code review, and mentoring 3 engineers — while owning delivery of new features end-to-end. At Zetti Tech I built core POS logic and a regulatory-compliance module (SNGPC) with zero tolerance for silent failure.

---

<div align="center">

**Federal University of Goiás (UFG)** — Computer Engineering, expected 2028
📍 Open to remote · 🌐 English (C2) · 🇧🇷 Portuguese (native)

</div>
