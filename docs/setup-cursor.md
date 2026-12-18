# Setup — Morning Intelligence Brief on Cursor

Cursor Cloud Agents รองรับ scheduled follow-ups ผ่าน `subscribe_timer` (cron หรือ delay) โดยรันบนคลาวด์ ไม่ต้องเปิดเครื่องทิ้งไว้

## สิ่งที่ต้องมี

- Cursor account ที่ใช้ Cloud Agents ได้
- Repo นี้ (`Full_Auto`) เป็น workspace ของ agent
- (แนะนำ) GitHub / web / X tools ที่ agent ใช้ค้นได้แล้ว
- สิทธิ์เข้าถึง repo ที่เกี่ยวข้องกับ Chat_HAND / M0 **เฉพาะเมื่อต้องการให้ brief อ้างอิงโค้ดจริง** — ไม่งั้นให้ค้นจากแหล่งสาธารณะเท่านั้น

## ติดตั้งแบบแนะนำ (Week 1)

### 1. สร้าง Cloud Agent ค้างไว้สำหรับ brief

ตั้งชื่อเช่น `Morning Intelligence Brief` และชี้มาที่ repo `Full_Auto`

### 2. ติด timer รายวัน

เวลาเป้าหมาย: **07:30 Asia/Bangkok** = **00:30 UTC**

Cron:

```text
30 0 * * *
```

Prompt ของ timer: ใช้เนื้อหาจาก `prompts/morning-intelligence-brief.md` ทั้งไฟล์  
หรือข้อความสั้น ๆ แบบนี้:

```text
Run today's Morning Intelligence Brief.
Follow prompts/morning-intelligence-brief.md and AGENTS.md exactly.
Research only. Prioritize Chat_HAND / M0 Evidence Integrity.
Write in Thai. Deliver a short chat summary and a Canvas brief.
If nothing material changed, say so and keep the report short.
```

Timer name แนะนำ: `morning-intelligence-brief`

### 3. ทดสอบก่อนปล่อยรายวัน

ใน agent เดียวกัน ส่งข้อความ:

```text
Run now: Morning Intelligence Brief (test).
Follow prompts/morning-intelligence-brief.md. Research only.
```

ตรวจ:

- แหล่งอ้างอิงจริงไหม
- มีการ invent วันที่/ความสามารถไหม
- แนะนำงานใหม่ที่ไม่เกี่ยว P0 ไหม
- พยายามแก้ไฟล์หรือสร้าง PR เองไหม (ต้องไม่)

### 4. Second Opinion เมื่อจำเป็น

แปะผล Best Opportunity Today แล้วใช้ `prompts/second-opinion-challenge.md`

### 5. Implementation หลังอนุมัติ

เปิด session ใหม่ แล้วใช้ `prompts/implementation-handoff.md`

## สิทธิ์ที่เหมาะสม

งาน brief ต้องการแค่:

- อ่านเว็บ / docs / GitHub สาธารณะ
- อ่าน Full_Auto prompts/docs
- เขียน Canvas + (optional) `docs/briefs/YYYY-MM-DD.md`

ไม่ต้องให้:

- แก้ repo อื่นโดยอัตโนมัติ
- ส่ง Slack / email โดยอัตโนมัติ
- Always-allow เครื่องมือที่เปลี่ยนระบบจริง

ถ้าเครื่องมือสำคัญถูกตั้งเป็น Always ask งานตามเวลาอาจค้างรออนุมัติ — สำหรับ research ให้ใช้เครื่องมืออ่านเป็นหลัก

## เปิดใช้งานผ่าน agent ที่มีอยู่แล้ว

ถ้าคุณคุยกับ Cloud Agent อยู่แล้ว บอกได้ตรง ๆ:

```text
Subscribe a daily timer named morning-intelligence-brief
cron 30 0 * * *
prompt = follow prompts/morning-intelligence-brief.md (research only, Thai output, Canvas brief)
```

ตรวจสอบด้วย `list_subscriptions` แล้วปิดด้วย `unsubscribe` ได้เมื่อไม่ต้องการ

## เก็บบริฟย้อนหลัง

ตัวเลือก A: Canvas รายวัน (แนะนำ อ่านง่าย)  
ตัวเลือก B: ไฟล์ `docs/briefs/YYYY-MM-DD.md` ใน repo นี้  
ตัวเลือก C: ทั้งสองอย่าง

อย่าเก็บ brief ลง repo ของ Chat_HAND / M0

## Claude / ChatGPT / Gemini / OpenCode

ดูตารางบทบาทใน `docs/role-split-cursor.md`

สรุปสั้น ๆ: **อย่าทำ brief ซ้ำ 4 แพลตฟอร์ม** — Cursor เป็นหลักพอสำหรับ Week 1
