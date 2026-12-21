# Panduan Rekapin Affiliate

Aplikasi Windows untuk seller mengelola affiliate TikTok Shop (Shopee segera hadir), multi toko.
Data tersimpan hanya di PC Anda, dalam database terenkripsi.

## 1. Pasang
1. Buka [halaman unduhan](https://github.com/judienmz/rekapin-affiliate-releases/releases/latest),
   unduh `Rekapin-Affiliate-Setup-x.y.z.exe`, lalu jalankan.
2. Bila muncul "Windows protected your PC": klik **More info → Run anyway** (installer belum
   memakai sertifikat berbayar). Tidak perlu hak admin.
3. Saat pertama dibuka, buat **akun Owner** (password minimal 8 karakter).

## 2. Amankan data (wajib, sekali)
Menu **Backup** → **Tampilkan kunci pemulihan** → simpan di luar PC (kertas / password manager) →
**Sudah saya simpan**. Tanpa kunci ini data tidak bisa dibuka lagi setelah Windows diinstal ulang.
Backup otomatis dibuat tiap hari saat login; folder backup bisa diarahkan ke Google Drive / OneDrive.

## 3. Tim
Menu **Pengguna** → tambah anggota **Tim Affiliate** dengan PIN 4–8 angka. Tim bisa import,
lihat analitik, atur layer, catat akad & sampel; tidak melihat HPP, fee, ROI, dan Keputusan.

## 4. Import data TikTok
Menu **Toko & Produk** → tambah toko. Lalu **Import Data** → tarik file export dari TikTok Seller
Center. Periode dibaca dari nama file; import ulang periode yang sama mengganti data lama.

**Rutinitas tiap awal bulan** (data bulan lalu, satu bulan penuh, rentang sama untuk semua file):
| Dari mana | File | Kapan |
|---|---|---|
| Affiliate Center → Analitik → **Performa** | **Kreator** dan **Video** (wajib), **Produk** dan **LIVE** (pelengkap) | Tiap bulan |
| Affiliate Center → Analitik → **Sampel** | Metrik utama, Kreator, Produk | Tiap bulan, kalau kirim sampel |
| Seller Center → Produk → **Edit massal** | Katalog Produk (.zip) | Sekali, ulangi kalau ada produk baru |

Opsional: **Daftar Kreator** lama (Analitik → Kreator) untuk jumlah pengikut dan rupiah batal/retur yang
asli. Tanpa file itu, persen batal/retur dihitung dari jumlah produk dan rupiahnya perkiraan.

Baru pertama kali? Klik **Panduan** di halaman Import Data: langkah demi langkah dari memilih bulan
sampai menarik file. Panel **Langkah import** di kanan tercentang sendiri per bulan.

## 5. Pakai sehari-hari
- **Beranda**: GMV, batal/retur, kreator aktif, fresh GMV, tren, peringatan.
- **Kreator / Video / Produk**: detail dan peringkat. Klik nama untuk detail; ikon panah di samping
  username membuka profil TikTok kreator di browser. Tab **Segmen kreator** mengelompokkan kreator.
- **Layer & Brief**, **Sampel & Kerja Sama**, **Keputusan**: kelola kreator. Kirim brief: buat akad →
  tombol titik tiga di baris akad → **Salin brief** → tempel ke chat TikTok / WhatsApp kreator.
- **Laporan**: simpan PDF, Excel, atau PowerPoint untuk toko & periode yang dipilih.
- **Ekspor PDF** di jendela detail kreator dan produk: laporan satu kreator (versi *Internal* atau *Untuk kreator*) atau satu produk.
  Yang dikirim ke kreator hanya versi *Untuk kreator*: tanpa refund, biaya, ROI, keputusan, atau data toko dan kreator lain.
- **Riwayat Aktivitas** (owner): siapa mengubah apa dan kapan.
- **Format file berubah**: bila TikTok mengganti nama kolom, file ditahan di Import Data. Owner klik
  **Cocokkan**, pilih kolom baru (usulan sudah terisi), lalu **Simpan & import ulang**.

## 5a. Tim AI (owner)
1. **Tim AI › Pengaturan AI**: pilih Claude, Gemini, atau OpenAI, tempel kunci API Anda, atur batas
   panggilan per bulan, **Simpan & tes**.
2. Pilih agen lalu tanya. Angka diambil dari aplikasi. Tombol **ⓘ / Lihat tugas** di kartu agen
   menampilkan cara kerja lengkap, data yang dibaca, dan perubahan yang bisa diusulkan.

   | Agen | Jabatan | Tugas | Bisa mengusulkan |
   |---|---|---|---|
   | **Raka** | Analis Data Affiliate | Diagnosa toko (3 angka utama, saluran, GMV segar, kelompok kreator); siapa yang winning: kreator, video, produk; 3 langkah prioritas | — (hanya membaca) |
   | **Sinta** | Manajer Kreator | Saran layer Cold/Warm/Hot, keputusan per kreator dari 4 KPI (scale, pertahankan, treatment, naikkan komisi, kontrak, cut), ROI sampel & KOL, sampel terlambat | Atur layer, catat keputusan, akad / status sampel |
   | **Bima** | Strategis Konten | Brief & SOW per layer, timeline H+2/H+4/H+6, rasio video dengan/tanpa keranjang kuning, ide konten dari video winning | — (hanya membaca) |
   | **Laras** | Penyusun Laporan | Ringkasan & kesimpulan laporan mingguan/bulanan, membuat file PDF / Excel / PowerPoint | Buat laporan |
   | **Dodi** | Penjaga Format Data | Memeriksa peringatan data, file yang formatnya berubah, usul pencocokan kolom, cek silang angka setelah import | Cocokkan kolom |

   Semua usulan perubahan muncul sebagai kartu persetujuan; tidak ada yang jalan tanpa Anda.
3. Bila agen ingin mengubah data (layer, keputusan, akad, laporan), muncul kartu persetujuan:
   centang yang disetujui → **Setujui yang dicentang**.
4. **Claude Skills**: unduh zip, unggah tiap file di folder `satuan` ke Claude (butuh MCP terpasang).

## 5b. MCP & Cloudflare (owner)
1. Buat token di dash.cloudflare.com: My Profile › API Tokens › Create Token › template
   "Edit Cloudflare Workers", tambah izin Account › D1 › Edit.
2. **MCP & Cloudflare** › tempel token › **Hubungkan** (Worker, D1, dan KV dibuat di akun Anda).
3. **Buat alamat MCP** › salin › pasang di Claude (Settings › Connectors › Add custom connector)
   atau ChatGPT (Developer mode). Alamat ini rahasia; **Ganti kode** bila bocor.
4. Perintah dari Claude/ChatGPT diterapkan saat aplikasi terbuka; hasilnya ada di kartu
   **Perintah dari AI**.

## 6. Update
Aplikasi memeriksa versi baru otomatis. Bila ada, muncul banner hijau → **Lihat & pasang** →
**Pasang & mulai ulang**. Update dicek tanda tangan digital sebelum dipasang; data tidak berubah.

## 7. Pindah PC / Windows diinstal ulang
Pasang aplikasi → saat diminta, masukkan **kunci pemulihan**, atau pilih file backup (.zip) + kunci
pemulihan.
