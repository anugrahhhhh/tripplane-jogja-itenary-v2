# Analisis Atribut Kualitas Produk — JogjaTrip

Dokumen ini memetakan tujuh atribut kualitas produk perangkat lunak (Security, Reliability, Availability, Resilience, Maintainability, Responsiveness, Usability) ke implementasi nyata di sistem JogjaTrip, beserta bukti dan keterbatasannya.

| Atribut | Status | Penanggung jawab presentasi |
|---|---|---|
| Security | Kuat | Jose |
| Availability | Kuat | Anugrah |
| Resilience | Sangat kuat | Anugrah |
| Reliability | Kuat | Venessa |
| Maintainability | Kuat | Venessa |
| Responsiveness | Kuat | Eunice |
| Usability | Kuat | Eunice |

Demo aplikasi (alur login 2FA, susun itinerary dengan AI, dashboard admin) dibawakan oleh Jose.

Setiap bagian di bawah mencantumkan **commit terkait** yang menjadi bahan penjelasan atribut tersebut (lihat dengan `git show <hash>`). Dua commit besar mencakup beberapa atribut sekaligus, sehingga muncul di lebih dari satu bagian:

- `c988570` *harden quality attributes* → Security, Reliability, Maintainability, Responsiveness, Usability
- `7399eb0` *strengthen availability, resilience, responsiveness and usability* → Availability, Resilience, Responsiveness, Usability

---

## 1. Security

**Definisi:** kemampuan sistem melindungi data dan akun dari akses yang tidak sah.

| Implementasi | Bukti di sistem |
|---|---|
| Login dua langkah (TOTP) wajib, recovery code, perangkat tepercaya | `app/Services/Auth/TwoFactorAuthenticator.php`, `TrustedDeviceManager.php` |
| Notifikasi login baru + tombol "Bukan saya" untuk mengamankan akun | `app/Actions/Auth/SecureAccountAction.php` |
| Header keamanan (CSP, HSTS, X-Frame-Options, Permissions-Policy) | `app/Http/Middleware/SecurityHeaders.php` |
| Pembatasan percobaan (rate limit) login, daftar, reset password, AI | `app/Providers/AppServiceProvider.php` |
| Link email selalu dari `APP_URL` (mencegah *password reset poisoning*) | `app/Support/OutboundUrl.php` |
| Auto-logout saat idle, halaman sensitif tidak di-cache | `LogoutIdleSessions.php`, `PreventSensitiveCaching.php` |
| Dialog konfirmasi aman dari injeksi JavaScript | `resources/js/ux.js` (atribut `data-confirm`) |

**Commit terkait (Jose):**
- 2FA: `70fbb98` kolom TOTP & service, `4cdaa7c` perangkat tepercaya, `6a10aeb` setup TOTP wajib, `a4b299d` TwoFactorGate & challenge, `6c57b54` login admin/Google lewat 2FA
- Notifikasi & "Bukan saya": `cd70fdf`, `0847b4c`, `a9dd726`, `22670d0`
- Pengamanan token & recovery code: `65f4da1`, `f4b2e32`; reset 2FA oleh admin: `01de14c`, `e40bbfe`
- Auto-logout idle: `40f8a65`
- Password & kunci aplikasi: `9533752` rehash password, `17095d4` tolak APP_KEY otomatis di production
- Cache halaman sensitif: `f013f6b`, `8600acb`, `37168f1`
- Library rawan: `924f091`
- `c988570` bagian Security (OutboundUrl, SecurityHeaders, rate limit daftar/reset password)
- README: `fc97b98`

**Keterbatasan:** CSP untuk `script-src` masih longgar karena masih ada script inline di view.

## 2. Availability

**Definisi:** sistem tetap bisa diakses pengguna ketika dibutuhkan.

| Implementasi | Bukti di sistem |
|---|---|
| Dua instance aplikasi (app1, app2) di belakang Nginx; satu mati → dialihkan otomatis | `docker-compose.yml`, `docker/nginx/app.conf` (`upstream`, `fastcgi_next_upstream`) |
| Halaman cadangan statis bila semua instance mati (bukan "502 Bad Gateway") | `docker/nginx/fallback.html` |
| Replika database MySQL (GTID) untuk pembacaan | `docker/mysql/setup-replica.sh` |
| Health check `/health`, perintah `app:health`, kartu Kesehatan Sistem di dashboard admin | `app/Services/SystemHealth.php`, `HealthController.php` |
| Peringatan otomatis (email + notifikasi admin) saat sistem bermasalah/pulih | `app/Services/HealthAlerter.php` |
| Backup harian terverifikasi ke 2 lokasi + perintah restore | `app/Services/Backup/BackupManager.php`, `app:backup-database`, `app:restore-database` |

**Uji nyata (chaos test):** app1 dimatikan → web tetap 200; app1 + app2 dimatikan → halaman cadangan; Redis + replika dimatikan → web tetap 200 (~1 detik); semua dinyalakan → pulih sendiri.

**Commit terkait (Anugrah):**
- Fondasi & Docker: `0da864b` first commit, `d857657` Docker (app, nginx, MySQL, scheduler), `f8c9637` queue worker & syarat deploy
- Deploy cloud: `79ff76e` PaaS Railway + panduan IaaS/PaaS, `9432d32` script VM IaaS, `aee1ea7` laporan & slide cloud computing
- `7399eb0` bagian Availability (2 instance + failover Nginx, fallback.html, replika MySQL, `/health`, HealthAlerter, backup & restore)
- Integrasi: `e7f0c9f` merge PR #1 (2FA), `f10b128` merge PR #2 (paket 1), `3660d15` merge branch availability

**Keterbatasan:** semua container berjalan di satu mesin; bila database primary rusak total, pemulihan masih manual (restore dari backup).

## 3. Resilience

**Definisi:** kemampuan sistem tetap berfungsi atau gagal dengan anggun saat ada gangguan.

| Implementasi | Bukti di sistem |
|---|---|
| Circuit breaker untuk Gemini AI dan Open-Meteo (cuaca) | `app/Support/CircuitBreaker.php` |
| Model AI cadangan + batas waktu total | `app/Services/Concerns/CallsGeminiApi.php` |
| Cuaca memakai data terakhir yang berhasil saat API gangguan (*stale-if-error*) | `app/Services/WeatherService.php` |
| Cache Redis otomatis pindah ke database bila Redis mati | `config/cache.php` (store `failover`) |
| Database putus → halaman 503 "gangguan sementara" + `Retry-After` | `app/Support/DatabaseOutage.php` |
| Transaksi diulang saat deadlock; email dicoba ulang 5x dengan jeda bertahap | `app/Support/Transaction.php`, `app/Notifications/Concerns/RetriesDelivery.php` |
| Pengingat H-1 terisolasi per itinerary dan dicoba ulang tiap jam | `app/Console/Commands/SendItineraryReminders.php` |

**Commit terkait (Anugrah):**
- `7399eb0` bagian Resilience (CircuitBreaker, cuaca *stale-if-error*, failover Redis, DatabaseOutage 503, retry deadlock & email, pengingat H-1)
- `c988570` batas waktu total + model cadangan Gemini (`CallsGeminiApi`)

## 4. Reliability

**Definisi:** sistem bekerja benar dan konsisten sesuai yang diharapkan.

| Implementasi | Bukti di sistem |
|---|---|
| Transaksi database untuk operasi berlapis (urutkan itinerary, simpan hasil AI) | `ItineraryItemController.php`, `app/Jobs/ProcessAiTask.php` |
| Validasi jadwal: jam buka dan hari tutup destinasi | `app/Services/ScheduleValidator.php`, `OperatingHoursService.php` |
| Konsistensi *read-your-writes* saat memakai replika database | `app/Http/Middleware/ReadYourWrites.php` |
| Backup diverifikasi (gzip utuh, dump lengkap, checksum SHA-256) | `BackupManager::verify()` |
| 418 automated test + CI GitHub Actions di setiap push | `tests/`, `.github/workflows/tests.yml` |
| Pengaman agar test tidak menghapus database development | `tests/TestCase.php` |

**Commit terkait (Venessa):**
- Validasi hari tutup destinasi: `dfcc7be`, `cd9aa24`
- `c988570` bagian Reliability (transaksi DB untuk urutkan itinerary & "Itinerary Hari Ini", 80+ test baru)
- `9285f59` test menolak berjalan di database non-test

**Keterbatasan:** grafik dashboard admin memakai fungsi khusus MySQL sehingga tidak ikut diuji di SQLite.

## 5. Maintainability

**Definisi:** kemudahan sistem dipahami, diubah, dan dikembangkan.

| Implementasi | Bukti di sistem |
|---|---|
| Pemisahan lapisan: Controller tipis, logika di `Services`, utilitas di `Support`, proses latar di `Jobs` | struktur folder `app/` |
| Konfigurasi terpusat lewat `.env` | `config/resilience.php`, `config/backup.php` |
| Gaya kode seragam (Laravel Pint) dicek otomatis di CI | `.github/workflows/tests.yml` |
| Dokumentasi UML (PlantUML) dan panduan operasional | `docs/uml-plantuml/`, `docs/deployment/AVAILABILITY.md` |

**Commit terkait (Venessa):**
- `c988570` bagian Maintainability (CI GitHub Actions + Pint, hapus file tak terpakai)
- Design spec & rencana implementasi: `32ad68a`, `7f61db5`, `ae25189`, `2dfab08`
- Diagram UML: `e739956`, `3ba1e63`
- Dokumentasi: `c5fd363` analisis kualitas, `fb3d1c6` & `015ad7d` pembagian tugas, `72e5c3e` README

**Keterbatasan:** belum ada analisis statis (PHPStan) dan laporan *coverage*; infrastruktur Docker kini lebih banyak komponen yang harus dirawat.

## 6. Responsiveness

**Definisi:** seberapa cepat sistem merespons aksi pengguna.

| Implementasi | Bukti di sistem |
|---|---|
| Permintaan AI diproses di latar belakang (queue) dengan halaman progres | `app/Jobs/ProcessAiTask.php`, `resources/views/ai-tasks/show.blade.php` |
| Circuit breaker → kegagalan langsung terlihat, tanpa menunggu timeout | `app/Support/CircuitBreaker.php` |
| Cache katalog, perbaikan query N+1 favorit, paginasi ulasan | `app/Support/CatalogCache.php`, `FavoriteLookup.php` |
| Index database untuk query yang sering dipakai | `database/migrations/2026_11_05_000002_add_performance_indexes.php` |
| Kompresi gzip dan cache permanen aset CSS/JS | `docker/nginx/app.conf` |

**Commit terkait (Eunice):**
- `7399eb0` bagian Responsiveness (antrean AI + halaman progres, index database, gzip & cache aset)
- `c988570` bagian Performance (CatalogCache, perbaikan N+1 favorit, paginasi ulasan, lazy-load gambar)
- Dokumentasi: `85717e9`, `5313a35` penjelasan Responsiveness & Usability

**Keterbatasan:** waktu proses AI tetap 5–50 detik tergantung layanan Gemini.

## 7. Usability

**Definisi:** kemudahan dan kenyamanan sistem dipakai oleh pengguna.

| Implementasi | Bukti di sistem |
|---|---|
| Seluruh pesan dalam Bahasa Indonesia | `lang/id/` |
| Dialog konfirmasi yang aksesibel (keyboard & screen reader) | `resources/views/partials/ux.blade.php` |
| Tombol terkunci setelah diklik (mencegah data dobel) | `resources/js/ux.js` |
| Field error ditandai (`aria-invalid`) dan langsung difokuskan | `components/text-input.blade.php` |
| Peringatan saat meninggalkan form yang belum disimpan, banner offline | `resources/js/ux.js` |
| Halaman error/gangguan yang ramah dan memuat ulang sendiri | `resources/views/errors/` |
| Responsif di HP, bisa dipasang sebagai PWA | `public/sw.js`, `manifest.json` |

**Commit terkait (Eunice):**
- `7399eb0` bagian Usability (dialog konfirmasi aksesibel, submit lock, `aria-invalid`, banner offline)
- `c988570` bagian Usability (terjemahan Bahasa Indonesia, halaman error ramah, label form)
- Peringatan idle yang jelas: `3c53749`, `dac6794`, `39529fe`, `ecfc8f2`, `1f4b31c`
- Profil keamanan & banner recovery code: `b485698`
- Fitur itinerary: `7a66fe7` & `23aaaa6` estimasi biaya tiket, `a3bf26a` & `dcddc64` link share
- README: `49d8511`

**Keterbatasan:** belum diuji dengan pengguna nyata atau audit Lighthouse.

---

## Trade-off antar atribut

- **Security ↔ Usability:** 2FA dan auto-logout menambah langkah bagi pengguna; fitur *perangkat tepercaya* menyeimbangkan keduanya.
- **Availability/Resilience ↔ Maintainability & biaya:** dua instance aplikasi dan replika database meningkatkan ketersediaan, tetapi menambah komponen yang harus dirawat dan biaya server.
- **Replika baca ↔ konsistensi:** replika bisa sedikit tertinggal; diatasi dengan *read-your-writes*, dengan konsekuensi sebagian pembacaan tetap ke primary.
- **Responsiveness ↔ kompleksitas:** AI di latar belakang membuat aplikasi terasa cepat, tetapi butuh worker antrean dan deteksi permintaan macet.
