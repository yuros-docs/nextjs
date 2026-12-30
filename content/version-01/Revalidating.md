---
date: 2026-12-29T09:00:00+07:00
title: "Revalidating"
group: "Next.js"
sorts: 9
terms: "framework"
owner: Ika Rahmawati
description: "Berisi penjelasan tentang Revalidating"
---

## General
Revalidasi adalah proses untuk memperbarui data yang sudah tersimpan di cache. Lewat proses ini, respons tetap bisa disajikan dengan cepat dari cache, tapi isinya tetap terjaga supaya tidak usang. Ada dua strategi revalidasi, yaitu:
1. Revalidasi berbasis waktu: data di cache diperbarui otomatis setelah jangka waktu tertentu dengan cacheLife
2. Revalidasi sesuai permintaan: data di cache dibatalkan secara manual setelah ada mutasi dengan revalidateTag, updateTag, atau revalidatePath

cacheLife
**default**
stale: 5 menit
revalidate: 15 menit
expire: tidak pernah
**seconds**
stale: 30 detik
revalidate: 1 detik
expire: 60 detik
**minutes**
stale: 5 menit
revalidate: 1 menit
expire: 1 jam
**hours**
stale: 5 menit
revalidate: 1 jam
expire: 1 hari
**days**
stale: 5 menit
revalidate: 1 hari
expire: 1 minggu
**weeks**
stale: 5 menit
revalidate: 1 minggu
expire: 30 hari
**max**
stale: 5 menit
revalidate: 30 hari
expire: 1 tahun

cacheTag
cacheTag dipakai untuk memberi tag pada data di cache, supaya nanti bisa dibatalkan sesuai kebutuhan. Fungsi ini juga dipasang di dalam scope use cache. Setelah data diberi tag, cache-nya bisa dibatalkan lewat revalidateTag atau updateTag.

revalidateTag
Kalau revalidateTag dipakai dengan profil 'max' (profil yang direkomendasikan), entri cache dengan tag tersebut akan ditandai usang dengan pola "stale-while-revalidate". Artinya, konten lama tetap langsung tampil, sementara konten baru dimuat di latar belakang. Cara ini cocok untuk konten yang masih aman kalau pembaruannya sedikit terlambat, misalnya postingan blog atau katalog produk. Tag yang sama juga bisa dipakai di beberapa fungsi, jadi semuanya bisa direvalidasi sekaligus. revalidateTag bisa dipanggil di Server Action maupun Route Handler.

updateTag
updateTag langsung menghapus masa berlaku data di cache untuk skenario read-your-own-writes, sehingga pengguna bisa langsung melihat perubahan yang dibuatnya, bukan konten lama. Beda dengan revalidateTag, fungsi ini hanya bisa dipakai di Server Action.
Penggunaan updateTag dan revalidateTag(tag, 'max')

updateTag
Di mana: hanya Server Action
Perilaku: cache langsung kedaluwarsa
Kasus penggunaan: fitur read-your-own-writes (pengguna melihat perubahan yang dibuatnya).

revalidateTag(tag, 'max')
Di mana: Server Action dan Route Handler
Perilaku: stale-while-revalidate
Kasus penggunaan: penyegaran di latar belakang (sedikit penundaan tidak masalah).

revalidatePath
revalidatePath dipakai untuk membatalkan seluruh data cache pada jalur rute tertentu. Fungsi ini berguna kalau sebuah rute perlu direvalidasi, tapi tag yang terkait dengannya tidak diketahui.

Data yang Sebaiknya Disimpan di Cache
Data yang layak masuk cache adalah data yang tidak bergantung pada kondisi saat runtime dan aman kalau beberapa waktu disajikan langsung dari cache. Pengaturan ini bisa dilakukan lewat use cache yang dipasang bersama cacheLife.
Khusus konten yang tidak butuh revalidasi berbasis waktu, misalnya data dari CMS, pakai saja cacheTag dengan cacheLife berdurasi panjang, yaitu max, supaya datanya ikut tersimpan di static shell. Lalu sumber kontennya diatur agar memicu webhook atau notifikasi lain yang memanggil revalidateTag setiap kali konten berubah. Dengan cara ini, konten yang memang tidak berubah tidak perlu direvalidasi berulang kali mengikuti waktu.

## Attribute
Tidak ada pembahasan khusus pada materi ini.

## Example
### code snipet 1
**code 1 : Profil Kustom cacheLife({ stale, revalidate, expire })**
```ts
// src/lib/cached-queries.ts
export const CUSTOM_CACHE_PROFILE = {
  stale: 60,
  revalidate: 120,
  expire: 3600,
} as const

export async function getCachedCustomCatalog(): Promise<CachedBooksResult> {
  'use cache'
  cacheLife(CUSTOM_CACHE_PROFILE)
  cacheTag('katalog-kustom')

  const books = listBooks()
  return {
    books,
    total: books.length,
    cachedAt: new Date().toISOString(),
  }
}
```

### code snipet 2
**code 2 : Penandaan Data dengan cacheTag('katalog-buku')**
```ts
// src/lib/cached-queries.ts
export async function getTaggedBooks(): Promise<TaggedBooksResult> {
  'use cache'
  cacheLife('minutes')
  cacheTag('katalog-buku')

  const meta = getCatalogMeta()
  return {
    books: listBooks(),
    version: meta.version,
    announcement: meta.announcement,
    cachedAt: new Date().toISOString(),
  }
}
```

```tsx
const tagged = await getTaggedBooks()
```

### code snipet 3
**code 3 : updateTag('catatan-cepat')**
```ts
export async function getTaggedNotes(): Promise<TaggedNotesResult> {
  'use cache'
  cacheLife('minutes')
  cacheTag('catatan-cepat')

  return {
    notes: listNotes(),
    cachedAt: new Date().toISOString(),
  }
}
```

```ts
export async function addNoteWithUpdateTagAction(formData: FormData): Promise<void> {
  const judul = String(formData.get('title') ?? '').trim()
  const mataKuliah = String(formData.get('course') ?? '').trim()

  if (!judul) return

  addNote(judul, mataKuliah || 'Umum')
  updateTag('catatan-cepat')
}
```

### code snipet 4
**code 4 : revalidatePath('/revalidating')**
```ts
export async function revalidateRevalidatingPathAction(): Promise<void> {
  revalidatePath('/revalidating')
}
```

```tsx
<form action={revalidateRevalidatingPathAction}>
  <TombolAksi
    variant="secondary"
    label="revalidatePath('/revalidating')"
    labelSibuk="Menyegarkan rute..."
  />
</form>
```

### code snipet 5
**code 5 : revalidatePath (Kinokuniya)**
```ts
// src/app/shop/actions.ts
export async function revalidateCatalogPathAction(): Promise<void> {
  revalidatePath('/shop')
}
```

```tsx
<form action={revalidateCatalogPathAction}>
  <TombolAksi
    variant="secondary"
    label="Segarkan Katalog Buku"
    labelSibuk="Menyegarkan katalog..."
  />
</form>
```

## Security and Privacy
Halaman referensi ini tidak membahas keamanan dan privasi secara khusus.

## Technical Summary
Berbasis waktu: cacheLife di dalam scope use cache.
Sesuai permintaan: revalidateTag, updateTag, atau revalidatePath.
Penandaan data: cacheTag.
Revalidasi berbasis tag lebih dianjurkan daripada berbasis jalur bila memungkinkan.

## Spesifications
Tidak ada pembahasan khusus pada materi ini.

## Compability
Tidak ada pembahasan khusus pada materi ini.

## Reference
Vercel. (2026, December 4). _Revalidating_. Next.js. https://nextjs.org/docs/app/getting-started/revalidating
