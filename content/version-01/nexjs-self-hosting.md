---
date: 2026-12-28 12:00:00 +0700
title: Self-Hosting
group: Guides
sorts: 3
terms: next.js
owner: Muhammad Hapiz
description: Panduan mengonfigurasi dan menjalankan aplikasi Next.js App Router secara mandiri pada infrastruktur sendiri, termasuk caching, streaming, dan deployment multi-server.
---

## General

Dokumentasi ini menguraikan cara menyesuaikan perilaku fitur Next.js saat aplikasi dideploy secara mandiri (*self-hosted*) di server, kontainer, atau klaster milik sendiri. Materi ini relevan bagi pengembang, *DevOps engineer*, maupun administrator sistem yang ingin mengontrol penuh jaringan, penyimpanan *cache*, keamanan, dan siklus rilis tanpa bergantung pada pengaturan bawaan platform terkelola.

Pembahasan mencakup penggunaan *reverse proxy* di depan server Next.js, optimasi gambar serta *proxy* permintaan, pengelolaan variabel lingkungan saat *build* dan *runtime*, mekanisme *caching* serta ISR, hingga skenario multi-instance seperti sinkronisasi tag *cache*, kunci enkripsi Server Function, ID *build* yang konsisten, perlindungan *version skew*, *streaming* dengan Suspense, dan *graceful shutdown* untuk `after()`.

Tiga konsep inti membantu memetakan arsitektur *self-hosting*. Pertama, pemisahan lapisan *cache* dan koordinasi lintas-instans: *cache* bawaan di memori/disk per instans tidak otomatis berbagi antar-pod, sehingga *custom cache handler* terpusat (seperti Redis) dan koordinasi tag diperlukan agar data tidak basi. Kedua, konsistensi versi saat *rolling deployment* melalui `generateBuildId` atau `deploymentId`, ditambah penyamaan `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` agar pemanggilan Server Function tidak gagal. Ketiga, aliran respons *streaming* ujung-ke-ujung, termasuk menonaktifkan *buffering* pada *reverse proxy* seperti Nginx agar Suspense dan Partial Prerendering tetap efisien.

Pendekatan belajar yang efektif adalah memulai dari satu instans `next start` dengan *reverse proxy* sederhana, lalu menguji variabel lingkungan dinamis memakai `connection()`. Setelah alur tunggal stabil, barulah simulasi multi-instans dilakukan dengan menambahkan *cache handler* eksternal, `deploymentId`, serta pengujian *drain period* (`SIGINT`/`SIGTERM`) untuk pekerjaan latar belakang.

## Attribute

- **Kategori Panduan:** Infrastruktur, *Deployment*, dan Operasi Mandiri Next.js App Router.
- **Perintah Menjalankan Server:** `next start` (dengan dukungan penuh *Image Optimization*, *Proxy*, dan `after()`).
- **Konfigurasi Utama:** `cacheHandler`, `cacheMaxMemorySize`, `generateBuildId`, `deploymentId`, `assetPrefix`, dan `headers()` di `next.config.js`.
- **Variabel Lingkungan Kunci:** Awalan `NEXT_PUBLIC_` untuk *bundle* klien dan `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` untuk Server Function multi-server.
- **Pembaruan Terakhir Sumber:** 3 Desember 2026 (berdasarkan dokumentasi resmi Next.js v16.5.3).

## Example

### code snipet 1: Membaca Variabel Lingkungan saat Runtime dengan `connection()`

```tsx
// app/page.tsx
import { connection } from 'next/server'

export default async function Component() {
  await connection()
  // cookies, headers, and other Request-time APIs
  // will also opt into dynamic rendering, meaning
  // this env variable is evaluated at runtime
  const value = process.env.MY_VALUE
  // ...
}
```

### code snipet 2: Konfigurasi Custom Cache Handler dan Menonaktifkan Cache Memori Bawaan

```js
// next.config.js
module.exports = {
  cacheHandler: require.resolve('./cache-handler.js'),
  cacheMaxMemorySize: 0, // disable default in-memory caching
}
```

### code snipet 3: Menetapkan Build ID yang Konsisten Antar-Kontainer

```js
// next.config.js
module.exports = {
  generateBuildId: async () => {
    // This could be anything, using the latest git hash
    return process.env.GIT_HASH
  },
}
```

### code snipet 4: Mengatur Deployment ID untuk Deteksi Version Skew

```js
// next.config.js
module.exports = {
  deploymentId: process.env.DEPLOYMENT_VERSION,
}
```

### code snipet 5: Menonaktifkan Buffering Nginx untuk Streaming lewat Header

```js
// next.config.js
module.exports = {
  async headers() {
    return [
      {
        source: '/:path*{/}?',
        headers: [
          {
            key: 'X-Accel-Buffering',
            value: 'no',
          },
        ],
      },
    ]
  },
}
```

## Security and Privacy

Menempatkan *reverse proxy* (seperti Nginx) di depan server Next.js membantu meredam permintaan cacat, koneksi lambat, batas ukuran *payload*, dan *rate limiting* sebelum menyentuh proses render. Variabel tanpa awalan `NEXT_PUBLIC_` tetap berada di server, sedangkan nilai `NEXT_PUBLIC_` di-*inline* ke *bundle* klien saat *build*. Pada *deployment* multi-server, kunci enkripsi Server Function harus seragam antar-instans dengan panjang AES yang valid (16, 24, atau 32 byte dalam *base64*), dan halaman dinamis memakai `Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate` agar data spesifik pengguna tidak ter-cache.

## Technical Summary

Pada mode *self-hosting* berbasis `next start`, Next.js menangani *Image Optimization*, *Proxy*, dan `after()` tanpa konfigurasi tambahan, sementara *cache* bawaan tersimpan di memori (standar 50 MB) dan disk lokal tiap instans. Untuk topologi multi-server atau kontainer *ephemeral*, *cache handler* eksternal perlu melakukan serialisasi (`Buffer` dan `Map`), membatasi ukuran, menangani kegagalan koneksi, serta mengimplementasikan `refreshTags()` agar invalidasi tag tersinkronisasi. *Build* yang sama sebaiknya dipakai lintas kontainer, atau diperkuat dengan `generateBuildId`, `deploymentId`, dan `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`. Saat menghentikan server, sinyal `SIGINT` atau `SIGTERM` perlu disertai masa tunggu (*drain period* 10–30 detik) agar *callback* `after()` sempat selesai.

## Specifications

| Parameter / Properti | Nilai / Perilaku Resmi | Keterangan Teknis |
| :--- | :--- | :--- |
| `cacheHandler` & `cacheMaxMemorySize` | Path modul & angka (`0` untuk menonaktifkan) | Mengalihkan *cache* ke penyimpanan bersama seperti Redis/S3 dan mencegah salinan lokal per pod. |
| `generateBuildId` | Fungsi asinkron | Menghasilkan ID *build* konsisten (misalnya *git hash*) bila *build* diulang per tahap. |
| `deploymentId` | String / variabel lingkungan | Menambahkan `?dpl=` dan header `x-deployment-id` untuk memicu *reload* penuh saat *version skew*. |
| `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` | String *base64* (AES 16/24/32 byte) | Menyamakan kunci dekripsi penutupan Server Function antar-instans saat *build*. |
| `X-Accel-Buffering` | `no` | Mencegah *buffering* pada Nginx agar *streaming* Suspense dan PPR tidak tertahan. |
| `assetPrefix` | Prefix URL / domain | Mengarahkan aset statis ke domain atau CDN terpisah (dengan konsekuensi DNS/TLS tambahan). |

## Compability

| Aspek | Keterangan |
| :--- | :--- |
| Versi Dokumentasi Next.js | Tercatat pada dokumentasi App Router terbaru (`v16.5.3`, diperbarui 3 Desember 2026). |
| Mode Server & Ekspor Statis | `Proxy` dan `next start` berjalan penuh; pada *static export*, `Proxy` tidak didukung dan gambar butuh *custom loader*. |
| Sistem Operasi Linux | Pada Linux berbasis *glibc*, *Image Optimization* mungkin memerlukan konfigurasi tambahan untuk membatasi pemakaian memori. |
| Reverse Proxy & CDN | Memerlukan penerusan *chunked/HTTP/2 streaming* serta penghormatan terhadap header `Cache-Control` (termasuk *cache-key variability*). |
| Orkestrasi Kontainer | Mendukung Docker, Kubernetes, dan *load balancer* selama *cache* bersama, ID *deployment*, serta *graceful shutdown* diatur. |

## Reference

Vercel. (2026, December 3). *Guides: Self-Hosting*. Next.js Documentation. https://nextjs.org/docs/app/guides/self-hosting
