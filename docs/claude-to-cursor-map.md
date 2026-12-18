# จาก Claude Cowork → Cursor

สรุปการแมปของระบบที่คุณออกแบบไว้ ให้เข้ากับ Cursor โดยไม่เปลี่ยนเจตนาเดิม

| ส่วนเดิม | บน Cursor |
| --- | --- |
| Claude Pro Scheduled Tasks / Cowork cloud | Cloud Agent + `subscribe_timer` cron `30 0 * * *` |
| Prompt กลาง Morning Intelligence Brief | `prompts/morning-intelligence-brief.md` |
| ไม่แก้ไฟล์ / research only | `AGENTS.md` + hard rules ใน prompt |
| ChatGPT Go second opinion | `prompts/second-opinion-challenge.md` หรือ skill `challenge-my-conclusion` |
| OpenCode Go coding | Cursor coding session + `prompts/implementation-handoff.md` |
| Gemini daily digest | optional — ไม่บังคับ Week 1 |
| รายงานในแชท | แชทสั้น + **Canvas** เป็น artifact หลัก |
| เก็บบริฟ | `docs/briefs/YYYY-MM-DD.md` (optional) |

## สิ่งที่คงไว้จากของเดิม

- Priority 0 = Chat_HAND / M0 Evidence Integrity
- Decision filter DO NOW / TEST / WATCH / IGNORE
- ห้าม invent หลักฐาน และห้ามสร้างงานเพิ่มโดยไม่มีเหตุผล
- เขียนภาษาไทย ชื่อเทคนิคเป็นภาษาอังกฤษ
- ไม่ทำ brief ซ้ำหลายแพลตฟอร์มทุกวัน

## สิ่งที่ปรับเพื่อ Cursor

- เครื่องมือค้น: GitHub / web / X ผ่าน Cursor tools
- ส่งมอบผล: Canvas เป็นค่าเริ่มต้น
- Coding default = Cursor ไม่ใช่ OpenCode
- Claude Pro ลดเหลือ backup research เมื่อต้องการ
