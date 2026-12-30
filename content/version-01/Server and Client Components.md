---
date: 2026-12-24T09:00:00+07:00
title: "Komponen Server dan Klien"
group: "Next.js"
sorts: 1
terms: "programing"
owner: Ika Rahmawati
description: "Berisi Penjelasan tentang Komponen Server dan Klien"
---

## General
Secara default, layout dan halaman merupakan Komponen Server. Dengan komponen ini, data dapat diambil dan sebagian UI dirender di server, hasilnya dapat disimpan dalam cache bila diperlukan, lalu dialirkan ke klien. Apabila dibutuhkan interaktivitas atau API browser, Komponen Klien dapat digunakan untuk menambahkan fungsi tersebut. Bagian ini menjelaskan cara kerja Komponen Server dan Klien di Next.js, waktu penggunaannya, serta contoh cara menggabungkan keduanya dalam aplikasi.

## Attribute
Kapan Menggunakan Komponen Server dan Klien
Lingkungan klien dan server memiliki kemampuan yang berbeda, sehingga Komponen Server dan Klien memungkinkan logika dijalankan di masing-masing lingkungan sesuai kebutuhan. Komponen Klien digunakan ketika membutuhkan state dan event handler (misalnya onClick dan onChange), logika siklus hidup (misalnya useEffect), API khusus browser (misalnya localStorage, window, navigator.geolocation, dan lainnya), serta custom hooks.
Sementara itu, Komponen Server digunakan ketika perlu mengambil data dari basis data atau API di lokasi yang dekat dengan sumbernya, menggunakan kunci API, token, dan data rahasia lainnya tanpa mengeksposnya kepada klien, mengurangi jumlah JavaScript yang dikirim ke browser, serta meningkatkan First Contentful Paint (FCP) dan mengalirkan konten secara bertahap ke klien. Sebagai contoh, komponen <Page> merupakan Komponen Server yang mengambil data sebuah postingan, lalu meneruskannya sebagai props ke komponen <LikeButton> yang menangani interaktivitas di sisi klien.

Cara Kerja Komponen Server dan Klien di Next.js
Di Sisi Server
Di server, Next.js menggunakan API React untuk mengatur proses rendering. Proses ini dibagi menjadi beberapa bagian berdasarkan segmen rute (layout dan halaman), termasuk slot rute paralel, baik slot tersebut ditampilkan maupun tidak. Komponen Server dirender ke dalam format data khusus yang disebut React Server Component Payload (RSC Payload), kemudian Komponen Klien dan RSC Payload digunakan untuk melakukan pra-rendering HTML.

Di Sisi Klien (Pemuatan Pertama)
Selanjutnya, di sisi klien, HTML digunakan untuk segera menampilkan pratinjau rute yang belum interaktif kepada pengguna. RSC Payload kemudian digunakan untuk merekonsiliasi pohon Komponen Klien dan Komponen Server, sedangkan JavaScript digunakan untuk melakukan hidrasi pada Komponen Klien sehingga aplikasi menjadi interaktif.

Navigasi Selanjutnya
Pada navigasi berikutnya, RSC Payload di-prefetch dan disimpan dalam cache agar navigasi terasa instan. Komponen Klien dirender sepenuhnya di sisi klien tanpa HTML hasil render server.

Contoh
Menggunakan Komponen Klien
Komponen Klien dibuat dengan menambahkan direktif "use client" di bagian paling atas file, sebelum bagian import, sebagai batas antara grafik modul Server dan Klien. Seluruh import dan komponen yang dirender langsung oleh file tersebut turut masuk ke bundel klien, sehingga direktif tidak perlu ditulis berulang kali. Akan tetapi, Komponen Server yang diteruskan sebagai children atau props lain tetap dirender di server. Komponen Server tersebut tidak diimpor ke dalam grafik modul Klien, melainkan hanya hasil rendernya yang diteruskan.

Mengurangi Ukuran Bundel JS
Agar bundel JavaScript menjadi lebih kecil, 'use client' cukup ditambahkan pada komponen yang bersifat interaktif. Sebagai contoh, pada <Layout>, hanya <Search /> yang perlu menjadi Komponen Klien, sedangkan logo, tautan navigasi, dan bagian lainnya tetap berupa Komponen Server.

Meneruskan Data dari Server ke Komponen Klien
Data dikirim dari Komponen Server ke Komponen Klien melalui props, yang diserialisasikan ke dalam RSC Payload, disisipkan ke HTML pada pemuatan awal, dan diambil saat navigasi di sisi klien. Data yang dikirim sebaiknya hanya data yang digunakan, misalnya post.likes, bukan seluruh objek post. Data juga dapat di-streaming dengan menggunakan API use.

Menggabungkan Komponen Server dan Klien
Komponen Server dapat diteruskan sebagai props ke Komponen Klien, umumnya melalui slot children pada <ClientComponent>. Sebagai contoh, pada Komponen Server induk seperti <Page>, <Cart> yang mengambil data dari server diteruskan sebagai anak dari <Modal> yang mengatur visibilitas dengan state klien. <Cart> tetap dirender di server terlebih dahulu, dan RSC Payload memuat hasil rendernya, placeholder Komponen Klien, serta referensi file JavaScript.

Penyedia Konteks
Konteks React digunakan untuk berbagi state global, seperti tema, tetapi tidak didukung di Komponen Server. Solusinya, dibuat Komponen Klien sebagai provider yang menerima children, lalu diimpor ke Komponen Server, misalnya layout, sehingga seluruh Komponen Klien dapat menggunakan konteks tersebut. Data dari server juga dapat diteruskan melalui konteks dan dibaca dengan use(), sebagaimana dijelaskan pada panduan penggunaan use di dalam Penyedia Konteks.

Komponen Pihak Ketiga
Komponen pihak ketiga, misalnya <Carousel /> dari paket acme-carousel, menggunakan useState tetapi belum dilengkapi direktif "use client". Komponen tersebut dapat berfungsi di dalam Komponen Klien, namun akan menimbulkan kesalahan apabila digunakan secara langsung di Komponen Server. Kondisi ini terjadi karena Next.js tidak mengetahui bahwa <Carousel /> menggunakan fitur khusus klien. Solusinya ialah membungkusnya dalam Komponen Klien buatan sendiri sehingga dapat digunakan di Komponen Server.

Mencegah Pencemaran Lingkungan
Modul JavaScript dapat digunakan bersama sehingga kode server berisiko terimpor ke klien, contohnya fungsi getData() yang memuat API_KEY. Next.js hanya menyertakan variabel lingkungan berawalan NEXT_PUBLIC_ ke dalam bundel klien dan mengganti variabel lainnya dengan string kosong, sehingga getData() tidak akan berjalan sebagaimana mestinya di klien. Untuk mencegah hal tersebut, paket server-only diimpor ke file yang berisi kode server agar muncul kesalahan saat build apabila diimpor ke Komponen Klien. Sebaliknya, client-only menandai modul khusus klien, misalnya kode yang mengakses window.
Pemasangan server-only dan client-only bersifat opsional, kecuali diperlukan untuk memenuhi aturan linting terkait dependensi yang tidak tercantum. Next.js menangani keduanya secara internal untuk memperjelas pesan kesalahan tanpa menggunakan isi paket dari NPM, serta menyediakan deklarasi tipe bagi konfigurasi TypeScript yang mengaktifkan noUncheckedSideEffectImports.


## Example

### code snipet 1
**code 1 : Menghitung Jumlah Buku dengan useState**
```tsx
'use client'

import { useState } from 'react'

export default function BookCounter() {
  const [count, setCount] = useState(0)

  return (
    <div>
      <p>{count} buku di keranjang</p>
      <button onClick={() => setCount(count + 1)}>Tambah buku</button>
    </div>
  )
}
```

### code snipet 2
**code 2 : Menyediakan Konteks**
```tsx
'use client'

import { createContext } from 'react'

export const StoreContext = createContext({})

export default function StoreProvider({
  children,
}: {
  children: React.ReactNode
}) {
  return <StoreContext.Provider value="Kinokuniya">{children}</StoreContext.Provider>
}
```

### code snipet 3
**code 3 : Konteks diimpor ke Komponen Server (Layout)**
```tsx
import StoreProvider from './store-provider'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="id">
      <body>
        <StoreProvider>{children}</StoreProvider>
      </body>
    </html>
  )
}
```

### code snipet 4
**code 4 : Kinokuniya (Komponen Pihak Ketiga)**
```tsx
'use client'

import { useState } from 'react'
import { Carousel } from 'kinokuniya-carousel'

export default function BookGallery() {
  const [isOpen, setIsOpen] = useState(false)

  return (
    <div>
      <button onClick={() => setIsOpen(true)}>Lihat foto buku</button>
      {/* Berhasil, karena Carousel dipakai di dalam Client Component */}
      {isOpen && <Carousel />}
    </div>
  )
}
```

### code snipet 5
**code 5 : Mencegah Kebocoran Kode Server dengan server-only**
```ts
import 'server-only'

export async function getBooks() {
  const res = await fetch('https://api.kinokuniya-example.com/books', {
    headers: {
      authorization: process.env.KINOKUNIYA_API_KEY,
    },
  })

  return res.json()
}
```

## Security and Privacy
- Komponen Server digunakan untuk memakai kunci API, token, dan data rahasia lainnya tanpa mengeksposnya kepada klien.
- Next.js hanya menyertakan variabel lingkungan berawalan NEXT_PUBLIC_ ke dalam bundel klien.
- Paket server-only memunculkan kesalahan saat build apabila kode server diimpor ke Komponen Klien.
- Data yang dikirim ke Komponen Klien sebaiknya hanya data yang digunakan.

## Technical Summary
Layout dan halaman secara default merupakan Komponen Server. Komponen Klien dibuat dengan direktif "use client" untuk kebutuhan interaktivitas dan API browser. Data diteruskan dari server ke klien melalui props yang diserialisasikan ke dalam RSC Payload, dan Komponen Server dapat disisipkan ke Komponen Klien melalui children.

## Spesifications
- Framework: Next.js
- Library: React (Server Components dan Client Components)
- Direktif: "use client"
- Format data: React Server Component Payload (RSC Payload)
- Variabel lingkungan klien: berawalan NEXT_PUBLIC_
- Paket opsional: server-only, client-only

## Compability
Tidak ada pembahasan khusus pada materi ini.

## Reference
- Vercel. (2026, December 4). Server and Client Components. Next.js. https://nextjs.org/docs/app/getting-started/server-and-client-components
