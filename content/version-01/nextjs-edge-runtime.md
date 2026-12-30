

---
date: 2026-12-27T12:00:00+07:00
title: "Edge Runtime"
group: "Next.js"
sorts: 57
terms: "framework"
owner: Shafiyyah Az Zahra
description: "explaining about the edge runtime, including the list of supported APIs and Node.js API limitations"
---

## General
Next.js mempunyai dua runtime server yang dapat digunakan dalam aplikasi, yaitu sebagai berikut.
- **Node.js Runtime (default)**: memiliki akses ke seluruh API Node.js dan digunakan untuk merender aplikasi.
- **Edge Runtime**: memiliki kumpulan API yang lebih terbatas dan digunakan dalam Proxy.

Adapun sebelum menggunakan edge runtime, ada hal-hal yang harus diperhatikan sebagai berikut.
- Edge runtime tidak mendukung semua API Node.js. Beberapa package edge runtime mungkin tidak berfungsi seperti yang diharapkan pengguna.
- Edge runtime tidak mendukung Incremental Static Regeneration (ISR).
- Kedua runtime tidak mendukung streaming dan bergantung pada adapter deployment yang digunakan.

## Attribute
Edge Runtime memiliki beberapa karakteristik dan kelompok API yang dapat digunakan, yaitu:

### API Jaringan

| API | Deskripsi |
| --- | --- |
| `Blob` | Merepresentasikan sebuah blob |
| `fetch` | Mengambil sebuah sumber daya |
| `FetchEvent` | Merepresentasikan sebuah peristiwa fetch |
| `File` | Merepresentasikan sebuah file |
| `FormData` | Merepresentasikan data formulir |
| `Headers` | Merepresentasikan header HTTP |
| `Request` | Merepresentasikan permintaan HTTP |
| `Response` | Merepresentasikan respons HTTP |
| `URLSearchParams` | Merepresentasikan parameter pencarian URL |
| `WebSocket` | Merepresentasikan koneksi WebSocket |

### API Encoding

| API | Deskripsi |
| --- | --- |
| `atob` | Mendekode string yang dienkode dalam format base-64 |
| `btoa` | Mengodekan string ke dalam format base-64 |
| `TextDecoder` | Mendekode Uint8Array menjadi string |
| `TextDecoderStream` | Decoder yang dapat dirangkai untuk stream |
| `TextEncoder` | Mengodekan string menjadi Uint8Array |
| `TextEncoderStream` | Encoder yang dapat dirangkai untuk stream |

### API Stream

| API | Deskripsi |
| --- | --- |
| `ReadableStream` | Merepresentasikan stream yang dapat dibaca |
| `ReadableStreamBYOBReader` | Merepresentasikan pembaca dari sebuah ReadableStream |
| `ReadableStreamDefaultReader` | Merepresentasikan pembaca dari sebuah ReadableStream |
| `TransformStream` | Merepresentasikan stream transformasi |
| `WritableStream` | Merepresentasikan stream yang dapat ditulis |
| `WritableStreamDefaultWriter` | Merepresentasikan penulis dari sebuah WritableStream |

### API Kriptografi

| API | Deskripsi |
| --- | --- |
| `crypto` | Menyediakan akses ke fungsi kriptografi pada platform |
| `CryptoKey` | Merepresentasikan sebuah kunci kriptografi |
| `SubtleCrypto` | Menyediakan akses ke fungsi dasar kriptografi yang umum digunakan, seperti hashing, signing, enkripsi, dan dekripsi |

### API Standar Web

| API | Deskripsi |
| --- | --- |
| `AbortController` | Memungkinkan kamu membatalkan satu atau beberapa permintaan DOM kapan pun diperlukan |
| `Array` | Merepresentasikan kumpulan nilai dalam bentuk array |
| `ArrayBuffer` | Merepresentasikan buffer data biner mentah dengan panjang tetap dan bersifat umum |
| `Atomics` | Menyediakan operasi atomik dalam bentuk metode statis |
| `BigInt` | Merepresentasikan bilangan bulat dengan tingkat presisi yang tidak terbatas |
| `BigInt64Array` | Merepresentasikan typed array yang berisi bilangan bulat bertanda 64-bit |
| `BigUint64Array` | Merepresentasikan typed array yang berisi bilangan bulat tidak bertanda 64-bit |
| `Boolean` | Merepresentasikan nilai logika yang memiliki dua kemungkinan, yaitu true dan false |
| `clearInterval` | Membatalkan tindakan berulang yang dijalankan berdasarkan waktu dan sebelumnya dibuat melalui pemanggilan setInterval() |
| `clearTimeout` | Membatalkan tindakan yang dijadwalkan berdasarkan waktu dan sebelumnya dibuat melalui pemanggilan setTimeout() |
| `console` | Menyediakan akses ke konsol debugging browser |
| `DataView` | Merepresentasikan tampilan umum dari sebuah ArrayBuffer |
| `Date` | Merepresentasikan satu waktu tertentu dalam format yang tidak bergantung pada platform |
| `decodeURI` | Mendekode Uniform Resource Identifier (URI) yang sebelumnya dibuat menggunakan encodeURI atau fungsi serupa |
| `decodeURIComponent` | Mendekode komponen Uniform Resource Identifier (URI) yang sebelumnya dibuat menggunakan encodeURIComponent atau fungsi serupa |
| `DOMException` | Merepresentasikan kesalahan yang terjadi di dalam DOM |
| `encodeURI` | Mengodekan Uniform Resource Identifier (URI) dengan mengganti setiap karakter tertentu menggunakan satu, dua, tiga, atau empat urutan escape yang merepresentasikan pengodean UTF-8 dari karakter tersebut |
| `encodeURIComponent` | Mengodekan komponen Uniform Resource Identifier (URI) dengan mengganti setiap karakter tertentu menggunakan satu, dua, tiga, atau empat urutan escape yang merepresentasikan pengodean UTF-8 dari karakter tersebut |
| `Error` | Merepresentasikan kesalahan saat mencoba menjalankan sebuah pernyataan atau mengakses suatu properti |
| `EvalError` | Merepresentasikan kesalahan yang berkaitan dengan fungsi global eval() |
| `Float32Array` | Merepresentasikan typed array yang berisi bilangan floating point 32-bit |
| `Float64Array` | Merepresentasikan typed array yang berisi bilangan floating point 64-bit |
| `Function` | Merepresentasikan sebuah fungsi |
| `Infinity` | Merepresentasikan nilai Infinity dalam matematika |
| `Int8Array` | Merepresentasikan typed array yang berisi bilangan bulat bertanda 8-bit |
| `Int16Array` | Merepresentasikan typed array yang berisi bilangan bulat bertanda 16-bit |
| `Int32Array` | Merepresentasikan typed array yang berisi bilangan bulat bertanda 32-bit |
| `Intl` | Menyediakan akses ke fungsi internasionalisasi dan lokalisasi |
| `isFinite` | Menentukan apakah suatu nilai merupakan bilangan yang terbatas |
| `isNaN` | Menentukan apakah suatu nilai merupakan NaN atau bukan |
| `JSON` | Menyediakan fungsi untuk mengonversi nilai JavaScript ke dan dari format JSON |
| `Map` | Merepresentasikan kumpulan nilai yang setiap nilainya hanya dapat muncul satu kali |
| `Math` | Menyediakan akses ke fungsi dan konstanta matematika |
| `Number` | Merepresentasikan sebuah nilai numerik (angka) |
| `Object` | Merepresentasikan objek yang menjadi dasar dari semua objek JavaScript |
| `parseFloat` | Membaca argumen berupa string dan mengembalikan bilangan floating point |
| `parseInt` | Membaca argumen berupa string dan mengembalikan bilangan bulat berdasarkan basis bilangan yang ditentukan |
| `Promise` | Merepresentasikan hasil akhir (baik berhasil maupun gagal) dari suatu operasi asynchronous beserta nilai yang dihasilkannya |
| `Proxy` | Merepresentasikan objek yang digunakan untuk menentukan perilaku khusus pada operasi dasar, seperti pencarian properti, pemberian nilai, enumerasi, pemanggilan fungsi, dan sebagainya |
| `queueMicrotask` | Memasukkan sebuah microtask ke dalam antrean untuk dijalankan |
| `RangeError` | Merepresentasikan kesalahan ketika suatu nilai berada di luar kumpulan atau rentang nilai yang diperbolehkan |
| `ReferenceError` | Merepresentasikan kesalahan ketika variabel yang tidak ada digunakan |
| `Reflect` | Merepresentasikan metode untuk menjalankan operasi JavaScript yang dapat diintervensi |
| `RegExp` | Merepresentasikan regular expression yang memungkinkan pencocokan kombinasi karakter |
| `Set` | Merepresentasikan kumpulan nilai yang setiap nilainya hanya dapat muncul satu kali |
| `setInterval` | Memanggil suatu fungsi secara berulang dengan jeda waktu tetap di antara setiap pemanggilan |
| `setTimeout` | Memanggil suatu fungsi atau mengevaluasi ekspresi setelah jumlah milidetik yang ditentukan |
| `SharedArrayBuffer` | Merepresentasikan buffer data biner mentah dengan panjang tetap dan bersifat umum |
| `String` | Merepresentasikan rangkaian karakter |
| `structuredClone` | Membuat salinan mendalam (deep copy) dari suatu nilai |
| `Symbol` | Merepresentasikan tipe data yang unik dan tidak dapat diubah, serta digunakan sebagai kunci dari properti suatu objek |
| `SyntaxError` | Merepresentasikan kesalahan saat mencoba membaca kode yang memiliki sintaks tidak valid |
| `TypeError` | Merepresentasikan kesalahan ketika suatu nilai tidak sesuai dengan tipe yang diharapkan |
| `Uint8Array` | Merepresentasikan typed array yang berisi bilangan bulat tidak bertanda 8-bit |
| `Uint8ClampedArray` | Merepresentasikan typed array yang berisi bilangan bulat tidak bertanda 8-bit dengan nilai dibatasi dalam rentang 0–255 |
| `Uint32Array` | Merepresentasikan typed array yang berisi bilangan bulat tidak bertanda 32-bit |
| `URIError` | Merepresentasikan kesalahan ketika fungsi global untuk menangani URI digunakan dengan cara yang tidak tepat |
| `URL` | Merepresentasikan objek yang menyediakan metode statis untuk membuat URL objek |
| `URLPattern` | Merepresentasikan pola URL |
| `URLSearchParams` | Merepresentasikan kumpulan pasangan kunci dan nilai |
| `WeakMap` | Merepresentasikan kumpulan pasangan kunci dan nilai yang kuncinya memiliki referensi lemah |
| `WeakSet` | Merepresentasikan kumpulan objek yang setiap objeknya hanya dapat muncul satu kali |
| `WebAssembly` | Merepresentasikan akses ke WebAssembly |

### Next.js Specific Polyfills

| API | Deskripsi |
| :--- | :--- |
| `AsyncLocalStorage` | Polyfill khusus Next.js. |

- **Variabel Lingkungan (Environment Variable):** untuk mengakses variabel lingkungan `next dev` ataupun `next build`, edge runtime bisa menggunakan `process.env`.

- **API yang tidak didukung (Unsupported APIs):**

Edge runtime memiliki batasan sebagai berikut.

- Edge runtime tidak mendukung API Node.js. Contohnya, pengguna tidak bisa membaca atau menulis ke sistem file.
- `node_modules` bisa digunakan, asalkan pengguna menggunakan ES Modules dan tidak memakai API Node.js asli.
- Pemanggilan `require` secara langsung tidak diperbolehkan sehingga cukup menggunakan ES Modules.
- Fitur bahasa JavaScript berikut dinonaktifkan dan tidak akan bekerja, yaitu

  
| API | Deskripsi |
| :--- | :--- |
| `eval` | Mengevaluasi kode JavaScript yang direpresentasikan sebagai string |
| `new Function(evalString)` | Membuat fungsi baru dengan kode yang diberikan sebagai argumen |
| `WebAssembly.compile` | Mengompilasi modul WebAssembly dari sumber buffer |
| `WebAssembly.instantiate` | Mengompilasi dan membuat instance modul WebAssembly dari sumber buffer |

- **Konfigurasi unstable_allowDynamic:** Pada kasus yang jarang terjadi, kode yang digunakan pengguna mungkin bisa berisi (atau mengimpor) beberapa pernyataan evaluasi kode dinamis yang tidak dapat dijalankan saat runtime dan tidak dapat dihapus melalui tree-shaking. Oleh karena itu, pengguna dapat melonggarkan pemeriksaan ini agar file tertentu dapat diizinkan melalui konfigurasi proxy 
`unstable_alloDynamic`. `unstable_alloDynamic` merupakan sebuah glob atau array dari glob yang menghindari evaluasi kode dinamis file tertentu. Glob ini bersifat relatif terhadap folder root aplikasi pengguna. Selain itu, jika pernyataan ini dijalankan di Edge, kode tersebut akan memunculkan error dan menyebabkan kesalahan saat runtime.

Contoh kode:
```ts
export const config = {
  unstable_allowDynamic: [
    // allows a single file
    '/lib/utilities.js',
    // use a glob to allow anything in the function-bind 3rd party module
    '**/node_modules/function-bind/**',
  ],
}
```

## Example

### Code Snippet 1

Menggunakan fetch() untuk mengambil data dari sumber eksternal.

```ts
const response = await fetch('https://example.com/data')
const result = await response.json()

console.log(result)
```

### Code Snippet 2
Mengubah teks menjadi kumpulan byte menggunakan TextEncoder.

```ts
const apiKey = process.env.API_KEY

console.log(apiKey)
```

### Code Snippet 3
Menggunakan Response untuk mengembalikan respons HTTP.

```ts
export async function GET() {
  return new Response('Hello from Edge Runtime', {
    status: 200,
  })
}

```

### Code Snippet 4
Mengakses variabel lingkungan menggunakan process.env.

```ts
const controller = new AbortController();
const apiKey = process.env.API_KEY

console.log(apiKey)
```

### Code Snippet 5

Mengizinkan pemeriksaan dynamic code evaluation dilewati pada file tertentu.

```ts
export const config = {
  unstable_allowDynamic: [
    '/lib/helpers.js',
    '**/node_modules/example-package/**',
  ],
}
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak tersedia di pembahasan edge runtime. 

## Technical Summary
Edge Runtime merupakan runtime server Next.js dengan kumpulan API yang lebih terbatas dibandingkan Node.js runtime. Runtime ini mendukung API standar web, ES Modules, serta akses variabel lingkungan melalui `process.env`.

## Spesifications
Informasi mengenai spesifikasi tidak tersedia pada edge runtime.

## Compatibility
| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference

Vercel. (2026). *Edge Runtime.* Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/edge
