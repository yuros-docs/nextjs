---
date: 2026-12-24T09:00:00+07:00
title: Installation
group: Next.js
sorts: 1
terms: framework
owner: Ika Rahmawati
description: Cara membuat aplikasi Next.js baru dan menjalankannya secara lokal
---

## General:
Bagian ini membahas cara membuat aplikasi Next.js baru dan menjalankannya secara lokal.
Mulai Cepat
Langkah awalnya adalah membuat aplikasi bernama my-app, masuk ke foldernya dengan cd my-app, lalu menjalankan server pengembangan. Aplikasi kemudian dapat dibuka di localhost:3000. Dengan opsi --yes, pertanyaan instalasi dilewati dan digunakan preferensi tersimpan atau pengaturan default. Pengaturan default tersebut mencakup TypeScript, Tailwind CSS, ESLint, App Router, Turbopack, dan alias impor @/*, serta file AGENTS.md sebagai panduan bagi coding agent agar menulis kode Next.js yang mutakhir.
Instalasi dengan CLI
Cara tercepat membuat aplikasi Next.js adalah menggunakan create-next-app, yang menyiapkan seluruh kebutuhan proyek secara otomatis. Saat instalasi, tersedia pilihan untuk memakai pengaturan default yang direkomendasikan, menggunakan kembali pengaturan sebelumnya, atau memilih customize settings. Pada pilihan terakhir, preferensi dapat diatur sendiri, meliputi penggunaan TypeScript, linter (ESLint atau Biome), React Compiler, Tailwind CSS, direktori src/, Cache Components, alias impor @/*, file AGENTS.md, serta fitur umpan balik agen yang dapat dinonaktifkan dengan experimental.agentFeedback: false. Setelah itu, folder proyek dibuat dan dependensi yang dibutuhkan dipasang.
Instalasi Manual
Pada cara manual, paket yang diperlukan dipasang terlebih dahulu, kemudian skrip ditambahkan ke file package.json. Skrip next dev menjalankan server pengembangan, next build membangun aplikasi untuk produksi, next start menjalankan server produksi, dan eslint menjalankan ESLint. Turbopack kini menjadi bundler default, sedangkan Webpack dapat digunakan melalui next dev --webpack atau next build --webpack.


## Attribute:
Direktori app
Next.js menggunakan perutean berbasis sistem file, sehingga rute ditentukan oleh susunan file. Di dalam folder app, dibuat file layout.tsx sebagai root layout yang wajib ada dan harus memuat tag <html> dan <body>. Halaman beranda dibuat pada app/page.tsx. Keduanya dirender ketika pengguna membuka root aplikasi (/).
Folder public (Opsional)
Folder public di root proyek digunakan untuk menyimpan aset statis seperti gambar dan font. File di dalamnya dapat diakses mulai dari URL dasar (/), misalnya public/profile.png dirujuk sebagai /profile.png.
Impor Absolut dan Alias Jalur Modul
Next.js mendukung opsi paths dan baseUrl pada tsconfig.json dan jsconfig.json agar direktori proyek dapat diberi alias sehingga impor modul lebih ringkas. Opsi baseUrl digunakan untuk impor absolut, sedangkan paths untuk alias jalur modul, misalnya memetakan @/components/* ke components/*. Setiap paths bersifat relatif terhadap lokasi baseUrl.

## Example
### code snipet 1
**code 1 : Membuat Home Page Kinokuniya**
```tsx
export default function Page() {
  return (
    <main>
      <h1>Selamat Datang di Kinokuniya</h1>
      <p>Temukan berbagai koleksi buku pilihan terbaik.</p>
    </main>
  )
}
```

### code snipet 2
**code 2 : Root Layout Kinokuniya**
```tsx
export const metadata = {
  title: 'Kinokuniya',
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="id">
      <body>{children}</body>
    </html>
  )
}
```

### code snipet 3
**code 3 : Menampilkan Gambar dari Folder Publik (Kinokuniya)**
```tsx
import Image from 'next/image'

export default function Page() {
  return (
    <main>
      <h1>Sampul Buku</h1>
      <Image alt="Sampul Buku Kinokuniya" height="{150}" src="/book-cover.png" width="{150}"/>
    </main>
  )
}
```

### code snipet 4
**code 4 : Home Page Navigasi ke Halaman Lain Kinokuniya**
```tsx
import Link from 'next/link'

export default function Page() {
  return (
    <main>
      <h1>Beranda Kinokuniya</h1>
      <p>Pilih menu di bawah untuk menjelajahi koleksi buku:</p>
      <Link href="/shop">Buka Halaman Buku</Link>
    </main>
  )
}
```

### code snipet 1
**code 5 : Menampilkan Audio dari Folder Publik**
```tsx
export default function Page() {
  return <audio src="/audiobook-preview.mp3" controls />
}
```

## Security and Privacy:
Memperbarui Aplikasi Next.js
Next.js sebaiknya selalu diperbarui karena setiap rilis membawa patch keamanan, perbaikan bug, optimasi kinerja, dan fitur baru. Pembaruan rutin juga membuat setiap perubahan tetap kecil, dan prosesnya dilakukan dengan perintah upgrade. Dokumentasi di node_modules/next/dist/docs/ dalam paket next turut diperbarui, sehingga AI coding agent bekerja berdasarkan versi yang terpasang, bukan data pelatihannya.
Agar coding agent melakukan sekaligus memverifikasi peningkatan versi, digunakan perintah npx next@canary upgrade --agent=latest. Panduan versi dan langkah manual tersedia di bagian Upgrading, sedangkan fitur yang belum dirilis stabil dapat dilihat di dokumen pratinjau.

## Technical Summary:
Menjalankan Server Pengembangan
Server dijalankan dengan npm run dev, lalu aplikasi dibuka di localhost:3000. Perubahan pada file app/page.tsx akan terlihat di browser setelah disimpan.
Menyiapkan TypeScript
Dukungan TypeScript sudah tersedia secara bawaan. Setelah nama file diubah menjadi .ts atau .tsx dan next dev dijalankan, Next.js otomatis memasang dependensi serta menambahkan file tsconfig.json dengan konfigurasi yang direkomendasikan. Next.js juga menyertakan plugin TypeScript dan pemeriksa tipe untuk VS Code maupun editor lain. Di VS Code, plugin diaktifkan dengan membuka command palette (Ctrl/⌘ + Shift + P), mencari TypeScript: Select TypeScript Version, lalu memilih Use Workspace Version.
Menyiapkan Editor
Konvensi nama file App Router, seperti page.tsx, layout.tsx, dan route.ts, membuat editor mudah dipenuhi tab bernama sama. Oleh karena itu, setiap tab sebaiknya diberi label folder induknya, misalnya blog/[id]. Pada VS Code 1.88+ atau Cursor, label editor kustom diatur di .vscode/settings.json. Pelabelan hingga dua folder mencegah rute dinamis seperti blog/[id]/page.tsx tampil dengan label [id] yang sama.
Menyiapkan Linting
Next.js mendukung linting dengan ESLint yang memiliki aturan lengkap, atau Biome yang merupakan linter sekaligus formatter cepat. Keduanya dijalankan melalui skrip di package.json. Proyek yang sebelumnya menggunakan next lint dapat dimigrasikan ke ESLint CLI dengan codemod. Untuk ESLint, disarankan membuat konfigurasi eksplisit eslint.config.mjs, meskipun format lama .eslintrc.* masih didukung.

## Spesifications:
Persyaratan Sistem dan Browser
Next.js memerlukan Node.js minimal versi 20.9 pada sistem operasi macOS, Windows (termasuk WSL), atau Linux. Browser modern didukung tanpa konfigurasi tambahan, yaitu Chrome 111+, Edge 111+, Firefox 111+, dan Safari 16.4+. Pengaturan polyfill dan penargetan browser tertentu dijelaskan pada panduan dukungan browser.

## Reference:
Vercel. (2026, December 4). Installation. Next.js. https://nextjs.org/docs/app/getting-started/installation
