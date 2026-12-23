# Simulasi kunci pintu dengan ESP32

Pengguna memasukkan kata sandi melalui papan tombol 4×4. ESP32 memeriksa masukan, lalu menggerakkan motor servo untuk menyimulasikan kunci pintu. Statusnya terlihat pada LCD 16×2 I2C. Proyek ini dapat disimulasikan di Wokwi.

## Cara mencoba

1. Masukkan kata sandi awal simulasi `1234`. Setiap karakter ditampilkan sebagai `*` di LCD.
2. Jika salah mengetik, tekan `#` untuk menghapus masukan.
3. Tekan `*` untuk mengonfirmasi. Jika cocok, LCD menampilkan `Password Correct` dan status `LOCKED` atau `UNLOCKED`.
4. Jika muncul `Wrong Password`, masukkan kembali kata sandi.

## Sambungan komponen

Gunakan kabel penghubung untuk memasang servo, LCD, dan papan tombol membran pada ESP32 DevKit.

| Perangkat | Pin ESP32 |
|---|---|
| Servo PWM | GPIO 15 |
| LCD SDA | GPIO 21 |
| LCD SCL | GPIO 22 |
| Papan tombol R1 | GPIO 23 |
| Papan tombol R2 | GPIO 19 |
| Papan tombol R3 | GPIO 18 |
| Papan tombol R4 | GPIO 5 |
| Papan tombol C1 | GPIO 17 |
| Papan tombol C2 | GPIO 16 |
| Papan tombol C3 | GPIO 4 |
| Papan tombol C4 | GPIO 2 |

## Pustaka

Program menggunakan `ESP32Servo`, `LiquidCrystal I2C`, `Keypad`, dan `Password`.
