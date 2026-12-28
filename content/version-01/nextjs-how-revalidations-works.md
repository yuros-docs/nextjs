---
date: 2026-12-28T13:42:00+07:00
title: How Revalidation Works
group: Next.js
sorts: 43
terms: programming
owner: Rafli Fajri Susanto - 1251170116
description: Dokumentasi mengenai cara kerja revalidasi pada Next.js yang membahas model revalidasi berdasarkan waktu dan sesuai permintaan, bagian yang mengalami revalidasi, arsitektur sistem tag, pertimbangan penggunaan banyak instans, pola penerapan untuk platform, serta penurunan kinerja secara terkendali.
---

# **General**

## **1. Model Revalidasi (The Revalidation Model)**

Sebagian besar route di Next.js dapat diperbarui sesuai kebutuhan (*on-demand revalidation*). Kemampuan ini mencakup route App Router dan Pages Router yang menghasilkan entri cache ISR atau prerender.

Namun, route Pages Router yang secara otomatis dioptimalkan menjadi statis (*automatically statically optimized*) dan menghasilkan keluaran statis murni tidak dapat diperbarui melalui on-demand revalidation.

Kemampuan memperbarui konten yang tersimpan dalam cache tanpa harus melakukan deployment ulang merupakan bagian penting dari model rendering Next.js.

Terdapat dua jenis revalidasi:

- **Revalidasi Berdasarkan Waktu (Time-based Revalidation)**

  Revalidasi ini menggunakan pola *stale-while-revalidate*. Konten yang tersimpan dalam cache akan langsung disajikan kepada pengguna. Ketika usia konten telah melewati durasi `cacheLife` atau `revalidate`, Next.js akan memulai proses pembuatan ulang konten di latar belakang. Selama konten terbaru belum selesai dibuat, konten lama tetap disajikan kepada pengguna.
- **Revalidasi Sesuai Permintaan (On-demand Revalidation)**

  Revalidasi ini dilakukan dengan membatalkan konten yang tersimpan dalam cache secara langsung melalui pemanggilan `revalidateTag()` atau `revalidatePath()`. Setelah proses pembatalan dilakukan, permintaan berikutnya terhadap konten tersebut akan memicu proses rendering ulang menggunakan data terbaru.

**Hal yang perlu diketahui:**

API on-demand ISR pada Pages Router, seperti `res.revalidate()` dan mekanisme `x-prerender-revalidate`, masih didukung. API tersebut menggunakan server cache handler, yaitu `cacheHandler` dalam bentuk tunggal.

Sementara itu, opsi `cacheHandlers` dalam bentuk jamak digunakan untuk direktif `'use cache'`.

## **2. Bagian yang Mengalami Revalidasi (What Gets Revalidated)**

Ketika sebuah route mengalami revalidasi, Next.js akan membuat ulang dua bagian sekaligus, yaitu respons HTML dan payload RSC (*React Server Components payload*). Keduanya dihasilkan dari pohon komponen React yang sama dan disimpan bersama dalam satu entri cache.

Konsistensi ini diperlukan karena payload RSC digunakan dalam proses navigasi di sisi klien. Dengan demikian, navigasi melalui browser maupun navigasi di sisi klien harus menampilkan konten yang sama.

### **Ketika Keduanya Tidak Sinkron (What Happens If They Get Out of Sync)**

Jika cache suatu platform menyajikan HTML dari satu proses rendering dan payload RSC dari proses rendering yang berbeda, pengguna dapat melihat konten lama atau konten yang tidak sesuai ketika melakukan navigasi di sisi klien.

Cara utama untuk mengatasi permasalahan tersebut adalah menyimpan respons HTML dan RSC secara bersamaan dengan TTL (*Time to Live*) serta kebijakan invalidasi yang sama. Selain itu, platform harus mengikuti header `Vary` yang ditetapkan oleh Next.js.

Permasalahan lain yang berkaitan adalah *cross-deployment skew*. Kondisi ini terjadi ketika klien yang dibuat menggunakan deployment A menerima respons dari server yang menjalankan deployment B, misalnya ketika proses deployment dilakukan secara bertahap (*rolling deployments*).

Penggunaan `deploymentId` dapat membantu mengatasi permasalahan tersebut. Ketika klien mendeteksi bahwa deployment ID dari server berbeda dengan yang dimilikinya, klien akan menjalankan navigasi penuh (*hard navigation*) untuk mendapatkan konten yang konsisten.

## **3. Arsitektur Sistem Tag (Tag System Architecture)**

Next.js menggunakan sistem berbasis tag untuk melacak konten yang tersimpan dalam cache dan menentukan konten mana yang perlu dibatalkan atau diperbarui.

Terdapat dua jenis tag yang digunakan.

### **Explicit Tags**

Explicit tags merupakan tag yang ditentukan secara langsung oleh pengembang. Tag ini dapat dibuat menggunakan `cacheTag()` di dalam fungsi `use cache`, atau melalui properti `next: { tags: [...] }` pada pemanggilan `fetch`.

Ketika `revalidateTag('my-tag', 'max')` dipanggil, seluruh entri cache yang memiliki tag tersebut akan dibatalkan.

### **Soft Tags**

Soft tags merupakan tag yang dibuat secara otomatis oleh Next.js berdasarkan jalur route (*route path*). Tag ini menggunakan awalan `_N_T_`.

Sebagai contoh, route `/blog/hello` akan menghasilkan beberapa soft tags berikut:

```plaintext
_N_T_/layout
_N_T_/blog/layout
_N_T_/blog/hello/layout
_N_T_/blog/hello
```

Setiap bagian jalur memiliki layout tag masing-masing, termasuk route paling akhir.

Soft tags memungkinkan `revalidatePath()` bekerja melalui sistem berbasis tag yang sama. Ketika `revalidatePath('/blog/hello')` dipanggil, Next.js akan membatalkan entri cache yang berkaitan dengan tag route paling akhir beserta seluruh soft tags layout induknya.

Tag yang dibatalkan meliputi:

- `_N_T_/layout`
- `_N_T_/blog/layout`
- `_N_T_/blog/hello/layout`
- `_N_T_/blog/hello`

Pada Cache Handler API, soft tags diteruskan ke metode `get()` melalui parameter `softTags`. Cache handler perlu memeriksa apakah terdapat soft tag yang telah dibatalkan setelah waktu pembuatan entri cache.

Metode `getExpiration()` mengembalikan waktu revalidasi terbaru dari seluruh tag yang diberikan, atau nilai `0` apabila belum ada tag yang mengalami revalidasi.

Metode tersebut juga dapat mengembalikan nilai `Infinity` untuk menunjukkan bahwa soft tags perlu diteruskan ke metode `get()` agar masa kedaluwarsanya diperiksa di sana.

Cache handler harus menganggap sebuah entri sudah kedaluwarsa apabila waktu yang dikembalikan lebih baru daripada waktu pembuatan entri tersebut.

Untuk memahami ketentuan secara lengkap, lihat dokumentasi [Cache Handler API Reference](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheHandlers?utm_source=chatgpt.com).

## **4. Pertimbangan Penggunaan Banyak Instans (Multi-Instance Considerations)**

Ketika beberapa instans Next.js dijalankan di belakang *load balancer*, peristiwa revalidasi secara bawaan hanya berlaku secara lokal.

Sebagai contoh, ketika `revalidateTag()` dipanggil pada instans A, cache pada instans tersebut akan dibatalkan. Namun, instans lainnya tetap menyajikan konten lama sampai memperoleh informasi mengenai pembatalan tersebut.

Cache Handler API menyediakan dua fungsi untuk mendukung koordinasi antarinstans:

\- `updateTags()`

Fungsi ini dipanggil ketika `revalidateTag()` dijalankan. Cache handler perlu menyimpan peristiwa invalidasi ke penyimpanan bersama (*shared storage*), misalnya Redis atau database, agar instans lain dapat mengetahui perubahan tersebut.

\- `refreshTags()`

&#x20; Fungsi ini dipanggil secara berkala, tetapi selalu sebelum permintaan baru dimulai. Cache handler perlu memeriksa penyimpanan bersama untuk menemukan peristiwa invalidasi terbaru, kemudian memperbarui status tag lokal berdasarkan informasi tersebut.

Untuk mengetahui detail penerapan, termasuk contoh penggunaan Redis, lihat dokumentasi [Custom Cache Handlers](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheHandlers?utm_source=chatgpt.com).

## **5. Pola Implementasi untuk Platform (Implementation Patterns for Platforms)**

### **Single Instance**

Cache sistem file bawaan Next.js secara otomatis menangani konsistensi cache.

Penulisan cache dilakukan secara atomik pada sistem file lokal, sedangkan status tag disimpan di dalam memori.

Dengan demikian, penggunaan satu instans tidak memerlukan konfigurasi tambahan.

### **Multi-Instance dengan Shared Cache**

Tanpa koordinasi, setiap instans akan menyajikan konten dan menangani revalidasi secara mandiri menggunakan cache lokal masing-masing.

Akibatnya, pengguna yang berbeda dapat melihat konten yang berbeda bergantung pada instans yang menangani permintaannya. Selain itu, revalidasi sesuai permintaan hanya berlaku pada instans yang menerima pemanggilan tersebut.

Untuk mengurangi kondisi tersebut dan memastikan proses revalidasi diteruskan ke seluruh instans, lakukan beberapa langkah berikut:

1. Simpan waktu invalidasi tag pada layanan bersama, seperti Redis, DynamoDB, atau HTTP API sederhana.
2. Implementasikan `updateTags()` untuk menuliskan informasi invalidasi ke layanan bersama.
3. Implementasikan `refreshTags()` untuk membaca informasi dari layanan bersama.

Cache handler harus menangani kesalahan yang terjadi pada `refreshTags()`. Jika fungsi tersebut menghasilkan error, pengecualian akan diteruskan sebagai kegagalan permintaan.

&#x20;  Dengan menangani kesalahan tersebut, permintaan tetap dapat berjalan menggunakan status tag lokal terakhir yang diketahui. Namun, konten yang disajikan mungkin masih lama sampai koneksi kembali normal.

4\. Simpan entri cache yang terdiri dari HTML dan payload RSC pada penyimpanan bersama. Penulisan secara atomik dapat semakin mengurangi kemungkinan ketidaksesuaian, meskipun hal tersebut bukan persyaratan mutlak agar sistem tetap berjalan dengan benar.

### **Integrasi CDN (CDN Integration)**

Apabila CDN digunakan untuk menyimpan respons Next.js dalam cache, CDN harus mengikuti header `Vary` dan arahan `Cache-Control` yang ditetapkan oleh Next.js.

Jangan menyimpan respons HTML dan payload RSC secara terpisah dengan TTL yang berbeda.

Informasi lebih lanjut mengenai hal ini dapat dilihat pada panduan [CDN Caching](https://nextjs.org/docs/app/guides/cdn-caching?utm_source=chatgpt.com).

## **6. Penurunan Kinerja Secara Terkendali (Graceful Degradation)**

Sistem revalidasi Next.js lebih mengutamakan ketersediaan aplikasi dibandingkan konsistensi yang ketat. Konten tetap disajikan kepada pengguna meskipun jaminan infrastruktur tidak dapat sepenuhnya terpenuhi.

Berikut beberapa kondisi yang dapat terjadi:

\- **Kegagalan Penulisan Cache (Cache Write Failure)**

&#x20; Respons tetap disajikan kepada pengguna karena proses penulisan cache dilakukan secara asinkron. Namun, entri cache akan hilang sehingga permintaan berikutnya memicu proses rendering ulang.

\- **Kegagalan Pembacaan Cache (Cache Read Failure)**

Cache handler harus menangani kesalahan internal dan mengembalikan `undefined` sebagai penanda bahwa cache tidak ditemukan (*cache miss*). Selanjutnya, route akan dirender ulang di server menggunakan data terbaru.

Error yang dilemparkan tidak dianggap sebagai cache miss, melainkan akan diteruskan sebagai kesalahan rendering. Oleh karena itu, cache handler harus selalu mengembalikan `undefined` untuk menandakan bahwa data tidak ditemukan dalam cache.

\- **Ketidaksesuaian Cache HTML dan RSC (HTML/RSC Cache Inconsistency)**

&#x20; Jika CDN menyimpan respons HTML dan RSC dengan TTL atau waktu invalidasi yang berbeda, pengguna dapat melihat konten yang tidak sesuai ketika melakukan navigasi di sisi klien.

Untuk menghindari kondisi tersebut, kedua respons harus disimpan secara bersamaan dan CDN harus mengikuti header `Vary`.

\- **Ketidaksesuaian Antar-Deployment (Cross-Deployment Skew)**

Ketika deployment dilakukan secara bertahap (*rolling deployments*), konfigurasi `deploymentId` perlu digunakan agar perubahan build ID dapat memicu navigasi penuh dan mengambil konten yang konsisten.

Kegagalan cache akan mengakibatkan penurunan performa, seperti penyajian konten lama atau proses rendering tambahan, bukan menyebabkan aplikasi berhenti berfungsi.

# **Attribute**

- `cacheLife`: Menentukan durasi cache yang digunakan dalam revalidasi berdasarkan waktu.
- `revalidate`: Menentukan durasi sebelum konten yang tersimpan dalam cache perlu diperbarui.
- `revalidateTag()`: Membatalkan entri cache berdasarkan tag tertentu.
- `revalidatePath()`: Membatalkan entri cache berdasarkan jalur route.
- `res.revalidate()`: API on-demand ISR pada Pages Router.
- `cacheHandler`: Server cache handler dalam bentuk tunggal yang digunakan untuk menangani cache server.
- `cacheHandlers`: Opsi dalam bentuk jamak yang digunakan untuk mengatur cache handler pada direktif `'use cache'`.
- `cacheTag()`: Menambahkan explicit tag pada fungsi yang menggunakan `use cache`.
- `next: { tags: [...] }`: Properti pada pemanggilan `fetch` untuk menentukan tag cache.
- `softTags`: Parameter pada metode `get()` yang berisi soft tags untuk diperiksa oleh cache handler.
- `get()`: Metode cache handler untuk mengambil entri cache sekaligus memeriksa validitas soft tags.
- `getExpiration()`: Metode untuk memperoleh waktu revalidasi terbaru dari tag yang diberikan.
- `updateTags()`: Fungsi untuk menyimpan peristiwa invalidasi tag ke penyimpanan bersama.
- `refreshTags()`: Fungsi untuk memperbarui status tag lokal berdasarkan informasi invalidasi dari penyimpanan bersama.
- `deploymentId`: Identitas deployment yang digunakan untuk mendeteksi perbedaan deployment antara klien dan server.
- `Vary`: HTTP response header yang harus diperhatikan ketika menyimpan respons Next.js pada cache CDN.
- `Cache-Control`: HTTP response header yang mengatur kebijakan penyimpanan cache.
- **TTL (Time to Live)**: Durasi suatu konten atau entri cache dapat digunakan sebelum kedaluwarsa.
- **HTML Response**: Respons HTML yang dihasilkan dari proses rendering route.
- **RSC Payload**: Data hasil rendering React Server Components yang digunakan dalam navigasi di sisi klien.
- **Explicit Tags**: Tag yang ditentukan secara langsung oleh pengembang.
- **Soft Tags**: Tag yang dibuat secara otomatis oleh Next.js berdasarkan jalur route.
- **Stale-while-revalidate**: Pola revalidasi yang tetap menyajikan konten lama selama proses pembuatan konten terbaru berlangsung.
- **Graceful Degradation**: Pendekatan yang mempertahankan ketersediaan aplikasi meskipun terjadi kegagalan pada infrastruktur cache.

# **Example**

Halaman dokumentasi *How Revalidation Works* tidak menyediakan contoh implementasi kode dalam bentuk *code block*. Pembahasan lebih berfokus pada mekanisme internal revalidasi, pengelolaan cache, sistem tag, serta penerapannya pada berbagai konfigurasi platform. Beberapa sintaks API memang disebutkan di dalam penjelasan, tetapi tidak disajikan sebagai contoh implementasi kode tersendiri. Oleh karena itu, bagian ini tidak diisi dengan lima contoh kode buatan agar tetap sesuai dengan sumber dokumentasi resmi.

### Code Snippet 1

Tidak tersedia. 

### Code Snippet 2

Tidak tersedia. 

### Code Snippet 3

Tidak tersedia.

### Code Snippet 4

Tidak tersedia.

### Code Snippet 5

Tidak tersedia.

# **Security and Privacy**

Dokumentasi *How Revalidation Works* tidak membahas aspek keamanan dan privasi secara khusus.

Pembahasan lebih berfokus pada mekanisme pengelolaan cache, konsistensi data, koordinasi antarinstans, serta penanganan kegagalan sistem revalidasi.

# **Technical Summary**

- Next.js menyediakan dua mekanisme revalidasi, yaitu time-based revalidation dan on-demand revalidation.
- Time-based revalidation menggunakan pola stale-while-revalidate untuk memperbarui konten berdasarkan durasi cache.
- On-demand revalidation menggunakan `revalidateTag()` dan `revalidatePath()` untuk membatalkan entri cache sesuai kebutuhan.
- Proses revalidasi menghasilkan HTML response dan RSC payload dari pohon komponen React yang sama.
- Sistem tag terdiri dari explicit tags yang ditentukan pengembang dan soft tags yang dibuat otomatis oleh Next.js.
- Cache Handler API menyediakan `updateTags()` dan `refreshTags()` untuk mendukung koordinasi revalidasi antarinstans.
- Penggunaan single instance tidak membutuhkan konfigurasi tambahan karena cache bawaan Next.js sudah menangani konsistensi.
- Penggunaan multi-instance membutuhkan koordinasi melalui shared storage agar peristiwa invalidasi dapat diteruskan ke seluruh instans.
- Integrasi CDN harus mengikuti header `Vary` dan `Cache-Control` serta menjaga kesamaan TTL antara HTML dan RSC.
- Sistem revalidasi menerapkan graceful degradation dengan mengutamakan ketersediaan aplikasi ketika terjadi kegagalan cache.

# **Specifications**

- **Framework:** Next.js.
- **Bahasa pemrograman:** JavaScript dan TypeScript.
- **Sistem rendering:** App Router dan Pages Router.
- **Sistem cache:** Next.js Cache System.
- **Mekanisme revalidasi:** Time-based Revalidation dan On-demand Revalidation.
- **API utama:** `revalidateTag()`, `revalidatePath()`, `cacheTag()`, dan `cacheLife`.
- **Cache Handler:** `cacheHandler` dan `cacheHandlers`.
- **Penyimpanan bersama:** Redis, DynamoDB, database, atau HTTP API.
- **Infrastruktur pendukung:** Load Balancer dan CDN.
- **Protokol dan header terkait:** HTTP, `Vary`, dan `Cache-Control`.

# **Compatibility**

## **1. Next.js App Router dan Pages Router**

- **App Router:** Mendukung on-demand revalidation pada route yang menghasilkan entri cache ISR atau prerender.
- **Pages Router:** Mendukung on-demand revalidation pada route yang menghasilkan entri cache ISR atau prerender.
- Pages Router yang secara otomatis dioptimalkan menjadi statis dan menghasilkan keluaran statis murni tidak mendukung on-demand revalidation.

## **2. Cache Handler**

- `cacheHandler`**:** Digunakan untuk server cache handler, termasuk API on-demand ISR pada Pages Router.
- `cacheHandlers`**:** Digunakan untuk mengatur cache handler pada direktif `'use cache'`.
- Kedua opsi tersebut memiliki penggunaan yang berbeda dan tidak dapat dianggap sebagai konfigurasi yang sama.

## **3. Infrastruktur Penyimpanan**

- **Single Instance:** Menggunakan cache sistem file bawaan Next.js tanpa memerlukan konfigurasi tambahan.
- **Multi-Instance:** Membutuhkan koordinasi melalui shared storage agar status invalidasi dapat diketahui oleh seluruh instans.
- **Redis:** Dapat digunakan sebagai penyimpanan bersama untuk mencatat peristiwa invalidasi.
- **DynamoDB:** Dapat digunakan sebagai alternatif penyimpanan bersama.
- **Database:** Dapat digunakan untuk menyimpan informasi invalidasi tag.
- **HTTP API:** Dapat digunakan sebagai layanan bersama untuk pertukaran informasi invalidasi.

## **4. Integrasi CDN**

- CDN yang menyimpan respons Next.js harus mengikuti header `Vary` dan arahan `Cache-Control`.
- Respons HTML dan RSC harus disimpan dengan TTL serta kebijakan invalidasi yang sama.
- Respons HTML dan RSC tidak boleh disimpan secara terpisah dengan TTL yang berbeda karena dapat menyebabkan ketidaksesuaian konten.

## **5. Deployment**

- **Single Deployment:** Konten dapat diperbarui tanpa melakukan deployment ulang.
- **Rolling Deployments:** Dapat mengalami cross-deployment skew ketika klien dan server menggunakan deployment berbeda.
- `deploymentId`**:** Digunakan untuk mendeteksi perbedaan deployment dan memicu navigasi penuh agar klien memperoleh konten yang konsisten.

# **Reference**

Vercel. (n.d.). *How revalidation works*. Next.js Documentation. [https://nextjs.org/docs/app/guides/how-revalidation-works](https://nextjs.org/docs/app/guides/how-revalidation-works?utm_source=chatgpt.com)
