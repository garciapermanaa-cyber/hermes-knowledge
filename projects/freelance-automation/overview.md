---
date: 2026-06-11
agent: hermes
type: project
tags: [freelance, automation, multi-agent]
status: active
---

# Freelance / Job Hunting Automation

## Tujuan
Pipeline untuk mencari, menganalisis, dan mengelola lead freelance.

## Agent Roles
| Agent | Fungsi |
|-------|--------|
| Scout | Cari lead (job alert email / manual capture) |
| Analyst | Nilai fit, risiko, skill, budget, scope |
| Tailor | Buat proposal/CV sesuai lead |
| Outreach | Follow-up dan komunikasi |
| Scheduler | Atur meeting |

## Constraints
- TIDAK scrape langsung LinkedIn/Jobstreet/Glints/Indeed
- Pakai job alert email atau manual capture
- Bookmarklet/button "Save Lead" untuk simpan lead manual
- Freelance scope LUAS: web, software, dashboard, automation, AI

## Stack
- LangGraph, FastAPI, PostgreSQL, Redis

## Status
- Konsep agent roles: done
- Development: belum dimulai
