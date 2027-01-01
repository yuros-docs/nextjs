---
date : 2026-12-24T09:00:00+07:00
title: Image Optimization
group: Next.Js
sorts: 1
terms: framework
owner: Nabila Aulia
description: Membahas penggunaan komponen Image pada Next.js untuk mengoptimalkan gambar, menjaga kestabilan tata letak, dan mengatur sumber gambar lokal maupun eksternal.
---

## General

Komponen `Image` pada Next.js merupakan pengembangan dari elemen HTML `<img>` yang dirancang untuk meningkatkan pengelolaan dan performa gambar pada halaman web. Komponen ini memiliki beberapa keunggulan, yaitu:

- **Optimasi ukuran gambar:** Next.js secara otomatis menyesuaikan ukuran gambar dengan perangkat yang digunakan. Selain itu, gambar dapat disajikan dalam format modern seperti WebP agar lebih efisien.
- **Menjaga kestabilan tampilan:** Komponen ini membantu mencegah perubahan posisi atau pergeseran tata letak halaman ketika gambar sedang dimuat.
- **Mempercepat pemuatan halaman:** Gambar hanya akan dimuat ketika mulai terlihat pada layar pengguna melalui fitur *lazy loading*. Next.js juga menyediakan pilihan tampilan sementara berupa efek blur sebelum gambar selesai dimuat.a
- **Fleksibilitas penggunaan gambar:** Ukuran gambar dapat disesuaikan sesuai kebutuhan, termasuk untuk gambar yang berasal dari server atau sumber eksternal.

**Penggunaan Komponen Image**

Untuk menggunakan komponen `Image`, langkah pertama yang perlu dilakukan adalah mengimpornya dari `next/image`, kemudian menempatkan komponen tersebut di dalam komponen yang akan digunakan.

Properti `src` digunakan untuk menentukan sumber gambar yang akan ditampilkan. Sumber tersebut dapat berasal dari file gambar yang tersimpan secara lokal maupun dari server atau alamat URL eksternal.

**Gambar Lokal**

File statis, seperti gambar dan font, dapat disimpan di dalam folder `public` yang berada pada direktori utama proyek. File yang tersimpan di folder tersebut bisa digunakan dalam kode dengan memanggil alamat URL yang dimulai dari direktori dasar (`/`).

Jika gambar diimpor secara statis, Next.js akan secara otomatis mengenali ukuran asli gambar, yaitu `width` (lebar) dan `height` (tinggi). Informasi tersebut digunakan untuk menentukan perbandingan ukuran gambar sehingga tata letak halaman tetap stabil dan tidak mengalami pergeseran ketika gambar sedang dimuat.

**Gambar Tanpa Impor Statis**

Jika gambar tidak memungkinkan untuk diimpor secara statis, Anda dapat menggunakan `dynamic import()` di dalam Server Component. Cara ini tetap memungkinkan Next.js memperoleh informasi gambar secara otomatis, seperti ukuran lebar (`width`), tinggi (`height`), serta data gambar buram sementara (`blurDataURL`).

Jika proyek menggunakan pengaturan alias jalur (*path alias*), misalnya `@/`, Anda dapat memanfaatkannya untuk memanggil file atau modul tanpa harus menuliskan alamat direktori relatif secara lengkap.

Jalur yang digunakan harus memiliki awalan tetap, seperti `../content/blog/images/`. Sebaiknya tentukan lokasi file secara spesifik karena semua file yang sesuai dengan awalan tersebut akan dimasukkan ke dalam proses bundling. Dengan membatasi direktori yang digunakan, file yang dapat diakses hanya berasal dari lokasi yang telah ditentukan sehingga input dari luar direktori tersebut tidak dapat mengakses file lain.

**Gambar Jarak Jauh**

Untuk menampilkan gambar yang berasal dari sumber eksternal, Anda dapat memasukkan alamat URL gambar dalam bentuk teks ke properti `src`. Dengan begitu, gambar dari server atau situs lain dapat ditampilkan pada halaman web.

Karena Next.js tidak dapat mengakses file gambar dari server eksternal selama proses pembangunan (*build*), informasi ukuran gambar seperti `width` dan `height` perlu ditentukan secara manual. Anda juga dapat menambahkan `blurDataURL` sebagai tampilan sementara ketika gambar sedang dimuat. Kedua ukuran tersebut berfungsi untuk menentukan rasio aspek gambar agar tata letak halaman tidak bergeser selama proses pemuatan.

Sebagai pilihan lain, Anda dapat menggunakan properti `fill` agar gambar menyesuaikan dan memenuhi ukuran elemen induknya.

Untuk menjaga keamanan penggunaan gambar dari server eksternal, Next.js mengharuskan Anda mengatur daftar pola URL yang diizinkan melalui file `next.config.js`. Pengaturan ini sebaiknya dibuat secara spesifik agar sumber gambar yang tidak dikenal atau berpotensi membahayakan tidak dapat diakses.

## Attribute

| Atribut | Fungsi |
|---|---|
| `src` | Menentukan sumber gambar yang akan ditampilkan, baik dari file lokal maupun URL eksternal. |
| `alt` | Memberikan teks alternatif untuk gambar. |
| `width` | Menentukan lebar gambar. |
| `height` | Menentukan tinggi gambar. |
| `blurDataURL` | Menyediakan data gambar buram yang dapat digunakan sebagai tampilan sementara. |
| `placeholder` | Menentukan tampilan sementara gambar, misalnya menggunakan efek blur. |
| `fill` | Membuat gambar menyesuaikan dan memenuhi ukuran elemen induknya. |
| `remotePatterns` | Mengatur pola URL sumber gambar eksternal yang diizinkan. |
| `protocol` | Menentukan protokol URL yang diizinkan. |
| `hostname` | Menentukan nama host sumber gambar yang diizinkan. |
| `port` | Menentukan port sumber gambar. |
| `pathname` | Menentukan jalur atau lokasi gambar berdasarkan pola URL. |
| `search` | Mengatur bagian query pada URL yang diizinkan. |

## Example

###  code snipet 1 (Menggunakan Komponen Image)

```jsx
import Image from 'next/image'

export default function Page() {
  return <Image src="/cover.png" alt="Cover buku" />
}
```

###  code snipet 2 (Menampilkan Gambar Lokal dari Folder Public)

```jsx
import Image from 'next/image'

export default function Page() {
  return (
    <Image
      src="/library.png"
      alt="Gedung perpustakaan"
      width={600}
      height={600}
    />
  )
}
```

###  code snipet 3 (Menggunakan Impor Gambar Statis)

```jsx
import Image from 'next/image'
import BookImage from './book.png'

export default function Page() {
  return (
    <Image
      src={BookImage}
      alt="Sampul buku"
      // width={600} automatically provided
      // height={600} automatically provided
      // blurDataURL="data:..." automatically provided
      // placeholder="blur" // Optional blur-up while loading
    />
  )
}
```

###  code snipet 4 (Menggunakan Dynamic Import pada Gambar Lokal)

```tsx
import Image from 'next/image'

async function ArticleImage({
  imageFilename,
  alt,
}: {
  imageFilename: string
  alt: string
}) {
  const { default: image } = await import(
    `../content/articles/images/${imageFilename}`
  )
  // image contains width, height, and blurDataURL
  return <Image src={image} alt={alt} />
}
```

###  code snipet 5 (Menampilkan Gambar dari Sumber Eksternal)

```jsx
import Image from 'next/image'

export default function Page() {
  return (
    <Image
      src="https://s3.amazonaws.com/library-assets/book.png"
      alt="Sampul buku koleksi"
      width={600}
      height={600}
    />
  )
}
```

## Security and Privacy

* **Pembatasan Jalur Dynamic Import:** Jalur pemanggilan gambar dinamis wajib memakai awalan direktori yang spesifik (misalnya `../content/blog/images/`). Cara ini membatasi akses file hanya pada folder tersebut agar input dari luar tidak bisa mengakses file lain di dalam proyek.
* **Validasi Sumber Eksternal (`remotePatterns`):** Gambar dari URL eksternal wajib didaftarkan polanya di file `next.config.js` (`protocol`, `hostname`, `port`, dan `pathname`) agar aplikasi hanya memuat gambar dari sumber yang diizinkan dan aman.


## Technical Summary
Komponen `Image` pada Next.js digunakan untuk mengoptimalkan penggunaan gambar pada halaman web. Komponen ini mendukung gambar lokal dan eksternal, impor gambar statis maupun dinamis, serta pengaturan sumber gambar eksternal melalui `remotePatterns`. Penggunaannya juga membantu menjaga kestabilan tata letak selama proses pemuatan gambar.


## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Komponen & Impor | `<Image>` diimpor dari `next/image` |
| Optimasi & Pemuatan | Konversi otomatis ke format modern (WebP), *lazy loading* bawaan, dan efek buram (`placeholder="blur"`, `blurDataURL`) |
| Deteksi Dimensi Otomatis | `width`, `height`, dan `blurDataURL` otomatis terdeteksi pada impor statis dan `dynamic import()` di Server Component |
| Pengaturan Dimensi Manual | Wajib mengisi `width` dan `height` (atau properti `fill`) untuk gambar di folder `public/` dan URL jarak jauh |
| Konfigurasi Gambar Jarak Jauh | Properti `images.remotePatterns` pada file `next.config.js` |

## Compability

| Aspek | Keterangan |
|---|---|
| Lingkungan Eksekusi | Fungsi `dynamic import()` dijalankan di dalam **Server Component**. |

## Reference

Vercel. (2025). Getting started. Next.js. https://nextjs.org/docs/app/getting-started
