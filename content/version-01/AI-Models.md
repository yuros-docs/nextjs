---
date: 2026-12-24T09:00:00+07:00
title: AI Models
group: Next.js
sorts: 10
terms: "programing"
owner: Nabila Aulia
description: Dokumentasi pemanggilan model AI, streaming respons, konfigurasi AI Gateway, pengujian endpoint, dan penggunaan model alternatif pada Next.js
---

## General

Next.js memungkinkan aplikasi terhubung dengan model AI melalui Route Handler yang berfungsi sebagai endpoint di sisi server. Dengan pendekatan ini, respons dari model dapat dikirim secara bertahap menggunakan proses streaming. Pemanggilan model di server juga membantu menjaga kredensial tetap aman dan mendukung berbagai host yang kompatibel dengan streaming Next.js.

Panduan ini menggunakan AI SDK, yaitu toolkit TypeScript open-source yang menyediakan API terpadu untuk menghasilkan teks, melakukan streaming, membuat output terstruktur, menjalankan pemanggilan alat (tool calling), dan membangun antarmuka percakapan dengan berbagai penyedia model AI.

AI Gateway memungkinkan aplikasi mengakses berbagai model dari penyedia berbeda melalui satu endpoint. Pengembang dapat mengatur autentikasi menggunakan API key atau token OIDC dari Vercel, menguji endpoint, mengganti model, serta menambahkan model cadangan apabila model utama tidak tersedia.

## Attributes

| Komponen/Properti | Fungsi |
|---|---|
| `ai` | Paket AI SDK yang digunakan untuk menghubungkan aplikasi dengan model AI. |
| `streamText` | Fungsi untuk menghasilkan teks dari model AI melalui proses streaming. |
| `createTextStreamResponse` | Fungsi untuk membuat respons berupa aliran teks. |
| `toTextStream` | Mengubah aliran hasil model menjadi format teks yang dapat dikirim melalui respons. |
| `POST` | Metode HTTP untuk menangani permintaan yang dikirim ke Route Handler. |
| `request.json()` | Mengambil data JSON dari permintaan yang diterima. |
| `Response.json()` | Mengirim respons dalam format JSON, termasuk pesan kesalahan. |
| `model` | Properti untuk menentukan model AI yang digunakan. |
| `prompt` | Properti yang berisi instruksi atau teks masukan untuk model AI. |
| `providerOptions.gateway.models` | Properti untuk menentukan model alternatif ketika model utama tidak tersedia. |
| `AI_GATEWAY_API_KEY` | Variabel lingkungan untuk menyimpan API key AI Gateway. |
| `VERCEL_OIDC_TOKEN` | Token autentikasi sementara yang digunakan dalam pengembangan lokal melalui proyek Vercel. |
| `npm install ai@7` | Perintah untuk memasang AI SDK versi 7. |
| `vercel link` | Perintah untuk menghubungkan proyek lokal dengan proyek Vercel. |
| `vercel env pull .env.local` | Perintah untuk mengambil variabel lingkungan dari proyek Vercel ke file `.env.local`. |
| `npm run dev` | Perintah untuk menjalankan server pengembangan Next.js. |
| `curl -N` | Perintah untuk menguji endpoint sekaligus menonaktifkan buffering agar hasil streaming langsung ditampilkan. |

## Example

### Code Snippet 1 (Menginstal AI SDK)

Pasang paket AI SDK versi 7 melalui terminal proyek website perpustakaan digital. Versi ini membutuhkan Node.js 22 atau yang lebih baru.

```bash
npm install ai@7
```

### Code Snippet 2 (Membuat Endpoint Asisten Perpustakaan)

Buat Route Handler pada `app/api/library-answer/route.ts` untuk menerima pertanyaan pengguna dan menghasilkan jawaban dari model AI dalam bentuk streaming.

```tsx
import {
  createTextStreamResponse,
  streamText,
  toTextStream,
} from 'ai'

export async function POST(incomingRequest: Request) {
  const requestData = await incomingRequest.json().catch(() => null)
  const userPrompt = requestData?.prompt

  if (typeof userPrompt !== 'string' || !userPrompt.trim()) {
    return Response.json(
      { error: 'A library question is required' },
      { status: 400 }
    )
  }

  const libraryAnswer = streamText({
    model: 'anthropic/claude-sonnet-5',
    prompt: `Answer this library-related question: ${userPrompt}`,
  })

  return createTextStreamResponse({
    stream: toTextStream({ stream: libraryAnswer.stream }),
  })
}
```

### Code Snippet 3 (Menghubungkan Proyek dengan Vercel)

Hubungkan proyek website perpustakaan digital dengan Vercel, kemudian ambil variabel lingkungan yang diperlukan untuk autentikasi AI Gateway.

```bash
vercel link
vercel env pull .env.local
```

Perintah tersebut mengambil variabel lingkungan pengembangan, termasuk `VERCEL_OIDC_TOKEN`, ke dalam file `.env.local`. Token OIDC lokal berlaku selama 12 jam sehingga perlu diperbarui jika sudah kedaluwarsa.

### Code Snippet 4 (Menguji Endpoint Asisten Perpustakaan)

Jalankan server pengembangan, kemudian kirim pertanyaan mengenai layanan perpustakaan melalui terminal lain untuk menguji respons streaming dari endpoint.

```bash
npm run dev
```

```bash
curl -N http://localhost:3000/api/library-answer \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"Jelaskan fungsi katalog buku digital dalam satu kalimat."}'
```

Opsi `-N` digunakan untuk menonaktifkan buffering pada curl agar jawaban dari model dapat langsung ditampilkan ketika diterima.

### Code Snippet 5 (Menggunakan Model AI Alternatif)

Ganti model utama pada pemanggilan `streamText` untuk membandingkan hasil jawaban dari model AI yang berbeda. Pada contoh ini, website perpustakaan menggunakan Google Gemini sebagai model alternatif.

```tsx
const libraryAnswer = streamText({
  model: 'google/gemini-3.5-flash',
  prompt: 'Jelaskan fungsi katalog buku digital dalam satu kalimat.',
})
```

Endpoint, AI SDK, dan kredensial yang digunakan tetap sama. Perubahan hanya dilakukan pada ID model yang dipilih.

### Code Snippet 6 (Menambahkan Model Cadangan)

Tambahkan model cadangan melalui `providerOptions.gateway.models` agar permintaan tetap dapat diproses apabila model utama tidak tersedia.

```tsx
const libraryAnswer = streamText({
  model: 'anthropic/claude-sonnet-5',
  prompt: 'Jelaskan fungsi katalog buku digital dalam satu kalimat.',
  providerOptions: {
    gateway: {
      models: ['google/gemini-3.5-flash'],
    },
  },
})
```

AI Gateway akan mencoba model utama terlebih dahulu, kemudian beralih ke model cadangan apabila model utama gagal. Model alternatif harus mendukung fitur yang digunakan dalam permintaan.

## Security and Privacy

Pemanggilan model AI dilakukan melalui Route Handler di sisi server agar kredensial tidak perlu ditempatkan di sisi klien. Autentikasi dapat menggunakan `AI_GATEWAY_API_KEY` atau token OIDC dari Vercel.

Hal yang perlu diperhatikan sebelum endpoint digunakan secara publik:

- Jangan menerapkan endpoint publik tanpa autentikasi di depan model AI berbayar.
- Tambahkan autentikasi untuk membatasi pihak yang dapat mengakses endpoint.
- Terapkan rate limiting untuk mengatur frekuensi pemanggilan endpoint.
- Simpan API key melalui variabel lingkungan di sisi server.
- Pastikan akun Vercel memiliki kredit atau metode pembayaran yang tersedia karena permintaan melalui AI Gateway dapat dikenakan biaya.

## Technical Summary

Pemanggilan model AI pada aplikasi Next.js dilakukan melalui Route Handler yang berfungsi sebagai endpoint di sisi server. Integrasi ini menggunakan AI SDK untuk mengirimkan prompt ke model AI dan menerima hasilnya dalam bentuk teks melalui proses streaming.

AI Gateway memudahkan penggunaan berbagai model AI dari beberapa penyedia tanpa perlu mengubah endpoint atau mengelola beberapa SDK penyedia. Pengembang juga dapat mengganti model sesuai kebutuhan atau menambahkan model cadangan apabila model utama tidak tersedia.

Untuk autentikasi, aplikasi dapat menggunakan `AI_GATEWAY_API_KEY` atau token OIDC dari Vercel. Sebelum endpoint digunakan secara publik, perlu ditambahkan autentikasi dan rate limiting agar akses serta penggunaan model berbayar tetap terkendali.

## Specifications

| Spesifikasi | Keterangan |
|---|---|
| Paket yang digunakan | AI SDK (`ai`) |
| Versi AI SDK | Versi 7 |
| Persyaratan Node.js | Node.js 22 atau lebih baru |
| Bahasa pemrograman | TypeScript |
| Metode HTTP | `POST` |
| Endpoint contoh | `/api/library-answer` |
| Format masukan | JSON dengan properti `prompt` |
| Format respons | Teks biasa melalui streaming |
| Model utama contoh | `anthropic/claude-sonnet-5` |
| Model alternatif contoh | `google/gemini-3.5-flash` |
| Penyedia default | Vercel AI Gateway ketika menggunakan ID model berbentuk string `provider/model` |
| Variabel autentikasi | `AI_GATEWAY_API_KEY` dan `VERCEL_OIDC_TOKEN` |
| Masa berlaku token OIDC lokal | 12 jam |
| Pengujian endpoint | Menggunakan perintah `curl -N` |
| Pengembangan lokal | Menggunakan `npm run dev` |
| Model cadangan | Diatur melalui `providerOptions.gateway.models` |

## Compability

| Aspek | Keterangan |
|---|---|
| Persyaratan Node.js | AI SDK versi 7 membutuhkan Node.js versi 22 atau lebih baru. |
| Dukungan host | Dapat digunakan pada host yang mendukung streaming Next.js. |
| Penyedia model | Mendukung penyedia resmi, penyedia yang kompatibel dengan OpenAI, dan penyedia komunitas. |
| Integrasi AI Gateway | Terintegrasi dalam paket `ai` ketika menggunakan ID model berbentuk `provider/model`. |
| Autentikasi Vercel | Menggunakan token OIDC sementara secara otomatis ketika `AI_GATEWAY_API_KEY` tidak diatur pada deployment Vercel. |
| Autentikasi host lain | Menggunakan `AI_GATEWAY_API_KEY` di sisi server untuk host lain atau proyek lokal yang tidak terhubung dengan Vercel. |
| Token OIDC lokal | Berlaku selama 12 jam dan dapat diperbarui melalui `vercel env pull .env.local`. |
| Model cadangan | Harus mendukung fitur yang digunakan dalam permintaan, seperti tool calling atau output terstruktur. |
| SDK penyedia lain | AI Gateway mendukung SDK penyedia yang kompatibel melalui endpoint API-nya. |

## Reference

Vercel. (2026, December 15). *How to call AI models in your Next.js application*. Next.js. https://nextjs.org/docs/app/guides/ai-models
