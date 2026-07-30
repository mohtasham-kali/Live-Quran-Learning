# Classroom with Live Video and Audio Sessions

A self-hosted, scalable, multi-tenant Video Classroom & Learning Management System (LMS) built **without any third-party Google or Zoom APIs**. Features self-hosted WebRTC video streaming via LiveKit SFU server, NestJS REST & WebSocket API, Prisma ORM with PostgreSQL, Redis cache, BullMQ task queues, and Next.js 14 App Router UI.

---

## 🛠️ Technology Stack Matrix

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Next.js 14 (App Router) + React 18 |
| **UI & Design** | Custom Vanilla Glassmorphism + Tailwind CSS + Lucide Icons |
| **Backend API** | NestJS 10 (TypeScript) |
| **Database & ORM** | PostgreSQL 15 + Prisma ORM |
| **Auth & Storage** | Supabase Auth compatible / JWT + Local Storage Manager |
| **Realtime WebSockets** | Socket.IO + NestJS Gateway |
| **Video Engine** | Self-Hosted LiveKit SFU WebRTC Server |
| **Cache & Queue** | Redis 7 + BullMQ Queue Processor |
| **Reverse Proxy** | Nginx Reverse Proxy (Ports 80/443) |
| **Containerization** | Docker Compose |

---

## 📁 Repository Structure

```
Classroom/
├── docker-compose.yml       # Orchestrates PostgreSQL, Redis, LiveKit, NestJS, Next.js, Nginx
├── livekit.yaml             # LiveKit SFU Server WebRTC configuration
├── nginx.conf               # Nginx reverse proxy configuration
├── backend/                 # NestJS Server
│   ├── prisma/
│   │   └── schema.prisma    # Complete Database Data Model
│   ├── src/
│   │   ├── app.module.ts
│   │   ├── main.ts
│   │   ├── modules/         # 19 Custom NestJS Modules
│   │   │   ├── auth/
│   │   │   ├── live-class/  # LiveKit Token & Room Service
│   │   │   ├── chat/        # Socket.IO WebSocket Gateway
│   │   │   ├── course/
│   │   │   ├── assignment/
│   │   │   ├── quiz/
│   │   │   └── ...
│   │   └── prisma/
├── frontend/                # Next.js 14 Web Application
│   ├── src/
│   │   ├── app/             # All Required App Router Pages
│   │   │   ├── page.tsx
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   ├── forgot-password/
│   │   │   ├── dashboard/   # Multi-role (Admin, Teacher, Student) Views
│   │   │   ├── courses/
│   │   │   ├── course/[id]/
│   │   │   ├── lesson/[id]/
│   │   │   ├── assignment/[id]/
│   │   │   ├── quiz/[id]/
│   │   │   ├── live/[id]/   # LiveKit WebRTC Video Room
│   │   │   ├── profile/
│   │   │   ├── settings/
│   │   │   ├── notifications/
│   │   │   └── chat/
│   │   ├── components/      # Sidebar, Navbar, Video Controls
│   │   ├── store/           # AuthContext & Role Switcher
│   │   └── styles/          # Tailwind CSS + Glassmorphism Design Tokens
```

---

## 🚀 Quick Start & Docker Deployment

### 1. Launch Everything with Docker Compose

```bash
docker compose up -d --build
```

Services exposed:
- **Frontend App**: `http://localhost:3000` (or via Nginx on `http://localhost:80`)
- **Backend API**: `http://localhost:4000`
- **LiveKit WebRTC Server**: `http://localhost:7880`
- **PostgreSQL**: `localhost:5432`
- **Redis**: `localhost:6379`

### 2. Run Database Migrations (Local Dev Mode)

```bash
cd backend
npm install
npx prisma generate
npx prisma db push
```

### 3. Launch Frontend (Local Dev Mode)

```bash
cd frontend
npm install
npm run dev
```

---

## 🔑 Key Platform Features

1. **Role Preview Switcher**: Dynamically switch between **Admin**, **Teacher**, and **Student** directly from the sticky header navigation.
2. **Interactive Live Classrooms**: LiveKit SFU server integration with microphone mute/unmute, webcam toggle, screen share, raise hand, live chat, and participant list.
3. **Course Management & Stream**: Stream, Classwork, People, and Analytics tabs matching Google Classroom UX.
4. **Assignment & Grading Engine**: Attachment upload simulator, due date tracking, teacher scoring console.
5. **Interactive Quiz Engine**: Timed multiple choice questions, timer countdown, auto-grading.
6. **Real-time Channel Chat**: Socket.IO powered class channels and direct messaging.
