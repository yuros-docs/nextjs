---
date: 2026-12-29T09:00:00+07:00
title: "Rendering-Philosopy"
group: "nextjs"
sorts: 9
terms: "framework"
owner: Ahlaa Umniyyati
description: "Penjelasan mengenai filosofi rendering Next.js yang memperlakukan konten statis dan dinamis sebagai spektrum."
---



## General

Banyak framework web memisahkan statis dan dinamis pada tingkat rute: halaman di-prerender saat build atau di-render server saat diminta. Next.js menempatkan batas tersebut pada tingkat komponen. Satu halaman dapat memiliki kerangka statis yang tampil instan, fungsi yang di-cache, dan bagian dinamis yang dialirkan bertahap. Model ini dimungkinkan oleh Partial Prerendering, Cache Components (`use cache`), dan revalidasi sesuai permintaan.

## Attribute

1. **Kerangka Statis:** Bagian halaman yang langsung ditampilkan kepada pengguna.
2. **Streaming:** Konten dinamis dikirim bertahap setelah konten awal.
3. **Caching Bertahap:** Caching dan revalidasi dapat ditambahkan sedikit demi sedikit.
4. **Caching Granular:** Yang di-cache adalah fungsi, bukan rute. Yang direvalidasi adalah tag, bukan deployment.
5. **Koordinasi dan Konsistensi Cache:** Menjaga beberapa instance, HTML, dan payload RSC tetap selaras.

Perbandingan pendekatan rendering:

| Pendekatan | Cara kerja | Kompromi |
|---|---|---|
| Pra-rendering saat build | Semua halaman menjadi file statis | Paling sederhana, tetapi perubahan konten memerlukan build ulang |
| Batas tingkat rute | Tiap rute statis atau dinamis | Mudah dipahami, tetapi berlaku untuk seluruh rute |
| Batas tingkat komponen | Statis dan dinamis dalam satu respons | Fleksibel, tetapi infrastruktur lebih kompleks |

## Example

### Code Snippet 1 – Menerapkan Static Rendering

Contoh ini digunakan untuk membuat halaman informasi perpustakaan yang memiliki konten tetap. Halaman seperti ini dapat dipersiapkan terlebih dahulu sebelum pengguna mengaksesnya.

```tsx

export default function AboutPage() {
  return (
    <main>
      <h1>Tentang Perpustakaan</h1>
      <p>Perpustakaan menyediakan berbagai koleksi buku.</p>
    </main>
  );
}
```
Penjelasan: Halaman tersebut tidak membutuhkan informasi khusus dari permintaan pengguna. Oleh karena itu, Next.js dapat melakukan prerendering terhadap halaman dan menggunakan hasilnya kembali.

### Code Snippet 2 – Menerapkan Dynamic Rendering

Contoh ini digunakan untuk menampilkan profil pengguna berdasarkan informasi cookie. Data yang ditampilkan dapat berbeda sesuai dengan permintaan pengguna.

```tsx

import { cookies } from 'next/headers';

export default async function ProfilePage() {
  const cookieStore = await cookies();
  const username = cookieStore.get('username')?.value;

  return (
    <main>
      <h1>Profil Pengguna</h1>
      <p>Nama: {username ?? 'Belum login'}</p>
    </main>
  );
}
```
Penjelasan: Fungsi cookies() membaca informasi cookie dari permintaan pengguna. Karena halaman menggunakan data yang bergantung pada permintaan, Next.js menggunakan Dynamic Rendering.

### Code Snippet 3 – Mengatur Route-level Boundaries

Contoh ini digunakan untuk mengatur satu halaman agar selalu menggunakan Dynamic Rendering. Pengaturan tersebut diterapkan pada tingkat route.

```tsx

export const dynamic = 'force-dynamic';

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>
      <p>Halaman dashboard menggunakan rendering dinamis.</p>
    </main>
  );
}
```
Penjelasan: Pengaturan force-dynamic membuat route dirender pada setiap permintaan. Dengan demikian, keputusan rendering berlaku untuk seluruh halaman dashboard.

### Code Snippet 4 – Menggunakan Component-level Boundaries

Contoh ini menggambarkan halaman yang menggabungkan konten statis dan dinamis dalam satu halaman. Bagian informasi pengguna dipisahkan menggunakan Suspense.

```tsx

import { Suspense } from 'react';
import { cookies } from 'next/headers';

async function UserGreeting() {
  const cookieStore = await cookies();
  const username = cookieStore.get('username')?.value;

  return <p>Halo, {username ?? 'Pengunjung'}!</p>;
}

export default function HomePage() {
  return (
    <main>
      <h1>Selamat Datang di Website</h1>

      <Suspense fallback={<p>Memuat pengguna...</p>}>
        <UserGreeting />
      </Suspense>
    </main>
  );
}
```
Penjelasan: Judul halaman tidak membutuhkan data khusus dari pengguna, sedangkan komponen UserGreeting membaca cookie. Suspense digunakan untuk memberikan batas antara bagian yang dapat ditampilkan lebih awal dan bagian yang membutuhkan proses dinamis.

### Code Snippet 5 – Menerapkan Granular Caching

Contoh ini digunakan untuk menyimpan hasil pengambilan data produk menggunakan direktif use cache. Dengan begitu, hasil fungsi dapat digunakan kembali melalui cache.

```tsx

async function getProducts() {
  'use cache';

  const response = await fetch(
    'https://fakestoreapi.com/products'
  );

  return response.json();
}

export default async function ProductsPage() {
  const products = await getProducts();

  return (
    <main>
      <h1>Daftar Produk</h1>

      {products.map((product: { id: number; title: string }) => (
        <p key={product.id}>{product.title}</p>
      ))}
    </main>
  );
}
```
Penjelasan: Direktif use cache digunakan untuk menyimpan hasil fungsi getProducts(). Data produk yang sudah diambil dapat digunakan kembali melalui cache sehingga pengambilan data tidak harus selalu dilakukan ulang.

Catatan: Contoh ini membutuhkan Next.js dengan Cache Components yang diaktifkan melalui konfigurasi cacheComponents: true.
## Security and Privacy

Penjelasan mengenai keamanan dan privasi tidak tercantum di materi.

## Technical Summary

1. Next.js menentukan batas statis dan dinamis pada tingkat komponen.
2. Kerangka statis ditampilkan lebih dahulu, lalu bagian dinamis dialirkan.
3. Fungsi dapat di-cache secara terpisah dan direvalidasi sesuai permintaan.
4. Fleksibilitas ini menambah tuntutan pada platform hosting.

## Spesifications

| Kebutuhan infrastruktur | Fungsi |
|---|---|
| Streaming | Pengiriman konten secara progresif |
| Koordinasi cache | Menyebarkan invalidasi ke semua instance |
| Konsistensi cache | Menyelaraskan HTML dan payload RSC |
| Integrasi shell dan resume PPR | Menyajikan kerangka statis dengan latensi CDN |

## Compability

| Jenis dukungan | Keterangan |
|---|---|
| Server Node.js | Satu proses menangani semua fitur dengan benar |
| Tanpa dukungan streaming | Respons di-buffer, fitur tetap berfungsi |
| Keakuratan fungsional | Semua fitur bekerja benar, ditentukan lulus atau tidaknya uji adaptor |
| Keakuratan kinerja | Berupa spektrum, bergantung pada arsitektur platform |
| CDN | Dukungan resume PPR secara menyeluruh masih berkembang |

## Reference

Vercel. (n.d.). *Next.js Rendering Philosophy*. Next.js Documentation. [https://nextjs.org/docs/app/guides/rendering-philosophy](https://nextjs.org/docs/app/guides/rendering-philosophy)

