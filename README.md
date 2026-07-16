# Quick Count Pemilu Presiden 2019

Quick Count Pemilu Presiden 2019 merupakan proyek akademik untuk mengolah, menganalisis, dan menyajikan data hasil Pemilu Presiden dan Wakil Presiden Republik Indonesia tahun 2019 di Provinsi Kalimantan Tengah.

Data menampilkan perolehan suara untuk dua pasangan calon:

1. Joko Widodo–Ma'ruf Amin
2. Prabowo Subianto–Sandiaga Uno

Informasi hasil suara dapat ditelusuri secara bertingkat berdasarkan wilayah:

```text
Kabupaten/Kota → Kecamatan → Kelurahan
```

## Latar Belakang

Data hasil pemilu memiliki cakupan wilayah dan jumlah observasi yang besar sehingga sulit dipahami apabila hanya disajikan sebagai data mentah. Proyek ini dibuat untuk menerapkan pengolahan data dan metode sampling dalam analisis statistika, sekaligus menyajikan hasilnya dalam dashboard yang lebih mudah dibaca.

Secara umum, proyek ini mencakup pengolahan data wilayah, simulasi data tingkat TPS, pengambilan sampel, pengukuran galat estimasi, dan penyajian hasil suara.

## Tujuan Proyek

- Mengolah data Pemilu Presiden 2019 di Provinsi Kalimantan Tengah.
- Menyusun data berdasarkan tingkatan administratif wilayah.
- Menerapkan random sampling dan cluster random sampling untuk mengestimasi proporsi suara.
- Membandingkan hasil estimasi sampel dengan keseluruhan data.
- Mengukur galat yang dihasilkan pada berbagai ukuran sampel.
- Menyajikan hasil perolehan suara dalam bentuk yang lebih mudah dipahami.

## Fitur Utama

- Menampilkan hasil suara berdasarkan kabupaten/kota, kecamatan, dan kelurahan.
- Filter wilayah secara bertingkat.
- Tabel perbandingan perolehan suara kedua pasangan calon.
- Pie chart untuk menampilkan komposisi suara.
- Bar chart untuk membandingkan perolehan suara antarwilayah.
- Tombol reset untuk mengembalikan filter ke kondisi awal.

## Dataset dan Cakupan Wilayah

Dataset proyek mencakup wilayah administratif Provinsi Kalimantan Tengah yang terdiri dari:

- 14 kabupaten/kota
- 136 kecamatan
- 1.572 kelurahan

Data hasil pengolahan disediakan dalam tiga tingkat agregasi:

- `Total Suara Per Kabupaten Kota.xlsx`
- `Total Suara Per Kecamatan.xlsx`
- `Total Suara Per Kelurahan.xlsx`

Setiap data wilayah memuat nama wilayah, perolehan suara pasangan calon pertama, perolehan suara pasangan calon kedua, dan jumlah suara sah. Data yang digunakan aplikasi juga tersedia dalam format SQL PostgreSQL.

## Analisis pada Jupyter Notebook

Proses pengolahan dan analisis data terdapat dalam [`Kelompok 10_Source Code.ipynb`](./Kelompok%2010_Source%20Code.ipynb). Notebook tersebut menggunakan Python serta beberapa pustaka pengolahan dan visualisasi data, seperti Pandas, NumPy, Matplotlib, dan Seaborn.

Tahapan yang dilakukan dalam notebook meliputi:

1. Membaca data Pemilu Presiden 2019 untuk Provinsi Kalimantan Tengah dari berkas CSV.
2. Memilih wilayah Kalimantan Tengah dan menghapus kolom yang tidak diperlukan.
3. Memisahkan data berdasarkan 14 kabupaten/kota.
4. Membuat simulasi data TPS untuk setiap kelurahan.
5. Menentukan jumlah TPS secara acak, yaitu sekitar 3–7 TPS pada setiap kelurahan.
6. Membentuk data suara pasangan pertama, pasangan kedua, dan golput pada setiap TPS simulasi.
7. Menggabungkan data TPS dengan informasi kabupaten/kota, kecamatan, dan kelurahan.
8. Menghitung jumlah wilayah dan total suara.
9. Mengekspor hasil pengolahan menjadi data yang dapat digunakan untuk analisis berikutnya.

Karena sebagian data tingkat TPS dibentuk melalui simulasi acak, hasil pada tingkat tersebut digunakan sebagai bahan eksperimen statistika dan bukan sebagai catatan resmi perolehan suara setiap TPS.

## Random Sampling

Notebook menerapkan random sampling dengan ukuran sampel yang dinaikkan secara bertahap dari 5% hingga 95%. Pada setiap ukuran sampel, data dipilih secara acak dengan `random_state` yang tetap agar eksperimen dapat memberikan hasil yang konsisten ketika dijalankan ulang.

Dari setiap sampel dihitung estimasi proporsi untuk:

- Suara pasangan calon pertama
- Suara pasangan calon kedua
- Golput

Estimasi tersebut kemudian dibandingkan dengan proporsi pada keseluruhan data untuk melihat perubahan hasil ketika ukuran sampel bertambah.

## Kesalahan Estimasi

Galat relatif dihitung dengan membandingkan hasil estimasi sampel terhadap nilai pada keseluruhan data:

```text
Galat relatif = |estimasi − nilai populasi| / nilai populasi × 100%
```

Galat suara pasangan pertama, pasangan kedua, dan golput kemudian dijumlahkan untuk memperoleh total galat setiap ukuran sampel. Berdasarkan hasil eksperimen yang tersimpan di notebook, random sampling menghasilkan total galat terkecil pada ukuran sampel 90%.

Hasil tersebut merupakan hasil eksperimen pada dataset dan konfigurasi sampling proyek ini, sehingga tidak dimaksudkan sebagai kesimpulan umum untuk seluruh metode quick count.

## Cluster Random Sampling

Selain random sampling biasa, notebook menerapkan cluster random sampling dengan kelompok yang dibentuk berdasarkan struktur wilayah:

```text
Kabupaten/Kota → Kecamatan → Kelurahan
```

Sampel diambil dari setiap kelompok wilayah pada ukuran 5% hingga 95%. Selanjutnya, notebook menghitung estimasi proporsi suara dan galat untuk setiap ukuran sampel. Pendekatan ini digunakan untuk melihat pengaruh pengelompokan wilayah terhadap kestabilan estimasi hasil suara.

## Struktur Database

![Entity Relationship Diagram](./ERD.png)

Database terdiri dari tiga tabel utama:

### `kabupaten_kota`

Menyimpan nama kabupaten/kota serta total perolehan suara pada tingkat tersebut.

### `kecamatan`

Menyimpan data kecamatan dan terhubung dengan tabel `kabupaten_kota` melalui `id_kabupaten_kota`.

### `kelurahan`

Menyimpan data kelurahan dan terhubung dengan tabel `kecamatan` melalui `id_kecamatan`.

Relasi tersebut membentuk hubungan satu-ke-banyak: satu kabupaten/kota dapat memiliki banyak kecamatan, sedangkan satu kecamatan dapat memiliki banyak kelurahan.

## Catatan dan Batasan

- Proyek ini dibuat untuk kepentingan akademik, pembelajaran statistika, dan visualisasi data.
- Sebagian data tingkat TPS pada notebook merupakan hasil simulasi acak.
- Hasil sampling dipengaruhi oleh dataset, metode, ukuran sampel, dan konfigurasi eksperimen.
- Data aplikasi tidak diperbarui secara real-time.
- Proyek ini bukan sistem penghimpunan quick count secara langsung dari TPS.
- Data golput pada notebook berasal dari simulasi, sedangkan dashboard menggunakan data suara sah yang tersedia pada database. Karena itu, keduanya tidak dapat dibandingkan secara langsung.
- Total suara tingkat provinsi pada aplikasi masih ditetapkan langsung di dalam API.

## Laporan Lebih Lanjut

Untuk penjelasan dan laporan lebih lanjut, silakan lihat [`Kelompok 10_Laporan Quick Count.pdf`](./Kelompok%2010_Laporan%20Quick%20Count.pdf).

## Kredit

Proyek ini dibuat oleh Kelompok 10 sebagai bagian dari tugas Analisis Statistika Terapan.
