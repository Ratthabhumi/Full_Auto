# Quota-first policy — Morning Brief

## คำตอบสั้น ๆ

| คำถาม | คำตอบ |
| --- | --- |
| Morning Brief ช่วยโควตาไหม? | **ไม่ช่วยโดยตรง** — ทุกครั้งที่รันกิน usage |
| แล้วทำไมยังมี? | เพื่อลดการค้นมั่ว / ไล่โปรเจกต์ใหม่ / เปิดหลายแอปซ้ำ ซึ่งมักแพงกว่า brief สั้น ๆ |
| Cursor มี limit 5 ชม. แบบ Claude Pro ไหม? | **ไม่มี** แบบ rolling 5-hour session ของ Claude |
| Cursor ไม่จำกัดเลยไหม? | **จำกัด** — เป็น usage pool / prepaid credit ไม่ใช่นาฬิกา 5 ชม. |

## Claude vs Cursor (เรื่องเพดาน)

### Claude Pro (ตามที่คุณสรุปไว้)

- มีทั้ง session limit ~5 ชม. และ weekly limit
- Scheduled Tasks / Cowork / Claude Code ใช้โควตาชุดเดียวกัน
- Brief เช้าอาจไปชนงานหลักในช่วงที่เพดาน session แน่น

### Cursor / Grok Build (ตามเอกสาร pricing ปัจจุบัน)

- **ไม่มี**เพดาน session 5 ชม. แบบ Claude
- มี **weekly pool** สำหรับ first-party models (เช่น Grok / Composer) ใช้ร่วมกันข้าม editor, CLI, Cloud Agents
- โมเดล third-party (Claude / GPT / Gemini ฯลฯ) คิดแบบ API จาก prepaid credit (แผนที่รองรับ)
- Cloud Agents กิน usage ตามโมเดลที่เลือก — ยิ่ง context ยาว ยิ่งแพง
- Plus อาจไม่มี Cloud Agents; Premium+ / legacy paid ที่รองรับจึงใช้ timer ได้

สรุป: **Cursor “อิสระกว่า Claude ในแกนเวลา 5 ชม.” แต่ไม่ใช่ unlimited** — brief ยังต้องออกแบบให้ถูกโควตา

## หลักการประหยัดโควตา (เรียงตามผล)

1. **ลดความถี่ก่อนลดคุณภาพ** — 3 วัน/สัปดาห์ ถูกกว่าทุกวัน ~57%
2. **แพลตฟอร์มเดียว** — ห้าม brief ซ้ำ Claude + ChatGPT + Gemini + Cursor
3. **โมเดลถูกสำหรับ research** — ใช้ first-party (Composer / Grok / Auto Cost) สำหรับ brief; เก็บ frontier ไว้ทำงาน M0
4. **รายงานสั้นเป็นค่าเริ่มต้น** — ว่าง = ว่าง; ห้ามเติม noise
5. **แยก session** — research timer คนละ thread จาก coding M0 เพื่อไม่ให้ context พอง
6. **Challenge / coding เฉพาะเมื่ออนุมัติ** — ไม่รัน second opinion อัตโนมัติทุกเช้า
7. **P0 ก่อนเสมอ** — อย่าจ่าย tokens เพื่อ GitHub Radar ถ้าไม่มีสัญญาณ M0

## นโยบายที่ล็อกใน Full_Auto (default)

| รายการ | ค่า |
| --- | --- |
| ความถี่ | **จันทร์ พุธ ศุกร์** 07:30 Asia/Bangkok |
| Cron (UTC) | `30 0 * * 1,3,5` |
| Prompt | `prompts/morning-intelligence-brief.md` (โหมด lean) |
| Max signals | 3 (ไม่ใช่ 5) |
| Canvas | สร้างเฉพาะเมื่อมีอย่างน้อย 1 สัญญาณที่ผ่าน filter |
| GitHub Radar | ใส่เฉพาะเมื่อเกี่ยว P0/P1 จริง — ว่างได้ |
| Second opinion | manual เท่านั้น |
| Claude / Gemini brief | ปิดเป็นค่าเริ่มต้น |

## เมื่อไหร่ควรเพิ่ม / ลด

- **ลดเหลือ 1–2 ครั้ง/สัปดาห์** ถ้า brief ไม่เปลี่ยนการตัดสินใจ 2 สัปดาห์ติด
- **เพิ่มเป็นทุกวัน** เฉพาะช่วงที่มี breaking change สำคัญต่อ M0 / MCP / agent permissions
- **หยุดทันที** ถ้า brief เริ่มแย่งโควตาจากงาน coding M0

## สูตร “ช่วยโควตา” ที่แท้จริง

ไม่ใช่การมี brief — คือ:

`brief สั้น × ความถี่ต่ำ × แพลตฟอร์มเดียว × โมเดลถูก + เก็บ frontier ไว้ลงมือทำ M0`

สำเร็จ = usage ของ brief น้อย และงาน M0 ไม่สะดุด
