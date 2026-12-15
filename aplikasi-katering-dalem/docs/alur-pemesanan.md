# Alur Pemesanan

Uraikan alur pengguna dari memilih menu hingga pesanan tercatat. Sesuaikan dengan aplikasi sebenarnya.
# Cara Kerja & Alur Pemesanan

## Cara Kerja Sistem
1. **Katalog (`MENU_ITEMS`):** Disimpan sebagai array objek di `src/js/app.js` dan dirender secara dinamis ke `#menuGrid`.
2. **State Keranjang (`cart`):** Menggunakan struktur `Map` untuk menyimpan item terpilih beserta kuantitasnya, lalu memperbarui tampilan keranjang dan total harga secara reaktif.
3. **Generator WhatsApp:** Saat formulir lolos validasi, sistem menyusun teks ringkasan pelanggan, rincian item, total harga, dan catatan pesanan ke dalam URL `https://wa.me/<nomor>?text=<encoded>`.

## Alur Pemesanan Pelanggan
1. Pelanggan menyaring kategori menu (*Semua*, *Nasi Box*, *Prasmanan & Tumpeng*, *Snack Box*) dan menekan **+ Keranjang**.
2. Pelanggan menyesuaikan jumlah porsi (`+`/`-`) atau menghapus item pada panel **Keranjang Pesanan**.
3. Pelanggan mengisi **Nama Pelanggan**, **Nomor WhatsApp Aktif**, **Alamat Pengiriman / Lokasi Acara**, **Tanggal Acara**, dan **Catatan Pesanan** (opsional).
4. Pelanggan menekan **Pesan via WhatsApp** untuk membuka aplikasi/web WhatsApp dengan pesan siap kirim.
