---
date: 2026-12-28T09:00:00+07:00
title: "Directives"
group: "Next.js"
sorts: 5
terms: "programing"
owner: "Hairunisa Aulia Daulay"
description: "Penjelasan use client, use server, dan use cache"
---

## General
Directive adalah teks khusus di awal file atau fungsi yang memberi instruksi kepada Next.js/React tentang cara menjalankan kode.

## Attribute
- `'use client'` (React): menandai batas komponen yang berjalan di browser (bisa pakai state dan event).
- `'use server'` (React): fungsi server yang bisa dipanggil dari client.
- `'use cache'` (Next.js): menyimpan hasil fungsi/komponen agar dipakai ulang. Ada varian `remote` dan `private`. Perlu `cacheComponents: true`.

## Example

###  code snipet 1

Counter dengan `use client`:

```jsx
'use client'
import { useState } from 'react'

export default function Counter() {
  const [n, setN] = useState(0)
  return <button onClick={() => setN(n + 1)}>Klik: {n}</button>
}
```

###  code snipet 2

Server Function (`app/actions.js`):

```js
'use server'

export async function simpan(formData) {
  const nama = formData.get('nama')
  if (!nama) return
  console.log('Disimpan di server:', nama)
}
```

###  code snipet 3

Memakai Server Function pada form:

```jsx
import { simpan } from './actions'

export default function Page() {
  return (
    <form action={simpan}>
      <input name="nama" />
      <button>Kirim</button>
    </form>
  )
}
```

###  code snipet 4

Mengaktifkan Cache Components (`next.config.js`):

```js
module.exports = { cacheComponents: true }
```

###  code snipet 5

Menyimpan hasil ke cache:

```js
export async function ambilProduk() {
  'use cache'
  const res = await fetch('https://contoh.com/api/produk')
  return res.json()
}
```

## Security and Privacy

- Server Function bisa dipanggil langsung lewat request, jadi selalu cek login dan validasi input.
- Jangan menaruh rahasia di komponen client.
- Jangan menyimpan data pribadi di cache bersama.

## Technical Summary
Directive diproses saat kompilasi. Data yang melewati batas server-client harus bisa diserialisasi.

## Spesifications

Ditulis sebagai string di baris paling atas file, atau di awal fungsi (`use server`, `use cache`).

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| React | use client, use server |
| Next.js | use cache |
| App Router | Didukung |
| TypeScript | Didukung |

## Reference

- Vercel. (2026, August 20). *Directives*. Next.js. https://nextjs.org/docs/app/api-reference/directives
