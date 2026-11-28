PHOTObooth SEMSER - PWA

Kandungan:
- index.html: aplikasi photobooth (kamera + galeri)
- manifest.webmanifest: maklumat pemasangan PWA
- service-worker.js: cache offline
- logo-sekolah.png dan photobooth-semser-frame.png: aset visual
- icons/: ikon aplikasi

CARA TERBITKAN DI GITHUB PAGES
1. Buka repository suhaidasulaiman/photobooth-semser.
2. Upload semua fail dan folder daripada ZIP ini ke ROOT repository.
3. Gantikan index.html lama dan benarkan fail sedia ada ditimpa.
4. Pastikan manifest.webmanifest, service-worker.js, logo-sekolah.png, photobooth-semser-frame.png dan folder icons berada di aras yang sama dengan index.html.
5. Commit changes. GitHub Pages kekal pada Settings > Pages > Deploy from branch > main > /(root).
6. Buka laman dengan internet sekali. Tunggu status "Sokongan offline sedia" dan refresh sekali lagi.

PASANG
- iPhone/iPad: buka URL menggunakan Safari > Share > Add to Home Screen > Add.
- Android: Chrome > menu tiga titik > Install app / Add to Home screen.
- Windows: Edge/Chrome > ikon Install di address bar atau menu > Install this site as an app.

OFFLINE
Selepas lawatan pertama dengan internet dan service worker berjaya cache fail, app shell, logo dan bingkai boleh dibuka offline. Pengguna perlu membuka app sekali online terlebih dahulu. Fungsi kamera memerlukan kebenaran kamera; ia boleh berfungsi offline pada pelayar/peranti yang menyokong kamera dan selepas kebenaran diberi. Tiada muat naik gambar ke server; pemprosesan gambar dibuat pada peranti pengguna.
