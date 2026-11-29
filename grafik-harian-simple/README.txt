LAPI 2 — DASHBOARD KONSUMSI HARIAN SIMPLE
========================================

INSTALASI GITHUB PAGES (tidak perlu Node, Cloudflare, database server)
1. Ekstrak ZIP. Upload folder grafik-harian-simple BESERTA index.html dan data.json
   ke root repo smartlab738-max/grafik-lapi-2-harian (branch main).
   Jangan ganti index.html root atau rekap-data/rekap-listrik.json lama.
   Pastikan organisasi mengizinkan publikasi data operasional ini: repo tersebut public.
2. Settings > Pages > Deploy from a branch > main > /(root), bila belum aktif.
3. Jika Pages telah aktif, buka:
   https://smartlab738-max.github.io/grafik-lapi-2-harian/grafik-harian-simple/
4. Untuk uji lokal: di folder hasil ekstraksi jalankan python -m http.server 8000
   lalu buka http://localhost:8000/grafik-harian-simple/ . Bukan file://.

STORAGE OTOMATIS — SATU FILE KONFIGURASI PRIVAT
1. Buat fine-grained personal access token GitHub untuk repo ini saja, permission
   Repository > Contents: Read and write. Tentukan expiry sesuai kebutuhan.
2. Salin storage-config.example.json ke folder PRIVAT di komputer, beri nama
   storage-config.private.json, isi token. Jangan unggah file berisi token ke repo.
3. Pada web klik Hubungkan storage, pilih file privat itu. Token tidak dikirim ke
   server selain api.github.com, hanya berada dalam memori tab; tidak disimpan ke
   localStorage, URL, atau data.json. Setelah tab ditutup, pilih file lagi untuk
   menghubungkan storage. Perubahan grafik/stand disimpan lokal langsung lalu
   commit JSON setelah 5 detik tanpa perubahan selama koneksi masih aktif.
4. Status di header membedakan draf lokal dan commit GitHub berhasil. Jangan
   tutup tab sebelum status tersimpan di GitHub. Jika gagal, unduh backup JSON.
5. Konflik SHA tidak ditimpa otomatis; unduh backup draf lalu sambungkan ulang
   untuk memuat versi terbaru dan rekonsiliasi manual. Jangan membuka dua editor
   bersamaan. Data hasil commit baru akan terlihat oleh pembaca Pages setelah deploy.
6. File contoh dengan token kosong boleh diunggah tetapi tidak diperlukan.
   Repo public = semua data JSON dapat dibaca publik. Gunakan repo/hosting akses
   terbatas jika pembacaan bersifat rahasia. Token di HTML/TXT/JSON publik tidak aman.

ATURAN HITUNG DAN DATA
- Setiap panel dipilih terpisah, jangan jumlahkan panel induk dengan panel turunan.
- Stand meter kumulatif bukan konsumsi. Konsumsi = (stand akhir - stand awal) x faktor.
- kWh=1, MWh=1000, GWh=1000000. Satuan sumber dipertahankan. Panel dengan unit
  berbeda ditampilkan terpisah. Satuan kosong tidak dihitung tanpa faktor manual.
  Nilai PUTR 3 berlabel MWh namun besarnya mirip GWh; verifikasi sebelum mengubah faktor.
- 01:00–24:00 adalah jam akhir pembacaan; stand 00:00 berasal dari 24:00 hari sebelumnya.
- Total harian menjumlahkan interval valid di hari itu saja. 24 jam valid = hari lengkap;
  jika tidak, tampil sebagai parsial dan tidak diranking sebagai hari lengkap.
- Jarak 2 jam atau lebih tidak dialokasikan ke jam individual; hanya tampil di tabel interval.
- Stand menurun ditolak, dan lonjakan >20x median laju positif bulanan ditandai bila
  tersedia minimal 5 interval. Heuristik bisa dinonaktifkan setelah verifikasi.
- Nilai kosong/NC/catatan bukan nol. Grafik putus pada jam/tanggal kosong.
- Arsip Jul–Okt 2025 menyimpan stand tanpa jam. Hanya tanggal berurutan dapat dihitung
  sebagai selisih antar tanggal, bukan interval tepat 24 jam; tidak ada grafik per jam.
- Dataset awal hasil ekstraksi dari Excel terlampir, BUKAN database live repo lama.
  17 sheet, 69.595 sel nonkosong pada kolom jam yang terpetakan (68.534 sel angka
  Excel, sisanya teks/catatan), 417 nilai arsip, 19 kombinasi nama panel/satuan.
- 41 tanggal dengan header yang tidak cocok kalender ditandai; posisi blok mingguan
  dipakai untuk tanggal (terutama SEPT'26, Maret, Januari, Februari). Verifikasi di Excel.
  Data di kolom luar bulan atau tanpa header jam yang dapat dikenali tidak dimasukkan.
- Tidak mengimpor kolom turunan Pemakaian pada sheet November 2025 karena dihitung ulang.
- Fitur edit stand, paste 24 nilai dari Excel, pengaturan judul/sumbu, unduh PNG dan CSV,
  serta backup/import JSON disediakan. Tidak termasuk impor workbook Excel otomatis.
