# PRD – Aplikasi Web Form & Upload Gambar Sekali Pakai

**Teknologi:** Laravel Fullstack (Blade + MySQL)\
**Versi dokumen:** 1.0\
**Status:** Draft untuk dibahas dengan freelancer

## 1. Ringkasan Produk

Aplikasi web sederhana dengan dua peran: **Admin** dan **Member**. Admin menerbitkan akun (User ID dan password) untuk member. Member login, mengisi satu form lengkap dengan unggahan gambar, lalu otomatis logout. Akun member tersebut **hangus** dan tidak bisa dipakai lagi. Admin melihat semua data dan gambar yang masuk melalui dashboard.

Pola ini cocok untuk pendaftaran, pengumpulan dokumen, survei terverifikasi, atau pengumpulan data yang hanya boleh diisi sekali oleh orang yang sudah diundang.

## 2. Tujuan dan Indikator Keberhasilan

**Tujuan:**

- Memastikan hanya orang yang diundang (memiliki akun dari admin) yang dapat mengirim data.
- Memastikan setiap akun hanya bisa dipakai untuk **satu kali** pengiriman.
- Memberi admin satu tempat untuk melihat dan mengelola seluruh data masuk.

**Indikator keberhasilan:**

- 100% akun member tidak dapat login lagi setelah pengiriman berhasil.
- Admin dapat membuat akun member dalam kurang dari 30 detik.
- Member dapat menyelesaikan form dan upload dalam kurang dari 5 menit pada koneksi seluler normal.
- Tidak ada gambar yang dapat diakses lewat URL publik tanpa login admin.

## 3. Ruang Lingkup

**Termasuk (In Scope):**

- Login Member dan Admin (halaman terpisah).
- Form pengisian data + upload gambar oleh Member.
- Logout otomatis dan penghangusan akun Member setelah submit.
- Dashboard Admin: daftar data, detail, dan tampilan gambar.
- Manajemen akun Member oleh Admin (buat, lihat status, nonaktifkan, hapus).
- Pembuatan akun satuan dan massal (bulk).

**Tidak termasuk (Out of Scope) versi 1:**

- Registrasi mandiri oleh member.
- Fitur lupa password / reset password (admin cukup menerbitkan akun baru).
- Notifikasi email/WhatsApp otomatis.
- Edit data oleh member setelah submit.
- Aplikasi mobile native.
- Multi-bahasa (hanya Bahasa Indonesia).

## 4. Peran Pengguna

| Peran | Deskripsi | Hak Akses |
| --- | --- | --- |
| **Admin** | Pengelola aplikasi | Login admin, buat/kelola akun member, lihat semua data & gambar, hapus/ekspor data |
| **Member** | Pengguna yang diundang | Login sekali, isi form & upload, otomatis logout |

## 5. Alur Pengguna (User Flow)

**Alur Admin membuat akun:**

1. Admin login di `/admin/login`.
2. Admin masuk menu *Kelola Akun Member* → klik *Buat Akun*.
3. Admin mengisi jumlah akun (1 atau banyak) dan opsional label/nama penerima.
4. Sistem membuat User ID unik dan password acak.
5. Sistem menampilkan kredensial **satu kali** (dengan tombol salin dan unduh CSV). Setelah halaman ditutup, password asli tidak dapat dilihat lagi.
6. Admin membagikan kredensial ke member lewat jalur di luar aplikasi.

**Alur Member:**

1. Member buka `/login`, masukkan User ID dan password.
2. Sistem memvalidasi akun (aktif, belum terpakai, belum kedaluwarsa).
3. Member diarahkan ke halaman form.
4. Member mengisi form dan mengunggah gambar, lalu klik *Kirim*.
5. Sistem memvalidasi dan menyimpan data dalam satu transaksi.
6. Jika berhasil: akun ditandai **terpakai**, sesi dihapus (logout), member melihat halaman *Terima Kasih*.
7. Percobaan login ulang dengan akun yang sama ditolak dengan pesan jelas.

**Alur Admin melihat data:**

1. Admin login → langsung masuk dashboard berisi daftar data masuk.
2. Admin dapat mencari, memfilter, membuka detail, dan melihat/mengunduh gambar.

## 6. Kebutuhan Fungsional

### 6.1 Modul Autentikasi

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| AUTH-01 | Halaman login Member terpisah dari halaman login Admin | Must |
| AUTH-02 | Login menggunakan User ID dan password | Must |
| AUTH-03 | Member dengan akun berstatus *terpakai*, *nonaktif*, atau *kedaluwarsa* ditolak dengan pesan yang sesuai | Must |
| AUTH-04 | Pembatasan percobaan login (rate limiting): maksimal 5 kali gagal per menit per IP + User ID | Must |
| AUTH-05 | Password disimpan dalam bentuk hash (bcrypt/argon2), tidak pernah plaintext | Must |
| AUTH-06 | Session Member otomatis berakhir setelah idle 30 menit | Should |
| AUTH-07 | Admin dapat logout secara manual | Must |

### 6.2 Modul Member

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| MBR-01 | Setelah login, Member langsung masuk ke halaman form (tidak ada menu lain) | Must |
| MBR-02 | Form berisi field data dan upload gambar (lihat bagian 8) | Must |
| MBR-03 | Validasi sisi klien (instan) dan sisi server (wajib) | Must |
| MBR-04 | Preview gambar sebelum dikirim | Should |
| MBR-05 | Konfirmasi sebelum kirim ("Data tidak dapat diubah setelah dikirim") | Must |
| MBR-06 | Submit hanya sekali: tombol dinonaktifkan saat proses, dan server menolak submit ganda (double-click / refresh) | Must |
| MBR-07 | Setelah submit sukses: akun ditandai terpakai, sesi dihancurkan, redirect ke halaman *Terima Kasih* | Must |
| MBR-08 | Jika submit gagal (validasi/upload error), akun **tidak** hangus dan input teks dipertahankan | Must |
| MBR-09 | Member yang mencoba membuka URL admin ditolak (403) | Must |

### 6.3 Modul Admin – Data Masuk

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| ADM-01 | Halaman utama setelah login adalah daftar data masuk (tabel) berisi: tanggal kirim, User ID member, field utama, thumbnail gambar | Must |
| ADM-02 | Pagination (default 15 data per halaman) | Must |
| ADM-03 | Pencarian berdasarkan teks dan filter rentang tanggal | Should |
| ADM-04 | Halaman detail: seluruh isi form dan gambar ukuran penuh | Must |
| ADM-05 | Gambar dapat dibuka dalam lightbox/zoom dan diunduh | Should |
| ADM-06 | Ekspor daftar ke CSV/Excel | Could |
| ADM-07 | Hapus data (soft delete, dengan konfirmasi) | Should |

### 6.4 Modul Admin – Manajemen Akun Member

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| USR-01 | Form buat akun: jumlah akun, label opsional, masa berlaku opsional | Must |
| USR-02 | User ID dibuat otomatis, unik, mudah diketik (misal 8 karakter huruf besar + angka, tanpa karakter ambigu seperti O/0/I/1) | Must |
| USR-03 | Password dibuat acak (min. 10 karakter) dan ditampilkan **sekali saja** setelah pembuatan | Must |
| USR-04 | Tombol salin dan unduh CSV kredensial | Should |
| USR-05 | Daftar akun beserta status: **Belum dipakai**, **Terpakai**, **Nonaktif**, **Kedaluwarsa** | Must |
| USR-06 | Admin dapat menonaktifkan akun yang belum terpakai dan menghapusnya | Should |
| USR-07 | Dari akun yang terpakai, admin dapat melompat ke data yang dikirimnya | Could |

## 7. Aturan Bisnis Utama

1. **Satu akun = satu submission.** Relasi satu-ke-satu dijaga oleh *unique constraint* di database, bukan hanya logika aplikasi.
2. **Akun dihanguskan hanya setelah data tersimpan penuh** (data form + file) dalam satu transaksi database. Jika file gagal disimpan, transaksi dibatalkan dan akun tetap valid.
3. Pada saat submit, sistem mengunci baris akun (`lockForUpdate`) untuk mencegah dua request bersamaan lolos.
4. Akun terpakai tidak dapat diaktifkan kembali. Jika member perlu mengisi ulang, admin menerbitkan akun baru.
5. Password asli tidak disimpan di mana pun setelah ditampilkan sekali.
6. Akun yang melewati masa berlaku (jika diatur) otomatis tidak dapat login.

## 8. Spesifikasi Form dan Upload

> **Catatan:** field form di bawah adalah *contoh*. Mohon daftar field final disepakati sebelum development dimulai (lihat bagian 15).

| Field | Tipe | Wajib | Validasi |
| --- | --- | --- | --- |
| Nama lengkap | Teks | Ya | maks. 100 karakter |
| Nomor HP | Teks | Ya | angka, 9–15 digit |
| Email | Email | Opsional | format email valid |
| Alamat | Textarea | Opsional | maks. 500 karakter |
| Keterangan | Textarea | Opsional | maks. 1000 karakter |
| Gambar | File | Ya | JPG/JPEG/PNG, maks. 5 MB, minimal 1 gambar (jumlah maksimum: ditentukan, default 1) |

**Aturan upload gambar:**

- Validasi ekstensi **dan** MIME type di server (bukan hanya ekstensi).
- Nama file diganti dengan nama acak (UUID), nama asli disimpan di database.
- File disimpan di *private disk* (`storage/app/private`), **bukan** di folder publik.
- Gambar ditampilkan ke admin lewat route terautentikasi yang memeriksa role admin.
- Disarankan membuat thumbnail otomatis (mis. lebar 300 px) untuk daftar admin agar halaman ringan.
- Opsional: kompres/resize otomatis sisi server bila lebar > 2000 px.

## 9. Struktur Halaman

| URL | Halaman | Akses |
| --- | --- | --- |
| `/login` | Login Member | Publik |
| `/form` | Form + upload | Member (belum terpakai) |
| `/terima-kasih` | Konfirmasi selesai | Publik (setelah submit) |
| `/admin/login` | Login Admin | Publik |
| `/admin` | Daftar data masuk (dashboard) | Admin |
| `/admin/submissions/{id}` | Detail data + gambar | Admin |
| `/admin/members` | Daftar akun member | Admin |
| `/admin/members/create` | Buat akun (satuan/massal) | Admin |
| `/admin/files/{id}` | Penyaji gambar privat | Admin |

**Prinsip UI:** responsif (mobile-first, karena member kemungkinan besar memakai HP), bersih, satu tujuan per halaman, pesan error dalam Bahasa Indonesia yang jelas.

## 10. Arsitektur dan Teknologi

| Komponen | Pilihan |
| --- | --- |
| Framework | Laravel 11/12 (PHP 8.2+) |
| Template | Blade + Tailwind CSS (boleh dengan Alpine.js) |
| Database | MySQL 8 / MariaDB 10.6+ |
| Auth | Laravel session auth dengan 2 guard (`admin`, `member`) atau 1 tabel `users` dengan kolom `role` |
| Storage | Laravel Filesystem, disk `local` (privat) |
| Image processing | Intervention Image (thumbnail/resize) |
| Server | Nginx/Apache + PHP-FPM, HTTPS wajib |
| Versi kontrol | Git (repositori milik klien) |

Starter kit seperti **Laravel Breeze** boleh dipakai sebagai dasar, dengan penyesuaian agar tidak ada fitur registrasi dan reset password.

## 11. Model Data (Garis Besar)

**`admins`** (atau `users` dengan role admin)

- `id`, `name`, `email` (unik), `password` (hash), timestamps

**`members`**

- `id`
- `user_code` (unik, indexed) – User ID yang dipakai login
- `password` (hash)
- `label` (nullable) – catatan admin, mis. nama penerima
- `status` (enum: `active`, `used`, `disabled`)
- `expires_at` (nullable)
- `used_at` (nullable)
- `created_by` (FK admin)
- timestamps

**`submissions`**

- `id`
- `member_id` (FK, **unique**) – menjamin satu akun satu submission
- field form (`full_name`, `phone`, `email`, `address`, `notes`, dst.)
- `ip_address`, `user_agent` (untuk audit)
- `submitted_at`, `deleted_at` (soft delete), timestamps

**`submission_images`**

- `id`, `submission_id` (FK), `path`, `thumbnail_path`, `original_name`, `mime`, `size`, timestamps

## 12. Kebutuhan Non-Fungsional

**Keamanan**

- HTTPS wajib di produksi; cookie session `secure`, `httpOnly`, `SameSite=Lax`.
- Proteksi CSRF Laravel aktif di semua form.
- Seluruh query memakai Eloquent/Query Builder (cegah SQL injection); output Blade ter-escape (cegah XSS).
- Rate limiting pada login Admin dan Member.
- Middleware pemisah role: Member tidak bisa mengakses `/admin/*`, Admin tidak memakai guard member.
- Header keamanan dasar (X-Frame-Options, X-Content-Type-Options).
- Akun admin awal dibuat lewat *seeder/artisan command*, kredensial diganti saat deploy.
- Mode debug (`APP_DEBUG`) wajib `false` di produksi.

**Performa**

- Halaman daftar admin dimuat < 2 detik untuk 10.000 data (dengan pagination + eager loading + thumbnail).
- Upload 5 MB selesai dalam waktu wajar pada koneksi 4G.

**Keandalan**

- Backup database dan folder storage terjadwal (harian disarankan).
- Log error tersimpan dan dapat dibaca developer.

**Kompatibilitas**

- Browser modern: Chrome, Safari, Firefox, Edge (2 versi terakhir), termasuk Chrome Android dan Safari iOS.

**Privasi**

- Data pribadi hanya dapat dilihat admin. Disarankan menyertakan teks persetujuan/pernyataan privasi singkat di form member bila data bersifat pribadi.

## 13. Kriteria Penerimaan (Acceptance Criteria)

1. Admin dapat login dan langsung melihat daftar data masuk.
2. Admin membuat 10 akun sekaligus; kredensial tampil sekali dan dapat diunduh CSV; setelah halaman ditutup password tidak dapat dilihat lagi.
3. Member login dengan kredensial valid → masuk ke form.
4. Member mengirim form valid + gambar → data muncul di dashboard admin dengan gambar yang benar, member otomatis logout dan melihat halaman terima kasih.
5. Member yang sama mencoba login lagi → ditolak dengan pesan "Akun sudah digunakan".
6. Submit dengan gambar > 5 MB atau format salah (mis. .exe diganti nama jadi .jpg) → ditolak, akun tetap valid, teks input tidak hilang.
7. Double-click tombol Kirim atau dua request bersamaan → hanya **satu** data tersimpan.
8. Membuka URL gambar langsung tanpa login admin → ditolak (403/redirect login).
9. Member mencoba membuka `/admin` → ditolak.
10. Login salah lebih dari 5 kali dalam 1 menit → diblokir sementara.
11. Tampilan form dan dashboard berfungsi baik pada layar HP (lebar 360 px) maupun desktop.

## 14. Rencana Pengerjaan dan Estimasi

| Fase | Cakupan | Estimasi |
| --- | --- | --- |
| 1. Setup & desain | Setup project, migrasi database, desain UI sederhana, daftar field final | 2–3 hari |
| 2. Autentikasi | Login Admin & Member, middleware, rate limiting | 2–3 hari |
| 3. Modul Member | Form, upload gambar, logika sekali pakai, halaman terima kasih | 3–4 hari |
| 4. Modul Admin | Dashboard data, detail, penyaji gambar privat, kelola akun, bulk generate, CSV | 4–5 hari |
| 5. Testing & perbaikan | Uji fungsional, keamanan, responsif, perbaikan bug | 2–3 hari |
| 6. Deployment & serah terima | Deploy ke server, seeder admin, dokumentasi, training singkat | 1–2 hari |

**Total estimasi: sekitar 14–20 hari kerja** (1 developer). Estimasi dapat berubah mengikuti jumlah field dan fitur opsional.

## 15. Deliverables untuk Freelancer

- Source code lengkap di repositori Git (dengan riwayat commit rapi).
- File `.env.example` dan panduan instalasi/deploy (`README.md`).
- Database migration dan seeder (akun admin awal).
- Aplikasi berjalan di server staging/produksi yang disepakati.
- Dokumentasi singkat penggunaan untuk admin (maks. 2 halaman).
- Masa garansi perbaikan bug (disarankan 14–30 hari setelah serah terima).
- Pengujian otomatis (Feature test PHPUnit/Pest) minimal untuk alur login, submit sekali pakai, dan akses gambar (Should).

## 16. Asumsi dan Pertanyaan Terbuka

Poin berikut perlu diputuskan sebelum atau di awal pengerjaan:

1. **Field form final:** apa saja isian yang harus diisi member?
2. **Jumlah gambar:** satu gambar saja atau boleh beberapa per submission? Batas ukuran dan format yang diizinkan?
3. **Jumlah akun dan data:** perkiraan jumlah member dan submission (ratusan, ribuan, puluhan ribu)? Ini memengaruhi kapasitas storage dan hosting.
4. **Masa berlaku akun:** apakah akun member perlu kedaluwarsa otomatis (mis. 7 hari) bila belum dipakai?
5. **Pengiriman kredensial:** cukup disalin/diunduh admin, atau perlu fitur kirim otomatis via email/WhatsApp?
6. **Jumlah admin:** satu admin atau beberapa? Perlu level akses berbeda?
7. **Ekspor data:** apakah perlu ekspor CSV/Excel atau unduh semua gambar sebagai ZIP?
8. **Hosting:** VPS, shared hosting, atau cloud? Apakah sudah tersedia (PHP 8.2+, MySQL)?
9. **Domain & HTTPS:** siapa yang menyiapkan?
10. **Penghapusan data:** apakah ada kebijakan retensi (mis. data dihapus setelah X bulan)?
11. **Branding:** logo, warna, dan nama aplikasi yang akan digunakan.

## 17. Risiko dan Mitigasi

| Risiko | Dampak | Mitigasi |
| --- | --- | --- |
| Member submit ganda (klik berulang / koneksi lambat) | Data duplikat | Unique constraint `member_id` + row locking + tombol dinonaktifkan |
| Upload gagal setelah akun hangus | Member kehilangan kesempatan | Akun dihanguskan hanya dalam transaksi yang sukses penuh |
| Gambar bocor lewat URL publik | Pelanggaran privasi | Simpan di disk privat, sajikan lewat route admin |
| File berbahaya disamarkan sebagai gambar | Celah keamanan | Validasi MIME di server, re-encode gambar, nama file acak |
| Kredensial dibagikan ke orang yang salah | Akses tidak sah | Akun sekali pakai, masa berlaku, admin bisa menonaktifkan |
| Penyimpanan penuh | Aplikasi gagal menerima upload | Kompresi gambar, monitoring disk, rencana backup/pembersihan |

---

*Dokumen ini adalah titik awal. Silakan sesuaikan field form dan jawab pertanyaan di bagian 16 sebelum dikirim ke calon freelancer agar penawaran harga dan waktu lebih akurat.*
