---
 
date: 2026-12-28
title: "OpenTelemetry"
group: "Paket 6"
sorts: 7
terms: "programing"
owner: "Safira Shafa Kamalia"
description: "Panduan integrasi OpenTelemetry di Next.js menggunakan @vercel/otel atau inisialisasi NodeSDK manual, pembuatan custom span, serta daftar span bawaan."
 
---
 
## General
 
OpenTelemetry memudahkan kita mengumpulkan data trace, metrik, dan log secara platform-agnostic di Next.js. Keuntungannya, kita bisa berganti provider observability kapan saja tanpa perlu merombak codebase aplikasi.
 
Solusi paling praktis adalah menggunakan `@vercel/otel` di file `instrumentation.ts` (bisa ditaruh di root atau folder `src/`, sejajar dengan folder `app` atau `pages`). Jika butuh kendali konfigurasi lebih detail di environment Node.js, `NodeSDK` bisa diinisialisasi secara manual di `instrumentation.node.ts` dengan dynamic import bersyarat saat `process.env.NEXT_RUNTIME === 'nodejs'`. Untuk keperluan testing lokal, pasang collector yang kompatibel dan tambahkan env `NEXT_OTEL_VERBOSE=1` bila ingin menampilkan rincian span lebih detail.
 
## Attribute
 
* **Dukungan runtime:** Paket `@vercel/otel` mendukung runtime Node.js dan Edge; sedangkan setup `NodeSDK` manual hanya untuk Node.js.
* **Konfigurasi utama:** Fungsi `register()` pada `instrumentation.ts`, serta env variable `NEXT_OTEL_VERBOSE=1` dan `NEXT_OTEL_FETCH_DISABLED=1`.
* **Catatan penting:** Buat custom span langsung di dalam blok kode handler request, bukan di top-level file atau di dalam `register()`, agar span tetap terhubung dengan trace utama.
 
## Example
 
 
## Security and Privacy
 
Hindari menyertakan kredensial, token otentikasi, secret header, atau data sensitif (PII) ke dalam atribut span maupun pesan log yang dikirim ke collector eksternal.
 
## Technical Summary
 
Next.js sudah menyediakan serangkaian span bawaan (seperti `BaseServer.handleRequest`, `AppRender.getBodyResult`, `AppRender.fetch`, `ResolveMetadata.generateMetadata`, dan `Middleware.execute`). Seluruh trace ini bisa kita kustomisasi dan perluas dengan mudah memakai `@vercel/otel`, `NodeSDK`, maupun library `@opentelemetry/api`.
 
## Specifications
 
* File: `instrumentation.ts` dan `instrumentation.node.ts`.
* Paket library: `@vercel/otel`, `@opentelemetry/api`, `@opentelemetry/sdk-node`, dan `@opentelemetry/exporter-trace-otlp-http`.
* Environment variable: `NEXT_RUNTIME`, `NEXT_OTEL_VERBOSE`, dan `NEXT_OTEL_FETCH_DISABLED`.
 
## Compatibility
 
| Komponen / Pendekatan | Runtime / Cakupan | Catatan |
| --- | --- | --- |
| `@vercel/otel` | Node.js & Edge | Solusi praktis yang direkomendasikan untuk sebagian besar project |
| `NodeSDK` manual | Khusus Node.js | File setup wajib dipisah dan di-import secara kondisional |
| Default fetch span | App Router | Bisa dinonaktifkan lewat `NEXT_OTEL_FETCH_DISABLED=1` |
 
## Reference
 
Vercel. (2026, December 4). How to set up instrumentation with OpenTelemetry. Next.js Documentation. https://nextjs.org/docs/app/guides/open-telemetry
 
---
