---
date: 2026-12-28T09:00:00+07:00
title: "Production"
group: "nextjs"
sorts: 5
terms: "framework"
owner: Ahlaa Umniyyati
description: "Panduan praktik terbaik dan optimasi aplikasi Next.js sebelum diterapkan ke lingkungan produksi."
---

## General

Production merupakan tahap ketika aplikasi Next.js dipersiapkan dan dijalankan di lingkungan yang digunakan oleh pengguna. Sebelum aplikasi diluncurkan ke lingkungan produksi, terdapat beberapa optimasi dan pola pengembangan yang perlu diperhatikan untuk memperoleh pengalaman pengguna, performa, dan keamanan yang baik.

Next.js menyediakan sejumlah optimasi otomatis yang aktif secara bawaan, sehingga tidak memerlukan konfigurasi tambahan. Selain itu, terdapat rekomendasi yang dapat diterapkan selama proses pengembangan dan pemeriksaan yang perlu dilakukan sebelum aplikasi masuk ke tahap produksi.

## Attribute

### Optimasi Otomatis

Next.js menyediakan beberapa optimasi yang aktif secara bawaan, yaitu:

1. **Server Components:** Komponen Server dijalankan di server dan tidak memerlukan JavaScript untuk proses rendering di sisi klien. Dengan demikian, komponen ini tidak menambah ukuran bundel JavaScript sisi klien. Komponen Klien dapat digunakan ketika aplikasi membutuhkan interaktivitas.
2. **Code-Splitting:** Komponen Server memungkinkan pembagian kode secara otomatis berdasarkan segmen rute. Komponen Klien dan pustaka pihak ketiga juga dapat dimuat secara tertunda apabila diperlukan.
3. **Prefetching:** Ketika tautan menuju rute baru masuk ke area pandang pengguna, Next.js mengambil data rute tersebut di latar belakang. Hal ini membuat navigasi ke rute baru terasa lebih cepat. Prefetching dapat dinonaktifkan apabila diperlukan.
4. **Prerendering:** Next.js melakukan pra-render Komponen Server dan Komponen Klien di server pada waktu build, kemudian menyimpan hasil rendering dalam cache untuk meningkatkan performa. Rute tertentu dapat menggunakan Dynamic Rendering apabila diperlukan.
5. **Caching:** Next.js menyimpan permintaan data, hasil rendering Komponen Server dan Klien, aset statis, serta data lainnya dalam cache. Tujuannya adalah mengurangi jumlah permintaan jaringan ke server, basis data, dan layanan backend. Caching dapat dinonaktifkan apabila diperlukan.

Pengaturan bawaan tersebut bertujuan meningkatkan performa aplikasi serta mengurangi biaya dan jumlah data yang dikirimkan pada setiap permintaan jaringan.

### Rekomendasi Selama Pengembangan

Selain optimasi otomatis, dokumentasi Next.js memberikan rekomendasi selama proses pengembangan yang dikelompokkan ke dalam beberapa bagian:

**1. Routing dan Rendering**

- Gunakan Layout untuk berbagi UI antarhalaman dan mendukung rendering parsial saat navigasi.
- Gunakan komponen `Link` untuk navigasi sisi klien dan prefetching.
- Tangani kesalahan umum dan kesalahan 404 dengan membuat halaman kesalahan khusus.
- Ikuti pola komposisi Komponen Server dan Komponen Klien. Perhatikan penempatan batas `"use client"` agar ukuran bundel JavaScript sisi klien tidak meningkat secara tidak perlu.
- Berikan Komponen Klien hanya properti yang digunakannya karena properti tersebut dikirim ke browser melalui Payload RSC.
- Bungkus komponen yang menggunakan API waktu permintaan, seperti `cookies` dan `searchParams`, di dalam `Suspense` agar bagian rute lainnya tetap dapat di-prerender.

**2. Pengambilan dan Penyimpanan Data**

- Manfaatkan Komponen Server untuk melakukan pengambilan data di server.
- Gunakan Route Handler untuk mengakses sumber daya backend dari Komponen Klien. Hindari memanggil Route Handler dari Komponen Server agar tidak menambah permintaan server.
- Gunakan Loading UI dan React Suspense untuk mengirimkan UI secara bertahap dan mencegah seluruh rute terblokir saat data sedang diambil.
- Lakukan pengambilan data secara paralel apabila sesuai.
- Periksa apakah permintaan data telah disimpan dalam cache dan aktifkan caching apabila diperlukan. Pastikan permintaan yang tidak menggunakan `fetch` juga ditangani caching-nya.
- Gunakan direktori `public` untuk menyimpan aset statis aplikasi, seperti gambar.

**3. UI dan Aksesibilitas**

- Gunakan Server Actions untuk menangani pengiriman formulir, validasi di sisi server, dan penanganan kesalahan.
- Tambahkan `app/global-error.tsx` untuk menyediakan UI cadangan dan pemulihan yang konsisten serta mudah diakses ketika terjadi kesalahan yang tidak tertangani.
- Tambahkan `app/global-not-found.tsx` untuk menampilkan halaman 404 yang mudah diakses pada rute yang tidak cocok.
- Gunakan Font Module untuk mengoptimalkan font, menyimpan file font bersama aset statis, mengurangi permintaan jaringan eksternal, dan mengurangi pergeseran tata letak.
- Gunakan komponen `Image` untuk mengoptimalkan gambar, mencegah pergeseran tata letak, dan menyajikan gambar dalam format modern seperti WebP.
- Gunakan komponen `Script` untuk mengoptimalkan skrip pihak ketiga dengan menunda eksekusinya agar tidak memblokir thread utama.
- Gunakan plugin bawaan `eslint-plugin-jsx-a11y` untuk mendeteksi masalah aksesibilitas sejak awal.

**4. Keamanan**

- Gunakan Tainting untuk mencegah data sensitif terekspos ke klien dengan memberi tanda pada objek data atau nilai tertentu.
- Verifikasi autentikasi dan otorisasi di dalam setiap Server Action. Jangan hanya mengandalkan pemeriksaan pada Proxy, Layout, atau halaman.
- Pindahkan akses basis data ke Data Access Layer yang menggunakan `server-only` dan pertimbangkan pembatasan laju untuk operasi yang membutuhkan banyak sumber daya.
- Pastikan file `.env.*` ditambahkan ke `.gitignore` dan hanya variabel publik yang menggunakan awalan `NEXT_PUBLIC_`.
- Pertimbangkan penggunaan Content Security Policy untuk melindungi aplikasi dari cross-site scripting, clickjacking, dan serangan injeksi kode lainnya.

**5. Metadata dan SEO**

- Gunakan Metadata API untuk menambahkan judul halaman, deskripsi, dan informasi lain yang mendukung Search Engine Optimization (SEO).
- Buat gambar Open Graph (OG) agar halaman siap dibagikan melalui media sosial.
- Sediakan sitemap dan file robots untuk membantu mesin pencari melakukan crawling dan mengindeks halaman.

**6. Type Safety**

Gunakan TypeScript dan TypeScript Plugin untuk meningkatkan keamanan tipe serta membantu mendeteksi kesalahan sejak awal proses pengembangan.

## Example

### Code Snippet 1 – Menggunakan Server Components

Contoh ini digunakan untuk menampilkan daftar buku dengan mengambil data dari server. Server Components memungkinkan proses pengambilan data dilakukan tanpa harus memindahkan seluruh proses ke browser.

```tsx

async function getBooks() {
  const response = await fetch(
    'https://fakestoreapi.com/products'
  );

  return response.json();
}

export default async function BooksPage() {
  const books = await getBooks();

  return (
    <main>
      <h1>Daftar Buku</h1>

      {books.map((book: { id: number; title: string }) => (
        <p key={book.id}>{book.title}</p>
      ))}
    </main>
  );
}
```
Penjelasan: Fungsi getBooks() mengambil data dari API menggunakan fetch(). Data tersebut kemudian ditampilkan melalui Server Component sehingga proses pengambilan data dilakukan di sisi server.

### Code Snippet 2 – Menggunakan Client-side Navigation dan Prefetching

Contoh ini digunakan pada menu navigasi website. Ketika tautan menuju halaman katalog terlihat di viewport, Next.js dapat melakukan prefetch secara otomatis pada lingkungan production.

```tsx

import Link from 'next/link';

export default function HomePage() {
  return (
    <main>
      <h1>Halaman Utama</h1>

      <Link href="/catalog">
        Lihat Katalog
      </Link>
    </main>
  );
}
```
Penjelasan: Komponen Link digunakan untuk berpindah dari halaman utama menuju halaman katalog. Next.js dapat mengambil data route tujuan terlebih dahulu melalui prefetching sehingga proses navigasi terasa lebih cepat.

### Code Snippet 3 – Menerapkan Lazy Loading

Contoh ini digunakan untuk memuat komponen grafik hanya ketika dibutuhkan. Teknik ini membantu mengurangi kode JavaScript yang harus dimuat pada awal halaman.

```tsx

import dynamic from 'next/dynamic';

const Chart = dynamic(() => import('./Chart'));

export default function HomePage() {
  return (
    <main>
      <h1>Dashboard Statistik</h1>
      <Chart />
    </main>
  );
}
```
Penjelasan: Fungsi dynamic() digunakan untuk memuat komponen Chart secara terpisah. Dengan demikian, kode komponen tersebut tidak harus dimasukkan ke dalam bundle awal halaman.

### Code Snippet 4 – Mengoptimalkan Gambar Menggunakan Image

Contoh ini digunakan untuk menampilkan gambar pada halaman galeri perpustakaan. Next.js menyediakan komponen Image untuk membantu mengoptimalkan gambar yang digunakan dalam aplikasi.

```tsx

import Image from 'next/image';

export default function HomePage() {
  return (
    <main>
      <h1>Galeri Perpustakaan</h1>

      <Image
        src="/library.jpg"
        alt="Ruangan perpustakaan"
        width={600}
        height={400}
      />
    </main>
  );
}
```
Penjelasan: Komponen Image membantu mengoptimalkan gambar, termasuk ukuran dan format penyajiannya. File library.jpg harus tersedia di dalam folder public agar dapat ditampilkan.

### Code Snippet 5 – Mengatur Metadata untuk SEO

Contoh ini digunakan untuk memberikan judul dan deskripsi pada halaman website. Informasi metadata membantu mesin pencari memahami isi halaman.

```tsx

import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Perpustakaan Digital',
  description: 'Temukan berbagai koleksi buku secara online.',
};

export default function HomePage() {
  return (
    <main>
      <h1>Perpustakaan Digital</h1>
      <p>Temukan koleksi buku favoritmu.</p>
    </main>
  );
}
```
Penjelasan: Objek metadata digunakan untuk menentukan judul dan deskripsi halaman. Next.js akan menghasilkan informasi tersebut pada bagian metadata HTML sehingga dapat membantu proses pengenalan halaman oleh mesin pencari.

## Security and Privacy

Dokumentasi menekankan beberapa praktik untuk menjaga keamanan aplikasi dan mencegah data sensitif terekspos:

1. **Tainting:** Beri tanda pada objek data atau nilai tertentu agar data sensitif tidak terekspos ke sisi klien.
2. **Autentikasi dan Otorisasi Server Actions:** Lakukan pemeriksaan autentikasi dan otorisasi di dalam setiap Server Action. Pemeriksaan pada Proxy, Layout, atau halaman saja tidak cukup.
3. **Data Access Layer:** Tempatkan akses basis data pada lapisan akses data yang menggunakan `server-only` agar akses tersebut tetap berada di sisi server.
4. **Rate Limiting:** Pertimbangkan pembatasan laju untuk operasi yang membutuhkan banyak sumber daya.
5. **Environment Variables:** Masukkan file `.env.*` ke dalam `.gitignore`. Hanya variabel yang memang bersifat publik yang boleh menggunakan awalan `NEXT_PUBLIC_`.
6. **Content Security Policy:** Pertimbangkan penerapan kebijakan keamanan konten untuk membantu melindungi aplikasi dari cross-site scripting, clickjacking, dan serangan injeksi kode lainnya.

## Technical Summary

Persiapan aplikasi Next.js sebelum produksi dapat dirangkum ke dalam tiga tahap berikut:

**1. Selama Pengembangan**

Terapkan rekomendasi pada routing dan rendering, pengambilan serta penyimpanan data, UI dan aksesibilitas, keamanan, metadata dan SEO, serta type safety. Periksa pula penggunaan Komponen Server dan Komponen Klien, penempatan batas `"use client"`, dan pemanfaatan caching.

**2. Sebelum Masuk Produksi**

Jalankan perintah `next build` untuk membangun aplikasi secara lokal dan mendeteksi kesalahan build. Setelah itu, jalankan `next start` untuk mengukur performa aplikasi dalam lingkungan yang menyerupai produksi.

**3. Pemeriksaan Performa**

- Jalankan Lighthouse dalam mode penyamaran untuk memahami pengalaman pengguna dan menemukan area yang perlu ditingkatkan.
- Padukan hasil pengujian simulasi Lighthouse dengan data lapangan, seperti Core Web Vitals.
- Gunakan hook `useReportWebVitals` untuk mengirim data Core Web Vitals ke alat analitik.
- Gunakan plugin `@next/bundle-analyzer` untuk menganalisis ukuran bundel JavaScript serta menemukan modul dan dependensi berukuran besar.
- Gunakan alat seperti Import Cost, Package Phobia, Bundle Phobia, dan bundlejs untuk memahami dampak penambahan dependensi baru.

## Specifications

| Komponen atau Fitur | Fungsi dalam Optimasi Produksi |
|---|---|
| Server Components | Menjalankan komponen di server tanpa menambahkan JavaScript untuk rendering di sisi klien. |
| Code-Splitting | Membagi kode berdasarkan segmen rute. |
| Prefetching | Mengambil rute di latar belakang sebelum pengguna melakukan navigasi. |
| Prerendering | Menghasilkan tampilan halaman di server pada waktu build dan menyimpan hasilnya dalam cache. |
| Caching | Mengurangi permintaan jaringan ke server, basis data, dan layanan backend. |
| Layout dan `Link` | Mendukung penggunaan UI bersama, navigasi sisi klien, dan prefetching. |
| `Suspense` dan Loading UI | Mengirimkan UI secara bertahap ketika data sedang diambil. |
| Server Actions | Menangani pengiriman formulir, validasi sisi server, serta pemeriksaan autentikasi dan otorisasi. |
| Font Module, `Image`, dan `Script` | Mengoptimalkan font, gambar, dan skrip pihak ketiga. |
| Metadata API | Mengelola metadata halaman untuk SEO. |
| TypeScript dan TS Plugin | Meningkatkan keamanan tipe dan membantu mendeteksi kesalahan. |
| `next build` | Membangun aplikasi dan mendeteksi kesalahan build. |
| `next start` | Menjalankan aplikasi untuk pengukuran dalam lingkungan yang menyerupai produksi. |
| Lighthouse | Menguji pengalaman pengguna dan mengidentifikasi area peningkatan. |
| `useReportWebVitals` | Mengirim data Core Web Vitals ke alat analitik. |
| `@next/bundle-analyzer` | Menganalisis ukuran bundel JavaScript dan dependensinya. |

## Compability

Rekomendasi produksi Next.js berkaitan dengan berbagai fitur dan teknologi pendukung berikut:

| Teknologi atau Fitur | Kegunaan atau Hubungan | Penerapan dalam Materi |
|---|---|---|
| React Server Components | Rendering dan pengambilan data di sisi server. | Digunakan secara bawaan oleh Next.js dan mendukung code-splitting. |
| React Client Components | Menyediakan interaktivitas di sisi klien. | Digunakan ketika aplikasi membutuhkan interaktivitas. |
| React Suspense | Mendukung pengiriman UI secara bertahap. | Membungkus komponen yang menggunakan API waktu permintaan dan membantu mencegah seluruh rute terblokir saat pengambilan data. |
| Route Handlers | Mengakses sumber daya backend. | Digunakan oleh Komponen Klien untuk mengakses backend; tidak disarankan dipanggil dari Komponen Server. |
| Server Actions | Menangani formulir dan validasi di server. | Digunakan untuk pengiriman formulir serta perlu dilengkapi pemeriksaan autentikasi dan otorisasi. |
| TypeScript | Mendukung keamanan tipe. | Digunakan bersama TypeScript Plugin untuk mendeteksi kesalahan lebih awal. |
| ESLint `eslint-plugin-jsx-a11y` | Membantu mendeteksi masalah aksesibilitas. | Digunakan selama pengembangan. |
| Lighthouse dan Core Web Vitals | Mengukur kualitas pengalaman dan performa pengguna. | Lighthouse digunakan untuk pengujian simulasi dan hasilnya dipadukan dengan data lapangan. |
| `@next/bundle-analyzer` | Menganalisis ukuran bundel JavaScript. | Digunakan untuk menemukan modul dan dependensi berukuran besar. |
| Import Cost, Package Phobia, Bundle Phobia, dan bundlejs | Membantu memahami dampak penambahan dependensi. | Digunakan untuk menilai ukuran atau biaya dependensi baru. |

## Reference

Vercel. (n.d.). *How to optimize your Next.js application for production*. Next.js Documentation. https://nextjs.org/docs/app/guides/production-checklist
