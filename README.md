# Full_Auto

Cursor-first automation hub for **Morning Intelligence Brief** and controlled follow-ups.

จุดประสงค์ไม่ใช่การสร้าง agent กองใหม่ทุกวัน แต่คือการได้สัญญาณที่มีผลต่อการตัดสินใจ โดยให้ **Chat_HAND / M0 Evidence Integrity** มาก่อนเสมอ

## Quick start

1. อ่าน [`docs/setup-cursor.md`](docs/setup-cursor.md)
2. ดูบทบาทเครื่องมือใน [`docs/role-split-cursor.md`](docs/role-split-cursor.md)
3. ใช้ prompt หลัก [`prompts/morning-intelligence-brief.md`](prompts/morning-intelligence-brief.md)
4. Agent rules: [`AGENTS.md`](AGENTS.md)

## Layout

```text
AGENTS.md
prompts/
  morning-intelligence-brief.md   # daily research (Cursor timer)
  second-opinion-challenge.md     # challenge DO NOW / TEST items
  implementation-handoff.md       # coding session after approval
docs/
  setup-cursor.md
  role-split-cursor.md
  briefs/                         # optional dated brief copies
```

## Daily cadence (Week 1)

| When | What | Where |
| --- | --- | --- |
| 07:30 Asia/Bangkok | Morning Intelligence Brief | Cursor Cloud Agent timer |
| When a finding is important | Second Opinion | Same Cursor stack |
| After you approve | Implement smallest test | Separate Cursor coding session |
| End of week | Review usefulness + usage | You |

## Hard constraints

- Research agents do **not** edit Chat_HAND / M0 or invent private-repo access
- Prefer short honest briefs over long noisy ones
- Do not duplicate the same morning brief across Claude, ChatGPT, Gemini, and Cursor
- Scheduled work still consumes Cursor usage — protect quota for real M0 work
