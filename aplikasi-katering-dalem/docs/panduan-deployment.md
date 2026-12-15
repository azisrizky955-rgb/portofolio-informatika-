# Panduan Deployment

Jika menggunakan Google Apps Script, jelaskan file script, koneksi spreadsheet, konfigurasi, dan deployment. Jangan masukkan token atau kredensial.
# Panduan Konfigurasi

1. **Mengubah Nomor WhatsApp Admin:**
   Buka `src/js/app.js` dan ubah nilai konstanta `ADMIN_WHATSAPP_NUMBER` ke format kode negara tanpa tanda `+` atau spasi (contoh: `"6281234567890"`).
2. **Menambah atau Mengubah Menu & Harga:**
   Edit array `MENU_ITEMS` di `src/js/app.js` dengan properti `id`, `name`, `category`, `price` (angka Rupiah), dan `desc`.
3. **Menyesuaikan Warna & Tipografi:**
   Ubah variabel CSS di bagian `:root` pada `src/css/style.css` (`--primary`, `--bg`, `--surface`, `--radius`).
