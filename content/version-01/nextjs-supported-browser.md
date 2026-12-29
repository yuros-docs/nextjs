```
date: 2026-12-27T09:00:00+07:00
title: Supported Browser
group: Next.js Architecture
sorts: 63
terms: programing
owner: Shafiyyah Az Zahra
description: Documentation on browser compatibility in Next.js, covering supported browser versions, Browserslist configuration, polyfills, and JavaScript language features.
```


## General

Next.js mendukung browser modern tanpa memerlukan konfigurasi tambahan. Next.js juga menyediakan dukungan terhadap berbagai fitur JavaScript terbaru dan secara otomatis menyertakan beberapa polyfill yang banyak digunakan untuk membantu memastikan kompatibilitas aplikasi dengan browser target.

### Polyfills

Next.js secara otomatis menyertakan beberapa polyfill yang banyak digunakan, di antaranya:

* **`fetch()`**: Menggantikan penggunaan `whatwg-fetch` dan `unfetch`.
* **`URL`**: Menggantikan paket `url` (Node.js API).
* **`Object.assign()`**: Menggantikan penggunaan `object-assign`, `object.assign`, dan `core-js/object/assign`.

Jika dependensi yang digunakan sudah menyertakan polyfill tersebut, Next.js akan menghapusnya secara otomatis dari hasil production build untuk menghindari duplikasi. Selain itu, polyfill hanya dimuat pada browser yang membutuhkannya untuk mengurangi ukuran bundle.

#### Custom Polyfills

Jika kode aplikasi atau dependensi npm eksternal membutuhkan fitur yang tidak didukung oleh browser target, pengembang perlu menambahkan polyfill sendiri.

* **App Router**: Polyfill dapat disertakan melalui `import` pada file `instrumentation-client.js`.
  Contoh kode:
```ts
import './polyfills'
```

* **Pages Router**: Perintah `import` polyfill ditempatkan di bagian paling atas Custom `<App>` atau komponen tertentu.
Contoh kode typescript:

Contoh kode typescript:
```ts
import type { AppProps } from 'next/app'

export default function MyApp({ Component, pageProps }: AppProps) {
  return <Component {...pageProps} />
}

```
Contoh kode javascript:

```ts
import './polyfills'

export default function MyApp({ Component, pageProps }) {
  return <Component {...pageProps} />
}
```


* **Conditionally Loading Polyfills**: Polyfill dapat dimuat secara kondisional hanya ketika fitur yang dibutuhkan tidak tersedia pada browser.

Contoh kode typescript:

```ts
 import { useCallback } from 'react'

type StructuredCloneFn = typeof globalThis.structuredClone

export const useAnalytics = () => {
  const tracker = useCallback(async (data: unknown) => {
    if (typeof globalThis.structuredClone !== 'function') {
      const mod = await import('polyfills/structured-clone')
      ;(globalThis as typeof globalThis & { structuredClone: StructuredCloneFn }).structuredClone =
        mod.default
    }

    const clonedData = globalThis.structuredClone(data)
    return clonedData
  }, [])

  return tracker
}
```

Contoh kode javascript:

```ts
import { useCallback } from 'react'

export const useAnalytics = () => {
  const tracker = useCallback(async (data) => {
    if (typeof globalThis.structuredClone !== 'function') {
      const mod = await import('polyfills/structured-clone')
      globalThis.structuredClone = mod.default
    }

    const clonedData = globalThis.structuredClone(data)
    return clonedData
  }, [])

  return tracker
}
```

### JavaScript Language Features

Next.js memungkinkan penggunaan fitur JavaScript terbaru tanpa konfigurasi tambahan. Selain fitur ES6, Next.js juga mendukung:

* Async/await (ES2017)
* Object Rest/Spread Properties (ES2018)
* Dynamic `import()` (ES2020)
* Optional Chaining (ES2020)
* Nullish Coalescing (ES2020)
* Class Fields and Static Properties (ES2022)
* Fitur JavaScript lainnya.

### TypeScript Features

Next.js memiliki dukungan bawaan untuk TypeScript.

### Customizing Babel Config

Next.js memungkinkan pengembang menyesuaikan konfigurasi Babel sesuai kebutuhan melalui konfigurasi khusus.

## Attribute

Next.js mendukung browser modern dengan versi minimum berikut:

* **Chrome** 111+
* **Edge** 111+
* **Firefox** 111+
* **Safari** 16.4+

## Browserslist

Next.js mendukung konfigurasi Browserslist melalui file `package.json` untuk menentukan browser atau fitur tertentu yang menjadi target. Secara default, Next.js menggunakan konfigurasi berikut:

```json
{
  "browserslist": ["chrome 111", "edge 111", "firefox 111", "safari 16.4"]
}
```

## Example

### Code Snippet 1 
Mengimpor polyfill melalui file instrumentation-client.ts.

```ts
import './custom-polyfills'
```

### Code Snippet 2 
Mengimpor polyfill melalui Custom App.

```ts
import './custom-polyfills'
import type { AppProps } from 'next/app'

export default function MyApp({ Component, pageProps }: AppProps) {
  return <Component {...pageProps} />
}
```

### Code Snippet 3 
Memuat polyfill hanya ketika browser belum mendukung structuredClone.

```ts
import { useCallback } from 'react'

export const useAnalytics = () => {
  const tracker = useCallback(async (data: unknown) => {
    if (!('structuredClone' in globalThis)) {
      const polyfill = await import('polyfills/structured-clone')
      globalThis.structuredClone = polyfill.default
    }

    return globalThis.structuredClone(data)
  }, [])

  return tracker
}
```

### Code Snippet 4 
Menggunakan import() untuk memuat modul secara dinamis.

```tsx
async function loadModule() {
  const module = await import('./my-module.js')
  return module
}
```

### Code Snippet 5
Memuat polyfill hanya ketika browser belum mendukung `structuredClone`, sehingga kode tambahan tidak perlu dimuat jika fitur sudah tersedia.
```ts

import { useCallback } from 'react'

export const useFeature = () => {
  const runFeature = useCallback(async () => {
    if (!('structuredClone' in globalThis)) {
      const polyfill = await import('polyfills/structured-clone')
      globalThis.structuredClone = polyfill.default
    }

    // Menjalankan fitur yang membutuhkan structuredClone
  }, [])

  return runFeature
}
```


## Security and Privacy
Informasi mengenai keamanan dan privasi tidak tersedia pada Supported Browser.

## Technical Summary

Next.js menggunakan konfigurasi Browserslist untuk menentukan browser target dan menyediakan polyfill secara otomatis untuk beberapa fitur JavaScript yang umum digunakan. Polyfill yang sudah tersedia dalam dependensi akan dihapus dari production build untuk menghindari duplikasi. Selain itu, pemuatan polyfill dilakukan hanya pada browser yang membutuhkannya agar ukuran bundle tetap efisien.

## Spesification
Informasi mengenai spesifikasi tidak tersedia pada Supported Browser.

## Compability
Informasi mengenai kompabilitas tidak tersedia pada Supported Browser.

## Reference

Vercel. (2026). Supported browsers. nextjs.org. Diakses 27 Desember 2026, dari https://nextjs.org/docs/architecture/supported-browsers
