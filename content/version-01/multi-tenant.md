---
 
date: 2026-12-28
title: "Multi-tenant"
group: "Paket 6"
sorts: 4
terms: "programing"
owner: "Safira Shafa Kamalia"
description: "Panduan arsitektur aplikasi multi-tenant di Next.js: routing domain/subdomain via proxy, strategi isolasi data tenant, dan implementasi referensi Vercel Platforms."
 
---
 
## General
 
Pola arsitektur multi-tenant memungkinkan satu codebase dan satu deployment Next.js melayani banyak tenant (klien, organisasi, atau website) secara fleksibel dengan branding, setting, serta data terisolasi untuk masing-masing pihak.
 
Pola rujukan resmi Vercel (seperti template `vercel/platforms`) menggunakan App Router dan layer proxy (`proxy.ts` di Next.js 16+, menggantikan `middleware.ts`). Layer ini membaca header `host`, membedakan domain utama dari subdomain maupun custom domain, lalu me-rewrite request ke dynamic route milik tenant terkait. Untuk urusan data, pemetaan tenant bisa di-cache di Redis/Edge dan setiap query wajib memfilter data berdasarkan tenant ID.
 
## Attribute
 
* **Target framework:** Next.js App Router (contoh resmi memakai Next.js 16 dengan `proxy.ts`, versi terdahulu menggunakan `middleware.ts`).
* **Pola routing:** Berbasis subdomain (`tenant.domain.com`), custom domain mandiri, atau berbasis path URL.
* **Catatan penting:** Untuk testing lokal bisa memanfaatkan `*.localhost:3000` (bawaan langsung jalan di Chrome/Firefox; browser lain mungkin butuh entri `/etc/hosts`). Sedangkan wildcard SSL di Vercel perlu setup DNS yang pas.
 
## Example
 
 
## Security and Privacy
 
Hindari mempercayai tenant identifier yang dikirim langsung dari client tanpa validasi session di server. Kalau ingin meneruskan context tenant lewat request header dari proxy (`NextResponse.next({ request: { headers } })`), selalu bersihkan atau override header `x-tenant-*` dari luar agar tidak bisa dimanipulasi.
 
## Technical Summary
 
Fondasi sistem multi-tenant di Next.js bertumpu pada routing dinamis via proxy (`proxy.ts`), strategi caching lookup domain yang cepat, serta disiplin pemisahan data tenant di database (baik lewat kolom `tenant_id`, skema terpisah, maupun database mandiri).
 
## Specifications
 
* File & rute utama: `proxy.ts`, `app/domains/[domain]/page.tsx` (atau pola alternatif `/s/[subdomain]`).
* Environment variable: `NEXT_PUBLIC_ROOT_DOMAIN` serta kredensial database/cache seperti Redis.
* Referensi repositori: `https://github.com/vercel/platforms`.
 
## Compatibility
 
| Aspek | Kompatibilitas / Catatan | Hal yang perlu diperiksa |
| --- | --- | --- |
| Konvensi proxy | Next.js 16+ (`proxy.ts`); <= 15 (`middleware.ts`) | Konfigurasi matcher perlu mengecualikan `/api`, `/_next/static`, `/_next/image`, dan `favicon.ico` |
| Subdomain & custom domain | Memerlukan wildcard DNS (`*.domain`) & verifikasi domain | Perhatikan penerbitan sertifikat SSL serta caching lookup agar latensi tetap rendah |
| Isolasi database | Shared DB + `tenant_id`, skema terpisah, atau database terpisah | Perhatikan connection pooling dan setup policy RLS jika menggunakan PostgreSQL |
 
## Reference
 
Vercel. (2025, April 15). How to build multi-tenant apps in Next.js. Next.js Documentation.
https://vercel.com/docs/platforms/examples/multi-tenant-template
 
---
