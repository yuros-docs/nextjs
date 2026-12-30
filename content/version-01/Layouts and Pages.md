---
date: 2026-12-24T09:00:00+07:00
title: "Tata Letak dan Halaman"
group: "Next.js"
sorts: 1
terms: "programing"
owner: Ika Rahmawati
description: "Berisi penjelasan tentang tata letak dan halaman dalam next.js"
---

## General
Next.js menggunakan sistem perutean berbasis file (file-system-based routing), yaitu sistem yang memanfaatkan folder dan file untuk menentukan rute halaman. Melalui sistem ini, pengembang dapat membuat halaman, mengatur tata letak, serta menghubungkan antarhalaman.

## Attribute
Membuat Halaman
Halaman merupakan antarmuka pengguna (UI) yang ditampilkan pada rute tertentu. Untuk membuatnya, tambahkan file page di dalam direktori app, kemudian ekspor komponen React sebagai ekspor default. Sebagai contoh, untuk membuat halaman utama (/), tambahkan file page langsung di dalam direktori app.

Membuat Tata Letak
Layout merupakan antarmuka pengguna (UI) yang digunakan bersama oleh beberapa halaman. Saat berpindah halaman, layout dapat mempertahankan status dan interaktivitasnya tanpa perlu dirender ulang. Untuk membuatnya, tambahkan file layout dan ekspor komponen React sebagai ekspor default. Komponen tersebut harus menerima properti children yang dapat berisi halaman atau layout lainnya. Root layout wajib dibuat di dalam direktori app dan harus memiliki tag HTML <html> dan <body>.

Membuat Rute Bersarang (Nested Route)
Rute bersarang merupakan rute yang terdiri dari beberapa segmen URL. Sebagai contoh, /blog/[slug] terdiri dari tiga segmen, yaitu / sebagai segmen akar, blog sebagai segmen, dan [slug] sebagai segmen daun. Dalam Next.js, folder digunakan untuk menentukan segmen rute yang dipetakan ke segmen URL, sedangkan file seperti page dan layout digunakan untuk membuat antarmuka pada segmen tersebut. Rute bersarang dibuat dengan menyusun folder di dalam folder lain, kemudian menambahkan file page pada folder yang sesuai agar halaman dapat diakses publik.

Tata Letak Bersarang
Secara default, layout dalam hierarki folder akan tersusun secara bersarang. Artinya, layout pada suatu folder akan membungkus layout atau halaman di dalam folder turunannya melalui properti children. Untuk membuatnya, tambahkan file layout pada segmen rute atau folder tertentu sehingga setiap bagian aplikasi dapat memiliki tata letaknya sendiri.

Membuat Segmen Dinamis
Segmen dinamis memungkinkan pengembang membuat beberapa rute berdasarkan data tanpa harus menentukan setiap halaman secara manual. Sebagai contoh, halaman postingan blog dapat dibuat menggunakan satu struktur rute untuk menampilkan berbagai postingan. Caranya, gunakan tanda kurung siku pada nama folder dengan format [segmentName], seperti pada app/blog/[slug]/page. [slug] merupakan segmen dinamis yang nilainya dapat berubah sesuai data postingan. Layout yang berada di dalam segmen dinamis juga dapat mengakses parameter melalui properti params.

Menampilkan Halaman dengan Parameter Pencarian
Pada halaman (page) yang berupa komponen server (Server Components), Next.js menyediakan properti searchParams untuk membaca parameter pencarian di URL. Adapun di komponen klien (Client Components), hal ini bisa dilakukan dengan hook useSearchParams. Perlu diperhatikan, pemakaian searchParams membuat halaman dirender secara dinamis karena parameternya baru bisa dibaca saat ada permintaan yang masuk.

Kapan Digunakan
Properti ini cocok dipakai jika parameter dibutuhkan untuk mengambil data halaman, contohnya untuk pagination atau memfilter data dari database. Sebaliknya, useSearchParams lebih tepat jika parameter hanya digunakan untuk mengatur tampilan di sisi klien, misalnya memfilter daftar data yang sudah dimuat. Ada pula new URLSearchParams(window.location.search), yang bisa digunakan di dalam callback atau event handler untuk membaca parameter tanpa menyebabkan render ulang.

Menghubungkan antar Halaman
Untuk menghubungkan halaman dan berpindah di antaranya, Next.js menyediakan komponen <Link>. Komponen bawaan ini memperluas fungsi tag HTML <a> dengan tambahan fitur prefetching dan navigasi sisi klien (client-side navigation). Cara memakainya, impor <Link> dari next/link, lalu isi properti href dengan alamat halaman yang dituju.

Pembantu Properti Rute
Next.js memiliki tipe utilitas yang menentukan properti sesuai dengan struktur rute yang digunakan. Untuk komponen page, tersedia PageProps yang mencakup properti params dan searchParams. Untuk komponen layout, tersedia LayoutProps yang mencakup children serta slot bernama, seperti folder @analytics. Keduanya dapat digunakan secara global dan dibuat otomatis saat perintah next dev, next build, atau next typegen dijalankan.

## Example

### code snipet 1
**code 1 : Kinokuniya (Root Layout)**
```tsx
export default function ShopLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="id">
      <body>
        <header>
          <h1>Toko Furniture</h1>
          <p>Gratis ongkir untuk pembelian hari ini!</p>
        </header>
        <main>{children}</main>
        <footer>
          <p>© 2026 Toko Furniture</p>
        </footer>
      </body>
    </html>
  )
}
```

### code snipet 2
**code 2 : Kinokuniya (Nested Layout)**
```tsx
export default function ShopLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <section>
      <header>
        <h1>Kinokuniya</h1>
        <p>Gratis ongkir untuk pembelian hari ini!</p>
      </header>
      <main>{children}</main>
      <footer>
        <p>© 2026 Kinokuniya</p>
      </footer>
    </section>
  )
}
```

### code snipet 3
**code 3 : Kinokuniya (Segmen Dinamis)**
```tsx
export default async function ProductPage({
  params,
}: {
  params: Promise<{ slug: string }>
}) {
  const { slug } = await params
  const product = await getProduct(slug)

  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
    </div>
  )
}
```

### code snipet 4
**code 4 : Kinokuniya (Rendering searchParams)**
```tsx
export default async function Page({
  searchParams,
}: {
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>
}) {
  const filters = (await searchParams).filters

  return (
    <div>
      <h1>Daftar Buku Kinokuniya</h1>
      <p>Filter aktif: {filters}</p>
    </div>
  )
}
```

### code snipet 5
**code 5 : Menghubungkan antar Halaman Kinokuniya**
```tsx
import Link from 'next/link'
import { getBooks } from '@/shop/books'

export default async function Books() {
  const books = await getBooks()

  return (
    <ul>
      {books.map((book) => (
        <li key={book.slug}>
          <Link href={`/shop/${book.slug}`}>{book.title}</Link>
        </li>
      ))}
    </ul>
  )
}
```


## Security and Privacy
Tidak ada pembahasan khusus tentang keamanan dan privasi pada materi ini.

## Technical Summary
Next.js menggunakan sistem perutean berbasis file. File page membuat halaman, sedangkan file layout membuat UI yang digunakan bersama. Layout dalam hierarki folder tersusun secara bersarang. Segmen dinamis dibuat dengan format [segmentName], parameter pencarian dibaca dengan searchParams atau useSearchParams, dan perpindahan halaman menggunakan komponen <Link>.

## Spesifications
- Framework: Next.js
- Sistem perutean: berbasis file (file-system-based routing)
- Direktori: app
- File khusus: page dan layout
- Komponen dan hook: <Link>, useSearchParams
- Tipe utilitas: PageProps, LayoutProps
- Perintah pembuat tipe: next dev, next build, next typegen

## Compability
Tidak ada pembahasan khusus pada materi ini.

## Reference
- Vercel. (2026, December 4). Layouts and Pages. Next.js. https://nextjs.org/docs/app/getting-started/layouts-and-pages
