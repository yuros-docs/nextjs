---
 
date: 2026-12-28
title: "Optimizing package bundling"
group: "Paket 6"
sorts: 10
terms: "programing"
owner: "Safira Shafa Kamalia"
description: "Panduan analisis dan optimasi bundling di Next.js: Turbopack Bundle Analyzer, @next/bundle-analyzer, optimizePackageImports, Server Components, dan serverExternalPackages."
 
---
 
## General
 
Optimasi bundling sangat penting untuk memangkas ukuran file JavaScript dan CSS agar first load aplikasi lebih ringan, cold start server lebih cepat, dan skor Core Web Vitals tetap optimal. Untuk menganalisisnya, Next.js menyediakan Bundle Analyzer bawaan Turbopack (`npx next analyze` mulai v16.1+, didukung flag `--output` dan `next analyze export` di v16.4), serta plugin `@next/bundle-analyzer` untuk project berbasis Webpack.
Begitu modul atau library berukuran besar ditemukan, kita bisa mengoptimalkannya dengan membatasi import via `experimental.optimizePackageImports`, memindahkan proses berat (seperti syntax highlighting atau parser data) ke Server Component, atau mengecualikan package tertentu dari build server menggunakan `serverExternalPackages`.
 
## Attribute
 
* **Bundler & tools analisis:** Turbopack (`next analyze`, `next analyze export`) serta Webpack (`@next/bundle-analyzer`).
* **Opsi konfigurasi utama:** `experimental.optimizePackageImports` dan `serverExternalPackages`.
* **Skill pendukung:** `next-bundle-optimizer` (`npx skills add vercel/next.js --skill next-bundle-optimizer`).
 
## Example
 
1. Konfigurasi `@next/bundle-analyzer` untuk Webpack (`next.config.js`):
 
```js
/** @type {import('next').NextConfig} */
const nextConfig = {}
 
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
})
 
module.exports = withBundleAnalyzer(nextConfig)
```
 
2. Mengoptimalkan import paket besar (`next.config.js`):
 
```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
	optimizePackageImports: ['icon-library'],
  },
}
 
module.exports = nextConfig
```
 
3. Memindahkan syntax highlighting ke Server Component (`app/blog/[slug]/page.tsx`):
 
```tsx
import { codeToHtml } from 'shiki'
 
export default async function Page() {
  const code = `export function hello() { console.log("hi") }`
  const highlightedHtml = await codeToHtml(code, {
	lang: 'tsx',
	theme: 'github-dark',
  })
 
  return (
	<article>
  	<h1>Blog Post Title</h1>
  	<pre>
    	<code dangerouslySetInnerHTML={{ __html: highlightedHtml }} />
  	</pre>
	</article>
  )
}
```
 
4. Mengecualikan paket dari bundling server (`next.config.js`):
 
```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  serverExternalPackages: ['package-name'],
}
 
module.exports = nextConfig
```
 
## Security and Privacy
 
Pastikan file output analisis bundle (seperti `bundle-graph.jsonl` atau folder `.next/diagnostics/analyze`) tidak menyertakan nama modul internal rahasia atau detail repositori privat saat dibagikan ke pihak luar.
 
## Technical Summary
 
Audit ukuran bundle di Next.js dapat dipantau langsung lewat Turbopack Analyzer maupun plugin `@next/bundle-analyzer`, kemudian dipangkas secara efektif memakai `optimizePackageImports`, pemindahan beban komputasi ke Server Component, serta isolasi dependensi via `serverExternalPackages`.
 
## Specifications
 
* Perintah CLI: `npx next analyze`, `npx next analyze --output`, serta `npx next analyze export`.
* Konfigurasi: `next.config.js` (`experimental.optimizePackageImports` dan `serverExternalPackages`).
* Paket library: `@next/bundle-analyzer` dan `shiki`.
 
## Compatibility
 
| Alat / Opsi | Bundler / Versi | Catatan |
| --- | --- | --- |
| `next analyze` | Turbopack (Next.js 16.1+) | Flag `--snapshot` & `export` tersedia mulai versi 16.4.0 |
| `@next/bundle-analyzer` | Webpack | Diaktifkan kondisional lewat env variable `ANALYZE=true` |
| `optimizePackageImports` | Next.js | Beberapa library populer sudah dioptimasi secara otomatis |
 
## Reference
 
Vercel. (2026, October 7). Optimizing package bundling. Next.js Documentation. https://nextjs.org/docs/app/guides/package-bundling

---