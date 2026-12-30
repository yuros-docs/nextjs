
---
date: 2026-12-27T23:00:00+07:00
title: "Fast Refresh"
group: "Next.js"
sorts: 61
terms: "framework"
owner: Shafiyyah Az Zahra
description: "Documentation on Fast Refresh in Next.js, explaining how changes to React components are applied during development without losing component state, along with its behavior, limitations, and troubleshooting guidance"
---

## General
Fast Refresh merupakan fitur React yang terintegrasi dengan Next.js dan memungkinkan halaman pada peramban diperbarui secara langsung ketika pengembang menyimpan perubahan pada file. Fitur ini tetap mempertahankan sementara kondisi (*state*) pada sisi klien sehingga pengembang tidak perlu memuat ulang halaman secara keseluruhan. Fast Refresh tersedia secara otomatis pada seluruh aplikasi Next.js versi 9.4 atau yang lebih baru.

### Cara Kerja Fast Refresh
- Jika pengembang mengubah file yang hanya mengekspor komponen React, Fast Refresh akan memperbarui kode pada file tersebut dan menjalankan ulang komponen yang bersangkutan. Perubahan dapat dilakukan pada berbagai bagian, seperti gaya tampilan (*styles*), logika rendering, pengelola interaksi (*event handlers*), maupun efek (*effects*).
- Jika pengembang mengubah file yang memiliki ekspor selain komponen React, Fast Refresh akan menjalankan ulang file tersebut beserta file lain yang mengimpornya. Sebagai contoh, jika `Button.js` dan `Modal.js` sama-sama mengimpor `theme.js`, perubahan pada `theme.js` akan memengaruhi dan memperbarui kedua komponen tersebut.
- Jika pengembang mengubah file yang juga diimpor oleh file di luar struktur React, Fast Refresh akan beralih ke proses pemuatan ulang halaman secara keseluruhan (*full reload*). Kondisi ini dapat terjadi ketika suatu file menampilkan komponen React sekaligus mengekspor nilai yang digunakan oleh file non-React. Sebagai contoh, sebuah komponen mengekspor konstanta yang kemudian diimpor oleh file utilitas non-React. Untuk mengatasi hal tersebut, konstanta dapat dipindahkan ke file terpisah agar bisa diimpor oleh kedua file yang membutuhkannya. Dengan demikian, Fast Refresh dapat kembali berfungsi. Permasalahan serupa umumnya dapat diatasi dengan cara yang sama.

### Error Resilience
#### Syntax Errors
Fast Refresh mendukung penanganan kesalahan selamam proses pengembangan. Ketika terjadi kesalahan sintaks (*syntax error*), pengembang cukup memperbaiki dan menyimpan kembali file tanpa perlu memuat ulang aplikasi. Sementara itu, ketika terjadi *runtime error*, Next.js menampilkan pemberitahuan kesalahan melalui tampilan khusus (*contextual overlay*). Setelah keselahan diperbaiki, pemberitahuan tersebut akan menghilang secara otomatis. Penggunaan error boundaries juga dapat membantu proses rendering kembali setelah terjadi kesalahan.

#### Runtime Errors
Jika terjadi kesalahan saat komponen dijalankan, Fast Refresh akan menampilkan pesan kesalahan melalui overlay. Setelah kesalahan diperbaiki, overlay akan otomatis menghilang tanpa perlu memuat ulang aplikasi. Adapun state komponen tetap dipertahankan jika kesalahan tidak terjadi saat proses rendering. Namun, jika kesalahan terjadi saat rendering, React akan memasang ulang aplikasi menggunakan kode yang telah diperbarui. Penggunaan error boundaries memungkinkan react mencoba kembali proses rendering setelah terjadi kesalahan sehingga kondisi aplikasi tidak selalu harus diatur ulang ke kondisi awal.

### Limitation
Fast Refresh berusaha mempertahankan *local state* React pada komponen yang sedang diedit, tetapi hanya jika hal tersebut aman dilakukan. Berikut beberapa alasan mengapa *local state* mungkin diatur ulang setiap kali sedang mengedit file:
- *Local state* tidak dipertahankan pada komponen berbasis class (hanya komponen berbasis fungsi dan Hooks yang dapat mempertahankan state).
- File yang sedang kamu edit mungkin memiliki ekspor lain selain komponen React.
- Terkadang, sebuah file mengekspor hasil pemanggilan *higher-order component* seperti `HOC(WrappedComponent)`. Jika komponen yang dihasilkan berupa class, state-nya akan diatur ulang.
- Fungsi panah anonim seperti `export default () => <div />;` menyebabkan Fast Refresh tidak dapat mempertahankan *local state* komponen. Untuk proyek dengan basis kode yang besar, kamu dapat menggunakan `name-default-component` codemod.


### Fast Refresh and Hooks
Fast Refresh berusaha mempertahankan state komponen ketika terjadi perubahan kode. `UseState` dan `useRef` akan mempertahankan nilai sebelumnya selama argumen dan urutan pemanggilan Hooks tidak berubah. Sementara itu, Hooks yang menggunakan dependencies, seperti `useEffect`, `useMemo`, dan `useCallback`, akan selalu diperbarui selama fast refresh tidak memperhatikan perubahan nilai dependencies. Akibatnya, fungsi tersebut dapat dijalankan kembali meskipun nilai dependensinya tidak berubah. Bahkan, `useEffect` dengan array dependencies kosong ([]) dapat dijanlakan kembali satu kali selama proses Fast Refresh. Oleh karena itu, kode sebaiknya dirancang agar tetap berjalan dengan baik meskipun `useEffect` dijalankan kembali serta disarankan untuk mengaktifkan react strict mode.

### Attribute
Informasi pelengkap tidak tersedia pada dokumen ini.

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

## Privacy and Security
Informasi mengenai keamanan dan privasi tidak tersedia pada Fast Refresh.

## Technical Summary
Fast Refresh menggunakan mekanisme pembaruan modul berdasarkan perubahan kode yang dilakukan pengembang. Prosesnya dapat berupa pembaruan komponen secara langsung atau pemuatan ulang halaman secara keseluruhan apabila perubahan memengaruhi file di luar struktur React. Fitur ini juga mengelola pemeliharaan *state* dan pembaruan React Hooks selama proses pengembangan.

## Spesifications
Informasi mengenai spesifikasi tidak tersedia pada Fast Refresh.

## Compatibility
| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi 

## Reference
Vercel. (2025). *Fast Refresh.* Diakses 27 Desember 2026, dari nextjs.org: https://nextjs.org/docs/architecture/fast-refresh
