# Indo App Reviews Sentiment Analysis

Proyek ini adalah sistem analisis sentimen untuk ulasan aplikasi Android berbahasa Indonesia dari Google Play Store. Proyek ini membandingkan beberapa arsitektur model Machine Learning & Deep Learning, mulai dari model klasifikasi dasar hingga model *Transformer* (IndoBERT).

## 📊 Dataset

Dataset yang digunakan dikumpulkan dengan melakukan *web scraping* pada ulasan Google Play Store untuk tiga aplikasi populer di Indonesia:
1. **Gojek** (`com.gojek.app`)
2. **Tokopedia** (`com.tokopedia.tkpd`)
3. **Grab** (`com.grabtaxi.passenger`)

### Pelabelan Sentimen:
* **Positif**: Rating 4 dan 5 (bintang 4-5)
* **Netral**: Rating 3 (bintang 3)
* **Negatif**: Rating 1 dan 2 (bintang 1-2)

Untuk mengatasi ketidakseimbangan kelas (class imbalance) pada kelas netral, dilakukan pengambilan ulasan netral tambahan (*extra neutral reviews*) secara spesifik yang disimpan dalam [extra_neutral.csv](extra_neutral.csv), lalu digabungkan menjadi total **17.087 ulasan** dalam file [dataset.csv](dataset.csv).

---

## 🛠️ Struktur Proyek

* `scraping.ipynb`: Notebook Jupyter yang menangani pengambilan data ulasan (scraping) menggunakan library `google-play-scraper`, pelabelan otomatis, penggabungan dataset, dan penyimpanan ke file CSV.
* `training.ipynb`: Notebook Jupyter yang berisi proses preprocessing data (text cleaning, tokenization), ekstraksi fitur, pembangunan model, evaluasi, dan perbandingan performa model.
* `dataset.csv`: Dataset utama ulasan yang telah terlabeli.
* `extra_neutral.csv`: Dataset ulasan netral tambahan untuk balancing data.
* `requirements.txt`: Daftar pustaka Python yang diperlukan untuk menjalankan proyek.

---

## 🤖 Model yang Dibandingkan

Proyek ini membandingkan empat metode pemodelan yang berbeda:
1. **ANN (Artificial Neural Network)**: Dilatih menggunakan representasi fitur teks berbasis **TF-IDF**.
2. **BiLSTM (Bidirectional Long Short-Term Memory)**: Menggunakan representasi sequence/embeddings kata untuk menangkap konteks teks secara dua arah (maju dan mundur).
3. **CNN 1D (Convolutional Neural Network 1D)**: Menggunakan lapisan konvolusi 1D untuk mendeteksi pola n-gram lokal pada teks.
4. **IndoBERT (`indobenchmark/indobert-base-p1`)**: Fine-tuning model bahasa berbasis Transformer pra-latih (*pre-trained*) khusus bahasa Indonesia menggunakan framework Hugging Face Transformers & PyTorch.

---

## 🚀 Instalasi & Cara Menjalankan

### 1. Klon Repositori
```bash
git clone https://github.com/andybagus26/indo-app-reviews-sentiment.git
cd indo-app-reviews-sentiment
```

### 2. Buat Environment Virtual & Aktifkan
**Di macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Di Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Instal Dependensi
```bash
pip install -r requirements.txt
```

### 4. Jalankan Notebook Jupyter
Anda dapat membuka dan menjalankan file-file `.ipynb` menggunakan VS Code atau editor Jupyter Notebook Anda:
```bash
jupyter notebook
```
Jalankan `scraping.ipynb` terlebih dahulu jika ingin mengambil data ulasan terbaru, lalu lanjutkan dengan `training.ipynb` untuk melatih model.
