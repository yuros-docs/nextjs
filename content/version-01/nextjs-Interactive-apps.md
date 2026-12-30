---
date : "2026-12-28T21:58:00+07:00"
title: "Membangun Aplikasi Interaktif di Next.js"
group: nextjs
sorts: 4
terms: "framework"
owner: "Artanti Widiastuti"
description: "Cara membuat respons aplikasi terasa lebih cepat lewat Server Functions, transition, dan optimistic UI"
---

## General

Ketika sebuah aksi pengguna perlu diproses di server, hasilnya tentu tidak langsung muncul detik itu juga. Sambil menunggu respons balik, ada baiknya aplikasi menampilkan semacam umpan balik supaya pengguna tidak kebingungan melihat data lama atau ragu apakah yang mereka klik benar benar masuk

Pendekatan dasar:

- Alirkan data yang lambat secara bertahap menggunakan `<Suspense>`.
- Perbarui tampilan lebih dulu sebelum server selesai merespons (*optimistic UI*).
- Tampilkan indikator visual selama proses sedang berjalan.
- Simpan data yang sering diakses ke dalam cache agar perpindahan halaman berikutnya terasa cepat.

## Attribute

| Atribut | Fungsi |
| --- | --- |
| `<Suspense>` | Menampilkan UI sementara (*fallback*) selagi data dimuat. |
| `'use server'` | Menandai fungsi sebagai Server Function agar bisa dipanggil langsung dari client. |
| `useOptimistic` | Mengubah nilai sementara di layar selama proses berlangsung. |
| `useTransition` | Menjalankan proses async di latar belakang sekaligus memberi penanda `isPending`. |
| `useActionState` | Mengelola status dan hasil kembalian saat mengirim form. |
| `refresh` | Meminta server untuk merender ulang data dinamis. |
| `'use cache'`, `cacheTag`, `updateTag` | Menyimpan data di cache lalu menyegarkannya kembali setelah ada perubahan. |
| `<Link prefetch={true}>` | Melakukan prefetch pada konten yang bergantung pada URL (dengan Partial Prefetching). |

## Example

### code snippet 1: Streaming daftar dengan Suspense

Judul halaman muncul terlebih dahulu, sementara daftar tugas belakangan.

```tsx
<Suspense fallback={<p>Memuat tugas...</p>}>
  <TaskList searchParams="{searchParams}"/>
</Suspense>
```

### code snippet 2: Toggle status secara optimistis

Teks pada tombol langsung berubah bahkan sebelum server selesai bekerja.

```tsx
const [optimisticDone, setDone] = useOptimistic(done)
const [, startTransition] = useTransition()

const handleClick = () =>
  startTransition(async () => {
    setDone(!optimisticDone)
    await toggleTask(id)
  })
```

### code snippet 3: Filter dengan indikator

```tsx
const router = useRouter()
const [isPending, startTransition] = useTransition()

const filterDone = () =>
  startTransition(() => router.push('/?status=done'))

// {isPending && <span>Memfilter...</span>}
```

### code snippet 4: Form tambah tugas

Fungsi `addTask` akan mengembalikan pesan error jika gagal, atau `null` kalau berhasil.

```tsx
const [error, formAction, isPending] = useActionState(addTask, null)

<form action={formAction}>
  <input name="title" placeholder="Tugas baru" />
  <button disabled={isPending}>{isPending ? 'Menyimpan...' : 'Tambah'}</button>
  {error && <p role="alert">{error}</p>}
</form>
```

### code snippet 5: Hapus dengan status menunggu

```tsx
const [isPending, setPending] = useOptimistic(false)

<form
  action={async () => {
    setPending(true)
    await deleteTask(id)
  }}
>
  <button disabled={isPending}>{isPending ? 'Menghapus...' : 'Hapus'}</button>
</form>
```

## Security and Privacy

Catatan tambahan untuk sisi keamanan:

- Karena Server Function bisa ditembak langsung lewat request, pastikan pengecekan login dan hak akses selalu ada di dalamnya.
- Jangan cuma mengandalkan validasi di sisi form; validasi ulang seluruh input di server.
- Ingat bahwa perubahan optimistis sifatnya sementara. Data asli di server tetap menjadi sumber kebenaran utama.

## Technical Summary

- Panggil setter dari `useOptimistic` di dalam transition atau form action.
- Begitu transition rampung, nilai optimistis otomatis disinkronkan lagi dengan data dari server.
- Gunakan `refresh()` untuk memuat ulang data dinamis, dan pakai `updateTag()` jika ingin membersihkan cache.
- Pembaruan state yang dilakukan setelah `await` wajib dibungkus ulang dengan `startTransition`.

## Spesifications

| Item | Keterangan |
| --- | --- |
| Framework | Next.js App Router |
| Lokasi Server Function | File berlabel `'use server'`, contohnya `app/actions.ts` |
| Komponen interaktif | Client Component (`'use client'`) |
| Diuji dengan | Next.js 16.5.3 dan Playwright |

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Cache Components | Hadir di Next.js 16, khusus dipakai bila butuh fitur caching |
| Partial Prefetching | Tersedia di Next.js 16.3 ke atas |
| Server dan Client Components | Digunakan beriringan |

## Reference

- Vercel. (2026). *Building interactive apps*. Retrieved December 28,2026,from https://nextjs.org/docs/app/guides/interactive-apps
