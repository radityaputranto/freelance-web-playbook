[← Beranda](../README.md)

# Kebutuhan Klien dan Spesifikasi Website

> 🔴 **Isi atau sesuaikan** bagian bertanda merah. Ganti seluruh isian dalam kurung siku dan hapus penandanya setelah selesai.

[1. Brief dan kebutuhan klien](#bagian-1) · [2. Peta dan jumlah halaman](#bagian-2) · [3. Susunan halaman dan konten](#bagian-3) · [4. Alur pengunjung dan fitur](#bagian-4) · [5. Formulir dan integrasi](#bagian-5) · [6. Kesiapan konten dan kualitas](#bagian-6) · [7. Persetujuan spesifikasi](#bagian-7)

<a id="bagian-1"></a>

## Brief dan kebutuhan klien

Isi bersama PIC saat konsultasi. Tulis “belum diputuskan” untuk hal yang masih perlu dibahas.

### Identitas proyek

| Informasi | Jawaban klien |
| --- | --- |
| Usaha dan produk utama | 🔴 **[nama dan penawaran]** |
| PIC dan pemberi persetujuan | 🔴 **[nama, jabatan, kontak]** |
| Target pelanggan | 🔴 **[siapa dan kebutuhan]** |
| Sumber kunjungan | 🔴 **[iklan, pencarian, media sosial]** |
| Anggaran dan tenggat | 🔴 **[rentang dan tanggal]** |

### Tujuan bisnis

| Pertanyaan | Keputusan |
| --- | --- |
| Hambatan pelanggan saat ini? | 🔴 **[masalah]** |
| Apa tindakan utama pengunjung? | 🔴 **[kontak, order, reservasi]** |
| Bagaimana mengukur hasilnya? | 🔴 **[metrik, nilai awal dan target]** |
| Mengapa memilih usaha ini? | 🔴 **[keunggulan dan bukti]** |

Referensi situs 🔴 **[URL dan alasan]**. Materi yang belum tersedia 🔴 **[daftar dan PIC]**.

<a id="bagian-2"></a>

## Peta dan jumlah halaman

> 🔴 Sesuaikan contoh struktur, isi dan interaksi di bagian ini dengan proyek klien.

Contoh usaha interior memakai satu halaman dengan lima bagian. Ganti contoh sebelum meminta persetujuan.

### Sitemap satu halaman

PG-01 Beranda (/) → Pembuka → Layanan → Galeri → FAQ → Kontak

| Menu | Tujuan | Perilaku |
| --- | --- | --- |
| Layanan | /#layanan | Gulir ke S02 |
| Galeri | /#galeri | Gulir ke S03 |
| Kontak | /#kontak | Gulir ke S05 |

### Jika galeri menjadi halaman terpisah

| Induk | Halaman | Jumlah URL |
| --- | --- | --- |
| Beranda | PG-01 / | 1 |
| PG-01 | PG-02 /galeri | 1 |
| PG-02 | PG-03 🔴 **/galeri/[slug]** | 6 proyek = 6 URL |

Total contoh kedua adalah 8 URL dan 3 tata letak unik. Enam halaman detail memakai satu desain yang sama. Tautan dengan tanda # tidak menambah halaman.

### Keputusan proyek

URL konten 🔴 **[ ]**. Tata letak unik 🔴 **[ ]**. Halaman sistem 🔴 **[ ]**. Bahasa 🔴 **[ ]**. Jumlah bagian 🔴 **[ ]**. Header dan footer global 🔴 **[ ]**.

### Contoh situs dengan enam proyek

```mermaid
flowchart TD
    A["PG-01 Beranda"] --> B["PG-02 Galeri"]
    B --> C["Detail proyek 1"]
    B --> D["Detail proyek 2"]
    B --> E["Detail proyek 3 sampai 6"]
    C -.-> F["Satu tata letak detail"]
    D -.-> F
    E -.-> F
```

<a id="bagian-3"></a>

## Susunan halaman dan konten

> 🔴 Sesuaikan contoh struktur, isi dan interaksi di bagian ini dengan proyek klien.

PG-01   /   Beranda   /   Tujuan utama — membuka konsultasi

### Urutan dari atas ke bawah

| ID dan bagian | Isi yang diperlukan | Aksi |
| --- | --- | --- |
| S01 Pembuka | Judul, foto, manfaat | Ke S05 |
| S02 Layanan | 3 kartu layanan | Ke S05 |
| S03 Galeri | 6 foto dan caption | Perbesar foto |
| S04 FAQ | 5 tanya jawab | Buka jawaban |
| S05 Kontak | Nomor, jam kerja | Buka WhatsApp |

### Spesifikasi bagian baru

| Kolom | Isi untuk setiap bagian |
| --- | --- |
| ID dan posisi | 🔴 **PG-[ ]** / 🔴 **S[ ]** / urutan 🔴 **[ ]** |
| Tujuan dan pesan | 🔴 **[judul, naskah, jumlah item]** |
| Komponen | 🔴 **[ID, varian dan interaksi]** |
| Tombol | 🔴 **[teks, tujuan dan kondisi gagal]** |
| Ponsel dan desktop | 🔴 **[urutan, kolom, gambar]** |
| Konten kosong | 🔴 **[sembunyikan atau tampilkan alternatif]** |

Salin halaman ini untuk setiap tata letak. Catat variasi halaman yang memakai desain sama.

<a id="bagian-4"></a>

## Alur pengunjung dan fitur

> 🔴 Sesuaikan contoh struktur, isi dan interaksi di bagian ini dengan proyek klien.

Skenario UF-01 dimulai dari iklan dan berakhir ketika pengunjung bisa memulai percakapan.

### Alur konsultasi

Iklan → Beranda → Layanan → Konsultasi → Kontak → WhatsApp

| Kondisi | Respons website |
| --- | --- |
| Berhasil | Buka nomor bisnis dengan draf pesan |
| Aplikasi tidak tersedia | Tampilkan nomor yang bisa disalin |
| Pengunjung kembali | Pertahankan posisi di bagian kontak |

### Alur meninjau galeri

S03 → pilih foto → lihat keterangan → tutup → fokus kembali ke foto semula. Jika gambar gagal, pertahankan keterangan.

| Fitur | Pemicu | Hasil uji |
| --- | --- | --- |
| FR-01 Wajib | Klik Konsultasi | Nomor dan draf benar |
| FR-02 Wajib | Pilih foto | Pratinjau terbuka |
| FR-03 Pilihan | Tekan FAQ | Jawaban tampil |
| 🔴 **FR-[ ]** / 🔴 **[prioritas]** | 🔴 **[aksi]** | 🔴 **[hasil]** |

Catat klik tombol sebagai klik. Konfirmasi pengiriman pesan memerlukan bukti terpisah.

### Jalur konsultasi dan pemulihan

```mermaid
flowchart TD
    A[Iklan] --> B[Beranda]
    B --> C[Layanan]
    B --> D[Galeri]
    D --> E[Pratinjau foto]
    E -->|Tutup| D
    D --> F[Kontak]
    C --> F
    F --> G{WhatsApp terbuka?}
    G -->|Ya| H[Periksa draf pesan]
    G -->|Tidak| I[Salin nomor bisnis]
```

<a id="bagian-5"></a>

## Formulir dan integrasi

Gunakan bila klien membutuhkan formulir. Untuk situs yang hanya memakai WhatsApp, tandai bagian formulir tidak berlaku.

### Data yang diminta

| Kolom | Aturan | Pesan jika salah |
| --- | --- | --- |
| Nama | Wajib, 2–100 huruf | Masukkan nama |
| Email | Format email valid | Periksa alamat email |
| Layanan | Pilih satu | Pilih layanan |
| Pesan | 🔴 **[batas karakter]** | 🔴 **[pesan kesalahan]** |

Saat mengirim, cegah klik berulang. Tampilkan konfirmasi setelah berhasil. Bila gagal, pertahankan isian dan sediakan tombol coba lagi.

### Layanan pihak ketiga

| Integrasi | Tujuan | Pemilik dan uji |
| --- | --- | --- |
| WhatsApp | Konsultasi | 🔴 **[PIC dan nomor uji]** |
| Formulir | 🔴 **[penerima]** | 🔴 **[bukti penerimaan]** |
| Analitik | 🔴 **[event CTA]** | 🔴 **[bukti satu klik]** |
| 🔴 **[layanan lain]** | 🔴 **[data dikirim]** | 🔴 **[PIC dan cara uji]** |

Akses data 🔴 **[peran]**. Penyimpanan 🔴 **[lokasi dan durasi]**. Penghapusan 🔴 **[proses]**. Hindari menyalin kata sandi di sini.

<a id="bagian-6"></a>

## Kesiapan konten dan kualitas

Folder aset 🔴 **[tautan]**   /   Koordinator 🔴 **[nama]**   /   Batas materi 🔴 **[tanggal]**

### Daftar serah materi

| Aset | Jumlah dan format | PIC / status |
| --- | --- | --- |
| Logo dan warna | SVG, kode warna | 🔴 **[ ]** |
| Pembuka | 1 foto dan naskah | 🔴 **[ ]** |
| Layanan | 3 foto dan deskripsi | 🔴 **[ ]** |
| Galeri | 6 foto berizin | 🔴 **[ ]** |
| FAQ dan kontak | 5 jawaban, nomor | 🔴 **[ ]** |

Untuk setiap foto, catat sumber, izin pakai dan teks alternatif. Status dapat berupa ditunggu, diterima, revisi atau disetujui.

### Standar penerimaan

| Area | Kriteria lulus |
| --- | --- |
| Responsif | Tidak terpotong di 360, 768 dan 1440 px |
| Aksesibilitas | Navigasi keyboard dan fokus terlihat |
| SEO | Judul, H1, deskripsi, URL utama per halaman |
| Performa | 🔴 **[target, jaringan dan perangkat]** |
| Analitik | 🔴 **[nama event dan bukti uji]** |

Judul hasil pencarian 🔴 **[ ]**. Deskripsi 🔴 **[ ]**. Gambar berbagi 🔴 **[ ]**. Halaman yang tidak boleh diindeks 🔴 **[ ]**.

<a id="bagian-7"></a>

## Persetujuan spesifikasi

WRS 🔴 **[versi]**   /   Proyek 🔴 **[nama]**   /   Tanggal 🔴 **[ ]**

### Batas pekerjaan

| Termasuk | Tidak termasuk |
| --- | --- |
| 🔴 **[halaman dan bahasa]** | 🔴 **[halaman tambahan]** |
| 🔴 **[fitur yang disetujui]** | 🔴 **[fitur ditunda]** |
| 🔴 **[jumlah input konten]** | 🔴 **[produksi materi eksternal]** |

### Kriteria penerimaan

| ID | Langkah uji | Hasil wajib |
| --- | --- | --- |
| AC-01 / FR-01 | Tekan tombol S05 | Nomor sesuai brief |
| AC-02 / FR-02 | Tutup foto | Fokus kembali |
| 🔴 **AC-[ ]** / 🔴 **FR-[ ]** | 🔴 **[tindakan]** | 🔴 **[hasil]** |

Perubahan versi 🔴 **[tanggal, permintaan, dampak harga dan jadwal]**. Keputusan yang masih terbuka 🔴 **[PIC dan tenggat]**.

### Konfirmasi bersama

| Klien | Pengembang |
| --- | --- |
| 🔴 **[nama dan jabatan]** | 🔴 **[nama]** |
| 🔴 **[tanggal dan tanda tangan]** | 🔴 **[tanggal dan tanda tangan]** |

---

[← Profil, Portofolio dan Paket Layanan](01-profil-layanan.md) · [Beranda](../README.md) · [Proposal, Harga dan Perjanjian →](03-proposal-perjanjian.md)
