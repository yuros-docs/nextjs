
---
date: 2026-12-28T15:00:00+07:00
title: "Next.js Compiler"
group: "Next.js"
sorts: 62
terms: "framework"
owner: Shafiyyah Az Zahra
description: "Documentation on the Next.js Compiler, a Rust-based compiler powered by SWC that transforms and minifies JavaScript code for production. It covers the benefits of SWC, supported compiler features, configuration options, experimental features, and unsupported functionality"
---



## General
Next.js Compiler merupakan compiler yang ditulis menggunakan bahasa Rust dan memanfaatkan SWC. Compiler ini memungkinkan Next.js untuk melakukan transformasi dan minifikasi kode JavaScript agar siap digunakan dalam lingkungan produksi. Next.js Compiler menggantikan Babel untuk memproses setiap file dan Terser untuk melakukan minifikasi output bundle.

Adapun pembahasan mengenai SWC adalah sebagai berikut.

SWC merupakan platform berbasis Rust yang dapat dikembangkan dan dirancang untuk mendukung generasi terbaru alat pengembangan yang cepat. SWC dapat digunakan untuk proses kompilasi, minifikasi, bundling, dan berbagai kebutuhan lainnya. Adapun SWC dipilih karena memiliki beberapa keunggulan, yaitu:
- **Extensibility:** SWC dapat digunakan sebagai Crate di dalam Next.js tanpa harus membuat salinan *(fork)* dari pustakanya atau mencari cara untuk mengatasi keterbatasan desain.
- **Performance:** Dengan beralih ke SWC, proses Fast Refresh menjadi sekitar 3 kali lebih cepat dan proses build di Next.js sekitar 5 kali lebih cepat.
- **WebAssembly:** Dukungan Rust terhadap WASM sangat penting untuk mendukung berbagai platform.
- **Community:** Didukung oleh komunitas dan ekosistem Rust yang terus berkembang.

### Experimental Features
Next.js Compiler memiliki fitur eksperimental sebagai berikut.
- **SWC Trace Profiling:** Mengaktifkan `experimental.swcTraceProfiling: true` untuk menghasilkan `.next/swc-trace-profile-${timestamp}.json` yang dapat dibuka di `chrome://tracing/`, Perfetto, atau Speedscope.

Kode:
```js
module.exports = {
  experimental: {
    swcTraceProfiling: true,
  },
}
```
- **SWC Plugins:** Mengatur transformasi berbasis WASM melalui `experimental.swcPlugins` (paket npm atau jalur absolut file `.wasm`).

Kode:
```js
module.exports = {
  experimental: {
    swcPlugins: [
      [
        'plugin',
        {
          ...pluginOptions,
        },
      ],
    ],
  },
}
```

### Supported Features
Next.js Compiler mendukung beberapa fitur sebagai berikut.
- **Styled Components:** Dapat diaktifkan melalui `compiler.styledComponents` di `next.config.js`. Transformasi `ssr` dan `displayName` merupakan persyaratan utama di Next.js.
  
Kode:

```js
module.exports = {
  compiler: {
    styledComponents: true,
  },
}
```
Kode lainnya:
```ts
module.exports = {
  compiler: {
    // lihat https://styled-components.com/docs/tooling#babel-plugin untuk informasi lebih lanjut tentang opsi yang tersedia.
    styledComponents: {
      // Diaktifkan secara default dalam mode development dan dinonaktifkan dalam mode production untuk mengurangi ukuran file.
      // Pengaturan ini akan menggantikan nilai default di semua lingkungan.
      displayName?: boolean,
      // Diaktifkan secara default.
      ssr?: boolean,
      // Diaktifkan secara default.
      fileName?: boolean,
      // Secara default kosong.
      topLevelImportPaths?: string[],
      // Nilai default adalah ["index"].
      meaninglessFileNames?: string[],
      // Diaktifkan secara default.
      minify?: boolean,
      // Diaktifkan secara default.
      transpileTemplateLiterals?: boolean,
      // Secara default kosong.
      namespace?: string,
      // Dinonaktifkan secara default.
      pure?: boolean,
      // Diaktifkan secara default.
      cssProp?: boolean,
    },
  },
}
```
- **Jest:** Menyederhanakan konfigurasi pengujian melalui `next/jest` (otomatis *mocking* CSS/SCSS/gambar, SWC transform, pemuatan `.env`, mengabaikan `node_modules` dan `.next`).

Kode:
```js
const nextJest = require('next/jest')

// Providing the path to your Next.js app which will enable loading next.config.js and .env files
const createJestConfig = nextJest({ dir: './' })

// Any custom config you want to pass to Jest
const customJestConfig = {
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
}

// createJestConfig is exported in this way to ensure that next/jest can load the Next.js configuration, which is async
module.exports = createJestConfig(customJestConfig)
```

- **Relay:** Diaktifkan lewat `compiler.relay`. Pastikan `artifactDirectory` berada di luar direktori `pages` agar tidak dianggap sebagai rute halaman.

Kode:

```js
module.exports = {
  compiler: {
    relay: {
      // This should match relay.config.js
      src: './',
      artifactDirectory: './__generated__',
      language: 'typescript',
      eagerEsModules: false,
    },
  },
}
```
- **Remove React Properties:** Menghapus atribut JSX seperti pola bawaan `^data-test` atau regex Rust kustom via `compiler.reactRemoveProperties`.
  
Kode:
```js
module.exports = {
  compiler: {
    reactRemoveProperties: true,
  },
}
```

- **Remove Console:** Menghapus pemanggilan `console.*` (kecuali di `node_modules`) via `compiler.removeConsole`, termasuk opsi `exclude`.

Kode:
```js
module.exports = {
  compiler: {
    removeConsole: true,
  },
}
```

Kode lainnya untuk menghapus semua pemanggilan `console.*` kecuali `console.error` saat proses build produksi.
```js
module.exports = {
  compiler: {
    removeConsole: {
      exclude: ['error'],
    },
  },
}
```

- **Legacy Decorators:** Otomatis terdeteksi dari `experimentalDecorators` di `jsconfig.json` atau `tsconfig.json` (hanya untuk kompatibilitas aplikasi lama).

Kode:
```json
{
  "compilerOptions": {
    "experimentalDecorators": true
  }
}
```

- **importSource**

Next.js akan secara otomatis mendeteksi konfigurasi `jsxImportSource` di dalam file `jsconfig.json` atau `tsconfig.json`, kemudian menerapkannya. Konfigurasi ini umumnya digunakan bersama pustaka seperti Theme UI.

Pertama, perbarui Next.js ke versi terbaru dengan menjalankan perintah `npm install next@latest`. Kemudian, perbarui file `jsconfig.json` atau `tsconfig.json` dengan kode:

```json
{
  "compilerOptions": {
    "jsxImportSource": "theme-ui"
  }
}
```

- **Emotion:** Dikonfigurasi melalui `compiler.emotion` (`sourceMap`, `autoLabel`, `labelFormat`, `importMap`).

Kode:
```js
module.exports = {
  compiler: {
    emotion: {
      sourceMap: true,
      autoLabel: 'dev-only',
      labelFormat: '[local]',
    },
  },
}
```

- **Minification:** Menggunakan SWC secara default sejak Next.js v13 (7 kali lebih cepat dari Terser). Mulai v15, pengaturan `swcMinify` di `next.config.js` sudah dihapus.

- **Module Transpilation:** Transpilasi dan bundling paket lokal/monorepo atau `node_modules` melalui `transpilePackages` (menggantikan `next-transpile-modules`).

Kode:

```js
module.exports = {
  transpilePackages: ['@acme/ui', 'lodash-es'],
}
```
  
- **Modularize Imports:** Digantikan oleh `optimizePackageImports` sejak Next.js v13.5.

- **Define:** Mengganti variabel secara statis saat build menggunakan `compiler.define` (semua lingkungan) dan `compiler.defineServer` (server dan edge).

Kode:
```js
module.exports = {
  compiler: {
    define: {
      MY_VARIABLE: 'my-string',
      'process.env.MY_ENV_VAR': 'my-env-var',
    },
    defineServer: {
      MY_SERVER_VARIABLE: 'my-server-var',
    },
  },
}
```

- **Build Lifecycle Hooks:** Next.js Compiler mendukung *lifecycle hooks* untuk menjalankan kode kustom pada tahap tertentu selama proses build. Salah satunya adalah `runAfterProductionCompile`, yaitu hook yang dijalankan setelah kompilasi build produksi selesai, tetapi sebelum pemeriksaan tipe dan pembuatan halaman statis. Hook ini menyediakan informasi direktori proyek dan output build, misalnya untuk mengumpulkan *sourcemaps*.
  
Kode:
```js
module.exports = {
  compiler: {
    runAfterProductionCompile: async ({ distDir, projectDir }) => {
      // Your custom code here
    },
  },
}
```
Hook ini menerima objek dengan properti berikut:
- `distDir`: Direktori output build (secara default adalah `.next`).
- `projectDir`: Direktori root proyek.

### Unsupported Features
Namun demikian, Next.js Compiler juga tidak mendukung file konfigurasi `.babelrc`. Jika aplikasi memiliki konfigurasi `.babelrc`, Next.js Compiler akan secara otomatis kembali menggunakan Babel untuk melakukan transformasi file. Hal ini dilakukan untuk mempertahankan dukungan terhadap aplikasi yang menggunakan plugin Babel kustom.

### Version History
Berikut ini merupakan perubahan versi pada Next.js Compiler.
- **v13.1.0:** Module Transpilation dan Modularize Imports menjadi stabil.
- **v13.0.0:** SWC Minifier diaktifkan secara default.
- **v12.3.0:** SWC Minifier menjadi stabil.
- **v12.2.0:** SWC Plugins diperkenalkan sebagai fitur eksperimental.
- **v12.1.0:** Menambahkan dukungan Styled Components, Jest, Relay, Remove React Properties, Legacy Decorators, Remove Console, dan `jsxImportSource`.
- **v12.0.0:** Next.js Compiler pertama kali diperkenalkan.

## Attribute
Informasi pelengkap untuk Next.js Compiler tidak tersedia.

## Example

### Code Snippet 1 
Mengatur transformasi Styled Components agar mendukung server-side rendering.
```js
module.exports = {
  compiler: {
    styledComponents: {
      displayName: false,
      ssr: true,
    },
  },
}
```

### Code Snippet 2 
Mengatur lingkungan pengujian dan file persiapan Jest pada proyek Next.js.

```js
const nextJest = require('next/jest')

const createConfig = nextJest({ dir: './frontend' })

const projectConfig = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/setupTests.js'],
}

module.exports = createConfig(projectConfig)
```

### Code Snippet 3 
Menghapus properti JSX yang menggunakan atribut data-debug.

```js
module.exports = {
  compiler: {
    reactRemoveProperties: {
      properties: ['^data-debug$'],
    },
  },
}
```

### Code Snippet 4 
Menghapus pemanggilan console selain console.error saat proses produksi.
```js
module.exports = {
  compiler: {
    removeConsole: {
      exclude: ['error'],
    },
  },
}
```

### Code Snippet 5 
Menentukan package internal yang perlu ditranspilasi oleh Next.js.
```js
module.exports = {
  transpilePackages: [
    '@company/ui-kit',
    '@company/shared',
  ],
}
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak tersedia pada Next.js Compiler.

## Technical Summary

Next.js Compiler menggunakan SWC sebagai mesin kompilasi berbasis Rust untuk mentransformasi dan meminifikasi kode JavaScript. Penggunaan SWC memungkinkan proses kompilasi berjalan lebih cepat dibandingkan dengan Babel. Compiler ini telah diaktifkan secara default sejak Next.js versi 12. Untuk minifikasi, SWC digunakan secara default sejak versi 13 dan disebut 7 kali lebih cepat dibandingkan Terser. Apabila aplikasi menggunakan konfigurasi Babel atau fitur yang belum didukung, Next.js akan kembali menggunakan Babel untuk melakukan transformasi file.

## Spesifications
Informasi mengenai spesifikasi tidak tersedia pada Next.js Compiler.

## Compatibility
| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference
Vercel. (2025). *Next.js Compiler*. Diakses 27 Desember 27 2026, dari nextjs.org: https://nextjs.org/docs/architecture/nextjs-compiler
