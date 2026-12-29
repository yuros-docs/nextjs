---
date: 2026-12-28T09:00:00+07:00
title: "Partial Prerendering (PPR) Platform Guide"
group: " nextjs"
sorts: 1
terms: "framework"
owner: Ahlaa Umniyyati
description: "Penjelasan mengenai penerapan Partial Prerendering pada platform Next.js, termasuk proses rendering, penyimpanan cache, CDN, dan Resume Protocol."
---

## General

Partial Prerendering (PPR) merupakan teknik rendering pada Next.js yang menggabungkan rendering statis dan dinamis dalam satu rute. Teknik ini memungkinkan bagian halaman yang bersifat statis dikirimkan terlebih dahulu, sedangkan bagian dinamis diproses dan dikirimkan kemudian melalui mekanisme streaming.

Pada saat proses build, Next.js menghasilkan kerangka HTML statis (*static HTML shell*) yang berisi konten yang dapat dipra-render, data `postponedState` untuk bagian dinamis, serta payload RSC untuk bagian halaman yang statis.

Ketika permintaan diterima, server akan mengirimkan kerangka HTML statis kepada klien terlebih dahulu. Selanjutnya, server melanjutkan proses rendering bagian dinamis yang sebelumnya ditunda. Hasil rendering tersebut dialirkan kepada klien sehingga React dapat mengisi bagian Suspense yang tertunda.

Dokumentasi menjelaskan beberapa pendekatan untuk mendukung PPR pada platform, yaitu Origin-Only, CDN Shell dan Origin Compute, serta penggunaan Resume Protocol pada arsitektur CDN-to-origin atau deployment berbasis adapter.

## Attribute

Karakteristik dan komponen utama Partial Prerendering meliputi:

1. **Static HTML Shell:** Kerangka HTML statis yang berisi konten yang dapat dipra-render dan fallback Suspense untuk bagian yang nantinya diisi konten dinamis.
2. **Postponed State:** Data berbentuk string yang telah diserialisasi dan digunakan untuk melanjutkan rendering bagian dinamis. Data ini harus diteruskan tanpa diubah atau diurai.
3. **RSC Payload:** Payload React Server Components untuk bagian halaman yang bersifat statis.
4. **Suspense:** Batas atau bagian pada halaman yang menyediakan fallback ketika konten dinamis belum tersedia.
5. **Streaming Response:** Mekanisme pengiriman hasil rendering secara bertahap kepada klien.
6. **Cache Management:** Pengelolaan penyimpanan kerangka HTML dan postponed state agar keduanya tetap berpasangan dan konsisten.
7. **CDN Shell dan Origin Compute:** Pendekatan yang menyajikan kerangka HTML melalui CDN, sementara server asal memproses bagian dinamis.
8. **Resume Protocol:** Protokol yang memberi tahu handler Next.js untuk melewati pengiriman ulang shell dan hanya merender bagian dinamis yang ditunda.
9. **Adapter:** Komponen platform yang membaca hasil build, mengelola cache, dan dapat memanggil handler Next.js secara langsung.

## Example

### Code Snippet 1 – Menampilkan Static Shell

Contoh ini menggambarkan halaman utama perpustakaan yang memiliki konten statis. Bagian ini dapat dipersiapkan terlebih dahulu oleh Next.js sebelum pengguna mengakses halaman.

```tsx

export default function HomePage() {
  return (
    <main>
      <h1>Perpustakaan Digital</h1>
      <p>Selamat datang di perpustakaan kami.</p>
      <p>Temukan berbagai koleksi buku di sini.</p>
    </main>
  );
}
```
Penjelasan: Kode tersebut membuat halaman perpustakaan dengan informasi yang tidak bergantung pada permintaan pengguna. Konten seperti judul dan deskripsi dapat dipersiapkan sebagai bagian dari static shell.

### Code Snippet 2 – Menampilkan Dynamic Content

Contoh ini digunakan untuk menampilkan informasi pengguna berdasarkan cookie yang tersimpan pada browser. Informasi tersebut dapat berbeda untuk setiap pengguna.

```tsx

import { cookies } from 'next/headers';

export default async function HomePage() {
  const cookieStore = await cookies();
  const username = cookieStore.get('username')?.value;

  return (
    <main>
      <h1>Selamat Datang</h1>
      <p>Halo, {username ?? 'Pengunjung'}!</p>
    </main>
  );
}
```
Penjelasan: Fungsi cookies() digunakan untuk membaca informasi cookie pada permintaan pengguna. Karena data tersebut bergantung pada permintaan, bagian ini termasuk konten dinamis.

### Code Snippet 3 – Streaming Dynamic Content

Contoh ini menggambarkan penggunaan Suspense untuk menampilkan bagian halaman secara bertahap. Konten utama dapat ditampilkan terlebih dahulu sambil menunggu informasi pengguna selesai diproses.

```tsx

import { Suspense } from 'react';
import { cookies } from 'next/headers';

async function UserInfo() {
  const cookieStore = await cookies();
  const username = cookieStore.get('username')?.value;

  return <p>Pengguna: {username ?? 'Pengunjung'}</p>;
}

export default function HomePage() {
  return (
    <main>
      <h1>Dashboard Perpustakaan</h1>

      <Suspense fallback={<p>Memuat informasi...</p>}>
        <UserInfo />
      </Suspense>
    </main>
  );
}
```
Penjelasan: Komponen Suspense memberikan tampilan sementara ketika komponen UserInfo sedang diproses. Setelah data tersedia, informasi pengguna akan ditampilkan. Pendekatan ini menggambarkan pemisahan antara bagian statis dan dinamis.

### Code Snippet 4 – Menyimpan Hasil Static HTML dan Postponed State

Contoh ini menggambarkan bagaimana hasil HTML dan informasi proses rendering yang ditunda dapat disimpan bersama. Konsep tersebut berkaitan dengan kebutuhan penyimpanan hasil prerendering pada PPR.

```tsx
const pprCache = new Map();

function savePPRArtifacts(route, html, postponedState) {
  pprCache.set(route, {
    html,
    postponedState,
  });
}

savePPRArtifacts(
  '/perpustakaan',
  '<h1>Halaman Perpustakaan</h1>',
  'contoh-postponed-state'
):

console.log(pprCache.get('/perpustakaan'));
```
Penjelasan: Kode tersebut menggunakan Map untuk menyimpan HTML dan postponed state berdasarkan alamat halaman. Contoh ini hanya simulasi penyimpanan sederhana, bukan implementasi internal cache PPR Next.js.

### Code Snippet 5 – Menjalankan Aplikasi dalam Mode Production

Contoh ini digunakan untuk menggambarkan proses menjalankan aplikasi Next.js setelah proses build selesai. Dalam penerapan PPR, server dapat menangani permintaan untuk bagian konten yang dinamis.
```
# Membuat hasil build aplikasi
npm run build

# Menjalankan aplikasi dalam mode production
npm run start
```
Penjelasan: Perintah npm run build digunakan untuk membuat hasil build aplikasi Next.js. Selanjutnya, npm run start menjalankan aplikasi menggunakan hasil build tersebut. Contoh ini menggambarkan tahap menjalankan aplikasi, bukan konfigurasi PPR secara khusus.


## Security and Privacy

Dokumentasi PPR yang menjadi sumber pembahasan tidak menjelaskan fitur privasi atau mekanisme autentikasi secara khusus. Namun, terdapat beberapa hal terkait integritas data dan konsistensi penyimpanan yang perlu diperhatikan:

1. **Menjaga integritas postponed state:** Postponed state merupakan data yang telah diserialisasi dan harus diteruskan tanpa diubah atau diurai. Perubahan pada data tersebut dapat menyebabkan hasil rendering dinamis menjadi tidak benar.
2. **Menjaga konsistensi cache:** Kerangka HTML statis dan postponed state harus disimpan serta diperbarui secara atomik. Kerangka HTML baru tidak boleh dipasangkan dengan postponed state lama, begitu pula sebaliknya.
3. **Menangani data yang tidak tersedia atau kedaluwarsa:** Jika postponed state tidak tersedia atau sudah kedaluwarsa, platform perlu kembali ke proses rendering server secara penuh agar pengguna tetap menerima halaman yang lengkap.

## Technical Summary

Partial Prerendering bekerja melalui beberapa tahapan berikut.

**1. Proses Build**

Untuk setiap rute yang menggunakan PPR, Next.js menghasilkan kerangka HTML statis, postponed state, dan payload RSC untuk bagian halaman statis.

**2. Proses Permintaan**

Ketika permintaan diterima, server mengirimkan kerangka HTML statis terlebih dahulu. Setelah itu, server melanjutkan rendering bagian dinamis menggunakan postponed state dan mengirimkan hasilnya melalui streaming.

**3. Penyimpanan Artefak PPR**

Setiap rute PPR memerlukan dua artefak yang disimpan bersama, yaitu kerangka HTML statis dan postponed state. Keduanya harus diperbarui secara atomik ketika rute divalidasi ulang.

**4. Origin-Only Implementation**

Seluruh permintaan diteruskan langsung ke server Next.js. Server mengambil shell dari cache lokal, mengirimkannya kepada klien, kemudian merender dan melakukan streaming pada bagian dinamis. Pendekatan ini tidak membutuhkan infrastruktur tambahan selama platform mendukung HTTP response streaming.

**5. CDN Shell dan Origin Compute**

CDN menyajikan shell yang tersimpan dalam cache. Pada saat yang sama, permintaan diteruskan ke server asal untuk melanjutkan rendering bagian dinamis. CDN kemudian menggabungkan shell dan konten dinamis menjadi satu respons streaming kepada klien.

**6. Resume Protocol**

Resume Protocol memungkinkan handler Next.js melewati shell dan hanya merender bagian dinamis yang ditunda. Pada pendekatan CDN-to-origin, CDN mengirimkan permintaan POST dengan header `next-resume: 1` dan postponed state sebagai isi permintaan. Pada pendekatan berbasis adapter, platform dapat memanggil handler secara langsung dengan metode POST dan postponed state pada isi permintaan, atau meneruskannya melalui `requestMeta: { postponed: postponedState }`.

**7. Identifikasi Rute PPR**

Rute PPR dapat ditemukan pada output adapter melalui nilai `renderingMode: 'PARTIALLY_STATIC'` di dalam array `prerenders`. Adapter kemudian membaca `fallback.postponedState` untuk memperoleh data yang diperlukan.

**8. Pembaruan Cache**

Adapter menggunakan `requestMeta.onCacheEntryV2` untuk memantau pembaruan cache dan menyimpan pasangan shell serta postponed state yang baru secara atomik.

## Spesifications

Spesifikasi teknis yang disebutkan dalam dokumentasi meliputi:

| Komponen | Keterangan |
|---|---|
| Framework | Next.js |
| Teknik rendering | Partial Prerendering (PPR) |
| Kerangka halaman | Static HTML shell |
| Data untuk melanjutkan rendering | `postponedState` |
| Payload bagian statis | React Server Components (RSC) |
| Fallback bagian dinamis | React Suspense |
| Pengiriman konten | HTTP response streaming |
| Metode Resume Protocol | HTTP POST |
| Header Resume Protocol | `next-resume: 1` |
| Header panjang data resume | `x-next-resume-state-length`, digunakan ketika isi permintaan menggabungkan postponed state dan isi Server Action |
| Metadata untuk pemanggilan handler | `requestMeta: { postponed: postponedState }` |
| Callback pembaruan cache | `requestMeta.onCacheEntryV2` |
| Identifikasi rute PPR | `renderingMode: 'PARTIALLY_STATIC'` |
| Lokasi informasi rute | `outputs.prerenders` dan `fallback.postponedState` |
| Header pada `pprChain` | `{ 'next-resume': '1' }` |
| Penyimpanan shell | Cache lokal, cache CDN, atau edge storage seperti KV storage |

## Compability

Penerapan PPR dapat disesuaikan dengan kemampuan infrastruktur platform. Setiap pendekatan memiliki kebutuhan dan mekanisme yang berbeda.

| Pendekatan | Kebutuhan | Mekanisme | Kompatibilitas |
|---|---|---|---|
| Origin-Only | Server Next.js dan dukungan HTTP response streaming | Server menyajikan shell dari cache lokal, kemudian merender dan melakukan streaming pada bagian dinamis. | Dapat digunakan pada platform yang mendukung HTTP response streaming dan tidak membutuhkan infrastruktur tambahan. |
| CDN Shell dan Origin Compute | CDN dan server asal, serta kemampuan menggabungkan konten cache dengan konten dinamis dalam satu respons streaming | CDN menyajikan shell, sedangkan server asal merender bagian dinamis. CDN menggabungkan keduanya untuk dikirimkan kepada klien. | Memerlukan CDN yang mendukung penggabungan shell yang di-cache dan respons dinamis dalam satu aliran. |
| Edge Storage | Penyimpanan edge, misalnya KV storage, yang diisi saat `onBuildComplete` | Shell disajikan dari penyimpanan edge, sementara proses rendering dinamis tetap dilakukan oleh server asal. | Dapat digunakan sebagai pilihan arsitektur platform untuk mengurangi latensi penyajian shell tanpa mengubah aplikasi Next.js. |
| Resume Protocol melalui CDN-to-origin | CDN yang dapat mengirim permintaan HTTP POST ke server Next.js | CDN mengirim header `next-resume: 1` dan postponed state melalui isi permintaan. | Digunakan ketika CDN menyajikan shell secara terpisah dan server asal hanya perlu merender bagian dinamis. |
| Resume Protocol berbasis adapter | Platform yang dapat memanggil handler Next.js secara langsung | Adapter memanggil handler dengan metode POST dan postponed state, atau meneruskannya melalui `requestMeta`. | Dapat digunakan pada deployment berbasis adapter tanpa perlu melakukan perjalanan HTTP tambahan. |

Jika postponed state tidak tersedia atau sudah kedaluwarsa, platform dapat kembali menggunakan rendering server penuh. Dengan demikian, halaman tetap dapat ditampilkan meskipun optimasi penyajian shell tidak digunakan.

## Reference

Vercel. (n.d.). *Implementing Partial Prerendering on your platform*. Next.js Documentation. https://nextjs.org/docs/app/guides/ppr-platform-guide
