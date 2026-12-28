---
date: 2026-12-28T09:00:00+07:00
title: Debugging
group: Next.js
sorts: 37
terms: programming
owner: Rafli Fajri Susanto - 1251170116
description: Dokumentasi mengenai debugging pada Next.js yang membahas konfigurasi debugger, penggunaan VS Code dan JetBrains WebStorm, debugging kode sisi klien dan server melalui Browser DevTools, React Developer Tools, serta pemeriksaan kesalahan server.
---

## **General**

### **Pengertian Debugging**

Dokumentasi ini menjelaskan cara melakukan debugging pada kode frontend dan backend Next.js dengan dukungan *source maps* secara menyeluruh. Proses debugging dapat dilakukan menggunakan VS Code Debugger, Chrome DevTools, maupun Firefox DevTools.

Debugger apa pun yang mendukung koneksi ke Node.js juga dapat digunakan untuk melakukan debugging pada aplikasi Next.js. Informasi lebih lanjut mengenai hal tersebut dapat ditemukan dalam panduan debugging Node.js.

### **1. Debugging dengan VS Code**

Untuk melakukan debugging menggunakan VS Code, buat file bernama `.vscode/launch.json` pada direktori utama proyek. File tersebut digunakan untuk menyimpan konfigurasi debugging yang akan dijalankan.

**Contoh konfigurasi&#x20;**`launch.json`**:**

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Next.js: debug server-side",
      "type": "node-terminal",
      "request": "launch",
      "command": "npm run dev -- --inspect"
    },
    {
      "name": "Next.js: debug client-side",
      "type": "chrome",
      "request": "launch",
      "url": "http://localhost:3000"
    },
    {
      "name": "Next.js: debug client-side (Firefox)",
      "type": "firefox",
      "request": "launch",
      "url": "http://localhost:3000",
      "reAttach": true,
      "pathMappings": [
        {
          "url": "webpack://_N_E",
          "path": "${workspaceFolder}"
        }
      ]
    },
    {
      "name": "Next.js: debug full stack",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/node_modules/next/dist/bin/next",
      "runtimeArgs": ["--inspect"],
      "skipFiles": ["<node_internals>/**"],
      "serverReadyAction": {
        "action": "debugWithEdge",
        "killOnServerStop": true,
        "pattern": "- Local:.+(https?://.+)",
        "uriFormat": "%s",
        "webRoot": "${workspaceFolder}"
      }
    }
  ]
}
```

**Catatan:**

- Untuk menggunakan debugging Firefox melalui VS Code, ekstensi Firefox Debugger harus dipasang terlebih dahulu.
- Perintah `npm run dev` dapat diganti dengan `yarn dev` jika menggunakan Yarn atau `pnpm dev` jika menggunakan pnpm.
- Pada konfigurasi `Next.js: debug full stack`, properti `serverReadyAction.action` menentukan browser yang akan dibuka ketika server sudah siap. Nilai `debugWithEdge` digunakan untuk menjalankan Microsoft Edge. Jika menggunakan Chrome, ubah nilainya menjadi `debugWithChrome`.
- Jika aplikasi dijalankan menggunakan nomor port yang berbeda, ganti angka `3000` pada alamat `http://localhost:3000` dengan nomor port yang digunakan.
- Jika Next.js dijalankan dari direktori selain direktori utama, misalnya ketika menggunakan Turborepo, tambahkan properti `cwd` pada konfigurasi debugging server-side dan full stack. Contohnya, `"cwd": "${workspaceFolder}/apps/web"`.

Setelah konfigurasi selesai dibuat, buka panel Debug melalui menu VS Code dengan menekan `Ctrl+Shift+D` pada Windows/Linux atau `⇧+⌘+D` pada macOS. Pilih konfigurasi yang ingin digunakan, kemudian tekan `F5` atau pilih **Debug: Start Debugging** melalui Command Palette untuk memulai proses debugging.

### **2. Menggunakan Debugger pada JetBrains WebStorm**

Untuk menggunakan debugger pada JetBrains WebStorm, klik menu tarik-turun yang menampilkan konfigurasi runtime, kemudian pilih **Edit Configurations...**.

Buat konfigurasi debugging baru dengan memilih **JavaScript Debug**, lalu masukkan `http://localhost:3000` sebagai URL.

Pengaturan tersebut dapat disesuaikan sesuai kebutuhan, misalnya menentukan browser yang digunakan untuk debugging atau menyimpan konfigurasi sebagai file proyek. Setelah selesai, klik **OK**.

Jalankan konfigurasi debugging yang telah dibuat. Browser yang dipilih akan terbuka secara otomatis.

Pada tahap ini, terdapat dua aplikasi yang berjalan dalam mode debugging, yaitu aplikasi Node.js milik Next.js dan aplikasi klien atau browser.

### **3. Debugging dengan Browser DevTools**

#### **Kode Sisi Klien (Client-side Code)**

Untuk melakukan debugging pada kode sisi klien, jalankan development server seperti biasa menggunakan salah satu perintah berikut:

```bash
next dev
```

```bash
npm run dev
```

```bash
yarn dev
```

Setelah server berjalan, buka alamat `http://localhost:3000` atau alamat lain yang digunakan aplikasi melalui browser pilihan.

**Menggunakan Chrome:**

- Buka Developer Tools Chrome dengan menekan `Ctrl+Shift+J` pada Windows/Linux atau `⌥+⌘+I` pada macOS.
- Pilih tab **Sources**.

**Menggunakan Firefox:**

- Buka Developer Tools Firefox dengan menekan `Ctrl+Shift+I` pada Windows/Linux atau `⌥+⌘+I` pada macOS.
- Pilih tab **Debugger**.

Pada kedua browser tersebut, ketika kode sisi klien mencapai pernyataan `debugger`, proses eksekusi kode akan berhenti sementara dan file yang berkaitan akan ditampilkan pada area debugging.

Selain itu, file juga dapat dicari secara langsung untuk menentukan breakpoint secara manual.

- **Chrome:** Tekan `Ctrl+P` pada Windows/Linux atau `⌘+P` pada macOS.
- **Firefox:** Tekan `Ctrl+P` pada Windows/Linux atau `⌘+P` pada macOS, atau gunakan struktur folder pada panel sebelah kiri.

Ketika melakukan pencarian file, perlu diperhatikan bahwa jalur file sumber akan diawali dengan `webpack://_N_E/./`.

#### **React Developer Tools**

Untuk melakukan debugging secara khusus pada React, pasang ekstensi browser React Developer Tools. Alat ini menyediakan beberapa fungsi, yaitu:

- Memeriksa komponen React.
- Mengubah props dan state.
- Mengidentifikasi permasalahan performa.

#### **Kode Sisi Server (Server-side Code)**

Untuk melakukan debugging terhadap kode sisi server Next.js menggunakan Browser DevTools, tambahkan flag `--inspect` ketika menjalankan server.

Contoh perintah menggunakan pnpm:

```bash
pnpm dev --inspect
```

Nilai `--inspect` akan diteruskan ke proses Node.js yang menjalankan aplikasi. Informasi lebih lanjut mengenai penggunaan flag tersebut dapat ditemukan dalam dokumentasi Node.js.

**Catatan:**

Gunakan `--inspect=0.0.0.0` apabila ingin memberikan akses debugging dari jarak jauh di luar localhost, misalnya ketika aplikasi dijalankan di dalam Docker Container.

Ketika server Next.js dijalankan menggunakan flag `--inspect`, tampilan terminal akan terlihat seperti berikut:

```bash
Debugger listening on ws://127.0.0.1:9229/0cf90313-350d-4466-a748-cd60f4e47c95
For help, see: https://nodejs.org/learn/getting-started/debugging
ready - started server on 0.0.0.0:3000, url: http://localhost:3000
```

**Menggunakan Chrome:**

1. Buka tab baru dan kunjungi `chrome://inspect`.
2. Cari aplikasi Next.js pada bagian **Remote Target**.
3. Klik **Inspect** untuk membuka jendela DevTools secara terpisah.
4. Pilih tab **Sources**.

**Menggunakan Firefox:**

1. Buka tab baru dan kunjungi `about:debugging`.
2. Klik **This Firefox** pada sidebar sebelah kiri.
3. Pada bagian **Remote Targets**, cari aplikasi Next.js.
4. Klik **Inspect** untuk membuka debugger.
5. Pilih tab **Debugger**.

Proses debugging kode sisi server memiliki cara kerja yang serupa dengan debugging kode sisi klien. Ketika mencari file menggunakan `Ctrl+P` atau `⌘+P`, jalur file sumber akan diawali dengan `webpack://{application-name}/./`. Bagian `{application-name}` akan digantikan dengan nama aplikasi sesuai dengan yang tercantum dalam file `package.json`.

Untuk menggunakan `--inspect-brk` atau `--inspect-wait`, pengembang perlu menentukan `NODE_OPTIONS` sebagai gantinya.

Contohnya:

```bash
NODE_OPTIONS=--inspect-brk next dev
```

### **4. Memeriksa Kesalahan Server dengan Browser DevTools**

Ketika menemukan kesalahan pada aplikasi, memeriksa kode sumber dapat membantu menemukan penyebab utama dari kesalahan tersebut.

Next.js akan menampilkan ikon Node.js di bawah indikator versi Next.js pada tampilan error overlay. Dengan mengeklik ikon tersebut, URL DevTools akan disalin ke clipboard.

Selanjutnya, URL tersebut dapat dibuka melalui tab browser baru untuk memeriksa proses server Next.js.

### **5. Debugging pada Windows**

Pastikan Windows Defender dinonaktifkan pada perangkat yang digunakan.

Layanan eksternal ini akan memeriksa setiap file yang dibaca. Kondisi tersebut dilaporkan dapat meningkatkan waktu proses Fast Refresh secara signifikan ketika menjalankan `next dev`.

Permasalahan ini merupakan kendala yang telah diketahui dan tidak berkaitan langsung dengan Next.js, tetapi tetap dapat memengaruhi proses pengembangan aplikasi.

### **6. Informasi Lebih Lanjut (More Information)**

Untuk mempelajari lebih lanjut mengenai penggunaan JavaScript Debugger, dokumentasi Next.js merekomendasikan beberapa referensi berikut:

- Node.js Debugging in VS Code: Breakpoints.
- Chrome DevTools: Debug JavaScript.
- Firefox DevTools: Debugger.

## **Attribute**

- `launch.json`: File konfigurasi yang digunakan untuk mengatur proses debugging pada VS Code.
- `version`: Menentukan versi format konfigurasi debugging.
- `configurations`: Berisi daftar konfigurasi debugging yang dapat dipilih.
- `name`: Menentukan nama konfigurasi debugging.
- `type`: Menentukan jenis debugger yang digunakan, seperti `node-terminal`, `chrome`, `firefox`, dan `node`.
- `request`: Menentukan jenis permintaan debugging. Nilai `launch` digunakan untuk menjalankan aplikasi dalam sesi debugging.
- `command`: Menentukan perintah yang digunakan untuk menjalankan development server.
- `url`: Menentukan alamat aplikasi yang akan dibuka ketika proses debugging dimulai.
- `reAttach`: Mengatur proses penyambungan kembali debugger Firefox.
- `pathMappings`: Mengatur pemetaan antara lokasi sumber kode dan direktori proyek.
- `program`: Menentukan file program yang akan dijalankan oleh debugger.
- `runtimeArgs`: Berisi argumen tambahan yang diteruskan ke proses runtime, seperti `--inspect`.
- `skipFiles`: Menentukan file yang dilewati selama proses debugging.
- `serverReadyAction`: Mengatur tindakan yang dilakukan ketika server sudah siap dijalankan.
- `action`: Menentukan browser yang akan dibuka setelah server siap, seperti `debugWithEdge` atau `debugWithChrome`.
- `killOnServerStop`: Mengatur penghentian proses browser ketika server dihentikan.
- `pattern`: Menentukan pola teks yang digunakan untuk mengenali informasi bahwa server sudah berjalan.
- `uriFormat`: Menentukan format URL yang digunakan ketika membuka browser.
- `webRoot`: Menentukan direktori utama aplikasi yang digunakan untuk pemetaan sumber kode.
- `cwd`: Menentukan direktori kerja ketika aplikasi dijalankan dari lokasi selain direktori utama proyek.
- `--inspect`: Flag Node.js yang digunakan untuk mengaktifkan debugger pada proses server.
- `--inspect-brk`: Opsi debugging yang digunakan untuk menghentikan eksekusi pada awal proses.
- `--inspect-wait`: Opsi debugging yang digunakan untuk menunggu debugger terhubung sebelum proses berjalan.
- `NODE_OPTIONS`: Variabel lingkungan yang digunakan untuk meneruskan opsi ke proses Node.js.
- `debugger`: Pernyataan dalam JavaScript yang dapat menghentikan sementara proses eksekusi ketika debugger aktif.
- `Ctrl+P`**&#x20;/&#x20;**`⌘+P`: Pintasan untuk mencari file sumber ketika melakukan debugging melalui browser DevTools.
- `Ctrl+Shift+D`: Pintasan untuk membuka panel Debug pada VS Code di Windows/Linux.
- `F5`: Pintasan untuk memulai sesi debugging pada VS Code.
- `chrome://inspect`: Alamat yang digunakan untuk menemukan dan memeriksa aplikasi Node.js melalui Chrome DevTools.
- `about:debugging`: Alamat yang digunakan untuk mengakses fitur debugging pada Firefox.
- **React Developer Tools**: Ekstensi browser untuk memeriksa komponen React, mengubah props dan state, serta mengidentifikasi masalah performa.

## **Example**

### **Code Snippet 1**

**Debugging Full Stack Menggunakan VS Code**

Contoh ini menggunakan konfigurasi debugging yang tersedia dalam dokumentasi Next.js secara langsung. Konfigurasi tersebut mencakup debugging server-side, client-side melalui Chrome dan Firefox, serta debugging full stack.

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Next.js: debug server-side",
      "type": "node-terminal",
      "request": "launch",
      "command": "npm run dev -- --inspect"
    },
    {
      "name": "Next.js: debug client-side",
      "type": "chrome",
      "request": "launch",
      "url": "http://localhost:3000"
    },
    {
      "name": "Next.js: debug client-side (Firefox)",
      "type": "firefox",
      "request": "launch",
      "url": "http://localhost:3000",
      "reAttach": true,
      "pathMappings": [
        {
          "url": "webpack://_N_E",
          "path": "${workspaceFolder}"
        }
      ]
    },
    {
      "name": "Next.js: debug full stack",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/node_modules/next/dist/bin/next",
      "runtimeArgs": ["--inspect"],
      "skipFiles": ["<node_internals>/**"],
      "serverReadyAction": {
        "action": "debugWithEdge",
        "killOnServerStop": true,
        "pattern": "- Local:.+(https?://.+)",
        "uriFormat": "%s",
        "webRoot": "${workspaceFolder}"
      }
    }
  ]
}
```

### **Code Snippet 2**

**Debugging Server-side Menggunakan pnpm**

Contoh ini merupakan penyesuaian perintah pada konfigurasi server-side dengan menggunakan pnpm. Dokumentasi Next.js memperbolehkan penggunaan pnpm sebagai alternatif dari npm maupun Yarn.

```json
{
  "name": "Next.js: debug server-side",
  "type": "node-terminal",
  "request": "launch",
  "command": "pnpm dev --inspect"
}
```

Perintah tersebut menjalankan development server menggunakan pnpm sekaligus mengaktifkan debugger Node.js melalui flag `--inspect`.

### **Code Snippet 3**

**Debugging Full Stack Menggunakan Chrome**

Contoh ini menyesuaikan konfigurasi debugging full stack pada dokumentasi. Perubahan dilakukan pada nilai `action`, dari `debugWithEdge` menjadi `debugWithChrome` agar browser yang digunakan adalah Chrome.

```json
{
  "name": "Next.js: debug full stack",
  "type": "node",
  "request": "launch",
  "program": "${workspaceFolder}/node_modules/next/dist/bin/next",
  "runtimeArgs": ["--inspect"],
  "skipFiles": ["<node_internals>/**"],
  "serverReadyAction": {
    "action": "debugWithChrome",
    "killOnServerStop": true,
    "pattern": "- Local:.+(https?://.+)",
    "uriFormat": "%s",
    "webRoot": "${workspaceFolder}"
  }
}
```

Dengan pengaturan tersebut, Chrome akan dibuka secara otomatis ketika server Next.js sudah siap. Proses debugging dapat dilakukan pada aplikasi server maupun browser.

### **Code Snippet 4**

**Debugging Next.js dari Direktori Proyek Lain**

Contoh ini menyesuaikan konfigurasi debugging full stack dengan menambahkan properti `cwd`. Pengaturan tersebut digunakan ketika aplikasi Next.js dijalankan dari direktori selain direktori utama proyek, misalnya pada struktur proyek Turborepo.

```json
{
  "name": "Next.js: debug full stack",
  "type": "node",
  "request": "launch",
  "program": "${workspaceFolder}/node_modules/next/dist/bin/next",
  "runtimeArgs": ["--inspect"],
  "skipFiles": ["<node_internals>/**"],
  "cwd": "${workspaceFolder}/apps/web",
  "serverReadyAction": {
    "action": "debugWithEdge",
    "killOnServerStop": true,
    "pattern": "- Local:.+(https?://.+)",
    "uriFormat": "%s",
    "webRoot": "${workspaceFolder}"
  }
}
```

Penambahan `cwd` menentukan direktori kerja aplikasi, yaitu `apps/web` di dalam workspace. Dengan demikian, konfigurasi debugging dapat digunakan ketika aplikasi tidak berada langsung di direktori utama proyek.

### **Code Snippet 5**

**Debugging Server Next.js dari Jaringan Eksternal**

Contoh ini menyesuaikan perintah debugging server-side dengan menggunakan `--inspect=0.0.0.0`. Pengaturan tersebut digunakan ketika debugger perlu mengakses server dari luar localhost, misalnya ketika aplikasi berjalan di dalam Docker Container.

```bash
pnpm dev --inspect=0.0.0.0
```

Perintah tersebut meneruskan opsi `--inspect=0.0.0.0` ke proses Node.js sehingga akses debugging dapat dilakukan dari luar localhost.

## **Security and Privacy**

Dokumentasi Debugging tidak membahas aspek keamanan dan privasi aplikasi secara khusus. Pembahasannya berfokus pada proses pemeriksaan dan penelusuran kesalahan kode.

Namun, dokumentasi menyebutkan bahwa penggunaan `--inspect=0.0.0.0` memungkinkan akses debugging dari luar localhost, termasuk ketika aplikasi dijalankan dalam Docker Container.

## **Technical Summary**

- Next.js mendukung debugging kode frontend dan backend menggunakan source maps.
- Debugging dapat dilakukan melalui VS Code, JetBrains WebStorm, Chrome DevTools, dan Firefox DevTools.
- VS Code menggunakan file `.vscode/launch.json` untuk menyimpan konfigurasi debugging.
- Debugging client-side dilakukan melalui tab Sources pada Chrome atau tab Debugger pada Firefox.
- Debugging server-side menggunakan flag `--inspect` yang diteruskan ke proses Node.js.
- React Developer Tools digunakan untuk memeriksa komponen, props, state, dan performa React.
- Pemeriksaan kesalahan server dapat dilakukan melalui ikon Node.js pada error overlay Next.js.
- Penggunaan `NODE_OPTIONS` diperlukan ketika ingin menjalankan opsi `--inspect-brk` atau `--inspect-wait`.
- Pada Windows, Windows Defender dapat memengaruhi waktu proses Fast Refresh ketika menjalankan `next dev`.

## **Specifications**

- **Framework:** Next.js.
- **Bahasa pemrograman:** JavaScript dan TypeScript.
- **Runtime:** Node.js.
- **Format konfigurasi:** JSON melalui file `.vscode/launch.json`.
- **Debugger:** VS Code Debugger, Chrome DevTools, Firefox DevTools, dan JetBrains WebStorm.
- **Ekstensi tambahan:** Firefox Debugger dan React Developer Tools.
- **Port default aplikasi:** `3000`.
- **Port debugging Node.js:** `9229`.
- **Flag debugging:** `--inspect`, `--inspect-brk`, dan `--inspect-wait`.
- **Variabel lingkungan:** `NODE_OPTIONS`.
- **Package manager:** npm, Yarn, pnpm, dan Bun.
- **Sistem operasi:** Windows, Linux, dan macOS.

## **Compatibility**

### **Visual Studio Code**

- Mendukung debugging server-side, client-side, dan full stack.
- Debugging Firefox memerlukan ekstensi Firefox Debugger.
- Browser yang dapat digunakan dalam konfigurasi full stack meliputi Microsoft Edge dan Chrome.
- Mendukung pengaturan direktori kerja melalui properti `cwd`.

### **JetBrains WebStorm**

- Mendukung debugging melalui konfigurasi `JavaScript Debug`.
- Dapat menjalankan browser yang dipilih secara otomatis.
- Mendukung debugging aplikasi Node.js dan aplikasi klien secara bersamaan.

### **Browser DevTools**

- **Google Chrome:** Mendukung debugging melalui tab Sources dan alamat `chrome://inspect`.
- **Mozilla Firefox:** Mendukung debugging melalui tab Debugger dan alamat `about:debugging`.
- **React Developer Tools:** Digunakan untuk pemeriksaan khusus terhadap komponen React.

### **Node.js**

- Debugger yang mendukung koneksi Node.js dapat digunakan untuk melakukan debugging aplikasi Next.js.
- Flag `--inspect` digunakan untuk mengaktifkan debugging server-side.
- Opsi `--inspect-brk` dan `--inspect-wait` dapat diteruskan melalui `NODE_OPTIONS`.

### **Sistem Operasi**

- Windows, Linux, dan macOS memiliki pintasan keyboard yang berbeda dalam penggunaan debugger.
- Pada Windows, Windows Defender dapat memengaruhi performa Fast Refresh selama proses pengembangan.

## **Reference**

Vercel. (2026, August 25). *How to use debugging tools with Next.js*. Next.js Documentation. [https://nextjs.org/docs/app/guides/debugging](https://nextjs.org/docs/app/guides/debugging?utm_source=chatgpt.com).
