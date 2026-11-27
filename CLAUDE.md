# CLAUDE.md — คู่มือโปรเจกต์ (สำหรับ AI session ถัดไป)

บอท Telegram สำหรับงานถอน/ฝากเงินเกาหลี รันบน Railway ตลอด 24 ชม.
เป้าหมายหลัก (money-critical): **กันส่งสลิป/รายการถอนซ้ำที่ทำให้จ่ายเงินเกิน**

## โครงสร้าง (3 โมดูล — โมดูลเสริมแยกไฟล์ ไม่ทำพังของเดิม)

- **bot.py** — entry point + ฟีเจอร์หลัก
  - ตรวจข้อความซ้ำ "ในกลุ่มเดียวกัน" (SQLite `/data/dup_bot.db`)
  - เตือน "ถอนต่างสกุลเงิน" (เจอชื่อธนาคารเกาหลี + คำว่า "บาท" พร้อมกัน)
  - โหลด guard/crossgroup ผ่าน `try/except import` + เรียก `register(app)` ใน `main()`
- **guard.py** — ป้องกัน/รายงานกลุ่ม (เก็บ `/data/guard_storage.json`)
  - โหมด `ANTIKICK_MODE=audit` (ที่ใช้จริง): รายงานการ์ดละเอียดทุกการ เตะ/แบน/เพิ่ม/เข้า-ออก/ตั้ง-ถอดแอดมิน
  - จับ 2 ทาง: `chat_member` (ต้องเป็นแอดมิน) + service message (ไม่ต้องเป็นแอดมิน) กันซ้ำด้วย `_audit_once`
  - แคปช่า/กันสแปม มีโค้ดครบแต่ปิดไว้ (`CAPTCHA_ENABLED`, `ANTISPAM_ENABLED` = off)
  - แจ้งเตือนเมื่อบอทถูกเตะ/ถอด (`on_my_chat_member` → OWNER_ID/LOG_CHAT_ID)
- **crossgroup.py** — ตรวจข้อความซ้ำ "ข้ามกลุ่ม" (SQLite แยก `/data/cross_bot.db`)
  - ข้อความเดียวกันโผล่คนละกลุ่มภายในกรอบเวลา → เตือน "เคยส่งที่กลุ่ม X โดย A"
  - กัน false positive: ยาว ≥ `CROSS_MIN_LENGTH` + ต้องมีตัวเลข ≥ `CROSS_MIN_DIGITS` + ข้ามเลขบัญชีล้วน + `CROSS_IGNORE`
  - `CROSS_LOG_ONLY=on` = โหมดสังเกตการณ์ (ส่งเข้าห้อง Log เงียบในกลุ่ม)

## handler groups (อย่าให้ชนกัน)
`-1` guard antispam · `0` ตรวจซ้ำเดิม + คำสั่ง · `1` captcha · `2` antikick · `3` my_chat_member · `4` service-message audit · `5` crossgroup

## รันยังไง / Deploy
- Railway รัน `python bot.py` (ตาม `Procfile`), `run_polling(allowed_updates=Update.ALL_TYPES)`
- เก็บข้อมูลถาวรที่ Railway **Volume mount `/data`** (SQLite 3 ไฟล์ + guard JSON)
- Repo: `phineas101/telegram-dup-bot` · Railway project `097817df-6837-445d-a6cc-cb1eba02fe2b`,
  service `bot` `e68d351b-eaa2-4b64-8b82-e8ef518dfde4`, env production `5e0a3e0c-1746-4125-8e2a-126c026bcd32`

### ⚠️ Gotcha: auto-deploy พัง — push เฉย ๆ ไม่ deploy
GitHub auto-deploy ของ service นี้ใช้ไม่ได้ ("GitHub Repo not found")
**ต้องกระตุ้น deploy ด้วยการเปลี่ยน env var ใด ๆ** (เช่น set-variables ผ่าน Railway) → Railway จะ build จาก HEAD ล่าสุด
`REPLY_TO_ORIGINAL` เป็นตัวแปร dummy ไว้ bump เพื่อกระตุ้น deploy เท่านั้น (โค้ดไม่ได้อ่าน)

## กติกาการแก้โค้ด (สำคัญ)
- **ห้ามทำพังการตรวจซ้ำในกลุ่มเดิม** (money-critical) — แก้แล้วต้องเทสต์
- โมดูลเสริมต้อง self-contained + hook แบบ try/except (พังแล้วบอทเดิมยังรันได้)
- DB แยกไฟล์ต่อฟีเจอร์ ห้ามปน
- คอมเมนต์/ข้อความผู้ใช้เป็นภาษาไทย
- แก้เฉพาะไฟล์ที่เกี่ยวข้อง (โฟลเดอร์ `Manus/` ไม่ใช่ของบอท อย่าแตะ)

## เทสต์ก่อน deploy
```bash
python -m py_compile bot.py guard.py crossgroup.py        # syntax
# ทดสอบ logic แบบ offline: ตั้ง BOT_TOKEN=x แล้ว import ฟังก์ชันมาเรียกตรง ๆ กับ mock object
```
หลัง deploy: เช็ก Railway logs ว่าเห็น "บอทเริ่มทำงาน", "guard พร้อม", "cross-group พร้อม" และไม่มี Traceback

## env vars — ดูรายการเต็มใน README.md
ที่ตั้งไว้ปัจจุบัน (คร่าว ๆ): `BOT_TOKEN`, `DUP_WINDOW_MINUTES=1440`, `MIN_LENGTH=20`, `CURRENCY_WORDS=บาท`,
`GUARD_ENABLED=on`, `ANTIKICK_MODE=audit`, `OWNER_ID`, `LOG_CHAT_ID`, `LOG_THREAD_ID`,
`CROSS_GROUP_ENABLED=on`, `CROSS_LOG_ONLY`, `TZ_NAME=Asia/Bangkok`

## ข้อจำกัด Telegram (เคยอธิบายผู้ใช้ไปแล้ว)
ดู IP / ตำแหน่ง / เบอร์โทร / วันสมัคร / ใครลบข้อความ — **ทำไม่ได้** (API ไม่เปิด) ข้อมูลในการ์ด guard คือเพดานสูงสุดแล้ว
