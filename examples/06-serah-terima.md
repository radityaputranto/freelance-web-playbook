# 06 — Serah Terima dan Pemeliharaan

[Indeks contoh](README.md) · [Template kosong](../docs/06-serah-terima.md)

> Simulasi proyek INT-01 · Studio Sela Interior · Semua nama, bukti, hasil dan persetujuan dalam contoh ini fiktif.

<a id="bagian-1"></a>

## Berita acara serah terima

**BAST-026-01 · Bandung, 19 Juni 2026**. Mengacu pada SPK-026-01 dan UAT-01, Dira Pagi menyerahkan proyek INT-01 kepada Nala Arum dari Studio Sela Interior.

| Hasil | Lokasi simulasi | Verifikasi |
| --- | --- | --- |
| Situs produksi | `sela.example` v1.0.0 | Nala membuka situs dari ponsel |
| Kode dan desain | Repositori privat sela-web dan SELA-UI-v2 | Nala mengunduh salinan |
| Domain dan hosting | Akun bisnis Studio Sela | Nala masuk sebagai pemilik |
| Analitik | Properti Sela Web | Laporan klik dapat dibuka |
| Panduan dan cadangan | Folder 05-Rilis | Arsip v1.0.0 berhasil dibuka |

Status diterima tanpa catatan. Pembayaran lunas sesuai KWT-026-02. Persetujuan simulasi Nala dan Dira tercatat 19 Juni.

<a id="bagian-2"></a>

## Panduan pemilik website

Situs statis tanpa panel admin. Untuk mengubah harga, kirim email ke halo@dirapagi.example dengan judul “INT-01 / S02 / Perubahan harga”. Sertakan nilai lama, nilai baru, tanggal berlaku dan persetujuan Nala. Periksa pratinjau pada ponsel sebelum izin tayang.

| Layanan | Pemilik | Tindakan |
| --- | --- | --- |
| Domain | Nala | Perpanjang sebelum 1 Juni 2027 |
| Hosting | Studio Sela | Tinjau batas paket gratis setiap bulan |
| WhatsApp Business | Nala | Periksa tautan setiap nomor berubah |
| Analitik | Nala | Rekap pertama 19 Juli 2026 |

Laporkan gangguan beserta URL, perangkat, waktu dan tangkapan layar yang sudah menyamarkan data pelanggan.

<a id="bagian-3"></a>

## Panduan teknis dan pemulihan

Sumber pada cabang `main` repositori simulasi sela-web. HTML, CSS dan JavaScript tanpa bundler. Jalankan `python3 -m http.server 8000 --directory public` lalu tinjau `http://localhost:8000`. Hosting menerbitkan folder `public/` tanpa perintah build.

1. Ubah harga di `public/index.html` dan periksa data layanan di `public/app.js`. Nomor bisnis dan ID analitik publik berada di `public/config.js`.
2. Tinjau pratinjau, jalankan AC-01 hingga AC-04, lalu catat persetujuan Nala.
3. Simpan rilis aktif, gabungkan perubahan dan periksa domain serta kontak setelah terbit.
4. Bila halaman kosong atau kontak utama gagal, Dira memulihkan rilis stabil v1.0.0 melalui riwayat deployment, menguji ulang dan mengabari Nala.

Cadangan di 05-Rilis/sela-v1.0.0.zip. Latihan pemulihan pratinjau tanggal 19 Juni berhasil dalam simulasi.

<a id="bagian-4"></a>

## Garansi dan pemeliharaan

| Ketentuan | Kesepakatan |
| --- | --- |
| Garansi | 20 Juni–19 Juli 2026, perbaikan ketidaksesuaian WRS 1.1 |
| Kanal | halo@dirapagi.example, Senin–Jumat 09.00–17.00 WIB |
| Respons awal | Situs mati 4 jam kerja, tampilan 1 hari kerja |
| Di luar garansi | Harga baru, kalkulator dan perubahan penyedia eksternal |
| Paket opsional | Rp300.000 per bulan, 2 jam konten, pemeriksaan tautan dan cadangan bulanan |
| Kelebihan kuota | Rp125.000 per jam setelah persetujuan tertulis |

Nala dan Dira menyetujui garansi pada 19 Juni. Paket bulanan belum diambil. Jika diaktifkan, pemberitahuan berhenti tujuh hari sebelum periode berikutnya dan akses pengelola dicabut saat berakhir.

<a id="bagian-5"></a>

## Evaluasi dan izin portofolio

**22 Juni 2026 · Nala Arum**. Komunikasi 5/5, ketepatan waktu 5/5, desain 5/5, kemudahan pengelolaan 4/5. Nala mengapresiasi harga yang mudah ditemukan dan mengusulkan editor konten untuk fase berikutnya.

| Materi | Izin publikasi |
| --- | --- |
| Nama studio dan deskripsi pekerjaan | Ya, di portofolio Dira sejak 22 Juni |
| Logo dan foto hunian | Tidak |
| Tangkapan layar dan alamat penghuni | Tidak |
| Tautan website | Ya, setelah konfirmasi domain aktif |
| Kutipan | Hanya “Harga awal kini mudah ditemukan dari ponsel.” |

Perubahan izin melalui proyek@sela.example. Dira menghapus salinan privat pada 24 Juni dan mencatat penutupan akses sementara.

[Lanjut ke Panduan Operasional Internal](07-operasional.md)
