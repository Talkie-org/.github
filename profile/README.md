<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=36&pause=1000&color=5865F2&center=true&vCenter=true&width=500&lines=🎙️+Talkie;Real-Time+Communication;Built+for+Production" alt="Talkie" />
</p>

<p align="center">
  <b>A production-grade, real-time communication platform inspired by Discord</b><br/>
  <sub>Built with modern technologies and professional software engineering practices</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socket.io&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
</p>

---

## 🌟 What is Talkie?

**Talkie** is a feature-rich, Discord-like communication platform built from the ground up as a full-stack project. It demonstrates professional-level software engineering practices including **event-driven architecture**, **multi-database persistence**, **real-time WebSocket communication**, **role-based access control (RBAC)**, and a **modern React UI**.

---

## 🏗️ Architecture Overview

```
┌──────────────────┐         ┌──────────────────────────────────────┐
│                  │  REST   │           NestJS API Server          │
│   React SPA      │◄───────►│                                      │
│   (Chakra UI)    │  WS     │  Auth · Servers · Channels · Messages│
│                  │◄───────►│  Roles · Friends · Notifications     │
└──────────────────┘         └───────┬──────┬──────┬───────┬───────┘
                                     │      │      │       │
                                     ▼      ▼      ▼       ▼
                               ┌────────┐┌──────┐┌─────┐┌──────────┐
                               │Postgres││Mongo ││Redis││Prometheus│
                               │ (Core) ││(Audit)││(Q/P)││(Metrics) │
                               └────────┘└──────┘└─────┘└──────────┘
```

---

## 📦 Repositories

| Repository | Description | Stack |
|------------|-------------|-------|
| [**Talkie-Backend**](https://github.com/Talkie-org/Talkie-Backend) | REST + WebSocket API server with 17 domain modules | NestJS 11 · TypeORM · Socket.IO · BullMQ · Passport · Winston |
| [**Talkie-Frontend**](https://github.com/Talkie-org/Talkie-Frontend) | Single-page application with real-time chat interface | React 17 · Vite · Chakra UI · Framer Motion · Socket.IO Client |

---

## 🚀 Key Features

<table>
<tr>
<td width="50%">

### 🔐 Authentication & Security
- JWT with access/refresh token rotation
- Google OAuth 2.0 with account linking
- TOTP-based Two-Factor Authentication
- Redis-backed rate limiting
- Secure password reset via email

</td>
<td width="50%">

### 💬 Real-Time Communication
- Instant messaging via WebSocket
- Threaded conversations & replies
- Emoji reactions with live sync
- Typing indicators
- File attachments with image compression

</td>
</tr>
<tr>
<td width="50%">

### 🏠 Servers & Channels
- Server creation, discovery & invites
- Text channels with categories
- Direct messages (1-on-1)
- Permission-based channel visibility
- Unread message tracking

</td>
<td width="50%">

### 📊 Infrastructure
- Prometheus metrics + Grafana dashboards
- Winston structured logging with rotation
- BullMQ email queue with retry logic
- MongoDB audit trail
- Scheduled CRON retention jobs

</td>
</tr>
</table>

---

## 🔧 Tech Stack at a Glance

### Backend
| Layer | Technologies |
|-------|-------------|
| **Framework** | NestJS 11 · TypeScript 5 |
| **Databases** | PostgreSQL (TypeORM) · MongoDB (Mongoose) · Redis (ioredis) |
| **Auth** | Passport.js · JWT · bcrypt · otplib (TOTP) · Google OAuth 2.0 |
| **Real-Time** | Socket.IO · EventEmitter2 |
| **Jobs** | BullMQ · @nestjs/schedule (CRON) |
| **Security** | CASL (RBAC) · @nestjs/throttler · class-validator |
| **Observability** | Winston · prom-client · Prometheus · Grafana · Loki |
| **Email** | Nodemailer · Handlebars templates |
| **Files** | Multer · Sharp (WebP compression) |

### Frontend
| Layer | Technologies |
|-------|-------------|
| **UI** | React 17 · Chakra UI · Framer Motion · Emotion |
| **Build** | Vite 2 · TypeScript 4 |
| **Routing** | React Router 5 (auth-protected routes) |
| **Real-Time** | Socket.IO Client |
| **Typography** | Sora (self-hosted via @fontsource) |

---

## 🚀 Quick Start

```bash
# Clone both repos
git clone https://github.com/Talkie-org/Talkie-Backend.git backend
git clone https://github.com/Talkie-org/Talkie-Frontend.git frontend

# Start the backend (requires PostgreSQL, MongoDB, Redis)
cd backend && cp .env.example .env && npm install && npm run start:dev

# Start the frontend
cd ../frontend && npm install && npm run dev
```

| Service | URL |
|---------|-----|
| Backend API | `http://localhost:3000` |
| Frontend App | `http://localhost:3001` |
| Prometheus | `http://localhost:9090` |
| Grafana | `http://localhost:3001` |

---

<p align="center">
  Built with ❤️ and a passion for real-time communication
</p>
