---
date: 2026-12-28T09:00:00+07:00
title: "Third Party Libraries"
group: "Next.js"
sorts: 1
terms: "programing"
owner: "Hairunisa Aulia Daulay"
description: "Cara memakai library pihak ketiga secara efisien di Next.js"
---

## General
Library pihak ketiga adalah kode buatan pihak lain yang dipasang ke aplikasi, misalnya Google Analytics, Google Tag Manager, Google Maps, atau YouTube. Next.js menyediakan paket `@next/third-parties` berisi komponen siap pakai agar library tersebut tidak terlalu memperlambat halaman.

Instalasi: `npm install @next/third-parties@latest next@latest`

## Attribute
- `GoogleTagManager` (`gtmId`): memasang Google Tag Manager.
- `GoogleAnalytics` (`gaId`): memasang Google Analytics 4.
- `sendGTMEvent` / `sendGAEvent`: mengirim event, misalnya klik tombol.
- `GoogleMapsEmbed` (`apiKey`, `mode`, `q`): menampilkan peta.
- `YouTubeEmbed` (`videoid`): menampilkan video YouTube yang ringan.

## Example

###  code snipet 1

Google Analytics untuk semua halaman (`app/layout.js`):

```jsx
import { GoogleAnalytics } from '@next/third-parties/google'

export default function RootLayout({ children }) {
  return (
    <html lang="id">
      <body>{children}</body>
      <GoogleAnalytics gaId="G-XXXXXXX" />
    </html>
  )
}
```

###  code snipet 2

Mengirim event saat tombol diklik:

```jsx
'use client'
import { sendGAEvent } from '@next/third-parties/google'

export default function TombolBeli() {
  return (
    <button onClick={() => sendGAEvent('event', 'beli_diklik', { value: 'buku' })}>
      Beli
    </button>
  )
}
```

###  code snipet 3

Google Tag Manager:

```jsx
import { GoogleTagManager } from '@next/third-parties/google'

export default function Page() {
  return <GoogleTagManager gtmId="GTM-XXXX" />
}
```

###  code snipet 4

Peta Google:

```jsx
import { GoogleMapsEmbed } from '@next/third-parties/google'

export default function Lokasi() {
  return (
    <GoogleMapsEmbed
      apiKey={process.env.NEXT_PUBLIC_MAPS_KEY}
      height={300}
      width="100%"
      mode="place"
      q="Monumen+Nasional,Jakarta"
    />
  )
}
```

###  code snipet 5

Video YouTube:

```jsx
import { YouTubeEmbed } from '@next/third-parties/google'

export default function Video() {
  return <YouTubeEmbed videoid="ogfYd705cRs" height={400} />
}
```

## Security and Privacy

- Skrip pihak ketiga bisa mengumpulkan data pengunjung, jadi beri tahu pengguna dan minta persetujuan bila diperlukan.
- Batasi API key Google Maps berdasarkan domain.
- Pasang hanya library dari sumber tepercaya.

## Technical Summary
Komponen memuat skrip secara optimal (umumnya setelah hydration) sehingga tampilan utama tidak terhambat.

## Spesifications

Paket `@next/third-parties`, dipakai bersama React dan Next.js.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| App Router | Didukung |
| Pages Router | Didukung |
| TypeScript | Didukung |
| Layanan Google | GA4, GTM, Maps, YouTube |

## Reference

- Vercel. (2026, June 1). *How to optimize third-party libraries*. Next.js. https://nextjs.org/docs/app/guides/third-party-libraries
