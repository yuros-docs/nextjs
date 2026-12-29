---
date: 2026-12-28 12:00:00 +0700
title: Testing
group: Guides
sorts: 10
terms: nextjs
owner: Egiandra Putra Setiawan
description: Ringkasan jenis pengujian aplikasi React dan Next.js App Router beserta ekosistem alat uji resmi seperti Cypress, Jest, Playwright, dan Vitest.
---

## General

Dokumentasi ini menyajikan gambaran umum jenis pengujian yang dapat diterapkan pada aplikasi React dan Next.js App Router, lengkap dengan rujukan alat uji yang umum digunakan. Materi ini ditujukan bagi pengembang yang ingin menjaga keandalan kode, mendeteksi regresi tampilan maupun logika, serta memverifikasi alur pengguna sebelum rilis.

Topik yang dibahas meliputi klasifikasi pengujian—*unit testing*, *component testing*, *integration testing*, *end-to-end (E2E) testing*, dan *snapshot testing*—serta catatan khusus untuk *async Server Components* yang belum sepenuhnya didukung oleh semua *runner* unit. Halaman ini juga mengarahkan pembaca ke panduan konfigurasi terpisah untuk Cypress, Jest, Playwright, dan Vitest.

Tiga gagasan utama membantu memilih strategi pengujian. Pertama, kesesuaian cakupan: *unit* dan *component test* menguji potongan kecil secara terisolasi, *integration test* memeriksa kerja sama antarunit, sedangkan E2E menguji skenario nyata di peramban menyerupai produksi. Kedua, *snapshot testing* menangkap keluaran *render* sebagai pembanding perubahan tak terduga. Ketiga, kehati-hatian pada *async Server Components*, yang dianjurkan lebih dulu diuji melalui pendekatan E2E dibanding *unit test*.

Cara paling praktis mempelajarinya adalah memetakan fitur aplikasi ke jenis uji yang paling tepat, lalu membuka panduan konfigurasi alat yang dipilih (misalnya Jest/Vitest untuk unit dan Playwright/Cypress untuk E2E). Perlu dicatat bahwa halaman ringkasan ini tidak memuat cuplikan kode implementasi langsung di badan utamanya `[PERLU CEK]`.

## Attribute

- **Kategori Panduan:** Pengujian dan Penjaminan Kualitas pada Next.js App Router.
- **Jenis Pengujian:** *Unit*, *Component*, *Integration*, *End-to-End (E2E)*, dan *Snapshot*.
- **Panduan Alat Resmi:** Cypress, Jest, Playwright, dan Vitest.
- **Catatan Khusus:** *Async Server Components* disarankan menggunakan E2E daripada *unit test*.
- **Pembaruan Terakhir Sumber:** 3 Februari 2026 (berdasarkan dokumentasi resmi Next.js v16.5.3).

## Example

### code snipet 1: Struktur Dasar Uji Unit / Komponen (Ilustrasi Konseptual)

```tsx
// [PERLU CEK] Cuplikan resmi berada di panduan Jest/Vitest, bukan di halaman ringkasan Testing
import { describe, it, expect } from 'vitest'

describe('formatJudul', () => {
  it('merapikan spasi berlebih', () => {
    const hasil = 'Next.js App Router'.trim()
    expect(hasil).toBe('Next.js App Router')
  })
})
```

### code snipet 2: Pola Uji Integrasi Antar-Modul (Ilustrasi Konseptual)

```tsx
// [PERLU CEK] Sesuaikan dengan setup React Testing Library pada panduan Jest/Vitest
function gabungPesan(sapaan: string, nama: string) {
  return `${sapaan}, ${nama}`
}

export function cekSapaan() {
  return gabungPesan('Halo', 'Mahasiswa')
}
```

### code snipet 3: Skema Uji End-to-End Playwright (Ilustrasi Konseptual)

```ts
// [PERLU CEK] Lihat dokumentasi resmi Playwright di Next.js untuk konfigurasi lengkap
import { test, expect } from '@playwright/test'

test('halaman utama tampil', async ({ page }) => {
  await page.goto('http://localhost:3000/')
  await expect(page).toHaveURL(/\/$/)
})
```

### code snipet 4: Skema Uji End-to-End / Komponen Cypress (Ilustrasi Konseptual)

```ts
// [PERLU CEK] Lihat dokumentasi resmi Cypress di Next.js untuk konfigurasi lengkap
describe('Navigasi App Router', () => {
  it('mengunjungi rute beranda', () => {
    cy.visit('/')
  })
})
```

### code snipet 5: Pembandingan Snapshot Berbasis Data (Ilustrasi Konseptual)

```ts
// [PERLU CEK] Konfigurasi snapshot aktual mengikuti runner (Jest/Vitest)
export function buatRingkasanRute(route: string) {
  return { route, status: 'terverifikasi' }
}
```

## Security and Privacy

Lingkungan pengujian sebaiknya tidak memakai kredensial produksi, token rahasia asli, maupun data pribadi pengguna nyata. Pada pengujian E2E yang menyimulasikan alur pendaftaran atau autentikasi, gunakan akun sintetis dan isolasi basis data uji agar kebocoran data serta efek samping pada layanan eksternal dapat dicegah.

## Technical Summary

Panduan *Testing* pada App Router memposisikan pengujian sebagai spektrum berlapis dari isolasi fungsi/komponen hingga simulasi peramban penuh. Karena dukungan *async Server Components* masih bervariasi di ekosistem *runner* unit, pendekatan E2E diprioritaskan untuk memvalidasi komponen asinkron tersebut. Konfigurasi rinci tiap *framework* didelegasikan ke sub-panduan khusus agar proyek hanya memasang dependensi yang sesuai kebutuhan.

## Specifications

| Jenis / Alat Uji | Peran Utama di Dokumentasi | Catatan Teknis |
| :--- | :--- | :--- |
| Unit Testing | Menguji fungsi, *hook*, atau komponen terisolasi | Belum ideal untuk seluruh *async Server Components* |
| Component Testing | Variasi terfokus dari *unit test* untuk komponen React | Memeriksa *render*, *props*, dan *event* pengguna |
| Integration Testing | Menguji gabungan beberapa unit/modul | Memastikan interaksi antar-fungsi dan komponen |
| End-to-End (E2E) Testing | Menguji alur pengguna di lingkungan mirip produksi | Direkomendasikan untuk *async Server Components* |
| Snapshot Testing | Membandingkan keluaran *render* dengan berkas *snapshot* | Mendeteksi perubahan keluaran yang tak terduga |

## Compability

| Aspek | Keterangan |
| :--- | :--- |
| Versi Dokumentasi Next.js | Tercatat pada dokumentasi App Router terbaru (`v16.5.3`, diperbarui 3 Februari 2026). |
| Cypress | Didukung untuk E2E Testing dan Component Testing (panduan terpisah). |
| Jest | Didukung untuk Unit Testing dan Snapshot Testing (panduan terpisah). |
| Playwright | Didukung untuk E2E Testing (panduan terpisah). |
| Vitest | Didukung untuk Unit Testing (panduan terpisah). |

## Reference

Vercel. (2026, February 3). *Guides: Testing*. Next.js Documentation. https://nextjs.org/docs/app/guides/testing
