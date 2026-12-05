# Ruang Kerja PWA — GitHub Pages

Paket ini berisi halaman PWA untuk membuka Trading Journal dan Survei PBB. Situs memakai manifest dan service worker, sehingga browser dapat memasangnya dan menyimpan halaman aplikasi untuk penggunaan offline setelah kunjungan pertama saat online.

## Publikasikan di GitHub Pages

1. Buat repository GitHub baru.
2. Unggah **isi folder ini** ke root repository (`index.html`, `manifest.webmanifest`, `service-worker.js`, `styles.css`, serta folder `apps` dan `icons`). Jangan unggah folder `outputs` secara keseluruhan.
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu simpan.
5. Setelah situs selesai diterbitkan, buka alamat GitHub Pages menggunakan HTTPS. Kunjungi kedua aplikasi saat online sekali agar service worker dapat menyimpan berkasnya. Browser yang mendukung PWA akan menawarkan tombol **Pasang aplikasi** atau pilihan instalasi dari menu browser.

## Privasi data survei

Versi `apps/survey-pbb.html` dalam paket publik ini **sudah dibersihkan dari daftar referensi nama/NIK dan data peta bidang yang tertanam**. Karena itu pencarian/prefill berdasarkan master lama dan fitur sketsa peta yang bergantung pada data tersebut tidak memiliki data referensi bawaan. Aplikasi tetap dapat dipakai untuk input survei baru. Jangan unggah file survei PBB lokal yang berisi data warga ke repository atau GitHub Pages publik.

GitHub Pages menyajikan situs kepada publik, termasuk pada kondisi tertentu ketika repository sumbernya privat. Periksa visibilitas sebelum mengunggah data. Lihat [panduan GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

## Data aplikasi

Catatan yang dibuat disimpan oleh browser pada perangkat itu. PWA tidak menyinkronkan data antarperangkat. Gunakan fitur cadangan/pulihkan di masing-masing aplikasi untuk memindahkan catatan; jangan menyimpan cadangan yang berisi data warga di repository publik.

## Struktur

```text
index.html
manifest.webmanifest
service-worker.js
styles.css
apps/
  trading-journal.html
  survey-pbb.html
icons/
  icon-192.png
  icon-512.png
```
