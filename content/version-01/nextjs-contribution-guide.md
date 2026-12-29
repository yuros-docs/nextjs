```
date: 2026-12-27T09:00:00+07:00
title: Contribution Guide
group: Next.js Architecture
sorts: 64
terms: programing
owner: Shafiyyah Az Zahra
description: A guide on how to edit and contribute to Next.js documentation.
```

## General

Docs Contribution Guide merupakan panduan yang menjelaskan cara berkontribusi dan mengedit dokumentasi Next.js. Panduan ini memberikan kesempatan kepada anggota komunitas untuk membantu meningkatkan kualitas dokumentasi melalui perbaikan kesalahan penulisan, penyempurnaan penjelasan materi, maupun penambahan topik yang belum dibahas.

### Alasan untuk Berkontribusi

Berkontribusi pada dokumentasi merupakan salah satu cara bagi pemula untuk mulai terlibat dalam proyek *open-source*. Bagi pengembang berpengalaman, kontribusi menjadi kesempatan untuk memperjelas topik yang kompleks dan berbagi pengetahuan dengan komunitas.

### Cara untuk Berkontribusi

Konten dokumentasi Next.js tersedia dalam repositori Next.js. Kontributor dapat mengedit file secara langsung melalui GitHub atau melakukan *clone* repositori untuk mengedit file secara lokal.

### GitHub Workflow

Kontributor yang belum terbiasa menggunakan GitHub disarankan mempelajari GitHub Open Source Guide. Panduan tersebut menjelaskan proses *fork* repositori, pembuatan *branch*, dan pengiriman *pull request*.

Kode dasar dokumentasi berada dalam repositori privat yang disinkronkan dengan repositori publik Next.js. Oleh karena itu, dokumentasi tidak dapat dipratinjau secara lokal. Perubahan akan terlihat di `nextjs.org` setelah *pull request* digabungkan.

### Writing MDX

Dokumentasi Next.js ditulis menggunakan MDX, yaitu format Markdown yang mendukung sintaks JSX. Format ini memungkinkan penggunaan komponen React di dalam dokumentasi. Untuk mempelajari sintaks Markdown, kontributor dapat menggunakan GitHub Markdown Guide.

### VSCode

VSCode menyediakan fitur pratinjau Markdown bawaan untuk melihat hasil perubahan secara lokal. Agar file MDX dapat dipratinjau, kontributor perlu mengatur asosiasi file MDX sebagai Markdown melalui konfigurasi VSCode.

Ekstensi yang direkomendasikan:

* **MDX**: Menyediakan IntelliSense dan *syntax highlighting* untuk file MDX.
* **Prettier**: Memformat file MDX secara otomatis ketika disimpan.

### Review Process

Setelah *pull request* dikirimkan, tim Next.js atau Developer Experience akan meninjau perubahan, memberikan masukan, dan menggabungkan *pull request* setelah dianggap siap. Pertanyaan atau permintaan bantuan dapat disampaikan melalui kolom komentar pada *pull request*.

Sebelum mengirimkan *pull request*, kontributor disarankan menjalankan perintah `pnpm prettier-fix` untuk memformat dokumentasi menggunakan Prettier.

### File Structure

Dokumentasi menggunakan sistem perutean berbasis struktur file (*file-system routing*). Setiap folder dan file di dalam direktori `/docs` mewakili segmen rute yang digunakan untuk membentuk URL, navigasi, dan *breadcrumbs*.
Secara default, item navigasi diurutkan berdasarkan abjad. Urutan tersebut dapat diubah dengan menambahkan angka dua digit di awal nama folder atau file.
Penggunaan *file-system routing* dipilih karena dianggap lebih sesuai dengan struktur navigasi dokumentasi dibandingkan file *manifest* yang berpotensi tidak sesuai lagi dengan struktur file sebenarnya.
Pencarian halaman dapat dilakukan melalui fitur pencarian VSCode dengan menekan `⌘ + P` pada Mac atau `Ctrl + P` pada Windows, kemudian memasukkan *slug* halaman yang ingin dicari.

### App and Pages Docs

Dokumentasi App Router dan Pages Router ditempatkan pada bagian terpisah karena sebagian besar fiturnya memiliki perbedaan yang cukup besar. Namun, beberapa fitur digunakan bersama oleh keduanya.

### Shared Pages (Halaman Bersama)

Untuk menghindari duplikasi konten dan risiko ketidaksesuaian konten, kami menggunakan field `source` untuk mengambil konten dari satu halaman ke halaman lainnya. Sebagai contoh, komponen `<Link>` memiliki perilaku yang hampir sama di App dan Pages. Daripada menggandakan konten, kita dapat mengambil konten dari `app/.../link.mdx` ke dalam `pages/.../link.mdx`:

```mdx filename="app/.../link.mdx"
---
title: <Link>
description: API reference for the <Link> component.
---
This API reference will help you understand how to use the props
and configuration options available for the Link Component.
```

```mdx filename="pages/.../link.mdx"
---
title: <Link>
description: API reference for the <Link> component.
source: app/api-reference/components/link
---
{/* DO NOT EDIT THIS PAGE. */}
{/* The content of this page is pulled from the source above. */}
```

Dengan demikian, pengguna cukup mengedit konten di satu tempat agar perubahan tersebut diterapkan pada kedua bagian dokumentasi.

### Shared Content (Konten Bersama)

Pada halaman bersama, terkadang terdapat konten yang secara khusus ditujukan untuk App Router atau Pages Router. Sebagai contoh, komponen `<Link>` memiliki properti `shallow` yang hanya tersedia di Pages, tetapi tidak tersedia di App.

Untuk memastikan konten hanya ditampilkan pada router yang sesuai, pengguna dapat membungkus blok konten menggunakan komponen `<AppOnly>` atau `<PagesOnly>`:

```mdx filename="app/.../link.mdx"
This content is shared between App and Pages.

<PagesOnly>
This content will only be shown on the Pages docs.
</PagesOnly>

This content is shared between App and Pages.
```

### Code Blocks (Blok Kode)

Blok kode harus berisi contoh kerja minimum (*minimum working example*) yang dapat disalin dan ditempel. Artinya, kode tersebut harus dapat dijalankan tanpa konfigurasi tambahan apa pun.

Sebagai contoh, jika menampilkan cara menggunakan komponen `<Link>`, sertakan pernyataan `import` dan komponen `<Link>` itu sendiri.

```tsx filename="app/page.tsx"
import Link from 'next/link'

export default function Page() {
  return <Link href="/about">About</Link>
}
```

Selalu jalankan contoh kode secara lokal sebelum melakukan commit. Hal ini bertujuan untuk memastikan bahwa kode tersebut sudah diperbarui dan berfungsi dengan baik.

### Language and Filename (Bahasa dan Nama File)

Blok kode harus memiliki header yang mencantumkan bahasa pemrograman dan nama file. Sebagai contoh:

````mdx filename="code-example.mdx"
```tsx filename="app/page.tsx"
export default function Page() {
  return <h1>Hello, Next.js!</h1>
}
```
````

Untuk perintah CLI, gunakan properti `package` agar perintah dapat ditampilkan untuk setiap *package manager*:

````mdx filename="code-example.mdx"
```bash package="pnpm"
pnpm create next-app
```

```bash package="npm"
npx create-next-app@latest
```

```bash package="yarn"
yarn create next-app
```

```bash package="bun"
bun create next-app
```
````

Sebagian besar contoh dalam dokumentasi ditulis menggunakan TSX dan JSX, sedangkan beberapa lainnya menggunakan Bash. Namun, pengguna dapat menggunakan bahasa apa pun yang didukung. Berikut adalah daftar lengkapnya.

Saat menulis blok kode JavaScript digunakan kombinasi bahasa dan ekstensi berikut:

| Bahasa | Ekstensi |
| --- | --- |
| File JavaScript dengan kode JSX | `.js` |
| File JavaScript tanpa JSX | `.js` |
| File TypeScript dengan JSX | `.tsx` |
| File TypeScript tanpa JSX | `.ts` |

### TS and JS Switcher (Pengalih TS dan JS)

Tambahkan pengalih bahasa untuk beralih antara TypeScript dan JavaScript. Blok kode harus menampilkan TypeScript terlebih dahulu, kemudian versi JavaScript untuk mengakomodasi pengguna.

Saat ini, contoh TS dan JS ditulis secara berurutan dan dihubungkan menggunakan properti `switcher`:

````mdx filename="code-example.mdx"
```tsx filename="app/page.tsx" switcher
```

```jsx filename="app/page.js" switcher
```
````

### Line Highlighting (Penyorotan Baris)

Baris kode dapat diberi sorotan. Fitur ini berguna untuk menarik perhatian pada bagian tertentu dari kode. Kita dapat menyorot baris dengan memberikan nomor pada properti `highlight`.

**Satu Baris: `highlight={1}`**

```tsx filename="app/page.tsx" highlight={1}
import Link from 'next/link'

export default function Page() {
  return <Link href="/about">About</Link>
}
```

**Beberapa Baris: `highlight={1,3}`**

```tsx filename="app/page.tsx" highlight={1,3}
import Link from 'next/link'

export default function Page() {
  return <Link href="/about">About</Link>
}
```

**Rentang Baris: `highlight={1-5}`**

```tsx filename="app/page.tsx" highlight={1-5}
import Link from 'next/link'

export default function Page() {
  return <Link href="/about">About</Link>
}
```

## Icons (Ikon)

Ikon berikut tersedia untuk digunakan dalam dokumentasi:

```mdx filename="mdx-icon.mdx"
<Check size="{18}"/>
<Cross size="{18}"/>
```

**Output:**
Ikon yang ditampilkan adalah ikon centang dan silang.

## Notes (Catatan)

Untuk informasi yang penting tetapi tidak bersifat kritis, gunakan catatan (*notes*). Catatan merupakan cara yang baik untuk menambahkan informasi tanpa mengalihkan perhatian pengguna dari konten utama.

```mdx filename="notes.mdx"
```

### Related Links (Tautan Terkait)

**Related Links** membantu mengarahkan perjalanan belajar pengguna dengan menambahkan tautan ke langkah selanjutnya yang relevan.

* Tautan akan ditampilkan dalam bentuk kartu di bawah konten utama halaman.
* Tautan akan dibuat secara otomatis untuk halaman yang memiliki halaman turunan (*child pages*).
* Buat tautan terkait menggunakan field `related` dalam metadata halaman.

```mdx filename="example.mdx"
---
related:
  description: Pelajari cara memulai dengan cepat menggunakan aplikasi pertama Anda.
  links:
    - app/building-your-application/routing/defining-routes
    - app/building-your-application/data-fetching
    - app/api-reference/file-conventions/page
---
```

### Notes

Notes atau catatan digunakan untuk menyampaikan informasi tambahan yang penting tanpa mengalihkan perhatian pembaca dari pembahasan utama. Catatan dapat terdiri dari satu baris maupun beberapa baris.

### Diagrams

Diagram digunakan untuk menjelaskan konsep yang kompleks. Dokumentasi Next.js menggunakan Figma untuk membuat diagram berdasarkan panduan desain Vercel.

Diagram disimpan di dalam folder `/public` pada situs Next.js yang bersifat privat. Jika ingin memperbarui atau menambahkan diagram, kontributor perlu membuat GitHub *issue* dan menyertakan ide yang ingin disampaikan.

### Custom Components and HTML

Dokumentasi menyediakan beberapa komponen React yang dapat digunakan, yaitu:

* `<Image />`
* `<PagesOnly />`
* `<AppOnly />`
* `<Cross />`
* `<Check />`

Penggunaan HTML secara langsung dalam dokumentasi tidak diperbolehkan, kecuali tag `<details>`. Usulan komponen baru dapat diajukan melalui GitHub *issue*.

---

### Style Guide

**Style Guide** berisi pedoman penulisan dokumentasi agar konten tetap jelas, ringkas, dan konsisten.

### Page Templates

Tidak ada template halaman yang harus diikuti secara ketat. Namun, beberapa bagian yang umum digunakan meliputi:

* **Overview**: Menjelaskan fitur dan kegunaannya, kemudian menyertakan contoh kode atau referensi API.
* **Convention**: Menjelaskan aturan atau konvensi tertentu yang dimiliki fitur.
* **Examples**: Menampilkan cara penggunaan fitur dalam berbagai kebutuhan.
* **API Tables**: Menyediakan tabel ringkasan dan tautan menuju bagian tertentu pada halaman API jika memungkinkan.
* **Next Steps (Related Links)**: Menyediakan tautan ke halaman terkait untuk membantu proses pembelajaran.

### Page Types

Halaman dokumentasi dibagi menjadi dua kategori:

* **Conceptual**: Menjelaskan konsep atau fitur secara lebih lengkap. Biasanya terdapat pada bagian *Building Your Application*.
* **Reference**: Menjelaskan API tertentu secara lebih singkat dan spesifik. Biasanya terdapat pada bagian *API Reference*.

### Voice

Panduan gaya bahasa dan penulisan meliputi:

* Menggunakan kalimat yang jelas dan ringkas serta menghindari pembahasan di luar topik.
* Mengganti kata-kata rumit dengan kata yang lebih sederhana.
* Menghindari penggunaan kata yang ambigu.
* Mengutamakan kalimat aktif daripada kalimat pasif.
* Menghindari kata subjektif seperti *easy*, *quick*, *simple*, dan *just*.
* Menghindari kata-kata negatif yang dapat membuat pembaca merasa kurang nyaman.
* Menggunakan sudut pandang orang kedua (*you*/*your*) agar tulisan terasa lebih personal.
* Menggunakan bahasa yang netral gender.
* Memastikan setiap contoh kode memiliki format yang benar dan dapat dijalankan.

## Attribute

### Metadata (Required Fields)
| Kolom | Deskripsi |
| :--- | :--- |
| `title` | Judul halaman dalam format `<h1>`, yang digunakan untuk keperluan SEO dan gambar OG (Open Graph). |
| `description` | Deskripsi halaman yang digunakan dalam tag `<meta name="description">` untuk keperluan SEO. |

Contoh kode:
```ts
title: Page Title
description: Page Description

```

### Metadata (Optional Fields)
| Kolom | Deskripsi |
| :--- | :--- |
| `nav_title` | Mengganti judul halaman yang ditampilkan pada navigasi. Jika tidak diisi, sistem menggunakan nilai dari kolom `title`. |
| `source` | Mengambil konten dari halaman bersama (shared page). |
| `related` | Daftar halaman terkait yang ditampilkan di bagian bawah dokumen dalam bentuk kartu. |
| `version` | Menunjukkan tahap pengembangan, misalnya `experimental`, `legacy`, `unstable`, atau `RC`. |

Contoh kode:
```ts

nav_title: Nav Item Title
source: app/building-your-application/optimizing/images
related:
  description: See the image component API reference.
  links:
    - app/api-reference/components/image
version: experimental

```

### Related Links (Nested Fields)
| Field | Wajib? | Deskripsi |
| :--- | :--- | :--- |
| `title` | Opsional | Judul daftar kartu. Secara default, judulnya adalah Next Steps. |
| `description` | Opsional | Deskripsi dari daftar kartu. |
| `links` | Wajib | Daftar tautan menuju halaman dokumentasi lainnya (jalur URL relatif tanpa garis miring di awal). |

### Custom Components and HTML
- Komponen React yang tersedia: `<Image />` (`next/image`), `<PagesOnly />`, `<AppOnly />`, `<Cross />`, dan `<Check />`.
- Penggunaan HTML secara langsung dalam dokumentasi tidak diperbolehkan, kecuali tag `<details>`.

### Code Blocks & Language
| Jenis File | Bahasa | Ekstensi |
| :--- | :--- | :--- |
| File JavaScript dengan kode JSX | ```` ```jsx ```` | `.js` |
| File JavaScript tanpa JSX | ```` ```js ```` | `.js` |
| File TypeScript dengan JSX | ```` ```tsx ```` | `.tsx` |
| File TypeScript tanpa JSX | ```` ```ts ```` | `.ts` |

- Properti blok kode: `filename`, `package` (`pnpm`, `npm`, `yarn`, `bun`), `switcher` (TypeScript terlebih dahulu, lalu JavaScript), dan `highlight` (misalnya `highlight={1}`, `highlight={1,3}`, `highlight={1-5}`).

## Example

### code snipet 1
Mengatur Metadata Halaman.
```ts
title: Getting Started
description: Learn how to get started with Next.js.
```

### code snipet 2
Mengatur metadata navigasi, sumber konten, dan tautan terkait.

```ts
nav_title: Image Guide
source: app/building-your-application/optimizing/images
related:
  description: Learn more about image optimization.
  links:
    - app/api-reference/components/image
version: experimental
```

### code snipet 3
Menggunakan Link untuk membuat navigasi antarhalaman.
```ts
import Link from 'next/link'

export default function Page() {
  return <Link href="/contact">Contact</Link>
}
```

### code snipet 4
Menggunakan switcher untuk beralih antara kode TypeScript dan JavaScript.
```ts
```tsx filename="app/page.tsx" switcher
export default function Page() {
  return <h1>Hello, Next.js!</h1>
}
```
```ts
```jsx filename="app/page.js" switcher
export default function Page() {
  return <h1>Hello, Next.js!</h1>
}
```

### code snipet 5
Menggunakan komponen Check dan Cross untuk menampilkan ikon.
```ts
<Check size={20} />
<Cross size={20} />
```

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak tersedia pada Contribution Guide.

## Technical Summary
Docs Contribution Guide menggunakan format MDX untuk menyusun dokumentasi Next.js dengan dukungan sintaks Markdown dan komponan React. Panduan ini mencakup struktur file berbasis sistem routing, pengaturan metadata, penggunaan kembali konten melalui source, pengelolaan code blocks, serta penerapan komponen khusus. Selain itu, panduan ini menjelaskan standar penulisan, pemformatan kode, dan alur kontribusi melalui Github.

## Spesifications
Informasi mengenai spesifikasi tidak tersedia pada Contribution Guide.

## Compability
Informasi mengenai kompatibilitas tidak tersedia pada Contribution Guide.

## Reference
Vercel. (2026). Contribution Guide. nextjs.org. Diakses 27 Desember 2026, dari https://nextjs.org/docs/community/contribution-guide
