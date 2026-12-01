# Excel Office & Factory Pro

บทเรียน Microsoft Excel 20 ระดับสำหรับงานออฟฟิศและโรงงาน (ภาษาไทย) — เว็บไฟล์เดียว `index.html` เปิดในเบราว์เซอร์ได้ทันที ไม่ต้องติดตั้งอะไร

## มีอะไรบ้าง
- 20 บท ตั้งแต่พื้นฐาน คีย์ลัด, SUM/SUBTOTAL, IF/SUMIFS, VLOOKUP/XLOOKUP, INDEX+MATCH, ข้อความ, วันที่/OT, Data Validation, PivotTable ไปจนถึงสูตรสำหรับ Production Control และสูตรลับ (REPT, BAHTTEXT, AGGREGATE, CONVERT)
- บทขั้นสูง 15–20:
  - **15** Dynamic Array — FILTER, UNIQUE, SORT, XLOOKUP หลายเงื่อนไข (ผลลัพธ์ Spill จริงใน Sandbox)
  - **16** Power Query — แล็บจำลอง Applied Steps ล้างไฟล์ Export จากระบบ
  - **17** Excel สำหรับคลังสินค้า — ABC Analysis, Inventory Turnover, Stock Aging, Cycle Count Accuracy
  - **18** Excel Table, Structured Reference (`tblStock[Qty]`, `[@Qty]`) และการจัดหน้า Dashboard
  - **19** What-If — Goal Seek, Scenario Manager, Data Table (มีแล็บกดลองได้)
  - **20** LET & LAMBDA — ตั้งชื่อตัวแปรในสูตร และสร้างฟังก์ชันของทีม เช่น `=PACKQTY()`
- **Formula Sandbox** — พิมพ์สูตรจริงแล้วระบบคำนวณและตรวจคำตอบให้ (รองรับ + − × ÷ ^ %, การอ้างอิงทั้งคอลัมน์ เช่น `D:D`, ฟังก์ชันซ้อนกัน, Dynamic Array/Spill, Structured Reference, LET/LAMBDA)
- แบบทดสอบท้ายบท, แล็บจำลอง Conditional Formatting / PivotTable / KPI โรงงาน / Power Query / What-If
- Cheat Sheet รวมสูตรและคีย์ลัด พร้อมปุ่มคัดลอก
- บันทึกความคืบหน้าในเบราว์เซอร์ (localStorage)

## วิธีใช้
ดาวน์โหลด `index.html` แล้วดับเบิลคลิกเปิด หรือเปิด GitHub Pages ของ repo นี้

## หมายเหตุ
ตัวคำนวณใน Sandbox เป็นตัวจำลองที่เขียนด้วย JavaScript รองรับเฉพาะฟังก์ชันที่ใช้ในบทเรียน ไม่ใช่ Excel เต็มรูปแบบ
