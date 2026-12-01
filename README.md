# Prediksi SoH Baterai Motor Listrik Indonesia (Dataset SPKLU)

Memprediksi **State of Health (SoH) baterai** dari karakteristik sesi pengisian motor listrik memakai dataset Kaggle *Indonesia EV Motor Listrik & SPKLU 2026*, dengan kebijakan fitur anti-bocor dan audit sirkularitas penuh. Temuan utamanya bukan skor modelnya, melainkan ini: **SoH pada dataset ini dibangkitkan dari rumus atas jarak tempuh harian, suhu lingkungan, dan jenis infrastruktur**, sehingga model yang "sangat akurat" sebenarnya sedang merekonstruksi rumus pembuat dataset.

![EDA SoH](assets/eda_soh.png)

## Data

- Sumber: [Kaggle, luthfimuthathohirin/indonesia-ev-motor-listrik-spklu-telemetry-2026](https://www.kaggle.com/datasets/luthfimuthathohirin/indonesia-ev-motor-listrik-spklu-telemetry-2026), lisensi CC0. Berkas `data/indonesia_ev_motor_listrik_spklu_enriched.csv` (10.000 baris, 26 kolom, tanpa nilai kosong).
- Isi: sesi pengisian dan tukar baterai dari 6 model motor (Smoot Zuzu 32,3%, Polytron Fox-R 24,2%, Alva Cervo 14,8%, Gesits Raya G1 13,9%, Viar Q1 7,5%, United TX3000 7,4%), 38 provinsi, 4 jenis infrastruktur (SPBKLU tukar baterai 41,6%, SPKLU publik 27,9%, depot armada 18,9%, *home charging* 11,6%), 4 segmen pengguna.
- Target: `battery_health_soh_pct`, rentang 84,5 sampai 99,4 (rata-rata 93,55, simpangan baku 2,88).

## Kejujuran dataset (baca sebelum memakai angka apa pun di sini)

Menurut halaman datasetnya sendiri, kolom-kolom turunan dataset ini, termasuk SoH, dihasilkan oleh *pipeline* anotasi AI (pekerja Gemini, penilai Claude, *denoising* Cleanlab), bukan diukur dari BMS motor sungguhan. Ini *benchmark* yang disusun untuk riset, bukan catatan operasional PLN atau operator SPKLU. Seluruh hasil di bawah harus dibaca dengan bingkai itu: project ini menunjukkan cara mengaudit dataset seperti ini, bukan cara memprediksi baterai asli.

## Metode

- **Fitur hanya kolom primer:** kapasitas baterai, SoC awal/akhir dan selisihnya, energi, durasi, biaya, jarak tempuh harian, suhu lingkungan, dan kategori sesi (provinsi, *city tier*, model motor, segmen, infrastruktur, pembayaran, jam puncak).
- **Dilarang jadi fitur:** 8 kolom turunan bawaan dataset (efisiensi, penghematan vs Pertalite, CO2 terhindarkan, kecepatan efektif, skor dampak grid, *confidence score*, *tier* stres, pemicu *range anxiety*) karena dihitung berdampingan dengan target oleh pembuat dataset. Kolom teks CoT juga dikeluarkan.
- Pembagian latih/uji 80/20 (*seed* 42), metrik MAE, RMSE, R² pada data uji.

## Hasil (data uji, 2.000 sesi)

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Dummy (rata-rata) | 2,353 | 2,849 | 0,000 |
| Ridge | 0,066 | 0,128 | 0,9980 |
| Random Forest | 0,048 | 0,074 | 0,9993 |
| HistGradientBoosting | 0,058 | 0,075 | 0,9993 |

![Prediksi vs aktual dan kepentingan fitur](assets/model_audit.png)

## Audit sirkularitas

1. **Model bocor tidak membantu.** HistGradientBoosting yang diberi tambahan kolom turunan menghasilkan angka identik (MAE 0,058, R² 0,9993). Target sudah ditentukan kolom primer, jadi turunan tidak menambah informasi.
2. **Fitur tunggal sudah jauh melangkah:** jarak tempuh harian saja R² 0,590, suhu saja 0,452, durasi saja 0,149.
3. **Bentuk rumusnya terbaca:** OLS numerik saja R² 0,931 dengan koefisien suhu -0,538 per derajat dan jarak -0,042 per km; *permutation importance* menempatkan jarak (0,88), suhu (0,56), dan jenis infrastruktur (0,23) jauh di atas semua fitur lain, yang praktis nol.
4. **Galat merata:** MAE per infrastruktur 0,042 (*home charging*) sampai 0,069 (SPKLU publik) dan per model motor 0,056 sampai 0,067, konsisten dengan satu rumus global plus derau kecil, bukan pola lapangan per kelompok.
5. **Pita SoH yang sempit** (tidak ada baterai di bawah 84,5%) menegaskan ini distribusi buatan di sekitar baterai sehat, bukan armada yang menua.

Kesimpulan: arah hubungan di dataset ini masuk akal (jarak dan suhu menekan SoH, *fast charging* publik paling rendah di 91,7, *home charging* paling tinggi di 97,6), tetapi kekuatannya adalah artefak konstruksi. Klaim prediksi SoH sungguhan membutuhkan data BMS asli dengan riwayat siklus per baterai, misalnya dataset baterai NASA PCoE.

## Struktur

```
spklu-battery-soh-prediction/
├── spklu-battery-soh-prediction.ipynb   # notebook tereksekusi penuh (EDA, model, audit)
├── data/indonesia_ev_motor_listrik_spklu_enriched.csv
├── assets/eda_soh.png                   # grafik dari run notebook
├── assets/model_audit.png
├── requirements.txt
└── README.md
```

## Menjalankan ulang

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace spklu-battery-soh-prediction.ipynb
```
