---
date: 2026-12-28T15:49:00+07:00
title: ISR with Cache Components
group: Next.js
sorts: 44
terms: programming
owner: Rafli Fajri Susanto - 1251170116
description: Dokumentasi mengenai penerapan Incremental Static Regeneration (ISR) dengan Cache Components pada Next.js yang membahas proses prerendering dan Partial Prefetching, persiapan route menggunakan generateStaticParams, proses build dan runtime, pembaruan hasil rendering, pemilihan halaman untuk prerender, serta perbandingan dengan fitur Pages Router.
---

# **General**

## **Incremental Static Regeneration dengan Cache Components**

*Incremental Static Regeneration (ISR)* dengan `cacheComponents` dan *Partial Prefetching* memungkinkan setiap route mendapatkan kunjungan pertama yang cepat, termasuk URL yang belum dicantumkan selama proses build.

Selama proses build, Partial Prerendering membagi hasil rendering menjadi dua bagian:

- **App Shell:** Bagian halaman yang bersifat umum, dapat digunakan kembali, dan tidak bergantung pada data URL.
- **Konten Statis Lainnya:** Konten yang dapat dirender secara statis dan dibuat berdasarkan parameter URL yang dicantumkan dalam `generateStaticParams`.

Ketika pengguna mengunjungi URL dengan parameter yang sudah dicantumkan dalam `generateStaticParams`, Next.js akan menyajikan halaman yang telah selesai melalui proses prerender dari cache.

Sebaliknya, jika parameter URL belum dicantumkan, Next.js akan langsung menyajikan App Shell, kemudian memperbaruinya di latar belakang setelah parameter URL diketahui. Pada kunjungan berikutnya, hasil yang sudah diperbarui akan disajikan langsung dari cache tanpa perlu menampilkan App Shell kembali.

Bagi pengembang yang sebelumnya menggunakan ISR atau `fallback: true` pada Pages Router, pendekatan ini merupakan padanannya ketika menggunakan Cache Components.

Untuk mengaktifkannya, atur `cacheComponents` dan `partialPrefetching` pada `next.config`. Ekspor `prefetch = 'partial'` pada masing-masing route dapat mengubah cara tautan menuju route tersebut diproses saat prefetch, tetapi tidak memperbarui App Shell.

Cache Components melakukan prerender terhadap shell statis yang dapat mencakup tampilan fallback. Untuk jalur yang tidak dikembalikan oleh `generateStaticParams`, Next.js dapat melakukan rendering sesuai permintaan dan menyimpan hasil akhirnya ke dalam cache ISR.

Partial Prefetching menentukan apakah tampilan fallback akan disajikan sebelum proses rendering berdasarkan URL selesai:

- **Dengan Partial Prefetching:** Pengembang dapat menggunakan `await params` di dalam `<Suspense>`. Next.js dapat langsung menyajikan fallback untuk jalur yang belum terdaftar, kemudian melakukan rendering terhadap konten berdasarkan URL dan menyimpan hasil akhirnya ke dalam cache ISR.
- **Tanpa Partial Prefetching:** Permintaan pertama untuk jalur yang belum terdaftar harus menunggu proses rendering berdasarkan URL selesai. Gunakan `await params` di luar batas `<Suspense>`, termasuk batas yang dibuat melalui `loading.tsx`, agar Next.js membuat entri ISR untuk URL tersebut.

**Hal yang perlu diketahui:**

Tanpa Partial Prefetching, penggunaan `await params` di dalam `<Suspense>` menyebabkan Next.js terus menyajikan fallback bersama, bukan membuat entri ISR khusus berdasarkan URL. Namun, data yang diambil oleh route tetap dapat disimpan secara terpisah di dalam cache.

### **Contoh Penerapan (Example)**

Contoh dalam dokumentasi menggunakan Recipe API untuk membuat katalog produk yang memiliki layout kategori dan halaman detail produk.

Sumber daya yang digunakan dalam contoh tersebut:

- [Demo katalog produk](https://partial-fallbacks.labs.vercel.dev/?utm_source=chatgpt.com).
- [Kode sumber Next.js](https://github.com/vercel/next.js?utm_source=chatgpt.com).

### **1. Mempersiapkan Route (Prepare Your Routes)**

Gunakan `generateStaticParams` untuk menentukan nilai parameter yang akan melalui proses prerender. Ketika route tersebut dirender, nilai parameternya sudah diketahui pada waktu build.

Proses prerender akan membangun shell statis sampai menemukan Request-time API atau data yang tidak menggunakan cache. Informasi lebih lanjut dapat ditemukan pada pembahasan Prerendering.

Layout kategori melakukan prerender terhadap dua kategori.

**Contoh kode pada&#x20;**`app/[category]/layout.tsx`**:**

```typescript
import Link from 'next/link'
import { Suspense } from 'react'
import { getCategory, getTopCategories } from '../lib/data'

export async function generateStaticParams() {
  const categories = await getTopCategories()
  return categories.map((c) => ({ category: c.slug }))
}

async function CategoryHeader({
  params,
}: Pick<LayoutProps<'/[category]'>, 'params'>) {
  const { category } = await params
  const data = await getCategory(category)

  return (
    <div>
      <Link href="/">&larr; All categories</Link>
      <h1>{data?.name ?? 'Category'}</h1>
      {data?.description && <p>{data.description}</p>}
    </div>
  )
}

export default function CategoryLayout(props: LayoutProps<'/[category]'>) {
  return (
    <div>
      <Suspense fallback={<div>Loading...</div>}>
        <CategoryHeader params={props.params} />
      </Suspense>
      {props.children}
    </div>
  )
}
```

Perhatikan bahwa `CategoryLayout` tidak menjalankan `await props.params` secara langsung. Sebaliknya, parameter tersebut diteruskan sebagai promise ke `CategoryHeader` yang berada di dalam `<Suspense>`.

Proses `await` dilakukan di dalam batas tersebut agar Next.js tetap dapat membuat App Shell untuk kategori yang belum diketahui.

Pembacaan parameter harus tetap berada di dalam batas tersebut, termasuk untuk kategori yang sudah tercantum dalam `generateStaticParams`. Parameter yang sudah diketahui secara statis tetap berkaitan dengan satu URL tertentu. Oleh karena itu, menjalankan `await` di luar batas `<Suspense>` akan mengikat App Shell layout tersebut pada URL tertentu.

Untuk memahami penyusunan route dengan pendekatan ini, lihat panduan [Instant Navigation](https://nextjs.org/docs/app/guides/instant-navigation?utm_source=chatgpt.com).

Selanjutnya, halaman produk melakukan prerender terhadap satu produk untuk setiap kategori. `generateStaticParams` menerima parameter kategori dari route induknya.

**Contoh kode pada&#x20;**`app/[category]/[product]/page.tsx`**:**

```typescript
import { Suspense } from 'react'
import Link from 'next/link'
import { getProduct, getPopularProducts } from '../../lib/data'

export async function generateStaticParams({
  params,
}: {
  params: { category: string }
}) {
  const products = await getPopularProducts(params.category)
  return products.map((p) => ({ product: p.slug }))
}

async function ProductDetails(props: PageProps<'/[category]/[product]'>) {
  const { category, product } = await props.params
  const data = await getProduct(category, product)

  if (!data) {
    return <p>Product not found.</p>
  }

  return (
    <>
      <Link href={`/${category}`} prefetch={true}>
        &larr; Back to products
      </Link>
      <h2>{data.name}</h2>
      <p>${data.price}</p>
      <p>{data.description}</p>
    </>
  )
}
export default function ProductPage(props: PageProps<'/[category]/[product]'>) {
  return (
    <div>
      <Suspense fallback={<div>Loading product...</div>}>
        <ProductDetails {...props} />
      </Suspense>
    </div>
  )
}
```

**Hal yang perlu diketahui:**

Pengembang juga dapat menggunakan file `loading.tsx` sebagai pengganti `<Suspense>` di dalam JSX. File `loading.tsx` menempatkan batas pada bagian akhir segmen route, sedangkan `<Suspense>` yang ditulis langsung di dalam JSX memungkinkan pengembang menentukan posisi batas tersebut di bagian mana pun dalam struktur komponen.

Fungsi pembantu pengambilan data (*data helpers*) menggunakan `'use cache'` pada tingkat modul sehingga seluruh fungsi yang diekspor akan disimpan dalam cache. Hal ini memungkinkan hasilnya dimasukkan ke dalam shell statis.

**Contoh kode pada&#x20;**`app/lib/data.ts`**:**

```typescript
'use cache'

const API = 'https://next-recipe-api.vercel.dev'

export async function getCategory(slug: string) {
  const res = await fetch(`${API}/categories/${slug}`)
  if (!res.ok) return null
  return res.json()
}

export async function getProduct(category: string, slug: string) {
  const res = await fetch(`${API}/products/${category}/${slug}`)
  if (!res.ok) return null
  return res.json()
}
export async function getTopCategories() {
  const res = await fetch(`${API}/categories`)
  const categories = await res.json()
  return categories.slice(0, 2)
}

export async function getPopularProducts(category: string) {
  const res = await fetch(`${API}/products?category=${category}`)
  const products = await res.json()
  return products.slice(0, 1)
}
```

Jika sebuah komponen mengakses Request-time API seperti `cookies()` atau `headers()`, tempatkan komponen tersebut di dalam `<Suspense>`. Selama proses prerender, Next.js akan memasukkan tampilan fallback terdekat ke dalam shell statis.

Untuk mengecualikan komponen tersebut dari proses `<Link prefetch={true}>`, gunakan `navigation()` sebelum mengakses Request-time API. Pembahasan lebih lanjut dapat ditemukan pada bagian [Keep the Prefetch Static](https://nextjs.org/docs/app/guides/instant-navigation?utm_source=chatgpt.com).

### **2. Pada Waktu Build (At Build Time)**

Ketika menjalankan `next build`, Next.js melakukan prerender terhadap layout untuk setiap kategori yang sudah diketahui, yaitu `tops` dan `shorts`. Selain itu, Next.js juga melakukan satu proses rendering ketika `await params` mengalami penangguhan. Proses tersebut menghasilkan App Shell untuk `[category]`.

Next.js juga melakukan prerender terhadap halaman untuk setiap produk yang sudah diketahui di dalam masing-masing kategori, yaitu `tee` pada kategori `tops` dan `joggers` pada kategori `shorts`. Selain itu, terdapat satu proses rendering ketika `await params` mengalami penangguhan untuk menghasilkan App Shell pada `[product]`.

Hasil dari proses tersebut kemudian digabungkan menjadi beberapa halaman:

- `/tops/tee` dan `/shorts/joggers`: Halaman sepenuhnya statis karena kedua parameternya sudah diketahui.
- `/tops/[product]` dan `/shorts/[product]`: Header kategori sudah dirender, sedangkan bagian produk menampilkan fallback.
- `/[category]/[product]`: Bagian kategori dan produk sama-sama menampilkan fallback.

App Shell untuk parameter yang belum diketahui selalu ditempatkan pada bagian akhir sesuai urutan route. Sebuah URL tidak dapat memiliki segmen yang belum diketahui di bagian tengah. Oleh karena itu, tidak terdapat shell `/[category]/tee`. Kunjungan dengan kategori yang belum terdaftar akan menggunakan `/[category]/[product]`, apa pun produk yang dikunjungi.

### **3. Pada Waktu Runtime (At Runtime)**

Berikut kondisi yang terjadi ketika pengguna mengunjungi halaman aplikasi:

- **Kunjungan ke&#x20;**`/tops/tee`**:** Kedua parameter sudah melalui proses prerender. Oleh karena itu, pengguna akan langsung mendapatkan halaman yang sepenuhnya statis.
- **Kunjungan pertama ke&#x20;**`/tops/overshirt`**:** Produk `overshirt` belum diketahui, tetapi kategori `tops` sudah melalui proses prerender. Next.js akan menyajikan App Shell dari `/tops/[product]` dengan header kategori yang sudah dirender. Selanjutnya, informasi produk akan dikirimkan secara bertahap (*streaming*).
- **Kunjungan pertama ke&#x20;**`/shoes/basketball-shoes`**:** Kedua parameter belum melalui proses prerender. Next.js akan menyajikan App Shell umum dari `/[category]/[product]`. Informasi kategori dan produk kemudian dikirimkan secara bertahap.

Setelah kunjungan pertama, Next.js akan melakukan rendering terhadap route tersebut di latar belakang menggunakan parameter yang sudah diketahui. Pengunjung berikutnya yang mengakses URL yang sama akan mendapatkan hasil yang telah diperbarui.

Ketika `<Link prefetch={true}>` menuju URL yang belum terdaftar masuk ke dalam area tampilan (*viewport*), Next.js akan memulai proses pembaruan di latar belakang sebelum pengguna mengeklik tautan tersebut. Dengan demikian, navigasi akan langsung menggunakan hasil yang sudah diperbarui.

Tautan menuju halaman tersebut harus menggunakan `prefetch={true}`. Komponen `<Link>` secara bawaan hanya melakukan prefetch terhadap App Shell sehingga tautan menuju route yang sama akan menggunakan shell bersama.

**Hal yang perlu diketahui:**

App Shell untuk parameter yang belum terdaftar mulai disajikan oleh Next.js 16.3. Pada versi sebelumnya, permintaan pertama harus menunggu proses rendering server secara penuh sebelum respons dikirimkan.

### **4. Menunggu Hasil Statis Secara Lengkap (Wait for Complete Static Output)**

Untuk parameter yang belum terdaftar, `ensureStatic = 'navigation'` membuat permintaan pertama menunggu sampai halaman statis selesai dibuat secara lengkap.

Tanpa pengaturan tersebut, Next.js dapat mengembalikan fallback yang sudah melalui proses prerender terlebih dahulu, sementara halaman lengkap dibuat di latar belakang.

Setelah proses rendering selesai, Next.js akan menyimpan halaman tersebut agar dapat digunakan pada permintaan berikutnya.

### **5. Hasil Pembaruan (What the Upgrade Produces)**

Setelah kunjungan pertama, Next.js akan melakukan rendering terhadap halaman di latar belakang menggunakan parameter yang sudah diketahui. Selanjutnya, Next.js akan berusaha menempatkan batas statis (*static boundary*) sedalam mungkin di dalam struktur komponen.

Terdapat dua kemungkinan hasil:

- Jika seluruh akses data menggunakan cache dan semua parameter sudah diselesaikan, proses pembaruan akan menghasilkan halaman yang sepenuhnya statis.
- Jika semua parameter sudah diselesaikan, tetapi proses rendering masih menemukan data yang tidak menggunakan cache atau Request-time API seperti `cookies()` dan `headers()` yang dibungkus dalam batas `<Suspense>`, proses pembaruan akan menghasilkan halaman yang tersimpan dalam cache dengan tampilan fallback. Bagian yang tidak menggunakan cache atau bergantung pada permintaan tertentu akan dikirimkan secara bertahap pada waktu permintaan.

### **6. Memilih Halaman yang Akan Melalui Prerender (Choosing What to Prerender)**

Tidak semua route perlu melalui proses prerender.

Setiap halaman yang melalui proses prerender akan menambah pekerjaan selama proses build serta menghasilkan keluaran yang perlu disimpan dan diterapkan.

Banyak route mungkin tidak pernah dikunjungi sebelum deployment berikutnya dilakukan. Oleh karena itu, melakukan prerender terhadap seluruh halaman dapat menjadi pekerjaan yang tidak diperlukan.

Sebagai gantinya, gunakan `generateStaticParams` untuk menentukan route yang paling membutuhkan kesiapan sejak awal, seperti halaman populer atau konten yang dapat diperkirakan.

Route yang lebih jarang dikunjungi dapat dibuat sesuai permintaan dan diperbarui setelah kunjungan pertama. Dengan demikian, pengembang tidak perlu menghabiskan waktu build dan ruang penyimpanan untuk halaman yang mungkin tidak pernah diminta.

### **7. Beralih dari Pages Router (Coming from the Pages Router)**

Jika sebelumnya menggunakan Pages Router dan ingin beralih ke Cache Components, berikut pemetaan fitur yang dapat digunakan:

- `fallback: true` pada `getStaticPaths` setara dengan Cache Components yang menggunakan Partial Prefetching. Pengunjung akan langsung mendapatkan tampilan fallback melalui `<Suspense>`, sementara Next.js menyimpan route yang sudah selesai dibuat untuk kunjungan berikutnya.
- `fallback: 'blocking'` setara dengan Cache Components tanpa Partial Prefetching. Gunakan `await params` di luar `<Suspense>` agar permintaan pertama menunggu sampai route selesai dibuat. Selanjutnya, Next.js menyimpan hasilnya untuk kunjungan berikutnya.
- `router.isFallback` tidak lagi diperlukan. Tahap prerender akan menghasilkan shell statis, dan pengembang dapat mengembangkannya lebih lanjut menggunakan `'use cache'`.
- `getStaticProps` dengan `revalidate` setara dengan `'use cache'` menggunakan `cacheLife`.
- `getStaticPaths` setara dengan `generateStaticParams`.

### **8. Langkah Selanjutnya (Next Steps)**

Untuk mempelajari lebih lanjut mengenai ISR dengan Cache Components, terdapat beberapa dokumentasi yang dapat dipelajari:

- [Caching with Cache Components](https://nextjs.org/docs/app/guides/caching?utm_source=chatgpt.com) untuk memahami keseluruhan model caching.
- [generateStaticParams](https://nextjs.org/docs/app/api-reference/functions/generate-static-params?utm_source=chatgpt.com) untuk mengatur kombinasi parameter yang akan melalui proses prerender.
- [loading.tsx](https://nextjs.org/docs/app/api-reference/file-conventions/loading?utm_source=chatgpt.com) untuk menyediakan tampilan skeleton pada App Shell.
- [Streaming](https://nextjs.org/docs/app/guides/streaming?utm_source=chatgpt.com) untuk mempelajari cara menampilkan antarmuka secara bertahap ketika data tersedia.
- [Self-hosting](https://nextjs.org/docs/app/guides/self-hosting?utm_source=chatgpt.com) untuk mempertahankan ISR `cacheHandler` yang sudah ada bersama `cacheHandlers` untuk `'use cache'`.

## **Attribute**

- `cacheComponents`: Konfigurasi untuk mengaktifkan Cache Components pada Next.js.
- `partialPrefetching`: Konfigurasi untuk mengaktifkan Partial Prefetching.
- `prefetch`: Properti pada `<Link>` yang mengatur proses prefetch halaman. Dokumentasi menggunakan `prefetch={true}` untuk memulai pembaruan route yang belum terdaftar sebelum pengguna mengeklik tautan.
- `generateStaticParams`: Fungsi untuk menentukan nilai parameter route yang akan melalui proses prerender.
- `params`: Parameter dinamis yang digunakan untuk menentukan kategori atau produk pada suatu route.
- `<Suspense>`: Komponen React yang digunakan untuk menentukan batas tampilan fallback selama proses rendering berlangsung.
- `loading.tsx`: File konvensi Next.js yang menyediakan tampilan loading dan dapat digunakan sebagai pengganti `<Suspense>` pada JSX.
- `'use cache'`: Direktif yang digunakan untuk menyimpan hasil fungsi atau data dalam cache.
- `cacheLife`: Fungsi yang digunakan untuk mengatur masa berlaku cache dalam pendekatan Cache Components.
- `cookies()`: Request-time API untuk mengakses cookie pada permintaan.
- `headers()`: Request-time API untuk mengakses header permintaan.
- `navigation()`: Fungsi yang digunakan sebelum mengakses Request-time API agar komponen tetap berada di luar proses prefetch statis.
- `ensureStatic = 'navigation'`: Pengaturan untuk membuat permintaan pertama menunggu sampai halaman statis selesai dibuat.
- `fallback: true`: Pengaturan pada Pages Router yang dipetakan ke Cache Components dengan Partial Prefetching.
- `fallback: 'blocking'`: Pengaturan pada Pages Router yang dipetakan ke Cache Components tanpa Partial Prefetching.
- `router.isFallback`: Properti Pages Router yang tidak lagi diperlukan dalam pendekatan Cache Components.
- `getStaticProps`: Fungsi Pages Router yang memiliki padanan penggunaan `'use cache'` dengan `cacheLife`.
- `getStaticPaths`: Fungsi Pages Router yang memiliki padanan berupa `generateStaticParams`.
- `cacheHandler`**&#x20;dan&#x20;**`cacheHandlers`: Konfigurasi yang berkaitan dengan penanganan cache, termasuk penggunaan ISR dan `'use cache'`.

## **Example**

### **Code Snippet 1**

**Konfigurasi Cache Components dan Partial Prefetching**

Contoh ini merupakan konfigurasi langsung dari dokumentasi untuk mengaktifkan `cacheComponents` dan `partialPrefetching` pada proyek Next.js.

**File:&#x20;**`next.config.ts`

```typescript
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
}

export default nextConfig
```

### **Code Snippet 2**

**Penerapan Layout Kategori dengan Tampilan Loading**

Contoh ini menggunakan struktur `CategoryLayout` dari dokumentasi. Penyesuaian dilakukan pada teks fallback menjadi `Loading category...`, sedangkan proses pengambilan kategori dan penggunaan `generateStaticParams` tetap mengikuti kode sumber.

**File:&#x20;**`app/[category]/layout.tsx`

```typescript
import Link from 'next/link'
import { Suspense } from 'react'
import { getCategory, getTopCategories } from '../lib/data'

export async function generateStaticParams() {
  const categories = await getTopCategories()
  return categories.map((c) => ({ category: c.slug }))
}

async function CategoryHeader({
  params,
}: Pick<LayoutProps<'/[category]'>, 'params'>) {
  const { category } = await params
  const data = await getCategory(category)

  return (
    <div>
      <Link href="/">&larr; All categories</Link>
      <h1>{data?.name ?? 'Category'}</h1>
      {data?.description && <p>{data.description}</p>}
    </div>
  )
}

export default function CategoryLayout(props: LayoutProps<'/[category]'>) {
  return (
    <div>
      <Suspense fallback={<div>Loading category...</div>}>
        <CategoryHeader params={props.params} />
      </Suspense>
      {props.children}
    </div>
  )
}
```

### **Code Snippet 3**

**Penerapan Halaman Detail Produk dengan Prefetch**

Contoh ini menggunakan kode halaman detail produk dari dokumentasi. Penyesuaian dilakukan pada teks fallback menjadi `Loading item...`. Penggunaan `generateStaticParams`, `ProductDetails`, dan `prefetch={true}` tetap mengikuti struktur sumber.

**File:&#x20;**`app/[category]/[product]/page.tsx`

```typescript
import { Suspense } from 'react'
import Link from 'next/link'
import { getProduct, getPopularProducts } from '../../lib/data'

export async function generateStaticParams({
  params,
}: {
  params: { category: string }
}) {
  const products = await getPopularProducts(params.category)
  return products.map((p) => ({ product: p.slug }))
}

async function ProductDetails(props: PageProps<'/[category]/[product]'>) {
  const { category, product } = await props.params
  const data = await getProduct(category, product)

  if (!data) {
    return <p>Product not found.</p>
  }

  return (
    <>
      <Link href={`/${category}`} prefetch={true}>
        &larr; Back to products
      </Link>
      <h2>{data.name}</h2>
      <p>${data.price}</p>
      <p>{data.description}</p>
    </>
  )
}

export default function ProductPage(props: PageProps<'/[category]/[product]'>) {
  return (
    <div>
      <Suspense fallback={<div>Loading item...</div>}>
        <ProductDetails {...props} />
      </Suspense>
    </div>
  )
}
```

### **Code Snippet 4**

**Penerapan Pengambilan Data Kategori dan Produk**

Contoh ini menggunakan fungsi pembantu pengambilan data dari dokumentasi. Penyesuaian dilakukan pada jumlah kategori yang diambil, dari dua menjadi tiga kategori melalui `slice(0, 3)`. Fungsi lainnya tetap mengikuti struktur kode sumber.

**File:&#x20;**`app/lib/data.ts`

```typescript
'use cache'

const API = 'https://next-recipe-api.vercel.dev'

export async function getCategory(slug: string) {
  const res = await fetch(`${API}/categories/${slug}`)
  if (!res.ok) return null
  return res.json()
}

export async function getProduct(category: string, slug: string) {
  const res = await fetch(`${API}/products/${category}/${slug}`)
  if (!res.ok) return null
  return res.json()
}

export async function getTopCategories() {
  const res = await fetch(`${API}/categories`)
  const categories = await res.json()
  return categories.slice(0, 3)
}

export async function getPopularProducts(category: string) {
  const res = await fetch(`${API}/products?category=${category}`)
  const products = await res.json()
  return products.slice(0, 1)
}
```

### **Code Snippet 5**

**Penerapan Pengambilan Lebih Banyak Produk Populer**

Contoh ini menggunakan fungsi `getPopularProducts` dari dokumentasi. Penyesuaian dilakukan pada jumlah produk yang diambil, dari satu menjadi dua produk melalui `slice(0, 2)`. Fungsi lainnya tetap mengikuti kode sumber.

**File:&#x20;**`app/lib/data.ts`

```typescript
'use cache'

const API = 'https://next-recipe-api.vercel.dev'

export async function getCategory(slug: string) {
  const res = await fetch(`${API}/categories/${slug}`)
  if (!res.ok) return null
  return res.json()
}

export async function getProduct(category: string, slug: string) {
  const res = await fetch(`${API}/products/${category}/${slug}`)
  if (!res.ok) return null
  return res.json()
}

export async function getTopCategories() {
  const res = await fetch(`${API}/categories`)
  const categories = await res.json()
  return categories.slice(0, 2)
}

export async function getPopularProducts(category: string) {
  const res = await fetch(`${API}/products?category=${category}`)
  const products = await res.json()
  return products.slice(0, 2)
}
```

## **Security and Privacy**

Dokumentasi ini tidak membahas aspek keamanan dan privasi secara khusus. Pembahasan utamanya berfokus pada proses prerender, caching, Partial Prefetching, serta pembaruan halaman melalui Incremental Static Regeneration.

## **Technical Summary**

- ISR dengan Cache Components memungkinkan route yang belum dicantumkan saat build dibuat sesuai permintaan.
- `cacheComponents` dan `partialPrefetching` digunakan untuk mengaktifkan fitur terkait.
- `generateStaticParams` menentukan parameter route yang akan melalui proses prerender.
- App Shell menyimpan bagian halaman yang bersifat umum dan dapat digunakan kembali.
- `<Suspense>` digunakan untuk menampilkan fallback ketika konten berdasarkan parameter URL belum selesai dirender.
- Partial Prefetching memungkinkan fallback ditampilkan terlebih dahulu sambil proses rendering berlangsung di latar belakang.
- `'use cache'` digunakan pada fungsi pembantu pengambilan data agar hasilnya dapat dimasukkan ke dalam shell statis.
- Next.js menyimpan hasil route yang telah diperbarui agar dapat digunakan pada kunjungan berikutnya.
- `prefetch={true}` memungkinkan proses pembaruan route dimulai sebelum pengguna mengeklik tautan.
- `ensureStatic = 'navigation'` membuat permintaan pertama menunggu sampai hasil statis selesai dibuat.
- `generateStaticParams` menjadi padanan `getStaticPaths` ketika berpindah dari Pages Router ke Cache Components.

## **Specifications**

- **Framework:** Next.js.
- **Arsitektur:** App Router.
- **Fitur utama:** Incremental Static Regeneration (ISR) dengan Cache Components.
- **Bahasa pemrograman:** TypeScript dan TSX.
- **Konfigurasi utama:** `cacheComponents` dan `partialPrefetching`.
- **Konfigurasi proyek:** `next.config.ts`.
- **Direktif caching:** `'use cache'`.
- **Fungsi utama:** `generateStaticParams`, `cacheLife`, `cookies()`, `headers()`, dan `navigation()`.
- **Komponen React:** `<Suspense>` dan `<Link>`.
- **File konvensi Next.js:** `loading.tsx`.
- **Perintah build:** `next build`.
- **API yang digunakan dalam contoh:** Recipe API (`https://next-recipe-api.vercel.dev`).
- **Versi Next.js:** Fitur App Shell untuk parameter yang belum terdaftar mulai tersedia pada Next.js 16.3. Dokumentasi yang digunakan menampilkan versi terbaru Next.js 16.5.3.

## **Compatibility**

### **1. App Router dan Cache Components**

- Materi ini ditujukan untuk penggunaan App Router.
- Cache Components digunakan untuk mengatur proses caching dan prerender.
- `cacheComponents` dan `partialPrefetching` perlu diaktifkan melalui `next.config`.

### **2. Pages Router**

- `fallback: true` pada `getStaticPaths` memiliki padanan berupa Cache Components dengan Partial Prefetching.
- `fallback: 'blocking'` memiliki padanan berupa Cache Components tanpa Partial Prefetching.
- `router.isFallback` tidak lagi diperlukan.
- `getStaticProps` dengan `revalidate` memiliki padanan berupa `'use cache'` dengan `cacheLife`.
- `getStaticPaths` memiliki padanan berupa `generateStaticParams`.

### **3. React Components**

- `<Suspense>` digunakan untuk menentukan batas tampilan fallback.
- `<Link>` digunakan untuk navigasi antarrute dan mendukung konfigurasi `prefetch`.
- `loading.tsx` dapat digunakan sebagai alternatif `<Suspense>` untuk menampilkan tampilan loading pada batas segmen route.

### **4. Request-time API**

- `cookies()` dan `headers()` merupakan Request-time API.
- Komponen yang mengakses API tersebut perlu ditempatkan di dalam `<Suspense>`.
- `navigation()` dapat digunakan sebelum akses Request-time API untuk menjaga komponen tetap berada di luar proses prefetch statis.

### **5. Cache dan ISR**

- `'use cache'` digunakan untuk menyimpan hasil fungsi dan data dalam cache.
- `cacheLife` digunakan untuk mengatur masa berlaku cache.
- `cacheHandler` yang sudah digunakan untuk ISR dapat dipertahankan bersama `cacheHandlers` untuk `'use cache'` pada konfigurasi self-hosting.

## **Reference**

Vercel. (2026, November 23). *Incremental Static Regeneration with Cache Components*. Next.js Documentation. [https://nextjs.org/docs/app/guides/incremental-static-regeneration-cache-components](https://nextjs.org/docs/app/guides/incremental-static-regeneration-cache-components?utm_source=chatgpt.com).
