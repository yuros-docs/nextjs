---
date: 2026-12-29T09:00:00+07:00
title: "Rendering-Philosopy"
group: "nextjs"
sorts: 9
terms: "programing"
owner: Ahlaa Umniyyati
description: "Penjelasan mengenai filosofi rendering Next.js yang memperlakukan konten statis dan dinamis sebagai spektrum."
---



## General

Banyak framework web memisahkan statis dan dinamis pada tingkat rute: halaman di-prerender saat build atau di-render server saat diminta. Next.js menempatkan batas tersebut pada tingkat komponen. Satu halaman dapat memiliki kerangka statis yang tampil instan, fungsi yang di-cache, dan bagian dinamis yang dialirkan bertahap. Model ini dimungkinkan oleh Partial Prerendering, Cache Components (`use cache`), dan revalidasi sesuai permintaan.

## Attribute

1. **Kerangka Statis:** Bagian halaman yang langsung ditampilkan kepada pengguna.
2. **Streaming:** Konten dinamis dikirim bertahap setelah konten awal.
3. **Caching Bertahap:** Caching dan revalidasi dapat ditambahkan sedikit demi sedikit.
4. **Caching Granular:** Yang di-cache adalah fungsi, bukan rute. Yang direvalidasi adalah tag, bukan deployment.
5. **Koordinasi dan Konsistensi Cache:** Menjaga beberapa instance, HTML, dan payload RSC tetap selaras.

Perbandingan pendekatan rendering:

| Pendekatan | Cara kerja | Kompromi |
|---|---|---|
| Pra-rendering saat build | Semua halaman menjadi file statis | Paling sederhana, tetapi perubahan konten memerlukan build ulang |
| Batas tingkat rute | Tiap rute statis atau dinamis | Mudah dipahami, tetapi berlaku untuk seluruh rute |
| Batas tingkat komponen | Statis dan dinamis dalam satu respons | Fleksibel, tetapi infrastruktur lebih kompleks |

## Example

Contoh codingan tidak tercantum di materi, sehingga tidak ada penerapan codingan yang dapat dibuat.

## Security and Privacy

Penjelasan mengenai keamanan dan privasi tidak tercantum di materi.

## Technical Summary

1. Next.js menentukan batas statis dan dinamis pada tingkat komponen.
2. Kerangka statis ditampilkan lebih dahulu, lalu bagian dinamis dialirkan.
3. Fungsi dapat di-cache secara terpisah dan direvalidasi sesuai permintaan.
4. Fleksibilitas ini menambah tuntutan pada platform hosting.

## Spesifications

| Kebutuhan infrastruktur | Fungsi |
|---|---|
| Streaming | Pengiriman konten secara progresif |
| Koordinasi cache | Menyebarkan invalidasi ke semua instance |
| Konsistensi cache | Menyelaraskan HTML dan payload RSC |
| Integrasi shell dan resume PPR | Menyajikan kerangka statis dengan latensi CDN |

## Compability

| Jenis dukungan | Keterangan |
|---|---|
| Server Node.js | Satu proses menangani semua fitur dengan benar |
| Tanpa dukungan streaming | Respons di-buffer, fitur tetap berfungsi |
| Keakuratan fungsional | Semua fitur bekerja benar, ditentukan lulus atau tidaknya uji adaptor |
| Keakuratan kinerja | Berupa spektrum, bergantung pada arsitektur platform |
| CDN | Dukungan resume PPR secara menyeluruh masih berkembang |

## Reference

Vercel. (n.d.). *Next.js Rendering Philosophy*. Next.js Documentation. [https://nextjs.org/docs/app/guides/rendering-philosophy](https://nextjs.org/docs/app/guides/rendering-philosophy)

