# BicaraKu — Papan Komunikasi Simbol (AAC)

**BicaraKu** adalah aplikasi papan komunikasi berbasis simbol yang mengubah ketukan gambar menjadi kalimat tulisan dan suara bahasa Indonesia. Aplikasi ini dibuat untuk pengguna AAC (seperti anak atau orang dewasa non-verbal) serta pendamping (orang tua, terapis, guru, dan relawan).

**Status proyek:** Prototipe / Demo aktif. Aplikasi sudah dapat dipakai untuk merangkai kalimat dan bersuara, tetapi belum memiliki autentikasi pengguna server, sinkronisasi awan, atau rangkaian pengujian otomatis bawaan.

---

## Pilih Jalur Anda

| Siapa Anda? | Mulai dari Mana? |
| :--- | :--- |
| **Saya pengguna** (orang tua, terapis, guru, relawan) | Mulai di [Mulai Cepat](#mulai-cepat-untuk-pemula) lalu baca [Panduan Pengguna](docs/PANDUAN-PENGGUNA.md) |
| **Saya pengembang** (ingin memodifikasi atau berkontribusi) | Lihat [Untuk Pengembang](#untuk-pengembang-ringkas) lalu baca [Panduan Pengembang](docs/UNTUK-PENGEMBANG.md) |
| **Saya hanya ingin tahu** (melihat gambaran umum) | Baca [Ringkasan Fitur](#ringkasan-fitur) di bawah |

---

> **Peringatan Penting**
> - **Bukan alat medis:** BicaraKu adalah alat bantu komunikasi dan bukan perangkat diagnostik atau terapi klinis tersertifikasi.
> - **Sensitivitas data:** Foto pribadi, nama pengguna, dan riwayat komunikasi tersimpan lokal di peramban perangkat Anda dan tidak dikirim ke pihak ketiga (kecuali potongan kata di bar kalimat ke `/api/ai-suggestions` bila AI aktif).
> - **Status keamanan saat ini:** Kunci **Mode Caregiver** memakai PIN 4 angka di penyimpanan lokal peramban (`localStorage`), sehingga hanya mencegah ketukan tidak sengaja dan bukan keamanan tingkat server.
> - **Gunakan data fiktif saat uji coba:** Saat mencoba atau mendemonstrasikan aplikasi, gunakan nama dan foto fiktif.

---

## Ringkasan Fitur

- **Prinsip desain ramah sensorik:** Tanpa animasi berkedip, mendukung preferensi pengurangan gerak (`prefers-reduced-motion`), tema terang/gelap, dan tata letak papan stabil (*motor planning*) yang tidak berubah tanpa persetujuan pendamping.
- **Alur Simbol → Tulisan → Suara:** Satu objek simbol menyimpan gambar, label teks, dan `speechText` agar ketukan selalu selaras hingga diucapkan lewat Web Speech API (`id-ID`, bergantung pada paket suara perangkat).
- **Sumber simbol *offline-first*:** Pada pembukaan pertama, aplikasi mengunduh manifes `symbols.json` beserta 263 berkas gambar (Mulberry Symbols dan 5 simbol buatan sendiri) dan 10 *placeholder* dari [repositori simbol GitHub](https://raw.githubusercontent.com/shikikan-neko08/mulberry-symbols/main/symbols.json) ke `IndexedDB`, dengan cermin cadangan `cdn.jsdelivr.net`.
- **Perilaku saat jaringan gagal:** Jika internet mati di awal, aplikasi menampilkan layar galat beserta tombol **Coba lagi** dan opsi **Mode Teks Sementara**; unduhan yang terputus di tengah dapat dilanjutkan per simbol.
- **Tombol Darurat permanen:** Bar **Darurat:** selalu menampilkan **SAKIT**, **TOLONG**, **SELESAI**, **BISING**, **BERHENTI**, dan **MAU PULANG** dengan gambar lokal bila tersedia dan suara instan sekali ketuk.
- **Mode Caregiver (PIN bawaan `1234`):** Menyediakan tab **Kelola Simbol**, **Kategori Tombol**, **Pembaruan Simbol**, **Diagnostik**, **Profil & Suara**, **Tentang & Lisensi**, **Saran Adaptif**, **Analitik**, dan **Cadangan & Ekspor** (CSV & JSON), serta saklar **Otomatis Bicara**.
- **Saran kata lanjutan:** Mengambil 3 saran kata dari Gemini AI lewat server `/api/ai-suggestions` jika `GEMINI_API_KEY` diisi, atau otomatis memakai saran lokal saat offline.

---

## Mulai Cepat untuk Pemula

### Prasyarat
Anda membutuhkan **Node.js** (disarankan versi 20 ke atas, sudah termasuk **npm**). Unduh dari [situs resmi Node.js](https://nodejs.org) lalu periksa di terminal:
```bash
node -v
npm -v
```

<details>
<summary>Cara membuka terminal di Windows, macOS, dan Linux</summary>

- **Windows:** Tekan tombol `Windows`, ketik **PowerShell**, lalu tekan `Enter`.
- **macOS:** Tekan `Command + Spasi`, ketik **Terminal**, lalu tekan `Enter`.
- **Linux:** Tekan `Ctrl + Alt + T` atau buka aplikasi **Terminal** dari menu aplikasi.

</details>

### Langkah Instalasi & Menjalankan dari Nol

1. **Unduh kode proyek**
   - **Opsi A (Unduh ZIP):** Buka halaman GitHub proyek ini (`TODO: perlu dikonfirmasi URL repositori kode`), klik **Code** → **Download ZIP**, lalu ekstrak foldernya.
   - **Opsi B (Pakai `git clone`):**
     ```bash
     git clone <URL-REPOSITORI-GITHUB>
     ```
     *Apa yang dilakukan perintah ini:* Menyalin seluruh berkas proyek ke folder komputer Anda (`TODO: perlu dikonfirmasi URL repositori kode`).  
     *Hasil yang diharapkan:* Terbentuk folder proyek baru di komputer Anda.

2. **Masuk ke folder proyek**
   ```bash
   cd nama-folder-proyek
   ```
   *Apa yang dilakukan perintah ini:* Memindahkan posisi terminal ke dalam folder proyek hasil ekstrak atau kloning.  
   *Hasil yang diharapkan:* Alamat folder di baris terminal berakhir dengan nama folder proyek.

   <details>
   <summary>Tips pemula jika memakai ZIP: cara masuk ke folder di Windows & macOS</summary>

   - **Windows:** Buka folder hasil ekstrak di File Explorer, klik kanan ruang kosong di dalam folder, lalu pilih **Open in Terminal**.
   - **macOS:** Ketik `cd ` (diikuti spasi) di Terminal, seret ikon folder proyek dari Finder ke jendela Terminal, lalu tekan `Enter`.

   </details>

3. **Pasang seluruh pustaka pendukung**
   ```bash
   npm install
   ```
   *Apa yang dilakukan perintah ini:* Mengunduh pustaka yang tercatat di `package.json` ke folder `node_modules`.  
   *Hasil yang diharapkan:* Selesai tanpa tulisan `npm error` berwarna merah (butuh internet sekitar 1–2 menit).

4. **(Opsional) Siapkan berkas lingkungan untuk saran AI**
   ```bash
   cp .env.example .env
   ```
   *Apa yang dilakukan perintah ini:* Menyalin contoh pengaturan agar Anda dapat mengisi `GEMINI_API_KEY` jika mau; lewati langkah ini jika hanya ingin mode offline.  
   *Hasil yang diharapkan:* Terbuat berkas `.env` di folder utama proyek.

   <details>
   <summary>Perintah salin berkas di Windows PowerShell</summary>

   ```powershell
   Copy-Item .env.example .env
   ```

   </details>

5. **Jalankan aplikasi**
   ```bash
   npm run dev
   ```
   *Apa yang dilakukan perintah ini:* Menyalakan server lokal Express dan antarmuka Vite pada port `3000`.  
   *Hasil yang diharapkan:* Muncul tulisan `Server running on port 3000` di terminal.

6. **Buka aplikasi di peramban**
   Buka Chrome, Edge, atau Safari lalu ketik alamat:
   ```text
   http://localhost:3000
   ```
   *Apa yang dilakukan langkah ini:* Membuka papan komunikasi BicaraKu dan memulai unduhan simbol pertama kali ke `IndexedDB`.  
   *Hasil yang diharapkan:* Tampil layar **Menyiapkan simbol...**, lalu ringkasan jumlah gambar, dan papan komunikasi siap dipakai.

### Menghentikan dan Menjalankan Ulang
- **Menghentikan:** Klik jendela terminal lalu tekan `Ctrl + C` (tekan `Y` lalu `Enter` jika ditanya di Windows).
- **Menjalankan lagi:** Masuk ke folder proyek di terminal lalu ketik `npm run dev`.
- **Mencoba tanpa instal:** `TODO: tautan demo publik belum tersedia di repositori ini`.

---

## Pemecahan Masalah

| Gejala | Kemungkinan Penyebab | Solusi |
| :--- | :--- | :--- |
| `'node'` atau `'npm'` tidak dikenali | Node.js belum terpasang atau terminal belum dibuka ulang | Pasang Node.js dari `nodejs.org`, tutup terminal, lalu buka kembali |
| `EADDRINUSE: address already in use :::3000` | Port `3000` sedang dipakai aplikasi lain | Tutup terminal/proses lama atau jalankan dengan port lain, misalnya `PORT=3001 npm run dev` |
| Layar putih kosong saat dibuka | Server belum siap atau cache peramban rusak | Cek error di terminal dan DevTools (`F12`), lalu muat ulang (`Ctrl + R`) |
| Simbol tidak muncul atau masih teks lama | Unduhan manifest terhenti atau mode teks sementara aktif | Buka **Mode Caregiver** → tab **Diagnostik** → klik **Mulai ulang unduhan** |
| Layar **Menyiapkan simbol...** berhenti | Koneksi internet terputus di tengah unduhan | Pastikan internet stabil lalu klik **Coba lagi**; progres tersimpan otomatis |
| Gambar hilang setelah bersih-bersih browser | Data situs (`IndexedDB`) ikut terhapus | Hubungkan internet lalu muat ulang halaman, atau pulihkan lewat **Unggah JSON** |
| Suara tidak berbahasa Indonesia | Perangkat belum memiliki paket suara `id-ID` | Pasang suara Bahasa Indonesia di pengaturan sistem, lalu pilih di **Profil & Suara** |
| Data/foto pribadi tidak muncul di perangkat lain | Semua data tersimpan lokal per peramban | Ekspor lewat **Unduh JSON** di perangkat lama lalu **Unggah JSON** di perangkat baru |
| Saran kata tidak memakai AI | `GEMINI_API_KEY` belum diisi atau perangkat sedang offline | Normal; aplikasi otomatis memakai saran kata lokal tanpa memblokir papan |

---

## Glosarium Singkat

- **AAC (*Augmentative and Alternative Communication*):** Metode atau alat bantu komunikasi bagi orang yang kesulitan berbicara secara verbal.
- **Baseline:** Kondisi awal kemampuan atau kosakata pengguna sebelum pendampingan atau penyesuaian papan dilakukan.
- **Sesi latihan:** Waktu pemakaian aplikasi saat pendamping dan pengguna berlatih merangkai simbol dan kalimat.
- **Kosakata aktif:** Kumpulan simbol yang sering dipilih dan dipahami langsung oleh pengguna pada papan komunikasi.
- **Motor planning:** Kebiasaan gerak otot jari sehingga posisi simbol yang tetap membantu pengguna menghafal letak kata lebih cepat.
- **Fitzgerald Key:** Sistem warna kategori kata AAC (misalnya kuning untuk orang, hijau untuk kata kerja) guna memudahkan pengenalan kata.
- **Caregiver:** Orang tua, wali, guru, atau terapis yang mengelola pengaturan, simbol, dan keamanan papan komunikasi.
- **Placeholder:** Kartu kata yang sengaja belum bergambar agar pendamping dapat mengisi foto nyata dari lingkungan pengguna.
- **IndexedDB:** Ruang penyimpanan pangkalan data di dalam peramban untuk menyimpan ratusan gambar simbol agar bisa dibuka tanpa internet.
- **localStorage:** Penyimpanan kecil di peramban untuk menyimpan profil, riwayat pemakaian, kategori kustom, dan status persetujuan.
- **Offline-first:** Rancangan aplikasi yang tetap dapat berjalan normal tanpa internet setelah data awal tersimpan di perangkat.
- **Manifest:** Berkas daftar isi (`symbols.json`) yang mencatat nama berkas, label, kategori, dan lisensi setiap simbol.
- **Cermin (CDN):** Peladen cadangan (`cdn.jsdelivr.net`) yang dipakai otomatis jika sumber utama GitHub sulit diakses.
- **Sanitasi SVG:** Pembersihan kode berbahaya seperti `<script>` atau tautan luar dari berkas gambar SVG sebelum disimpan.
- **Web Speech API:** Fitur bawaan peramban yang mengubah teks menjadi suara tanpa perlu mengirim suara ke internet.
- **Build:** Proses mengemas seluruh kode sumber menjadi berkas siap jalan di folder `dist`.

---

## Untuk Pengembang (Ringkas)

- **Teknologi:** React 19, TypeScript, Vite 8, Tailwind CSS v4, Lucide React, Express (`server.ts`), `@google/genai`, IndexedDB, Web Crypto API, Web Speech API.

| Skrip npm (`package.json`) | Perintah Asli | Fungsi |
| :--- | :--- | :--- |
| `npm run dev` | `tsx server.ts` | Menjalankan server Express dengan Vite untuk pengembangan di port `3000` |
| `npm run build` | `vite build` | Membangun aset produksi ke folder `dist/` |
| `npm run preview` | `vite preview` | Mempratinjau hasil `dist/` secara lokal |
| `npm run lint` | `tsc --noEmit` | Memeriksa kesalahan tipe TypeScript tanpa menghasilkan berkas |
| `npm run clean` | `rm -rf dist server.js` | Menghapus folder `dist/` dan berkas `server.js` |
| `npm run start` | `tsx server.ts` | Menjalankan server produksi (`NODE_ENV=production` menyajikan `dist/`) |

```text
├── server.ts                  # Server Express, endpoint /api/ai-suggestions, dan middleware Vite
├── src/
│   ├── App.tsx                # State utama, bootstrap IndexedDB, dan alur kalibrasi simbol
│   ├── config/symbolSource.ts # Konfigurasi MANIFEST_URL, cermin CDN, dan daftar host aman
│   ├── data/defaultSymbols.ts # Simbol darurat dan palet warna Fitzgerald Key
│   ├── services/              # IndexedDB, sinkronisasi manifest, sanitasi SVG, TTS, enkripsi PIN
│   └── components/            # Antarmuka Pengguna, Bar Kalimat, Darurat, dan Panel Caregiver
└── docs/                      # Dokumentasi pengguna dan pengembang
```

```mermaid
flowchart LR
  U[Mode Pengguna] -->|Ketuk kartu| S[Bar Kalimat & Suara]
  S -->|Web Speech API| TTS[Suara id-ID]
  S -->|Opsional online| API[POST /api/ai-suggestions]
  GH[GitHub / jsDelivr] -->|Unduh sekali| SAN[Sanitasi SVG]
  SAN -->|Blob & Metadata| IDB[(IndexedDB)]
  IDB --> U
  CG[Mode Caregiver] -->|Edit / Foto / Kategori| IDB
```

**Aturan kontribusi singkat:** Jalankan `npm run lint` dan `npm run build` sebelum mengirim perubahan, jaga prinsip ramah sensorik, dan baca rincian lengkap di [Panduan Pengembang](docs/UNTUK-PENGEMBANG.md).

---

## Privasi, Keamanan, dan Keterbatasan

- Semua gambar simbol, foto pribadi, profil, dan log komunikasi disimpan lokal di `IndexedDB` dan `localStorage` peramban.
- Jika `GEMINI_API_KEY` aktif di server, hanya rangkaian kata saat ini di **Bar Kalimat** yang dikirim ke `/api/ai-suggestions`.
- PIN **Mode Caregiver** (bawaan `1234`) disimpan di `localStorage`; enkripsi AES-256-GCM dengan kunci aplikasi statis hanya dipakai pada ekspor cadangan JSON.
- Belum ada sinkronisasi awan antarperangkat, belum ada login server, dan belum ada skrip pengujian otomatis di `package.json`.

---

## Peta Jalan (Rencana Pengembangan)

> **Catatan:** Daftar di bawah adalah **rencana masa depan**, bukan fitur yang sudah tersedia di aplikasi saat ini.
- Dukungan Progressive Web App (PWA / *Service Worker*) untuk pemasangan ikon di layar beranda saat offline total.
- Penambahan suite pengujian otomatis (unit test dan end-to-end) pada skrip `package.json`.
- Perekaman audio suara pribadi langsung dari mikrofon pada modal ubah simbol.

---

## Lisensi dan Atribusi

Lisensi **kode aplikasi** dan lisensi **gambar simbol** adalah terpisah.

- **Kode aplikasi:** Dilisensikan di bawah **GNU General Public License v3.0 (GPLv3)** sesuai berkas [`LICENSE`](LICENSE) (`TODO: salinan lokal LICENSE saat ini berupa ringkasan GPLv3 dengan tautan resmi ke https://www.gnu.org/licenses/gpl-3.0.en.html`).
- **Mulberry Symbols (gambar di folder `symbols/`):** Hak cipta **Steve Lee** (`mulberrysymbols.org`), lisensi **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**. Teks persis pada `LICENSE-MULBERRY.txt` di repositori simbol:
  > `The Mulberry Symbol set — Copyright 2018-2026 Steve Lee. This work is licensed under the Creative Commons Attribution-Share Alike License. To view a copy of this license, visit https://creativecommons.org/licenses/by-sa/4.0/`
- **Arti kewajiban BY-SA secara sederhana:** Anda bebas memakai dan mengubah gambar bahkan untuk keperluan komersial, asalkan **menyebut nama pembuat aslinya (BY)** dan jika membagikan hasil ubahannya harus memakai **lisensi yang sama yaitu CC BY-SA 4.0 (SA)**.
- **Simbol buatan sendiri (folder `custom/`):** Sesuai `CREDITS.md` di repositori simbol (`berhenti.svg`, `dadah.svg`, `sakit.svg`, `ini.svg`, `itu.svg`), karya orisinal penulis proyek dengan lisensi CC BY-SA 4.0 [sementara], diizinkan komersial, wajib atribusi. *(Catatan: `TODO` — salinan lokal `LICENSE-MULBERRY.txt` dan `CREDITS.md` belum diletakkan di root proyek ini karena diunduh otomatis ke `IndexedDB` dari repositori simbol).*

---

## Disclaimer

BicaraKu disediakan apa adanya tanpa jaminan apa pun, bukan pengganti terapi wicara profesional atau alat medis, serta pengguna/wali bertanggung jawab penuh atas pengawasan konten dan cadangan data komunikasi.

---

## English Summary

**BicaraKu** is a sensory-friendly web-based Augmentative and Alternative Communication (AAC) board that converts symbol taps into written sentences and Indonesian speech (`id-ID` via Web Speech API). Built with React 19, TypeScript, Tailwind CSS v4, Vite, and Express, it downloads Mulberry Symbols and custom SVGs once from a public GitHub manifest into browser `IndexedDB` for offline-first usage. Caregivers can unlock a PIN-protected panel (`1234` default) to upload local photos, organize symbol categories, check manifest updates, export CSV/JSON backups, and adjust accessibility settings. Optional next-word suggestions use `/api/ai-suggestions` via `@google/genai` with offline fallback. Run locally with `npm install` then `npm run dev` at `http://localhost:3000`. Application source code is licensed under **GPLv3**, while bundled symbols are licensed separately under **CC BY-SA 4.0**.
