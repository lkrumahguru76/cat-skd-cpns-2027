# Simulasi CAT SKD CPNS 2027 — LKP Rumah Guru Sejahtera

Platform web simulasi **Computer Assisted Test (CAT) SKD CPNS 2027** berbasis HTML, Tailwind CSS, dan Vanilla JavaScript yang dirancang untuk membekali calon ASN dengan soal bernalar tingkat tinggi (**HOTS & Ultra-HOTS**), pengatur waktu standar BKN, koreksi otomatis, serta pembahasan terverifikasi.

---

## Fitur Utama

* **Dual Mode Pengerjaan:**
  * **Mode Ujian CAT:** Timer berjalan tanpa jeda, kunci jawaban dan pembahasan ditampilkan setelah ujian selesai.
  * **Mode Belajar:** Koreksi instan dan pembahasan langsung muncul setiap kali peserta memilih opsi jawaban, dilengkapi tombol *Jeda*.
* **Bank Soal Terverifikasi (60 Soal per Level):**
  * **Paket 1: HOTS Inti (`CORE`)** — 30 soal penalaran standar CAT SKD 2027 (C4–C5).
  * **Paket 2: Ultra-HOTS (`ULTRA`)** — 30 soal stimulus kompleks berbasis tabel, multi-teks, matriks SVG 3×3, transformasi spasial 2D, dan dilema multi-pihak (C5–C6).
  * **Marathon Gabungan (`ALL`)** — 60 soal gabungan Paket 1 dan Paket 2 untuk uji stamina CAT.
* **Subtes Lengkap:** TWK, TIU (termasuk Figural SVG), dan TKP (6 Aspek Resmi ASN BerAKHLAK, skala 1–5).
* **Penilaian & Analisis Otomatis:** Perhitungan *Passing Grade* proporsional, proyeksi skor skala BKN (maksimal 550), analisis penguasaan per topik, serta fitur cetak/simpan PDF dan salin ringkasan skor.
* **Navigasi & Aksesibilitas:** Panel navigasi nomor soal responsif (desktop & drawer mobile), penanda *Ragu-Ragu*, pengatur ukuran teks (`A-` / `A+`), mode gelap/terang (*Dark Mode*), serta pintasan keyboard (`A–E`, panah `←` / `→`).
* **Integrasi Portal & Iframe Otomatis:** Tombol **Portal** (`./index.html`) otomatis tersembunyi ketika halaman dibuka di dalam `iframe` workspace utama.

---

## Struktur Repositori

```text
├── .nojekyll        # Menonaktifkan pemrosesan Jekyll di GitHub Pages
├── README.md        # Dokumentasi proyek
├── index.html       # Portal terpadu simulasi CAT SKD CPNS 2027
├── level-1.html     # Simulasi Level 1
├── level-2.html     # Simulasi Level 2
└── level-3.html     # Simulasi Level 3 (60 Soal HOTS & Ultra-HOTS)
```

---

## Penyimpanan Data (`localStorage`)

Seluruh progres dan preferensi disimpan secara lokal di peramban pengguna tanpa memerlukan backend atau database:

| Key `localStorage` | Fungsi | Cakupan |
| :--- | :--- | :--- |
| `rgs_skd2027_profile` | Menyimpan Nama Peserta & Formasi Tujuan | Sinkron antar level |
| `rgs_skd2027_theme` | Menyimpan preferensi tema (`light` / `dark`) | Sinkron antar level |
| `rgs_skd2027_l3_history` | Menyimpan 10 riwayat skor terakhir Level 3 | Terisolasi per level |

---

## Cara Menjalankan & Deploy (GitHub Pages)

### 1. Penggunaan Lokal
Cukup ekstrak seluruh file dalam satu folder yang sama, lalu buka `index.html` atau `level-3.html` langsung di browser modern (Chrome, Edge, Firefox, atau Safari).

### 2. Deploy ke GitHub Pages
1. Unggah `.nojekyll`, `README.md`, `index.html`, dan file `level-*.html` ke root repositori GitHub Anda.
2. Buka menu **Settings → Pages** pada repositori.
3. Pada bagian **Build and deployment**, pilih:
   * **Source:** `Deploy from a branch`
   * **Branch:** `main` / `/ (root)`
4. Klik **Save** dan tunggu beberapa saat hingga situs aktif di `https://<username>.github.io/<nama-repo>/`.

> **Catatan:** File `.nojekyll` memastikan GitHub Pages menyajikan seluruh aset statis apa adanya tanpa proses kompilasi Jekyll.

---

## Lisensi & Atribusi

© 2027 **LKP Rumah Guru Sejahtera**. Dikembangkan untuk keunggulan kompetensi calon ASN Indonesia.
