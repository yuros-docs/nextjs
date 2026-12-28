---
date: 2026-12-28T10:00:00+07:00
title: Deploying to Platforms
group: Next.js
sorts: 38
terms: programming
owner: Rafli Fajri Susanto - 1251170116
description: Dokumentasi mengenai penerapan aplikasi Next.js ke berbagai platform yang membahas persyaratan infrastruktur, ketepatan fungsi dan performa, dukungan fitur, kompatibilitas CDN, penggunaan Deployment Adapter API, serta kebutuhan infrastruktur dalam proses deployment.
---

## General

### 1\. Persyaratan Minimum (Minimum Requirements)

Untuk menjalankan Next.js, sebuah platform hanya membutuhkan server Node.js. Tidak diperlukan infrastruktur tambahan agar fitur-fitur utama Next.js dapat berfungsi.

Satu proses `next start` sudah mampu menjalankan seluruh fitur Next.js dengan benar, termasuk Server Components, ISR, PPR, Cache Components, Server Actions, Proxy, dan `after()`.

Dukungan streaming diperlukan agar fitur seperti PPR dan Server Components dapat mengirimkan konten secara bertahap kepada pengguna. Jika platform tidak mendukung streaming, respons akan ditampung terlebih dahulu kemudian dikirimkan secara keseluruhan. Aplikasi tetap dapat berjalan, tetapi manfaat performa dari streaming tidak akan diperoleh.

Infrastruktur tambahan seperti CDN caching, edge compute, dan shared cache terutama digunakan untuk meningkatkan performa serta menjaga konsistensi ketika aplikasi dijalankan pada beberapa instans server.

Pada penerapan multi-instance, shared cache dan koordinasi tag membantu mengurangi perbedaan data yang sudah tidak diperbarui di antara instans server.

Satu-satunya dependensi tambahan yang diperlukan adalah package `sharp`, yang digunakan untuk mendukung fitur Image Optimization.

### 2\. Ketepatan Fungsi dan Ketepatan Performa (Functional Fidelity vs. Performance Fidelity)

Dalam menilai dukungan suatu platform terhadap Next.js, terdapat dua tingkat kemampuan yang perlu dibedakan.

Functional Fidelity

Functional fidelity menunjukkan bahwa seluruh fitur Next.js dapat berjalan dengan benar. Standar penilaiannya menggunakan adapter test suite. Jika adapter suatu platform berhasil melewati seluruh pengujian, platform tersebut dianggap mendukung Next.js.

Penilaian ini bersifat pasti, yaitu berhasil atau tidak berhasil.

Performance Fidelity

Performance fidelity menunjukkan sejauh mana fitur Next.js dapat mencapai performa optimalnya.

Sebagai contoh, static shell pada PPR dapat disajikan melalui CDN sehingga memiliki latensi lebih rendah dibandingkan jika harus mengambilnya langsung dari server asal. Contoh lainnya adalah ISR yang dapat menampilkan konten lama secara langsung, sementara proses revalidasi disebarkan dalam waktu kurang dari satu detik.

Tingkat performa tersebut dapat berbeda pada setiap platform, bergantung pada arsitektur yang digunakan.

Platform yang telah memenuhi functional fidelity dapat dianggap sebagai tujuan deployment yang didukung sepenuhnya oleh Next.js. Sementara itu, performance fidelity menjadi pembeda kemampuan masing-masing platform dan dapat ditingkatkan secara bertahap.

Dalam membaca matriks dukungan fitur, istilah Streaming Required dan Shared Cache Recommended menjelaskan kebutuhan untuk mencapai functional fidelity. Sementara itu, Edge Stitching merupakan optimalisasi untuk meningkatkan performance fidelity.

### 3\. Matriks Dukungan Fitur (Feature Support Matrix)

Setiap fitur Next.js membutuhkan kemampuan infrastruktur yang berbeda. Dukungan Edge Stitching merupakan bentuk optimalisasi performa, bukan persyaratan agar fitur dapat berfungsi dengan benar. Seluruh fitur tetap dapat berjalan dengan baik menggunakan satu server asal (single origin server).

Berikut penjelasan kebutuhan infrastruktur pada setiap fitur:

* Server Components: Membutuhkan dukungan streaming dasar. Shared cache dan Edge Stitching tidak diperlukan.

* ISR (time-based): Shared cache direkomendasikan, tetapi tidak wajib. Fitur ini dapat berjalan pada setiap instans tanpa shared cache.

* ISR (on-demand): Shared cache direkomendasikan karena penyebaran tag membutuhkan shared cache ketika aplikasi dijalankan pada beberapa instans.

* Partial Prerendering (PPR): Membutuhkan streaming, sedangkan shared cache direkomendasikan dan Edge Stitching bersifat opsional.

* Cache Components (`use cache`): Membutuhkan streaming. Shared cache direkomendasikan untuk menjaga konsistensi data antarinstans.

* Proxy / Middleware: Tidak membutuhkan streaming, shared cache, maupun Edge Stitching. Fitur ini dapat dijalankan pada edge maupun server asal.

* Server Actions: Membutuhkan streaming karena menggunakan permintaan POST dengan respons yang dikirimkan secara bertahap.

* `after()`: Tidak membutuhkan streaming maupun shared cache, tetapi memerlukan dukungan graceful shutdown.

Streaming Required berarti platform harus mendukung chunked transfer encoding atau HTTP/2 streaming. Platform juga tidak boleh menampung seluruh respons sebelum mengirimkannya kepada klien.

Shared Cache Recommended berarti beberapa instans server akan memperoleh manfaat dari penggunaan backend cache bersama untuk melakukan koordinasi.

Untuk ISR dan caching respons server, gunakan `cacheHandler`. Sementara itu, untuk entri `'use cache'`, gunakan `cacheHandlers`.

Jika tidak menggunakan shared cache, setiap instans akan mengelola cache secara terpisah. Fitur tetap dapat berjalan dengan benar pada masing-masing instans, tetapi peristiwa revalidasi tidak akan diteruskan ke instans lainnya.

### 4\. Kompatibilitas Infrastruktur CDN (CDN Infrastructure Compatibility)

Setiap penyedia CDN memiliki komponen infrastruktur yang dapat digunakan untuk mendukung kebutuhan deployment Next.js. Komponen tersebut merupakan bagian dasar yang dapat dimanfaatkan untuk membangun integrasi, bukan integrasi yang sudah selesai dibuat.

Beberapa komponen infrastruktur yang tersedia pada penyedia CDN meliputi:

* Cloudflare: Menyediakan Workers untuk Edge Compute, KV untuk penyimpanan Key-Value, R2 untuk Blob Storage, serta dukungan PPR Resuming melalui worker.

* Akamai: Menyediakan EdgeWorkers, EdgeKV, Object Storage, serta dukungan PPR Resuming melalui worker.

* Amazon CloudFront: Menyediakan Lambda@Edge, KeyValueStore, S3, serta dukungan PPR Resuming melalui Lambda.

* Fastly: Menyediakan Compute, KV Store, Object Storage, serta dukungan PPR Resuming melalui WASM.

* Azure: Menyediakan Functions, Managed Redis, Blob Storage, serta dukungan PPR Resuming melalui server.

* Google Cloud: Menyediakan Cloud Run, berbagai layanan KV, Cloud Storage, serta dukungan PPR Resuming melalui server.

Komponen-komponen tersebut merupakan bagian infrastruktur yang dapat digunakan untuk membangun integrasi, bukan integrasi yang sudah tersedia secara lengkap.

Sebagian besar adapter yang dikembangkan oleh komunitas saat ini menerapkan Next.js sebagai Docker container atau server Node.js tanpa memanfaatkan komponen khusus CDN seperti edge KV maupun PPR resuming.

Daftar adapter yang tersedia dapat dilihat pada dokumentasi [Deploying](https://nextjs.org/docs/app/getting-started/deploying?utm_source=chatgpt.com).

Untuk memahami pertimbangan caching khusus CDN, termasuk keterbatasan yang diketahui pada penggunaan `Vary` dengan custom headers, dapat dilihat pada panduan [CDN Caching](https://nextjs.org/docs/app/guides/cdn-caching?utm_source=chatgpt.com).

### 5\. Adapters

Next.js menyediakan Deployment Adapter API yang memungkinkan platform menyesuaikan proses pembangunan dan penerapan aplikasi dengan infrastruktur yang digunakan.

Adapter dijalankan pada saat proses build dan menghasilkan keluaran khusus platform berdasarkan hasil build standar Next.js. Siapa pun dapat membuat adapter menggunakan API publik yang tersedia tanpa memerlukan akses khusus.

Adapter API bersama antarmuka caching Next.js membentuk keseluruhan bagian integrasi platform.

Adapter bertugas mengatur keluaran pada saat proses build, sedangkan `cacheHandler` dan `cacheHandlers` menangani jalur caching yang berbeda ketika aplikasi berjalan.

* `cacheHandler`: Digunakan untuk menangani jalur server cache, seperti ISR, route handlers, `fetch` yang telah dimodifikasi, `unstable_cache`, dan image optimization.

* `cacheHandlers`: Digunakan untuk mengatur backend pada direktif `'use cache'`.

### Verified Adapters

Verified adapter merupakan adapter yang telah memenuhi dua persyaratan berikut:

* Open Source: Kode sumber adapter tersedia secara publik sehingga komunitas dan tim Next.js dapat memeriksa, memberikan kontribusi, serta memastikan kebenarannya.

* Menjalankan Compatibility Test Suite: Platform menyediakan cara untuk menjalankan seluruh pengujian kompatibilitas Next.js terhadap adapter yang digunakan. Pengujian ini memberikan gambaran mengenai fitur yang sudah berfungsi, fitur yang masih dalam proses pengembangan, serta bagian yang masih memiliki kekurangan.

Verified adapter dihosting dalam organisasi GitHub Next.js, dicantumkan sebagai target deployment yang didukung dalam dokumentasi Next.js, serta dikelola oleh tim masing-masing platform.

Tidak terdapat private framework hooks atau jalur integrasi khusus. Adapter milik Vercel juga menggunakan API publik yang sama seperti adapter lainnya.

Untuk verified adapter dan platform yang sedang berupaya mendapatkan status verifikasi melalui Ecosystem Working Group, tim Next.js memberikan beberapa bentuk dukungan berikut:

* Coordinated Testing: Sebelum perilisan versi utama, tim Next.js bekerja sama dengan tim platform untuk menjalankan compatibility test suite dan menemukan permasalahan lebih awal.

* Early Access: Pembuat adapter memperoleh akses lebih awal terhadap perubahan API selama proses RFC dan release candidate.

* Direct Support: Ketika kontrak adapter perlu diperbarui, tim Next.js bekerja secara langsung dengan tim pengembang adapter.

Hal yang perlu diketahui:

Platform tetap dapat membuat adapter tertutup (closed-source) menggunakan API publik dan rangkaian pengujian yang sama. Namun, adapter tersebut tidak akan dicantumkan sebagai verified adapter karena tim Next.js tidak dapat memverifikasi kode sumber yang tidak dapat diperiksa.

### 6\. Catatan Mengenai Persyaratan Infrastruktur (A Note on Infrastructure Requirements)

Model rendering Next.js menempatkan batas antara konten statis dan dinamis pada tingkat komponen, bukan pada tingkat route.

Batasan yang lebih terperinci ini memberikan fleksibilitas lebih besar kepada pengembang. Namun, pendekatan tersebut juga membuat platform hosting perlu menyediakan persyaratan infrastruktur yang lebih luas.

Hal ini merupakan pertimbangan yang memang dirancang dalam model rendering Next.js. Dengan demikian, persyaratan infrastruktur yang dijelaskan dalam dokumentasi merupakan konsekuensi dari kemampuan yang ditawarkan oleh model rendering tersebut.

## Attribute

* `next start`: Perintah untuk menjalankan aplikasi Next.js menggunakan server Node.js.

* Node.js Server: Server yang dibutuhkan untuk menjalankan aplikasi Next.js.

* Streaming: Kemampuan mengirimkan respons secara bertahap kepada klien tanpa menampung seluruh respons terlebih dahulu.

* CDN Caching: Mekanisme penyimpanan cache melalui Content Delivery Network untuk meningkatkan performa penyajian konten.

* Edge Compute: Kemampuan menjalankan proses komputasi pada infrastruktur edge.

* Shared Cache: Backend cache bersama yang digunakan untuk menjaga konsistensi cache antarinstans server.

* `sharp`: Package tambahan yang diperlukan untuk mendukung Image Optimization.

* Functional Fidelity: Tingkat kemampuan platform dalam menjalankan seluruh fitur Next.js dengan benar.

* Performance Fidelity: Tingkat kemampuan platform dalam mencapai performa optimal dari fitur Next.js.

* Edge Stitching: Optimalisasi performa yang digunakan dalam proses penyajian konten.

* ISR: Incremental Static Regeneration, yaitu mekanisme pembaruan konten statis.

* PPR: Partial Prerendering, yaitu pendekatan rendering yang menggabungkan konten statis dan dinamis.

* Cache Components: Komponen yang menggunakan mekanisme caching melalui direktif `'use cache'`.

* Server Actions: Fungsi yang dijalankan di sisi server untuk menangani tindakan dari aplikasi.

* Proxy / Middleware: Fitur yang dapat dijalankan pada edge maupun server asal.

* `after()`: Fitur yang membutuhkan dukungan graceful shutdown.

* `cacheHandler`: Konfigurasi untuk mengatur backend server cache, termasuk ISR dan caching respons server.

* `cacheHandlers`: Konfigurasi untuk mengatur backend cache pada direktif `'use cache'`.

* Deployment Adapter API: API yang memungkinkan platform menyesuaikan proses build dan deployment Next.js.

* Verified Adapter: Adapter yang memenuhi persyaratan open source dan menjalankan compatibility test suite.

* Compatibility Test Suite: Rangkaian pengujian untuk memeriksa kesesuaian adapter dengan fitur Next.js.

* Graceful Shutdown: Proses penghentian server secara teratur agar pekerjaan yang sedang berjalan dapat diselesaikan.

## Example

Catatan: Halaman resmi Deploying to Platforms tidak menyediakan potongan kode program atau contoh konfigurasi yang dapat disalin dan dimodifikasi. Dokumentasi ini berisi penjelasan persyaratan infrastruktur, matriks dukungan fitur, komponen CDN, dan Deployment Adapter API. Oleh karena itu, lima contoh kode tidak dapat dibuat dengan tetap memenuhi ketentuan bahwa seluruh kode harus berasal dari dokumentasi. Bagian ini tidak diisi dengan kode buatan sendiri.

### Code Snippet 1

Tidak tersedia. 

### Code Snippet 2

Tidak tersedia. 

### Code Snippet 3

Tidak tersedia.

### Code Snippet 4

Tidak tersedia.

### Code Snippet 5

Tidak tersedia. 

### Security and Privacy

Dokumentasi ini tidak membahas keamanan dan privasi secara khusus. Pembahasan lebih berfokus pada persyaratan infrastruktur, kompatibilitas platform, caching, streaming, dan proses deployment aplikasi Next.js.

## Technical Summary

* Next.js dapat dijalankan menggunakan satu proses `next start` dengan server Node.js.

* Dukungan streaming diperlukan untuk fitur Server Components dan Partial Prerendering agar konten dapat dikirimkan secara bertahap.

* Infrastruktur tambahan seperti CDN caching, edge compute, dan shared cache digunakan untuk meningkatkan performa serta konsistensi aplikasi multi-instance.

* Functional fidelity digunakan untuk memastikan seluruh fitur Next.js dapat berjalan dengan benar.

* Performance fidelity digunakan untuk menilai kemampuan platform dalam mencapai performa optimal.

* Setiap fitur Next.js memiliki kebutuhan infrastruktur yang berbeda.

* Deployment Adapter API memungkinkan platform menyesuaikan hasil build Next.js dengan infrastruktur masing-masing.

* `cacheHandler` mengatur server cache, sedangkan `cacheHandlers` mengatur backend caching untuk `'use cache'`.

* Verified adapter harus bersifat open source dan berhasil menjalankan compatibility test suite.

* Model rendering Next.js menempatkan batas antara konten statis dan dinamis pada tingkat komponen.

## Specifications

* Framework: Next.js.

* Runtime: Node.js.

* Server: Node.js Server.

* Perintah deployment: `next start`.

* Package tambahan: `sharp` untuk Image Optimization.

* Caching: `cacheHandler` dan `cacheHandlers`.

* Rendering: Server Components, ISR, PPR, dan Cache Components.

* Deployment API: Deployment Adapter API.

* Protokol streaming: Chunked Transfer Encoding dan HTTP/2 Streaming.

* Metode pengujian: Next.js Compatibility Test Suite.

* Infrastruktur tambahan: CDN caching, edge compute, shared cache, dan blob storage.

## Compatibility

### 1\. Kompatibilitas Runtime dan Server

* Next.js membutuhkan server Node.js untuk menjalankan aplikasi.

* Satu proses `next start` dapat menangani seluruh fitur Next.js.

* Streaming diperlukan untuk mendukung pengiriman konten secara bertahap.

* Graceful shutdown diperlukan untuk mendukung fitur `after()`.

### 2\. Kompatibilitas Fitur Next.js

* Server Components: Membutuhkan dukungan streaming.

* ISR: Dapat berjalan tanpa shared cache, tetapi shared cache direkomendasikan untuk penerapan multi-instance.

* Partial Prerendering: Membutuhkan streaming dan direkomendasikan menggunakan shared cache.

* Cache Components: Membutuhkan streaming dan direkomendasikan menggunakan shared cache.

* Proxy / Middleware: Dapat dijalankan pada edge maupun server asal.

* Server Actions: Membutuhkan streaming untuk respons permintaan POST.

* `after()`: Membutuhkan dukungan graceful shutdown.

### 3\. Kompatibilitas Penyedia CDN

* Cloudflare: Workers, KV, dan R2.

* Akamai: EdgeWorkers, EdgeKV, dan Object Storage.

* Amazon CloudFront: Lambda@Edge, KeyValueStore, dan S3.

* Fastly: Compute, KV Store, dan Object Storage.

* Azure: Functions, Managed Redis, dan Blob Storage.

* Google Cloud: Cloud Run, berbagai layanan KV, dan Cloud Storage.

Komponen tersebut merupakan infrastruktur dasar yang dapat digunakan untuk membangun integrasi dengan Next.js, bukan integrasi lengkap yang sudah tersedia.

### 4\. Kompatibilitas Deployment Adapter

* Adapter dapat dibuat menggunakan Deployment Adapter API yang tersedia secara publik.

* Adapter dijalankan pada saat proses build.

* Adapter menghasilkan keluaran khusus berdasarkan infrastruktur platform.

* Verified adapter harus menyediakan kode sumber terbuka dan menjalankan compatibility test suite.

* Adapter tertutup tetap dapat dibuat menggunakan API publik, tetapi tidak dapat memperoleh status verified adapter.

## Reference

Vercel. (2026, March 30). Deploying Next.js to different platforms. Next.js Documentation. [https://nextjs.org/docs/app/guides/deploying-to-platforms](https://nextjs.org/docs/app/guides/deploying-to-platforms?utm_source=chatgpt.com)
