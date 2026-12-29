
---
date: 2026-12-24T09:00:00+07:00
title: "client-side data fetching"
group: "next.js"
sorts: 9
terms: "programming"
owner: Syaqira Putri Hardianti 
description: "Mengambil data di Client Component dengan pustaka data-fetching, opsional dengan data awal dari Server Component, serta menyelaraskan cache server dan klien."
---

## General
Mengambil data di Client Component dengan pustaka data-fetching, opsional dengan data awal dari Server Component, serta menyelaraskan cache server dan klien.

## Attribute
| Atribut | Nilai |
| --- | --- |
| Pustaka | SWR, TanStack Query (juga Apollo Client) |
| Tanpa pustaka | Kirim Promise dari server lalu buka dengan use() |

| Pola | SWR | TanStack Query |
| --- | --- | --- |
| Loading inline | useSWR | useQuery |
| Loading Suspense | useSWR + suspense: true | useSuspenseQuery |
| Data dari server | <SWRConfig fallback> | <HydrationBoundary> |

## Example

Conain of example of code

###  code snippet 1
*SWR*

tsx filename="app/product-autocomplete-swr.tsx"
'use client'

import useSWR from 'swr'

type Product = { id: string; name: string }

async function fetcher(url: string): Promise<Product[]> {
  const response = await fetch(url)
  if (!response.ok) throw new Error('Failed to fetch products')
  return response.json()
}

export function ProductAutocomplete({ query }: { query: string }) {
  const { data = [], error, isLoading } = useSWR(
    query ? `/api/products?query=${encodeURIComponent(query)}` : null,
    fetcher
  )

  if (!query) return null
  if (error) return <p>Gagal memuat produk.</p>
  if (isLoading) return <p>Memuat produk...</p>

  return (
    <ul>
      {data.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  )
}

###  code snippet 2
*TanStack Query: provider*

tsx filename="app/products/providers.tsx"
'use client'

import type { ReactNode } from 'react'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'

let browserQueryClient: QueryClient | undefined

function getQueryClient() {
  // server: selalu baru; browser: dipakai ulang
  if (typeof window === 'undefined') return new QueryClient()
  browserQueryClient ??= new QueryClient()
  return browserQueryClient
}

export function Providers({ children }: { children: ReactNode }) {
  return (
    <QueryClientProvider client={getQueryClient()}>
      {children}
    </QueryClientProvider>
  )
}

###  code snippet 3
*TanStack Query: useQuery*

tsx filename="app/product-autocomplete-query.tsx"
'use client'

import { useQuery } from '@tanstack/react-query'

async function searchProducts(query: string) {
  const res = await fetch(`/api/products?query=${encodeURIComponent(query)}`)
  if (!res.ok) throw new Error('Failed to fetch products')
  return res.json() as Promise<{ id: string; name: string }[]>
}

export function ProductAutocomplete({ query }: { query: string }) {
  const { data = [], error, isPending } = useQuery({
    queryKey: ['product-search', query],
    queryFn: () => searchProducts(query),
    enabled: query.length > 0,
  })

  if (!query) return null
  if (error) return <p>Gagal memuat produk.</p>
  if (isPending) return <p>Memuat produk...</p>

  return (
    <ul>
      {data.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  )
}
###  code snippet 4
*TanStack Query: useQuery*

tsx filename="app/product-autocomplete-query.tsx"
'use client'

import { useQuery } from '@tanstack/react-query'

async function searchProducts(query: string) {
  const res = await fetch(`/api/products?query=${encodeURIComponent(query)}`)
  if (!res.ok) throw new Error('Failed to fetch products')
  return res.json() as Promise<{ id: string; name: string }[]>
}

export function ProductAutocomplete({ query }: { query: string }) {
  const { data = [], error, isPending } = useQuery({
    queryKey: ['product-search', query],
    queryFn: () => searchProducts(query),
    enabled: query.length > 0,
  })

  if (!query) return null
  if (error) return <p>Gagal memuat produk.</p>
  if (isPending) return <p>Memuat produk...</p>

  return (
    <ul>
      {data.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  )
}

###  code snippet 5
*Server Action setelah mutasi*

ts filename="app/activity/actions.ts"
'use server'

import { updateTag } from 'next/cache'
import { getCurrentUserId, markActivityRead } from './data'

export async function markActivityReadAction() {
  const userId = await getCurrentUserId()
  await markActivityRead(userId)
  updateTag(`activity:${userId}`)
}

## Security and Privacy

- Di server, buat QueryClient baru per render agar data antar-request terisolasi.
- Ambil identitas pengguna di server (getCurrentUserId()), jangan dari klien.

## Technical Summary
- Tiga lapis cache: cache server Next.js, cache klien Next.js (RSC payload), cache pustaka. Masa segarnya boleh berbeda, tetapi identitas dan invalidasinya harus selaras.
- Kunci fallback/hydration harus sama persis dengan kunci di klien.
- updateTag (langsung segar), revalidateTag(tag, 'max') (boleh data lama), revalidateTag(tag, { expire: 0 }) (webhook).
- Update optimistik harus di-rollback bila gagal.
- Dengan Cache Components, dehydrate() membaca waktu saat ini sehingga perlu helper hydration yang bisa di-prerender (lihat sumber).


## Specifications
- SWR menganggap data fallback usang dan me-revalidasi setelah hydration.
- TanStack Query memakai staleTime (contoh: 30 detik).


## Compability

| Kebutuhan | Versi |
| --- | --- |
| Fallback SWR dari Server Component | SWR 2.3.0 + React 19 |
| Dehydrate query yang masih pending | TanStack Query 5.40.0+ |

## Reference

- Vercel. (n.d.). Client-side data fetching. Next.js. Diakses 27 Desember 2026, dari https://nextjs.org/docs/app/guides/client-side-data-fetching
- Vercel. (n.d.). How to fetch client-side data with SWR. Next.js. Diakses 27 Desember 2026, dari https://nextjs.org/docs/app/guides/client-side-data-fetching/swr
- Vercel. (n.d.). How to fetch client-side data with TanStack Query. Next.js. Diakses 27 Desember 2026, dari https://nextjs.org/docs/app/guides/client-side-data-fetching/tanstack-query
