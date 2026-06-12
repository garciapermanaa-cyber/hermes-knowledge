---
date: 2026-06-11
agent: hermes
type: session
tags: [setup, backup, gdrive, obsidian, memory-protocol]
confidence: high
---

# Session: Full System Backup + Hermes Memory Protocol Setup

## Task yang dikerjakan
- Install rclone dan setup 2 akun Google Drive
- Backup semua file project (workspace, claude) ke gdrive (Akun 1)
- Backup Downloads (4.4 GB) dan Pictures (7 GB) ke gdrive (Akun 1)
- Backup hidden folder penting (dotfiles, config, SSH keys) ke gdrive (Akun 1)
- Setup akun Google Drive kedua (gdrive-obsidian) untuk Obsidian vault
- Implementasi Hermes Memory Protocol v1.0 oleh Diva
- Buat struktur vault: sessions/, agents/, clients/, patterns/, errors/
- Simpan protokol sebagai skill Hermes

## Key Decisions
- Pakai rclone daripada gdrive CLI karena lebih reliable dan support multi-remote
- Backup hidden folders yang PENTING aja (~3.7 GB) — skip cache yang bisa di-regenerate
- 2 akun terpisah: backup vs Obsidian/AI memory — biar clean separation

## Hasil
- ✅ rclone v1.74.3 terinstall
- ✅ gdrive: (Akun 1) — backup berjalan (workspace, claude, dotfiles, downloads, pictures)
- ✅ gdrive-obsidian: (Akun 2) — Obsidian vault live dengan struktur Hermes Memory
- ✅ Skill hermes-memory-protocol tersimpan
- ✅ User profile dan memory tersimpan

## Insights untuk session berikutnya
- Upload speed user ~75 KB/s — backup 18+ GB butuh waktu lama
- Storage user kritis (4.7 GB free dari 228 GB) — perlu cleanup cache & Docker
- Docker images makan 26 GB — prioritas cleanup berikutnya
- User belum approve cache cleanup — perlu konfirmasi eksplisit sebelum hapus apapun

## Anomali / Hal tak terduga
- User block command cache cleanup tanpa approval eksplisit — selalu minta konfirmasi sebelum destructive action
- Library/Containers/com.docker.docker = 26 GB (!!) — biggest single space eater
- Library/Application Support/Notion = 6.3 GB — unusually large
