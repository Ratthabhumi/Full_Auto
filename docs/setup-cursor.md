# Setup — Quota-first Morning Brief on Cursor

## Default (ประหยัดโควตา)

| รายการ | ค่า |
| --- | --- |
| ความถี่ | จันทร์ พุธ ศุกร์ |
| เวลา | 07:30 Asia/Bangkok |
| Cron (UTC) | `30 0 * * 1,3,5` |
| Prompt | `prompts/morning-intelligence-brief.md` |
| Timer name | `morning-intelligence-brief` |

อ่านนโยบายเต็มใน `docs/quota-first.md`

## ทำไมไม่ทุกวัน

ทุกวันกิน usage แน่ และมักไม่ได้เปลี่ยนการตัดสินใจทุกเช้า  
3 วัน/สัปดาห์ลดจำนวนรัน ~57% โดยยังจับสัญญาณสำคัญได้พอสำหรับงาน M0

## ติดตั้ง

### 1. Cloud Agent ชี้มาที่ `Full_Auto`

### 2. ติด timer

บอก agent:

```text
Subscribe timer named morning-intelligence-brief
cron 30 0 * * 1,3,5
prompt:
Run Morning Intelligence Brief in quota-first mode.
Follow prompts/morning-intelligence-brief.md and AGENTS.md.
Research only. Max 3 signals. If nothing material, chat-only and stop.
Prefer short honest output. Do not create busywork.
```

### 3. ทดสอบ 1 รอบก่อนปล่อย

```text
Run now: Morning Intelligence Brief (test, quota-first).
Follow prompts/morning-intelligence-brief.md. Research only.
```

ตรวจว่า: แหล่งจริง, ไม่ invent, ไม่สร้างงานใหม่นอก P0, ไม่พยายามแก้ repo อื่น

### 4. Second Opinion / coding

- Challenge: `prompts/second-opinion-challenge.md` — **manual เท่านั้น**
- Implement: `prompts/implementation-handoff.md` — หลังอนุมัติเท่านั้น

## สิทธิ์ที่เหมาะสม

ต้องการ: อ่านเว็บ/GitHub สาธารณะ, อ่าน Full_Auto, เขียน Canvas (เมื่อมีสัญญาณ)

ไม่ต้อง: แก้ repo อื่นอัตโนมัติ, ส่งข้อความอัตโนมัติ, always-allow เครื่องมือที่เปลี่ยนระบบ

## โหมดทางเลือก

| โหมด | Cron | เมื่อใช้ |
| --- | --- | --- |
| Quota-first (default) | `30 0 * * 1,3,5` | ปกติ |
| Daily | `30 0 * * *` | ช่วง breaking change ต่อ M0/MCP |
| Minimal | `30 0 * * 2,5` | Brief ไม่ค่อยมีประโยชน์ |

## โมเดล

สำหรับ brief: เลือก **Composer / Grok / Auto Cost** ถ้าเลือกได้  
เก็บ frontier (Claude/GPT ฯลฯ) ไว้ session ลงมือทำ M0

## ปิด timer

```text
List subscriptions and unsubscribe morning-intelligence-brief
```
