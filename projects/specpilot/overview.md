---
date: 2026-06-11
agent: hermes
type: project
tags: [specpilot, ai-tool, prd-generator, flagship]
status: active
---

# SpecPilot AI — AI-Powered PRD Generator

## Deskripsi
SpecPilot AI mengubah ide produk mentah menjadi PRD (Product Requirements Document) Markdown visual melalui guided AI interview. Visitor input ide → AI interview interaktif → generate PRD lengkap dengan Mermaid diagrams, user stories, dan technical architecture.

## Status
🟢 **MVP v0.1.0 — PROVEN**

## Traction
- Dipakai Diva sendiri untuk generate PRD AI Portfolio (dogfooding)
- Dipakai teman-temannya untuk planning berbagai kebutuhan
- Real users, bukan cuma project tugas

## Stack
- **Frontend:** Next.js 15, React 19, Tailwind CSS, Framer Motion
- **Backend:** Next.js API Routes, Prisma ORM
- **Database:** PostgreSQL
- **AI:** Vercel AI SDK + multiple providers (Groq, OpenRouter, 9Router)
- **Validation:** Zod

## Key Features
- AI-Guided Interview — interactive Q&A flow untuk memahami product vision
- Bilingual — output Bahasa Indonesia (default) atau English
- Visual PRD — Mermaid diagrams, user stories, technical architecture
- Real-time Preview — PRD build up as you answer questions
- Multiple AI Providers — Groq, OpenRouter, 9Router
- Copy/Download PRD

## GitHub
- Repo: [specpilot-ai](https://github.com/divapermanaputraid-rgb/specpilot-ai) (Public)

## API Endpoints
- `POST /api/project/create`
- `POST /api/interview/question`
- `POST /api/interview/answer`
- `POST /api/prd/generate`
- `GET /api/prd/:session_id`

## Portfolio
- Status: **Flagship project — masuk portfolio**
- Highlight: AI product dengan real users, dogfooding proof (generate PRD sendiri)
- Next: Polish UI, tambah fitur export/sharing

## Timeline
| Milestone | Status |
|-----------|--------|
| MVP v0.1.0 | ✅ Done |
| Real users (teman-teman) | ✅ Proven |
| Polish & portfolio ready | 🔜 Next |
| Provider selection & public sharing | ⏳ Planned |
| Export formats (PDF, etc) | ⏳ Planned |
