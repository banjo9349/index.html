# Beef Cuts Master 3D

แอพกายวิภาคและชิ้นส่วนเนื้อวัว 3D (PWA) ติดตั้งลงหน้าจอมือถือได้

## วิธีอัปโหลดขึ้น GitHub + เปิดใช้งาน
1. สร้าง repository ใหม่บน GitHub (เช่นชื่อ `beef-cuts-app`)
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (รวมโฟลเดอร์ `icons` และ `.github`) ไปที่ branch `main`
3. ไปที่ Settings → Pages → Source เลือก **GitHub Actions**
4. รอ Actions รันเสร็จ จะได้ลิงก์ `https://<username>.github.io/beef-cuts-app/`
5. เปิดลิงก์ใน Chrome บนมือถือ → เมนู ⋮ → **ติดตั้งแอป / Add to Home screen**

## ไฟล์
- `index.html` – ตัวแอป
- `manifest.webmanifest`, `sw.js`, `icons/` – ส่วนที่ทำให้เป็นแอพติดตั้งได้และใช้ออฟไลน์ได้
- `.github/workflows/pages.yml` – ดีพลอยอัตโนมัติ
