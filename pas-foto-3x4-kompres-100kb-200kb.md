# Panduan Ubah Ukuran Foto 3 x 4 Online, Ganti Background Merah/Biru, & Kompres Foto/PDF 100KB–500KB (Tanpa Upload Server)

Referensi ringkas dimensi pixel 300 DPI, kode warna latar belakang resmi, serta batas ukuran file JPG dan PDF yang paling sering diminta pada portal pendaftaran di Indonesia (SSCASN CPNS, PPPK, SNBP, BUMN, ijazah, SKCK, dan lamaran kerja).

---

## 1. Standar Ukuran Pas Foto Resmi 300 DPI (cm, mm, & Pixel)

| Ukuran Pas Foto | Ukuran Cetak (cm) | Aktual (mm) | Resolusi 300 DPI (Pixel) | Rasio | Tool Browser Lokal (Tanpa Upload) |
| --- | --- | --- | --- | --- | --- |
| **Pas Foto 2x3** | 2 × 3 cm | 21,6 × 27,9 mm | **236 × 354 px** | 2:3 | [Tabel Ukuran Pas Foto](https://www.toolspraktis.id/tools/tabel-ukuran-pas-foto) |
| **Pas Foto 3x4 (3 x 4 cm)** | 3 × 4 cm | 27,9 × 38,1 mm | **354 × 472 px** | 3:4 portrait | [Ubah Ukuran Foto 3 x 4 Online](https://www.toolspraktis.id/tools/resize-foto-3x4-online) |
| **Pas Foto 4x6 (4 x 6 cm)** | 4 × 6 cm | 38,1 × 55,9 mm | **472 × 709 px** | 2:3 portrait | [Resize Foto 4x6 Online](https://www.toolspraktis.id/tools/resize-foto-4x6-online) |
| **Paspor / Visa Schengen** | 3,5 × 4,5 cm | 35 × 45 mm | **413 × 531 px** | 7:9 | [Tabel Ukuran Pas Foto 2x3, 3x4, 4x6 & Seri R](https://www.toolspraktis.id/tools/tabel-ukuran-pas-foto) |
| **Cetak Foto 2R** | 6 × 9 cm | 60 × 90 mm | **709 × 1063 px** | 2:3 | [Tabel Ukuran Pas Foto](https://www.toolspraktis.id/tools/tabel-ukuran-pas-foto) |

---

## 2. Kode Warna Background Pas Foto Resmi Indonesia

| Warna Latar Belakang | Kode Hex Acuan | Kegunaan Administrasi Umum | Tool Ganti Warna Lokal |
| --- | --- | --- | --- |
| **Merah Formal** | `#DB1514` | Pendaftaran SSCASN CPNS/PPPK, pas foto kelahiran tahun ganjil (KTP/arsip kependudukan) | [Ganti Background Pas Foto Online](https://www.toolspraktis.id/tools/ganti-background-pas-foto-online) |
| **Biru Formal** | `#0B63CE` | Pas foto kelahiran tahun genap, berkas ijazah tertentu, administrasi kampus & kerja | [Ganti Background Pas Foto Online](https://www.toolspraktis.id/tools/ganti-background-pas-foto-online) |
| **Putih Polos** | `#FFFFFF` | Pas foto paspor Indonesia (Ditjen Imigrasi), visa, dan beberapa portal beasiswa internasional | [Ganti Background Pas Foto Online](https://www.toolspraktis.id/tools/ganti-background-pas-foto-online) |

*Catatan:* Di halaman [Ganti Background Pas Foto Online](https://www.toolspraktis.id/tools/ganti-background-pas-foto-online), hasil gambar juga bisa langsung di-resize ke 4x6 (`472×709 px`), 3x4 (`354×472 px`), atau 2x3 (`236×354 px`) sebelum diunduh.

---

## 3. Batas Ukuran File Foto JPG & Dokumen PDF Portal Resmi

| Format | Target Ukuran Maksimal | Contoh Kebutuhan Portal | Tool Kompres Lokal (100% Di Browser) |
| --- | --- | --- | --- |
| **Foto JPG** | **<= 100 KB** | Portal kampus, form lamaran ringan, sertifikasi, verifikasi akun ketat | [Kompres Foto 100KB Online](https://www.toolspraktis.id/tools/kompres-foto-100kb-online) |
| **Foto JPG** | **<= 200 KB** | Pas foto & lampiran foto portal SSCASN CPNS, PPPK, dan rekrutmen BUMN | [Kompres Foto 200KB Online](https://www.toolspraktis.id/tools/kompres-foto-200kb-online) |
| **Foto KTP JPG** | **<= 500 KB** *(ideal 200–450 KB)* | Verifikasi e-KTP bank digital, fintech, dompet digital, dan portal pemerintah | [Kompres Foto KTP 500KB Online](https://www.toolspraktis.id/tools/kompres-ktp-500kb-online) |
| **Dokumen PDF** | **<= 200 KB** *(204.800 byte)* | Scan e-KTP PDF, surat pernyataan ketat, formulir beasiswa / SNBT | [Kompres PDF 200KB Online](https://www.toolspraktis.id/tools/kompres-pdf-200kb-online) |
| **Dokumen PDF** | **<= 500 KB** | Surat lamaran, SKCK, surat pernyataan bermeterai, KTP PDF SSCASN/BUMN | [Kompres PDF 500KB Online](https://www.toolspraktis.id/tools/kompres-pdf-500kb-online) |
| **Dokumen PDF** | **<= 1 MB** | Scan ijazah, transkrip nilai, dan dokumen multi-halaman | [Kompres PDF 1MB Online](https://www.toolspraktis.id/tools/kompres-pdf-1mb-online) |

---

## 4. Arsitektur Privasi: Kenapa Diproses 100% Lokal di Browser?

Dokumen identitas seperti foto KTP, swafoto/pas foto wajah, SKCK, ijazah, dan surat lamaran sangat berisiko bila diunggah ke server pihak ketiga yang tidak diketahui kebijakan retensinya.

Semua utilitas di [**Tools Praktis**](https://www.toolspraktis.id) memproses gambar dan PDF sepenuhnya di sisi klien (*client-side*) menggunakan Web API standar (`HTMLCanvasElement.toBlob()` untuk resize & kompresi JPG bertahap, serta `pdf-lib` dengan *Object Streams* & pembersihan metadata untuk PDF). Teks vektor di CV dan surat lamaran tetap tajam terbaca oleh sistem ATS, tanpa watermark, dan file tidak pernah keluar dari perangkat pengguna.

Kembali ke daftar utama: [README.md](./README.md)
