---
date : 2026-12-24T09:00:00+07:00
title: Font Optimization
group: Next.Js
sorts: 2
terms: framework
owner: Nabila Aulia
description: Dokumentasi mengenai penggunaan fitur `next/font` untuk mengoptimalkan font, baik dari Google Font maupun file font lokal, agar performa halaman web lebih baik dan privasi pengguna tetap terjaga
---

## General

Modul `next/font` merupakan fitur Next.js yang digunakan untuk mengoptimalkan penggunaan font secara otomatis. Fitur ini dapat mengurangi kebutuhan koneksi ke jaringan eksternal sehingga privasi pengguna lebih terjaga dan performa halaman web menjadi lebih baik.

Next.js menyediakan fitur *self-hosting* bawaan untuk berbagai jenis file font. Dengan fitur ini, file font dapat disimpan dan digunakan langsung melalui aplikasi tanpa bergantung pada server eksternal. Penggunaan font secara langsung juga membantu mencegah pergeseran tata letak ketika halaman dimuat.

Untuk mulai menggunakan `next/font`, impor modul yang sesuai:

- `next/font/local` untuk menggunakan font lokal.
- `next/font/google` untuk menggunakan font dari Google.

Setelah mengimpor modul, panggil fungsi font dengan pengaturan yang diperlukan. Font kemudian dapat diterapkan pada elemen menggunakan properti `className`.

Font akan diterapkan sesuai dengan komponen tempat font tersebut dipasang. Jika ingin menggunakan font yang sama di seluruh halaman aplikasi, letakkan pengaturannya pada *Root Layout* atau tata letak utama aplikasi.

Penggunaan font juga berkaitan dengan masalah *Flash of Unstyled Text* (FOUT), yaitu kondisi ketika teks sementara muncul dengan tampilan yang belum sesuai saat font sedang dimuat. Untuk mencegah kondisi tersebut, Next.js menyediakan fitur pencegahan kedipan sebelum proses hidrasi (*hydration*).

###  Google Font

Next.js memungkinkan berbagai jenis Google Font digunakan dengan menyimpan file font secara langsung di dalam aplikasi (*self-hosting*). File tersebut akan menjadi aset statis dan disajikan melalui domain yang sama dengan aplikasi.

Dengan cara ini, browser pengguna tidak perlu mengirimkan permintaan langsung ke server Google ketika mengunjungi situs web.

Untuk menggunakan Google Font, impor jenis font yang diinginkan melalui modul `next/font/google`, kemudian panggil fungsi font dengan pengaturan yang diperlukan.

Penggunaan *variable font* atau font variabel lebih disarankan karena memberikan performa dan fleksibilitas yang lebih baik. Jika jenis font tersebut tidak tersedia atau tidak dapat digunakan, ketebalan huruf (*font weight*) perlu ditentukan secara manual sesuai kebutuhan.

### Font Lokal

Font lokal merupakan font yang file-nya sudah tersimpan di dalam proyek. Untuk menggunakannya, impor fungsi `localFont` dari modul `next/font/local`, kemudian tentukan lokasi file font melalui properti `src`.

Lokasi file dihitung berdasarkan direktori tempat fungsi tersebut dipanggil. File font dapat disimpan di berbagai bagian proyek, seperti folder `public` atau folder khusus di dalam direktori `app`. Salah satu contohnya adalah menyimpan file font pada folder `app/fonts/`.

Jika ingin menggunakan beberapa file font yang masih termasuk dalam satu keluarga font (*font family*), seluruh file tersebut dapat dimasukkan ke dalam bentuk array pada properti `src`. Setiap file dapat memiliki pengaturan ketebalan huruf (*weight*) dan gaya huruf (*style*) yang berbeda.

## Attribute

| Atribut/Properti | Fungsi                                                                                 |
| ---------------- | -------------------------------------------------------------------------------------- |
| `subsets`        | Menentukan subset karakter yang digunakan pada font, misalnya `latin`.                 |
| `className`      | Menerapkan font pada elemen HTML atau komponen tertentu.                               |
| `weight`         | Menentukan ketebalan huruf yang digunakan, misalnya `400` atau `700`.                  |
| `src`            | Menentukan sumber atau lokasi file font yang digunakan.                                |
| `path`           | Menentukan lokasi file font ketika menggunakan beberapa file dalam satu keluarga font. |
| `style`          | Menentukan gaya huruf, misalnya `normal` atau `italic`.                                |


## Example

###  code snipet 1 (Menggunakan Google Font pada Root Layout)

Font Google dapat diimpor melalui `next/font/google`, kemudian diterapkan pada elemen HTML menggunakan `className`.

```javascript
import { Inter } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
})

export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={inter.className}>
      <body>{children}</body>
    </html>
  )
}
```

###  code snipet 2 (Menggunakan Google Font pada Root Layout)

Contoh berikut menggunakan Google Font lain dengan pengaturan subset karakter yang sama.

```javascript
import { Poppins } from 'next/font/google'

const poppins = Poppins({
  subsets: ['latin'],
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={poppins.className}>
      <body>{children}</body>
    </html>
  )
}
```


###  code snipet 3 (Menentukan Ketebalan Huruf secara Manual)

Jika menggunakan font yang tidak menyediakan *variable font*, ketebalan huruf dapat ditentukan secara manual melalui properti `weight`.

```javascript
import { Open_Sans } from 'next/font/google'

const openSans = Open_Sans({
  weight: '400',
  subsets: ['latin'],
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={openSans.className}>
      <body>{children}</body>
    </html>
  )
}
```

###  code snipet 4 (Menggunakan Satu File Font Lokal)

Untuk menggunakan font lokal, impor `localFont` dari `next/font/local`, kemudian tentukan lokasi file melalui properti `src`.

```javascript
import localFont from 'next/font/local'

const myFont = localFont({
  src: './my-font.woff2',
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={myFont.className}>
      <body>{children}</body>
    </html>
  )
}
```

###  code snipet 5 (Menggunakan Beberapa File dalam Satu Keluarga Font)

Beberapa file font dapat digunakan dalam satu keluarga font dengan memasukkannya ke dalam array pada properti `src`. Setiap file dapat memiliki ketebalan dan gaya huruf yang berbeda.

```javascript
const roboto = localFont({
  src: [
    {
      path: './OpenSans-Regular.woff2',
      weight: '400',
      style: 'normal',
    },
    {
      path: './OpenSans-Italic.woff2',
      weight: '400',
      style: 'italic',
    },
    {
      path: './OpenSans-Bold.woff2',
      weight: '700',
      style: 'normal',
    },
    {
      path: './OpenSans-BoldItalic.woff2',
      weight: '700',
      style: 'italic',
    },
  ],
})
```


## Security and Privacy

Penggunaan `next/font` membantu menjaga privasi pengguna karena file font disimpan langsung di dalam aplikasi melalui fitur *self-hosting*. Khusus untuk Google Font, file font akan disajikan melalui domain yang sama dengan aplikasi sehingga browser tidak perlu mengirimkan permintaan langsung ke server Google ketika pengguna mengakses situs web.

## Technical Summary

Modul `next/font` menyediakan dua cara utama untuk menggunakan font, yaitu melalui Google Font dan font lokal. Google Font diimpor menggunakan `next/font/google`, sedangkan font lokal menggunakan `next/font/local`.

Font dapat diterapkan melalui properti `className`, baik pada komponen tertentu maupun pada *Root Layout* agar digunakan di seluruh halaman aplikasi. Pengaturan font juga dapat mencakup subset karakter, ketebalan, dan gaya huruf.


## Spesifications


| Aspek                | Spesifikasi                                                                                   |
| -------------------- | --------------------------------------------------------------------------------------------- |
| Modul font           | `next/font`                                                                                   |
| Sumber font          | Google Font dan font lokal                                                                    |
| Google Font          | Diimpor melalui `next/font/google`                                                            |
| Font lokal           | Diimpor melalui `next/font/local`                                                             |
| Penyimpanan font     | Menggunakan metode *self-hosting* sehingga file font disimpan dan disajikan melalui aplikasi. |
| Format file lokal    | Contoh yang digunakan dalam sumber adalah `.woff2`.                                           |
| Pengaturan karakter  | Menggunakan properti `subsets`, misalnya `latin`.                                             |
| Pengaturan ketebalan | Menggunakan properti `weight`, misalnya `400` dan `700`.                                      |
| Pengaturan gaya      | Menggunakan properti `style`, misalnya `normal` dan `italic`.                                 |
| Penerapan font       | Menggunakan `className` pada elemen atau *Root Layout*.                                       |


## Compability
Informasi mengenai kompatibilitas tidak dicantumkan pada materi maupun sumber referensi yang digunakan.

## Reference

Vercel. (2025). *Getting started*. Next.js. https://nextjs.org/docs/app/getting-started
