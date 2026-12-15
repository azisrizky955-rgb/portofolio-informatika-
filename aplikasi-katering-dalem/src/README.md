Letakkan file HTML, CSS, JavaScript, dan Google Apps Script (.gs) yang benar-benar digunakan di folder ini.
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Katering Dalem — Katalog & Pemesanan</title>
  <link rel="stylesheet" href="css/style.css" />
</head>
<body>
  <header class="topbar">
    <div class="container topbar-inner">
      <div>
        <h1>Katering Dalem</h1>
        <p class="subtitle">Katalog menu harian, nasi box, dan paket acara</p>
      </div>
      <div class="cart-badge" id="cartSummaryBadge">
        Keranjang: <strong id="headerItemCount">0</strong> item • <strong id="headerTotalPrice">Rp0</strong>
      </div>
    </div>
  </header>

  <main class="container main-grid">
    <section class="catalog-section" aria-label="Katalog Menu">
      <div class="section-header">
        <h2>Katalog Menu</h2>
        <div class="filter-group" role="tablist" aria-label="Filter Kategori">
          <button class="filter-btn active" data-category="all" type="button">Semua</button>
          <button class="filter-btn" data-category="Nasi Box" type="button">Nasi Box</button>
          <button class="filter-btn" data-category="Prasmanan & Tumpeng" type="button">Prasmanan &amp; Tumpeng</button>
          <button class="filter-btn" data-category="Snack Box" type="button">Snack Box</button>
        </div>
      </div>
      <div id="menuGrid" class="menu-grid"></div>
    </section>

    <aside class="order-panel" aria-label="Keranjang dan Formulir Pemesanan">
      <div class="card">
        <h2>Keranjang Pesanan</h2>
        <div id="cartItemsContainer" class="cart-items">
          <p class="empty-state">Keranjang masih kosong. Pilih menu di sebelah kiri.</p>
        </div>
        <div class="cart-total-row">
          <span>Estimasi Total</span>
          <strong id="cartTotalText">Rp0</strong>
        </div>
      </div>

      <div class="card">
        <h2>Formulir Pemesanan</h2>
        <form id="orderForm" novalidate>
          <div class="form-group">
            <label for="customerName">Nama Pelanggan *</label>
            <input type="text" id="customerName" name="customerName" placeholder="Contoh: Rizky Pratama" required />
            <small class="error-msg" id="errName"></small>
          </div>

          <div class="form-group">
            <label for="customerWa">Nomor WhatsApp Aktif *</label>
            <input type="tel" id="customerWa" name="customerWa" placeholder="Contoh: 081234567890" required />
            <small class="error-msg" id="errWa"></small>
          </div>

          <div class="form-group">
            <label for="eventAddress">Alamat Pengiriman / Lokasi Acara *</label>
            <textarea id="eventAddress" name="eventAddress" rows="3" placeholder="Jl. Contoh No. 12, RT/RW, Kelurahan, Kecamatan" required></textarea>
            <small class="error-msg" id="errAddress"></small>
          </div>

          <div class="form-group">
            <label for="eventDate">Tanggal Acara *</label>
            <input type="date" id="eventDate" name="eventDate" required />
            <small class="error-msg" id="errDate"></small>
          </div>

          <div class="form-group">
            <label for="orderNotes">Catatan Pesanan</label>
            <textarea id="orderNotes" name="orderNotes" rows="2" placeholder="Contoh: Level pedas sedang, antar jam 09.00 WIB"></textarea>
          </div>

          <button type="submit" class="btn-primary btn-block" id="submitOrderBtn">
            Pesan via WhatsApp
          </button>
          <p id="formFeedback" class="feedback-msg" role="status"></p>
        </form>
      </div>
    </aside>
  </main>

  <script src="js/app.js"></script>
</body>
</html>
