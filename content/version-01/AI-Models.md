
---
date: 2026-12-24T09:00:00+07:00
title: AI Models
group: Next.js
sorts: 10
terms: "programing"
owner: Nabila Aulia
description: Streaming respons model AI, konfigurasi AI Gateway, pengujian endpoint, dan penggunaan model alternatif
---

## General

Next.js memungkinkan aplikasi terhubung dengan model AI melalui Route Handler yang berfungsi sebagai endpoint di sisi server. Dengan pendekatan ini, respons dari model dapat dikirim secara bertahap menggunakan proses streaming. Pemanggilan model di server juga membantu menjaga kredensial tetap aman dan mendukung berbagai host yang kompatibel dengan streaming Next.js.

Panduan ini menggunakan AI SDK, yaitu toolkit TypeScript open-source yang menyediakan API terpadu untuk menghasilkan teks, melakukan streaming, membuat output terstruktur, menjalankan pemanggilan alat (tool calling), dan membangun antarmuka percakapan dengan berbagai penyedia model AI.

## Attribute

| Komponen/Properti                | Fungsi                                                                                     |
| -------------------------------- | ------------------------------------------------------------------------------------------ |
| `ai`                             | Paket AI SDK yang digunakan untuk menghubungkan aplikasi dengan model AI.                  |
| `streamText`                     | Fungsi untuk menghasilkan teks dari model AI melalui proses streaming.                     |
| `createTextStreamResponse`       | Fungsi untuk membuat respons berupa aliran teks.                                           |
| `toTextStream`                   | Mengubah aliran hasil model menjadi format teks yang dapat dikirim melalui respons.        |
| `POST`                           | Metode HTTP untuk menangani permintaan yang dikirim ke Route Handler.                      |
| `request.json()`                 | Mengambil data JSON dari permintaan yang diterima.                                         |
| `Response.json()`                | Mengirim respons dalam format JSON, termasuk pesan kesalahan.                              |
| `model`                          | Properti untuk menentukan model AI yang digunakan.                                         |
| `prompt`                         | Properti yang berisi instruksi atau teks masukan untuk model AI.                           |
| `providerOptions.gateway.models` | Properti untuk menentukan model alternatif ketika model utama tidak tersedia.              |
| `AI_GATEWAY_API_KEY`             | Variabel lingkungan untuk menyimpan API key AI Gateway.                                    |
| `VERCEL_OIDC_TOKEN`              | Token autentikasi sementara yang digunakan dalam pengembangan lokal melalui proyek Vercel. |
| `npm install ai@7`               | Perintah untuk memasang AI SDK versi 7.                                                    |
| `vercel link`                    | Perintah untuk menghubungkan proyek lokal dengan proyek Vercel.                            |
| `vercel env pull .env.local`     | Perintah untuk mengambil variabel lingkungan dari proyek Vercel ke file `.env.local`.      |
| `npm run dev`                    | Perintah untuk menjalankan server pengembangan Next.js.                                    |

## Example

###  code snipet 1 (Menginstal AI SDK)

Sebelum menggunakan model AI, pasang paket AI SDK versi 7 melalui terminal. Versi ini membutuhkan Node.js 22 atau yang lebih baru.

npm install ai@7

###  code snipet 2 (Membuat Endpoint Asisten Perpustakaan)

Buat Route Handler pada /api/library-assistant untuk menerima pertanyaan pengguna dan menghasilkan jawaban menggunakan model AI secara bertahap (streaming).

import { createTextStreamResponse, streamText, toTextStream } from 'ai'

export async function POST(request: Request) {
  const requestData = await request.json().catch(() => null)
  const question = requestData?.question

  if (typeof question !== 'string' || !question.trim()) {
    return Response.json(
      { error: 'A library question is required' },
      { status: 400 }
    )
  }

  const answer = streamText({
    model: 'anthropic/claude-sonnet-5',
    prompt: `Answer this library-related question: ${question}`,
  })

  return createTextStreamResponse({
    stream: toTextStream({ stream: answer.stream }),
  })
}

###  code snipet 3 (Menghubungkan Proyek dengan Vercel)

Jika proyek Next.js digunakan melalui Vercel, hubungkan proyek lokal terlebih dahulu. Setelah itu, ambil variabel lingkungan yang diperlukan untuk autentikasi AI Gateway.

vercel link
vercel env pull .env.local

Perintah tersebut mengambil variabel lingkungan pengembangan, termasuk VERCEL_OIDC_TOKEN, ke dalam file .env.local.

Token OIDC lokal memiliki masa berlaku selama 12 jam. Jika sudah kedaluwarsa, jalankan kembali perintah vercel env pull .env.local, kemudian mulai ulang server pengembangan.

###  code snipet 4 (Menggunakan Model AI Alternatif)

AI Gateway memungkinkan aplikasi menggunakan model lain hanya dengan mengganti ID model pada properti model. Misalnya, model berikut dapat digunakan sebagai alternatif:

const generation = streamText({
  model: 'google/gemini-3.5-flash',
  prompt: 'Jelaskan fungsi katalog buku digital dalam satu kalimat.',
})


Endpoint, SDK, dan kredensial yang digunakan tetap sama. Perubahan hanya dilakukan pada model yang dipilih

###  code snipet 5 (Menambahkan Model Fallback)

Selain mengganti model utama, AI Gateway juga mendukung penggunaan model fallback. Fitur ini memungkinkan aplikasi mencoba model alternatif apabila model utama tidak tersedia.

const generation = streamText({
  model: 'anthropic/claude-sonnet-5',
  prompt: 'Jelaskan fungsi katalog buku digital dalam satu kalimat.',
  providerOptions: {
    gateway: {
      models: ['google/gemini-3.5-flash'],
    },
  },
})

AI Gateway akan mencoba model utama terlebih dahulu. Jika model tersebut gagal, sistem akan mencoba model alternatif sesuai urutan yang telah ditentukan.

Model alternatif perlu mendukung fitur yang digunakan oleh aplikasi, seperti tool calling atau output terstruktur.

## Security and Privacy

Pemanggilan model AI sebaiknya dilakukan melalui Route Handler di sisi server agar kredensial tidak perlu ditempatkan di sisi klien. Penggunaan variabel lingkungan seperti AI_GATEWAY_API_KEY juga membantu menyimpan kredensial di sisi server.

Ada beberapa hal yang perlu diperhatikan sebelum endpoint digunakan secara publik:
- Jangan menerapkan endpoint publik tanpa autentikasi yang terhubung dengan model AI berbayar.
- Tambahkan autentikasi untuk membatasi siapa saja yang dapat mengakses endpoint.
- Terapkan rate limiting untuk mengatur seberapa sering endpoint dapat dipanggil.
- Pastikan hanya pihak yang berwenang yang dapat menggunakan layanan model AI agar biaya pemakaian tetap terkendali.

## Technical Summary

Pemanggilan model AI pada aplikasi Next.js dilakukan melalui Route Handler yang berfungsi sebagai endpoint di sisi server. Integrasi ini menggunakan AI SDK untuk mengirimkan prompt ke model AI dan menerima hasilnya dalam bentuk teks melalui proses streaming.

AI Gateway memudahkan penggunaan berbagai model AI dari beberapa penyedia tanpa perlu mengubah endpoint atau konfigurasi SDK. Pengguna juga dapat mengganti model sesuai kebutuhan atau menambahkan model fallback apabila model utama tidak tersedia.

Untuk autentikasi, aplikasi dapat menggunakan AI_GATEWAY_API_KEY atau token OIDC dari Vercel. Sebelum endpoint digunakan secara publik, perlu ditambahkan autentikasi dan rate limiting agar akses serta penggunaan model berbayar tetap terkendali.


## Spesifications

| Spesifikasi                   | Keterangan                                                                         |
| ----------------------------- | ---------------------------------------------------------------------------------- |
| Paket yang digunakan          | AI SDK (`ai`)                                                                      |
| Versi AI SDK                  | Versi 7                                                                            |
| Persyaratan Node.js           | Node.js 22 atau lebih baru                                                         |
| Bahasa Pemrograman            | TypeScript                                                                         |
| Metode HTTP                   | `POST`                                                                             |
| Endpoint contoh               | `/api/generate`                                                                    |
| Format masukan                | JSON dengan properti `prompt`                                                      |
| Format respons                | Teks biasa melalui streaming                                                       |
| Model utama contoh            | `anthropic/claude-sonnet-5`                                                        |
| Model alternatif contoh       | `google/gemini-3.5-flash`                                                          |
| Penyedia default              | Vercel AI Gateway ketika menggunakan ID model berbentuk string seperti pada contoh |
| Variabel autentikasi          | `AI_GATEWAY_API_KEY` dan `VERCEL_OIDC_TOKEN`                                       |
| Masa berlaku token OIDC lokal | 12 jam                                                                             |
| Pengujian endpoint            | Menggunakan perintah `curl`                                                        |
| Pengembangan lokal            | Menggunakan `npm run dev`                                                          |

## Compability

- AI SDK versi 7 membutuhkan Node.js versi 22 atau lebih baru.
- AI Gateway dapat digunakan melalui integrasi AI SDK.
- AI Gateway mendukung berbagai penyedia model, termasuk penyedia resmi, penyedia yang kompatibel dengan OpenAI, dan penyedia komunitas.
- Untuk penggunaan melalui host selain Vercel atau proyek lokal yang tidak terhubung dengan Vercel, autentikasi dapat dilakukan menggunakan AI_GATEWAY_API_KEY.
- AI Gateway juga mendukung SDK dan API lain yang kompatibel melalui endpoint API-nya.

## Reference

Vercel. (2025, May 2). Getting started. Next.js. https://nextjs.org/docs/app/getting-started
