# English Speaking Coach PWA — Offline-first build

## ความสามารถ
- บทเรียนและคำศัพท์ใช้งานได้จากไฟล์ที่ cache ไว้
- ประวัติและคำตอบเก็บใน localStorage ของอุปกรณ์
- ตรวจ Grammar เบื้องต้นได้โดยไม่ใช้อินเทอร์เน็ต
- เมื่อกำหนด AI Backend URL แล้ว คำตอบที่ส่งไม่สำเร็จหรือเกิดขณะออฟไลน์จะถูกเข้าคิวไว้
- เมื่อกลับมาออนไลน์ แอปจะลองส่งรายการคิวให้ Backend โดยอัตโนมัติ และมีปุ่มซิงก์ด้วยตนเอง
- การอ่านออกเสียงและ Speech Recognition ขึ้นอยู่กับความสามารถของเบราว์เซอร์/ระบบปฏิบัติการ

## ติดตั้งบน iPhone
1. อัปโหลด `index.html`, `manifest.webmanifest`, `sw.js` ไปยัง HTTPS hosting เช่น GitHub Pages
2. เปิด URL ด้วย Safari
3. กด Share > Add to Home Screen > Add

## การเชื่อมต่อ AI
ต้องมี Backend API ที่คุณควบคุมและตั้งค่า URL ใน Settings ของแอป
แอปส่ง POST JSON รูปแบบ:
`{"message":"...","lesson":"...","task":"..."}`

Backend ควรตอบ JSON:
`{"corrected":"Corrected sentence","explanation":"Why it is better","score":85}`

ข้อสำคัญ:
- อย่าใส่ secret/API key ไว้ใน HTML หรือ JavaScript ที่เผยแพร่ให้ผู้ใช้
- Backend ควรใช้ HTTPS, ตรวจสอบการใช้งาน, จำกัดอัตราคำขอ และคุ้มครองข้อมูลผู้เรียน
- หากไม่มี Backend URL แอปจะยังฝึกบทเรียนและตรวจ Grammar เบื้องต้นแบบออฟไลน์ได้ แต่จะไม่มีการตรวจ AI จริง
- การซิงก์เป็นการส่งคำตอบที่รออยู่ไปให้ AI; ผลตอบกลับจะอัปเดตประวัติในอุปกรณ์นี้ ไม่ใช่ซิงก์ข้ามอุปกรณ์หรือคลาวด์
