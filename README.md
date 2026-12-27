# Freelance Web Playbook

Panduan dan template berbahasa Indonesia untuk mengelola proyek landing page dan website profil usaha, dari percakapan pertama sampai serah terima.

**Ada calon klien baru?** Buka [brief dan spesifikasi website](docs/02-spesifikasi-website.md). Mulai dengan tiga pertanyaan. Siapa pengunjungnya? Apa yang perlu mereka lihat? Tindakan apa yang harus mudah dilakukan?

**Contoh terisi** — [Studio Sela Interior](examples/README.md) mengikuti satu proyek landing page dari brief hingga pelunasan dan garansi.

**Surat untuk ditandatangani** — [Delapan template dokumen formal](dokumen%20formal/README.md) dari penawaran sampai serah terima.

## Peta dokumen

| Tahap | Dokumen | Hasil yang diharapkan |
| --- | --- | --- |
| 00 | [Pedoman Persetujuan Klien dan Tanda Tangan](docs/00-pedoman-persetujuan-klien.md) | Alur, penandatangan dan enam dokumen formal |
| 01 | [Profil, Portofolio dan Paket Layanan](docs/01-profil-layanan.md) | Paket yang sesuai kebutuhan klien |
| 02 | [Kebutuhan Klien dan Spesifikasi Website](docs/02-spesifikasi-website.md) | Jumlah halaman, urutan konten, alur dan kriteria penerimaan |
| 03 | [Proposal, Harga dan Perjanjian](docs/03-proposal-perjanjian.md) | Lingkup, harga, pembayaran dan tanggung jawab |
| 04 | [Desain, Prototipe dan Persetujuan](docs/04-desain-prototipe.md) | Tampilan desktop dan ponsel yang disetujui |
| 05 | [Pelaksanaan dan Pengujian Proyek](docs/05-pelaksanaan-pengujian.md) | Jadwal, riwayat perubahan, hasil QA dan persetujuan tayang |
| 06 | [Serah Terima dan Pemeliharaan](docs/06-serah-terima.md) | Akses, panduan pemilik dan batas garansi |
| 07 | [Panduan Operasional Internal](docs/07-operasional.md) | Estimasi biaya, catatan kas dan contoh kode |

## Alur proyek

```mermaid
flowchart TD
    A[Brief klien] --> B[Peta halaman dan spesifikasi]
    B --> C[Estimasi dan penawaran]
    C --> D{Lingkup disepakati?}
    D -->|Revisi| B
    D -->|Ya| E[Desain dan persetujuan]
    E --> F[Pengembangan dan QA]
    F --> G{Uji penerimaan klien}
    G -->|Perbaikan| F
    G -->|Lulus| H[Peluncuran dan serah terima]
    H --> I[Garansi dan pemeliharaan]
```

## Cara memakai template

1. Salin bagian yang diperlukan ke ruang kerja privat untuk setiap proyek. Ganti isian dalam tanda kurung siku dan hapus contoh yang tidak dipakai.
2. Gunakan ID yang sama dari spesifikasi sampai pengujian. Contoh `PG-01` (beranda) → `S05` (kontak) → `FR-01` (WhatsApp) → `AC-01` (nomor dan draf pesan benar).
3. Catat versi, tanggal dan pemberi persetujuan sebelum mengubah lingkup. Simpan tautan bukti bersama catatan proyek.
4. Bagikan hanya bagian yang relevan kepada klien. Pisahkan perhitungan internal, data pembayaran, kredensial dan materi rahasia dari repository ini.

Contoh usaha interior dan harga bersifat ilustratif. Perhitungan Markdown dilakukan manual. Sesuaikan draf perjanjian dengan kesepakatan kedua pihak sebelum ditandatangani.
