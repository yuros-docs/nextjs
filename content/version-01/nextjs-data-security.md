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
export async function updateUserSafe(data: FormData) {
  const session = await auth()
  if (!session?.user) {
    throw new Error('Unauthorized')
  }
  await db.user.update({
    where: { id: session.user.id },
    data: { name: data.get('name') as string },
  })
  return { success: true }
}
```

Pada contoh kedua, proses pembaruan tetap dilakukan di database, tetapi nilai yang dikembalikan hanya berupa informasi keberhasilan. Dengan demikian, klien tidak menerima seluruh catatan database.

### **Rate Limiting**

Untuk operasi yang membutuhkan sumber daya besar, seperti mengirim email atau menulis data ke database, pengembang disarankan mempertimbangkan penggunaan *rate limiting* untuk mencegah penyalahgunaan.

Contoh penerapannya dapat dilihat pada bagian Rate Limiting dalam panduan Backend for Frontend.

### **Closures and Encryption**

Mendefinisikan Server Action di dalam sebuah komponen akan membentuk *closure*. Closure memungkinkan action mengakses variabel yang berada dalam cakupan fungsi luarnya.

Sebagai contoh, action `publish` dapat mengakses variabel `publishVersion`.

**Contoh kode pada&#x20;**`app/page.tsx`**:**

```typescript
export default async function Page() {
  const publishVersion = await getLatestVersion();

  async function publish() {
    "use server";
    if (publishVersion !== await getLatestVersion()) {
      throw new Error('The version has changed since pressing publish');
    }
    ...
  }

  return (
    <form>
      <button formAction={publish}>Publish</button>
    </form>
  );
}
```

Closure berguna ketika pengembang perlu menyimpan kondisi atau salinan data pada saat proses rendering, misalnya nilai `publishVersion`, agar dapat digunakan kembali ketika action dijalankan.

Namun, agar hal tersebut dapat dilakukan, variabel yang ditangkap oleh closure akan dikirimkan kepada klien dan kemudian dikirim kembali ke server ketika action dipanggil.

Untuk mencegah informasi sensitif terekspos kepada klien, Next.js secara otomatis mengenkripsi variabel yang ditangkap oleh closure. Setiap kali aplikasi Next.js menjalani proses build, sistem akan menghasilkan private key baru untuk setiap action. Dengan demikian, action hanya dapat dipanggil untuk build tertentu.

**Hal yang perlu diketahui:**

Pengembang tidak disarankan hanya mengandalkan enkripsi sebagai satu-satunya cara untuk mencegah informasi sensitif terekspos kepada klien.

### **Overwriting Encryption Keys (Advanced)**

Ketika aplikasi Next.js dihosting sendiri pada beberapa server, setiap instans server dapat memiliki encryption key yang berbeda. Kondisi ini berpotensi menimbulkan ketidakkonsistenan.

Untuk mengatasinya, pengembang dapat mengganti encryption key menggunakan environment variable `process.env.NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`.

Dengan menentukan variabel tersebut, encryption key akan tetap sama di berbagai proses build sehingga seluruh instans server menggunakan kunci yang seragam.

Kunci harus berupa nilai yang telah dienkode menggunakan Base64. Setelah didekode, panjangnya harus sesuai dengan ukuran kunci AES yang valid, yaitu 16, 24, atau 32 byte. Secara bawaan, Next.js menghasilkan kunci dengan ukuran 32 byte.

Kunci yang sesuai dapat dibuat menggunakan perangkat kriptografi pada platform yang digunakan, misalnya melalui perintah berikut:

```bash
openssl rand -base64 32
```

Pengaturan ini merupakan penggunaan tingkat lanjut yang diperlukan ketika konsistensi proses enkripsi pada beberapa penerapan aplikasi menjadi hal penting. Pengembang juga perlu mengikuti praktik keamanan standar, seperti rotasi kunci dan penggunaan tanda tangan digital. Informasi lebih lanjut mengenai penerapan pada server sendiri dapat dilihat pada panduan Self-Hosting.

### **Allowed Origins (Advanced)**

Karena Server Actions dapat dipanggil melalui elemen `<form>`, penggunaannya berpotensi membuka celah terhadap serangan *Cross-Site Request Forgery* (CSRF).

Server Actions menggunakan metode `POST`, dan hanya metode HTTP tersebut yang diperbolehkan untuk memanggilnya. Pengaturan ini dapat mencegah sebagian besar kerentanan CSRF pada browser modern, terutama karena cookies secara bawaan menggunakan pengaturan `SameSite`.

Sebagai perlindungan tambahan, Server Actions pada Next.js juga membandingkan nilai `Origin header` dengan `Host header` atau `X-Forwarded-Host`. Apabila kedua nilai tersebut tidak sesuai, permintaan akan dihentikan. Artinya, Server Actions hanya dapat dipanggil melalui host yang sama dengan halaman tempat action tersebut digunakan.

Untuk aplikasi berskala besar yang menggunakan reverse proxy atau arsitektur backend berlapis, ketika server API memiliki domain berbeda dengan domain produksi, pengembang disarankan menggunakan opsi `experimental.serverActions.allowedOrigins` untuk menentukan host tambahan yang dipercaya.

Opsi tersebut menerima nilai berupa array yang berisi beberapa string.

**Contoh konfigurasi pada&#x20;**`next.config.js`**:**

```javascript
/** @type {import('next').NextConfig} */
module.exports = {
  experimental: {
    serverActions: {
      allowedOrigins: ['my-proxy.com', '*.my-proxy.com'],
    },
  },
}
```

Informasi lebih lanjut mengenai hal ini dapat dilihat pada bagian Security and Server Actions.

### **Avoiding Side-Effects During Rendering**

Proses perubahan data (*mutations*), seperti mengeluarkan pengguna dari akun, memperbarui database, atau membatalkan cache, tidak boleh dijadikan efek samping selama proses rendering, baik pada Server Components maupun Client Components.

Next.js secara khusus mencegah pengaturan cookies atau pemanggilan cache revalidation di dalam metode rendering untuk menghindari efek samping yang tidak diinginkan.

**Contoh yang tidak disarankan:**

```typescript
// BAD: Triggering a mutation during rendering
export default async function Page({ searchParams }) {
  if ((await searchParams).logout) {
    const cookieStore = await cookies()
    cookieStore.delete('AUTH_TOKEN')
  }

  return <UserProfile />
}
```

Pada contoh tersebut, penghapusan cookie dilakukan langsung selama proses rendering halaman. Cara seperti ini tidak disarankan karena perubahan data dilakukan sebagai efek samping dari rendering.

Sebagai gantinya, perubahan data sebaiknya ditangani menggunakan Server Actions.

**Contoh yang disarankan:**

```typescript
// GOOD: Using Server Actions to handle mutations
import { logout } from './actions'

export default function Page() {
  return (
    <>
      <UserProfile />
      <form action={logout}>
        <button type="submit">Logout</button>
      </form>
    </>
  )
}
```

**Hal yang perlu diketahui:**

Next.js menggunakan permintaan `POST` untuk menangani perubahan data. Penggunaan metode ini mencegah terjadinya efek samping yang tidak disengaja akibat permintaan `GET`, sehingga dapat mengurangi risiko Cross-Site Request Forgery (CSRF).

## **4. Auditing (Audit Keamanan)**

Ketika melakukan audit terhadap proyek Next.js, terdapat beberapa bagian yang perlu diperiksa secara lebih mendalam:

- **Data Access Layer:** Periksa apakah proyek sudah memiliki pola Data Access Layer yang terpisah. Pastikan package database dan environment variables tidak diimpor di luar Data Access Layer.
- **File&#x20;**`"use client"`**:** Periksa apakah props pada komponen mengharapkan data pribadi. Perhatikan juga apakah definisi tipe data yang digunakan terlalu luas.
- **File&#x20;**`"use server"`**:** Periksa apakah argumen Action sudah divalidasi di dalam action atau Data Access Layer. Pastikan pengguna menjalani pemeriksaan otorisasi kembali di dalam action. Periksa juga apakah action memastikan kepemilikan sumber daya, bukan hanya autentikasi. Selain itu, pastikan nilai yang dikembalikan sudah dibatasi sesuai kebutuhan klien dan akses database diserahkan kepada Data Access Layer yang menggunakan `server-only`.
- **Folder&#x20;**`/[param]/`**:** Folder yang menggunakan tanda kurung siku menunjukkan adanya masukan dari pengguna. Oleh karena itu, pastikan setiap parameter sudah divalidasi.
- **File&#x20;**`proxy.ts`**&#x20;dan&#x20;**`route.ts`**:** Kedua file ini memiliki kemampuan yang cukup besar. Berikan perhatian lebih ketika melakukan audit menggunakan metode pemeriksaan keamanan tradisional. Lakukan Penetration Testing atau Vulnerability Scanning secara berkala maupun sesuai dengan tahapan pengembangan perangkat lunak yang digunakan oleh tim.

## **5. Next Steps (Langkah Selanjutnya)**

Pelajari lebih lanjut beberapa topik yang berkaitan dengan panduan ini:

- **Authentication:** Mempelajari cara menerapkan autentikasi dalam aplikasi Next.js.
- **Content Security Policy:** Mempelajari cara mengatur Content Security Policy (CSP) untuk aplikasi Next.js.
- **Forms:** Mempelajari cara membuat formulir menggunakan React Server Actions di Next.js.
- **Server Actions:** Mempelajari cara kerja Server Actions di Next.js, termasuk model respons satu kali perjalanan (*single-roundtrip response model*), pengiriman secara berurutan (*sequential dispatch*), keamanan, dan integrasi caching.

# **Attribute**

- **React Server Components:** Komponen React yang dijalankan di sisi server dan dapat mengakses data pribadi, database, environment variables, serta API internal.
- **Server Components:** Komponen yang hanya dijalankan di server dan dapat mengakses informasi yang tidak tersedia bagi klien.
- **Client Components:** Komponen yang dijalankan di server selama prerendering, tetapi harus mengikuti asumsi keamanan seperti kode yang berjalan di browser.
- **HTTP APIs:** Pendekatan pengambilan data melalui endpoint API seperti REST dan GraphQL menggunakan `fetch()`.
- **Data Access Layer (DAL):** Pustaka internal yang mengatur proses pengambilan data, pemeriksaan otorisasi, serta data yang diteruskan ke konteks rendering.
- **Data Transfer Objects (DTOs):** Objek yang berisi data terbatas dan aman untuk diteruskan ke bagian aplikasi yang membutuhkannya.
- **Zero Trust:** Model keamanan yang tidak langsung mempercayai data atau permintaan, sehingga setiap akses perlu diperiksa.
- `fetch()`**:** Fungsi untuk mengambil data dari endpoint API.
- `cookies()`**:** Fungsi dari `next/headers` untuk mengakses cookies pada permintaan.
- `process.env`**:** Objek yang digunakan untuk mengakses environment variables.
- `NEXT_PUBLIC_`**:** Awalan environment variable yang memungkinkan nilainya tersedia bagi klien.
- `server-only`**:** Package atau penanda untuk memastikan modul tertentu hanya digunakan di lingkungan server.
- `experimental_taintObjectReference`**:** React Taint API untuk melindungi referensi objek agar tidak diteruskan kepada klien.
- `experimental_taintUniqueValue`**:** React Taint API untuk melindungi nilai tertentu agar tidak diteruskan kepada klien.
- `experimental.taint`**:** Opsi konfigurasi Next.js untuk mengaktifkan penggunaan React Taint APIs.
- **Server Actions:** Fungsi yang digunakan Next.js untuk menangani perubahan data melalui permintaan server.
- `"use server"`**:** Direktif untuk menandai fungsi atau modul sebagai Server Actions.
- **Secure Action IDs:** ID terenkripsi dan tidak dapat diprediksi yang digunakan klien untuk memanggil Server Actions.
- **Dead Code Elimination:** Proses menghapus Server Actions yang tidak digunakan dari client bundle.
- `POST`**:** Metode HTTP yang digunakan untuk memanggil Server Actions dan menangani perubahan data.
- `auth()`**:** Fungsi autentikasi yang digunakan dalam contoh untuk memeriksa sesi pengguna.
- `redirect()`**:** Fungsi dari `next/navigation` untuk mengarahkan pengguna ke halaman lain.
- **Authentication:** Proses memastikan identitas pengguna.
- **Authorization:** Proses memastikan apakah pengguna memiliki izin untuk mengakses atau melakukan tindakan terhadap sumber daya tertentu.
- **IDOR (Insecure Direct Object Reference):** Kerentanan yang terjadi ketika pengguna dapat mengakses atau mengubah sumber daya tanpa pemeriksaan hak akses yang sesuai.
- `revalidatePath()`**:** Fungsi dari `next/cache` yang digunakan untuk memperbarui atau membatalkan cache berdasarkan path tertentu.
- `useActionState`**:** Hook React yang dapat menerima Server Action untuk menangani status action.
- **Closure:** Mekanisme yang memungkinkan fungsi mengakses variabel dari cakupan fungsi tempat fungsi tersebut dibuat.
- `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`**:** Environment variable untuk menentukan encryption key Server Actions.
- **AES:** Algoritma enkripsi yang digunakan sebagai acuan ukuran kunci, yaitu 16, 24, atau 32 byte.
- **Base64:** Format pengodean yang digunakan untuk menyimpan nilai encryption key.
- `openssl rand -base64 32`**:** Perintah untuk menghasilkan kunci acak yang dikodekan menggunakan Base64 dengan ukuran 32 byte setelah didekode.
- **CSRF (Cross-Site Request Forgery):** Serangan yang memanfaatkan permintaan dari situs lain untuk menjalankan tindakan tanpa sepengetahuan atau persetujuan pengguna.
- `SameSite`**:** Pengaturan cookies yang membantu membatasi pengiriman cookies dalam permintaan lintas situs.
- `Origin header`**:** Header yang menunjukkan asal permintaan.
- `Host header`**:** Header yang menunjukkan host tujuan permintaan.
- `X-Forwarded-Host`**:** Header yang digunakan untuk menunjukkan host asli ketika permintaan melewati proxy.
- `experimental.serverActions.allowedOrigins`**:** Opsi konfigurasi untuk menentukan host tambahan yang dipercaya dalam pemanggilan Server Actions.
- `proxy.ts`**:** File yang perlu diperiksa secara khusus ketika melakukan audit keamanan proyek.
- `route.ts`**:** File yang juga perlu mendapat perhatian dalam proses pemeriksaan keamanan.
- **Rate Limiting:** Pembatasan jumlah permintaan atau tindakan untuk mencegah penyalahgunaan sumber daya aplikasi.
- **Penetration Testing:** Pengujian keamanan dengan mencoba menemukan kelemahan pada sistem.
- **Vulnerability Scanning:** Pemindaian untuk menemukan potensi kerentanan keamanan pada aplikasi.

# **Example**

## **Code Snippet 1**

### **Mengambil Data dari External HTTP API**

Contoh berikut menggunakan kode yang tersedia dalam dokumentasi untuk mengambil data profil melalui endpoint API menggunakan `fetch()`. Token autentikasi diambil dari cookies dan diteruskan melalui header `Cookie` pada permintaan.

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

## **Code Snippet 2**

### **Mengatur Hak Akses Data Profil**

Contoh berikut mengadaptasi kode Data Access Layer dari dokumentasi dengan menggunakan pemeriksaan hak akses untuk menentukan informasi profil yang dapat dilihat. Username tetap dapat ditampilkan, sedangkan nomor telepon hanya diberikan kepada admin atau anggota tim yang sesuai.

```typescript
import 'server-only'
import { getCurrentUser } from './auth'

function canSeeUsername(viewer: User) {
  return true
}

function canSeePhoneNumber(viewer: User, team: string) {
  return viewer.isAdmin || team === viewer.team
}

export async function getProfileDTO(slug: string) {
  const [rows] = await sql`SELECT * FROM user WHERE slug = ${slug}`
  const userData = rows[0]

  const currentUser = await getCurrentUser()

  return {
    username: canSeeUsername(currentUser) ? userData.username : null,
    phonenumber: canSeePhoneNumber(currentUser, userData.team)
      ? userData.phonenumber
      : null,
  }
}
```

## **Code Snippet 3**

### **Membatasi Data yang Diteruskan ke Client Component**

Contoh berikut menyesuaikan kode `getUser()` pada dokumentasi dengan tetap mengembalikan hanya informasi publik berupa nama pengguna. Data lainnya dari database tidak ikut diteruskan kepada Client Component.

```typescript
import { sql } from './db'

export async function getUser(slug: string) {
  const [rows] = await sql`SELECT * FROM user WHERE slug = ${slug}`
  const user = rows[0]

  return {
    name: user.name,
  }
}
```

## **Code Snippet 4**

### **Melakukan Pemeriksaan Kepemilikan Sebelum Menghapus Data**

Contoh berikut mengadaptasi kode `deletePost()` dari dokumentasi dengan menyesuaikan nama fungsi menjadi `deleteUserPost()`. Pemeriksaan autentikasi dan kepemilikan sumber daya tetap dilakukan sebelum proses penghapusan dijalankan.

```typescript
'use server'

import { auth } from '@/lib/auth'
import { db } from '@/lib/db'

export async function deleteUserPost(postId: string) {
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

## **Code Snippet 5**

### **Mengatur Host yang Diizinkan untuk Server Actions**

Contoh berikut mengadaptasi konfigurasi `allowedOrigins` pada dokumentasi dengan menyesuaikan nama host yang diizinkan. Pengaturan ini digunakan untuk menentukan host tambahan yang dipercaya ketika aplikasi menggunakan reverse proxy atau arsitektur backend berlapis.

```javascript
/** @type {import('next').NextConfig} */
module.exports = {
  experimental: {
    serverActions: {
      allowedOrigins: ['my-api.com', '*.my-api.com'],
    },
  },
}
```

# **Security and Privacy**

Dokumentasi Data Security membahas beberapa ketentuan keamanan dan privasi dalam pengelolaan data pada Next.js, meliputi:

- Data pribadi harus disaring dan dibersihkan sebelum diteruskan dari Server Components ke Client Components.
- Informasi rahasia sebaiknya disimpan dalam environment variables dan hanya diakses melalui Data Access Layer.
- Environment variables dengan awalan `NEXT_PUBLIC_` dapat diakses oleh klien.
- Modul yang hanya boleh dijalankan di server dapat dilindungi menggunakan `server-only`.
- Setiap Server Action harus melakukan pemeriksaan autentikasi dan otorisasi secara mandiri.
- Data masukan dari klien harus divalidasi karena dapat dimodifikasi oleh pengguna.
- Server Action sebaiknya hanya mengembalikan data yang dibutuhkan oleh antarmuka, bukan seluruh catatan database.
- Closure pada Server Actions dienkripsi secara otomatis oleh Next.js untuk mencegah variabel sensitif terekspos.
- Encryption key dapat diatur secara khusus menggunakan `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`.
- Server Actions memiliki perlindungan terhadap CSRF melalui penggunaan metode `POST`, pemeriksaan origin, dan pengaturan cookies `SameSite`.
- Proses perubahan data tidak boleh dilakukan sebagai efek samping selama rendering.
- Operasi yang membutuhkan sumber daya besar disarankan menggunakan rate limiting untuk mencegah penyalahgunaan.

# **Technical Summary**

- Next.js menyediakan tiga pendekatan pengambilan data, yaitu HTTP APIs, Data Access Layer, dan Component-Level Data Access.
- Data Access Layer digunakan untuk mengelola pengambilan data, pemeriksaan otorisasi, dan pembatasan informasi yang diteruskan ke konteks rendering.
- Server Components dapat mengakses data pribadi dan API internal, sedangkan Client Components tidak diperbolehkan mengakses modul khusus server.
- React Taint APIs dapat digunakan sebagai perlindungan tambahan agar data tertentu tidak diteruskan kepada klien.
- Package `server-only` digunakan untuk membatasi penggunaan modul pada lingkungan server.
- Server Actions digunakan untuk menangani proses perubahan data melalui permintaan POST.
- Next.js menyediakan Secure Action IDs dan Dead Code Elimination untuk meningkatkan keamanan Server Actions.
- Setiap masukan dari klien harus divalidasi sebelum digunakan.
- Pemeriksaan autentikasi dan otorisasi harus dilakukan di dalam setiap Server Action.
- Data Access Layer dapat digunakan untuk mengelola proses perubahan data agar logika autentikasi, otorisasi, dan database berada dalam satu tempat.
- Nilai yang dikembalikan Server Actions harus dibatasi sesuai kebutuhan klien.
- Closure pada Server Actions dienkripsi secara otomatis menggunakan private key yang dibuat selama proses build.
- Encryption key dapat ditentukan secara manual untuk menjaga konsistensi pada beberapa instans server.
- Opsi `allowedOrigins` digunakan untuk menentukan host tambahan yang dipercaya.
- Perubahan data harus ditangani melalui Server Actions, bukan sebagai efek samping selama rendering.
- Audit keamanan dilakukan dengan memeriksa Data Access Layer, file `"use client"`, file `"use server"`, folder parameter, `proxy.ts`, dan `route.ts`.

# **Specifications**

- **Framework:** Next.js.
- **Library UI:** React.
- **Arsitektur:** React Server Components dan Client Components.
- **Bahasa pemrograman:** JavaScript dan TypeScript.
- **Data fetching:** HTTP APIs, Data Access Layer, dan Component-Level Data Access.
- **Data mutation:** Server Actions.
- **HTTP methods:** `GET` dan `POST`, dengan Server Actions menggunakan `POST`.
- **Package:** `server-only`.
- **React APIs:** `cache`, React Taint APIs, dan `useActionState`.
- **Next.js APIs:** `cookies()`, `redirect()`, dan `revalidatePath()`.
- **Environment variables:** `process.env`, `NEXT_PUBLIC_`, dan `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`.
- **Encryption:** AES dengan ukuran kunci 16, 24, atau 32 byte.
- **Encoding:** Base64.
- **Cryptographic command:** `openssl rand -base64 32`.
- **Konfigurasi:** `next.config.js`, khususnya opsi `experimental.taint` dan `experimental.serverActions.allowedOrigins`.
- **Database:** Menggunakan API database yang mendukung templating query secara aman.

# **Compatibility**

## **Server Components dan Client Components**

- Server Components hanya dijalankan di sisi server dan dapat mengakses environment variables, database, informasi rahasia, serta API internal.
- Client Components dijalankan di server selama prerendering, tetapi harus mengikuti asumsi keamanan seperti kode yang berjalan di browser.
- Client Components tidak boleh mengakses data dengan hak istimewa atau modul khusus server.

## **Data Access Layer**

- Direkomendasikan untuk proyek baru.
- Hanya dijalankan di sisi server.
- Dapat digunakan untuk proses membaca maupun mengubah data.
- Dapat menggunakan `server-only` untuk membatasi akses modul.

## **External HTTP APIs**

- Dapat digunakan bersama endpoint REST dan GraphQL.
- Server Components dapat memanggil endpoint menggunakan `fetch()`.
- Cocok untuk proyek yang sudah memiliki sistem backend dan praktik keamanan sendiri.

## **Server Actions**

- Dapat dipanggil melalui permintaan POST.
- Dapat digunakan bersama elemen `<form>`.
- Dapat diimpor ke Client Components, misalnya untuk digunakan bersama `useActionState`.
- Mendukung pemeriksaan autentikasi dan otorisasi di dalam setiap action.

## **Environment dan Encryption**

- Environment variables secara bawaan hanya tersedia di sisi server.
- Variabel dengan awalan `NEXT_PUBLIC_` dapat diakses oleh klien.
- Encryption key dapat disamakan pada beberapa instans server menggunakan `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`.
- Ukuran kunci AES yang didukung adalah 16, 24, atau 32 byte.

## **Reverse Proxy dan Backend Berlapis**

- Next.js menyediakan `experimental.serverActions.allowedOrigins` untuk menentukan host tambahan yang dipercaya.
- Pengaturan ini ditujukan bagi aplikasi yang menggunakan reverse proxy atau arsitektur backend berlapis ketika domain server API berbeda dari domain produksi.

## **Security Auditing**

- File `proxy.ts` dan `route.ts` memerlukan pemeriksaan keamanan secara lebih mendalam.
- Penetration Testing dan Vulnerability Scanning disarankan dilakukan secara berkala atau mengikuti tahapan pengembangan perangkat lunak.

# **Reference**

Vercel. (2026, November 11). *How to think about data security in Next.js*. Next.js Documentation. [https://nextjs.org/docs/app/guides/data-security](https://nextjs.org/docs/app/guides/data-security?utm_source=chatgpt.com).
