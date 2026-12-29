---
date: 2026-12-28T09:00:00+07:00
title: "Authentication"
group: "Next.js"
sorts: 2
terms: "programming"
owner: Syaqira Putri Hardianti
description: "How to implement authentication in a Next.js application."
---

## General

Cara mengimplementasikan autentikasi di aplikasi Next.js.

## Attribute

| Atribut | Nilai |
| --- | --- |
| Framework | Next.js (App Router dan Pages Router) |
| Konsep utama | Authentication, Session Management, Authorization |
| Pustaka contoh | Zod, Jose, iron-session |

Tiga konsep dasar:

1. **Authentication**: memastikan pengguna adalah benar orang yang ia klaim.
2. **Session Management**: melacak status login antar-request. Ada dua jenis: *stateless* (data di cookie) dan *database* (data di database, browser hanya menyimpan ID sesi terenkripsi).
3. **Authorization**: menentukan route dan data yang boleh diakses. *Optimistic check* membaca cookie; *secure check* memeriksa database.

Untuk keamanan dan kesederhanaan, dokumentasi menyarankan memakai pustaka autentikasi.

## Example

### code snippet 1

**Validasi form pendaftaran**

```ts filename="app/lib/definitions.ts"
import * as z from 'zod'

export const SignupFormSchema = z.object({
  name: z.string().min(2, { error: 'Nama minimal 2 karakter.' }).trim(),
  email: z.email({ error: 'Masukkan email yang valid.' }).trim(),
  password: z
    .string()
    .min(8, { error: 'Minimal 8 karakter' })
    .regex(/[a-zA-Z]/, { error: 'Harus ada huruf.' })
    .regex(/[0-9]/, { error: 'Harus ada angka.' })
    .regex(/[^a-zA-Z0-9]/, { error: 'Harus ada karakter khusus.' })
    .trim(),
})
```

### code snippet 2

**Enkripsi dan dekripsi sesi**

```ts filename="app/lib/session.ts"
import 'server-only'
import { SignJWT, jwtVerify } from 'jose'
import { SessionPayload } from '@/app/lib/definitions'

const encodedKey = new TextEncoder().encode(process.env.SESSION_SECRET)

export async function encrypt(payload: SessionPayload) {
  return new SignJWT(payload)
    .setProtectedHeader({ alg: 'HS256' })
    .setIssuedAt()
    .setExpirationTime('7d')
    .sign(encodedKey)
}

export async function decrypt(session: string | undefined = '') {
  try {
    const { payload } = await jwtVerify(session, encodedKey, {
      algorithms: ['HS256'],
    })
    return payload
  } catch (error) {
    console.log('Gagal memverifikasi sesi')
  }
}
```

### code snippet 3

**Menyimpan sesi ke cookie**

```ts filename="app/lib/create-session.ts"
import 'server-only'
import { cookies } from 'next/headers'
import { encrypt } from './session'

export async function createSession(userId: string) {
  const expiresAt = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000)
  const session = await encrypt({ userId, expiresAt })
  const cookieStore = await cookies()

  cookieStore.set('session', session, {
    httpOnly: true,
    secure: true,
    expires: expiresAt,
    sameSite: 'lax',
    path: '/',
  })
}
```

### code snippet 4

**Data Access Layer (DAL)**

```ts filename="app/lib/dal.ts"
import 'server-only'
import { cache } from 'react'
import { cookies } from 'next/headers'
import { redirect } from 'next/navigation'
import { decrypt } from '@/app/lib/session'

export const getSession = cache(async () => {
  const cookie = (await cookies()).get('session')?.value
  const session = await decrypt(cookie)
  if (!session?.userId) return null
  return { isAuth: true, userId: session.userId }
})

export const verifySession = cache(async () => {
  const session = await getSession()
  if (!session) redirect('/login')
  return session
})
```

### code snippet 5

**Pemeriksaan optimistik dengan Proxy**

```ts filename="proxy.ts"
import { NextRequest, NextResponse } from 'next/server'
import { decrypt } from '@/app/lib/session'

const protectedRoutes = ['/dashboard']

export default async function proxy(req: NextRequest) {
  const isProtected = protectedRoutes.includes(req.nextUrl.pathname)
  const session = await decrypt(req.cookies.get('session')?.value)

  if (isProtected && !session) {
    return NextResponse.redirect(new URL('/login', req.nextUrl))
  }
  return NextResponse.next()
}

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|.*\\.png$).*)'],
}
```

## Security and Privacy

- Cookie sesi: `HttpOnly`, `Secure`, `SameSite`, `Max-Age`/`Expires`, dan `Path`; diatur di server.
- Isi sesi seminimal mungkin (ID, peran). Jangan simpan data pribadi atau kata sandi.
- Hash kata sandi sebelum disimpan.
- Proxy bukan satu-satunya pertahanan; lakukan pemeriksaan sedekat mungkin dengan sumber data.
- Perlakukan Server Action dan Route Handler seperti API publik (401 bila belum login, 403 bila tidak berhak).
- Gunakan DTO agar hanya data yang diperlukan yang dikembalikan.

## Technical Summary

- Alur: form → Server Action → validasi → buat/cek pengguna → buat sesi → redirect.
- Jangan mengandalkan pemeriksaan di Layout, karena layout tidak dirender ulang saat navigasi.
- Proxy hanya membaca cookie; jangan query database di sana.
- `cache` dari React hanya melakukan deduplikasi dalam satu proses render.

## Specifications

- Kunci rahasia: `openssl rand -base64 32`, disimpan di `SESSION_SECRET`.
- Contoh algoritma: HS256, masa berlaku 7 hari.

## Compatibility

| Kategori | Pilihan |
| --- | --- |
| Pustaka auth | Auth0, Better Auth, Clerk, Descope, Kinde, Logto, NextAuth.js, Ory, Stack Auth, Supabase, Stytch, WorkOS |
| Pustaka sesi | iron-session, Jose |
| Runtime Proxy | Node.js (pastikan pustaka kompatibel) |

## Reference

- Vercel. (n.d.). *How to implement authentication in Next.js*. Next.js. Diakses 27 Desember 2026, dari https://nextjs.org/docs/app/guides/authentication
