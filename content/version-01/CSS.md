---
date: 2026-12-24T09:00:00+07:00
title: "CSS"
group: "Next.js"
sorts: 1
terms: "programming"
owner: Ika Rahmawati
description: "Menjelaskan CSS"
---

## General
Next.js menyediakan beberapa cara untuk mengatur tampilan aplikasi menggunakan CSS, di antaranya ada Tailwind CSS, CSS Modules, Global CSS, External Stylesheets, Sass, dan CSS-in-JS.

Tailwind CSS
Tailwind CSS merupakan framework CSS dengan pendekatan utility-first yang menyediakan berbagai utility class dasar untuk menyusun desain sesuai kebutuhan.
Langkah pemasangannya sebagai berikut:
1. Pasang Tailwind CSS beserta loader Turbopack-nya
2. Daftarkan loader tersebut ke turbopack.rules di file next.config
3. Jika proses build menggunakan webpack (--webpack) atau Rspack, ganti @tailwindcss/turbopack dengan @tailwindcss/postcss, lewati pengaturan turbopack.rules, lalu tambahkan plugin PostCSS ke file postcss.config.mjs
4. Impor Tailwind di file CSS global
5. Impor file CSS tersebut di root layout
Setelah langkah tersebut selesai, utility class Tailwind dapat digunakan di dalam aplikasi

CSS Modules
CSS Modules membatasi cakupan CSS secara lokal dengan membuat nama class yang unik. Dengan demikian, nama class yang sama dapat digunakan di file berbeda tanpa khawatir terjadi konflik. Untuk menggunakannya, buat file baru dengan ekstensi .module.css, lalu impor ke komponen mana pun di dalam direktori app.

Global CSS
Global CSS digunakan untuk menerapkan gaya ke seluruh aplikasi. Buat file app/global.css, lalu impor di root layout agar gayanya berlaku pada setiap rute.

External Stylesheets
Stylesheet dari paket eksternal dapat diimpor di bagian mana pun dalam direktori app, termasuk di komponen yang diletakkan berdampingan (colocated components).

Pengurutan dan Penggabungan
Saat build produksi, Next.js mengoptimalkan CSS dengan memecah atau menggabungkan stylesheet secara otomatis (chunking). Urutan CSS ditentukan oleh urutan impor gaya di dalam kode. Sebagai contoh, base-button.module.css akan berada sebelum page.module.css karena <BaseButton> diimpor lebih dahulu daripada page.module.css.

Rekomendasi
Agar urutan CSS mudah diprediksi, beberapa hal berikut dapat diterapkan:
1. Upayakan impor CSS terpusat di satu file entri JavaScript atau TypeScript
2. Impor gaya global dan stylesheet Tailwind di root aplikasi
3. Gunakan Tailwind CSS untuk sebagian besar kebutuhan styling karena pola desain umum sudah tersedia di utility class
4. Gunakan CSS Modules untuk gaya khusus komponen apabila utilitas Tailwind tidak mencukupi
5. Gunakan aturan penamaan yang konsisten untuk CSS Modules, misalnya <name>.module.css daripada <name>.tsx
6. Pindahkan gaya yang digunakan bersama ke komponen bersama agar tidak terjadi impor ganda
7. Nonaktifkan linter atau formatter yang mengurutkan impor secara otomatis, seperti sort-imports pada ESLint
8. Gunakan opsi cssChunking di next.config.js untuk mengatur cara CSS dipecah

Development dan Production
1. Pada mode development (next dev), perubahan CSS langsung diterapkan melalui Fast Refresh
2. Pada mode production (next build), seluruh file CSS otomatis digabungkan menjadi sejumlah file .css yang sudah diperkecil (minified) dan dipecah (code-split), sehingga setiap rute hanya memuat CSS seminimal mungkin
3. Di production, CSS tetap dimuat meskipun JavaScript dinonaktifkan. Namun, di development, JavaScript diperlukan agar Fast Refresh berfungsi
4. Urutan CSS di development dapat berbeda, sehingga urutan akhirnya perlu diperiksa melalui hasil build (next build)
Stylesheet yang diimpor akan ditautkan di bagian <head> pada HTML hasil render server, sehingga browser menerapkannya sebelum tampilan pertama muncul (first paint).

## Attribute
- .module.css: ekstensi file CSS Modules
- app/global.css: file gaya global
- next.config: tempat pengaturan turbopack.rules
- postcss.config.mjs: tempat plugin PostCSS
- cssChunking: opsi untuk mengatur cara CSS dipecah

## Example
### code snipet 1
**code 1 : Tailwind CSS**
```ts
const mataKuliah = [
  {
    nama: 'Pemrograman Web',
    sks: 3,
    badge: 'Wajib',
    badgeClass: 'bg-blue-50 text-blue-700',
    ringkasan: 'Server Components, Server Actions, dan routing App Router dengan studi kasus PerpusMini.',
  },
  {
    nama: 'Struktur Data',
    sks: 3,
    badge: 'Inti',
    badgeClass: 'bg-emerald-50 text-emerald-700',
    ringkasan: 'Array, linked list, stack, queue, dan pohon biner disertai latihan analisis kompleksitas.',
  },
  {
    nama: 'Basis Data Lanjut',
    sks: 2,
    badge: 'Pilihan',
    badgeClass: 'bg-violet-50 text-violet-700',
    ringkasan: 'Normalisasi, indeks, transaksi, dan optimasi kueri untuk data katalog yang membesar.',
  },
  {
    nama: 'Rekayasa Perangkat Lunak',
    sks: 2,
    badge: 'Wajib',
    badgeClass: 'bg-blue-50 text-blue-700',
    ringkasan: 'Penulisan kebutuhan, pengujian, dan tata kelola rilis proyek tim berukuran kecil.',
  },
]
```

### code snipet 2
**code 2 : CSS Modules**
```css
.kartuModul {
  border: 1px solid #cbd5e1;
  border-radius: 0.75rem;
  background-color: #ffffff;
  padding: 1.25rem;
}

.judulModul {
  font-size: 1.05rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 0.35rem;
}

.lencanaModul {
  display: inline-block;
  background-color: #ede9fe;
  color: #5b21b6;
  font-size: 0.75rem;
  font-weight: 600;
  padding: 0.2rem 0.6rem;
  border-radius: 9999px;
}

.isiModul {
  margin-top: 0.6rem;
  font-size: 0.875rem;
  line-height: 1.6;
  color: #475569;
}
```

### code snipet 3
**code 3 : Pemakaian CSS Module di Halaman**
```tsx
<div className="mt-4 grid gap-4 md:grid-cols-2">
  <div className={styles.kartuModul}>
    <span className={styles.lencanaModul}>Pengumuman</span>
    <h3 className={styles.judulModul}>Jam layanan perpustakaan berubah</h3>
    <p className={styles.isiModul}>
      Mulai pekan depan perpustakaan tutup pukul 20.00 WIB, kecuali Sabtu hingga pukul 14.00
      WIB. Pengembalian buku lewat kotak drop tetap dibuka 24 jam.
    </p>
  </div>

  <div className={styles.kartuModul}>
    <span className={styles.lencanaModul}>Jadwal</span>
    <h3 className={styles.judulModul}>Kelas pendamping literasi data</h3>
    <p className={styles.isiModul}>
      Sesi tambahan untuk mahasiswa yang sedang menyusun laporan praktikum:
    </p>
    <ul className={styles.daftarModul}>
      <li>Selasa 26 Des 2026 · Lab Basis Data</li>
      <li>Kamis 28 Des 2026 · Ruang 304</li>
    </ul>
  </div>
</div>
```

### code snipet 4
**code 4 : Stylesheet eksternal**
```css
.ext-strip {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem;
  border: 1px dashed #d97706;
  border-radius: 0.75rem;
  background-color: #fffbeb;
  padding: 0.9rem 1rem;
  font-size: 0.875rem;
  color: #78350f;
}

.ext-pill {
  display: inline-block;
  border-radius: 9999px;
  background-color: #fde68a;
  color: #78350f;
  font-size: 0.75rem;
  font-weight: 600;
  padding: 0.2rem 0.65rem;
}

.ext-pill--dark {
  background-color: #78350f;
  color: #fef3c7;
}
```

### code snipet 5
**code 5 : Pemakaian di Halaman**
```tsx
<div className="mt-4 ext-strip">
  <span className="ext-pill ext-pill--dark">Stylesheet terpisah</span>
  <span className="ext-pill">v1.0

## Security and Privacy
Halaman referensi tidak memuat informasi khusus tentang keamanan dan privasi.

## Technical Summary
CSS Modules membuat nama class unik, sedangkan build produksi menggabungkan, memperkecil, dan memecah file CSS secara otomatis.

## Spesifications
- Tailwind CSS: framework utility-first
- CSS Modules: CSS dengan cakupan lokal
- Global CSS: gaya untuk seluruh aplikasi
- External Stylesheets: stylesheet dari paket eksternal

## Compability
Tidak ada pembahasan khusus pada materi ini.

## Reference
- Vercel. (2026, December 4). CSS. Next.js. https://nextjs.org/docs/app/getting-started/css
