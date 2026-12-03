# CLAUDE.md — HR Desk (แผนกบุคคลและสวัสดิการ) มูลนิธิส่งเสริมศิลปาชีพฯ

กฎการทำงานสำหรับ Claude (และนักพัฒนา) ใน repo นี้ — อ่านก่อนแก้ทุกครั้ง
ตอบผู้ใช้เป็น **ภาษาไทย** เสมอ

> ⚠️ **repo นี้เป็น PUBLIC** — ทุกอย่างที่ commit ทุกคนบนอินเทอร์เน็ตอ่านได้ ห้ามมี secret, ข้อมูลพนักงาน, ไฟล์ Excel/CSV ข้อมูลจริง, รูป, หรือ SQL ที่มีรหัสผ่าน

## ภาพรวม
- เว็บแอปหน้าเดียว: **`index.html` คือแอปทั้งหมด** (สคริปต์อยู่ในไฟล์ · ตัวช่วยกลางชื่อ `H.*`) + `login.html`
  - `app.js`, `views.js`, `lib.js`, `schema.js` ที่รากเป็นไฟล์รุ่นเก่า **ไม่ถูกโหลด** — แก้ที่ `index.html` เท่านั้น
  - `desk-suite.js`, `advance-link.js` ใช้ร่วมกับ Team Desk (`supportfoundation-system/Teamdesk`) — **แก้แล้วต้องคัดลอกไปอีก repo ให้เหมือนกัน**
  - `app-links.js` = ค่าตั้งลิงก์ของ HR Desk (เทียบ `config.js` ของ Team Desk)
- Hosting: Vercel · Serverless `api/` (อัปโหลด/รายการไฟล์ Google Drive ผ่าน service account ใน Vercel env)
- ฐานข้อมูล: Supabase project `uhefxwccuqagnbrbidbh` · ใช้ได้เฉพาะ anon key ในหน้าเว็บ (`config.js`)
- HR Desk ไม่ใช้ service worker — `sw.js` มีไว้ล้าง service worker ที่ติดตั้งผิดเท่านั้น
- **ซิงค์สองทางกับ HRIS** (`supportfoundation-system/HRIS`, Supabase `sydijbrkbfvjrcxhfrlo`) ผ่าน postgres_fdw — HRIS ดึง/ส่งทุก 1 นาที (user `hris_sync`)
  - **`hr_employees` ของ HR Desk เป็นทะเบียนหลัก**
  - ตารางที่ซิงค์มี trigger `sync_src`/`sync_at` + tombstone `hr_sync_deletes` — เปลี่ยนชื่อ/ลบคอลัมน์ในตารางเหล่านี้ต้องแก้ฝั่ง HRIS (`hris_sync_tables`, ฟังก์ชัน pull/push) ด้วยเสมอ
  - ฟังก์ชันใน DB ต้องตั้ง `search_path` (ถูกเรียกผ่าน FDW)
  - เงินเดือน `hr_payroll` และ `hr_disbursements` → HRIS ทางเดียว (นำเข้าไฟล์รายงวดที่ HR Desk เหมือนเดิม)

## กฎข้อมูล (ตกลงกับผู้ใช้แล้ว — ห้ามเปลี่ยนเอง · ใช้ร่วมกับ HRIS)
1. จับคู่คน: **เลขบัตรประชาชน 13 หลักก่อน → แล้วจึงชื่อ-นามสกุล** (ใช้ชื่อเมื่อตรงคนเดียวเท่านั้น)
2. **วันที่เป็น วัน/เดือน/ปี พ.ศ.** ทั้งแสดงผล ช่องกรอก (`H.beDate`, `H.fd`, `H.isoToBE`, `H.beToIso`) นำเข้า (`H.normDate`) และส่งออก CSV (`H.csv`) · ฐานข้อมูลเก็บ ค.ศ.
3. เบอร์โทร/เลขบัญชี **ไม่มีขีด** (ตัวดัก `aa_norm_contact`)
4. รหัสเจ้าหน้าที่ (`staff_code`) ว่างไว้ — มูลนิธิจะกำหนดใหม่ ห้ามออกรหัสอัตโนมัติ
5. รูปพนักงาน (`photo_url`) มาจากคลังสัญญาจ้างผ่าน HRIS — HRIS ส่งคืนให้ทุก 15 นาที
6. ลูกจ้างชั่วคราว / ที่ปรึกษา-ผู้เชี่ยวชาญ: ใส่ยอดใน **ค่าตอบแทน (`comp_allowance`)** เงินเดือนฐานว่าง/0 · ลำดับ เงินเดือนฐาน → ค่าวิชาชีพ → ค่าตอบแทน
7. ผู้พ้นสภาพ → ล็อก ไม่ลบ · มีสถานะ "เลิกจ้าง"
8. งาน/ประชุมของทีม HR อยู่ที่ Team Desk ไม่ใช่ HR Desk/HRIS

## ความปลอดภัย & PDPA
- ห้ามใส่ service_role key / รหัสผ่าน / secret ในโค้ดหรือ repo — ใช้ Vercel env / Supabase vault เท่านั้น
- ห้ามใช้ข้อมูลจริงของพนักงานในการทดสอบ — ข้อมูลจำลองเท่านั้น · ห้ามพิมพ์ชื่อจริง/เลขบัตรในแชตหรือ commit
- escape ทุกค่าที่แสดง (`H.esc`) · RLS ทุกตาราง · บันทึกการเปลี่ยนแปลงข้อมูลสำคัญ

## ขั้นตอนทำงาน
- **ห้าม push เข้า `main` โดยตรง** — branch → commit → Pull Request → ผู้ใช้ตรวจ + ลอง Vercel Preview → merge
- SQL: เขียนเป็นไฟล์ให้ผู้ใช้รันเองใน SQL Editor (รันซ้ำได้ · มีบรรทัดย้อนกลับ · ระบุว่ารันที่ HR Desk หรือ HRIS และลำดับ) · **ไม่ commit ไฟล์ SQL ที่มีรหัสผ่าน** · Claude ไม่รัน SQL บนระบบจริง
- ทดสอบก่อนส่ง: `node --check` สคริปต์ใน `index.html` · Playwright + Supabase client จำลอง
- หลีกเลี่ยงการขึ้นระบบช่วงนำเข้าเงินเดือนปลายเดือน · ทุก release มีแผนย้อนกลับ (revert PR)
