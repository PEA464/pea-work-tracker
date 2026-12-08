PEA Work Tracker V0.2 — Frontend Prototype

วิธีเปิด: แตกไฟล์ ZIP แล้วดับเบิลคลิก index.html (Chrome หรือ Edge)
หรือนำโฟลเดอร์ที่แตกไฟล์ไป Deploy บน Netlify แบบ Static Site
ไม่ต้องติดตั้ง Node.js ไม่ต้องใช้ API key และไม่ต้องเชื่อม Supabase

มี Dashboard, ตารางค้นหา/กรองงาน, Kanban, Timeline, TV Mode, เพิ่ม/แก้ไข/ยกเลิกงาน, คืนสถานะ, Export CSV, Backup/Restore JSON, ประวัติในเครื่อง
ข้อมูลเป็นตัวอย่าง 12 งาน แผนกและผู้รับผิดชอบเป็นข้อมูลจำลอง
บันทึกด้วย LocalStorage; อาจแตกต่างกันตามเบราว์เซอร์และกรณีเปิดไฟล์โดยตรง ควรสำรอง JSON ก่อนล้างข้อมูลเบราว์เซอร์หรือย้ายเครื่อง
การอัปเดตข้ามแท็บรองรับเมื่อใช้ origin และโปรไฟล์เบราว์เซอร์เดียวกัน ไม่ใช่การซิงก์ระหว่างเครื่อง
ยังไม่มี Login, Google Sheets, Supabase, Realtime Server, หรือประวัติที่ใช้ตรวจสอบตัวตนได้จริง
ไม่ควรนำข้อมูลจริงที่เป็นความลับมาใส่ในต้นแบบ

ส่วน Data Service อยู่ในตัวแปร store ใน app.js เป็น local adapter; เมื่อเชื่อม API จริงต้องปรับเป็น async และเพิ่ม Auth/RLS, การจัดการการซิงก์, และตรวจสอบข้อมูลตาม Google Sheets จริง

เวอร์ชัน 0.2: แยกไฟล์ index.html, style.css, app.js จากโค้ดต้นฉบับโดยคงตรรกะและ LocalStorage key เดิม
เปิดโฟลเดอร์ใน VS Code คลิกขวา index.html > Open with Live Server
หากมีข้อมูลทดลอง ให้สำรอง JSON ก่อนอัปเดตไฟล์ ควรใช้ URL/port/เบราว์เซอร์เดิม หรือ Restore JSON หากย้าย origin
