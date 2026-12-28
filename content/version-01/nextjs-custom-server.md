---
date: 2026-12-27T19:00:00+07:00
title: Custom Server
group: Next.js
sorts: 34
terms: programing
owner: Rafli Fajri Susanto - 1251170116
description: Dokumentasi mengenai Custom Server pada Next.js yang membahas pengertian, konfigurasi, cara kerja, serta penerapannya dalam menjalankan server secara khusus sesuai kebutuhan aplikasi.
---

## General

### Pengertian Cstom Server

Secara default, Next.js telah menyediakan server sendiri yang dapat dijalankan menggunakan perintah `next start`. Apabila sudah memiliki backend yang berjalan, backend tersebut tetap dapat digunakan bersama Next.js. Namun, penggunaan backend yang sudah ada tidak termasuk dalam penggunaan custom server.

Custom server memungkinkan pengguna menjalankan server Next.js secara terprogram untuk memenuhi kebutuhan atau pola tertentu dalam aplikasi. Pada umumnya, custom server tidak diperlukan karena Next.js sudah menyediakan server bawaan. Namun, fitur ini tetap tersedia apabila kebutuhan aplikasi tidak dapat dipenuhi oleh pengaturan server bawaan.

### Hal yang Perlu Diperhatikan

Sebelum memutuskan menggunakan custom server, pastikan bahwa router bawaan Next.js memang tidak dapat memenuhi kebutuhan aplikasi.

Selain itu, mode output `standalone` tidak melacak file custom server. Mode tersebut menghasilkan file `server.js` terpisah dengan ukuran minimal. Oleh karena itu, custom server dan mode output `standalone` tidak dapat digunakan secara bersamaan.

### Pengaturan Custom Server

Custom server dapat dibuat dengan menggunakan modul HTTP dari Node.js dan menghubungkannya dengan aplikasi Next.js. Dalam penerapannya, server perlu menentukan port yang digunakan, memeriksa apakah aplikasi berjalan dalam mode pengembangan atau produksi, serta menyiapkan fungsi untuk menangani permintaan yang masuk.

### Pengaturan Header Respons

Apabila ingin mengatur header respons sendiri, pengaturan tersebut harus dilakukan sebelum memanggil fungsi `handle`. Hal ini karena Next.js mulai mengirimkan respons ketika fungsi `handle(req, res)` dijalankan.

Setelah proses tersebut berlangsung, nilai `res.headersSent` sudah menjadi `true`. Akibatnya, pemanggilan `res.setHeader()` setelahnya tidak akan diterapkan dan akan diabaikan.

Oleh karena itu, header yang ingin diatur sendiri, seperti `Set-Cookie`, harus ditetapkan sebelum permintaan diteruskan ke Next.js.

Urutan yang sama juga berlaku ketika Next.js digunakan bersama framework lain, seperti menggunakan `reply.raw` pada Fastify atau `res` pada Express.

### Menjalankan Custom Server

Untuk menjalankan custom server, bagian `scripts` pada file `package.json` perlu diperbarui agar aplikasi menggunakan file server yang telah dibuat.

Selain itu, `nodemon` juga dapat digunakan sebagai alternatif untuk menjalankan custom server.

File `server.js` tidak melalui proses Compiler maupun bundling milik Next.js. Oleh karena itu, sintaks dan kode sumber yang digunakan di dalam file tersebut harus kompatibel dengan versi Node.js yang digunakan.

### Menghubungkan Server dengan Next.js

Custom server menggunakan fungsi `next` untuk menghubungkan server dengan aplikasi Next.js. Fungsi tersebut menerima sebuah objek yang berisi beberapa opsi konfigurasi.

Objek aplikasi yang dikembalikan oleh fungsi `next` selanjutnya dapat digunakan agar Next.js menangani permintaan sesuai dengan kebutuhan aplikasi.

## Attributes

Fungsi `next` menerima beberapa atribut konfigurasi sebagai berikut.

- **conf (Object):** Objek konfigurasi yang sama dengan konfigurasi dalam `next.config.js`. Nilai default-nya adalah `{}`.
- **dev (Boolean):** Menentukan apakah Next.js dijalankan dalam mode pengembangan. Nilai default-nya adalah `false`.
- **dir (String):** Menentukan lokasi direktori proyek Next.js. Nilai default-nya adalah `'.'`.
- **quiet (Boolean):** Menentukan apakah pesan kesalahan yang berisi informasi server akan disembunyikan. Nilai default-nya adalah `false`.
- **hostname (String):** Menentukan nama host tempat server berjalan.
- **port (Number):** Menentukan port tempat server berjalan.
- **httpServer (node:http#Server):** HTTP Server yang digunakan sebagai tempat Next.js berjalan.
- **turbopack (Boolean):** Mengaktifkan Turbopack. Secara default, Turbopack sudah diaktifkan.
- **webpack (Boolean):** Mengaktifkan webpack.

## Example

Berikut adalah lima potongan kode yang diambil dari dokumentasi Custom Server Next.js.

### code snipet 1 

Kode diambil langsung dari contoh `server.ts` pada dokumentasi tanpa perubahan.

```
typescript
import { createServer } from 'http'
import next from 'next'

const port = parseInt(process.env.PORT || '3000', 10)
const dev = process.env.NODE_ENV !== 'production'
const app = next({ dev })
const handle = app.getRequestHandler()

app.prepare().then(() => {
  createServer((req, res) => {
    handle(req, res)
  }).listen(port)

  console.log(
    `> Server listening at http://localhost:${port} as ${
      dev ? 'development' : process.env.NODE_ENV
    }`
  )
})
```

### code snipet 2 

Menyesuaikan contoh utama dengan menambahkan pengaturan header `Set-Cookie` sebelum permintaan diteruskan ke Next.js.

```
typescript
import { createServer } from 'http'
import next from 'next'

const port = parseInt(process.env.PORT || '3000', 10)
const dev = process.env.NODE_ENV !== 'production'
const app = next({ dev })
const handle = app.getRequestHandler()

app.prepare().then(() => {
  createServer(async (req, res) => {
    res.setHeader(
      'Set-Cookie',
      'sessionId=abc123; Max-Age=2592000'
    )

    await handle(req, res)
  }).listen(port)

  console.log(
    `> Server listening at http://localhost:${port} as ${
      dev ? 'development' : process.env.NODE_ENV
    }`
  )
})
```

### code snipet 3  

Menyesuaikan fungsi `next()` dengan menambahkan opsi `dir` untuk menentukan lokasi proyek Next.js.

```
typescript
import { createServer } from 'http'
import next from 'next'

const port = parseInt(process.env.PORT || '3000', 10)
const dev = process.env.NODE_ENV !== 'production'
const app = next({
  dev,
  dir: './my-project'
})
const handle = app.getRequestHandler()

app.prepare().then(() => {
  createServer((req, res) => {
    handle(req, res)
  }).listen(port)

  console.log(
    `> Server listening at http://localhost:${port} as ${
      dev ? 'development' : process.env.NODE_ENV
    }`
  )
})
```

### code snipet 4 

Menyesuaikan fungsi `next()` dengan opsi `hostname` dan `port` untuk menentukan alamat host dan port server.

```
typescript
import { createServer } from 'http'
import next from 'next'

const hostname = 'localhost'
const port = 3000
const dev = process.env.NODE_ENV !== 'production'

const app = next({
  dev,
  hostname,
  port
})
const handle = app.getRequestHandler()

app.prepare().then(() => {
  createServer((req, res) => {
    handle(req, res)
  }).listen(port, hostname)

  console.log(
    `> Server listening at http://${hostname}:${port} as ${
      dev ? 'development' : process.env.NODE_ENV
    }`
  )
})
```

### code snipet 5

Menyesuaikan fungsi `next()` dengan menambahkan opsi `webpack` untuk mengaktifkan penggunaan Webpack.

```
typescript
import { createServer } from 'http'
import next from 'next'

const port = parseInt(process.env.PORT || '3000', 10)
const dev = process.env.NODE_ENV !== 'production'

const app = next({
  dev,
  webpack: true
})
const handle = app.getRequestHandler()

app.prepare().then(() => {
  createServer((req, res) => {
    handle(req, res)
  }).listen(port)

  console.log(
    `> Server listening at http://localhost:${port} as ${
      dev ? 'development' : process.env.NODE_ENV
    }`
  )
})
```

Sumber kode dan opsi konfigurasi: [Next.js – Custom Server](https://nextjs.org/docs/app/guides/custom-server?utm_source=chatgpt.com).

## Security and Privacy

Dokumentasi Custom Server tidak memiliki pembahasan khusus mengenai Security and Privacy.

Namun, dokumentasi menyebutkan pengaturan header respons, termasuk `Set-Cookie`. Pengaturan header tersebut perlu dilakukan sebelum permintaan diteruskan ke Next.js agar header yang ditentukan dapat diterapkan pada respons.

## Technical Summary

Custom Server merupakan fitur Next.js yang memungkinkan pengguna menjalankan server secara terprogram sesuai kebutuhan aplikasi. Penggunaannya melibatkan modul HTTP Node.js, fungsi `next`, dan `getRequestHandler()` untuk menghubungkan server dengan aplikasi Next.js.

Custom server dapat dijalankan melalui pengaturan script pada `package.json`. Pengguna juga perlu memperhatikan urutan pengaturan header respons, kompatibilitas kode dengan versi Node.js, serta keterbatasan penggunaan bersama mode output `standalone`.

## Specification

Tidak terdapat spesifikasi teknis khusus yang dibahas secara terpisah pada halaman dokumentasi Custom Server.

## Compatibility

Custom Server memiliki beberapa ketentuan kompatibilitas berdasarkan dokumentasi, yaitu:

* Node.js: File `server.js` tidak melalui proses Compiler maupun bundling Next.js. Oleh karena itu, sintaks dan kode yang digunakan harus kompatibel dengan versi Node.js yang sedang digunakan.

* Fastify: Custom Server dapat digunakan bersama Fastify dengan menggunakan `reply.raw` untuk mengatur respons.

* Express: Custom Server dapat digunakan bersama Express dengan menggunakan `res` untuk mengatur respons.

* Standalone Output: Custom Server tidak dapat digunakan bersamaan dengan mode output `standalone` karena mode tersebut tidak melacak file custom server dan menghasilkan file `server.js` tersendiri.

* Turbopack dan Webpack: Fungsi `next` menyediakan opsi konfigurasi untuk mengaktifkan Turbopack maupun webpack.

## References

1. Next.js. (2026). Custom Server. Next.js Documentation.
[https://nextjs.org/docs/app/guides/custom-server](https://nextjs.org/docs/app/guides/custom-server?utm_source=chatgpt.com)
