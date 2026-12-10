# Prediksi Suhu Sistem Dua Pemanas

Capstone Mata Kuliah Pembelajaran Mesin Kelompok 1. Proyek ini membandingkan Ridge autoregresif, ANN, dan PINN untuk memprediksi suhu di dua sensor pada sistem dua pemanas dengan jadwal daya diketahui. Model pembanding mencakup persistensi, ekstrapolasi linear, dan simulasi neraca energi dengan parameter literatur maupun hasil kalibrasi.

## Anggota kelompok

| Akun GitHub | Nama |
| --- | --- |
| eRYaDin | Rafif Yasin Habibullah Wiryawan |
| Belum diisi | Muhammad Fithroh Hikmal Labida |
| Belum diisi | Khaira Zahra Firmansyah |
| Belum diisi | Salisa Ahla Putri |

## Cara menjalankan

1. Jalankan `python -m pip install -r requirements.txt` pada environment Python yang akan dipakai sebagai kernel.
2. Buka notebook di Jupyter, VS Code, atau Google Colab dan pastikan `Dual Heating System.csv` ada di direktori kerja. Di Colab, unggah CSV ke sesi.
3. Jalankan semua sel secara berurutan. Notebook gabungan menjalankan lebih banyak eksperimen dan menulis ulang hasil analisis serta gambar.

## Notebook

- [Penjelasan Prediksi Suhu 2 Titik dalam Sistem Tertutup 2 Pemanas](Penjelasan_Prediksi%20Suhu%202%20Titik%20dalam%20Sistem%20tertutup%202%20Pemanas.ipynb) menjelaskan masalah dua pemanas, skema sistem, arti kolom, pembersihan, respons termal, dan pembentukan jendela prediksi.
- [ANN revisi](Dual%20Heaterr%20-%20ANN.ipynb) adalah notebook ANN yang ada di direktori utama.

### Arsip notebook sebelumnya

- [Gabungan](Arsip/Dual%20Heater%20Forecasting.ipynb) memuat EDA, pembanding ODE, perbandingan Ridge/ANN/PINN, sensitivitas horizon dan riwayat, rolling-origin, dan pengujian data latih terbatas.
- [Ridge](Arsip/Dual%20Heater%20-%20Ridge.ipynb) berfokus pada regresi autoregresif, regularisasi L2, dan analisis kelompok koefisien.
- [ANN](Arsip/Dual%20Heater%20-%20ANN.ipynb) berfokus pada arsitektur MLP, tuning bertahap, dan variasi antarseed.
- [PINN](Arsip/Dual%20Heater%20-%20PINN.ipynb) berfokus pada neraca energi, kondisi awal, kalibrasi, bobot fisika, ablation, dan residual persamaan.

Keempat notebook arsip memakai CSV dari direktori utama. Jika kernel terbuka dari folder Arsip, pindahkan direktori kerja ke direktori utama sebelum menjalankan sel notebook. Perbandingan utama memakai horizon 10 detik dan pembagian kronologis 60/20/20. Kalibrasi memakai data latih dan pemilihan konfigurasi memakai data validasi. Suhu badan pemanas diperlakukan sebagai keadaan laten. Kolom T1 dan T2 berisi suhu sensor.

## Hasil dan berkas keluaran

Pada uji horizon 10 detik di notebook gabungan versi arsip, MAE rata-rata kedua sensor adalah **0,1354 °C untuk ANN**, **0,1862 °C untuk Ridge**, dan **0,1958 °C untuk PINN**. Simulasi ODE menghasilkan **0,3402 °C** dengan parameter literatur dan **0,1863 °C** setelah kalibrasi. Koefisien kopling `Us` hasil kalibrasi mencapai batas bawah pencarian. Interpretasikan nilai itu sebagai parameter efektif dari rekaman ini.

- [Data bersih](Dual_Heating_System_Clean.csv) dihasilkan dengan membuang timestamp yang tidak memuat pengukuran.
- [Metrik dan skenario](results/metrics.csv), [hasil tuning](results/hyperparameter_results.csv), [prediksi](results/predictions.csv), dan [residual PINN](results/physics_residuals.csv) berasal dari eksekusi notebook gabungan.
- [Parameter ODE](results/physics_parameters.csv), [ablation ODE](results/ode_ablation.csv), dan [grafik](figures) mendokumentasikan pemeriksaan fisika dan hasil evaluasi.

Dataset hanya memuat satu eksperimen. Banyak jendela yang bertumpang tindih dapat berasal dari satu perubahan daya, sehingga galat transien dibaca sebagai hasil khusus rekaman ini.

## Acuan

- [Dataset 2 Heating System](https://drive.google.com/file/d/1cFKT666lHJHD1uHSizqCFuCbrk9F1rXx/view?usp=sharing)
- [Heating System Benchmark](https://drive.google.com/file/d/18z2EXg9iJc4v-9PIc46qePFOdweKUrTg/view?usp=drive_link), Bagian 3.1
