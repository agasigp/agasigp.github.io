---
author: Agasi Gilang Persada
date: '2026-12-14T19:40:57+07:00'
draft: false
title: 'Cara Menggunakan DeepSeek di GitHub Copilot VS Code (Panduan BYOK & Custom Endpoint)'
slug: 'cara-menggunakan-deepseek-di-github-copilot-vscode-byok-custom-endpoint'
url: '/cara-menggunakan-deepseek-di-github-copilot-vscode-byok-custom-endpoint'
cover:
  alt: Logo DeepSeek
  image: https://martech.org/wp-content/uploads/2025/01/DeepSeek-logo.png
categories:
  - development
  - web
tags:
  - web
  - vscode
  - github-copilot
  - deepseek
  - ai
---

Sejak github mengubah kebijakan untuk github copilot plans free menjadi [tagihan berbasis penggunaan (usage based billing)](https://blog.github.com/news-insights/company-news/github-copilot-is-moving-to-usage-based-billing/) & [tidak bisa memilih model mana yang mau dipakai](https://blog.github.com/changelog/2026-06-24-changes-to-model-selection-for-free-and-student-plans/), mau tidak mau saya harus mencari alternatif lain supaya tetap bisa coding dengan bantuan AI.

Selain dua alasan diatas, alasan lain nya adalah kredit bawaan github copilot gratisan gampang sekali habis. Hal ini cukup mengganggu aktifitas coding karena harus menunggu waktu reset kuota kredit harian/mingguan 😪️.

Solusinya sebenarnya ada dua : langganan [github copilot pro](https://docs.github.com/en/copilot/get-started/plans#copilot-plans-overview) ($10/bulan) atau menggunakan model lain yang lebih terjangkau. Setelah riset, googling, lihat sosial media, akhirnya memutuskan untuk menggunakan model lain.

Dari sekian banyak piihan model alternatif, pilihan saya jatuh pada **DeepSeek**. Tarif API-nya relatif terjangkau dan performanya cukup oke untuk urusan pemrograman. Untungnya, VS Code punya fitur **BYOK (_Bring Your Own Key_) / Custom Endpoint** di panel GitHub Copilot Chat. Lewat fitur ini, model DeepSeek bisa langsung dipasang di _model picker_ Copilot Chat tanpa mengubah kebiasaan kerja di editor.

---

## 1. Apa Saja yang Perlu Disiapkan?

Sebelum masuk ke pengaturan VS Code, pastikan tiga hal ini sudah beres:

1. **VS Code & Ekstensi Copilot Terbaru:** Perbarui Visual Studio Code ke versi terkini, lalu pastikan ekstensi **GitHub Copilot** dan **GitHub Copilot Chat** sudah terpasang dan aktif.
2. **API Key Aktif Beserta Saldo Kredit:** Ada dua jalur yang bisa dipilih untuk mendapatkan kredensial API:

- **Langsung lewat DeepSeek Platform:** Buat akun, _generate_ API Key di portal resmi [DeepSeek](https://platform.deepseek.com/), lalu isi saldo (_top-up_) kredit API.
- **Lewat Platform Aggregator API (seperti Sumopod):** Kalau butuh kemudahan pembayaran lokal atau ingin mengelola beberapa model AI dalam satu dasbor, bisa menggunakan layanan seperti [**Sumopod**](https://sumopod.com/) yang menyediakan endpoint yang kompatibel dengan format OpenAI/DeepSeek. Cara ini yang saya gunakan,karena top up kredit nya lebih mudah (via QRIS) dibandingkan dengan langsung dari Sumopod yang memerlukan karetu kredit/debit.

3. **Izin Organisasi (Khusus Akun Bisnis):** Jika memakai akun **GitHub Copilot Business** atau **Enterprise**, pastikan admin organisasi sudah mengizinkan fitur BYOK di pengaturan kebijakan Copilot.

---

## 2. Pasang DeepSeek via Custom Endpoint (BYOK)

Lewat BYOK, kita bisa mendaftarkan model kustom langsung ke antarmuka GitHub Copilot Chat tanpa menginstal ekstensi tambahan.

### Langkah 1 — Buka Pengaturan Model di Copilot Chat

1. Buka panel **GitHub Copilot Chat** di VS Code (`Ctrl + Alt + I` di Windows/Linux atau `Cmd + Ctrl + I` di macOS).
2. Klik menu _dropdown_ pemilih model (_model picker_) di bagian bawah kotak chat, lalu pilih **Manage Models...**.
3. Cara lain: buka Command Palette (`Ctrl + Shift + P` / `Cmd + Shift + P`), ketik **`Chat: Manage Language Models`**, lalu tekan `Enter`.
   ![The San Juan Mountains are beautiful](https://code.visualstudio.com/assets/blogs/2026/06/18/model-provider-quick-pick-v2.webp)

### Langkah 2 — Masukkan Endpoint & API Key

1. Di menu pengelolaan model, pilih penyedia **OpenAI Compatible** atau **Custom Endpoint** (label menunya bisa sedikit berbeda tergantung versi VS Code yang dipakai).
2. Masukkan nama grup untuk model. Label grup ini akan ditampilkan di model selector dan pengelolaan model. Anda dapat mengubah nama grup nanti melalui pengelolaan model. Untuk kasus ini, bisa diisi dengan Deepseek karena kita menggunakan deepseek.
3. Isi detail koneksi sesuai penyedia API pilihan Anda:

- **Base URL / Endpoint:**
  - Untuk API resmi DeepSeek: `https://api.deepseek.com` sesuai [dokumentasi resmi](https://api-docs.deepseek.com/).
  - Untuk Sumopod: Pakai `https://ai.sumopod.com`.
- **API Key:** Tempelkan kunci API yang sudah dibuat. VS Code menyimpannya di _secret storage_ sistem operasi, jadi tidak terekspos di file teks biasa.
- **Model ID:** Sesuaikan dengan seri model terbaru di dokumentasi resmi (`api-docs.deepseek.com`) atau katalog provider Anda, yaitu **`deepseek-flash`** dan **`deepseek-v4-pro`**.

### Langkah 3 — Rapikan Konfigurasi di `chatLanguageModels.json`

Setelah model ditambahkan lewat UI, VS Code menyimpan definisinya di berkas `chatLanguageModels.json`. Buka berkas ini melalui Command Palette kalau ingin menyetel batas token atau mengaktifkan dukungan _tool calling_ agar model bisa dipakai di _Agent Mode_.

Berikut contoh konfigurasi untuk mendaftarkan **DeepSeek V4 Flash** (respons cepat dan hemat untuk tugas harian) sekaligus **DeepSeek V4 Pro** (penalaran lebih dalam untuk _debugging_ rumit):

```json
[
  {
    "id": "deepseek-flash",
    "name": "Deepseek v4 Flash",
    "url": "https://ai.sumopod.com",
    "toolCalling": true,
    "vision": true,
    "supportsReasoningEffort": ["none", "low", "medium", "high", "max"],
    "contextWindow": 1000000,
    "maxOutputTokens": 384000
  },
  {
    "id": "deepseek-v4-pro",
    "name": "Deepseek v4 Pro",
    "url": "https://ai.sumopod.com",
    "toolCalling": true,
    "supportsReasoningEffort": ["none", "low", "medium", "high", "max"],
    "contextWindow": 1000000,
    "maxOutputTokens": 384000
  }
]
```

> **Catatan Saat Memakai Sumopod & Keamanan Key:**
>
> - Jika menggunakan **Sumopod**, ganti nilai `"url"` dengan endpoint _chat completions_ milik Sumopod, lalu sesuaikan `"id"` dengan nama model di katalog mereka (misalnya memakai format _prefix_ vendor seperti `deepseek/deepseek-v4-pro` bila diwajibkan provider).
> - Simpan API Key lewat prompt _secret storage_ VS Code atau pakai _environment variable_ sistem seperti contoh di atas. Hindari menulis kunci API secara _hardcoded_ di dalam file JSON jika konfigurasi editor sering di-backup ke repositori.
> - Untuk detail tekait input,output token, max context, tool call, vision support, reasoning, dll bisa dicek & disesuaikan dengan dokumentasi resmi [deepseek](https://api-docs.deepseek.com/quick_start/pricing/) serta [dokumentasi resmi vscode](https://code.visualstudio.com/docs/agent-customization/model-providers#_custom-endpoint-configuration-reference) untuk maksud dari pengaturan yang ada.

### Langkah 4 — Uji Coba di Panel Chat

1. Simpan perubahan di `chatLanguageModels.json`.
2. Kembali ke panel **GitHub Copilot Chat**, klik _dropdown_ pemilih model, lalu pilih **DeepSeek V4 Flash** atau **DeepSeek V4 Pro**.
3. Buka salah satu file kode di proyek dan kirim _prompt_ singkat untuk mengecek koneksi:

```text
Jelaskan alur fungsi pada #file ini dan cek apakah ada potensi edge case.

```

4. Jika jawaban langsung mengalir tanpa pesan galat/error, artinya konfigurasi BYOK sudah beres.

---

## 3. Alternatif Tanpa Edit JSON: Pakai Ekstensi Khusus DeepSeek

Kalau malas menyentuh berkas konfigurasi JSON secara manual, ada jalan pintas lewat ekstensi komunitas di VS Code Marketplace yang mendaftarkan penyedia DeepSeek ke Language Model API milik VS Code.

**Langkah umumnya cukup ringkas:**

1. **Masukkan API Key di VS Code**
   - Buka Command Palette dengan Ctrl + Shift + P di Windows/Linux atau Cmd + Shift + P di macOS
   - Jalankan DeepSeek: Set API Key, lalu tempel API key yang sudah dibuat.
   - API key disimpan dengan aman di keychain sistem operasi, bukan sebagai teks di berkas.

2. **Pilih Model dan Mulai Mengobrol**
   - Buka Copilot Chat dengan Ctrl + Shift + I di Windows/Linux atau Cmd + Shift + I di macOS.
   - Klik pemilih model di bagian kanan atas panel chat.
   - Pilih DeepSeek V4 Pro atau DeepSeek V4 Flash, lalu mulai mengobrol. Mode agen, pemanggilan alat, dan fitur Copilot lainnya dapat digunakan.

**Opsional — Atur API Endpoint**
Jika ingin menggunakan endpoint lain,misal dari sumopod, Buka Command Palette dengan Ctrl + Shift + P di Windows/Linux atau Cmd + Shift + P di macOS kemudian jalankan perintah Deepseek: Open Settings untuk membuka menu konfigurasi. Ganti/isi base url dengan `https://ai.sumopod.com`.

**Opsional — Atur Tingkat Penalaran**

Klik ikon roda gigi di samping model DeepSeek pada pemilih model, lalu pilih tingkat penalaran:

- None — respons tercepat tanpa penalaran.
- High — seimbang dan menjadi pilihan bawaan.
- Max — penalaran lebih mendalam untuk tugas yang kompleks.

**Opsional — Gunakan Gambar**

DeepSeek V4 hanya mendukung teks. Ekstensi dapat meneruskan gambar ke model Copilot lain yang terpasang, seperti Claude atau GPT-4o, untuk dideskripsikan sebelum dikirim ke DeepSeek. Jalankan DeepSeek: Set Vision Proxy Model untuk memilih model yang digunakan.

---

## 4. Troubleshooting Saat Koneksi Bermasalah

Jika muncul kendala saat menyambungkan DeepSeek ke Copilot Chat, cek beberapa penyebab yang paling sering terjadi di bawah ini (detail perilaku bisa sedikit berbeda tergantung versi VS Code dan provider API):

| Masalah                                           | Penyebab Umum                                                                                                       | Solusi                                                                                                                                                           |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Model tidak muncul di _dropdown_ Copilot Chat** | Format URL endpoint salah, typo pada ID model (`deepseek-v4-flash` / `deepseek-v4-pro`), atau cache UI belum segar. | Pastikan akhiran `/v1/chat/completions` sesuai dokumentasi provider (DeepSeek atau Sumopod), lalu jalankan **`Developer: Reload Window`** lewat Command Palette. |
| **Muncul error HTTP `401` atau `402**`            | API Key salah/kedaluwarsa (`401`) atau saldo kredit di akun DeepSeek/Sumopod habis (`402`).                         | Cek ulang API Key di dasbor penyedia, pastikan tidak ada spasi ikut tersalin, dan periksa sisa saldo kredit Anda.                                                |
| **Error HTTP `429` (Too Many Requests)**          | Permintaan menabrak batas laju (_rate limit_) API atau server sedang padat.                                         | Tunggu sebentar sebelum mengirim ulang _prompt_, atau pindah sementara dari `deepseek-v4-pro` ke `deepseek-v4-flash`.                                            |
| **Fitur _Agent Mode_ / _Tool Calling_ macet**     | Kapabilitas `toolCalling` belum aktif di definisi model atau endpoint tidak meneruskan skema _function calling_.    | Tambahkan `"toolCalling": true` di dalam blok `"capabilities"` pada `chatLanguageModels.json` dan pastikan versi VS Code sudah terbaru.                          |

---

Selesai! Sekarang saya ga perlu khawatir jika kuota github copilot saya sudah habis/limit atau saya butuh model yang lebih pintar, saya tinggal pakai deepseek aja sebagai alternatif.

Sudah sempat mencoba DeepSeek V4 Flash atau V4 Pro di VS Code? Tulis pengalaman atau _setup_ provider API pilihan kamu di kolom komentar.

## 5. Referensi

- [https://api-docs.deepseek.com/](https://api-docs.deepseek.com/)
- [https://github.com/deepseek-ai/awesome-deepseek-agent/blob/main/docs/github_copilot.md](https://github.com/deepseek-ai/awesome-deepseek-agent/blob/main/docs/github_copilot.md)
- [https://code.visualstudio.com/docs/agent-customization/model-providers#\_add-a-custom-endpoint-model](https://code.visualstudio.com/docs/agent-customization/model-providers#_add-a-custom-endpoint-model)
- [https://docs.sumopod.com/guides/ai/use-ai-in-app](https://docs.sumopod.com/guides/ai/use-ai-in-app)

---
