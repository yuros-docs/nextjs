---
date: 2026-12-27T20:10:00+07:00
title: Data Security
group: Next.js
sorts: 36
terms: programming
owner: Rafli Fajri Susanto - 1251170116
description: Dokumentasi mengenai keamanan data pada Next.js yang membahas pendekatan pengambilan data, pengelolaan akses data, keamanan Server Components dan Client Components, validasi input, autentikasi dan otorisasi, perlindungan Server Actions, enkripsi, serta audit keamanan aplikasi.
---

# **General**

## **Data Security – Keamanan Data**

React Server Components meningkatkan performa aplikasi sekaligus menyederhanakan proses pengambilan data (*data fetching*). Namun, penggunaan fitur ini juga mengubah lokasi dan cara data diakses. Perubahan tersebut memengaruhi beberapa pemahaman keamanan yang sebelumnya diterapkan dalam pengelolaan data pada aplikasi frontend.

Panduan ini membahas cara memahami keamanan data dalam Next.js serta penerapan praktik terbaik untuk menjaga keamanan data pada aplikasi.

## **1. Data Fetching Approaches (Pendekatan Pengambilan Data)**

Next.js merekomendasikan tiga pendekatan utama untuk mengambil data. Pemilihan pendekatan dapat disesuaikan dengan skala dan tahap perkembangan proyek.

- **HTTP APIs:** Digunakan untuk aplikasi dan organisasi berskala besar yang sudah berjalan.
- **Data Access Layer (DAL):** Direkomendasikan untuk proyek baru.
- **Component-Level Data Access:** Digunakan untuk kebutuhan prototipe dan pembelajaran.

Sebaiknya pilih satu pendekatan pengambilan data dan hindari mencampurkan beberapa pendekatan sekaligus. Hal ini membantu pengembang maupun auditor keamanan memahami pola pengelolaan data yang digunakan dalam kode aplikasi.

### **External HTTP APIs**

Ketika menerapkan Server Components pada proyek yang sudah ada, pengembang disarankan mengikuti model *Zero Trust*. Endpoint API yang telah digunakan sebelumnya, seperti REST atau GraphQL, tetap dapat dipanggil melalui Server Components menggunakan `fetch()`, sama seperti ketika digunakan pada Client Components.

**Contoh kode pada&#x20;**`app/page.tsx`**:**

```typescript
import { cookies } from 'next/headers'

export default async function Page() {
  const cookieStore = await cookies()
  const token = cookieStore.get('AUTH_TOKEN')?.value

  const res = await fetch('https://api.example.com/profile', {
    headers: {
      Cookie: `AUTH_TOKEN=${token}`,
      // Other headers
    },
  })

  // ....
}
```

Pendekatan ini cocok digunakan apabila:

- Proyek sudah memiliki praktik keamanan yang diterapkan.
- Tim backend yang terpisah menggunakan bahasa pemrograman lain atau mengelola API secara mandiri.

### **Data Access Layer**

Untuk proyek baru, Next.js merekomendasikan pembuatan Data Access Layer (DAL) khusus. DAL merupakan pustaka internal yang mengatur bagaimana dan kapan data diambil, serta data apa saja yang boleh diteruskan ke dalam konteks rendering aplikasi.

Data Access Layer sebaiknya memenuhi ketentuan berikut:

- Hanya dijalankan di sisi server.
- Melakukan pemeriksaan otorisasi.
- Mengembalikan Data Transfer Objects (DTOs) yang aman dan hanya memuat data seperlunya.

Pendekatan ini mengumpulkan seluruh logika akses data dalam satu tempat sehingga aturan akses dapat diterapkan secara konsisten dan risiko kesalahan otorisasi dapat dikurangi. Selain itu, pendekatan ini memungkinkan penggunaan cache dalam memori yang sama pada berbagai bagian selama satu permintaan berlangsung.

**Contoh kode pada&#x20;**`data/auth.ts`**:**

```typescript
import { cache } from 'react'
import { cookies } from 'next/headers'

// Cached helper methods makes it easy to get the same value in many places
// without manually passing it around. This discourages passing it from Server
// Component to Server Component which minimizes risk of passing it to a Client
// Component.
export const getCurrentUser = cache(async () => {
  const cookieStore = await cookies()
  const token = cookieStore.get('AUTH_TOKEN')
  const decodedToken = await decryptAndValidate(token)
  // Don't include secret tokens or private information as public fields.
  // Use classes to avoid accidentally passing the whole object to the client.
  return new User(decodedToken.id)
})
```

**Contoh kode pada&#x20;**`data/user-dto.tsx`**:**

```typescript
import 'server-only'
import { getCurrentUser } from './auth'

function canSeeUsername(viewer: User) {
  // Public info for now, but can change
  return true
}

function canSeePhoneNumber(viewer: User, team: string) {
  // Privacy rules
  return viewer.isAdmin || team === viewer.team
}

export async function getProfileDTO(slug: string) {
  // Don't pass values, read back cached values, also solves context and easier to make it lazy

  // use a database API that supports safe templating of queries
  const [rows] = await sql`SELECT * FROM user WHERE slug = ${slug}`
  const userData = rows[0]

  const currentUser = await getCurrentUser()

  // only return the data relevant for this query and not everything
  // <https://www.w3.org/2001/tag/doc/APIMinimization>
  return {
    username: canSeeUsername(currentUser) ? userData.username : null,
    phonenumber: canSeePhoneNumber(currentUser, userData.team)
      ? userData.phonenumber
      : null,
  }
}
```

**Contoh kode pada&#x20;**`app/page.tsx`**:**

```typescript
import { getProfileDTO } from '../../data/user-dto'

export default async function Page({ params }) {
  const { slug } = await params
  // This page can now safely pass around this profile knowing
  // that it shouldn't contain anything sensitive.
  const profile = await getProfileDTO(slug)
  ...
}
```

**Hal yang perlu diketahui:**

Kunci rahasia sebaiknya disimpan dalam environment variables. Namun, hanya Data Access Layer yang boleh mengakses `process.env`. Pengaturan ini bertujuan agar informasi rahasia tidak terekspos ke bagian lain dalam aplikasi.

### **Component-Level Data Access**

Untuk kebutuhan pembuatan prototipe secara cepat dan pengembangan berulang, query database dapat ditempatkan langsung di dalam Server Components.

Namun, pendekatan ini memiliki risiko lebih besar dalam menyebabkan data pribadi terekspos secara tidak sengaja kepada klien.

**Contoh kode pada&#x20;**`app/page.tsx`**:**

```typescript
import Profile from './components/profile.tsx'

export default async function Page({ params }) {
  const { slug } = await params
  const [rows] = await sql`SELECT * FROM user WHERE slug = ${slug}`
  const userData = rows[0]
  // EXPOSED: This exposes all the fields in userData to the client because
  // we are passing the data from the Server Component to the Client.
  return <Profile user={userData} />
}
```

**Contoh kode pada&#x20;**`app/ui/profile.tsx`**:**

```typescript
'use client'

// BAD: This is a bad props interface because it accepts way more data than the
// Client Component needs and it encourages server components to pass all that
// data down. A better solution would be to accept a limited object with just
// the fields necessary for rendering the profile.
export default async function Profile({ user }: { user: User }) {
  return (
    <div>
      <h1>{user.name}</h1>
      ...
    </div>
  )
}
```

Pada contoh tersebut, seluruh kolom dalam `userData` dapat terekspos kepada klien karena data dari Server Component diteruskan langsung ke Client Component. Penggunaan props dengan tipe data yang terlalu luas juga tidak disarankan karena komponen sebenarnya hanya membutuhkan beberapa informasi untuk menampilkan profil.

Oleh karena itu, data harus dibersihkan terlebih dahulu sebelum diteruskan kepada Client Component.

**Contoh kode pada&#x20;**`data/user.ts`**:**

```typescript
import { sql } from './db'

export async function getUser(slug: string) {
  const [rows] = await sql`SELECT * FROM user WHERE slug = ${slug}`
  const user = rows[0]

  // Return only the public fields
  return {
    name: user.name,
  }
}
```

**Contoh kode pada&#x20;**`app/page.tsx`**:**

```typescript
import { getUser } from '../data/user'
import Profile from './ui/profile'

export default async function Page({
  params,
}: {
  params: Promise<{ slug: string }>
}) {
  const { slug } = await params
  const publicProfile = await getUser(slug)
  return <Profile user={publicProfile} />
}
```

Dengan cara tersebut, hanya informasi publik yang diperlukan oleh Client Component yang diteruskan sehingga data lainnya tidak ikut terekspos.

## **2. Reading Data (Membaca Data)**

### **Passing Data from Server to Client**

Pada proses pemuatan awal, Server Components dan Client Components sama-sama dijalankan di server untuk menghasilkan HTML. Namun, keduanya menggunakan sistem modul yang terpisah. Pemisahan ini memungkinkan Server Components mengakses data pribadi dan API internal, sedangkan Client Components tidak memiliki akses terhadap informasi tersebut.

**Server Components:**

- Hanya dijalankan di sisi server.
- Dapat mengakses environment variables, informasi rahasia, database, dan API internal dengan aman.

**Client Components:**

- Dijalankan di server selama proses prerendering, tetapi harus mengikuti asumsi keamanan yang sama seperti kode yang berjalan di browser.
- Tidak boleh mengakses data dengan hak istimewa maupun modul yang hanya tersedia di sisi server.

Pemisahan ini membuat aplikasi memiliki perlindungan keamanan secara bawaan. Meskipun demikian, data pribadi tetap berpotensi terekspos apabila proses pengambilan atau penerusan data ke komponen tidak dilakukan dengan benar.

### **Tainting**

Untuk mencegah data pribadi terekspos secara tidak sengaja kepada klien, React menyediakan Taint APIs yang dapat digunakan sebagai perlindungan tambahan.

Terdapat dua API yang dapat digunakan:

- `experimental_taintObjectReference`: Digunakan untuk melindungi objek data.
- `experimental_taintUniqueValue`: Digunakan untuk melindungi nilai tertentu.

Penggunaan fitur ini dapat diaktifkan dalam aplikasi Next.js melalui opsi `experimental.taint` pada file `next.config.js`.

**Contoh konfigurasi pada&#x20;**`next.config.js`**:**

```javascript
module.exports = {
  experimental: {
    taint: true,
  },
}
```

Pengaturan tersebut mencegah objek atau nilai yang telah diberi tanda *taint* diteruskan kepada klien. Namun, fitur ini hanya merupakan lapisan perlindungan tambahan. Pengembang tetap harus menyaring dan membersihkan data melalui DAL sebelum meneruskannya ke konteks rendering React.

**Hal yang perlu diketahui:**

- Secara bawaan, environment variables hanya tersedia di sisi server. Next.js akan mengekspos environment variables yang memiliki awalan `NEXT_PUBLIC_` kepada klien.
- Functions dan classes secara bawaan sudah dibatasi agar tidak dapat diteruskan ke Client Components.

### **Preventing Client-Side Execution of Server-Only Code**

Untuk mencegah kode yang seharusnya hanya dijalankan di server agar tidak dieksekusi di sisi klien, sebuah modul dapat diberi penanda menggunakan package `server-only`.

**Contoh kode pada&#x20;**`lib/data.ts`**:**

```typescript
import 'server-only'

//...
```

Penggunaan penanda tersebut memastikan kode khusus dan logika bisnis internal tetap berada di sisi server. Apabila modul tersebut diimpor dalam lingkungan klien, proses build akan menghasilkan error.

Next.js menangani impor `server-only` secara internal. Isi package yang berasal dari NPM tidak digunakan secara langsung oleh Next.js. Namun, apabila aturan linting menandai dependensi yang tidak tercantum sebagai masalah, package tersebut dapat dipasang untuk menghindari peringatan.

Perintah instalasi menggunakan npm:

```bash
npm install server-only
```

## **3. Mutating Data (Mengubah Data)**

Next.js menangani proses perubahan atau pembaruan data menggunakan Server Actions.

### **Built-in Server Actions Security Features**

Secara bawaan, ketika sebuah Server Action dibuat dan diekspor, action tersebut dapat diakses melalui permintaan POST secara langsung, bukan hanya melalui antarmuka aplikasi. Artinya, meskipun Server Action atau fungsi utilitas tidak diimpor pada bagian kode lainnya, fungsi tersebut tetap dapat dipanggil dari luar aplikasi.

Untuk meningkatkan keamanan, Next.js menyediakan beberapa fitur perlindungan bawaan:

- **Secure Action IDs:** Next.js membuat ID terenkripsi dan tidak dapat diprediksi agar klien dapat merujuk serta memanggil Server Action. ID tersebut diperbarui secara berkala di antara proses build untuk meningkatkan keamanan.
- **Dead Code Elimination:** Server Actions yang tidak digunakan akan dihapus dari client bundle berdasarkan ID yang dimilikinya agar tidak dapat diakses secara publik.

**Hal yang perlu diketahui:**

ID dibuat selama proses kompilasi dan disimpan dalam cache paling lama selama 14 hari. ID tersebut akan dibuat ulang ketika proses build baru dimulai atau ketika cache build dibatalkan.

Peningkatan keamanan ini dapat mengurangi risiko ketika lapisan autentikasi tidak tersedia. Namun, Server Actions tetap harus dianggap dapat diakses melalui permintaan POST secara langsung. Oleh karena itu, pemeriksaan autentikasi dan otorisasi harus tetap dilakukan di dalam setiap action.

**Contoh kode pada&#x20;**`app/actions.js`**:**

```javascript
// app/actions.js
'use server'
// If this action **is** used in our application, Next.js
// will create a secure ID to allow the client to reference
// and call the Server Action.
export async function updateUserAction(formData) {}

// If this action **is not** used in our application, Next.js
// will automatically remove this code during `next build`
// and will not create a public endpoint.
export async function deleteUserAction(formData) {}
```

### **Validating Client Input**

Setiap data masukan dari klien harus selalu divalidasi karena pengguna dapat mengubahnya dengan mudah. Data tersebut dapat berupa informasi formulir, parameter URL, header, maupun `searchParams`.

**Contoh yang tidak disarankan:**

```typescript
// BAD: Trusting searchParams directly
export default async function Page({ searchParams }) {
  const isAdmin = (await searchParams).isAdmin
  if (isAdmin === 'true') {
    // Vulnerable: relies on untrusted client data
    return <AdminPanel />
  }
}
```

Kode tersebut tidak aman karena langsung mempercayai nilai `searchParams` dari klien untuk menentukan apakah pengguna merupakan admin.

**Contoh yang disarankan:**

```typescript
// GOOD: Re-verify every time
import { cookies } from 'next/headers'
import { verifyAdmin } from './auth'

export default async function Page() {
  const cookieStore = await cookies()
  const token = cookieStore.get('AUTH_TOKEN')
  const isAdmin = await verifyAdmin(token)

  if (isAdmin) {
    return <AdminPanel />
  }
}
```

Pada contoh kedua, status admin diperiksa kembali menggunakan token autentikasi yang diambil dari cookies. Dengan demikian, akses tidak hanya ditentukan berdasarkan data yang dikirim klien, tetapi juga melalui proses verifikasi.

### **Authentication and Authorization**

Pemeriksaan autentikasi pada tingkat halaman tidak otomatis berlaku untuk Server Actions yang berada di dalam halaman tersebut. Oleh karena itu, pemeriksaan harus dilakukan kembali di dalam setiap action.

**Contoh kode pada&#x20;**`app/admin/page.tsx`**:**

```typescript
import { auth } from '@/lib/auth'
import { redirect } from 'next/navigation'

export default async function AdminPage() {
  const session = await auth()
  if (!session?.user?.isAdmin) {
    redirect('/login')
  }

  return (
    <form
      action={async () => {
        'use server'
        const session = await auth()
        if (!session?.user?.isAdmin) {
          throw new Error('Unauthorized')
        }
        await db.record.deleteMany()
      }}
    >
      <button>Delete Records</button>
    </form>
  )
}
```

Pemeriksaan `auth()` di dalam action merupakan bagian yang sangat penting. Pengalihan halaman menggunakan `redirect()` hanya mengatur antarmuka yang ditampilkan kepada pengguna. Sementara itu, Server Action merupakan titik akses tersendiri sehingga harus memeriksa identitas pemanggilnya secara mandiri.

Selain autentikasi, yaitu memastikan apakah pengguna sudah masuk ke aplikasi, pengembang juga harus memeriksa otorisasi, yaitu memastikan apakah pengguna memiliki izin untuk melakukan tindakan terhadap sumber daya tertentu.

Pemeriksaan ini bertujuan mencegah kerentanan *Insecure Direct Object Reference* (IDOR).

**Contoh kode pada&#x20;**`app/actions.ts`**:**

```typescript
'use server'

import { auth } from '@/lib/auth'
import { db } from '@/lib/db'

export async function deletePost(postId: string) {
  const session = await auth()
  if (!session?.user) {
    throw new Error('Unauthorized')
  }

  const post = await db.post.findUnique({ where: { id: postId } })

  // Check that the user owns this resource
  if (post.authorId !== session.user.id) {
    throw new Error('Forbidden')
  }
  await db.post.delete({ where: { id: postId } })
}
```

Pada contoh tersebut, sistem memeriksa apakah pengguna sudah memiliki sesi autentikasi. Selanjutnya, sistem memastikan bahwa pengguna merupakan pemilik sumber daya yang ingin dihapus. Jika pengguna tidak memiliki hak akses, tindakan tersebut akan ditolak.

Informasi lebih lanjut mengenai autentikasi dapat dilihat pada panduan Authentication Next.js.

### **Using a Data Access Layer for Mutations**

Sebagaimana Data Access Layer direkomendasikan untuk membaca data, pola yang sama juga dapat diterapkan dalam proses perubahan data.

Pendekatan ini menempatkan proses autentikasi, otorisasi, dan pengelolaan database dalam modul khusus yang menggunakan `server-only`. Sementara itu, Server Actions yang menggunakan `"use server"` dibuat lebih sederhana dan hanya bertugas meneruskan proses tersebut.

**Contoh kode pada&#x20;**`data/posts.ts`**:**

```typescript
import 'server-only'

import { auth } from '@/lib/auth'
import { db } from '@/lib/db'

export async function deletePost(postId: string) {
  const session = await auth()
  if (!session?.user) {
    throw new Error('Unauthorized')
  }

  const post = await db.post.findUnique({ where: { id: postId } })

  if (post.authorId !== session.user.id) {
    throw new Error('Forbidden')
  }
  await db.post.delete({ where: { id: postId } })
}
```

Selanjutnya, Server Action akan meneruskan proses penghapusan data kepada DAL.

**Contoh kode pada&#x20;**`app/actions.ts`**:**

```typescript
'use server'

import { deletePost } from '@/data/posts'
import { revalidatePath } from 'next/cache'

export async function deletePostAction(postId: string) {
  await deletePost(postId) // Auth + authz happen inside the DAL
  revalidatePath('/posts')
}
```

**Hal yang perlu diketahui:**

Pengembang dapat menggunakan `import 'server-only'` pada Data Access Layer maupun file yang menggunakan `"use server"`. Keduanya tetap dapat digunakan ketika action diimpor ke Client Component, misalnya untuk diteruskan ke `useActionState`, karena modul `"use server"` diproses melalui server-only webpack layer.

### **Controlling Return Values**

Nilai yang dikembalikan oleh Server Action akan diserialisasi dan dikirimkan kepada klien. Oleh karena itu, data yang dikembalikan sebaiknya hanya mencakup informasi yang dibutuhkan oleh antarmuka aplikasi, bukan seluruh catatan mentah dari database.

**Contoh yang tidak disarankan:**

```typescript
'use server'

import { auth } from '@/lib/auth'
import { db } from '@/lib/db'

// BAD: Returns the full database record, which may include
// internal fields the client should not see.
export async function updateUser(data: FormData) {
  const session = await auth()
  if (!session?.user) {
    throw new Error('Unauthorized')
  }
  return db.user.update({
    where: { id: session.user.id },
    data: { name: data.get('name') as string },
  })
}
```

Kode tersebut tidak disarankan karena mengembalikan seluruh catatan database yang mungkin memuat informasi internal dan tidak seharusnya diketahui klien.

**Contoh yang disarankan:**

```typescript
'use server'

import { auth } from '@/lib/auth'
import { db } from '@/lib/db'

// GOOD: Returns only what the client needs.
export async function updateUserSaf
