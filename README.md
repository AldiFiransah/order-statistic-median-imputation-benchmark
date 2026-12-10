# Benchmark Algoritma Pencarian Median untuk Imputasi Nilai Hilang

Proyek ini membandingkan empat pendekatan pencarian median dalam Python untuk kebutuhan imputasi nilai hilang (*missing value imputation*) yang tahan terhadap *outlier*:

- **`sort_penuh` (`median_sort_penuh`)**: Mengurutkan salinan data menggunakan *Merge Sort* rekursif, lalu mengambil median.
- **`qs_pivot_pertama` (`median_qs_pivot_pertama`)**: *Quickselect* deterministik dengan pivot pertama (`a[lo]`), ditambah pencarian nilai maksimum di sisi kiri indeks `mid` saat jumlah elemen genap.
- **`qs_pivot_acak` (`median_qs_pivot_acak`)**: *Quickselect* dengan pivot acak, ditambah pencarian nilai maksimum di sisi kiri indeks `mid` saat jumlah elemen genap.
- **`sorted_bawaan` (`median_sorted_bawaan`)**: Menggunakan fungsi bawaan `sorted()` sebagai pembanding praktis.

## Struktur Proyek

- `algoritma.py`: Implementasi empat algoritma median beserta pencatatan jumlah langkah.
- `test_algoritma.py`: Pengujian unit terhadap `statistics.median` dan verifikasi rumus kasus terburuk.
- `benchmark.py`: Pengukuran waktu eksekusi (`ms`), puncak memori (`byte` via `tracemalloc`), dan jumlah langkah pada `n` = `500`, `1000`, `2000`, `4000`, `8000`, dan `16000` untuk pola data `acak`, `terurut`, `terbalik`, dan `duplikat`.
- `analisis.py`: Perhitungan rasio penggandaan, regresi log-log (`b`, `R2`), penentuan pola pertumbuhan, dan pembuatan grafik `/content/hasil/grafik_waktu.png`.
- `imputasi_demo.py`: Simulasi imputasi median pada dataset `20.000 x 5` dengan `10%` nilai `NaN`.
- `runner.py`: Menjalankan seluruh tahapan secara berurutan.
- `hasil/`: Folder keluaran berisi `hasil_waktu.csv`, `hasil_memori_langkah.csv`, dan `grafik_waktu.png`.

## Cara Menjalankan

Jalankan semua tahap sekaligus:
```bash
python runner.py

## Cara Menjalankan

Jalankan satu persatu:

```bash
python runner.py
python test_algoritma.py
python benchmark.py
python analisis.py
python imputasi_demo.py

!zip -r hasil.zip hasil
from google.colab import files
files.download("hasil.zip")
```
