# Full_Auto

Cursor-first, **quota-first** automation hub for Morning Intelligence Brief.

จุดประสงค์: ได้สัญญาณที่ช่วยตัดสินใจเรื่อง **Chat_HAND / M0 Evidence Integrity** โดยไม่เผาโควตา และไม่บวมงาน

## คำตอบเร็ว

- Morning Brief **ไม่ได้เพิ่มโควตา** — มันกิน usage
- ช่วยโควตาได้เมื่อ brief **สั้น + ไม่บ่อยเกิน + แพลตฟอร์มเดียว** จนลดการค้นมั่วและ brief ซ้ำ
- Cursor **ไม่มี** limit 5 ชม. แบบ Claude Pro แต่มี usage pool / prepaid — ดู `docs/quota-first.md`

## Default cadence

**จันทร์ พุธ ศุกร์ 07:30 Asia/Bangkok** (`cron 30 0 * * 1,3,5`)

## Quick start

1. [`docs/quota-first.md`](docs/quota-first.md) — นโยบายโควตา
2. [`docs/setup-cursor.md`](docs/setup-cursor.md) — ติด timer
3. [`prompts/morning-intelligence-brief.md`](prompts/morning-intelligence-brief.md) — prompt lean
4. [`AGENTS.md`](AGENTS.md) — กติกา agent

## Layout

```text
AGENTS.md
prompts/
  morning-intelligence-brief.md
  second-opinion-challenge.md
  implementation-handoff.md
docs/
  quota-first.md
  setup-cursor.md
  role-split-cursor.md
  claude-to-cursor-map.md
  briefs/
```

## Hard constraints

- Research agents do not edit Chat_HAND / M0
- Empty day → short chat, no busywork
- Do not duplicate briefs across Claude / ChatGPT / Gemini / Cursor
- Protect frontier-model quota for real M0 implementation work
