# Sohho Signboard
Laman statik satu halaman, tiada build. Buka `index.html` atau upload folder ini ke Netlify / GitHub Pages.

- Nombor WhatsApp: tukar `WA` dalam skrip di hujung `index.html` (dan nombor dalam footer).
- Harga: bahagian `id="paper"`.
- Jenis signboard: senarai `P`. Kapsyen galeri: senarai `G`.
- Gambar projek: `assets/projek/<kunci>-<nombor>.webp` (4:3, 1000 px), ikut susunan senarai `G` dalam `index.html`.
- Bila tukar domain: ganti semua `https://dynopos.github.io/Sohho-Signboard/` dalam `index.html`, `sitemap.xml`, `robots.txt` dan `llms.txt`.
- SEO: kawasan ada di `id="kawasan"`. Bila ubah soalan biasa, ubah juga `FAQPage` dalam `application/ld+json`.
- Bing/Google: tampal kod pengesahan dalam `<head>` (ada komen penanda), kemudian hantar `sitemap.xml`. Fail `ab04ecb85a44f4e550f82404fec84a7b.txt` ialah kunci IndexNow, jangan buang.
- Video: `assets/video/<nama>.mp4` dan gambar muka `<nama>.webp` (720 x 1280), bahagian `id="video"`.
