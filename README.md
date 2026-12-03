# Crop Recommendation AI

Proyek praktikum Data Science untuk eksplorasi data, preprocessing, dan pemodelan klasifikasi baseline rekomendasi tanaman berbasis dataset agrikultur.

[`python`](https://github.com/topics/python) • [`pandas`](https://github.com/topics/pandas) • [`scikit-learn`](https://github.com/topics/scikit-learn) • [`jupyter`](https://github.com/topics/jupyter) • [`data-science`](https://github.com/topics/data-science) • [`machine-learning`](https://github.com/topics/machine-learning)

## Fitur

- Pemeriksaan kualitas data (missing value, duplikat, tipe data, dan deteksi indikasi outlier metode IQR).
- Eksplorasi data visual: distribusi kelas tanaman, histogram fitur numerik, dan heatmap korelasi antarfitur.
- Pembagian data latih dan uji secara stratified (`80:20`, `random_state=42`).
- Pelatihan dan evaluasi model baseline `RandomForestClassifier` dengan akurasi `0.9955` pada 440 data uji.

## Sumber Data dan Periode

- Dataset: `data/raw/crop_recommendation.csv` (2.200 baris, 8 kolom, 22 kelas tanaman seimbang masing-masing 100 sampel).
- Data merupakan dataset statis praktikum Modul 3 tanpa deret waktu/periode tanggal.

## Instalasi

```bash
cd ~/projects/crop-recommendation-ai
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install numpy pandas matplotlib seaborn scikit-learn jupyterlab ipykernel
```

## Penggunaan

```bash
source .venv/bin/activate
jupyter lab
```

Buka `notebooks/03_Loading_Data_EDA_Preprocessing.ipynb` dengan kernel `.venv/bin/python` dan jalankan seluruh sel dari awal hingga akhir.

## Struktur Proyek

```text
crop-recommendation-ai/
├── data/
│   ├── processed/
│   └── raw/
│       └── crop_recommendation.csv
├── models/
├── notebooks/
│   └── 03_Loading_Data_EDA_Preprocessing.ipynb
├── reports/
│   ├── figures/
│   ├── baseline_metrics.csv
│   ├── baseline_predictions.csv
│   ├── Laporan_Modul_3_Crop_Recommendation.docx
│   ├── Laporan_Modul_3_Crop_Recommendation.pdf
│   └── laporan_modul_3.html
├── .gitignore
├── hello.py
└── README.md
```

## Lisensi

Proyek pembelajaran akademik.
