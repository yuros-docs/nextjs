---
 
date: 2026-12-28
title: "Optimizing the static shell"
group: "Paket 6"
sorts: 9
terms: "programing"
owner: "Safira Shafa Kamalia"
description: "Panduan optimasi static shell di Next.js dengan Cache Components: menjaga kerangka UI tetap statis, streaming data runtime via Suspense, reusable caching, dan testing instant()."
 
---
 
## General
 
Fitur Cache Components memungkinkan Next.js me-render kerangka statis (static shell)—seperti layout navigasi, header, dan kerangka loading terfokus—secara instan, sementara konten dinamis di-stream secara bertahap lewat boundary `<Suspense>`. Praktik terbaiknya adalah meletakkan pembacaan data sedekat mungkin dengan komponen yang memerlukan, meng-cache data yang sering dipakai ulang, serta menghindari satu fallback besar yang menutupi keseluruhan halaman.
 
Untuk navigasi di sisi client, fitur Partial Prefetching (`<Link prefetch={true}>`) dapat membantu menyiapkan konten URL ter-cache sebelum user mengklik tautan. Kita juga bisa memanfaatkan evaluasi di mode dev dan skill CLI `next-cache-components-optimizer` untuk memastikan UI tampil instan dan mulus.
 
## Attribute
 
* **Prasyarat:** Konfigurasi `cacheComponents: true` di `next.config.ts` (opsional: Partial Prefetching untuk prefetch per tautan).
* **Pola utama:** Menjaga UI statis tetap di shell, streaming kerjaan request-time, dan meng-cache proses yang reusable.
* **Catatan penting:** Redirect di layout tidak menggantikan validasi otorisasi pada query database atau Server Action. Interupsi otorisasi yang terjadi setelah proses streaming berjalan akan tetap menghasilkan status HTTP 200.
 
## Example
 
 
## Security and Privacy
 
Pastikan pengecekan otorisasi tetap ditegakkan di layer data dan Server Action. Gunakan fallback kosong (`fallback={null}`) hanya untuk komponen non-visual seperti logic auth gate.
 
## Technical Summary
 
Penerapan static shell yang optimal memisahkan bagian UI statis dan ter-cache dari akses langsung `cookies()`, `headers()`, `params`, maupun `searchParams` menggunakan nested `<Suspense>`, inline `.then()`, atau `use()`, lalu diverifikasi kehandalannya lewat pengujian `instant()`.
 
## Specifications
 
* File & struktur: `app/[team]/settings/layout.tsx`, `app/[team]/settings/page.tsx`, `app/[team]/settings/plan-options.tsx`, serta `e2e/settings-navigation.test.ts`.
* API & direktif: `cacheComponents`, `<Suspense>`, `'use cache'`, `cacheLife()`, `use()`, `useSearchParams()`, `useParams()`, dan `instant()`.
* Skill CLI: `npx skills add vercel/next.js --skill next-cache-components-optimizer`.
 
## Compatibility
 
| Pola / Pendekatan | Kegunaan utama | Hal yang perlu diperhatikan |
| --- | --- | --- |
| Sibling `<Suspense>` | Area independen dengan ukuran yang terprediksi | Samakan struktur layout pembungkus dengan skeleton UI |
| Nested `<Suspense>` | Menampilkan grup komponen terkait secara bertahap | Mengatur urutan tampilan komponen, bukan membuat request data berurutan |
| `'use cache'` + `cacheLife` | Data lintas *request* yang stabil | Hubungkan dengan *on-demand revalidation* jika ada mutasi |
 
## Reference
 
Vercel. (2026, November 17). Optimizing the static shell. Next.js Documentation. https://nextjs.org/docs/app/guides/optimizing-the-static-shell
 
---
