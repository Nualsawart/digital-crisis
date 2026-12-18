# DIGITAL CRISIS V2 — Frontend alpha
ต้นแบบเครื่องเดียวสำหรับ ม.6 มี 3 ภารกิจ 9 STEP คะแนนเต็ม 300

## ทดลองบนเครื่อง
ติดตั้ง Node.js 22 จาก nodejs.org เปิด terminal ในโฟลเดอร์นี้ แล้วรัน `npm install` และ `npm run dev` เปิด URL ที่ terminal แสดง

## GitHub Pages
สร้าง public repository ใหม่ชื่อ digital-crisis อัปโหลดไฟล์ทั้งหมดรวม .github (ห้ามอัปโหลด node_modules) ให้ branch เป็น main แล้วเลือก Settings > Pages > Source > GitHub Actions จากนั้น Actions > Deploy game > Run workflow เมื่อสำเร็จเปิด URL ใน Settings > Pages

## ข้อจำกัด
ยังไม่ได้ build เนื่องจากสภาพแวดล้อมสร้างไฟล์ไม่สามารถเชื่อม npm registry ได้ ยังไม่ทดสอบในเบราว์เซอร์ ไม่มี lockfile ให้สร้างจาก npm install แล้ว commit ภายหลัง ไม่มีระบบ multiplayer, Google Sheets, ตัวจับเวลา, คะแนนสถานะสะสม, เสียง, ภาพตัวละคร หรือการป้องกันการเปิดดูเฉลยจาก source ข้อมูลบทบาทเปิดได้บนเครื่องเดียวเพื่อทดลองเท่านั้น ไม่ควรใช้เป็นการสอบจริง เนื้อหายังไม่ได้เทียบหนังสือและเวลาเล่นยังไม่ผ่านการทดลอง
