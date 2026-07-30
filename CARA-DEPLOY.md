# Cara Deploy Kalender ke Vercel

Folder ini adalah situs statis siap pakai (index.html, manifest.json, sw.js, ikon).
Setelah online, aplikasi ini bisa "Instal" beneran seperti app native di HP (Android: muncul
banner Instal otomatis; iPhone: Share → Add to Home Screen).

## Opsi A — Paling Cepat (Vercel CLI, tanpa GitHub)

1. Install Node.js kalau belum ada (https://nodejs.org).
2. Buka terminal, masuk ke folder ini:
   ```
   cd kalender-app
   ```
3. Install Vercel CLI (sekali saja):
   ```
   npm i -g vercel
   ```
4. Deploy:
   ```
   vercel
   ```
   - Login pakai email/GitHub saat diminta.
   - Pilih "Set up and deploy" → Enter semua pertanyaan default (Enter saja).
5. Setelah selesai, Vercel kasih URL seperti `https://kalender-app-xxxx.vercel.app`.
   Buka URL itu di HP → siap diinstal.
6. Untuk update berikutnya cukup jalankan `vercel --prod` lagi dari folder ini.

## Opsi B — Lewat GitHub + Dashboard Vercel

1. Buat repo baru di GitHub, upload semua file di folder ini.
2. Buka https://vercel.com/new, login, pilih "Import Git Repository".
3. Pilih repo tadi → klik Deploy (tidak perlu ubah setting apa pun, ini situs statis).
4. Vercel kasih URL publik → buka di HP untuk instal.

## Catatan

- Semua file (index.html, manifest.json, sw.js, ikon) harus ada di root folder yang di-deploy.
- Data agenda tersimpan di localStorage browser HP masing-masing (per perangkat/browser).
- Kalau mau custom domain, tambahkan lewat tab "Domains" di dashboard project Vercel.
