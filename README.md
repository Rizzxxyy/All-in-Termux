# 📱 All-in-One Termux Media Downloader

Sebuah *script* otomatis berbasis CLI (Command Line Interface) yang dirancang khusus untuk pengguna Android via **Termux**. *Script* ini mempermudah proses pengunduhan video maupun musik dari berbagai platform populer dunia dengan performa maksimal, kestabilan tinggi (anti-mogok), serta manajemen tata letak folder penyimpanan otomatis yang rapi.

## ✨ Fitur Utama

*   **🎬 Multi-Platform Video Downloader**
    Mendukung pengunduhan video dari **YouTube, TikTok, Instagram, Facebook, Twitter (X) secara mulus.

*   **🎵 Pemrosesan Musik Mutakhir (Audio Fixer)**
    *   Tidak menggunakan sistem *extract audio* instan bawaan *downloader* biasa yang sering membuat file rusak atau tidak bisa diputar.
    *   Menggunakan biner **FFmpeg** murni untuk melakukan *re-encode* paksa ke format **MP3 CBR 320kbps Standar Global**. Berkas musik dijamin 100% lancar diputar di pemutar musik Android apa pun (Poweramp, Musicolet, dll).

*   **📂 Auto-Organize Folder & Hybrid Batch Mode**
    *   **Manajemen Video:** Otomatis masuk ke folder terpisah sesuai nama platformnya (misal: `/Download/TikTok`, `/Download/Instagram`).
    *   **Kecerdasan Musik (Hibrida):** Musik satuan akan masuk ke folder khusus berdasarkan **Nama Album** aslinya. Jika Anda tidak sengaja memasukkan tautan *Playlist/Batch* ke menu tunggal, sistem otomatis mendeteksinya dan menarik seluruh isi lagu secara massal.

*   **🏷️ Smart Metadata & Dual-Query Web Lyrics**
    Otomatis menanamkan *Cover Art* (Sampul Album) berbentuk kotak simetris serta menyuntikkan lirik tersinkronisasi (`.lrc`/karaoke) langsung ke dalam file musik lewat database **LRCLib Web Engine** menggunakan kata kunci berlapis (`Artis + Judul` atau `Judul Murni`).

*   **🛡️ Robust & Fault-Tolerant Loop (Anti-Mogok)**
    Saat mengunduh ratusan file dari sebuah playlist besar, jika ada satu lagu yang gagal atau dihapus oleh pemilik aslinya, program akan otomatis melewatinya dan **tetap melanjutkan antrean** berikutnya tanpa *crash* atau berhenti mendadak.

## 🚀 Cara Instalasi Otomatis (1-Click Install)

Instalasi sangat mudah! Anda tidak perlu mengetik perintah satu per satu secara manual. Cukup salin (*copy*) seluruh baris perintah di bawah ini, tempel (*paste*) langsung ke dalam Termux, lalu tekan **Enter**:

```bash
apt update && apt upgrade -y && apt install curl python ffmpeg nodejs -y && pip install --upgrade pip yt-dlp mutagen Pillow && curl -L -o $PREFIX/bin/download [https://raw.githubusercontent.com/Farisxx7/ALL-IN-ONE-TERMUX-DOWNLOADER/main/download](https://raw.githubusercontent.com/Farisxx7/ALL-IN-ONE-TERMUX-DOWNLOADER/main/download) && chmod +x $PREFIX/bin/download

```
*Catatan: Pastikan Anda sudah menjalankan perintah termux-setup-storage sebelumnya untuk mengizinkan akses penyimpanan.*
## 🔥 Cara Menggunakan
Setelah instalasi otomatis di atas selesai berjalan, Anda bisa langsung menggunakan *tool* ini dari direktori mana pun tanpa perlu masuk ke folder tertentu. Cukup ketik perintah pemanggil global ini:
```bash
download

```
### Antarmuka Program:
```text
=============================================
  📱 ALL-IN-ONE TERMUX DOWNLOADER 📱
=============================================
[1] 🎬 Unduh Video
[2] 🎵 Unduh Musik Single Track
[3] 🎧 Unduh Musik Batch
[0] 🚪 Keluar
=============================================
Pilih menu (0-3): 

```
## 💡 Tips Penggunaan Playlist massal
 * **Mendownload Mix/Playlist Algoritma YouTube Music:** YouTube memblokir akses bot langsung ke sampul depan halaman Mix otomatis dinamis (list=RD...). Agar tetap bisa diunduh massal oleh program, **putar lagu pertama dari Mix tersebut**, klik tombol **Bagikan/Share** dari dalam layar pemutar lagu aplikasi YouTube Music Anda, lalu tempel tautan pemutar tersebut ke menu musik program.
## 📜 Lisensi
Proyek ini bersifat *Open Source* di bawah lisensi MIT License. Anda bebas membagikan, memodifikasi, atau menggunakannya untuk kebutuhan pribadi maupun komunitas.
