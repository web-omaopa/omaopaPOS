# Oma Opa POS

Sistem kasir (POS) multi-outlet untuk Oma Opa. Situs: https://pos.omaopa.store (Hostinger, deploy otomatis dari branch `main`).

## Teknologi
- Frontend: HTML statis + JavaScript di tiap halaman (tanpa build step, tanpa framework).
- Backend: Firebase (Auth email/password + Firestore), memakai SDK compat 10.13.0 dari CDN gstatic.
- Firebase project: `omaopa-pos`.
- Login memakai "username" yang dipetakan ke email Firebase Auth (lihat `index.html`).

## Struktur file
- `index.html` : login
- `beranda.html` : menu utama sesuai role
- `pos.html` : kasir (file terbesar). Saat dibuka, kasir: cek kas outlet (`sesiAwal`), produk, dan stok diminta bersamaan sejak data akun siap; layar produk digambar lewat `gambarProdukJikaSiap()` setelah produk + stok + layar siap. Prerender menu (speculation rules) pernah dicoba lalu dicabut: di perangkat asli terasa lebih lambat
- `stok.html`, `alokasi.html` (Manajemen Menu), `transfer.html` : stok antar outlet
- `pengaturan.html`, `produk.html`, `user.html` : pengelolaan produk, outlet, user
- `api/upload-foto.php`, `api/foto.php` : upload & tampil foto produk (`?f=`) dan bukti pengeluaran (`jenis=bukti`, `?b=`) di Hostinger (PHP). Disimpan di `foto_produk/` dan `bukti_pengeluaran/` di luar `public_html` supaya tidak hilang saat deploy ulang.
- `roles.js` : sumber tunggal hak akses per role (`ROLE_PERMISSIONS`, `HALAMAN_INFO`, `muatUserAktif` = data akun dari simpanan sesi dulu supaya halaman cepat tampil, lalu koleksi users selalu dibaca ulang di belakang layar; kalau role/outlet/nama berubah halaman dimuat ulang, kalau akun dihapus keluar ke login. `siapkanRole` juga memakai simpanan sesi. `siapkanFirestore()` = Firestore tanpa cache IndexedDB (cache memperlambat buka halaman di HP), dipakai semua halaman kecuali index.html sebagai `const db = siapkanFirestore();`)
- `stok-batch.js` : stok outlet per batch (masa berlaku kue reset 24 jam / akumulasi `masaTahanHari`), jual paling lama dulu, sisa & kedaluwarsa dicatat ke `waste_stok`. Dipakai `pos.html`, `alokasi.html`, `transfer.html`, `stok.html`
- `kas.html` + `kas.js` : "Shift & Kas": buka toko / mulai shift dengan kas awal di `pos.html`, dasbor uang di laci (realtime), pengeluaran outlet, Akhiri Shift / Tutup Toko 3 langkah (hitung per pecahan, cek selisih, cetak), Rekap Shift + unduh CSV
- `laporan.html` : daftar laporan + Rekap penjualan, Penjualan per produk, Laba Rugi (termasuk beban pengeluaran outlet & selisih kas), Kas & Pengeluaran, Waste (filter, download Excel/PDF)
- `keuangan.js` : akun penjualan/COGS/diskon per detail kategori (bawaan + tambahan dari Pengaturan › Pemetaan & HPP, koleksi `detail_kategori`; halaman memanggil `keuDengarDetailKategori`/`keuMuatDetailKategori`), `AKUN_LR` (susunan Laba Rugi = Profit Loss Report ESB), `AKUN_PENGELUARAN` (kategori pengeluaran -> akun beban), akun waste & selisih kas
- `member.js` : pencarian member di Kasir (baris "+ Pilih member" di atas Subtotal membuka jendela kecil; nama -> nama + no HP disamarkan). Data dari API web member (`MEMBER_API_URL`, belum diisi); sebelum tersambung pakai data contoh hanya di localhost / `?member=contoh`. Transaksi menyimpan `member: {id, nama, hp}` atau null
- `riwayat.html` : Riwayat Penjualan (menu sidebar, juga untuk kasir): filter tanggal / shift (`?shift=<id sesi_kas>` dari kartu Penjualan di Shift & Kas), cari nota/member, metode, status; detail transaksi + cetak ulang struk. Kasir hanya melihat transaksinya sendiri (kueri `kasirUid` + `waktu`, butuh index gabungan transactions kasirUid+waktu); admin semua outlet. Void (semua wajib persetujuan): kasir "Ajukan void" (`voidStatus` menunggu/disetujui/ditolak, `voidMinta` {alasan, catatan, uid, nama, waktu, ke, area, spvUid, spvNama}); transaksi HARI INI -> `ke: "spv"`, pesan WhatsApp ke SPV area outlet (nama & nomor dari `area_spv`) berisi link `void.html?id=`, SPV menekan Setujui (`voidSpv` {uid, nama dari area_spv, area, waktu}, berlaku 30 menit, tanpa kode), perangkat kasir yang membuka Riwayat menjalankan void otomatis (`voidCara: "spv"`); kasir bisa membatalkan permintaan (`voidStatus: "dibatalkan"`); HARI SEBELUMNYA -> `ke: "accounting"`, Accounting/management/owner ACC (`voidCara: "acc"`) atau Tolak. Management/owner/accounting boleh void langsung (`ROLE_ACC_VOID` di roles.js); admin tidak. Field void lain: `voidAlasan`, `voidCatatan`, `voidUid`, `voidNama`, `voidPada`, `voidSesiId`, `voidBatalPada`. Stok & rekap shift hanya dikoreksi kalau shift transaksi masih buka (bukan oleh Accounting). Poin member belum dikurangi
- `void.html` : Persetujuan Void untuk SPV (role `spv` + users.`area`, diatur di Pengaturan › User; nomor WA SPV per area di Pengaturan › Outlet › SPV per Area, koleksi `area_spv`): buka dari link WA, Setujui (void berjalan otomatis di perangkat kasir) atau Tolak; daftar permintaan hari ini di areanya. Login SPV langsung diarahkan ke sini (dari link WA: `index.html?lanjut=<id transaksi>` -> langsung ke transaksi itu)

## Koleksi Firestore yang dipakai
users, outlets, products, stock, transfer_stok, promo, mode_penjualan,
laporan_stok (`jenis`: "pagi" = hitung semua stok / "tambahan" = kiriman tambahan dari pabrik, ditambahkan; laporan lama tanpa field = pagi), kategori_produk, transactions, alokasi_log,
ringkasan_harian (penjualan/diskon/qty/cogs per detail kategori), detail_kategori (akun detail tambahan, lihat `keuangan.js`),
products.hpp = HPP Rp per pcs (COGS & nilai waste di Laba Rugi; item transaksi menyimpan `hpp` saat dijual),
favorit_pos (ID = nama outlet: `produkIds` urutan tab Favorit di Kasir; kasir boleh ubah outletnya sendiri),
rute_transfer (ID = dua nama outlet urut abjad digabung "__": rute transfer lintas area dua arah, diatur forecaster/admin di halaman Transfer; kasir boleh mengajukan permintaan ke outlet se-area atau ber-rute),
transfer_stok.items[].batchDikirim (kirim selalu FIFO, kue paling lama dulu; membawa masa berlaku ke outlet penerima; field lama `mintaBaru` diabaikan),
kategori_pengeluaran (ID = nama: ikon/akun/nonaktif untuk kategori pengeluaran tambahan atau ubahan; bawaan di `kas.js` KATEGORI_PENGELUARAN_BAWAAN, diatur di Pengaturan › Kategori Pengeluaran), akun_lr (ID = kode: akun beban tambahan Laba Rugi, kelompok operasional/lain, lihat `keuangan.js` keuTerapkanAkunLR),
sesi_kas, pengeluaran (skema di komentar atas `kas.js`),
users.area (role spv),
area_spv (ID = nama area: { nama, noWa, diubahUid, diubahNama, diubahPada } kontak WhatsApp SPV per area untuk permintaan void; diatur di Pengaturan › Outlet),
waste_stok (skema di komentar atas `stok-batch.js`)

## Role
management, admin, owner, kasir (forecaster disebut untuk pembuatan transfer), spv (persetujuan void hari ini per area), accounting (persetujuan void hari sebelumnya, Riwayat & Laporan).
Hak akses diubah di `roles.js`, bukan di tiap halaman.

## Aturan kerja untuk Claude
- Kerja di branch baru (`claude/<topik>`), jangan commit langsung ke `main`.
- Repo ini publik: jangan pernah commit password, service account, atau token.
- Jangan ubah skema/nama koleksi Firestore atau Firestore Rules tanpa bertanya dulu.
- Uji hanya di project Firebase staging atau emulator, bukan data transaksi produksi.
- Perubahan di `pos.html` (transaksi, diskon, total) harus dijelaskan dan ditinjau dengan teliti.
- Gambar produk sangat besar (`logo.png` 14 MB); jangan menambah gambar tanpa dikompres.
- Pertahankan gaya kode dan bahasa UI (Indonesia) yang sudah ada.
- CDN Hostinger menyimpan file .js selama 7 hari. Setiap kali `roles.js` diubah, naikkan versi di `<script src="roles.js?v=...">` di SEMUA halaman, kalau tidak browser memakai roles.js lama dan halaman bisa blank.

## Cara menjalankan lokal
Jalankan server statis di folder ini, misalnya `npx serve .` lalu buka `http://localhost:3000`.
