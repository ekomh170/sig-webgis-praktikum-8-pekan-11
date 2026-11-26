# WebGIS Django Praktikum 8 SIG (Pekan 11)

Visualisasi peta interaktif dengan Leaflet.js 1.9.4 di atas Django 6.1: memuat file GeoJSON dan
data non-spasial JSON dari folder `static/json`, lalu menampilkannya sebagai peta tematik
(choropleth). Project `webumkm` melanjutkan Praktikum 7 dan berisi dua app: `petaindonesia` dan
`gempabumi`.

## Halaman baru di Praktikum 8

| URL                           | Isi                                                                 |
| ----------------------------- | ------------------------------------------------------------------- |
| `/petaindonesia/peta01/`      | Peta dasar OpenStreetMap (`L.map`, `L.tileLayer`)                   |
| `/petaindonesia/peta02/`      | Marker, circle, polygon, dan popup                                  |
| `/petaindonesia/peta03/`      | Objek GeoJSON titik Kampus A STT-NF (`L.geoJSON`)                   |
| `/petaindonesia/provinsi/`    | Praktikum: 34 provinsi dari `static/json/provinces.json`            |
| `/petaindonesia/petani_jawa/` | Praktikum Mandiri: poligon 6 provinsi Pulau Jawa + data petani 2024 |

Halaman Praktikum 7 (`/`, `/welcome/`, `/petasatu/`, `/petadua/`, `/gempabumi/`) tetap tersedia.

## Data di `static/json`

| File                        | Isi                                                                 | Sumber                                            |
| --------------------------- | ------------------------------------------------------------------- | ------------------------------------------------- |
| `provinces.json`            | Titik pusat 34 provinsi (id, name, latitude, longitude)             | github.com/rojulman/leaflet                       |
| `31.geojson` … `36.geojson` | Poligon (MultiPolygon) provinsi di Pulau Jawa, nama file = kode BPS | bahan praktikum dari dosen                        |
| `petani_jawa.json`          | Luas, populasi, jumlah petani, luas panen padi per provinsi (2024)  | `data/petani_jawa.csv`, dikonversi di csvjson.com |

Angka di `data/petani_jawa.csv` ditulis tanpa pemisah ribuan dan memakai titik desimal
(`37053.33`). Dengan format Indonesia (`37.053,33`), csvjson.com menghasilkan teks, dan
`13.416` malah terbaca sebagai angka 13,416.

Peta Praktikum Mandiri bisa diwarnai menurut kepadatan penduduk, jumlah petani, luas panen padi,
petani per 1.000 penduduk, atau luas panen padi per petani. Data spasial dan non-spasial digabung di
browser berdasarkan kode provinsi.

## Tampilan

Halaman Praktikum 8 dapat dipakai di laptop maupun ponsel. Pada peta Praktikum Mandiri, variabel
dipilih lewat tombol di panel kiri, data provinsi muncul di kartu info saat kursor diarahkan atau
provinsi diketuk, dan daftar peringkat provinsi dapat diklik untuk memperbesar peta ke provinsi
tersebut. Di layar sempit, peta tampil di atas dan panel di bawahnya. Beranda dan panel halaman peta
juga menampilkan identitas pembuat (nama, NIM, program studi, semester, dan angkatan).

## Menjalankan (Windows)

Butuh Python 3.12 atau lebih baru (syarat Django 6.1).

```
git clone https://github.com/ekomh170/sig-webgis-praktikum-8-pekan-11.git
cd sig-webgis-praktikum-8-pekan-11
python -m venv webgis
webgis\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Buka http://localhost:8000/petaindonesia/petani_jawa/ atau http://localhost:8000/ untuk daftar
semua halaman.

## Pengujian

```
python manage.py test
```

Sumber data: luas panen padi 2024 dari BPS; peta dasar &copy; OpenStreetMap contributors dan Esri;
data gempa dari BMKG, https://data.bmkg.go.id/gempabumi/ (wajib mencantumkan BMKG sebagai sumber data).

## Dukung Proyek Ini

Kalau repository ini membantu belajarmu, kamu bisa mendukung lewat GitHub Sponsors:

[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/ekomh170)

Memberi ⭐ pada repository ini juga sudah sangat membantu.

> **Catatan:** Dibuat oleh **Eko Muchamad Haryono** ([@ekomh170](https://github.com/ekomh170)) untuk Praktikum 8 mata kuliah Sistem Informasi Geografis, STT Terpadu Nurul Fikri. Silakan dipakai sebagai referensi belajar dan cantumkan nama pembuat bila menyalin sebagian kode.
