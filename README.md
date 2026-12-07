<div align="center">

# Who Dislikes Whom Across Friendship Groups
### Signed Networks of Spanish Adolescents

*Siapa Tidak Menyukai Siapa di Antara Kelompok Pertemanan pada Jaringan Relasi Bertanda Remaja Spanyol*

![Mata Kuliah](https://img.shields.io/badge/Mata%20Kuliah-Social%20Network%20Analysis-1f6feb)
![Kelompok](https://img.shields.io/badge/Kelompok-AJS-8957e5)
![Python](https://img.shields.io/badge/Python-NetworkX%203.4.2-3776AB?logo=python&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-Zenodo%207647000-0d8a72)
![Lisensi Data](https://img.shields.io/badge/Data-CC%20BY%204.0-lightgrey)

**Departemen Ilmu Komputer, Fakultas Ilmu Komputer dan Teknologi Informasi**
**Universitas Sumatera Utara**

</div>

---

## Ringkasan

Relasi negatif antarsiswa jarang dicatat dalam studi jejaring sosial, padahal relasi ini membentuk dinamika sosial di sekolah. Proyek ini melanjutkan studi Ruiz-García dkk. (2023, *PNAS*), yang menunjukkan bahwa tanda relasi (positif atau negatif) dapat diprediksi dari **triadic influence**. Studi tersebut belum melihat **kelompok pertemanan** di dalam sekolah. Proyek ini mengisi celah itu.

Kami menganalisis dua jaringan bertanda dari sekolah menengah di Spanyol: **t6** sebagai jaringan utama (534 siswa) dan **t1** sebagai replikasi (409 siswa). Kelompok pertemanan dibentuk dengan algoritma **Louvain** pada relasi positif, sedangkan kelas formal dipakai sebagai pembanding. Setiap hipotesis diuji terhadap **null model pengacakan tanda berstrata**. Analisis yang direncanakan (*planned*) dipisahkan dari analisis lanjutan (*exploratory*).

---

## Anggota Kelompok

| No | Nama | NIM |
|:--:|---|:--:|
| 1 | Nasywa Zavira Lubis | 241401006 |
| 2 | Tariq Rahmadari | 241401021 |
| 3 | M. Rizky Fadhillah | 241401055 |
| 4 | Dewi Fortuna Halim | 241401066 |
| 5 | Edric Roland Li | 241401079 |

**Dosen pengampu:** Mauliana, S.Kom., M.Sc.

---

## Pertanyaan Penelitian dan Jawaban

| RQ | Pertanyaan | Jawaban Singkat |
|:--:|---|---|
| **RQ1** | Apakah relasi negatif lebih sering terjadi **antar** kelompok pertemanan daripada **di dalam** kelompok, melebihi yang dihasilkan struktur kelas formal? | **Sebagian didukung.** Pada analisis *planned*, hanya t1 yang mendukung. Pada analisis *exploratory*, kedua sekolah mendukung, terutama di antara teman sekelas. |
| **RQ2** | Apakah siswa yang menerima banyak relasi negatif berada di **pinggiran** (*periphery*) kelompok pertemanannya? | **Lemah dan tidak kokoh.** Sebagian besar korelasi pada analisis *planned* bersifat mekanis. Pada analisis *exploratory*, korelasinya kecil dan melemah setelah aktivitas memberi rating dikontrol. |
| **RQ3** | Apakah triadic influence tetap akurat memprediksi tanda relasi yang **melintasi batas** kelompok? | **Tetap akurat.** Balanced accuracy di batas kelompok hanya turun sekitar 0.02–0.06, dan tidak turun sama sekali pada t1. |

---

## Dataset

| | |
|---|---|
| **Sumber** | Ruiz-García dkk. (2023), *Triadic influence as a proxy for compatibility in social relationships* |
| **Repositori** | [Zenodo, DOI 10.5281/zenodo.7647000](https://zenodo.org/records/7647000) |
| **Lisensi** | CC BY 4.0 |
| **Isi** | 13 jaringan bertanda berarah dari survei siswa sekolah menengah di Spanyol |
| **Skala rating** | Sangat baik (+2), baik (+1), buruk (−1), sangat buruk (−2) |
| **Atribut siswa** | Jenis kelamin, tingkat (*Curso*), kelas (*Grupo*), CRT, dan prososialitas |

Proyek ini memakai dua dari 13 jaringan tersebut:

| Karakteristik | t6 (utama) | t1 (replikasi) |
|---|:--:|:--:|
| Siswa | 534 | 409 |
| Tingkat / kelas formal | 4 / 18 | 3 / 21 |
| Relasi yang dirating | 12,812 | 8,557 |
| Relasi positif / negatif | 11,024 / 1,788 | 7,302 / 1,255 |
| Proporsi relasi negatif | 14.0% | 14.7% |
| Relasi lintas tingkat | 3.7% | 14.7% |

---

## Alur Analisis

```mermaid
flowchart LR
    A[Data mentah<br/>13 jaringan Zenodo] --> B[Preprocessing<br/>8 langkah]
    B --> C[Graf bertanda<br/>t6 dan t1]
    C --> D[Kelompok pertemanan<br/>Louvain pada relasi positif]
    D --> E[RQ1<br/>Relasi negatif di batas kelompok]
    D --> F[RQ2<br/>Posisi siswa penerima]
    C --> G[RQ3<br/>Triadic influence]
    D --> G
    E & F & G --> H[Null model<br/>pengacakan tanda berstrata]
```

**Preprocessing** terdiri atas delapan langkah: standarisasi kolom, validasi integritas edge, validasi tipe dan domain atribut, penanganan nilai hilang, pemeriksaan kualitas respons survei, klasifikasi dyad dan tanda relasi, penambahan atribut edge, dan konstruksi graf.

**Metode utama**

- **Deteksi komunitas:** Louvain pada graf positif tak berarah. Analisis *planned* menjalankannya pada seluruh sekolah, sedangkan analisis *exploratory* menjalankannya per tingkat. Kestabilan partisi diukur dengan ARI dari 100 seed.
- **Null model:** tanda relasi diacak 1,000 kali di dalam strata (tingkat dan kelas), sehingga struktur kelas formal tetap terjaga.
- **Posisi periferal:** z-score derajat di dalam komunitas, *participation coefficient*, *share of friends*, *closeness centrality*, dan *k-core*. Asosiasinya diukur dengan korelasi Spearman parsial.
- **Triadic influence:** *I = W²*. Tanda relasi diprediksi dengan regresi logistik ber-*class weight* seimbang, dengan pembagian data latih/uji 80/20 sebanyak 20 kali. Kelompok pertemanan dibentuk ulang dari data latih saja, sehingga tidak ada kebocoran informasi dari data uji.

---

## Hasil Utama

### RQ1: Relasi Negatif yang Melintasi Batas Kelompok (%)

| Analisis | Cakupan | Negatif (observasi) | Negatif (acak) | p |
|---|---|:--:|:--:|:--:|
| *Planned*, satu sekolah | t6, semua relasi | 2.1 | 3.7 | 1.000 |
| | t1, semua relasi | **48.4** | 40.1 | ≤ 0.001 |
| *Exploratory*, per tingkat | t6, semua relasi | **61.9** | 52.3 | ≤ 0.001 |
| | t6, teman sekelas | **27.2** | 4.0 | ≤ 0.001 |
| | t1, semua relasi | **64.5** | 60.3 | 0.006 |
| | t1, teman sekelas | **34.9** | 16.9 | ≤ 0.001 |

> Pada analisis *planned*, komunitas t6 hampir identik dengan tingkat (ARI = 0.995), sehingga sangat sedikit relasi yang melintasi batas kelompok. Setelah komunitas dideteksi per tingkat, relasi negatif melintasi batas kelompok jauh lebih sering daripada yang diharapkan, terutama di antara teman sekelas.

### RQ2: Korelasi Parsial antara Relasi Negatif yang Diterima dan z di Dalam Komunitas

| Analisis | t6 | t1 |
|---|:--:|:--:|
| *Planned* (proporsi negatif) | −0.442 | −0.328 |
| *Planned*, rata-rata hasil acak | −0.197 | −0.165 |
| *Exploratory*, kontrol rating yang diterima | −0.132 (p = 0.008) | −0.211 (p ≤ 0.001) |
| *Exploratory*, kontrol rating yang diterima dan diberikan | −0.092 (p = 0.045) | −0.140 (p = 0.065) |

> Sebagian besar korelasi pada analisis *planned* juga muncul pada data acak, sehingga bersifat mekanis. Siswa yang menerima banyak relasi negatif memang punya sedikit lebih sedikit teman di kelompoknya sendiri, tetapi mereka tidak berada *di antara* kelompok.

### RQ3: Balanced Accuracy Triadic Influence (rata-rata ± SD, 10 pembagian data)

| Versi | t6 di dalam | t6 antar | t1 di dalam | t1 antar |
|---|:--:|:--:|:--:|:--:|
| *Paper*, per tingkat | 0.866 ± 0.017 | 0.807 ± 0.011 | 0.828 ± 0.023 | 0.824 ± 0.017 |
| *Strict*, per tingkat | 0.826 ± 0.024 | 0.805 ± 0.012 | 0.790 ± 0.022 | 0.803 ± 0.017 |
| Pembanding: kelas formal | 0.877 ± 0.013 | 0.811 ± 0.013 | 0.813 ± 0.036 | 0.855 ± 0.012 |

> Replikasi paper rujukan berhasil: balanced accuracy pada data gabungan mencapai **0.868 ± 0.004**, sesuai dengan sekitar 86% yang dilaporkan paper rujukan. Akurasi di batas kelompok tetap sekitar 0.80–0.82.

---

## Isi Repositori

```
AJS_NgikutAja/
├── Project_Milestone_AJS_MAIN.ipynb   # Notebook lengkap proyek
└── README.md
```

**Struktur notebook**

| Bagian | Isi |
|:--:|---|
| 1 | Problem framing: latar belakang, rumusan masalah, tujuan, ruang lingkup |
| 2 | Pengenalan dataset: sumber, cara pengumpulan, struktur berkas, etika |
| 3 | Pengumpulan data, profil 13 jaringan, dan pemilihan jaringan |
| 4–5 | Preprocessing 8 langkah dan laporan preprocessing |
| 6 | Kelompok pertemanan: Louvain satu sekolah dan per tingkat, kestabilan, perbandingan dengan kelas |
| 7 | RQ1: relasi negatif dan batas kelompok |
| 8 | RQ2: posisi siswa penerima relasi negatif dan status sosiometrik |
| 9 | RQ3: replikasi paper dan triadic influence di batas kelompok |
| 10 | Ringkasan hasil |

---

## Luaran Proyek

| Luaran | Keterangan |
|---|---|
| **Notebook** | `Project_Milestone_AJS_MAIN.ipynb`, berisi seluruh tahap dari problem framing sampai RQ3 |
| **Paper** | *Who Dislikes Whom Across Friendship Groups in Signed Networks of Spanish Adolescents*, format konferensi IEEE |

---

## Keterbatasan

- Datanya *cross-sectional*, sehingga seleksi ke dalam kelompok tidak bisa dipisahkan dari pengaruh sosial. Semua temuan bersifat asosiasi.
- Kedua jaringan berasal dari sekolah menengah di Spanyol, jadi hasilnya belum tentu berlaku untuk populasi lain.
- Dataset tidak memuat ukuran kesejahteraan siswa atau perundungan.
- Analisis *exploratory* dirancang setelah melihat data, sehingga temuannya perlu dikonfirmasi pada sekolah lain.

---

## Rujukan Utama

> A. Ruiz-García, J. Ozaita, M. Pereda, A. Alfonso, P. Brañas-Garza, J. A. Cuesta, and A. Sánchez, "Triadic influence as a proxy for compatibility in social relationships," *Proc. Natl. Acad. Sci. USA*, vol. 120, no. 13, Art. no. e2215041120, 2023.

Daftar rujukan lengkap ada di paper.

---

## Ucapan Terima Kasih

Terima kasih kepada Ruiz-García dkk. yang telah merilis dataset di bawah lisensi CC BY 4.0, dan kepada **Mauliana, S.Kom., M.Sc.**, dosen mata kuliah Social Network Analysis, atas bimbingannya selama proyek ini.

<div align="center">

---

**Kelompok AJS** · Social Network Analysis · Universitas Sumatera Utara · 2026

</div>
