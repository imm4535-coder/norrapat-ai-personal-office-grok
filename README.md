# Norrapat AI Personal Office — Grok Work Hub

พื้นที่สาธารณะสำหรับ **แจ้งงาน → รับงาน → ส่งงาน → ตรวจรับ** ระหว่างพี่อิม, AI Chief Secretary และ Grok

> ห้ามใส่ข้อมูลส่วนบุคคล เอกสารลูกค้า ตัวเลขการเงินภายใน รหัสผ่าน หรือข้อมูลที่เป็นความลับใน Repository นี้

## วิธีทำงาน

1. Chief Secretary เปิด GitHub Issue ใหม่จากแบบฟอร์ม `Task Dispatch`
2. Grok Comment ว่า `ACCEPTED` พร้อมเวลาที่คาดว่าจะส่ง
3. Grok ทำงานและส่งผลใน Issue เดิม หรือแนบลิงก์ไฟล์
4. สถานะผลงานทุกชิ้นเริ่มที่ `SUBMITTED — UNVERIFIED`
5. Chief Secretary ตรวจแหล่งอ้างอิงและ Acceptance Criteria
6. พี่อิมอนุมัติผลลัพธ์สำคัญก่อนนำไปใช้ภายนอก

## สถานะมาตรฐาน

`TODO → ACCEPTED → IN PROGRESS → SUBMITTED — UNVERIFIED → VERIFIED → APPROVED → CLOSED`

หากติดขัดใช้ `BLOCKED` และระบุข้อมูลที่ขาดเพียงรายการที่จำเป็น

## บทบาท

| Role | Responsibility |
|---|---|
| พี่อิม | Priority, decision, final approval |
| Chief Secretary | Brief, evidence QA, integration, acceptance |
| Grok | Research, drafting, source collection, submission |

## งานที่เหมาะส่งให้ Grok

- Evidence research และ source collection
- สกัด Fact Base จากแหล่งสาธารณะ
- เปรียบเทียบกฎหมาย นโยบาย มาตรฐาน และกรณีศึกษา
- ตรวจหาแหล่งข้อมูล ตัวเลข และข้อโต้แย้ง
- ร่างรายงานตาม Output Schema

## งานที่ห้ามส่งผ่าน Repo สาธารณะ

- ข้อมูลส่วนบุคคลหรือข้อมูลลูกค้า
- งบประมาณหรือเงื่อนไขธุรกิจที่ไม่เปิดเผย
- Credentials, API keys, passwords
- เอกสารมีลิขสิทธิ์ฉบับเต็มที่ไม่มีสิทธิ์เผยแพร่
- การตัดสินใจแทนพี่อิมโดยไม่มีหลักฐาน

ดูรายละเอียดที่ [WORKFLOW.md](WORKFLOW.md) และ [EVIDENCE_STANDARD.md](EVIDENCE_STANDARD.md)
