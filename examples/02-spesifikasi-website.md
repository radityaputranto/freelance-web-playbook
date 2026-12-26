# 02 — Kebutuhan Klien dan Spesifikasi Website

[Indeks contoh](README.md) · [Template kosong](../docs/02-spesifikasi-website.md)

> Simulasi proyek INT-01 · Studio Sela Interior · Semua nama, bukti, hasil dan persetujuan dalam contoh ini fiktif.

<a id="bagian-1"></a>

## Brief dan kebutuhan klien

**WRS 1.1 · 11 Juni 2026** — Studio Sela Interior melayani hunian di Bandung Raya. Nala Arum, pemilik studio, menjadi PIC materi dan pemberi persetujuan melalui proyek@sela.example. Dira Pagi menangani desain dan pengembangan.

| Pertanyaan | Jawaban Nala |
| --- | --- |
| Siapa calon pelanggan? | Pemilik rumah pertama yang sedang membandingkan jasa desain, dapur dan renovasi |
| Apa kendalanya? | Portofolio dan kisaran biaya tersebar di sorotan Instagram |
| Apa pembeda studio? | Desain dan pengerjaan ditangani satu tim, dengan rincian biaya sebelum produksi |
| Apa tindakan utama? | Membuka WhatsApp dengan jenis layanan, lokasi dan ukuran ruang |
| Anggaran dan tenggat | Maksimal Rp4.000.000, tayang 19 Juni 2026 sebelum promosi akhir pekan |

Target 30 hari pertama ialah 40 klik konsultasi dari 500 kunjungan (8%). Belum ada data awal. Studio menghitung percakapan yang benar-benar masuk secara terpisah.

<a id="bagian-2"></a>

## Peta dan jumlah halaman

Satu URL konten di `https://sela.example/`, satu tata letak, satu bahasa Indonesia, enam bagian, satu header dan satu footer. Halaman 404 bawaan hosting tidak didesain khusus.

```mermaid
flowchart TD
  A["PG-01 · Beranda /"] --> B["S01 · Pembuka"]
  B --> C["S02 · Layanan"]
  C --> D["S03 · Galeri"]
  D --> E["S04 · Proses"]
  E --> F["S05 · FAQ"]
  F --> G["S06 · Kontak"]
  C -->|Pilih layanan| H[WhatsApp]
  G --> H
```

Menu Layanan, Proyek, Proses, FAQ dan Kontak memakai anchor `#layanan`, `#proyek`, `#proses`, `#faq` dan `#kontak`. Logo kembali ke `#awal`. Enam foto dibuka di atas halaman yang sama.

<a id="bagian-3"></a>

## Susunan halaman dan konten

| ID | Naskah dan materi | Tindakan |
| --- | --- | --- |
| S01 | “Interior rumah yang mengikuti cara Anda hidup” · Bandung Raya · foto ruang keluarga | Konsultasi gratis → S06 |
| S02 | Desain per ruang mulai Rp1,5 juta, dapur Rp12 juta, renovasi Rp25 juta | Pilih layanan → WhatsApp |
| S03 | Dua foto masing-masing dari Rumah Dago, Dapur Buahbatu dan Apartemen Setiabudi | Buka foto dan keterangan |
| S04 | Konsultasi → survei → desain dan anggaran → produksi | Baca cakupan survei |
| S05 | Area, biaya konsultasi, durasi, perubahan desain, garansi furnitur | Buka jawaban |
| S06 | Senin–Sabtu 09.00–17.00 WIB · kontak@sela.example | Buka percakapan umum |

**Detail S02.** Tiga kartu berisi nama layanan, harga awal, cakupan dan tombol. Dapur mencakup kabinet bawah dan atas sesuai hasil survei. Harga akhir mengikuti ukuran serta material. Desktop tiga kolom, ponsel satu. Bila harga belum disetujui, ganti dengan “Minta estimasi” dan pertahankan tombol.

<a id="bagian-4"></a>

## Alur pengunjung dan fitur

```mermaid
flowchart LR
  A[Instagram] --> B[Beranda]
  B --> C{Sudah tahu layanan?}
  C -->|Ya| D[Pilih kartu]
  C -->|Belum| E[Galeri dan FAQ]
  E --> F[Kontak umum]
  D --> G{WhatsApp tersedia?}
  F --> G
  G -->|Ya| H[Periksa draf]
  G -->|Tidak| I[Gunakan email studio]
```

**UF-01** — Klik Dapur membuka draf “Halo Sela, saya ingin konsultasi dapur. Lokasi saya …, ukuran ruang ….” Pengunjung sendiri yang mengirim. Email tetap terlihat tanpa perlu mendeteksi apakah aplikasi terpasang.

**UF-02** — Pilih foto Dago, baca keterangan, tekan Esc dan kembali ke foto semula. Bila gambar gagal dimuat, keterangan tetap tersedia.

<a id="bagian-5"></a>

## Formulir dan integrasi

Tidak ada formulir, akun pengguna atau basis data pelanggan. Pengunjung mengisi lokasi dan ukuran sendiri di WhatsApp.

| Integrasi | Pemilik dan data | Cara uji |
| --- | --- | --- |
| WhatsApp Business | Nala · nomor bisnis disimpan dalam konfigurasi publik situs, disamarkan dalam contoh | Cocokkan penerima dan draf tanpa mengirim |
| Analitik | Nala · event `klik_konsultasi` dengan sumber tombol dan kode layanan | Satu klik menghasilkan satu event tanpa isi pesan |

Nala memiliki akses laporan. Tinjau agregat setelah 30 hari, simpan rekap bulanan selama 12 bulan lalu hapus. Kebijakan retensi penyedia ditinjau terpisah. Bila analitik gagal, tautan tetap berfungsi.

<a id="bagian-6"></a>

## Kesiapan konten dan kualitas

| Materi | Sumber dan izin | Status per 8 Juni |
| --- | --- | --- |
| Logo SVG, warna | Nala, merek studio | Disetujui |
| 1 foto utama dan 6 foto proyek | Nala, izin tayang di situs studio | Disetujui |
| Harga, tiga deskripsi, empat langkah | Nala, diringkas Dira | Disetujui |
| Lima jawaban FAQ dan kontak | Nala | Disetujui |

Contoh teks alternatif “Kabinet kayu terang berbentuk L di dapur Buahbatu”. Hilangkan metadata lokasi foto. Judul pencarian **Studio Sela Interior | Desain dan Renovasi Bandung**. Deskripsi “Lihat proyek hunian, biaya awal dan proses desain interior di Bandung Raya. Konsultasikan ruang Anda dengan Studio Sela.” Foto utama menjadi gambar berbagi. Situs produksi boleh diindeks, pratinjau tidak.

Target uji pada 360, 768 dan 1440 px tanpa gulir horizontal, fokus keyboard jelas, serta median LCP ≤ 2,5 detik dalam tiga pengujian seluler simulasi 4G.

<a id="bagian-7"></a>

## Persetujuan spesifikasi

| ID | Uji | Kriteria lulus |
| --- | --- | --- |
| AC-01 / FR-01 | Klik setiap layanan dan kontak umum | Tujuan benar dan empat draf sesuai konteks |
| AC-02 / FR-02 | Buka foto lalu tekan Esc | Foto tertutup, fokus kembali ke pemicu |
| AC-03 / FR-03 | Tekan Enter pada FAQ | Jawaban berubah dan status terbuka terbaca |
| AC-04 / FR-04 | Klik sekali di S02 | Satu event dengan kode layanan yang benar |

Termasuk enam bagian, optimasi tujuh foto, dua putaran revisi dan satu rilis. Tidak termasuk CMS, pemotretan, kalkulator biaya, halaman detail dan iklan.

Nala dan Dira menyetujui v1.0 pada 5 Juni. Versi 1.1 pada 11 Juni memindahkan harga ke atas deskripsi kartu tanpa perubahan biaya atau tenggat. [Catatan revisi](05-pelaksanaan-pengujian.md).

[Lanjut ke Proposal, Harga dan Perjanjian](03-proposal-perjanjian.md)
