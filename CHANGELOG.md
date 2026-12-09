# Changelog

Semua perubahan penting LanDesk dicatat di sini. Format mengikuti
[Keep a Changelog](https://keepachangelog.com/id-ID/1.1.0/), versi mengikuti
[Semantic Versioning](https://semver.org/lang/id/).

## [Belum dirilis]

## [1.3.1] - 2026-12-09

### Diperbaiki
- Kartu PC langsung "Offline" setelah password diisi, kalau PC itu ada di subnet lain (mis. operator
  di 192.168.200.x, PC di 192.168.100.x). Penyebabnya: pencarian hanya memakai broadcast ke subnet
  sendiri, dan PC yang ditambahkan lewat ID tersimpan tanpa alamat IP.
- Menambahkan PC lewat ID yang tidak ditemukan sekarang memberi pesan jelas, bukan menyimpan kartu
  kosong.
- Terhubung ke host versi lama lewat ID/IP tidak lagi membuat kartu ganda tanpa ID.

### Ditambahkan
- Pencarian lintas subnet: subnet PC yang sudah tersimpan otomatis ikut dicari, dan subnet lain
  bisa ditambahkan lewat tombol **Jaringan...** di Dashboard.

## [1.3.0] - 2026-11-23

### Ditambahkan
- Update otomatis dari GitHub Releases: cek 20 detik setelah start lalu tiap 6 jam, bar
  *Pasang & restart* / *Nanti*, paket update ±50 KB dengan verifikasi SHA-256, kembali otomatis ke
  versi bawaan kalau versi baru gagal start.
- Opsi `update_feed` untuk mirror update di server LAN.
- Rilis otomatis lewat GitHub Actions (zip & setup Windows, `.deb`, paket update).

## [1.2.0] dan sebelumnya

Versi sebelum repo ini dipublikasikan (dipasang manual, belum ada update otomatis):
- Dashboard ala aplikasi pemantau warnet: kartu semua PC dengan pratinjau layar live, status
  online/offline, ganti nama, filter, password bersama untuk PC baru.
- Satu aplikasi untuk client dan host (seperti RustDesk): ID 9 digit + password, pencarian
  otomatis di LAN, viewer di jendela sendiri.
- Transfer file (termasuk drag & drop), sinkron clipboard teks, pilih monitor, minta persetujuan
  koneksi masuk, mode hanya lihat, system tray, jalan otomatis saat login, satu instance per PC.
- Capture DXGI di Windows, tile JPEG yang hanya mengirim bagian layar yang berubah, flow control ACK.
- Installer Windows berbasis script yang lolos Smart App Control, dan paket `.deb`.

[Belum dirilis]: https://github.com/nurfatoni-beep/landesk/compare/v1.3.1...HEAD
[1.3.1]: https://github.com/nurfatoni-beep/landesk/releases/tag/v1.3.1
[1.3.0]: https://github.com/nurfatoni-beep/landesk/releases/tag/v1.3.0
