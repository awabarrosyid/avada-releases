# Avada — Rilis Resmi

Repositori publik ini adalah infrastruktur pembaruan aplikasi kasir **Avada**.
Di sinilah nanti file rilis resmi pengguna diterbitkan (APK + file
`avada-update.json`), supaya aplikasi bisa mengecek dan mengunduh pembaruan
dari dalam Pengaturan → Pembaruan Avada.

## Status saat ini: BELUM ADA RILIS RESMI

**Rilis resmi untuk pengguna BELUM diterbitkan.** Penerbitan pertama
menunggu keystore rilis resmi pemilik Avada siap. APK uji yang ada saat ini
masih ditandatangani kunci debug, jadi **jangan dianggap rilis resmi** dan
tidak diterbitkan di sini sebagai release resmi.

Sampai rilis resmi pertama terbit, halaman Releases di repo ini memang
kosong. Itu disengaja, bukan kesalahan.

## Cara pembaruan nanti bekerja

1. Pengguna membuka Pengaturan → Pembaruan Avada di aplikasi.
2. Aplikasi membaca file manifest `avada-update.json` dari rilis terbaru:
   `https://github.com/awabarrosyid/avada-releases/releases/latest/download/avada-update.json`
3. Bila ada versi baru, aplikasi mengunduh APK, memeriksa SHA-256-nya,
   lalu membuka pemasang Android. Pengguna yang menyetujui pemasangan.
   Data kasir dan lisensi tetap.
4. Unduh manual cadangan: halaman rilis terbaru
   `https://github.com/awabarrosyid/avada-releases/releases/latest`

Kode sumber Avada tidak ada di repo ini; repo ini hanya untuk file rilis.
