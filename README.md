# CFH DIGITAL.IND — Sistem Pendataan Aset

Aplikasi inventaris barang dan aset berbasis Cloudflare Workers dan D1.

## Fitur saat ini
- Login pengguna
- Dashboard ringkasan aset
- Tambah, ubah, hapus, dan cari data aset
- Data kode, nama, kategori, merek/tipe, nomor seri, jumlah, kondisi, lokasi, ruangan, penanggung jawab, tanggal dan harga perolehan, serta catatan
- Ekspor daftar aset ke CSV
- Tampilan responsif untuk desktop dan ponsel

## Infrastruktur
- Cloudflare Worker: `cfh-pendataan-aset`
- D1 database: `aplikasi-aset-db`
- D1 binding: `DB`

## Deploy
Pastikan akun Cloudflare memiliki akses ke database D1 yang tertera pada `wrangler.toml`.

```bash
npm install -D wrangler
npx wrangler deploy
```

## Akses aplikasi
https://cfh-pendataan-aset.cfhdigitalind.workers.dev/

## Catatan keamanan
Akun awal yang dibuat saat inisialisasi: `admin`. Kredensial awal pernah diberikan saat setup. Ganti kredensial awal dan tambahkan fitur pengelolaan kata sandi sebelum penggunaan produksi bersama banyak pengguna.

© CFH DIGITAL.IND — All Rights Reserved · Hak Cipta Dilindungi Undang-Undang
