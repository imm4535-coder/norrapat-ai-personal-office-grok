# Work Handoff Workflow

## 1. Dispatch

ทุกงานต้องมี:

- Task ID
- Objective / Decision Supported
- Scope และ Out of Scope
- Owner
- Deadline (Asia/Bangkok)
- Cost ceiling
- Expected Value
- Required Sources
- Output Format
- Acceptance Criteria

## 2. Grok Acknowledgement

ตอบใน Issue เดิม:

```
STATUS: ACCEPTED
OWNER: Grok
DELIVERY TIME:
QUESTIONS/BLOCKERS:
```

## 3. Submission

```
STATUS: SUBMITTED — UNVERIFIED
EXECUTIVE FINDING:
SOURCES:
CONTRADICTORY EVIDENCE:
ASSUMPTIONS:
CONFIDENCE:
FILES/LINKS:
MISSING DATA:
```

## 4. Verification

Chief Secretary ตรวจ:

1. URL เปิดได้
2. แหล่งปฐมภูมิถูกใช้ก่อนแหล่งรอง
3. วันที่เผยแพร่และวันที่เกิดเหตุไม่สับสน
4. ตัวเลขย้อนกลับถึงตาราง/หน้า/มาตราได้
5. แยก Fact, Inference และ Assumption
6. รายงานข้อขัดแย้งและข้อจำกัด
7. ครบ Acceptance Criteria

## 5. Decision

- `VERIFIED`: หลักฐานผ่านการตรวจ
- `REVISION REQUIRED`: ระบุสิ่งที่ต้องแก้เป็นข้อ
- `APPROVED`: พี่อิมอนุมัติให้นำไปใช้
- `CLOSED`: ส่งต่อหรือใช้งานเสร็จ
