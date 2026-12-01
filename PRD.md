# PRD — Rekonstruksi Website CV Harmonisindo Jaya Part
## Dari Landing Page Company Profile menjadi Website Company Profile + Katalog Produk Berbasis SEO

- **Project:** harmonisindojayapart.com (repo: `FadliN0/Compro_CV_Harmonisindo`)
- **Dokumen pendamping:** `AGENTS.md` (aturan inti untuk AI agent di IDE — file ini adalah rujukan lengkapnya), Blueprint Website Katalog + SEO Harmonisindo versi revisi berbasis data (17 halaman, 30 Nov 2026)
- **Tanggal:** 30 November 2026
- **Status:** Siap dieksekusi per fase. Eksekusi dilakukan oleh AI agent di IDE (Antigravity + Gemini + skill modern-web-guidance) dengan persetujuan pemilik repo di setiap fase.
- **Revisi 1 Des 2026:** Target deploy diganti dari hosting IDwebhost (Apache + `.htaccess`) menjadi **Cloudflare Pages** (gratis, boleh untuk situs komersial, bandwidth tanpa batas). IDwebhost dipertahankan hanya sebagai registrar domain; paket hostingnya tidak diperpanjang setelah migrasi terverifikasi. Lihat Bab 6.5.
- **Revisi 1 Des 2026 (model bisnis):** Klarifikasi pemilik — perusahaan adalah vendor/distributor sourcing tanpa gudang; stok dan brand tidak tetap, part dari database adalah contoh yang sudah pernah dijual. Aturan brand diganti dari "null sampai konfirmasi klien" menjadi "brand contoh penjualan + catatan sourcing", dan klaim stok (termasuk schema `availability`) dilarang mutlak. Lihat Bab 4 poin 3 dan AGENTS.md.

---

## 1. Latar belakang & masalah

Website saat ini adalah landing page company profile satu file `index.html` (±55 KB) dengan seluruh isi hardcode: teks profil, daftar produk, brand, klien, dan kontak ditulis langsung di HTML; daftar produk bahkan tertulis dua kali untuk efek slider; styling memakai Tailwind lewat script CDN; tidak ada file data, komponen, atau template.

Klien meminta website muncul di hasil pencarian Google (target: halaman 1) ketika orang mencari produk yang mereka jual — contoh yang disebut: "filter komatsu", "filter oil", dan sejenisnya untuk semua kategori dagangan mereka (filter, engine, hydraulic, undercarriage, electrical, ground engaging tools).

Permintaan itu adalah **perubahan fungsi**: dari brosur online (untuk orang yang sudah tahu perusahaan) menjadi website katalog yang ditemukan lewat pencarian produk. Landing page satu halaman secara struktur tidak bisa memenuhi fungsi itu, karena Google memberi peringkat per halaman per topik, dan satu halaman campuran tidak akan menang melawan halaman produk marketplace/distributor yang spesifik.

Kesimpulan yang disepakati: landing page lama **dipertahankan sebagai homepage**, dan dibangun lapisan katalog di atas fondasi arsitektur baru yang bersih dan berbasis data.

## 2. Tujuan & bukan tujuan

### Tujuan
1. Mengganti arsitektur hardcode 1 file menjadi arsitektur berbasis data + komponen + generate statis, supaya menambah produk/halaman cukup dengan menambah data.
2. Membangun 15 halaman prioritas (Bab 5) yang dipilih dari **data penjualan nyata** (Bab 4), masing-masing menargetkan kata kunci pencarian yang realistis.
3. Memperbaiki seluruh kerusakan teknis hasil audit (Bab 6.1).
4. Membuat website terindeks dan terukur lewat Google Search Console.

### Bukan tujuan
- Bukan e-commerce: tidak ada keranjang, checkout, pembayaran online, atau akun pembeli. Konversi = klik WhatsApp.
- Tidak menjamin peringkat #1 / halaman 1 Google untuk kata kunci apa pun. Target realistis adalah kata kunci long-tail (produk + brand + model/lokasi) dengan hasil bertahap dalam hitungan bulan.
- Tidak membangun CMS/admin panel pada tahap ini. Pengelolaan data lewat file JSON di repo.
- Tidak mengubah identitas visual secara total: warna utama hijau tua + aksen kuning mustard dipertahankan dari compro yang sudah disetujui klien.

## 3. Kondisi saat ini (hasil audit read-only, 30 Nov 2026)

| Aspek | Temuan |
|---|---|
| Struktur | 1 file `index.html`, `robots.txt`, `sitemap.xml`, `site.webmanifest`, `.htaccess`, folder `assets/` |
| Volume konten | Total teks ±3.400 karakter untuk seluruh perusahaan |
| Kata "filter" | Hanya 1 kartu kecil: "Filter — Oil Filter, Air Filter, Fuel Filter", tanpa halaman/part number/brand |
| Kata "Komatsu" | Hanya 4 kemunculan: meta description, meta keywords, alt logo |
| Indeks Google | Pencarian `site:harmonisindojayapart.com` tidak menghasilkan hasil |
| Pesaing kata kunci contoh | Tokopedia, Shopee, Blibli (United Tractors), Alibaba, Costex |
| Yang sudah baik | Title, meta description, robots.txt, sitemap (format), schema Organization dasar |

Kerusakan teknis terverifikasi live (detail di Bab 6.1): og-image 404, logo schema 404, favicon hilang, halaman error membalas 500, satu gambar produk hilang, sitemap berisi URL anchor bertanggal 2024-12-20, Analytics berisi ID placeholder, tidak ada canonical, tidak ada verifikasi Search Console, dan data kontak/alamat tidak konsisten antar bagian web.

## 4. Bukti data: produk prioritas dari database penjualan

Sumber: query read-only `GROUP BY part_code` pada tabel `sales_order_items` + `products` + `sales_orders` di database mini-erp (cv-hjp-dms, Supabase), dijalankan pemilik sistem 30 Nov 2026, diurutkan berdasarkan jumlah Sales Order (SO). Data mentah lengkap ada di **Lampiran A**.

Ringkasan analisis (terverifikasi dari data):

| Kelompok | Baris di top 20 | Kemunculan SO | Nilai | Karakter |
|---|---|---|---|---|
| Filters & consumables | 8 | 34 dari 82 (41%) | Rp45.087.000 | **Raja frekuensi** — repeat order, habis pakai |
| Ground engaging tools + fastener | 7 | 31 dari 82 | Rp119.509.000 (54% nilai top 20) | **Raja nilai** — Point Riper sendirian Rp39.330.000 |
| Lainnya (material handling dll.) | 5 | 17 dari 82 | Rp57.164.000 | Klaster forklift & komponen bernilai besar per item |
| **Total top 20** | **20** | **82** | **Rp221.760.000** | |

Temuan penting untuk arsitektur katalog:

1. **Produk yang sama muncul lewat beberapa part code** (Fuel Filter: `600-311-8321` + `FS1280`; Edge Cutting: `154-70-11314` + `5332590`). Karena itu halaman katalog dikelompokkan per **jenis produk**, dan part code ditaruh di dalam halaman — bukan satu halaman per part code.
2. **Bolt/Nut/Bolt Cutting terjual per volume** (288 + 270 + 216 = 774 pcs) sebagai pendamping GET — layak jadi satu halaman bundel fastener.
3. **Brand tidak tersimpan sebagai kolom** di tabel `products`, jadi brand dibaca dari pola part code. Menurut klarifikasi pemilik (1 Des 2026), perusahaan adalah **vendor/distributor sourcing**: bukan produsen, tidak punya gudang, stok dan brand tidak tetap — mereka mencarikan part dari brand apa pun sesuai permintaan customer. Konsekuensinya: part-part di data ini adalah **contoh part dengan brand yang benar-benar sudah pernah mereka jual**, dan brand pada tiap part code di bawah adalah brand dari contoh penjualan itu — **bukan klaim eksklusif**, karena part yang sama bisa saja dijual dengan brand berbeda di kemudian hari. Di halaman publik, brand selalu ditampilkan dengan kerangka "contoh yang pernah di-supply; brand lain dapat dicarikan sesuai permintaan", dan **tidak boleh ada klaim stok dalam bentuk apa pun**. Bacaan brand dari pola part code:
   - Pola `600-…`, `195-…`, `154-…`, `14X-…`, `02090-…`, `01803-…` → pola penomoran Komatsu.
   - `FS1280`, `P551329` → nomor cross-reference Fleetguard / Donaldson.
   - Pola `xxxxAxxxx` (`4150A257`, `4450A297`, `2345A052`, `4056A219`, `4162A482`) → pola Mitsubishi, terkait material handling/forklift (clutch mast, bushing suspensi, shock absorber).
4. **Kejujuran data:** jumlah SO per part masih kecil (maksimum 7), jadi ranking ini adalah *arah prioritas*, bukan angka mutlak. Peringkat dengan jumlah SO sama (3) selisihnya tipis.

## 5. Peta situs & daftar halaman prioritas (FINAL — tidak diubah tanpa persetujuan)

Kategori resmi perusahaan (6): engine parts, hydraulic, undercarriage, electrical, filters & consumables, ground engaging tools.
Brand support (12): Scania, LiuGong, CAT (Caterpillar), Weichai, Mitsubishi, Mercedes-Benz, Liebherr, Komatsu, Hitachi, Cummins, Bobcat, Bomag.

### Fase 1A — Filters & Consumables (raja frekuensi)

| No | URL | Part code yang dimuat | Bukti data | Kata kunci target utama |
|---|---|---|---|---|
| 1 | `/produk/filter/` | Semua 8 part filter top 20 | 34 SO · Rp45.087.000 | filter alat berat, jual filter alat berat Jakarta |
| 2 | `/produk/filter-komatsu/` | 600-311-8321, 600-211-1231, 600-411-1151, 600-319-5612 | 20 SO · Rp18.644.000 | filter Komatsu, jual filter Komatsu Jakarta |
| 3 | `/produk/filter-oli-komatsu/` | 600-211-1231 (hero) | 7 SO · Rp7.709.000 | filter oli Komatsu, oil filter Komatsu 600-211-1231 |
| 4 | `/produk/filter-bahan-bakar-komatsu/` | 600-311-8321, FS1280 | 11 SO · Rp9.680.000 | fuel filter Komatsu, filter solar Komatsu |
| 5 | `/produk/filter-udara-alat-berat/` | 11182390, 6125-81-7032 | 6 SO · Rp22.367.000 | air filter alat berat, filter udara excavator |
| 6 | `/produk/water-separator/` | P551329 | 4 SO · Rp1.326.000 | water separator alat berat, P551329 |

### Fase 1B — Ground Engaging Tools (raja nilai)

| No | URL | Part code yang dimuat | Bukti data | Kata kunci target utama |
|---|---|---|---|---|
| 7 | `/produk/ground-engaging-tools/` | Semua 7 part GET + fastener top 20 | 31 SO · Rp119.509.000 | ground engaging tools, GET alat berat |
| 8 | `/produk/cutting-edge/` | 154-70-11314, 5332590 | 8 SO · Rp32.163.000 | cutting edge excavator, jual cutting edge Komatsu |
| 9 | `/produk/ripper-point/` | 195-78-71320 | 6 SO · Rp39.330.000 | ripper point Komatsu, point ripper 195-78-71320 |
| 10 | `/produk/teeth-segment/` | 14X-27-15112 | 4 SO · Rp25.840.000 | teeth segment Komatsu, bucket teeth segment |
| 11 | `/produk/bolt-nut-cutting-edge/` | 02090-11270, 154-27-12320, 01803-02228 | 13 SO · 774 pcs · Rp22.176.000 | bolt cutting edge, baut cutting edge alat berat |

Catatan istilah: di database tertulis "Point Riper" — istilah pasar yang dipakai di halaman adalah "ripper point / ripper tooth", nama produk di data tetap mengikuti database.

### Fase 2 — Material handling & halaman brand

| No | URL | Part code yang dimuat | Bukti data | Kata kunci target utama |
|---|---|---|---|---|
| 12 | `/produk/oil-pump-assy/` | 4450A297 | 4 SO · Rp21.720.000 | oil pump assy forklift |
| 13 | `/produk/spring-shock-bushing-forklift/` | 4150A257, 4162A482, 4056A219 | 10 SO · Rp32.194.000 | sparepart forklift Mitsubishi (sebagai brand contoh penjualan; halaman memuat catatan brand lain dapat dicarikan) |
| 14 | `/produk/cylinder-clutch-mast-forklift/` | 2345A052 | 3 SO · Rp3.250.000 | cylinder clutch mast forklift |
| 15 | `/brand/komatsu/` dan `/brand/mitsubishi/` | Semua produk brand itu dari data | — | sparepart Komatsu Jakarta, sparepart Mitsubishi forklift |

### Fase 3 — Kategori tanpa data penjualan kuat

Hanya halaman kategori: `/produk/engine-parts/`, `/produk/hydraulic/`, `/produk/undercarriage/`, `/produk/electrical/`. Halaman produk di bawahnya **menunggu** data (query lanjutan top 50 atau data klien) — tidak dikarang.

### Halaman pendukung (dibangun di Fase 0–1)

`/` (homepage = landing page lama yang dirapikan isinya), `/produk/` (indeks 6 kategori), `/tentang-kami/`, `/klien/` (16 customer, susunan 3 tier sesuai compro final: Tier 1 Grup Bakrie + 6 perusahaan, Tier 2 CLS + BPP, Tier 3 8 customer lainnya), `/kontak/`.

#### Data halaman `/klien/` — daftar 16 customer FINAL (dari company profile yang disetujui klien, 30 Nov 2026)

Data ini masuk ke `src/data/customers.json`. Setiap nama tampil **tepat satu kali**. Logo dipakai bila file-nya tersedia di aset company profile (antara lain Grup Bakrie, CLS, Timur Perkasa Mineralindo); customer tanpa logo tampil sebagai kartu teks berisi nama — jangan mengarang atau mencari logo sendiri tanpa persetujuan pemilik repo.

**Tier 1 — Klien Utama (Grup Bakrie),** disertai pernyataan resmi klien: *"Telah dipercaya lebih dari 2 tahun menjadi mitra pengadaan sparepart perusahaan-perusahaan Grup Bakrie"*
1. Kutai Bara Nusantara
2. Ancara Logistics Indonesia
3. Ancara Coal Terminal
4. Ade Putra Tanrajeng
5. Guruh Putra Bersama
6. Borneo Petrol Servis — beri label "Afiliasi"

**Tier 2 — Perusahaan Terkemuka**
7. CLS (Cakrawala Langit Sejahtera)
8. BPP (PT Bara Prima Pratama)

**Tier 3 — Customer lainnya**
9. Karya Buana Sejahtera
10. KaliraYa Sari
11. Timur Perkasa Mineralindo
12. Nusa Konstruksi Enjiniring
13. Dirgantara Yudha Artha
14. Sons Fairwise
15. CV Berkah Usaha Bersama
16. PT Global Makara Teknik (GMT)

## 6. Arsitektur target

### 6.1 Perbaikan teknis Fase 0 (prasyarat, dari audit)

- [ ] Buat `og-image.jpg` yang benar-benar ada dan dirujuk dengan benar
- [ ] Perbaiki path logo di schema (saat ini `assets/logo.png` → 404)
- [ ] Buat favicon 16/32 + apple-touch-icon
- [ ] Buat halaman 404 yang benar sebagai `src/pages/404.astro` (di web lama `.htaccess` menunjuk `/404.html` yang tidak ada → error membalas 500; di Cloudflare Pages halaman 404 hasil build dilayani otomatis)
- [ ] Ganti gambar `undercarriage.webp` yang hilang
- [ ] Sitemap baru: hanya URL halaman asli, ter-generate dari route, tanggal aktual (buang URL anchor `/#…` dan lastmod 2024-12-20)
- [ ] Hapus ID Analytics placeholder `G-XXXXXXXXXX`; pakai satu ID GA4 yang benar atau tidak sama sekali sampai ID diberikan
- [ ] Tambahkan canonical di semua halaman
- [ ] Daftarkan & verifikasi Google Search Console, submit sitemap
- [ ] Samakan seluruh kontak/alamat ke data resmi (Bab 8) — termasuk schema

### 6.2 Stack & struktur

- **Astro, output statis.** Alasan: hasil build HTML statis murni bisa di-deploy ke **Cloudflare Pages** (Bab 6.5) tanpa server, komponen `.astro` memecah file raksasa menjadi bagian kecil yang terawat, JavaScript klien minimal (bagus untuk performa & SEO), dan halaman bisa di-generate dari file data. Next.js ditolak: membutuhkan server Node dan berlebihan untuk situs katalog statis.
- Tailwind CSS lewat integrasi Astro (bukan CDN). CSS/JS eksternal yang dirender-blocking diminimalkan mengikuti panduan modern-web-guidance.
- Struktur folder mengikuti `AGENTS.md`. Prinsip: **data di `src/data/`, tampilan di komponen, halaman adalah komposisi keduanya.**

### 6.3 Model data

`src/data/site.json` — satu-satunya tempat data perusahaan:

```json
{
  "companyName": "CV Harmonisindo Jaya Part",
  "tagline": "Menjadi Mitra Terpercaya untuk Kekuatan dan Keandalan Setiap Proyek",
  "whatsapp": "6287742661813",
  "email": "harmonisindojayapart@gmail.com",
  "address": "SOHO CAPITAL lantai 32 unit 7, Jl. Letjen S. Parman Kav. 28, Tanjung Duren Selatan, Grogol Petamburan, Jakarta Barat",
  "legalStatus": ["CV Terdaftar", "NPWP Terdaftar", "NIB Terdaftar"]
}
```

`src/data/products.json` — satu objek per part code (bukan per jenis produk; pengelompokan dilakukan lewat `pageSlug`):

```json
{
  "partCode": "600-211-1231",
  "partName": "Engine Oil Filter",
  "displayName": "Filter Oli Komatsu 600-211-1231",
  "category": "filters-consumables",
  "pageSlug": "filter-oli-komatsu",
  "brand": "Komatsu",
  "brandNote": "Brand dari contoh penjualan yang pernah terjadi; bukan brand eksklusif — brand lain dapat dicarikan sesuai permintaan.",
  "unit": "Pcs",
  "photo": null,
  "salesEvidence": { "salesOrders": 7, "totalQty": 27, "totalValue": 7709000 }
}
```

Aturan: `salesEvidence` hanya untuk prioritas internal & tidak ditampilkan mentah ke publik; `photo: null` berarti pakai placeholder netral dan halaman ditandai belum final sampai foto asli dari klien tersedia; `brand` diisi dari brand contoh penjualan (pola part code, Bab 4 poin 3) dan selalu ditampilkan bersama `brandNote` serta catatan sourcing standar — tidak pernah sebagai klaim stok atau klaim eksklusif. Schema produk tidak memakai properti `availability` sama sekali (perusahaan tidak menyimpan stok).

`src/data/categories.json` — 7 kategori dengan slug: `engine-parts`, `hydraulic`, `undercarriage`, `electrical`, `filters-consumables`, `ground-engaging-tools`, dan `material-handling` (kategori ke-7 ditambahkan 1 Des 2026 khusus untuk part forklift dari data penjualan; deviasi dari 6 kategori compro, untuk dikonfirmasi ke klien).
`src/data/brands.json` — 12 brand support beserta file logo yang sudah ada di `assets/vendor/` pada repo lama.

### 6.4 Template halaman produk/katalog (wajib sama untuk semua halaman Bab 5)

1. Breadcrumb: Beranda → Produk → Kategori → Halaman ini
2. H1 = kata kunci utama (dari tabel Bab 5)
3. Paragraf pembuka: jenis produk, fungsi, untuk kebutuhan apa — ditulis dari fakta produk di data, tanpa klaim berlebihan
4. Daftar part: tabel/kartu berisi part code persis dari database, nama produk, satuan; foto asli bila tersedia
5. Blok "Cara memesan": CTA WhatsApp dengan teks otomatis menyebut nama halaman + part code yang relevan
6. FAQ 3–5 pertanyaan umum (cara cek kecocokan part number, genuine vs aftermarket *hanya bila klien mengonfirmasi*, area pengiriman, cara minta penawaran) + schema FAQPage
7. Internal link: ke halaman kategori induk + minimal 2 halaman terkait (mis. cutting-edge ↔ bolt-nut-cutting-edge)
8. Schema: ItemList/Product sesuai isi halaman

### 6.5 Deploy & DNS — Cloudflare Pages (keputusan 1 Des 2026)

Target deploy resmi project ini adalah **Cloudflare Pages**, menggantikan hosting IDwebhost. Tiga hal yang selama ini jadi satu paket di IDwebhost dipisah:

| Komponen | Dulu | Sekarang |
|---|---|---|
| Domain (registrar) | IDwebhost | **Tetap IDwebhost** — kepemilikan & perpanjangan domain tahunan tetap dibayar di sana |
| DNS (pengelola "buku alamat" domain) | IDwebhost | **Cloudflare** — nameserver domain diarahkan ke Cloudflare lewat panel IDwebhost |
| Hosting (tempat file web) | IDwebhost (berbayar) | **Cloudflare Pages (gratis)** — file statis hasil build disebar lewat CDN Cloudflare, termasuk node Jakarta |

Langkah deploy (dikerjakan di Fase 0, urut):

1. Sambungkan repo GitHub `FadliN0/Compro_CV_Harmonisindo` ke Cloudflare Pages: build command `npm run build`, output directory `dist`, framework preset Astro.
2. Tambahkan domain `harmonisindojayapart.com` sebagai custom domain di project Pages; atur `www` me-redirect ke domain utama (atau sebaliknya, satu versi saja yang jadi canonical) lewat `public/_redirects`.
3. Daftarkan domain ke Cloudflare (menu Add Site), lalu ganti **nameserver** di panel IDwebhost ke dua nameserver yang diberikan Cloudflare. Propagasi bisa memakan waktu beberapa jam sampai ±24 jam.
4. HTTPS aktif otomatis (sertifikat Cloudflare). Pastikan mode SSL "Full" dan aktifkan "Always Use HTTPS".
5. Verifikasi situs live dari domain utama: semua halaman Bab 5 yang sudah jadi bisa dibuka, halaman 404 benar, sitemap dapat diakses, lalu submit ulang sitemap di Search Console.
6. **Setelah** langkah 1–5 terverifikasi, paket hosting IDwebhost boleh tidak diperpanjang. Email perusahaan adalah Gmail (`harmonisindojayapart@gmail.com`), bukan email hosting, jadi pemutusan hosting tidak memengaruhi email. Sebelum berhenti langganan, cek dulu tidak ada layanan lain (subdomain, database, email lokal) yang masih menumpang di hosting itu.

Aturan teknis deploy:
- Tidak memakai `.htaccess` (tidak berlaku di Cloudflare Pages). Redirect → `public/_redirects`, header keamanan/cache → `public/_headers`.
- Setiap `git push` ke branch `main` = deploy produksi otomatis. Untuk peninjauan, gunakan preview deployment dari branch/PR sebelum merge.
- Jangan mengubah nameserver atau DNS record di luar langkah di atas tanpa persetujuan pemilik repo — kesalahan DNS membuat situs tidak bisa diakses sama sekali.

## 7. Fase & timeline

| Fase | Isi | Waktu |
|---|---|---|
| **0** | Setup Astro, migrasi homepage dari `index.html` lama ke layout + data, seluruh perbaikan 6.1, Search Console, setup deploy Cloudflare Pages + ganti nameserver domain (Bab 6.5) | Minggu 1 |
| **1A** | 6 halaman filter (No. 1–6) | Minggu 2–3 |
| **1B** | 5 halaman GET (No. 7–11) | Minggu 4–5 |
| **2** | 3 halaman material handling + 2 halaman brand (No. 12–15) — halaman brand berbentuk kemampuan sourcing + contoh penjualan (Bab 4 poin 3), tidak menunggu konfirmasi brand | Bulan 2 |
| **3** | 4 halaman kategori sisa, evaluasi Search Console, penambahan halaman dari query top 50 | Bulan 3+ |

Hasil peringkat bersifat bertahap: perkiraan kasar 3–6 bulan untuk kata kunci long-tail mencapai halaman 1. **Ini perkiraan, bukan janji** — dan tidak berlaku untuk kata kunci generik ("filter komatsu" polos) yang persaingannya marketplace nasional.

Definition of Done per halaman = checklist SEO di `AGENTS.md` (8 item) + build sukses + tidak ada link/gambar rusak + diff dilaporkan ke pemilik repo.

## 8. Data resmi (satu-satunya yang boleh tampil)

- Nama: **CV Harmonisindo Jaya Part** (ejaan dari logo resmi: HARMONISINDO, bukan HARMONISIONDO)
- WhatsApp: **+62 877-4266-1813**
- Email: **harmonisindojayapart@gmail.com**
- Website: harmonisindojayapart.com
- Alamat head office: **SOHO CAPITAL lantai 32 unit 7, Jl. Letjen S. Parman Kav. 28, Tanjung Duren Selatan, Grogol Petamburan, Jakarta Barat**
- Legalitas (teks status saja, tanpa nomor): CV terdaftar, NPWP terdaftar, NIB terdaftar
- Tagline: "Menjadi Mitra Terpercaya untuk Kekuatan dan Keandalan Setiap Proyek"

## 9. Pembagian tanggung jawab & pertanyaan terbuka

**Pemilik repo (Fadli):** menjalankan fase per fase di IDE, meninjau plan & diff tiap fase, mengurus Search Console & Google Business Profile, menyampaikan kebutuhan data ke klien.

**AI agent (Antigravity):** bekerja ketat per fase dan per halaman sesuai dokumen ini, berhenti dan bertanya bila data tidak ada, melaporkan hasil build tiap fase.

**Klien (dibutuhkan sebelum/dalam Fase 1–2):**
1. ~~Konfirmasi brand per kelompok part code~~ — SELESAI dengan klarifikasi model bisnis (1 Des 2026, Bab 4 poin 3): brand adalah contoh penjualan, tidak perlu konfirmasi per part. Yang masih berguna dari klien hanya bila mereka keberatan pada penyebutan brand tertentu.
2. Foto asli produk prioritas (minimal untuk 15 halaman Bab 5).
3. Konfirmasi: apakah alamat Bekasi di web lama adalah warehouse? Jika ya, dilabeli jelas head office (Jakarta Barat) vs warehouse (Bekasi); jika bukan, Bekasi dihapus dari semua tempat.
4. Konfirmasi satu nomor WhatsApp resmi (yang dipakai: +62 877-4266-1813).
5. Bila ada produk di luar top 20 yang ingin didorong, daftarnya diberikan tertulis — tidak ditambah dari tebakan.

## 10. Pengukuran keberhasilan

Dilaporkan bulanan dari Google Search Console: jumlah halaman terindeks (target: semua halaman Bab 5), impresi & klik per halaman prioritas, kata kunci yang mulai muncul beserta posisi rata-ratanya, dan jumlah klik tombol WhatsApp. Kenaikan posisi kata kunci long-tail adalah indikator progres; peringkat kata kunci generik bukan KPI yang dijanjikan.

## 11. Risiko & larangan

- Menjanjikan peringkat #1/halaman 1, hasil instan, atau tenggat ranking ke klien.
- Membeli backlink, keyword stuffing, teks tersembunyi, dan taktik manipulatif lain.
- Mengarang part code, produk, harga, stok, brand, tipe unit, atau testimoni.
- Mengubah URL pada Bab 5 atau data resmi Bab 8 tanpa persetujuan pemilik repo.
- Menghapus folder `.agents/` (skill modern-web-guidance) atau file lama sebelum penggantinya lolos build & tinjauan.

---

## Lampiran A — Data mentah top 20 (persis seperti hasil query, 30 Nov 2026)

Metode: `SELECT` pada `sales_order_items` JOIN `products` dan `sales_orders`, `GROUP BY part_code`, diurutkan `jumlah_so DESC, total_qty DESC`, `LIMIT 20`. Nilai dalam Rupiah.

| part_code | part_name | unit | jumlah_so | total_qty | total_nilai |
|---|---|---|---|---|---|
| 600-311-8321 | Fuel Filter | Pcs | 7 | 36 | 6.930.000 |
| 600-211-1231 | Engine Oil Filter | Pcs | 7 | 27 | 7.709.000 |
| 02090-11270 | Bolt Cutting | Pcs | 6 | 288 | 8.244.000 |
| 195-78-71320 | Point Riper | Pcs | 6 | 23 | 39.330.000 |
| 154-70-11314 | Edge Cutting | Pcs | 5 | 15 | 24.813.000 |
| 01803-02228 | Nut | Pcs | 4 | 270 | 7.722.000 |
| P551329 | Water Separator | Pcs | 4 | 15 | 1.326.000 |
| FS1280 | Fuel Filter | Pcs | 4 | 14 | 2.750.000 |
| 14X-27-15112 | Teeth Segment | Pcs | 4 | 8 | 25.840.000 |
| 4150A257 | Spring Assy | Set | 4 | 5 | 26.450.000 |
| 4450A297 | Oil Pump Assy P/S | Pcs | 4 | 5 | 21.720.000 |
| 154-27-12320 | Bolt | Pcs | 3 | 216 | 6.210.000 |
| 11182390 | Air Filter | Pcs | 3 | 14 | 15.100.000 |
| 4056A219 | BUSHING FR SUSP STABILIZER | Pcs | 3 | 14 | 944.000 |
| 6125-81-7032 | Air Cleaner | Pcs | 3 | 7 | 7.267.000 |
| 2345A052 | CYL ASSY CLUTCH MAST | Pcs | 3 | 5 | 3.250.000 |
| 600-411-1151 | Corrosion Resistor | Pcs | 3 | 5 | 1.305.000 |
| 600-319-5612 | Cartrige | Pcs | 3 | 5 | 2.700.000 |
| 4162A482 | SHOCK ABSORBER RR,SU | Pcs | 3 | 4 | 4.800.000 |
| 5332590 | Edge Cutting | Pcs | 3 | 4 | 7.350.000 |

Query lanjutan yang disarankan untuk validasi: versi yang sama dengan `LIMIT 50`, dan versi berbasis `invoice_items` JOIN `invoices` dengan filter `status <> 'Cancelled'` (yang benar-benar tertagih).
