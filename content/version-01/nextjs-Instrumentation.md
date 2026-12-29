---
date : "2026-12-28T21:21:00+07:00"
title: "Instrumentation di Next.js"
group: nextjs
sorts: 3
terms: "framework"
owner: "Artanti Widiastuti"
description: "Cara memasang pemantauan dan pencatatan log di Next.js dengan file instrumentation"
---

## General
*instrumentation* yaitu menambahkan kode pemantauan dan pencatatan (*logging*) ke dalam aplikasi yang berguna agar performa tetap terpantau dan jika tiba-tiba muncul masalah di produksi, dapat dengan mudah untuk melacaknya

Untuk menggunakannya, cukup buat file `instrumentation.ts` (atau `.js`) di **root proyek**, atau taruh di dalam `src`jika memakai folder itu. Hindari menaruh file ini di dalam folder `app` atau `pages`.

## Attribute

| Atribut | Fungsi |
| --- | --- |
| `register` | Dijalankan **satu kali** waktu instance server baru mulai hidup. Harus rampung dulu sebelum server mulai melayani request. Sifatnya opsional dan boleh async. |
| `onRequestError` | Dipakai untuk menangkap error di server supaya bisa dikirim ke layanan pemantauan. Opsional juga. |
| `process.env.NEXT_RUNTIME` | Menandai runtime apa yang sedang aktif: `nodejs` atau `edge`. |
| `err` | Error yang tertangkap, tipenya `unknown`. |
| `request` | Isinya informasi `path`, `method`, dan `headers`. |
| `context` | Menyimpan detail tambahan seperti `routerKind`, `routePath`, dan `routeType` (`render`, `route`, `action`, `proxy`). |

## Example

### code snippet 1: Catat waktu server menyala

Berguna  untuk mengecek kapan terakhir kali server restart. Taruh di `instrumentation.ts`.

```ts
export function logStartup() {
  console.log('[startup]', new Date().toISOString(), process.env.NEXT_RUNTIME)
}
```

### code snippet 2: Cek environment variable wajib

kalau ada env yang kelupaan diisi, langsung ketahuan begitu server hidup. Simpan di `instrumentation.ts`.

```ts
export function checkEnv(names: string[]) {
  const missing = names.filter((name) => !process.env[name])
  if (missing.length) console.warn('[env] belum diisi:', missing.join(', '))
}
```

### code snippet 3: Tracing dengan OpenTelemetry

Nama layanannya bisa disesuaikan sendiri lewat environment variable. Ada di `instrumentation.ts`.

```ts
import { registerOTel } from '@vercel/otel'

export function startTracing() {
  registerOTel(process.env.SERVICE_NAME ?? 'next-app')
}
```

### code snippet 4: Log error tanpa data sensitif

Disini header dan query string sengaja dilewati biar tidak ikut tercatat ke log. Simpan di `lib/log-error.ts`.

```ts
export function logError(err: unknown, path: string, routeType: string) {
  const entry = {
    message: err instanceof Error ? err.message : String(err),
    path: path.split('?')[0],
    routeType,
  }
  console.error(JSON.stringify(entry))
  return entry
}
```

### code snippet 5: Kirim error ke webhook

Dikasih batas waktu 3 detik,  kalau pengiriman gagal tidak memicu error baru. Letakkan di `lib/send-error.ts`.

```ts
export async function sendError(entry: object) {
  const url = process.env.ERROR_WEBHOOK_URL
  if (!url) return
  try {
    await fetch(url, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(entry),
      signal: AbortSignal.timeout(3000),
    })
  } catch {
    console.warn('[webhook] gagal mengirim')
  }
}
```

## Security and Privacy

- `request.headers` sering kali menyimpan cookie dan token. Jadi jangan kirim seluruh isinya mentah-mentah ke layanan pihak ketiga.
- Bagian query string pada `request.path` bisa saja memuat data sensitif, pastikan disaring dulu.
- Taruh API key layanan pemantauan di dalam environment variable.
- Sebelum aplikasi benar-benar dirilis, jangan lupa hapus rute yang tadi dipakai buat uji coba error.

## Technical Summary

- Cukup satu file dengan dua fungsi opsional: `register` dan `onRequestError`.
- Semua tugas async di dalam `onRequestError` wajib pakai `await`.
- Error dari Server Components kadang sudah diproses oleh React. Manfaatkan properti `digest` untuk mengenalinya.
- Karena `register` dipanggil di semua runtime, kode yang khusus untuk satu runtime perlu di-import secara bersyarat.
- Kalau memakai `pageExtensions`, nama file `instrumentation` juga harus disesuaikan.

## Spesifications

| Item | Keterangan |
| --- | --- |
| Nama file | `instrumentation.ts` atau `instrumentation.js` |
| Lokasi | Root proyek atau `src` |
| Runtime | Node.js dan Edge |
| Diuji dengan | Next.js 16.5.3 |

## Compability

| Versi atau teknologi | Keterangan |
| --- | --- |
| Next.js 13.2.0 | `instrumentation` mulai dikenalkan sebagai fitur eksperimental |
| Next.js 14.0.4 | Sudah mendapat dukungan Turbopack |
| Next.js 15.0.0 | Resmi stabil, sekaligus merilis `onRequestError` |
| App Router dan Pages Router | Keduanya didukung |
| OpenTelemetry | Didukung, salah satunya lewat `@vercel/otel` |

## Reference

- Vercel. (2026). *How to set up instrumentation*. Retrieved December 28,2026,from https://nextjs.org/docs/app/guides/instrumentation
- Vercel. (2026). *instrumentation.js*. Retrieved December 28,2026,from https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation
