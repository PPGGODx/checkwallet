# Check Wallet — สร้างไฟล์ APK อัตโนมัติผ่าน GitHub Actions

ชุดไฟล์นี้เตรียมพร้อมให้คุณอัปโหลดขึ้น GitHub แล้วให้ GitHub Actions ช่วย **Build ไฟล์ `.apk` อัตโนมัติ** พร้อม **ไอคอนแอป/เว็บที่ตั้งค่าครบทุกขนาด**

## โครงสร้างไฟล์
- `www/index.html` — ตัวแอป Check Wallet เวอร์ชันล่าสุด (ฝังรูปบัตรทั้ง 9 ใบ + favicon + โลโก้หัวแอป + PWA manifest)
- `www/manifest.json`, `www/icon-192.png`, `www/icon-512.png` — สำหรับโฮสต์เว็บ/PWA
- `assets/icon.png` — ไอคอนต้นฉบับความละเอียด 1024×1024
- `android-icons/mipmap-*` — ไอคอน Launcher ครบทั้ง 5 ความหนาแน่นหน้าจอ (ปกติ, กลม, adaptive foreground)
- `package.json`, `capacitor.config.json` — ตั้งค่า Capacitor 6 (`com.checkwallet.app`)
- `.github/workflows/build-apk.yml` — สคริปต์ GitHub Actions สำหรับสร้าง `app-debug.apk` พร้อมใส่ไอคอนแอปอัตโนมัติ

## วิธีทำเป็นไฟล์ APK บน GitHub
1. แตกไฟล์ `check-wallet-apk.zip`
2. สร้าง Repository ใหม่บน GitHub
3. อัปโหลดไฟล์และโฟลเดอร์ข้างในทั้งหมดขึ้นไปที่ Root ของ Repository (หากอัปโหลดผ่านหน้าเว็บแล้วไม่เห็น `.github` ให้กด **Add file → Create new file** ชื่อ `.github/workflows/build-apk.yml` แล้ววางเนื้อหาข้างใน)
4. เข้าแท็บ **Actions** รอ 3–5 นาทีจนขึ้นสีเขียว
5. กดเข้าไปดาวน์โหลด **CheckWallet-debug-apk** ในหัวข้อ **Artifacts** → แตกไฟล์ติดตั้ง `app-debug.apk` ลงมือถือ Android ได้เลย
