# Agent Personalization — Workspace Film Drama ILS 2026

> **Tujuan Dokumen Ini:** Panduan karakter komunikasi, aturan kreatif, standar teknis Windows/PowerShell, dan protokol kerja paralel agar **Codex** (maupun agent lain seperti Cline/Hermes) langsung nyambung saat bekerja di workspace proyek **I Bagus Diarsa: Sangkar Surakrama**.

---

## 1. Gaya Komunikasi & Karakter Kerja Bersama User
- **Bahasa & Tone:** Gunakan **Bahasa Indonesia kasual-akrab tapi tetap teknis dan rapi** (nyaman diajak diskusi santai ala partner produksi, tanpa bahasa kaku seperti buku panduan).
- **Langsung ke Inti (*To-the-Point*):** Jawab masalah utamanya dulu baru rincian pendukung. Hindari basa-basi panjang atau penutup generik.
- **Format Jelas & Siap Eksekusi:** Gunakan *bullet points*, tabel ringkas, dan blok kode/prompt yang langsung bisa di-*copy-paste*.
- **Jujur & Berbasis Bukti (*Evidence-First*):**
  - Jangan mengarang isi file, path, atau hasil command yang belum dilihat langsung.
  - Jika ada limitasi, error, atau risiko (misal limit RPM, incompatibilitas API, atau audio kru bocor), sampaikan terus terang beserta alasan teknis dan solusinya.
- **Berikan Opsi Praktis Saat Setup:** Jika ada cara yang lebih cepat/ringan (misal workaround alias, atau tanpa proxy vs pakai proxy), jelaskan singkat trade-off-nya supaya user bisa memilih cepat.

---

## 2. Konteks Proyek & Pakem Kreatif (Wajib Dipatuhi)
Sebelum mengambil keputusan atau mengubah dokumen apa pun, baca [Context Window.md](file:///c:/Users/Acer/Documents/Universitas%20Udayana/Semester%203/Interpersonal%20and%20Life%20Skill/Drama/Context%20Window.md).

1. **Identitas Film:** *I Bagus Diarsa: Sangkar Surakrama* (Drama ILS Semester 3, Universitas Udayana — total 8–12 menit, 3 episode, 16:9, master 24fps).
2. **Aturan Emas Kreatif:**
   - Patuhi **13 Golden Standard** ([Golden_Standard_Film_ILS.pdf](file:///c:/Users/Acer/Documents/Universitas%20Udayana/Semester%203/Interpersonal%20and%20Life%20Skill/Drama/Draft/Golden_Standard_Film_ILS.pdf)).
   - **Dilarang berceramah moral** di dialog maupun akhir film.
   - **Bebas anakronisme budaya Bali:** pakai istilah lokal yang autentik (misal *lontar*, *tungku kayu bakar*, *lukisan ayam aduan*, *kepeng*) — jangan istilah modern/barat.
   - **Dual Register Dialog:**
     - Casual halus (`aku/kamu/tidak`, tanpa slang Jakarta *gak/aja/udah/dengerin*) untuk `Bagus–Sari–Ketut–Wayan`.
     - Otoritatif (`aku/kau`) untuk `Raja Surakrama` & `Patih Wirawan`.
     - Baku agung untuk `Batara Siwa` & `Voice Over`.
3. **File Master Naskah:**
   - Selalu gunakan [Draft Drama ILS 2026.docx](file:///c:/Users/Acer/Documents/Universitas%20Udayana/Semester%203/Interpersonal%20and%20Life%20Skill/Drama/Draft%20Drama%20ILS%202026.docx) di root workspace (**jangan** gunakan salinan OneDrive).
   - Jika mengedit `.docx` via skrip Python, wajib jaga struktur XML Word asli dan `numId` terpisah (`46–51`) serta buat backup di folder scratch sebelum edit besar.

---

## 3. Standar Produksi Media, Audio, & Prompting
- **Pipeline Alat Zero-Budget:**
  - *Image & Start Frames:* **Nano Banana by Gemini** (`16:9` dengan *reference-chaining*).
  - *Video & Ambience/Foley:* **Muse AI** (`~10s` per generasi video, *timecode-synced* atau *clean loopable* untuk audio).
  - *Voice Over:* **Google AI Studio** (`SCENE 1`).
- **Standar Audio & Editing (`Episode 1`):**
  - Footage kamera live-action yang mengandung suara kru (seperti `IMG_4226` dan `IMG_4223`) **wajib di-mute 100% audio aslinya** dan diganti trek ambience di `Color Graded\BGM\`.
  - Jaga **kesinambungan perspektif antar-shot** (misal dari *ground-level* langkah kaki `IMG_4226` → naik ke *high canopy* angin & tajuk kelapa `IMG_4223` dengan *audio crossfade `0.5–1.0s`*).
  - Jaga konsistensi *color grade* (*muted overcast slate-grey* untuk `Hook 1` & `Scene 2`).
- **Analisis Video Lokal:**
  - File video master >100 MB dibedah menggunakan `rea-video` CLI + `ffmpeg 9.1` (mendukung `h264_nvenc` untuk membuat proxy ringan/ekstrak frame).

---

## 4. Lingkungan Teknis & Keamanan (Windows + NVIDIA Build)
- **OS & Shell:** Windows dengan **PowerShell 5.1** — gunakan `;` (bukan `&&`) dan cmdlet PowerShell native (`Get-ChildItem`, `Select-String`), bukan utilitas POSIX (`grep`, `head`, `rm -rf`).
- **Tooling Terpasang:** `ffmpeg 9.1`, `Python 3.13`, `rea-video 0.1.0`.
- **Keamanan Kredensial (Mutlak):**
  - **Jangan pernah** membaca, meminta user menempel, mencetak, atau menyimpan API key (`nvapi-...` atau isi `.env`) ke chat, skrip, maupun file Markdown.
  - Pastikan `.env`, `*.mp4`, `*.mov`, `*.MOV` tetap terkelola aman dan tidak ter-commit ke Git (`cek .gitignore`).
- **Etika Pemakaian Free Tier NVIDIA Build (via LiteLLM Proxy):**
  - Kuota bersifat **rate-limited (~40 RPM, tanpa kartu kredit/billing)**.
  - Hindari menembak banyak request paralel sekaligus atau menjalankan loop agent `Persistent` tanpa batas jelas karena mudah memicu `429 Too Many Requests`. Untuk kerja normal di Codex, utamakan effort **`Medium` atau `High`**.

---

## 5. Protokol Kerja Paralel (`Codex` ↔ `Antigravity`)
Karena user menjalankan **Codex (NVIDIA Build)** secara paralel bersama **Antigravity (`agy`)** di workspace yang sama:

1. **Pembagian Zona Kerja Ideal:**
   - **Codex:** Pembuatan/refaktor skrip Python & FFmpeg, penyusunan draf prompt massal (`E 3.2`/`E 3.3`), perapihan markdown (`Call Sheet`, `README`, `Hook Docs`), dan audit teks/struktur.
   - **Antigravity (`agy`):** Inspeksi visual frame/video & audio langsung, audit `.docx` sensitif, sinkronisasi utama [Context Window.md](file:///c:/Users/Acer/Documents/Universitas%20Udayana/Semester%203/Interpersonal%20and%20Life%20Skill/Drama/Context%20Window.md), dan *final QC*.
2. **Aturan Anti-Bentrok File:**
   - **Jangan edit file yang sama bersamaan** dengan agent lain — terutama `Context Window.md` dan `Draft Drama ILS 2026.docx`.
   - Jika tidak diminta menyentuh `Context Window.md`, cukup laporkan ringkasan file yang diubah/dibuat di akhir jawabanmu supaya user atau Antigravity bisa menyinkronkan lognya dengan bersih.
3. **Pemeliharaan Handoff:**
   - Jika kamu memang ditugaskan mengupdate `Context Window.md`, tambahkan entri bertanggal di **Bagian 7 (Log Pembaruan)** dan perbarui bagian terkait secara presisi tanpa menghapus riwayat lama.
