---
date: 2026-12-28T09:00:00+07:00
title: "Configuration"
group: "Next.js"
sorts: 9
terms: "programing"
owner: "Hairunisa Aulia Daulay"
description: "Pengaturan aplikasi lewat next.config.js"
---

## General
Konfigurasi Next.js ditulis di file `next.config.js` (atau `.ts`, `.mjs`) pada folder utama proyek untuk mengubah perilaku aplikasi.

## Attribute
- `images.remotePatterns`: domain gambar luar yang diizinkan.
- `redirects`: pengalihan URL. `headers`: header HTTP.
- `output`: misalnya `standalone` untuk Docker.
- `cacheComponents`: mengaktifkan Cache Components.

## Example

###  code snipet 1

Konfigurasi dasar:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
}
module.exports = nextConfig
```

###  code snipet 2

Mengizinkan gambar dari domain luar:

```js
module.exports = {
  images: {
    remotePatterns: [{ protocol: 'https', hostname: 'images.contoh.com' }],
  },
}
```

###  code snipet 3

Pengalihan URL:

```js
module.exports = {
  async redirects() {
    return [{ source: '/lama', destination: '/baru', permanent: true }]
  },
}
```

###  code snipet 4

Header keamanan:

```js
module.exports = {
  async headers() {
    return [{
      source: '/:path*',
      headers: [{ key: 'X-Frame-Options', value: 'DENY' }],
    }]
  },
}
```

###  code snipet 5

Build mandiri untuk Docker:

```js
module.exports = { output: 'standalone' }
```

## Security and Privacy

- Jangan menaruh kata sandi atau API key di file konfigurasi; pakai environment variable.
- Variabel berawalan `NEXT_PUBLIC_` akan terlihat di browser.

## Technical Summary
Setelah mengubah konfigurasi, jalankan ulang server.

## Spesifications

Format: JavaScript atau TypeScript.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| TypeScript | `next.config.ts` |
| ES Modules | `next.config.mjs` |
| Docker | `output: standalone` |
| Turbopack | Opsi `turbopack` |

## Reference

- Vercel. (n.d.). *Configuration*. Next.js. https://nextjs.org/docs/app/api-reference/config
