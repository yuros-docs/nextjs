---
date: 2026-12-28T13:16:00+07:00
title: Forms
group: Next.js
sorts: 42
terms: programming
owner: Rafli Fajri Susanto - 1251170116
description: Dokumentasi mengenai pembuatan formulir menggunakan Server Actions pada Next.js yang membahas cara kerja formulir, penerusan argumen tambahan, validasi formulir, penanganan pesan kesalahan, status menunggu, pembaruan optimistis, elemen formulir bersarang, serta pengiriman formulir secara terprogram.
---

# **General**

## **Forms – Membuat Formulir dengan Server Actions di Next.js**

React Server Actions merupakan Server Functions yang dijalankan di sisi server. Fungsi ini dapat dipanggil melalui Server Components maupun Client Components untuk menangani pengiriman formulir (*form submissions*).

Next.js memungkinkan penggunaan Server Actions melalui atribut `action` pada elemen HTML `<form>`. Dengan pendekatan ini, data formulir dapat dikirim dan diproses langsung di server tanpa harus membuat API endpoint secara terpisah.

**Peringatan:**

Selalu lakukan pemeriksaan autentikasi dan otorisasi di dalam setiap Server Action, meskipun formulir hanya ditampilkan pada halaman yang sudah memerlukan autentikasi. Informasi lebih lanjut dapat dilihat pada panduan Data Security.

## **1. Cara Kerja (How It Works)**

React mengembangkan elemen HTML `<form>` agar Server Actions dapat dijalankan menggunakan atribut `action`.

Ketika digunakan di dalam formulir, fungsi tersebut secara otomatis menerima objek `FormData`. Selanjutnya, data dapat diambil menggunakan metode bawaan `FormData` dari JavaScript.

Untuk menangani pengiriman formulir, Server Action dapat didefinisikan langsung di dalam komponen atau dipisahkan ke dalam file khusus menggunakan direktif `'use server'`.

**Contoh penggunaan:**

```typescript
import { auth } from '@/lib/auth'

export default function Page() {
  async function createInvoice(formData: FormData) {
    'use server'

    const session = await auth()
    if (!session?.user) {
      throw new Error('Unauthorized')
    }

    const rawFormData = {
      customerId: formData.get('customerId'),
      amount: formData.get('amount'),
      status: formData.get('status'),
    }
    // mutate data
    // revalidate the cache
  }

  return <form action={createInvoice}>...</form>
}
```

Ketika formulir dikirim, fungsi `createInvoice` akan dijalankan di server dan menerima data yang dikirimkan melalui formulir.

**Hal yang perlu diketahui:**

Ketika bekerja dengan formulir yang memiliki banyak kolom, gunakan metode JavaScript `Object.fromEntries()` untuk mengubah data formulir menjadi objek.

```typescript
const rawFormData = Object.fromEntries(formData)
```

Namun, objek yang dihasilkan juga akan berisi properti tambahan yang memiliki awalan `$ACTION_`.

## **2. Meneruskan Argumen Tambahan (Passing Additional Arguments)**

Selain menggunakan kolom formulir, pengembang dapat meneruskan argumen tambahan ke Server Function menggunakan metode JavaScript `bind`.

Sebagai contoh, untuk meneruskan argumen `userId` ke Server Function `updateUser`, gunakan metode `bind` pada fungsi tersebut.

**Contoh penggunaan pada Client Component:**

```typescript
'use client'

import { updateUser } from './actions'

export function UserProfile({ userId }: { userId: string }) {
  const updateUserWithId = updateUser.bind(null, userId)

  return (
    <form action={updateUserWithId}>
      <input type="text" name="name" />
      <button type="submit">Update User Name</button>
    </form>
  )
}
```

Selanjutnya, Server Function akan menerima `userId` sebagai argumen tambahan sebelum objek `FormData`.

**Contoh Server Function:**

```typescript
'use server'

export async function updateUser(userId: string, formData: FormData) {}
```

**Hal yang perlu diketahui:**

- Alternatif lainnya adalah meneruskan argumen melalui kolom input tersembunyi (*hidden input fields*) di dalam formulir. Contohnya, `<input type="hidden" name="userId" value={userId} />`. Namun, nilai tersebut akan menjadi bagian dari HTML yang ditampilkan dan tidak dienkripsi.
- Metode `bind` dapat digunakan pada Server Components maupun Client Components dan tetap mendukung *progressive enhancement*.

## **3. Validasi Formulir (Form Validation)**

Formulir dapat divalidasi di sisi klien maupun sisi server.

- **Validasi sisi klien:** Untuk validasi dasar, pengembang dapat menggunakan atribut HTML seperti `required` dan `type="email"`.
- **Validasi sisi server:** Pengembang dapat menggunakan pustaka validasi skema seperti Zod atau Valibot untuk memvalidasi kolom formulir.

Sebagai contoh, berikut penggunaan Zod untuk melakukan validasi data email.

**Contoh penggunaan pada Server Action:**

```typescript
'use server'

import { z } from 'zod'

const schema = z.object({
  email: z.string({
    invalid_type_error: 'Invalid Email',
  }),
})

export default async function createUser(formData: FormData) {
  const validatedFields = schema.safeParse({
    email: formData.get('email'),
  })

  // Return early if the form data is invalid
  if (!validatedFields.success) {
    return {
      errors: validatedFields.error.flatten().fieldErrors,
    }
  }

  // Mutate data
}
```

Pada contoh tersebut, data email diperiksa menggunakan skema yang telah ditentukan. Jika data tidak sesuai dengan ketentuan, fungsi akan mengembalikan pesan kesalahan dan menghentikan proses sebelum perubahan data dilakukan.

## **4. Pesan Kesalahan Validasi (Validation Errors)**

Untuk menampilkan pesan kesalahan atau hasil validasi, komponen yang mendefinisikan `<form>` perlu diubah menjadi Client Component dan menggunakan React `useActionState`.

Ketika menggunakan `useActionState`, susunan parameter Server Function akan berubah. Fungsi tersebut akan menerima parameter baru berupa `prevState` atau `initialState` sebagai argumen pertama.

**Contoh Server Action:**

```typescript
'use server'

import { z } from 'zod'

export async function createUser(initialState: any, formData: FormData) {
  const validatedFields = schema.safeParse({
    email: formData.get('email'),
  })
  // ...
}
```

Selanjutnya, pesan kesalahan dapat ditampilkan secara kondisional berdasarkan objek `state`.

**Contoh penggunaan pada Client Component:**

```typescript
'use client'

import { useActionState } from 'react'
import { createUser } from '@/app/actions'

const initialState = {
  message: '',
}

export function Signup() {
  const [state, formAction, pending] = useActionState(createUser, initialState)

  return (
    <form action={formAction}>
      <label htmlFor="email">Email</label>
      <input type="text" id="email" name="email" required />
      {/* ... */}
      <p aria-live="polite">{state?.message}</p>
      <button disabled={pending}>Sign up</button>
    </form>
  )
}
```

React akan mengatur ulang kolom formulir yang tidak dikendalikan (*uncontrolled fields*) setelah action selesai dijalankan.

Jika ingin mempertahankan nilai yang telah dimasukkan, kembalikan nilai tersebut melalui `state`, kemudian teruskan ke setiap kolom menggunakan `defaultValue`.

Informasi lebih lanjut mengenai hal ini dapat ditemukan pada dokumentasi React tentang `useActionState` dan elemen `form`.

## **5. Status Menunggu (Pending States)**

Hook `useActionState` menyediakan nilai boolean `pending` yang dapat digunakan untuk menampilkan indikator pemuatan (*loading indicator*) atau menonaktifkan tombol submit selama action sedang dijalankan.

**Contoh penggunaan:**

```typescript
'use client'

import { useActionState } from 'react'
import { createUser } from '@/app/actions'

export function Signup() {
  const [state, formAction, pending] = useActionState(createUser, initialState)

  return (
    <form action={formAction}>
      {/* Other form elements */}
      <button disabled={pending}>Sign up</button>
    </form>
  )
}
```

Sebagai alternatif, pengembang dapat menggunakan hook `useFormStatus` untuk menampilkan indikator pemuatan selama action masih dalam status menunggu.

Ketika menggunakan hook ini, pengembang perlu membuat komponen terpisah untuk menampilkan indikator pemuatan.

Sebagai contoh, untuk menonaktifkan tombol ketika proses pengiriman formulir masih berlangsung:

**Contoh komponen tombol:**

```typescript
'use client'

import { useFormStatus } from 'react-dom'

export function SubmitButton() {
  const { pending } = useFormStatus()

  return (
    <button disabled={pending} type="submit">
      Sign Up
    </button>
  )
}
```

Selanjutnya, komponen tersebut dapat ditempatkan di dalam formulir.

**Contoh penggunaan pada formulir:**

```typescript
import { SubmitButton } from './button'
import { createUser } from '@/app/actions'

export function Signup() {
  return (
    <form action={createUser}>
      {/* Other form elements */}
      <SubmitButton />
    </form>
  )
}
```

**Hal yang perlu diketahui:**

Pada React 19, `useFormStatus` menyediakan beberapa properti tambahan dalam objek yang dikembalikan, seperti `data`, `method`, dan `action`. Jika tidak menggunakan React 19, hanya properti `pending` yang tersedia.

Selain itu, ketika konfigurasi eksperimental `useOffline` diaktifkan, Server Action yang terputus akibat gangguan koneksi akan tetap berada dalam status menunggu dan dilanjutkan kembali ketika jaringan tersedia. Dengan demikian, pengguna tidak kehilangan data formulir yang telah dikirimkan.

## **6. Pembaruan Optimistis (Optimistic Updates)**

Pengembang dapat menggunakan hook React `useOptimistic` untuk memperbarui tampilan antarmuka secara optimistis sebelum Server Function selesai dijalankan. Dengan demikian, pengguna tidak perlu menunggu respons dari server untuk melihat perubahan pada antarmuka.

**Contoh penggunaan:**

```typescript
'use client'

import { useOptimistic } from 'react'
import { send } from './actions'

type Message = {
  message: string
}

export function Thread({ messages }: { messages: Message[] }) {
  const [optimisticMessages, addOptimisticMessage] = useOptimistic<
    Message[],
    string
  >(messages, (state, newMessage) => [...state, { message: newMessage }])

  const formAction = async (formData: FormData) => {
    const message = formData.get('message') as string
    addOptimisticMessage(message)
    await send(message)
  }

  return (
    <div>
      {optimisticMessages.map((m, i) => (
        <div key={i}>{m.message}</div>
      ))}
      <form action={formAction}>
        <input type="text" name="message" />
        <button type="submit">Send</button>
      </form>
    </div>
  )
}
```

Pada contoh tersebut, pesan baru langsung ditampilkan pada antarmuka setelah pengguna mengirimkannya. Sementara itu, proses pengiriman pesan ke server tetap berjalan hingga selesai.

## **7. Elemen Formulir Bersarang (Nested Form Elements)**

Server Actions dapat dipanggil melalui elemen yang berada di dalam `<form>`, seperti:

- `<button>`
- `<input type="submit">`
- `<input type="image">`

Elemen-elemen tersebut menerima properti `formAction` atau event handlers.

Fitur ini berguna ketika pengembang ingin menjalankan beberapa Server Actions dalam satu formulir.

Sebagai contoh, pengembang dapat menyediakan tombol khusus untuk menyimpan draf tulisan (*save draft*) selain tombol untuk menerbitkannya (*publish*).

Informasi lebih lanjut dapat ditemukan pada dokumentasi React mengenai elemen `form`.

## **8. Pengiriman Formulir Secara Terprogram (Programmatic Form Submission)**

Pengembang dapat memicu pengiriman formulir secara terprogram menggunakan metode `requestSubmit()`.

Sebagai contoh, ketika pengguna mengirimkan formulir menggunakan pintasan keyboard `⌘ + Enter`, pengembang dapat mendengarkan event `onKeyDown` untuk menjalankan pengiriman formulir tersebut.

**Contoh penggunaan:**

```typescript
'use client'

export function Entry() {
  const handleKeyDown = (e: React.KeyboardEvent<HTMLTextAreaElement>) => {
    if (
      (e.ctrlKey || e.metaKey) &&
      (e.key === 'Enter' || e.key === 'NumpadEnter')
    ) {
      e.preventDefault()
      e.currentTarget.form?.requestSubmit()
    }
  }

  return (
    <div>
      <textarea name="entry" rows={20} required onKeyDown={handleKeyDown} />
    </div>
  )
}
```

Kode tersebut akan memicu pengiriman formulir terdekat yang menjadi induk (*nearest form ancestor*) dari elemen tersebut. Selanjutnya, proses tersebut akan menjalankan Server Function yang telah ditentukan pada formulir.

## **Attribute**

- `<form>`: Elemen HTML yang digunakan untuk membuat formulir dan menerima pengiriman data.
- `action`: Atribut yang menghubungkan formulir dengan Server Action.
- `formAction`: Properti yang digunakan pada elemen di dalam formulir untuk menjalankan Server Action tertentu.
- `FormData`: Objek yang menampung data dari kolom-kolom formulir.
- `Object.fromEntries()`: Metode JavaScript untuk mengubah data formulir menjadi objek.
- `'use server'`: Direktif untuk mendefinisikan fungsi yang dijalankan di server.
- `'use client'`: Direktif untuk menentukan komponen yang dijalankan di sisi klien.
- `bind()`: Metode JavaScript untuk meneruskan argumen tambahan ke Server Function.
- `required`: Atribut HTML untuk menentukan bahwa kolom formulir wajib diisi.
- `type="email"`: Atribut HTML untuk melakukan validasi dasar terhadap format alamat email.
- `useActionState`: Hook React untuk mengelola status dan hasil dari Server Action, termasuk pesan validasi.
- `useFormStatus`: Hook React untuk memperoleh informasi status pengiriman formulir, termasuk status menunggu.
- `useOptimistic`: Hook React untuk memperbarui tampilan antarmuka sebelum Server Function selesai dijalankan.
- `requestSubmit()`: Metode untuk memicu pengiriman formulir secara terprogram.
- `pending`: Nilai boolean yang menunjukkan apakah Server Action sedang dijalankan.
- `state`: Objek yang digunakan untuk menyimpan status atau hasil dari Server Action.
- `initialState`**&#x20;/&#x20;**`prevState`: Parameter yang berisi status sebelumnya atau status awal ketika menggunakan `useActionState`.
- `defaultValue`: Properti untuk mengatur nilai awal kolom formulir, termasuk mempertahankan nilai yang telah dikirimkan.
- `useOffline`: Konfigurasi eksperimental yang memungkinkan pengiriman Server Action dilanjutkan ketika koneksi jaringan kembali tersedia.
- **Zod**: Pustaka validasi skema yang dapat digunakan untuk memeriksa data formulir.
- **Valibot**: Pustaka validasi skema alternatif untuk memvalidasi data formulir.
- `progressive enhancement`: Pendekatan yang memungkinkan formulir tetap mendukung proses pengiriman secara bertahap, termasuk ketika JavaScript belum tersedia.

## **Example**

### **Code Snippet 1 – Mengirim Data Formulir Menggunakan Server Actions**

Contoh ini menggunakan kode dari dokumentasi untuk membuat fungsi `createInvoice` yang menerima data formulir melalui `FormData`. Fungsi tersebut juga melakukan pemeriksaan autentikasi sebelum memproses data.

**File:&#x20;**`app/invoices/page.tsx`

```typescript
import { auth } from '@/lib/auth'

export default function Page() {
  async function createInvoice(formData: FormData) {
    'use server'

    const session = await auth()
    if (!session?.user) {
      throw new Error('Unauthorized')
    }

    const rawFormData = {
      customerId: formData.get('customerId'),
      amount: formData.get('amount'),
      status: formData.get('status'),
    }
    // mutate data
    // revalidate the cache
  }

  return <form action={createInvoice}>...</form>
}
```

### **Code Snippet 2 – Meneruskan ID Pengguna ke Server Function**

Contoh ini merupakan penyesuaian dari kode `UserProfile` pada dokumentasi. Argumen `userId` digunakan untuk menentukan pengguna yang datanya akan diperbarui melalui Server Function `updateUser`.

**File:&#x20;**`app/client-component.tsx`

```typescript
'use client'

import { updateUser } from './actions'

export function UserProfile({ userId }: { userId: string }) {
  const updateUserWithId = updateUser.bind(null, userId)

  return (
    <form action={updateUserWithId}>
      <input type="text" name="name" />
      <button type="submit">Update User Name</button>
    </form>
  )
}
```

**File:&#x20;**`app/actions.ts`

```typescript
'use server'

export async function updateUser(userId: string, formData: FormData) {}
```

### **Code Snippet 3 – Memvalidasi Data Email Menggunakan Zod**

Contoh ini menyesuaikan kode validasi formulir dari dokumentasi dengan mempertahankan penggunaan Zod. Data email diperiksa berdasarkan skema yang telah ditentukan sebelum proses perubahan data dilakukan.

**File:&#x20;**`app/actions.ts`

```typescript
'use server'

import { z } from 'zod'

const schema = z.object({
  email: z.string({
    invalid_type_error: 'Invalid Email',
  }),
})

export default async function createUser(formData: FormData) {
  const validatedFields = schema.safeParse({
    email: formData.get('email'),
  })

  if (!validatedFields.success) {
    return {
      errors: validatedFields.error.flatten().fieldErrors,
    }
  }

  // Mutate data
}
```

### **Code Snippet 4 – Menampilkan Status Pengiriman Formulir**

Contoh ini menyesuaikan penggunaan `useActionState` pada dokumentasi. Nilai `pending` digunakan untuk menonaktifkan tombol selama Server Action sedang dijalankan.

**File:&#x20;**`app/ui/signup.tsx`

```typescript
'use client'

import { useActionState } from 'react'
import { createUser } from '@/app/actions'

export function Signup() {
  const [state, formAction, pending] = useActionState(
    createUser,
    initialState
  )

  return (
    <form action={formAction}>
      {/* Other form elements */}
      <button disabled={pending}>Create Account</button>
    </form>
  )
}
```

### **Code Snippet 5 – Memperbarui Tampilan Secara Optimistis**

Contoh ini menyesuaikan penggunaan `useOptimistic` pada dokumentasi. Pesan yang dikirimkan akan langsung ditampilkan pada antarmuka sebelum proses pengiriman ke server selesai.

**File:&#x20;**`app/page.tsx`

```typescript
'use client'

import { useOptimistic } from 'react'
import { send } from './actions'

type Message = {
  message: string
}

export function Thread({ messages }: { messages: Message[] }) {
  const [optimisticMessages, addOptimisticMessage] = useOptimistic<
    Message[],
    string
  >(messages, (state, newMessage) => [...state, { message: newMessage }])

  const formAction = async (formData: FormData) => {
    const message = formData.get('message') as string
    addOptimisticMessage(message)
    await send(message)
  }

  return (
    <div>
      {optimisticMessages.map((m, i) => (
        <div key={i}>{m.message}</div>
      ))}
      <form action={formAction}>
        <input type="text" name="message" />
        <button type="submit">Send Message</button>
      </form>
    </div>
  )
}
```

## **Security and Privacy**

Dokumentasi menekankan beberapa ketentuan keamanan dalam penggunaan formulir dan Server Actions:

- **Autentikasi dan otorisasi:** Setiap Server Action harus melakukan pemeriksaan autentikasi dan otorisasi, meskipun formulir hanya ditampilkan pada halaman yang memerlukan autentikasi.
- **Hidden Input Fields:** Nilai yang diteruskan melalui kolom input tersembunyi tetap menjadi bagian dari HTML yang ditampilkan dan tidak dienkripsi.
- **Validasi data:** Data formulir perlu divalidasi, baik menggunakan atribut HTML pada sisi klien maupun pustaka validasi skema pada sisi server.
- **Pemeriksaan sebelum perubahan data:** Server Action perlu memastikan data memenuhi ketentuan validasi sebelum menjalankan proses perubahan data.

Dokumentasi juga mengarahkan pengembang untuk mempelajari panduan [Data Security](https://nextjs.org/docs/app/guides/data-security?utm_source=chatgpt.com) untuk memahami keamanan Server Actions lebih lanjut.

## **Technical Summary**

- Next.js mendukung penggunaan React Server Actions untuk menangani pengiriman formulir.
- Server Actions dapat dihubungkan dengan elemen HTML `<form>` melalui atribut `action`.
- Data formulir diterima dalam bentuk objek `FormData`.
- Argumen tambahan dapat diteruskan menggunakan metode `bind()`.
- Validasi formulir dapat dilakukan menggunakan atribut HTML, Zod, maupun Valibot.
- `useActionState` digunakan untuk mengelola status dan menampilkan pesan validasi.
- `useFormStatus` digunakan untuk mengetahui status pengiriman formulir.
- `useOptimistic` memungkinkan pembaruan antarmuka sebelum Server Function selesai dijalankan.
- Elemen formulir bersarang dapat menjalankan beberapa Server Actions melalui properti `formAction` atau event handlers.
- `requestSubmit()` memungkinkan pengiriman formulir dilakukan secara terprogram.
- React mendukung pengaturan ulang kolom formulir yang tidak dikendalikan setelah action selesai dijalankan.

## **Specifications**

- **Framework:** Next.js.
- **Router:** App Router.
- **Bahasa pemrograman:** JavaScript dan TypeScript.
- **Library utama:** React.
- **Server Function:** React Server Actions.
- **Data formulir:** Web API `FormData`.
- **Validasi:** Zod dan Valibot.
- **Hook React:** `useActionState`, `useFormStatus`, dan `useOptimistic`.
- **Direktif:** `'use server'` dan `'use client'`.
- **Konfigurasi tambahan:** `useOffline` (eksperimental).
- **Elemen HTML:** `<form>`, `<button>`, `<input>`, dan `<textarea>`.
- **Metode JavaScript:** `bind()`, `Object.fromEntries()`, dan `requestSubmit()`.

## **Compatibility**

### **React dan Next.js**

- Server Actions dapat dipanggil melalui Server Components maupun Client Components.
- Penggunaan `useActionState` memungkinkan pengelolaan status dan pesan validasi pada Client Components.
- `useFormStatus` dapat digunakan untuk memperoleh status pengiriman formulir.
- Pada React 19, `useFormStatus` menyediakan properti tambahan berupa `data`, `method`, dan `action`. Pada versi React yang tidak menggunakan React 19, hanya properti `pending` yang tersedia.
- `useOptimistic` digunakan untuk melakukan pembaruan antarmuka sebelum Server Function selesai dijalankan.

### **Kompatibilitas Library Validasi**

- **Zod:** Dapat digunakan untuk melakukan validasi data formulir pada sisi server.
- **Valibot:** Dapat digunakan sebagai alternatif pustaka validasi skema.

### **Kompatibilitas HTML dan JavaScript**

- Elemen HTML `<form>` mendukung penggunaan Server Actions melalui atribut `action`.
- Elemen `<button>`, `<input type="submit">`, dan `<input type="image">` dapat menjalankan Server Actions melalui properti `formAction` atau event handlers.
- Metode `FormData` dan `Object.fromEntries()` dapat digunakan untuk mengambil serta mengolah data formulir.
- Metode `requestSubmit()` dapat digunakan untuk memicu pengiriman formulir secara terprogram.
- Metode `bind()` mendukung penggunaan pada Server Components maupun Client Components serta *progressive enhancement*.

### **Kompatibilitas Koneksi Jaringan**

- Konfigurasi eksperimental `useOffline` memungkinkan Server Action yang terputus akibat gangguan jaringan tetap berada dalam status menunggu.
- Pengiriman formulir dapat dilanjutkan ketika koneksi jaringan kembali tersedia sehingga data yang telah dikirimkan tidak hilang.

## **Reference**

Vercel. (2026, December 15). *How to create forms with Server Actions*. Next.js Documentation. [https://nextjs.org/docs/app/guides/forms](https://nextjs.org/docs/app/guides/forms?utm_source=chatgpt.com)
