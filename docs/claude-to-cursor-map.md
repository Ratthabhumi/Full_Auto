# จาก Claude Cowork → Cursor (quota-first)

| ส่วนเดิม | บน Cursor (ปัจจุบัน) |
| --- | --- |
| Claude Pro Scheduled Tasks ทุกวัน | Cursor timer **จ–พ–ศ** (`30 0 * * 1,3,5`) |
| Prompt กลางยาว max 5 signals | Lean prompt max **3** signals; ว่างได้ |
| ChatGPT Go second opinion | Manual challenge ใน Cursor เท่านั้น |
| OpenCode coding | Cursor coding หลังอนุมัติ |
| Gemini digest | ปิดเป็นค่าเริ่มต้น |
| รายงานในแชท | แชทสั้น; Canvas เฉพาะมีสัญญาณ |
| Claude session limit 5 ชม. | Cursor **ไม่มี**เพดานแบบนี้ — แต่มี usage pool |

รายละเอียดโควตา: `docs/quota-first.md`
