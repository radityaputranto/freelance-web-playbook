[← Beranda](../README.md)

# Panduan Operasional Internal

> 🔴 **Isi atau sesuaikan** bagian bertanda merah. Ganti seluruh isian dalam kurung siku dan hapus penandanya setelah selesai.

[1. Panduan memulai proyek](#bagian-1) · [2. Estimasi waktu dan harga](#bagian-2) · [3. Pemantauan klien dan keuangan](#bagian-3) · [4. Folder dan arsitektur teknis](#bagian-4) · [5. Starter kit situs statis](#bagian-5)

<a id="bagian-1"></a>

## Panduan memulai proyek

Khusus internal. Buat salinan per klien dan ganti isian dalam kurung siku. Bagikan hanya bagian yang ditujukan kepada penerima.

### Urutan penggunaan

| Dokumen | Kapan digunakan |
| --- | --- |
| 01 Profil dan paket | Saat calon klien menanyakan layanan |
| 02 Spesifikasi | Saat konsultasi sampai persetujuan WRS |
| 03 Administrasi | Pilih halaman proposal, kontrak atau tagihan sesuai tahap |
| 04 Desain | Sebelum menulis kode |
| 05 Pelaksanaan | Sejak mulai kerja hingga UAT |
| 06 Serah terima | Setelah situs siap diluncurkan |
| 07 Operasional | Sepanjang proyek, untuk penggunaan internal |

### Keputusan sebelum melanjutkan

| Tahap | Bukti yang diperlukan |
| --- | --- |
| Mulai | Scope, harga dan syarat awal disepakati |
| Implementasi | Versi desain dan materi disetujui |
| Tayang | UAT, cadangan dan izin publikasi |
| Penutupan | Akses diterima, pembayaran diperiksa |

Jangan mengirim seluruh dokumen gabungan jika penerima hanya memerlukan satu bagian.

<a id="bagian-2"></a>

## Estimasi waktu dan harga

Gunakan jumlah tata letak unik, bagian, konten dan integrasi dari dokumen 02. Hitung desain komponen berulang sekali saja.

### Contoh perhitungan satu halaman

| Pekerjaan | Jam contoh | Jam proyek |
| --- | --- | --- |
| Perencanaan | 2 | 🔴 **[ ]** |
| Desain | 4 | 🔴 **[ ]** |
| Pengembangan | 7 | 🔴 **[ ]** |
| Pengujian | 2 | 🔴 **[ ]** |
| Peluncuran | 1 | 🔴 **[ ]** |
| Total | 16 | 🔴 **[ ]** |

### Perhitungan manual

| Komponen | Simulasi | Aktual |
| --- | --- | --- |
| 16 jam × Rp100.000 | Rp1.600.000 | 🔴 **Rp[ ]** |
| Cadangan 10% | Rp160.000 | 🔴 **Rp[ ]** |
| Biaya eksternal | Rp200.000 | 🔴 **Rp[ ]** |
| Harga penawaran | Rp1.960.000 | 🔴 **Rp[ ]** |

Bagi jam kerja dengan kapasitas harian dan bulatkan ke atas. Tambahkan waktu tunggu masukan klien 🔴 **[hari]**. Transfer total ke penawaran setelah memeriksa biaya berulang.

<a id="bagian-3"></a>

## Pemantauan klien dan keuangan

Periode 🔴 **[bulan dan tahun]**   /   Diperbarui 🔴 **[tanggal]**   /   Pencatatan manual

### Daftar klien

| Kode usaha | Tahap | Tindak lanjut | Tenggat |
| --- | --- | --- | --- |
| CL-01 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** |
| CL-02 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** |
| CL-03 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **[ ]** |

Kartu klien 🔴 **[kode, kontak, sumber prospek, nilai, target tayang, tautan folder]**. Tinjau setiap minggu dan urutkan berdasarkan tenggat.

### Arus kas

| Tanggal / klien | Bukti | Masuk | Keluar |
| --- | --- | --- | --- |
| 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **Rp[ ]** | 🔴 **Rp[ ]** |
| 🔴 **[ ]** | 🔴 **[ ]** | 🔴 **Rp[ ]** | 🔴 **Rp[ ]** |
| Total | 🔴 **[periode]** | 🔴 **Rp[ ]** | 🔴 **Rp[ ]** |

Saldo akhir = saldo awal + dana masuk − dana keluar. Saldo rekening 🔴 **Rp[ ]**. Selisih 🔴 **Rp[ ]**. Catat hanya dana yang sudah diterima.

### Piutang

| Tagihan | Total | Diterima | Sisa |
| --- | --- | --- | --- |
| 🔴 **[INV]** | 🔴 **Rp[ ]** | 🔴 **Rp[ ]** | 🔴 **Rp[ ]** |

Jatuh tempo 🔴 **[ ]**. Pengingat 🔴 **[ ]**. Penanggung jawab 🔴 **[ ]**.

<a id="bagian-4"></a>

## Folder dan arsitektur teknis

Nama folder proyek CL-🔴 **[nomor]** - 🔴 **[usaha]** - 🔴 **[proyek]**. Gunakan versi dan tanggal pada nama file persetujuan.

### Penyimpanan dan akses

| Lokasi | Isi | Akses |
| --- | --- | --- |
| 01 Internal | Estimasi dan kas | Pengembang |
| 02 Kesepakatan | WRS dan kontrak | Wakil terkait |
| 03 Materi | Logo, foto, izin | Tim konten |
| 04 Desain | Sketsa dan prototipe | Tim desain, klien |
| 05 Rilis | UAT, panduan, BAST | Penerima hasil |

Periksa akses yang diwarisi folder sebelum membagikan tautan. Catat tanggal pencabutan akses sementara 🔴 **[ ]**.

### Alur teknis

Contoh statis — pengunjung → domain → hosting → halaman → WhatsApp. Tambahkan CMS atau penyimpanan jika fitur memerlukannya.

| Komponen | Pilihan dan pemilik |
| --- | --- |
| Repositori dan framework | 🔴 **[tautan, versi, PIC]** |
| Domain, DNS dan hosting | 🔴 **[penyedia, PIC]** |
| Integrasi dan data | 🔴 **[tujuan, pemilik]** |
| Lingkungan rilis | 🔴 **[lokal, pratinjau, produksi]** |

Rilis stabil 🔴 **[versi]**. Pemicu pemulihan 🔴 **[ ]**. Prosedur dan bukti uji dicatat dalam dokumen 06.

<a id="bagian-5"></a>

## Starter kit situs statis

Buat index.html dan styles.css dalam satu folder. Simpan gambar berizin di assets. Ganti 🔴 **NOMOR** dengan kode negara dan nomor bisnis tanpa tanda tambah. Sesuaikan juga nama studio, judul, layanan, foto, FAQ dan nama usaha dalam kode.

### `index.html`

```html
<!doctype html>
<html lang="id"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Studio Interior</title><link rel="stylesheet" href="styles.css"></head>
<body><nav><a href="#layanan">Layanan</a> <a href="#kontak">Kontak</a></nav>
<main><section><h1>Rancang ruang Anda</h1><a href="#kontak">Konsultasi</a></section>
<section id="layanan"><h2>Layanan</h2><p>Desain ruang keluarga</p></section>
<section id="galeri"><h2>Galeri</h2><p>[Foto proyek]</p></section>
<section><h2>FAQ</h2><details><summary>Mulai dari mana?</summary>Kirim ukuran ruang.</details></section>
<section id="kontak"><h2>Kontak</h2><a href="https://wa.me/NOMOR">WhatsApp</a></section></main>
<footer>[Nama usaha]</footer></body></html>
```

### `styles.css`

```css
body { margin: auto; max-width: 68rem; padding: 1rem; font: 1.1rem/1.6 system-ui; }
section { padding: 2rem 0; border-bottom: 1px solid #ccc; }
a { color: #075a51; } a:focus-visible { outline: 3px solid #963900; }
img { max-width: 100%; height: auto; }
```

Buka index.html, uji menu, FAQ dan kontak. Lengkapi draf pesan sesuai WRS.

---

[← Serah Terima dan Pemeliharaan](06-serah-terima.md) · [Beranda](../README.md)
