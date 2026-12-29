---
date: 2026-12-28T09:00:00+07:00
title: "Background Jobs"
group: "Next.js"
sorts: 4
terms: "programing"
owner: Syaqira Putri Hardianti
description: "Executing tasks outside of the main request (such as analytics, emails, upload processing, AI model invocation, or synchronization) so that the user does not have to wait."
---

## General

Menjalankan pekerjaan di luar request (analitik, email, pemrosesan upload, pemanggilan model AI, sinkronisasi) agar pengguna tidak menunggu.

## Attribute

| Atribut | Nilai |
| --- | --- |
| Framework | Next.js |
| Alat | `after`, Workflow SDK (paket `workflow`) |

| | `after` | Workflow SDK |
| --- | --- | --- |
| Berjalan di | Request yang sama, setelah respons | Antrean, di luar request |
| Durasi | Sampai `maxDuration` route | Menit hingga bulan, dibagi per langkah |
| Jika gagal | Pekerjaan hilang | Langkah diulang |
| Cocok untuk | Logging, analitik | Email, pembayaran, pemrosesan data, agen AI |

Patokan: jika kehilangan pekerjaan itu dianggap bug, gunakan workflow.

## Example

### code snipet 1

**`after`**

```ts filename="app/api/posts/route.ts"
import { after } from 'next/server'
import { db } from '@/lib/db'
import { logEvent } from '@/lib/analytics'

export async function POST(request: Request) {
  const post = await db.post.create({ data: await request.json() })

  after(async () => {
    await logEvent('post_created', { postId: post.id })
  })

  return Response.json(post)
}
```

### code snipet 2

**Konfigurasi Workflow SDK**

```ts filename="next.config.ts"
import type { NextConfig } from 'next'
import { withWorkflow } from 'workflow/next'

const nextConfig: NextConfig = {}

export default withWorkflow(nextConfig)
```

### code snipet 3

**Menulis workflow**

```ts filename="workflows/onboarding.ts"
import { sleep } from 'workflow'
import { db } from '@/lib/db'
import { sendEmail } from '@/lib/email'

export async function onboardUser(email: string) {
  'use workflow'
  const user = await createUser(email)
  await send(user.email, 'welcome')
  await sleep('3d') // jeda tanpa memakai komputasi
  await send(user.email, 'follow-up')
  return { userId: user.id }
}

async function createUser(email: string) {
  'use step'
  // upsert: aman bila langkah diulang
  return db.user.upsert({ where: { email }, create: { email }, update: {} })
}

async function send(to: string, template: string) {
  'use step'
  await sendEmail({ to, template })
}
```

### code snipet 4

**Memulai workflow**

```ts filename="app/api/signup/route.ts"
import { start } from 'workflow/api'
import { onboardUser } from '@/workflows/onboarding'

export async function POST(request: Request) {
  const { email } = await request.json()
  const run = await start(onboardUser, [email])
  return Response.json({ runId: run.runId })
}
```

### code snipet 5

**Cek status**

```ts filename="app/api/runs/[runId]/route.ts"
import { getRun } from 'workflow/api'

export async function GET(
  request: Request,
  { params }: RouteContext<'/api/runs/[runId]'>
) {
  const { runId } = await params
  const run = getRun(runId)

  if (!(await run.exists)) {
    return Response.json({ error: 'Run not found' }, { status: 404 })
  }
  return Response.json({ status: await run.status })
}
```

## Security and Privacy

- Token hook mengidentifikasi run, **bukan** mengotorisasi pemanggil; verifikasi pengguna sebelum `resumeHook`.
- Pada Postgres World, route eksekusi workflow tidak terautentikasi secara bawaan; batasi aksesnya di reverse proxy.
- Argumen dan hasil langkah disimpan; pertimbangkan data sensitif yang dikirim.

## Technical Summary

- `'use workflow'` mengoordinasi; `'use step'` adalah satuan kerja yang hasilnya disimpan.
- Langkah bisa berjalan lebih dari sekali, jadi harus idempoten; `FatalError` menghentikan pengulangan.
- Efek samping (database, jaringan) diletakkan di dalam step.
- Kecualikan `.well-known/workflow/` dari matcher Proxy.
- Dashboard lokal: `npx workflow web`.

## Spesifications

- Instalasi: `npm install workflow`.
- Penyimpanan run disebut *World*, dipilih lewat `WORKFLOW_TARGET_WORLD`.
- Argumen dan hasil harus dapat diserialisasi.

## Compability

| Platform | World |
| --- | --- |
| Vercel | Tanpa konfigurasi (Vercel Workflow) |
| Node.js / Docker | Postgres World |
| Serverless lain | World dengan antrean lewat HTTP |
| Development | Local World (filesystem) |

## Reference

- Vercel. (n.d.). *How to run background jobs and long-running tasks*. Next.js. Diakses 27 Desember 2026, dari https://nextjs.org/docs/app/guides/background-jobs
