## Klasifikasi Malaria Berdasarkan Hematologi dan Rekomendasi Pemeriksaan Lanjutan di Sulawesi Tenggara

Proyek Final (UAS) Kecerdasan Buatan, Program Studi Informatika, Universitas Halu Oleo.
Metode: Gradient Boosting, KNN, Forward Chaining, dan Certainty Factor.

- Nama: La Ode Erlan Al Azham Are
- NIM: E1E125049
- Dosen pengampu: Rizal Adi Saputra, S.T., M.Kom.


## Latar belakang singkat
Malaria masih menjadi masalah kesehatan di Indonesia, dan diagnosis pastinya memerlukan pemeriksaan laboratorium (mikroskopis atau uji diagnostik cepat/RDT). Hasil darah lengkap (hematologi) sering sudah tersedia pada pasien demam dan memuat pola yang sering menyertai malaria, misalnya trombosit rendah. Proyek ini membangun sistem skrining awal yang menggabungkan model machine learning dengan aturan pakar untuk menilai tingkat kecurigaan malaria dan menyarankan pemeriksaan lanjutan. Sistem ini bukan alat diagnosis.

## Lima komponen sistem
| No | Komponen | Isi |
|---|---|---|
| 1 | Analisis masalah | Skrining awal malaria dari hasil hematologi dan gejala; pengguna: tenaga kesehatan atau petugas puskesmas |
| 2 | Model machine learning | Gradient Boosting dan KNN, pembagian data latih/uji 80:20, validasi silang 5-fold, GridSearchCV, confusion matrix, presisi, recall, F1, kurva ROC, pemeriksaan overfitting |
| 3 | Komponen AI klasik | 21 aturan IF-THEN (forward chaining berantai + certainty factor) yang memakai keluaran model ML sebagai premis |
| 4 | Etika dan keberlanjutan | Analisis bias, privasi, risiko salah prediksi, dan kaitan dengan SDG 3 |
| 5 | Aplikasi sederhana | Antarmuka Gradio di dalam notebook |

## Alur sistem
```
Data lab + gejala -> fakta -> Gradient Boosting & KNN -> aturan forward chaining + CF
-> tingkat kecurigaan (rendah / sedang / tinggi) -> rekomendasi pemeriksaan lanjutan -> aplikasi Gradio
```

## Isi repositori
| Berkas | Isi |
|---|---|
| `proyek_malaria_lengkap_revisi_v2.ipynb` | Seluruh proyek dalam satu notebook: EDA, pelatihan dan evaluasi ML, aturan FC + CF, uji skenario, dan aplikasi Gradio |
| `README.md` | Dokumen ini |
| `gambar/` | Grafik hasil (heatmap, ROC, confusion matrix, learning curve, tangkapan layar aplikasi) |


## Cara menjalankan
1. Buka https://colab.research.google.com lalu pilih File > Upload notebook, dan pilih `proyek_malaria_lengkap_revisi_v2.ipynb`.
2. Pilih Runtime > Run all.
3. Saat diminta, upload file CSV dataset (dari tautan Mendeley di atas).
4. Tunggu sampai sel terakhir menampilkan tautan Gradio, lalu buka tautan itu untuk mencoba aplikasi. Tautan bersifat sementara dan mati saat sesi Colab berhenti.


## Metode ringkas
- **Pembagian data:** 1.752 data latih dan 438 data uji (stratified, `random_state=42`).
- **Model ML:** Gradient Boosting dan KNN (dengan StandardScaler), parameter disetel dengan GridSearchCV pada data latih saja.
- **Aturan:** fakta diturunkan dari nilai lab (misalnya trombosit rendah, anemia) dan gejala; aturan memicu satu sama lain (forward chaining), dan CF digabung dengan rumus kombinasi standar. Probabilitas model ML dipakai sebagai premis aturan sehingga ML dan aturan bekerja dalam satu alur.
- **Rekomendasi:** dihasilkan oleh tahap forward chaining kedua berdasarkan tingkat kecurigaan dan tanda bahaya.

## Hasil (data uji, 438 pasien)

| Model | Akurasi | Presisi | Recall | F1 |
|---|---|---|---|---|
| Gradient Boosting | 0,765 | 0,721 | 0,846 | 0,778 |
| KNN | 0,724 | 0,682 | 0,813 | 0,742 |

- Pemeriksaan overfitting: Gradient Boosting F1 latih 0,856 vs F1 uji 0,778 (overfitting ringan sampai sedang). Skor latih KNN 1,000 adalah artefak `weights="distance"`; KNN dinilai dari validasi silang (F1 0,710) dan data uji (F1 0,742). Lihat kurva pembelajaran di notebook.

**Triase tingkat kecurigaan (data uji, gejala dikosongkan):**

| Tingkat | Jumlah | Positif sebenarnya | Persen positif |
|---|---|---|---|
| Rendah | 152 | 18 | 11,8% |
| Sedang | 185 | 118 | 63,8% |
| Tinggi | 101 | 78 | 77,2% |

**Uji skenario komponen aturan:** 8 dari 8 skenario lulus (tanda bahaya, rantai aturan, peringatan di luar rentang data, dan lainnya).
Aturan berbasis gejala tidak dapat dievaluasi dengan data karena dataset tidak memuat gejala; aturan itu diuji dengan skenario.



## Etika, keterbatasan, dan keberlanjutan
- **Bias dan generalisasi:** model dilatih dengan data dari Bangladesh dan belum divalidasi pada populasi Sulawesi Tenggara. Hasil tidak boleh dianggap berlaku langsung untuk populasi lokal.
- **Privasi:** data yang dipakai tidak memuat identitas pribadi. Jika sistem dipakai dengan data pasien nyata, data wajib dianonimkan sesuai UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.
- **Risiko salah prediksi:** kasus positif yang terlewat (*false negative*) lebih berbahaya daripada *false positive*. Karena itu sistem tidak pernah menyimpulkan "bukan malaria": kategori rendah tetap disertai saran konfirmasi bila ada demam atau paparan endemis. Pada data uji, kategori rendah masih berisi 18 pasien positif.
- **Aturan berbasis penilaian:** CF aturan gejala berasal dari penilaian, bukan dari data, dan perlu divalidasi oleh tenaga kesehatan. Ambang hematologi harus dicocokkan dengan pedoman dan jurnal.
- **Bukan alat diagnosis:** hasil hanya alat bantu skrining. Konfirmasi malaria tetap memerlukan mikroskopis atau RDT dan penilaian tenaga kesehatan.
- **SDGs:** tujuan 3 (Kehidupan Sehat dan Sejahtera), khususnya pengendalian penyakit menular.

## Pernyataan Penggunaan AI

- **Alat yang digunakan:** Claude (Anthropic) dan ChatGPT (OpenAI).
- **Bagian yang dibantu:** Penyusunan kerangka kode notebook, perancangan aturan berbasis Forward Chaining dan Certainty Factor, identifikasi dan perbaikan kesalahan kode (*debugging*), serta penyusunan README.
- **Proses verifikasi:** Seluruh kode dijalankan dan diuji ulang di Google Colab. Hasil evaluasi model dicocokkan dengan angka yang dicantumkan dalam laporan. Ambang batas dan referensi diperiksa kembali berdasarkan sumber aslinya. Saya juga mempelajari setiap bagian kode agar dapat memahami, menjelaskan, dan mempertanggungjawabkan implementasinya.


