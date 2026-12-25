# Changelog

## 1.0.5+7
- Menambahkan menu Kupon Penjual.
- Menghitung 1 kupon untuk nota bernilai minimal Rp100.000 dan 0,5 kupon untuk nota di bawah Rp100.000.
- Menampilkan total nota, total nilai barang, dan kupon keseluruhan serta sejak klaim terakhir.
- Menyimpan riwayat klaim per penjual secara append-only.
- Menyinkronkan klaim kupon lintas perangkat dengan ID UUID dan deduplikasi nota berdasarkan nomor nota.
- Menambahkan migrasi SQLite versi 14 untuk tabel klaim kupon.
- Mempertahankan perubahan nota, transaksi, dan fallback riwayat pada pembaruan sebelumnya.

## Belum termasuk
Editor nota dengan audit perubahan, rekonsiliasi stok, dan penyesuaian pembayaran belum termasuk dalam rilis ini. Tambahan Firestore Rules harus digabungkan dengan rules produksi yang sudah ada sebelum sinkronisasi klaim kupon diandalkan.
