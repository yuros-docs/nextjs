---
date: 2026-12-28T12:40:00+07:00
title: Environment Variables
group: Next.js
sorts: 41
terms: programming
owner: Rafli Fajri Susanto - 1251170116
description: Dokumentasi mengenai penggunaan Environment Variables pada Next.js yang membahas pemuatan variabel lingkungan melalui file .env, penggunaan package @next/env, referensi antarvariabel, pengaturan variabel publik untuk browser, penggunaan variabel saat runtime, pengujian, serta urutan pemuatan dan prioritas environment variables.
---

## General

### 1\. Pengenalan Environment Variables

Next.js menyediakan dukungan bawaan untuk environment variables yang memungkinkan pengembang mengatur konfigurasi aplikasi melalui file `.env`. Selain itu, Next.js juga memungkinkan variabel tertentu dimasukkan ke dalam JavaScript bundle agar dapat diakses oleh browser dengan menambahkan awalan `NEXT_PUBLIC_`.

Secara umum, environment variables digunakan untuk menyimpan konfigurasi aplikasi, seperti informasi koneksi database dan nilai konfigurasi lainnya.

Catatan: Template bawaan `create-next-app` telah mengatur agar seluruh file `.env` dimasukkan ke dalam `.gitignore`. File tersebut hampir tidak pernah perlu diunggah ke repository.

### 2\. Memuat Environment Variables (Loading Environment Variables)

Next.js dapat memuat environment variables dari file `.env*` ke dalam `process.env` secara otomatis. File tersebut dapat berisi informasi konfigurasi yang nantinya digunakan oleh aplikasi, termasuk pada Route Handler.

Selain nilai biasa, file `.env*` juga mendukung variabel dengan beberapa baris. Penulisannya dapat menggunakan baris baru secara langsung di dalam tanda kutip ganda atau menggunakan karakter `\n`.

Jika proyek menggunakan folder `/src`, file `.env` tetap harus ditempatkan di direktori utama proyek, bukan di dalam folder `/src`.

### Memuat Environment Variables dengan `@next/env`

Apabila environment variables perlu dimuat di luar runtime Next.js, seperti pada file konfigurasi ORM atau test runner, pengembang dapat menggunakan package `@next/env`.

Package ini digunakan secara internal oleh Next.js untuk memuat environment variables dari file `.env*`. Proses pemuatannya dilakukan menggunakan fungsi `loadEnvConfig`.

Pada file yang menggunakan ES Module asli, seperti `.mjs`, `.mts`, atau package dengan `"type": "module"`, gunakan default import untuk mengambil `loadEnvConfig`. Sementara itu, named import tetap digunakan pada file yang dikompilasi menjadi CommonJS.

### Menggunakan Variabel Lingkungan Lain (Referencing Other Variables)

Next.js mendukung penggunaan tanda `$` untuk merujuk pada variabel lain di dalam file `.env*`. Dengan demikian, suatu variabel dapat menggunakan nilai dari variabel lainnya, termasuk variabel yang bersifat rahasia.

Apabila tanda `$` ingin digunakan sebagai bagian dari nilai variabel itu sendiri, tanda tersebut harus diberi karakter escape menggunakan `\$`.

### 3\. Memasukkan Environment Variables ke Browser (Bundling Environment Variables for the Browser)

Environment variables yang tidak memiliki awalan `NEXT_PUBLIC_` hanya tersedia di lingkungan Node.js dan tidak dapat diakses secara langsung oleh browser.

Agar nilainya dapat digunakan oleh browser, Next.js menyediakan mekanisme untuk memasukkan nilai environment variable ke dalam JavaScript bundle pada saat proses build. Caranya dengan menambahkan awalan `NEXT_PUBLIC_` pada nama variabel.

Nilai tersebut akan diganti secara langsung berdasarkan environment ketika `next build` dijalankan.

Perlu diperhatikan bahwa setelah proses build selesai, perubahan environment variables tidak akan memengaruhi aplikasi yang sudah dibangun. Oleh karena itu, nilai `NEXT_PUBLIC_` harus ditentukan sebelum proses build.

Jika aplikasi membutuhkan nilai environment variables yang dapat berubah pada saat runtime, pengembang perlu menyediakan API sendiri untuk mengirimkan nilai tersebut kepada klien, baik ketika diminta maupun selama proses inisialisasi aplikasi.

Selain itu, penggunaan referensi variabel secara dinamis tidak akan dimasukkan ke dalam JavaScript bundle. Referensi harus ditulis secara langsung menggunakan `process.env.NAMA_VARIABEL`.

### 4\. Environment Variables saat Runtime (Runtime Environment Variables)

Next.js mendukung penggunaan environment variables pada saat build maupun runtime.

Secara bawaan, environment variables hanya tersedia di sisi server. Sementara itu, variabel yang menggunakan awalan `NEXT_PUBLIC_` akan dimasukkan ke dalam JavaScript bundle ketika proses `next build` dijalankan.

Untuk membaca environment variables secara aman pada sisi server ketika runtime, pengembang dapat menggunakan dynamic rendering melalui fungsi `connection()` dari `next/server`.

Pendekatan ini memungkinkan aplikasi menggunakan satu Docker image yang sama untuk beberapa lingkungan deployment dengan nilai environment variables yang berbeda.

Selain itu, pengembang juga dapat menjalankan kode ketika server mulai dijalankan menggunakan fungsi `register`.

### 5\. Environment Variables untuk Pengujian (Test Environment Variables)

Selain lingkungan `development` dan `production`, Next.js menyediakan lingkungan ketiga, yaitu `test`.

Untuk mengatur environment variables khusus pengujian, pengembang dapat menggunakan file `.env.test`. File ini berguna ketika menjalankan pengujian menggunakan tools seperti Jest atau Cypress.

Ketika `NODE_ENV` bernilai `test`, Next.js akan memuat nilai dari `.env.test` dan tidak memuat `.env.development` maupun `.env.production`.

Terdapat perbedaan lain pada lingkungan test, yaitu file `.env.local` tidak akan dimuat. Hal ini dilakukan agar hasil pengujian tetap konsisten pada setiap pengguna dan setiap proses pengujian.

Beberapa ketentuan yang perlu diperhatikan:

* File `.env.test` sebaiknya dimasukkan ke dalam repository.

* File `.env.test.local` tidak perlu dimasukkan ke dalam repository karena file `.env*.local` memang ditujukan untuk diabaikan melalui `.gitignore`.

* Pengembang dapat menggunakan fungsi `loadEnvConfig` dari package `@next/env` untuk memuat environment variables dengan cara yang sama seperti Next.js ketika menjalankan unit test.

### 6\. Urutan Pemuatan Environment Variables (Environment Variable Load Order)

Next.js memiliki urutan prioritas ketika mencari nilai environment variables. Proses pencarian akan berhenti ketika variabel yang dibutuhkan sudah ditemukan.

Urutan pemuatannya adalah:

* `process.env`

* `.env.$(NODE_ENV).local`

* `.env.local` (tidak diperiksa ketika `NODE_ENV` bernilai `test`).

* `.env.$(NODE_ENV)`

* `.env`

Sebagai contoh, apabila `NODE_ENV` bernilai `development` dan variabel yang sama terdapat pada `.env.development.local` serta `.env`, Next.js akan menggunakan nilai dari `.env.development.local` karena memiliki prioritas lebih tinggi.

Nilai `NODE_ENV` yang diperbolehkan adalah `production`, `development`, dan `test`.

### 7\. Ketentuan Tambahan (Good to Know)

Beberapa ketentuan lain yang perlu diperhatikan ketika menggunakan environment variables di Next.js:

* Jika menggunakan direktori `/src`, seluruh file `.env.*` harus tetap ditempatkan pada direktori utama proyek.

* Jika `NODE_ENV` belum ditentukan, Next.js secara otomatis menggunakan `development` ketika menjalankan `next dev` dan `production` untuk perintah lainnya.

* Jika `NODE_ENV` diatur menjadi `development` ketika menjalankan `next build`, proses build akan mengalami kegagalan kecuali pengembang secara khusus menggunakan development build.

### 8\. Riwayat Versi (Version History)

Pada versi `v9.4.0`, Next.js mulai memperkenalkan dukungan terhadap file `.env` dan awalan `NEXT_PUBLIC_` untuk mengelola environment variables.

## Attribute

* `process.env`: Objek yang digunakan untuk mengakses environment variables di lingkungan Node.js.

* `.env`: File untuk menyimpan environment variables yang digunakan oleh aplikasi.

* `.env.local`: File environment variables lokal yang tidak dimuat ketika lingkungan bernilai `test`.

* `.env.test`: File untuk menyimpan konfigurasi environment variables khusus pengujian.

* `NEXT_PUBLIC_`: Awalan nama variabel agar nilainya dapat dimasukkan ke dalam JavaScript bundle dan diakses oleh browser.

* `NODE_ENV`: Variabel yang menentukan lingkungan aplikasi, yaitu `development`, `production`, atau `test`.

* `@next/env`: Package untuk memuat environment variables di luar runtime Next.js.

* `loadEnvConfig`: Fungsi dari `@next/env` untuk memuat konfigurasi environment variables.

* `connection()`: Fungsi dari `next/server` yang digunakan untuk mengaktifkan dynamic rendering.

* `register`: Fungsi yang memungkinkan kode dijalankan ketika server mulai dijalankan.

* `process.cwd()`: Fungsi Node.js untuk memperoleh direktori kerja saat ini.

* `next dev`: Perintah untuk menjalankan aplikasi dalam lingkungan pengembangan.

* `next build`: Perintah untuk membangun aplikasi Next.js.

* `\.gitignore`: File konfigurasi Git yang digunakan untuk menentukan file atau direktori yang tidak perlu dimasukkan ke repository.

## Example

### Code Snippet 1 – Memuat Environment Variables dari File `.env`

Contoh ini menunjukkan cara mendefinisikan environment variables dalam file `.env` untuk menyimpan informasi konfigurasi database.

File `.env`:

```env
DB_HOST=localhost
DB_USER=myuser
DB_PASS=mypassword
```

### Code Snippet 2 – Menggunakan Environment Variables pada Route Handler

Contoh ini menyesuaikan nama variabel konfigurasi database untuk menunjukkan penggunaan environment variables pada Route Handler.

File `app/api/route.js`:

```javascript
export async function GET() {
  const db = await myDB.connect({
    host: process.env.DATABASE_HOST,
    username: process.env.DATABASE_USER,
    password: process.env.DATABASE_PASS,
  })
  // ...
}
```

### Code Snippet 3 – Memuat Environment Variables Menggunakan `@next/env`

Contoh ini menyesuaikan nama file konfigurasi untuk menunjukkan pemuatan environment variables di luar runtime Next.js menggunakan fungsi `loadEnvConfig`.

File `envConfig.ts`:

```typescript
import { loadEnvConfig } from '@next/env'

const projectDir = process.cwd()
loadEnvConfig(projectDir)
```

### Code Snippet 4 – Menggunakan Environment Variables untuk Browser

Contoh ini mengubah nama variabel analytics untuk menunjukkan bahwa environment variable dengan awalan `NEXT_PUBLIC_` dapat dimasukkan ke dalam JavaScript bundle sehingga dapat digunakan pada sisi klien.

File `.env`:

```env
NEXT_PUBLIC_ANALYTICS_ID=myanalytics123
```

File `pages/index.js`:

```javascript
import setupAnalyticsService from '../lib/my-analytics-service'

setupAnalyticsService(process.env.NEXT_PUBLIC_ANALYTICS_ID)

function HomePage() {
  return <h1>Hello World</h1>
}

export default HomePage
```

### Code Snippet 5 – Mengakses Environment Variables saat Runtime

Contoh ini menggunakan fungsi `connection()` untuk mengaktifkan dynamic rendering sehingga environment variable dapat dievaluasi ketika aplikasi berjalan.

File `app/page.tsx`:

```typescript
import { connection } from 'next/server'

export default async function Component() {
  await connection()

  const value = process.env.DATABASE_URL

  // ...
}
```

## Security and Privacy

Dokumentasi membahas beberapa ketentuan yang berkaitan dengan keamanan dan perlindungan informasi:

* File `.env` dapat berisi informasi sensitif, seperti kredensial database. Oleh karena itu, file tersebut secara bawaan dimasukkan ke dalam `.gitignore` oleh template `create-next-app`.

* Environment variables tanpa awalan `NEXT_PUBLIC_` hanya tersedia di lingkungan Node.js sehingga tidak dapat diakses secara langsung oleh browser.

* Environment variables dengan awalan `NEXT_PUBLIC_` akan dimasukkan ke dalam JavaScript bundle dan dapat diakses oleh pengguna melalui browser. Oleh karena itu, variabel yang bersifat rahasia tidak boleh menggunakan awalan tersebut.

* Nilai environment variables dengan awalan `NEXT_PUBLIC_` akan ditentukan ketika proses build dan tidak dapat berubah setelah aplikasi dibangun.

## Technical Summary

* Next.js menyediakan dukungan bawaan untuk memuat environment variables melalui file `.env*`.

* Environment variables dapat diakses melalui `process.env` pada lingkungan Node.js.

* Package `@next/env` dan fungsi `loadEnvConfig` digunakan untuk memuat environment variables di luar runtime Next.js.

* Awalan `NEXT_PUBLIC_` memungkinkan environment variables dimasukkan ke dalam JavaScript bundle agar dapat diakses browser.

* Dynamic rendering menggunakan `connection()` memungkinkan environment variables dibaca pada saat runtime.

* File `.env.test` digunakan untuk mengatur environment variables khusus pengujian.

* Next.js memiliki lima tingkat prioritas dalam proses pemuatan environment variables.

* Nilai `NODE_ENV` menentukan lingkungan aplikasi, yaitu `development`, `production`, atau `test`.

## Specifications

* Framework: Next.js.

* Bahasa pemrograman: JavaScript dan TypeScript.

* Runtime: Node.js.

* Package tambahan: `@next/env`.

* Fungsi utama: `loadEnvConfig`, `connection()`, dan `register`.

* Format konfigurasi: File `.env`, `.env.local`, `.env.test`, dan file `.env*` lainnya.

* Versi pengenalan: Next.js `v9.4.0` untuk dukungan `.env` dan `NEXT_PUBLIC_`.

* Lingkungan aplikasi: `development`, `production`, dan `test`.

* Perintah terkait: `next dev` dan `next build`.

## Compatibility

### 1\. Kompatibilitas dengan Runtime Node.js

* Environment variables dari file `.env*` dimuat ke dalam `process.env`.

* Variabel tanpa awalan `NEXT_PUBLIC_` hanya tersedia pada lingkungan Node.js.

* Route Handler dapat menggunakan environment variables untuk mengakses konfigurasi aplikasi.

### 2\. Kompatibilitas dengan Package `@next/env`

* Dapat digunakan untuk memuat environment variables di luar runtime Next.js.

* Mendukung kebutuhan konfigurasi ORM dan test runner.

* Menggunakan fungsi `loadEnvConfig`.

* Pada ES Module asli, gunakan default import karena package diterbitkan sebagai CommonJS.

* Named import tetap digunakan pada file yang dikompilasi menjadi CommonJS.

### 3\. Kompatibilitas dengan Browser

* Environment variables dapat diakses browser apabila menggunakan awalan `NEXT_PUBLIC_`.

* Nilainya dimasukkan ke dalam JavaScript bundle ketika `next build` dijalankan.

* Referensi variabel secara dinamis tidak akan dimasukkan ke dalam bundle.

### 4\. Kompatibilitas dengan Tools Pengujian

* Mendukung penggunaan Jest dan Cypress.

* File `.env.test` dapat digunakan untuk menyimpan konfigurasi khusus pengujian.

* Package `@next/env` dapat digunakan untuk memuat environment variables dalam konfigurasi pengujian.

### 5\. Kompatibilitas dengan Deployment

* Mendukung penggunaan satu Docker image untuk beberapa lingkungan deployment melalui pembacaan environment variables saat runtime.

* Environment variables dengan awalan `NEXT_PUBLIC_` tidak dapat berubah setelah proses build.

* Nilai variabel publik harus ditentukan sebelum aplikasi dibangun.

## Reference

Vercel. (2026, December 15). How to use environment variables in Next.js. Next.js Documentation. [https://nextjs.org/docs/app/guides/environment-variables](https://nextjs.org/docs/app/guides/environment-variables?utm_source=chatgpt.com)
