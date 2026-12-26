# 07 — Panduan Operasional Internal

[Indeks contoh](README.md) · [Template kosong](../docs/07-operasional.md)

> Simulasi proyek INT-01 · Studio Sela Interior · Semua nama, bukti, hasil dan persetujuan dalam contoh ini fiktif.

<a id="bagian-1"></a>

## Panduan memulai proyek

**Catatan internal Dira · CL-01 / INT-01.** Pada 4 Juni saya memilih paket Galeri karena studio butuh pratinjau foto dan pesan khusus per layanan. Saya memisahkan dokumen untuk klien dari perhitungan biaya internal.

| Tahap | Acuan | Keputusan |
| --- | --- | --- |
| Konsultasi | 01 dan 02 | Fokus pada klik WhatsApp dari Instagram |
| Penawaran | 03 | Harga tetap, dua termin |
| Desain | 04 | Gunakan SELA-UI-v2 |
| Pengerjaan | 05 | Perbaiki fokus galeri sebelum tayang |
| Penutupan | 06 | Serahkan akses dan catat batas publikasi |

Pada 19 Juli, bandingkan jumlah klik dengan percakapan yang diterima studio dan tutup garansi. Jangan menjanjikan jumlah transaksi berdasarkan klik.

<a id="bagian-2"></a>

## Estimasi waktu dan harga

| Kegiatan | Estimasi jam | Aktual jam |
| --- | ---: | ---: |
| Brief dan WRS | 3 | 3 |
| Desain dan revisi | 7 | 6 |
| Implementasi enam bagian | 14 | 14 |
| Integrasi | 3 | 3 |
| QA dan perbaikan | 3 | 4 |
| Rilis dan panduan | 2 | 2 |
| **Total** | **32** | **32** |

Biaya waktu 32 × Rp110.000 = Rp3.520.000. Tambahkan cadangan Rp352.000 (10%) dan biaya uji perangkat Rp128.000. **Harga tetap Rp4.000.000**. Rincian penawaran ke klien dikelompokkan per hasil kerja.

Kapasitas empat jam per hari menghasilkan delapan hari produksi dan dua hari untuk tinjauan dalam jendela 8–19 Juni. Kalkulator tambahan memerlukan delapan jam dengan tarif perubahan Rp125.000 per jam. Karena ditunda, Rp1.000.000 itu tidak ditagihkan.

<a id="bagian-3"></a>

## Pemantauan klien dan keuangan

**CL-01 · Nala Arum · sumber prospek Instagram**. Nilai kontrak Rp4.000.000. Status per 24 Juni masih dalam garansi. Tindak lanjut berikutnya 19 Juli.

| Tanggal | Bukti | Masuk | Keluar | Saldo proyek |
| --- | --- | ---: | ---: | ---: |
| 1 Juni | Saldo awal | Rp0 | Rp0 | Rp0 |
| 5 Juni | KWT-026-01 | Rp2.000.000 | Rp0 | Rp2.000.000 |
| 17 Juni | Uji perangkat SIM-QA | Rp0 | Rp128.000 | Rp1.872.000 |
| 19 Juni | KWT-026-02 | Rp2.000.000 | Rp0 | Rp3.872.000 |

Piutang Rp0. Setelah memperhitungkan nilai waktu sendiri Rp3.520.000, tersisa Rp352.000 sebelum biaya umum dan pajak. Domain dibayar langsung oleh studio. Paket bulanan belum menghasilkan pendapatan.

<a id="bagian-4"></a>

## Folder dan arsitektur teknis

| Folder | Isi | Akses |
| --- | --- | --- |
| 01-Internal | Estimasi dan kas | Dira |
| 02-Kesepakatan | SPK, NDA, WRS, tagihan | Dira dan Nala |
| 03-Materi | Foto serta bukti izin | Nala, akses sementara Dira |
| 04-Desain | SELA-UI-v2 | Nala dan Dira |
| 05-Rilis | UAT, BAST, ZIP dan panduan | Nala sebagai pemilik |

```mermaid
flowchart LR
  A[Repositori privat] --> B[Pratinjau]
  B -->|UAT disetujui| C[Hosting statis]
  D[Pengunjung] --> E[sela.example]
  E --> C
  C --> F[Halaman di browser]
  F -->|Pilih layanan| G[WhatsApp]
  F -->|Event klik tanpa pesan| H[Analitik]
```

Nala mengelola domain, hosting, nomor bisnis dan analitik. Dira memakai undangan sementara saat pemeliharaan. Rilis stabil dan langkah pemulihan tercatat di [panduan teknis](06-serah-terima.md#bagian-3).

<a id="bagian-5"></a>

## Starter kit situs statis

Potongan berikut menunjukkan hubungan kartu S02, pesan WhatsApp dan event FR-04. Untuk latihan, simpan sebagai `index.html` dan buka di browser. Nomor sengaja dikosongkan agar contoh tidak menghubungi pihak nyata. Gunakan nomor uji milik sendiri dalam format internasional tanpa tanda tambah untuk mengaktifkan tautan.

```html
<!doctype html>
<html lang="id">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Studio Sela Interior — Dapur</title>
<style>
  body { background: #FAF7F0; color: #202D28; max-width: 36rem;
         margin: 3rem auto; padding: 0 20px; font: 1rem/1.5 Arial, sans-serif; }
  a { color: white; background: #214D40; display: inline-block;
      padding: 12px 20px; border-radius: 6px; }
  a:focus-visible { outline: 3px solid #214D40; outline-offset: 3px; }
</style>
<main>
  <h1>Dapur sesuai ukuran rumah Anda</h1>
  <p>Mulai Rp12 juta untuk kabinet atas dan bawah.</p>
  <p>Harga akhir mengikuti hasil survei dan pilihan material.</p>
  <a id="cta" href="#kontak">Lihat kontak studio</a>
  <p id="kontak">Bandung Raya · kontak@sela.example</p>
</main>
<script>
  const nomor = "";
  const tombol = document.querySelector("#cta");
  const pesan = "Halo Sela, saya ingin konsultasi dapur. Lokasi saya …, ukuran ruang ….";
  if (/^[1-9][0-9]{7,14}$/.test(nomor)) {
    tombol.href = "https://wa.me/" + nomor + "?text=" + encodeURIComponent(pesan);
    tombol.textContent = "Konsultasi dapur lewat WhatsApp";
    tombol.addEventListener("click", () => {
      console.info("klik_konsultasi", { sumber: "S02", layanan: "dapur" });
    });
  }
</script>
</html>
```

Tanpa nomor, tombol menuju kontak dan tidak mencatat klik WhatsApp. Dengan nomor uji, periksa draf dan satu entri konsol per klik. Contoh ini memakai konsol sebagai pengganti layanan analitik produksi.

[Kembali ke indeks](README.md)
