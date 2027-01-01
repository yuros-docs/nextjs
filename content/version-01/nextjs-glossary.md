
---
date: 2026-12-27T20:45:00+07:00
title: "Glossary"
group: "Next.js"
sorts: 59
terms: "framework"
owner: Shafiyyah Az Zahra
description: "A glossary of common terms used throughout the Next.js documentation"
---


## General
Next.js Glossary merupakan dokumentasi yang menjelaskan berbagai istilah umum dalam pengembangan aplikasi menggunakan Next.js. Glosarium ini mencakup istilah yang berkaitan dengan sistem perutean (*routing*), proses penampilan halaman (*rendering*), penyimpanan sementara data (*caching*), serta berbagai fitur dan teknologi yang digunakan dalam Next.js.

Adapun glosarium disusun berdasarkan urutan abjad dari A hingga V. Istilah-istilah yang dibahas meliputi:

### A

- **App Router:** App Router merupakan sistem perutean pada Next.js yang diperkenalkan pada versi 13 dan dibangun menggunakan teknologi React Server Components. Sistem ini menggunakan struktur file dan folder untuk mengatur alamat halaman. App Router mendukung berbagai fitur, seperti pengaturan tata letak (*layouts*), perutean bertingkat (*nested routing*), tampilan pemuatan halaman, penanganan kesalahan, dan fitur lainnya.
- **App Shell:** App Shell merupakan bagian dasar halaman yang dibuat terlebih dahulu untuk setiap rute dan berisi elemen-elemen yang tidak bergantung pada data URL. Konten yang disimpan dalam cache dapat dimasukkan apabila masa berlakunya masih minimal lima menit. Hal ini memungkinkan bagian halaman tersebut digunakan kembali dalam jangka waktu yang lebih lama. Pada rute yang menggunakan fungsi `cookies()` atau `headers()`, App Shell juga dapat memuat informasi sesi pengguna yang disimpan dalam cache pada sisi klien. Fitur ini digunakan sebagai data awal ketika pengguna berpindah halaman, tampilan sementara saat proses pemuatan belum selesai, serta tampilan cadangan pada ISR dengan Cache Components.

### B

- **Build Time:** Build Time merupakan tahap ketika aplikasi menjalani proses kompilasi. Pada tahap ini, Next.js mengubah kode program menjadi file yang telah dioptimalkan untuk penggunaan produksi, membuat halaman statis, serta mempersiapkan berbagai aset yang diperlukan sebelum aplikasi diterapkan.

### C

- **Cache Components:** Cache Components merupakan fitur yang memungkinkan penyimpanan sementara data pada tingkat komponen maupun fungsi dengan menggunakan perintah `"use cache"`. Fitur ini memungkinkan konten statis, konten yang tersimpan dalam cache, dan konten dinamis digunakan secara bersamaan dalam satu rute. Caranya dengan membuat struktur HTML statis yang dapat ditampilkan terlebih dahulu, sementara konten dinamis akan dimuat ketika sudah siap. Pengaturan durasi penyimpanan cache dapat dilakukan menggunakan `cacheLife()`, pemberian tanda pada data menggunakan `cacheTag()`, serta pembaruan cache sesuai kebutuhan melalui `updateTag()`.
- **Catch-all Segments:** Catch-all Segments merupakan bagian dari perutean dinamis yang memungkinkan satu rute menangani beberapa bagian URL sekaligus. Fitur ini menggunakan format `[...folder]/page.js` untuk menangkap seluruh bagian URL yang tersisa. Penggunaannya cocok untuk membuat fitur yang memiliki banyak halaman bertingkat, seperti situs dokumentasi dan pengelola berkas.
- **Client Bundles:** Client Bundles merupakan kumpulan kode JavaScript yang dikirimkan ke peramban (*browser*) agar dapat dijalankan pada sisi klien. Next.js secara otomatis membagi kode berdasarkan hubungan antarmodul untuk mengurangi ukuran data yang harus dimuat pada awal penggunaan. Dengan demikian, peramban hanya memuat kode yang diperlukan oleh halaman tertentu.
- **Client Component:** Client Component merupakan komponen React yang dijalankan pada sisi klien atau peramban. Dalam Next.js, komponen ini juga dapat ditampilkan melalui server ketika halaman pertama kali dibuat. Client Component mendukung penggunaan state, effects, pengelolaan interaksi pengguna, dan fitur bawaan peramban. Komponen ini ditandai dengan perintah `"use client"` pada bagian awal file.
- **Client-side Navigation:** Client-side Navigation merupakan teknik perpindahan halaman yang memungkinkan konten diperbarui tanpa harus memuat ulang seluruh halaman web. Next.js menggunakan komponen `<Link>` untuk menjalankan proses ini, sehingga tata letak yang digunakan bersama oleh beberapa halaman tetap dipertahankan dan kondisi peramban tidak berubah.
- **Client Cache:** Client Cache merupakan penyimpanan sementara dalam memori peramban yang digunakan untuk menyimpan RSC Payload dari halaman yang telah dikunjungi atau dimuat sebelumnya. Ketika pengguna berpindah halaman, Next.js dapat langsung menampilkan tata letak dan tampilan pemuatan yang tersimpan tanpa perlu mengirim permintaan baru ke server. Secara bawaan, halaman tidak disimpan dalam cache, tetapi dapat digunakan kembali ketika pengguna menggunakan tombol kembali atau maju pada peramban. Penyimpanan cache pada sisi klien akan dihapus ketika halaman dimuat ulang. Selain itu, cache dapat diperbarui atau dibatalkan melalui beberapa fungsi, seperti `revalidateTag`, `revalidatePath`, `updateTag`, `router.refresh`, `cookies.set`, dan `cookies.delete`. Durasi penyimpanan cache dapat diatur secara keseluruhan menggunakan `staleTimes` atau melalui properti `stale` pada `cacheLife` untuk setiap rute.
- **Code Splitting:** Code Splitting merupakan proses membagi kode JavaScript aplikasi menjadi beberapa bagian yang lebih kecil berdasarkan rute halaman. Dengan teknik ini, aplikasi tidak perlu memuat seluruh kode sekaligus, melainkan hanya kode yang dibutuhkan untuk membuka halaman tertentu. Hal tersebut dapat mempercepat proses pemuatan awal aplikasi. Next.js melakukan pembagian kode secara otomatis berdasarkan rute.

### D

- **Dynamic Rendering:** Dynamic Rendering merupakan proses menampilkan komponen ketika terdapat permintaan dari pengguna (*request time*), bukan pada saat aplikasi dibangun (*build time*). Suatu komponen akan menggunakan proses ini apabila memanfaatkan API yang membutuhkan informasi dari permintaan pengguna.
- **Dynamic Route Segments:** Dynamic Route Segments merupakan bagian dari sistem perutean yang memungkinkan halaman dibuat berdasarkan data yang tersedia ketika ada permintaan pengguna. Fitur ini menggunakan nama folder yang ditulis di dalam tanda kurung siku, seperti `[slug]`. Dengan demikian, pengembang dapat membuat halaman berdasarkan data yang berubah-ubah, misalnya artikel blog atau halaman produk.

### E

- **Environment Variables:** Environment Variables merupakan variabel yang berisi nilai konfigurasi aplikasi dan dapat diakses pada tahap pembangunan maupun ketika aplikasi dijalankan. Dalam Next.js, variabel yang diawali dengan `NEXT_PUBLIC_` dapat diakses melalui peramban, sedangkan variabel lainnya hanya tersedia pada sisi server.

### F

- **Error Boundary:** Error Boundary merupakan komponen React yang berfungsi menangkap kesalahan JavaScript pada komponen di dalamnya dan menampilkan tampilan pengganti ketika kesalahan terjadi. Dalam Next.js, pengembang dapat membuat file `error.js` agar suatu bagian rute secara otomatis dilengkapi dengan Error Boundary.
- **Font Optimization:** Font Optimization merupakan proses pengoptimalan penggunaan jenis huruf secara otomatis melalui fitur `next/font`. Next.js menyimpan file font secara mandiri, mengurangi perubahan tata letak yang tidak diinginkan, serta menerapkan pengaturan untuk meningkatkan kinerja aplikasi. Fitur ini mendukung penggunaan Google Fonts maupun file font lokal.
- **File-system caching:** File-system Caching merupakan fitur Turbopack yang menyimpan hasil proses kompilasi ke dalam penyimpanan perangkat agar dapat digunakan kembali pada proses berikutnya. Fitur ini mengurangi pekerjaan kompilasi berulang ketika menjalankan perintah `next dev` atau `next build`, sehingga proses pengembangan dan pembangunan aplikasi menjadi lebih cepat.

### H

- **Hydration:** Hydration merupakan proses React dalam menghubungkan kode JavaScript dan pengelola interaksi dengan elemen DOM yang sebelumnya telah dibuat oleh server dalam bentuk HTML statis. Proses ini membuat halaman yang awalnya hanya menampilkan konten menjadi interaktif. Selama proses berlangsung, React juga mencocokkan struktur HTML yang dibuat oleh server dengan kode JavaScript pada sisi klien.

### I

- **Import Aliases:** Import Aliases merupakan pengaturan jalur impor khusus yang digunakan untuk mempersingkat penulisan alamat direktori atau file yang sering digunakan. Fitur ini membantu mengurangi kerumitan penggunaan jalur relatif (*relative imports*), sehingga kode program menjadi lebih mudah dibaca, ditulis, dan dikelola.
- **Incremental Static Regeneration (ISR):** Incremental Static Regeneration (ISR) merupakan teknik yang memungkinkan pengembang memperbarui konten halaman statis tanpa harus membangun ulang seluruh situs web. Melalui teknik ini, halaman dapat dibuat secara statis dan diperbarui kembali di latar belakang ketika terdapat aktivitas pengunjung. Dengan demikian, konten situs dapat tetap diperbarui tanpa melakukan pembangunan ulang secara menyeluruh. *(Catatan: Dalam Next.js, ISR juga dikenal dengan istilah Revalidation, yaitu proses memperbarui atau memvalidasi kembali konten yang telah disimpan.)*
- **Intercepting Routes:** Intercepting Routes merupakan pola perutean yang memungkinkan suatu halaman ditampilkan dari bagian lain aplikasi tanpa harus meninggalkan tata letak yang sedang digunakan. Fitur ini berguna untuk menampilkan konten tertentu, seperti jendela pop-up atau modal, tanpa mengubah konteks halaman yang sedang dibuka. Meskipun demikian, alamat URL tetap dapat dibagikan kepada pengguna lain.
- **Image Optimization:** Image Optimization merupakan proses pengoptimalan gambar secara otomatis menggunakan komponen `<Image>`. Next.js dapat menyesuaikan gambar sesuai kebutuhan, menyediakan format gambar modern seperti WebP, serta mengatur pemuatan gambar secara bertahap (*lazy loading*) dan ukuran gambar agar sesuai dengan perangkat yang digunakan.

### L

- **Layout:** Layout merupakan bagian tampilan antarmuka yang digunakan secara bersama-sama oleh beberapa halaman dalam aplikasi. Layout memungkinkan elemen tertentu tetap dipertahankan ketika pengguna berpindah halaman, termasuk kondisi dan interaksi yang sedang berlangsung. Layout dibuat dengan mengekspor komponen React melalui file `layout.js`.
- **Loading UI:** Loading UI merupakan tampilan sementara yang ditampilkan ketika suatu halaman atau bagian rute sedang dalam proses pemuatan. Fitur ini dibuat dengan menambahkan file `loading.js` ke dalam folder tertentu. Selanjutnya, Next.js secara otomatis membungkus halaman menggunakan Suspense Boundary agar tampilan pemuatan dapat muncul sebelum konten utama selesai dimuat.

### M

- **Module Graph:** Module Graph merupakan gambaran hubungan ketergantungan antara berbagai file atau modul dalam suatu aplikasi. Setiap file berperan sebagai simpul (*node*), sedangkan hubungan impor dan ekspor antarmodul membentuk penghubung (*edge*). Next.js menganalisis hubungan tersebut untuk menentukan strategi penggabungan kode (*bundling*) dan pembagian kode (*code splitting*) yang paling sesuai.
- **Metadata:** Metadata merupakan informasi mengenai suatu halaman yang digunakan oleh peramban dan mesin pencari, seperti judul, deskripsi, dan gambar Open Graph. Dalam Next.js, metadata dapat ditentukan menggunakan `metadata` export atau fungsi `generateMetadata` yang ditempatkan pada file `layout` maupun `page`.
- **Memoization:** Memoization merupakan teknik penyimpanan sementara hasil dari suatu fungsi agar ketika fungsi yang sama dipanggil beberapa kali dalam satu proses rendering atau permintaan, fungsi tersebut hanya perlu dijalankan satu kali. Dalam Next.js, permintaan GET menggunakan `fetch` dengan URL dan opsi yang sama akan secara otomatis menerapkan memoization pada Server Components, layouts, pages, serta `generateMetadata` dan `generateStaticParams`. Namun, fitur ini tidak berlaku pada Route Handlers karena tidak termasuk dalam struktur komponen React. Untuk operasi selain `fetch`, memoization dapat dilakukan menggunakan fungsi `cache` dari React.
- **Middleware:** Middleware merupakan istilah yang sekarang dikenal sebagai Proxy dalam Next.js.

### N

- **Navigation Stages:** Navigation Stages merupakan tahapan ketika hasil proses yang dikerjakan oleh server mulai tersedia selama perpindahan halaman pada sisi klien. Dengan menggunakan Partial Prefetching, tahapan tersebut meliputi App Shell, proses pemuatan awal untuk setiap tautan, dan proses navigasi.
- **Not Found:** Not Found merupakan komponen khusus yang ditampilkan ketika suatu rute atau halaman tidak ditemukan atau ketika fungsi `notFound()` dipanggil. Komponen ini dibuat dengan menambahkan file `not-found.js` ke dalam direktori aplikasi. Fungsinya adalah memberikan tampilan khusus sebagai pemberitahuan bahwa halaman yang diminta tidak tersedia.

### P

- **Private Folders:** Private Folders merupakan folder yang namanya diawali dengan tanda garis bawah (*underscore*), seperti `_components`, sehingga tidak dianggap sebagai bagian dari sistem perutean. Folder ini digunakan untuk mengatur susunan kode dan menyimpan berbagai fungsi atau komponen yang dapat digunakan bersama tanpa membuat rute halaman yang bisa diakses secara langsung.
- **Page:** Page merupakan tampilan antarmuka yang memiliki konten khusus untuk suatu rute tertentu. Page dibuat dengan mengekspor komponen React melalui file `page.js` yang berada di dalam direktori `app`. Setiap halaman dapat memiliki tampilan dan konten yang berbeda sesuai dengan rute yang ditentukan.
- **Parallel Routes:** Parallel Routes merupakan pola perutean yang memungkinkan beberapa halaman ditampilkan secara bersamaan atau berdasarkan kondisi tertentu dalam satu tata letak yang sama. Fitur ini dibuat menggunakan slot bernama dengan format `@folder`. Penggunaannya cocok untuk membuat tampilan yang kompleks, seperti dasbor, jendela pop-up (modal), dan tata letak dengan beberapa bagian halaman.
- **Partial Prefetching:** Partial Prefetching merupakan teknik pemuatan awal sebagian konten halaman pada rute yang menggunakan Cache Components. Secara bawaan, komponen `<Link>` hanya memuat App Shell dari suatu rute, bukan keseluruhan halaman. Fitur ini dapat diaktifkan dengan mengatur `partialPrefetching: true` pada file `next.config.ts`. Tujuannya adalah mengurangi jumlah data yang perlu dimuat sebelum pengguna berpindah halaman.
- **Partial Prerendering (PPR):** Partial Prerendering merupakan teknik pengoptimalan proses rendering yang menggabungkan pembuatan halaman awal secara statis (*prerendering*) dengan proses rendering dinamis dalam satu rute. Melalui teknik ini, bagian halaman yang bersifat statis dapat ditampilkan terlebih dahulu, sedangkan konten dinamis akan dimuat secara bertahap ketika sudah siap. Dengan demikian, teknik ini menggabungkan keunggulan dari kedua metode rendering tersebut.
- **Prefetching:** Prefetching merupakan proses memuat suatu halaman di latar belakang sebelum pengguna membukanya. Next.js secara otomatis melakukan pemuatan awal terhadap halaman yang terhubung melalui komponen `<Link>` ketika tautan tersebut terlihat pada layar. Dengan cara ini, perpindahan antarhalaman dapat berlangsung lebih cepat dan terasa hampir seketika.
- **Prerendering:** Prerendering merupakan proses pembuatan tampilan komponen pada tahap Build Time atau di latar belakang ketika proses pembaruan ulang (*revalidation*) berlangsung. Hasil dari proses ini berupa HTML dan RSC Payload yang dapat disimpan dalam cache serta disajikan melalui CDN. Secara bawaan, Prerendering diterapkan pada komponen yang tidak menggunakan Request-time APIs.
- **Proxy:** Proxy merupakan file `proxy.js` yang digunakan untuk menjalankan kode pada sisi server sebelum suatu permintaan selesai diproses. Fitur ini digunakan untuk menjalankan berbagai fungsi pada server, seperti pencatatan aktivitas (*logging*), pengalihan halaman (*redirects*), dan penulisan ulang alamat rute (*rewrites*). Sebelumnya, fitur ini dikenal dengan nama Middleware.

### R

- **Redirect:** Redirect merupakan proses mengarahkan pengguna dari satu alamat URL ke alamat URL lainnya. Dalam Next.js, pengalihan halaman dapat diatur melalui file `next.config.js`, dikembalikan melalui Proxy, atau dijalankan secara langsung menggunakan fungsi `redirect()`. Fitur ini digunakan ketika pengguna perlu diarahkan ke halaman atau alamat yang berbeda dari alamat awal.
- **Request-time APIs:** Request-time APIs merupakan kumpulan fungsi yang digunakan untuk mengakses data khusus dari suatu permintaan pengguna. Penggunaan fungsi-fungsi ini menyebabkan komponen menjalankan proses Dynamic Rendering. Beberapa fungsi yang termasuk di dalamnya adalah:
  - `cookies()` – digunakan untuk mengakses cookie dari suatu permintaan.
  - `headers()` – digunakan untuk mengakses informasi header dari suatu permintaan.
  - `searchParams` – digunakan untuk mengakses parameter pencarian yang terdapat pada URL.
  - `draftMode()` – digunakan untuk mengaktifkan atau memeriksa mode draf.
- **Runtime Rendering:** Runtime Rendering merupakan istilah lain yang merujuk pada Dynamic Rendering, yaitu proses menampilkan komponen berdasarkan permintaan pengguna ketika aplikasi sedang dijalankan.
- **Revalidation:** Revalidation merupakan proses memperbarui data yang telah disimpan dalam cache agar informasi yang ditampilkan tetap sesuai dengan data terbaru. Proses ini dapat dilakukan berdasarkan waktu dengan menggunakan `cacheLife()` untuk mengatur durasi penyimpanan cache atau berdasarkan kebutuhan melalui `cacheTag()` untuk memberikan tanda pada data dan `updateTag()` untuk membatalkan cache yang sudah tidak diperlukan.
- **Rewrite:** Rewrite merupakan proses mengarahkan permintaan yang masuk dari suatu alamat URL ke alamat tujuan yang berbeda tanpa mengubah URL yang terlihat pada peramban. Pengaturan ini dapat dilakukan melalui file `next.config.js` atau Proxy. Fitur ini berguna untuk menghubungkan aplikasi dengan layanan eksternal maupun mengarahkan alamat URL lama ke tujuan yang baru.
- **Route Groups:** Route Groups merupakan fitur yang digunakan untuk mengelompokkan rute tanpa memengaruhi struktur alamat URL. Fitur ini dibuat dengan menuliskan nama folder di dalam tanda kurung, seperti `(marketing)`. Pengelompokan tersebut membantu pengembang mengatur rute yang saling berkaitan serta memungkinkan penggunaan tata letak (*layout*) yang berbeda untuk setiap kelompok rute.
- **Route Handler:** Route Handler merupakan fungsi yang bertugas menangani permintaan HTTP pada rute tertentu. Fitur ini dibuat melalui file `route.js` dan menggunakan Web Request serta Response APIs untuk mengelola permintaan dan memberikan respons. Route Handler mendukung beberapa metode HTTP, yaitu `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, dan `OPTIONS`.
- **Route Segment:** Route Segment merupakan bagian dari alamat URL yang berada di antara dua tanda garis miring. Dalam Next.js, setiap folder di dalam direktori `app` mewakili satu bagian dari struktur URL. Dengan demikian, susunan folder akan menentukan susunan alamat halaman dalam aplikasi.
- **RSC Payload:** RSC Payload merupakan representasi data dalam bentuk biner yang berukuran ringkas dan berisi struktur komponen React Server Components yang telah diproses. Data ini mencakup hasil tampilan Server Components, penanda untuk Client Components, serta properti (*props*) yang diteruskan di antara keduanya. RSC Payload digunakan untuk membantu proses komunikasi dan pengelolaan komponen antara sisi server dan sisi klien.

### S

- **Server Component:** Server Component merupakan jenis komponen bawaan yang digunakan dalam App Router. Komponen ini diproses dan ditampilkan melalui server, dapat mengambil data secara langsung, serta tidak menambah ukuran kumpulan kode JavaScript yang dikirimkan ke sisi klien. Namun, Server Component tidak dapat menggunakan state maupun API yang tersedia khusus pada peramban.
- **Server Action:** Server Action merupakan fungsi Server Function yang diteruskan ke Client Component sebagai properti (*props*) atau dihubungkan dengan tindakan pada formulir. Fitur ini umumnya digunakan untuk menangani pengiriman formulir dan perubahan data pada aplikasi.
- **Server Function:** Server Function merupakan fungsi asinkron yang dijalankan pada sisi server dan ditandai dengan perintah `"use server"`. Fungsi ini dapat dipanggil dari Client Components. Apabila diteruskan sebagai properti ke Client Component atau dihubungkan dengan tindakan formulir, Server Function tersebut disebut sebagai Server Action.
- **Static Export:** Static Export merupakan metode penerapan aplikasi yang menghasilkan situs web statis secara keseluruhan dalam bentuk file HTML, CSS, dan JavaScript. Fitur ini dapat diaktifkan dengan mengatur `output: 'export'` pada file `next.config.js`. Hasil dari Static Export dapat ditempatkan pada berbagai layanan server file statis tanpa memerlukan server Node.js.
- **Static Rendering:** Static Rendering merupakan istilah lain yang merujuk pada Prerendering, yaitu proses membuat tampilan komponen pada tahap pembangunan aplikasi atau ketika proses pembaruan ulang berlangsung. Hasilnya dapat disimpan dalam cache dan digunakan kembali ketika halaman diakses.
- **Static Assets:** Static Assets merupakan kumpulan file statis, seperti gambar, jenis huruf, video, dan media lainnya yang dapat ditampilkan secara langsung tanpa melalui proses pengolahan terlebih dahulu. File-file tersebut biasanya disimpan dalam direktori `public` dan dapat diakses menggunakan jalur relatif sesuai lokasi penyimpanannya.
- **Static Shell:** Static Shell merupakan struktur HTML halaman yang telah dibuat sebelumnya dan dapat langsung dikirimkan ke peramban. Dalam Partial Prerendering, Static Shell mencakup seluruh konten yang dapat ditampilkan secara statis serta tampilan pengganti (*fallback*) pada Suspense Boundary untuk konten dinamis yang akan dimuat kemudian.
- **Streaming:** Streaming merupakan teknik yang memungkinkan server mengirimkan bagian-bagian halaman kepada sisi klien secara bertahap sesuai dengan kesiapan kontennya, tanpa harus menunggu seluruh halaman selesai diproses. Fitur ini dapat digunakan secara otomatis melalui file `loading.js` atau dengan menambahkan `<Suspense>` secara manual.
- **Suspense Boundary:** Suspense Boundary merupakan komponen React `<Suspense>` yang membungkus konten asinkron dan menampilkan tampilan sementara (*fallback UI*) selama konten tersebut sedang dimuat. Dalam Next.js, Suspense Boundary menentukan batas antara bagian halaman yang ditampilkan secara statis (Static Shell) dan bagian yang dimuat secara bertahap (Streaming). Fitur ini memungkinkan penerapan Partial Prerendering.

### T

- **Turbopack:** Turbopack merupakan alat penggabung kode (*bundler*) berbasis bahasa pemrograman Rust yang dirancang untuk Next.js dengan kinerja tinggi. Turbopack menjadi bundler bawaan ketika menjalankan perintah `next dev` dan juga tersedia untuk `next build`. Dibandingkan dengan Webpack, Turbopack mampu melakukan proses kompilasi dengan waktu yang lebih cepat.
- **Tree Shaking:** Tree Shaking merupakan proses menghapus kode yang tidak digunakan dari kumpulan file JavaScript selama tahap pembangunan aplikasi. Next.js melakukan proses ini secara otomatis untuk mengurangi ukuran file hasil penggabungan kode (*bundle*), sehingga aplikasi dapat berjalan lebih efisien.

### U

- **URL Data:** URL Data merupakan informasi yang digunakan untuk mengidentifikasi suatu alamat URL, seperti jalur halaman (*pathname*) dan parameter pencarian (*query parameters*). Dalam App Router, informasi ini mencakup `params` dan `searchParams`, serta beberapa fungsi pada sisi klien yang digunakan untuk membacanya, seperti `usePathname` dan `useSearchParams`. URL Data dapat berbeda pada setiap tautan, bukan berdasarkan sesi pengguna. Oleh karena itu, informasi ini tidak dapat dimasukkan ke dalam App Shell yang digunakan bersama oleh beberapa halaman.
- **`"use cache"` Directive:** `"use cache"` Directive merupakan perintah yang digunakan untuk menandai suatu komponen atau fungsi agar hasilnya dapat disimpan dalam cache. Perintah ini dapat ditempatkan pada bagian awal file untuk menerapkan penyimpanan cache pada seluruh ekspor di dalam file tersebut. Selain itu, perintah ini juga dapat ditulis pada bagian awal fungsi atau komponen tertentu untuk membatasi penerapannya hanya pada bagian tersebut.
- **`"use client"` Directive:** `"use client"` Directive merupakan perintah khusus React yang digunakan untuk menandai batas antara kode yang dijalankan pada server dan kode yang dijalankan pada sisi klien. Perintah ini harus ditempatkan pada bagian awal file sebelum penulisan impor maupun kode lainnya. Penggunaannya menunjukkan bahwa komponen React, fungsi pendukung, deklarasi variabel, serta seluruh dependensi yang diimpor akan dimasukkan ke dalam kumpulan kode JavaScript untuk sisi klien (*client bundle*).
- **`"use server"` Directive:** `"use server"` Directive merupakan perintah yang digunakan untuk menandai suatu fungsi sebagai Server Function agar dapat dipanggil dari kode yang dijalankan pada sisi klien. Perintah ini dapat ditempatkan pada bagian awal file untuk menjadikan seluruh fungsi yang diekspor sebagai Server Functions. Selain itu, perintah ini juga dapat ditulis pada bagian awal fungsi tertentu untuk menerapkannya hanya pada fungsi tersebut.

### V

- **Version Skew:** Version Skew merupakan kondisi ketika aplikasi telah diperbarui ke versi terbaru, tetapi pengguna yang masih aktif menggunakan aplikasi dapat mengakses kode JavaScript, CSS, atau data dari versi sebelumnya. Perbedaan versi antara sisi klien dan server ini dapat menyebabkan beberapa masalah, seperti file yang tidak ditemukan, kesalahan pada Server Action, dan kegagalan saat berpindah halaman. Next.js menggunakan `deploymentId` untuk mendeteksi dan menangani perbedaan versi tersebut agar proses penggunaan aplikasi tetap berjalan dengan baik.

## Attribute
Informasi pelengkap pada dokumen ini tidak tersedia.

## Example
###  Code Snippet 1
```js
null
```

###  Code Snippet 2
```js
null
```

###  Code Snippet 3
```js
null
```

###  Code Snipet 4
```js
null
```

###  Code Snippet 5
```js
null
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak tersedia pada glosarium.

## Technical Summary
Glosarium Next.js berisi kumpulan istilah teknis yang menjelaskan konsep dan mekanisme kerja Next.js. Pembahasannya mencakup sistem perutean, rendering, caching, pengelolaan komponen React, optimasi aplikasi, serta proses komunikasi antara server dan klien.

## Spesifications
Informasi mengenai spesisifikasi tidak tersedia pada glosarium.

## Compatibility
| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference
Vercel. (2026). *Glossary*. Diakses 27 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/glossary
