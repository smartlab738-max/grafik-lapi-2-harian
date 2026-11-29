# Pengujian versi input harian — 26 November 2026

Lingkungan: Chromium headless dengan database JSON lokal hasil rekap Excel, dan Worker URL kosong untuk menghindari perubahan pada GitHub live. Tidak ada token digunakan saat pengujian.

| Skenario | Hasil |
|---|---|
| Navigasi Input Harian | Berhasil: 15 baris panel, 25 kolom jam (00:00–24:00) |
| Penyesuaian urutan panel sesuai Excel | Berhasil, mengikuti urutan 14 panel sheet terbaru plus panel histori tambahan |
| Input 2 angka dengan desimal koma dan sel kosong | Berhasil, nilai numerik tersimpan dan kosong dilewati |
| Paste dua baris dengan sel `NA` | Berhasil; `NA` dilewati dan dilaporkan |
| Audit bulk paste pada tanggal baru | Berhasil: 3 riwayat tindakan `paste Excel` |
| Otomatis hitung konsumsi dan grafik harian | Berhasil: stand 1000 → 1005 → 1012 menghasilkan 12 kWh pada ringkasan dan tabel grafik |
| Navigasi grafik bulan → hari → jam → editor | Berhasil membuka lembar harian dan fokus pada sel jam yang dimaksud |
| Grafik harian hanya menggunakan kWh | Berhasil: tidak menampilkan seri meter awal/akhir pada SVG |
| Layout mobile | Berhasil pada viewport 390 piksel, tanpa overflow halaman luar; tabel dapat digeser horizontal |
| Sintaks JavaScript / console | Lolos `node --check`, tanpa exception di halaman Chromium selama skenario di atas |
| Login dan Auto Save langsung ke GitHub live | **Belum diverifikasi**. Uji manual setelah upload dan login Worker. |

Catatan: angka contoh dalam pengujian hanya draf browser terisolasi dan **tidak disimpan pada database JSON paket atau GitHub**.
