# PalmoRead – Prototipe Demo

Media pembelajaran inklusif untuk siswa rungu-netra: kartu cetak dipindai, diubah menjadi pola getar pada sarung tangan 5 motor, lalu dilanjutkan kuis A/B dan rekap nilai.

**Tim (Kelompok 6):** Muhammad Farhan Alafif, Aqila Ruqayyah, Suci Wiranda
**Pembimbing:** Dr. Ir. Irvanizam, S.Si., M.Sc., IPM., ASEAN Eng.
**Universitas Syiah Kuala**

> **Status:** prototipe simulasi. Sarung tangan, BLE, dan pemindaian OpenCV disimulasikan di halaman web. Basis data SQLite baru berupa rancangan (ERD di laporan), belum berjalan.

## Menjalankan prototipe

Prototipe berupa **satu berkas**: `palmoread-demo.html`. Tidak perlu instalasi, akun, atau internet.

### Langkah

1. Unduh `palmoread-demo.html` dan simpan di satu folder (bersama README ini).
2. Klik dua kali berkasnya, atau klik kanan, **Open with**, lalu pilih **Chrome** atau **Edge**.
3. Halaman tampil seperti layar ponsel di tengah browser. Untuk rekaman, kecilkan jendela hingga lebar ±400 px, atau tekan **F12**, lalu **Ctrl+Shift+M** (mode perangkat) dan pilih ukuran ponsel.
4. Klik sekali di halaman agar suara getar aktif.

### Membagikan ke anggota tim

- Kirim berkas `palmoread-demo.html` lewat Google Drive, WhatsApp, atau Telegram. Isinya sudah lengkap.
- Di ponsel: buka lewat file manager, pilih **Buka dengan Chrome**. Jangan lewat pratinjau bawaan aplikasi chat.

### Opsional: server lokal

Jika browser memblokir berkas lokal, jalankan di folder berkas (perlu Python):

```
python -m http.server 8000
```

Lalu buka `http://localhost:8000/palmoread-demo.html`.

### Masalah umum

| Masalah | Solusi |
|---|---|
| Tidak ada suara | Klik halaman sekali, cek tombol 🔊 di header, cek volume perangkat |
| Tampilan kosong atau tidak bisa diklik | Buka dengan browser, bukan pratinjau editor atau aplikasi chat |
| Huruf terlihat berbeda | Font diunduh dari internet. Saat offline tetap jalan memakai font bawaan |
| Data rekap sisa latihan | Halaman Rekap, lalu **Reset data demo**, atau muat ulang halaman |

| Menu | Fungsi |
|---|---|
| Beranda | Hubungkan sarung tangan (simulasi), menu utama, Mode Demo, target rancangan |
| Belajar | Pilih kategori (Alfabet / Angka / Hijaiyah), pilih kartu, pindai, getaran tampil di sarung tangan virtual |
| Kuis | 5 atau 10 soal. Siswa menjawab dengan tombol A/B di sarung tangan (klik, atau tekan **A** / **B**) |
| Rekap | Akurasi, rerata waktu respons, riwayat sesi. Tombol **Reset data demo** |
| Pengaturan | Slider kalibrasi intensitas getar dan tombol Uji getar |

**Mode Demo:** tombol ▶ di Beranda menjalankan alur otomatis (hubungkan, pindai A, pindai ب, kuis 5 soal dengan 1 jawaban salah, rekap). Durasi sekitar 1 menit. Tekan lagi untuk menghentikan.

## Script demo (±2:30)

Tempo santai, satu pembicara.

### 1. Pembuka dan masalah (0:00-0:20)
**Layar:** Beranda aplikasi (belum diklik).

> "Assalamualaikum. Kami Kelompok 6 dari Universitas Syiah Kuala: Farhan, Aqila, dan Suci. Kami mempersembahkan PalmoRead, media belajar inklusif untuk siswa rungu-netra. Anak rungu-netra tidak bisa belajar lewat gambar maupun suara. Selama ini mereka bergantung pada Braille cetak yang tebal, sulit diperbarui, dan sulit dipakai untuk berganti cepat antara huruf Latin, angka, dan Hijaiyah."

### 2. Solusi (0:20-0:40)
**Layar:** diagram arsitektur (Gambar 2 laporan), atau tetap di Beranda.

> "PalmoRead mengubah kartu cetak biasa menjadi getaran. Guru memindai kartu dengan kamera. Aplikasi mengenali karakternya dengan OpenCV, lalu mengirim pola getar lewat Bluetooth Low Energy ke sarung tangan dengan lima motor getar di ujung jari. Siswa menjawab kuis dengan dua tombol fisik di telapak tangan. Semua berjalan luring."

### 3. Demo (0:40-1:35)
**Layar:** tekan **▶ Mode Demo**. Kolom waktu dihitung sejak tombol ditekan.

| Waktu | Yang tampil | Narasi |
|---|---|---|
| 0:00 | Beranda, lalu status terhubung | "Prototipe ini adalah simulasi, karena sarung tangan fisiknya masih kami kembangkan. Pertama, guru menghubungkan sarung tangan lewat BLE." |
| 0:05 | Modul Belajar, kategori Alfabet, kartu A | "Guru memilih kategori: Alfabet, Angka, atau Hijaiyah. Kita mulai dari huruf A." |
| 0:08 | Pemindaian, tahap pipeline | "Kartu dipindai. Gambar diproses lewat grayscale, threshold, kontur, lalu klasifikasi." |
| 0:12 | Sarung tangan bergetar | "Hasilnya diterjemahkan menjadi kode 5 bit. Pada huruf A, motor di ibu jari yang bergetar. Setiap karakter punya pola jari yang berbeda." |
| 0:17 | Pindai ب (Hijaiyah) | "Cara yang sama berlaku untuk huruf Hijaiyah, misalnya Ba. Guru tidak perlu mencetak ulang lembar Braille." |
| 0:26 | Kuis dimulai | "Sekarang mode kuis. Siswa merasakan getaran, lalu memilih huruf dengan tombol A atau B di sarung tangan." |
| 0:30-0:42 | Soal 1-3, jawaban masuk | "Layar guru menampilkan soal, timer, dan jawaban yang terbaca. Jika benar, sarung tangan memberi getaran cepat sebagai selebrasi." |
| 0:42 | Soal 3 (salah) | "Jika salah, getarannya pelan dan lembut sebagai koreksi. Aplikasi juga menunjukkan jawaban yang benar kepada guru." |
| 0:55 | Soal 5 selesai | "Setiap jawaban dan waktu responsnya tercatat otomatis." |

Kalau Mode Demo terlalu cepat atau lambat dari narasi, jalankan alurnya manual. Urutannya sama.

### 4. Rekap (1:35-2:00)
**Layar:** halaman Rekap (muncul otomatis di akhir Mode Demo).

> "Di halaman rekap, guru melihat perkembangan siswa: persentase akurasi, rata-rata waktu respons, dan riwayat sesi. Dari sini guru tahu karakter mana yang masih sulit bagi siswa, lalu bisa menyusun latihan yang lebih tepat. Pada rancangan sistem, data ini disimpan di basis data SQLite lokal."

### 5. Status dan penutup (2:00-2:30)
**Layar:** panel "Target rancangan" di Beranda.

> "Target rancangan kami: akurasi pemindaian di atas 90 persen, latensi BLE di bawah 300 milidetik, dan baterai aktif minimal 4 jam. Angka ini target desain, dan akan kami ukur setelah perangkat selesai dibangun. Langkah berikutnya: merakit sarung tangan, menguji bersama guru SLB, dan menambah kalibrasi getar per siswa. PalmoRead kami buat agar literasi dasar bisa diakses semua anak. Terima kasih."

## Catatan penting

- **Jangan** menyebut "sudah diuji di SLB", "akurasi 93,3%", atau "latensi 118 ms terukur". Angka 118 ms di prototipe berlabel simulasi. Gunakan kata "target rancangan".
- Kata "rancangan" untuk SQLite disengaja: belum berjalan di prototipe.
- Data awal di Rekap (Syifa, akurasi 90%, rerata 1,8 dtk) adalah contoh dari rancangan (Gambar 10 laporan).

## Checklist sebelum merekam

- [ ] Latihan sekali penuh (narasi muat dalam 2:30)
- [ ] Muat ulang halaman, lalu klik **Reset data demo** di Rekap
- [ ] Tombol suara 🔊 menyala (matikan jika bentrok dengan narasi)
- [ ] Jendela browser selebar ponsel, rekam layar
- [ ] Mode terang atau gelap dipilih satu dan konsisten selama rekaman
