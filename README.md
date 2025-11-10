# 🛍️ Perancangan Basis Data Sistem Toko Online

Proyek ini merupakan **Tugas Besar Mata Kuliah Perancangan Basis Data** yang bertujuan untuk merancang sistem basis data untuk platform *Toko Online*.  
Sistem ini dirancang agar mampu mengelola aktivitas pengguna (admin, penjual, pembeli), produk, transaksi, ulasan, dan pembayaran secara terstruktur dan efisien.

---

## 📘 Deskripsi Proyek
Toko Online adalah platform e-commerce yang memungkinkan pengguna untuk melakukan transaksi jual beli produk secara digital.  
Basis data ini dirancang untuk mendukung proses bisnis utama seperti:
- Registrasi dan manajemen pengguna (pembeli, penjual, dan admin)
- Pengelolaan produk dan toko
- Proses transaksi dan pembayaran
- Pemberian ulasan dan rating produk

---

## ⚙️ Aturan Bisnis Utama
1. Pengguna terbagi menjadi **Pembeli**, **Penjual**, dan **Admin**.  
2. Setiap **Penjual** hanya memiliki satu toko.  
3. Setiap **Pembeli** dapat melakukan banyak transaksi.  
4. **Produk** dapat memiliki lebih dari satu kategori.  
5. **Pembayaran** harus diverifikasi oleh **Admin** sebelum pesanan dikirim.  
6. **Ulasan** hanya dapat diberikan setelah pesanan selesai.  

---

## 🧩 Entitas Utama
- **Pengguna** (supertype) dengan subtype: Pembeli, Penjual, dan Admin  
- **Toko**  
- **Produk**  
- **Kategori**  
- **Transaksi**  
- **DetailTransaksi**  
- **Pembayaran**  
- **Ulasan**

---

## 🧠 Proses Perancangan
1. Identifikasi aturan bisnis dan entitas  
2. Pembuatan **ERD (Entity Relationship Diagram)**  
3. Translasi ERD ke **Skema Relasi**  
4. Proses **Normalisasi** hingga bentuk **3NF (Third Normal Form)**  

---

## 🗃️ Hasil Akhir
- **ERD**  
- **Skema Relasi Basis Data**  
- **Normalisasi Tabel (1NF - 3NF)**  
- **Dokumentasi Laporan Lengkap (PDF)**  

