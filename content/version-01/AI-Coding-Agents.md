
---
date: 2026-12-24T09:00:00+07:00
title: AI Coding Agents
group: Next.js
sorts: 9
terms: "programing"
owner: Nabila AUlia 
description: Dokumentasi sesuai versi, instruksi agen, pembaruan, visibilitas runtime, panduan kesalahan, Skills, dan inspeksi komponen React
---

## General

Agen pengkodean AI terkadang menggunakan informasi dari data pelatihan yang versinya lebih lama dibandingkan Next.js yang sedang digunakan dalam proyek. Hal ini dapat menyebabkan agen menggunakan API atau pola kode yang sudah tidak sesuai. Untuk mengatasi masalah tersebut, Next.js menyediakan berbagai fitur agar agen dapat mengakses dokumentasi sesuai versi framework sekaligus memeriksa hasil pekerjaannya.

Dukungan tersebut dimulai dari dokumentasi yang tersedia di dalam proyek dan instruksi melalui file AGENTS.md. Next.js juga menyediakan dokumentasi dalam format Markdown melalui jaringan, fitur peningkatan versi dengan bantuan agen, serta umpan balik otomatis untuk mencatat kemungkinan masalah pada framework.

Dalam proses pengembangan, agen dapat melihat pesan kesalahan dan peringatan browser melalui terminal, memeriksa informasi server, serta menggunakan Next.js MCP Server untuk melihat rute dan masalah kompilasi. Ketika terjadi kesalahan tertentu, Next.js juga menyediakan pilihan perbaikan melalui developer overlay dan terminal.

Untuk pekerjaan yang membutuhkan beberapa tahapan, Next.js menyediakan Skills seperti next-dev-loop, next-performance, dan Skills untuk migrasi serta optimasi Cache Components dan Partial Prefetching. Selain itu, agent-browser dapat digunakan untuk memeriksa pohon komponen React, batas Suspense, dan komponen yang dirender setelah interaksi pengguna.

## Attributes

| Komponen/Properti                    | Fungsi                                                                                                                           |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| `node_modules/next/dist/docs/`       | Direktori penyimpanan dokumentasi Next.js sesuai versi framework yang digunakan dalam proyek.                                    |
| `llms.txt`                           | Indeks dokumentasi yang dapat digunakan agen untuk mencari topik, judul, atau nama file.                                         |
| `llms-full.txt`                      | File yang berisi dokumentasi lengkap mengikuti konvensi llms.txt.                                                                |
| `AGENTS.md`                          | File instruksi yang membantu agen menemukan dan menggunakan dokumentasi yang tersedia di dalam proyek.                           |
| `create-next-app`                    | Perintah pembuatan proyek yang secara otomatis membuat file instruksi agen.                                                      |
| `next dev`                           | Perintah untuk menjalankan server pengembangan dan membuat atau memperbarui instruksi agen pada versi yang mendukungnya.         |
| `agentRules`                         | Opsi untuk mengatur atau menonaktifkan instruksi dokumentasi yang dikelola secara otomatis.                                      |
| `agents-md`                          | Codemod untuk mengunduh dokumentasi sesuai versi Next.js pada versi lama yang belum menyediakan dokumentasi bawaan.              |
| `Accept: text/markdown`              | Header permintaan untuk memperoleh halaman dokumentasi Next.js dalam format Markdown.                                            |
| `experimental.agentFeedback`         | Opsi eksperimental untuk mengaktifkan fitur umpan balik otomatis dari agen.                                                      |
| `experimental.agentUpgrade`          | Opsi eksperimental untuk mengatur pengingat peningkatan versi selama proses pengembangan.                                        |
| `next upgrade --agent`               | Perintah untuk menjalankan proses peningkatan Next.js dengan bantuan agen pengkodean.                                            |
| `logging.browserToTerminal`          | Konfigurasi untuk meneruskan pesan kesalahan dan peringatan dari konsol browser ke terminal.                                     |
| `.next/dev/lock`                     | File yang menyimpan informasi PID, port, dan URL server pengembangan.                                                            |
| `/_next/mcp`                         | Jalur Next.js MCP Server untuk menampilkan informasi rute, log server, dan masalah kompilasi.                                    |
| `get_compilation_issues`             | Alat untuk memperoleh informasi masalah kompilasi dari server pengembangan.                                                      |
| `compile_route`                      | Alat untuk memeriksa proses kompilasi suatu rute.                                                                                |
| `next-dev-loop`                      | Skill untuk membantu agen memeriksa, mengubah, dan memverifikasi aplikasi melalui server pengembangan dan browser.               |
| `agent-browser`                      | CLI untuk melihat informasi DOM, konsol, jaringan, Web Vitals, dan komponen React dalam bentuk teks terstruktur.                 |
| `instant()`                          | Fungsi pengujian menggunakan Playwright untuk memeriksa UI yang sudah diprafetch sebelum tautan diklik.                          |
| `Copy prompt`                        | Tombol pada developer overlay untuk menyalin pilihan perbaikan kesalahan menjadi prompt.                                         |
| `next build --debug-prerender`       | Perintah untuk mengaktifkan peta sumber server dan melanjutkan pemeriksaan pada rute lainnya ketika terjadi kegagalan prerender. |
| `next-performance`                   | Skill untuk menganalisis penyebab penurunan performa aplikasi Next.js.                                                           |
| `Request Insights`                   | Fitur yang digunakan oleh `next-performance` untuk memeriksa latensi server.                                                     |
| `next-bundle-optimizer`              | Skill untuk menganalisis ukuran bundel sisi klien menggunakan analisis bundel Turbopack.                                         |
| `next-cache-components-adoption`     | Skill untuk membantu migrasi aplikasi ke Cache Components.                                                                       |
| `next-cache-components-optimizer`    | Skill untuk memperluas bagian statis pada rute agar UI yang dibutuhkan tersedia sejak awal pemuatan.                             |
| `next-partial-prefetching-adoption`  | Skill untuk membantu migrasi aplikasi ke sistem Partial Prefetching.                                                             |
| `next-partial-prefetching-optimizer` | Skill untuk mengoptimalkan navigasi agar UI yang dibutuhkan tersedia sebelum pengguna mengeklik tautan.                          |
| `--enable react-devtools`            | Opsi untuk mengaktifkan inspeksi React ketika membuka halaman melalui `agent-browser`.                                           |
| `react tree --json`                  | Perintah untuk menampilkan pohon komponen React dalam format JSON.                                                               |
| `react inspect`                      | Perintah untuk memeriksa props, hook, state, dan lokasi sumber kode suatu komponen.                                              |
| `react suspense --json`              | Perintah untuk menampilkan daftar batas Suspense pada halaman.                                                                   |
| `--only-dynamic`                     | Opsi untuk menyembunyikan entri Suspense yang bersifat statis.                                                                   |
| `react renders start`                | Perintah untuk memulai perekaman proses render komponen setelah interaksi.                                                       |
| `react renders stop --json`          | Perintah untuk menghentikan perekaman dan menampilkan hasilnya dalam format JSON.                                                |

## Example

###  code snipet 1 (Membuka halaman dengan inspeksi React)

export AGENT_BROWSER_SESSION=library-inspection
agent-browser --enable react-devtools open http://localhost:3000

Perintah tersebut digunakan untuk membuka aplikasi perpustakaan digital pada server pengembangan dengan mengaktifkan fitur inspeksi React. Nama sesi browser disesuaikan menjadi library-inspection.

Jika agen menggunakan next-dev-loop, sesi browser yang sudah dibuka oleh Skill tersebut dapat digunakan kembali.

###  code snipet 2 (Memasang Skill next-partial-prefetching-adoption)

npx skills add vercel/next.js --skill next-partial-prefetching-adoption

###  code snipet 3 (Memasang Skill next-cache-components-optimizer)

npx skills add vercel/next.js --skill next-cache-components-optimizer

###  code snipet 4 (Memasang Skill next-cache-components-adoption)

npx skills add vercel/next.js --skill next-cache-components-adoption

###  code snipet 5 (Memasang Skill next-bundle-optimizer)

npx skills add vercel/next.js --skill next-bundle-optimizer

## Security and Privacy

Next.js menyediakan fitur umpan balik otomatis yang berusaha melindungi informasi sebelum laporan ditampilkan kepada pengguna. Sebelum formulir peninjauan dibuka, agen akan menyamarkan detail pelanggan dan proyek dengan deskripsi umum. Kode sumber, log, jalur file, URL, informasi rahasia, dan data pribadi juga akan dihilangkan dari laporan.

Pengguna tetap perlu memeriksa draf laporan dan menghapus informasi yang tidak ingin dibagikan. Laporan tidak akan dikirim sebelum pengguna menekan tombol Kirim Umpan Balik.

Fitur umpan balik otomatis ini masih bersifat eksperimental dan secara default belum diaktifkan. Penggunaannya memerlukan Telemetri Next.js yang aktif dan tidak berjalan di lingkungan CI.

## Technical Summary

Next.js menyediakan berbagai fitur untuk membantu agen pengkodean AI menggunakan informasi yang sesuai dengan versi framework dan memeriksa hasil pekerjaannya.

Dokumentasi yang tersedia di dalam proyek membantu agen menemukan API dan pola kode sesuai versi Next.js. File AGENTS.md memberikan instruksi agar agen menggunakan dokumentasi tersebut. Untuk versi lama yang belum menyediakan dokumentasi bawaan, tersedia codemod agents-md sebagai alternatif. Dokumentasi juga dapat diakses melalui jaringan dalam format Markdown.

Dalam proses pengembangan, Next.js menyediakan peningkatan versi dengan bantuan agen, umpan balik otomatis, dan visibilitas runtime. Next.js MCP Server membantu agen memeriksa rute, log server, dan masalah kompilasi. Sementara itu, developer overlay dan terminal menyediakan pesan kesalahan beserta pilihan perbaikannya.

Untuk pekerjaan yang membutuhkan beberapa tahapan, tersedia Skills seperti next-dev-loop, next-performance, next-bundle-optimizer, serta Skills untuk migrasi dan optimasi Cache Components maupun Partial Prefetching.

Selain itu, agent-browser memungkinkan agen memeriksa susunan komponen React, batas Suspense, serta perubahan render setelah interaksi. Dengan dukungan tersebut, agen dapat melakukan perubahan sekaligus memeriksa hasilnya melalui kondisi aplikasi yang sedang berjalan.


## Spesifications

| Aspek                         | Spesifikasi                                                                                                                                                                                                       |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Fitur utama                   | Dukungan Next.js terhadap agen pengkodean AI.                                                                                                                                                                     |
| Dokumentasi bawaan            | Tersedia mulai Next.js 16.2.                                                                                                                                                                                      |
| Lokasi dokumentasi            | `node_modules/next/dist/docs/`.                                                                                                                                                                                   |
| Indeks dokumentasi            | Menggunakan `llms.txt` dan `llms-full.txt`.                                                                                                                                                                       |
| Instruksi agen                | Menggunakan file `AGENTS.md`.                                                                                                                                                                                     |
| Pembuatan instruksi otomatis  | `create-next-app` membuat instruksi saat proyek baru dibuat. `next dev` membuat atau memperbaruinya pada versi yang mendukung fitur tersebut.                                                                     |
| Pengaturan instruksi          | Menggunakan opsi `agentRules`.                                                                                                                                                                                    |
| Dokumentasi melalui jaringan  | Mendukung format Markdown melalui URL halaman dan header `Accept: text/markdown`.                                                                                                                                 |
| Umpan balik otomatis          | Menggunakan opsi `experimental.agentFeedback`.                                                                                                                                                                    |
| Persyaratan umpan balik       | Telemetri Next.js harus aktif dan fitur tidak berjalan di lingkungan CI.                                                                                                                                          |
| Peningkatan berbantuan agen   | Menggunakan perintah `next upgrade --agent`.                                                                                                                                                                      |
| Pengingat peningkatan         | Diatur melalui `experimental.agentUpgrade`.                                                                                                                                                                       |
| Visibilitas browser           | Menggunakan konfigurasi `logging.browserToTerminal`.                                                                                                                                                              |
| Informasi server pengembangan | Disimpan dalam file `.next/dev/lock`.                                                                                                                                                                             |
| Pemeriksaan framework         | Menggunakan Next.js MCP Server pada `/_next/mcp`.                                                                                                                                                                 |
| Pemeriksaan kompilasi         | Menggunakan `get_compilation_issues` dan `compile_route`.                                                                                                                                                         |
| Pemeriksaan browser           | Menggunakan Skill `next-dev-loop` dan CLI `agent-browser`.                                                                                                                                                        |
| Panduan kesalahan             | Tersedia melalui developer overlay, terminal, dan halaman `/docs/messages`.                                                                                                                                       |
| Pemeriksaan prerender         | Menggunakan perintah `next build --debug-prerender`.                                                                                                                                                              |
| Skills                        | `next-dev-loop`, `next-performance`, `next-bundle-optimizer`, `next-cache-components-adoption`, `next-cache-components-optimizer`, `next-partial-prefetching-adoption`, dan `next-partial-prefetching-optimizer`. |
| Inspeksi React                | Mendukung pemeriksaan pohon komponen, props, hook, state, batas Suspense, dan hasil render.                                                                                                                       |
| Riwayat versi                 | Pada versi 16.4.0, Skill `next-bundle-optimizer` ditambahkan.                                                                                                                                                     |

## Compability

Dukungan dokumentasi dan instruksi agen berbeda berdasarkan versi Next.js yang digunakan.

- ** Next.js 16.5 dan versi setelahnya: ** next dev secara otomatis membuat dan memperbarui instruksi dokumentasi melalui AGENTS.md. Fitur ini dapat dinonaktifkan dengan mengatur agentRules: false.
- ** Next.js 16.3 dan 16.4: ** Sudah menyediakan dokumentasi di dalam proyek serta mendukung instruksi dokumentasi yang dikelola.
- ** Next.js 16.2: ** Sudah menyertakan dokumentasi di dalam proyek, tetapi belum membuat instruksi agen secara otomatis.
- ** Next.js 16.1 dan versi sebelumnya: ** Belum menyediakan dokumentasi bawaan di dalam proyek. Sebagai alternatif, dapat menggunakan codemod agents-md.

Beberapa fitur lainnya juga memiliki persyaratan tersendiri. Umpan balik otomatis memerlukan Telemetri Next.js yang aktif dan tidak berjalan di lingkungan CI. Pemeriksaan melalui agent-browser menggunakan browser dengan inspeksi React yang telah diaktifkan. Sementara itu, pemeriksaan UI yang sudah diprafetch menggunakan Navigation Inspector atau pengujian instant() dengan Playwright ketika Cache Components diaktifkan.

## Reference

Vercel. (2025, May 2). Getting started. Next.js. https://nextjs.org/docs/app/getting-started
