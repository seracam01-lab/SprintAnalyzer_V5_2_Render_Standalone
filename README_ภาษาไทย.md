# Sprint Analyzer V5.2 — AI ARM Fix (Render Standalone)

โปรเจกต์นี้แยกเฉพาะ Sprint Analyzer ออกจาก ZIP ต้นฉบับ โดยนำหน้า `sprint-analyzer/index.html` มาเป็น `public/index.html` และสร้าง Node.js server สำหรับโฮสต์เว็บไซต์บน Render **ไม่รวม Photo Finish**

## ขั้นตอนอัปโหลด GitHub
1. สร้าง Repository ใหม่ `Sprint-Analyzer-V5-2` (ไม่อัปโหลดทับ V5.1)
2. แตก ZIP แล้วเปิดโฟลเดอร์ที่มี `server.js`, `package.json`, `render.yaml` และ `public/`
3. อัปโหลดไฟล์และโฟลเดอร์ **ภายใน** โฟลเดอร์นี้ขึ้น GitHub แล้ว Commit
4. ตรวจว่าหน้าแรก Repository มี `server.js`, `package.json`, `render.yaml`, `public/` และเมื่อเข้า `public/` เห็น `index.html`

## ขั้นตอน Render
1. Render Dashboard → New → Web Service → GitHub → เลือก Repo `Sprint-Analyzer-V5-2`
2. Language Node, Branch main, Root Directory เว้นว่าง
3. Build Command `npm install`; Start Command `npm start`
4. Health Check Path `/api/health`; instance Free หากมีให้เลือก
5. Deploy เมื่อ Live ให้เปิด URL ที่ Render แสดง (HTTPS)

## วิธีทดสอบ
1. เปิด `https://<your-site>.onrender.com/api/health` ต้องตอบ JSON `ok: true`
2. เปิดเว็บไซต์หลัก ลองโหมดจำลองนักวิ่ง (ไม่ต้องใช้กล้อง) ตรวจเวลาและกราฟ
3. ทดสอบ MP4 ด้วยวิดีโอในเครื่อง แล้วตรวจสิทธิ์โหลด AI
4. ทดสอบโหมดกล้องสด โดยอนุญาต Camera ในเบราว์เซอร์
5. เมื่อกด ARM ให้ตรวจการเปิดกล้องและสถานะ AI

## ข้อจำกัด
- ตัวเว็บเป็นหน้า HTML ที่ดึงมาจาก ZIP ผู้ใช้ มีการแก้ไขเฉพาะชื่อหน้าและการจัดโฮสต์ ไม่ได้เขียนฟังก์ชันจับเวลาใหม่
- AI MediaPipe และโมเดลใช้ CDN/อินเทอร์เน็ต ไม่ได้รวมเป็นไฟล์ในแพ็กเกจนี้
- โค้ดผ่านการตรวจ syntax แต่ยังไม่ได้ทดสอบกล้อง การประมวลผล AI และการจับเวลาในสนามจริง
- Render `Live` ยืนยันการทำงานของเซิร์ฟเวอร์เท่านั้น ไม่รับรองความแม่นยำการจับเวลาหรือความพร้อมแข่งขัน
- อย่าใช้เวลาที่วัดได้เป็นผลแข่งขันมาตรฐานโดยไม่มีการสอบเทียบและทดสอบอุปกรณ์
