# EduPass Dashboard

หน้าเว็บทดลองติดตามข้อมูล Education ID ของสถานศึกษา สพป.สงขลา เขต 3 โดยเรียก API จาก Browser โดยตรง

## เริ่มใช้งาน
1. เปิด GitHub Pages ใน Settings → Pages
2. เลือก Deploy from a branch
3. เลือก branch `main` และ folder `/ (root)`
4. Save แล้วรอ GitHub Pages เผยแพร่เว็บไซต์

## API
`https://edudashboard.id.th/api/v1/dashboard/area/summaries-by-organization`

พารามิเตอร์หลัก: affiliation_code=10, province=สงขลา, zone=สพป, subzone=สพป.สงขลา เขต 3

## หมายเหตุ
- หาก Browser แสดง CORS error ผู้ให้บริการ API ต้องอนุญาต Origin ของ GitHub Pages หรือจำเป็นต้องมี backend proxy
- การอ่านข้อมูลและคำนวณสถิติจะต้องปรับให้ตรงกับ JSON Response จริง หาก API ใช้ชื่อ field หรือโครงสร้างต่างจากที่คาดการณ์ไว้
- ขณะนี้หน้าเว็บแสดงข้อมูลเฉพาะรายการของหน้าที่เรียก (50 รายการต่อหน้า)
