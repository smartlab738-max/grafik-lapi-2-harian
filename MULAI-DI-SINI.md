# Grafik Lapi 2 — Input Harian Seperti Excel

- Untuk website GitHub yang sudah aktif, gunakan paket UPDATE (kode saja, tanpa database).
- Upload ke root: `index.html`, `excel-reader.js`, `storage-config.js`.
- Fitur baru: tab **Input Harian (Excel)**; satu tanggal, panel dalam baris, jam 00–24 dalam kolom, copy-paste blok dari Excel, audit, dan ringkasan otomatis.
- Grafik pemakaian harian tetap **kWh saja**. Stand awal/akhir tetap di tabel.
- Fitur lama masih dapat dibuka dari **Fitur lainnya**.
- Worker tidak perlu dibuat ulang; token GitHub disimpan sebagai Secret Cloudflare.

Lihat `PANDUAN-INPUT-EXCEL-HARIAN.md` untuk cara pakai. Selalu backup data GitHub live sebelum update.
