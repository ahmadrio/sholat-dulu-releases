<p align="center"><img src="social-preview.png" width="100%" alt="Sholat Dulu: menu bar menghitung mundur ke Ashar, lalu layar Mac terkunci hijau dengan timer saat waktu sholat masuk"></p>

<h1 align="center">Sholat Dulu</h1>

<p align="center">App menu bar macOS yang mengajak berhenti kerja saat masuk waktu sholat.<br>
<a href="../../releases/latest"><b>⬇ Unduh versi terbaru</b></a> (macOS 26 atau lebih baru)<br>
macOS 13–25: <a href="https://github.com/ahmadrio/sholat-dulu-releases/releases/tag/v0.5.1">unduh versi 0.5.1</a></p>

Saat waktu sholat tiba, layar dikunci beberapa menit (default 5 menit) dengan latar hijau dan azan. Selama terkunci, keyboard, mouse, dan trackpad tidak berfungsi. Satu-satunya pengecualian adalah tombol volume, supaya azan bisa dikecilkan atau dibisukan.

Repo ini **hanya berisi rilis app**. Unduh versi terbaru di halaman [Releases](../../releases/latest).

> **Mulai 0.6.0, Sholat Dulu butuh macOS 26 atau lebih baru.** Di macOS 13–25, tetap pakai [0.5.1](https://github.com/ahmadrio/sholat-dulu-releases/releases/tag/v0.5.1) dan jangan memasang pembaruan ke 0.6.0, karena app-nya tidak akan bisa dibuka.

## Fitur

- **Jadwal sholat offline** metode Kemenag RI.
  - **Lokasi otomatis** (mulai 0.5.0): jadwal mengikuti kota tempat kamu berada, dengan tombol **Deteksi ulang** di Pengaturan → Jadwal.
  - Atau pilih sendiri: cari nama tempat, pilih dari 11 kota di Indonesia, atau isi lintang dan bujur.
  - Privasi: app hanya menyimpan perkiraan lokasi (sekitar 1 km). Perkiraan itu dan teks pencarian dikirim ke layanan peta Apple untuk mengambil nama tempat. Kalau tidak mau, pilih kota dari daftar.
  - Koreksi −5…+5 menit per sholat, supaya bisa disamakan dengan jadwal masjid setempat.
- **Menu bar** menampilkan ikon Ka'bah (mulai 0.6.1) dan sholat berikutnya, misalnya `Ashar 14:51`. Gaya bisa dipilih: lengkap (`Ashar 14:51 · 1j 23m`), ringkas, hitung mundur (`Ashar 1j 23m`), atau ikon saja. Arahkan kursor ke ikon untuk info lengkap. Selama Mode Meeting, tulisannya menjadi `Meeting`.
  - Ikonnya tersembunyi? Buka Sholat Dulu lagi dari Spotlight, dan Pengaturan langsung tampil (mulai 0.6.1).
  - Klik ikonnya untuk membuka **panel kaca** (mulai 0.6.0): sholat berikutnya, sisa waktu, jadwal hari ini, dan Mode Meeting sekali klik.
- **Pengingat** beberapa menit sebelum azan.
- **3 azan bawaan** berlisensi bebas yang langsung siap (mulai 0.3.0), plus **Azan sendiri** untuk file pilihanmu.
- **Mode Meeting**: saat ada app yang merekam dari mikrofon (misalnya Zoom atau Meet) atau kamera menyala, layar tidak dikunci; cukup muncul banner yang menyebut app-nya. Mendengarkan musik lewat AirPods/headset tidak dihitung, dan app tertentu (misalnya Discord) bisa dikecualikan di Pengaturan → Meeting (mulai 0.4.1).
- **Semua media berhenti saat azan** (mulai 0.5.0): YouTube, musik, dan video dijeda dari app apa pun, lalu tidak diputar lagi otomatis setelah layar terbuka.
  - Kalau beberapa app memutar media bersamaan, yang tidak terjeda bisa dibisukan sampai layar terbuka. Aktifkan sekali di Pengaturan → Izin → **Perekaman Audio Sistem**. Tidak ada suara yang direkam atau disimpan.
  - Izin Musik dan Spotify di Pengaturan → Azan memastikan keduanya ikut dijeda.
- **Tampilan bisa diatur**: latar warna, foto, atau siluet masjid (default: siluet masjid di atas hijau Islami), plus logo sendiri. Pratinjaunya tetap terlihat selama kamu mengatur.
- **Pembaruan dalam app** (mulai 0.2.0): app memeriksa versi baru sekali sehari, atau lewat menu bar → **Periksa pembaruan…**. Pembaruan hanya dipasang setelah kamu setujui, tidak pernah saat layar terkunci, dan hanya kalau tanda tangannya cocok dengan app yang terpasang.
  - Mulai 0.3.1, versi baru diumumkan lewat **banner kecil dengan tombol *Pasang…*** di pojok kanan atas, ditambah notifikasi yang bisa diklik. Pengingat diulang setiap hari sampai dipasang, dan tidak muncul saat meeting atau layar terkunci.
- **Pintasan standar & VoiceOver** (mulai 0.3.1): ⌘C, ⌘V, ⌘Z di kolom isian, ⌘W untuk menutup dan ⌘, untuk membuka Pengaturan. Slider, pilihan azan, panel menu bar, banner, dan layar kunci dibacakan VoiceOver.

## Pasang

Butuh **macOS 26 atau lebih baru**. Untuk macOS 13–25, unduh [0.5.1](https://github.com/ahmadrio/sholat-dulu-releases/releases/tag/v0.5.1).

1. Unduh `SholatDulu-x.y.z.zip` dari [Releases](../../releases/latest), lalu buka zip-nya.
2. Pindahkan **Sholat Dulu.app** ke folder **Applications**.
3. App belum dinotarisasi Apple, jadi macOS memblokirnya saat pertama kali dibuka. Pilih salah satu cara berikut:
   - **macOS 15 atau lebih baru**: buka app sekali sampai muncul peringatan, lalu klik **Done**. Buka Pengaturan Sistem → Privasi & Keamanan, gulir ke bagian **Security**, klik **Open Anyway**, lalu masukkan kata sandi Mac atau Touch ID. Setelah itu buka app lagi dan pilih **Open Anyway**. Cara klik kanan → Open sudah tidak berlaku di versi ini.
   - **macOS 13 dan 14** (versi 0.5.1): klik kanan app → **Open** → **Open**.
   - **Semua versi**: jalankan perintah ini di Terminal, lalu buka app seperti biasa.
     ```bash
     xattr -dr com.apple.quarantine "/Applications/Sholat Dulu.app"
     ```
   Langkah ini cukup sekali. Pembukaan berikutnya tidak diblokir lagi.
4. Ikuti layar sambutan yang muncul:
   - **Accessibility (wajib)**: Pengaturan Sistem → Privasi & Keamanan → Accessibility → nyalakan *Sholat Dulu*.
   - **Notifikasi**: pilih *Allow*.
   - **Lokasi (opsional)**: klik **Izinkan lokasi…** supaya jadwal mengikuti kotamu, atau pilih kota sendiri di Pengaturan → Jadwal.
   - **Jalankan saat login**: biarkan menyala.

### Memperbarui

- **macOS 13–25**: berhenti di 0.5.1. Jangan memasang 0.6.0 atau yang lebih baru.
- **Versi 0.2.0 atau lebih baru, di macOS 26 ke atas**: menu bar → **Pasang pembaruan** (atau **Periksa pembaruan…** kalau belum muncul). Pengaturan, file azan, dan izin tetap.
- **Versi 0.1.0**: unduh dan pasang versi terbaru secara manual sekali (timpa app lama di Applications). Pembaruan berikutnya bisa dipasang langsung dari app.

> **Pengguna 0.3.0 disarankan segera memperbarui ke 0.3.1.** Di 0.3.0, menekan Caps Lock saat layar terkunci bisa membuat app tertutup sendiri di macOS terbaru, sehingga kunci selesai lebih awal dan app hilang dari menu bar.

### Suara azan

App sudah membawa **3 azan bawaan** berlisensi bebas yang langsung bisa dipakai: **Azan Masjid Nabawi** (default), **Azan Indah**, dan **Azan Andrewler**. Pilih di **Pengaturan → Azan**, lalu tekan *Putar contoh* untuk mendengarkan.

Mau azan lain? Pakai **Azan sendiri**: impor file MP3, M4A, atau WAV (bisa juga file khusus Subuh). File yang diimpor bisa dihapus lagi kapan saja. Rekaman azan populer seperti Makkah atau Mishary Alafasy punya hak cipta, jadi tidak disertakan; unduh sendiri dari sumber yang kamu percaya untuk pemakaian pribadi.

### Azan berlisensi bebas yang bisa diunduh sendiri

Rekaman di bawah ini boleh dipakai bebas sesuai lisensinya. Klik **MP3** untuk mengunduh langsung, lalu impor lewat **Pengaturan → Azan → Azan sendiri → Impor file…**.

| Azan | Durasi | Lisensi | Unduh |
|---|---|---|---|
| Masjid Nabawi, rekaman lapangan oleh ejaz215 *(bawaan)* | 3:07 | CC BY 3.0 | [halaman](https://commons.wikimedia.org/wiki/File:33937_ejaz215_call-to-prayer-from-the-prophet-s-mo.ogg) · [MP3](https://upload.wikimedia.org/wikipedia/commons/transcoded/7/7c/33937_ejaz215_call-to-prayer-from-the-prophet-s-mo.ogg/33937_ejaz215_call-to-prayer-from-the-prophet-s-mo.ogg.mp3) |
| *Beautiful adhan* oleh Adam-synagda *(bawaan "Azan Indah")* | 2:34 | CC0 | [halaman](https://commons.wikimedia.org/wiki/File:Beautiful_adhan.ogg) · [MP3](https://upload.wikimedia.org/wikipedia/commons/transcoded/b/b0/Beautiful_adhan.ogg/Beautiful_adhan.ogg.mp3) |
| *Azan* oleh Andrewler *(bawaan)* | 3:03 | CC BY-SA 4.0 | [halaman](https://commons.wikimedia.org/wiki/File:Azan.ogg) · [MP3](https://upload.wikimedia.org/wikipedia/commons/transcoded/8/86/Azan.ogg/Azan.ogg.mp3) |
| *Adhan* oleh Aishatu98 | 0:42 | CC0 | [halaman](https://commons.wikimedia.org/wiki/File:Adhan.ogg) · [MP3](https://upload.wikimedia.org/wikipedia/commons/transcoded/e/e7/Adhan.ogg/Adhan.ogg.mp3) |
| *Call to prayer* oleh Isaacayodele32 | 1:05 | CC BY-SA 4.0 | [halaman](https://commons.wikimedia.org/wiki/File:Call_to_prayer.ogg) · [MP3](https://upload.wikimedia.org/wikipedia/commons/transcoded/6/68/Call_to_prayer.ogg/Call_to_prayer.ogg.mp3) |
| Masjid Hassan II, Casablanca — rekaman lapangan oleh Fraguando (ada suara sekitar) | 2:56 | CC BY-SA 4.0 | [halaman](https://commons.wikimedia.org/wiki/File:Llamada_a_oraci%C3%B3n_Mezquita_Hassan_II.wav) · [MP3](https://upload.wikimedia.org/wikipedia/commons/transcoded/9/9c/Llamada_a_oraci%C3%B3n_Mezquita_Hassan_II.wav/Llamada_a_oraci%C3%B3n_Mezquita_Hassan_II.wav.mp3) |

Cari lebih banyak di [Wikimedia Commons: kategori Adhan](https://commons.wikimedia.org/wiki/Category:Adhan) atau di [Freesound](https://freesound.org/search/?q=adhan) (cek lisensi tiap file; pilih CC0 atau CC BY).

### Sumber lain (tanpa lisensi jelas)

- [IslamDownload: Download Adzan Terbaik (HQ)](https://islamdownload.net/125577-download-adzan-terbaik-hq.html): 32 MP3 dari berbagai negara dan muazin (Makkah, Madinah, Mesir, Mishary Alafasy, dan lain-lain).

Rekaman di sumber ini **tidak berlisensi bebas**: situsnya tidak mencantumkan lisensi maupun sumber asli, dan sebagian besar rekaman muazin terkenal punya hak cipta. Pakai hanya untuk pemakaian pribadi (impor ke **Azan sendiri**), jangan dibagikan ulang.

Catatan:
- Lisensi dan status "karya sendiri" berasal dari keterangan pengunggahnya di Wikimedia Commons. Kualitas rekaman bervariasi; dengarkan dulu sebelum dipakai.
- Untuk pemakaian pribadi di app, cukup impor. Kalau membagikan ulang rekamannya, cantumkan nama pembuat dan lisensinya (CC BY / CC BY-SA). Kredit rekaman bawaan ada di app: **Pengaturan → Azan → Kredit & lisensi rekaman bawaan…**.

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
