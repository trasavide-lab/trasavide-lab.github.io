# Website CALIBRE — SNBT 2027

Website statis HTML/CSS/JavaScript untuk GitHub Pages.

## Jalankan lokal di Xubuntu
Buka terminal pada folder ini, lalu jalankan:
```bash
python3 -m http.server 8000
```
Buka http://localhost:8000

## Publikasikan melalui GitHub
Pastikan repository bernama `trasavide-lab.github.io` (sesuaikan jika username GitHub berbeda), kemudian dari folder project:
```bash
git init
git add .
git commit -m "Buat website CALIBRE SNBT 2027"
git branch -M main
git remote add origin https://github.com/trasavide-lab/trasavide-lab.github.io.git
git push -u origin main
```
Lalu buka repository di GitHub → Settings → Pages → Build and deployment → Deploy from a branch → pilih `main` dan folder `/ (root)` → Save.

Jika repository sudah ada dan memiliki remote, jangan jalankan `git remote add origin` lagi. Periksa dengan `git remote -v`.

## Catatan
- Nomor WhatsApp, biaya, dan alamat diambil dari poster yang diberikan.
- Pastikan informasi program, biaya, syarat garansi, dan nomor kontak masih benar sebelum dipublikasikan.
- Website ini tidak memiliki database atau sistem login; tombol pendaftaran membuka WhatsApp.
