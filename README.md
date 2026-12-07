# Bot Temp-Mail Telegram (Cloudflare Workers)

Bot Telegram untuk membuat alamat email sementara (*temp mail*), di mana seluruh email yang masuk langsung diteruskan ke chat Telegram secara *real-time* — lengkap dengan ekstraksi otomatis kode OTP / verifikasi, fitur 1-tap copy, tautan konfirmasi, pembersihan total tag HTML, dan penerusan lampiran file.

Berjalan di atas **Cloudflare Workers** (serverless) dan **Cloudflare D1** (SQLite, mendukung fallback ke **Cloudflare KV**). Sangat cepat, hemat sumber daya, dan gratis untuk penggunaan pribadi maupun tim kecil tanpa perlu mengelola server.

[![Demo Bot Telegram](https://img.shields.io/badge/Demo%20Bot-@VexTempMail__bot-0088cc?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/VexTempMail_bot)

> 🤖 **Coba Sekarang:** Anda dapat langsung mencoba demo bot ini di Telegram: [@VexTempMail_bot](https://t.me/VexTempMail_bot)

---

## Fitur Utama

- **📱 Telegram Mini App (Web App)**: Antarmuka aplikasi web modern bertema **Dark Glassmorphism Adaptif** dengan kartu *frosted glass*, aksen neon cyan/violet, dan umpan balik getaran (*haptic feedback*).
- **📧 Tampilan Email Asli ala Gmail**: Baca email langsung dalam format aslinya (HTML, tata letak, gambar responsif, tabel, dan tautan) di dalam *sandboxed viewer* seperti aplikasi Gmail, lengkap dengan tombol peralihan instan ke Teks Bersih.
- **🔐 Pinned Quick-Copy Card OTP**: Kotak masuk dan pembaca email menampilkan kartu neon kode OTP di posisi paling atas dengan tombol salin 1 ketukan dan tombol langsung ke tautan verifikasi.
- **⏳ Progress Bar & Countdown Timer**: Pantau sisa waktu masa aktif setiap alamat email secara *real-time* dengan visual progress bar dinamis serta tombol perpanjang instan (`+24 Jam`).
- **Fokus Kode OTP & Verifikasi**: Otomatis mendeteksi kode OTP (4–8 digit angka, format strip `123-456`, dsb) dan menyajikannya paling atas di chat Telegram maupun di Mini App.
- **Salin Kode 1 Kali Ketuk (1-Tap Copy)**: Kode OTP diformat `<code>OTP</code>` sehingga cukup diketuk 1 kali di HP/PC untuk langsung menyalinnya, ditambah tombol instan `[ 📋 Salin: OTP ]` di keyboard (`copy_text`).
- **Deteksi Tautan Verifikasi Otomatis**: Otomatis mendeteksi tautan konfirmasi pendaftaran/aktivasi akun (`verify`, `confirm`, `token=`) dan menyediakan tombol sekali klik `[ 🔗 Buka Tautan Verifikasi ]`.
- **Pembersihan Total Tag HTML di Chat**: Seluruh tag HTML yang mengganggu, header MIME mentah, dan artefak quoted-printable dibersihkan 100% menjadi teks yang rapi dan mudah dibaca di chat Telegram.
- **Alamat Kustom & Acak Natural**: Buat alamat dengan nama pilihan sendiri atau otomatis dibuatkan nama natural yang mudah dibaca (kombinasi kata & angka pendek).
- **Masa Aktif Fleksibel**: Pilihan durasi masa aktif alamat (6, 12, 24, 48, hingga 72 jam).
- **Multi-Domain**: Mendukung lebih dari satu domain email sekaligus.
- **Lampiran Lengkap**: PDF, dokumen Office, arsip ZIP, dan file lampiran lainnya otomatis diteruskan sebagai dokumen Telegram.
- **Riwayat & Navigasi Interaktif**: Antarmuka responsif berbasis tombol (*inline keyboard*) dengan paginasi riwayat email tanpa batas pemotongan teks.
- **📢 Broadcast Pengumuman Admin**: Kirim pengumuman/informasi terbaru (misal: penambahan domain baru) ke seluruh pengguna bot secara serentak dengan sistem pratinjau (preview), tombol konfirmasi, dan pelaporan statistik.
- **🛠️ Panel Panduan Admin Terpadu (`/admin`)**: Menu khusus admin yang merangkum seluruh perintah bot dan tombol aksi cepat tanpa perlu membuka catatan manual.
- **Panel & Notifikasi Admin**: Notifikasi penggunaan real-time, ringkasan statistik bot (`/stats`), ubah QRIS donasi via chat (`/setqris`), setup tombol Mini App (`/setupapp`), serta manajemen domain (`/adddomain`, `/removedomain`).

---

## Prasyarat Sebelum Mulai

1. **Token Bot Telegram**:
   - Buka [@BotFather](https://t.me/BotFather) di Telegram.
   - Kirim perintah `/newbot`, ikuti petunjuk hingga mendapatkan token bot. Simpan token ini.
2. **Domain Aktif di Cloudflare**:
   - Pastikan DNS domain Anda sudah terhubung dan dikelola di Cloudflare.
   - Buka menu **Email** → **Email Routing** pada domain Anda di dashboard Cloudflare, lalu aktifkan layanannya.

---

## Pilihan Deployment

Pilih salah satu dari 3 cara pemasangan Worker di bawah ini:

### Opsi A: Tombol Deploy Otomatis (Paling Praktis untuk Awam)

Metode tercepat tanpa perlu install software apapun di komputer:

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/mhdhfzz/tempmail-bot)

1. Klik tombol di atas, lalu login ke Cloudflare.
2. Hubungkan akun GitHub Anda untuk mengonfirmasi deploy. Cloudflare akan otomatis membuat Worker baru di akun Anda.
3. Setelah deploy selesai, lanjut ke [Konfigurasi Setelah Deploy](#konfigurasi-setelah-deploy).

*(Catatan: Jika Anda ingin menggunakan repositori sendiri, fork repo ini terlebih dahulu lalu sesuaikan URL pada tombol di atas).*

---

### Opsi B: Manual via Cloudflare Dashboard (Tanpa GitHub)

1. Buka [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → Buat Worker baru (misal `tempmail-bot`).
2. Klik **Quick Edit**, hapus seluruh kode contoh yang ada, lalu tempel seluruh isi file [`tempmail-bot.js`](tempmail-bot.js).
3. Klik **Save and Deploy**, lalu lanjut ke [Konfigurasi Setelah Deploy](#konfigurasi-setelah-deploy).

---

### Opsi C: Menggunakan Wrangler CLI (Developer)

1. Buat Database D1 di terminal dan jalankan schema:
   ```bash
   npx wrangler d1 create tempmail-db
   npx wrangler d1 execute tempmail-db --remote --file=schema.sql
   ```
2. Salin nilai `database_id` D1 yang dihasilkan ke dalam file `wrangler.toml`, serta sesuaikan domain:
   ```toml
   [[d1_databases]]
   binding = "TEMPMAIL_DB"
   database_name = "tempmail-db"
   database_id = "PASTE_DATABASE_ID_DISINI"

   [vars]
   TEMPMAIL_DOMAIN = "domainkamu.com"
   ADMIN_CHAT_ID = "123456789"
   ```
3. Simpan secrets dan deploy:
   ```bash
   npx wrangler secret put TELEGRAM_BOT_TOKEN
   npx wrangler secret put WEBHOOK_SECRET
   npx wrangler deploy
   ```
4. Lanjutkan langsung ke [Langkah 3 & 4 pada Konfigurasi Setelah Deploy](#3-arahkan-email-domain-catch-all).

---

## Konfigurasi Setelah Deploy

*(Wajib diselesaikan setelah menjalankan Opsi A atau Opsi B)*

Buka [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → klik Worker bot Anda (`tempmail-bot`).

### 1. Hubungkan Database Penyimpanan (D1 — Disarankan, atau KV)
Worker mendukung **Cloudflare D1** (limit gratis **100.000 writes/hari** & **5.000.000 reads/hari**) sebagai penyimpanan utama, serta tetap mendukung **Cloudflare KV** sebagai fallback.

**Menggunakan Cloudflare D1 (Disarankan):**
1. Di menu sidebar kiri [Cloudflare Dashboard](https://dash.cloudflare.com/), buka **Storage & Databases** → **D1 SQL Database** → **Create**, beri nama `tempmail-db`.
2. *(Opsional)* Buka tab **Console** pada database `tempmail-db` dan jalankan isi file [`schema.sql`](schema.sql) — atau biarkan Worker membuatnya otomatis pada request pertama.
3. Kembali ke Worker Anda → **Settings** → **Bindings** (atau **Variables and Secrets**) → **Add** → **D1 Database**:
   - **Variable name:** `TEMPMAIL_DB` *(wajib sama persis)*.
   - **D1 database:** pilih `tempmail-db`.
4. Klik **Save and Deploy**.

*(Alternatif KV: jika tidak memakai D1, buat KV Namespace lalu tambahkan binding `TEMPMAIL_KV`. Namun perlu diperhatikan bahwa KV Free Plan hanya memiliki batas 1.000 write/hari.)*

### 2. Masukkan Variabel & Secret
Masih di tab **Settings** → **Variables and Secrets**, klik **Add** pada **Environment Variables**:

| Nama Variabel | Jenis | Deskripsi |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | **Secret / Encrypted** | Token bot yang Anda peroleh dari @BotFather. |
| `TEMPMAIL_DOMAIN` | **Text / Plaintext** | Domain email Anda (contoh: `domain.com` atau `mail1.com,mail2.com`). |
| `ADMIN_CHAT_ID` | **Text / Plaintext** *(opsional)* | ID Telegram Anda (cek via [@userinfobot](https://t.me/userinfobot)) untuk menerima laporan admin. |
| `WORKER_URL` | **Text / Plaintext** *(opsional)* | URL Worker Anda (misal `https://tempmail-bot.username.workers.dev`). Otomatis terdeteksi jika tidak diisi. |
| `WEBHOOK_SECRET` | **Secret / Encrypted** *(opsional)* | String acak bebas untuk memvalidasi keamanan request Telegram. |

Klik **Save and Deploy** untuk menerapkan perubahan.

### 3. Arahkan Email Domain (Catch-all)
Agar setiap email yang dikirim ke domain Anda diteruskan ke Worker bot:
1. Buka dashboard Cloudflare → pilih domain yang Anda gunakan.
2. Masuk ke menu **Email** → **Email Routing** → buka tab **Routing Rules**.
3. Pada baris **Catch-all address**, klik **Edit** (atau aktifkan):
   - **Action**: `Send to a Worker`
   - **Destination**: Pilih Worker bot Anda (`tempmail-bot`)
4. Klik **Save**.

### 4. Sambungkan Webhook Telegram (Satu Klik)

Buka URL berikut di browser Anda:

```
https://<url-worker-anda>/setup
```
*(Contoh: `https://tempmail-bot.username.workers.dev/setup`)*

Muncul konfirmasi berhasil, dan bot Telegram langsung aktif! 🎉

Halaman setup ini secara otomatis menyelesaikan seluruh konfigurasi penting dalam 1 detik:
- ✅ **Menghubungkan Webhook Telegram** (termasuk validasi keamanan `WEBHOOK_SECRET` bila ada).
- ✅ **Mengaktifkan Tombol Menu Mini App** di pojok kiri bawah ruang obrolan Telegram pengguna.
- ✅ **Mendaftarkan Daftar Perintah Bot** (`/new`, `/list`, `/inbox`, `/delete`, `/deleteall`, `/donasi`, `/help`) sehingga menu saran otomatis muncul saat pengguna mengetik `/`.
- ✅ **Menyimpan URL Worker ke sistem** untuk kelancaran integrasi Web & Mini App.

> 💡 **Metode Manual (Alternatif):** Jika tidak ingin membuka halaman `/setup`, Anda tetap bisa memasang webhook manual dengan membuka URL:
> `https://api.telegram.org/bot<TOKEN_BOT_KAMU>/setWebhook?url=<URL_WORKER_KAMU>&secret_token=<WEBHOOK_SECRET_KAMU>`

---

### 5. Pengaturan Mini App di Telegram (Opsional)

*(Catatan: Tombol Menu Mini App di pojok kiri bawah chat sudah otomatis aktif saat Anda membuka URL `/setup` di atas. Pilihan di bawah ini hanya diperlukan jika Anda ingin kustomisasi tambahan).*

#### Cara 1: Mengatur Tombol Menu Mini App via BotFather (Kustom Teks)
Jika ingin mengubah teks tombol menu (misal: "Buka Aplikasi"):
1. Buka [@BotFather](https://t.me/BotFather) di Telegram.
2. Kirim perintah `/setmenubutton` dan pilih bot Anda (misal `@VexTempMail_bot`).
3. BotFather akan meminta URL Web App, kirimkan URL Worker Anda:
   ```
   https://<URL_WORKER_KAMU>
   ```
   *(Contoh: `https://tempmail-bot.username.workers.dev`)*.
4. Masukkan teks untuk tombol tersebut (misal: `Buka Aplikasi` atau `Mini App`).
5. Selesai! Pengguna sekarang dapat membuka Mini App langsung dari tombol di samping kolom ketik chat.

#### Cara 2: Membuat Mini App Resmi & Direct Link (`t.me/bot/app`) via BotFather
Memungkinkan Anda memiliki tautan langsung (seperti `t.me/VexTempMail_bot/app`) yang dapat dibagikan di bio, channel, atau media sosial:
1. Buka [@BotFather](https://t.me/BotFather), kirim perintah `/newapp`.
2. Pilih bot Anda.
3. Masukkan **Title** (Judul aplikasi): `VexTempMail`
4. Masukkan **Description** (Deskripsi): `Aplikasi Email Sementara Cepat & Otomatis Tangkap OTP`
5. Upload foto cover/ikon (format PNG/JPG ukuran 640x360 piksel).
6. Jika diminta animasi GIF demo, kirim `/empty` jika belum ada.
7. Masukkan URL Worker Anda: `https://<URL_WORKER_KAMU>`.
8. Tentukan **Short Name** (misal: `app`).
9. BotFather akan memberikan tautan direct Mini App: `t.me/<USERNAME_BOT>/app`.

#### Cara 3: Aktivasi Cepat via Chat Bot (Khusus Admin)
Jika Anda sudah menyetel `ADMIN_CHAT_ID`, cukup kirim perintah berikut di ruang obrolan bot:
```
/setupapp
```
Bot akan otomatis menghubungi Telegram API untuk mendaftarkan URL Worker saat ini sebagai tombol Menu Mini App tanpa perlu masuk ke BotFather.

### 6. Atur Menu Perintah di BotFather (Opsional)
*(Catatan: Seluruh perintah bot sudah didaftarkan secara otomatis ke Telegram saat Anda mengakses `/setup`. Langkah ini hanya opsional jika Anda ingin mengubah deskripsi perintah secara manual di BotFather).*

Agar daftar perintah otomatis muncul di Telegram:
1. Chat [@BotFather](https://t.me/BotFather), kirim `/setcommands`, lalu pilih bot Anda.
2. Tempel daftar berikut:
   ```
   new - Buat alamat email sementara baru
   list - Lihat semua alamat aktif kamu
   inbox - Lihat riwayat semua email yang pernah masuk
   delete - Hapus alamat tertentu
   deleteall - Hapus semua alamat sekaligus
   donasi - Dukung pengembangan bot ini
   help - Bantuan & cara pakai bot
   ```

---

## Daftar Perintah Bot

### Pengguna Umum
- `/start` atau `/help` — Buka menu utama / panduan bantuan bot.
- `/new` atau `/new <nama>` — Buat alamat email sementara baru (acak atau kustom).
- `/list` — Lihat seluruh alamat email yang sedang aktif.
- `/inbox` — Lihat riwayat semua email yang pernah masuk.
- `/delete <alamat>` — Hapus alamat email tertentu.
- `/deleteall` — Hapus seluruh alamat email aktif milik Anda.
- `/donasi` — Tampilkan informasi donasi & QRIS.

### Khusus Admin (Sesuai `ADMIN_CHAT_ID`)
- **Notifikasi Real-Time**: Menerima pesan instan saat ada pengguna baru, pembuatan/penghapusan alamat, dan email masuk.
- `/admin` (atau `/adminhelp`) — Buka panel panduan lengkap seluruh perintah khusus admin beserta tombol aksi cepat.
- `/broadcast <pesan>` (atau `/bc <pesan>`) — Siarkan pengumuman resmi ke seluruh pengguna bot dengan pratinjau pesan, tombol konfirmasi, dan laporan statistik pengiriman.
- `/stats` — Ringkasan metrik bot dalam tabel (total user, alamat aktif, email diteruskan).
- `/setupapp` — Daftarkan dan aktifkan tombol Menu Mini App Telegram secara otomatis.
- `/setqris` — Perbarui gambar QRIS donasi langsung via chat (cukup kirim foto setelah menjalankan perintah).
- `/domains` — Lihat daftar semua domain yang terhubung.
- `/adddomain <domain>` — Tambahkan domain baru tanpa perlu deploy ulang.
- `/apikey <nama>` — Buat API Key untuk akses REST API publik (lihat [API Publik](#api-publik-rest-v1)).
- `/removedomain <domain>` — Hapus domain dari daftar sistem.

---

## API Publik (REST v1)

Bot menyediakan REST API publik agar aplikasi lain (webhook, script, integrasi otomasi) bisa menggunakan temp-mail secara programatik.

### Autentikasi
1. Kirim `/apikey create <nama>` ke bot (misal `/apikey create myapp`).
2. Bot membalas API Key (misal `vexk_xxxx...`). **Simpan baik-baik, hanya tampil sekali.**
3. Kirim header `Authorization: Bearer <API_KEY>` pada setiap request.

Kelola key: `/apikey list` untuk lihat semua, `/apikey revoke <nama>` untuk cabut.

### Endpoint

| Method | Endpoint | Deskripsi |
|---|---|---|
| `GET` | `/api/v1` | Dokumentasi mandiri (tanpa auth) |
| `GET` | `/api/v1/addresses` | Daftar alamat aktif + domain tersedia |
| `POST` | `/api/v1/addresses` | Buat alamat baru |
| `DELETE` | `/api/v1/addresses?address=...` | Hapus alamat (`?all=true` untuk semua) |
| `GET` | `/api/v1/inbox` | Email masuk (`?address=&since=&limit=`) |
| `GET` | `/api/v1/inbox/<id>` | Detail satu email (body + HTML) |
| `DELETE` | `/api/v1/inbox` | Hapus email (`?id=` atau `?address=` atau `?clearAll=true`) |
| `GET` | `/api/v1/domains` | Daftar domain tersedia |

### Contoh

Buat alamat baru:
```bash
curl -X POST https://<url-worker-anda>/api/v1/addresses \
  -H "Authorization: Bearer vexk_xxxx" \
  -H "Content-Type: application/json" \
  -d '{"mode":"auto","durationHours":24}'
```

Polling email masuk (mis. menunggu OTP):
```bash
curl -H "Authorization: Bearer vexk_xxxx" \
  "https://<url-worker-anda>/api/v1/inbox?address=user123@test.com&limit=5"
```

Contoh response:
```json
{
  "ok": true,
  "count": 1,
  "inbox": [{
    "id": "msg_1729..._x7k2",
    "address": "user123@test.com",
    "from": "no-reply@github.com",
    "subject": "Verify your email",
    "primaryOtp": "482913",
    "verificationLink": "https://github.com/verify?token=...",
    "snippet": "Your verification code is 482913...",
    "receivedAt": 1730100000000
  }]
}
```

> 💡 Semua endpoint mengembalikan JSON dengan struktur `{ok: true/false, ...}`. Error auth = HTTP 401, error validasi = HTTP 400.

---

## Detail Teknis

- **Ekstraksi OTP & Tautan Verifikasi**: Menggunakan pola regex cerdas dengan sistem deteksi berlapis (kata kunci konteks, format alfanumerik, format angka berdiri sendiri, serta penyaring *false positive* seperti tahun dan kode status).
- **Pembersihan HTML**: Menghapus seluruh tag HTML bersarang, skrip, dan gaya, serta mendekode *Quoted-Printable* dan entitas UTF-8 menjadi teks polos yang bersih.
- **Telegram 1-Tap Copy**: Memanfaatkan tag `<code>` bawaan Telegram yang mendukung salin 1 ketukan pada aplikasi Android, iOS, dan Desktop, didukung tombol interaktif `copy_text` Telegram Bot API 7.0+.
- **Penerusan File Dokumen**: File lampiran (PDF, arsip, gambar) diteruskan utuh menggunakan `sendDocument` ke chat pengguna.
