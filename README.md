# 2048 — Game Angka

Main 2048 di browser: gabungkan angka yang sama sampai mencapai 2048.
Gratis, tanpa instalasi, tanpa server.

**Demo:** https://damarff.github.io/game-2048/

![Tampilan permainan 2048](screenshot.png)

## Cara main

Geser papan ke satu arah — semua angka bergerak ke arah itu. Dua angka yang
sama akan bergabung jadi satu dan menambah skor. Kalau papan penuh dan tidak
ada lagi yang bisa digabung, permainan selesai. Menang saat mencapai 2048 —
habis itu boleh lanjut main buat ngejar skor setinggi mungkin.

- **Keyboard:** tombol panah atau `W` `A` `S` `D`
- **HP:** geser layar, atau pakai tombol panah di bawah papan

## Fitur

- **Skor & skor terbaik** — skor terbaik tersimpan di browser.
- **Urungkan** — batalkan satu langkah terakhir.
- **Lanjut otomatis** — tutup tab lalu buka lagi, permainanmu tetap di sana.
- **Menang & kalah** — overlay saat mencapai 2048 dan saat tidak ada lagi
  langkah, dengan opsi main lagi.
- **Animasi** — tile bergeser, bergabung, dan muncul dengan animasi halus.
- **Responsif** — nyaman dimainkan di HP maupun laptop.

## Teknologi

Satu file `index.html` (HTML + CSS + JavaScript murni), tanpa build step dan
tanpa dependensi. Font Poppins self-hosted (`assets/fonts/`, lisensi OFL).
Desain monokrom hitam-putih, senada dengan Kalkulator KPR. Logika permainan
terpisah dari tampilan sehingga bisa dites sendiri — 30 kasus logika (gabung,
menang, kalah, urungkan) dites otomatis.

## File

- `index.html` — seluruh permainan (satu file).
- `screenshot.png` — tangkapan layar tampilan permainan.
