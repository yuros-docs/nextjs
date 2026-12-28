Date: 2026-12-24T09:00:00+07:00
Title: Caching
Group: Next.js
Sorts: 1
Terms: 
Owner: Ika Rahmawati
Description: Berisi penjelasan tentang Caching

## General
Caching merupakan teknik menyimpan hasil pengambilan data dan komputasi lainnya agar permintaan yang sama dapat dilayani lebih cepat tanpa mengulang prosesnya.

Mengaktifkan Komponen Cache
Aplikasi App Router baru yang dibuat dengan `create-next-app` menggunakan pengaturan yang direkomendasikan sudah mengaktifkan Komponen Cache dan Partial Prefetching. Pada aplikasi lama atau yang dibuat manual, keduanya diaktifkan dengan menambahkan opsi `cacheComponents` dan `partialPrefetching` ke file konfigurasi Next. Opsi `partialPrefetching` perlu diatur secara eksplisit agar tidak muncul peringatan, sedangkan nilai `false` hanya digunakan saat memigrasi aplikasi yang memakai Cache Components sebelum Partial Prefetching. Pada rilis utama berikutnya, kedua fitur akan selalu aktif dan opsi tersebut dihapus.

Penggunaan
Direktif `use cache` menyimpan nilai kembalian fungsi dan komponen asinkron dalam cache. Penerapannya dapat dilakukan pada tingkat data, misalnya `getProducts()` dan `getUser(id)`, atau pada tingkat UI, misalnya `async function BlogPosts()`. Direktif ini memberikan masa berlaku yang digunakan Next.js untuk validasi ulang berbasis waktu dan optimasi rendering. Argumen serta nilai dari cakupan induk otomatis menjadi bagian dari kunci cache, sehingga input berbeda menghasilkan entri cache yang terpisah.

Cache Tingkat Data
Direktif `use cache` ditambahkan di bagian atas isi fungsi asinkron yang mengambil data. Cara ini berguna ketika data yang sama dipakai di beberapa komponen atau perlu disimpan terpisah dari UI.

Cache Tingkat UI
Untuk menyimpan seluruh komponen, halaman, atau layout, direktif `use cache` ditambahkan di bagian atas isinya.

Streaming Data yang Tidak Di-cache
Komponen yang memerlukan data baru pada setiap permintaan, misalnya dari API atau basis data, tidak menggunakan `"use cache"`, melainkan dibungkus dengan `<Suspense>` beserta UI fallback. Sebagai contoh, `<p>Loading posts...</p>` masuk ke shell statis, sedangkan postingan dialirkan saat ada permintaan. Tanpa `<Suspense>`, overlay pengembang akan menampilkan wawasan blocking route beserta cara memperbaikinya. Namun, `<Suspense>` tidak otomatis membuat komponen dirender secara dinamis. Komponen yang hanya melakukan pekerjaan sinkron tetap selesai saat pra-rendering, baik dibungkus `<Suspense>` maupun tidak.

Bekerja dengan API Runtime
API runtime memerlukan informasi yang baru tersedia saat ada permintaan, yaitu `cookies` untuk data cookie pengguna, `headers` untuk header permintaan, `searchParams` untuk parameter kueri URL, dan `params` untuk parameter rute dinamis. Pada `params`, `generateStaticParams` dapat digunakan untuk pra-rendering nilai tertentu saat build, atau ISR dengan Komponen Cache untuk menyajikan App Shell selama parameter yang belum dikenal diselesaikan di latar belakang.
Komponen yang mengakses API runtime harus dibungkus dengan `<Suspense>`. Jika tidak, muncul wawasan blocking route yang sama. Data runtime juga dapat diberi masa berlaku cache dengan `"use cache: private"`, yang memungkinkan fungsi pembaca cookie, header, atau `searchParams` disertakan dalam prefetch. Alternatif untuk `use cache: private` adalah mengambil nilai runtime, lalu meneruskannya ke fungsi cache bersama.

Meneruskan Nilai Runtime ke Fungsi yang Di-cache
Nilai dari API runtime dapat diteruskan sebagai argumen ke fungsi yang di-cache. Misalnya, `<CachedContent />` dijalankan jika belum ada entri cache yang cocok, lalu hasilnya disimpan untuk permintaan berikutnya dengan `sessionId` yang sama. Dengan pola ini, prefetching dapat melakukan prerender `<CachedContent />` menggunakan sesi pengguna sebelum tautan diklik, meskipun entri di server jarang bertahan. Hasilnya dianggap masih baru oleh klien selama jendela `stale` pada `cacheLife`.

Statis, Ter-cache, dan Streaming
Dalam satu halaman, konten statis, konten ter-cache, dan konten streaming dapat digabungkan. Saat pra-rendering, header statis, postingan blog dengan `use cache`, dan fallback preferensi pengguna menjadi bagian shell statis, sedangkan preferensi dari cookie dialirkan saat ada permintaan. Membaca `cookies()` tidak lagi membuat seluruh rute menjadi dinamis karena batas Suspense menyediakan fallback, sementara konten statis dan ter-cache tetap dikirim dalam HTML awal.
Serupa dengan `<Suspense>`, error boundary dipasang di sekitar subpohon yang berpotensi gagal, menggunakan `catchError` untuk tingkat komponen atau konvensi file `error.js` untuk tingkat rute. Pada `generateMetadata` dan `generateViewport`, data yang tidak di-cache atau data runtime juga memunculkan wawasan dan kesalahan yang sama seperti di halaman.

Nilai Acak dan Stempel Waktu
`Math.random()`, `Date.now()`, dan `crypto.randomUUID()` menghasilkan nilai berbeda setiap dijalankan sehingga harus ditangani secara eksplisit. Untuk nilai unik per permintaan, `await io()` dipanggil sebelum operasi tersebut dan komponennya dibungkus dengan `<Suspense>`. Jika kode harus menunggu permintaan pengguna yang sebenarnya, digunakan `connection()` sebagai pengganti `io()`. Alternatif lain, hasilnya disimpan dalam cache sehingga semua pengguna melihat nilai yang sama hingga divalidasi ulang. Overlay pengembang akan menunjukkan wawasan blocking-prerender-random, blocking-prerender-current-time, atau blocking-prerender-crypto beserta cara memperbaikinya.

Nilai yang Dapat Diprediksi
Impor modul, I/O sinkron, dan komputasi murni selalu memberikan hasil yang sama, sehingga komponennya otomatis di-prerender ke HTML statis. Sumber daya lokal yang sama untuk setiap permintaan, seperti font atau file konfigurasi, sebaiknya dibaca sekali pada lingkup modul. Jika harus dibaca saat rendering dan dipakai ulang, operasinya dibungkus dengan `use cache`. Jika bergantung pada permintaan atau dapat berubah, datanya dibaca saat permintaan. Sebagai contoh, `await readFile()` di dalam komponen dianggap data tidak di-cache sehingga harus berada dalam `use cache` atau di belakang `<Suspense>`, sedangkan untuk file konfigurasi yang tetap, lingkup modul merupakan pilihan paling sederhana.

Pra-rendering
Saat build, Next.js merender pohon komponen rute. Hasil `use cache` masuk ke shell statis selama masa berlakunya tidak terlalu singkat, fallback `<Suspense>` masuk ke shell statis sementara kontennya menyusul, dan nilai yang dapat diprediksi seperti impor modul, `fs.readFileSync`, serta komputasi murni disertakan otomatis. Untuk nilai acak, digunakan `io()` dengan `<Suspense>` agar unik per permintaan, atau `use cache` agar sama bagi semua pengguna.
Hasilnya berupa shell statis berisi HTML untuk pemuatan awal dan RSC Payload untuk navigasi klien. Pendekatan ini disebut Partial Prerendering (PPR), yaitu perilaku default Komponen Cache. Shell tersebut dapat disajikan langsung dari CDN sehingga navigasi terasa instan. Jika parameter dinamis diketahui, shell berisi konten konkretnya. Jika tidak, digunakan App Shell, lalu Regenerasi Statis Inkremental mengisi versi konkret setelah kunjungan pertama. Komponen yang tidak dapat diselesaikan saat pra-rendering akan memunculkan wawasan validasi dan harus di-cache, dipindahkan ke dalam `<Suspense>`, atau rutenya dikecualikan.

Memaksimalkan Shell Statis
Semakin dalam pekerjaan asinkron diletakkan di pohon komponen, semakin banyak bagian halaman yang dapat di-prerender. Misalnya, jika `params` yang tidak disediakan `generateStaticParams` dibaca di tingkat teratas layout, layout tidak dapat di-prerender. Sebaiknya promise `params` diteruskan ke bawah dan ditunggu di komponen anak. Dengan demikian, `<Sidebar />`, `{children}`, dan fallback Suspense masuk ke shell statis, sedangkan hanya `SlugHeading` yang dialirkan saat permintaan. Prinsip ini juga berlaku untuk `cookies()`, `headers()`, `searchParams`, pengambilan data, dan pola `React.cache`.

Navigasi Instan
Sejak versi 16.0.0, Komponen Cache memverifikasi bahwa kunjungan langsung ke suatu rute menghasilkan shell statis. Navigasi klien berbeda karena batas `<Suspense>` yang mencakup kunjungan langsung belum tentu ikut dirender saat transisi. Oleh karena itu, navigasi ini juga divalidasi, dan perbaikannya dapat berupa membungkus data dengan `<Suspense>`, menyimpannya dengan `use cache`, atau memindahkannya ke tempat akses terjadi.

Pra-pengambilan (Prefetching)
Jika Partial Prefetching aktif, router melakukan prefetch App Shell setiap rute, termasuk konten statis serta data sesi dari `cookies()` dan `headers()`. Agar konten ter-cache yang bergantung pada URL, seperti `searchParams` atau `params`, ikut di-prefetch, tautan diberi `prefetch={true}`. Dengan `<Link prefetch={true}>`, Next.js merender ulang pohon komponen rute tujuan menggunakan URL yang sudah diketahui.
Pada tahap ini, `use cache` yang menerima nilai runtime sebagai argumen ikut dalam prefetch per tautan, `use cache: private` dijalankan di server dan hasilnya disimpan di browser, sedangkan fallback `<Suspense>` tetap tampil sampai konten yang tidak di-cache tiba. Prefetch per tautan memerlukan satu pemanggilan server untuk setiap tautan.
Sebagai contoh, pada kunjungan langsung, `<Results>` dialirkan di belakang fallback. Namun, ketika `<Link>` menuju `/search?q=shoes` di-prefetch, `searchParams` diselesaikan dari URL tersebut sehingga hasil `search` yang di-cache sudah siap sebelum diklik dan dipakai ulang hingga `stale` habis atau `searchParams` berubah. Pola lengkap dan semua mode `prefetch` dijelaskan pada panduan terkait.

Lokasi Penyimpanan Konten Cache
Output fungsi yang di-cache diubah menjadi RSC Payload, baik saat build maupun runtime, dan `cacheLife` mengatur berapa lama setiap salinannya tetap baru. Hasil pra-render berupa HTML dan RSC Payload disimpan di disk pada self-hosting atau di penyimpanan permanen platform di belakang CDN, dengan `revalidate` dan `expire` mengatur waktu pembangunan ulang. Penyimpanan bersama secara default berada di memori tiap instance, sedangkan `use cache: remote` memindahkannya ke cache handler permanen yang dipakai semua instance, yang baru menguntungkan jika hit rate tinggi. Di browser, payload diperbarui sesuai jendela `stale`, dan hasil `use cache: private` hanya disimpan di sini.
Hasil pra-render dan cache memori terbatas pada satu deployment, sehingga deployment baru dimulai dari kosong. Sementara itu, entri cache handler permanen seperti `use cache: remote` dapat terus dipakai selama kode fungsinya tidak berubah karena kunci cache berasal dari kode tersebut.

Regenerasi Statis Inkremental
Pada rute dinamis, URL yang terdaftar di `generateStaticParams` di-prerender saat build. URL lain disajikan dengan App Shell terlebih dahulu, lalu diperbarui di latar belakang dan di-cache untuk pengunjung berikutnya.

Bot dan Crawler
Dengan Partial Prerendering, metadata dapat bersifat dinamis dan dialirkan setelah shell statis. Sebagian bot dan crawler tidak dapat menangani hal ini karena metadata harus ada di tag `<head>`. Next.js mengenalinya melalui user agent, lalu merender halaman secara dinamis. Oleh karena itu, sumber data yang tersedia saat build juga harus tersedia saat permintaan agar bot tidak menerima kesalahan 500.


## Example
**code 1 : Data level Caching**
// src/lib/cached-queries.ts
export async function getCachedBooksData(): Promise<CachedBooksResult> {
  'use cache'
  cacheLife('minutes')

  const books = listBooks()
  return {
    books,
    total: books.length,
    cachedAt: new Date().toISOString(),
  }
}
// src/app/caching/page.tsx
export default async function CachingPage() {
  const { books, total, cachedAt } = await getCachedBooksData()

  return (
    <div className="space-y-6">
      <section className="rounded-2xl border border-slate-200 bg-white p-6">
        <p className="text-xs font-semibold uppercase tracking-wider text-blue-700">Materi 03</p>
        <h1 className="mt-2 text-2xl font-bold text-slate-900 sm:text-3xl">Caching</h1>
        <p className="mt-2 max-w-3xl text-sm leading-relaxed text-slate-600">
          Lima cara memakai cache di Next.js 16 dengan pengaturan cacheComponents. Fungsi dan
          komponen yang ditandai use cache disimpan hasilnya, sementara bagian yang butuh data
          terbaru dialirkan lewat Suspense supaya kerangka halaman tetap bisa disajikan statis.
        </p>
        <p className="mt-3 text-sm text-slate-600">
          Penjelasan lengkap beserta potongan kode: <code className="rounded bg-slate-100 px-1 py-0.5 text-xs">docs/03-caching.md</code>
        </p>
      </section>

      <ContohCard
        nomor="1"
        judul="Data-level Caching pada Fungsi Data"
        ringkas="getCachedBooksData() memakai use cache dan cacheLife('minutes'). Daftar buku beserta cachedAt disimpan, jadi fungsi ini tidak menyentuh store lagi sampai cache kedaluwarsa."
        berkas="src/lib/cached-queries.ts"
      >
        <div className="overflow-hidden rounded-lg border border-slate-200">
          <table className="w-full text-left text-sm">
            <thead className="bg-slate-50 text-xs uppercase tracking-wide text-slate-500">
              <tr>
                <th className="px-3 py-2 font-semibold">Judul</th>
                <th className="px-3 py-2 font-semibold">Kategori</th>
                <th className="px-3 py-2 font-semibold">Tahun</th>
                <th className="px-3 py-2 font-semibold">Suka</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-100">
              {books.map((book) => (
                <tr key={book.id}>
                  <td className="px-3 py-2">
                    <p className="font-medium text-slate-900">{book.title}</p>
                    <p className="text-xs text-slate-500">{book.author}</p>
                  </td>
                  <td className="px-3 py-2 text-slate-700">{book.category}</td>
                  <td className="px-3 py-2 text-slate-700">{book.year}</td>
                  <td className="px-3 py-2 text-slate-700">{book.likes}</td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
        <p className="text-xs text-slate-500">
          {total} buku · cache dibuat {formatWaktu(cachedAt)}
        </p>
      </ContohCard>

      <ContohCard
        nomor="2"
        judul="UI-level Caching pada Komponen Server"
        ringkas="Direktif use cache diletakkan langsung di dalam komponen CachedCatalogSummary, sehingga yang disimpan adalah HTML ringkasan katalog, bukan cuma datanya."
        berkas="src/app/caching/components/CachedUiWidgets.tsx"
      >
        <CachedCatalogSummary />
      </ContohCard>

      <ContohCard
        nomor="3"
        judul="Streaming Data Uncached dengan Suspense"
        ringkas="LiveRequestInfo menunggu connection() lalu membaca waktu server dan jumlah catatan terbaru. Komponen ini dibungkus Suspense, jadi shell halaman tetap statis dan bagian ini menyusul setelah siap."
        berkas="src/app/caching/components/CachedUiWidgets.tsx"
      >
        <Suspense fallback={<FallbackKotak label="Menyiapkan info request..." />}>
          <LiveRequestInfo />
        </Suspense>
      </ContohCard>

      <ContohCard
        nomor="4"
        judul="Nilai Runtime cookies() Dioper ke Fungsi Cached"
        ringkas="Cookie caching_category dibaca di komponen dinamis, lalu nilainya dikirim sebagai argumen ke getCachedBooksByCategory(category). Setiap kategori mendapat entri cache sendiri. Tombol di bawah memanggil Server Action untuk mengganti cookie."
        berkas="src/app/caching/components/CachedUiWidgets.tsx · CategoryCookiePicker.tsx · actions.ts"
      >
        <Suspense fallback={<FallbackKotak label="Membaca cookie dan memuat katalog kategori..." />}>
          <CookieCategorySection />
        </Suspense>
      </ContohCard>

      <ContohCard
        nomor="5"
        judul="Timestamp Cached vs Timestamp Dinamis"
        ringkas="Dua kartu berdampingan: kiri berasal dari getCachedSnapshot() yang nilainya dibekukan cache, kanan dari LiveTimestamp yang memanggil connection() dan berubah tiap request. Refresh halaman untuk melihat perbedaannya."
        berkas="src/app/caching/components/CachedUiWidgets.tsx · src/lib/cached-queries.ts"
      >
        <div className="grid gap-3 sm:grid-cols-2">
          <CachedSnapshotPanel />
          <Suspense fallback={<FallbackKotak label="Menghitung waktu langsung..." />}>
            <LiveTimestamp />
          </Suspense>
        </div>
      </ContohCard>

      <section className="rounded-xl border border-slate-200 bg-white p-5">
        <h2 className="text-base font-semibold text-slate-900">Lanjut ke materi berikutnya</h2>
        <p className="mt-1 text-sm text-slate-600">
          Kalau cache perlu disegarkan lebih awal, lanjut ke halaman revalidating.
        </p>
        <Link
          href="/revalidating"
          className="mt-3 inline-block rounded-lg bg-blue-700 px-3.5 py-2 text-sm font-medium text-white transition hover:bg-blue-800"
        >
          Buka Revalidating &rarr;
        </Link>
      </section>
    </div>
  )
}

**code 2 : UI level Caching**
// src/app/caching/components/CachedUiWidgets.tsx
export async function CachedCatalogSummary() {
  'use cache'
  cacheLife('minutes')
  cacheTag('ringkasan-katalog')

  const notes = listNotes()
  const totalCatatan = notes.length
  const catatanSelesai = notes.filter((note) => note.done).length

  return (
    <div className="rounded-xl border border-slate-200 bg-white p-5">
      <div className="flex flex-wrap items-start justify-between gap-2">
        <h3 className="text-base font-semibold text-slate-900">Ringkasan Katalog (markup di-cache)</h3>
        <span className="rounded-md bg-blue-50 px-2 py-0.5 text-xs font-semibold text-blue-700">
          UI cache
        </span>
      </div>
      <dl className="mt-4 grid gap-3 sm:grid-cols-3">
        <div className="rounded-lg bg-slate-50 p-3">
          <dt className="text-xs font-medium text-slate-500">Total catatan kuliah</dt>
          <dd className="mt-1 text-xl font-bold text-slate-900">{totalCatatan}</dd>
        </div>
        <div className="rounded-lg bg-slate-50 p-3">
          <dt className="text-xs font-medium text-slate-500">Catatan selesai</dt>
          <dd className="mt-1 text-xl font-bold text-slate-900">{catatanSelesai}</dd>
        </div>
        <div className="rounded-lg bg-slate-50 p-3">
          <dt className="text-xs font-medium text-slate-500">Waktu render cache</dt>
          <dd className="mt-1 text-sm font-semibold text-slate-900">
            {formatWaktu(new Date().toISOString())}
          </dd>
        </div>
      </dl>
      <p className="mt-3 text-xs leading-relaxed text-slate-500">
        Seluruh elemen di kartu ini lahir di dalam komponen yang memakai direktif use cache, jadi
        HTML-nya disimpan bersama hasil cache dan tidak dihitung ulang pada request berikutnya.
      </p>
    </div>
  )
}

**code 3 : Streaming Data Uncached dengan <Suspense>**
// src/app/caching/components/CachedUiWidgets.tsx
export async function LiveRequestInfo() {
  await connection()

  const waktuServer = new Date().toISOString()
  const notes = listNotes()
  const terbaru = notes[0]

  return (
    <div className="rounded-xl border border-slate-200 bg-white p-5">
      <div className="flex flex-wrap items-start justify-between gap-2">
        <h3 className="text-base font-semibold text-slate-900">Info Request Langsung</h3>
        <span className="rounded-md bg-amber-50 px-2 py-0.5 text-xs font-semibold text-amber-700">
          uncached
        </span>
      </div>
      <ul className="mt-4 space-y-2 text-sm text-slate-700">
        <li>
          <span className="font-medium text-slate-500">Waktu server:</span> {formatWaktu(waktuServer)}
        </li>
        <li>
          <span className="font-medium text-slate-500">Jumlah catatan terbaru:</span> {notes.length}{' '}
          catatan
        </li>
        <li>
          <span className="font-medium text-slate-500">Catatan paling atas:</span>{' '}
          {terbaru ? `${terbaru.title} (${terbaru.course})` : 'belum ada catatan'}
        </li>
      </ul>
      <p className="mt-3 text-xs leading-relaxed text-slate-500">
        Komponen ini menunggu connection() sebelum membaca waktu, lalu dialirkan terpisah lewat
        Suspense. Kerangka halaman tetap statis dan langsung tampil.
      </p>
    </div>
  )
}
// potongan src/app/caching/page.tsx
        <Suspense fallback={<FallbackKotak label="Menyiapkan info request..." />}>
          <LiveRequestInfo />
        </Suspense>

**code 4 : Nilai Runtime cookies() Dioper ke Fungsi Cached**
// src/app/caching/components/CachedUiWidgets.tsx
export async function CookieCategorySection() {
  const cookieStore = await cookies()
  const category = cookieStore.get('caching_category')?.value ?? 'Semua'

  const { books, cachedAt } = await getCachedBooksByCategory(category)

  return (
    <div className="rounded-xl border border-slate-200 bg-white p-5">
      <div className="flex flex-wrap items-start justify-between gap-2">
        <h3 className="text-base font-semibold text-slate-900">
          Katalog per Kategori dari Cookie
        </h3>
        <span className="rounded-md bg-emerald-50 px-2 py-0.5 text-xs font-semibold text-emerald-700">
          cookie &rarr; argumen cache
        </span>
      </div>

      <p className="mt-2 text-sm text-slate-600">
        Cookie <code className="rounded bg-slate-100 px-1 py-0.5 text-xs">caching_category</code>{' '}
        bernilai <span className="font-semibold text-slate-900">{category}</span>. Setiap nilai
        kategori punya entri cache sendiri karena kategori dikirim sebagai argumen fungsi.
      </p>

      <div className="mt-4">
        <CategoryCookiePicker activeCategory={category} />
      </div>

      <ul className="mt-4 space-y-2">
        {books.length === 0 ? (
          <li className="rounded-lg bg-slate-50 p-3 text-sm text-slate-600">
            Belum ada buku untuk kategori ini.
          </li>
        ) : (
          books.map((book) => (
            <li key={book.id} className="rounded-lg bg-slate-50 p-3">
              <p className="text-sm font-semibold text-slate-900">{book.title}</p>
              <p className="mt-0.5 text-xs text-slate-600">
                {book.author} · {book.category} · {book.year}
              </p>
            </li>
          ))
        )}
      </ul>

      <p className="mt-3 text-xs text-slate-500">
        Cache dibuat pada {formatWaktu(cachedAt)} · {books.length} buku
      </p>
    </div>
  )
}
// src/lib/cached-queries.ts
export async function getCachedBooksByCategory(category: string): Promise<CachedCategoryResult> {
  'use cache'
  cacheLife('minutes')
  cacheTag(`kategori-${category}`)

  return {
    category,
    books: listBooks(category),
    cachedAt: new Date().toISOString(),
  }
}

Karena komponen ini memakai cookies(), ia wajib berada di dalam Suspense

<Suspense fallback={<FallbackKotak label="Membaca cookie dan memuat katalog kategori..." />}>
  <CookieCategorySection />
</Suspense>

**code 5 : Perbandingan Timestamp Cached Timestamp Dinamis**
// src/lib/cached-queries.ts
export async function getCachedSnapshot(): Promise<CachedSnapshot> {
  'use cache'
  cacheLife('hours')

  return {
    snapshotAt: new Date().toISOString(),
    catalogVersion: getCatalogMeta().version,
    totalBooks: listBooks().length,
  }
}
// src/app/caching/components/CachedUiWidgets.tsx
export async function CachedSnapshotPanel() {
  const { snapshotAt, catalogVersion, totalBooks } = await getCachedSnapshot()

  return (
    <div className="rounded-xl border border-slate-200 bg-white p-5">
      <span className="rounded-md bg-blue-50 px-2 py-0.5 text-xs font-semibold text-blue-700">
        dibekukan cache
      </span>
      <h3 className="mt-3 text-base font-semibold text-slate-900">Timestamp dari use cache</h3>
      <p className="mt-3 text-lg font-bold text-slate-900">{formatWaktu(snapshotAt)}</p>
      <p className="mt-2 text-sm text-slate-600">
        Versi katalog {catalogVersion} · {totalBooks} buku
      </p>
      <p className="mt-3 text-xs leading-relaxed text-slate-500">
        Nilai di atas diambil dari getCachedSnapshot(). Selama cache belum kedaluwarsa atau
        diinvalidasi, angkanya tidak berubah walau halaman di-refresh berkali-kali.
      </p>
    </div>
  )
}
// src/app/caching/components/CachedUiWidgets.tsx
export async function LiveTimestamp() {
  await connection()

  return (
    <div className="rounded-xl border border-slate-200 bg-white p-5">
      <span className="rounded-md bg-amber-50 px-2 py-0.5 text-xs font-semibold text-amber-700">
        dihitung ulang
      </span>
      <h3 className="mt-3 text-base font-semibold text-slate-900">Timestamp langsung</h3>
      <p className="mt-3 text-lg font-bold text-slate-900">
        {formatWaktu(new Date().toISOString())}
      </p>
      <p className="mt-2 text-sm text-slate-600">Nilai baru pada setiap request halaman.</p>
      <p className="mt-3 text-xs leading-relaxed text-slate-500">
        Komponen ini memanggil connection() lalu membaca waktu server, jadi hasilnya selalu segar
        dan dialirkan lewat Suspense.
      </p>
    </div>
  )
}
<div className="grid gap-3 sm:grid-cols-2">
  <CachedSnapshotPanel />
  <Suspense fallback={<FallbackKotak label="Menghitung waktu langsung..." />}>
    <LiveTimestamp />
  </Suspense>
</div>

## Reference
Vercel. (2026, December 4). _Caching_. Next.js. https://nextjs.org/docs/app/getting-started/caching 

