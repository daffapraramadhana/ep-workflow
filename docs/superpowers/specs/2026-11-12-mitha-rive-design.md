# Mitha Hidup (Rive) — Desain

Status: draf, 12 Nov 2026 · menunggu persetujuan pemilik proyek

## 1. Intinya

Mitha berhenti menjadi gambar diam di tiga momen yang paling terasa: **Ngobrol dengan AI (`/talk`)**, **sesi latihan**, dan **Beranda**. Di sana Mitha dirender dengan Rive: bernapas, berkedip, melirik, berekspresi, dan menggerakkan mulut saat ada suara. Acuannya Lily di video call Duolingo ([Rive](https://rive.app/blog/duolingo-s-ai-powered-video-call-brings-lily-to-life)). Di tempat lain Mitha tetap `.webp` + `MascotStage`.

Bahan animasinya sudah terbukti di percobaan `spikes/rive-mitha/official/`: rig wajah dari **piksel Mitha resmi** (`welcome.png`, mulut "O" dari `surprised.png`), tanpa gambar AI. File itu sudah lolos `rive --verify`/`inspect`, bisa di-publish, dan terkendali dari runtime web `@rive-app/canvas` (mood, mulut, lirik; tanpa error console).

## 2. Tujuan, bukan tujuan, anti-tujuan

**Tujuan**
- Karyawan merasakan Mitha "hadir": lawan bicara di `/talk`, penyemangat di sesi, penyapa di Beranda.
- Mulut bergerak saat Mitha "berbicara" (agent ElevenLabs, audio contoh).
- Tidak ada halaman yang jadi lebih lambat untuk tampil pertama kali, dan tidak ada yang rusak bila Rive gagal.

**Bukan tujuan (Rilis ini)**
- Lip-sync per huruf (viseme). Rig sekarang hanya punya satu mulut terbuka. Itu menunggu layer ilustrator (`apps/web/assets/mascot/MITA-ILLUSTRATOR-BRIEF.md`).
- Lengan/kaki bergerak.
- Mengganti Mitha di login, onboarding, halaman pendamping (Progres, Course, Perjalanan, Modul), dan admin.
- Mitha di soal listening/pilihan ganda biasa.

**Anti-tujuan (gagal walau "jalan")**
- Watermark Rive terlihat oleh karyawan.
- Mitha menutupi atau menggeser konten soal sampai alur belajar terganggu.
- Audio contoh atau listening gagal diputar karena perubahan untuk lip-sync.
- Gambar Mitha yang bukan turunan aset resmi (design-system §Maskot).
- Ekspresi yang menghukum saat jawaban salah.

## 3. Keputusan yang sudah diambil pemilik proyek

- Tiga momen di atas, dan tidak lebih, untuk versi pertama.
- Rig dari piksel resmi cukup untuk pilot. Ilustrator ditunda.
- Langganan Rive Cadet hanya saat publish final. Selama pengembangan, file ber-watermark dipakai di dev saja.

## 4. Aset & pipeline

**Sumber (masuk git `apps/web`)**: `apps/web/assets/mascot/rive/`
- `cut_official.py` — memotong layer dari `assets/mascot/originals/*.png` → `layers/*.png` + `rig.json`
- `gen_official.py` — `rig.json` → `scene.rml`
- `rive.yaml`, `scene.rml`, `layers/`, `README.md` (cara build ulang, termasuk venv `numpy pillow scipy`)

Diambil dari `spikes/rive-mitha/official/` + `spikes/rive-mitha/tools/`. Folder `spikes/` tidak ikut masuk.

**Hasil build**: `apps/web/public/mascot/mitha-v1.riv`, dibuat dengan `rive <dir> --publish` (perlu login Rive). `--publish` tidak tercantum di ringkasan `rive --help`, tapi sudah dipakai di percobaan (`rive official --publish` → `build/mitha.riv`). CLI di Mac pemilik proyek sudah login ke workspace samitaGO, jadi pembangun bisa membangun ulang sendiri. Selama workspace belum Cadet, hasilnya ber-watermark, dan itu hanya boleh dipakai di dev (§8). Nama file berversi; setiap perubahan rig menaikkan angka. Target ukuran ≤ 500 KB: layer `body` (720 KB PNG) dan layer lain diekspor sebagai WebP sebelum dirakit (Rive menerima `.webp`).

**Runtime WASM di-host sendiri**: `@rive-app/canvas` memuat `rive.wasm` dari unpkg dan cadangannya dari jsdelivr bila tidak diatur. Skrip `scripts/copy-rive-wasm.mjs` (dijalankan di `predev` dan `prebuild`) menyalin `node_modules/@rive-app/canvas/rive.wasm` ke `public/rive/rive.wasm` (di-gitignore). Saat load, `RuntimeLoader.setWasmUrl('/rive/rive.wasm')` dan `setWasmFallbackUrl(null)` dipanggil. Tidak ada CDN pihak ketiga.

**Paket**: `@rive-app/react-canvas`, versi dipin persis dan berumur ≥ 2 minggu saat dipasang (mis. 4.38.0). Ukuran terukur: WASM ±940 KB gzip, JS ±150 KB gzip.

## 5. Kontrak animasi

Artboard `Mitha`, state machine `Mitha`, view model `Mitha` (auto-bind default instance). Empat angka:

| Properti | Rentang | Arti |
| --- | --- | --- |
| `mood` | 0–5 | 0 biasa · 1 senang (lompat kecil, mulut terbuka) · 2 sedih (cemberut lembut) · 3 berpikir · 4 mendengarkan (kepala miring) · 5 kaget (mulut O) |
| `mouthOpen` | 0–1 | 0 = senyum tertutup; > 0,12 mulai terbuka; 1 = terbuka penuh |
| `lookX`, `lookY` | −1…1 | arah pupil (±8 px / ±6 px) |

Konstanta dan tipe di `apps/web/src/lib/mascot-rive.ts` (`MITHA_MOOD = { neutral: 0, joy: 1, sad: 2, think: 3, listen: 4, wow: 5 }`). Nama properti dan nilai mood adalah **kontrak**: rig pengganti (ilustrator) wajib memakai nama yang sama, sehingga hanya file `.riv` yang diganti.

## 6. Komponen web

`MitaLive` (`src/components/mitha-live.tsx`, client-only lewat `next/dynamic` dengan `ssr: false`):

```
<MitaLive
  mood={MITHA_MOOD.listen}          // dikendalikan pemanggil
  mouth={driver}                    // opsional: () => number 0..1, dibaca tiap frame
  lookAtPointer                     // opsional: pupil ikut pointer di dalam stage
  onTap={...}                       // opsional
  fallbackVariant="speaking"        // pose .webp saat belum siap / tidak dipakai
  className sizes priority          // diteruskan ke MascotStage cadangan
/>
```

Pose cadangan *(keputusan pembangun-spec)*:
- **Flag mati** → tidak ada perubahan sama sekali; tiap tempat memakai pose `.webp` yang dipakai sekarang (`speaking`, `cheerful`/`thinking`, `celebrating`/`achieving`, `daily-streak`, dst.).
- **Flag menyala** → cadangan selama memuat adalah pose `welcome` (sumber rig), supaya pergantian ke Rive mulus tanpa "loncat pose". Bila Rive tidak dipakai (reduced motion, WASM tak ada, gagal load), pose `.webp` sekarang yang tampil, karena tidak ada pergantian yang perlu disamarkan.

Perilaku wajib:
1. **Selalu mulai dari cadangan.** Render `MascotStage` dengan `fallbackVariant` dulu. Runtime + `.riv` dimuat setelah halaman interaktif. Begitu Rive siap, canvas memudar masuk (≤ 250 ms) dan gambar diam disembunyikan. Ukuran kotak sama persis, jadi tidak ada layout shift.
2. **Tetap pakai cadangan** bila: flag mati, `prefers-reduced-motion: reduce`, WebAssembly tidak tersedia, atau load/parse gagal (error dicatat ke `console.warn`, tidak dilempar).
3. **Hemat**: Rive di-pause saat canvas di luar layar (IntersectionObserver) atau tab tersembunyi. Satu file `.riv` di-cache dan dipakai bersama antar-instans (`useRiveFile`).
4. **`mouth` dibaca per frame** di satu `requestAnimationFrame` milik komponen dan menulis `mouthOpen` lewat view model (tanpa `setState` per frame). Bila tidak ada `mouth`, `mouthOpen` = 0.
5. Aksesibilitas: canvas `aria-hidden`; `alt` yang sudah ada tetap di cadangan. Maskot bukan kontrol UI kecuali `onTap` yang sudah ada sekarang (Beranda).

Penggerak mulut (`src/lib/mitha-mouth.ts`):
- `volumeMouth(getVolume)` — untuk sumber dengan amplitudo nyata: gate 0,08, normalisasi ke puncak bergerak, attack 0,65 / release 0,35 per frame (rumus yang sudah teruji di percobaan).
- `playbackMouth(isPlaying)` — untuk audio tanpa akses amplitudo: osilasi "suku kata" ±5 Hz dengan acak kecil selama `isPlaying`, turun halus ke 0 saat berhenti.

**Kenapa audio sesi tidak memakai amplitudo**: audio contoh berasal dari `NEXT_PUBLIC_API_URL` (origin lain) dan di prod dialihkan 302 ke bucket. Membaca amplitudo (`createMediaElementSource`) butuh `crossOrigin` + CORS bucket, yang tidak dikonfigurasi di repo. Kalau CORS salah, **audio inti berhenti berbunyi**. Karena itu `play-audio.ts` dan `media-block.tsx` tidak diubah perilakunya. Mulut cukup mengikuti status "sedang diputar".

## 7. Perilaku per momen

### 7a. Ngobrol dengan AI (`src/app/(user)/talk/page.tsx`)

| Fase | Mitha |
| --- | --- |
| idle / starting | `mood` 0, pupil ikut pointer |
| live, agent bicara (`onModeChange` → `speaking`) | `mood` 0, `mouth = volumeMouth(() => conv.getOutputVolume())` |
| live, karyawan bicara (`listening`) | `mood` 4, mulut 0 |
| evaluating | `mood` 3 |
| done, lulus | `mood` 1 sekali ±1,5 dtk lalu 0 |
| done, belum lulus | `mood` 0 (bukan sedih) |

- Di fase live, Mitha menjadi visual utama (± 200 px di ponsel). Ia menggantikan gelombang `talk-wave` untuk suara agent. Visual mikrofon karyawan tetap ada.
- `convRef` diperluas tipenya agar `getOutputVolume` bisa dipakai. `@elevenlabs/client` 1.23.0 sudah menyediakannya.
- **Lawan bicara adalah Mitha** (keputusan pemilik). Semua label "Tutor AI" di `talk/page.tsx` diganti dengan `MASCOT_NAME` dari `src/lib/brand.ts`: baris 277, 328, 338, 370 per 12 Nov 2026, misalnya "Mitha mendengarkan — sampaikan sesuatu." Teks ini tidak bergantung flag: nama berlaku juga saat tampilan masih gambar diam.
- Persona agent ElevenLabs (memperkenalkan diri sebagai Mitha, pilihan suara) diatur pemilik di dashboard ElevenLabs, bukan di kode. Masuk checklist manual (§10).

### 7b. Sesi latihan

- **Soal ucapan** (`answer-speak.tsx`): Mitha kecil (± 112 px) tampil di dekat kalimat acuan.
  - "Dengarkan contoh" diputar → `mood` 0, `mouth = playbackMouth(listenState === 'playing')` (berlaku juga untuk cadangan `speechSynthesis`).
  - Merekam (termasuk "Bersiap…") → `mood` 4.
  - Selesai merekam / diperiksa → `mood` 0.
  - Selama lembar umpan balik terbuka, Mitha di dekat kalimat disembunyikan dan di-pause, sehingga hanya satu Mitha yang terlihat *(keputusan pembangun-spec)*.
- **Lembar umpan balik** (`feedback-sheet.tsx`): maskot 64 px diganti `MitaLive` ± 88 px.
  - Benar → `mood` 1.
  - Salah → `mood` 3 (berpikir, **bukan** sedih; mengikuti pilihan pose yang ada sekarang).
- **Perayaan** (`celebrate.tsx`): `mood` 1, menggantikan pose `celebrating`/`achieving`. Untuk milestone, perilakunya sama.
- Tipe soal lain tidak menampilkan Mitha selama soal (seperti sekarang).

### 7c. Beranda (`src/components/hero.tsx`)

- Diam tapi hidup: napas, kedip, lirik sesekali (sudah ada di animasi idle rig).
- Pupil ikut pointer (mouse/jari) selama pointer di atas kartu hero.
- Tap → `mood` 1 selama ± 1,2 dtk lalu kembali 0. Ini menggantikan siklus `HOME_TAP_POSES`.
- Target harian tercapai (`met`) → `mood` 1 sekali saat tampil, lalu 0. Ini menggantikan pose `daily-streak`.

## 8. Flag

- Kunci config baru `MASCOT_RIVE_ENABLED` (default `'0'`, ditambahkan di `prisma/seed.ts`; seed-on-boot sudah `upsert` setiap key, jadi tidak perlu migrasi data). Pola ini sama dengan `VOICE_AGENT_ENABLED`.
- Diekspos sebagai `mascotRive: boolean` di respons **`GET /me`**. Respons ini dimuat di semua halaman user (`(user)/layout.tsx` → `useMe()`), termasuk `/session` yang tidak memuat summary.
- `MitaLive` hanya memuat Rive bila `me.mascotRive` true. Bila false, tampil cadangan tanpa memuat paket Rive sama sekali (`next/dynamic` tidak diimpor).
- **Aturan rilis**: flag dinyalakan di prod hanya setelah `mitha-vN.riv` di-publish dari workspace berpaket Cadet ke atas, dan dicek tidak ber-watermark di browser (§10).

## 9. Kinerja

- Halaman tanpa Mitha hidup tidak memuat apa pun dari Rive.
- Di tiga momen, pemuatan Rive dimulai setelah halaman interaktif dan tidak menahan konten. Cadangan `.webp` yang sudah ada tetap jadi gambar pertama.
- `.riv` ≤ 500 KB; `rive.wasm` dan `.riv` disajikan dari origin web sendiri.
- Paling banyak dua instans Rive aktif bersamaan per halaman (sesi: soal ucapan + lembar umpan balik). Instans di luar layar di-pause.

## 10. Verifikasi

- **api**: e2e `GET /me` memuat `mascotRive` dan nilainya mengikuti config (0/1). Suite yang ada tetap hijau.
- **web**: `lint` + `build` lolos. Di Chromium dengan flag menyala:
  - (1) Beranda: Mitha bernapas/berkedip, pupil ikut pointer, tap → senang.
  - (2) Soal ucapan: mulut bergerak saat "Dengarkan contoh", mood mendengarkan saat merekam.
  - (3) Lembar umpan balik: senang (benar) / berpikir (salah).
  - (4) Perayaan: senang.
  - (5) `/talk`: diuji dengan sumber volume tiruan bila tanpa key ElevenLabs.
  - (6) `prefers-reduced-motion` → gambar diam.
  - (7) Flag mati → tidak ada request ke `/rive/` atau `.riv`.
  - (8) Load gagal (mis. `.riv` 404) → cadangan, halaman tetap jalan.
- **Checklist manual** di `docs/superpowers/verifikasi/2026-11-mitha-rive-checklist.md`: iOS Safari + Android Chrome (performa, kedip), `/talk` dengan key asli, persona agent ElevenLabs sudah memperkenalkan diri sebagai Mitha, dan cek tidak ada watermark sebelum menyalakan flag di prod.

## 11. Batas commit

Hanya file yang dibuat pekerjaan ini (`assets/mascot/rive/`, `public/mascot/mitha-v1.riv`, kode, skrip) ditambah `assets/mascot/MITA-ILLUSTRATOR-BRIEF.md` yang di-commit. Pekerjaan maskot lain yang belum di-commit di `apps/web` (`animation-kit-v1/`, `rive-mita-prototype/`, `MITA-RIG-BLUEPRINT.md`, `README.md` mascot, `scripts/build-mascot-animation-kit.mjs`, `public/mascot/animation-kit-v1/`) **tidak disentuh**. Nasibnya keputusan pemilik, di luar spec ini.

## 12. Yang diserahkan ke pembangun

- Tata letak persis Mitha di `/talk` (fase live) dan di soal ucapan, dalam batas di §7. Jangan menambah tinggi soal ucapan sampai tombol rekam terdorong keluar layar 375×667.
- Struktur internal hook/komponen, nama file selain yang disebut di §4–§6.
- Parameter halus `playbackMouth` dan durasi pudar, dalam batas di §6.
- Cara konversi layer ke WebP di pipeline (`cut_official.py` atau langkah terpisah).
