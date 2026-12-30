# Deploy Landing Page — rezekitenang.com (Cloudflare Pages)

Folder ini (`website-rezekitenang/`) adalah paket deploy-nya. `index.html` adalah satu file mandiri (self-contained, ~3,9 MB — cover & logo asli sudah inline di dalamnya, bukan gambar ulang). Folder `assets/` menyimpan cover & logo asli sebagai arsip.

**Revisi 5 Des 2026, 00:51 WIB — v1.1 (NotebookLM) sudah masuk ke file ini:** struktur zero-spoiler — hero quote baru, Cermin Rasa, Pohon vs Buah, Curiosity Bullets — 179 halaman (bukan 173), klaim PDF & ePub (file ePub v1.6 sudah ada), footer sesuai persetujuan Aryo, meta description & keywords TANPA klaim doa (buku TIDAK berisi doa — keyword doa hanya untuk artikel terpisah, bukan isi buku; dikoreksi 5 Des 2026 malam). **Menu Artikel DISEMBUNYIKAN total** (0 dari 19 artikel sudah ada halamannya — aturan Aryo: tampilkan hanya artikel yang halamannya sudah ada; kode menu tersimpan dengan komentar di dalam file). Tombol donasi hero + donasi keduanya hidup ke https://lynk.id/rezekitenang. Kata "wakaf" tidak muncul di halaman. File di folder ini sudah yang terbaru — jangan deploy dari file lain.

Status: zona Cloudflare sudah Active (4 Des 2026, 15:28 WIB). Yang belum: deploy file ini ke Pages + sambungkan domain.

## Cara 1 — paling cepat: Direct Upload (tanpa GitHub)

1. Buka dash.cloudflare.com → menu kiri **Workers & Pages** → **Create** → tab **Pages** → **Upload assets**.
2. Nama project: `rezeki-tenang`.
3. Drag & drop folder `website-rezekitenang/` (atau zip isinya) → **Deploy site**.
4. Cloudflare memberi URL sementara `*.pages.dev` — buka dan cek tampilannya.
5. Sambungkan domain: di project Pages → **Custom domains** → **Set up a custom domain** → ketik `rezekitenang.com` → **Continue** → **Activate domain**. (Tambahkan juga `www.rezekitenang.com` kalau mau.)
6. Tunggu sebentar, lalu buka https://rezekitenang.com — landing page harus hidup.

## Cara 2 — via GitHub (update gampang ke depannya)

1. Buat repo GitHub baru, misal `rezeki-tenang`, upload isi folder ini ke repo.
2. Di Cloudflare: **Workers & Pages** → **Create** → **Pages** → **Connect to Git** → pilih repo.
3. Framework preset: **None / Static HTML**. Build command: kosongkan. Output directory: `/` (root).
4. **Save and Deploy**. Setiap push file baru ke GitHub, Cloudflare auto-deploy.
5. Sambungkan custom domain seperti langkah 5 di Cara 1.

## Yang masih TODO (jangan dikarang)

- [x] **Link Lynk.id — SELESAI:** tombol donasi di hero DAN di section donasi sudah aktif mengarah ke https://lynk.id/rezekitenang (akun aryomoerdos@gmail.com, username rezekitenang, diverifikasi live 4 Des 2026, 21:36 WIB). Buka di tab baru.
- [ ] **GA4** — cari `TODO GA4` di `<head>`, ganti `G-XXXXXXXXXX` dengan Measurement ID asli, lalu hapus tanda komentar `<!-- -->` di sekitarnya.
- [ ] **Meta Pixel** — cari `TODO Meta Pixel` di `<head>`, ganti `PIXEL_ID` dengan ID asli, lalu hapus tanda komentarnya.
- [ ] **Nomor WA** — belum diputuskan nomor mana yang dipakai; jangan cantumkan dulu.

## Yang TIDAK boleh ditambahkan ke halaman ini

Aturan wakaf: website hanya untuk ebook + dakwah. No iklan, no affiliate, no jualan kaos/stiker/mug di rezekitenang.com. Jualan merch jalurnya terpisah (TikTok Shop/Showcase, WA, marketplace).

## Kalau ada revisi

Edit `index.html` di folder ini, lalu deploy ulang (Cara 1: upload ulang; Cara 2: push ke GitHub). Versi preview di Muse (Space "Landing Page Rezeki Tenang") adalah versi tinjau — file di folder ini yang jadi patokan deploy.
