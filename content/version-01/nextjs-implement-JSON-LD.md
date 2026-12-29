---
date : "2026-12-28T23:37:00+07:00"
title: "JSON-LD di Next.js"
group: "nextjs"
sorts: 6
terms: "framework"
owner: "Artanti Widiastuti"
description: "Panduan memasang data terstruktur JSON-LD agar konten halaman mudah dibaca mesin pencari maupun AI"
---

## General

**JSON-LD** merupakan format data terstruktur yang memudahkan mesin pencari dan AI menangkap konteks sebuah halaman, tidak cuma sekadar membaca teks mentahnya saja. Format ini bisa dipakai untuk menjelaskan berbagai hal, mulai dari profil orang, jadwal acara, organisasi, film, buku, resep, produk, sampai kategori lainnya.

Di Next.js, praktik yang disarankan adalah menampilkan data ini langsung lewat tag `<script>` di dalam `layout.js` atau `page.js`.

## Attribute

| Atribut | Kegunaan |
| --- | --- |
| `type="application/ld+json"` | Penanda bahwa isi tag `<script>` berupa data JSON-LD. |
| `@context` | Acuan kosakata yang digunakan, biasanya `https://schema.org`. |
| `@type` | Kategori objek yang dijelaskan, contohnya `Product`, `Article`, atau `Organization`. |
| `name`, `description`, `image` | Detail dasar dari objek tersebut. |
| `dangerouslySetInnerHTML` | Properti untuk menyisipkan string JSON ke dalam tag `<script>`. |
| `schema-dts` | Library komunitas yang menyediakan definisi tipe TypeScript. |

## Example

Berikut lima cuplikan kode intinya saja.

### code snipet 1

Komponen JSON-LD yang bisa dipakai berulang kali dan sudah aman dari karakter `<`.

```tsx
<script
  type="application/ld+json"
  dangerouslySetInnerHTML={{ __html: JSON.stringify(data).replace(/</g, '\\u003c') }}
/>
```

### code snipet 2

Contoh struktur data untuk produk.

```tsx
const jsonLd = {
  '@context': 'https://schema.org',
  '@type': 'Product',
  name: product.name,
}
```

### code snipet 3

Data organisasi yang diletakkan di `layout.tsx` supaya ikut tampil di seluruh halaman.

```tsx
<JsonLd data={organization} />
```

### code snipet 4

Contoh struktur data untuk artikel.

```tsx
const article = {
  '@context': 'https://schema.org',
  '@type': 'Article',
  headline: 'Mengenal JSON-LD',
}
```

### code snipet 5

Membuat data breadcrumb menggunakan tipe dari `schema-dts`.

```ts
const breadcrumb: WithContext<BreadcrumbList> = {
  '@context': 'https://schema.org',
  '@type': 'BreadcrumbList',
  itemListElement: [{ '@type': 'ListItem', position: 1, name: 'Beranda' }],
}
```

## Security and Privacy

- Fungsi `JSON.stringify` tidak otomatis menyaring karakter berbahaya, jadi tetap berisiko memunculkan celah XSS.
- Biasakan mengganti karakter `<` menjadi `\u003c`, atau gunakan bantuan library seperti `serialize-javascript`.
- Hindari menaruh informasi pribadi di dalam JSON-LD karena siapa pun bisa mengintipnya dari source code halaman.

## Technical Summary

- Karena sifatnya murni data dan bukan skrip eksekusi, cukup gunakan tag `<script>` standar—tidak perlu memakai `next/script`.
- Data ini bisa langsung dirender dari Server Component.
- Untuk memastikan strukturnya sudah benar, cek lewat [Rich Results Test](https://search.google.com/test/rich-results) atau [Schema Markup Validator](https://validator.schema.org/).

## Spesifications

| Item | Detail |
| --- | --- |
| Format | JSON-LD |
| Kosakata | Schema.org |
| Lokasi | `layout.tsx` atau `page.tsx` |
| Diuji dengan | Next.js 16.5.3 |

## Compability

| Teknologi | Dukungan |
| --- | --- |
| Next.js | Langsung pakai tag `<script>` standar |
| TypeScript | Definisi tipe tersedia melalui `schema-dts` |
| Mesin pencari | Tampilan khusus (*rich results*) mengikuti kebijakan tiap mesin pencari |

## Reference

- Vercel. (2026). *How to implement JSON-LD in your Next.js application*.Retrieved December 29,2026,from https://nextjs.org/docs/app/guides/json-ld
