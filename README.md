# Dataset Klasifikasi Diabetes Pima Indians

Repository ini berisi dataset "Pima Indians Diabetes" yang bersumber dari UCI Machine Learning Repository. Dataset ini sangat populer dan sering digunakan sebagai bahan latihan untuk membangun model klasifikasi machine learning, khususnya untuk memprediksi kasus diabetes.

## 📝 Tentang Dataset

Dataset ini awalnya berasal dari *National Institute of Diabetes and Digestive and Kidney Diseases*. Data ini dikumpulkan untuk mempelajari prediksi diabetes pada populasi wanita keturunan Pima Indian yang berusia minimal 21 tahun.

Ini adalah masalah **klasifikasi biner**, di mana tujuannya adalah untuk memprediksi apakah seorang pasien menderita diabetes atau tidak (`1` atau `0`) berdasarkan serangkaian variabel diagnostik.

File dalam repository ini adalah:
*   `diabetes.csv`: File dataset utama dalam format CSV.

## 📊 Informasi Atribut (Kolom)

Dataset ini terdiri dari 8 fitur prediktor (variabel independen) dan 1 variabel target (variabel dependen).

| Nama Kolom                | Deskripsi                                                    | Tipe Data |
| ------------------------- | ------------------------------------------------------------ | --------- |
| `Pregnancies`             | Jumlah kehamilan                                             | Numerik   |
| `Glucose`                 | Konsentrasi glukosa plasma 2 jam dalam tes toleransi glukosa oral | Numerik   |
| `BloodPressure`           | Tekanan darah diastolik (mm Hg)                              | Numerik   |
| `SkinThickness`           | Ketebalan lipatan kulit trisep (mm)                          | Numerik   |
| `Insulin`                 | Insulin serum 2 jam (mu U/ml)                                | Numerik   |
| `BMI`                     | Indeks Massa Tubuh (berat dalam kg / (tinggi dalam m)^2)      | Numerik   |
| `DiabetesPedigreeFunction`| Fungsi silsilah diabetes (skor yang memprediksi kemungkinan diabetes berdasarkan riwayat keluarga) | Numerik   |
| `Age`                     | Usia (tahun)                                                 | Numerik   |
| **`Outcome`**             | **Variabel Target**: Kelas (0 = tidak diabetes, 1 = diabetes)    | Biner     |

## 🚀 Cara Menggunakan di Google Colab

Anda bisa memuat dataset ini langsung ke dalam notebook Google Colab menggunakan library `pandas` tanpa perlu mengunduh filenya terlebih dahulu. Cukup gunakan URL "raw" dari file `diabetes.csv` di repository ini.

**Pastikan untuk mengganti `NAMA_USER_ANDA` dan `NAMA_REPO_ANDA` dengan username dan nama repository GitHub Anda.**

```python
import pandas as pd

# URL untuk mengakses file CSV secara langsung (raw)
# Ganti 'NAMA_USER_ANDA' dan 'NAMA_REPO_ANDA' sesuai dengan repo Anda
url = 'https://raw.githubusercontent.com/NAMA_USER_ANDA/NAMA_REPO_ANDA/main/diabetes.csv'

# Membaca dataset ke dalam DataFrame pandas
df = pd.read_csv(url)

# Menampilkan 5 baris pertama untuk memastikan data berhasil dimuat
print("Lima baris pertama dari dataset:")
print(df.head())

# Menampilkan informasi dasar tentang dataset
print("\nInformasi DataFrame:")
df.info()
```
Jika nama repo Anda adalah `pima-indians-diabetes-dataset`, maka URL-nya akan menjadi:
`https://raw.githubusercontent.com/NAMA_USER_ANDA/pima-indians-diabetes-dataset/main/diabetes.csv`

## 📚 Sumber

Dataset ini diperoleh dari sumber-sumber berikut:
*   **Kaggle:** [Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)
*   **Sumber Asli (UCI):** [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/pima+indians+diabetes)
