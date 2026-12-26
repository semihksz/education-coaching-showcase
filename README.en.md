[🇹🇷 Türkçe](README.md) | 🇬🇧 English

# Education and Coaching Platform

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-149ECA?style=for-the-badge&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=white) ![LiveKit](https://img.shields.io/badge/LiveKit-1F2937?style=for-the-badge) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) 

## 📌 Overview

A large-scale education platform for student coaching and guidance, with **web and mobile clients, video-call infrastructure and its own release tooling**.

## 📊 Scale

| 2,000+ files | 850+ Go files | 900+ TypeScript files | 800+ test files |
| :---: | :---: | :---: | :---: |

## 📈 Development statistics

| 340+ pull requests | 175+ issues | 230+ active branches |
| :---: | :---: | :---: |

## 🧩 Components

| Component | Responsibility | Technology |
| --- | --- | --- |
| Backend | Main API and business layer | Go, chi, PostgreSQL |
| Web | Browser interface | React 18, TypeScript, Vite |
| Mobile | iOS and Android client | React Native |
| Calls | Real-time video calls and recording | LiveKit, Egress, Redis, WebRTC |
| Release panel | Tool for building and releasing versions | Go, React |
| Infrastructure | Environment definitions and delivery | Docker, Helm, GitHub Actions |

## 🛠️ Tech stack

| Area | Tools |
| --- | --- |
| Backend | Go, chi, pgx, JWT, TOTP |
| Web | React, React Router, React Hook Form, Zod, Radix UI, TipTap, FullCalendar, Recharts, PDF.js |
| Mobile | React Native, React Navigation, Reanimated, Gesture Handler |
| Real time | LiveKit, WebRTC, Redis |
| Documents | Excelize, gofpdf |
| Testing and quality | Go testing, Vitest, Jest, ESLint, Prettier |
| DevOps | Docker, Kubernetes (Helm), GitHub Actions |

## ⚙️ Engineering approach

- Continuous integration with GitHub Actions
- Separate release pipelines for staging and production
- Kubernetes deployment defined with Helm
- Extensive automated tests on backend and frontend

## 🔄 Development and release process

```mermaid
flowchart LR
    A[Issue] --> B[Development] --> C[Pull request] --> D[Review and testing] --> E[Staging] --> F[Production]
```

| Stage | What happens |
| --- | --- |
| Planning | Work is defined and an issue is opened |
| Development | The change is made on a separate branch |
| Quality control | The pull request is tested |
| Staging | The change is verified in a production-like environment |
| Production | The approved version is released |

## 👤 My role: Technical Team Lead

I managed the flow from defining the work to putting it live:

- **Planning:** Turning needs into issues
- **Quality control:** Testing pull requests
- **Staging releases:** Deploying changes to staging and verifying them
- **Production releases:** Shipping approved versions

---

> 🔒 This is a private codebase. Source code, business logic and client information are not shared.
