```

date: 2026-12-27T09:00:00+07:00
title: Accessibility
group: Next.js Architecture
sorts: 60
terms: programing
owner: Shafiyyah Az Zahra
description: about accessibility support for developers and users.
```

## General

Aksesibilitas merupakan fitur Next.js yang bertujuan membuat aplikasi web lebih mudah diakses oleh semua pengembang dan pengguna, termasuk pengguna yang memanfaatkan pembaca layar dan teknologi bantuan lainnya. Next.js menyediakan dukungan aksesibilitas secara bawaan untuk membantu menciptakan pengalaman web yang lebih inklusif.

## Attribute

Dokumen aksesibilitas ini membahas beberapa aspek utama, yaitu:
- **Route Annoucements:** fitur ini memberikan pemberitahuan kepada pembaca layar ketika pengguna berpindah halaman. Next.js menentukan judul halaman yang akan dibacakan dengan memeriksa document.tittle, elemen `<h1>`, kemudian jalur URL (pathname). Fitur ini membantu pengguna mengetahui perubahan halaman, termasuk ketika menggunakan navigasi sisi klien melalui next/link.

- **Linting:** Next.js menyediakan pengalaman ESLint yang terintegrasi langsung, termasuk aturan khusus untuk Next.js. Secara bawaan, Next.js menyertakan `eslint-plugin-jsx-a11y1` untuk membantu menangkap masalah aksesibilitas lebih awal, termasuk memberikan peringatan tentang `aria-props` , `aria-proptypes` , `aria-unsupported-elements` , `role-has-required-aria-props` , `role-supports-aria-props`.

- **Accessibillity Resources:** Next.js menyediakan sejumlah sumber referensi untuk membantu pengembang menerapkan aksesibilitas, seperti WebAIM WCAG checklist, WCAG 2.2 Guidelines, The A11y Project, Pemeriksaan rasio kontras warna antara elemen latar depan dan latar belakang, Penggunaan `prefers-reduced-motion` saat bekerja dengan animasi.

## Example
Contoh kode tidak tersedia pada dokumen.

## Security and Privacy
Informasi mengenai keamanan dan privasi tidak tersedia pada Next.js accessibility.

## Technical Summary

Next.js menyediakan dukungan aksesibilitas melalui fitur pemberitahuan perpindahan halaman dan pemeriksaan kode menggunakan ESLint. Kemudian, route announcements membantu teknolgi bantuan mengenali perubahan halaman, sedangkan ` eslint-plugin-jsx-a11y` membantu pengembang menemukan masalah aksesibilitas selama proses pengembangan.

## Spesification
Informasi mengenai spesifikasi tidak tersedia pada Next.js accessibility.

## Compability
Informasi mengenai kompabilitas tidak tersedia pada Next.js accessibility.

## Reference

Vercel. (2024). Accessibility. nextjs.org. Diakses 27 Desember 2026, dari https://nextjs.org/docs/architecture/accessibility
