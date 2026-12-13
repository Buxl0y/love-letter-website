# Love Letter Website 💌

เว็บไซต์บอกรักโทนชมพูพาสเทล สร้างด้วย HTML, CSS และ JavaScript แบบไม่ต้องติดตั้งแพ็กเกจ

## เปิดใช้งาน
เปิดไฟล์ `index.html` ในเบราว์เซอร์ หรือเปิด GitHub Pages ตามขั้นตอนด้านล่าง

## เปิด GitHub Pages
1. เข้า Settings ของ Repository
2. เลือก Pages
3. ในส่วน Build and deployment เลือก Deploy from a branch
4. เลือก Branch: `main` และ Folder: `/ (root)`
5. กด Save แล้วรอ GitHub สร้างเว็บไซต์

เว็บไซต์จะอยู่ที่ `https://buxl0y.github.io/love-letter-website/`

## ปรับแต่งข้อความ
เปิด `index.html` แล้วแก้ข้อความในส่วน:
- หัวข้อหน้าแรก: `For Someone Special`
- ข้อความจดหมาย: ภายใน `<article class="letter">`
- กล่องความทรงจำ: ภายใน `<section class="memories">`

## เพิ่มเพลง
1. เพิ่มไฟล์เพลงลงใน Repository เช่น `music/our-song.mp3`
2. เปิด `index.html`
3. เปลี่ยน `const MUSIC_URL = '';` เป็น `const MUSIC_URL = './music/our-song.mp3';`

หมายเหตุ: เบราว์เซอร์จะอนุญาตให้เล่นเพลงหลังจากผู้เข้าชมกดปุ่มเพลงแล้วเท่านั้น
