# 04 — Desain, Prototipe dan Persetujuan

[Indeks contoh](README.md) · [Template kosong](../docs/04-desain-prototipe.md)

> Simulasi proyek INT-01 · Studio Sela Interior · Semua nama, bukti, hasil dan persetujuan dalam contoh ini fiktif.

<a id="bagian-1"></a>

## Arah visual dan referensi

**Konsep Rumah Terang · 9 Juni.** Nala ingin calon pelanggan melihat detail furnitur sebelum memutuskan konsultasi. Foto proyek asli menjadi pusat perhatian.

| Referensi internal | Unsur yang diambil | Yang dihindari |
| --- | --- | --- |
| Ruang keluarga Dago | Cahaya pagi, kayu muda dan dinding hangat | Judul di atas pola furnitur |
| Dapur Buahbatu | Garis kabinet, susunan foto yang sejajar | Filter warna yang mengubah material |

Nala memilih latar gading dari foto Dago dengan kisi galeri mengikuti garis kabinet. Dira menyiapkan potongan foto untuk dua orientasi.

<a id="bagian-2"></a>

## Wireframe beranda

```text
DESKTOP 1440 px                         PONSEL 360 px
┌─────────────────────────────────┐     ┌───────────────────┐
│ SELA       Layanan  Proyek  CTA │     │ SELA         Menu │
├─────────────────┬───────────────┤     ├───────────────────┤
│ S01 Judul       │ Foto Dago     │     │ Judul + Bandung   │
│ Konsultasi      │               │     │ Konsultasi        │
├─────────────────┴───────────────┤     │ Foto Dago         │
│ S02 Desain  │ Dapur  │ Renovasi │     │ S02 Tiga kartu ↓  │
│ S03 Enam foto dalam dua baris   │     │ S03 Dua kolom     │
│ S04 Empat langkah pengerjaan    │     │ S04 Urutan ke ↓   │
│ S05 Lima pertanyaan             │     │ S05 FAQ           │
│ S06 Jam kerja dan WhatsApp      │     │ S06 WhatsApp      │
└─────────────────────────────────┘     └───────────────────┘
```

Sketsa menyederhanakan menu. Semua tautan mengikuti [peta halaman](02-spesifikasi-website.md#bagian-2). Pada ponsel, menu menutup saat bagian dipilih dan judul tujuan tetap terlihat.

<a id="bagian-3"></a>

## Panduan gaya dan komponen

| Elemen | Desktop | Ponsel |
| --- | --- | --- |
| Judul utama Georgia tebal | 52/60 px | 34/40 px |
| Isi Arial | 18/28 px | 16/24 px |
| Lebar isi | Maksimal 1120 px | Margin 20 px |
| Jarak antarbagian | 80 px | 48 px |
| Galeri | 3 kolom | 2 kolom |

Latar `#FAF7F0`, teks `#202D28`, tombol `#214D40` dengan teks putih. Pakai font sistem. Foto galeri rasio 4:3, versi penuh mempertahankan proporsi asli.

| Komponen | Keadaan awal | Interaksi |
| --- | --- | --- |
| Tombol | Tinggi minimal 48 px | Fokus garis 3 px dengan jarak 3 px |
| Galeri | Thumbnail dan nama proyek | Dialog dengan tombol tutup dan Esc |
| FAQ | Pertanyaan tertutup | Enter membuka jawaban |
| Menu seluler | Tombol Menu | Status terbuka diumumkan, Esc menutup |

Transisi warna 150 ms. Matikan transisi bila pengguna memilih pengurangan gerakan.

<a id="bagian-4"></a>

## Prototipe dan persetujuan

**Prototipe SELA-UI-v2** — halaman Desktop-1440 dan Mobile-360 di folder desain klien. Skenario tinjauan meminta Nala mencari harga dapur, melihat contoh proyek dan membuka konsultasi.

| Uji | Temuan versi 1 | Versi 2 |
| --- | --- | --- |
| Cari harga | Harga berada setelah paragraf | Pindah ke bawah nama layanan |
| Tutup foto | Ikon sulit dikenali | Tambahkan label “Tutup foto” |
| Kontak | Pelanggan perlu menulis layanan lagi | Tampilkan draf spesifik pada alur klik |

Nala menyetujui versi 2 pada 11 Juni 2026. Dira menandai satu dari dua putaran revisi terpakai. Kalkulator biaya ditunda dan tidak masuk desain final.

[Lanjut ke Pelaksanaan dan Pengujian Proyek](05-pelaksanaan-pengujian.md)
