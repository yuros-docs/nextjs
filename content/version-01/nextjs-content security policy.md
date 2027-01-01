---
date: 2026-12-28T09:00:00+07:00
title: "Content Security Policy"
group: "Next.js"
sorts: 10
terms: "programming"
owner: Syaqira Putri Hardianti
description: "CSP melindungi aplikasi dari cross-site scripting (XSS), clickjacking, dan serangan injeksi kode dengan menentukan sumber konten yang diizinkan."
---

## General

CSP melindungi aplikasi dari *cross-site scripting* (XSS), *clickjacking*, dan serangan injeksi kode dengan menentukan sumber konten yang diizinkan.

## Attribute

| Atribut | Nilai |
| --- | --- |
| Header | `Content-Security-Policy` |
| Pendekatan | Nonce (Proxy), tanpa nonce (`next.config.js`), SRI (eksperimental) |

*Nonce* adalah string acak sekali pakai yang harus unik dan tidak bisa ditebak pada setiap request.

## Example

### code snippet 1

**Nonce dengan Proxy**

```ts filename="proxy.ts"
import { NextRequest, NextResponse } from 'next/server'

export function proxy(request: NextRequest) {
  const nonce = Buffer.from(crypto.randomUUID()).toString('base64')
  const isDev = process.env.NODE_ENV === 'development'
  const csp = `
    default-src 'self';
    script-src 'self' 'nonce-${nonce}' 'strict-dynamic'${isDev ? " 'unsafe-eval'" : ''};
    style-src 'self' 'nonce-${nonce}';
    img-src 'self' blob: data:;
    font-src 'self';
    object-src 'none';
    base-uri 'self';
    form-action 'self';
    frame-ancestors 'none';
    upgrade-insecure-requests;
  `.replace(/\s{2,}/g, ' ').trim()

  const requestHeaders = new Headers(request.headers)
  requestHeaders.set('x-nonce', nonce)
  requestHeaders.set('Content-Security-Policy', csp)

  const response = NextResponse.next({ request: { headers: requestHeaders } })
  response.headers.set('Content-Security-Policy', csp)
  return response
}
```

### code snippet 2

**Memaksa dynamic rendering**

```tsx filename="app/page.tsx"
import { connection } from 'next/server'

export default async function Page() {
  await connection() // tunggu request masuk
  return <h1>Halaman dinamis</h1>
}
```

### code snippet 3

**Membaca nonce**

```tsx filename="app/analytics/page.tsx"
import { headers } from 'next/headers'
import Script from 'next/script'

export default async function Page() {
  const nonce = (await headers()).get('x-nonce')

  return (
    <Script
      src="https://www.googletagmanager.com/gtag/js"
      strategy="afterInteractive"
      nonce={nonce}
    />
  )
}
```

### code snippet 4

**Tanpa nonce**

```js filename="next.config.js"
const isDev = process.env.NODE_ENV === 'development'

const csp = `
    default-src 'self';
    script-src 'self' 'unsafe-inline'${isDev ? " 'unsafe-eval'" : ''};
    style-src 'self' 'unsafe-inline';
    object-src 'none';
    frame-ancestors 'none';
`

module.exports = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          { key: 'Content-Security-Policy', value: csp.replace(/\n/g, '') },
        ],
      },
    ]
  },
}
```

### code snippet 5

**Subresource Integrity (eksperimental)**

```js filename="next.config.sri.js"
/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    sri: { algorithm: 'sha256' }, // atau 'sha384' / 'sha512'
  },
}

module.exports = nextConfig
```

## Security and Privacy

- `'unsafe-inline'` lebih longgar; pakai nonce bila kebijakan ketat diwajibkan.
- `'unsafe-eval'` hanya untuk development.
- Tambahkan domain pihak ketiga secara eksplisit.

## Technical Summary

- Nonce mewajibkan **dynamic rendering**: optimasi statis dan ISR nonaktif, CDN tidak bisa meng-cache secara bawaan, beban server naik.
- PPR tidak kompatibel dengan CSP berbasis nonce.
- Next.js otomatis menempelkan nonce ke skrip framework dan bundle halaman.
- Abaikan prefetch dan aset statis pada `matcher`.

## Spesifications

- WebAssembly memerlukan `'wasm-unsafe-eval'`.
- SRI menambahkan atribut `integrity` berbasis hash saat build.

## Compatibility

| Versi / fitur | Catatan |
| --- | --- |
| v13.4.20+ | Disarankan untuk penanganan nonce |
| v14.0.0 | SRI eksperimental |
| v16.2.0 | SRI untuk Turbopack |
| SRI | Hanya App Router |

## Reference

- Vercel. (n.d.). *How to set a Content Security Policy (CSP) for your Next.js application*. Next.js. Diakses 27 Desember 2026, dari https://nextjs.org/docs/app/guides/content-security-policy
