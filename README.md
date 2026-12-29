# ZiiWallet Pro v1.0 (prototype)

Aplikasi web responsif/PWA untuk pencatatan keuangan pribadi dengan saldo virtual.

## Fitur
- Dashboard saldo virtual
- Tambah pemasukan dan pengeluaran
- Riwayat transaksi
- Statistik bulan berjalan
- Profil sederhana
- Ekspor/impor cadangan JSON
- Penyimpanan lokal browser (localStorage)
- Manifest PWA dan service worker untuk instalasi saat di-host melalui HTTPS

## Menjalankan
Buka `index.html` di browser untuk uji coba. Untuk instalasi PWA, host folder ini pada HTTPS, buka URL dari Chrome Android, lalu pilih **Install app / Tambahkan ke layar utama**.

## Batasan penting
Ini prototipe satu perangkat. Data disimpan lokal dan belum terenkripsi atau tersinkronisasi. Jangan gunakan untuk menyimpan kredensial bank, PIN pembayaran, atau data sensitif. Saldo adalah catatan virtual, bukan uang sungguhan. Sebelum distribusi luas, perlu audit keamanan, penyimpanan aman, pengujian, dan pengembangan wrapper Android native bila APK diperlukan.
