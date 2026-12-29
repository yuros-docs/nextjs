---
date : "2026-12-29T00:39:00+07:00"
title: "Lazy Loading di Next.js"
group: "nextjs"
sorts: 8
terms: "framework"
owner: "Artanti Widiastuti"
description: "Panduan menunda pemuatan Client Component maupun library supaya halaman bisa terbuka lebih cepat"
---

## General

Teknik *lazy loading* membantu meringankan beban awal halaman dengan memangkas jumlah JavaScript yang perlu dimuat saat pertama kali dibuka. Artinya, Client Component atau library eksternal baru akan diambil ketika benar-benar dibutuhkan—contohnya komponen modal yang baru dimuat pas tombolnya diklik.

Di Next.js, ada dua jalur yang bisa dipilih:

1. Memakai *dynamic import* lewat `next/dynamic`.
2. Menggabungkan `React.lazy()` dengan `<Suspense>`.

Untuk Server Component sendiri, proses pemecahan kode (*code splitting*) sudah berjalan otomatis. Jadi, *lazy loading* ini fokusnya memang untuk Client Component.

cara singkat ketika harus memakai masing-masing cara:

| Kondisi komponen | Pendekatan |
| --- | --- |
| Langsung terlihat pas halaman dibuka | Import biasa |
| Peluang dibukanya cukup besar | Muat lebih awal (*preload*) |
| Jarang disentuh, misalnya modal atau kotak chat | Muat baru saat ada interaksi |
| Menyentuh `window` atau `document` waktu di-import | `next/dynamic` dengan `ssr: false` |

## Attribute

| Atribut | Kegunaan |
| --- | --- |
| `dynamic()` | Membungkus komponen agar dimuat secara *lazy*. |
| `loading` | Komponen sementara yang muncul selagi file aslinya diambil. |
| `ssr: false` | Mencegah komponen dirender di server (khusus Client Component). |
| `import()` | Memanggil library atau modul hanya pada saat diperlukan. |
| `useTransition` | Mempertahankan tampilan UI lama selama proses muat berlangsung. |
| `<Activity>` | Menyiapkan komponen yang masih tersembunyi di latar belakang. |

## Example

### code snipet 1

Menampilkan komponen lengkap dengan indikator loading.

```tsx
const Info = dynamic(() => import('../components/info'), {
  loading: () => <p>Memuat...</p>,
})

{info && <Info/>}
```

### code snipet 2

Komponen yang khusus berjalan di browser saja.

```tsx
const Width = dynamic(() => import('../components/width'), { ssr: false })
```

### code snipet 3

Memuat library hanya ketika pengguna mulai mengetik.

```ts
const Fuse = (await import('fuse.js')).default
const fuse = new Fuse(['Budi', 'Sari', 'Andi'])
```

### code snipet 4

Baru dimuat saat tombol diklik, sambil menampilkan status tunggu.

```tsx
const [isPending, startTransition] = useTransition()

<button disabled={isPending} onClick={() => startTransition(() => setChat(true))}>
  {isPending ? 'Membuka...' : 'Buka chat'}
</button>
```

### code snipet 5

Melakukan *preload* begitu kursor mengarah ke tombol.

```tsx
const loadReplyBox = () => import('../components/reply-box')
const ReplyBox = dynamic(loadReplyBox)

<button onMouseEnter={loadReplyBox} onFocus={loadReplyBox}>Balas</button>
```

## Security and Privacy

- *Lazy loading* bukan fitur pengaman; file yang ditunda pemuatannya tetap bisa diunduh oleh siapa saja.
- Hindari menyimpan API key atau rahasia apa pun di dalam Client Component.
- Pengecekan hak akses wajib dilakukan di sisi server, bukan cuma dengan menyembunyikan komponen di layar.

## Technical Summary

- Tiap komponen *lazy* bakal menambah satu request jaringan baru, jadi pakai teknik ini hanya untuk kode yang ukurannya besar atau jarang dibuka.
- Kalau Server Component meng-import Client Component secara dinamis, *code splitting* otomatis belum didukung sepenuhnya.
- Untuk *named export*, pastikan mengembalikannya lewat `.then((mod) => mod.Hello)`.
- Kita bisa memanfaatkan *magic comment* seperti `turbopackIgnore` dan `turbopackOptional` guna mengatur cara bundler memproses *dynamic import*.

## Spesifications

| Item | Detail |
| --- | --- |
| Framework | Next.js |
| API utama | `next/dynamic`, `React.lazy()`, `import()` |
| Contoh library | `fuse.js` |
| Diuji dengan | Next.js 16.5.3 dan Playwright |

## Compability

| Teknologi | Dukungan |
| --- | --- |
| App Router dan Pages Router | Perilaku `next/dynamic` sama |
| Client Components | Didukung |
| Server Components | Tidak mendukung `ssr: false` |
| Turbopack | Mendukung `turbopackOptional` |

## Reference

- Vercel. (2026). *How to lazy load Client Components and libraries*.Retrieved December 28,2026,from https://nextjs.org/docs/app/guides/lazy-loading
