[← Beranda](../README.md)

# Pelaksanaan dan Pengujian Proyek

> 🔴 **Isi atau sesuaikan** bagian bertanda merah. Ganti seluruh isian dalam kurung siku dan hapus penandanya setelah selesai.

[1. Jadwal dan tugas proyek](#bagian-1) · [2. Notulen dan progres](#bagian-2) · [3. Revisi dan perubahan lingkup](#bagian-3) · [4. Pemeriksaan kualitas internal](#bagian-4) · [5. Uji penerimaan klien](#bagian-5)

<a id="bagian-1"></a>

## Jadwal dan tugas proyek

🔴 **[Proyek]**   /   Koordinator 🔴 **[ ]**   /   Target tayang 🔴 **[tanggal]**

### Urutan pekerjaan

| Tahap | Syarat selesai | Tenggat / PIC |
| --- | --- | --- |
| M1 Kebutuhan | WRS dan materi siap | 🔴 **[ ]** |
| M2 Desain | Versi disetujui | 🔴 **[ ]** |
| M3 Implementasi | URL uji tersedia | 🔴 **[ ]** |
| M4 Pengujian | UAT diterima | 🔴 **[ ]** |
| M5 Peluncuran | Situs dan akses aktif | 🔴 **[ ]** |

### Daftar tugas

| ID dan hasil | PIC | Tenggat | Status |
| --- | --- | --- | --- |
| T01 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** |
| T02 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** |
| T03 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** |

Status yang digunakan adalah belum mulai, berjalan, terhambat dan selesai. Catat bukti pengerjaan 🔴 **[tautan]** dan prasyarat tahap berikutnya 🔴 **[ ]**.

Hambatan utama 🔴 **[ ]**. Keputusan yang diperlukan 🔴 **[ ]**. Penanggung jawab 🔴 **[ ]**.

<a id="bagian-2"></a>

## Notulen dan progres

Pertemuan 🔴 **[tanggal]**   /   Peserta 🔴 **[nama dan peran]**   /   Periode 🔴 **[ ]**

### Keputusan bersama

| Topik | Keputusan | Alasan dan dampak |
| --- | --- | --- |
| 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** |
| 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** |

### Tindak lanjut

| Pekerjaan | PIC | Tenggat | Bukti |
| --- | --- | --- | --- |
| 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** |
| 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** |

### Ringkasan untuk klien

Pada 🔴 **[periode]**, kami menyelesaikan 🔴 **[hasil]**. Silakan tinjau 🔴 **[tautan]**. Kami menargetkan 🔴 **[tahap]** pada 🔴 **[tanggal]**.

Kami memerlukan 🔴 **[materi atau keputusan]** sebelum 🔴 **[tanggal]**. Jika tertunda, dampaknya 🔴 **[rincian]**.

Agenda pertemuan berikutnya 🔴 **[ ]**. Tanggal 🔴 **[ ]**. PIC 🔴 **[ ]**.

<a id="bagian-3"></a>

## Revisi dan perubahan lingkup

CR-🔴 **[nomor]**   /   Pemohon 🔴 **[ ]**   /   Tanggal 🔴 **[ ]**   /   WRS 🔴 **[versi]**

### Tentukan jenis permintaan

| Kategori | Cara menanganinya |
| --- | --- |
| Perbaikan | Cocokkan hasil dengan kriteria awal |
| Revisi | Hitung putaran dalam kuota |
| Tambahan | Taksir biaya dan waktu sebelum mulai |

Contoh tambahan — klien meminta halaman detail untuk setiap foto, sedangkan persetujuan awal hanya mencakup galeri.

### Dampak yang disepakati

| Aspek | Semula | Usulan |
| --- | --- | --- |
| Halaman dan fitur | 🔴 **[ID dan kondisi]** | 🔴 **[hasil baru]** |
| Jam pengerjaan | 🔴 **[ ]** | 🔴 **[ ]** |
| Biaya | 🔴 **Rp[ ]** | 🔴 **Rp[ ]** |
| Tenggat | 🔴 **[ ]** | 🔴 **[ ]** |
| Kuota revisi | 🔴 **[ ]** | 🔴 **[ ]** |

Keputusan 🔴 **[setuju, tolak, tunda]** oleh 🔴 **[nama, tanggal]**. Catat persetujuan sebelum implementasi. Bukti uji ulang 🔴 **[ ]**. Versi terbaru 🔴 **[ ]**. Tanggal ditutup 🔴 **[ ]**.

### Menentukan jenis perubahan

```mermaid
flowchart TD
    A[Masukan klien] --> B{Sesuai spesifikasi awal?}
    B -->|Tidak| C[Perbaiki dan uji ulang]
    B -->|Ya| D{Ada hasil kerja baru?}
    D -->|Tidak| E[Periksa kuota revisi]
    D -->|Ya| F[Hitung biaya dan waktu]
    F --> G{Disetujui?}
    G -->|Ya| H[Perbarui spesifikasi dan jadwal]
    G -->|Tidak| I[Pertahankan lingkup awal]
```

<a id="bagian-4"></a>

## Pemeriksaan kualitas internal

URL 🔴 **[ ]**   /   Versi 🔴 **[ ]**   /   Penguji 🔴 **[ ]**   /   Perangkat dan browser 🔴 **[ ]**

### Sebelum rilis

| Uji | Kriteria lulus | Hasil / bukti |
| --- | --- | --- |
| 01 Navigasi | Menu menuju ID yang benar | 🔴 **[ ]** |
| 02 WhatsApp | Nomor dan pesan benar | 🔴 **[ ]** |
| 03 Formulir | Validasi dan kirim uji berhasil | 🔴 **[ ]** |
| 04 Layar | 360, 768, 1440 px tanpa luapan | 🔴 **[ ]** |
| 05 Keyboard | Tab, Enter dan Esc berfungsi | 🔴 **[ ]** |
| 06 Konten | Ejaan dan gambar disetujui | 🔴 **[ ]** |
| 07 Performa | Target WRS tercapai | 🔴 **[ ]** |

### Sesudah rilis

| Uji | Kriteria lulus | Hasil / bukti |
| --- | --- | --- |
| 08 Domain | HTTPS dan 404 berfungsi | 🔴 **[ ]** |
| 09 Pencarian | Judul dan izin indeks sesuai | 🔴 **[ ]** |
| 10 Analitik | Satu klik satu event | 🔴 **[ ]** |

Temuan 🔴 **[ID, langkah, hasil aktual dan dampak]**. Penanggung jawab 🔴 **[ ]**. Uji ulang 🔴 **[tanggal dan bukti]**. Tandai fitur di luar lingkup sebagai tidak berlaku.

### Pemeriksaan akhir

- [ ] Semua temuan penghambat sudah diuji ulang.
- [ ] Klien menyetujui versi yang akan tayang.
- [ ] Versi stabil sebelumnya tersedia untuk pemulihan.
- [ ] Tombol kontak berfungsi di situs produksi.

<a id="bagian-5"></a>

## Uji penerimaan klien

🔴 **[Nama klien]**   /   URL pratinjau 🔴 **[ ]**   /   Versi 🔴 **[ ]**   /   Tanggal 🔴 **[ ]**

Gunakan perangkat pelanggan. Pilih lulus, gagal, atau tidak berlaku untuk setiap skenario.

### Skenario pengunjung

| Langkah | Hasil yang diharapkan | Keputusan |
| --- | --- | --- |
| Cari layanan | Deskripsi dan foto benar | 🔴 **[ ]** |
| Pilih Konsultasi | Nomor dan draf sesuai | 🔴 **[ ]** |
| Buka dan tutup foto | Kembali ke posisi semula | 🔴 **[ ]** |
| Cek kontak | Jam dan alamat akurat | 🔴 **[ ]** |
| 🔴 **[fitur tambahan]** | 🔴 **[kriteria WRS]** | 🔴 **[ ]** |

### Kendala yang tersisa

| ID dan bukti | PIC dan tenggat | Uji ulang |
| --- | --- | --- |
| 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** |
| 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** |

Keputusan akhir 🔴 **[siap tayang, diterima dengan catatan, uji ulang]**. Syarat tersisa 🔴 **[ ]**.

| Persetujuan klien | Konfirmasi pengembang |
| --- | --- |
| 🔴 **[nama dan tanggal]** | 🔴 **[nama dan tanggal]** |

---

[← Desain, Prototipe dan Persetujuan](04-desain-prototipe.md) · [Beranda](../README.md) · [Serah Terima dan Pemeliharaan →](06-serah-terima.md)
