---
date: 2026-12-29T09:00:00+07:00
title: "PWAs"
group: "nextjs"
sorts: 6
terms: "programing"
owner: Ahlaa Umniyyati
description: "Penjelasan mengenai cara membangun, memasang, dan mengamankan Progressive Web Application (PWA) dengan Next.js."
---

## General

Progressive Web Application (PWA) menggabungkan jangkauan aplikasi web dengan fitur dan pengalaman pengguna seperti aplikasi seluler. Dengan Next.js, PWA dapat dibuat untuk berbagai platform menggunakan satu basis kode tanpa persetujuan toko aplikasi.
PWA memungkinkan pengembang meluncurkan pembaruan secara instan, memasang aplikasi di layar beranda, dan mengirim notifikasi push.
## Attribute

Karakteristik dan komponen utama PWA pada Next.js meliputi:

1. **Web App Manifest:** Berisi nama, ikon, dan cara aplikasi ditampilkan di perangkat. Dibuat melalui `app/manifest.ts atau app/manifest.json.`
2. **Web Push Notification:** Mengirim notifikasi meskipun pengguna tidak sedang aktif menggunakan aplikasi.
3. **Server Actions:** Menangani pendaftaran langganan, penghapusan langganan, dan pengiriman notifikasi.
4. **Kunci VAPID:** Pasangan kunci publik dan privat yang diperlukan Web Push API.
5. **Service Worker:** Menerima peristiwa push, menampilkan notifikasi, dan menangani klik notifikasi.
6. **Instalasi ke Layar Beranda:** Memerlukan manifest yang valid dan situs yang disajikan melalui HTTPS.
7. **Header Keamanan:** Dikonfigurasi melalui` next.config.js.`
## Example

### Code Snippet 1 – Manifest pada Aplikasi Perpustakaan Kampus

Mahasiswa dapat memasang aplikasi perpustakaan di layar beranda agar mudah dibuka saat ingin memeriksa pinjaman. File: `app/manifest.ts.`
```tsx
'use client'

import { useState, useEffect } from 'react'
import { subscribeUser, unsubscribeUser, sendNotification } from './actions'

function urlBase64ToUint8Array(base64String: string) {
  const padding = '='.repeat((4 - (base64String.length % 4)) % 4)
  const base64 = (base64String + padding).replace(/-/g, '+').replace(/_/g, '/')

  const rawData = window.atob(base64)
  const outputArray = new Uint8Array(rawData.length)

  for (let i = 0; i < rawData.length; ++i) {
    outputArray[i] = rawData.charCodeAt(i)
  }
  return outputArray
}

function PushNotificationManager() {
  const [isSupported, setIsSupported] = useState(false)
  const [subscription, setSubscription] = useState<PushSubscription | null>(
    null
  )
  const [message, setMessage] = useState('')

  useEffect(() => {
    if ('serviceWorker' in navigator && 'PushManager' in window) {
      setIsSupported(true)
      registerServiceWorker()
    }
  }, [])

  async function registerServiceWorker() {
    const registration = await navigator.serviceWorker.register(
      new URL('../lib/service-worker.js', import.meta.url),
      {
        scope: '/',
        updateViaCache: 'none',
      }
    )
    const sub = await registration.pushManager.getSubscription()
    setSubscription(sub)
  }

  async function subscribeToPush() {
    const registration = await navigator.serviceWorker.ready
    const sub = await registration.pushManager.subscribe({
      userVisibleOnly: true,
      applicationServerKey: urlBase64ToUint8Array(
        process.env.NEXT_PUBLIC_VAPID_PUBLIC_KEY!
      ),
    })
    setSubscription(sub)
    const serializedSub = JSON.parse(JSON.stringify(sub))
    await subscribeUser(serializedSub)
  }

  async function unsubscribeFromPush() {
    await subscription?.unsubscribe()
    setSubscription(null)
    await unsubscribeUser()
  }

  async function sendTestNotification() {
    if (subscription) {
      await sendNotification(message)
      setMessage('')
    }
  }

  if (!isSupported) {
    return <p>Push notifications are not supported in this browser.</p>
  }

  return (
    <div>
      <h3>Push Notifications</h3>
      {subscription ? (
        <>
          <p>You are subscribed to push notifications.</p>
          <button onClick={unsubscribeFromPush}>Unsubscribe</button>
          <input
            type="text"
            placeholder="Enter notification message"
            value={message}
            onChange={(e) => setMessage(e.target.value)}
          />
          <button onClick={sendTestNotification}>Send Test</button>
        </>
      ) : (
        <>
          <p>You are not subscribed to push notifications.</p>
          <button onClick={subscribeToPush}>Subscribe</button>
        </>
      )}
    </div>
  )
}
```
### Code Snippet 2 – Berlangganan Informasi Jadwal Kuliah

Mahasiswa menekan Subscribe untuk menerima informasi perubahan ruang atau jam kuliah. File: `app/page.tsx (bagian pertama).`
```tsx
'use client'

import { useState, useEffect } from 'react'
import { subscribeUser, unsubscribeUser, sendNotification } from './actions'

function urlBase64ToUint8Array(base64String: string) {
  const padding = '='.repeat((4 - (base64String.length % 4)) % 4)
  const base64 = (base64String + padding).replace(/-/g, '+').replace(/_/g, '/')

  const rawData = window.atob(base64)
  const outputArray = new Uint8Array(rawData.length)

  for (let i = 0; i < rawData.length; ++i) {
    outputArray[i] = rawData.charCodeAt(i)
  }
  return outputArray
}

function PushNotificationManager() {
  const [isSupported, setIsSupported] = useState(false)
  const [subscription, setSubscription] = useState<PushSubscription | null>(
    null
  )
  const [message, setMessage] = useState('')

  useEffect(() => {
    if ('serviceWorker' in navigator && 'PushManager' in window) {
      setIsSupported(true)
      registerServiceWorker()
    }
  }, [])

  async function registerServiceWorker() {
    const registration = await navigator.serviceWorker.register(
      new URL('../lib/service-worker.js', import.meta.url),
      {
        scope: '/',
        updateViaCache: 'none',
      }
    )
    const sub = await registration.pushManager.getSubscription()
    setSubscription(sub)
  }

  async function subscribeToPush() {
    const registration = await navigator.serviceWorker.ready
    const sub = await registration.pushManager.subscribe({
      userVisibleOnly: true,
      applicationServerKey: urlBase64ToUint8Array(
        process.env.NEXT_PUBLIC_VAPID_PUBLIC_KEY!
      ),
    })
    setSubscription(sub)
    const serializedSub = JSON.parse(JSON.stringify(sub))
    await subscribeUser(serializedSub)
  }

  async function unsubscribeFromPush() {
    await subscription?.unsubscribe()
    setSubscription(null)
    await unsubscribeUser()
  }

  async function sendTestNotification() {
    if (subscription) {
      await sendNotification(message)
      setMessage('')
    }
  }

  if (!isSupported) {
    return <p>Push notifications are not supported in this browser.</p>
  }

  return (
    <div>
      <h3>Push Notifications</h3>
      {subscription ? (
        <>
          <p>You are subscribed to push notifications.</p>
          <button onClick={unsubscribeFromPush}>Unsubscribe</button>
          <input
            type="text"
            placeholder="Enter notification message"
            value={message}
            onChange={(e) => setMessage(e.target.value)}
          />
          <button onClick={sendTestNotification}>Send Test</button>
        </>
      ) : (
        <>
          <p>You are not subscribed to push notifications.</p>
          <button onClick={subscribeToPush}>Subscribe</button>
        </>
      )}
    </div>
  )
}
```
### Code Snippet 3 – Petunjuk Pemasangan pada Aplikasi Kantin

Pembeli yang memakai iPhone diberi petunjuk memasang aplikasi kantin agar dapat menerima kabar pesanan. File:` app/page.tsx (lanjutan).`
```tsx
function InstallPrompt() {
  const [isIOS, setIsIOS] = useState(false)
  const [isStandalone, setIsStandalone] = useState(false)

  useEffect(() => {
    setIsIOS(
      /iPad|iPhone|iPod/.test(navigator.userAgent) && !(window as any).MSStream
    )

    setIsStandalone(window.matchMedia('(display-mode: standalone)').matches)
  }, [])

  if (isStandalone) {
    return null // Don't show install button if already installed
  }

  return (
    <div>
      <h3>Install App</h3>
      <button>Add to Home Screen</button>
      {isIOS && (
        <p>
          To install this app on your iOS device, tap the share button
          <span role="img" aria-label="share icon">
            {' '}
            ⎋{' '}
          </span>
          and then "Add to Home Screen"
          <span role="img" aria-label="plus icon">
            {' '}
            ➕{' '}
          </span>
          .
        </p>
      )}
    </div>
  )
}

export default function Page() {
  return (
    <div>
      <PushNotificationManager />
      <InstallPrompt />
    </div>
  )
}
```
### Code Snippet 4 – Panggilan Antrean Klinik

Petugas mengirim pesan bahwa giliran pasien sudah dekat, misalnya "Antrean Anda tinggal 2 orang lagi". File: `app/actions.ts.`
```ts
'use server'

import webpush from 'web-push'

webpush.setVapidDetails(
  '<mailto:your-email@example.com>',
  process.env.NEXT_PUBLIC_VAPID_PUBLIC_KEY!,
  process.env.VAPID_PRIVATE_KEY!
)

let subscription: PushSubscription | null = null

export async function subscribeUser(sub: PushSubscription) {
  subscription = sub
  // In a production environment, you would want to store the subscription in a database
  // For example: await db.subscriptions.create({ data: sub })
  return { success: true }
}

export async function unsubscribeUser() {
  subscription = null
  // In a production environment, you would want to remove the subscription from the database
  // For example: await db.subscriptions.delete({ where: { ... } })
  return { success: true }
}

export async function sendNotification(message: string) {
  if (!subscription) {
    throw new Error('No subscription available')
  }

  try {
    await webpush.sendNotification(
      subscription,
      JSON.stringify({
        title: 'Test Notification',
        body: message,
        icon: '/icon.png',
      })
    )
    return { success: true }
  } catch (error) {
    console.error('Error sending push notification:', error)
    return { success: false, error: 'Failed to send notification' }
  }
}
```
### Code Snippet 5 – Pengingat Acara Seminar

Peserta menerima pengingat menjelang acara, misalnya "Seminar dimulai 30 menit lagi". File: `lib/service-worker.js.`
```js
self.addEventListener('push', function (event) {
  if (event.data) {
    const data = event.data.json()
    const options = {
      body: data.body,
      icon: data.icon || '/icon.png',
      badge: '/badge.png',
      vibrate: [100, 50, 100],
      data: {
        dateOfArrival: Date.now(),
        primaryKey: '2',
      },
    }
    event.waitUntil(self.registration.showNotification(data.title, options))
  }
})

self.addEventListener('notificationclick', function (event) {
  console.log('Notification click received.')
  event.notification.close()
  event.waitUntil(clients.openWindow('<https://your-website.com>'))
})
```
## Security and Privacy

1. **HTTPS:** PWA harus disajikan melalui HTTPS.
2. **Kunci VAPID:** Kunci privat disimpan di file .env dan tidak dibagikan.
3. **Keamanan Service Worker:** Validasi sumber pesan push dan terapkan penanganan kesalahan.
4. **Penyimpanan Langganan:** Pada lingkungan produksi, simpan langganan di basis data.
5. **Header Keamanan:** Konfigurasikan melalui` next.config.js` seperti berikut.
```js
module.exports = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'X-Frame-Options',
            value: 'DENY',
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin',
          },
        ],
      },
      {
        source: '/sw.js',
        headers: [
          {
            key: 'Content-Type',
            value: 'application/javascript; charset=utf-8',
          },
          {
            key: 'Cache-Control',
            value: 'no-cache, no-store, must-revalidate',
          },
          {
            key: 'Content-Security-Policy',
            value: "default-src 'self'; script-src 'self'",
          },
        ],
      },
    ]
  },
}
```
## Technical Summary

1. Buat manifest aplikasi web.
2. Buat komponen untuk berlangganan notifikasi dan petunjuk pemasangan.
3. Buat Server Actions untuk mengelola langganan dan mengirim notifikasi.
4, Instal `web-push` dengan `pnpm add -g web-push`, lalu jalankan `web-push generate-vapid-keys.`
5. Simpan hasilnya di `.env` sebagai `NEXT_PUBLIC_VAPID_PUBLIC_KEY dan VAPID_PRIVATE_KEY.`
6. Buat service worker.
7. Uji secara lokal dengan `next dev --experimental-https` dan izinkan notifikasi di browser.
## Spesifications

| Komponen | Spesifikasi atau Fungsi |
|---|---|
| Framework | Next.js (App Router) |
| Manifest | `app/manifest.ts` atau `app/manifest.json` |
| Halaman utama | `app/page.tsx` |
| Server Actions | `app/actions.ts` |
| Service worker | `lib/service-worker.js` |
| Library notifikasi | `web-push` |
| Autentikasi push | Kunci VAPID |
| Ikon | 192x192 dan 512x512 piksel di folder `public/` |
| Konfigurasi keamanan | `next.config.js` |
| Dukungan offline | Hook eksperimental `useOffline` atau Serwist |
## Compability

| Konteks atau teknologi    | Keterangan kompatibilitas  |
|---|---|
| iOS 16.4+                 | Web Push untuk aplikasi yang dipasang di layar utama.  |
| Safari 16 pada macOS 13+  | Mendukung Web Push.  |
| Browser berbasis Chromium | Mendukung Web Push.  |
| Firefox                   | Mendukung Web Push.  |
| `beforeinstallprompt`     | Tidak didukung Safari iOS, sehingga tidak direk  |
| Ekspor statis             | Server Actions perlu diganti API eksternal dan header dipindahkan ke proxy. |
## Reference

Vercel. (n.d.). Progressive Web Apps (PWA). 
Next.js Documentation. https://nextjs.org/docs/app/guides/progressive-web-apps
