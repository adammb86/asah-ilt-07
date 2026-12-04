# ILT 7 · Statistik untuk Data Scientist: Teori, Inferensi, dan Studi Kasus

Kumpulan Jupyter notebook pendamping sesi Instructor Led Training (ILT) 7 program Asah (Data Science). Setiap notebook berisi contoh kecil yang dapat dijalankan untuk satu bagian slide, disertai penjelasan markdown untuk mahasiswa S1.

## Tujuan pembelajaran

Setelah mengerjakan notebook ini, Anda diharapkan mampu:

1. Menjelaskan perbedaan **populasi** dan **sampel**, serta risiko bias dalam pengambilan sampel.
2. Menjelaskan tujuan utama **statistika inferensial**, termasuk peran variabel acak, distribusi sampling, dan Central Limit Theorem.
3. Menguraikan dan mempraktikkan **langkah-langkah pengujian hipotesis**, mulai dari merumuskan $H_0$/$H_a$ sampai melaporkan temuan.

## Isi notebook

| No | Notebook | Topik | Slide |
|---|---|---|---|
| 00 | `00_pengantar_statistika.ipynb` | Statistika deskriptif, inferensial, prediktif | 9–11 |
| 01 | `01_populasi_sampel_bias.ipynb` | Populasi vs sampel, jenis-jenis bias | 13–16 |
| 02 | `02_teknik_sampling.ipynb` | Random, systematic, stratified, cluster sampling | 17 |
| 03 | `03_variabel_acak_dan_fungsi_distribusi.ipynb` | Variabel acak diskrit/kontinu, PMF, PDF, CDF | 18–22 |
| 04 | `04_distribusi_sampling_dan_clt.ipynb` | Distribusi data vs sampling, Central Limit Theorem | 23–24 |
| 05 | `05_studi_kasus_pizza_express.ipynb` | Studi kasus PMF, PDF, CDF | 25–33 |
| 05b | `05b_studi_kasus_gosend_express.ipynb` | Studi kasus GoSend Express (latihan mandiri) | — |
| 06 | `06_pengujian_hipotesis_langkah_1_2.ipynb` | Merumuskan hipotesis, pengumpulan data | 36–43 |
| 07 | `07_memilih_metode_uji_statistik.ipynb` | t-test, ANOVA, uji non-parametrik | 44–46 |
| 08 | `08_statistik_uji_pvalue_keputusan.ipynb` | Statistik uji, p-value, α, pelaporan | 47–50 |
| 09 | `09_error_tipe_I_dan_II.ipynb` | Type I/II error dan power | 51 |
| 10 | `10_hands_on_ab_test_engagement.ipynb` | Hands-on A/B test end-to-end | 52 |
| 10b | `10b_hands_on_ab_test_metode_belajar.ipynb` | A/B Test Metode Belajar (latihan mandiri) | — |
| 11 | `11_statistik_komputasi.ipynb` | Bootstrapping, permutation test, Monte Carlo | 53 |

Rencana rinci setiap notebook ada di [PLAN.md](PLAN.md).

## Struktur proyek

```
asah-ilt-07/
├── README.md          # dokumen ini
├── PLAN.md            # rencana isi setiap notebook
├── requirement.yaml   # definisi environment conda (python312)
└── notebooks/         # notebook 00–11 + 05b, 10b
```

## Persiapan environment

Proyek ini memakai environment conda bernama **`python312`** (Python 3.12).

Jika environment belum ada:

```bash
conda env create -f requirement.yaml
```

Jika environment `python312` sudah ada dan hanya perlu memasang atau memperbarui library:

```bash
conda env update -n python312 -f requirement.yaml --prune
```

> `--prune` menghapus paket yang tidak tercantum di `requirement.yaml`. Hilangkan opsi ini jika environment `python312` juga dipakai untuk proyek lain.

Library yang digunakan:

| Library | Kegunaan |
|---|---|
| `numpy` | Bilangan acak, simulasi, operasi numerik |
| `pandas` | Data tabular, sampling dengan `DataFrame.sample` |
| `scipy` | Distribusi probabilitas (`scipy.stats`), t-test, ANOVA, uji non-parametrik, bootstrap |
| `statsmodels` | Two-way ANOVA, power analysis |
| `matplotlib`, `seaborn` | Visualisasi |
| `jupyterlab`, `ipykernel`, `ipywidgets` | Menjalankan notebook dan slider interaktif |

## Cara menjalankan

```bash
conda activate python312
jupyter lab
```

Buka folder `notebooks/` dan jalankan notebook secara berurutan mulai dari `00`. Setiap notebook berdiri sendiri: seluruh data dibangkitkan secara sintetis dengan seed tetap (`42`), sehingga hasilnya sama di setiap komputer dan tidak memerlukan unduhan data.

Untuk menjalankan seluruh notebook sekaligus (misalnya untuk mengecek error):

```bash
conda activate python312
jupyter nbconvert --to notebook --execute --inplace notebooks/*.ipynb
```

## Cara membaca notebook

Setiap konsep disajikan dengan pola yang sama:

1. **Konsep**: penjelasan singkat beserta nomor slide rujukan.
2. **Kode**: contoh kecil yang dapat dijalankan.
3. **Apa yang terjadi?**: membaca output dan mengaitkannya kembali ke konsep.
4. **Coba sendiri** (opsional): latihan mengubah parameter.

## Materi pendukung

- Hands-on resmi *Data Distribution* (slide 34) dan *Hypothesis Testing* (slide 52) tersedia di Google Colab yang dibagikan saat sesi. Notebook di repositori ini menjadi pelengkapnya.
- Materi prasyarat: ILT 2 (Dasar Pemrograman Python) dan ILT 6 (Probabilitas untuk Data Science).
