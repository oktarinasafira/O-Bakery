# Rencana Katalog Digital O'bakery

Dokumen ini disusun sebagai panduan pengembangan katalog digital **O'bakery** dalam **1 file HTML** (menyesuaikan `katalog.html` berbasis React yang sebelumnya memakai data DummyJSON). Rencana ini dirancang agar mudah dikerjakan oleh pemula tanpa fitur login, keranjang belanja, maupun pembayaran online.

---

## 1. Masalah Pelanggan

Pelanggan wanita penyuka bakery dan makanan manis O'bakery kesulitan menemukan produk yang sesuai dengan anggaran mereka secara cepat karena harus menunggu dan menggulir foto produk yang dikirim satu per satu lewat WhatsApp.

---

## 2. Fitur dan Alasan Tiap Fitur

| No | Fitur | Alasan |
|---|---|---|
| 1 | **Daftar Produk** | Menggantikan data contoh dari DummyJSON dengan foto, nama, harga Rupiah, dan deskripsi singkat kue O'bakery agar pelanggan bisa melihat semua pilihan menu sekaligus dalam satu tampilan yang rapi tanpa menunggu kiriman foto di chat. |
| 2 | **Pencarian** | Memudahkan pelanggan yang sudah mengincar jenis kue atau rasa tertentu (misalnya *brownies* atau *cheesecake*) untuk langsung menemukan produk yang dicari dalam hitungan detik. |
| 3 | **Filter (Fokus pada Harga)** | Menjawab kebiasaan utama pelanggan O'bakery yang mencari produk berdasarkan harga; dengan filter rentang harga (serta opsi urutkan termurah–termahal), pelanggan langsung melihat kue yang sesuai bujet tanpa perlu bertanya harga satu per satu. |
| 4 | **Tombol Pesan WhatsApp** | Menghubungkan pelanggan langsung ke chat WhatsApp O'bakery dengan format pesan otomatis berisi nama dan harga produk yang dipilih, sehingga proses pemesanan tetap personal dan cepat tanpa perlu keranjang atau sistem pembayaran. |
| 5 | **Tanda Produk Terlaris (*Best Seller*)** | Menampilkan label khusus pada 2–3 produk dessert unggulan untuk membantu pelanggan baru lebih cepat memilih dan membangun kepercayaan tanpa menambah kerumitan teknis atau perawatan harian. |

---

## 3. Urutan Pengerjaan (Satu Fitur per Langkah)

1. **Langkah 1 — Daftar Produk**
   Menyiapkan data produk O'bakery (nama produk, harga dalam Rupiah, kategori singkat, deskripsi, dan tautan/nama file foto) untuk menggantikan data dari DummyJSON di dalam file HTML, lalu memastikan kartu produk tampil rapi terutama di layar HP.

2. **Langkah 2 — Pencarian**
   Menyesuaikan kotak pencarian agar membaca nama dan deskripsi produk O'bakery secara langsung saat pelanggan mengetik kata kunci.

3. **Langkah 3 — Filter**
   Menambahkan tombol atau pilihan filter berdasarkan rentang harga (misalnya di bawah Rp50.000, Rp50.000–Rp100.000, dan di atas Rp100.000) agar pelanggan bisa langsung menyaring produk sesuai anggaran mereka.

4. **Langkah 4 — Tombol Pesan WhatsApp**
   Menambahkan tombol "Pesan via WhatsApp" pada setiap kartu produk yang mengarah ke nomor WhatsApp O'bakery dengan isi pesan otomatis (menyebutkan nama produk dan harganya).

5. **Langkah 5 — Penerapan Tanda *Best Seller* & Uji Coba**
   Menambahkan label *Best Seller* pada 2–3 produk terlaris O'bakery (Pilihan B), lalu menguji seluruh katalog di browser HP dan laptop untuk memastikan pencarian, filter harga, dan tombol WhatsApp berjalan lancar.

---

## 4. Pilihan Keputusan Bisnis (Silakan Pilih Salah Satu)

### Pilihan A: Label Status Ketersediaan (*Ready Stock* vs. *Pre-Order*)
Menampilkan tanda status pada setiap produk apakah kue tersedia hari ini (*Ready Stock*) atau harus dipesan terlebih dahulu (*Pre-Order* H-1/H-2).

* **Kelebihan:**
  * Mengurangi pertanyaan berulang di WhatsApp mengenai kapan kue bisa dikirim.
  * Mencegah kekecewaan pelanggan yang ingin memesan untuk hari yang sama.
* **Kekurangan:**
  * Pemilik usaha perlu memperbarui label status di file HTML setiap kali stok harian habis atau kuota *Pre-Order* berubah.

### Pilihan B: Tanda Produk Terlaris (*Best Seller*) — **[DIPILIH]**
Menampilkan label khusus pada 2–3 produk dessert yang paling banyak disukai atau paling sering dipesan pelanggan.

* **Kelebihan:**
  * Membantu pelanggan baru yang bingung memilih agar lebih cepat mengambil keputusan.
  * Meningkatkan rasa percaya pelanggan terhadap kualitas produk tanpa perlu fitur ulasan atau rating.
  * Perawatannya sangat mudah karena label jarang perlu diubah setiap hari.
* **Kekurangan:**
  * Produk lain yang tidak memiliki label *Best Seller* berisiko kurang dilirik jika tidak dipromosikan secara terpisah.

### Pilihan C: Kategori/Tag Paket Hemat (*Bundling*)
Menyediakan beberapa pilihan paket gabungan (misalnya paket 3 *dessert box* atau paket camilan) dengan harga yang lebih hemat dibandingkan beli satuan.

* **Kelebihan:**
  * Mendorong pelanggan membeli lebih dari satu produk dalam sekali pesan (*upselling*).
  * Sangat menarik bagi pelanggan yang mencari makanan manis untuk acara kumpul, keluarga, atau hantaran.
* **Kekurangan:**
  * Menambah item baru yang perlu difoto dan ditentukan harganya, serta dapat membuat daftar produk terasa penuh jika jumlah paket terlalu banyak.


---

## 5. Keputusan Bisnis Tambahan: Penanganan Produk Stok Habis & Alasannya

- **Keputusan:** Produk yang stoknya habis (`stock = 0`) **tetap ditampilkan** di katalog dengan tanda **Habis**, disertai alasan singkat di kartu (misalnya *"Habis terjual hari ini — dibuat segar kembali besok"*), dan tombol diarahkan ke WhatsApp dengan teks **Tanya Kapan Ada**.
- **Alasan:**
  1. **Pelanggan tetap tahu menu lengkap O'bakery:** Jika produk langsung disembunyikan saat habis, pelanggan bisa mengira O'bakery tidak menjual kue tersebut.
  2. **Mengurangi rasa kecewa & pertanyaan berulang:** Dengan menuliskan alasan singkat (habis terjual hari ini dan akan dibuat segar lagi besok), pelanggan langsung paham situasinya tanpa harus menebak-nebak.
  3. **Menjaga peluang penjualan berikutnya:** Tombol **Tanya Kapan Ada** memudahkan pelanggan yang benar-benar tertarik untuk langsung memesan lebih awal (*booking* untuk besok) lewat WhatsApp.
