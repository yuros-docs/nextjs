Date: 2026-12-24T09:00:00+07:00
Title: Error Handling
Group: Next.js
Sorts: 1
Terms: 
Owner: Ika Rahmawati
Description: Menjelaskan tentang Error Handling


## General
Kesalahan dibagi menjadi dua kategori, yaitu kesalahan yang diharapkan dan pengecualian yang tidak tertangkap. Bagian ini membahas cara menangani kedua jenis kesalahan tersebut pada aplikasi Next.js.

Menangani Kesalahan yang Diharapkan
Kesalahan yang diharapkan merupakan kesalahan yang wajar muncul saat aplikasi berjalan normal, misalnya kesalahan validasi formulir di sisi server atau permintaan yang gagal. Kesalahan jenis ini perlu ditangani secara eksplisit lalu dikembalikan ke klien.

Fungsi Server
Hook useActionState dapat digunakan untuk menangani kesalahan yang diharapkan pada Fungsi Server. Dalam penanganannya, penggunaan blok try/catch serta pelemparan kesalahan sebaiknya dihindari. Sebagai gantinya, kesalahan yang diharapkan dijadikan nilai kembalian. Aksi diteruskan ke hook useActionState, kemudian nilai state yang dikembalikan dipakai untuk menampilkan pesan kesalahan.

Komponen Server
Saat mengambil data di dalam Komponen Server, respons yang diperoleh dapat dipakai untuk menampilkan pesan kesalahan sesuai kondisi atau menjalankan redirect.

Not Found
Fungsi notFound dapat dipanggil di dalam segmen rute, sedangkan file not-found.js berfungsi menampilkan UI 404.

Menangani Pengecualian yang Tidak Tertangkap
Pengecualian yang tidak tertangkap merupakan kesalahan tak terduga yang menandakan ada bug atau masalah yang semestinya tidak terjadi dalam alur normal aplikasi. Kesalahan seperti ini ditangani dengan melemparnya agar ditangkap oleh batas kesalahan (error boundary).

Batas Kesalahan Bersarang
Next.js memanfaatkan error boundary untuk menangani pengecualian yang tidak tertangkap. Error boundary menangkap kesalahan pada komponen anaknya, lalu menampilkan UI cadangan sebagai pengganti pohon komponen yang mengalami crash. Batas kesalahan dibuat dengan menambahkan file error.js di dalam segmen rute dan mengekspor sebuah komponen React.
Kesalahan akan diteruskan ke batas kesalahan induk terdekat. Dengan begitu, penanganan kesalahan dapat dibuat lebih rinci dengan menempatkan file error.tsx pada berbagai tingkatan dalam hierarki rute. Untuk pemulihan kesalahan di tingkat komponen, fungsi catchError dapat dipakai untuk membuat batas kesalahan yang mampu membungkus bagian mana pun dari pohon komponen. Komponen yang dikembalikan selanjutnya dipakai sebagai pembungkus pada tata letak atau halaman mana pun.
Error boundary tidak menangkap kesalahan yang muncul di dalam event handler. Error boundary dirancang untuk menangkap kesalahan selama proses rendering, sehingga UI cadangan dapat ditampilkan dan seluruh aplikasi tidak ikut crash. 
Secara umum, kesalahan pada penanganan event atau kode asinkron tidak ditangani error boundary karena kode tersebut dijalankan setelah proses rendering selesai. Untuk kasus tersebut, kesalahan perlu ditangkap secara manual lalu disimpan menggunakan useState atau useReducer, kemudian UI diperbarui untuk memberi tahu pengguna. Perlu diperhatikan bahwa kesalahan yang tidak ditangani di dalam startTransition dari useTransition akan diteruskan ke batas kesalahan terdekat.

Kesalahan Global
Meskipun jarang diperlukan, kesalahan pada layout utama dapat ditangani menggunakan file global-error.js yang berada di direktori app utama, termasuk ketika aplikasi menerapkan internasionalisasi. UI kesalahan global harus mendefinisikan tag <html> dan <body> sendiri karena UI tersebut menggantikan layout atau template utama saat aktif.


## Example
**code 1 : Expected error di Server Function**
'use server'

import { addQuickBook, type Book } from '@/lib/store'

export interface BookFormState {
  ok: boolean
  message: string
  fieldErrors?: {
    title?: string
    author?: string
  }
}

const CATEGORIES: Book['category'][] = ['Algoritma', 'Web', 'Basis Data']

export async function submitBookAction(
  _previousState: BookFormState,
  formData: FormData,
): Promise<BookFormState> {
  const title = String(formData.get('title') ?? '').trim()
  const author = String(formData.get('author') ?? '').trim()
  const rawCategory = String(formData.get('category') ?? 'Web')
  const category: Book['category'] = CATEGORIES.includes(rawCategory as Book['category'])
    ? (rawCategory as Book['category'])
    : 'Web'

  const fieldErrors: BookFormState['fieldErrors'] = {}

  if (title.length === 0) {
    fieldErrors.title = 'Judul wajib diisi.'
  } else if (title.length < 4) {
    fieldErrors.title = 'Judul minimal 4 karakter.'
  }

  if (author.length === 0) {
    fieldErrors.author = 'Nama penulis wajib diisi.'
  }

  if (fieldErrors.title || fieldErrors.author) {
    const parts = [fieldErrors.title, fieldErrors.author].filter(Boolean)
    return {
      ok: false,
      message: `Formulir belum valid: ${parts.join(' ')}`,
      fieldErrors,
    }
  }

  const book = addQuickBook(title, category)

  return {
    ok: true,
    message: `Buku "${book.title}" lolos validasi dan masuk katalog sementara (id: ${book.id}, kategori: ${book.category}).`,
    fieldErrors: {},
  }
}
src/app/error-handling/components/ValidationForm.tsx
'use client'

import { useActionState } from 'react'
import { submitBookAction, type BookFormState } from '../actions'

const initialState: BookFormState = {
  ok: false,
  message: 'Isi judul dan penulis, lalu kirim untuk melihat hasil validasi.',
}

export default function ValidationForm() {
  const [state, formAction, isPending] = useActionState(submitBookAction, initialState)

  return (
    <form action={formAction} className="space-y-4" noValidate>
      <div>
        <label htmlFor="title" className="block text-sm font-medium text-slate-700">
          Judul buku
        </label>
        <input
          id="title"
          name="title"
          type="text"
          placeholder="Contoh: Pattern Bahasa Indonesia"
          className="mt-1 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm text-slate-900 outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-100"
        />
        {state.fieldErrors?.title ? (
          <p className="mt-1 text-xs font-medium text-rose-700">{state.fieldErrors.title}</p>
        ) : null}
      </div>

      <div>
        <label htmlFor="author" className="block text-sm font-medium text-slate-700">
          Penulis
        </label>
        <input
          id="author"
          name="author"
          type="text"
          placeholder="Contoh: Rani Kusuma"
          className="mt-1 w-full rounded-lg border border-slate-300 px-3 py-2 text-sm text-slate-900 outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-100"
        />
        {state.fieldErrors?.author ? (
          <p className="mt-1 text-xs font-medium text-rose-700">{state.fieldErrors.author}</p>
        ) : null}
      </div>

      <div>
        <label htmlFor="category" className="block text-sm font-medium text-slate-700">
          Kategori
        </label>
        <select
          id="category"
          name="category"
          defaultValue="Web"
          className="mt-1 w-full rounded-lg border border-slate-300 bg-white px-3 py-2 text-sm text-slate-900 outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-100"
        >
          <option value="Web">Web</option>
          <option value="Algoritma">Algoritma</option>
          <option value="Basis Data">Basis Data</option>
        </select>
      </div>

      <div className="flex flex-wrap items-center gap-3">
        <button
          type="submit"
          disabled={isPending}
          className="rounded-lg bg-blue-700 px-4 py-2 text-sm font-semibold text-white transition hover:bg-blue-800 disabled:cursor-not-allowed disabled:bg-slate-400"
        >
          {isPending ? 'Menyimpan...' : 'Tambahkan Buku'}
        </button>
        <span className="text-xs text-slate-500">
          Aturan: judul minimal 4 karakter dan penulis wajib diisi.
        </span>
      </div>

      <p
        aria-live="polite"
        className={
          state.ok
            ? 'rounded-lg border border-emerald-200 bg-emerald-50 px-3 py-2 text-sm text-emerald-800'
            : 'rounded-lg border border-slate-200 bg-slate-50 px-3 py-2 text-sm text-slate-700'
        }
      >
        {state.message}
      </p>
    </form>
  )
}


**code 2 : Expected error di Server Component**
ding-relaxed">{result.reason}</p>
        <p className="mt-2 text-amber-800">
          Data yang sudah ada tetap bisa dibaca. Coba lagi beberapa saat lagi atau kembali ke
          kondisi normal lewat tautan di bawah.
        </p>
      </div>
    )
  }

  return (
    <div
      role="status"
      className="rounded-xl border border-emerald-200 bg-emerald-50 p-4 text-sm text-emerald-900"
    >
      <p className="font-semibold">Sinkronisasi katalog normal (HTTP {result.status})</p>
      <p className="mt-1 leading-relaxed">Terakhir tersinkron: {result.lastSync}.</p>
    </div>
  )
}

function SyncBannerFallback() {
  return (
    <div className="rounded-xl border border-slate-200 bg-slate-50 p-4 text-sm text-slate-500">
      Memeriksa status sinkronisasi...
    </div>
  )
}

**code 3 : notFound**
import Link from 'next/link'

export default function BookNotFound() {
  return (
    <div className="rounded-xl border border-rose-200 bg-white p-6">
      <span className="inline-block rounded-md bg-rose-50 px-2 py-0.5 text-xs font-semibold text-rose-700">
        404
      </span>
      <h1 className="mt-3 text-xl font-bold text-slate-900">Buku tidak ditemukan</h1>
      <p className="mt-2 max-w-xl text-sm leading-relaxed text-slate-600">
        Id yang diminta tidak ada di katalog PerpusMini. Fungsi <code>notFound()</code> menghentikan
        render halaman detail lalu menampilkan berkas <code>not-found.tsx</code> ini. Coba buka{' '}
        <code>/error-handling/buku/bk-1</code> atau <code>bk-2</code>.
      </p>
      <div className="mt-5 flex flex-wrap gap-2 text-sm">
        <Link
          href="/error-handling"
          className="rounded-lg bg-blue-700 px-4 py-2 font-semibold text-white transition hover:bg-blue-800"
        >
          Kembali ke Error Handling
        </Link>
        <Link
          href="/error-handling/buku/bk-1"
          className="rounded-lg border border-slate-300 px-4 py-2 font-medium text-slate-700 transition hover:border-blue-400 hover:text-blue-700"
        >
          Buka buku bk-1
        </Link>
      </div>
    </div>
  )
}

**code 4 : Nested Error Boundary**
'use client'

import Link from 'next/link'

export default function CrashDemoError({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  return (
    <div>
      <h1>Halaman gagal dirender</h1>
      <p>{error.message || 'Pesan error tidak tersedia.'}</p>
      {error.digest && <p>Digest: {error.digest}</p>}

      <button type="button" onClick={() => reset()}>
        Coba Lagi
      </button>
      <Link href="/error-handling/crash-demo">Muat kondisi normal</Link>
    </div>
  )
}

**code 5 : Global Error Boundary**
'use client'

import './globals.css'

// global-error.tsx hanya aktif saat error terjadi di root layout.
// Karena komponen ini menggantikan seluruh layout, ia wajib merender <html> dan <body> sendiri.
export default function GlobalError({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  return (
    <html lang="id">
      <body className="min-h-screen antialiased">
        <main className="mx-auto flex min-h-screen max-w-xl flex-col justify-center px-4 py-12">
          <div className="rounded-2xl border border-rose-200 bg-white p-6">
            <span className="inline-block rounded-md bg-rose-50 px-2 py-0.5 text-xs font-semibold text-rose-700">
              Global Error Boundary
            </span>
            <h1 className="mt-3 text-xl font-bold text-slate-900 sm:text-2xl">
              Aplikasi gagal dimuat dari akar layout
            </h1>
            <p className="mt-2 text-sm leading-relaxed text-slate-600">
              Komponen ini menangkap error yang terjadi di luar jangkauan <code>error.tsx</code> per
              segmen, misalnya saat <code>src/app/layout.tsx</code> sendiri gagal dirender.
            </p>
            <p className="mt-3 rounded-lg border border-slate-200 bg-slate-50 px-3 py-2 font-mono text-xs text-slate-700">
              {error.message || 'Pesan error tidak tersedia.'}
            </p>
            {error.digest ? (
              <p className="mt-2 text-xs text-slate-500">
                Digest: <span className="font-mono">{error.digest}</span>
              </p>
            ) : null}
            <button
              type="button"
              onClick={() => reset()}
              className="mt-5 rounded-lg bg-blue-700 px-4 py-2 text-sm font-semibold text-white transition hover:bg-blue-800"
            >
              Muat Ulang Aplikasi
            </button>
          </div>
        </main>
      </body>
    </html>
  )
}

## Reference
Vercel. (2026, December 4). Error Handling. Next.js. https://nextjs.org/docs/app/getting-started/error-handling



