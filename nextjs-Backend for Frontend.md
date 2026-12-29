---
date: 2026-12-28T09:00:00+07:00
title: "Backend for Frontend"
group: "Next.js"
sorts: 3
terms: "programing"
owner: Syaqira Putri Hardianti
description: "Next.js supports the Backend for Frontend (BFF) pattern: public endpoints that handle HTTP requests and return any type of content, access data sources, and update data."
---

## General

Next.js mendukung pola *Backend for Frontend* (BFF): endpoint publik yang menangani request HTTP dan mengembalikan jenis konten apa pun, mengakses sumber data, dan memperbarui data.

## Attribute

| Atribut | Nilai |
| --- | --- |
| Framework | Next.js |
| Alat utama | Route Handlers, Proxy, `rewrites`; API Routes (Pages Router) |
| Memulai proyek | `npx create-next-app@latest --api` |

Kemampuan ini adalah lapisan API, **bukan pengganti backend penuh**.

## Example

### code snipet 1

**Route Handler dengan penanganan error**

```ts filename="app/api/route.ts"
import { submit } from '@/lib/submit'

export async function POST(request: Request) {
  try {
    await submit(request)
    return new Response(null, { status: 204 })
  } catch (reason) {
    const message =
      reason instanceof Error ? reason.message : 'Unexpected error'
    // Pastikan pesan error tidak membocorkan informasi sensitif
    return new Response(message, { status: 500 })
  }
}
```

### code snipet 2

**Upload file langsung dialirkan ke storage**

```ts filename="app/api/upload/route.ts"
import { auth } from '@/lib/auth'
import { storage } from '@/lib/storage'

export async function POST(request: Request) {
  const session = await auth()
  if (!session?.user) {
    return new Response('Unauthorized', { status: 401 })
  }

  const id = crypto.randomUUID() // nama file dibuat di server
  await storage.upload(id, request.body)
  return Response.json({ id })
}
```

### code snipet 3

**Webhook untuk revalidasi**

```ts filename="app/webhook/route.ts"
import { revalidateTag } from 'next/cache'
import { type NextRequest, NextResponse } from 'next/server'

export async function GET(request: NextRequest) {
  const token = request.nextUrl.searchParams.get('token')
  if (token !== process.env.REVALIDATE_SECRET_TOKEN) {
    return NextResponse.json({ success: false }, { status: 401 })
  }

  const tag = request.nextUrl.searchParams.get('tag')
  if (!tag) {
    return NextResponse.json({ success: false }, { status: 400 })
  }

  revalidateTag(tag, 'max')
  return NextResponse.json({ success: true })
}
```

### code snipet 4

**Proxy untuk melindungi API**

```ts filename="proxy.ts"
import { isAuthenticated } from '@lib/auth'

export const config = {
  matcher: '/api/:function*',
}

export function proxy(request: Request) {
  if (!isAuthenticated(request)) {
    return Response.json(
      { success: false, message: 'authentication failed' },
      { status: 401 }
    )
  }
}
```

### code snipet 5

**Rate limiting**

```ts filename="app/resource/route.ts"
import { NextResponse } from 'next/server'
import { checkRateLimit } from '@/lib/rate-limit'

export async function POST(request: Request) {
  const { rateLimited } = await checkRateLimit(request)
  if (rateLimited) {
    return NextResponse.json({ error: 'Rate limit exceeded' }, { status: 429 })
  }
  return new Response(null, { status: 204 })
}
```

## Security and Privacy

- Route Handler bersifat publik; terapkan autentikasi dan otorisasi, jangan hanya mengandalkan Proxy.
- Validasi tipe dan ukuran payload, sanitasi terhadap XSS, pasang timeout.
- Jangan menyalin semua header masuk ke backend atau ke respons (`Cookie`, `Authorization` bisa ikut).
- Cegah *open redirect*: izinkan hanya tujuan dengan origin yang sama.
- Respons `Cache-Control: public` dapat dilayani CDN tanpa pemeriksaan akses.
- Rotasi kredensial dan API key secara berkala.

## Technical Summary

- Body request hanya bisa dibaca sekali; gunakan `request.clone()` bila perlu lagi.
- Proxy menampung body di memori (batas bawaan 10MB, selebihnya terpotong).
- Body Server Action dibatasi 1MB secara bawaan.
- Di Server Component, ambil data langsung dari sumbernya, bukan lewat Route Handler.
- Hanya boleh ada satu file `proxy` per proyek.

## Spesifications

- Dibangun di atas Web API `Request`/`Response`; diperluas oleh `NextRequest`/`NextResponse`.
- Konten: JSON, XML, gambar, file, teks, Markdown (lewat negosiasi konten).
- `OPTIONS` ditambahkan otomatis bila tidak didefinisikan.

## Compability

| Lingkungan | Catatan |
| --- | --- |
| Server Node.js | Didukung |
| Serverless / lambda | Tidak berbagi data antar-request; ada timeout; WebSocket tidak berfungsi |
| `output: 'export'` | Hanya `GET` dengan `dynamic = 'force-static'` |

## Reference

- Vercel. (n.d.). *How to use Next.js as a backend for your frontend*. Next.js. Diakses 27 Desember 2026, dari https://nextjs.org/docs/app/guides/backend-for-frontend
