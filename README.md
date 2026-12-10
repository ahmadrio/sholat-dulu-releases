<p align="center"><img src="social-preview.png" width="100%" alt="Sholat Dulu: berhenti sejenak saat masuk waktu sholat"></p>

<h1 align="center">Sholat Dulu</h1>

<p align="center">App menu bar macOS yang mengajak berhenti kerja saat masuk waktu sholat.<br>
<a href="../../releases/latest"><b>⬇ Unduh versi terbaru</b></a></p>

Saat waktu sholat tiba, layar dikunci beberapa menit (default 5 menit) dengan latar hijau dan azan. Selama terkunci, keyboard, mouse, dan trackpad tidak berfungsi. Satu-satunya pengecualian adalah tombol volume, supaya azan bisa dikecilkan atau dibisukan.

Repo ini **hanya berisi rilis app**. Unduh versi terbaru di halaman [Releases](../../releases/latest).

## Fitur

- **Jadwal sholat offline** metode Kemenag RI.
  - Pilihan 11 kota di Indonesia, atau isi lintang dan bujur sendiri.
  - Koreksi −5…+5 menit per sholat, supaya bisa disamakan dengan jadwal masjid setempat.
- **Menu bar** menampilkan sholat berikutnya, misalnya `Ashar 14:51`.
- **Pengingat** beberapa menit sebelum azan.
- **Mode Meeting**: saat mikrofon atau kamera sedang dipakai, layar tidak dikunci; cukup muncul banner.
- **Tampilan bisa diatur**: latar warna, foto, atau siluet masjid (default: siluet masjid di atas hijau tua), plus logo sendiri.
- **Pembaruan dalam app** (mulai 0.2.0): app memeriksa versi baru sekali sehari, atau lewat menu bar → **Periksa pembaruan…**. Pembaruan hanya dipasang setelah kamu setujui, tidak pernah saat layar terkunci, dan hanya kalau tanda tangannya cocok dengan app yang terpasang.

## Pasang

1. Unduh `SholatDulu-x.y.z.zip` dari [Releases](../../releases/latest), lalu buka zip-nya.
2. Pindahkan **Sholat Dulu.app** ke folder **Applications**.
3. App belum dinotarisasi Apple, jadi macOS memblokirnya saat pertama kali dibuka. Pilih salah satu cara berikut:
   - **macOS 15 Sequoia atau lebih baru**: buka app sekali sampai muncul peringatan, lalu klik **Done**. Buka Pengaturan Sistem → Privasi & Keamanan, gulir ke bagian **Security**, klik **Open Anyway**, lalu masukkan kata sandi Mac atau Touch ID. Setelah itu buka app lagi dan pilih **Open Anyway**. Cara klik kanan → Open sudah tidak berlaku di versi ini.
   - **macOS 13 Ventura dan 14 Sonoma**: klik kanan app → **Open** → **Open**.
   - **Semua versi**: jalankan perintah ini di Terminal, lalu buka app seperti biasa.
     ```bash
     xattr -dr com.apple.quarantine "/Applications/Sholat Dulu.app"
     ```
   Langkah ini cukup sekali. Pembukaan berikutnya tidak diblokir lagi.
4. Ikuti layar sambutan yang muncul:
   - **Accessibility (wajib)**: Pengaturan Sistem → Privasi & Keamanan → Accessibility → nyalakan *Sholat Dulu*.
   - **Notifikasi**: pilih *Allow*.
   - **Jalankan saat login**: biarkan menyala.

Butuh macOS 13 Ventura atau lebih baru.

Pengguna versi 0.1.0: unduh dan pasang 0.2.0 secara manual sekali (timpa app lama di Applications). Pembaruan berikutnya bisa dipasang langsung dari app.

### Suara azan

Rekaman azan **tidak disertakan** karena hak cipta. Siapkan file MP3, M4A, atau WAV sendiri, lalu impor lewat **Pengaturan → Azan → Impor file…**. Setiap pilihan azan bisa punya file khusus Subuh. Kalau belum ada file azan, app memutar suara sistem.

## Penting dibaca

- Untuk mencoba, pakai menu **Tes layar kunci (10 detik)**.
- Tidak ada tombol atau kata sandi rahasia untuk keluar dari layar kunci.
- Input pasti kembali normal paling lambat 30 detik setelah durasi kunci habis. Durasi kunci maksimal 15 menit.
- Keadaan darurat: tahan tombol power untuk mematikan Mac.
- Menutup laptop tidak membatalkan kunci, tapi waktu selama tidur ikut mengurangi timer.

## Hapus

1. Keluar dari app lewat menu bar → **Keluar**.
2. Hapus `/Applications/Sholat Dulu.app` dan folder `~/Library/Application Support/SholatDulu`.
3. Hapus entri *Sholat Dulu* di Pengaturan Sistem → Accessibility dan Item Login.
