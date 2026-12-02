# Security — JogjaTrip

Bagian Jose dari [ANALISIS-KUALITAS.md](../ANALISIS-KUALITAS.md).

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

**Keterbatasan:** CSP untuk `script-src` masih longgar karena masih ada script inline di view.

## 2. Security Testing

Pengujian keamanan pada JogjaTrip didukung oleh automated feature tests untuk memeriksa mekanisme perlindungan aplikasi.

Cakupan pengujian yang tersedia meliputi:

| Pengujian | File |
|---|---|
| Account Enumeration Protection | `AccountEnumerationTest.php` |
| Cache Protection | `CacheHeadersTest.php` |
| Rate Limiting | `GuestFormRateLimitTest.php` |
| Outbound URL Protection | `OutboundUrlTest.php` |
| Password Policy | `PasswordPolicyTest.php` |
| Security Headers | `SecurityHeadersTest.php` |

Pengujian tersebut digunakan untuk memeriksa perilaku mekanisme keamanan sesuai dengan implementasi aplikasi.