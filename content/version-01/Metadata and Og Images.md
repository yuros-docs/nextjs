---
date: 2026-12-24T09:00:00+07:00
title: Metadata and OG Images
group: Next.js
sorts: 3
terms: framework
owner: Nabila Aulia
description: Dokumentasi mengenai pengaturan metadata dan gambar Open Graph pada aplikasi Next.js, baik secara statis maupun dinamis, untuk membantu meningkatkan SEO dan tampilan pratinjau ketika tautan website dibagikan.
---

## General

**Metadata dan Gambar OG**


Metadata API merupakan fitur Next.js untuk mengatur informasi aplikasi atau halaman web. Fitur ini membantu meningkatkan SEO dan tampilan pratinjau ketika tautan website dibagikan. Pengaturannya dapat dilakukan melalui objek `metadata`, fungsi `generateMetadata`, atau konvensi file khusus. Ekspor `metadata` dan `generateMetadata` hanya dapat digunakan pada Server Component.

**Bidang Default**

Next.js secara otomatis menambahkan dua tag metadata pada setiap halaman, yaitu `meta charset` untuk mengatur pengkodean karakter dan `meta viewport` untuk menyesuaikan tampilan website dengan ukuran layar perangkat.

**Metadata Statis dan Dinamis**

Metadata statis diatur melalui objek `metadata` pada file `layout.js` atau `page.js`. Sementara itu, metadata dinamis menggunakan fungsi `generateMetadata` untuk menghasilkan informasi berdasarkan data tertentu, seperti judul dan deskripsi halaman buku atau artikel.

**Metadata Streaming dan Cache**

Metadata streaming memungkinkan konten halaman ditampilkan lebih dahulu tanpa harus menunggu metadata selesai diproses. Fitur ini tidak berlaku untuk bot dan crawler tertentu serta halaman yang sudah melalui proses prerendering.

Untuk menghindari pengambilan data yang sama secara berulang dalam proses rendering, Next.js dapat menggunakan fungsi `cache` dari React. Fungsi ini membantu menggunakan kembali hasil pengambilan data dalam proses rendering yang sama.

**Metadata Berbasis File**

Next.js menyediakan file khusus untuk mengatur metadata, seperti `favicon.ico`, `apple-icon.jpg`, `icon.jpg`, `opengraph-image.jpg`, `twitter-image.jpg`, `robots.txt`, dan `sitemap.xml`. File tersebut dapat digunakan untuk mengatur ikon website, gambar pratinjau, serta informasi bagi mesin pencari.

**Favicon**

Favicon merupakan ikon identitas website yang biasanya muncul pada tab browser, bookmark, dan hasil pencarian. Untuk menggunakannya, tambahkan file `favicon.ico` pada direktori `app` aplikasi.

**Gambar Open Graph**

Gambar Open Graph (OG) digunakan sebagai pratinjau website ketika tautannya dibagikan melalui media sosial atau aplikasi pesan. Gambar statis dapat ditambahkan melalui file `opengraph-image.jpg` pada direktori utama atau direktori halaman tertentu.

Next.js juga mendukung gambar Twitter melalui file `twitter-image.jpg`. Format gambar yang didukung meliputi JPG, JPEG, PNG, dan GIF.

**Gambar Open Graph Dinamis**

`ImageResponse` memungkinkan pembuatan gambar berdasarkan data tertentu menggunakan JSX dan CSS. Fitur ini dapat digunakan untuk menghasilkan gambar OG yang berbeda pada setiap halaman. ImageResponse mendukung Flexbox dan beberapa properti CSS lainnya, tetapi tidak mendukung seluruh properti CSS, seperti `display: grid`.

## Attribute

| Komponen/Properti   | Fungsi |
| ------------------- | ------ |
| `metadata`          | Objek yang digunakan untuk menentukan informasi metadata secara statis pada halaman atau layout. |
| `generateMetadata`  | Fungsi untuk menghasilkan metadata secara dinamis berdasarkan data atau kondisi tertentu. |
| `Metadata`          | Tipe yang digunakan untuk menentukan struktur pengaturan metadata pada TypeScript. |
| `ResolvingMetadata` | Tipe yang digunakan sebagai parameter untuk mengakses metadata dari parent dalam fungsi `generateMetadata`. |
| `params`            | Properti yang berisi parameter rute, misalnya `slug`, yang dapat digunakan untuk mengambil data halaman. |
| `searchParams`      | Properti yang berisi parameter pencarian pada URL. |
| `title`             | Properti untuk menentukan judul halaman atau metadata. |
| `description`       | Properti untuk menentukan deskripsi halaman. |
| `htmlLimitedBots`   | Opsi konfigurasi Next.js untuk mengatur bot dan crawler yang memerlukan metadata langsung di dalam tag `<head>`. |
| `cache`             | Fungsi React untuk menyimpan hasil pemanggilan fungsi selama proses rendering agar tidak dilakukan berulang kali. |
| `size`              | Ekspor yang digunakan untuk menentukan ukuran gambar yang dihasilkan melalui `ImageResponse`. |
| `contentType`       | Ekspor yang digunakan untuk menentukan jenis konten gambar yang dihasilkan. |
| `ImageResponse`     | Konstruktor dari `next/og` yang digunakan untuk menghasilkan gambar secara dinamis menggunakan JSX dan CSS. |

## Example

### Code Snippet 1 (Meta Charset dan Viewport)

Next.js secara otomatis menambahkan meta charset dan viewport pada setiap halaman. Bentuk tag HTML yang dihasilkan adalah sebagai berikut.

```html
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

### Code Snippet 2 (Mengatur Metadata Statis)

Metadata statis dapat ditentukan dengan mengekspor objek `metadata` dari file layout atau halaman. Contoh berikut mengatur judul dan deskripsi website perpustakaan digital.

```ts
import type { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'Perpustakaan Digital',
  description: 'Website informasi dan layanan perpustakaan digital.',
}

export default function Layout() {}
```

### Code Snippet 3 (Menghasilkan Metadata secara Dinamis)

Fungsi `generateMetadata` dapat digunakan untuk mengambil informasi halaman berdasarkan parameter rute. Contoh berikut mengambil judul dan deskripsi buku berdasarkan `slug`.

```ts
import type { Metadata } from 'next'

type Props = {
  params: Promise<{ slug: string }>
}

export async function generateMetadata({
  params,
}: Props): Promise<Metadata> {
  const { slug } = await params

  const book = await fetch(`https://api.example.com/books/${slug}`)
    .then((res) => res.json())

  return {
    title: book.title,
    description: book.description,
  }
}

export default function Page({ params }: Props) {}
```

Alamat API pada contoh tersebut merupakan ilustrasi dan perlu disesuaikan dengan sumber data aplikasi.

### Code Snippet 4 (Menggunakan Fungsi Cache)

Fungsi `cache` dari React dapat digunakan agar pengambilan data yang sama tidak dilakukan berulang kali selama proses rendering.

```ts
import { cache } from 'react'

export const getBook = cache(async (slug: string) => {
  const response = await fetch(`https://api.example.com/books/${slug}`)
  const book = await response.json()

  return book
})
```

### Code Snippet 5 (Menggunakan Data yang Sama untuk Metadata dan Konten Halaman)

Fungsi yang telah menggunakan `cache` dapat dipanggil kembali dalam `generateMetadata` dan komponen halaman. Dengan demikian, hasil pengambilan data yang sama dapat digunakan untuk kedua kebutuhan tersebut.

```tsx
import { getBook } from '@/app/lib/data'

export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>
}) {
  const { slug } = await params
  const book = await getBook(slug)

  return {
    title: book.title,
    description: book.description,
  }
}

export default async function Page({
  params,
}: {
  params: Promise<{ slug: string }>
}) {
  const { slug } = await params
  const book = await getBook(slug)

  return <div>{book.title}</div>
}
```

### Code Snippet 6 (Membuat Gambar Open Graph Dinamis)

`ImageResponse` dapat digunakan untuk menghasilkan gambar OG berdasarkan informasi buku. Contoh berikut membuat gambar pratinjau dengan judul buku yang diambil dari parameter rute.

```tsx
import { ImageResponse } from 'next/og'

export const size = {
  width: 1200,
  height: 630,
}

export const contentType = 'image/png'

export default async function Image({
  params,
}: {
  params: Promise<{ slug: string }>
}) {
  const { slug } = await params

  return new ImageResponse(
    (
      <div
        style={{
          fontSize: 64,
          background: 'white',
          width: '100%',
          height: '100%',
          display: 'flex',
          alignItems: 'center',
          justifyContent: 'center',
        }}
      >
        Buku: {slug}
      </div>
    ),
    {
      ...size,
    }
  )
}
```

## Security and Privacy

Pengaturan metadata pada Next.js memiliki beberapa ketentuan terkait pemrosesan dan akses informasi. Ekspor objek `metadata` dan fungsi `generateMetadata` hanya dapat digunakan pada Server Component.

File `robots.txt` dapat dimanfaatkan untuk memberikan arahan kepada mesin pencari mengenai halaman yang boleh atau tidak boleh diakses. Next.js juga mengatur pemrosesan metadata untuk bot dan crawler tertentu agar informasi metadata tersedia langsung di dalam tag `<head>`.

## Technical Summary

Metadata API pada Next.js menyediakan pengaturan metadata melalui objek statis, fungsi dinamis `generateMetadata`, dan konvensi file khusus.

Metadata dapat diproses secara streaming pada halaman dinamis, sedangkan fungsi `cache` dari React dapat digunakan untuk menghindari pengambilan data yang sama secara berulang selama proses rendering.

Untuk gambar OG, Next.js mendukung penggunaan file gambar statis maupun pembuatan gambar dinamis menggunakan `ImageResponse`. Hasil gambar dinamis dapat disesuaikan dengan data halaman serta properti CSS yang didukung.

## Spesifications

| Aspek                                      | Spesifikasi |
| ------------------------------------------ | ----------- |
| API metadata                               | Metadata API Next.js |
| Pengaturan metadata                        | Objek `metadata`, fungsi `generateMetadata`, dan konvensi file khusus. |
| Jenis metadata                             | Statis dan dinamis. |
| Komponen yang didukung                     | Server Component untuk ekspor `metadata` dan `generateMetadata`. |
| Tag metadata default                       | Meta charset dan meta viewport. |
| Pengolahan metadata                        | Mendukung metadata streaming pada halaman dinamis. |
| Pengambilan data                           | Dapat menggunakan fungsi `cache` dari React untuk menghindari pemanggilan data berulang selama proses rendering. |
| File metadata                              | `favicon.ico`, `apple-icon.jpg`, `icon.jpg`, `opengraph-image.jpg`, `twitter-image.jpg`, `robots.txt`, dan `sitemap.xml`. |
| Format gambar OG statis                    | JPG, JPEG, PNG, dan GIF. |
| Pembuatan gambar dinamis                   | Menggunakan `ImageResponse` dari `next/og`. |
| Ukuran gambar pada contoh                  | 1200 × 630 piksel. |
| Format keluaran gambar dinamis pada contoh | PNG (`image/png`). |
| Teknologi pembuatan gambar                 | `@vercel/og`, `satori`, dan `resvg`. |
| Dukungan CSS                               | Flexbox dan beberapa properti CSS tertentu. `display: grid` tidak didukung. |

## Compability

| Aspek | Keterangan |
|---|---|
| **Server Component** | Ekspor objek `metadata` dan fungsi `generateMetadata` hanya dapat digunakan pada **Server Component**. |
| **Bot dan Crawler** | Metadata streaming **tidak diaktifkan** untuk bot dan crawler yang memerlukan metadata langsung di dalam tag `<head>`, seperti **Twitterbot**, **Slackbot**, dan **Bingbot**. |
| **Halaman Prerendering** | **Tidak menggunakan** metadata streaming karena metadata sudah diselesaikan pada **tahap build**. |
| **File Gambar OG** | Mendukung format **JPG**, **JPEG**, **PNG**, dan **GIF**. |
| **Gambar Dinamis** | Dapat dibuat menggunakan file `opengraph-image.js`, `opengraph-image.ts`, atau `opengraph-image.tsx`. |
| **Properti CSS** | `ImageResponse` mendukung **Flexbox** dan beberapa properti CSS tertentu, tetapi **tidak mendukung** `display: grid`. |

## Reference

Vercel. (2026). *Metadata and OG images*. Next.js. https://nextjs.org/docs/app/getting-started/metadata-and-og-images
