---
 
date: 2026-12-28
title: "Multi-zones"
group: "Paket 6"
sorts: 5
terms: "programing"
owner: "Safira Shafa Kamalia"
description: "Panduan setup micro-frontends dengan Multi-Zones di Next.js: pembagian zona, routing rewrites/proxy, cross-zone linking, sharing code, dan Server Actions."
 
---
 
## General
 
Multi-Zones merupakan strategi micro-frontends untuk memecah satu aplikasi monolitik besar pada domain yang sama menjadi beberapa aplikasi Next.js independen. Masing-masing aplikasi menangani path URL tertentu (misalnya `/blog/*`, `/dashboard/*`, dan root app untuk sisanya). Hasilnya, ukuran bundle tiap app jadi lebih ramping, proses build jauh lebih cepat, dan tiap tim bisa deploy secara mandiri.
Navigasi di dalam zona yang sama menghasilkan *soft navigation*, sedangkan perpindahan lintas zona memicu *hard navigation* sehingga halaman yang sering dibuka bersamaan sebaiknya berada di zona yang sama. Tiap zona non-default perlu mengatur `assetPrefix` agar aset tidak bentrok, lalu *routing* diarahkan melalui `rewrites` (untuk latensi rendah) atau `proxy.js` (bila membutuhkan keputusan dinamis seperti *feature flag*).
 
## Attribute
 
* **Target framework:** Next.js (mendukung rewrite asset statis secara otomatis sejak Next.js 15; versi lama masih memerlukan rewrite `beforeFiles`).
* **Pendekatan arsitektur:** Decoupled apps pada domain tunggal (bisa dikelola lewat monorepo atau pembagian package NPM).
* **Catatan penting:** Pastikan mapping path URL antar-zona unik agar tidak terjadi bentrok routing.
 
## Example
 
 
## Security and Privacy
 
Pastikan opsi `experimental.serverActions.allowedOrigins` hanya mendaftarkan origin production yang benar-benar tepercaya. Selain itu, jangan sampai environment variable rahasia bocor antar-zona saat berbagi file konfigurasi atau modul flag.
 
## Technical Summary
 
Melalui Multi-Zones, aplikasi dipecah rapi berdasarkan segment path dengan isolasi asset via `assetPrefix`. Routing lintas aplikasi diatur lewat `rewrites` atau `proxy.js`, navigasi antar-zona menggunakan tag HTML `<a>`, dan eksekusi Server Action diamankan lewat whitelist origin.
 
## Specifications
 
* File konfigurasi: `next.config.js` dan `proxy.js`.
* Opsi & API: `assetPrefix`, `rewrites` (`beforeFiles`), `NextResponse.rewrite`, serta `experimental.serverActions.allowedOrigins`.
* Environment variable: `BLOG_DOMAIN` (contoh target destination zona).
 
## Compatibility
 
| Komponen / Pola | Kompatibilitas / Catatan | Hal yang perlu diperhatikan |
| --- | --- | --- |
| Rewrite asset `beforeFiles` | Diperlukan sebelum Next.js 15 | Sudah ditangani otomatis mulai Next.js 15 |
| Tautan lintas zona | Gunakan tag standar `<a>` | Hindari pemakaian `<Link>` agar tidak memicu prefetch atau soft navigation yang tidak sesuai |
| Berbagi kode bersama | Monorepo atau package NPM privat | Sinkronisasi rilis antar-zona dapat dikendalikan via feature flag |
 
## Reference
 
Vercel. (2026, November 11). How to build micro-frontends using multi-zones and Next.js. Next.js Documentation. https://nextjs.org/docs/app/guides/multi-zones
 
---
