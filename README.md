# Prediksi Suhu Sistem Dua Pemanas

Capstone Mata Kuliah Pembelajaran Mesin Kelompok 1. Proyek ini membandingkan Ridge autoregresif, ANN, dan PINN untuk memprediksi suhu di dua sensor pada sistem dua pemanas.

## Anggota kelompok

| Akun GitHub | Nama |
| --- | --- |
| eRYaDin | Rafif Yasin Habibullah Wiryawan |
| Belum diisi | Muhammad Fithroh Hikmal Labida |
| Belum diisi | Khaira Zahra Firmansyah |
| Belum diisi | Salisa Ahla Putri |

## Cara menjalankan

1. Buka salah satu notebook di Jupyter atau Google Colab.
2. Pastikan `Dual Heating System.csv` berada di direktori kerja. Di Colab, unggah CSV ke sesi.
3. Gunakan kernel Python 3 dengan paket `numpy`, `pandas`, `matplotlib`, `scikit-learn`, dan `torch`, lalu jalankan semua sel.

## Notebook

- [Gabungan](Dual%20Heater%20Forecasting.ipynb) membandingkan ketiga model.
- [Ridge](Dual%20Heater%20-%20Ridge.ipynb) melatih dan mengevaluasi regresi autoregresif dengan masukan daya.
- [ANN](Dual%20Heater%20-%20ANN.ipynb) melatih dan mengevaluasi jaringan saraf.
- [PINN](Dual%20Heater%20-%20PINN.ipynb) melatih dan mengevaluasi jaringan saraf dengan persamaan neraca energi.

Setiap notebook dapat dijalankan sendiri dari CSV yang sama. Target evaluasinya adalah kedua suhu pada horizon 10 detik dengan jadwal daya diketahui.

## Acuan

- [Dataset 2 Heating System](https://drive.google.com/file/d/1cFKT666lHJHD1uHSizqCFuCbrk9F1rXx/view?usp=sharing)
- [Heating System Benchmark](https://drive.google.com/file/d/18z2EXg9iJc4v-9PIc46qePFOdweKUrTg/view?usp=drive_link), Bagian 3.1
