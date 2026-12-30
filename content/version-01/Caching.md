---
date: 2026-12-24T09:00:00+07:00
title: "Caching"
group: "Next.js"
sorts: 1
terms: "programing"
owner: Ika Rahmawati
description: "Menjelaskan tentang Caching di next js"
---

## General
Caching merupakan teknik menyimpan hasil pengambilan data dan komputasi lainnya agar permintaan yang sama dapat dilayani lebih cepat tanpa mengulang prosesnya.

Mengaktifkan Komponen Cache
Aplikasi App Router baru yang dibuat dengan create-next-app menggunakan pengaturan yang direkomendasikan sudah mengaktifkan Komponen Cache dan Partial Prefetching. Pada aplikasi lama atau yang dibuat manual, keduanya diaktifkan dengan menambahkan opsi cacheComponents dan partialPrefetching ke file konfigurasi Next. Opsi partialPrefetching perlu diatur secara eksplisit agar tidak muncul peringatan, sedangkan nilai false hanya digunakan saat memigrasi aplikasi yang memakai Cache Components sebelum Partial Prefetching. Pada rilis utama berikutnya, kedua fitur akan selalu aktif dan opsi tersebut dihapus.

Penggunaan
Direktif use cache menyimpan nilai kembalian fungsi dan komponen asinkron dalam cache. Penerapannya dapat dilakukan pada tingkat data, misalnya getProducts() dan getUser(id), atau pada tingkat UI, misalnya async function BlogPosts(). Direktif ini memberikan masa berlaku yang digunakan Next.js untuk validasi ulang berbasis waktu dan optimasi rendering. Argumen serta nilai dari cakupan induk otomatis menjadi bagian dari kunci cache, sehingga input berbeda menghasilkan entri cache yang terpisah.

Cache Tingkat Data
Direktif use cache ditambahkan di bagian atas isi fungsi asinkron yang mengambil data. Cara ini berguna ketika data yang sama dipakai di beberapa komponen atau perlu disimpan terpisah dari UI.

Cache Tingkat UI
Untuk menyimpan seluruh komponen, halaman, atau layout, direktif use cache ditambahkan di bagian atas isinya.

Streaming Data yang Tidak Di-cache
Komponen yang memerlukan data baru pada setiap permintaan, misalnya dari API atau basis data, tidak menggunakan "use cache", melainkan dibungkus dengan <Suspense> beserta UI fallback. Sebagai contoh, <p>Loading posts...</p> masuk ke shell statis, sedangkan postingan dialirkan saat ada permintaan. Tanpa <Suspense>, overlay pengembang akan menampilkan wawasan blocking route beserta cara memperbaikinya. Namun, <Suspense> tidak otomatis membuat komponen dirender secara dinamis. Komponen yang hanya melakukan pekerjaan sinkron tetap selesai saat pra-rendering, baik dibungkus <Suspense> maupun tidak.

Bekerja dengan API Runtime
API runtime memerlukan informasi yang baru tersedia saat ada permintaan, yaitu cookies untuk data cookie pengguna, headers untuk header permintaan, searchParams untuk parameter kueri URL, dan params untuk parameter rute dinamis. Pada params, generateStaticParams dapat digunakan untuk pra-rendering nilai tertentu saat build, atau ISR dengan Komponen Cache untuk menyajikan App Shell selama parameter yang belum dikenal diselesaikan di latar belakang.
Komponen yang mengakses API runtime harus dibungkus dengan <Suspense>. Jika tidak, muncul wawasan blocking route yang sama. Data runtime juga dapat diberi masa berlaku cache dengan "use cache: private", yang memungkinkan fungsi pembaca cookie, header, atau searchParams disertakan dalam prefetch. Alternatif untuk use cache: private adalah mengambil nilai runtime, lalu meneruskannya ke fungsi cache bersama.

Meneruskan Nilai Runtime ke Fungsi yang Di-cache
Nilai dari API runtime dapat diteruskan sebagai argumen ke fungsi yang di-cache. Misalnya, <CachedContent /> dijalankan jika belum ada entri cache yang cocok, lalu hasilnya disimpan untuk permintaan berikutnya dengan sessionId yang sama. Dengan pola ini, prefetching dapat melakukan prerender <CachedContent /> menggunakan sesi pengguna sebelum tautan diklik, meskipun entri di server jarang bertahan. Hasilnya dianggap masih baru oleh klien selama jendela stale pada cacheLife.

Statis, Ter-cache, dan Streaming
Dalam satu halaman, konten statis, konten ter-cache, dan konten streaming dapat digabungkan. Saat pra-rendering, header statis, postingan blog dengan use cache, dan fallback preferensi pengguna menjadi bagian shell statis, sedangkan preferensi dari cookie dialirkan saat ada permintaan. Membaca cookies() tidak lagi membuat seluruh rute menjadi dinamis karena batas Suspense menyediakan fallback, sementara konten statis dan ter-cache tetap dikirim dalam HTML awal.
Serupa dengan <Suspense>, error boundary dipasang di sekitar subpohon yang berpotensi gagal, menggunakan catchError untuk tingkat komponen atau konvensi file error.js untuk tingkat rute. Pada generateMetadata dan generateViewport, data yang tidak di-cache atau data runtime juga memunculkan wawasan dan kesalahan yang sama seperti di halaman.

Nilai Acak dan Stempel Waktu
Math.random(), Date.now(), dan crypto.randomUUID() menghasilkan nilai berbeda setiap dijalankan sehingga harus ditangani secara eksplisit. Untuk nilai unik per permintaan, await io() dipanggil sebelum operasi tersebut dan komponennya dibungkus dengan <Suspense>. Jika kode harus menunggu permintaan pengguna yang sebenarnya, digunakan connection() sebagai pengganti io(). Alternatif lain, hasilnya disimpan dalam cache sehingga semua pengguna melihat nilai yang sama hingga divalidasi ulang. Overlay pengembang akan menunjukkan wawasan blocking-prerender-random, blocking-prerender-current-time, atau blocking-prerender-crypto beserta cara memperbaikinya.

Nilai yang Dapat Diprediksi
Impor modul, I/O sinkron, dan komputasi murni selalu memberikan hasil yang sama, sehingga komponennya otomatis di-prerender ke HTML statis. Sumber daya lokal yang sama untuk setiap permintaan, seperti font atau file konfigurasi, sebaiknya dibaca sekali pada lingkup modul. Jika harus dibaca saat rendering dan dipakai ulang, operasinya dibungkus dengan use cache. Jika bergantung pada permintaan atau dapat berubah, datanya dibaca saat permintaan. Sebagai contoh, await readFile() di dalam komponen dianggap data tidak di-cache sehingga harus berada dalam use cache atau di belakang <Suspense>, sedangkan untuk file konfigurasi yang tetap, lingkup modul merupakan pilihan paling sederhana.

Pra-rendering
Saat build, Next.js merender pohon komponen rute. Hasil use cache masuk ke shell statis selama masa berlakunya tidak terlalu singkat, fallback <Suspense> masuk ke shell statis sementara kontennya menyusul, dan nilai yang dapat diprediksi seperti impor modul, fs.readFileSync, serta komputasi murni disertakan otomatis. Untuk nilai acak, digunakan io() dengan <Suspense> agar unik per permintaan, atau use cache agar sama bagi semua pengguna.
Hasilnya berupa shell statis berisi HTML untuk pemuatan awal dan RSC Payload untuk navigasi klien. Pendekatan ini disebut Partial Prerendering (PPR), yaitu perilaku default Komponen Cache. Shell tersebut dapat disajikan langsung dari CDN sehingga navigasi terasa instan. Jika parameter dinamis diketahui, shell berisi konten konkretnya. Jika tidak, digunakan App Shell, lalu Regenerasi Statis Inkremental mengisi versi konkret setelah kunjungan pertama. Komponen yang tidak dapat diselesaikan saat pra-rendering akan memunculkan wawasan validasi dan harus di-cache, dipindahkan ke dalam <Suspense>, atau rutenya dikecualikan.

Memaksimalkan Shell Statis
Semakin dalam pekerjaan asinkron diletakkan di pohon komponen, semakin banyak bagian halaman yang dapat di-prerender. Misalnya, jika params yang tidak disediakan generateStaticParams dibaca di tingkat teratas layout, layout tidak dapat di-prerender. Sebaiknya promise params diteruskan ke bawah dan ditunggu di komponen anak. Dengan demikian, <Sidebar />, {children}, dan fallback Suspense masuk ke shell statis, sedangkan hanya SlugHeading yang dialirkan saat permintaan. Prinsip ini juga berlaku untuk cookies(), headers(), searchParams, pengambilan data, dan pola React.cache.

Navigasi Instan
Sejak versi 16.0.0, Komponen Cache memverifikasi bahwa kunjungan langsung ke suatu rute menghasilkan shell statis. Navigasi klien berbeda karena batas <Suspense> yang mencakup kunjungan langsung belum tentu ikut dirender saat transisi. Oleh karena itu, navigasi ini juga divalidasi, dan perbaikannya dapat berupa membungkus data dengan <Suspense>, menyimpannya dengan use cache, atau memindahkannya ke tempat akses terjadi.

Pra-pengambilan (Prefetching)
Jika Partial Prefetching aktif, router melakukan prefetch App Shell setiap rute, termasuk konten statis serta data sesi dari cookies() dan headers(). Agar konten ter-cache yang bergantung pada URL, seperti searchParams atau params, ikut di-prefetch, tautan diberi prefetch={true}. Dengan <Link prefetch={true}>, Next.js merender ulang pohon komponen rute tujuan menggunakan URL yang sudah diketahui.
Pada tahap ini, use cache yang menerima nilai runtime sebagai argumen ikut dalam prefetc
  <input type="hidden" name="noteId" value={noteId} />h per tautan, use cache: private dijalankan di server dan hasilnya disimpan di browser, sedangkan fallback <Suspense> tetap tampil sampai konten yang tidak di-cache tiba. Prefetch per tautan memerlukan satu pemanggilan server untuk setiap tautan.
Sebagai contoh, pada kunjungan langsung, <Results> dialirkan di belakang fallback. Namun, ketika <Link> menuju /search?q=shoes di-prefetch, searchParams diselesaikan dari URL tersebut sehingga hasil search yang di-cache sudah siap sebelum diklik dan dipakai ulang hingga stale habis atau searchParams berubah. Pola lengkap dan semua mode prefetch dijelaskan pada panduan terkait.

Lokasi Penyimpanan Konten Cache
Output fungsi yang di-cache diubah menjadi RSC Payload, baik saat build maupun runtime, dan cacheLife mengatur berapa lama setiap salinannya tetap baru. Hasil pra-render berupa HTML dan RSC Payload disimpan di disk pada self-hosting atau di penyimpanan permanen platform di belakang CDN, dengan revalidate dan expire mengatur waktu pembangunan ulang. Penyimpanan bersama secara default berada di memori tiap instance, sedangkan use cache: remote memindahkannya ke cache handler permanen yang dipakai semua instance, yang baru menguntungkan jika hit rate tinggi. Di browser, payload diperbarui sesuai jendela stale, dan hasil use cache: private hanya disimpan di sini.
Hasil pra-render dan cache memori terbatas pada satu deployment, sehingga deployment baru dimulai dari kosong. Sementara itu, entri cache handler permanen seperti use cache: remote dapat terus dipakai selama kode fungsinya tidak berubah karena kunci cache berasal dari kode tersebut.

Regenerasi Statis Inkremental
Pada rute dinamis, URL yang terdaftar di generateStaticParams di-prerender saat build. URL lain disajikan dengan App Shell terlebih dahulu, lalu diperbarui di latar belakang dan di-cache untuk pengunjung berikutnya.

Bot dan Crawler
Dengan Partial Prerendering, metadata dapat bersifat dinamis dan dialirkan setelah shell statis. Sebagian bot dan crawler tidak dapat menangani hal ini karena metadata harus ada di tag <head>. Next.js mengenalinya melalui user agent, lalu merender halaman secara dinamis. Oleh karena itu, sumber data yang tersedia saat build juga harus tersedia saat permintaan agar bot tidak menerima kesalahan 500.

## Attribute
Tidak ada pembahasan khusus pada materi ini.

## Example
### code snipet 1
**code 1 : Menyimpan Cookie dengan Server Action**
```ts
export async function setFavoriteCategoryAction(formData: FormData): Promise<void> {
  const category = String(formData.get('category') ?? 'Semua')
  const cookieStore = await cookies()

  cookieStore.set('perpus_filter', category, {
    path: '/',
    maxAge: 60 * 60 * 24 * 7,
    sameSite: 'lax',
  })

  revalidatePath('/mutating-data')
  refresh()
}
```

### code snipet 2
**code 2 : Membaca Cookie di Server Component**
```tsx
async function FavoriteCategoryPanel() {
  const cookieStore = await cookies()
  const saved = cookieStore.get('perpus_filter')?.value ?? 'Semua'
  const books = listBooks(saved)
  // ...
}
```

### code snipet 3
**code 3 : Penghitung Kunjungan dengan useEffect & useRef**
```tsx
export function ViewCounter() {
  const [views, setViews] = useState<number | null>(null)
  const alreadyTracked = useRef(false)

  useEffect(() => {
    if (alreadyTracked.current) return
    alreadyTracked.current = true
    trackViewAction().then(setViews)
  }, [])
  // ...
}

export async function trackViewAction(): Promise<number> {
  return incrementPageViews()
}
```

### code snipet 4
**code 4 : Server Action (Toggle & Hapus Catatan)**
```ts
export async function toggleNoteAction(formData: FormData): Promise<void> {
  toggleNoteDone(String(formData.get('noteId') ?? ''))
  revalidatePath('/mutating-data')
  refresh()
}

export async function deleteNoteAction(formData: FormData): Promise<void> {
  deleteNote(String(formData.get('noteId') ?? ''))
  revalidatePath('/mutating-data')
  refresh()
}
```

### code snipet 5
**code 5 : Form Tombol Terpisah di Komponen UI**
```tsx
<form action={toggleNoteAction}>
  <input type="hidden" name="noteId" value={noteId} />
  <SubmitButton label={done ? 'Tandai Belum' : 'Tandai Selesai'} pendingLabel="Menyimpan..." />
</form>

<form action={deleteNoteAction}>
  <SubmitButton label="Hapus" pendingLabel="Menghapus..." />
</form>
```

## Security and Privacy
Data sesi dari cookies() atau headers() di App Shell bersifat khusus per sesi dan disimpan di klien, bukan di cache server bersama.
Hasil use cache: private hanya disimpan di browser.
Argumen fungsi menjadi bagian dari kunci cache, sehingga input berbeda menghasilkan entri terpisah.

## Technical Summary
Direktif: use cache, use cache: private, dan use cache: remote.
Masa berlaku: cacheLife.
Data yang selalu baru: bungkus dengan <Suspense>.
Model rendering: Partial Prerendering (PPR).
Rute dinamis: generateStaticParams dan Regenerasi Statis Inkremental.

## Spesifications
Tidak ada pembahasan khusus pada materi ini.

## Compability
Tidak ada pembahasan khusus pada materi ini.

## Reference
Vercel. (2026, December 15). Caching. Next.js. https://nextjs.org/docs/app/getting-started/caching
