## Judul
Perbandingan Random Forest dan XGBoost dalam Memprediksi Konsumsi Air Harian Menggunakan Fitur Kalender dan Lag

## Anggota
- Kevin Andrianto (2024133005)
- Jarend Su (2024133014)

## Abstrak
Forecasting water consumption can provide insight to support the planning and operation process of water distribution networks. This study compares two machine learning algorithms, namely Random Forest and XGBoost regressors to predict water consumption for a day ahead using calendar features and lagged consumption. Hourly data is grouped into complete daily data, then model features and settings are selected using timebased validation data, which makes the test data only used once. On the test set, XGBoost achieved an MAE of 2,688.26 m3, an RMSE of 3,930.50 m3, and an R-squared of 0.746, while Random Forest achieved an MAE of 2,804.80 m3, an RMSE of 4,213.52 m3, and an R-squared of 0.708. Both models outperformed a sevenday lag benchmark and a sevenday rolling mean benchmark. Walk forward validation over five folds showed variation across periods, with mean R-squared values of 0.519 for Random Forest and 0.530 for XGBoost. The results indicate that lag and calendar features carry useful predictive information, although forecast accuracy varies over time and daily demand peaks tend to be underestimated.

## Sumber dan Lisensi Dataset
Dataset diambil dari website Zenodo, yang berasal dari stasiun pompa air untuk jaringan air regional di german.
Dengan lisensi CC 4.0
Link : https://zenodo.org/records/11045013

## Metode
- Tahap preprocessing
- Pembagian data training, validasi, dan testing
- Model yang dipakai : Random Forest, XGBoost, dan baseline naif
- Walk-forward validation.

## Ringkasan Hasil
Kesimpulan dari penelitian ini menunjukkan bahwa Random Forest dan XGBoost mampu memprediksi konsumsi air harian satu hari ke depan dengan memanfaatkan fitur kalender dan lag konsumsi. Pada data uji, XGBoost memberikan hasil terbaik dengan MAE 2,675.77 m³ dan R² 0.749, sedikit di atas Random Forest yang memiliki R² 0.708, dan keduanya jauh lebih baik daripada baseline Rolling_7. Konsumsi kemarin dan pola hari dalam minggu menjadi informasi yang paling berguna. Meski demikian, selisih kedua model kecil dan keunggulan XGBoost belum meyakinkan pada walk-forward validation, sementara puncak konsumsi cenderung diremehkan. Hasil ini dapat menjadi dasar peramalan harian, tetapi perlu diuji lebih lanjut pada sistem lain dengan kalender libur setempat.

## Cara Menjalankan Notebook
Download Repository ini lalu unzip
Kemudian depedensi yang diperlukan adalah : numpy, pandas, matplotlib, seaborn, holidays, scikit-learn, xgboost, openpyxl, ipykernel

Atau bisa menjalankan baris ini di cmd : "pip install numpy pandas matplotlib seaborn holidays scikit-learn xgboost openpyxl ipykernel"

Kemudian Notebook harusnya bisa dijalankan tanpa error, path ke dataset mentah juga sudah disesuaikan dengan format pengumpulan tugas.

## Jurnal Tujuan
Jurnal yang dituju adalah JoDENS
Link : https://journal.uvers.ac.id/index.php/jodens/id
