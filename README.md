# MT Collection

Aplikasi penagihan dan tukar faktur toko modern trade (MT): app untuk collector di HP dan dashboard untuk AR.

> **Data uji.** Nama toko, salesman, nomor faktur dan nominal di repo ini sudah disamarkan. Jangan upload data asli ke repo publik.

## Isi

| Folder | Isi |
|---|---|
| `index.html` | Halaman utama, berisi link ke tiga halaman di bawah |
| `app/` | App HP collector (versi uji coba): login, JKS hari ini, check in / check out, tukar faktur, penagihan Cash dan Transfer Mandiri, potongan toko (claim), foto dari kamera HP, rekap harian |
| `dashboard/` | Mockup klik dashboard AR: ringkasan hari ini, kunjungan, pembayaran & potongan, setoran ke kasir, upload data, akun collector, rekap & download |
| `mockup/` | Mockup klik app dengan menu "Loncat ke alur" untuk presentasi |

Semua halaman berupa satu file HTML, tanpa build dan tanpa server.

## Cara pasang di GitHub Pages

1. Buat repository baru di GitHub, misalnya `mt-collection`.
2. Upload **isi** folder ini (bukan foldernya) lewat **Add file → Upload files**, lalu **Commit changes**. File `.nojekyll` ikut di-upload. Kalau tidak terlihat di Windows/Mac karena tersembunyi, tidak apa-apa.
3. Buka **Settings → Pages**. Di **Source** pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1–2 menit. Alamatnya jadi `https://<username>.github.io/mt-collection/`.

GitHub Pages di akun gratis butuh repo **publik**, jadi siapa pun yang tahu alamatnya bisa membuka halaman ini. Karena itu datanya disamarkan.

## Catatan app HP

- Login: ID akun uji, misalnya `910001` (Cirebon) atau `920005` (Kudus). Kata sandi apa pun bisa masuk.
- Data kunjungan, pembayaran dan foto tersimpan di browser HP itu saja (localStorage, kira-kira 100 foto). Menghapus data browser berarti datanya hilang.
- Faktur dari aging 5 Des 2026 (disamarkan). JKS berlaku sampai 2 Jan 2027.
- Di Chrome HP: menu ⋮ → **Tambahkan ke layar utama** supaya terasa seperti aplikasi.

## Belum ada

- Server dan database (rencana: Supabase), jadi dashboard belum membaca data dari HP collector.
- Login sungguhan per collector.
- Upload di dashboard belum membaca isi Excel (hasil cek masih contoh).
- Data aging Kudus.
- GPS saat check in.
