Date: 2026-12-24T09:00:00+07:00
Title: Mutating Data
Group: Next.js
Sorts: 1
Terms: 
Owner: Ika Rahmawati
Description: Berisi penjelasan tentang Mutating Data

## General
Data di Next.js bisa diubah dengan menggunakan React Server Functions. Bagian ini menjelaskan cara membuat dan memanggilnya. Sementara itu, perilaku khusus Next.js seperti respons dalam satu kali perjalanan, pengiriman berurutan, keamanan, dan deployment dibahas di panduan Server Actions and Mutations.

Apa itu Fungsi Server?
Fungsi Server adalah fungsi asinkron yang dijalankan di server. Fungsi tersebut wajib bersifat asinkron karena dipanggil dari klien melalui permintaan jaringan. Dalam konteks action atau mutasi, fungsi ini juga dinamakan Server Action.
Menurut konvensi, Server Action adalah fungsi asinkron yang dipakai bersama startTransition. Ini terjadi secara otomatis ketika fungsi diteruskan ke <form> lewat prop action atau ke <button> lewat prop formAction. Ketika aksi dipanggil, Next.js bisa mengembalikan UI yang telah diperbarui sekaligus data baru dalam satu kali perjalanan ke server. Di balik layar, aksi memakai metode POST, dan hanya metode HTTP itu yang dapat memanggilnya.

Membuat Fungsi Server
Fungsi Server didefinisikan dengan direktif use server. Direktif ini bisa diletakkan di bagian atas fungsi asinkron untuk menandai fungsi tersebut, atau di bagian atas file terpisah untuk menandai semua ekspor di file itu.

Komponen Server
Fungsi Server dapat ditulis langsung di dalam Komponen Server dengan menambahkan direktif use server di bagian atas isi fungsi.

Komponen Klien
Fungsi Server tidak dapat didefinisikan di Komponen Klien, namun dapat dipanggil dengan mengimpornya dari file yang memiliki direktif use server di bagian atas.

Meneruskan Aksi sebagai Properti
Sebuah aksi juga bisa diteruskan ke Komponen Klien sebagai prop.

Memanggil Fungsi Server
Ada dua cara utama untuk memanggil Fungsi Server, yakni melalui formulir di Komponen Server dan Klien, atau melalui penanganan peristiwa dan useEffect di Komponen Klien.

Formulir
React memperluas elemen HTML <form> sehingga Fungsi Server dapat dipanggil melalui properti action. Fungsi yang dipanggil dari formulir secara otomatis menerima objek FormData, dan datanya bisa diambil dengan metode bawaan FormData.Penanganan Peristiwa
Dalam Komponen Klien, Fungsi Server dapat dipanggil lewat event handler seperti onClick.

Contoh
Menampilkan Status Tertunda
Saat Server Function sedang berjalan, indikator loading dapat ditampilkan dengan hook React useActionState, yang mengembalikan nilai boolean pending.

Menyegarkan Data
Setelah data berubah, halaman saat ini bisa disegarkan dengan memanggil refresh dari next/cache di dalam Server Action agar router klien dan UI menampilkan kondisi terbaru. Akan tetapi, refresh() tidak memvalidasi ulang data yang diberi tag, sehingga untuk keperluan itu digunakan updateTag atau revalidateTag.

Validasi Ulang dan Pengalihan Setelah Mutasi
Setelah mutasi, cache Next.js dapat divalidasi ulang dengan memanggil revalidatePath atau revalidateTag di dalam Fungsi Server agar data terbaru ditampilkan. Bila pengguna perlu diarahkan ke halaman lain, redirect bisa dipanggil di dalam Fungsi Server. Pemanggilan redirect akan melempar pengecualian alur kontrol yang ditangani oleh framework, sehingga kode sesudahnya tidak dijalankan. Karena itu, jika data terbaru dibutuhkan, revalidatePath atau revalidateTag harus dipanggil terlebih dahulu.

Cookie
Cookie bisa dibaca, disimpan, dan dihapus di dalam Server Action dengan API cookies melalui get, set, dan delete. Saat cookie disimpan atau dihapus, Next.js merender ulang halaman saat ini beserta layout-nya di server sehingga UI menampilkan nilai cookie yang terbaru.

useEffect
Hook React useEffect dapat dipakai untuk memanggil Server Action ketika komponen dipasang atau dependensinya berubah. Pendekatan ini berguna untuk mutasi yang bergantung pada peristiwa global atau harus dipicu otomatis, seperti onKeyDown untuk pintasan aplikasi, hook intersection observer untuk infinite scroll, atau pembaruan jumlah tampilan saat komponen dipasang.

## Example
**code 1 : Form dengan Server Action**
<form action={createNoteAction} className="space-y-3">
  <input type="text" name="title" required />
  <input type="text" name="course" />
  <SubmitButton label="Tambah Catatan" pendingLabel="Menyimpan..." />
</form>
export async function createNoteAction(formData: FormData): Promise<void> {
  const title = String(formData.get('title') ?? '').trim()
  const course = String(formData.get('course') ?? '').trim()

  if (!title) return

  addNote(title, course)
  revalidatePath('/mutating-data')
  refresh()
}

**code 2 : Event handler dan pending state**
const [state, formAction, isPending] = useActionState(likeBookAction, {
  likes: initialLikes,
  message: '',
})

<form action={formAction}>
  <input type="hidden" name="bookId" value={bookId} />
  <button type="submit" disabled={isPending}>
    {isPending ? 'Menyimpan...' : 'Sukai Buku (+1)'}
  </button>
</form>
export async function likeBookAction(
  prevState: { likes: number; message: string },
  formData: FormData,
): Promise<{ likes: number; message: string }> {
  const updated = incrementBookLike(String(formData.get('bookId') ?? ''))

  if (!updated) {
    return { likes: prevState.likes, message: 'Buku tidak ditemukan.' }
  }

  revalidatePath('/mutating-data')
  refresh()

  return { likes: updated.likes, message: `${updated.title} sekarang punya ${updated.likes} suka.` }
}

**code 3 : Refresh dan revalidate**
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

Kedua tombol ini punya <form> masing-masing, jadi klik salah satu hanya menjalankan aksi milik tombol itu saja.
<form action={toggleNoteAction}>
  <input type="hidden" name="noteId" value={noteId} />
  <SubmitButton label={done ? 'Tandai Belum' : 'Tandai Selesai'} pendingLabel="Menyimpan..." />
</form>
<form action={deleteNoteAction}>
  <input type="hidden" name="noteId" value={noteId} />
  <SubmitButton label="Hapus" pendingLabel="Menghapus..." />
</form>

**code 4 : Redirect setelah mutasi**
export async function quickAddNoteAction(formData: FormData): Promise<void> {
  const title = String(formData.get('title') ?? '').trim()
  const course = String(formData.get('course') ?? '').trim()

  if (!title) {
    redirect('/mutating-data/baru')
  }

  addNote(title, course)
  revalidatePath('/mutating-data')

  redirect(`/mutating-data/baru?judul=${encodeURIComponent(title)}`)
}

redirect() menghentikan eksekusi fungsi lewat error internal, 
jadi revalidatePath() wajib dipanggil sebelumnya. Di halaman tujuan, searchParams dibaca sebagai Promise dalam <Suspense>

async function RedirectNotice({ searchParams }: { searchParams: Promise<{ judul?: string }> }) {
  const { judul } = await searchParams
  // ...
}

export default function NewNotePage({
  searchParams,
}: {
  searchParams: Promise<{ judul?: string }>
}) {
  return (
    <header className="rounded-2xl border border-slate-200 bg-white p-6">
      <Suspense fallback={<p className="mt-2 text-sm text-slate-500">Membaca parameter URL...</p>}>
        <div className="mt-2">
          <RedirectNotice searchParams={searchParams} />
        </div>
      </Suspense>
      {/* form tambah catatan lengkap memakai createNoteAction */}
    </header>
  )
}

**code 5 : Cookie di Server Action dan penghitung kunjungan**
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

cookies() harus di-await, lalu revalidatePath() memastikan server langsung membaca cookie terbaru. 
Komponen pembacanya dijalankan secara async di dalam <Suspense>

async function FavoriteCategoryPanel() {
  const cookieStore = await cookies()
  const saved = cookieStore.get('perpus_filter')?.value ?? 'Semua'
  const books = listBooks(saved)
  // ...
}

Kombinasi useEffect dan useRef memastikan penghitung kunjungan hanya berjalan sekali saat mount, 
meski React Strict Mode memicu effect dua kali di mode dev.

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

## Reference
Vercel. (2026, December 4). _Mutating data_. Next.js. https://nextjs.org/docs/app/getting-started/mutating-data 
