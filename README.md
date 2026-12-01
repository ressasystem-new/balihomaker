# Baliho Maker – INFO DANA BOSP 2027

Aplikasi statis untuk GitHub Pages.

## Cara menerbitkan
1. Buat repository GitHub baru, misalnya `baliho-maker`.
2. Atur repository menjadi Public (agar GitHub Pages gratis dapat diakses publik).
3. Unggah `index.html` ke direktori utama repository.
4. Buka Settings → Pages.
5. Pada Build and deployment pilih Deploy from a branch.
6. Pilih branch `main` dan folder `/ (root)`, lalu Save.
7. Tunggu proses deployment selesai. Buka URL GitHub Pages yang ditampilkan di bagian Pages.

## Catatan
- File utama harus bernama `index.html` dan berada di root repository.
- Aplikasi ini berjalan sebagai halaman web statis; file Apps Script (`Kode.gs` dan `appsscript.json`) tidak diperlukan untuk penerbitan GitHub Pages.
- Pastikan seluruh fitur diuji setelah diterbitkan, khususnya pemilihan sekolah dan ekspor PNG.
