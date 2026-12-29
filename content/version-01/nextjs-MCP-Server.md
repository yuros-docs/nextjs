---
date : "2026-12-29T01:27:00+07:00"
title: "Next.js MCP Server"
group: "nextjs"
sorts: 10
terms: "framework"
owner: "Artanti Widiastuti"
description: "Panduan menyambungkan coding agent ke aplikasi Next.js yang sedang jalan melalui MCP"
---

## General

**Model Context Protocol (MCP)** merupakan standar terbuka yang memungkinkan agen AI maupun asisten coding berinteraksi langsung dengan aplikasi lewat satu antarmuka yang seragam.

Mulai Next.js 16, server development sudah menyediakan endpoint MCP di `/_next/mcp`. Dari sini, agen bisa memantau error, daftar rute, log, sampai masalah kompilasi pada aplikasi yang lagi berjalan. Supaya agen bisa terhubung, cukup pasang paket `next-devtools-mcp`.

## Attribute

| Atribut | Kegunaan |
| --- | --- |
| `nextjs_index` | Mendeteksi dev server yang aktif beserta daftar tool di dalamnya. |
| `nextjs_call` | Menjalankan tool pada dev server tertentu. |
| `nextjs_docs` | Menampilkan dokumentasi yang cocok dengan versi Next.js terpasang. |
| `browser_eval` | Mengarahkan agen memakai `agent-browser` untuk memeriksa halaman. |
| `get_errors` | Mengecek error yang sedang muncul (halaman harus terbuka di browser). |
| `get_routes` | Menampilkan daftar rute yang tersedia. |
| `get_logs` | Menunjukkan lokasi berkas log development. |
| `compile_route` | Mengompilasi satu rute guna mengecek masalah (khusus Turbopack). |
| `get_compilation_issues` | Memeriksa kendala kompilasi di seluruh rute (khusus Turbopack). |

## Example

### code snipet 1

Pengaturan `.mcp.json` di root folder proyek.

```json
{
  "mcpServers": {
    "next-devtools": {
      "command": "npx",
      "args": ["-y", "next-devtools-mcp@latest"]
    }
  }
}
```

### code snipet 2

Opsi lain: instalasi lewat `add-mcp`.

```bash
npx add-mcp next-devtools-mcp@latest
```

### code snipet 3

Argumen `nextjs_call` untuk menampilkan daftar rute (sesuaikan `port` dengan dev server yang dipakai).

```json
{ "port": "3000", "toolName": "get_routes" }
```

### code snipet 4

Memanggil endpoint secara langsung guna mengecek satu rute.

```bash
curl http://localhost:3000/_next/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compile_route","arguments":{"path":"/about"}}}'
```

### code snipet 5

Menonaktifkan endpoint MCP melalui `next.config`.

```js
export default {
  experimental: { mcpServer: false },
}
```

## Security and Privacy

- Agen yang tersambung punya akses membaca error, log, hingga struktur proyek. Pastikan hanya memakai agen yang memang dipercaya.
- File log berpotensi menyimpan info sensitif, jadi hindari mencetak token atau data pribadi.
- Jangan biarkan port dev server terbuka ke jaringan publik.
- Tag `@latest` bakal selalu menarik versi terbaru; untuk kerja tim, ada baiknya versi paket dikunci.

## Technical Summary

- Secara bawaan, endpoint ini langsung aktif.
- `next-devtools-mcp` mampu menangani beberapa instance Next.js sekaligus di port yang berbeda.
- Fungsi `get_page_metadata` dan `get_errors` menarik data dari sesi browser yang sedang aktif.
- Kalau gagal terhubung: cek apakah sudah pakai Next.js 16 ke atas, isi `.mcp.json` valid, endpoint tidak dimatikan, dan dev server sudah di-restart.

## Spesifications

| Item | Detail |
| --- | --- |
| Protokol | Model Context Protocol |
| Endpoint | `/_next/mcp` (server development) |
| Paket | `next-devtools-mcp` |
| Diuji dengan | Next.js 16.5.3 dan `next-devtools-mcp` 0.4.2 |

## Compability

| Teknologi | Dukungan |
| --- | --- |
| Next.js 16 ke atas | Didukung |
| Next.js 15 ke bawah | Harus upgrade |
| Turbopack | Wajib bagi `compile_route` dan `get_compilation_issues` |
| Package manager | npm, pnpm, yarn, bun |

## Reference

- Vercel. (2026). *Connecting coding agents to the Next.js MCP server*.Retrieved December 29,2026,from https://nextjs.org/docs/app/guides/mcp
