# AGENTS.md — Website CV Harmonisindo Jaya Part

File ini adalah aturan inti project. Dokumen lengkapnya ada di `PRD.md` di folder yang sama dengan repo ini (root). Baca `PRD.md` sebelum mulai fase apa pun. Jika ada konflik antara file ini dan `PRD.md`, yang menang adalah `PRD.md` untuk isi/fakta dan file ini untuk cara kerja.

## Project ini

Rekonstruksi website harmonisindojayapart.com dari landing page company profile 1 file HTML hardcode menjadi **website company profile + katalog produk berbasis SEO**. Homepage lama tetap ada sebagai beranda; yang ditambah adalah halaman katalog per kategori/produk/brand yang di-generate dari file data. Bukan e-commerce: tidak ada keranjang, checkout, atau pembayaran — semua CTA diarahkan ke WhatsApp.

## Baseline & panduan modern

- Baseline target project ini: **Baseline Widely Available**.
- Untuk keputusan UI, CSS, performa, dan aksesibilitas, gunakan skill **modern-web-guidance** yang sudah terpasang di folder `.agents/` — cari dan ambil guide yang relevan dulu sebelum menulis code, jangan mengandalkan ingatan model.
- Jangan menghapus, memindah, atau mengedit isi folder `.agents/` (itu folder skill bawaan install CLI).

## Stack (keputusan final, jangan diganti tanpa persetujuan pemilik repo)

- **Astro** dengan output statis (`output: 'static'`). Target deploy: **Cloudflare Pages** (keputusan 1 Des 2026, menggantikan hosting IDwebhost/Apache). Hasil build adalah folder `dist/` berisi HTML/CSS/JS statis. **Tidak ada `.htaccess`** — aturan redirect ditulis di `public/_redirects` dan header di `public/_headers` (format Cloudflare Pages); halaman 404 dibuat sebagai `src/pages/404.astro`. Deploy otomatis dari GitHub: build command `npm run build`, output directory `dist`. Detail langkah deploy & DNS ada di PRD.md Bab 6.5.
- Bukan Next.js/React SPA. JavaScript di sisi klien seminimal mungkin; prioritaskan HTML semantik + CSS modern.
- Tailwind CSS dipakai lewat integrasi Astro (bukan script CDN `cdn.tailwindcss.com`).
- Bahasa konten: Bahasa Indonesia. Bahasa code/komentar: Inggris.

## Struktur target

```
src/
  data/          <- SATU-SATUNYA sumber data (lihat aturan data)
    site.json        data perusahaan & kontak resmi
    products.json    produk (part code persis dari PRD)
    categories.json  7 kategori (6 resmi + material-handling, lihat PRD.md)
    brands.json      12 brand support
    customers.json   16 customer dalam 3 tier (daftar nama FINAL ada di PRD.md Bab 5)
  layouts/       BaseLayout.astro (head, meta, schema, header, footer)
  components/    Header, Footer, ProductCard, WhatsAppCTA, Breadcrumb, Faq
  pages/         index.astro, produk/, brand/, tentang-kami, klien, kontak
public/          aset statis (gambar terkompresi, favicon, og-image)
```

## Aturan data (PALING PENTING)

- Semua data produk, kategori, brand, dan kontak hidup di `src/data/*.json`. **Tidak boleh ada nama produk, part code, nomor telepon, atau alamat yang ditulis hardcode di file `.astro`/HTML.** Komponen membaca dari data.
- Part code dan nama produk hanya boleh yang tercantum di `PRD.md` (Lampiran A — data penjualan top 20). **Jangan mengarang part code, nama produk, harga, stok, testimoni, atau tipe unit.**
- **Model bisnis perusahaan (klarifikasi pemilik, 1 Des 2026):** perusahaan adalah vendor/distributor sourcing — bukan produsen, tidak punya gudang/stok tetap. Mereka mencarikan part dari brand apa pun sesuai permintaan customer. Karena itu:
  - **Dilarang mengklaim stok dalam bentuk apa pun** — termasuk properti `availability: InStock` pada schema produk (jangan pakai properti availability sama sekali). CTA selalu berbentuk "tanyakan ketersediaan via WhatsApp".
  - Kolom `brand` pada produk berarti **brand dari contoh part yang benar-benar pernah mereka jual** (sumber: data penjualan PRD Lampiran A; brand dibaca dari pola part code). Brand itu **tidak eksklusif dan tidak tetap**: part yang sama bisa saja dijual dengan brand berbeda di kemudian hari. Setiap halaman produk/brand wajib menampilkan catatan standar: part yang tampil adalah contoh yang pernah di-supply, dan brand lain dapat dicarikan sesuai permintaan.
  - Halaman brand (`/brand/<brand>/`) adalah halaman **kemampuan sourcing** per brand (dari daftar 12 brand support + brand yang terbukti pernah dijual), bukan halaman stok. Isinya: daftar contoh part brand itu yang pernah di-supply dari data + ajakan meminta dicarikan part brand tersebut.
- Data resmi perusahaan (jangan diubah, jangan ditambah nomor/alamat lain):
  - Nama: CV Harmonisindo Jaya Part
  - WhatsApp resmi: +62 877-4266-1813 (`https://wa.me/6287742661813`)
  - Email: harmonisindojayapart@gmail.com
  - Alamat head office: SOHO CAPITAL lantai 32 unit 7, Jl. Letjen S. Parman Kav. 28, Tanjung Duren Selatan, Grogol Petamburan, Jakarta Barat
  - Legalitas ditampilkan sebagai teks status saja: CV terdaftar, NPWP terdaftar, NIB terdaftar — TANPA nomor dokumen.
- Nomor lama di web lama (0819-2900-0781 dan 0821-1001-551) dan alamat Bekasi TIDAK dipakai lagi, kecuali pemilik repo mengonfirmasi Bekasi adalah warehouse — tanyakan, jangan putuskan sendiri.

## Aturan SEO per halaman (wajib, ini Definition of Done)

Setiap halaman publik harus:
1. Punya `<title>` unik berisi kata kunci targetnya (daftar kata kunci per URL ada di PRD.md Bab 5).
2. Punya tepat satu `<h1>` = kata kunci utama halaman.
3. Punya meta description unik, canonical ke URL-nya sendiri, dan Open Graph lengkap dengan gambar yang file-nya benar-benar ada.
4. Memuat part code persis seperti di data (untuk halaman produk).
5. Punya CTA WhatsApp dengan teks terisi otomatis menyebut nama produk + part code halaman itu.
6. Punya internal link ke halaman kategorinya dan minimal 2 halaman terkait.
7. Terdaftar di sitemap yang ter-generate otomatis dari route — jangan menulis sitemap.xml manual.
8. Memakai schema.org yang sesuai (Organization/LocalBusiness di homepage, Product/ItemList di halaman katalog, FAQPage bila ada FAQ).

URL halaman mengikuti persis daftar 15 halaman prioritas di PRD.md Bab 5. Jangan menambah, mengganti slug, atau menghapus halaman dari daftar itu tanpa persetujuan pemilik repo.

## Cara kerja (workflow wajib)

- Bekerja **per fase** sesuai PRD.md Bab 7 (Fase 0 → 1A → 1B → 2 → 3). Jangan melompat fase.
- Di awal setiap fase: buat rencana tertulis (plan) dan tunjukkan ke pemilik repo sebelum menulis code. Perubahan besar dalam satu langkah dilarang — kerjakan per halaman/per komponen, lalu laporkan.
- Setelah setiap fase: jalankan `npm run build`, pastikan build sukses dan tidak ada link/gambar rusak, lalu ringkas diff yang dibuat (file apa saja yang berubah) dalam laporan singkat.
- Jangan menghapus file lama (`index.html` lama, folder `assets/`) sebelum penggantinya lolos build dan ditinjau — pindahkan dulu ke folder `legacy/` bila perlu.
- Commit per fase dengan pesan yang menyebut fasenya, contoh: `feat(fase-1a): halaman kategori filter dan filter komatsu`.
- Jika data yang dibutuhkan tidak ada di PRD.md (mis. foto produk), BERHENTI di titik itu dan tanyakan ke pemilik repo. Mengarang data bukan opsi.

## Larangan

- Menjanjikan atau menulis klaim ranking Google ("terbaik", "#1 di Google", dsb.) di konten halaman.
- Keyword stuffing, teks tersembunyi, atau taktik SEO manipulatif lain.
- Menampilkan harga/stok yang tidak ada di data.
- Mengubah data resmi perusahaan di `site.json` tanpa instruksi pemilik repo.
