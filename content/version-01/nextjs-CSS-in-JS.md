---
date: 2026-12-28T09:00:00+07:00
title: "CSS-in-JS"
group: "Next.js"
sorts: 11
terms: "programing"
owner: Syaqira Putri Hardianti
description: "Cara memakai pustaka CSS-in-JS di Next.js."
---

## General

Cara memakai pustaka CSS-in-JS di Next.js.

## Attribute

| Atribut | Nilai |
| --- | --- |
| Lokasi pakai (App Router) | Client Components |
| Hook kunci | `useServerInsertedHTML` |

Konfigurasi di `app` terdiri dari tiga bagian: **style registry** yang mengumpulkan aturan CSS, hook `useServerInsertedHTML` untuk menyisipkannya, dan Client Component pembungkus aplikasi. Ini mencegah *flash of unstyled content* (FOUC).

## Example

### code snipet 1

**Aktifkan compiler styled-components**

```js filename="next.config.js"
module.exports = {
  compiler: {
    styledComponents: true,
  },
}
```

### code snipet 2

**Registry styled-components**

```tsx filename="lib/registry.tsx"
'use client'

import React, { useState } from 'react'
import { useServerInsertedHTML } from 'next/navigation'
import { ServerStyleSheet, StyleSheetManager } from 'styled-components'

export default function StyledComponentsRegistry({
  children,
}: {
  children: React.ReactNode
}) {
  const [sheet] = useState(() => new ServerStyleSheet())

  useServerInsertedHTML(() => {
    const styles = sheet.getStyleElement()
    sheet.instance.clearTag()
    return <>{styles}</>
  })

  if (typeof window !== 'undefined') return <>{children}</>

  return (
    <StyleSheetManager sheet={sheet.instance}>{children}</StyleSheetManager>
  )
}
```

### code snipet 3

**Membungkus root layout**

```tsx filename="app/layout.tsx"
import StyledComponentsRegistry from '../lib/registry'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html>
      <body>
        <StyledComponentsRegistry>{children}</StyledComponentsRegistry>
      </body>
    </html>
  )
}
```

### code snipet 4

**Registry styled-jsx**

```tsx filename="app/registry.tsx"
'use client'

import React, { useState } from 'react'
import { useServerInsertedHTML } from 'next/navigation'
import { StyleRegistry, createStyleRegistry } from 'styled-jsx'

export default function StyledJsxRegistry({
  children,
}: {
  children: React.ReactNode
}) {
  const [registry] = useState(() => createStyleRegistry())

  useServerInsertedHTML(() => {
    const styles = registry.styles()
    registry.flush()
    return <>{styles}</>
  })

  return <StyleRegistry registry={registry}>{children}</StyleRegistry>
}
```

### code snipet 5

**Komponen styled-jsx (Pages Router)**

```jsx filename="components/hello-world.jsx"
export default function HelloWorld() {
  return (
    <div>
      Halo dunia
      <p>scoped!</p>
      <style jsx>{`
        p {
          color: blue;
        }
      `}</style>
    </div>
  )
}
```

## Security and Privacy

- Halaman sumber tidak membahas keamanan. Terkait: panduan CSP menyarankan pustaka CSS-in-JS yang mendukung nonce untuk style inline.

## Technical Summary

- Pustaka harus mendukung React terbaru (concurrent rendering) agar cocok dengan Server Components dan Streaming.
- Registry di puncak pohon komponen mencegah style dibuat ulang dan ikut terkirim di payload Server Component.

## Spesifications

- `styled-jsx` minimal v5.1.0 untuk Client Components; `styled-components` 6 atau lebih baru.

## Compability

| Pustaka | Status di `app` |
| --- | --- |
| ant-design, chakra-ui, Fluent UI, kuma-ui, MUI (material, joy), pandacss, styled-jsx, styled-components, stylex, tamagui, tss-react, vanilla-extract | Didukung (Client Components) |
| emotion | Sedang dikerjakan |

## Reference

- Vercel. (n.d.). *How to use CSS-in-JS libraries*. Next.js. Diakses 27 Desember 2026, dari https://nextjs.org/docs/app/guides/css-in-js
