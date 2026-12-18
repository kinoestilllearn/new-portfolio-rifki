# Portofolio Rifki Adi Nugroho

[Buka portofolio](https://rifki-adi-nugroho.vercel.app/)

Saya mendokumentasikan 11 proyek perbaikan di area BIW dan Closure, Body Shop PT SGMW Motor Indonesia. Setiap proyek menjelaskan masalah, tindakan perbaikan, dan hasilnya. Bagian Keahlian IT memuat pengalaman saya mengembangkan situs NTR Law Office.

Situs tersedia dalam bahasa Indonesia dan Inggris, dengan tema terang dan gelap. Pengunjung bisa memfilter proyek, membuka detail dari ilustrasi robot las, serta membaca CV dan portofolio dalam format PDF.

## Menjalankan situs secara lokal

Dari direktori utama repositori, jalankan perintah berikut dengan Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Buka [localhost di port 8000](http://127.0.0.1:8000/). Situs ini menggunakan HTML, CSS, dan JavaScript statis. Tidak diperlukan proses build.

## Memperbarui konten

- `index.html` memuat halaman, profil, ilustrasi, dan data proyek dalam elemen `script` dengan ID `data`.
- `assets/` memuat berkas CSS dan JavaScript untuk tata letak, navigasi, dan animasi.
- `Rifki_Adi_Nugroho_CV.pdf` dan `Rifki_Adi_Nugroho_Portofolio.pdf` terhubung langsung ke tombol dokumen. Pertahankan nama berkas saat mengganti PDF agar tautan tetap berfungsi.
