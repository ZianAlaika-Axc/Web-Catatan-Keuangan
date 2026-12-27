# KasMawrennzz – Catatan Keuangan

Web catatan keuangan pribadi untuk mencatat pemasukan, pengeluaran, dan transfer antar-dompet, lengkap dengan target tabungan dan anggaran per kategori.

## Fitur

- Catat pemasukan, pengeluaran, dan transfer antar-dompet, lengkap dengan edit transaksi dan urungkan hapus
- Kelola beberapa dompet (tambah, ubah nama/ikon, koreksi saldo), misalnya tunai dan e-wallet
- Target tabungan (goals) dengan progres, riwayat mutasi, pindah antar-celengan, dan ambil tabungan langsung pakai
- Pinjam-piutang dua arah dengan pengingat janji kembali/bayar dan riwayat lunas
- Anggaran bulanan per kategori
- Laporan dan ringkasan keuangan, ekspor CSV sebagai file
- Backup dan pulihkan seluruh data dalam satu file JSON (dari Pengaturan atau Laporan)
- Pengaturan nama sapaan, tema terang/gelap/ikuti perangkat, dan pengingat malam
- Pengguna baru disambut layar awal untuk mengisi nama dan saldo awal, atau melihat data contoh
- Bisa diinstal sebagai PWA dan dibuka offline
- Data tersimpan di browser lewat `localStorage` (kunci `kasku.v2`), jadi tidak terkirim ke server dan tidak tersinkron antar-perangkat

## Struktur file

- `index.html` — struktur halaman
- `style.css` — tampilan dan gaya
- `script.js` — logika aplikasi

## Cara menjalankan

Buka `index.html` di browser, atau deploy folder ini ke layanan hosting statis seperti Vercel.
