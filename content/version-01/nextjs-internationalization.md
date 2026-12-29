---
date : "2026-12-28T22:39:00+07:00"
title: "Internationalization di Next.js"
group: nextjs
sorts: 5
terms: "framework"
owner: "Artanti Widiastuti"
description: "Panduan dasar menerapkan banyak bahasa di Next.js lewat pengaturan rute per locale dan file terjemahan"
---

## General

*Internationalization* dipakai agar sebuah website bisa dibuka dalam berbagai bahasa.terbagi dua: mengatur **rute (routing)** untuk tiap bahasa, lalu menyiapkan **teks terjemahannya** (*localization*).

Istilah *locale* sendiri mengacu pada kode bahasa sekaligus format lokal pilihan pengunjung, contohnya `id`, `en-US`, atau `nl-NL`.

Untuk rute, ada dua jalur yang umum dipakai: lewat sub-path (`/fr/products`) atau memisahkan domain (`my-site.fr/products`). bahasa pilihan browser biasanya bisa dibaca dari header `Accept-Language`.

## Attribute

| Atribut | Fungsi |
| --- | --- |
| `app/[lang]` | Folder dinamis tempat menyimpan semua halaman untuk tiap bahasa. |
| `proxy.ts` | Mengarahkan pengunjung ke alamat URL yang pas dengan bahasanya. |
| `Accept-Language` | Header kiriman browser yang memuat preferensi bahasa pengguna. |
| Dictionary | Berkas JSON berisi kumpulan teks terjemahan. |
| `next/root-params` | Cara mengambil nilai `lang` di Server Component tanpa perlu oper-oper props. |
| `generateStaticParams` | Dipakai untuk merender halaman statis pada masing-masing bahasa. |

## Example

### code snipet 1

Redirect otomatis mengikuti bahasa browser di file `proxy.ts`.

```ts
const preferred = request.headers.get('accept-language')?.slice(0, 2) ?? ''
const locale = locales.includes(preferred) ? preferred : 'id'
request.nextUrl.pathname = `/${locale}${pathname}`
return NextResponse.redirect(request.nextUrl)
```

### code snipet 2

Struktur file kamus terjemahan di dalam folder `app/[lang]/dictionaries/`.

```json
// id.json
{ "title": "Selamat datang" }

// en.json
{ "title": "Welcome" }
```

### code snipet 3

Memuat isi terjemahan di `app/[lang]/dictionaries.ts`.

```ts
const locale = await lang() // diambil dari next/root-params
if (locale !== 'id' && locale !== 'en') notFound()
return dictionaries[locale]()
```

### code snipet 4

Generate halaman statis untuk tiap bahasa di `app/[lang]/layout.tsx`.

```tsx
export function generateStaticParams() {
  return [{ lang: 'id' }, { lang: 'en' }]
}
```

### code snipet 5

Komponen tombol pindah bahasa di `app/[lang]/switcher.tsx` (Client Component).

```tsx
const pathname = usePathname()
const to = (l: string) => pathname.replace(/^\/[^/]+/, `/${l}`)

<Link href={to('en')}>English</Link>
```

## Security and Privacy

- Pastikan nilai `lang` selalu dicocokkan dulu dengan daftar bahasa yang memang tersedia sebelum memanggil file.
- Jangan pernah menyimpan informasi rahasia di dalam file terjemahan.
- Karena `Accept-Language` asalnya dari sisi pengguna, anggap saja input itu belum tentu aman atau valid.

## Technical Summary

- Seluruh berkas khusus di dalam `app/` sebaiknya diletakkan di bawah `app/[lang]`.
- Proses baca terjemahan berlangsung di Server Component, jadi ukuran JavaScript di sisi browser tidak ikut membengkak.
- Perlu diingat, getter `next/root-params` tidak bisa dipanggil dari Client Component, Server Action, ataupun Route Handler.
- Pada snippet 1, kode cuma memotong dua huruf awal header. Kalau mau pencocokan bahasa yang lebih presisi, sebaiknya kombinasikan `negotiator` dan `@formatjs/intl-localematcher`.

## Spesifications

| Item | Keterangan |
| --- | --- |
| Framework | Next.js App Router |
| Bahasa contoh | `id` (default) dan `en` |
| Format kamus | JSON |
| Diuji dengan | Next.js 16.5.3 |

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Server Components | Bisa langsung memuat file kamus |
| Client Components | Belum mendukung pemakaian `next/root-params` |
| Static rendering | Bisa berjalan lewat `generateStaticParams` |
| Library i18n | Misalnya `next-intl`, `next-i18next`, atau `lingui` |

## Reference

- Vercel. (2026). *Internationalization*. Retrieved December 29,2026,from https://nextjs.org/docs/app/guides/internationalization
