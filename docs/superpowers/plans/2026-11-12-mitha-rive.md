# Mitha Hidup (Rive) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Mitha dirender dengan Rive (napas, kedip, lirik, mood, mulut bergerak) di `/talk`, sesi latihan, dan Beranda, di balik flag `MASCOT_RIVE_ENABLED`, dengan `.webp` sebagai cadangan.

**Architecture:** API menambah satu boolean `mascotRive` di `GET /me` dari tabel `config`. Web menambah satu komponen `MitaLive`. Komponen ini selalu menampilkan `MascotStage` dulu, lalu memuat runtime Rive (`next/dynamic`, WASM di-host sendiri) dan file `public/mascot/mitha-v1.riv`. Setelah itu ia mengendalikan view model `Mitha` (`mood`, `mouthOpen`, `lookX`, `lookY`). Tiap halaman hanya memilih `mood` dan, bila perlu, sumber angka mulut.

**Tech Stack:** NestJS + Prisma (api), Next.js 15.5 / React 19.1 (web), `@rive-app/react-canvas` 4.38.0, Rive CLI 1.9.2 (`rive`), Python 3 + numpy/pillow/scipy (pipeline aset).

**Spec:** `docs/superpowers/specs/2026-11-12-mitha-rive-design.md`

## Global Constraints

- Branch `feat/mitha-rive` di **kedua** repo (`apps/api`, `apps/web`). Dokumen workspace di-commit di repo workspace. `spikes/` tidak pernah di-commit.
- Kontrak view model (spec §5): artboard `Mitha`, state machine `Mitha`, view model `Mitha` dengan angka `mood` (0 biasa · 1 senang · 2 sedih · 3 berpikir · 4 mendengarkan · 5 kaget), `mouthOpen` 0–1, `lookX`/`lookY` −1…1.
- `.riv` ≤ 500 KB, disajikan dari origin web. `rive.wasm` di-host sendiri: `RuntimeLoader.setWasmUrl('/rive/rive.wasm')` dan `setWasmFallbackUrl(null)`. Tidak ada request ke unpkg/jsdelivr.
- Paket npm dipin **persis** (tanpa `^`): `@rive-app/react-canvas@4.38.0`.
- Flag mati → **nol** perubahan perilaku dan tampilan, kecuali penggantian nama "Tutor AI" → Mitha di `/talk` (tidak bergantung flag).
- `play-audio.ts`, `speak.ts`, `media-block.tsx` tidak diubah perilakunya. Tidak ada `crossOrigin`, tidak ada `createMediaElementSource`.
- Jawaban salah → `mood` 3 (berpikir), bukan 2. `/talk` belum lulus → `mood` 0.
- Nama maskot selalu dari `MASCOT_NAME` (`src/lib/brand.ts`).
- Commit hanya file pekerjaan ini + `assets/mascot/MITA-ILLUSTRATOR-BRIEF.md`. File maskot lain yang belum di-commit **tidak disentuh** (spec §11).
- Akhir commit message: `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`

## Review Focus

1. **Rive gagal dimuat** (`.riv` 404, WASM 404, parse error, WebAssembly tidak ada) → gambar `.webp` tetap tampil, halaman tetap bisa dipakai, satu `console.warn`, tanpa error tak tertangani. Diuji di Task 4 Step 6.
2. **Flag mati** → tidak ada request ke `/rive/` atau `/mascot/mitha-*.riv`, dan chunk JS Rive tidak dimuat. Diuji di Task 4 Step 7.
3. **Mulut tidak boleh "nyangkut terbuka"**: audio contoh selesai, berhenti, atau jatuh ke `speechSynthesis` → `mouthOpen` kembali ke 0 dalam ≤ 300 ms. Diuji di Task 6 Step 4.
4. **Pindah halaman / unmount di tengah animasi** (keluar sesi, pindah soal cepat, tutup `/talk`) → tidak ada rAF yang terus jalan, tidak ada error "setState on unmounted", instance Rive di-cleanup. Diuji di Task 4 Step 8.
5. **`/talk` setelah percakapan berakhir** → penggerak mulut berhenti memanggil `getOutputVolume()` begitu `onDisconnect`/`endSession` terjadi. Tidak ada exception, dan mulut kembali ke 0. Diuji di Task 7 Step 4.

---

### Task 1: Flag `MASCOT_RIVE_ENABLED` → `GET /me` `mascotRive` (repo `apps/api`)

**Files:**
- Modify: `apps/api/prisma/seed.ts` (objek `CONFIG`)
- Modify: `apps/api/src/me/me.controller.ts` (`toMeView`, `getMe`, PATCH handler)
- Test: `apps/api/test/me.e2e-spec.ts`

**Interfaces:**
- Produces: `MeView.mascotRive: boolean` di respons `GET /me` **dan** `PATCH /me` (keduanya lewat `toMeView`).

- [ ] **Step 1: Buat branch** — `git -C apps/api checkout -b feat/mitha-rive`
- [ ] **Step 2: Tulis test gagal** — di `test/me.e2e-spec.ts` tambah `describe('mascotRive flag')`. Pola ubah config + `clearCache()` ikut `test/voice-conversation.e2e-spec.ts:112-118`. Kembalikan nilai ke `'0'` di `afterAll`.
  - `it('GET /me → mascotRive:false saat MASCOT_RIVE_ENABLED=0')`: upsert config `'0'`, `app.get(AppConfigService).clearCache()`, lalu `expect(res.body.mascotRive).toBe(false)`.
  - `it('GET /me → mascotRive:true saat MASCOT_RIVE_ENABLED=1')`: upsert `'1'`, clearCache, lalu `toBe(true)`.
  - `it('PATCH /me juga membawa mascotRive')`: dengan `'1'`, `PATCH /me {soundOn:false}`, lalu `expect(res.body.mascotRive).toBe(true)`.
- [ ] **Step 3: Jalankan, pastikan gagal** — `npm run test:e2e -- me.e2e-spec` → FAIL (`mascotRive` undefined).
- [ ] **Step 4: Implementasi**
  - Tambah `MASCOT_RIVE_ENABLED: '0'` ke `CONFIG` di `seed.ts`, dengan komentar satu baris "Mitha Rive — flag tampilan; nyalakan hanya setelah .riv bebas watermark". Seed-on-boot sudah `upsert` setiap key, jadi tidak perlu migrasi.
  - `toMeView(u, mascotRive: boolean)` menambah `mascotRive`.
  - Inject `AppConfigService` di `MeController`. `getMe` dan PATCH memanggil `(await this.config.getInt('MASCOT_RIVE_ENABLED')) === 1`.
  - DB test yang dibuat sebelum key ini ada akan membuat `getInt` melempar. Jalankan `npx prisma db seed` (atau langkah seed suite) sebelum e2e.
- [ ] **Step 5: Jalankan, pastikan lulus** — `npm run test:e2e -- me.e2e-spec` → PASS. Lalu suite penuh: `npm test && npm run test:e2e` hijau (baseline 215 unit + 304 e2e, + 3 baru).
- [ ] **Step 6: Commit** — `git add prisma/seed.ts src/me/me.controller.ts test/me.e2e-spec.ts && git commit -m "feat(me): flag MASCOT_RIVE_ENABLED → mascotRive di /me"`

---

### Task 2: Sumber rig + `.riv` resmi ≤ 500 KB (repo `apps/web`)

**Files:**
- Create: `apps/web/assets/mascot/rive/cut_official.py` (dari `spikes/rive-mitha/tools/cut_official.py`)
- Create: `apps/web/assets/mascot/rive/gen_official.py` (dari `spikes/rive-mitha/tools/gen_official.py`)
- Create: `apps/web/assets/mascot/rive/rive.yaml` (`name: mitha`), `scene.rml`, `rig.json`, `layers/*.webp` (hasil generate)
- Create: `apps/web/assets/mascot/rive/README.md`
- Create: `apps/web/public/mascot/mitha-v1.riv`
- Add (sudah ada, belum di-commit): `apps/web/assets/mascot/MITA-ILLUSTRATOR-BRIEF.md`

**Interfaces:**
- Produces: `public/mascot/mitha-v1.riv` yang memenuhi kontrak view model `Mitha` (Global Constraints).

- [ ] **Step 1: Buat branch** — `git -C apps/web checkout -b feat/mitha-rive`
- [ ] **Step 2: Salin dan sesuaikan skrip**
  - `cut_official.py`: argumen `ORIG` default `../originals`, `OUT` default `.`.
  - `save_layer` menulis **WebP** (`Image.save(..., 'WEBP', quality=90, alpha_quality=100, method=6)`); khusus `body` pakai `quality=88`.
  - `gen_official.py`: `ImageAsset file="layers/{n}.webp"`.
  - Perbaiki tumpang tindih mulut saat berganti mood (spike: senang→biasa sempat menampilkan dua mulut ±0,2 dtk). Opacity `MouthJoy`, `MouthO`, `Think`, dan `MouthTalk` di setiap animasi mood memakai key `hold` pada frame 0, bukan `cubic`, sehingga pergantian mulut terjadi seketika saat masuk state. Gerak badan tetap di-blend 200 ms.
- [ ] **Step 3: Tulis README** — langkah build ulang: `python3 -m venv .venv && .venv/bin/pip install numpy pillow scipy`, `.venv/bin/python cut_official.py`, `.venv/bin/python gen_official.py .`, `rive . --verify`, `rive inspect . --summary`, `rive . --publish`, lalu salin `build/mitha.riv` → `public/mascot/mitha-vN.riv` (naikkan N tiap perubahan rig). Cantumkan juga: publish dari workspace non-Cadet = ber-watermark, **dev saja**. Tambah `.venv/` dan `build/` ke `.gitignore` di folder ini.
- [ ] **Step 4: Generate + verifikasi**
  - Jalankan langkah README.
  - `rive . --verify` → `0 errors, 0 warnings`.
  - `rive inspect . --summary` → `"problems": []`.
  - `ls -l build/mitha.riv` → ≤ 512000 byte.
- [ ] **Step 5: Cek visual** — `rive . --screenshot=/tmp/m.png --advance=2` dan `rive . --commands=` dengan `data mood=1`/`5`/`data mouthOpen=1`. Bandingkan dengan `spikes/rive-mitha/shots/sheet2.png`: tidak ada tepi WebP yang bergerigi atau halo di sekitar mata/mulut. Cek juga pergantian mood 1→0 di frame +1: hanya satu mulut yang terlihat.
- [ ] **Step 6: Publish + commit** — `rive . --publish`, `cp build/mitha.riv ../../../public/mascot/mitha-v1.riv`, lalu `git add assets/mascot/rive public/mascot/mitha-v1.riv assets/mascot/MITA-ILLUSTRATOR-BRIEF.md && git commit -m "feat(mascot): rig Rive Mitha dari aset resmi + mitha-v1.riv"`

---

### Task 3: Runtime Rive, WASM sendiri, konstanta & penggerak mulut (repo `apps/web`)

**Files:**
- Modify: `apps/web/package.json` (dependency + `predev`/`prebuild`)
- Create: `apps/web/scripts/copy-rive-wasm.mjs`
- Modify: `apps/web/.gitignore` (`/public/rive/`)
- Create: `apps/web/src/lib/mascot-rive.ts`
- Create: `apps/web/src/lib/mitha-mouth.ts`
- Modify: `apps/web/src/lib/api-types.ts` (`MeView`)

**Interfaces:**
- Produces:
  - `MITHA_MOOD = { neutral: 0, joy: 1, sad: 2, think: 3, listen: 4, wow: 5 } as const`; `type MithaMood = (typeof MITHA_MOOD)[keyof typeof MITHA_MOOD]`
  - `MITHA_RIV_SRC = '/mascot/mitha-v1.riv'`, `MITHA_WASM_URL = '/rive/rive.wasm'`, `MITHA_ARTBOARD = 'Mitha'`, `MITHA_STATE_MACHINE = 'Mitha'`
  - `type MouthSource = () => number` (0..1, dipanggil sekali per frame)
  - `volumeMouth(getVolume: () => number): MouthSource` — gate 0,08, puncak bergerak (`peak = max(peak*0.995, v)`, minimal 0,08), `t = clamp((v/peak - 0.08)/0.92)`, attack 0,65 / release 0,35. Bila `getVolume` melempar, nilainya 0.
  - `playbackMouth(isPlaying: () => boolean): MouthSource` — saat playing: `0.15 + 0.85*|sin(2π·5·t + φ)|`, dengan φ diacak tiap ~180 ms dan dihaluskan (attack 0,5 / release 0,25). Saat tidak playing: turun ke 0 dengan release 0,25 per frame (≤ 300 ms ke < 0,02).
  - `MeView.mascotRive: boolean`

- [ ] **Step 1: Pasang paket** — `npm i -E @rive-app/react-canvas@4.38.0`. Cek `node_modules/@rive-app/canvas/rive.wasm` ada, dan catat versi `@rive-app/canvas` yang ikut terpasang di commit message.
- [ ] **Step 2: Skrip WASM** — `copy-rive-wasm.mjs` menyalin `node_modules/@rive-app/canvas/rive.wasm` → `public/rive/rive.wasm` (buat folder bila perlu; exit 1 bila sumber tidak ada). Tambah `"predev": "node scripts/copy-rive-wasm.mjs"` dan `"prebuild": "node scripts/copy-rive-wasm.mjs"`. Gitignore `/public/rive/`.
- [ ] **Step 3: Tulis `mascot-rive.ts` dan `mitha-mouth.ts`** dengan nama dan nilai persis seperti di Interfaces. Tambah `mascotRive: boolean` ke `MeView`.
- [ ] **Step 4: Verifikasi**
  - `npm run lint` lolos.
  - `npm run build` lolos.
  - `ls public/rive/rive.wasm` ada setelah build.
  - `git status` tidak menampilkan `public/rive/`.
- [ ] **Step 5: Commit** — `git add package.json package-lock.json scripts/copy-rive-wasm.mjs .gitignore src/lib/mascot-rive.ts src/lib/mitha-mouth.ts src/lib/api-types.ts && git commit -m "feat(mascot): runtime Rive self-hosted + kontrak mood & penggerak mulut"`

---

### Task 4: Komponen `MitaLive` (repo `apps/web`)

**Files:**
- Create: `apps/web/src/components/mitha-live.tsx` (client; gerbang flag/motion/WASM; render cadangan; `next/dynamic` ke canvas)
- Create: `apps/web/src/components/mitha-rive-canvas.tsx` (client; satu-satunya file yang mengimpor `@rive-app/react-canvas`)
- Modify: `apps/web/src/app/globals.css` (kelas `.mitha-live`, `.mitha-live-canvas`, pudar)

**Interfaces:**
- Consumes: `MITHA_*`, `MithaMood`, `MouthSource` (Task 3), `useMe()` → `me.mascotRive`, `MascotStage` (props tetap).
- Produces:
```ts
export interface MitaLiveProps {
  mood: MithaMood;
  mouth?: MouthSource;          // tanpa ini mouthOpen = 0
  lookAtPointer?: boolean;      // pupil ikut pointer di atas elemen pembungkus
  onTap?: () => void;
  paused?: boolean;             // true → Rive di-pause (dipakai saat disembunyikan)
  fallbackVariant: MascotVariant; // pose .webp saat flag mati / Rive tak dipakai
  fallbackTapPoses?: readonly MascotVariant[]; // diteruskan ke MascotStage cadangan (perilaku tap lama)
  className?: string; sizes: string; priority?: boolean; alt?: string;
}
export function MitaLive(props: MitaLiveProps): JSX.Element
/** true bila flag menyala, tidak reduced-motion, dan WebAssembly ada — gerbang yang sama dengan MitaLive (b). */
export function useMithaLiveEnabled(): boolean
```

- [ ] **Step 1: Tulis `mitha-live.tsx`.** Urutan keputusan:
  - (a) `!me?.mascotRive` → `<MascotStage variant={fallbackVariant} …/>` saja. Modul canvas tidak diimpor.
  - (b) `prefers-reduced-motion: reduce`, `typeof WebAssembly === 'undefined'`, atau canvas sudah gagal → sama dengan (a).
  - (c) Selain itu → `MascotStage variant="welcome" idle={false}` tetap di alur dokumen (menjaga ukuran), dengan `MithaRiveCanvas` absolut menimpanya. Canvas dimuat lewat `dynamic(() => import('./mitha-rive-canvas'), { ssr: false })` setelah `requestIdleCallback` (fallback `setTimeout` 200 ms).
  - Saat canvas `onReady`, kelas `is-ready` memudarkan canvas masuk (≤ 250 ms) dan menyembunyikan gambar (`visibility:hidden`, tidak dilepas). Saat `onError`, state `failed` membuat render jatuh ke (b).
- [ ] **Step 2: Tulis `mitha-rive-canvas.tsx`.**
  - Panggil `RuntimeLoader.setWasmUrl(MITHA_WASM_URL)` dan `setWasmFallbackUrl(null)` sekali di level modul.
  - `useRiveFile({ src: MITHA_RIV_SRC })` (cache satu file), `useRive({ riveFile, artboard, stateMachines, autoBind: true, autoplay: true })`. Ambil properti view model dengan `useViewModelInstanceNumber('mood'|'mouthOpen'|'lookX'|'lookY', rive?.viewModelInstance)`.
  - `mood` di-set saat prop berubah.
  - Satu rAF milik komponen membaca `mouth?.()` dan menulis `mouthOpen`. rAF berhenti saat `paused`, saat tidak terlihat (IntersectionObserver), atau saat `document.hidden`, dan Rive `pause()`/`play()` mengikuti.
  - `lookAtPointer`: `pointermove` di pembungkus → `lookX`/`lookY` = posisi relatif (−1…1), `pointerleave` → 0.
  - Panggil `onReady()` saat `rive` tersedia. Panggil `onError(err)` + `console.warn('[MitaLive]', err)` pada `onLoadError` atau `riveFile` status `FAILED`.
  - Cleanup: hentikan rAF, `disconnect()` observer, lepas listener.
  - Canvas `aria-hidden`.
- [ ] **Step 3: CSS** — pembungkus `position:relative; display:inline-block`. Canvas `position:absolute; inset:0; width:100%; height:100%; opacity:0; transition:opacity 250ms`; `.is-ready` → `opacity:1`. Tanpa transisi bila `prefers-reduced-motion`.
- [ ] **Step 4: Lint + build** — `npm run lint && npm run build` lolos.
- [ ] **Step 5: Pasang sementara di Beranda untuk uji** (dirapikan di Task 5). Set config `MASCOT_RIVE_ENABLED=1` di DB dev (`UPDATE "Config" SET value='1' WHERE key='MASCOT_RIVE_ENABLED'`, lalu restart api atau tunggu cache 60 dtk), `preview_start web`. Hasil yang diharapkan: Mitha bernapas dan berkedip, Network menunjukkan `rive.wasm` + `mitha-v1.riv` dari `localhost:3002` dan tidak ada host lain.
- [ ] **Step 6 (Review Focus 1): Gagal muat** — sementara ganti `MITHA_RIV_SRC` ke `/mascot/tidak-ada.riv`, reload. Hasil yang diharapkan: gambar `.webp` tetap tampil, satu `console.warn('[MitaLive]'…)`, tanpa error tak tertangani. Ulangi dengan `public/rive/rive.wasm` diganti nama. Kembalikan keduanya.
- [ ] **Step 7 (Review Focus 2): Flag mati** — set config `'0'`, reload dengan Network bersih. Hasil yang diharapkan: tidak ada request ke `/rive/`, `.riv`, atau chunk yang memuat `@rive-app`.
- [ ] **Step 8 (Review Focus 4): Unmount** — dari Beranda pindah ke `/progress` dan kembali 5×, cepat. Hasil yang diharapkan: console bersih, dan Performance → tidak ada rAF Rive yang tersisa setelah pindah halaman.
- [ ] **Step 9: Commit** — `git add src/components/mitha-live.tsx src/components/mitha-rive-canvas.tsx src/app/globals.css && git commit -m "feat(mascot): MitaLive — Rive dengan cadangan .webp, pause, dan gerbang flag"`

---

### Task 5: Beranda (repo `apps/web`)

**Files:**
- Modify: `apps/web/src/components/hero.tsx:12,101` (hapus `HOME_TAP_POSES`, ganti `MascotStage`)

**Interfaces:**
- Consumes: `MitaLive`, `MITHA_MOOD` (Task 3–4).

- [ ] **Step 1: Implementasi**
  - `<MitaLive mood={mood} lookAtPointer onTap={cheer} fallbackVariant={met ? 'daily-streak' : 'default'} className="learn-mascot" priority sizes="(min-width: 600px) 260px, 216px" />`.
  - `cheer()` → `mood` 1 selama 1200 ms lalu 0 (timer dibersihkan saat unmount/tap ulang).
  - `met` true saat mount → `cheer()` sekali dengan 1500 ms.
  - Saat flag mati, `onTap` tidak dipakai dan `MascotStage` lama tetap memakai `tapPoses` seperti sekarang: `fallbackTapPoses={HOME_TAP_POSES}` (prop dari Task 4).
- [ ] **Step 2: Verifikasi di browser** — flag 1: napas/kedip, pupil ikut kursor di atas hero, tap → lompat senang ±1,2 dtk. Flag 0: perilaku lama (tap ganti pose) tidak berubah. Screenshot keduanya.
- [ ] **Step 3: Commit** — `git commit -am "feat(home): Mitha hidup di hero Beranda"`

---

### Task 6: Sesi — soal ucapan, lembar umpan balik, perayaan (repo `apps/web`)

**Files:**
- Modify: `apps/web/src/components/session/answer-speak.tsx` (Mitha ± 112 px dekat kalimat acuan)
- Modify: `apps/web/src/components/session/feedback-sheet.tsx:114` (`Mascot` 64 px → `MitaLive` ± 88 px)
- Modify: `apps/web/src/components/session/celebrate.tsx:142-148`
- Modify: `apps/web/src/app/globals.css` (ukuran/posisi)

**Interfaces:**
- Consumes: `MitaLive`, `MITHA_MOOD`, `playbackMouth` (Task 3–4). `AudioState` dari `play-audio.ts` (tanpa perubahan).

- [ ] **Step 1: Soal ucapan**
  - Mood: `listenState === 'playing'` → 0 dengan `mouth={mouthRef.current}`, di mana `mouthRef = useRef(playbackMouth(() => listenStateRef.current === 'playing'))` (ref, supaya fungsinya stabil); `preparing || recording` → 4; selain itu 0.
  - `fallbackVariant="speaking"`.
  - Saat `result` tidak null (lembar umpan balik terbuka): pembungkus `hidden` dan `paused`.
  - Tata letak: Mitha tidak boleh mendorong tombol rekam keluar layar 375×667. Bila tidak muat, letakkan di samping baris "Dengarkan contoh" dengan ukuran yang diperkecil.
- [ ] **Step 2: Lembar umpan balik** — `<MitaLive key={itemId ?? undefined} mood={correct ? MITHA_MOOD.joy : MITHA_MOOD.think} fallbackVariant={correct ? 'cheerful' : 'thinking'} className="feedback-sheet-mascot" sizes="88px" />`. Sesuaikan CSS `.feedback-sheet-mascot` ke 88 px. `key` per soal memastikan mood mulai bersih.
- [ ] **Step 3: Perayaan** — `MascotStage` → `<MitaLive mood={MITHA_MOOD.joy} fallbackVariant={summary?.milestone ? 'achieving' : 'celebrating'} className="celebrate-mascot" alt={…sama…} sizes="220px" priority />`.
- [ ] **Step 4 (Review Focus 3): Verifikasi di browser** (flag 1, sesi dengan soal UCAPAN dari seed demo DC-101/DC-103):
  - "Dengarkan contoh" → mulut bergerak selama audio. Setelah audio selesai, mulut tertutup ≤ 300 ms (rekam layar atau screenshot +300 ms).
  - Paksa cadangan `speechSynthesis` (blokir request `/tts/` di DevTools) → mulut bergerak selama suara browser, lalu tertutup.
  - Rekam → mood mendengarkan (kepala miring).
  - PERIKSA → hanya satu Mitha terlihat (di lembar). Benar → senang, salah → berpikir.
  - Selesai sesi → perayaan senang.
  - Ukuran 375×667: tombol rekam terlihat tanpa scroll.
  - Flag 0: pose lama di lembar dan perayaan, tanpa Mitha di soal ucapan.
- [ ] **Step 5: Lint + build + commit** — `npm run lint && npm run build`, lalu `git commit -am "feat(session): Mitha hidup di soal ucapan, umpan balik, dan perayaan"`

---

### Task 7: `/talk` — Mitha sebagai lawan bicara (repo `apps/web`)

**Files:**
- Modify: `apps/web/src/app/(user)/talk/page.tsx` (`convRef` type :67-70, mascot :236/:373/:385, visual live :290-309, label "Tutor AI" :277/:328/:338/:370, salinan "AI tutor" di kartu idle ±:238)
- Modify: `apps/web/src/app/globals.css` (ukuran Mitha fase live)

**Interfaces:**
- Consumes: `MitaLive`, `MITHA_MOOD`, `volumeMouth` (Task 3–4). `Conversation.getOutputVolume(): number` dari `@elevenlabs/client` 1.23.0.

- [ ] **Step 1: Nama** — ganti setiap "Tutor AI" dengan `${MASCOT_NAME}` (mis. `` `${MASCOT_NAME} mendengarkan — sampaikan sesuatu.` ``, label balon `MASCOT_NAME`). Ganti salinan "Bicara bebas dengan AI tutor" → `` `Bicara bebas dengan ${MASCOT_NAME}` ``. `grep -n "Tutor\|tutor" src/app/(user)/talk/page.tsx` → tidak ada sisa. Perubahan ini berlaku tanpa melihat flag.
- [ ] **Step 2: Mitha per fase** (tabel spec §7a)
  - Perluas tipe `convRef` dengan `getOutputVolume(): number`.
  - `mouthRef = useRef(volumeMouth(() => (liveRef.current ? convRef.current?.getOutputVolume() ?? 0 : 0)))`, dengan `liveRef` = true hanya antara `onConnect` dan `onDisconnect`/`hangUp`.
  - Mood per fase:
    - idle/starting → 0, `lookAtPointer`, `fallbackVariant="speaking"`;
    - live + `mode==='speaking'` → 0, `mouth`;
    - live + `listening` → 4, tanpa mulut;
    - evaluating → 3 (`fallbackVariant="thinking"`);
    - done lulus → 1 selama 1500 ms lalu 0 (`fallbackVariant="proud"`);
    - done belum lulus → 0.
- [ ] **Step 3: Tata letak live** — Mitha (± 200 px di ponsel) menggantikan `talk-wave` sebagai visual agent bicara. `talk-mic-visual` tetap tampil saat giliran karyawan. Saat flag mati (atau Rive tak dipakai), `talk-wave` lama tetap dipakai: pilih dengan `useMithaLiveEnabled()` (Task 4).
- [ ] **Step 4 (Review Focus 5): Verifikasi**
  - Tanpa key ElevenLabs: sementara (jangan di-commit) ganti `getOutputVolume` dengan sumber tiruan `() => (Math.sin(Date.now()/90)+1)/2`, lalu cek mulut bergerak di fase live dan mood 4 saat `listening` (paksa `setMode`).
  - Picu `hangUp` → mulut kembali 0. Console tanpa error dari `getOutputVolume` setelah disconnect.
  - Kembalikan sumber asli.
  - Dengan key asli: masuk checklist manual (Task 8).
- [ ] **Step 5: Lint + build + commit** — `git commit -am "feat(talk): Mitha sebagai lawan bicara — lip-sync dari volume agent"`

---

### Task 8: Checklist, status, dan verifikasi penuh (repo workspace + kedua app)

**Files:**
- Create: `docs/superpowers/verifikasi/2026-11-mitha-rive-checklist.md`
- Modify: `CLAUDE.md` (Status)
- Add: `docs/superpowers/specs/2026-11-12-mitha-rive-design.md`, `docs/superpowers/plans/2026-11-12-mitha-rive.md`

- [ ] **Step 1: Checklist manual** (spec §10). Isinya:
  - iOS Safari + Android Chrome: kedip halus, tidak panas/lag, dan kembali ke gambar diam saat "Kurangi gerakan" aktif.
  - `/talk` dengan key ElevenLabs asli: mulut ikut suara, kepala miring saat karyawan bicara.
  - Persona agent di dashboard ElevenLabs memperkenalkan diri sebagai Mitha (tugas pemilik).
  - **Gerbang rilis:** workspace Rive sudah Cadet → `rive assets/mascot/rive --publish` → `mitha-vN.riv` baru → dibuka di browser dan tidak ada splash/watermark → baru `MASCOT_RIVE_ENABLED=1` di prod.
  - Bertanya ke support@rive.app soal file Cadet setelah langganan berhenti.
- [ ] **Step 2: Verifikasi penuh**
  - `apps/api`: `npm test && npm run test:e2e` hijau.
  - `apps/web`: `npm run lint && npm run build` lolos.
  - Ulangi Review Focus 1–5 sekali di build produksi lokal (`npm run build && npm start`) dengan flag 1 lalu 0. Catat hasil di checklist (centang yang diverifikasi otomatis, sisanya manual).
- [ ] **Step 3: Status di `CLAUDE.md`** — satu entri "Mitha Hidup (Rive)" gaya entri lain, berisi: cakupan 3 momen, flag default 0, kontrak view model, file `.riv` masih ber-watermark sampai Cadet, jumlah test, serta tautan spec/plan/checklist.
- [ ] **Step 4: Commit workspace** — `git add CLAUDE.md docs/superpowers/specs/2026-11-12-mitha-rive-design.md docs/superpowers/plans/2026-11-12-mitha-rive.md docs/superpowers/verifikasi/2026-11-mitha-rive-checklist.md && git commit -m "docs: spec, plan, dan checklist Mitha Hidup (Rive)"` (tanpa `spikes/`, tanpa perubahan `.claude/launch.json`).
