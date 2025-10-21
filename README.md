# Analisis Time Series Wisata Pulau Pari
**Time Series Forecasting of Pulau Pari Tourism Demand using ARIMA and SARIMA Models**


## Repository Outline
- multiTimeline.csv - Dataset yang akan diolah dan analisis.
- P1LC4_dwi_adhi.ipynb - Notebok yang berisi pengolahan dan analisis data.

## Project Objective

Tujuan dari proyek ini adalah untuk memprediksi tingkat popularitas wisata ke Pulau Pari selama satu tahun ke depan berdasarkan data pencarian Google Trends.  
Hasil peramalan diharapkan dapat membantu travel agent dalam memahami pola permintaan wisata dan merencanakan strategi pemasaran yang lebih efektif.

Saya sebagai Data Analyst diminta untuk menganalisa permintaan paket wisata ke Pulau pari oleh sebuah travel agent. Data ini berasal dari Google Trends yang mengandung informasi seberapa populer kata kunci `Pulau Pari` di pencarian Google. Saya diminta untuk melakukan prediksi seberapa populer wisata ke Pulau Pari selama setahun ke depan dari tanggal terakhir dari dataset yang diberikan. 

Program ini dibuat untuk melakukan analisis permintaan paket wisata ke Pulau Pari menggunakan konsep Time Series Analysis. Model yang digunakan adalah ARIMA atau SARIMA yang digunakan untuk memprediksi seberapa populer wisata ke Pulau Pari selama ketahun kedepan. 

## Project Output
Output project ini adalah line graph yang menggambarkan prediksi pencarian Pulai Pari setahun kedepan.

## Data
Dataset ini berupa:
- Tanggal (Week)
- Count (Pulau Pari)

## Methodology
1. **Data Processing** – Membersihkan missing value, menghapus data duplikat, melakukan rename kolom tanggal, dan mengubah tipe data ke datetime.  
2. **Exploratory Data Analysis (EDA)** – Melihat pola tren, fluktuasi, dan distribusi data.  
3. **Stationarity Test** – Melakukan uji ADF (p-value = 0.004 < 0.05) yang menunjukkan data sudah stasioner sehingga tidak perlu differencing (d = 0).  
4. **Model Fitting** – Menggunakan dua model utama, ARIMA(1,0,0) dan SARIMA, untuk membandingkan hasil prediksi.  
5. **Model Evaluation** – Menggunakan metrik MAE dan MAPE untuk mengukur akurasi prediksi.  
6. **Forecast Visualization** – Menampilkan hasil peramalan dalam bentuk grafik line plot untuk melihat pola prediksi satu tahun ke depan.


## Model Evaluation
## Model Comparison Summary

| Model        | Train MAE | Test MAE | Train MAPE | Test MAPE | Remark        |
|---------------|------------|-----------|-------------|------------|----------------|
| ARIMA(1,0,0)  | 6.80       | 6.29      | 0.21 (21%)  | 0.15 (15%) | Good fit, stable performance |
| SARIMA        | 7.63       | 9.60      | 0.22 (22%)  | 0.25 (25%) | Higher error, signs of overfitting |

## Conclusion
Berdasarkan hasil analisis, model ARIMA(1,0,0) memberikan performa terbaik dalam memprediksi tren pencarian wisata Pulau Pari.  
Model ini menghasilkan error yang rendah dan stabil antara data train dan test, serta cocok digunakan untuk peramalan jangka pendek.  
SARIMA memiliki akurasi lebih rendah dan indikasi overfitting, sehingga kurang optimal untuk dataset ini.



## Stacks
- Python
- pandas, numpy, scipy, and plotly-express, statsmodels, pylab, sklearn


