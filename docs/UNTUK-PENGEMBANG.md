# Panduan Pengembang BicaraKu

Dokumen ini menjelaskan arsitektur, alur data, model penyimpanan, resep pengembangan, migrasi skema, batas keamanan, dan alur kontribusi pada proyek **BicaraKu**.

---

## 1. Arsitektur Aplikasi

BicaraKu adalah aplikasi Single Page Application (SPA) berbasis **React 19 + TypeScript + Vite 8** yang disajikan oleh server **Express** (`server.ts`). Seluruh state komunikasi pengguna (simbol, blob gambar, profil, riwayat, kategori kustom) berjalan *offline-first* di sisi klien. Server Express hanya bertugas melayani aplikasi web dan menyediakan satu endpoint opsional `POST /api/ai-suggestions` untuk saran kata lanjutan.

```mermaid
flowchart TB
  subgraph Client[Peramban / Client SPA]
    APP[src/App.tsx]
    SETUP[SymbolSetupScreen.tsx]
    UM[UserMode.tsx + SymbolCard.tsx]
    EB[EmergencyBar.tsx]
    SB[SentenceBar.tsx]
    CG[CaregiverMode.tsx]
    SYNC[services/symbolSync.ts]
    SAN[services/svgSanitizer.ts]
    IDB[(IndexedDB: BicaraKuIndexedDB v2)]
    LS[(localStorage: Profil, Log, Kategori, Consent)]
    TTS[services/tts.ts - Web Speech API]
  end

  subgraph External[Sumber Eksternal Publik]
    RAW[raw.githubusercontent.com]
    CDN[cdn.jsdelivr.net]
  end

  subgraph Server[server.ts - Express]
    AI[POST /api/ai-suggestions]
  end

  APP -->|Bootstrap & Migrasi| SYNC
  SYNC -->|Fetch manifest & SVG| RAW
  SYNC -.->|Fallback mirror| CDN
  SYNC --> SAN
  SAN -->|Blob & Metadata| IDB
  APP --> IDB
  APP --> LS
  APP --> SETUP
  APP --> UM
  APP --> EB
  APP --> SB
  APP --> CG
  SB -->|Speak| TTS
  SB -.->|Fetch saran kata| AI
```

---

## 2. Alur Data Utama

1. **Bootstrap & Migrasi (`src/App.tsx` → `src/services/symbolSync.ts`):**
   - Saat aplikasi dimuat (`bootstrap()`), `App.tsx` membaca `ManifestMeta`, seluruh `SymbolItem`, *object URL* `blob:` dari `IndexedDB`, serta `SyncDiagnostics`.
   - Kondisi skip unduhan di `App.tsx` sangat ketat: sinkronisasi hanya dilewati apabila `meta.completedInit === true`, `meta.bundledSymbolsVersion === BUNDLED_SYMBOLS_VERSION`, `!meta.offlineTextFallback`, jumlah simbol `> 0`, dan tidak ada simbol berlabel `source === 'legacy-seed'` atau `'builtin-offline'`.
   - Jika kondisi belum terpenuhi, `startSyncFlow()` menjalankan `runInitialOrResumeSync()`.
2. **Alur Unduh & Sanitasi:**
   - `fetchAndValidateManifest()` mengunduh `symbols.json` (timeout 15 detik, maksimal 3 kali percobaan, jatuh ke cermin `cdn.jsdelivr.net` bila gagal), memastikan isinya array dan tiap item punya `label` dan `speechText`.
   - Gambar SVG diunduh paralel maksimal **6 antrean** (`CONCURRENCY_LIMIT = 6`), batas ukuran **500 KB** (`MAX_SYMBOL_FILE_BYTES = 500 * 1024`), lalu dibersihkan lewat `sanitizeDownloadedAsset()` → `sanitizeSvgText()` di `src/services/svgSanitizer.ts`.
   - Setiap gambar disimpan sebagai `Blob` ke object store `blobs` di `IndexedDB`, dan `downloadStatus` diperbarui per simbol secara langsung (`idbPutSymbol`) agar unduhan bisa dilanjutkan (*resumable*).
3. **Alur Ketuk → Kalimat → Suara:**
   - Satu objek `SymbolItem` menjadi satu-satunya sumber kebenaran untuk gambar (`blobUrls[sym.id]`), label (`sym.label`), dan ucapan (`sym.spokenText || sym.speechText || sym.label`).
   - Mengetuk `SymbolCard` menambahkan item ke state `sentence`, mencatat log pemakaian (`addUsageLog`), dan langsung memanggil `speakText()` jika `profile.singleTapSpeak` aktif atau simbol bertanda `isEmergency`.
4. **Saran Kata (`src/services/gemini.ts` & `server.ts`):**
   - Setiap perubahan `sentence` memicu `POST /api/ai-suggestions` dengan array label kalimat saat ini.
   - Jika `GEMINI_API_KEY` tidak ada (`HTTP 503`), permintaan gagal, atau peramban sedang offline, `getAISentenceSuggestions()` langsung kembali ke `getOfflineSuggestions()`.

---

## 3. Model Data (`src/types.ts`)

### `SymbolItem`
| Field | Tipe | Keterangan |
| :--- | :--- | :--- |
| `id` | `string` | Kunci unik simbol di `IndexedDB` (mis. `mf-symbols-eat-_-to-svg` atau `sym-<timestamp>`) |
| `filename` | `string \| null \| undefined` | Path relatif dari manifest (mis. `symbols/eat_,_to.svg`); `null` untuk placeholder/custom lokal |
| `label` | `string` | Teks utama yang tampil di kartu dan **Bar Kalimat** |
| `spokenText` / `speechText` | `string \| undefined` | Teks yang dibacakan oleh Web Speech API |
| `category` | `FitzgeraldCategory` | Kategori internal (`people`, `verbs`, `nouns`, `adjectives`, `feelings`, `social`, `needs`, `places`, `activities`, `emergency`) |
| `boardCategory` | `string \| undefined` | Nama folder kategori tampilan di papan (mis. `Kebutuhan Dasar`, `Anggota Keluarga`) |
| `fitzgeraldColor` | `string \| undefined` | Warna Fitzgerald Key (`pink`, `green`, `orange`, `blue`, `yellow`, `white`) |
| `iconName` | `string` | Nama ikon Lucide untuk fallback non-gambar |
| `customImageUrl` | `string \| undefined` | Data URL lama dari impor JSON lawas; dinormalisasi ke store `blobs` saat disimpan |
| `hasImageBlob` | `boolean \| undefined` | Menandakan gambar `Blob` tersedia di store `blobs` |
| `customAudioUrl` | `string \| undefined` | Audio base64 opsional (didukung di `tts.ts`; belum ada UI perekam di modal edit) |
| `isEmergency` | `boolean \| undefined` | Menandai tombol darurat |
| `isCustom` | `boolean \| undefined` | Menandai simbol custom (manifest `custom/` maupun buatan caregiver) |
| `isPlaceholder` | `boolean \| undefined` | `true` bila belum memiliki berkas gambar (`filename === null`) |
| `userModified` | `boolean \| undefined` | `true` bila diubah/diunggah fotonya oleh caregiver; **dilindungi dari timpa otomatis** |
| `downloadStatus` | `'pending' \| 'done' \| 'failed' \| 'placeholder'` | Status pengunduhan lokal per simbol |
| `downloadError` | `string \| undefined` | Pesan galat terakhir bila gagal diunduh |
| `contentHash` | `string \| undefined` | Hash SHA-256 metadata entri manifest untuk deteksi perubahan |
| `tagsEn` | `string[] \| undefined` | Kata kunci pencarian bahasa Inggris |
| `source` | `string \| undefined` | `'mulberry'`, `'custom'`, `'placeholder'`, `'custom-photo'`, `'legacy-seed'`, `'builtin-offline'` |
| `license` / `author` | `string \| undefined` | Metadata lisensi dan pembuat untuk **Audit Lisensi Simbol** |
| `commercialOk` / `attributionRequired` | `boolean \| undefined` | Digunakan oleh **Mode Lisensi Aman** dan **Audit Lisensi Simbol** |
| `variantGroup` / `isDefault` / `variantNote` | `string \| null`, `boolean`, `string` | Mengatur pengelompokan varian di papan dan pemilihan figur pria/wanita |
| `notes` / `placeholderNote` | `string \| undefined` | Catatan konteks simbol dan petunjuk foto pada daftar **Perlu foto/simbol** |
| `frequency` / `lastUsed` | `number \| undefined` | Penghitung pemakaian untuk **Analitik** dan **Saran Adaptif** |

### `AACProfile`, `CustomBoardCategory`, `ManifestMeta`, `SyncDiagnostics`
| Tipe | Penyimpanan | Field Penting |
| :--- | :--- | :--- |
| `AACProfile` | `localStorage` (`bicara_ku_profile_v1`) | `userName`, `voiceName`, `speechRate`, `speechPitch`, `gridSize`, `theme`, `singleTapSpeak`, `touchDelaySeconds`, `showTextOnly`, `imageOnly`, `pinCode`, `figurePreference`, `safeLicenseMode` |
| `CustomBoardCategory` | `localStorage` (`bicara_ku_custom_categories_v1`) | `id`, `name`, `colorKey` (`pink \| green \| orange \| blue \| yellow \| white`) |
| `UsageLog` | `localStorage` (`bicara_ku_logs_v1`) | `id`, `symbolId`, `symbolLabel`, `category`, `timestamp`, `location`, `timeOfDay` (maks. 1000 entri) |
| `ManifestMeta` | `IndexedDB` (`meta.manifestMeta`) | `version`, `bundledSymbolsVersion`, `hash`, `downloadedAt`, `completedInit`, `offlineTextFallback`, `lastSummary` |
| `SyncDiagnostics` | `IndexedDB` (`meta.syncDiagnostics`) | `manifestUrl`, `status` (`idle \| running \| completed \| failed`), `succeeded`, `failed`, `placeholders`, `errors[]` (dengan `attemptedUrl`), `usedMirror`, `lastErrorMessage`, `updatedAt` |
| `LicenseDocs` | `IndexedDB` (`meta.licenseDocs`) | `licenseMulberryText`, `creditsMdText`, `fetchedAt` |

---

## 4. Modul Penting & Tanggung Jawabnya

| Berkas | Tanggung Jawab |
| :--- | :--- |
| `server.ts` | Server Express port `3000`, menyajikan Vite middleware saat dev, `dist/` saat produksi, dan route `POST /api/ai-suggestions` (`@google/genai`, model `gemini-4-hydrogen`). |
| `src/config/symbolSource.ts` | Sumber tunggal konfigurasi `MANIFEST_URL`, `BUNDLED_SYMBOLS_VERSION`, `ALLOWED_DOWNLOAD_HOSTS`, validasi host, dan encoding path. |
| `src/services/indexedDb.ts` | Wrapper IndexedDB `BicaraKuIndexedDB` (versi 2), pengelolaan cache `URL.createObjectURL` untuk seluruh `Blob`, serta metadata/diagnostik. |
| `src/services/symbolSync.ts` | Migrasi seed lama, unduh paralel + retry + fallback mirror, resume unduhan terputus, diff pembaruan manifest, dan reset cache. |
| `src/services/svgSanitizer.ts` | Sanitasi SVG (hapus `<script>`, atribut `on*`, `<foreignObject>`, referensi URL eksternal) dan batas ukuran 500 KB. |
| `src/services/storage.ts` | CRUD `localStorage` untuk profil, log penggunaan, persetujuan wali, kategori kustom, dan `generateAdaptiveSuggestions()`. |
| `src/services/tts.ts` | Pembungkus Web Speech API (`window.speechSynthesis`) dengan pencarian suara `id`/`in` dan dukungan `customAudioUrl`. |
| `src/services/crypto.ts` | Enkripsi/dekripsi `AES-256-GCM` (`PBKDF2` 100.000 iterasi SHA-256) khusus melindungi PIN di dalam berkas ekspor JSON. |
| `src/services/gemini.ts` | Klien `/api/ai-suggestions` dengan fallback saran kata offline deterministik. |
| `src/data/defaultSymbols.ts` | Daftar tombol darurat (`EmergencyBar`), fallback offline terakhir, dan definisi `CATEGORY_LABELS` / `FITZGERALD_COLOR_STYLES`. |
| `src/components/CaregiverMode.tsx` | Panel pengaturan 9 tab (Kelola Simbol, Kategori Tombol, Pembaruan Simbol, Diagnostik, Profil & Suara, Tentang & Lisensi, Saran Adaptif, Analitik, Cadangan & Ekspor). |
| `src/components/UserMode.tsx` | Toolbar folder kategori (dengan tombol geser kiri/kanan), pencarian, picker varian, dan grid stabil. |

---

## 5. Resep Pengembangan (Langkah demi Langkah)

### Resep A: Menambahkan Simbol Baru ke Repositori Simbol Eksternal
1. Siapkan berkas gambar SVG bersih berukuran **maksimal 500 KB**. Jangan sisipkan tag `<script>`, `<foreignObject>`, atribut `on*` (seperti `onclick`), atau `href="http..."`.
2. Simpan berkas di folder `symbols/` atau `custom/` pada repositori simbol. Nama berkas boleh mengandung koma (mis. `symbols/eat_,_to.svg`), karena `encodeRelativePath()` melakukan `encodeURIComponent()` pada tiap segmen path tanpa meng-encode `/`.
3. Tambahkan objek baru pada array di `symbols.json` mengikuti format di bawah.
4. Uji di aplikasi lewat **Mode Caregiver** → tab **Pembaruan Simbol** → **Periksa pembaruan simbol** atau tab **Diagnostik** → **Mulai ulang unduhan**.
5. Pastikan angka **Gambar Tersimpan** bertambah dan tidak muncul entri baru di **Daftar Galat & URL yang Dicoba**.

### Resep B: Format Manifest `symbols.json`
| Field | Tipe | Wajib | Arti | Contoh Nilai Nyata (`symbols.json`) |
| :--- | :--- | :--- | :--- | :--- |
| `filename` | `string \| null` | Ya | Path relatif berkas gambar; `null` untuk placeholder | `"symbols/eat_,_to.svg"` atau `null` |
| `image` | `string \| null` | Ya | Salinan referensi path gambar pada manifest | `"symbols/eat_,_to.svg"` atau `null` |
| `label` | `string` | Ya | Teks label kartu di papan | `"makan"` |
| `speechText` | `string` | Ya | Teks yang diucapkan TTS | `"makan"` |
| `category` | `string` | Ya | Nama folder kategori di papan | `"Kebutuhan Dasar"` |
| `fitzgeraldColor` | `string` | Ya | Kunci warna (`pink`, `green`, `orange`, `blue`, `yellow`, `white`) | `"green"` |
| `tagsEn` | `string \| string[]` | Opsional | Kata kunci pencarian tambahan | `"Verb"` |
| `source` | `"mulberry" \| "custom" \| "placeholder"` | Ya | Asal simbol untuk audit dan ringkasan | `"mulberry"` |
| `license` | `string \| null` | Ya | Nama lisensi gambar | `"CC BY-SA 4.0"` |
| `commercialOk` | `boolean` | Ya | Penentu tampil saat **Mode Lisensi Aman** aktif | `true` |
| `attributionRequired` | `boolean` | Ya | Penentu filter **Atribusi** di audit lisensi | `true` |
| `author` | `string \| null` | Ya | Nama pembuat karya | `"Steve Lee"` atau `"(proyek ini)"` |
| `variantGroup` | `string \| null` | Opsional | ID grup untuk mengelompokkan beberapa varian kata yang sama | `"eat_action"` |
| `isDefault` | `boolean` | Ya | `true` tampil di papan utama; `false` hanya di modal **Varian lain** | `true` |
| `variantNote` | `string` | Opsional | Keterangan singkat varian di bawah kartu picker | `"Varian default aksi makan"` |
| `notes` | `string` | Opsional | Catatan dokumentasi kurator | `"Aksi makan / menyantap makanan"` |
| `placeholderNote` | `string \| null` | Opsional | Petunjuk untuk caregiver di daftar **Perlu foto/simbol** | `"disarankan foto pribadi"` |

### Resep C: Mengganti Sumber Simbol (`src/config/symbolSource.ts`)
1. Buka `src/config/symbolSource.ts`.
2. Ubah `MANIFEST_URL` ke URL `raw.githubusercontent.com/<owner>/<repo>/<branch>/symbols.json` (atau format `cdn.jsdelivr.net/gh/...`).
3. Fungsi `parseManifestSource()` otomatis menurunkan `BASE_URL` (folder tempat manifest berada) dan `CDN_MIRROR_BASE_URL`.
4. **Aturan keamanan bawaan:** `isAllowedSymbolUrl()` hanya mengizinkan protokol `https:`, host dalam `ALLOWED_DOWNLOAD_HOSTS` (`raw.githubusercontent.com` dan `cdn.jsdelivr.net`), serta wajib berasal dari kombinasi `owner/repo` yang sama dengan `MANIFEST_URL`. URL dengan skema `http:`, `javascript:`, atau path traversal `..` ditolak oleh `sanitizeManifestFilename()`.
5. Jika daftar simbol bawaan berubah versi dan Anda ingin klien lama melakukan migrasi otomatis dari seed/bundel lama, naikkan nilai `BUNDLED_SYMBOLS_VERSION`.

### Resep D: Skema IndexedDB, Resume, Sanitasi, Lisensi, Varian, & Perlindungan `userModified`
- **Skema IndexedDB (`src/services/indexedDb.ts`):**
  - Nama DB: `BicaraKuIndexedDB`, `DB_VERSION = 2`.
  - Store `symbols` (`keyPath: 'id'`): menyimpan objek `SymbolItem`.
  - Store `blobs` (`keyPath: 'id'`): menyimpan `{ id, blob, mimeType, updatedAt }`.
  - Store `meta` (`keyPath: 'key'`): menyimpan kunci `manifestMeta`, `licenseDocs`, dan `syncDiagnostics`.
- **Alur unduh yang bisa dilanjutkan (*resumable*):**
  - `runInitialOrResumeSync()` hanya mengantrekan item dengan `!s.isPlaceholder && s.filename && s.downloadStatus !== 'done'`.
  - Setiap hasil sukses/gagal langsung memanggil `await idbPutSymbol(sym)`.
  - Jika terjadi 12 kegagalan jaringan non-404 beruntun (`consecutiveNetworkFailures >= 12`) atau ≥ 50% antrean gagal jaringan (`totalNetworkDrop`), progres yang sudah masuk `blobs` tetap dipertahankan, status diagnostik dicatat `failed`, dan pengguna melihat layar galat untuk mengulang sisa antrean.
- **Sanitasi SVG (`src/services/svgSanitizer.ts`):**
  - Menghapus seluruh elemen pada `DANGEROUS_SVG_TAGS` (`script`, `foreignobject`, `iframe`, `object`, `embed`, `link`, `meta`, `base`, `audio`, `video`, `handler`, `listener`).
  - Menghapus seluruh atribut berawalan `on*`, menghapus atribut URL eksternal (`href`, `xlink:href`, `src`, dll. kecuali fragment internal `#id` atau raster `data:image/*` base64), membersihkan `@import`/`expression()`/`url(http...)` di `<style>` dan inline `style`.
- **Mode Lisensi Aman & Audit Lisensi:**
  - `isSafeForBoard()` di `UserMode.tsx` menyaring simbol manifest agar hanya entri `commercialOk === true` yang tampil saat `profile.safeLicenseMode` aktif (simbol custom/foto pribadi/placeholder tetap tampil selama `commercialOk !== false`).
  - Tab **Tentang & Lisensi** di `CaregiverMode.tsx` membaca `LicenseDocs` dari `IndexedDB` dan menghitung statistik `Komersial OK`, `Butuh Atribusi`, dan `Non-Komersial / Kosong`.
- **Varian & Preferensi Figur:**
  - `UserMode.tsx` mengelompokkan seluruh simbol aman berdasarkan `variantGroup`. Hanya entri `isDefault !== false` yang tampil di grid utama.
  - Jika `figurePreference` disetel ke `'female'` atau `'male'`, `matchesFigurePreference()` mencari varian dalam grup yang cocok berdasarkan regex kata kunci di `filename`, `label`, `variantNote`, `notes`, dan `tagsEn`.
- **Placeholder & Foto Pribadi:**
  - Kartu berstatus `isPlaceholder` menampilkan tombol **Tambah foto**. Foto diunggah melalui `prepareLocalImageBlob()` (gambar raster > 500 KB otomatis dikompresi ke WebP ≤ 512px) lalu disimpan di store `blobs` dengan `source: 'custom-photo'` dan `userModified: true`.
- **Perlindungan `userModified` & `custom-photo` saat pembaruan / migrasi:**
  - `isProtectedCaregiverSymbol(sym)` mengembalikan `true` apabila `sym.userModified === true || sym.source === 'custom-photo'`.
  - Baik `migrateLegacySymbolsIfNeeded()`, `runInitialOrResumeSync()`, `applyManifestUpdates()`, maupun `prepareResetBundledSymbols(true)` selalu mempertahankan simbol caregiver yang terlindungi ini.

---

## 6. Skrip, Pengujian, dan Migrasi Skema

### Skrip `package.json`
- `npm run dev` → menjalankan `tsx server.ts` (Express + Vite dev middleware di port `3000`).
- `npm run build` → menjalankan `vite build` menghasilkan bundle ke `dist/`.
- `npm run preview` → menjalankan `vite preview`.
- `npm run lint` → menjalankan `tsc --noEmit`.
- `npm run clean` → menghapus `dist` dan `server.js`.
- `npm run start` → menjalankan `tsx server.ts` (jalankan dengan `NODE_ENV=production`).

> **Status Pengujian Otomatis:** Saat ini **belum ada** kerangka pengujian otomatis (seperti Vitest, Jest, atau Playwright) di `package.json`. Verifikasi kode saat ini mengandalkan `npm run lint` (`tsc --noEmit`), `npm run build`, serta pemeriksaan manual di peramban.

### Migrasi Skema (`DB_VERSION = 2` & `BUNDLED_SYMBOLS_VERSION`)
- Jika peramban pengguna masih menyimpan data lama (`DEFAULT_SYMBOLS` tanpa `bundledSymbolsVersion`, atau versi bundel lama), `migrateLegacySymbolsIfNeeded()` menandai simbol non-caregiver sebagai `source: 'legacy-seed'`, mengosongkan `hash` dan `completedInit`, lalu mengunduh ulang manifest.
- Simbol `legacy-seed` / `builtin-offline` dihapus begitu daftar manifest berhasil dimuat sehingga tidak terjadi duplikasi kartu berlabel ganda di papan.

---

## 7. Keputusan Desain & Batas Keamanan Nyata

- **Mengapa `IndexedDB` untuk gambar bukan `localStorage`?** Kuota `localStorage` terbatas sekitar ~5 MB dan hanya mendukung string; 263 SVG + foto pribadi membutuhkan penyimpanan `Blob` biner di `IndexedDB`.
- **Mengapa posisi grid tetap stabil?** Agar pengguna AAC dengan gangguan motorik/autisme dapat mengandalkan memori otot (*motor planning*). Fitur **Saran Adaptif** tidak pernah menggeser kartu tanpa klik **Setujui & Pindahkan**.
- **Mengapa proxy `/api/ai-suggestions` di `server.ts`?** Agar `GEMINI_API_KEY` tetap berada di sisi server dan tidak bocor ke bundle frontend.
- **Batas Keamanan Nyata (Harap Diketahui):**
  1. **PIN Caregiver (`PinModal.tsx`):** PIN 4 angka dicek murni di sisi klien terhadap nilai plaintext di `localStorage`. Siapa pun yang membuka DevTools peramban dapat membaca atau mengubahnya.
  2. **Enkripsi Backup (`src/services/crypto.ts`):** `encryptPin()` memakai `APP_KEY_MATERIAL` yang bersifat statis di kode sumber klien. Ini cukup untuk mengaburkan PIN dari pembacaan teks mentah pada file `.json`, tetapi tidak setara dengan enkripsi berbasis kata sandi pengguna yang rahasia.
  3. **Tidak ada Auth/Server Database:** Aplikasi sepenuhnya single-tenant lokal per profil peramban.

---

## 8. Tips Debugging

1. **Tab Network (DevTools `F12`):**
   - Filter permintaan ke `symbols.json` dan `.svg`. Pastikan status `200` dari `raw.githubusercontent.com` atau fallback `cdn.jsdelivr.net`.
   - Periksa bahwa setelah sinkronisasi awal selesai (`completedInit === true`), pemuatan halaman ulang **tidak lagi memanggil GitHub** dan seluruh gambar dimuat lewat URL `blob:...` lokal.
2. **Console Log Terstruktur:**
   - Setiap permintaan dan galat jaringan dicatat dengan prefiks `[BicaraKu Sync] Request (...)` dan `[BicaraKu Sync] Error:`.
   - Migrasi skema dicatat dengan `[BicaraKu IDB]` dan `[BicaraKu Migration]`.
3. **Panel Diagnostik (`Mode Caregiver` → `Diagnostik`):**
   - Tinjau `MANIFEST_URL`, `Versi Bundel Simbol`, `Hash Manifest`, statistik langsung, serta `Daftar Galat & URL yang Dicoba` (`attemptedUrl`).
   - Gunakan **Mulai ulang unduhan** untuk menguji antrean ulang tanpa menghapus simbol, atau **Reset simbol bawaan** untuk menyimulasikan unduhan bersih dari nol.
4. **Inspeksi IndexedDB:**
   - Di Chrome DevTools → **Application** → **IndexedDB** → `BicaraKuIndexedDB`, periksa isi store `symbols`, `blobs`, dan `meta`.

---

## 9. Konvensi Kode & Alur Kontribusi

- **Konvensi Kode:** TypeScript ketat (`tsc --noEmit`), komponen fungsional React dengan hooks, styling murni Tailwind CSS v4 (tanpa file CSS komponen terpisah), ikon dari `lucide-react` (tanpa emoji pengganti simbol), dan hindari `window.alert`/`window.confirm`/`window.open` agar kompatibel dengan environment iframe.
- **Alur Cabang & Commit:**
  - Buat cabang baru dari `main`, misalnya `feat/nama-fitur` atau `fix/perbaikan-bug`.
  - Gunakan pesan commit deskriptif, misalnya `feat: tambah pengaturan kategori tombol` atau `fix: perbaiki migrasi simbol legacy`.
- **Daftar Periksa Sebelum Pull Request (PR):**
  - [ ] `npm run lint` lulus tanpa error.
  - [ ] `npm run build` berhasil membangun `dist/`.
  - [ ] Tidak ada rahasia, kunci API, atau data pengguna nyata yang ikut ter-commit.
  - [ ] Perubahan UI tetap ramah sensorik (tanpa animasi berkedip, kontras jelas, sentuh minimal ~42–46px) dan tetap berjalan saat offline.
  - [ ] Dokumentasi (`README.md`, `docs/`) diperbarui bila ada perubahan menu atau konfigurasi.
