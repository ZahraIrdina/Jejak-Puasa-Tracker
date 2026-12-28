# Jejak Puasa — Sage Green

Aplikasi rekod puasa sunat peribadi dalam Bahasa Melayu. HTML, CSS dan JavaScript sahaja; tiada npm, PHP atau pangkalan data diperlukan.

## Jalankan
Buka index.html untuk mencuba atau jalankan pelayan statik (contohnya VS Code Live Server). Untuk fungsi pemasangan PWA dan cache luar talian, gunakan localhost atau HTTPS.

## GitHub Pages
1. Ekstrak ZIP.
2. Cipta repository GitHub baharu bernama jejak-puasa (Public untuk GitHub Free).
3. Muat naik fail dalam folder yang diekstrak ke akar repository, termasuk .nojekyll. Pastikan index.html berada pada akar, bukan dalam subfolder.
4. Commit ke branch main.
5. Settings > Pages > Build and deployment > Source: Deploy from a branch.
6. Pilih main dan /(root). Klik Save.
7. Selepas deployment, gunakan URL yang dipaparkan dalam Settings > Pages.

Dokumentasi rasmi: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Data
Rekod disimpan setempat melalui LocalStorage, berasingan mengikut pelayar, profil, peranti dan alamat laman. Eksport JSON dalam Tetapan untuk sandaran atau pindah peranti. Import menggantikan data semasa. Jangan muat naik fail sandaran yang mengandungi catatan peribadi ke repository awam.

## Kalendar
Paparan Hijrah menggunakan Umm al-Qura melalui Intl.DateTimeFormat dan boleh dilaras ±2 hari. Ia bukan takwim rasmi Malaysia dan tarikh sebenar boleh berbeza. Semak tarikh rasmi sebelum beribadah. Cadangan Puasa Daud menggunakan tarikh mula berselang; tarikh Ramadan dan hari larangan puasa sunat ditapis berdasarkan anggaran tersebut. Jadual tidak memaksa puasa atau menilai amalan pengguna. Tiada notifikasi automatik, akaun atau sinkronisasi awan dalam versi pertama.

## Pemasangan
Buka URL GitHub Pages dalam pelayar yang menyokong PWA. Gunakan fungsi Install app / Add to Home Screen jika tersedia. Sokongan berbeza mengikut pelayar.
