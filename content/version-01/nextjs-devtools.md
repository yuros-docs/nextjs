---
date: 2026-12-28T10:47:00+07:00
title: DevTools
group: Next.js
sorts: 39
terms: programming
owner: Rafli Fajri Susanto - 1251170116
description: Dokumentasi mengenai penggunaan Next.js DevTools yang membahas pembukaan DevTools, penjelajahan menu, pemeriksaan Issues dan Insights, pengaturan indikator, serta konfigurasi Preferences untuk mendukung proses debugging dan pengembangan aplikasi Next.js.
---

## General

Next.js DevTools merupakan alat pengembangan yang digunakan untuk memeriksa kesalahan (errors), informasi route, dan kondisi pemuatan (loading states) ketika menjalankan perintah `next dev`. Secara default, indikator pengembangan akan muncul di sudut kiri bawah aplikasi.

### 1\. Membuka DevTools (Open DevTools)

Ketika menjalankan `next dev`, tombol Next.js DevTools akan muncul dalam bentuk logo N berbentuk lingkaran.

Klik tombol tersebut untuk membuka menu DevTools. Apabila indikator menutupi kontrol pada aplikasi, posisinya dapat dipindahkan ke sudut layar lainnya dengan cara menyeret indikator. Ketika Next.js sedang melakukan proses kompilasi atau rendering, informasi status akan ditampilkan di samping tombol.

### 2\. Menjelajahi Menu DevTools (Explore the Menu)

Menu DevTools menyediakan akses ke informasi route, alat debugging, dan pengaturan Preferences.

Berikut bagian-bagian menu yang tersedia:

* Bundler: Menampilkan bundler yang digunakan untuk menjalankan aplikasi, seperti Turbopack.

* Cache Components: Menunjukkan bahwa fitur Cache Components sedang diaktifkan.

* Navigation Inspector: Menghentikan sementara proses pemuatan halaman dan navigasi agar pengembang dapat memeriksa kondisi loading.

* Route Info: Menampilkan layout dan halaman dari route yang sedang dibuka. Pengembang dapat membuka file melalui editor atau melihat pratinjau batas loading, error, dan not-found yang tersedia. Pratinjau dapat dihapus untuk kembali ke tampilan normal.

* Preferences: Membuka pengaturan tampilan, visibilitas indikator, dan server pengembangan. Untuk menyembunyikan indikator, gunakan opsi Show indicator here.

Beberapa menu hanya akan ditampilkan apabila kondisi tertentu terpenuhi, dengan urutan sebagai berikut:

* Diagnostics: Berada di bagian paling atas dan menunjukkan jumlah Issue berwarna merah serta Insight berwarna kuning. Menu ini akan membuka bagian Issues apabila terdapat kesalahan, atau Insights apabila tidak terdapat kesalahan.

* Route: Berada di atas Bundler dan menunjukkan status Static atau Dynamic ketika Cache Components tidak diaktifkan.

* Request Insights: Berada di bawah Navigation Inspector dan menampilkan urutan permintaan, pengambilan data dari server, serta aktivitas cache ketika `experimental.requestInsights` diaktifkan. Agen dapat membaca informasi ini menggunakan MCP runtime tools.

* Cache: Berada di atas Route Info dan memberikan penjelasan mengenai kondisi cache Disabled atau Cold. Disabled berarti proses pemuatan melewati cache, misalnya setelah melakukan hard reload. Cold berarti proses pemuatan mengisi cache yang sebelumnya masih kosong. Muat ulang halaman untuk melihat urutan pemuatan menggunakan cache yang sudah terisi.

Navigation Inspector, Request Insights, dan Route Info tersedia pada App Router. Namun, Navigation Inspector memerlukan fitur Cache Components.

### 3\. Informasi Route (Route Information)

Ketika Cache Components tidak digunakan, menu Route akan menampilkan status Static untuk route yang telah melalui proses prerendering atau Dynamic untuk route yang dirender berdasarkan permintaan.

Klik bagian tersebut untuk melihat penjelasannya. Pengembang juga dapat menjalankan perintah `next build --debug` untuk memeriksa hasil proses build.

Apabila route yang diharapkan bersifat statis justru ditampilkan sebagai dinamis, terdapat beberapa hal yang perlu diperiksa:

* App Router: Periksa penggunaan request-time APIs dan permintaan data yang tidak menggunakan cache (uncached data requests). Jika suatu route membutuhkan proses rendering berdasarkan waktu permintaan, gunakan `loading.js` atau `Suspense` untuk melakukan streaming terhadap kontennya.

* Pages Router: Halaman yang menggunakan `getServerSideProps` atau `getInitialProps` akan bersifat dinamis.

Ketika Cache Components digunakan, informasi Static atau Dynamic tidak akan ditampilkan. Hal ini karena sebuah route dapat menggabungkan konten yang melalui proses prerendering dengan konten yang dirender berdasarkan waktu permintaan. Untuk memeriksa kondisi loading-nya, gunakan Navigation Inspector.

### 4\. Issues dan Insights

Indikator DevTools akan berkembang ketika Next.js memiliki informasi yang perlu ditampilkan.

* Issues: Menampilkan kesalahan yang terjadi di dalam aplikasi.

* Insights: Menampilkan panduan atau informasi tambahan, misalnya ketika data yang tidak menggunakan cache menghambat proses navigasi pada aplikasi yang menggunakan Cache Components.

Pilih jumlah Issue atau Insight yang ditampilkan untuk membuka tab terkait pada panel diagnostik. Panel tersebut juga dapat dibuka melalui menu Diagnostics di DevTools.

Hal yang perlu diketahui:

Next.js melakukan validasi navigasi di latar belakang. Oleh karena itu, sebuah Insight dapat muncul setelah halaman selesai ditampilkan. Jika sedang menguji kemunculan Insight tertentu, tunggu hingga indikator Insights muncul atau pesannya ditampilkan pada browser console. Terminal yang menjalankan `next dev` juga akan menampilkan pesan tersebut.

### 5\. Di Dalam Panel Diagnostik (Inside the Diagnostics Panel)

Gunakan tombol panah di bagian atas panel atau tombol panah kiri dan kanan pada keyboard untuk berpindah di antara laporan. Pada sudut kanan atas, terdapat informasi mengenai versi Next.js dan bundler yang digunakan.

DevTools menampilkan Issue yang terjadi saat aplikasi berjalan berdasarkan urutan informasi yang diterima, termasuk penolakan Promise yang tidak ditangani pada browser.

Apabila beberapa Issue muncul secara bersamaan, kesalahan pertama yang terlihat belum tentu menjadi penyebab utama. Sebagai contoh, setelah terjadi hydration mismatch, React dapat melakukan rendering ulang terhadap bagian komponen yang terdampak di sisi klien dan menampilkan peringatan mengenai elemen `<script>` di dalamnya. Memperbaiki hydration mismatch tersebut dapat menghilangkan kedua pesan kesalahan.

Panel diagnostik memiliki beberapa bagian berikut:

* Error Message and Toolbar: Tombol Copy Error Info digunakan untuk menyalin pesan kesalahan beserta stack trace dan potongan kode yang tersedia. Ikon buku akan membuka dokumentasi terkait apabila tersedia. Untuk melakukan debugging server melalui Chrome, gunakan ikon Node.js untuk menghubungkan inspector, kemudian klik ikon tersebut untuk menyalin URL DevTools.

* Source: Ketika DevTools berhasil menemukan sumber kode, baris yang berkaitan dengan kesalahan akan ditandai. Pilih Open in Editor untuk membuka baris tersebut di editor proyek. Navigation Insights juga dapat menampilkan kartu perbaikan di bawah potongan kode.

* Call Stack: Setiap frame menunjukkan pemanggilan fungsi. Gunakan ikon editor untuk membuka sumber kode atau pilih Show di samping jumlah frame untuk menampilkan pemanggilan yang sebelumnya diabaikan dari dependensi. Jika sebuah kesalahan membungkus kesalahan lainnya menggunakan `cause`, pesan dan stack trace awal dapat ditemukan pada bagian Caused by.

### 6\. Kartu Perbaikan pada Navigation Insights (Fix Cards in Navigation Insights)

Ketika Instant Navigation validation menemukan operasi yang menghambat proses navigasi, periksa bagian Ways to fix this yang berada di bawah sumber kode.

Kartu perbaikan yang ditampilkan bergantung pada penyebab terhambatnya route. Sebagai contoh, apabila suatu permintaan membutuhkan data terbaru, pilihan Stream memungkinkan bagian halaman lainnya tetap ditampilkan selama data sedang dimuat. Sementara itu, apabila hasil data dapat digunakan kembali, pilih Cache.

Terdapat dua contoh penerapan yang ditampilkan:

Stream

```
<Suspense fallback={…}>
  <DataChild />
</Suspense>
```

Kode tersebut menunjukkan penggunaan `Suspense` untuk membungkus atau memindahkan komponen ke dalam batas pemuatan sehingga bagian halaman lainnya dapat ditampilkan selama data sedang dimuat.

Cache

```
async function Posts() {
  "use cache"
  return <List items={…} />
}
```

Kode tersebut menunjukkan penggunaan direktif `"use cache"` untuk melakukan caching terhadap komponen atau data agar hasilnya dapat digunakan kembali.

Klik salah satu kartu untuk membaca panduan perbaikannya. Pada panel tersebut, tombol Copy prompt digunakan untuk menyalin instruksi perbaikan beserta informasi diagnostik yang dapat dibagikan kepada coding agent.

Untuk contoh yang menggunakan streaming dan caching secara bersamaan, pengembang dapat melihat panduan Instant Navigation atau memeriksa daftar validation messages.

### 7\. Menyembunyikan Indikator (Collapse the Badge)

Klik ikon panah (`‹`) pada bagian akhir indikator untuk menyembunyikannya sehingga hanya tombol DevTools dan jumlah diagnostik yang ditampilkan.

Jumlah yang ditampilkan mencakup Issues dan Insights. Sebagai contoh, satu Issue dan satu Insight akan menampilkan jumlah keseluruhan sebanyak dua.

Klik tombol Next.js DevTools untuk menampilkan kembali indikator, kemudian pilih Issues atau Insights untuk membuka kembali tab yang diinginkan.

Ketika indikator dalam kondisi tidak aktif disembunyikan, tombol `×` akan menggantikan ikon panah dan menutup indikator diagnostik hingga muncul informasi diagnostik baru. Kesalahan proses build akan tetap tersedia sampai diperbaiki.

### 8\. Memindahkan Indikator (Move the Badge)

Tutup seluruh panel DevTools yang sedang terbuka, kemudian seret indikator ke sudut lain sesuai kebutuhan.

Pengembang juga dapat memilih posisi sudut melalui menu Position pada Preferences. Untuk menentukan posisi awal indikator pada proyek, gunakan konfigurasi `devIndicators.position`.

Dalam proses otomatisasi browser, apabila indikator menghalangi tampilan, sembunyikan atau pindahkan indikator tersebut daripada mengatur `instant = false`. Pengaturan tersebut akan menonaktifkan Instant Navigation validation pada route.

Sebagai contoh, dokumentasi menggunakan Playwright untuk menyembunyikan indikator apabila tombol Collapse badge tersedia.

### 9\. Preferences

Buka Preferences melalui menu DevTools. Setiap tanda tanya (`?`) yang tersedia akan mengarahkan pengguna ke bagian panduan yang sesuai.

Pengaturan Preferences ditampilkan berdasarkan urutan dari bagian paling atas hingga paling bawah pada panel.

### Theme

Pada bagian Appearance, pilih salah satu tema yang tersedia untuk DevTools:

* System

* Light

* Dark

### Position

Pilih salah satu dari empat sudut layar untuk menentukan posisi indikator.

Memindahkan indikator dengan cara menyeretnya juga akan memperbarui pengaturan posisi yang sama. Untuk mengatur posisi awal indikator melalui konfigurasi `next.config`, gunakan `devIndicators.position`.

### Size

Pilih ukuran Small, Medium, atau Large untuk mengatur skala indikator dan panel DevTools.

### Show Indicator

Pada bagian Indicator, nonaktifkan Show indicator untuk menyembunyikan indikator ketika tidak ada aktivitas sekaligus menutup diagnostik yang sedang ditampilkan.

Kesalahan dan Insights baru tetap akan muncul, begitu juga dengan kesalahan proses build yang tetap tersedia.

Klik Undo pada pemberitahuan sementara untuk menampilkan kembali indikator. Pengembang juga dapat menggunakan shortcut yang telah direkam atau memulai ulang development server. Jika diagnostik baru muncul, buka DevTools → Preferences dan aktifkan kembali Show indicator.

Penyembunyian indikator hanya berlaku sampai development server dimulai ulang atau satu hari berlalu. Setelah waktu tersebut, muat ulang halaman agar indikator kembali ditampilkan.

Untuk menyembunyikan indikator yang tidak aktif melalui konfigurasi, gunakan `devIndicators: false`. Ubah kembali pengaturan tersebut untuk menampilkan indikator pada proyek.

### Keyboard Shortcut

Gunakan pengaturan Shortcut untuk menampilkan atau menyembunyikan indikator. Browser akan menyimpan shortcut tersebut untuk aplikasi yang digunakan.

Jika shortcut tidak lagi berfungsi setelah melakukan pembaruan Next.js, rekam kembali shortcut melalui DevTools → Preferences.

Langkah-langkah mengatur shortcut:

* Klik Record shortcut. Kolom akan berubah menjadi Press shortcut….

* Tekan kombinasi tombol yang diinginkan. Kolom akan menampilkan tombol yang dipilih dan sesaat menunjukkan status Saved.

* Klik di luar kolom. Tekan kombinasi tombol yang telah direkam untuk menyembunyikan indikator, kemudian tekan kembali kombinasi tersebut untuk menampilkannya.

Klik kombinasi tombol yang telah disimpan untuk merekam penggantinya, atau klik tanda `×` untuk menghapusnya.

Jika belum ada shortcut yang direkam, pemberitahuan penyembunyian indikator akan mengarahkan pengguna untuk memulai ulang development server agar indikator dapat ditampilkan kembali.

### Restart Dev Server

Pada bagian Dev server, klik Restart untuk memulai ulang server langsung melalui browser.

Proses ini tetap mempertahankan cache bundler yang sedang digunakan.

### Reset Bundler Cache

Klik Reset untuk menghapus cache sistem file bundler, kemudian memulai ulang development server.

Gunakan pengaturan ini ketika kesalahan lama masih muncul atau perubahan yang dilakukan belum terlihat.

Opsi ini hanya tersedia untuk bundler yang mendukung penyimpanan cache secara persisten.

### 10\. Langkah Selanjutnya (Next Steps)

Setelah memahami penggunaan Next.js DevTools, pengembang dapat mempelajari beberapa dokumentasi terkait berikut:

* [devIndicators](https://nextjs.org/docs/app/api-reference/config/next-config-js/devIndicators?utm_source=chatgpt.com): Mempelajari cara mengatur posisi dan visibilitas indikator pengembangan Next.js melalui konfigurasi `devIndicators`.

* [Instant Navigation](https://nextjs.org/docs/app/guides/instant-navigation?utm_source=chatgpt.com): Mempelajari cara menyusun aplikasi agar dapat melakukan prefetch dan prerender lebih banyak konten sehingga pemuatan halaman dan navigasi klien berlangsung secara instan.

* [Debugging](https://nextjs.org/docs/app/guides/debugging?utm_source=chatgpt.com): Mempelajari cara melakukan debugging pada aplikasi Next.js menggunakan VS Code, Chrome DevTools, atau Firefox DevTools.

## Attribute

Berikut atribut, fungsi, dan istilah teknis yang terdapat dalam dokumentasi Next.js DevTools:

* `next dev`: Perintah untuk menjalankan development server Next.js sekaligus mengaktifkan indikator DevTools.

* Bundler: Sistem yang digunakan untuk memproses dan menggabungkan kode aplikasi, seperti Turbopack.

* Cache Components: Fitur yang memungkinkan penggunaan caching pada komponen.

* Navigation Inspector: Alat untuk memeriksa proses navigasi dan kondisi loading halaman.

* Route Info: Bagian yang menampilkan informasi layout dan halaman dari route yang sedang dibuka.

* Preferences: Bagian untuk mengatur tampilan, indikator, shortcut, dan development server.

* Diagnostics: Bagian yang menampilkan jumlah Issue dan Insight.

* Issues: Informasi mengenai kesalahan yang terjadi pada aplikasi.

* Insights: Informasi dan panduan untuk membantu mengidentifikasi permasalahan performa atau navigasi.

* Request Insights: Fitur untuk melihat urutan permintaan, server fetches, dan aktivitas cache.

* `experimental.requestInsights`: Konfigurasi untuk mengaktifkan Request Insights.

* Static: Status route yang telah melalui proses prerendering.

* Dynamic: Status route yang dirender berdasarkan permintaan.

* `next build --debug`: Perintah untuk memeriksa informasi hasil proses build.

* `loading.js`: File yang digunakan untuk menentukan tampilan loading pada route.

* `Suspense`: Komponen React untuk mengatur batas pemuatan konten.

* `getServerSideProps`: Fungsi pada Pages Router yang menyebabkan halaman dirender secara dinamis.

* `getInitialProps`: Fungsi pada Pages Router yang menyebabkan halaman dirender secara dinamis.

* `devIndicators.position`: Konfigurasi untuk menentukan posisi awal indikator pengembangan.

* `devIndicators: false`: Konfigurasi untuk menyembunyikan indikator pengembangan yang tidak aktif.

* `instant = false`: Pengaturan yang menonaktifkan Instant Navigation validation pada route.

* Playwright: Alat otomatisasi browser yang dapat digunakan untuk berinteraksi dengan indikator DevTools.

* Theme: Pengaturan tampilan DevTools dengan pilihan System, Light, dan Dark.

* Position: Pengaturan posisi indikator pada salah satu dari empat sudut layar.

* Size: Pengaturan ukuran indikator dan panel DevTools dengan pilihan Small, Medium, dan Large.

* Keyboard Shortcut: Kombinasi tombol untuk menampilkan atau menyembunyikan indikator.

* Restart Dev Server: Fungsi untuk memulai ulang development server tanpa menghapus cache bundler.

* Reset Bundler Cache: Fungsi untuk menghapus cache sistem file bundler sekaligus memulai ulang development server.

* `"use cache"`: Direktif untuk melakukan caching terhadap komponen atau data.

* `<DataChild />`: Komponen yang ditempatkan di dalam batas `Suspense` pada contoh penggunaan streaming.

* `<List items={…} />`: Komponen yang digunakan dalam contoh penerapan caching.

## Example

### Code Snippet 1

Menyembunyikan Indikator DevTools Menggunakan Playwright

Contoh berikut merupakan kode yang diambil langsung dari dokumentasi resmi Next.js tanpa perubahan susunan, nilai, maupun penambahan kode.

Kode ini digunakan untuk memeriksa apakah tombol Collapse badge tersedia. Jika tombol tersebut terlihat, Playwright akan mengekliknya untuk menyembunyikan indikator DevTools.

```typescript
const collapse = page.getByRole('button', { name: 'Collapse badge' })
if (await collapse.isVisible()) {
  await collapse.click()
}
```

### Code Snippet 2

Menggunakan Suspense untuk Streaming Konten

Contoh ini menggunakan kode asli dari bagian Fix Cards in Navigation Insights. Penerapannya ditujukan untuk menempatkan komponen di dalam `Suspense` sehingga bagian halaman lainnya dapat tetap ditampilkan selama komponen tersebut dimuat.

```tsx
<Suspense fallback={…}>
  <DataChild />
</Suspense>
```

### Code Snippet 3

Mengaktifkan Cache pada Komponen Posts

Contoh berikut menggunakan kode asli dokumentasi dengan direktif `"use cache"`. Kode ini menunjukkan penerapan caching pada komponen Posts agar hasilnya dapat digunakan kembali.

```tsx
async function Posts() {
  "use cache"
  return <List items={…} />
}
```

### Code Snippet 4

Menggunakan Caching pada Komponen Articles

Contoh ini merupakan penyesuaian dari kode asli pada Code Snippet 3. Nama fungsi `Posts` diubah menjadi `Articles`, sedangkan direktif `"use cache"` dan struktur kode lainnya tetap dipertahankan.

```tsx
async function Articles() {
  "use cache"
  return <List items={…} />
}
```

### Code Snippet 5

Menggunakan Playwright untuk Menyembunyikan Badge

Contoh ini merupakan penyesuaian dari kode Playwright pada Code Snippet 1. Nama variabel `collapse` diubah menjadi `badge`, sedangkan fungsi pemeriksaan visibilitas dan tindakan klik tetap menggunakan kode serta logika yang sama dari dokumentasi.

```typescript
const badge = page.getByRole('button', { name: 'Collapse badge' })
if (await badge.isVisible()) {
  await badge.click()
}
```

## Security and Privacy

Dokumentasi Next.js DevTools tidak membahas aspek keamanan dan privasi secara khusus. Pembahasannya berfokus pada penggunaan alat pengembangan untuk memeriksa kesalahan, informasi route, kondisi loading, diagnostik, dan pengaturan development server.

## Technical Summary

* Next.js DevTools merupakan alat bawaan yang dapat digunakan ketika menjalankan `next dev`.

* Indikator DevTools muncul di sudut kiri bawah aplikasi dan dapat dipindahkan sesuai kebutuhan.

* Menu DevTools menyediakan akses ke Bundler, Cache Components, Navigation Inspector, Route Info, dan Preferences.

* Diagnostics digunakan untuk menampilkan Issues dan Insights yang ditemukan selama aplikasi berjalan.

* Route Information membantu memeriksa status Static dan Dynamic ketika Cache Components tidak digunakan.

* Navigation Inspector digunakan untuk memeriksa kondisi loading dan navigasi.

* Panel diagnostik menyediakan informasi pesan kesalahan, sumber kode, dan Call Stack.

* Fix Cards memberikan arahan perbaikan melalui pendekatan streaming menggunakan `Suspense` atau caching menggunakan `"use cache"`.

* Preferences memungkinkan pengembang mengatur tema, posisi, ukuran, visibilitas indikator, dan shortcut keyboard.

* Restart Dev Server dapat dilakukan langsung melalui browser tanpa menghapus cache bundler.

* Reset Bundler Cache digunakan untuk menghapus cache sistem file bundler dan memulai ulang development server.

## Specifications

* Framework: Next.js.

* Versi dokumentasi: Next.js 16.5.3.

* Lingkungan penggunaan: Development environment.

* Perintah utama: `next dev`.

* Router: App Router dan Pages Router.

* Bundler: Mendukung bundler seperti Turbopack.

* Bahasa pemrograman: JavaScript dan TypeScript.

* Library terkait: React.

* Komponen terkait: `Suspense`.

* Alat otomatisasi browser: Playwright.

* Konfigurasi: `next.config` dan `devIndicators`.

* Cache: Mendukung pengaturan cache bundler yang persisten pada bundler yang menyediakan kemampuan tersebut.

* Shortcut: Dapat dikonfigurasi melalui Preferences pada browser.

## Compatibility

### App Router

* Navigation Inspector tersedia pada App Router.

* Request Insights tersedia pada App Router.

* Route Info tersedia pada App Router.

* Navigation Inspector membutuhkan fitur Cache Components.

### Pages Router

* Halaman yang menggunakan `getServerSideProps` akan memiliki status Dynamic.

* Halaman yang menggunakan `getInitialProps` juga akan memiliki status Dynamic.

* Pemeriksaan status route dapat dilakukan melalui informasi Route ketika Cache Components tidak digunakan.

### React

* `Suspense` digunakan untuk mengatur batas pemuatan komponen.

* `"use cache"` digunakan untuk melakukan caching terhadap komponen atau data.

* React dapat melakukan rendering ulang pada bagian komponen yang mengalami hydration mismatch.

### Bundler

* DevTools dapat menampilkan informasi bundler yang digunakan, seperti Turbopack.

* Restart Dev Server mempertahankan cache bundler.

* Reset Bundler Cache tersedia pada bundler yang mendukung penyimpanan cache secara persisten.

### Playwright

* Dapat digunakan untuk mengotomatisasi interaksi dengan indikator Next.js DevTools.

* Dokumentasi menyediakan contoh penggunaan `getByRole`, `isVisible()`, dan `click()` untuk menyembunyikan indikator.

* Indikator yang menghalangi tampilan sebaiknya dipindahkan atau disembunyikan daripada menonaktifkan Instant Navigation validation menggunakan `instant = false`.

## Reference

Vercel. (2026, December 2). How to use Next.js DevTools. Next.js Documentation. [https://nextjs.org/docs/app/guides/devtools](https://nextjs.org/docs/app/guides/devtools?utm_source=chatgpt.com)
