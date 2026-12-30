# AI Fitness Trainer (codeflex.ai)

A voice-first AI fitness coaching web application built with **Next.js 16, Vapi AI, Google Gemini, Convex, and Clerk** for personalized workout plans, diet routines, and real-time guided sessions.

**Live Demo:** [fitness-trainer-ai-agent-b8cr.vercel.app](https://fitness-trainer-ai-agent-b8cr.vercel.app)

![codeflex.ai Live Preview](./docs/preview.png)

## Key Features

- **Conversational Voice Coaching:** Real-time voice interaction powered by **Vapi AI** (`@vapi-ai/web`, `@vapi-ai/server-sdk`, Daily WebRTC).
- **AI Workout Generation:** Personalized plans generated via **Google Gemini** (`@google/generative-ai`).
- **Real-Time Persistence:** Reactive data sync and backend functions on **Convex**.
- **Authentication & Webhooks:** Secure user auth via **Clerk** with verified **Svix** webhooks.
- **Modern UI:** Accessible interface built with Radix UI primitives and Tailwind CSS v4.

## Tech Stack

- **Framework:** Next.js 16 (Turbopack), React 19, TypeScript
- **AI & Voice:** Google Gemini, Vapi AI, Daily.js
- **Backend & Auth:** Convex, Clerk, Svix
- **UI:** Tailwind CSS v4, Radix UI, Lucide Icons

## Getting Started

```bash
npm install
npx convex dev   # in a separate terminal
npm run dev
```

Configure Clerk, Convex, Vapi, and Gemini keys in `.env.local` before launching locally.

## Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Next.js dev server with Turbopack |
| `npm run build` | Build production bundle |
| `npm run start` | Start production server |
| `npm run lint` | Run linter |
