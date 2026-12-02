
# Reliability & Maintainability — JogjaTrip

Bagian Venessa dari [ANALISIS-KUALITAS.md](../ANALISIS-KUALITAS.md).

## 4. Reliability (Keandalan)

**Definisi:** Reliability merupakan kemampuan sistem untuk menjalankan fungsi sesuai dengan spesifikasi dan menghasilkan keluaran yang benar serta konsisten dalam berbagai kondisi penggunaan.

| Implementasi | Bukti di Sistem |
|---|---|
| Penggunaan transaksi database untuk memastikan konsistensi operasi yang melibatkan beberapa proses, seperti pengurutan itinerary dan penyimpanan hasil AI. | `ItineraryItemController.php`, `app/Jobs/ProcessAiTask.php` |
| Validasi jadwal operasional destinasi untuk memastikan itinerary tidak menjadwalkan kunjungan di luar jam buka atau pada hari ketika destinasi tutup. | `app/Services/ScheduleValidator.php`, `OperatingHoursService.php` |
| Penerapan mekanisme *read-your-writes* untuk memastikan pengguna dapat membaca perubahan data terbaru meskipun sistem menggunakan replika database. | `app/Http/Middleware/ReadYourWrites.php` |
| Verifikasi integritas file backup melalui pemeriksaan kompresi gzip, kelengkapan database dump, dan checksum SHA-256. | `BackupManager::verify()` |
| Pengujian otomatis sebanyak 418 test yang dijalankan melalui GitHub Actions setiap kali terjadi push ke repository. | `tests/`, `.github/workflows/tests.yml` |
| Penerapan mekanisme pengamanan pada proses pengujian untuk mencegah test menghapus atau mengubah database development. | `tests/TestCase.php` |

**Keterbatasan:** Pengujian otomatis belum mencakup seluruh fungsi sistem. Salah satu bagian yang belum teruji menggunakan SQLite adalah grafik pada dashboard admin karena implementasinya menggunakan fungsi khusus MySQL. Oleh karena itu, pengujian pada database MySQL tetap diperlukan untuk memastikan fungsi tersebut berjalan dengan benar.

## 5. Maintainability (Kemudahan Pemeliharaan)

**Definisi:** Maintainability merupakan kemampuan sistem untuk dipahami, diperbaiki, dimodifikasi, dan dikembangkan dengan mudah ketika terdapat perubahan kebutuhan atau penambahan fitur.

| Implementasi | Bukti di Sistem |
|---|---|
| Pemisahan tanggung jawab berdasarkan lapisan aplikasi, yaitu Controller untuk menangani permintaan pengguna, Services untuk logika bisnis, Support untuk fungsi utilitas, dan Jobs untuk proses yang dijalankan di latar belakang. | Struktur direktori `app/` |
| Pengelolaan konfigurasi aplikasi secara terpusat menggunakan environment variable dan file konfigurasi Laravel agar perubahan konfigurasi tidak perlu dilakukan langsung pada kode program. | `config/resilience.php`, `config/backup.php`, `.env` |
| Penerapan standar penulisan kode yang konsisten menggunakan Laravel Pint untuk menjaga keterbacaan dan keseragaman format kode. Pemeriksaan dilakukan secara otomatis melalui CI. | `.github/workflows/tests.yml` |
| Penyediaan dokumentasi sistem berupa diagram UML menggunakan PlantUML serta dokumentasi operasional untuk membantu proses pemahaman, pemeliharaan, dan pengembangan sistem. | `docs/uml-plantuml/`, `docs/deployment/AVAILABILITY.md` |

**Keterbatasan:** Sistem belum menerapkan analisis statis kode menggunakan PHPStan dan belum menyediakan laporan *code coverage* untuk mengetahui persentase kode yang telah tercakup dalam pengujian otomatis. Selain itu, penggunaan Docker dengan beberapa komponen infrastruktur menambah kebutuhan pemeliharaan, terutama dalam pengelolaan konfigurasi dan dependensi antarkomponen.
