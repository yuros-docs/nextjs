---
date: 2026-12-28T11:05:00+07:00
title: Draft Mode
group: Next.js
sorts: 40
terms: programming
owner: Rafli Fajri Susanto - 1251170116
description: Dokumentasi mengenai penggunaan Draft Mode pada Next.js yang membahas pengaktifan mode pratinjau konten, pembuatan Route Handler, pengamanan akses menggunakan secret token, penampilan konten draf terbaru, indikator pratinjau, serta penggunaan Draft Mode dengan Cache Components dan endpoint CMS terpisah.
---

## **General**

Draft Mode merupakan fitur Next.js yang memungkinkan editor melihat tampilan konten yang masih berupa draf atau sedang dalam proses pengerjaan tanpa harus menunggu proses revalidasi.

Ketika Draft Mode diaktifkan, konten yang tersimpan dalam cache atau telah melalui proses prerendering akan dilewati. Selanjutnya, konten akan diambil secara langsung dari sumber aslinya. Sementara itu, pengunjung lain tetap dapat melihat versi halaman yang tersimpan dalam cache atau telah melalui proses prerendering.

Kode pengambilan data (*data fetching*) tidak perlu diubah apabila CMS menyajikan konten draf dan konten yang telah dipublikasikan melalui URL yang sama. Namun, apabila CMS menggunakan URL berbeda untuk konten draf, diperlukan penyesuaian pada URL `fetch` berdasarkan status Draft Mode.

### **What Draft Mode Does**

Ketika Draft Mode diaktifkan pada suatu permintaan, terdapat beberapa perubahan pada proses pengambilan dan penyajian data:

- Pemanggilan `fetch()` akan melewati Next.js fetch cache dan langsung mengambil data melalui jaringan.
- Komponen dan fungsi yang berada di dalam `'use cache'` akan dijalankan kembali pada setiap permintaan. Hasilnya tidak akan disimpan ke dalam cache.
- `unstable_cache` juga akan melewati proses pembacaan dan penulisan cache dengan cara yang sama.
- Halaman akan dikecualikan dari ISR response cache dan disajikan menggunakan header `Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate`.

Pengaruh tersebut tetap berlaku, baik halaman dibuat secara statis, disajikan dari cache, maupun diperbarui melalui ISR.

### **What This Guide Covers**

Panduan ini menggunakan asumsi bahwa headless CMS yang digunakan mendukung pengaturan URL pratinjau (*preview URL*). Sebagian besar CMS telah menyediakan kemampuan tersebut.

Ketika editor mengeklik tombol Preview, CMS akan membuka URL seperti berikut pada tab baru:

```plaintext
/api/draft?secret=XXX&slug=/posts/foo
```

Pada URL tersebut, `secret` merupakan token bersama yang digunakan untuk mengamankan akses, sedangkan `slug` merupakan jalur halaman yang ingin ditampilkan.

Aplikasi Next.js kemudian memvalidasi secret, mengaktifkan Draft Mode, dan mengarahkan pengguna ke halaman sesuai slug yang diberikan.

Berdasarkan alur tersebut, terdapat empat tahapan utama yang dibahas dalam dokumentasi:

1. Membuat Route Handler yang mengaktifkan Draft Mode dengan mengatur cookie.
2. Mengamankan Route Handler menggunakan secret bersama dan slug dari CMS.
3. Menampilkan halaman yang mengambil konten draf terbaru.
4. Menampilkan banner pratinjau beserta formulir untuk keluar dari Draft Mode.

Selain itu, terdapat dua pembahasan tambahan yang disesuaikan dengan konfigurasi aplikasi:

- **Draft Mode with Cache Components:** Membahas cara menampilkan status pratinjau dari dalam cakupan `'use cache'`.
- **When Your CMS Uses a Separate Draft Endpoint:** Membahas cara menentukan URL `fetch` berdasarkan nilai `isEnabled`.

**Ketentuan penggunaan metode HTTP:**

Metode `GET` ditujukan untuk operasi yang aman dan hanya membaca data. Operasi yang memengaruhi permintaan berikutnya, seperti mengaktifkan Draft Mode melalui cookie, sebaiknya menggunakan `POST`.

Namun, Route Handler untuk mengaktifkan Draft Mode menggunakan `GET` karena integrasi pratinjau CMS diasumsikan membuka URL melalui tab browser baru sehingga menghasilkan permintaan `GET`.

Sementara itu, proses keluar dari Draft Mode pada langkah keempat menggunakan `POST`, baik melalui Server Action maupun Route Handler dengan metode `POST`.

### **Step 1: Create a Route Handler**

Tahap pertama adalah membuat Route Handler yang bertugas mengatur cookie Draft Mode. Nama file dapat disesuaikan, salah satu contohnya adalah `app/api/draft/route.ts`.

Route Handler menggunakan fungsi `draftMode` yang diimpor dari `next/headers`. Selanjutnya, fungsi `draft.enable()` digunakan untuk mengaktifkan Draft Mode.

Ketika `draft.enable()` dijalankan, Next.js akan mengatur cookie bernama `__prerender_bypass`. Permintaan berikutnya yang membawa cookie tersebut akan melewati seluruh lapisan cache yang telah dijelaskan sebelumnya.

Pengujian dapat dilakukan secara manual dengan mengunjungi `/api/draft`, kemudian membuka Developer Tools pada browser dan memeriksa header respons `Set-Cookie`.

Namun, pada tahap ini Route Handler masih bersifat publik. Artinya, siapa pun yang mengakses `/api/draft` dapat mengaktifkan Draft Mode untuk dirinya sendiri. Oleh karena itu, diperlukan pengamanan menggunakan secret bersama agar hanya CMS yang dapat memanggilnya.

### **Step 2: Access the Route Handler from Your Headless CMS**

Tahap kedua adalah menghubungkan Route Handler dengan headless CMS secara aman.

Langkah-langkah berikut mengasumsikan bahwa headless CMS mendukung pengaturan URL draf khusus. Apabila tidak mendukungnya, metode ini tetap dapat digunakan untuk mengamankan URL draf, tetapi URL tersebut harus dibuat dan diakses secara manual. Langkah penerapannya dapat berbeda sesuai dengan CMS yang digunakan.

Untuk mengakses Route Handler secara aman, lakukan beberapa langkah berikut:

1. Buat sebuah token rahasia menggunakan generator token yang tersedia. Secret ini hanya boleh diketahui oleh aplikasi Next.js dan headless CMS yang digunakan.
2. Apabila headless CMS mendukung pengaturan URL draf khusus, tentukan URL draf dengan asumsi Route Handler berada di `app/api/draft/route.ts`.

   Contoh format URL:
   ```plaintext
   https://<your-site>/api/draft?secret=<token>&slug=<path>
   ```
   Keterangan:
   - `<your-site>` diganti dengan domain deployment aplikasi.
   - `<token>` diganti dengan secret token yang telah dibuat.
   - `<path>` diisi dengan jalur halaman yang ingin ditampilkan.

   Sebagai contoh, apabila ingin melihat halaman `/posts/one`, tambahkan `&slug=/posts/one` pada URL.

   Headless CMS juga dapat menyediakan variabel yang memungkinkan nilai `<path>` ditentukan secara dinamis berdasarkan data CMS, seperti berikut:
   ```plaintext
   &slug=/posts/{entry.fields.slug}
   ```
3. Pada Route Handler, lakukan pemeriksaan terhadap kesesuaian secret dan keberadaan parameter `slug`. Apabila salah satunya tidak sesuai atau tidak tersedia, permintaan harus ditolak.

   Selanjutnya, jalankan `draft.enable()` untuk mengatur cookie, kemudian arahkan browser ke jalur yang ditentukan berdasarkan slug.

   Sebelum mengaktifkan Draft Mode, pastikan slug tersebut benar-benar tersedia di CMS dengan mengambil data menggunakan `getPostBySlug(slug)`.

   Setelah proses berhasil, browser akan diarahkan ke jalur halaman yang dituju dengan cookie Draft Mode yang sudah diatur.

### **Step 3: Preview the Draft Content**

Karena Draft Mode secara otomatis melewati cache, halaman tidak perlu memeriksa apakah Draft Mode sedang aktif untuk mendapatkan konten terbaru. Pengambilan data dapat dilakukan seperti biasanya.

Sebagai contoh, fungsi `getPost()` digunakan untuk mengambil data postingan berdasarkan slug melalui `fetch()`.

Selanjutnya, komponen `Page` menerima parameter `slug`, mengambil data postingan, kemudian menampilkan judul dan isi konten melalui properti `post.title` dan `post.content`.

Ketika cookie Draft Mode tersedia, pemanggilan `fetch()` akan melewati Next.js fetch cache dan langsung mengambil konten draf terbaru dari CMS.

Sebaliknya, ketika cookie tidak tersedia, permintaan yang sama dapat dilayani melalui cache seperti biasanya.

Apabila CMS menggunakan URL berbeda untuk konten draf, bukan menyajikan konten draf dan publikasi melalui endpoint yang sama, pengambilan data perlu disesuaikan dengan status Draft Mode.

### **Step 4: Show a Preview Indicator**

Nilai `isEnabled` digunakan sebagai penanda bagi editor untuk memastikan bahwa halaman yang sedang dilihat merupakan konten draf.

Salah satu penerapannya adalah membuat banner yang menunjukkan bahwa pratinjau sedang aktif sekaligus menyediakan cara untuk keluar dari Draft Mode.

Indikator tersebut sebaiknya ditampilkan melalui root layout agar dapat muncul pada setiap halaman pratinjau.

Untuk membuatnya, fungsi `draftMode()` digunakan untuk memperoleh nilai `isEnabled`. Apabila Draft Mode tidak aktif, komponen akan mengembalikan `null` sehingga banner tidak ditampilkan.

Ketika Draft Mode aktif, banner akan menampilkan informasi bahwa mode pratinjau sedang digunakan dan menyediakan tombol Exit preview.

Proses keluar dilakukan melalui fungsi `exitPreview()` yang menggunakan direktif `'use server'`. Fungsi tersebut menjalankan `draft.disable()` untuk menonaktifkan Draft Mode, kemudian mengarahkan pengguna kembali ke halaman utama menggunakan `redirect('/')`.

Proses keluar dari Draft Mode juga dapat menggunakan Route Handler dengan metode `GET`. Namun, penggunaan metode `POST` lebih sesuai secara semantik, misalnya melalui formulir yang dikirimkan menggunakan Server Action atau Route Handler dengan metode `POST`.

Apabila tetap menggunakan Route Handler dengan metode `GET`, pemanggilannya harus menggunakan `<form method="GET">`, bukan melalui komponen `<Link>`.

Hal ini karena Next.js secara otomatis melakukan prefetch pada komponen `<Link>`, sehingga cookie dapat dihapus sebelum editor mengeklik tautan tersebut. Berbeda dengan `<Link>`, formulir tidak melalui proses prefetch, terlepas dari metode yang digunakan.

### **Draft Mode with Cache Components**

Nilai `isEnabled` dapat dibaca di dalam cakupan `'use cache'` untuk menampilkan indikator pratinjau dari komponen yang menggunakan cache.

Meskipun berada di dalam cakupan cache, proses pelewatan cache tetap berlaku. Dengan demikian, komponen akan dijalankan kembali menggunakan data terbaru pada setiap permintaan Draft Mode.

Pada penerapannya, fungsi `draftMode()` digunakan untuk memperoleh status Draft Mode. Selanjutnya, nilai `isEnabled` digunakan untuk menentukan apakah indikator pratinjau perlu ditampilkan.

**Ketentuan yang perlu diperhatikan:**

Pemanggilan `draftMode().enable()` dan `draftMode().disable()` tidak dapat dilakukan di dalam cakupan direktif caching. Untuk mengaktifkan atau menonaktifkan Draft Mode, gunakan Route Handler atau Server Action.

### **When Your CMS Uses a Separate Draft Endpoint**

Apabila CMS menyediakan konten draf melalui URL yang berbeda atau membutuhkan kredensial yang berbeda, pengembang dapat mengatur URL `fetch` berdasarkan nilai `isEnabled`.

Pada penerapannya, fungsi `draftMode()` digunakan untuk memperoleh status Draft Mode. Kemudian, nilai `isEnabled` menentukan URL dasar yang akan digunakan.

- Ketika Draft Mode aktif, sistem menggunakan endpoint `https://cms.example.com/preview`.
- Ketika Draft Mode tidak aktif, sistem menggunakan endpoint `https://cms.example.com/published`.

Selanjutnya, URL tersebut digabungkan dengan jalur postingan untuk mengambil data menggunakan `fetch()`.

Proses pelewatan cache tetap berlaku pada kedua kondisi tersebut. Perbedaan URL hanya menentukan sumber data yang digunakan untuk mengambil konten.

### **Next Steps**

Untuk mempelajari lebih lanjut mengenai penggunaan Draft Mode, dokumentasi Next.js menyediakan referensi API berikut:

\- **[draftMode API Reference](https://nextjs.org/docs/app/api-reference/functions/draft-mode?utm_source=chatgpt.com):** Referensi API untuk fungsi `draftMode` yang digunakan dalam mengaktifkan, menonaktifkan, dan memeriksa status Draft Mode.

## **Attribute**

- **Draft Mode:** Fitur Next.js untuk menampilkan konten yang masih berupa draf tanpa menunggu proses revalidasi.
- `draftMode()`**:** Fungsi yang diimpor dari `next/headers` untuk mengakses pengaturan Draft Mode.
- `draft.enable()`**:** Mengaktifkan Draft Mode dan mengatur cookie `__prerender_bypass`.
- `draft.disable()`**:** Menonaktifkan Draft Mode dengan menghapus status cookie yang digunakan.
- `isEnabled`**:** Properti boolean yang menunjukkan apakah Draft Mode sedang aktif.
- `__prerender_bypass`**:** Nama cookie yang digunakan untuk mengaktifkan Draft Mode.
- `fetch()`**:** Fungsi untuk mengambil data dari sumber eksternal. Ketika Draft Mode aktif, pemanggilannya melewati Next.js fetch cache.
- `'use cache'`**:** Direktif untuk mengatur caching pada komponen atau fungsi.
- `unstable_cache`**:** Mekanisme caching yang proses pembacaan dan penulisannya dilewati ketika Draft Mode aktif.
- `Route Handler`**:** Bagian aplikasi yang menangani permintaan HTTP, seperti `GET` dan `POST`.
- `GET`**:** Metode HTTP yang digunakan untuk membaca data dan membuka URL pratinjau dari CMS.
- `POST`**:** Metode HTTP yang lebih sesuai untuk operasi yang mengubah kondisi permintaan berikutnya.
- `secret`**:** Token rahasia bersama antara aplikasi Next.js dan headless CMS untuk mengamankan akses Draft Mode.
- `slug`**:** Parameter yang menunjukkan jalur halaman yang ingin ditampilkan.
- `redirect()`**:** Fungsi dari `next/navigation` untuk mengarahkan pengguna ke halaman tertentu.
- `getPostBySlug()`**:** Fungsi yang digunakan pada contoh dokumentasi untuk memeriksa keberadaan postingan berdasarkan slug.
- `PageProps`**:** Tipe properti halaman yang digunakan untuk memperoleh parameter route.
- `Server Action`**:** Fungsi server yang dapat digunakan untuk menangani operasi, termasuk proses keluar dari Draft Mode.
- `'use server'`**:** Direktif yang digunakan untuk menandai fungsi atau modul yang dijalankan di sisi server.
- `Cache-Control`**:** Header HTTP yang mengatur perilaku caching respons.
- `ISR`**:** Incremental Static Regeneration, mekanisme untuk memperbarui halaman statis secara bertahap.
- `Preview Indicator`**:** Penanda berupa banner yang menunjukkan bahwa editor sedang melihat konten draf.
- `Root Layout`**:** Layout utama yang dapat digunakan untuk menampilkan indikator pratinjau pada setiap halaman.

## **Example**

### **Code Snippet 1 – Mengaktifkan Draft Mode melalui Route Handler**

Contoh ini menggunakan kode yang tersedia secara langsung pada dokumentasi Next.js tanpa mengubah susunan, nilai, maupun menambahkan kode baru.

File: `app/api/draft/route.ts`

```typescript
import { draftMode } from 'next/headers'

export async function GET(request: Request) {
  const draft = await draftMode()
  draft.enable()
  return new Response('Draft mode is enabled')
}
```

**Penerapan:**

Route Handler digunakan untuk mengaktifkan Draft Mode melalui permintaan `GET`. Fungsi `draft.enable()` mengatur cookie `__prerender_bypass`, sehingga permintaan berikutnya dapat melewati lapisan cache Next.js.

### **Code Snippet 2 – Mengamankan Route Handler Menggunakan Secret Token**

Contoh ini menggunakan kode Route Handler dari dokumentasi asli dengan penyesuaian nilai secret token dan slug untuk menunjukkan penerapan pratinjau pada halaman artikel.

File: `app/api/draft/route.ts`

```typescript
import { draftMode } from 'next/headers'
import { redirect } from 'next/navigation'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const secret = searchParams.get('secret')
  const slug = searchParams.get('slug')

  // This secret should only be known to this Route Handler and the CMS
  if (secret !== 'MY_PREVIEW_SECRET' || !slug) {
    return new Response('Invalid token', { status: 401 })
  }

  // Verify the slug exists in the CMS before enabling Draft Mode
  const post = await getPostBySlug(slug)
  if (!post) {
    return new Response('Invalid slug', { status: 401 })
  }

  const draft = await draftMode()
  draft.enable()

  // Redirect to the path from the fetched post, not from searchParams,
  // to avoid open redirect vulnerabilities
  redirect(post.slug)
}
```

**Penerapan:**

Kode ini digunakan untuk mengamankan akses pratinjau artikel. Sistem memeriksa secret token dan memastikan slug tersedia di CMS sebelum mengaktifkan Draft Mode. Jika seluruh pemeriksaan berhasil, pengguna diarahkan ke halaman artikel berdasarkan `post.slug`.

### **Code Snippet 3 – Menampilkan Konten Artikel dalam Draft Mode**

Contoh ini menggunakan struktur kode pengambilan postingan dari dokumentasi asli dengan menyesuaikan jalur endpoint CMS dan komponen halaman untuk menampilkan artikel.

File: `app/posts/[slug]/page.tsx`

```typescript
async function getPost(slug: string) {
  const res = await fetch(`https://cms.example.com/posts/${slug}`)
  return res.json()
}

export default async function Page({ params }: PageProps<'/posts/[slug]'>) {
  const { slug } = await params
  const post = await getPost(slug)

  return (
    <main>
      <h1>{post.title}</h1>
      <article>{post.content}</article>
    </main>
  )
}
```

**Penerapan:**

Kode ini digunakan untuk mengambil dan menampilkan artikel berdasarkan slug. Ketika Draft Mode aktif, `fetch()` akan melewati cache dan mengambil konten terbaru dari CMS. Ketika Draft Mode tidak aktif, permintaan dapat dilayani melalui cache seperti biasa.

### **Code Snippet 4 – Membuat Banner dan Tombol Keluar dari Draft Mode**

Contoh ini menggunakan komponen `PreviewBanner` dari dokumentasi asli dengan menyesuaikan teks indikator pratinjau.

File: `app/preview-banner.tsx`

```typescript
import { draftMode } from 'next/headers'
import { redirect } from 'next/navigation'

async function exitPreview() {
  'use server'
  const draft = await draftMode()
  draft.disable()
  redirect('/')
}

export async function PreviewBanner() {
  const { isEnabled } = await draftMode()
  if (!isEnabled) return null

  return (
    <aside role="status">
      Mode pratinjau sedang aktif.{' '}
      <form action={exitPreview}>
        <button type="submit">Keluar dari pratinjau</button>
      </form>
    </aside>
  )
}
```

**Penerapan:**

Komponen ini digunakan untuk menampilkan banner ketika Draft Mode aktif. Tombol keluar menjalankan Server Action `exitPreview()` yang menonaktifkan Draft Mode dan mengarahkan pengguna kembali ke halaman utama.

### **Code Snippet 5 – Menggunakan Endpoint Berbeda untuk Konten Draf dan Publikasi**

Contoh ini menggunakan fungsi `getPost()` dari bagian *When Your CMS Uses a Separate Draft Endpoint* dengan menyesuaikan alamat endpoint CMS.

File: `app/posts/[slug]/page.tsx`

```typescript
import { draftMode } from 'next/headers'

async function getPost(slug: string) {
  const { isEnabled } = await draftMode()
  const baseUrl = isEnabled
    ? 'https://cms.example.com/preview'
    : 'https://cms.example.com/published'

  const res = await fetch(`${baseUrl}/posts/${slug}`)
  return res.json()
}
```

**Penerapan:**

Kode ini digunakan ketika CMS menyediakan endpoint berbeda untuk konten draf dan konten yang telah dipublikasikan. Properti `isEnabled` menentukan endpoint yang digunakan. Ketika Draft Mode aktif, sistem mengambil data dari endpoint `/preview`, sedangkan ketika tidak aktif, sistem menggunakan endpoint `/published`.

## **Security and Privacy**

Dokumentasi Draft Mode membahas beberapa ketentuan keamanan dan privasi yang perlu diperhatikan dalam penerapannya.

- **Secret Token:** Route Handler harus dilindungi menggunakan secret token yang hanya diketahui oleh aplikasi Next.js dan headless CMS. Hal ini mencegah pihak lain mengakses URL pratinjau secara bebas.
- **Validasi Slug:** Parameter `slug` harus diperiksa keberadaan dan kesesuaiannya dengan data yang tersedia di CMS sebelum Draft Mode diaktifkan.
- **Pencegahan Open Redirect:** Pengalihan halaman harus menggunakan `post.slug` dari data yang telah diambil dan diverifikasi, bukan langsung menggunakan nilai `slug` dari `searchParams`.
- **Pengelolaan Cookie:** Draft Mode menggunakan cookie `__prerender_bypass` untuk mengatur perilaku cache pada permintaan berikutnya.
- **HTTP Method:** Operasi yang mengubah kondisi permintaan berikutnya sebaiknya menggunakan `POST`, sedangkan `GET` ditujukan untuk operasi yang aman dan hanya membaca data.
- **Prefetch pada Link:** Penggunaan `<Link>` untuk keluar dari Draft Mode melalui Route Handler `GET` tidak disarankan karena Next.js melakukan prefetch secara otomatis dan dapat menghapus cookie sebelum pengguna mengeklik tautan.
- **Pemisahan Konten:** Pengunjung biasa tetap dapat melihat konten yang tersimpan dalam cache atau telah melalui proses prerendering, sementara editor yang mengaktifkan Draft Mode memperoleh konten terbaru dari sumber aslinya.
- **Pengelolaan Cache:** Draft Mode melewati berbagai lapisan cache agar konten yang sedang diedit tidak tertukar dengan versi yang telah dipublikasikan.

## **Technical Summary**

- Draft Mode digunakan untuk menampilkan pratinjau konten yang masih berupa draf tanpa menunggu revalidasi.
- Fungsi `draftMode()` diimpor dari `next/headers`.
- `draft.enable()` digunakan untuk mengaktifkan Draft Mode dan mengatur cookie `__prerender_bypass`.
- `draft.disable()` digunakan untuk menonaktifkan Draft Mode.
- `isEnabled` digunakan untuk mengetahui status Draft Mode.
- Draft Mode membuat `fetch()`, `'use cache'`, dan `unstable_cache` melewati mekanisme cache.
- Route Handler digunakan sebagai jalur untuk mengaktifkan Draft Mode melalui permintaan dari CMS.
- Secret token dan slug digunakan untuk mengamankan serta menentukan halaman pratinjau.
- Fungsi `redirect()` digunakan untuk mengarahkan pengguna ke halaman yang telah diverifikasi.
- Data draf dapat ditampilkan menggunakan proses pengambilan data biasa apabila CMS menggunakan endpoint yang sama untuk konten draf dan publikasi.
- Preview Indicator digunakan untuk menunjukkan bahwa editor sedang melihat konten draf.
- Server Action dapat digunakan untuk menonaktifkan Draft Mode melalui formulir.
- Cache Components tetap dapat membaca `isEnabled`, tetapi pengaktifan dan penonaktifan Draft Mode harus dilakukan di luar cakupan caching.
- Apabila CMS menggunakan endpoint berbeda, URL `fetch` dapat ditentukan berdasarkan nilai `isEnabled`.

## **Specifications**

- **Framework:** Next.js.
- **Router:** App Router.
- **Bahasa Pemrograman:** TypeScript dan JavaScript.
- **Runtime:** Server-side.
- **Modul:** `next/headers` dan `next/navigation`.
- **Fungsi utama:** `draftMode()`, `redirect()`, `fetch()`, dan `getPostBySlug()`.
- **Direktif:** `'use cache'` dan `'use server'`.
- **Cookie:** `__prerender_bypass`.
- **HTTP Methods:** GET dan POST.
- **HTTP Header:** `Set-Cookie` dan `Cache-Control`.
- **Caching:** Next.js fetch cache, ISR response cache, Cache Components, dan `unstable_cache`.
- **File Route Handler:** `app/api/draft/route.ts`.
- **File halaman:** `app/posts/[slug]/page.tsx`.
- **File indikator pratinjau:** `app/preview-banner.tsx`.
- **Integrasi eksternal:** Headless CMS yang mendukung pengaturan URL pratinjau.

## **Compatibility**

### **Next.js App Router**

Draft Mode dibahas dalam konteks App Router Next.js. Penerapannya menggunakan Route Handler, komponen halaman, dan fungsi yang tersedia melalui modul Next.js.

### **Headless CMS**

- Mendukung pengaturan URL pratinjau khusus.
- Dapat membuka URL pratinjau melalui tab browser baru.
- Menggunakan secret token bersama dengan aplikasi Next.js.
- Dapat menyajikan konten draf dan publikasi melalui endpoint yang sama maupun endpoint terpisah.
- Apabila tidak mendukung pengaturan URL khusus, URL pratinjau tetap dapat dibuat dan diakses secara manual.

### **Cache Components**

- Draft Mode dapat digunakan bersama `'use cache'`.
- Komponen dan fungsi dalam cakupan caching akan dijalankan kembali pada setiap permintaan Draft Mode.
- Nilai `isEnabled` dapat dibaca di dalam cakupan caching untuk menampilkan indikator pratinjau.
- `draftMode().enable()` dan `draftMode().disable()` tidak dapat dipanggil di dalam cakupan direktif caching.

### **Server Actions dan Route Handlers**

- Server Action dapat digunakan untuk menonaktifkan Draft Mode melalui formulir.
- Route Handler dapat menggunakan metode GET untuk membuka URL pratinjau dari CMS.
- Metode POST lebih sesuai untuk operasi yang mengubah kondisi permintaan berikutnya.
- Apabila menggunakan Route Handler GET untuk keluar dari Draft Mode, pemanggilannya disarankan melalui `<form method="GET">`, bukan `<Link>`.

### **Sistem Caching**

Draft Mode berinteraksi dengan beberapa mekanisme caching Next.js, yaitu:

- Next.js fetch cache.
- Cache Components melalui `'use cache'`.
- `unstable_cache`.
- ISR response cache.

Ketika Draft Mode aktif, seluruh mekanisme tersebut dilewati agar editor memperoleh konten terbaru dari sumber aslinya.

## **Reference**

Vercel. (2026, June 2). *How to preview content with Draft Mode in Next.js*. Next.js Documentation. [https://nextjs.org/docs/app/guides/draft-mode](https://nextjs.org/docs/app/guides/draft-mode?utm_source=chatgpt.com)
