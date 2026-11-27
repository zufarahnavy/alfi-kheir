# Panduan Instalasi — Alfi Kheir Property v1.0.0

Aplikasi terdiri dari dua bagian yang dipasang terpisah:

| Bagian | Isi | Dipasang di |
| :-- | :-- | :-- |
| **Backend** | 11 berkas `.gs` + `appsscript.json` | Google Apps Script di **akun Google Direktur** |
| **Frontend** | ZIP `alfi-kheir-property-frontend.zip` (berisi `index.html`, `css/`, `js/`, `assets/`, dll.) | GitHub Pages |

Data tersimpan di 5 Google Spreadsheet dan folder Google Drive milik akun Direktur. Staf tidak memakai akun Google — mereka masuk dengan username + PIN aplikasi.

> **Keamanan akun Google Direktur.** Semua data ada di akun ini. Aktifkan **verifikasi 2 langkah**, jangan bagikan spreadsheet/folder ke siapa pun, dan jangan menambah editor ke proyek Apps Script. Siapa pun yang punya akses edit proyek bisa melihat Script Properties (kunci rahasia).

---

## 0. Coba dulu tanpa memasang apa pun (Mode Demo)

Selama `js/config.js` belum berisi URL server, aplikasi otomatis berjalan dalam **Mode Demo**: backend dijalankan di browser dan data contoh (4 proyek, 190 kavling, 128 konsumen, ±350 transaksi keuangan, ±900 foto progres ilustrasi, dokumen resmi ber-QR) disimpan hanya di browser itu.

- Akun demo: `direktur`, `rian` (Marketing), `citra` (Admin KPR), `syarif` (Pengawas), `rizki` (Pembelian), `budi` (Keuangan) — **PIN semua: 246810**. Di halaman login tersedia tombol masuk cepat.
- Menu profil → **Atur ulang data demo** untuk kembali ke data awal.
- Setelah URL server diisi, Mode Demo tetap bisa dibuka dengan menambahkan `?demo` di alamat, misalnya `https://username.github.io/alfi-kheir/?demo`.

---

## 1. Pasang backend (Google Apps Script)

### 1a. Buat proyek
1. Masuk ke **https://script.google.com** dengan akun Google Direktur.
2. Klik **Proyek baru**. Ganti nama proyek (kiri atas) menjadi `Alfi Kheir Property API`.
3. Buka **⚙ Setelan Proyek** → centang **Tampilkan file manifes "appsscript.json" di editor**. Pastikan **Zona waktu = (GMT+07:00) Jakarta**.

### 1b. Tempel berkas
1. Kembali ke **Editor** (ikon `< >`).
2. Klik `appsscript.json` → hapus semua isinya → tempel isi berkas `appsscript.json` dari paket → **Simpan** (Ctrl+S).
3. Klik berkas `Kode.gs` (bawaan bernama `Kode.gs`/`Code.gs`) → hapus isinya → tempel isi `Kode.gs`. Bila namanya `Code.gs`, ganti nama menjadi `Kode`.
4. Untuk 10 berkas lainnya, klik **＋ → Skrip**, beri nama **tanpa** `.gs` (editor menambahkannya sendiri), lalu tempel isinya:

   `Lib` · `Konsumen` · `Pembangunan` · `Keuangan` · `Dashboard` · `Panel` · `Notifikasi` · `DocEngine` · `Impor` · `Setup`

   Urutan berkas tidak berpengaruh. Beberapa berkas cukup panjang (`Kode.gs`, `Setup.gs`, `Konsumen.gs`) — pastikan tertempel utuh sampai baris terakhir sebelum menyimpan.
5. **Simpan semua** (Ctrl+S).

### 1c. Jalankan setup (sekali)
1. Di bilah atas, pilih fungsi **`setupAppEnvironment`** → klik **▶ Jalankan**.
2. Muncul permintaan izin → **Tinjau izin** → pilih akun Direktur → **Lanjutan** → **Buka Alfi Kheir Property API (tidak aman)** → **Izinkan**. Peringatan "tidak aman" muncul karena skrip buatan sendiri belum diverifikasi Google; skrip hanya mengakses Drive/Sheets/Docs milik akun ini.
3. Tunggu ±1–2 menit sampai **Log eksekusi** menampilkan `✅ SETUP SELESAI`. **Salin dan simpan** dari log:
   - **PIN awal Direktur** (username `direktur`) — hanya tampil sekali, wajib diganti saat login pertama.
   - PIN awal akun staf **demo** (rian, siti, citra, syarif, hendro, rizki, budi) bila ingin mencoba alur antar-peran di server.
   - Tautan 5 spreadsheet dan folder Drive (cukup untuk referensi — **jangan ubah data/kolom langsung di spreadsheet**; gunakan Panel Kontrol → Isi Database agar tercatat di audit log).

Setup aman dijalankan ulang: tidak menimpa data, kunci rahasia, maupun PIN yang sudah ada. Setup juga memasang dua trigger otomatis: `pemicuMenit` (antrean notifikasi + menjaga server tetap cepat) dan `tugasHarian` (06.00 — cek rantai audit, cadangan, pengingat, email ringkasan).

### 1d. Deploy sebagai Web App
1. **Terapkan → Deployment baru** → ikon ⚙ → pilih **Aplikasi web**.
2. Deskripsi: `v1.0.0` · **Jalankan sebagai: Saya** · **Siapa yang memiliki akses: Siapa saja**.
3. Klik **Terapkan** → salin **URL aplikasi web** (berakhiran `/exec`).
4. Uji: buka `URL…/exec?action=publik.identitas` di browser. Harus tampil JSON berisi `"success":true` dan nama aplikasi.

> "Siapa saja" diperlukan karena staf tidak login dengan akun Google. Gerbangnya adalah token sesi aplikasi + pemeriksaan izin di server pada setiap permintaan — memanggil URL tanpa token hanya mendapat penolakan (dan tercatat).

---

## 2. Script Properties (kunci rahasia)

Semua rahasia disimpan di **⚙ Setelan Proyek → Properti skrip**, dibuat otomatis oleh setup. **Jangan diubah, dihapus, atau disalin ke tempat lain** (kode, spreadsheet, chat, README).

| Kunci | Isi | Diisi oleh |
| :-- | :-- | :-- |
| `SESSION_SECRET` | Penandatangan token sesi (HMAC) | Setup, otomatis |
| `NIK_KEY` | Kunci enkripsi & hash NIK | Setup, otomatis — **jika hilang, NIK lama tidak bisa dibuka** |
| `DOC_HMAC_KEY` | Tanda tangan kode verifikasi dokumen resmi | Setup, otomatis |
| `SS_INTI`, `SS_KONSUMEN`, `SS_BANGUN`, `SS_KEUANGAN`, `SS_LOG` | ID spreadsheet per modul | Setup, otomatis |
| `FOLDER_ROOT`, `FOLDER_*` | ID folder Drive (dokumen, foto, bukti, aset, cadangan) | Setup, otomatis |
| `FONNTE_TOKEN` | Token WhatsApp Fonnte | Direktur lewat Panel Kontrol (tampil tersamar) |
| `AUDIT_*`, `SEQ_*`, `ANTRIAN_*`, `REV_*`, dll. | Status internal (penunjuk antrean, nomor urut, pencabutan sesi) | Sistem |

PIN tidak pernah disimpan — yang tersimpan hanya hash + salt di sheet `Pengguna`.

---

## 3. Pasang frontend (GitHub Pages)

### 3a. Isi alamat server
1. Ekstrak `alfi-kheir-property-frontend.zip`. Hasilnya **satu folder** yang langsung berisi `index.html`, `verifikasi.html`, `sw.js`, `manifest.webmanifest`, `.nojekyll`, folder `css/`, `js/`, `assets/`.
2. Buka `js/config.js` dengan Notepad/VS Code, ganti `https://script.google.com/macros/s/GANTI_DENGAN_ID_DEPLOYMENT/exec` dengan URL `/exec` dari langkah 1d. Simpan. **Hanya URL ini** yang boleh ada di berkas tersebut.

### 3b. Unggah lewat terminal (jangan pakai "Upload files" di web GitHub — struktur folder akan rusak)
1. Pasang Git (Windows: https://git-scm.com/download/win), lalu sekali saja:
   ```bash
   git config --global user.name "Nama Anda"
   git config --global user.email "email-akun-github@contoh.com"
   ```
2. Di github.com: **＋ → New repository** → nama `alfi-kheir` → **Public** → jangan centang README/.gitignore/license → **Create repository**.
3. Buka terminal **di folder hasil ekstraksi ZIP** — folder yang di dalamnya langsung terlihat `index.html` (Windows: buka foldernya di File Explorer, klik address bar, ketik `powershell`, Enter).
4. Pastikan foldernya benar:
   ```bash
   dir        # Windows PowerShell   (Mac/Linux: ls -la)
   ```
   Harus terlihat `index.html`, `css`, `js`, `assets`. Jika yang terlihat malah satu folder lain, masuk dulu ke folder itu.
5. Kirim:
   ```bash
   git init
   git add .
   git commit -m "Alfi Kheir Property v1.0.0"
   git branch -M main
   git remote add origin https://github.com/USERNAME/alfi-kheir.git
   git push -u origin main
   ```
   Saat diminta kata sandi, gunakan **Personal Access Token** (GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate, centang `repo`), bukan kata sandi akun.
6. Di repository: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**. Tunggu 1–2 menit; alamat situs: `https://USERNAME.github.io/alfi-kheir/`.

---

## 4. Masuk pertama & isian wajib sebelum go-live

1. Buka alamat situs → masuk `direktur` + PIN awal dari log → **ganti PIN** (6 digit, tidak boleh berurutan/berulang).
2. Login pertama Direktur menyimpan alamat situs ke pengaturan `APP_URL` (dipakai tautan QR verifikasi dokumen & WhatsApp). Periksa/ubah di **Panel Kontrol → Identitas & tampilan → URL aplikasi**.
3. Data demo di server dipakai untuk latihan. **Sebelum go-live**, di editor Apps Script jalankan fungsi **`mulaiDataProduksi`**: membuat 5 spreadsheet baru yang bersih, membawa akun Direktur, pengaturan, aturan bisnis, master data, templat tahap/QC, dan templat dokumen. Spreadsheet demo tidak dihapus — namanya diawali `ARSIP DEMO`. Akun staf demo tidak dibawa.
4. Isi di **Panel Kontrol** (PRD §8.3):
   - **Pengguna & marketing** — buat akun staf asli (satu orang, satu akun, satu peran, nomor WhatsApp unik). PIN awal tampil sekali; staf wajib menggantinya. Tautkan akun Marketing ke entri Master Marketing.
   - **Aturan bisnis** — batas & tingkat persetujuan pengeluaran (sebelum diisi, semua pengeluaran menunggu Direktur), SLA per tahap, batas tanggal mundur, minimum foto, radius GPS, minimum progres sebelum akad, persentase potongan pembatalan.
   - **Tahap & QC** — lingkup pekerjaan tiap tahap (letak plafon, listrik, air), bobot (total 100%), pemeriksa QC dan butir checklist.
   - **Hari libur**, **Master data** (bank, checklist dokumen per bank), **Proyek & unit** (koordinat & radius per proyek).
   - **Identitas & tampilan** — nama, logo, favicon, latar login, warna (ada cek kontras dan tombol *Kembalikan bawaan*).
   - **Template dokumen & pejabat** — spesimen tanda tangan Direktur; template SPR, Kuitansi, BAST, BA Pembatalan berupa Google Docs yang bisa diubah tata letaknya, lalu **Pindai ulang**.

---

## 5. Impor data lama (Excel/Google Sheets 2022–2026)

1. Unggah berkas Excel lama ke Google Drive akun Direktur → buka → **File → Simpan sebagai Google Spreadsheet**. Salin URL-nya. Spreadsheet lama **hanya dibaca**, tidak diubah.
2. **Panel Kontrol → Impor data lama**: tempel URL → pilih sheet & baris judul → **petakan kolom** (sistem menyarankan otomatis) → **Pindai**. Laporan anomali menampilkan tanggal tidak masuk akal (mis. `7/14/2062`), urutan status terbalik, kavling/nama ganda, status unit tidak jelas — koreksi atau tandai lewati.
3. **Jalankan impor** (konfirmasi PIN). Data masuk sebagai **Data Historis** (terkunci, tanpa bukti) dalam satu batch. Batch dapat dibatalkan seluruhnya dari halaman yang sama. Impor ulang aman: baris yang sama dilewati.
4. Alternatif: tempel isi CSV per sheet.

---

## 6. WhatsApp (Fonnte) & email

1. Daftar di https://fonnte.com, hubungkan perangkat WhatsApp, salin **token**.
2. **Panel Kontrol → WhatsApp & notifikasi → Koneksi & saklar**: tempel token → **Simpan** → **Cek perangkat** → **Kirim uji** ke nomor Anda.
3. Saklar **Kirim WhatsApp** dan **Kirim email** bawaan **mati**. Nyalakan setelah uji berhasil. Atur per kejadian di tab **Kejadian & templat**. Blast dikirim per batch 10/20/50 dengan jeda acak (anti-banned); kontak opt-out tidak pernah masuk blast.
4. Email memakai Gmail akun Direktur (kuota ±100/hari untuk akun gratis, ±1.500 untuk Workspace).

---

## 7. Memperbarui aplikasi

- **Backend**: tempel kode baru → Simpan → **Terapkan → Kelola deployment → ✏ Edit → Versi: Versi baru → Terapkan**. URL `/exec` tetap sama. (Jangan pilih *Deployment baru* — URL akan berubah.) Bila ada perubahan skema, jalankan `setupAppEnvironment` sekali lagi (aditif, aman).
- **Frontend**: salin berkas baru ke folder repo (pertahankan `js/config.js` Anda) → `git add .` → `git commit -m "update"` → `git push`. Naikkan nomor `?v=` di `index.html` serta `VERSI` di `sw.js` setiap rilis agar browser mengambil berkas terbaru; minta staf menekan Ctrl+Shift+R bila perlu.

## 8. Fungsi editor untuk pemulihan (pilih fungsi → ▶ Jalankan)

| Fungsi | Kegunaan |
| :-- | :-- |
| `resetPinDirektur` | PIN Direktur lupa/terkunci → PIN baru tampil di log, wajib diganti |
| `rotasiSecretSesi` | Keluarkan semua pengguna dari semua perangkat (mis. curiga token bocor) |
| `cekIntegritasAudit` | Periksa rantai hash Audit Log sekarang |
| `pasangTrigger` | Pasang ulang trigger bila terhapus |
| `matikanKeepWarm` | Hentikan pemanasan server per menit (hemat kuota) |
| `cekPerforma` | Ringkasan ukuran data, trigger, kuota |

## 9. Kuota & batasan

- Trigger per menit memakai kuota runtime harian (akun gratis ±90 menit/hari, Workspace ±6 jam). Jika kuota mepet, jalankan `matikanKeepWarm` — aplikasi tetap jalan, hanya respons pertama setelah lama diam sedikit lebih lambat.
- Pemilik akun Google tetap bisa mengubah Sheets secara manual; rantai hash audit **mendeteksi** perubahan (peringatan merah di dashboard Direktur), tidak mencegahnya.
- NIK, KTP, KK, rekening koran, penghasilan adalah data pribadi (UU No. 27/2022). Siapkan persetujuan konsumen & kebijakan retensi.
- Modul keuangan untuk pengendalian kas & laporan manajemen, bukan pengganti akuntansi formal/pajak.

## 10. Kendala umum

| Gejala | Penyebab & solusi |
| :-- | :-- |
| Situs GitHub Pages 404 | `git init` dijalankan di folder yang salah. Isi repo harus langsung `index.html`, `css/`, `js/` di root. Lihat langkah 3b-4. |
| Tampilan tanpa gaya/CSS 404 | Berkas diunggah lewat web GitHub (folder rata). Ulangi lewat terminal. |
| Halaman login selalu dalam Mode Demo (tidak ada pilihan Server) | `js/config.js` masih berisi `GANTI_DENGAN_ID_DEPLOYMENT` atau URL tidak berakhiran `/exec`. |
| "Tidak dapat terhubung ke server" | URL `/exec` salah, atau deployment bukan "Siapa saja". Uji `…/exec?action=publik.identitas`. |
| Perubahan backend tidak berlaku | Lupa **Kelola deployment → Edit → Versi baru**. |
| "Kolom … tidak sesuai skema" saat setup | Urutan/nama kolom spreadsheet diubah manual. Kembalikan dari *Riwayat versi* spreadsheet. |
| Kamera tidak bisa dibuka | Wajib HTTPS (GitHub Pages sudah HTTPS) dan izin kamera/lokasi di browser HP. Galeri sengaja tidak tersedia. |
| PIN terkunci 15 menit | 5 kali salah. Tunggu, atau Direktur reset PIN dari Panel → Pengguna. |
| WhatsApp tidak terkirim | Saklar masih mati, token salah, atau perangkat Fonnte terputus — cek tab Antrean. |
