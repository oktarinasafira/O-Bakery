# Design System & Blueprint — Warm Artisanal Bakery (`design.md`)

Dokumen ini berisi spesifikasi desain (*design system*, token warna, tipografi, layout, dan komponen) yang disusun berdasarkan referensi visual **Gourmet Desserts** bertema **Warm Artisanal Bakery & Soft Editorial Cream**.

---

## 1. Konsep & Arahan Visual

- **Gaya Utama:** Warm Artisanal Bakery, Soft Editorial Cream, Elevated Tactile Cards.
- **Kesan Pertama:** Hangat, elegan, menggugah selera (*appetizing*), dan bersih seperti etalase toko kue butik.
- **Motif Visual:**
  - Latar belakang krem hangat (*parchment / vanilla cream*) dengan pencahayaan lembut di area hero.
  - Kartu produk berwarna krem gading lembut dengan sudut membulat dan bayangan halus sehingga tampak timbul (*floating tactile cards*).
  - **Variasi Kartu Kontras Gelap (*Dark Espresso Card*):** Produk tertentu atau produk unggulan (seperti varian cokelat/unggulan di kolom paling kanan) menggunakan latar cokelat espresso gelap untuk memberi ritme visual sekaligus menjadi titik fokus mata.
  - Seluruh elemen di dalam kartu (foto, judul, harga, tombol) disusun **rata tengah** (*center-aligned*).

---

## 2. Design Tokens (Warna & Permukaan)

### Palet Warna
| Token | Nilai | Penggunaan |
| :--- | :--- | :--- |
| `--bg-base` | `#EFE0C8` | Latar belakang utama halaman (krem hangat) |
| `--bg-gradient` | `linear-gradient(180deg, #F5E9D6 0%, #EAD5B5 100%)` | Gradasi latar belakang halus dari atas ke bawah |
| `--bg-hero-glow` | `radial-gradient(circle at 70% 35%, #FAF3E6 0%, transparent 60%)` | Pencahayaan lembut di belakang foto produk utama pada hero |
| `--bg-card-light` | `#F7EFE2` | Permukaan kartu produk standar (krem gading terang) |
| `--bg-card-dark` | `#2E2A25` | Permukaan kartu aksen gelap (*espresso*) untuk produk spesial/unggulan |
| `--text-primary` | `#2B2520` | Teks judul produk, harga, dan menu navigasi di atas latar terang |
| `--text-secondary` | `#5E544A` | Teks deskripsi hero dan informasi pendukung (berat/stok) |
| `--text-accent-gold` | `#B58E52` | Warna emas-karamel pada judul display hero (*GOURMET DESSERTS*) |
| `--text-on-dark` | `#F7EFE2` | Teks judul dan harga di atas kartu gelap (`--bg-card-dark`) |
| `--text-muted-on-dark` | `#C8BEB2` | Informasi pendukung di atas kartu gelap |
| `--btn-bg` | `#3A352F` | Latar tombol kapsul utama (*View Menu*, *Add to Cart* / *Pesan*) |
| `--btn-bg-hover` | `#26221E` | Warna tombol saat disentuh (*hover*) |
| `--btn-text` | `#FAF3E6` | Teks di dalam tombol gelap |

### Border Radius & Shadow
- `--radius-card`: `16px` (sudut membulat kartu produk)
- `--radius-pill`: `9999px` (tombol kapsul *View Menu* dan tombol aksi di dalam kartu)
- `--shadow-card`: `0 10px 28px rgba(68, 48, 24, 0.10)` (bayangan hangat lembut di bawah kartu)
- `--shadow-btn`: `0 4px 12px rgba(43, 37, 32, 0.18)` (bayangan halus tombol)

---

## 3. Tipografi

| Peran | Rekomendasi Font | Ukuran & Gaya |
| :--- | :--- | :--- |
| **Navbar Menu** | `Plus Jakarta Sans` / `Inter` | `11px–12px`, Uppercase, `letter-spacing: 0.14em`, `font-weight: 500`, rata tengah |
| **Hero Display Title** | `Cormorant Garamond` / `Playfair Display` | `clamp(2.5rem, 6vw, 4.25rem)`, Uppercase, `font-weight: 500`, `line-height: 1.05`, `letter-spacing: 0.04em`, warna `--text-accent-gold` |
| **Hero Subtitle / Body** | `Inter` / `Plus Jakarta Sans` | `14px–15px`, `line-height: 1.55`, warna `--text-secondary` |
| **Card Title** | `Cormorant Garamond` / `Plus Jakarta Sans` | `18px–20px`, `font-weight: 600`, `line-height: 1.25`, rata tengah |
| **Harga & Info Tambahan** | `Inter` | `13px–14px`, `font-weight: 500`, rata tengah (contoh: `$8.00 · 150g` atau `Rp55.000 · Tersedia: 12`) |
| **Button Label** | `Inter` / `Plus Jakarta Sans` | `12px–13px`, `font-weight: 500–600`, warna `--btn-text` |

---

## 4. Layout Grid & Spacing

- **Container Maksimal:** `1120px` (`margin: 0 auto`, `padding: 0 24px`).
- **Jarak Antar Section:** `48px–64px` antara hero dan grid produk.
- **Grid Katalog Produk:**
  - **Desktop (`>= 1024px`):** **4 kolom** (`repeat(4, 1fr)`), jarak antar kartu (`gap`) `20px`.
  - **Tablet (`640px – 1023px`):** **2 kolom** (`repeat(2, 1fr)`), `gap` `18px`.
  - **HP (`< 640px`):** **1 kolom** (atau **2 kolom** ringkas), tinggi tombol minimal `44px` agar mudah ditekan.

---

## 5. Struktur & Spesifikasi Tiap Section

### A. Navbar (Top Center)
- **Struktur:** 1 baris menu teks rata tengah di bagian paling atas halaman (`HOME`, `MENU`, `ABOUT`, `DELIVERY`, `LOCATIONS`, `CONTACT`) tanpa latar kotak atau garis pembatas.
- Jarak antar tautan `24px–32px` di desktop; di HP dapat disederhanakan atau digeser horizontal.

### B. Hero Section (2 Kolom Asimetris)
- **Grid:** `1fr 1.1fr` di desktop (di HP ditumpuk vertikal: foto di atas atau teks di atas).
- **Kolom Kiri (Teks & Aksi):**
  - Rata tengah terhadap blok teks:
  - Judul besar 2 baris (`GOURMET` / `DESSERTS`) berwarna emas-karamel.
  - Deskripsi singkat 3 baris di bawah judul.
  - 1 tombol kapsul gelap (`View Menu`) dengan padding nyaman (`12px 32px`).
- **Kolom Kanan (Visual Produk Utama):**
  - Foto produk utama berukuran besar (misal croissant atau signature cake) dengan bayangan lembut yang menyatu langsung dengan latar belakang krem.

### C. Kartu Produk (*Product Card*)
- **Susunan Vertikal (Rata Tengah):**
  1. **Foto Produk:** Di bagian atas kartu dengan rasio rapi dan latar bersih.
  2. **Nama Produk:** Maksimal 2 baris, rata tengah.
  3. **Harga & Detail Singkat:** 1 baris di bawah nama (misal harga + berat/stok).
  4. **Tombol Aksi Kapsul:** Selebar ±80–100% area dalam kartu, sudut penuh (`--radius-pill`), tinggi minimal `40px–44px`.
- **Pola Kartu Gelap (*Highlight Pattern*):**
  - Pada grid 4 kolom, kolom ke-4 di tiap baris (atau produk unggulan/*Best Seller*) menggunakan `--bg-card-dark` (`#2E2A25`) dengan teks `--text-on-dark` (`#F7EFE2`). Tombol tetap menggunakan `--btn-bg` dengan border tipis halus `rgba(255, 255, 255, 0.14)` agar tetap terlihat jelas di atas kartu gelap.
