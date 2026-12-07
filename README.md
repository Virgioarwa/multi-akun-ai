# Multi Akun AI

Aplikasi desktop (Windows / macOS / Android / iOS) untuk mengelola banyak akun AI dalam satu tempat, dengan login terisolasi per akun dan ganti akun yang cepat.

Fork dari [**ldjx7/multi-agent-account-manager**](https://github.com/ldjx7/multi-agent-account-manager) (nama asli: 叠号), yang dilisensikan **Apache License 2.0**. Seluruh kode asli tetap berlisensi Apache 2.0 — lihat file `LICENSE`.

## Bedanya dengan repo asli

Repo asli berisi 5 layanan: Muse, Hark, Cue, 小豆 (Doubao), dan ChatGPT Dot. Fork ini **hanya berisi 6 provider**:

| Provider | Alamat login | Cara kerja di app |
| --- | --- | --- |
| **Muse** (Meta) | https://muse.ai/ | Protokol native + WebView (seperti aslinya) |
| **Claude** | https://claude.ai/ | WebView terisolasi per akun |
| **Gemini** | https://gemini.google.com/ | WebView terisolasi per akun |
| **ChatGPT** | https://chatgpt.com/ | WebView terisolasi per akun |
| **Grok** | https://grok.com/ | WebView terisolasi per akun |
| **DeepSeek** | https://chat.deepseek.com/ | WebView terisolasi per akun |

Hark, Cue, 小豆, dan ChatGPT Dot **disembunyikan dari daftar provider** (`enabled: false` di `src-tauri/src/providers.rs`). Kode protokol aslinya tidak dihapus, jadi build tidak rusak — hanya tidak tampil di UI.

## Cara pakai

1. Instal aplikasi, buka, lalu klik **+ Tambah Akun** dan pilih provider (Muse / Claude / Gemini / GPT / Grok / DeepSeek).
2. Login di dalam aplikasi seperti login di browser biasa. Setiap akun memakai penyimpanan WebView sendiri, jadi akun-akun tidak saling tercampur dan tidak saling mengeluarkan (logout).
3. Ganti akun lewat daftar di kiri, atau pakai tombol **pindah cepat** untuk ke akun yang kuotanya masih paling banyak.
4. Akun yang sama provider-nya bisa ditambah lebih dari satu (misalnya 2 akun ChatGPT, 3 akun Claude).

Kenapa harus versi desktop? Situs ChatGPT, Gemini, Claude, dan kawan-kawan memblokir dibuka di dalam iframe halaman web (X-Frame-Options / CSP), jadi versi web tidak bisa login di dalam app. Versi desktop ini memakai WebView asli (WebView2 di Windows), jadi login di dalam app bisa jalan.

## Yang belum ada di fork ini

- **Kuota otomatis** hanya jalan untuk Muse (protokol native). Untuk Claude, Gemini, GPT, Grok, dan DeepSeek, sisa kuota belum tersinkron otomatis — catat manual lewat alias/catatan akun bila perlu.
- **Group chat native** untuk 5 provider baru belum ada; mereka ikut group chat lewat WebView, bukan lewat protokol native seperti Muse.
- **UI masih berbahasa Mandarin / Inggris** seperti aslinya. Terjemahan penuh ke Bahasa Indonesia belum dikerjakan.
- Login tiap provider **belum diuji satu per satu dari perangkat nyata** — baru dipastikan dari kode (entry URL + allowed hosts + isolasi sesi WebView).

## Build

Butuh Node.js 22 dan Rust stable.

```bash
npm ci
npm run tauri -- build --target x86_64-pc-windows-msvc --bundles nsis --config src-tauri/tauri.desktop.conf.json
```

### Build lewat GitHub Actions (Windows)

Repo ini memakai workflow asli (`.github/workflows/release.yml`):

- **Cara 1 — tag:** push tag `v0.6.0-id` (atau `v*` apa pun) untuk build semua platform + Release.
- **Cara 2 — manual:** jalankan workflow `Build installers` lewat tombol *Run workflow*, pilih `android_variant: debug`, `publish_release: false`. File `.exe` Windows ada di artifacts run tersebut (`windows-x64-nsis`).

Catatan: build Release penuh (tag) butuh secret keystore Android (`ANDROID_KEYSTORE_BASE64` dkk.) yang tidak ada di fork ini, jadi untuk `.exe` Windows saja pakai **Cara 2**.

## Teknologi

Tauri 2 + Rust + TypeScript + Vite. Lisensi: Apache License 2.0 (lihat `LICENSE`). Kredit penuh untuk pembuat asli: [ldjx7](https://github.com/ldjx7).
