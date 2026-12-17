# Desain Tampilan Katalog Digital O'bakery

Dokumen ini merancang tampilan katalog produk **O'bakery** yang dioptimalkan untuk pelanggan yang mayoritas mengakses lewat HP, menggunakan data yang tersedia per produk (`thumbnail`, `title`, `category`, `price`, `stock`), serta diselaraskan dengan identitas visual pada `index.html`.

---

## 1. Urutan Informasi di Kartu Produk

Informasi di dalam setiap kartu disusun dari atas ke bawah berdasarkan prioritas keputusan pelanggan:

1. **Foto Produk (`thumbnail`)** *(disertai badge **Best Seller** di pojok foto untuk produk unggulan)*
   * **Alasan:** Untuk produk bakery dan dessert, tampilan visual makanan manis adalah pemicu ketertarikan pertama sebelum pelanggan membaca detail lainnya.
2. **Harga (`price`)**
   * **Alasan:** Pelanggan O'bakery terbiasa mencari produk berdasarkan harga; menempatkan harga secara menonjol tepat di bawah foto membuat mereka langsung tahu apakah produk sesuai bujet.
3. **Nama Produk (`title`)**
   * **Alasan:** Memberi kejelasan jenis kue/dessert setelah pelanggan tertarik dengan foto dan harganya, dengan batas maksimal 2 baris agar kartu tetap rapi.
4. **Kategori (`category`)**
   * **Alasan:** Ditampilkan sebagai label singkat di dekat nama produk untuk membantu pelanggan mengenali jenis hidangan tanpa memenuhi ruang layar.
5. **Stok (`stock`)**
   * **Alasan:** Informasi pendukung di bagian bawah (misalnya *"Tersedia: 12"*) untuk meyakinkan pelanggan bahwa produk masih bisa dipesan sebelum menekan tombol pesan.
6. **Tombol Pesan WhatsApp**
   * **Alasan:** Diletakkan paling bawah selebar penuh kartu (*full-width*) dengan tinggi minimal 44–48 piksel agar sangat mudah ditekan dengan ibu jari di layar HP.

---

## 2. Letak Pencarian dan Filter

* **Posisi:** Berada di bagian atas halaman, tepat di bawah judul/header O'bakery dan di atas daftar produk. Di tampilan HP, area ini dibuat tetap menempel di atas saat halaman digulir (*sticky*) atau mudah dijangkau dari atas.
* **Susunan:**
  * **Baris atas:** Kotak **Pencarian** selebar penuh layar (tinggi minimal 44 piksel) dengan teks petunjuk yang jelas.
  * **Baris bawah:** Deretan tombol **Filter Harga** (berupa pilihan rentang harga yang bisa digeser ke samping di HP) serta filter kategori bila diperlukan.
* **Alasan:** Pelanggan di HP melakukan pencarian dan penyaringan harga sebelum menelusuri daftar kue. Susunan bertumpuk dengan tombol filter geser horizontal menghemat ruang vertikal sehingga produk pertama tetap langsung terlihat di layar HP.

---

## 3. Jumlah Kolom di HP dan Desktop

* **Tampilan HP (layar kecil):** **1 kolom**
  * **Alasan:** Layar HP sempit; 1 kolom memastikan foto dessert tampil besar dan menggugah selera, teks nama dan harga mudah dibaca tanpa terpotong, serta tombol Pesan WhatsApp cukup lebar dan nyaman ditekan tanpa risiko salah sentuh.
* **Tampilan Tablet (layar sedang):** **2 kolom**
  * **Alasan:** Memanfaatkan ruang layar yang lebih lega tanpa membuat kartu terlalu sempit.
* **Tampilan Desktop (layar lebar):** **3 kolom** (di dalam lebar area utama sekitar 1160 piksel, senada dengan `index.html`)
  * **Alasan:** Memberi jarak pandang yang seimbang, rapi, dan memungkinkan pelanggan melihat beberapa pilihan kue sekaligus tanpa terasa penuh sesak.

---

## 4. Warna dan Font (Senada dengan `index.html`)

### Palet Warna (Kode Hex)
* **Latar Belakang Utama:** `#0c0e12` — Warna gelap dasar yang konsisten dengan `index.html`, membuat foto kue dan dessert terlihat lebih kontras dan menonjol.
* **Latar Kartu Produk & Panel Filter:** `#15181e` — Memberi batas visual yang halus antara kartu dengan latar belakang utama tanpa garis yang mencolok.
* **Latar Kolom Pencarian & Label/Badge:** `#1b1f27` — Membedakan area interaksi (kotak ketik dan label kategori) dari permukaan kartu.
* **Teks Utama (Nama Produk & Harga):** `#f4f4f5` — Putih lembut dengan kontras tinggi di atas latar gelap sehingga teks sangat mudah dibaca di layar HP.
* **Teks Sekunder (Kategori & Info Stok):** `#a1a1aa` — Abu-abu terang untuk membedakan informasi pendukung dari informasi utama.
* **Teks Redup (Placeholder Pencarian):** `#71717a` — Memberi petunjuk isian tanpa mengganggu fokus pada teks aktif.
* **Tombol Utama (Pesan WhatsApp) & Aksen Terang:** Gradasi terang `#f8fafc` ke `#cbd5e1` hingga `#94a3b8` dengan teks gelap `#0c0e12` — Senada dengan gaya tombol pada `index.html`, sangat menonjol secara visual, dan kontrasnya tinggi sehingga mudah dikenali dan ditekan.

### Tipografi (Font)
* **Nama Merek O'bakery (Judul Header):** `Playfair Display` — Memberi kesan elegan dan hangat khas bakery rumahan, selaras dengan font monogram di `index.html`.
* **Judul Bagian, Harga, & Tombol:** `Plus Jakarta Sans` — Tegas, modern, dan rapi untuk angka harga serta label tombol agar cepat terbaca.
* **Nama Produk, Kategori, Stok, & Pencarian:** `Inter` — Dirancang khusus untuk keterbacaan tinggi di layar digital, termasuk pada ukuran teks standar HP (minimal 14–16 piksel).

### Standar Kenyamanan di HP
* Ukuran teks minimal **14 piksel** untuk informasi pendukung dan **16 piksel atau lebih** untuk nama produk serta harga agar tidak perlu diperbesar (*zoom*).
* Tinggi minimal tombol, kotak pencarian, dan chip filter adalah **44–48 piksel** dengan jarak antar elemen yang cukup agar nyaman ditekan jari.


---

## 5. Tampilan dan Kalimat untuk Kondisi Khusus

Berikut rancangan tampilan dan kalimat yang dilihat pelanggan pada kondisi tertentu, menggunakan bahasa yang ramah dan mudah dipahami tanpa istilah teknis.

### 1. Produk Sedang Dimuat
* **Yang Dilihat Pelanggan:**
  Di area daftar kue muncul beberapa kotak bayangan menyerupai bentuk kartu produk yang berkedip pelan, disertai kalimat di bagian atas:
  > *"Sebentar ya, daftar kue O'bakery sedang disiapkan..."*
* **Yang Bisa Dilakukan Pelanggan:**
  Menunggu beberapa detik hingga foto, nama, dan harga kue tampil lengkap di layar.

### 2. Gagal Memuat Produk
* **Yang Dilihat Pelanggan:**
  Daftar menu digantikan oleh kotak pemberitahuan di tengah layar berisi kalimat:
  > *"Maaf, daftar kue belum bisa ditampilkan. Sepertinya koneksi internet sedang kurang stabil."*
  Di bawah kalimat tersebut tersedia tombol besar **Coba Muat Lagi** dan pilihan **Tanya Menu via WhatsApp**.
* **Yang Bisa Dilakukan Pelanggan:**
  Mengetuk tombol **Coba Muat Lagi** untuk membuka ulang daftar kue, atau langsung mengetuk **Tanya Menu via WhatsApp** agar tetap bisa melihat menu dan memesan lewat chat.

### 3. Hasil Pencarian Kosong
* **Yang Dilihat Pelanggan:**
  Area daftar kue menampilkan pesan ramah di tengah layar:
  > *"Kue yang kamu cari belum ditemukan. Coba ganti kata pencarian atau ubah pilihan harganya ya."*
  Di bawahnya tersedia tombol besar **Tampilkan Semua Kue**.
* **Yang Bisa Dilakukan Pelanggan:**
  Mengetuk **Tampilkan Semua Kue** untuk melihat kembali seluruh menu O'bakery, atau mengetik ulang nama kue lain dan mengganti pilihan rentang harga di bagian atas.

### 4. Stok Habis
* **Yang Dilihat Pelanggan:**
  Kartu kue tetap tampil dengan warna sedikit lebih redup, bagian foto diberi tanda **Habis**, dan keterangan stok berubah menjadi:
  > *"Stok hari ini habis"*
  Tombol di bagian bawah kartu berubah menjadi **Tanya Kapan Ada Lagi**.
* **Yang Bisa Dilakukan Pelanggan:**
  Memilih kue lain yang masih tersedia, atau mengetuk tombol **Tanya Kapan Ada Lagi** untuk langsung menanyakan jadwal pembuatan berikutnya lewat WhatsApp O'bakery.

### 5. Foto Produk Tidak Muncul
* **Yang Dilihat Pelanggan:**
  Kotak foto pada kartu kue tetap berbentuk rapi dengan latar gelap lembut, gambar ikon kue sederhana, serta tulisan singkat di tengahnya:
  > *"Foto kue belum tersedia"*
  Harga, nama kue, kategori, stok, dan tombol **Pesan via WhatsApp** tetap tampil seperti biasa di bawahnya.
* **Yang Bisa Dilakukan Pelanggan:**
  Tetap melihat harga dan memesan kue tersebut lewat tombol **Pesan via WhatsApp**, atau sekalian meminta foto terbarunya lewat chat sebelum memesan.
