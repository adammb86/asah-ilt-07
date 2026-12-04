# Rencana Pembuatan Notebook: ILT 7 Statistik untuk Data Scientist

Sumber materi: slide *Statistik untuk Data Scientist: Teori, Inferensi, dan Studi Kasus* (59 slide).
Sasaran pembaca: mahasiswa S1 yang sudah mengenal dasar Python (ILT 2) dan probabilitas (ILT 6).

## 1. Prinsip penyusunan

1. **Satu notebook per section slide.** Section mengikuti penanda di slide: *Population and Sample*, *Random Variable*, *Study Case*, lalu bagian *Pengujian Hipotesis* dan *Statistik Komputasi*. Section yang terlalu panjang dipecah per langkah.
2. **Contoh kecil, satu konsep per sel.** Setiap konsep di slide mendapat satu contoh singkat (5–20 baris kode) yang bisa dijalankan terpisah.
3. **Pola sel yang konsisten:**
   - Markdown **"Konsep"**: penjelasan singkat dengan bahasa awam dan rujukan nomor slide.
   - Code: contoh yang dapat dijalankan.
   - Markdown **"Apa yang terjadi?"**: membaca output dan mengaitkannya ke konsep.
   - (Opsional) Markdown **"Coba sendiri"**: latihan kecil, misalnya mengubah parameter.
4. **Mandiri dan reproducible.** Data dibangkitkan secara sintetis di dalam notebook dengan `np.random.default_rng(42)`. Tidak ada unduhan data eksternal.
5. **Struktur notebook yang sama:** judul dan tujuan belajar → peta slide → import dan setup → isi → ringkasan → latihan.
6. **Bahasa Indonesia** untuk markdown dan komentar. Istilah teknis (p-value, sampling distribution, dsb.) tetap dalam bahasa Inggris dengan padanan Indonesia saat pertama muncul.
7. **Rumus** ditulis dengan LaTeX (`$...$`) secukupnya. Fokus pada intuisi dan simulasi, bukan pembuktian.

## 2. Struktur folder

```
asah-ilt-07/
├── README.md
├── PLAN.md
├── requirement.yaml
└── notebooks/
    ├── 00_pengantar_statistika.ipynb
    ├── 01_populasi_sampel_bias.ipynb
    ├── 02_teknik_sampling.ipynb
    ├── 03_variabel_acak_dan_fungsi_distribusi.ipynb
    ├── 04_distribusi_sampling_dan_clt.ipynb
    ├── 05_studi_kasus_pizza_express.ipynb
    ├── 05b_studi_kasus_gosend_express.ipynb
    ├── 06_pengujian_hipotesis_langkah_1_2.ipynb
    ├── 07_memilih_metode_uji_statistik.ipynb
    ├── 08_statistik_uji_pvalue_keputusan.ipynb
    ├── 09_error_tipe_I_dan_II.ipynb
    ├── 10_hands_on_ab_test_engagement.ipynb
    ├── 10b_hands_on_ab_test_metode_belajar.ipynb
    └── 11_statistik_komputasi.ipynb
```

## 3. Rincian per notebook

### 00 · Pengantar Statistika (slide 9–11)
| Konsep | Contoh kode |
|---|---|
| Statistika deskriptif | `describe()`, mean/median/std dari data nilai ujian sintetis, histogram |
| Statistika inferensial | Estimasi rata-rata populasi dari 50 sampel + selang kepercayaan 95% |
| Statistika prediktif | Regresi linear sederhana (`np.polyfit`) untuk memprediksi penjualan |
| Contoh penerapan (uji klinis, product launch) | Ilustrasi singkat: dua kelompok dengan selisih rata-rata kecil. Apakah nyata atau kebetulan? (pengantar ke notebook 06) |

### 01 · Populasi, Sampel, dan Bias (slide 13–16)
| Konsep | Contoh kode |
|---|---|
| Populasi vs sampel | Populasi sintetis 1.000.000 "pengguna internet" (usia, durasi online). Bandingkan parameter populasi ($\mu$) dengan statistik sampel ($\bar{x}$) |
| Analogi sup | Populasi "panci sup" berlapis (atas encer, bawah pekat). Ambil sampel tanpa diaduk vs setelah diaduk (acak) |
| Selection bias | Keranjang apel: ambil hanya apel "atas" (merah) vs acak, lalu bandingkan proporsi apel busuk |
| Survivorship bias | Simulasi startup: rata-rata pendapatan hanya dari yang bertahan vs semua |
| Non-response bias | Survei kepuasan dengan peluang menjawab bergantung pada tingkat kepuasan |
| Undercoverage, attrition, recall bias | Masing-masing satu simulasi singkat atau tabel ilustrasi (recall bias cukup dijelaskan di markdown) |

### 02 · Teknik Sampling (slide 17)
| Konsep | Contoh kode |
|---|---|
| Random sampling | `df.sample(n, random_state=...)` |
| Systematic sampling | Ambil tiap baris ke-k (`df.iloc[start::k]`) |
| Stratified sampling | `groupby('provinsi').sample(frac=...)` secara proporsional |
| Cluster sampling | Pilih acak beberapa "sekolah", ambil seluruh siswanya |
| Perbandingan | Ulangi tiap teknik 500 kali, bandingkan bias dan sebaran estimasi rata-rata (boxplot) |

### 03 · Variabel Acak dan Fungsi Distribusi (slide 18–22)
| Konsep | Contoh kode |
|---|---|
| Sampel berbeda tiap percobaan | Ambil 5 sampel dari populasi yang sama, tampilkan $\bar{x}$ yang berbeda-beda |
| Variabel acak (dadu) | Simulasi lempar dadu 10 vs 10.000 kali |
| Diskrit vs kontinu | Jumlah kendaraan (Poisson) vs tinggi badan (Normal) |
| PMF | `scipy.stats.binom.pmf`, `poisson.pmf` dalam diagram batang |
| PDF | `norm.pdf`, `expon.pdf`, `uniform.pdf` dalam kurva. Tunjukkan bahwa $P(X = x) = 0$ untuk data kontinu |
| CDF | `binom.cdf` (fungsi tangga) vs `norm.cdf` (kurva mulus) |
| Galeri model distribusi | Grid plot: Bernoulli, Binomial, Poisson, Geometric, Normal, Exponential, Uniform, Gamma, Beta, Log-Normal |

### 04 · Distribusi Sampling dan Central Limit Theorem (slide 23–24)
| Konsep | Contoh kode |
|---|---|
| Distribusi data vs distribusi sampling | Histogram tinggi 100 orang vs histogram 1.000 rata-rata sampel |
| CLT | Populasi miring (eksponensial), seragam, dan bimodal. Plot distribusi $\bar{x}$ untuk n = 2, 5, 30, 100 |
| Standard error | Bandingkan std dari $\bar{x}$ hasil simulasi dengan $\sigma/\sqrt{n}$ |
| Batasan CLT (pengayaan) | Distribusi Cauchy: rata-rata tidak pernah "normal" karena variansnya tak hingga |
| Interaktif (opsional) | Slider `ipywidgets` untuk n dan bentuk populasi |

### 05 · Studi Kasus Pizza Express (slide 25–33)
| Konsep | Contoh kode |
|---|---|
| Data diskrit dan kontinu | Bangkitkan 100 pesanan: jumlah pizza (diskrit) dan waktu pengantaran (Uniform(10, 30)) |
| PMF dari data | Tabel frekuensi → probabilitas. Jawab "Peluang memesan 2 pizza?" |
| Visualisasi PMF | Diagram batang |
| PDF Uniform(10, 30) | $f(y) = 1/20$, plot, luas area 10–30 = 1 |
| CDF diskrit | $F_X(2) = P(X \le 2)$ dan langkah penjumlahannya |
| CDF kontinu | $F_Y(18) = (18-10)/20 = 0{,}40$ secara analitik, dengan `scipy.stats.uniform`, dan secara empiris dari data |
| Interpretasi bisnis | Markdown: SLA, stok bahan baku |

### 05b · Studi Kasus GoSend Express (latihan mandiri)
| Konsep | Contoh kode |
|---|---|
| Data diskrit dan kontinu | Bangkitkan 100 pengiriman: jumlah paket (diskrit) dan waktu tempuh (Uniform(15, 45)) |
| PMF dari data | Tabel frekuensi → probabilitas. Jawab "Peluang kirim 2 paket?" |
| Visualisasi PMF | Diagram batang, perbandingan empiris vs teoretis |
| PDF Uniform(15, 45) | $f(t) = 1/30$, plot, luas area 15–45 = 1 |
| CDF diskrit | $F_T(3) = P(T \le 3)$ = peluang mengirim ≤ 3 paket |
| CDF kontinu | $F_Y(25) = (25-15)/30 = 0{,}333$ secara analitik, dengan `scipy.stats.uniform`, dan secara empiris dari data |
| Interpretasi bisnis | Markdown: alokasi armada (motor vs mobil), evaluasi SLA pengiriman |
| Insight tambahan | Diskusi tentang distribusi eksponensial untuk kedatangan order on-demand |

### 06 · Pengujian Hipotesis: Langkah 1–2 (slide 36–43)
| Konsep | Contoh kode |
|---|---|
| Motivasi | Oven baru: rata-rata waktu turun dari 20 ke 18 menit. Simulasikan bahwa selisih sebesar itu bisa muncul hanya karena kebetulan |
| Merumuskan $H_0$ / $H_a$ | Contoh tinggi pria vs wanita: $\mu_1 = \mu_2$ vs $\mu_1 \ne \mu_2$. Variasi one-tailed |
| Pengumpulan data | Definisi populasi, sampling, ukuran sampel (power analysis dengan `statsmodels.stats.power.TTestIndPower`), pembersihan data (missing value, outlier) |
| Representatif, reliabel, valid | Contoh alat ukur tidak reliabel (noise besar) dan dampaknya pada hasil |

### 07 · Memilih Metode Uji Statistik (slide 44–46)
| Konsep | Contoh kode |
|---|---|
| Cek normalitas | Histogram, Q-Q plot, `stats.shapiro` |
| One-sample t-test | `stats.ttest_1samp`: rata-rata waktu antar vs standar 20 menit |
| Two-sample (independen) | `stats.ttest_ind` (Welch): cabang A vs cabang B |
| Paired t-test | `stats.ttest_rel`: penjualan sebelum vs sesudah promosi |
| One-way ANOVA | `stats.f_oneway`: 3 jenis obat diet |
| Two-way ANOVA | `statsmodels` `ols` + `anova_lm`: obat × olahraga |
| Non-parametrik | Mann-Whitney, Wilcoxon, Kruskal-Wallis, Chi-square (`chi2_contingency`) |
| Fungsi bantu "pohon keputusan" | `pilih_uji(normal, jumlah_grup, berpasangan)` yang mengembalikan nama uji yang disarankan |

### 08 · Statistik Uji, p-value, Keputusan, dan Pelaporan (slide 47–50)
| Konsep | Contoh kode |
|---|---|
| Statistik uji | Hitung t-score secara manual, lalu cocokkan dengan hasil `scipy` |
| p-value | Visualisasi area ekor (two-tailed) pada kurva t |
| Miskonsepsi p-value | Simulasi: saat $H_0$ benar, p-value berdistribusi seragam |
| Keputusan dengan $\alpha$ | Fungsi `keputusan(p, alpha=0.05)` |
| Menyajikan temuan | Studi kasus nilai ujian (batas lulus 75, metode baru). Laporkan t, p, effect size (Cohen's d), dan proporsi lulus 55% → ~70–75% |
| Signifikansi praktis vs statistik | n sangat besar membuat selisih 0,1 poin "signifikan" |

### 09 · Error Tipe I dan II (slide 51)
| Konsep | Contoh kode |
|---|---|
| Tabel keputusan 2×2 | Tabel markdown dan heatmap |
| Type I error | Simulasi 10.000 uji saat $H_0$ benar, proporsi tolak ≈ $\alpha$ |
| Type II error dan power | Simulasi saat $H_0$ salah. Hitung $\beta$ dan power = $1 - \beta$ |
| Trade-off | Kurva power terhadap n, effect size, dan $\alpha$ |

### 10 · Hands-on: A/B Test Engagement Fitur Baru (slide 52)
Alur lengkap enam langkah dalam satu kasus: data sintetis pengguna kontrol vs treatment (durasi sesi) → EDA → $H_0$/$H_a$ → cek asumsi → t-test Welch dan Mann-Whitney sebagai pembanding → p-value dan keputusan → laporan untuk stakeholder.
Catatan: notebook ini **pelengkap** Colab resmi di slide 52, bukan pengganti.

### 10b · Hands-on: A/B Test Metode Belajar (latihan mandiri — domain pendidikan)
| Konsep | Contoh kode |
|---|---|
| Konteks bisnis | Platform bimbel online menguji metode interaktif (video + kuis adaptif) vs konvensional (teks + latihan) |
| Generate data | Nilai ujian sintetis: kontrol ~ Normal(65, 10), treatment ~ Normal(71, 10), n=200 per grup |
| EDA | Boxplot, histogram, `describe()`, violin plot perbandingan |
| Rumuskan hipotesis | $H_0: \mu_{\text{interaktif}} = \mu_{\text{konvensional}}$, $H_a: \mu_{\text{interaktif}} > \mu_{\text{konvensional}}$ |
| Cek asumsi | Shapiro-Wilk, Levene, Q-Q plot |
| Uji statistik | Independent t-test (Welch), Mann-Whitney U |
| Effect size | Cohen's d, confidence interval selisih mean |
| Keputusan & laporan | Markdown terstruktur untuk stakeholder (kepala sekolah/kepala kurikulum) |
| Diskusi domain | Biaya implementasi, skalabilitas, potensi bias (Hawthorne effect, selection bias) |

### 11 · Pendekatan Statistik Komputasi (slide 53)
| Konsep | Contoh kode |
|---|---|
| Bootstrapping | Resampling manual untuk CI rata-rata atau median, dibandingkan dengan `scipy.stats.bootstrap` |
| Permutation test | Acak label grup A/B, bangun distribusi null, hitung p-value. Bandingkan dengan `stats.permutation_test` dan t-test |
| Simulasi Monte Carlo | Estimasi $\pi$, lalu peluang total waktu pengantaran Pizza Express > 45 menit (masak + antar) |
| Mengapa "modern" | Markdown: tidak bergantung pada asumsi distribusi, cocok untuk sampel kecil |

## 4. Catatan ketidaksesuaian di slide (diperbaiki di notebook)

Notebook akan mengikuti versi yang benar dan menambahkan catatan singkat bila berbeda dari slide:

| Slide | Masalah | Penanganan di notebook |
|---|---|---|
| 9 (notes) | Notes menyebut "di ILT ini kita hanya mempelajari probabilitas", padahal ILT 7 membahas statistik | Diabaikan |
| 23 (notes) | Distribusi data disebut "Population Distribution" | Pakai istilah *data/sample distribution* vs *sampling distribution* |
| 24 | "Tidak peduli apa pun bentuk populasinya" | Tambahkan syarat varians terbatas (contoh Cauchy). n ≥ 30 disebut *rule of thumb* |
| 29 | Teks interpretasi berbahasa Inggris | Ditulis ulang dalam bahasa Indonesia |
| 32 vs notes | Slide: $F_X(2) = 0{,}10 + 0{,}40 = 0{,}50$. Notes: menjumlahkan sampai 3 pizza = 0,80 | Ikuti slide ($P(X \le 2)$). Tabel PMF di gambar slide perlu dicek ulang dan dijadikan acuan nilai |
| 45–46 | "Data harus normal" | Diperjelas: asumsinya pada distribusi sampling/residual. Untuk n besar, CLT membantu |
| 47 | "seberapa jauh data Anda menyimpan" | Ditulis "menyimpang" |
| 49 | Kotak kanan bertanda $\alpha$ pada kedua kondisi | p ≤ α → tolak $H_0$; p > α → gagal tolak |
| 51 (notes) | Kalimat Type I/II terpotong dan tertukar | Ditulis ulang |

## 5. Urutan pengerjaan

1. Setup: `requirement.yaml`, `README.md`, folder `notebooks/`. **(selesai)**
2. Notebook 00–05 (Section 1: Variabel Acak, Populasi, dan Sampel).
3. Notebook 05b (Latihan mandiri studi kasus GoSend Express).
4. Notebook 06–10 (Section 2: Pengujian Hipotesis).
5. Notebook 10b (Latihan mandiri A/B test domain pendidikan).
6. Notebook 11 (Statistik Komputasi).
6. Verifikasi: jalankan semua notebook dari awal dengan `jupyter nbconvert --to notebook --execute` di env `python312`. Pastikan tidak ada error dan seluruh plot muncul.
7. Review bahasa: konsistensi istilah dan kesesuaian dengan level S1.

## 6. Hal yang perlu dikonfirmasi

- **Tabel PMF Pizza Express** (slide 26–27, 32) hanya ada di gambar. Jika tidak tersedia, notebook akan memakai asumsi: 1 pizza 0,10 · 2 pizza 0,40 · 3 pizza 0,30 · 4 pizza 0,15 · 5 pizza 0,05 (konsisten dengan angka yang tertulis di slide).
- Apakah notebook perlu dibuat dalam dua versi (versi instruktur dengan output, dan versi mahasiswa dengan sel latihan kosong)?
