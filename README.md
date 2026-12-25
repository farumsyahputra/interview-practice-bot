# Interview Practice Bot

Simulator latihan wawancara kerja berbasis AI lintas platform (**Web Desktop/Mobile** & **Android Native Jetpack Compose**) bersama asisten humanoid **Rais** — lengkap dengan sesi berbatas waktu (menit), mode *Interview Chat* & *Live Audio* 2 arah, evaluasi terstruktur otomatis, dan papan peringkat global berbasis poin (`pts`).

> **[Coba Live Demo di Vercel →](https://interview-practice-bot-snowy.vercel.app)**

![Preview Aplikasi Interview Practice Bot](./preview-landing.jpg)

---

## Fitur Utama
- **Asisten Humanoid "Rais":** Avatar interaktif berjas dengan nametag emas *Rais*, ekspresi dinamis (tengok kanan–kiri & senyum berkala, melambai saat diketuk 2×, serta animasi memegang kertas & mencatat saat evaluasi).
- **2 Mode Latihan (Teks & Suara Real-Time):** Pilih **Interview Chat** untuk tanya-jawab teks kritis, atau **Live Audio** untuk percakapan suara 2 arah secara langsung beserta transkrip otomatis.
- **Durasi Menit Bebas & Guardrail 2 Lapis:** Tentukan durasi latihan sesuai kebutuhan (1–60 menit) dengan hitung mundur langsung di bawah avatar serta penyaring otomatis jawaban keluar konteks agar sesi tetap fokus dan hemat kuota.
- **Evaluasi Terstruktur & Papan Peringkat Berbasis Poin (`pts`):** Penilaian objektif per jawaban, pengali durasi & konsistensi, serta aturan adil di mana sesi yang selesai penuh tampil di leaderboard umum sedangkan sesi yang diakhiri di tengah jalan hanya tersimpan di *History* pribadi.
- **Sistem Akun & Panel Admin:** Registrasi/login terenkripsi (`bcryptjs` & sesi token `SHA-256`), riwayat evaluasi permanen, moderasi leaderboard, dan pengelolaan teks sapaan **Rais** secara dinamis.
- **Tema Adaptif:** Mendukung **Auto / Light / Dark Mode** selaras antara Web dan Android (Material Design 3).

## Arsitektur Ringkas
- **Backend Proxy & Web UI:** Node.js + Express.js + Vanilla HTML/CSS/JS (di-deploy ke **Vercel**).
- **Aplikasi Mobile Native:** Kotlin + Jetpack Compose (Material 3) + OkHttp + Live Audio WebSocket.
- **Database Cloud:** **Turso (libSQL / SQLite Serverless)** dengan skema relasional dan `ON DELETE CASCADE`.
- **AI Engine & Keamanan:** Seluruh pemanggilan AI & autentikasi token sementara (*ephemeral token*) dikelola sepenuhnya dari sisi server dengan *multi-model failover* & *circuit breaker* otomatis.

---

> *Repository ini khusus menampilkan etalase portofolio. Kode sumber penuh (backend, prompt, konfigurasi server, dan aplikasi Android) dikelola secara privat untuk menjaga keamanan API Key dan integritas sistem.*
