# Role Split — Quota-first, Cursor-centered

เป้าหมายอันดับ 1 ของระบบนี้ตอนนี้: **ไม่เผาโควตา** โดยยังได้สัญญาณที่ช่วยงาน M0

## สูตรที่ล็อก

| บทบาท | เครื่องมือ | เมื่อไหร่ |
| --- | --- | --- |
| Research brief | **Cursor Cloud Agent** timer | จ–พ–ศ 07:30 Asia/Bangkok |
| Challenge | Cursor + `second-opinion-challenge` | manual เมื่อเจอ DO NOW/TEST สำคัญ |
| Coding | Cursor coding session | หลังอนุมัติเท่านั้น |
| Claude Pro scheduled brief | ปิดเป็นค่าเริ่มต้น | เปิดเฉพาะเมื่อต้องการมุม Anthropic และ Cursor แน่นโควตา |
| ChatGPT / Gemini / OpenCode brief | ปิด | ห้าม brief ซ้ำ |

## ทำไม Cursor เป็นหลัก (เรื่องโควตา)

- **ไม่มี**เพดาน session 5 ชม. แบบ Claude Pro — งานยาวเรื่อง M0 ไม่โดนรีเซ็ตกลางคันเพราะนาฬิกา session
- ยังมี **weekly usage pool / prepaid** — brief ยังกินโควตา จึงต้อง lean + 3 วัน/สัปดาห์
- รวม research + challenge + coding ในที่เดียว ลดการเปิดหลายแอปซ้ำ

รายละเอียด: `docs/quota-first.md`

## สิ่งที่ห้าม

- Brief ทุกวันบนหลายแพลตฟอร์ม
- Research agent แก้โค้ด / สร้าง PR เอง
- บังคับให้มี 3–5 signals ทุกครั้ง
- ใช้ frontier model แพง ๆ กับ brief ยาวโดยไม่จำเป็น

## Week 1 KPI

สำเร็จ ≠ ได้รายงานทุกเช้า  
สำเร็จ = brief กิน usage น้อย + มีอย่างน้อย 1 การตัดสินใจที่ดีขึ้น หรือยืนยันได้ว่าไม่ต้องทำอะไรเพิ่ม
