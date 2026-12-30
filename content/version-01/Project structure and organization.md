---
date: 2026-12-24T09:00:00+07:00
title: Struktur Proyek dan Organisasi
group: Next.js
sorts: 1
terms: programing
owner: Ika Rahmawati
description: Gambaran lengkap aturan penamaan folder dan file di Next.js dan strategi untuk mengelola proyek.
---

## General
Di sini terdapat gambaran lengkap tentang aturan penamaan folder dan file di Next.js dan strategi untuk mengelola proyek.

## Attribute
Folder Utama (Top level Folders)
Folder-folder ini gunanya untuk mengelompokkan date: 2026-12-24T09:00:00+07:00
title: "Struktur Proyek dan Organisasi"
group: "Next.js"
sorts: 1
terms: "programing"
owner: Ika Rahmawati
description: "Gambaran lengkap aturan penamaan folder dan file di Next.js dan strategi untuk mengelola proyek."

kode aplikasi dan aset statis di proyek.
1. app: Tempat kode kalau pakai App Router.
2. pages: Tempat kode kalau pakai Pages Router.
3. public: Tempat aset statis seperti gambar, font, atau ikon yang bisa langsung diakses.
4. src: Folder opsional kalau mau mengumpulkan semua source code aplikasi di satu tempat.

File Utama (Top File Folders)
File-file ini mengurus banyak hal, mulai dari konfigurasi aplikasi, pengelolaan package, menjalankan proxy, memasang alat pemantau, sampai menyimpan environment variables.
1. next.config.js: File konfigurasi utama Next.js.
2. package.json: Berisi daftar dependensi (library) dan skrip perintah proyek.
3. instrumentation.ts: Untuk mengatur OpenTelemetry dan alat monitoring.
4. proxy.ts: Untuk mengatur proxy bagi request yang masuk ke Next.js.
5. .env, .env.local, .env.production, .env.development: Tempat menyimpan environment variables sesuai kebutuhan (umum, lokal, produksi, dan pengembangan). Jangan sampai file-file ini ikut masuk ke Git.
6. eslint.config.mjs: Konfigurasi ESLint untuk mengecek kerapian kode.
7. .gitignore: Daftar file dan folder yang sengaja tidak dilacak Git.
8. next-env.d.ts: File deklarasi TypeScript bawaan Next.js (tidak usah dimasukkan ke Git).
9. tsconfig.json: File konfigurasi TypeScript.
10. jsconfig.json: File konfigurasi JavaScript.

Merute File
File-file khusus ini dipakai untuk menampilkan halaman, membuat UI bersama (seperti header, navigasi, atau footer), menampilkan loading (skeleton), menangani error, sampai membuat API.
1. layout (.js, .jsx, .tsx): Tampilan bersama yang membungkus halaman.
2. page (.js, .jsx, .tsx): Konten utama sebuah halaman.
3. loading (.js, .jsx, .tsx): Tampilan yang muncul selagi halaman memuat data.
4. not-found (.js, .jsx, .tsx): Tampilan kalau halaman tidak ketemu (404).
5. error (.js, .jsx, .tsx): Tampilan kalau terjadi error.
6. global-error (.js, .jsx, .tsx): Tampilan untuk error di level global.
7. route (.js, .ts): Endpoint API.
8. template (.js, .jsx, .tsx): Mirip layout, tapi dimuat ulang setiap kali pindah halaman.
9. default (.js, .jsx, .tsx): Halaman cadangan untuk parallel routes.

Rute Bersarang
Di Next.js, nama folder otomatis jadi bagian dari URL. Jadi, kalau ada folder di dalam folder, URL-nya juga ikut bersarang. File layout di level mana pun juga otomatis membungkus semua halaman di bawahnya. Tapi ingat, sebuah rute baru bisa diakses publik kalau foldernya sudah punya file page atau route.
1. app/layout.tsx
   Pola URL: -
   Catatan: Layout utama yang membungkus seluruh aplikasi.
2. app/blog/layout.tsx
   Pola URL: -
   Catatan: Layout khusus untuk halaman blog beserta semua sub-halamannya.
3. app/page.tsx
   Pola URL: /
   Catatan: Halaman utama yang bisa diakses publik.
4. app/blog/page.tsx
   Pola URL: /blog
   Catatan: Halaman blog yang bisa diakses publik.
5. app/blog/authors/page.tsx
   Pola URL: /blog/authors
   Catatan: Halaman penulis blog yang bisa diakses publik.

Rute Dinamis
Segmen rute dapat dijadikan parameter dengan menggunakan tanda kurung siku. Format [segment] digunakan untuk satu parameter, [...segment] untuk menangkap seluruh segmen sesudahnya (catch-all), dan [[...segment]] untuk catch-all yang bersifat opsional. Nilainya dapat diakses melalui prop params.
1. Jalur app/blog/[slug]/page.tsx menghasilkan pola URL /blog/my-first-post.
2. Jalur app/shop/[...slug]/page.tsx menghasilkan pola URL /shop/clothing dan /shop/clothing/shirts.
3. Jalur app/docs/[[...slug]]/page.tsx menghasilkan pola URL /docs, /docs/layouts-and-pages, dan /docs/api-reference/use-router.

Grup Rute dan Folder Pribadi
Grup rute (group) digunakan untuk menata kode tanpa mengubah URL, sedangkan folder pribadi _folder digunakan untuk menyimpan file yang tidak dapat dijadikan rute.
1. Jalur app/(marketing)/page.tsx memiliki pola URL /, dengan nama grup tidak ikut muncul di URL.
2. Jalur app/(shop)/cart/page.tsx memiliki pola URL /cart dan berbagi layout di dalam (shop).
3. Jalur app/blog/_components/Post.tsx tidak memiliki pola URL karena tidak dapat dirutekan, sehingga aman untuk menyimpan utilitas UI.
4. Jalur app/blog/_lib/data.ts tidak memiliki pola URL karena tidak dapat dirutekan, sehingga aman untuk menyimpan utilitas.

Rute Paralel dan Rute yang Dicegat
Kedua fitur ini cocok untuk pola UI tertentu, seperti layout berbasis slot atau perutean modal. Format @slot digunakan untuk slot bernama yang dirender oleh layout induk. Sementara itu, pola intersep digunakan untuk merender rute lain di dalam layout saat ini tanpa mengubah URL, misalnya menampilkan halaman detail sebagai modal di atas daftar.
1. @folder merupakan slot bernama, umumnya digunakan untuk susunan sidebar dan konten utama.
2. (.)folder mencegat rute pada level yang sama, misalnya untuk pratinjau rute yang sejajar dalam modal.
3. (..)folder mencegat rute pada level induk, misalnya untuk membuka anak dari induk tersebut sebagai overlay.
4. (..)(..)folder mencegat rute dua level di atas, biasanya untuk overlay bersarang yang dalam.
5. (...)folder mencegat rute dari akar, sehingga rute mana pun dapat ditampilkan pada tampilan saat ini.

Konvensi File Metadata
Konvensi ini berupa penamaan file khusus untuk mengatur metadata aplikasi, seperti ikon, gambar pratinjau, dan kebutuhan SEO. File tersebut dapat berupa file statis atau dibuat melalui kode.

Ikon Aplikasi
1. favicon dengan ekstensi .ico digunakan sebagai file favicon.
2. icon dengan ekstensi .ico, .jpg, .jpeg, .png, atau .svg digunakan sebagai file ikon aplikasi.
3. icon dengan ekstensi .js, .ts, atau .tsx digunakan untuk membuat ikon aplikasi melalui kode.
4. apple-icon dengan ekstensi .jpg, .jpeg, atau .png digunakan sebagai file ikon aplikasi Apple.
5. apple-icon dengan ekstensi .js, .ts, atau .tsx digunakan untuk membuat ikon aplikasi Apple melalui kode.

Gambar Open Graph dan Twitter
1. opengraph-image dengan ekstensi .jpg, .jpeg, .png, atau .gif digunakan sebagai file gambar Open Graph.
2. opengraph-image dengan ekstensi .js, .ts, atau .tsx digunakan untuk membuat gambar Open Graph melalui kode.
3. twitter-image dengan ekstensi .jpg, .jpeg, .png, atau .gif digunakan sebagai file gambar Twitter.
4. twitter-image dengan ekstensi .js, .ts, atau .tsx digunakan untuk membuat gambar Twitter melalui kode.

SEO
1. sitemap dengan ekstensi .xml digunakan sebagai file peta situs.
2. sitemap dengan ekstensi .js atau .ts digunakan untuk membuat peta situs melalui kode.
3. robots dengan ekstensi .txt digunakan sebagai file Robots.
4. robots dengan ekstensi .js atau .ts digunakan untuk membuat file Robots melalui kode.

Mengatur Proyek
Next.js tidak menetapkan aturan baku dalam menata dan menempatkan file proyek, tetapi menyediakan beberapa fitur untuk membantu pengaturannya.

Hierarki Komponen
Komponen dari file khusus dirender dengan urutan hierarki berikut:
1. layout.js
2. template.js
3. error.js (error boundary React)
4. loading.js (Suspense boundary React)
5. not-found.js (error boundary React untuk UI "tidak ditemukan")
6. page.js atau layout.js bersarang

Pada rute bersarang, komponen tersebut dirender secara rekursif, sehingga komponen dari suatu segmen rute berada di dalam komponen segmen induknya.

Kolokasi
Di dalam direktori app, susunan folder menentukan struktur rute, dan setiap folder mewakili segmen rute yang dipetakan ke segmen pada jalur URL. Namun, sebuah rute baru dapat diakses publik setelah file page.js atau route.js ditambahkan, dan hanya konten yang dikembalikan oleh kedua file tersebut yang dikirim ke klien. Oleh karena itu, file proyek dapat disimpan dengan aman di dalam segmen rute tanpa risiko dapat diakses secara tidak sengaja.

Folder Pribadi
Folder pribadi dibuat dengan menambahkan garis bawah di awal nama folder, yaitu _folderName. Folder ini beserta seluruh subfoldernya dianggap sebagai detail implementasi sehingga tidak disertakan dalam perutean. Meskipun file di app sudah aman ditempatkan bersama secara default, folder pribadi tetap berguna untuk memisahkan logika UI dari logika perutean, menata file internal secara konsisten, mengelompokkan file di editor kode, serta menghindari bentrok nama dengan konvensi file Next.js di masa mendatang.

Grup Rute
Grup rute dibuat dengan mengapit nama folder dengan tanda kurung, yaitu (folderName). Folder ini hanya berfungsi untuk pengorganisasian dan tidak muncul di jalur URL. Grup rute berguna untuk mengelompokkan rute berdasarkan bagian situs, tujuan, atau tim, misalnya halaman pemasaran dan admin. Selain itu, grup rute memungkinkan pembuatan beberapa layout bersarang pada level segmen yang sama, termasuk beberapa root layout, serta penerapan layout hanya pada sebagian rute.

Folder src
Next.js mendukung penyimpanan kode aplikasi, termasuk app, di dalam folder src yang bersifat opsional. Dengan cara ini, kode aplikasi terpisah dari file konfigurasi yang umumnya berada di root proyek.

Contoh Strategi Pengorganisasian Proyek
Berikut beberapa strategi yang umum digunakan. Hal terpenting adalah memilih strategi yang sesuai dengan kebutuhan tim dan menerapkannya secara konsisten di seluruh proyek.

Menyimpan File Proyek di Luar app
Seluruh kode aplikasi disimpan dalam folder bersama di root proyek, sedangkan direktori app hanya digunakan untuk perutean.

Menyimpan File Proyek di Folder Tingkat Atas dalam app
Seluruh kode aplikasi disimpan di dalam folder bersama di dalam direktori app.

Memisahkan File Berdasarkan Fitur atau Rute
Kode yang digunakan secara global disimpan di root direktori app, sedangkan kode yang lebih spesifik diletakkan di segmen rute yang menggunakannya.

Mengatur Rute Tanpa Memengaruhi Jalur URL
Rute yang berkaitan dapat dikelompokkan dalam grup, misalnya (marketing) atau (shop), yang namanya tidak ikut muncul di URL. Meskipun berada pada hierarki URL yang sama, setiap grup dapat memiliki layout berbeda dengan menambahkan file layout.js di dalam foldernya. Layout tersebut bersarang di dalam layout aplikasi yang sudah ada.

Menerapkan Layout pada Segmen Tertentu
Dibuat grup rute baru, misalnya (shop), lalu rute yang berbagi layout seperti account dan cart dipindahkan ke dalamnya. Rute di luar grup, misalnya checkout, tidak menggunakan layout tersebut.

Menerapkan Kerangka Pemuatan pada Rute Tertentu
Agar kerangka pemuatan dari file loading.js hanya berlaku pada rute tertentu, dibuat grup rute baru, misalnya /(overview), lalu file loading.tsx dipindahkan ke dalamnya. Dengan demikian, loading.tsx hanya berlaku untuk halaman ikhtisar, bukan seluruh halaman dasbor, tanpa mengubah struktur URL.

Membuat Beberapa Root Layout
File layout.js di tingkat teratas dihapus, kemudian file layout.js ditambahkan di setiap grup rute. Cara ini berguna untuk membagi aplikasi menjadi beberapa bagian dengan UI atau pengalaman yang berbeda sepenuhnya. Setiap root layout harus memiliki tag.

## Example
Tidak ada pembahasan khusus pada materi ini.

## Security and Privacy
- File .env, .env.local, .env.production, dan .env.development jangan sampai ikut masuk ke Git.
- Sebuah rute baru dapat diakses publik setelah file page.js atau route.js ditambahkan, dan hanya konten yang dikembalikan oleh kedua file tersebut yang dikirim ke klien.
- File proyek dapat disimpan dengan aman di dalam segmen rute tanpa risiko dapat diakses secara tidak sengaja.

## Technical Summary
Next.js tidak menetapkan aturan baku dalam menata dan menempatkan file proyek, tetapi menyediakan beberapa fitur untuk membantu pengaturannya. Di dalam direktori app, susunan folder menentukan struktur rute, dan setiap folder mewakili segmen rute yang dipetakan ke segmen pada jalur URL. Namun, sebuah rute baru dapat diakses publik setelah file page.js atau route.js ditambahkan, dan hanya konten yang dikembalikan oleh kedua file tersebut yang dikirim ke klien.

Komponen dari file khusus dirender dengan urutan hierarki berikut:
1. layout.js
2. template.js
3. error.js (error boundary React)
4. loading.js (Suspense boundary React)
5. not-found.js (error boundary React untuk UI "tidak ditemukan")
6. page.js atau layout.js bersarang
Pada rute bersarang, komponen tersebut dirender secara rekursif, sehingga komponen dari suatu segmen rute berada di dalam komponen segmen induknya.

## Spesifications
- Framework: Next.js
- Router: App Router (folder app) dan Pages Router (folder pages)
- Ekstensi file rute: .js, .jsx, .tsx (route memakai .js, .ts)
- File konfigurasi: next.config.js, tsconfig.json, jsconfig.json, eslint.config.mjs

## Compability
Tidak ada pembahasan khusus pada materi ini.

## Reference
Vercel. (2026, December 4). Project structure and organization. Next.js. https://nextjs.org/docs/app/getting-started/project-structure 
