---
date: 2026-12-28T09:00:00+07:00
title: "Videos"
group: "Next.js"
sorts: 3
terms: "programing"
owner: "Hairunisa Aulia Daulay"
description: "Cara menampilkan dan mengoptimalkan video di Next.js"
---

## General
Video dapat ditampilkan dengan tag HTML `<video>` (file milik sendiri) atau `<iframe>` (video dari platform lain seperti YouTube). Next.js tidak memiliki komponen video khusus seperti `next/image`, sehingga optimasi dilakukan lewat atribut HTML, streaming, dan layanan hosting.

## Attribute
- `controls`: menampilkan tombol play/pause.
- `autoPlay`, `muted`, `loop`: putar otomatis, tanpa suara, berulang.
- `playsInline`: tidak otomatis layar penuh di HP.
- `preload`: `none`, `metadata`, atau `auto`.
- `poster`: gambar sebelum video diputar.
- `loading="lazy"` (iframe): dimuat saat mendekati layar.

## Example

###  code snipet 1

Video lokal dari folder `public`:

```jsx
export default function Page() {
  return (
    <video width="320" height="240" controls preload="none">
      <source src="/demo.mp4" type="video/mp4" />
      Browser kamu tidak mendukung video.
    </video>
  )
}
```

###  code snipet 2

Video latar otomatis:

```jsx
export default function Latar() {
  return <video src="/latar.mp4" autoPlay muted loop playsInline />
}
```

###  code snipet 3

Video dengan subtitle:

```jsx
export default function Kuliah() {
  return (
    <video controls>
      <source src="/kuliah.mp4" type="video/mp4" />
      <track src="/kuliah.vtt" kind="subtitles" srcLang="id" label="Indonesia" />
    </video>
  )
}
```

###  code snipet 4

Embed YouTube:

```jsx
export default function Youtube() {
  return (
    <iframe
      src="https://www.youtube.com/embed/19g66ezsKAg"
      title="Video YouTube"
      loading="lazy"
      allowFullScreen
    />
  )
}
```

###  code snipet 5

Menampilkan teks sementara dengan `Suspense`:

```jsx
import { Suspense } from 'react'

async function VideoDariServer() {
  const res = await fetch('https://contoh.com/api/video')
  const { url } = await res.json()
  return <iframe src={url} title="Video" />
}

export default function Page() {
  return (
    <Suspense fallback={<p>Memuat video...</p>}>
      <VideoDariServer />
    </Suspense>
  )
}
```

## Security and Privacy

- Gunakan `sandbox` pada iframe dari sumber yang belum dipercaya.
- Video dari platform luar dapat memasang cookie pelacak.
- Pastikan kamu berhak memakai video tersebut.

## Technical Summary
File besar sebaiknya disimpan di hosting/CDN (misalnya Vercel Blob) agar hemat bandwidth dan cepat diputar.

## Spesifications

Format umum: MP4 dan WebM. Subtitle: WebVTT (`.vtt`).

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Browser modern | Mendukung `<video>` dan `<iframe>` |
| YouTube / Vimeo | Lewat iframe |
| Vercel Blob | Hosting file video |
| react-player / video.js | Pemutar tambahan |

## Reference

- Vercel. (n.d.). *How to use and optimize videos*. Next.js. https://nextjs.org/docs/app/guides/videos
