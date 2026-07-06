# Moonbyte Collection — Katalog & Form Pemesanan (HTML)

Landing page katalog produk untuk **Moonbyte Collection** berbasis **HTML + CSS + JavaScript** (tanpa backend). Halaman ini menampilkan katalog (Kalung & Cincin), fitur pencarian, keranjang, pilihan metode pembayaran, lalu mengirim detail pesanan ke **WhatsApp**.

## Fitur

- Sidebar navigasi (responsive, bisa dibuka/tutup di mobile)
- Hero banner + slider rekomendasi
- Katalog produk (render dari data di JavaScript)
- Pencarian produk (autocomplete sederhana)
- Keranjang belanja
  - tambah produk (quick add)
  - ubah jumlah (plus/minus)
  - hapus item (di modal keranjang)
  - reset keranjang
- Diskon otomatis
  - 3 pcs: diskon 10%
  - 5 pcs atau lebih: diskon 15%
- Form pemesanan + validasi input
- Tombol “Kirim Pesanan via WhatsApp” (membuka tab baru ke `wa.me` dengan pesan yang sudah terisi)

## Struktur file

- `index.html` : struktur halaman
- `styles.css` : seluruh styling (tema, layout, komponen, responsive)
- `script.js` : data produk + seluruh logic interaksi (render, cart, search, pembayaran, WhatsApp)

## Cara menjalankan

1. Pastikan `index.html`, `styles.css`, dan `script.js` berada dalam **folder yang sama**.
2. Buka `index.html` di browser.

Catatan: beberapa browser membatasi fitur tertentu saat membuka file langsung (`file://`). Jika ada masalah (misalnya clipboard), jalankan lewat server statis lokal.

## Aset gambar yang dibutuhkan

Halaman ini memanggil file gambar dari path relatif (sefolder dengan `index.html`), misalnya:

- `QRISMOONBYTE.jpeg`
- `sadiering.jpeg`
- `jungleheart.jpeg`
- `ringsheartandstar.jpeg`
- `steellocketnecklace.jpeg`
- `locketnecklacecollection.jpeg`
- `pastalmagicheartnecklace(starandmoon).jpeg`
- `y2knecklace.jpeg`
- `depopwomensjewelry.jpeg`
- `gothicredring.jpg`
- `kpopgotchicy2kvintagering.jpeg`
- `basicring.jpeg`

Jika kamu ingin menaruh gambar di folder lain (mis. `assets/`), ubah field `img` pada data produk di `script.js`, dan ubah juga `src` pada QRIS di `index.html`.

## Kustomisasi cepat

### Ubah/ tambah produk

Edit array `products` di `script.js`:

- `id` : unik
- `name` : nama produk
- `category` : `necklace` atau `ring`
- `catLabel` : label kategori yang tampil
- `price` : angka (tanpa “Rp”)
- `unit` : contoh `/pcs`, `/2pcs`
- `img` : nama file gambar
- `desc` : deskripsi produk

### Ubah produk rekomendasi slider

Edit `heroSlideIds` di `script.js` (isi dengan `id` produk yang ingin ditampilkan).

### Ubah nomor WhatsApp tujuan pesanan

Di `script.js`, cari URL berikut dan ganti nomornya:

```js
https://wa.me/6285703635357?text=
```

### Ubah info pembayaran

1. Bagian tampilan metode pembayaran ada di `index.html` (section “Metode Pembayaran”).
2. Teks “label” yang ikut terkirim ke WhatsApp diatur di `script.js` pada objek `methodLabel`.

### Aturan diskon

Aturan diskon ada di fungsi `getDiscount(subtotal)` pada `script.js`.

## Catatan teknis

- Proyek ini murni front-end (tanpa database / admin panel).
- Data keranjang tersimpan di memori (akan reset jika halaman di-refresh).
- Mengirim pesanan dilakukan dengan membuka link WhatsApp yang sudah diisi (`encodeURIComponent`), bukan mengirim lewat API.
# moon.byte.collection
