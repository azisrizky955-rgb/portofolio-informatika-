# Rencana & Checklist Pengujian

| ID | Skenario Uji | Langkah | Hasil yang Diharapkan |
|---|---|---|---|
| TC-01 | Filter kategori menu | Klik tombol *Nasi Box*, lalu *Snack Box*, lalu *Semua* | Hanya kartu menu sesuai kategori yang tampil |
| TC-02 | Tambah & ubah kuantitas keranjang | Klik *+ Keranjang*, lalu klik `+` dan `-` | Jumlah item dan estimasi total Rupiah terhitung akurat |
| TC-03 | Validasi form kosong / keranjang kosong | Klik *Pesan via WhatsApp* tanpa mengisi data | Muncul pesan peringatan pada field wajib dan tidak membuka WhatsApp |
| TC-04 | Submit pesanan valid | Isi semua field wajib dan klik *Pesan via WhatsApp* | Tab/jendela baru terbuka ke `wa.me` berisi nama, WA, tanggal, alamat, item, total, dan catatan |
| TC-05 | Tampilan responsif | Ubah lebar layar ke ~375px (mobile) | Grid berubah menjadi 1 kolom tanpa overflow horizontal |
