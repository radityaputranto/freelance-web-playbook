[← Beranda](../README.md)

# Pedoman persetujuan klien dan tanda tangan

Gunakan pedoman ini untuk menentukan apa yang perlu disetujui, siapa yang menandatangani dan kapan pekerjaan bisa dilanjutkan. Lima dokumen cukup untuk alur standar. Tambahkan surat perubahan jika lingkup berubah.

[Alur Penandatanganan Dokumen](#alur-penandatanganan-dokumen) · [12 persetujuan](#siapa-yang-menandatangani) · [6 dokumen formal](#enam-dokumen-formal) · [Catatan keputusan](#catatan-keputusan)

## Alur Penandatanganan Dokumen

**Hijau** menunjukkan tanda tangan klien dan freelancer. **Biru** menunjukkan persetujuan klien saja. Tahap tanpa warna khusus memberi konteks waktu penandatanganan.

```mermaid
flowchart TD
    A[Konsultasi klien] --> B["Penawaran harga · Keduanya"]
    B --> C["SPK dan NDA bila perlu · Keduanya"]
    C --> D[Pembayaran DP]
    D --> E["Persetujuan kebutuhan dan lingkup · Keduanya"]
    E --> F["Persetujuan konten dan aset · Klien"]
    F --> G["Persetujuan desain · Klien"]
    G --> H[Pengembangan]
    H --> I{Ada perubahan lingkup?}
    I -->|Ya| J["Surat persetujuan perubahan · Keduanya"]
    J --> H
    I -->|Tidak| K["Persetujuan UAT · Keduanya"]
    K --> L[Pelunasan]
    L --> M["Izin tayang · Klien"]
    M --> N[Publikasi website]
    N --> O["Berita acara serah terima · Keduanya"]
    O --> P["Garansi dan pemeliharaan · Keduanya"]
    O --> Q["Izin portofolio opsional · Klien"]
    classDef bersama fill:#def4ed,stroke:#197361,color:#123830
    classDef klien fill:#e1eeff,stroke:#3266aa,color:#123460
    class B,C,E,J,K,O,P bersama
    class F,G,M,Q klien
```

Urutan pembayaran mengikuti SPK. Jika klien menolak tambahan, lanjutkan lingkup terakhir yang disetujui. Jika pengujian gagal, perbaiki dan uji ulang sebelum meminta izin tayang.

## Siapa yang menandatangani

“Keduanya” berarti wakil klien yang berwenang dan freelancer. Prioritas menunjukkan rekomendasi kerja. Sesuaikan dengan kesepakatan masing-masing proyek.

| Persetujuan | Penandatangan | Prioritas | Hal yang diperiksa |
| --- | --- | --- | --- |
| Penawaran harga | Keduanya | Disarankan | Harga, termin dan masa berlaku |
| Surat Perjanjian Kerja (SPK) | Keduanya | Utama | Hasil kerja, pembayaran, hak atas kode dan pembatalan |
| Kerahasiaan (NDA) | Keduanya | Kondisional | Data terbatas, akses dan masa kerahasiaan |
| Kebutuhan dan lingkup | Keduanya | Utama | Halaman, fitur, batas revisi dan kriteria penerimaan |
| Konten dan aset | Klien | Disarankan | Akurasi harga, naskah dan izin penggunaan foto |
| Desain | Klien | Utama | Versi desktop dan ponsel yang akan dibangun |
| Perubahan pekerjaan | Keduanya | Kondisional | Selisih biaya, tenggat dan lingkup baru |
| Uji penerimaan (UAT) | Keduanya | Utama | Hasil uji, temuan dan status perbaikan |
| Izin tayang | Klien | Disarankan | Domain, versi dan waktu publikasi |
| Serah terima (BAST) | Keduanya | Utama | Kode, akses, panduan dan tanggal penerimaan |
| Garansi dan pemeliharaan | Keduanya | Kondisional | Cakupan, durasi, biaya dan waktu respons |
| Izin portofolio | Klien | Disarankan | Materi dan kanal publikasi yang diizinkan |

[Buka delapan template surat untuk kedua pihak](../dokumen%20formal/README.md). NDA dan perjanjian garansi serta pemeliharaan tersedia terpisah untuk proyek yang membutuhkannya.

## Enam dokumen formal

Nomor surat di bawah berbeda dari nomor template. Kolom terakhir mengarah ke bahan penyusunnya.

| Surat | Waktu | Isi dan keputusan | Template |
| --- | --- | --- | --- |
| 1. Surat penawaran harga | Setelah konsultasi | Cantumkan harga, asumsi lingkup dan jadwal pembayaran. | [03](03-proposal-perjanjian.md) |
| 2. Surat perjanjian kerja | Sebelum mulai | Rujuk penawaran dan lingkup awal. Sertakan kerahasiaan dan garansi. Pisahkan NDA bila data rahasia dibagikan lebih awal. | [03](03-proposal-perjanjian.md) |
| 3. Persetujuan kebutuhan dan desain | Dua tahap | Tanda tangani lingkup sebelum desain. Minta persetujuan konten dan versi desain sebelum pengembangan. | [02](02-spesifikasi-website.md) dan [04](04-desain-prototipe.md) |
| 4. Persetujuan perubahan pekerjaan | Jika lingkup berubah | Catat permintaan, selisih biaya dan tanggal baru. Kerjakan tambahan setelah kedua pihak setuju. | [05](05-pelaksanaan-pengujian.md) |
| 5. Uji terima dan izin tayang | Setelah pengujian | Pisahkan hasil UAT dari izin publikasi. Klien menentukan versi, domain dan waktu tayang. | [05](05-pelaksanaan-pengujian.md) |
| 6. Berita acara serah terima | Sesudah tayang | Periksa akses bersama, catat awal garansi dan tawarkan izin portofolio secara terpisah. Pemeliharaan berbayar bersifat opsional. | [06](06-serah-terima.md) |

**Bedakan tiga keputusan.** Lulus UAT berarti fungsi sudah diterima. Izin tayang memberi persetujuan untuk menerbitkan situs. Izin portofolio menentukan apakah freelancer boleh menampilkan hasilnya di kanal sendiri. Biarkan klien memilih setiap izin secara terpisah.

## Catatan keputusan

Salin blok ini untuk setiap tahap. Ganti bagian 🔴 dan simpan bersama versi dokumen yang ditinjau.

| Isian | Catatan |
| --- | --- |
| Kode proyek dan nomor surat | 🔴 **[kode dan nomor]** |
| Tahap dan versi | 🔴 **[nama tahap, versi, tautan lampiran]** |
| Keputusan | 🔴 **[disetujui, perlu revisi, ditunda atau ditolak]** |
| Syarat dan tanggung jawab | 🔴 **[catatan, PIC dan tenggat]** |
| Dampak | 🔴 **[perubahan biaya dan jadwal]** |
| Klien | 🔴 **[nama, jabatan, tanggal dan tanda tangan]** |
| Freelancer bila diperlukan | 🔴 **[nama, tanggal dan tanda tangan]** |
| Bukti | 🔴 **[lokasi arsip privat]** |

Simpan dokumen bertanda tangan dan data klien di ruang kerja privat.

### Contoh keputusan

Studio Sela meminta kalkulator biaya setelah desain disetujui. Tambahannya delapan jam, Rp1.000.000 dan dua hari kerja. Klien menunda permintaan. Catat keputusan di daftar perubahan, pertahankan nilai Rp4.000.000 dan jadwal 19 Juni 2026. Perbaikan fokus galeri tetap dikerjakan karena termasuk kriteria awal.

[Lihat riwayat perubahan Studio Sela](../examples/05-pelaksanaan-pengujian.md#bagian-3) · [Lanjut ke 01 — Profil dan layanan](01-profil-layanan.md)
