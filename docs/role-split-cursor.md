# Role Split — Cursor-first stack

เป้าหมาย: ได้ intelligence ที่ช่วยตัดสินใจ โดยไม่เผาโควตาซ้ำ และไม่ให้ Chat_HAND / M0 บวม

## สูตรที่แนะนำ (Cursor เป็นศูนย์กลาง)

| บทบาท | เครื่องมือ | ใช้เมื่อ |
| --- | --- | --- |
| Research หลัก + Morning Brief | **Cursor Cloud Agent** + `subscribe_timer` | ทุกเช้า 07:30 Asia/Bangkok |
| Second Opinion / Challenge | **Cursor** + `prompts/second-opinion-challenge.md` หรือ skill `challenge-my-conclusion` | เฉพาะข้อที่เป็น DO NOW / TEST สำคัญ |
| Implementation | **Cursor** coding agent / Composer | หลังอนุมัติจาก brief เท่านั้น |
| Backup research (optional) | Claude Pro Scheduled Tasks / Cowork | เฉพาะวันที่ Cursor ใช้งานหนัก หรือต้องการมุม Anthropic โดยตรง |
| Optional digest | Gemini App Scheduled Tasks (ถ้ามี Google AI Plus) | สรุปสั้น ๆ ไม่ซ้ำ brief หลัก |
| Optional coding alt | OpenCode Go | เฉพาะงานที่ตั้งใจแยกจาก Cursor — ไม่จำเป็นสำหรับ Week 1 |

## สิ่งที่ไม่ควรทำ

- ตั้ง Morning Brief ซ้ำบน Claude + ChatGPT + Gemini + Cursor ทุกวัน
- ให้ research agent แก้โค้ด / สร้าง PR / ติดตั้งแพ็กเกจเอง
- ให้ OpenCode สร้าง scheduler แยกก่อน M0 เสร็จ
- ไล่ทำโปรเจกต์ใหม่จาก GitHub Radar โดยไม่มีเหตุผลต่อ P0

## เทียบกับสูตรเดิม

| เดิม | ปรับเป็น Cursor |
| --- | --- |
| Claude Pro = research หลัก | Cursor Cloud Agent = research หลัก |
| ChatGPT Go = second opinion | Cursor challenge prompt / skill (ประหยัดโควตาต่างแพลตฟอร์ม) |
| OpenCode Go = coding | Cursor = coding หลังอนุมัติ |
| Gemini Plus = digest | คงเป็น optional |
| Claude Cowork cloud schedule | Cursor `subscribe_timer` cron `30 0 * * *` (07:30 Asia/Bangkok = 00:30 UTC) |

## ข้อควรรู้เรื่องโควตา Cursor

- Timer ที่รันทุกวันกิน usage ของ Cursor เช่นกัน
- รายงานสั้นและมี filter ดีกว่า brief ยาวที่ไม่มีผลต่อการตัดสินใจ
- อย่าบังคับให้มี 5 signals ทุกวัน — ว่างจริงให้บอกว่าง
- แยก session research กับ session coding เพื่อไม่ให้ brief แย่งโควตาจากงาน M0

## Week 1 ทดลองจริง

1. **ทุกเช้า 07:30** — Cursor Morning Brief (max 5 signals)
2. **เมื่อเจอ DO NOW / TEST สำคัญ** — รัน Second Opinion ใน Cursor
3. **เมื่อเลือกแล้ว** — handoff ไป coding session ด้วย `prompts/implementation-handoff.md`
4. **ปลายสัปดาห์** — ประเมินว่า brief มีประโยชน์ไหม ซ้ำไหม และกิน usage แค่ไหน

สำเร็จของ Week 1 = ได้ 1–2 การตัดสินใจที่ดีขึ้น ไม่ใช่ได้รายงานยาวทุกวัน
