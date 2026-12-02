# Reliability & Maintainability — JogjaTrip

Bagian Venessa dari [ANALISIS-KUALITAS.md](../ANALISIS-KUALITAS.md).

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

**Keterbatasan:** grafik dashboard admin memakai fungsi khusus MySQL sehingga tidak ikut diuji di SQLite.

## 5. Maintainability

**Definisi:** kemudahan sistem dipahami, diubah, dan dikembangkan.

| Implementasi | Bukti di sistem |
|---|---|
| Pemisahan lapisan: Controller tipis, logika di `Services`, utilitas di `Support`, proses latar di `Jobs` | struktur folder `app/` |
| Konfigurasi terpusat lewat `.env` | `config/resilience.php`, `config/backup.php` |
| Gaya kode seragam (Laravel Pint) dicek otomatis di CI | `.github/workflows/tests.yml` |
| Dokumentasi UML (PlantUML) dan panduan operasional | `docs/uml-plantuml/`, `docs/deployment/AVAILABILITY.md` |

**Keterbatasan:** belum ada analisis statis (PHPStan) dan laporan *coverage*; infrastruktur Docker kini lebih banyak komponen yang harus dirawat.
