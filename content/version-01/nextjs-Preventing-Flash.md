---
date: 2026-12-28T09:00:00+07:00
title: "Preventing Flash Before Hydration"
group: "nextjs"
sorts: 4
terms: "programing"
owner: Ahlaa umniyyati
description: "Panduan mencegah kedipan tampilan sebelum hydration pada Next.js, termasuk pengelolaan stylesheet, font, dan state yang hanya tersedia di sisi client."
---

## General

Preventing Flash merupakan panduan untuk mencegah perubahan tampilan yang terlihat oleh pengguna ketika halaman pertama kali dimuat. Salah satu masalah yang dibahas adalah **Flash of Unstyled Content (FOUC)**, yaitu kondisi ketika browser menampilkan halaman sebelum stylesheet atau nilai yang dibutuhkan halaman tersedia. Masalah serupa pada font disebut **Flash of Unstyled Text (FOUT)**, yaitu ketika teks pertama kali tampil menggunakan font cadangan lalu berganti setelah font web selesai dimuat.

Next.js menangani FOUC dari CSS yang diimpor dan mengurangi FOUT ketika font dimuat menggunakan `next/font`. Namun, nilai yang hanya tersedia di browser, seperti locale, zona waktu, tema, dan preferensi yang disimpan pengguna, tidak tersedia saat server melakukan rendering.

Untuk menghindari perubahan tampilan setelah halaman terlihat, Next.js dapat menggunakan inline script yang dijalankan secara sinkron ketika browser membaca HTML. Script tersebut dapat memperbarui DOM sebelum tampilan pertama (*first paint*) sehingga nilai yang ditampilkan sudah sesuai dengan preferensi browser atau pengguna.

## Attribute

Beberapa karakteristik dan mekanisme utama dalam panduan Preventing Flash adalah:

1. **Stylesheet:** Ketika CSS diimpor, Next.js menambahkan tag `<link rel="stylesheet">` ke bagian `<head>` dari HTML hasil rendering server. Browser menunggu stylesheet tersebut selesai dimuat sebelum menampilkan halaman.
2. **CSS-in-JS:** Library yang membuat aturan CSS saat komponen di-render perlu mengumpulkan aturan tersebut dalam *style registry* dan menyisipkannya menggunakan `useServerInsertedHTML` agar aturan CSS tersedia pada HTML hasil rendering server.
3. **Font Optimization:** `next/font` menyajikan file font bersama aset statis, melakukan preload pada rute yang menggunakannya, dan membuat font cadangan dengan ukuran yang disesuaikan dengan font web.
4. **Client-Only State:** Preferensi pengguna, pengaturan browser, dan penyimpanan sisi client tidak tersedia ketika server melakukan rendering. Contohnya adalah locale, zona waktu, tema, serta interaksi yang disimpan.
5. **Inline Script:** Script yang dijalankan saat browser membaca HTML dapat mengubah DOM sebelum tampilan pertama, sehingga mengurangi kedipan akibat perubahan nilai setelah hydration.
6. **Hydration Warning:** `suppressHydrationWarning` digunakan pada elemen yang teks atau atributnya telah diubah sebelum React melakukan hydration agar React menerima isi DOM tersebut.
7. **Reusable Component:** `useId` dapat menghasilkan ID unik dan stabil untuk setiap komponen. Pola ini digunakan bersama `InlineScript` agar pemformatan tanggal bisa berjalan pada pemuatan halaman penuh maupun navigasi di sisi client.
8. **Penyimpanan Preferensi:** `localStorage` dan cookie dapat digunakan untuk menyimpan preferensi pengguna. Nilai tersebut dapat dibaca oleh inline script sebelum browser menampilkan halaman.
9. **Sinkronisasi State React:** Jika Client Component mengelola interaksi, state awal React perlu membaca sumber data yang sama dengan inline script agar state React sesuai dengan DOM.
10. **Development Mode:** React Strict Mode dapat me-mount ulang komponen ketika development. `useLayoutEffect` dapat digunakan untuk menerapkan kembali atribut yang sebelumnya diatur oleh inline script.
## Example

### Code Snippet 1 - Menampilkan Tanggal Jatuh Tempo Tagihan

Contoh ini menggunakan inline script untuk menyesuaikan format tanggal jatuh tempo tagihan berdasarkan pengaturan locale browser. Script dijalankan setelah elemen tanggal tersedia dan sebelum tampilan pertama.

```tsx
// app/billing/page.tsx

export default function Page() {
  const invoiceDueDate = '2026-08-15T00:00:00Z'

  return (
    <section>
      <h1>Informasi Tagihan</h1>
      <p id="invoice-due-date" suppressHydrationWarning>
        {new Date(invoiceDueDate).toLocaleDateString()}
      </p>
      <script
        dangerouslySetInnerHTML={{
          __html: `document.getElementById("invoice-due-date").textContent=new Date("${invoiceDueDate}").toLocaleDateString()`,
        }}
      />
    </section>
  )
}
```

### Code Snippet 2 - Komponen Tanggal Jadwal Kerja yang Dapat Digunakan Ulang

Contoh ini menggunakan `useId` dan komponen `InlineScript` untuk menampilkan tanggal jadwal kerja sesuai locale browser. Inline script menangani pemuatan halaman penuh, sedangkan Client Component menangani navigasi di sisi client.

```tsx
// app/components/shift-date.tsx

'use client'

import { useId } from 'react'

export function InlineScript({ html }: { html: string }) {
  return (
    <script
      type={typeof window === 'undefined' ? 'text/javascript' : 'text/plain'}
      suppressHydrationWarning
      dangerouslySetInnerHTML={{ __html: html }}
    />
  )
}

export function ShiftDate({ date }: { date: string }) {
  const id = useId()
  const options: Intl.DateTimeFormatOptions = {
    year: 'numeric',
    month: 'long',
    day: 'numeric',
  }

  return (
    <>
      <time id={id} dateTime={date} suppressHydrationWarning>
        {new Date(date).toLocaleDateString(undefined, options)}
      </time>
      <InlineScript
        html={`{var n=document.getElementById("${id}");if(n)n.textContent=new Date("${date}").toLocaleDateString(undefined,${JSON.stringify(options)})}`}
      />
    </>
  )
}
```

Komponen tersebut dapat dipanggil pada halaman jadwal kerja, misalnya:

```tsx
import { ShiftDate } from '@/app/components/shift-date'

export default function Page() {
  return (
    <section>
      <h1>Jadwal Kerja</h1>
      <p>Tanggal mulai:</p>
      <ShiftDate date="2026-07-20T09:00:00Z" />
    </section>
  )
}
```

### Code Snippet 3 - Menyimpan Preferensi Tata Letak Bacaan

Contoh ini menerapkan pola inline script dan `localStorage` untuk mengingat pilihan tata letak bacaan pengguna. Pengaturan tersebut diterapkan pada elemen `<html>` sebelum browser menampilkan halaman.

```tsx
// app/layout.tsx

export default function RootLayout({ children }: LayoutProps<'/'>) {
  return (
    <html lang="id" data-reading-layout="comfortable" suppressHydrationWarning>
      <head>
        <script
          dangerouslySetInnerHTML={{
            __html: `(function(){try{var layout=localStorage.getItem("reading-layout");if(layout)document.documentElement.setAttribute("data-reading-layout",layout)}catch(e){}})()`,
          }}
        />
      </head>
      <body>{children}</body>
    </html>
  )
}
```

Aturan CSS dapat menyesuaikan jarak dan tinggi baris berdasarkan preferensi yang tersimpan:

```css
/* app/globals.css */

[data-reading-layout='comfortable'] {
  --reading-line-height: 1.8;
  --paragraph-space: 1rem;
}

[data-reading-layout='compact'] {
  --reading-line-height: 1.4;
  --paragraph-space: 0.5rem;
}

.article-body {
  line-height: var(--reading-line-height);
}

.article-body p {
  margin-block-end: var(--paragraph-space);
}
```

### Code Snippet 4 - Menyimpan Preferensi Kontras Tampilan melalui Cookie

Contoh ini mengadaptasi mekanisme pembacaan cookie melalui inline script. Preferensi kontras tampilan dibaca sebelum halaman digambar sehingga tampilan awal dapat mengikuti pilihan pengguna tanpa harus menunggu proses hydration.

```tsx
// app/layout.tsx

export default function RootLayout({ children }: LayoutProps<'/'>) {
  return (
    <html lang="id" data-contrast="standard" suppressHydrationWarning>
      <head>
        <script
          dangerouslySetInnerHTML={{
            __html: `(function(){try{var m=document.cookie.match(/(?:^|; )display-contrast=([^;]*)/);if(m)document.documentElement.setAttribute("data-contrast",decodeURIComponent(m[1]))}catch(e){}})()`,
          }}
        />
      </head>
      <body>{children}</body>
    </html>
  )
}
```

Aturan CSS dan proses penyimpanan pilihan kontras dapat dibuat seperti berikut:

```css
/* app/globals.css */

[data-contrast='standard'] {
  --text-color: #333333;
  --background-color: #ffffff;
}

[data-contrast='high'] {
  --text-color: #000000;
  --background-color: #ffffff;
}
```

```ts
const contrast = 'high'

document.documentElement.setAttribute('data-contrast', contrast)
document.cookie = `display-contrast=${encodeURIComponent(contrast)}; path=/; max-age=31536000; SameSite=Lax`
```

### Code Snippet 5 - Mengingat Tampilan Laporan yang Terakhir Dipilih

Contoh ini menggunakan inline script dan lazy `useState` initializer untuk menyamakan tampilan DOM dengan state React. Pengguna dapat memilih tampilan laporan mingguan, bulanan, atau tahunan. Pilihan terakhir disimpan pada `localStorage` dan diterapkan sebelum tampilan pertama.

Komponen ini menggunakan helper `InlineScript` dari Code Snippet 2.

```tsx
// app/components/report-switcher.tsx

'use client'

import { useCallback, useState } from 'react'
import { InlineScript } from './shift-date'

const STORAGE_KEY = 'report-period'

const periods = [
  {
    id: 'weekly',
    title: 'Laporan Mingguan',
    content: 'Ringkasan data laporan dalam periode mingguan.',
  },
  {
    id: 'monthly',
    title: 'Laporan Bulanan',
    content: 'Ringkasan data laporan dalam periode bulanan.',
  },
  {
    id: 'yearly',
    title: 'Laporan Tahunan',
    content: 'Ringkasan data laporan dalam periode tahunan.',
  },
]

const DEFAULT_ID = periods[0].id
const PERIOD_IDS = periods.map((period) => period.id)

export function ReportSwitcher() {
  const [activeId, setActiveId] = useState(() => {
    if (typeof window === 'undefined') return DEFAULT_ID

    const saved = localStorage.getItem(STORAGE_KEY)
    return saved && PERIOD_IDS.includes(saved) ? saved : DEFAULT_ID
  })

  const handleSelect = useCallback((id: string) => {
    setActiveId(id)
    localStorage.setItem(STORAGE_KEY, id)
  }, [])

  return (
    <div id="report-switcher" data-active={activeId} suppressHydrationWarning>
      <div role="group" aria-label="Pilih periode laporan">
        {periods.map((period) => (
          <button
            key={period.id}
            id={`report-button-${period.id}`}
            type="button"
            aria-pressed={activeId === period.id}
            suppressHydrationWarning
            onClick={() => handleSelect(period.id)}
          >
            {period.title}
          </button>
        ))}
      </div>

      {periods.map((period) => (
        <section key={period.id} data-report-panel={period.id}>
          <h2>{period.title}</h2>
          <p>{period.content}</p>
        </section>
      ))}

      <InlineScript
        html={`{var id=localStorage.getItem("${STORAGE_KEY}")??"${DEFAULT_ID}";if(!${JSON.stringify(PERIOD_IDS)}.includes(id))id="${DEFAULT_ID}";var root=document.getElementById("report-switcher");if(root)root.setAttribute("data-active",id);${JSON.stringify(PERIOD_IDS)}.forEach(function(s){var b=document.getElementById("report-button-"+s);if(b)b.setAttribute("aria-pressed",s===id?"true":"false")})}`}
      />
    </div>
  )
}
```

Panel laporan ditampilkan berdasarkan nilai `data-active` pada elemen utama:

```css
/* app/globals.css */

#report-switcher [data-report-panel] {
  display: none;
}

#report-switcher[data-active='weekly'] [data-report-panel='weekly'],
#report-switcher[data-active='monthly'] [data-report-panel='monthly'],
#report-switcher[data-active='yearly'] [data-report-panel='yearly'] {
  display: block;
}
```

## Security and Privacy

Beberapa hal yang perlu diperhatikan ketika menerapkan teknik dalam panduan ini adalah:

1. **Content Security Policy (CSP):** Inline script yang menggunakan `dangerouslySetInnerHTML` dapat diblokir oleh Content Security Policy ketat yang tidak mengizinkan `'unsafe-inline'`. Jika aplikasi menggunakan CSP, script perlu diberi `nonce` yang sesuai dengan kebijakan tersebut.
2. **Akses localStorage:** Akses ke `localStorage` dapat gagal atau tidak tersedia pada kondisi tertentu. Karena itu, pola script pada dokumentasi menggunakan `try/catch` agar kegagalan membaca penyimpanan tidak menghentikan proses pemuatan halaman.
3. **Penggunaan Cookie:** Contoh penyimpanan preferensi menggunakan atribut `path`, `max-age`, dan `SameSite=Lax` ketika menetapkan cookie.
4. **Konsistensi DOM dan React:** Inline script yang mengubah DOM perlu disertai penanganan hydration yang sesuai. `suppressHydrationWarning` digunakan pada elemen yang memang diubah sebelum hydration agar React menerima isi DOM tersebut.
5. **Pengelolaan Font:** Jika aplikasi menggunakan CDN atau reverse proxy, pastikan header cache font diteruskan agar browser dapat menggunakan kembali file font pada kunjungan berikutnya.

## Technical Summary

Preventing Flash bekerja dengan memastikan bahwa aset dan nilai yang diperlukan halaman tersedia sebelum browser menampilkan tampilan awal.

**1. Stylesheet dan CSS-in-JS**

- Next.js menambahkan stylesheet yang diimpor ke bagian `<head>` pada HTML hasil rendering server.
- Browser menunggu stylesheet selesai dimuat sebelum melakukan paint.
- CSS-in-JS perlu menggunakan style registry dan `useServerInsertedHTML` agar aturan CSS ikut dimasukkan ke HTML dari server.

**2. Font**

- `next/font` menyajikan font bersama aset statis aplikasi.
- File font di-preload untuk rute yang menggunakannya.
- Font cadangan dibuat dengan ukuran yang disesuaikan dengan font web.
- Nilai `display` bawaan adalah `swap`, sehingga teks tetap dapat dibaca selama font web dimuat.

**3. Client-Only State**

- Server tidak dapat membaca preferensi yang hanya tersedia di browser saat rendering.
- Jika nilai server dan client berbeda, hydration dapat menghasilkan error.
- `useEffect` dapat menghindari perbedaan saat hydration, tetapi perubahan setelah paint dapat menimbulkan kedipan.
- Inline script dapat mengubah DOM secara sinkron sebelum tampilan pertama.

**4. Tanggal dan Locale**

- `toLocaleDateString()` dan `Intl.DateTimeFormat` menggunakan pengaturan locale dan zona waktu lingkungan tempat kode dijalankan.
- Inline script dapat memperbarui tanggal berdasarkan locale browser sebelum React melakukan hydration.
- `suppressHydrationWarning` digunakan untuk menerima nilai DOM yang sudah diperbarui.
- `useId` membantu membuat komponen tanggal yang dapat digunakan kembali pada beberapa bagian halaman.

**5. Preferensi Tampilan**

- Preferensi yang disimpan di `localStorage` dapat dibaca oleh inline script sebelum paint.
- Preferensi yang disimpan dalam cookie juga dapat dibaca melalui inline script.
- Pembacaan cookie langsung pada root layout dapat membuat aplikasi tidak lagi dapat di-prerender secara statis. Karena itu, materi menjelaskan penggunaan inline script untuk menjaga halaman tetap menggunakan nilai default statis sebelum preferensi diterapkan.

**6. Sinkronisasi dengan React**

- State awal React harus membaca sumber yang sama dengan inline script.
- Lazy `useState` initializer dapat digunakan untuk membaca nilai awal dari `localStorage`.
- Dalam development, React Strict Mode dapat me-mount ulang komponen dan menghapus atribut yang sebelumnya dipasang script. `useLayoutEffect` dapat menerapkan kembali atribut sebelum paint.

## Spesifications

| Komponen | Spesifikasi atau Fungsi |
|---|---|
| Framework | Next.js dengan App Router |
| Rendering | Server-side rendering dan hydration pada Client Component |
| FOUC | Flash of Unstyled Content |
| FOUT | Flash of Unstyled Text |
| Stylesheet | Tag `<link rel="stylesheet">` pada bagian `<head>` |
| CSS-in-JS | Style registry dan `useServerInsertedHTML` |
| Font | `next/font`, preload, dan fallback font yang disesuaikan |
| Font Display | `swap` sebagai nilai bawaan |
| Font Cache Header | `public, max-age=31536000, immutable` |
| Penyimpanan Preferensi | `localStorage` atau cookie |
| Inline Script | Script melalui `dangerouslySetInnerHTML` |
| Hydration | `suppressHydrationWarning` |
| ID Komponen | `useId` |
| State React | `useState` dan lazy state initializer |
| Callback State | `useCallback` |
| Perbaikan saat Development | `useLayoutEffect` |
| Keamanan Inline Script | Content Security Policy dan `nonce` |
| Elemen Tanggal | `<time>` dengan atribut `dateTime` |

## Compability

| Teknologi atau Kondisi | Mekanisme yang Digunakan | Keterangan Kompatibilitas |
|---|---|---|
| Next.js dengan CSS yang diimpor | Stylesheet ditambahkan ke `<head>` pada HTML hasil rendering server. | Browser menunggu stylesheet sebelum menampilkan halaman. |
| Library CSS-in-JS | Style registry dan `useServerInsertedHTML`. | Aturan CSS dapat dimasukkan ke HTML hasil rendering server. |
| `next/font` | Preload font, penyajian bersama aset statis, dan fallback font. | Mengurangi pergantian font yang terlihat ketika font web dimuat. |
| Browser dengan `localStorage` | Inline script membaca preferensi sebelum paint. | Digunakan untuk nilai yang hanya tersedia di sisi client. Script perlu menangani kondisi ketika penyimpanan tidak tersedia. |
| Cookie | Inline script membaca cookie dari `document.cookie`. | Dapat digunakan untuk menerapkan preferensi sebelum paint tanpa membaca cookie pada root layout saat rendering server. |
| React Client Component | `useId`, `useState`, `useCallback`, dan `suppressHydrationWarning`. | Digunakan untuk membuat komponen yang dapat menangani nilai client dan menyelaraskan state dengan DOM. |
| Navigasi halaman penuh | Inline script berjalan ketika browser membaca HTML. | Dapat memperbarui nilai sebelum tampilan awal. |
| Navigasi sisi client | Client Component menjalankan pemformatan berdasarkan nilai browser. | Komponen tanggal yang dapat digunakan kembali menangani navigasi sisi client karena script yang disisipkan lewat perubahan DOM tidak dijalankan ulang. |
| Content Security Policy ketat | `nonce` pada inline script. | Inline script dapat diblokir jika kebijakan tidak mengizinkan `'unsafe-inline'`. |
| Development dengan React Strict Mode | `useLayoutEffect`. | Dapat menerapkan kembali atribut yang terhapus ketika komponen di-mount ulang. |

## Reference

Vercel. (2026, December 15). *How to prevent flash before hydration*. Next.js Documentation. https://nextjs.org/docs/app/guides/preventing-flash-before-hydration

