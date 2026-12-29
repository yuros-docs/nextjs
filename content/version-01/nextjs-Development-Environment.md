---
date : "2026-12-29T01:09:00+07:00"
title: "Optimasi Lingkungan Development Lokal di Next.js"
group: "nextjs"
sorts: 9
terms: "framework"
owner: "Artanti Widiastuti"
description: "Cara mempercepat kompilasi saat development lokal dan menemukan penyebab lambatnya"
---
## General

jika ukuran aplikasi semakin besar, proses kompilasi biasanya ikut melambat. next dev` sendiri cuma mengompilasi rute ketika halaman itu dibuka dan server bisa menyala lebih cepat dan lebih irit memori. Beda dengan `next build` yang sekalian menjalankan optimasi ekstra seperti minifikasi.

Beberapa pengaturan di komputer yang sebaiknya dicek:

- **Antivirus:** Kadang suka bikin akses file jadi seret, paling sering kejadian di Windows. Solusinya, masukkan folder proyek ke daftar pengecualian Microsoft Defender.
- **Docker:** Pemakaian di Mac atau Windows kerap bikin Fast Refresh terasa lambat. Khusus masa development, lebih baik dijalankan langsung di sistem lokal.
- **Windows:** Coba manfaatkan Dev Drive atau WSL 2. Kalau pakai WSL 2, pastikan folder proyek ditaruh di dalam filesystem Linux, jangan di `C:\`.

## Attribute

| Atribut | Kegunaan |
| --- | --- |
| Turbopack | Bundler bawaan Next.js untuk mode development. |
| `--webpack` | Memilih Webpack sebagai pengganti Turbopack. |
| `optimizePackageImports` | Mengoptimalkan pemanggilan dari paket berformat *barrel file* (khusus Webpack). |
| `logging.fetches` | Memunculkan rincian aktivitas `fetch` langsung di terminal. |
| `serverComponentsHmrCache` | Opsi eksperimental guna menyimpan respons `fetch` selama proses HMR. |
| `--internal-trace` | Menghasilkan berkas trace dari Turbopack. |

## Example

### code snipet 1

Cukup impor ikon yang benar-benar dipakai saja.

```tsx
import { TriangleIcon } from '@phosphor-icons/react/dist/csr/Triangle'
```

### code snipet 2

Optimasi impor paket (untuk Turbopack  sudah berjalan otomatis).

```ts
experimental: {
  optimizePackageImports: ['package-name'],
}
```

### code snipet 3

Batasi area file yang dipindai oleh Tailwind CSS (konfigurasi versi 3).

```js
module.exports = {
  content: ['./src/**/*.{js,ts,jsx,tsx}'],
}
```

### code snipet 4

Mencatat detail proses `fetch`.

```ts
logging: {
  fetches: { fullUrl: true },
}
```

### code snipet 5

Melacak penyebab lambat memakai fitur trace.

```bash
npm run dev -- --internal-trace
npx next internal trace .next-profiles/trace-turbopack.bin
```

## Security and Privacy

- Memasukkan folder ke pengecualian antivirus tentu mengurangi lapisan proteksi, jadi batasi cuma untuk proyek yang memang kamu percaya.
- Log `fetch` yang menampilkan URL utuh berpotensi membocorkan token pada query string. Pastikan sudah dicek dulu sebelum dibagikan ke orang lain.
- File trace menyimpan informasi seputar struktur proyek, jadi pikirkan terlebih dahulu sebelum mengunggah atau membagikannya.

## Technical Summary

- Usahakan selalu memakai versi Next.js terbaru.
- Lakukan impor langsung dari file aslinya dan hindari *barrel file*.
- Kalau menggunakan `react-icons`, cukup pilih satu set ikon saja.
- Cek kembali konfigurasi webpack kustom jika ada bagian yang justru bikin berat.
- Apabila proyeknya sudah berskala sangat besar, silakan lihat panduan optimasi memori.

## Spesifications

| Item | Detail |
| --- | --- |
| Framework | Next.js |
| Bundler bawaan | Turbopack |
| Hasil trace | `.next-profiles/trace-turbopack.bin` |
| Diuji dengan | Next.js 16.5.3 di Linux |

## Compability

| Teknologi | Dukungan |
| --- | --- |
| Package manager | npm, pnpm, yarn, bun |
| Windows | Dev Drive atau WSL 2 |
| Docker | Lebih cocok untuk produksi, bukan development di Mac/Windows |
| Tailwind CSS | Mulai versi 3.4.8 akan muncul peringatan jika ada konfigurasi yang bikin lambat |

## Reference

- Vercel. (2026). *How to optimize your local development environment*.Retrieved December 28,2026,from https://nextjs.org/docs/app/guides/local-development
