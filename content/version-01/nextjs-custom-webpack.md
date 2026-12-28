---
date: 2026-12-28T19:30:00+07:00
title: Custom Webpack
group: Next.js
sorts: 35
terms: programming
owner: Rafli Fajri Susanto - 1251170116
description: Dokumentasi mengenai penggunaan versi Webpack kustom pada Next.js yang membahas instalasi, konfigurasi, penggunaan opsi --custom-webpack, serta pengaturan pnpm dengan restricted hoisting.
---

## **General**

### **Pengertian Custom Webpack**

Secara default, ketika menggunakan opsi `--webpack`, Next.js akan menggunakan versi webpack yang sudah disertakan di dalam Next.js. Namun, apabila ingin menggunakan versi webpack yang dipasang sendiri pada aplikasi, pengembang perlu menginstal webpack ke dalam proyek dan menambahkan opsi `--custom-webpack` pada perintah `next dev` atau `next build`.

Perintah untuk menjalankan proses pengembangan dan produksi harus dilakukan secara terpisah. Perlu diperhatikan bahwa perintah `next dev` akan terus berjalan sampai dihentikan secara manual.

### **Menggunakan Versi Webpack Kustom**

Untuk menggunakan versi webpack yang dipasang sendiri, pengembang perlu menginstal webpack melalui direktori aplikasi. Berikut contoh perintah menggunakan pnpm:

```
pnpm add -D webpack@^5.98.0
pnpm next dev --custom-webpack
pnpm next build --custom-webpack
```

Penggunaan versi webpack kustom memiliki risiko yang perlu diperhatikan. Next.js tidak melakukan validasi terhadap versi webpack yang telah dipasang. Oleh karena itu, kompatibilitas dengan versi lainnya tidak dapat dijamin.

Contoh pada dokumentasi menggunakan versi `^5.98.0`. Fitur ini telah diuji menggunakan webpack versi `5.98.0` dan `5.111.0`.

Perintah instalasi harus dijalankan dari direktori aplikasi. Versi webpack kustom akan tersedia ketika Next.js memproses file `next.config.js`. Dengan demikian, konfigurasi webpack dan plugin yang digunakan dapat mengimpor versi webpack tersebut.

Apabila webpack belum terpasang di dalam aplikasi, penggunaan opsi `--custom-webpack` akan menampilkan informasi mengenai cara memasangnya.

### **Menggunakan pnpm dengan Restricted Hoisting**

Ketika menggunakan pnpm dengan pengaturan *restricted hoisting*, Next.js tetap dapat menemukan webpack secara langsung dari aplikasi meskipun pnpm tidak melakukan hoisting terhadap paket tersebut.

Namun, plugin webpack kustom atau alat lain yang digunakan dalam workspace mungkin mencari webpack dari lokasi paketnya masing-masing. Apabila paket tersebut tidak dapat ditemukan karena pengaturan hoisting pnpm dibatasi, tambahkan `webpack` ke dalam `hoistPattern` yang sudah ada pada file `pnpm-workspace.yaml` di direktori utama workspace.

Contoh konfigurasi `pnpm-workspace.yaml`:

```
hoistPattern:
  - '*eslint*' # Contoh pola yang sudah ada; tetap gunakan pola milikmu.
  - webpack
```

Pola lain yang sebelumnya sudah digunakan oleh proyek harus tetap dipertahankan. Apabila menggunakan pengaturan default pnpm, yaitu `hoistPattern: ['*']`, konfigurasi tambahan ini tidak diperlukan.

Namun, jika seluruh proses hoisting telah dinonaktifkan menggunakan `hoist: false`, pengaturan hoisting perlu diaktifkan kembali sebelum menggunakan `hoistPattern`.

## **Attributes**

Dokumentasi Custom Webpack tidak menyediakan atribut atau opsi konfigurasi khusus. Namun, terdapat beberapa perintah dan konfigurasi yang digunakan dalam penerapannya.

- `--webpack`**:** Menggunakan versi webpack yang sudah disertakan dalam Next.js.
- `--custom-webpack`**:** Menggunakan versi webpack yang telah dipasang sendiri pada aplikasi.
- `next dev`**:** Menjalankan aplikasi dalam mode pengembangan.
- `next build`**:** Menjalankan proses pembangunan aplikasi untuk produksi.
- `webpack@^5.98.0`**:** Versi webpack yang digunakan dalam contoh dokumentasi.
- `hoistPattern`**:** Pengaturan pnpm untuk menentukan pola paket yang dapat dilakukan hoisting.
- `hoist: false`**:** Pengaturan pnpm yang menonaktifkan proses hoisting.

## **Example**

Berikut adalah lima potongan kode yang diambil dari Custom Webpack Next.js

### **Code Snippet 1**

```
pnpm add -D webpack@^5.98.0
pnpm next dev --custom-webpack
pnpm next build --custom-webpack
```

### **Code Snippet 2**

```
pnpm add -D webpack@5.111.0
pnpm next dev --custom-webpack
pnpm next build --custom-webpack
```

### **Code Snippet 3**

```
pnpm add -D webpack@^5.98.0
pnpm next dev --custom-webpack
```

### **Code Snippet 4**

```
pnpm add -D webpack@^5.98.0
pnpm next build --custom-webpack
```

### **Code Snippet 5**

```
hoistPattern:
  - '*eslint*'
  - webpack
```

## **Security and Privacy**

Dokumentasi Custom Webpack tidak memiliki pembahasan khusus mengenai keamanan dan privasi.

Namun, dokumentasi memberikan peringatan bahwa penggunaan versi webpack kustom memiliki risiko karena Next.js tidak melakukan validasi terhadap versi webpack yang dipasang. Oleh karena itu, kompatibilitas dengan versi lainnya tidak dapat dijamin.

## **Technical Summary**

Custom Webpack merupakan pengaturan yang memungkinkan pengembang menggunakan versi webpack yang dipasang sendiri pada aplikasi Next.js, bukan versi webpack yang sudah disertakan secara bawaan.

Penerapannya dilakukan dengan menginstal webpack ke dalam proyek dan menambahkan opsi `--custom-webpack` pada perintah `next dev` atau `next build`.

Selain itu, penggunaan pnpm dengan pengaturan restricted hoisting mungkin memerlukan penyesuaian pada `hoistPattern` agar plugin webpack dan alat lain dalam workspace dapat menemukan paket webpack.

## **Specification**

Dokumentasi Custom Webpack mencantumkan spesifikasi versi webpack yang digunakan dalam pengujian, yaitu:

- Versi webpack contoh: `^5.98.0`.
- Versi webpack yang telah diuji: `5.98.0` dan `5.111.0`.
- Package manager yang dicontohkan: pnpm.
- File konfigurasi pnpm: `pnpm-workspace.yaml`.
- File konfigurasi webpack Next.js: `next.config.js`.

## **Compatibility**

Custom Webpack memiliki beberapa ketentuan kompatibilitas berdasarkan dokumentasi, yaitu:

- **Next.js:** Versi webpack kustom dapat digunakan melalui opsi `--custom-webpack` pada perintah `next dev` dan `next build`.
- **Webpack:** Fitur ini telah diuji menggunakan webpack versi `5.98.0` dan `5.111.0`. Namun, kompatibilitas dengan versi lainnya tidak dijamin.
- **pnpm:** Next.js dapat menemukan webpack langsung dari aplikasi meskipun pnpm tidak melakukan hoisting terhadap paket tersebut.
- **Plugin Webpack:** Plugin webpack kustom atau alat lain dalam workspace mungkin memerlukan webpack pada lokasi paketnya masing-masing. Pengaturan `hoistPattern` dapat digunakan apabila paket tersebut tidak ditemukan.
- **npm dan Yarn:** Instalasi webpack dapat dilakukan menggunakan package manager lain, dengan menyesuaikan perintah instalasi dan eksekusi yang digunakan.

## **References**

1\. Next.js. (2026). *How to use a custom webpack version in Next.js*. Next.js Documentation.

[https://nextjs.org/docs/app/guides/custom-webpack](https://nextjs.org/docs/app/guides/custom-webpack?utm_source=chatgpt.com).
