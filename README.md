# Slate PNG Generator

Generator slate (clapper/title card) berbasis web untuk OpenToonz. Teks diisi lewat form, lalu hasilnya diunduh sebagai PNG transparan dengan ukuran sesuai template referensi.

## Fitur

- Preview langsung saat mengisi form.
- Export PNG transparan (hanya teks, tanpa template).
- Template referensi bisa diganti lewat input file, atau memakai template bawaan.
- Opsi tampilkan/sembunyikan panduan posisi di preview (tidak ikut ter-export).
- Pengaturan font, ukuran, ketebalan, warna, dan posisi per elemen.
- Frame counter otomatis diubah menjadi `detik + frame` sesuai FPS.

## Struktur Proyek

```
slate-generator/
├── index.html
├── style.css
├── script.js
├── LO_200dpi_personal_project.png   template referensi (opsional)
├── manifest.webmanifest
├── favicon.ico
├── Slate-Generator.ico
├── README.md
└── .gitignore
```

## Cara Menjalankan

Cukup buka `index.html` di browser. Tidak perlu server, tidak perlu instalasi.

Kalau template bawaan tidak terbaca, jalankan server lokal dari folder proyek:

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Cara Pakai

1. Isi **TITLE.**, **NO.**, **S.** (scene), **C.** (cut), total frame, dan FPS.
2. Atur font, ukuran, warna, dan posisi jika perlu.
3. Cek hasilnya di preview.
4. Klik **Download PNG Transparan**. File tersimpan dengan nama `slate_S{scene}_C{cut}.png`.

Tombol **Reset Posisi & TITLE** mengembalikan nilai posisi dan ukuran TITLE ke default.

## Catatan Pengembangan

- Ukuran dasar desain adalah 2360 px lebar. Skala teks dihitung dari lebar kanvas, jadi posisi tetap proporsional saat template diganti.
- Posisi teks dalam persen dari lebar/tinggi kanvas (`w * 0.095`, `w * 0.360`, dan seterusnya di `script.js`).
- Jika mengganti template, pastikan ukuran dan posisi kolom sesuai. Koordinat dihitung manual, belum otomatis dari template.

## Lisensi

Proyek pribadi. Template dan branding VAIZU / PERSONAL PROJECT milik pemilik proyek.
