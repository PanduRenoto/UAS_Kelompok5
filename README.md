# Sistem Booking Lapangan Futsal

Aplikasi console TypeScript untuk mengelola pemesanan lapangan futsal.
UAS Pemrograman Dasar | Teknologi Informasi, Fakultas Vokasi, Universitas Brawijaya
Kelas T1F | Kelompok 5

## Deskripsi
Sistem Booking Lapangan Futsal adalah aplikasi berbasis terminal (console) yang dibuat dengan TypeScript untuk membantu pengguna memesan lapangan futsal. Pengguna dapat memilih lapangan, tanggal, durasi, jumlah sesi, dan jam mulai, lalu program menghitung subtotal, diskon, dan total pembayaran secara otomatis.
Pada proyek UTS, data pemesanan hanya diproses satu kali dan hilang setelah program selesai. Pada UAS, aplikasi dikembangkan sehingga seluruh pesanan disimpan di dalam array dan dapat dikelola melalui fitur Create, Read, Update, Delete, dan Search. Aplikasi juga mencegah jadwal bentrok, baik antar sesi dalam satu pesanan maupun dengan pesanan lain pada lapangan dan tanggal yang sama.
Aplikasi ini ditujukan bagi penyewa lapangan dan petugas pengelola yang mengoperasikannya melalui terminal.

## Fitur
- Menu utama berulang dengan penanganan input tidak valid
- Create: tambah booking (ID unik, validasi input, cek jadwal bentrok)
- Read: tampil semua booking dan detail berdasarkan ID
- Update: ubah booking berdasarkan ID
- Delete: hapus booking dengan konfirmasi Y/N
- Search: kata kunci (tidak sensitif huruf besar/kecil) + filter tambahan

## Cara Instal dan Menjalankan
1. Clone repository: `git clone https://github.com/PanduRenoto/UAS_Kelompok5.git`
2. Masuk folder proyek lalu jalankan `npm install`
3. Jalankan program: `npx ts-node src/index.ts`

## Struktur Project
(src/index.ts, package.json, tsconfig.json, .gitignore, docs/)

## Tabel Kontribusi Anggota
| Nama & NIM | Akun GitHub | Fitur / Bagian Kode yang Dikerjakan | Tautan Pull Request Utama |
| --- | --- | --- | --- |
| Pandu Renoto Widi Kusumo<br>NIM: 263140700111021 | @PanduRenoto | Kerangka blok, fungsi stub, menu utama, create validasi input, tampil semua booking, validasi update, cari booking berdasarkan keyword. | [https://github.com/PanduRenoto/UAS_Kelompok5/pull/1](https://github.com/PanduRenoto/UAS_Kelompok5/pull/1)<br><br>[https://github.com/PanduRenoto/UAS_Kelompok5/pull/6](https://github.com/PanduRenoto/UAS_Kelompok5/pull/6)<br><br>[https://github.com/PanduRenoto/UAS_Kelompok5/pull/12](https://github.com/PanduRenoto/UAS_Kelompok5/pull/12)<br><br>[https://github.com/PanduRenoto/UAS_Kelompok5/pull/16](https://github.com/PanduRenoto/UAS_Kelompok5/pull/16)<br><br>[https://github.com/PanduRenoto/UAS_Kelompok5/pull/21](https://github.com/PanduRenoto/UAS_Kelompok5/pull/21) |
| Risnanda Aulya Eka Putri<br>NIM: 263140707111026 | @risnandaaulya | Data awal booking, validasi sesi baru, hitung biaya, validasi id, input nama, input angka, tampil detail booking, ubah data booking, filter booking. | [https://github.com/PanduRenoto/UAS_Kelompok5/pull/2](https://github.com/PanduRenoto/UAS_Kelompok5/pull/2)<br><br>[https://github.com/PanduRenoto/UAS_Kelompok5/pull/7](https://github.com/PanduRenoto/UAS_Kelompok5/pull/7)<br><br>[https://github.com/PanduRenoto/UAS_Kelompok5/pull/13](https://github.com/PanduRenoto/UAS_Kelompok5/pull/13)<br><br>[https://github.com/PanduRenoto/UAS_Kelompok5/pull/17](https://github.com/PanduRenoto/UAS_Kelompok5/pull/17)<br><br>[https://github.com/PanduRenoto/UAS_Kelompok5/pull/22](https://github.com/PanduRenoto/UAS_Kelompok5/pull/22) |
| Muh. Raihan Al Fharezi. C<br>NIM: 263140707111031 | @alfarezzl | Format rupiah dan menit, cek sesi bertumpuk, daftar tanggal, fungsi booking baru, tampilan tambah booking, menampilkan detail booking, hapus booking, cari booking. | [https://github.com/PanduRenoto/UAS_Kelompok5/pull/3](https://github.com/PanduRenoto/UAS_Kelompok5/pull/3)<br><br>[https://github.com/PanduRenoto/UAS_Kelompok5/pull/10](https://github.com/PanduRenoto/UAS_Kelompok5/pull/10)<br><br>[https://github.com/PanduRenoto/UAS_Kelompok5/pull/14](https://github.com/PanduRenoto/UAS_Kelompok5/pull/14)<br><br>[https://github.com/PanduRenoto/UAS_Kelompok5/pull/18](https://github.com/PanduRenoto/UAS_Kelompok5/pull/18)<br><br>[https://github.com/PanduRenoto/UAS_Kelompok5/pull/24](https://github.com/PanduRenoto/UAS_Kelompok5/pull/24) |
