---
date: 2026-12-28 12:00:00 +0700
title: SPAs
group: Guides
sorts: 6
terms: next.js
owner: Muhammad Hapiz
description: Panduan membangun Single-Page Applications (SPA) dengan navigasi klien, streaming data, dan migrasi bertahap di Next.js App Router.
---

## General

Dokumentasi ini menjelaskan cara membangun aplikasi satu halaman (*Single-Page Applications* atau SPA) di atas Next.js App Router dengan memanfaatkan navigasi sisi klien, pemecahan kode otomatis, dan opsi fitur server. Materi ini ditujukan bagi pengembang yang merancang antarmuka interaktif berbasis peramban maupun tim yang ingin memigrasikan proyek SPA lama (seperti Create React App atau Vite) tanpa menulis ulang seluruh aplikasi.

Topik yang dibahas meliputi definisi SPA ketat, alasan memilih Next.js dibanding satu berkas `index.html`, aliran *promise* dari server ke komponen klien lewat *Context Provider* dan `use()`, pembatasan *render* khusus peramban (`use(browser())` serta `next/dynamic` dengan `ssr: false`), *shallow routing* memakai History API, mutasi data optimistis dengan *Server Actions*, serta opsi ekspor statis (`output: 'export'`).

Tiga gagasan utama membentuk alur kerja materi ini. Pertama, *code-splitting* dan *prefetching* otomatis melalui `next/link` sehingga perpindahan rute terasa instan namun URL tetap dapat dibagikan. Kedua, penghindaran *waterfall* data klien dengan memulai *promise* di *Server Component* lalu mengurainya di komponen klien berbatas `<Suspense>`. Ketiga, adopsi bertahap: aplikasi dapat bermula sebagai situs statis atau SPA ketat lalu menambahkan *Server Components* maupun *Server Actions* seiring pertumbuhan kebutuhan.

Cara terbaik mempelajari materi ini adalah mempraktikkan satu pola per bagian—mulai dari *shallow routing* dengan `pushState`, lalu menguji *promise* lewat konteks dan `<Suspense>`, dan terakhir membandingkan perilaku `use(browser())` dengan `next/dynamic({ ssr: false })` pada komponen yang bergantung pada API peramban.

## Attribute

- **Kategori Panduan:** Arsitektur SPA, Navigasi Klien, dan Migrasi bertahap di Next.js App Router.
- **API Klien & React:** `use()`, `browser()` (React 19.3), `useTransition`, `useActionState`, `useOptimistic`, `window.history.pushState`.
- **API Next.js:** `next/link`, `next/dynamic` (`ssr: false`), serta opsi `output: 'export'`.
- **Pustaka Eksternal yang Disebutkan:** SWR atau TanStack Query untuk *polling*, *focus revalidation*, dan deduplikasi permintaan klien.
- **Pembaruan Terakhir Sumber:** 1 Desember 2026 (berdasarkan dokumentasi resmi Next.js v16.5.3).

## Example

### code snipet 1: Memulai Promise di Root Layout untuk Context Provider

```tsx
// app/layout.tsx
import { UserProvider } from './user-provider'
import { getUser } from './user' // some server-side function

export default function RootLayout({ children }: LayoutProps<'/'>) {
  let userPromise = getUser() // do NOT await
  return (
    <html lang="en">
      <body>
        <UserProvider userPromise="{userPromise}">{children}</UserProvider>
      </body>
    </html>
  )
}
```

### code snipet 2: Editor Khusus Peramban dengan `browser()` dan `localStorage`

```jsx
// app/browser-only-editor.jsx
'use client'

import { use, useState } from 'react'
import { browser } from 'react-dom'

export default function BrowserOnlyEditor() {
  use(browser('The saved draft is stored in localStorage.'))
  const [draft, setDraft] = useState(() => localStorage.getItem('draft') ?? '')

  function handleChange(event) {
    const nextDraft = event.target.value
    setDraft(nextDraft)
    localStorage.setItem('draft', nextDraft)
  }

  return <textarea value={draft} onChange={handleChange} />
}
```

### code snipet 3: Memuat Komponen Klien Tanpa SSR via `next/dynamic`

```tsx
import dynamic from 'next/dynamic'

const ClientOnlyComponent = dynamic(() => import('./component'), {
  ssr: false,
  loading: () => <p>Loading…</p>,
})
```

### code snipet 4: Shallow Routing dengan `window.history.pushState`

```tsx
// app/ui/sort-products.tsx
'use client'

export default function SortProducts() {
  function updateSorting(sortOrder: string) {
    const urlSearchParams = new URLSearchParams(window.location.search)
    urlSearchParams.set('sort', sortOrder)
    window.history.pushState(null, '', `?${urlSearchParams.toString()}`)
  }

  return (
    <>
      <button onClick={() => updateSorting('asc')}>Sort Ascending</button>
      <button onClick={() => updateSorting('desc')}>Sort Descending</button>
    </>
  )
}
```

### code snipet 5: Mutasi Optimistis dengan `useActionState` dan `useOptimistic`

```tsx
// app/todo-list.tsx
'use client'

import { useActionState, useOptimistic, startTransition } from 'react'
import { saveTodos } from './actions'
import { todosReducer, type Todo, type TodoAction } from './todos-reducer'

export function TodoList({ initialTodos }: { initialTodos: Todo[] }) {
  const [todos, dispatch, isPending] = useActionState(saveTodos, initialTodos)
  const [optimisticTodos, addOptimistic] = useOptimistic(todos, todosReducer)

  function runAction(action: TodoAction) {
    startTransition(() => {
      addOptimistic(action)
      dispatch(action)
    })
  }

  return (
    <form
      action={(formData) =>
        runAction({
          type: 'add',
          id: crypto.randomUUID(),
          text: String(formData.get('text')),
        })
      }
    >
      <input name="text" />
      <button>Add</button>
      {isPending && <p>Syncing to server…</p>}
    </form>
  )
}
```

## Security and Privacy

Menempatkan komponen di balik batas peramban berdampak pada visibilitas awal konten dan keamanan data. Pada `use(browser())` di dalam `<Suspense>`, nilai *fallback* menjadi HTML awal sehingga perayap yang tidak mengeksekusi JavaScript tidak melihat isi komponen tersebut; simpan konten yang perlu diindeks di luar batas khusus peramban. Selain itu, data draf di `localStorage` hanya hidup di perangkat pengguna dan tidak otomatis terenkripsi, sedangkan *reducer* maupun *Server Action* yang dipakai untuk mutasi tetap harus memvalidasi otorisasi dan input di sisi server.

## Technical Summary

Next.js menggabungkan *routing* klien dengan *code-splitting* per rute sehingga berkas JavaScript yang dikirim ke peramban lebih terarah dibanding SPA ketat satu berkas. Pemanggilan `window.history.pushState` dan `replaceState` terintegrasi dengan router agar `usePathname` serta `useSearchParams` ikut bereaksi, meski keduanya memengaruhi *prerendering*. Untuk menonaktifkan *prerendering* pada komponen tertentu, `use(browser())` tetap mengimpor modul saat *prerender* (berisiko jika ada akses `window` di tingkat atas modul), sedangkan `next/dynamic` dengan `ssr: false` melewatkan *render* sekaligus impor modul di server. Jika dipilih `output: 'export'`, keluaran masuk ke folder `out` tanpa fitur server Next.js.

## Specifications

| Mekanisme / API | Prerendering / Impor Server | Kegunaan Utama | Catatan Penting |
| :--- | :--- | :--- | :--- |
| `use(browser())` + `<Suspense>` | Modul tetap diimpor; *suspend* saat *prerender* | Komponen klien yang bergantung pada *render* awal peramban | Memerlukan API `browser` pada React 19.3; *fallback* jadi HTML awal. |
| `next/dynamic` (`ssr: false`) | Melewatkan *render* dan impor modul di server | *Lazy load* modul berat atau bergantung `window`/`document` | Sertakan `loading` agar ada *placeholder* sebelum skrip terunduh. |
| `window.history.pushState` | Terintegrasi dengan router klien | *Shallow routing* untuk parameter kueri/URL | Baca `window.location` di *handler* jika tidak butuh memicu *prerender*. |
| `useActionState` + `useOptimistic` | Mutasi lewat *Server Action* + pembaruan instan | Daftar/state interaktif dengan *pending state* | Pakai *reducer* murni yang sama di klien dan server. |
| `output: 'export'` | Menghasilkan HTML per rute di folder `out` | *Static export* bergaya SPA dengan *code-splitting* | Fitur server Next.js tidak didukung pada mode ini. |

## Compability

| Aspek | Keterangan |
| :--- | :--- |
| Versi Dokumentasi Next.js | Tercatat pada dokumentasi App Router terbaru (`v16.5.3`, diperbarui 1 Desember 2026). |
| Versi React | Memanfaatkan `use()` dan API `browser()` yang tercatat pada React 19.3. |
| Migrasi Proyek Lama | Mendukung migrasi bertahap dari Create React App, Vite, maupun Pages Router ke App Router. |
| Mode Ekspor | Dapat berjalan dengan fitur server penuh atau `output: 'export'` (tanpa fitur server Next.js). |
| Bahasa Pemrograman | Didukung pada TypeScript (`.ts`/`.tsx`) dan JavaScript (`.js`/`.jsx`). |

## Reference

Vercel. (2026, December 1). *Guides: Single-Page Applications*. Next.js Documentation. https://nextjs.org/docs/app/guides/single-page-applications
