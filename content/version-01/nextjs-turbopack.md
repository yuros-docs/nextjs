```
date: 2026-12-27T09:00:00+07:00
title: Turbopack
group: Next.js API Reference
sorts: 58
terms: programing
owner: Shafiyyah Az Zahra
description: Turbopack documentation on Next.js explaining how to set the order of CSS Modules based on the order of JavaScript imports, including the differences in behavior compared to Webpack and how to handle CSS order conflicts.
```

## General
Turbopack adalah bundler incremental yang dioptimalkan untuk JavaScript dan TypeScript, ditulis dengan Rust, dan dibangun ke dalam Next.js. Kamu bisa menggunakan Turbopack dengan Pages maupun App Router untuk pengalaman pengembangan lokal yang jauh lebih cepat.

Turbopack dikembangkan untuk meningkatkan performa Next.js melalui beberapa pendekatan:
- **Unified Graph:** Next.js mendukung beberapa lingkungan output (misalnya, client dan server). Mengelola beberapa compiler dan menggabungkan berbagai bundle bisa menjadi pekerjaan yang cukup rumit. Turbopack menggunakan satu graph terpadu untuk semua lingkungan.
- **Bundling vs Native ESM:** Beberapa tools melewati proses bundling saat development dan mengandalkan Native ESM dari browser. Cara ini bekerja dengan baik untuk aplikasi kecil, tetapi dapat memperlambat aplikasi besar karena terlalu banyak permintaan jaringan. Turbopack tetap melakukan bundling saat development, tetapi dengan cara yang lebih optimal agar aplikasi besar tetap berjalan cepat.
- **Incremental Computation:** Turbopack membagi pekerjaan ke beberapa core secara paralel dan menyimpan hasilnya dalam cache hingga tingkat fungsi. Setelah suatu pekerjaan selesai, Turbopack tidak akan mengulanginya. Hasil pekerjaan juga disimpan ke disk sehingga tetap tersedia di antara proses yang berbeda.
- **Lazy Bundling:** Turbopack hanya melakukan bundling pada bagian yang benar-benar diminta oleh dev server. Pendekatan ini dapat mengurangi waktu kompilasi awal dan penggunaan memori.

Turbopack kini menjadi bundler default di Next.js tanpa memerlukan konfigurasi apa pun untuk penggunaan umum. Jika perlu menggunakan Webpack sebagai pengganti Turbopack, kamu dapat mengaktifkannya dengan flag `--webpack`.

### Language features

| Feature | Status | Notes |
| --- | --- | --- |
| JavaScript & TypeScript | Supported | Uses SWC under the hood. Type-checking is not done by Turbopack (run `tsc --watch` or rely on your IDE for type checks). |
| ECMAScript (ESNext) | Supported | Turbopack supports the latest ECMAScript features, matching SWC’s coverage. |
| CommonJS | Supported | `require()` syntax is handled out of the box. |
| ESM | Supported | Static and dynamic `import` are fully supported. |
| Babel | Supported | Starting in Next.js 16, Turbopack uses Babel automatically if it detects a configuration file. Unlike in webpack, SWC is always used for Next.js's internal transforms and downleveling to older ECMAScript revisions. Next.js with webpack disables SWC if a Babel configuration file is present. Files in `node_modules` are excluded, unless you manually configure `babel-loader`. |

### Framework and React features

| Feature | Status | Notes |
| --- | --- | --- |
| JSX / TSX | Supported | SWC handles JSX/TSX compilation. |
| Fast Refresh | Supported | No configuration needed. |
| React Server Components (RSC) | Supported | For the Next.js App Router. Turbopack ensures correct server/client bundling. |
| Root layout creation | Unsupported | Automatic creation of a root layout in App Router is not supported. Turbopack will instruct you to create it manually. |

### CSS and styling

| Feature | Status | Notes |
| --- | --- | --- |
| Global CSS | Supported | Import `.css` files directly in your application. |
| CSS Modules | Supported | `.module.css` files work natively (Lightning CSS). |
| CSS Nesting | Supported | Lightning CSS supports modern CSS nesting. |
| `@import` syntax | Supported | Combine multiple CSS files. |
| PostCSS | Supported | Automatically processes PostCSS config files (`postcss.config.js`, `.mjs`, `.cjs`, `.ts`, `.mts`, `.cts`) in a Node.js worker pool. Useful for Tailwind, Autoprefixer, etc. |
| Sass / SCSS | Supported (Next.js) | For Next.js, Sass is supported out of the box. Custom Sass functions (`sassOptions.functions`) are not supported because Turbopack's Rust-based architecture cannot directly execute JavaScript functions, unlike webpack's Node.js environment. Use webpack if you need this feature. In the future, Turbopack standalone usage will likely require a loader config. |
| Less | Planned via plugins | Not yet supported by default. Will likely require a loader config once custom loaders are stable. |
| Lightning CSS | In Use | Handles CSS transformations. Some low-usage CSS Modules features (like `:local`/`:global` as standalone pseudo-classes) are not yet supported. See below for more details. |

### Assets

| Feature | Status | Notes |
| --- | --- | --- |
| Static Assets (images, fonts) | Supported | Importing `import img from './img.png'` works out of the box. In Next.js, returns an object for the `<Image />` component. |
| JSON Imports | Supported | Named or default imports from `.json` are supported. |

### Module resolution

| Feature | Status | Notes |
| --- | --- | --- |
| Path Aliases | Supported | Reads `tsconfig.json`'s `paths` and `baseUrl`, matching Next.js behavior. |
| Manual Aliases | Supported | Configure `resolveAlias` in `next.config.js` (similar to `webpack.resolve.alias`). |
| Custom Extensions | Supported | Configure `resolveExtensions` in `next.config.js`. |
| AMD | Partially Supported | Basic transforms work; advanced AMD usage is limited. |

### Performance and Fast Refresh

| Feature | Status | Notes |
| --- | --- | --- |
| Fast Refresh | Supported | Updates JavaScript, TypeScript, and CSS without a full refresh. |
| Incremental Bundling | Supported | Turbopack lazily builds only what's requested by the dev server, speeding up large apps. |
| FileSystem Cache | Supported | Persists compiler artifacts to disk between runs. See `turbopackFileSystemCache`. |

### Magic Comments

Turbopack mendukung *magic comments* yang kompatibel dengan Webpack untuk mengatur perilaku impor. Komentar ini dapat digunakan pada ekspresi `import()` dinamis, `require()`, `require.resolve()`, `new Worker()`, dan `new URL()`, tetapi tidak berlaku untuk pernyataan `import` statis.
| Comment | Webpack | Turbopack | Description |
| --- | :---: | :---: | --- |
| `webpackIgnore: true` | ✓ | ✓ | Skip bundling, preserve import |
| `turbopackIgnore: true` | ✗ | ✓ | Skip bundling (Turbopack-only) |
| `turbopackOptional: true` | ✗ | ✓ | Suppress resolve errors |
| `webpackOptional: true` | ✗ | ✗ | Not supported |

### Patterns

Pola (*pattern*) dapat menggunakan jalur relatif terhadap file yang mengimpor (`./`, `../`) atau jalur absolut dari root proyek (`/`).

```ts
// Relative to the importing file
const siblings = import.meta.glob('./dir/*.js')
const parent = import.meta.glob('../docs/*.js')

// Absolute from the project root
const content = import.meta.glob('/content/*.md')
```

Kunci hasil mengikuti pola yang digunakan: pola relatif menghasilkan kunci relatif, sedangkan pola absolut menghasilkan kunci absolut dari root proyek.

Direktori `node_modules` juga dapat dicocokkan. Karena itu, hindari pola terlalu luas seperti `**/*.js` agar proses pencarian tidak memakan waktu lama. Direktori `.next` tidak pernah ditelusuri.

Kunci hasil selalu diurutkan secara konsisten berdasarkan perbandingan byte, bukan urutan alami. Beberapa pola yang digabungkan juga menghasilkan satu objek dengan urutan yang sama.

### Lazy Loading (default)

Secara default, setiap nilai hasil `import.meta.glob` berupa fungsi yang mengembalikan `Promise`, sehingga modul dimuat ketika dibutuhkan.

```ts
const modules = import.meta.glob('./dir/*.js')

for (const path in modules) {
  const module = await modules[path]()
  console.log(path, module)
}
```

### Eager Loading

Gunakan `{ eager: true }` untuk memuat seluruh modul yang cocok secara langsung. Setiap nilai berisi objek modul, bukan fungsi.

```ts
const modules = import.meta.glob('./dir/*.js', { eager: true })

for (const path in modules) {
  console.log(path, modules[path].default)
}
```

### Named Imports

Opsi `import` digunakan untuk memilih ekspor tertentu dari setiap modul, baik dalam mode lazy maupun eager.

```ts
// Lazy: each value is () => Promise<exportValue>
const defaults = import.meta.glob('./dir/*.js', { import: 'default' })

// Eager: each value is the export value directly
const setups = import.meta.glob('./dir/*.js', { import: 'setup', eager: true })
```

### Query Strings

Opsi `query` digunakan untuk menambahkan query string pada setiap permintaan impor. Opsi ini menerima string maupun objek.

```ts
const rawFiles = import.meta.glob('./dir/*.txt', { query: '?raw' })
```

```ts
const modules = import.meta.glob('./*.ts', {
  query: { bar: 'foo', raw: true },
})
// equivalent to: { query: '?bar=foo&raw=true' }
```

Query diteruskan ke aturan modul (*module rules*) dan tidak memiliki fungsi sendiri. Berbeda dengan Vite, Turbopack tidak menyediakan penanganan bawaan untuk `?raw` atau `?url`. Pengguna perlu menentukan aturan yang sesuai melalui konfigurasi:

```ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  turbopack: {
    rules: {
      // `import.meta.glob('./dir/*.txt', { query: '?raw' })` returns the file contents as strings
      '*.txt': { condition: { query: '?raw' }, type: 'text' },
    },
  },
}

export default nextConfig
```

### Multiple Patterns and Negation

Beberapa pola dapat digunakan sekaligus dengan memberikan array sebagai argumen pertama. Awalan `!` digunakan untuk mengecualikan file yang cocok dengan pola tersebut.

```ts
// Combine multiple directories
const modules = import.meta.glob(['./dir/*.js', './other/*.js'])

// Exclude specific files
const withoutTests = import.meta.glob(['./src/**/*.js', '!**/*.test.js'])
```

### Base Path

Opsi `base` digunakan untuk menentukan direktori dasar pencarian yang berbeda. Kunci hasil akan menjadi relatif terhadap direktori tersebut.

```ts
const modules = import.meta.glob('**/*.md', { base: '../../content' })
// {
//   './alpha.md': () => import('../../content/alpha.md'),
//   './nested/deep.md': () => import('../../content/nested/deep.md'),
// }
```

### TypeScript

Next.js menyediakan tipe TypeScript untuk `import.meta.glob` secara otomatis apabila `moduleResolution` diatur ke `bundler`, `node16`, atau `nodenext` dalam `tsconfig.json`.

Tipe hasil berbeda berdasarkan opsi `eager`:

```ts
// Lazy (default) — Record<string, () => Promise<unknown>>
const lazy = import.meta.glob('./dir/*.ts')

// Eager — Record<string, unknown>
const eager = import.meta.glob('./dir/*.ts', { eager: true })
```

Tipe modul juga dapat ditentukan menggunakan generic:

```ts
interface Mod {
  name: string
  default: () => string
}

// Record<string, () => Promise<Mod>>
const lazy = import.meta.glob<Mod>('./dir/*.ts')

// Record<string, Mod>
const eager = import.meta.glob<Mod>('./dir/*.ts', { eager: true })
```

### Known Gaps with Webpack

Terdapat beberapa perbedaan perilaku antara Webpack dan Turbopack yang perlu diperhatikan saat migrasi aplikasi.

### Filesystem Root

Turbopack menggunakan direktori root untuk menyelesaikan impor modul. File di luar root proyek tidak dapat diakses secara langsung.

Dependensi yang ditautkan melalui `npm link`, `yarn link`, atau `pnpm link` tidak otomatis terdeteksi. Untuk dependensi symlink, gunakan `experimental.turbopackAdditionalRoots`. Sementara itu, `turbopack.root` digunakan jika aplikasi mengimpor file secara langsung dari luar root proyek.

### CSS Module Ordering

Turbopack mengatur urutan CSS Module berdasarkan urutan impor JavaScript jika belum ditentukan sebelumnya.

```tsx
import utilStyles from './utils.module.css'
import buttonStyles from './button.module.css'

export default function BlogPost() {
  return (
    <div className={utilStyles.container}>
      <button className={buttonStyles.primary}>Click me</button>
    </div>
  )
}
```

Dalam contoh tersebut, `utils.module.css` akan ditempatkan sebelum `button.module.css` pada CSS chunk yang dihasilkan.

Webpack umumnya melakukan hal serupa, tetapi terdapat kondisi ketika urutan berdasarkan impor JavaScript diabaikan. Perbedaan ini dapat memengaruhi tampilan aplikasi. Solusinya antara lain mengatur urutan menggunakan `@import` atau memperbaiki aturan CSS yang saling bertentangan.

### Sass `node_modules` Imports

Turbopack mendukung impor file Sass dari `node_modules` tanpa sintaks khusus. Namun, sintaks tilde (`~`) lama yang digunakan Webpack tidak didukung.

Perubahan sintaks:

```scss
// From
@import '~bootstrap/dist/css/bootstrap.min.css';

// To
@import 'bootstrap/dist/css/bootstrap.min.css';
```

Jika sintaks lama tidak dapat diubah, gunakan `turbopack.resolveAlias` untuk memetakan tilde ke jalur sebenarnya.

```js
module.exports = {
  turbopack: {
    resolveAlias: {
      '~*': '*',
    },
  },
}
```
### Version Changes
| Versi | Perubahan |
| :--- | :--- |
| v16.4.0 | Dengan opsi `base`, key `import.meta.glob` menjadi relatif terhadap `base` (`'./alpha.md'`), bukan terhadap file yang mengimpor (`'../../content/alpha.md'`). |
| v16.0.0 | Dukungan Turbopack untuk build sudah stabil dan Turbopack menjadi bundler default untuk Next.js. Dukungan otomatis untuk Babel tersedia ketika file konfigurasinya ditemukan. |
| v15.5.0 | Dukungan Turbopack untuk build dalam versi beta. |
| v15.3.0 | Dukungan eksperimental untuk build. |
| v15.0.0 | Turbopack untuk dev sudah stabil. |

## Attribute

### import.meta.env
| Properti | Tipe | Nilai |
| :--- | :--- | :--- |
| DEV | boolean | Apakah MODE bukan "production" |
| PROD | boolean | Apakah MODE adalah "production" |
| MODE | string | NODE_ENV pada waktu kompilasi, dengan nilai default "development" |
| BASE_URL | string | basePath Next.js, dengan garis miring di akhir ("/" secara default) |
| SSR | boolean | Bernilai true pada server bundle dan false pada browser serta client bundle |

### import.meta.glob (Options reference)
| Opsi | Tipe | Default | Deskripsi |
| :--- | :--- | :--- | :--- |
| eager | boolean | false | Mengimpor modul secara sinkron, bukan mengembalikan thunk. |
| import | string | undefined | Named export yang dipilih dari setiap modul yang cocok (misalnya, 'default'). |
| query | string \| Record<string, string \| boolean> | undefined | Query string (atau objek) yang ditambahkan ke setiap import. |
| base | string | undefined | Direktori yang digunakan sebagai dasar pencocokan pola, relatif terhadap file yang mengimpor. Key hasil akan menjadi relatif terhadap direktori tersebut. |
| caseSensitive | boolean | true | Mencocokkan pola glob dengan memperhatikan huruf besar dan kecil. Atur ke false untuk mengabaikan perbedaan huruf besar dan kecil pada karakter ASCII. |

### Configuration
Turbopack dapat dikonfigurasi melalui next.config.js (atau next.config.ts) menggunakan key turbopack. Opsi konfigurasi yang tersedia meliputi:
- rules: Menentukan webpack loaders tambahan untuk transformasi file.
- resolveAlias: Membuat alias secara manual (seperti resolve.alias pada webpack).
- resolveExtensions: Mengubah atau menambahkan ekstensi file untuk resolusi modul.
- ignoreIssue: Mengabaikan error dan peringatan Turbopack tertentu dari output CLI dan error overlay.

Selain itu, opsi eksperimental berikut tersedia di bawah experimental dalam next.config.js:

| Opsi | Deskripsi | Default (dev) | Default (build) |
| :--- | :--- | :--- | :--- |
| turbopackFileSystemCacheForDev | Mengaktifkan cache filesystem untuk dev server. | true | N/A |
| turbopackFileSystemCacheForBuild | Mengaktifkan cache filesystem untuk proses build. | N/A | true1 |
| turbopackGc | Menghapus pekerjaan yang tidak lagi diperlukan dari memori dan cache persisten. | true | true |
| turbopackLazyDynamicImports | Mengompilasi target dynamic import di sisi client ketika browser pertama kali memintanya. | false | N/A |
| turbopackLazyDynamicImportsSSR | Mengompilasi target dynamic import ketika proses rendering di server pertama kali mencapainya. | false | N/A |
| turbopackPluginRuntimeStrategy | Menentukan apakah evaluasi Node.js dijalankan dalam child process atau worker thread. | 'childProcesses' | 'childProcesses' |
| turbopackMinify | Mengaktifkan minifikasi. Menerima nilai boolean atau { server, client, edge } untuk mengatur setiap lingkungan secara terpisah. | false | true |
| turbopackSourceMaps | Mengaktifkan source maps. | true | productionBrowserSourceMaps |
| turbopackInputSourceMaps | Mengaktifkan ekstraksi source maps dari file input. | true | true |
| turbopackModuleFragments | Saat ini masih dalam tahap pengembangan aktif. Fitur ini membagi modul menjadi beberapa fragmen, sehingga chunk hanya mengimpor fragmen modul yang digunakan. | false | false |
| turbopackRemoveUnusedImports | Mengaktifkan penghapusan import yang tidak digunakan. Memerlukan turbopackRemoveUnusedExports. | false | true |
| turbopackRemoveUnusedExports | Mengaktifkan penghapusan export yang tidak digunakan. | false | true |
| turbopackMangleExportNames | Mempersingkat nama export yang digunakan modul untuk berkomunikasi satu sama lain guna mengurangi ukuran bundle. Modul yang nama export-nya dapat diamati (melalui namespace object yang keluar dari modul, dynamic import(), atau CommonJS require()) akan tetap menggunakan nama aslinya. | false | true |
| turbopackMangleViaMaterializedNamespaceObject | Mengizinkan proses mangling nama export melalui namespace facade yang telah dibuat. Nilai default-nya adalah true ketika turbopackMangleExportNames secara eksplisit diatur ke true. | false | false |
| turbopackInferModuleSideEffects | Mengaktifkan analisis lokal untuk mendeteksi modul yang tidak memiliki efek samping (side-effect-free) agar proses tree shaking lebih optimal. | true | true |
| turbopackScopeHoisting | Mengaktifkan scope hoisting. Selalu dinonaktifkan dalam mode dev. | false | true |
| turbopackSharedRuntime | Membagikan browser runtime ke seluruh rute dalam satu aset runtime.js. Hanya berlaku untuk proses build production. | N/A | true |
| turbopackClientSideNestedAsyncChunking | Mengaktifkan nested async chunking untuk aset di sisi client. | false | true |
| turbopackServerSideNestedAsyncChunking | Mengaktifkan nested async chunking untuk aset di sisi server. | false | false |
| turbopackImportTypeBytes | Mengaktifkan dukungan untuk with {type: "bytes"} pada import ESM. | false | false |
| turbopackUseBuiltinBabel | Mengaktifkan konfigurasi Babel loader secara otomatis ketika file konfigurasi Babel tersedia. | true | true |
| turbopackUseBuiltinSass | Mengaktifkan konfigurasi Sass loader secara otomatis. | true | true |
| turbopackModuleIds | Strategi ID modul: 'named' atau 'deterministic'. | 'named' | 'deterministic' |
| turbopackLocalPostcssConfig | Mencari postcss.config.js terlebih dahulu di direktori file CSS, kemudian di root proyek. | false | false |
| turbopackWorkerAssetPrefix | Prefix aset kustom untuk URL Web Worker (entrypoint + module chunks), yang menggantikan assetPrefix. Fitur ini setara dengan output.workerPublicPath pada webpack. | undefined | |


## Example

### code snipet 1
Mencari file JavaScript dan Markdown menggunakan jalur relatif maupun absolut.
```ts
const jsFiles = import.meta.glob('./dir/*.js')
const docs = import.meta.glob('../docs/*.js')
const content = import.meta.glob('/content/*.md')
```

### code snipet 2
Memuat modul ketika diperlukan dengan memanggil fungsi yang tersedia pada setiap hasil pencarian.
```ts
const files = import.meta.glob('./dir/*.js')

for (const path in files) {
  const module = await files[path]()
  console.log(path, module)
}
```

### code snipet 3
Memuat semua modul yang cocok secara langsung menggunakan opsi `eager`.
```ts
const files = import.meta.glob('./dir/*.js', { eager: true })

for (const path in files) {
  console.log(path, files[path].default)
}
```

### code snipet 4
Mengambil ekspor tertentu dari setiap modul menggunakan opsi `import`.
```ts
const defaultExports = import.meta.glob('./dir/*.js', {
  import: 'default',
})

const setupExports = import.meta.glob('./dir/*.js', {
  import: 'setup',
  eager: true,
})
```

### code snipet 5
Menggabungkan beberapa pola pencarian dan mengecualikan file pengujian menggunakan tanda `!`.

```ts
const files = import.meta.glob([
  './dir/*.js',
  './other/*.js',
  '!**/*.test.js',
])
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak tersedia.

## Technical Summary
Turbopack merupakan bundler incremental berbasis Rust yang terintegrasi dengan Next.js untuk mengoptimalkan proses development dan build aplikasi. Turbopack menggunakan satu graph terpadu, incremental computation dengan sistem cache, serta lazy bundling untuk meningkatkan efisiensi proses kompilasi.
Turbopack mendukung JavaScript, TypeScript, React, CSS, dan berbagai fitur pengembangan lainnya. Konfigurasinya dapat diatur melalui `next.config.js` atau `next.config.ts`. Selain itu, Turbopack menyediakan API seperti `import.meta.env` dan `import.meta.glob()` untuk mendukung pengelolaan modul dan lingkungan aplikasi.

## Spesifications
Informasi mengenai spesifikasi tidak tersedia.

## Compability
Turbopack membutuhkan binding native yang disesuaikan dengan platform tertentu. Saat ini, Turbopack mendukung platform berikut.

| Platform | Architecture |
| --- | --- |
| macOS (Darwin) | x64, ARM64 |
| Windows | x64, ARM64 |
| Linux (glibc) | x64, ARM64 |
| Linux (musl) | x64, ARM64 |

## Reference
Vercel. (2026). Turbopack. nextjs.org. Diakses 26 Desember 2026, dari https://nextjs.org/docs/app/api-reference/turbopack
