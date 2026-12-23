# Company per karyawan — desain & rencana

Status: disetujui pemilik 23 Des 2026 (hanya untuk admin internal).

## Tujuan
Admin bisa mengelompokkan karyawan per company dan menyaring tabel Karyawan.
**Bukan** multi-tenant: tidak ada admin per company, tidak ada pembatasan akses.

## Pendekatan
- **Dipilih:** tabel `Company` + `User.companyId` nullable (satu user, satu company).
- Ditolak: kolom teks di `User` (ejaan ganda, ganti nama per user); multi-tenant (semua query harus dibatasi, tidak dibutuhkan).

## Aturan
- Nama unik lewat `nameKey` (huruf kecil, tanpa titik/koma, spasi dirapatkan): "PT Maju" = "pt. maju".
- User lama `companyId = null`, tampil "Tanpa company". Tidak ada backfill otomatis.
- Company yang masih punya user tidak bisa dihapus (409; FK `RESTRICT` sebagai jaring pengaman).
- CSV karyawan: kolom opsional `company`. Kosong = tanpa company; nama tak dikenal = error baris, akun tidak dibuat. Header tidak peka huruf besar/kecil.
- Pendaftar mandiri tidak memilih company; admin mengisinya di Daftar Karyawan saat menyetujui.
- Company milik user, bukan riwayat: pindah company = seluruh riwayat ikut tersaring di company baru.

## API (semua ADMIN)
- `GET/POST /admin/companies`, `PATCH/DELETE /admin/companies/:id` → `{id, name, userCount}`
- `PATCH /admin/users/:id` `{companyId: string | null}`; `POST /admin/users` menerima `companyId`
- `PATCH /admin/users/company` `{userIds, companyId}` → `{updated}`: assign massal dari tabel Karyawan (hanya role USER; id tak dikenal dilewati)
- `GET /admin/monitoring/employees?company=<id|none>`, bisa digabung `course`; respons memuat `company: {id,name} | null`

## Rencana
1. Schema, migrasi aditif, test e2e (merah dulu).
2. Modul company, perluasan users + monitoring.
3. Web: halaman `/admin/company`, dropdown di Tambah Karyawan, penyaring + kolom di Karyawan (tabel & CSV), nama company di detail.
4. Suite api, lint/build web, cek browser.

## Di luar lingkup
Penyaring company di Ringkasan, admin per company, riwayat perpindahan company.
