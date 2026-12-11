# Penghitung Mood

Aplikasi web yang menghitung suasana hati orang satu per satu lewat kamera. Tiap orang berdiri di depan kamera beberapa detik, ekspresi wajahnya dibaca, lalu ia dihitung sebagai **Senang**, **Antusias**, **Cemas**, atau **Netral**.

Semuanya berjalan di browser. Tidak ada server, tidak ada instalasi, dan gambar kamera tidak dikirim ke mana pun.

**Coba langsung:** <https://umarmaajid.github.io/deteksi-mood/>

## Cara memakai

1. Buka tautan di atas di Chrome atau Edge, lalu izinkan akses kamera.
2. Tunggu sampai muncul "Silakan berdiri di depan kamera".
3. Satu orang berdiri di depan kamera dan menunjukkan perasaannya. Setelah sekitar 2,5 detik ia terhitung, ditandai kilatan di bingkai kamera dan suara.
4. Orang berikutnya maju. Pergantian orang dikenali otomatis.
5. Setelah jumlah orang mencapai target ronde (bawaan 50), ringkasan tampil dan ronde baru dimulai sendiri.

Saat pertama dibuka, aplikasi mengunduh model dari internet. Kamera sudah bisa dipakai setelah model utama selesai; model pencegah hitung ganda (sekitar 6 MB) menyusul di latar belakang.

## Fitur

- **Empat mood**, dengan Netral untuk wajah tanpa ekspresi yang jelas.
- **Dua mode penghitungan**: satu per satu (bawaan), atau kelompok, yang membaca sampai 8 orang sekaligus.
- **Pencegahan hitung ganda**: orang yang sudah dihitung di ronde yang sama ditandai "Sudah terhitung" dan tidak ditambah lagi.
- **Petunjuk di layar**: "Mendekatlah ke kamera" bila wajah terlalu jauh, "Satu orang saja" bila ada lebih dari satu wajah dekat.
- **Riwayat ronde** yang bisa diunduh sebagai CSV.
- **Keluaran suara**: nada per mood dan ucapan bahasa Indonesia, bisa dimatikan.
- **Pilihan resolusi kamera**: 640×480, 1280×720, atau 1920×1080.
- **Layar penuh** untuk layar pajangan, dan layar dijaga tetap menyala selama kamera aktif.
- **Hitungan tidak hilang** saat halaman dimuat ulang.

## Mode kelompok

Pilih "Mode: kelompok" di menu di bawah kamera bila beberapa orang ingin dihitung bersamaan.

- Semua wajah yang cukup dekat dibaca sekaligus, paling banyak 8. Tiap orang punya kotak, label mood, dan garis progresnya sendiri.
- Setelah terhitung, kotaknya menjadi putih dengan tanda ✓. Bila semua sudah terhitung, layar menampilkan "Silakan kelompok berikutnya".
- Orang boleh berdiri lebih jauh daripada di mode satu per satu, tetapi tiap wajah tetap harus terlihat jelas dan tidak saling menutupi.
- Mode ini lebih berat bagi perangkat karena gambar diperiksa lebih teliti. Bila fps di badge turun jauh, pakai resolusi lebih rendah atau kembali ke mode satu per satu.
- Tombol "Orang berikutnya" berubah menjadi "Baca ulang semua": semua orang yang terlihat dibaca lagi, termasuk yang sudah terhitung.

## Tombol dan pintasan

| Tombol | Pintasan | Guna |
| --- | --- | --- |
| Mulai / Hentikan kamera | | Menyalakan atau mematikan kamera. Hitungan tetap tersimpan. |
| Ganti kamera | | Pindah kamera depan/belakang (HP) atau ke kamera berikutnya (komputer). Hanya muncul bila ada lebih dari satu kamera. |
| Orang berikutnya | `N` | Memaksa hitung orang yang sedang di depan kamera, melewati pengecekan "sudah terhitung". Di mode kelompok menjadi "Baca ulang semua". |
| Batalkan terakhir | `Z` | Mengurangi hitungan terakhir. |
| Akhiri ronde | | Menyimpan ronde ke riwayat sebelum target tercapai. |
| Reset | | Mengosongkan ronde berjalan tanpa menyimpannya. |
| Layar penuh | `F` | Menyembunyikan judul dan catatan kaki. |
| Unduh CSV | | Mengunduh riwayat ronde (`riwayat-mood.csv`). |

Target ronde bisa diubah langsung di panel, di sebelah jumlah orang.

## Privasi

- Gambar dan video kamera diproses di perangkat dan tidak disimpan maupun dikirim.
- Yang disimpan di browser (`localStorage`) hanya angka: hitungan ronde berjalan, riwayat ronde, dan pilihan pengaturan.
- Untuk mencegah hitung ganda, ciri wajah tiap orang dipakai sementara di memori. Ciri itu dibuang saat ronde selesai atau halaman ditutup, dan tidak pernah disimpan.
- Library dan model diunduh dari jsDelivr. Bila ucapan memakai suara daring (misalnya "Google Bahasa Indonesia"), teks yang diucapkan dikirim ke penyedia suara tersebut.

## Batasan

- **Hasilnya perkiraan.** Yang dibaca adalah ekspresi wajah sesaat, bukan emosi atau kondisi seseorang yang sebenarnya.
- **Empat mood bukan keluaran model.** Model menghasilkan tujuh ekspresi; penggabungannya menjadi empat mood memakai rumus sederhana di kode yang tidak dilatih atau divalidasi dengan data.
- **Cemas jarang muncul**, karena model sulit menangkap ekspresi takut atau sedih yang tidak dibuat-buat.
- **Pencegahan hitung ganda tidak sempurna.** Orang yang sama bisa terhitung lagi, dan setelah halaman dimuat ulang orang yang sudah dihitung tidak lagi dikenali. Gunakan "Batalkan terakhir" untuk mengoreksi.
- **Butuh internet** saat pertama dibuka, dan butuh HTTPS atau `localhost` agar kamera diizinkan browser.
- **Ucapan bergantung pada perangkat.** Tanpa suara bahasa Indonesia yang terpasang, ucapan memakai suara daring yang mulai 0,3–1 detik lebih lambat. Suara juga baru keluar setelah halaman diklik atau ditekan tombolnya sekali.

## Menjalankan di komputer sendiri

Kamera tidak diizinkan pada berkas yang dibuka langsung dari folder di sebagian browser, jadi jalankan lewat server lokal:

```bash
git clone https://github.com/umarmaajid/deteksi-mood.git
cd deteksi-mood
python -m http.server 8000
```

Lalu buka <http://localhost:8000/> di browser.

## Isi repositori

| Berkas | Isi |
| --- | --- |
| `deteksi-mood.html` | Seluruh aplikasi: tampilan, kerangka, dan logika dalam satu berkas. |
| `index.html` | Pengalih ke `deteksi-mood.html`, supaya alamat situs cukup sampai nama repo. |

Kode di `deteksi-mood.html` dibagi menjadi bagian bernomor (`[CSS 1]`–`[CSS 10]`, `[HTML 1]`–`[HTML 4]`, `[JS 0]`–`[JS 12]`) dengan daftar isi di awal berkas.

## Menyetel perilaku

Semua angka penyetel ada di bagian `[JS 1]` pada `deteksi-mood.html`. Yang paling sering perlu diubah:

| Nama | Bawaan | Arti |
| --- | --- | --- |
| `HOLD_MS` | 2500 | Lama satu orang dibaca sebelum dihitung (milidetik). |
| `MIN_CLEAR` | 0.25 | Nilai minimum agar Senang, Antusias, atau Cemas dianggap jelas. Turunkan bila terlalu sering Netral. |
| `NEUTRAL_HOLD_MS` | 5000 | Lama menunggu ekspresi muncul sebelum dihitung Netral. |
| `MIN_FACE` | 0.15 | Ukuran wajah terkecil yang dibaca, sebagai bagian dari tinggi gambar. |
| `SUMMARY_S` | 15 | Lama ringkasan ronde tampil (detik). |
| `SAME_T` / `DIFF_T` | 0.55 / 0.6 | Ambang kemiripan wajah untuk "orang yang sama" dan "orang sudah berganti". |
| `GROUP_MAX` | 8 | Paling banyak orang yang dibaca bersamaan di mode kelompok. |
| `GROUP_MIN_FACE` | 0.09 | Ukuran wajah terkecil yang dibaca di mode kelompok. |

Rumus yang mengubah tujuh ekspresi model menjadi empat mood ada di fungsi `moodScores`.

## Teknologi

- [face-api.js](https://github.com/vladmandic/face-api) versi 1.7.15 (`@vladmandic/face-api`), berbasis TensorFlow.js, dimuat dari jsDelivr dengan pemeriksaan integritas (SRI).
- Model yang dipakai: TinyFaceDetector (posisi wajah), FaceExpressionNet (ekspresi), FaceLandmark68TinyNet dan FaceRecognitionNet (ciri wajah untuk pencegahan hitung ganda). Semuanya model siap pakai dari face-api.js; proyek ini tidak melatih model sendiri.
- Web Audio API untuk nada, Web Speech API untuk ucapan.
- HTML, CSS, dan JavaScript murni tanpa proses build.
