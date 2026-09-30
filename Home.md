# Dokumentasi Web PT Media Tulisan Manusia

Selamat datang di pusat dokumentasi repositori `beranda` untuk situs resmi **mediatulisanmanusia.com**. Wiki ini berfungsi sebagai panduan teknis operasional untuk mengelola, memperbarui, dan memelihara ekosistem web perusahaan.

## 1. Informasi Proyek
* **Nama Entitas:** PT Media Tulisan Manusia (Tulisanmanusia Group)
* **Domain Utama:** mediatulisanmanusia.com
* **Platform Hosting:** GitHub Pages
* **Tumpukan Teknologi (Tech Stack):** HTML5, CSS (Tailwind CSS), dan JavaScript.
* **Integrasi Layanan:** Google Analytics 4 (GA4), Google Search Console, Firebase, dan Google Apps Script.

## 2. Struktur Direktori Utama
Memahami tata letak file untuk mempermudah pembaruan konten:
* `/index.html` - Halaman utama (*landing page*) yang memuat profil perusahaan, layanan, dan portofolio.
* `/css/` - Folder penyimpanan *stylesheet*, termasuk kustomisasi tampilan dari Tailwind.
* `/js/` - Skrip fungsional interaktif untuk navigasi dan penanganan formulir.
* `/assets/` - Folder penyimpanan gambar, logo, desain karosel media sosial, dan aset visual lainnya.
* `/karya/` - Direktori khusus untuk halaman publikasi karya sastra (Cerpen, Pentigraf, Puisi, Artikel).

## 3. Standar Operasional Pembaruan (SOP)
### A. Menambah Publikasi Karya Sastra Baru
1. Buat file HTML baru di dalam folder `/karya/` dengan format penamaan yang ramah SEO (contoh: `cerpen-judul-karya.html`).
2. Terapkan *meta tags* dan *schema markup* pada bagian `<head>` untuk optimalisasi mesin pencari.
3. Perbarui tautan navigasi di halaman utama agar karya terbaru dapat diakses oleh pengunjung.

### B. Pembaruan Layanan Penerbitan & Hak Cipta
1. Jika terdapat penyesuaian prosedur layanan penerbitan (berindeks QRCBN) atau konsultasi hak cipta, lakukan pengeditan langsung pada blok layanan di `index.html`.
2. Pastikan tombol *Call-to-Action* (CTA) selalu mengarah ke tautan yang valid, baik itu formulir berbasis Google Apps Script maupun kontak resmi perusahaan.

## 4. Alur Kerja Penerbitan (Deployment)
* Sistem *Continuous Deployment* (CI/CD) telah aktif menggunakan GitHub Actions.
* Setiap kali menekan **Commit changes** pada cabang `main`, sistem akan otomatis melakukan *build* dan menayangkan perubahan ke publik.
* Proses ini memakan waktu 1-2 menit. Status dapat dipantau langsung melalui tab **Actions**.

## 5. Pemeliharaan Rutin
* **Pemantauan Trafik:** Periksa performa pengindeksan situs secara berkala menggunakan Google Search Console dan GA4.
* **Pembersihan Log:** *Workflow* pembersihan otomatis berjalan terjadwal untuk menghapus riwayat log lama dan menjaga repositori tetap efisien.
