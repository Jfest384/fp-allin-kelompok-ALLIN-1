# Indonesia Coffee Chain Wars: Eksplorasi Harga, Merek, dan Penjualan Harian

Analisis eksploratif dan pemodelan sederhana atas data ritel lima jaringan kopi di Indonesia tahun 2026: Tomoro Coffee, Kopi Kenangan, Fore Coffee, Point Coffee, dan Kopi Janji Jiwa.

- **Notebook di Google Colab:** [buka notebook](https://colab.research.google.com/drive/1wzfZYw9ngr_Foee5DoBFaHfiAlJ-T_xN?usp=sharing)
- **Dataset:** [Indonesia Coffee Chain Wars (Kaggle)](https://www.kaggle.com/datasets/luthfimuthathohirin/indonesia-coffee-chain-wars-retail-market)

## Pertanyaan Analisis

Apakah harga, diskon, keberadaan pesaing di sekitar, atau merek memengaruhi jumlah gelas yang terjual per hari?

## Dataset

File `indonesia_coffee_chain_wars_enriched_2026.csv` berisi 13.000 baris dan 26 kolom tanpa nilai kosong. Satu baris mewakili satu hari transaksi di sebuah gerai.

## Isi Notebook

1. Introduction
2. Setup and Data Peek
3. Univariate Distributions
4. Brand Price and Volume
5. City, Format, and Nearby Competitors
6. What Lines Up with Daily Cups
7. What It Means: Working Synthesis
8. Additional Experiments

## Temuan Utama

- Harga dan jumlah gelas berbanding terbalik (korelasi Spearman -0,577).
- Tomoro memiliki volume median tertinggi (808 gelas) dengan harga median terendah (Rp14.000).
- Kopi Kenangan memiliki pendapatan harian median tertinggi (sekitar Rp9,81 juta).
- Kepadatan pesaing dan rating hampir tidak berkaitan dengan jumlah gelas.

## Hasil Model (Regresi Linear)

| Fitur | R² (data uji) |
|---|---|
| Kepadatan pesaing | 0,004 |
| Harga dasar, kepadatan, diskon | 0,405 |
| Harga dasar, kepadatan, diskon, merek | 0,602 |
| Eksperimen: harga bersih, diskon, kepadatan, merek, format gerai, kota | 0,775 |

Catatan: tiga model pertama memakai data uji 25% (`random_state=7`), sedangkan eksperimen memakai 20% (`random_state=42`). Karena itu, selisih 0,602 ke 0,775 belum merupakan perbandingan yang setara.

## Cara Menjalankan

### Google Colab

1. Buka [link notebook](https://colab.research.google.com/drive/1wzfZYw9ngr_Foee5DoBFaHfiAlJ-T_xN?usp=sharing).
2. Pilih **File > Save a copy in Drive** agar perubahan tersimpan di akun sendiri.
3. Pilih **Runtime > Run all**.

Dataset diunduh otomatis lewat `kagglehub`.

### VS Code

**Prasyarat:** Python 3, VS Code, serta ekstensi **Python** dan **Jupyter**. Jika instalasi library gagal di versi Python yang sangat baru, gunakan Python 3.13 (versi yang tercatat di notebook).

1. Simpan `indonesia_coffee_chain_wars.ipynb` di sebuah folder, lalu buka folder itu di VS Code.
2. Buat virtual environment lewat terminal:

   ```bash
   python -m venv .venv
   ```

   Lalu aktifkan, pilih **satu** sesuai sistem operasi:

   ```powershell
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   ```

   ```bash
   # macOS / Linux
   source .venv/bin/activate
   ```

3. Instal library:

   ```bash
   pip install numpy pandas matplotlib seaborn scipy scikit-learn kagglehub jinja2 ipykernel
   ```

   Jika PowerShell memblokir aktivasi (*running scripts is disabled*), lewati aktivasi dan instal dengan:

   ```powershell
   .venv\Scripts\python.exe -m pip install numpy pandas matplotlib seaborn scipy scikit-learn kagglehub jinja2 ipykernel
   ```

4. Buka notebook, klik **Select Kernel**, lalu pilih `.venv`.
   Jika `.venv` tidak muncul, tekan **Ctrl+Shift+P** (macOS: **Cmd+Shift+P**) lalu jalankan **Developer: Reload Window**. Kalau masih belum ada, jalankan **Python: Select Interpreter > Enter interpreter path** dan isi `.venv\Scripts\python.exe` (macOS/Linux: `.venv/bin/python`).
5. Klik **Run All**.

Koneksi internet diperlukan untuk mengunduh dataset. Jika unduhan otomatis gagal, unduh CSV dari Kaggle dan letakkan di `data/indonesia_coffee_chain_wars_enriched_2026.csv`, satu folder dengan notebook.
