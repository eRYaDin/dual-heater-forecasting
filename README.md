# Prediksi Suhu Sistem Dua Pemanas

**Capstone Pembelajaran Mesin · Kelompok 1 · Fisika FMIPA Unpad**

Proyek ini membandingkan **Ridge, ANN, dan PINN** untuk memprediksi suhu pada dua sensor di alat percobaan TCLab selama **10 detik ke depan**. Model mendapat catatan daya dan suhu sebelumnya serta jadwal daya yang diasumsikan sudah diketahui.

Saat pemanas 1 diberi daya, suhu pada sensor 1 naik bertahap. Sebagian panas juga bisa sampai ke sisi kedua, sehingga sensor 2 dapat ikut menghangat walaupun pemanas 2 sedang mati. Pada data percobaan, H1 sama-sama 80% pada detik ke-20 dan ke-95, tetapi T1 naik dari 19,61 °C menjadi 31,60 °C. Itu sebabnya model perlu melihat riwayat pemanasan.

## Mulai dari sini

| Isi | Apa yang bisa dibaca atau dijalankan |
| --- | --- |
| [Penjelasan sistem dan data](Penjelasan_Prediksi%20Suhu%202%20Titik%20dalam%20Sistem%20tertutup%202%20Pemanas.ipynb) | Cara kerja dua pemanas, arti setiap kolom, contoh baris CSV, pembersihan, grafik daya dan suhu, serta contoh menyiapkan masukan untuk model. |
| [Notebook gabungan Ridge, ANN, dan PINN](Dual%20Heater%20-%20Gabungan%20Ridge%20ANN%20PINN.ipynb) | Tiga eksperimen model beserta perbandingan pada waktu uji yang sama. Mulai dari sini kalau ingin menjalankan seluruh analisis. |
| [Ridge revisi 2](dual_heater_ridge_revisi_2.ipynb) | Model linear dengan regularisasi L2 yang memakai riwayat suhu, riwayat daya, dan jadwal daya. Pemilihan regularisasi menggunakan seluruh langkah prediksi pada data validasi. |
| [ANN revisi](Dual%20Heaterr%20-%20ANN.ipynb) | Jaringan saraf yang memakai durasi sejak daya terakhir berubah dan riwayat suhu relatif. Prediksi akhir dirata-ratakan dari sepuluh seed. |
| [PINN revisi](Dual%20Heater%20PINN%20Model.ipynb) | Jaringan saraf yang ikut mempertimbangkan neraca energi dan respons sensor saat dilatih. Suhu bagian pemanas yang tidak diukur diperkirakan sebagai keadaan internal model. |

## Data yang dipakai

Sumbernya satu rekaman percobaan selama 600 detik. File [CSV mentah](Dual%20Heating%20System.csv) memuat 766 baris. Pada 165 baris, waktu ada tetapi semua pembacaan kosong. Setelah baris itu disaring, [CSV bersih](Dual_Heating_System_Clean.csv) berisi 601 pembacaan pada selang satu detik, dari detik 0 sampai 600.

| Kolom | Isi | Satuan |
| --- | --- | --- |
| `Time` | Waktu sejak percobaan dimulai | detik |
| `H1`, `H2` | Setelan daya pemanas 1 dan 2 | % |
| `T1`, `T2` | Suhu yang dibaca sensor 1 dan 2 | °C |

Angka daya dalam CSV adalah setelan kendali. Konversinya ke watt memakai faktor perangkat dari *Heating System Benchmark*. CSV berisi suhu kedua sensor, sedangkan suhu bagian pemanas dan suhu udara sekitar mengikuti asumsi model fisika.

## Dari rekaman ke prediksi

1. **Bersihkan dan baca respons alat.** Baris tanpa pembacaan disaring dengan *boolean masking*. Grafik waktu dipakai untuk melihat bagaimana suhu bergerak setelah setelan daya berubah. Heatmap Pearson merangkum hubungan antarvariabel pada waktu yang sama.
2. **Susun contoh prediksi.** Model memakai pembacaan pada saat prediksi dibuat serta 1, 5, 10, dan 20 detik sebelumnya. Untuk prediksi yang dimulai pada detik 515, jadwal daya pada interval 515–524 dianggap sudah diketahui dan suhu yang ingin diprediksi berada pada detik 516–525.
3. **Pisahkan data berdasarkan waktu.** Rekaman dibagi secara kronologis dengan proporsi 60% latih, 20% validasi, dan 20% uji. Jendela yang targetnya melintasi batas bagian dikeluarkan. Standardisasi belajar dari data latih, dan pemilihan konfigurasi memakai data validasi.
4. **Bandingkan waktu uji yang sama.** Notebook gabungan mencocokkan waktu mulai, langkah prediksi, waktu target, dan bacaan aktual kedua sensor sebelum menghitung galat.

## Hasil uji

Hasil ini berasal dari eksekusi [notebook gabungan](Dual%20Heater%20-%20Gabungan%20Ridge%20ANN%20PINN.ipynb) menggunakan **112 jendela uji** dengan target pada detik 480–600. MAE dirata-ratakan untuk kedua sensor. Semakin kecil nilainya, semakin dekat prediksi dengan pengukuran.

| Model | MAE seluruh langkah 1–10 s | MAE tepat 10 s ke depan | RMSE tepat 10 s ke depan |
| --- | ---: | ---: | ---: |
| Ridge | 0,12650 °C | 0,18639 °C | 0,21812 °C |
| ANN | **0,08849 °C** | **0,10520 °C** | **0,13024 °C** |
| PINN | 0,11110 °C | 0,14823 °C | 0,18858 °C |

ANN memperoleh MAE terendah pada rekaman ini. Ketiga model memakai pasangan waktu uji yang sama, tetapi fitur dan cara pelatihannya berbeda. Karena itu, hasil ini membandingkan konfigurasi yang dipakai dalam proyek. Sepuluh jendela uji yang berisi perubahan daya berasal dari kejadian H2 yang sama pada detik 520. Bagian akhir notebook gabungan membahas galat per sensor dan di sekitar perubahan daya tersebut.

## Cara menjalankan

Dari direktori utama repositori, pasang paket pada Python yang juga akan dipakai sebagai kernel:

```bash
python -m pip install -r requirements.txt
```

Buka notebook di Jupyter atau VS Code, lalu jalankan sel dari atas. Saat memakai Colab, unggah `Dual Heating System.csv` ke direktori kerja; `Dual_Heating_System_Clean.csv` dapat disertakan untuk pemeriksaan data bersih pada ANN. Saat menjalankan notebook di folder `Arsip/`, gunakan direktori utama repositori sebagai direktori kerja kernel.

Notebook gabungan melatih ulang ketiga model. Selama dijalankan, notebook membuat `Ridge_predictions_test.csv`, `ANN_predictions_test.csv`, dan `PINN_predictions_test.csv` dengan prediksi kedua sensor untuk setiap jendela dan langkah horizon. Tabel serta grafik perbandingannya ditampilkan di bagian akhir notebook.

## Eksperimen sebelumnya

Folder [Arsip](Arsip/) menyimpan notebook terdahulu, termasuk [gabungan versi sebelumnya](Arsip/Dual%20Heater%20Forecasting.ipynb) yang memuat persistensi, ekstrapolasi linear, simulasi fisika ODE, dan uji sensitivitas. Folder [results](results/) dan [figures](figures/) menyimpan keluaran dari eksekusi versi tersebut. Angka pada tabel di atas mengikuti gabungan terbaru.

## Anggota Kelompok 1

| Nama | GitHub |
| --- | --- |
| Rafif Yasin Habibullah Wiryawan | [eRYaDin](https://github.com/eRYaDin) |
| Muhammad Fithroh Hikmal Labida | [hikmalabida143-web](https://github.com/hikmalabida143-web) |
| Khaira Zahra Firmansyah | [keikolyns](https://github.com/keikolyns) |
| Salisa Ahla Putri | [Salisa0203](https://github.com/Salisa0203) |

## Acuan

- [Dataset 2 Heating System](https://drive.google.com/file/d/1cFKT666lHJHD1uHSizqCFuCbrk9F1rXx/view?usp=sharing)
- [Heating System Benchmark](https://drive.google.com/file/d/18z2EXg9iJc4v-9PIc46qePFOdweKUrTg/view?usp=drive_link), Bagian 3.1
