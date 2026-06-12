# 1. Executive Summary

Portofolio developer tradisional statis, membosankan, gagal tonjolkan keunikan teknis. **AI-Powered Interactive Portfolio** ubah paradigma ini. Visitor tidak lagi sekadar membaca teks; mereka berinteraksi dengan agen cerdas yang memahami setiap detail proyek, tech stack, dan alur kerja owner. Ini tingkatkan engagement secara masif.

Value proposition utama: efisiensi informasi untuk HR/klien. Daripada cari-cari di GitHub atau baca README panjang, mereka cukup tanya AI. AI arahkan mereka langsung ke tombol kontak/penawaran. Differentiator utama: konversi berbasis konteks. AI bantu "jualan" skill secara personal, bukan sekadar list statis.

Target pasar: HRD tech, technical recruiter, klien freelance. MVP fokus pada kecepatan load, akurasi jawaban AI, dan UI yang responsif. Vercel free tier jadi batasan teknis utama, memastikan sistem ringan namun powerful.

# 2. Product Overview

Produk ini adalah web portofolio personal dengan integrasi AI Chatbot berbasis konteks. Menggunakan database JSON terstruktur sebagai sumber kebenaran (source of truth). Komponen utama: Landing page, AI Chatbox, Project Showcase, dan Skills Radar.

Chatbot gunakan RAG (Retrieval-Augmented Generation) sederhana: visitor query -> sistem cari di JSON -> Gemini API olah jawaban -> UI render. Setelah jawaban muncul, AI tawarkan CTA (Call to Action) ke kontak/LinkedIn.

# 3. Problem Statement

HRD dan klien sibuk, tidak punya waktu baca portofolio panjang. Informasi tersebar (GitHub, LinkedIn, CV). User sering kesulitan temukan poin unik dari project developer. Portofolio statis tidak bisa "menjual diri". Konversi dari visitor ke leads rendah karena tidak ada interaksi langsung. Solusi: AI yang rangkum segalanya, jawab pertanyaan spesifik, dan arahkan user ke jalur komunikasi.

# 4. Target Users

| Persona | Kebutuhan | Frustrasi | Motivasi |
|---|---|---|---|
| HRD Tech | Verifikasi skill, cek cultural fit | Bosan baca CV, info tidak update | Cari kandidat cepat & tepat |
| Klien Freelance | Cek pengalaman, lihat hasil kerja | Takut developer tidak paham bisnis | Cari partner teknis handal |
| Rekruter | Ringkasan teknis proyek | Data GitHub susah dipahami | Validasi kelayakan kandidat |

# 5. Goals

- **Business**: Tingkatkan klik tombol kontak sebesar 40% dibanding portofolio statis.
- **Product**: AI mampu menjawab >90% pertanyaan seputar proyek dengan akurasi tinggi.
- **User Experience**: Waktu respon AI < 3 detik.
- **Performance**: Lighthouse score > 90 di semua kategori.

# 6. Non-Goals

- Integrasi sistem pembayaran (out of scope).
- Backend database kompleks (PostgreSQL/MySQL) – gunakan JSON statis.
- Fitur blog atau CMS penuh.
- Dukungan multi-bahasa (fokus Bahasa Indonesia/Inggris).

# 7. Success Metrics

| Metrik | Target | Metode Ukur |
|---|---|---|
| Konversi Chat ke Kontak | 15% | Klik tombol kontak per sesi chat |
| Akurasi Jawaban AI | 90% | Evaluasi manual user feedback |
| Latensi Chat | < 2.5s | Vercel Analytics / Monitoring |
| Bounce Rate | < 40% | Google Analytics |
| User Engagement | > 2 menit | Waktu rata-rata di halaman |

# 8. MVP Scope

- **AI Chat**: Integrasi Gemini API, context JSON, UI chat.
- **Showcase**: Grid proyek dengan detail (screenshot, stack, repo link).
- **Skills Radar**: Visualisasi skill menggunakan grafik/SVG.
- **Contact**: Form kontak & link sosial.
- **Responsive UI**: Next.js 15, Tailwind.

# 9. User Roles

| Role | Akses | Deskripsi |
|---|---|---|
| Visitor | Chat, Lihat Project, Kontak | User publik yang akses web |
| Admin (Owner) | Edit JSON, Update Content | Owner yang update data proyek |

# 10. User Stories

1. Sebagai HRD, saya ingin tanya ke AI "Apa project tersulit?", agar saya tahu kemampuan problem-solving kandidat.
2. Sebagai klien, saya ingin lihat tech stack, agar saya tahu apakah kandidat cocok dengan proyek saya.
3. Sebagai visitor, saya ingin klik tombol kontak setelah AI jawab, agar saya bisa langsung hire.
4. Sebagai owner, saya ingin update data proyek lewat JSON, agar konten selalu fresh.
5. Sebagai visitor, saya ingin UI yang responsif di HP, agar bisa akses saat di jalan.
6. Sebagai HRD, saya ingin AI jujur soal limitasi, agar saya dapat gambaran objektif.
7. Sebagai visitor, saya ingin visualisasi skill yang menarik, agar saya tidak bosan.
8. Sebagai owner, saya ingin chat history aman, agar privasi tetap terjaga.

# 11. Main User Flow

```mermaid
flowchart TD
    A[Visitor Buka Web] --> B[Landing Page]
    B --> C{Pilih Aksi}
    C -->|Tanya AI| D[Ketik Pertanyaan]
    D --> E[API Proses Query]
    E --> F[Ambil JSON Context]
    F --> G[Gemini API Generate Jawaban]
    G --> H[Tampil Jawaban + Tombol Kontak]
    H --> I[Klik Kontak]
    C -->|Lihat Project| J[Project Showcase]
    C -->|Cek Skills| K[Skills Radar]
    J --> I
    K --> I
```

# 12. Feature Requirements

| Fitur | Prioritas | Deskripsi | Status |
|---|---|---|---|
| AI Chat Interface | P0 | UI Chatbox dengan streaming response | In Progress |
| Gemini Integration | P0 | Koneksi ke Gemini API via Vercel SDK | To Do |
| JSON Knowledge Base | P0 | Database proyek format JSON | To Do |
| Project Showcase | P1 | Card grid dengan filter/search | To Do |
| Skills Radar | P1 | Visualisasi radar chart SVG | To Do |
| Contact CTA | P0 | Tombol kontak muncul setelah jawaban | To Do |
| Responsive Design | P0 | Mobile-first Tailwind CSS | To Do |
| SEO Optimization | P2 | Next.js Metadata & OpenGraph | To Do |
| Analytics | P2 | Pelacakan klik tombol kontak | To Do |
| Dark Mode | P2 | Toggle tema gelap/terang | To Do |

# 13. Acceptance Criteria

- AC1: AI Chatbox harus bisa menerima input teks dari visitor.
- AC2: AI harus menjawab berdasarkan data JSON, bukan halusinasi luas.
- AC3: Tombol "Hubungi Saya" harus muncul setelah AI memberikan jawaban.
- AC4: Project showcase harus menampilkan minimal 3 proyek dengan detail lengkap.
- AC5: Skills radar harus responsif dan bisa diakses di mobile.
- AC6: Latensi dari kirim pesan sampai jawaban muncul tidak lebih dari 3 detik.
- AC7: Web harus berhasil dideploy ke Vercel tanpa error build.
- AC8: Klik pada tombol kontak harus mencatat event ke analytics.

# 14. Data Model

```mermaid
erDiagram
    PROYEK {
        string id
        string nama
        string deskripsi
        string tech_stack
        string link_repo
        string screenshot_url
    }
    SKILL {
        string nama
        int level
    }
    KONTAK {
        string email
        string linkedin
        string github
    }
```

# 15. API Endpoint Suggestion

| Method | Endpoint | Deskripsi | Auth |
|---|---|---|---|
| POST | /api/chat | Kirim query visitor ke AI | No |
| GET | /api/projects | Ambil semua data proyek | No |
| GET | /api/skills | Ambil data skill radar | No |
| POST | /api/contact | Log klik tombol kontak | No |

# 16. AI Feature Design

AI menggunakan pendekatan RAG. Data proyek disimpan di `data/projects.json`. Saat query masuk, sistem melakukan *semantic search* atau *simple keyword matching* (karena data kecil) untuk mengambil konteks yang relevan. Konteks ini dikirim ke Gemini Pro sebagai `system prompt`.

System Prompt: "Anda adalah asisten portofolio Diva Permana. Jawab pertanyaan visitor berdasarkan data JSON berikut: [DATA]. Selalu arahkan ke kontak jika relevan."

# 17. Tech Stack Recommendation

- **Framework**: Next.js 15 (App Router).
- **Styling**: Tailwind CSS + Framer Motion.
- **AI**: Vercel AI SDK + Google Gemini API.
- **Data**: JSON file (lokal).
- **Hosting**: Vercel.
- **Deployment**: CI/CD GitHub Actions.

# 18. Timeline

```mermaid
gantt
    title MVP Development Timeline
    dateFormat YYYY-MM-DD
    section Fase 1
    Setup Repo & UI :a1, 2024-05-01, 2d
    section Fase 2
    Integrasi AI :a2, after a1, 1d
    section Fase 3
    Knowledge Base & Showcase :a3, after a2, 1d
    section Fase 4
    Polish & Deploy :a4, after a3, 1d
```

# 19. Risks & Mitigations

| Risiko | Likelihood | Impact | Mitigasi |
|---|---|---|---|
| Gemini API Error | Medium | High | Error handling & fallback pesan default |
| Biaya API | Low | Medium | Batasi input token & caching |
| Data JSON tidak valid | Medium | Medium | Validasi Zod setiap build |
| Latensi tinggi | Medium | Medium | Gunakan edge functions Vercel |
| Spam bot chat | Medium | Low | Rate limiting per IP |
| UI tidak responsif | Low | Medium | Testing multi-device |

# 20. Open Questions

1. Apakah perlu fitur *voice-to-text* di masa depan?
2. Apakah JSON akan dipindahkan ke CMS seperti Contentful jika data membesar?
3. Apakah perlu autentikasi untuk admin agar bisa edit data via web?
4. Berapa batas maksimal token per sesi chat untuk menekan biaya?

# 21. AI Coding Agent Prompt

```
Build a Next.js 15 portfolio application with the following core features:
1. AI Chatbox: A chat interface that uses Vercel AI SDK to stream responses from Google Gemini API. The context for the AI must be pulled from a local JSON file located at /data/projects.json.
2. Project Showcase: A grid layout displaying project cards (name, description, tech stack, repo link, screenshot). Use Framer Motion for entrance animations.
3. Skills Radar: A radar chart visualizing technical skills (using a library like react-chartjs-2 or SVG).
4. Contact CTA: After every AI response, render a button that links to LinkedIn/Email.
5. Tech Stack: Next.js 15, Tailwind CSS, TypeScript, Zod for validation.
6. Deployment: Must be ready for Vercel deployment.

File Structure:
/app/page.tsx - Main landing page (Hero + Showcase + Radar)
/app/api/chat/route.ts - AI chat endpoint using Vercel AI SDK
/components/ChatBox.tsx - The chat UI component
/components/ProjectCard.tsx - Project display component
/data/projects.json - JSON database of projects
/lib/ai.ts - Gemini API configuration
/lib/utils.ts - Utility functions

Requirements:
- Use Tailwind CSS for all styling.
- Create a reusable ChatBox component that handles streaming text.
- Create a robust API route that injects the JSON context into the Gemini system prompt.
- Ensure the UI is fully responsive for mobile and desktop.
- Include a "contact" button that appears conditionally after the AI response stream ends.
```