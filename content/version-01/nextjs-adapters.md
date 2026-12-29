
---
date: 2026-12-27T09:00:00+07:00
title: "Adapters"
group: "Next.js"
sorts: 56
terms: "framework"
owner: Shafiyyah Az Zahra
description: "about Next.js Adapters as a system for integrating Next.js applications with various deployment platforms"
---

## General

Next.js Adapters adalah API yang digunakan untuk mengintegrasikan aplikasi Next.js dengan berbagai platform deployment. Fitur ini memungkinkan penyedia platform menyesuaikan proses build dan deployment aplikasi sesuai dengan infrastruktur yang digunakan.
Melalui sistem adapter, platform deployment dapat mengakses informasi hasil build, mengatur konfigurasi aplikasi, serta menentukan bagaimana aplikasi dijalankan pada lingkungan tertentu.
Adapter bekerja dengan menerapkan antarmuka `NextAdapter` yang disediakan oleh paket `next`. Antarmuka ini menjadi dasar bagi pengembang untuk membuat adapter sesuai kebutuhan platform deployment.

### Cara Kerja Next.js Adapters

Next.js Adapters bekerja dengan memanfaatkan beberapa tahapan dalam proses pembangunan dan deployment aplikasi.

Secara umum, proses kerjanya adalah sebagai berikut:

1. **Adapter Configuration:** Pengembang menentukan lokasi modul adapter melalui konfigurasi Next.js.
2. **Configuration Modification:** Adapter dapat mengubah konfigurasi aplikasi melalui metode `modifyConfig`.
3. **Capability Declaration:** Adapter dapat menyatakan kemampuan platform deployment melalui metode `getCapabilities`.
4. **Build Process:** Next.js menjalankan proses build dan menghasilkan berbagai output aplikasi.
5. **Build Output Processing:** Setelah proses build selesai, adapter menerima informasi mengenai routing dan hasil build melalui metode `onBuildComplete`.
6. **Platform Integration:** Platform deployment menggunakan informasi tersebut untuk menyesuaikan hasil build dengan infrastruktur yang digunakan.

Dengan mekanisme tersebut, Next.js Adapters memungkinkan setiap platform memiliki cara deployment yang berbeda tanpa harus mengubah keseluruhan sistem pembangunan aplikasi Next.js.

### Adapter Configuration

Untuk menggunakan adapter, pengembang perlu menentukan lokasi modul adapter melalui properti `adapterPath` pada file `next.config.js`.

Selain itu, Next.js juga menyediakan variabel lingkungan `NEXT_ADAPTER_PATH` yang dapat digunakan untuk menentukan lokasi adapter. Penggunaan variabel tersebut memungkinkan platform deployment mengaktifkan adapter tanpa harus mengatur properti secara langsung pada file konfigurasi.

Properti `adapterPath` telah menjadi konfigurasi stabil sejak Next.js versi 16.2.0. Sebelumnya, konfigurasi ini berada dalam bagian experimental.

### Creating an Adapter

Adapter dibuat dalam bentuk modul JavaScript atau TypeScript yang mengekspor objek dengan menerapkan antarmuka `NextAdapter`.

Antarmuka tersebut memiliki properti `name` sebagai identitas adapter serta beberapa metode yang dapat digunakan untuk mengelola proses build dan integrasi deployment.

Terdapat tiga metode utama dalam antarmuka tersebut:

- `modifyConfig`: Digunakan untuk mengubah konfigurasi Next.js.
- `getCapabilities`: Digunakan untuk menyatakan kemampuan yang didukung oleh platform deployment.
- `onBuildComplete`: Digunakan untuk menerima dan memproses informasi setelah proses build selesai.

Metode `getCapabilities`, `modifyConfig`, dan `onBuildComplete` bersifat opsional. Pengembang dapat mengimplementasikan metode sesuai kebutuhan adapter.

### Adapter API Reference

Adapter API menyediakan sejumlah metode yang memungkinkan adapter berinteraksi dengan proses pembangunan aplikasi Next.js.

**a. modifyConfig**

Metode `modifyConfig` dipanggil ketika perintah CLI memuat file `next.config.js`. Metode ini memberikan kesempatan kepada adapter untuk mengubah konfigurasi Next.js.

Metode ini menerima objek konfigurasi dan informasi konteks, seperti tahap build, versi Next.js, dan direktori proyek.

**b. getCapabilities**

Metode `getCapabilities` digunakan untuk menyatakan kemampuan yang didukung oleh platform deployment sebelum Next.js menghasilkan output adapter.

Metode ini dapat menentukan dukungan terhadap fitur tertentu melalui properti kapabilitas yang tersedia.

**c. onBuildComplete**

Metode `onBuildComplete` dipanggil setelah proses build selesai. Metode ini menerima informasi yang lebih lengkap mengenai hasil build, routing, konfigurasi, versi Next.js, serta identitas build.

Informasi tersebut dapat digunakan oleh adapter untuk memproses hasil build dan menyesuaikannya dengan kebutuhan platform deployment.

### Testing Adapters

Pengujian adapter dilakukan untuk memastikan bahwa implementasi adapter dapat bekerja sesuai dengan perilaku dan kebutuhan Next.js.

Next.js menyediakan compatibility test harness yang dapat digunakan untuk menjalankan pengujian end-to-end terhadap adapter.

Pengujian ini mencakup proses build dan deployment, serta pemeriksaan perilaku aplikasi setelah dijalankan pada platform tertentu.

Pengujian membantu pengembang menemukan ketidaksesuaian antara fitur Next.js dan kemampuan platform deployment yang digunakan.

### Routing with @next/routing

Paket `@next/routing` menyediakan utilitas untuk menerapkan perilaku pencocokan rute Next.js dalam implementasi adapter.

Routing merupakan proses menentukan bagaimana permintaan yang masuk diarahkan ke halaman atau fungsi tertentu dalam aplikasi.

Melalui paket ini, adapter dapat menggunakan mekanisme routing yang sesuai dengan sistem Next.js sehingga pengelolaan permintaan pada platform deployment tetap konsisten.

### Implementing PPR in an Adapter

Partial Prerendering (PPR) merupakan mekanisme rendering yang memungkinkan halaman menggabungkan bagian konten statis dan dinamis.

Dalam implementasi adapter, dukungan PPR berkaitan dengan pengelolaan hasil fallback dan mekanisme cache.

Adapter perlu menangani hasil prerendering serta informasi yang diperlukan agar platform deployment dapat menyajikan bagian halaman sesuai dengan karakteristik kontennya.

### Runtime Integration

Runtime Integration membahas hubungan antara proses build adapter dan lingkungan runtime aplikasi.

Adapter menangani informasi hasil build, sedangkan antarmuka cache Next.js digunakan untuk mendukung kebutuhan penyimpanan dan pengambilan data ketika aplikasi dijalankan.

Integrasi ini memungkinkan platform deployment menyesuaikan proses build dan mekanisme runtime dengan infrastrukturnya.

### Invoking Entrypoints

Entrypoint merupakan titik awal yang digunakan untuk menjalankan suatu proses atau fungsi dalam aplikasi.

Dokumentasi Next.js Adapters membahas pemanggilan JavaScript build handlers serta entrypoint Go HTTP server yang masih bersifat eksperimental.

Fitur ini berkaitan dengan cara platform deployment menjalankan hasil build aplikasi pada lingkungan runtime yang sesuai.

### Output Types

Output Types menjelaskan berbagai jenis hasil yang dihasilkan oleh Next.js selama proses build dan dapat diakses oleh adapter.

Beberapa jenis output tersebut meliputi:

- `pages`: Halaman yang dihasilkan melalui Pages Router.
- `middleware`: Output yang berkaitan dengan middleware.
- `appPages`: Halaman yang dihasilkan melalui App Router.
- `pagesApi`: Endpoint API yang menggunakan Pages Router.
- `appRoutes`: Route handler yang menggunakan App Router.
- `prerenders`: Halaman yang dihasilkan melalui proses prerendering.
- `staticFiles`: File statis yang dihasilkan selama proses build.

Informasi tersebut dikelompokkan dalam objek `outputs` yang diterima melalui metode `onBuildComplete`.

### Routing Information

Routing Information merupakan informasi mengenai aturan dan tahapan routing yang digunakan oleh Next.js.

Informasi ini diberikan kepada adapter melalui objek `routing` dalam metode `onBuildComplete`.

Beberapa tahapan routing yang tersedia meliputi:

- `beforeMiddleware`: Rute yang diproses sebelum middleware, termasuk penanganan header dan redirect.
- `middlewareMatchers`: Informasi pencocokan permintaan dengan middleware.
- `beforeFiles`: Aturan rewrite yang diperiksa sebelum pencocokan rute berdasarkan sistem file.
- `afterFiles`: Aturan rewrite yang diperiksa setelah pencocokan rute berdasarkan sistem file.
- `dynamicRoutes`: Informasi mengenai pencocokan rute dinamis.
- `onMatch`: Rute yang diterapkan setelah suatu rute berhasil dicocokkan.
- `fallback`: Aturan rewrite alternatif yang diterapkan pada tahap akhir.

Selain itu, informasi routing juga mencakup `shouldNormalizeNextData` dan `rsc` yang berkaitan dengan perilaku routing Next.js.

### Use Cases

Next.js Adapters dapat digunakan dalam berbagai kebutuhan integrasi dan deployment aplikasi, antara lain:

1. Menghubungkan aplikasi Next.js dengan platform deployment yang memiliki infrastruktur berbeda.
2. Menyesuaikan konfigurasi aplikasi berdasarkan kebutuhan platform.
3. Mengelola hasil build agar dapat digunakan oleh sistem deployment.
4. Menyesuaikan mekanisme routing aplikasi.
5. Mengintegrasikan hasil build dengan lingkungan runtime dan sistem cache.

### Supporting Immutable Static Assets

Immutable Static Assets merupakan file statis yang kontennya tidak berubah setelah dihasilkan.

Next.js Adapters menyediakan pembahasan mengenai dukungan terhadap aset statis immutable agar platform deployment dapat mengelola file tersebut dengan mekanisme caching yang sesuai.

Informasi routing juga dapat digunakan untuk menerapkan aturan cache terhadap aset yang telah dicocokkan.

## Attribute

Next.js Adapters memiliki beberapa informasi pelengkap yang menjelaskan karakteristik dan komponen pembentuknya.

### Adapter Module

Adapter merupakan modul yang mengekspor objek dengan menerapkan antarmuka `NextAdapter`. Modul ini dapat dibuat menggunakan JavaScript maupun TypeScript.

### Adapter Name

Properti `name` digunakan sebagai identitas adapter. Properti ini menjadi bagian wajib dalam antarmuka `NextAdapter`.

### Optional Methods

Metode `modifyConfig`, `getCapabilities`, dan `onBuildComplete` bersifat opsional. Pengembang dapat menggunakan metode tersebut sesuai dengan kebutuhan implementasi adapter.

### Build Information

Adapter dapat menerima informasi mengenai direktori proyek, direktori hasil build, versi Next.js, dan identitas build.

### Routing and Output Data

Adapter memperoleh informasi routing dan berbagai jenis hasil build melalui objek `context` pada metode `onBuildComplete`.

### Deployment Capabilities

Adapter dapat menyatakan kemampuan tertentu yang didukung platform deployment melalui metode `getCapabilities`.

## Example

### Code Snippet 1

Mengaktifkan adapter melalui properti `adapterPath` pada file `next.config.js`.

```js
    /** @type {import('next').NextConfig} */
    const nextConfig = {
      adapterPath: require.resolve('./my-adapter.js'),
    }

    module.exports = nextConfig

```

### Code Snippet 2

Menunjukkan struktur dasar modul adapter yang menerapkan antarmuka `NextAdapter`.

```js
    /** @type {import('next').NextAdapter} */
    const adapter = {
      name: 'my-custom-adapter',

      async modifyConfig(config, { phase }) {
        if (phase === 'phase-production-build') {
          return {
            ...config,
          }
        }

        return config
      },

      async onBuildComplete({
        outputs,
        buildId,
      }) {
        console.log('Build completed')
        console.log('Build ID:', buildId)
        console.log('Pages:', outputs.pages.length)
      },
    }

    module.exports = adapter
```

### Code Snippet 3

Penggunaan metode `modifyConfig` untuk mengubah konfigurasi berdasarkan tahap proses build.
```ts
    async modifyConfig(config, {
      phase,
      nextVersion,
      projectDir,
    }) {
      if (phase === 'phase-production-build') {
        return {
          ...config,
        }
      }

      return config
    }

```

### Code Snippet 4

Menunjukkan cara adapter menyatakan kemampuan yang didukung oleh platform deployment.

```ts
    getCapabilities(context) {
      return {
        supportsHtmlLimitedBotPrerenders: true,
        supportsPrerenderMethodBypass: true,
      }
    }

```

### Code Snippet 5

Penggunaan metode `onBuildComplete` untuk mengakses informasi hasil build.

```ts
    async onBuildComplete({
      outputs,
      buildId,
      routing,
    }) {
      console.log('Build ID:', buildId)

      console.log(
        'Total Pages:',
        outputs.pages.length
      )

      console.log(
        'Dynamic Routes:',
        routing.dynamicRoutes.length
      )

      for (const page of outputs.pages) {
        console.log(
          'Page:',
          page.pathname,
          'at',
          page.filePath
        )
      }
    }

```

## Security and Privacy
Informasi mengenai keamanan dan privasi pada Next.js adapter tidak tersedia.

## Technical Summary

Next.js Adapters menyediakan antarmuka standar untuk menghubungkan proses build Next.js dengan berbagai platform deployment. Secara teknis, adapter menggunakan antarmuka `NextAdapter` yang memiliki properti `name` serta tiga metode opsional, yaitu `modifyConfig`, `getCapabilities`, dan `onBuildComplete`. Melalui metode tersebut, adapter dapat mengubah konfigurasi, menyatakan kemampuan platform, serta menerima informasi routing dan hasil build.
Sistem ini membantu penyedia platform menyesuaikan hasil pembangunan aplikasi Next.js dengan kebutuhan infrastruktur deployment masing-masing.

## Specifications
Informasi mengenai spesifikasi pada Next.js adapter tidak tersedia.

## Compatibilty
| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |


## Reference

Vercel. (2026). *Adapters*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters

Vercel. (2026). *Api Reference*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters/api-reference

Vercel. (2026). *Configuration*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters/configuration

Vercel. (2026). *Creating an Adapter*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters/creating-an-adapter

Vercel. (2026). *Implementing PPR in an Adapter*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters/implementing-ppr-in-an-adapter

Vercel. (2026). *Invoking Entrypoints*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters/invoking-entrypoints

Vercel. (2026). *Output Types*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters/output-types

Vercel. (2026). *Routing Information*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters/routing-information

Vercel. (2026). *Routing with @next/routing*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters/routing-with-next-routing

Vercel. (2026). *Runtime Integration*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters/runtime-integration

Vercel. (2026). *Supporting Immutable Static Assets*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters/immutable-static-assets

Vercel. (2026). *Testing Adapters*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters/testing-adapters

Vercel. (2026). *Use Cases*. Diakses 26 Desember 2026, dari nextjs.org: https://nextjs.org/docs/app/api-reference/adapters/use-cases
