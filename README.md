# Sunshine · Dashboard Tim

Dashboard tim Sunshine Bureau yang membaca langsung dari Google Sheets **Sunshine Day Tracker 2026/27**. Halaman memuat ulang data otomatis tiap 2 menit dan setiap kali tab dibuka lagi.

Isinya cuma satu file, `index.html`. Tidak perlu build atau install apa pun.

## Mengganti link sheet

Buka `index.html`, cari bagian `PENGATURAN`, lalu isi `publishedUrl` dengan link dari **File → Bagikan → Publikasikan ke web** di Google Sheets.

Contoh: `https://docs.google.com/spreadsheets/d/e/2PACX-.../pub`

Nomor tab (`gid`) sudah diisi: Andrew 11, Satrio 12, Jego 13, Rangga 14, Bobot Kerja 20. Kalau suatu saat tab dibuat ulang, nomornya bisa dilihat di URL sheet (`#gid=...`).

## Catatan

- Data diedit di Google Sheets, bukan di website ini.
- Google bisa butuh sampai sekitar 5 menit untuk mengirim perubahan ke versi yang dipublikasikan.
- Siapa pun yang tahu link "Publish to web" atau alamat website ini bisa membaca isi tab yang dipublikasikan.
