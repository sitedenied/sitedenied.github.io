# Site Denied

Halaman error 403 (Access Blocked) statis untuk jaringan yang memblokir situs tertentu. Tampilannya minimalis, responsif, dan tidak butuh dependensi apa pun.

## Fitur

- Tampilan sederhana dengan satu pesan utama
- Reference ID unik berbasis waktu (zona Asia/Jakarta)
- Menampilkan IP publik pengunjung lewat [ipify](https://www.ipify.org)
- Redirect otomatis ke halaman aman setelah 10 detik
- Satu file HTML, tanpa library atau proses build

## Struktur

```
.
├── index.html
└── README.md
```

## Penggunaan

Buka `index.html` langsung di browser, atau deploy ke hosting statis seperti GitHub Pages. Untuk dipakai sebagai halaman blokir, arahkan server atau DNS sinkhole ke halaman ini.

## Kustomisasi

Semua pengaturan ada di `index.html`:

| Yang diubah | Lokasi |
|-------------|--------|
| Tujuan redirect | atribut `href` pada `#safe-link` |
| Durasi hitung mundur | variabel `REDIRECT_SECONDS` |
| Teks pesan | elemen `h1` dan `p` di dalam `.card` |

## Catatan

- IP address diambil dari `api.ipify.org`, sehingga membutuhkan koneksi ke layanan tersebut. Jika gagal, tampil "unavailable".

## Kontribusi

Saran dan perbaikan dipersilakan lewat issue atau pull request.
