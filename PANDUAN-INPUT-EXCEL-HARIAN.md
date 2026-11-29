# Input Harian Seperti Excel — Grafik Lapi 2

## Penempatan file

Gunakan `index.html`, `excel-reader.js`, dan `storage-config.js` di root repository `smartlab738-max/grafik-lapi-2-harian`. Perubahan HTML didasarkan pada versi SIMPLE, sementara fitur lama tetap ada melalui menu **Fitur lainnya**.

**Jangan upload JSON dari paket FULL ke GitHub tanpa backup dan rekonsiliasi database live.** Database FULL adalah salinan historis. Cloudflare Worker existing tetap digunakan; jangan memasukkan token GitHub ke HTML atau repository.

## Input manual dan paste Excel

1. Buka **Input Harian (Excel)**, pilih tanggal.
2. Panel diurutkan seperti baris pada laporan Excel terlampir (PUTR 2, PUTR 1, XUFA, dst.). Pilih semua panel atau satu panel.
3. Nilai asli laporan Excel tersusun pada jam 01:00–24:00. Pilih area **angka saja** (tanpa kolom No / Lokasi / Keterangan dan tanpa header), tekan Ctrl+C.
4. Klik sel **01:00 pada panel pertama** di website, tekan Ctrl+V. Sel kosong tidak menghapus angka lama. Teks nonangka dilewati dengan notifikasi. Jika akan mengganti angka yang sudah ada, sistem meminta konfirmasi.
5. Satu nilai dapat diedit secara langsung. Kosongkan sel untuk menghapus (memerlukan konfirmasi).
6. Perhatikan anomali dan ringkasan. Klik **Simpan** untuk kirim sekarang, atau tunggu Auto Save jika akun editor sudah login.

## Pemakaian berbeda dengan stand meter

- Kolom jam berisi **stand meter kumulatif** dalam satuan asli setiap panel.
- Kolom **Stand awal**, **Stand akhir**, dan **Pemakaian kWh** merupakan kolom ringkasan (tidak bisa diedit langsung). Grafik pemakaian harian hanya memplot **kWh**, tidak memplot stand meter.
- Penghitungan harian pada dashboard lama menggunakan selisih stand akhir-awal dengan pemeriksaan meter turun/lonjakan. Periode kurang lengkap akan diberi status parsial. Untuk rincian satu jam yang hanya berasal dari dua pembacaan tepat satu jam, gunakan **Analisis Konsumsi** (klik bulan → tanggal → jam).
- Label MWh/GWh tetap mengikuti sumber, faktor ke kWh masing-masing 1.000 / 1.000.000. Satuan `UNKNOWN` tidak dipaksakan menjadi kWh.
- Koreksi kWh historis yang sebelumnya disimpan di JSON dipertahankan untuk audit, tetapi akan dinonaktifkan untuk tanggal-panel jika Anda mengedit stand meter pada tanggal-panel tersebut.

## Tes minimal setelah deploy

Uji edit satu sel → pindah ke Analisis Konsumsi → cek perhitungan berubah → refresh → cek status GitHub/Worker. Data yang belum terkonfirmasi sinkronisasi tetap draf lokal.
