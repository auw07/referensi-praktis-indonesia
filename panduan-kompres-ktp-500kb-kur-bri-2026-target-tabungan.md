# Referensi Praktis 2026: Solusi Berkas e-KTP ≤500KB (0,5 MB), Anuitas KUR BRI 3%–9% & Target Tabungan Harian

Dokumen ini merangkum tiga acuan teknis yang paling sering dicari di Indonesia: arti pesan error batas ukuran berkas **500 KB (0,5 MB)** beserta cara kompresi lokal berbasis browser, perbandingan matematis cicilan **KUR Super Mikro 3% vs KUR Mikro 6%–9%** di BRI, serta tabel konversi **tabungan harian Rp5.000–Rp50.000/hari** ke target dana Rp2 juta–Rp10 juta.

---

## 1. Arti "Berkas Tidak Boleh Lebih dari 500 KB" & Kompresi Lokal e-KTP

Banyak portal pendaftaran (bank digital, e-wallet, CPNS/SSCASN, maupun formulir kampus) menolak foto e-KTP dengan pesan `"berkas tidak boleh lebih dari 500 KB"`.

- **Konversi ukuran:** `500 KB = 0,5 MB` (`512.000 byte`), sedangkan hasil kamera ponsel modern berkisar **2–5 MB**.
- **Dimensi fisik e-KTP:** `8,56 × 5,4 cm` (rasio ~`16:10`). Untuk menjaga NIK, nama, alamat, dan tanda tangan tetap tajam, dimensi ideal berada di **1000–1600 px** dengan format JPG **200–450 KB**.
- **Pemrosesan tanpa upload server:** Dengan memakai HTML5 `Canvas` (`HTMLCanvasElement.toBlob`) di sisi klien, gambar dikecilkan langsung di memori browser perangkat dan tetap dapat bekerja meskipun perangkat sedang dalam mode pesawat setelah halaman dimuat.

Rujukan tool interaktif & panduan lengkap:
- [Kompres & Resize Foto KTP ≤500KB Online Tanpa Upload Server](https://www.toolspraktis.id/tools/kompres-ktp-500kb-online)
- [Tips Kompres Scan KTP 500KB Agar Teks NIK Tetap Jelas](https://www.toolspraktis.id/panduan/cara-kompres-foto-ktp-500kb-tetap-terbaca)
- [Kompres Foto 200KB Online di HP (JPG/PNG Tajam)](https://www.toolspraktis.id/tools/kompres-foto-200kb-online)

| Rentang Ukuran File | Dimensi Piksel Ideal | Ketajaman Teks NIK | Kesesuaian Portal |
| :--- | :--- | :--- | :--- |
| `< 100 KB` | `< 900 px` | Berisiko pecah jika dipaksa | Hanya bila portal mewajibkan `≤100 KB` |
| `150–300 KB` | `1000–1400 px` | Tajam dan ringan | Bank digital, e-wallet, portal umum |
| `300–480 KB` | `1200–1600 px` | Sangat tajam | Portal batas `≤500 KB` (`0,5 MB`) |
| `> 500 KB` | Asli kamera (`2–5 MB`) | Tajam tapi ditolak | Muncul error batas `500 KB` |

---

## 2. Perbandingan Anuitas KUR BRI 2026: Super Mikro 3%, Mikro 6%, & Berulang 7%–9%

Perhitungan cicilan KUR BRI menggunakan rumus anuitas efektif bulanan `A = P · r · (1 + r)^n / ((1 + r)^n - 1)` dengan `r = bunga tahunan / 12` dan `n = tenor (bulan)`:

- **Plafon Rp10 juta (KUR Super Mikro 3% vs KUR Mikro 6%):**
  - Tenor `12 bulan`: **Rp846.937/bln** (bunga `3%`) vs **Rp860.664/bln** (bunga `6%`)
  - Tenor `36 bulan`: **Rp290.812/bln** (bunga `3%`) vs **Rp304.219/bln** (bunga `6%`)
- **Plafon Rp50 juta tenor 36 bulan (Pinjaman ke-1 s.d. ke-4):**
  - Pinjaman ke-1 (`6%`): **Rp1.521.097/bln**
  - Pinjaman ke-2 (`7%`): **Rp1.543.855/bln**
  - Pinjaman ke-3 (`8%`): **Rp1.566.818/bln**
  - Pinjaman ke-4 (`9%`): **Rp1.589.987/bln**
- Plafon `Rp100 juta` bunga `6%` tenor `60 bulan` = **Rp1.933.280/bln** (kategori KUR Mikro tanpa agunan tambahan selama usaha produktif aktif min. 6 bulan & lolos SLIK OJK).

Bandingkan skenario KUR vs pinjaman komersial Non-KUR & pegawai:
- [Tabel Angsuran KUR BRI 2026 Lengkap (Rp1 Jt–Rp500 Jt)](https://www.toolspraktis.id/tools/tabel-angsuran-kur-bri)
- [Tabel Pinjaman BRI Non-KUR 2026 (Kupedes & BRIGuna)](https://www.toolspraktis.id/tools/tabel-angsuran-bri-non-kur)
- [Tabel Angsuran BRIGuna Karya & Purna BRI](https://www.toolspraktis.id/tools/tabel-angsuran-briguna-bri)

---

## 3. Konversi Target Tabungan Harian (Rp10rb–Rp50rb/Hari)

Memecah target besar menjadi setoran harian memudahkan evaluasi arus kas (`1 bulan = 30 hari`, `1 tahun = 365 hari`, tanpa bunga):

| Setoran Harian | 2 Bulan (`60 hr`) | 1 Tahun (`365 hr`) | Target Rp2 Juta | Target Rp3 Juta | Target Rp5 Juta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Rp10.000/hari | Rp600.000 | Rp3.650.000 | `200 hr` (~6,7 bln) | `300 hr` (10 bln) | `500 hr` (~16,7 bln) |
| Rp15.000/hari | Rp900.000 | Rp5.475.000 | `134 hr` (~4,5 bln) | `200 hr` (~6,7 bln) | `334 hr` (~11,1 bln) |
| Rp20.000/hari | Rp1.200.000 | Rp7.300.000 | `100 hr` (~3,3 bln) | `150 hr` (5 bln) | `250 hr` (~8,3 bln) |
| Rp50.000/hari | Rp3.000.000 | Rp18.250.000 | `40 hari` | `60 hr` (2 bln) | `100 hr` (~3,3 bln) |

Alat simulasi interaktif:
- [Kalkulator Target Tabungan Harian & Bulanan](https://www.toolspraktis.id/tools/kalkulator-target-tabungan-bulanan)
- [Tabel Nabung 10rb, 15rb, 20rb & 50rb per Hari (Target s.d. Rp10 Juta)](https://www.toolspraktis.id/tools/tabel-nabung-10rb-20rb-per-hari)
