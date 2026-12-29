---
date: 2026-12-29T09:00:00+07:00
title: "Preserving UI State"
group: "nextjs"
sorts: 3
terms: "programing"
owner: Ahlaa Umniyyati
description: "Penjelasan mengenai cara Next.js mempertahankan status UI antar navigasi dengan komponen Activity."
---

## General

Dengan Cache Components (`cacheComponents: true`), Next.js tidak melepas halaman saat pengguna berpindah rute, melainkan menyembunyikannya dengan komponen React `<Activity>`. DOM tetap ada dengan `display: none`, sehingga draf formulir, posisi gulir, dan pemutaran video dapat dipertahankan. Next.js mempertahankan hingga 3 rute.

## Attribute

1. **Pelestarian Status:** State React dan DOM dipertahankan secara bawaan.
2. **Reset saat Disembunyikan:** Dilakukan melalui pembersihan `useLayoutEffect` atau callback ref.
3. **Reset berdasarkan Identitas:** Menggunakan `key`, misalnya ID pengguna.
4. **Pembersihan Efek:** Timer dan langganan berhenti saat komponen disembunyikan.
5. **Media:** Video dan audio perlu dijeda secara eksplisit.

## Example

### Code Snippet 1 – Menu Akun pada Aplikasi Perbankan Koperasi

Menu pilihan akun tertutup kembali ketika anggota berpindah halaman.

```tsx
'use client'

import { useLayoutEffect, useState } from 'react'

function SettingsDropdown() {
  const [isOpen, setIsOpen] = useState(false)

  useLayoutEffect(() => {
    return () => setIsOpen(false)
  }, [])

  return (
    <div>
      <button onClick={() => setIsOpen((open) => !open)}>Options</button>
      {isOpen && (
        <ul>
          <li>
            <button>Edit Profile</button>
          </li>
          <li>
            <button>Change Password</button>
          </li>
        </ul>
      )}
    </div>
  )
}
```

### Code Snippet 2 – Popover Pengaturan pada Portal Karyawan

Popover bawaan browser ditutup saat karyawan membuka halaman lain.

```tsx
'use client'

import { useId, useLayoutEffect, useRef } from 'react'

function SettingsPopover() {
  const popoverId = useId()
  const popoverRef = useRef<HTMLDivElement>(null)

  useLayoutEffect(() => {
    const popover = popoverRef.current
    return () => popover?.hidePopover()
  }, [])

  return (
    <>
      <button popoverTarget={popoverId}>Options</button>
      <div id={popoverId} ref={popoverRef} popover="auto">
        <button>Edit Profile</button>
        <button>Change Password</button>
      </div>
    </>
  )
}
```

### Code Snippet 3 – Pencatatan Barang Inventaris Gudang

Setelah barang disimpan, kolom nama dikosongkan agar siap untuk barang berikutnya.

```tsx
'use client'

import { useState } from 'react'
import { useRouter } from 'next/navigation'

export default function NewItemPage() {
  const [name, setName] = useState('')
  const router = useRouter()

  async function handleSubmit(e: React.SubmitEvent<HTMLFormElement>) {
    e.preventDefault()
    const item = await createItem({ name })
    setName('')
    router.push(`/items/${item.id}`)
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <button type="submit">Create</button>
    </form>
  )
}
```

### Code Snippet 4 – Draf Catatan pada Komputer Bersama di Lab

Draf dipisahkan berdasarkan pengguna sehingga mahasiswa berikutnya tidak melihat draf sebelumnya.

```tsx
'use client'

import { useState } from 'react'

function UserScopedForm({ userId }: { userId: string | null }) {
  return <DraftForm key={userId} />
}

function DraftForm() {
  const [draft, setDraft] = useState('')

  return <textarea value={draft} onChange={(e) => setDraft(e.target.value)} />
}
```

### Code Snippet 5 – Video Materi pada Kursus Memasak

Video dijeda saat peserta membuka halaman resep, lalu posisinya tetap tersimpan ketika kembali.

```tsx
'use client'

import { useLayoutEffect, useRef } from 'react'

function VideoPlayer({ src }: { src: string }) {
  const videoRef = useRef<HTMLVideoElement>(null)

  useLayoutEffect(() => {
    const video = videoRef.current
    return () => {
      video?.pause() // Pauses when hidden, preserves playback position
    }
  }, [])

  return <video ref={videoRef} src={src} controls />
}
```

## Security and Privacy

1. State komponen tetap bertahan meskipun status autentikasi berubah. Draf satu pengguna tidak boleh terlihat oleh pengguna lain.
2. Gunakan `window.location.href` saat logout untuk memuat ulang penuh dan menghapus status sisi klien.
3. Gunakan `key` berdasarkan ID pengguna pada formulir pribadi.

## Technical Summary

1. Halaman yang ditinggalkan disembunyikan, bukan dilepas.
2. Tentukan status yang disimpan dan yang direset sesuai cara pengguna memakai UI.
3. Gunakan `useLayoutEffect` untuk menutup menu, dialog, atau menjeda media.
4. Gunakan `useId` agar ID tidak bentrok antar halaman tersembunyi.

## Spesifications

| Komponen                | Fungsi                              |
|-------------------------|-------------------------------------|
| `<Activity>`            | Menyembunyikan UI tanpa melepasnya  |
| `useLayoutEffect`       | Pembersihan saat disembunyikan      |
| `useSearchParams`       | Mengontrol dialog melalui URL       |
| `useRouter().bfcacheId` | Alat migrasi untuk mereset subpohon |
| Batas rute tersimpan    | Hingga 3 rute                       |

## Compability

| Konteks                         | Keterangan                                   |
|---------------------------------|----------------------------------------------|
| Cache Components                | Wajib diaktifkan                             |
| Playwright `getByRole`          | Mengabaikan elemen tersembunyi secara bawaan |
| `getByLabel`, `.locator()`      | Perlu `filter({ visible: true })`            |
| Mode pengembangan (Strict Mode) | Efek dapat dijalankan dan dibersihkan lebih dari sekali |

## Reference

Vercel. (n.d.). *Preserving UI state*. Next.js Documentation. [https://nextjs.org/docs/app/guides/preserving-ui-state](https://nextjs.org/docs/app/guides/preserving-ui-state)
