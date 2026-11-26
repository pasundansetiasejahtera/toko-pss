# PASUNDAN SETIA SEJAHTERA — Panduan Instalasi (v1.1.0)

Kasir · Stok · Harga **Retail / Aplikator / Agen** · Kredit & Piutang · Nota & Kuitansi dot matrix · **Logo toko** · **Mode terang/gelap** · Laporan otomatis ke email Owner · Backup · Mode offline
© Arraihan Academy

| Bagian | Isi | Dipasang di |
|---|---|---|
| **Backend** | `Kode.gs` + `appsscript.json` (berkas terpisah, bukan di ZIP) | Google Apps Script |
| **Frontend** | ZIP `pasundan-setia-sejahtera` (`index.html`, `css/`, `js/`, `icons/`, `sw.js`, …) | **GitHub Pages** *atau* **Netlify** |

## Semua data dalam SATU folder Google Drive
```
📁 PASUNDAN SETIA SEJAHTERA          ← satu-satunya folder aplikasi (dibuat otomatis)
 ├─ 🗃️ DB_PasundanSetiaSejahtera     (database)
 ├─ 🖼️ LOGO_TOKO                     (logo yang Anda unggah di Pengaturan)
 ├─ 📊 Ekspor Excel / 🗄️ Arsip        (bila dibuat)
 └─ 📁 💾 Backup                      (7 salinan harian terbaru)
```

## Perubahan v1.1.0
- Level harga: **Eceran → Retail**, **Grosir → Aplikator**, **Proyek → Agen** (di kasir, barang, pelanggan, nota, laporan, impor).
- Logo toko (Pengaturan → Usaha), tampil di login, menu, dan email laporan; tersimpan di perangkat sehingga tampil saat offline.
- Folder Backup kini **di dalam** folder utama.
- Mode terang/gelap: tombol 🌙 di bar atas (otomatis mengikuti perangkat pada kunjungan pertama).

### Naik dari v1.0 (data lama aman)
1. Ganti isi `Kode.gs` dan `appsscript.json` di Apps Script → Simpan.
2. Jalankan **`setupAppEnvironment`** sekali lagi (aman diulang): nama kolom harga & level pelanggan/nota lama dikonversi otomatis, folder Backup lama dipindah ke dalam folder utama. PIN tidak berubah.
3. **Deploy → Manage deployments → ✏ → Version: New version → Deploy.**
4. Ganti berkas frontend (lihat Bagian C/D "Memperbarui"). Isi `js/config.js` dengan URL `/exec` Anda (URL lama tetap sama).

---

## BAGIAN A — Pasang Backend (±5 menit)
1. <https://script.google.com> → **Proyek baru** → beri nama `PSS API`.
2. Hapus isi `Code.gs`, **tempel isi `Kode.gs`**.
3. ⚙ **Project Settings** → centang **Show "appsscript.json" manifest file in editor** → ganti seluruh isi `appsscript.json` dengan berkas yang diberikan. Simpan.
4. Pilih fungsi **`setupAppEnvironment`** → **Run** → *Review permissions* → *Advanced* → *Go to … (unsafe)* → **Allow**.
5. Buka **Execution log**, **catat (hanya tampil sekali):**
   - 👤 `ID karyawan: owner` dan `PIN: ........` (wajib ganti saat login pertama)
   - 🔐 `Nama pengguna: darurat` dan `Kata sandi: ....` (akses darurat)
6. (Opsional, uji coba) jalankan **`isiDataDemo`** — hapus/ubah sebelum dipakai sungguhan.
7. **Deploy → New deployment → ⚙ Web app** → *Execute as*: **Me** · *Who has access*: **Anyone** → **Deploy** → salin URL berakhiran `/exec`.

> Setiap `Kode.gs` diubah: **Deploy → Manage deployments → ✏ → New version → Deploy**. URL tidak berubah.

## BAGIAN B — Isi alamat backend di frontend
1. Ekstrak ZIP. Folder hasil ekstraksi **`pasundan-setia-sejahtera`** (langsung berisi `index.html`) adalah **folder proyek**.
2. Buka `js/config.js` dengan Notepad, isi `GAS_URL` dengan URL `/exec` dari langkah A7. Simpan.

Pilih **salah satu**: Bagian C (GitHub Pages) atau Bagian D (Netlify).

---

## BAGIAN C — GitHub Pages (lewat terminal)
> ⚠️ **Jangan** pakai *Add file → Upload files* di web GitHub — folder `css/` dan `js/` rusak dan situs 404.

**C1. Git** — Windows: <https://git-scm.com/download/win> (default). Cek: `git --version`.
**C2. Akun** — <https://github.com>.
**C3. Identitas (sekali)**
```bash
git config --global user.name "Nama Anda"
git config --global user.email "email@akun-github-anda.com"
```
**C4. Repository** — **+** → **New repository** → nama `pasundan-setia-sejahtera` → **Public** → *jangan* centang README/.gitignore/license → Create.

**C5. Masuk ke folder yang BENAR dan periksa isinya** — `git init` dijalankan di **folder `pasundan-setia-sejahtera` hasil ekstraksi** (yang langsung berisi `index.html`), bukan folder di atas/di dalamnya.
```powershell
cd "C:\Users\NAMA\Downloads\pasundan-setia-sejahtera"
dir
```
Harus terlihat `index.html`, `sw.js`, `manifest.webmanifest`, `netlify.toml`, folder `css`, `js`, `icons`. Tidak boleh ada berkas `.gs`.

**C6. Push pertama** (satu per satu)
```bash
git init
git add .
git commit -m "Upload pertama"
git branch -M main
git remote add origin https://github.com/USERNAME/pasundan-setia-sejahtera.git
git push -u origin main
```
Saat diminta *Password*, tempel **Personal Access Token** (GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate → centang **repo**). Layar tampak kosong saat paste — normal; tekan Enter.

**C7. Aktifkan Pages** — repo → **Settings → Pages** → *Deploy from a branch* → **main** / **(root)** → Save. Tunggu 1–2 menit: `https://USERNAME.github.io/pasundan-setia-sejahtera/`

**C8. Memperbarui** (folder yang sama)
```bash
git add .
git commit -m "Pembaruan"
git push
```
Bila berkas aplikasi diubah, naikkan `VER` di `sw.js` (mis. `pss-v1.1.1`).

---

## BAGIAN D — Netlify (tanpa terminal)
**Cara tercepat (seret & lepas):**
1. Buka <https://app.netlify.com/drop> → **daftar/login dulu** (situs tanpa akun dihapus otomatis setelah beberapa waktu).
2. **Seret folder `pasundan-setia-sejahtera`** (yang langsung berisi `index.html`) ke kotak drop. Pastikan yang diseret *folder itu*, bukan ZIP-nya dan bukan folder induk.
3. Tunggu selesai → muncul alamat `https://nama-acak.netlify.app`. Ubah di **Site configuration → Change site name**.
4. **Memperbarui:** buka situs di dashboard Netlify → tab **Deploys** → seret folder versi baru ke area *"Drag and drop your site output folder here"*. Naikkan `VER` di `sw.js` setiap ada perubahan.

**Cara otomatis dari GitHub:** *Add new site → Import an existing project → GitHub* → pilih repo → *Build command*: kosong, *Publish directory*: `.` → Deploy. Setiap `git push` ikut terbit otomatis (`netlify.toml` sudah disediakan).

---

## BAGIAN E — Pemakaian pertama
1. Buka alamat situs → login `owner` + PIN dari log → **ganti PIN**.
2. **Pengaturan → Usaha**: **unggah logo toko**, nama, telepon/WA, rekening, pajak, batas diskon kasir, jatuh tempo kredit.
3. **Pengaturan → Usaha → Cetak printer dot matrix**: ukuran kertas, kolom, baris → **Tes cetak** (lihat Bagian G).
4. **Pengaturan → Pengguna**: buat akun Kasir (PIN min. 6 karakter).
5. **Barang & Stok**: isi barang atau **Impor** Excel/CSV: satuan dasar, satuan besar (1 dus = 10 lembar), harga **Retail / Aplikator / Agen**, harga beli, stok awal, stok minimum.
6. **Pelanggan**: atur **level harga** (Retail/Aplikator/Agen), **boleh kredit**, dan **limit kredit** (Owner).
7. **Pasang sebagai aplikasi**: menu browser → *Install app / Tambahkan ke layar utama*.
8. **Laporan email**: lihat Bagian H.
9. **Tema**: tombol 🌙/☀️ di bar atas.

**Peran:** *Owner* semua fitur · *Kasir*: kasir, nota sendiri, terima pembayaran piutang, tambah pelanggan, barang masuk/biaya/barang rusak — tidak bisa void, ubah barang/harga, opname, atur kredit, lihat laporan atau harga beli.

### Alur harian kasir
1. Login → pilih shift → modal kas laci → **Buka shift**.
2. **Kasir**: ketuk barang → atur jumlah/satuan → pilih **level harga** (Retail / Aplikator / Agen) atau pilih **pelanggan** (level mengikuti pelanggan) → harga boleh dinego (dibatasi %) → **＋ Ongkir/jasa** → **Bayar** (Tunai/Transfer/QRIS/Debit/**Kredit**).
3. **Kredit**: pilih pelanggan yang diizinkan, isi DP (opsional) dan jatuh tempo; sisanya masuk **Piutang**.
4. **🖨️ Nota** / **🧾 Kuitansi** (dot matrix) atau kirim lewat WhatsApp. Nota mencetak "Harga Retail/Aplikator/Agen".
5. **Piutang → Terima bayar**: cicilan/pelunasan + kuitansi bernomor dan terbilang.
6. **Tutup Shift / Keluar** → hitung uang fisik → selisih → laporan terkirim ke email Owner.

### Mode offline & sinkron otomatis
- Setelah login online **sekali** di sebuah perangkat, aplikasi, barang, pelanggan, piutang, dan logo tersimpan di perangkat dan terbuka tanpa internet.
- Offline tetap bisa: kasir (termasuk kredit), terima bayar piutang, tambah pelanggan, barang masuk, biaya, barang rusak, tutup shift. Indikator bawah: **Offline · N menunggu**.
- Saat internet kembali, antrean terkirim **otomatis** dan **idempoten** (tidak ada nota/pembayaran ganda). Bila server menolak (mis. limit kredit), item ditandai **Perlu tinjau** di panel 📤: coba lagi atau buang.
- Login offline hanya untuk akun yang pernah masuk di perangkat itu dan hanya melanjutkan shift yang masih terbuka; shift baru dibuka saat online.
- Perlu internet: ubah barang/harga, unggah logo, laporan lama, void, pengaturan, email, backup.

### Aturan bisnis yang dijaga server
Harga level, total, pajak & HPP dihitung ulang server · stok terpotong otomatis (satuan besar dikonversi) · void mengembalikan stok · turun harga/diskon kasir dibatasi · nota/pembayaran ganda ditolak · kredit hanya untuk pelanggan yang diizinkan & dalam limit · pembayaran tidak melebihi sisa · nota kredit yang sudah dibayar tidak bisa di-void · harga beli rata-rata bergerak · stok boleh minus kecuali *Blokir penjualan bila stok tidak cukup* aktif.

---

## BAGIAN F — Impor Excel / CSV
**Barang & Stok → ⬆ Impor** → **Unduh template** → isi → **Periksa dulu (simulasi)** → **Impor**.
Kolom: `nama, satuan, kategori, kode, stok, stok_min, harga_beli, harga, harga_aplikator, harga_agen, satuan2, isi2, supplier` (`harga` = harga **Retail**; nama kolom fleksibel). Nama barang adalah kunci: impor ulang tidak menggandakan data.

## BAGIAN G — Cetak dot matrix (kertas continuous)
| Kertas | Ukuran | Baris/hal (6 lpi) | Kolom |
|---|---|---|---|
| Setengah halaman | 9,5 × 5,5 in | **33** | 80 |
| Satu halaman | 9,5 × 11 in | **66** | 80 / 96 |
| A4 | A4 | 66 | 80 |

Windows: tambahkan **ukuran kertas khusus** di *Printing Preferences* driver; di dialog cetak browser pilih **Margins: None**, **Scale: 100%**, matikan *Headers and footers*. Cetak lebih cepat: **⬇ .TXT** → buka di Notepad → cetak lewat driver **Generic / Text Only**.

## BAGIAN H — Laporan email otomatis ke Owner
| Laporan | Kapan | Isi |
|---|---|---|
| **Tutup shift** | Tiap shift ditutup | Penjualan, laba kotor, rekonsiliasi kas, **selisih**, barang terlaris |
| **Harian** | Tiap hari (default 22.00) | Penjualan, HPP, laba, biaya, **laba bersih**, kredit, piutang, stok menipis |
| **Mingguan** | Senin 07.00 | Seperti harian + tren, per kasir/metode/level, hutang supplier |
| **Bulanan** | Tanggal 1, 07.00 | Seperti di atas untuk satu bulan |

Email memakai logo toko. **Mengaktifkan (sekali):** di Apps Script jalankan **`aktifkanLaporanEmail`** → Allow → **Deploy → Manage deployments → New version**. Lalu di aplikasi (Owner): **Pengaturan → Laporan Email** → isi email → centang laporan → **Simpan** → **Kirim email uji**. Cek Spam bila tidak masuk.

## BAGIAN I — Backup & keamanan
- **Otomatis** tiap 02.00 → `💾 BACKUP_PSS_tanggal_jam` di subfolder **💾 Backup** (7 terbaru). Juga **Backup sekarang**, **Ekspor Excel**, **Unduh CSV**, **Pulihkan** (ketik `PULIHKAN`), dan `arsipkanTransaksi(12)` (opsional, setahun sekali).
- ID spreadsheet/folder, email owner, dan rahasia sesi ada di **Script Properties**, bukan di kode atau frontend. PIN disimpan sebagai hash bersalt; 5 salah → terkunci 10 menit.
- Jangan bagikan spreadsheet database maupun folder Drive-nya. Putus semua sesi: `rotasiSecretSesi`. Akses darurat baru: `resetAksesDarurat`.

## BAGIAN J — Masalah umum
| Gejala | Solusi |
|---|---|
| "Konfigurasi belum lengkap" | Isi `GAS_URL` di `js/config.js`, lalu deploy ulang (git push / seret folder ke Netlify) |
| Halaman putih / CSS 404 | `index.html` harus di root; `css/` & `js/` utuh |
| "Respons server tidak valid" | Deployment: *Execute as Me*, akses *Anyone*; setelah ubah kode → *New version* |
| "Database belum dibuat" | Jalankan `setupAppEnvironment` |
| Versi lama tampil | Naikkan `VER` di `sw.js`, deploy, muat ulang 2 kali |
| Logo tidak berubah di perangkat lain | Tunggu sinkron (±45 detik, perlu online) atau muat ulang |
| Cetak terpotong | Samakan ukuran kertas driver & aplikasi; margin None; skala 100%; kurangi kolom |
| Item antrean "Perlu tinjau" | Buka 📤 → baca alasan → Coba lagi / Buang |
| Lupa PIN Owner | **Akses darurat** di halaman login → reset PIN di Pengaturan → Pengguna |

© Arraihan Academy — seluruh hak cipta dilindungi.
