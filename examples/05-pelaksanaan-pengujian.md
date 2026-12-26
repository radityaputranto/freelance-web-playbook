# 05 — Pelaksanaan dan Pengujian Proyek

[Indeks contoh](README.md) · [Template kosong](../docs/05-pelaksanaan-pengujian.md)

> Simulasi proyek INT-01 · Studio Sela Interior · Semua nama, bukti, hasil dan persetujuan dalam contoh ini fiktif.

<a id="bagian-1"></a>

## Jadwal dan tugas proyek

**INT-01 · 5–19 Juni 2026**. Dira mengelola pekerjaan, Nala menyetujui hasil. Semua tanggal dalam WIB.

| ID | Target | PIC | Bukti penyelesaian |
| --- | --- | --- | --- |
| T01 | 5 Juni | Bersama | WRS 1.0 dan SPK-026-01 |
| T02 | 8 Juni | Nala | Logo, tujuh foto, harga dan naskah |
| T03 | 11 Juni | Dira | SELA-UI-v2 disetujui |
| T04 | 16 Juni | Dira | Pratinjau v0.9 |
| T05 | 17–18 Juni | Bersama | QA ulang v0.9.1 dan UAT |
| T06 | 19 Juni | Bersama | Pelunasan, v1.0.0 dan BAST |

Seluruh tugas selesai. T04 menunggu persetujuan T03. Rilis menunggu hasil T05 dan konfirmasi pembayaran.

<a id="bagian-2"></a>

## Notulen dan progres

**10 Juni, 10.00–10.30 WIB** — Nala dan Dira meninjau rancangan ponsel.

| Keputusan | Alasan | Tindak lanjut |
| --- | --- | --- |
| Naikkan posisi harga | Pengunjung memindai kartu sebelum membaca detail | Dira kirim versi 2 pada 11 Juni |
| Perjelas tombol tutup | Ikon saja kurang jelas | Dira tambah teks dan uji keyboard |
| Pertahankan enam foto | Tambahan proyek belum berizin | Nala konfirmasi pilihan akhir 11 Juni |

**Laporan kepada Nala, 16 Juni.** Keenam bagian sudah tersedia pada pratinjau v0.9. Silakan cocokkan harga dan foto dengan katalog studio. Kami menunggu konfirmasi nomor tujuan sebelum pengujian 17 Juni.

<a id="bagian-3"></a>

## Revisi dan perubahan lingkup

| Permintaan | Klasifikasi | Dampak | Keputusan |
| --- | --- | --- | --- |
| RV-01 · 10 Juni | Posisi harga dan label tutup | 1 putaran, Rp0 | Disetujui 11 Juni |
| CR-02 · 12 Juni | Kalkulator ukuran dan material | Tambahan 8 jam, Rp1.000.000 dan 2 hari kerja | Nala menunda 12 Juni |
| BUG-03 · 17 Juni | Fokus hilang setelah menutup foto | Perbaikan AC-02 tanpa biaya | Lulus uji ulang 18 Juni |

Rumus kalkulator belum disepakati. Dira mempertahankan tombol konsultasi untuk estimasi khusus. Kontrak tetap Rp4.000.000, rilis 19 Juni. Satu putaran revisi tersisa sampai penerimaan.

<a id="bagian-4"></a>

## Pemeriksaan kualitas internal

**Simulasi QA, 17–19 Juni.** Dira menguji Chrome desktop dan Android serta Safari iPhone. Semua hasil berikut merupakan contoh pelaporan.

| Uji | Observasi | Hasil |
| --- | --- | --- |
| Navigasi | Lima anchor dan logo menuju judul yang benar | Lulus |
| FR-01 | Tiga draf layanan dan satu draf umum benar | Lulus |
| FR-02 | Esc menutup foto tetapi fokus sempat kembali ke awal halaman | Gagal v0.9, lulus v0.9.1 |
| FR-03 | Enter membuka dan menutup lima jawaban | Lulus |
| FR-04 | Satu klik Dapur menghasilkan satu event, tanpa isi pesan | Lulus |
| Formulir | Tidak termasuk WRS | Tidak berlaku |
| Responsif | Tidak ada luapan di 360, 768 dan 1440 px | Lulus |
| LCP simulasi 4G | 2,1 / 2,3 / 2,4 detik, median 2,3 | Lulus |
| Produksi | HTTPS, 404, metadata, indeks, foto dan kontak diperiksa 19 Juni | Lulus |

BUG-03 diperbaiki dengan menyimpan tombol pemicu dan mengembalikan fokus setelah dialog ditutup. Uji ulang dilakukan pada semua foto.

<a id="bagian-5"></a>

## Uji penerimaan klien

**UAT-01 · Nala Arum · 18 Juni · v0.9.1**

| Skenario | Hasil yang diamati | Keputusan |
| --- | --- | --- |
| Temukan dapur | Harga awal Rp12 juta terlihat | Lulus |
| Konsultasi | Nomor studio dan draf dapur benar | Lulus |
| Buka dan tutup foto | Fokus kembali ke foto Dago | Lulus |
| Periksa FAQ dan kontak | Area Bandung Raya dan jam operasional sesuai | Lulus |

Nala menyetujui tayang 19 Juni. Tidak ada hambatan terbuka. Dira menyimpan salinan rilis dan mencatat konfirmasi pelunasan sebelum publikasi.

[Lanjut ke Serah Terima dan Pemeliharaan](06-serah-terima.md)
