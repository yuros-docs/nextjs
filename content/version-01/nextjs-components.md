---
date: 2026-12-28T09:00:00+07:00
title: "Components"
group: "Next.js"
sorts: 6
terms: "programing"
owner: "Hairunisa Aulia Daulay"
description: "Komponen bawaan Next.js"
---

## General
Next.js menyediakan komponen bawaan untuk kebutuhan umum: gambar, tautan, form, skrip, dan font (lewat modul `next/font`).

## Attribute
- `<Image>`: `src`, `alt`, `width`, `height`, `preload`.
- `<Link>`: `href`, `prefetch`, `replace`.
- `<Form>`: `action`.
- `<Script>`: `src`, `strategy`.
- Font: `subsets`, `weight`.

## Example

###  code snipet 1

Gambar teroptimasi:

```jsx
import Image from 'next/image'

export default function Page() {
  return <Image src="/logo.png" alt="Logo" width={200} height={200} />
}
```

###  code snipet 2

Tautan antarhalaman:

```jsx
import Link from 'next/link'

export default function Menu() {
  return <Link href="/tentang">Tentang Kami</Link>
}
```

###  code snipet 3

Form pencarian:

```jsx
import Form from 'next/form'

export default function Cari() {
  return (
    <Form action="/cari">
      <input name="q" />
      <button>Cari</button>
    </Form>
  )
}
```

###  code snipet 4

Skrip eksternal:

```jsx
import Script from 'next/script'

export default function Page() {
  return <Script src="https://contoh.com/widget.js" strategy="lazyOnload" />
}
```

###  code snipet 5

Font Google:

```jsx
import { Inter } from 'next/font/google'
const inter = Inter({ subsets: ['latin'] })

export default function RootLayout({ children }) {
  return (
    <html lang="id" className={inter.className}>
      <body>{children}</body>
    </html>
  )
}
```

## Security and Privacy

- Batasi domain gambar luar dengan `images.remotePatterns`.
- Muat skrip hanya dari sumber tepercaya.
- `next/font` menyimpan font di server sendiri, sehingga browser tidak meminta ke Google.

## Technical Summary
Komponen ini membantu performa: ukuran gambar otomatis, prefetch halaman, dan pengaturan waktu muat skrip.

## Spesifications

Diimpor dari `next/image`, `next/link`, `next/form`, `next/script`, dan `next/font`.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| React | Didukung |
| App Router | Didukung |
| Pages Router | Sebagian besar didukung |
| Tailwind CSS | Lewat `className` |

## Reference

- Vercel. (n.d.). *Components*. Next.js. https://nextjs.org/docs/app/api-reference/components
