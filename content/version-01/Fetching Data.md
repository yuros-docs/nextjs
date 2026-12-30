---
date: 2026-12-29T09:00:00+07:00
title: "Fetching Data"
group: "Next.js"
sorts: 6
terms: "framework"
owner: Ika Rahmawati
description: "Berisi penjelasan tentang Fetching Data"
---

## General
Bagian ini membahas cara pengambilan data pada Komponen Server dan Komponen Klien, serta cara melakukan streaming pada komponen yang bergantung pada data yang tidak di-cache.

Komponen Server
Data pada Komponen Server dapat diambil dengan menggunakan I/O asinkron apa pun, misalnya API fetch, ORM, atau basis data.

Dengan API fetch
Komponen diubah menjadi fungsi asinkron, lalu pemanggilan fetch ditunggu dengan await.

Dengan ORM atau Basis Data
Oleh karena Komponen Server dirender di server, kredensial dan logika kueri tidak masuk ke bundel klien sehingga kueri dapat dijalankan secara aman dengan menggunakan ORM atau klien basis data. Namun demikian, setiap permintaan tetap harus diautentikasi dan diotorisasi secara benar, sebagaimana dijelaskan dalam panduan keamanan data.

Streaming
Data pada Komponen Server diambil dan dirender di server pada setiap permintaan sehingga satu permintaan yang lambat dapat menahan tampilan seluruh rute. Untuk mempercepat pemuatan awal, halaman dapat dipecah menjadi bagian-bagian kecil yang dikirim secara bertahap dari server ke klien. Teknik ini disebut streaming dan dapat diterapkan melalui file loading.js atau <Suspense>. Kontrak HTTP, pertimbangan infrastruktur, dan kompromi kinerjanya dibahas dalam panduan Streaming.

Dengan loading.js
Seluruh halaman dapat di-streaming dengan membuat file loading.js di folder yang sama dengan halaman, misalnya di app/blog untuk app/blog/page.js. Saat navigasi, layout dan status pemuatan langsung terlihat, kemudian digantikan oleh konten setelah rendering selesai. Di balik layar, loading.js berada di dalam layout.js dan secara otomatis membungkus page.js beserta turunannya dengan <Suspense>. Oleh sebab itu, layout yang mengakses data runtime seperti cookies() dan headers(), atau data yang tidak di-cache, tidak ditangani oleh loading.js pada segmen yang sama dan akan memblokir navigasi hingga selesai dirender. Cache Components membantu mencegahnya dengan memunculkan kesalahan saat proses build. Sebagai solusinya, akses tersebut dibungkus dengan <Suspense> tersendiri disertai fallback, atau pengambilan data dialihkan ke page.js. Dengan demikian, loading.js sesuai untuk streaming segmen rute, namun <Suspense> yang berada dekat dengan akses data lebih dianjurkan.

Dengan <Suspense>
<Suspense> memungkinkan penentuan bagian halaman yang ditampilkan secara bertahap dengan lebih spesifik. Sebagai contoh, konten di luar batas <Suspense> langsung ditampilkan, sementara daftar postingan blog di dalamnya menyusul.

Status Pemuatan yang Bermakna
Status pemuatan instan merupakan UI cadangan yang langsung muncul setelah navigasi. Tampilannya sebaiknya menunjukkan bahwa aplikasi sedang merespons, misalnya berupa skeleton, spinner, foto sampul, atau judul. Pada tahap pengembangan, status ini dapat diperiksa menggunakan React Devtools.

Komponen Klien
Data pada Komponen Klien dapat diambil menggunakan API use dari React atau pustaka komunitas seperti SWR dan React Query.

Streaming Data dengan API use
Data diambil di Komponen Server, kemudian promise-nya diteruskan sebagai prop ke Komponen Klien untuk dibaca menggunakan API use. Sebagai contoh, komponen <Posts> dibungkus dengan <Suspense> agar fallback ditampilkan selama promise belum selesai. Promise dapat diselesaikan di server dengan await atau di Komponen Klien dengan use(). Apabila satu promise dibutuhkan oleh banyak Komponen Klien, promise tersebut dapat dibagikan melalui konteks.

Perpustakaan Komunitas
SWR dan React Query memiliki mekanisme tersendiri untuk caching, streaming, dan fitur lainnya. Panduan pengambilan data sisi klien menjelaskan pengambilan data langsung dari browser, penyediaan data awal dari Komponen Server, serta koordinasi cache pustaka dengan cache server dan klien Next.js.

Contoh
Pengambilan Data Berurutan
Pola ini muncul ketika sebuah permintaan bergantung pada hasil permintaan lainnya. Sebagai contoh, data <Playlists> baru dapat diambil setelah getArtist() selesai karena memerlukan artistID. <Suspense> memungkinkan daftar putar ditampilkan setelah data artis dimuat, tetapi halaman tetap menunggu data artis tersebut. Supaya status pemuatan segera muncul, seluruh komponen halaman dapat dibungkus dengan <Suspense>, misalnya melalui file loading.js. Oleh karena permintaan pertama memblokir permintaan lainnya, sumber data harus merespons dengan cepat. Apabila tidak dapat dioptimalkan dan datanya jarang berubah, hasilnya dapat disimpan dalam cache.

Pengambilan Data Paralel
Pada pola ini, beberapa permintaan dalam satu rute dimulai secara bersamaan. Layout dan halaman secara default dirender secara paralel, tetapi beberapa permintaan async/await di dalam satu komponen masih dapat berjalan berurutan, misalnya getAlbums yang tertahan hingga getArtist selesai. Solusinya, permintaan dimulai terlebih dahulu dengan memanggil fetch, kemudian ditunggu bersama menggunakan Promise.all.

Menggunakan Kembali Data dengan React.cache
Akses data tanpa fetch, seperti ORM atau kueri basis data, dapat dibungkus dengan React.cache. Sebagai contoh, beberapa Komponen Server dapat memanggil getUser() secara langsung. Karena getUser dibungkus dengan React.cache, pemanggilan dengan id yang sama dalam satu permintaan akan mengembalikan hasil memoisasi yang sama.

Memuat Data Terlebih Dahulu
Permintaan data dapat terlambat dimulai apabila komponennya dirender setelah proses lain yang memblokir. Preloading memulai permintaan lebih awal agar berjalan secara paralel dan tidak menumpuk. Caranya, fungsi pengambilan data dipanggil tanpa await sebelum proses yang memblokir, kemudian fungsi yang sama dipanggil di komponen yang menggunakan hasilnya.
Fungsi tersebut harus menghilangkan duplikasi panggilan agar permintaan dapat digunakan kembali. Permintaan fetch yang identik telah di-memoize secara otomatis, sementara ORM atau basis data perlu dibungkus menggunakan React.cache. Pada Cache Components, use cache ditambahkan pada fungsi pengambilan data, atau use cache: private apabila fungsi tersebut membaca cookies() atau headers(). Dalam lingkungan produksi, panggilan ke fungsi cache privat yang sesuai dapat menggunakan hasil yang sama dalam satu permintaan tanpa menyimpannya di cache server untuk permintaan lainnya.
Fungsi preload sebaiknya ditempatkan di dekat komponen yang menggunakan data agar dependensinya mudah dilacak ketika komponen tersebut dipindahkan atau dihapus. Sebagai contoh, preload() dipanggil sebelum permintaan lain yang memblokir, sehingga pemuatan item tetap berlangsung selama checkIsAvailable() diproses. Ketika <Item> dirender, pemanggilan fetch yang sama akan memanfaatkan permintaan yang telah dimulai oleh preload().

## Attribute
Tidak ada pembahasan khusus pada materi ini.

## Example
### code snipet 1
**code 1 : Fetch di Server Component**
```tsx
async function ServerBooks() {
  const books = await fetchBooks()
  return (
    <div className="space-y-2">
      <p className="text-xs text-slate-500">
        {books.length} buku dibaca lewat fetchBooks() (jeda 40ms).
      </p>
      <ul>
        {books.map((book) => (
          <BookRow key={book.id} book={book} />
        ))}
      </ul>
    </div>
  )
}

// di halaman
<Suspense fallback={<BookRowsSkeleton />}>
  <ServerBooks />
</Suspense>
```

### code snipet 2
**code 2 : Streaming dengan `<Suspense>` dan `loading.tsx`**
```tsx
<Suspense fallback={<RecommendationsSkeleton />}>
  <Recommendations />
</Suspense>
```

### code snipet 3
**code 3 : Client Component dengan hook `use()`**
```tsx
// Server Component
async function ClientBooksSection() {
  const booksPromise = fetchBooks()
  return <ClientBooksList booksPromise={booksPromise} />
}

<Suspense fallback={<BookRowsSkeleton rows={4} />}>
  <ClientBooksSection />
</Suspense>
```

```tsx
// src/app/fetching-data/components/ClientBooksList.tsx
'use client'

import { use, useState } from 'react'

export default function ClientBooksList({ booksPromise }: { booksPromise: Promise<Book[]> }) {
  const initialBooks = use(booksPromise)
  const [books, setBooks] = useState<Book[]>(initialBooks)
  // ...
  async function reloadFromApi() {
    const response = await fetch('/api/books', { cache: 'no-store' })
    const data = await response.json()
    setBooks(data.books)
  }
}
```

Selama Promise belum selesai, `use()` akan men-suspend komponen dan fallback `<Suspense>` yang tampil.
Tombol "Muat ulang dari API" mengambil data baru dari route handler:

```ts
// src/app/api/books/route.ts
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const category = searchParams.get('category') ?? undefined

  await delay(40)

  return NextResponse.json(
    { total: listBooks(category).length, books: listBooks(category), fetchedAt: new Date().toISOString() },
    { headers: { 'cache-control': 'no-store' } },
  )
}
```

### code snipet 4
**code 4 : Paralel (`Promise.all`) lalu sequential**
```tsx
async function ParallelThenSequential() {
  await connection()
  const parallelStart = performance.now()
  const [lecturers, books] = await Promise.all([fetchLecturers(), fetchBooks()])
  const parallelMs = Math.round(performance.now() - parallelStart)

  const sequentialStart = performance.now()
  const firstLecturer = lecturers[0]
  const schedules = firstLecturer ? await fetchSchedules(firstLecturer.id) : []
  const sequentialMs = Math.round(performance.now() - sequentialStart)
  // ...
}
```

### code snipet 5
**code 5 : Deduplikasi dengan `React.cache` dan `preloadBook`**
```ts
const detailCounter = cache(() => ({ runs: 0 }))

export const getCachedBookDetail = cache(async (id: string): Promise<BookDetailResult> => {
  const counter = detailCounter()
  counter.runs += 1
  await delay(60)
  const book = getBookById(id) ?? null
  return { id, book, execution: counter.runs }
})

export function preloadBook(id: string): void {
  void getCachedBookDetail(id)
}
```

Dengan membungkus `detailCounter` di dalam `cache()`, satu kali render hanya memakai satu penghitung yang sama. Setiap kali query benar-benar jalan, `runs` bertambah satu, tapi kalau panggilannya langsung dijawab dari cache, angkanya akan tetap diam.

```tsx
function DedupDemo() {
  preloadBook('bk-2')
  return (
    <div className="grid gap-3 sm:grid-cols-2">
      <CachedDetailCard id="bk-1" label="Kartu A" />
      <CachedDetailCard id="bk-1" label="Kartu B" />
      <CachedDetailCard id="bk-2" label="Kartu C (preload)" />
      <DedupSummary />
    </div>
  )
}
```

## Security and Privacy
Kredensial dan logika kueri di Komponen Server tidak masuk ke bundel klien.
Setiap permintaan data tetap harus diautentikasi dan diotorisasi.
Data yang bergantung pada cookies() atau headers() dapat menggunakan use cache: private saat memakai Cache Components.
Fitur taint tersedia untuk menandai objek dan nilai (lihat dokumentasi taint).

## Technical Summary
Komponen Server: fetch, ORM, atau basis data.
Komponen Klien: API use, SWR, atau React Query.
Streaming: loading.js atau <Suspense>.
Pola pengambilan data: berurutan, paralel, dan preloading.
Penggunaan ulang data: memoisasi fetch dan React.cache.

## Spesifications
Tidak ada pembahasan khusus pada materi ini.

## Compability
Tidak ada pembahasan khusus pada materi ini.

## Reference
Vercel. (2026, September 1). _Fetching data_. Next.js. https://nextjs.org/docs/app/getting-started/fetching-data
