# GitOps Architecture Demo

โครงสร้างรีโปสำหรับหน้าเว็บสรุปสถาปัตยกรรม **Kubernetes CI/CD + GitOps** (ไฟล์ HTML แบบ static) พร้อมไฟล์ช่วยสำหรับการรันบนเครื่อง/ใน Docker และเวิร์กโฟลว์สำหรับ GitHub Pages

![diagram](assets/images/diagram.png)

## โครงสร้างไฟล์
```
gitops-architecture-demo/
├─ index.html               # หน้าเว็บหลัก (คัดลอกจาก flow-detail.html)
├─ assets/
│  └─ images/
│     └─ diagram.png        # ไดอะแกรม (ถ้ามี)
├─ Dockerfile               # สร้างอิมเมจ nginx เสิร์ฟไฟล์ static
├─ docker-compose.yml       # รันด้วย docker compose
├─ .github/workflows/pages.yml  # ดีพลอย GitHub Pages อัตโนมัติเมื่อ push main
├─ .gitignore
└─ LICENSE (MIT)
```

## วิธีรันแบบเร็วที่สุด (ไม่ต้องติดตั้งอะไร)
- ดับเบิลคลิก `index.html` เพื่อเปิดในเบราว์เซอร์

## วิธีรันด้วย Python HTTP server
```bash
python3 -m http.server 8000
# เปิด http://localhost:8000
```

## วิธีรันด้วย Docker
```bash
docker compose up -d
# เปิด http://localhost:8080
```

## วิธีสร้างรีโปและ push ขึ้น GitHub
> แทนที่ `YOUR_REPO_URL` ด้วย URL ของรีโปที่สร้างบน GitHub/GitLab/Bitbucket

```bash
git init
git add .
git commit -m "Initial commit: GitOps architecture demo"
git branch -M main
git remote add origin YOUR_REPO_URL
git push -u origin main
```

## เปิดใช้ GitHub Pages
- ไปที่ **Settings → Pages** ของรีโป
- เลือก **Source: GitHub Actions** (เวิร์กโฟลว์ pages.yml จะจัดการดีพลอยให้)
- เมื่อ push สำเร็จ จะเห็น URL ของเพจในแท็บ **Actions** และ **Pages**

## ไลเซนส์
MIT — แก้ไขชื่อผู้ถือลิขสิทธิ์ในไฟล์ `LICENSE` ตามที่ต้องการ
