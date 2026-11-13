# Checklist — Mitha Hidup (Rive)

Spec: `docs/superpowers/specs/2026-11-12-mitha-rive-design.md` · Plan: `docs/superpowers/plans/2026-11-12-mitha-rive.md`

Flag: config `MASCOT_RIVE_ENABLED` (default `0`). Nyalakan di DB dev: `UPDATE "Config" SET value='1' WHERE key='MASCOT_RIVE_ENABLED';` lalu restart api (cache config 60 dtk).

## Sudah diverifikasi otomatis (13 Nov 2026, build produksi lokal, Chromium)

- [x] Beranda: Mitha bernapas/berkedip, ketuk → senang ±1,2 dtk lalu biasa.
- [x] Aset hanya dari origin sendiri: `/rive/rive.wasm` + `/mascot/mitha-v1.riv`, tanpa request ke unpkg/jsdelivr.
- [x] `.riv` 404 → gambar diam + satu `console.warn('[MitaLive]')`; `rive.wasm` 404 → sama, tanpa request ke CDN cadangan.
- [x] Flag mati → tidak ada request ke `/rive/`, `.riv`, dan chunk JS runtime Rive tidak dimuat; Beranda, soal ucapan, dan `/talk` tampil seperti sebelumnya.
- [x] Bolak-balik Beranda ↔ Course 5× cepat → tanpa error, 0 rAF di halaman tanpa Mitha, Mitha siap lagi saat kembali.
- [x] Soal ucapan (375×667): Mitha 96 px muat, tombol rekam & PERIKSA terlihat tanpa scroll.
- [x] "Dengarkan contoh" (audio server) → mulut bergerak; tertutup ≤ 300 ms setelah audio selesai.
- [x] Cadangan suara browser (`speechSynthesis`) → mulut bergerak; tertutup setelahnya.
- [x] Merekam → mood mendengarkan (kepala miring).
- [x] PERIKSA → hanya satu Mitha terlihat (di lembar umpan balik); jawaban salah → berpikir.
- [x] `/talk` fase live (sumber volume tiruan): mulut ikut volume saat Mitha bicara; mendengarkan + lencana mic saat giliranmu; setelah ditutup tidak ada exception, mulut berhenti; label "Tutor AI" → Mitha.

## Manual (butuh perangkat / akun)

- [ ] **iOS Safari** (iPhone nyata): Beranda, soal ucapan, umpan balik, perayaan — kedip halus, tidak panas/lag, tidak ada layout loncat saat gambar berganti ke animasi.
- [ ] **Android Chrome** (ponsel kelas menengah): sama seperti di atas; perhatikan waktu muat pertama di jaringan seluler (WASM ±940 KB gzip + `.riv` 154 KB).
- [ ] **Kurangi gerakan** (iOS: Aksesibilitas → Gerakan; macOS: Tampilan → Kurangi gerakan): Mitha tetap gambar diam di semua tempat.
- [ ] **Perayaan** akhir sesi: Mitha senang (belum terjangkau otomatis karena butuh menyelesaikan satu sesi penuh).
- [ ] Lembar umpan balik saat **jawaban benar** → senang.
- [ ] **`/talk` dengan key ElevenLabs asli**: mulut ikut suara agent, kepala miring saat kamu bicara, lencana mic mati saat mikrofon dimatikan.
- [ ] **Target harian tercapai** → buka Beranda: Mitha senang sekali begitu tampil (dengan file Cadet; file ber-watermark menutupi momen ini dengan splash ±2,5 dtk).
- [ ] **`/talk` lulus** → Mitha senang sekali begitu tampil di layar hasil.
- [ ] **Pupil ikut jari** di ponsel (hanya di atas Mitha, bukan seluruh kartu hero — Minor tertunda).
- [ ] **Perangkat 30 fps / hemat daya**: mulut tertutup cepat setelah audio contoh selesai (Minor tertunda: penutupan per-frame ±467 ms ke < 0,02 di 30 fps).
- [ ] **Image Docker pertama**: `/rive/rive.wasm` tersaji dengan `content-type: application/wasm` dan terkompresi (`content-encoding: gzip`) — 2,1 MB mentah, Caddy tidak mengompresi.
- [ ] **Persona agent ElevenLabs** (dashboard, tugas pemilik): agent memperkenalkan diri sebagai Mitha; suara dipilih yang cocok.

## Minor tertunda (review akhir, belum diperbaiki)

- Kilas pose/entrance ganda pada render pertama (`motionOk` awal false) + `welcome.webp` belum di-preload.
- Penutupan mulut `playbackMouth` per-frame (lebih lambat di 30 fps).
- Flag "suara browser berbicara" rapuh pada ketuk ganda / `onend` yang tak terpanggil.
- Kotak canvas Beranda 216×209 vs gambar 216×216 (margin negatif `.learn-mascot`) → Mitha ±3% lebih kecil saat berganti; perayaan selisih 2 px.
- Pupil hanya mengikuti pointer di atas Mitha, spec menyebut seluruh kartu hero.
- Rapikan: prop `paused` tak terpakai, driver mulut dibuat ulang per render, kegagalan muat tidak diingat antar-instans, `.dockerignore` belum mengecualikan `assets/mascot/rive/.venv`.

## Gerbang rilis ke produksi (urut)

1. [ ] Tanya support@rive.app: file yang di-publish selama Cadet tetap tanpa watermark setelah langganan berhenti?
2. [ ] Workspace Rive **samitaGO** di paket Cadet ke atas.
3. [ ] `cd apps/web/assets/mascot/rive && rive . --publish` → salin `build/mitha.riv` ke `public/mascot/mitha-v2.riv`, ubah `MITHA_RIV_SRC` (naikkan versi supaya cache lama tidak terpakai).
4. [ ] Buka di browser: **tidak ada splash/watermark Rive**.
5. [ ] Deploy, lalu `MASCOT_RIVE_ENABLED=1` di DB prod.
6. [ ] (Opsional) Hentikan langganan Cadet setelah publish.
