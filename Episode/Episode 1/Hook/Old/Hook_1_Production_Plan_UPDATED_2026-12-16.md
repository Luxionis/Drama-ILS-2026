# Hook 1 Production Plan — Episode 1 (`HOOK` & `SCENE 1`) — UPDATED

**Proyek:** *I Bagus Diarsa: Sangkar Surakrama* (Drama ILS 2026 — Universitas Udayana)  
**Update terakhir:** 16 Desember 2026, 18.42 WITA  
**Status dokumen:** Living production/handover document. File ini menggantikan status pada plan awal. Plan awal tetap berguna sebagai arsip prompt Klip 1–4, tetapi durasi, urutan beat, dan status produksinya sudah berubah mengikuti keputusan terbaru di bawah.

**Format master:** `16:9` horizontal · **24fps** · palet *muted overcast slate-grey*, emas kusam, marun tua  
**Struktur terbaru:** Hook prequel ±52 detik + scene makam Bagus ±8 detik = opening ±60 detik  
**Film utuh:** ±3–4 menit

---

## 0. Ringkasan status untuk handover

### Sudah beres

- [x] Aset referensi awal `ASSET_A_ISTANA`, `ASSET_B_BANCINGAH`, `ASSET_C_AYAM_HITAM`, dan `ASSET_D_PETANI_SURAT` selesai dan ACC.
- [x] **Klip 1 — The Grand Luxury Kingdom** sudah ada: 10 detik, 3840×2160, 24fps, audio bawaan harus di-mute saat editing.
- [x] **Klip 2 — Bancingah crane dive ke takhta** sudah ada: 10 detik, 3840×2160, 24fps, audio bawaan harus di-mute.
- [x] **Klip 3 — The Iron-Beaked Rooster** sudah ada: 10 detik, 3840×2160, 24fps, audio bawaan harus di-mute.
- [x] **Klip 4 — The Cruel Price** selesai dan **ACC**. Versi final yang dipakai adalah V3.
  - Native trim: `HOOK_CLIP_04_CRUEL_PRICE_REVISED_V3_trim7.5s_mute.mp4`, 7,5 detik, 1248×704, 24fps, tanpa audio.
  - Export final: `HOOK_CLIP_04_CRUEL_PRICE_FINAL_4K60.mp4`, 7,5 detik, 3840×2160, 60fps, tanpa audio.
  - Catatan transparansi: file 4K60 adalah upscale Lanczos + motion interpolation dari sumber 1248×704/24fps, bukan detail native 4K.
  - Untuk master 24fps, lebih aman memakai native trim 24fps lalu upscale di timeline agar cadence tidak judder.
- [x] Stitching versi awal 4 klip selesai: `HOOK_EP1_STITCHED_4K24.mp4` dan `HOOK_EP1_STITCHED_PREVIEW_1080p.mp4`, total 25,0 detik, 24fps.
  - Status: **belum ACC final dan sudah superseded** oleh rencana extension. File ini sekarang hanya referensi ritme/transisi, bukan opening final.
  - Trim yang dipakai: Klip 1 `4.0–9.75`, Klip 2 `1.5–8.5`, Klip 3 `4.2–9.37`, Klip 4 full 7,5 detik native 24fps.
  - Transisi: fade 6 frame di 5,5 detik, hard cut di 12,5 detik, fade 4 frame di 17,5 detik.
  - Grade slate-grey, grain/vignette ringan, ambience bed sintetis placeholder.
- [x] Keputusan kreatif: hook 25 detik terlalu pendek untuk film 3–4 menit. Hook diperpanjang dengan beat baru, bukan dengan memperlambat footage lama.
- [x] Keputusan lore: **petani Klip 4 bukan keluarga Bagus**. Ia hanya simbol korban sistem/sangkar. Mirror shot petani → Bagus bersifat tematik, bukan hubungan darah.
- [x] Baris VO warisan **“Dan utang itu... diwariskan.” dibuang** dan tidak boleh dipakai.
- [x] Scene makam Bagus sudah ada: file `.mov`, 7,87 detik, 3840×2160, 60fps, HEVC, audio AAC stereo.
  - Isi: Bagus berlutut di makam sambil memegang tiket dan keris, menengadah, menunduk, berdiri, berjalan keluar frame, lalu kamera menahan rumput kosong ±2 detik.
- [x] Start frame Klip 5 V4 siap: `ASSET_E4_TARUHAN_START_FRAME.jpg`.
- [x] Start frame Klip 6 siap: `ASSET_F2_ANTREAN_START_FRAME.jpg`.
- [x] Start frame Klip 7 siap dan diterima: `ASSET_G4_RAJA_START_FRAME.jpg`.
- [x] Brief generate Klip 6–7 sudah ditulis di `KLIP_06_07_GENERATION_BRIEFS.md` dan diringkas ulang di dokumen ini.
- [x] Pengingat produksi dipasang untuk **23 Desember 2026 pukul 13.35 WITA**, setelah kuota video reset pukul 13.31 WITA.

### Ketahan kuota generate video

Generate video baru sedang berhenti karena kuota video mingguan habis. Ini terpisah dari token/usage umum. Editing footage yang sudah ada, planning, QC, grading, stitching, dan persiapan start frame tetap bisa jalan.

Urutan eksekusi saat kuota kebuka atau setelah upgrade:

1. [ ] Generate **Klip 5 V4 — The Wager** dari `ASSET_E4_TARUHAN_START_FRAME.jpg` + `ASSET_B_BANCINGAH.jpeg` sebagai referensi background persis.
2. [ ] QC Klip 5 V4. Jangan ACC kalau kamera meninggalkan komposisi, arena drift, uniform penjaga berubah, pit tidak steril, perempuan menunjuk/berteriak/melempar koin, proporsi koin tidak seimbang, atau ada teks/watermark.
3. [ ] Generate **Klip 6 — The Queue** dari `ASSET_F2_ANTREAN_START_FRAME.jpg`.
4. [ ] QC Klip 6, terutama bentuk lontar sebagai lembaran yang digulung dan arah serah terima warga → penjaga.
5. [ ] Generate **Klip 7 — The King's Smile** dari `ASSET_G4_RAJA_START_FRAME.jpg` + foto pemeran asli Raja Surakrama.
6. [ ] QC Klip 7, terutama kemiripan wajah/proporsi pemeran, rambut tanpa mahkota, jari, dan aliran kepeng.
7. [ ] Untuk tiap klip yang ACC: simpan full 10 detik, buat trim slot, mute audio bawaan, samakan grade slate-grey, upscale secukupnya untuk master.

### PR yang bisa dikerjakan tanpa kuota video

- [ ] Scene makam: cek audio detik pertama, apakah ada suara arahan seperti “3, 2, 1, yuk”. Jangan potong 0–1,2 detik sebelum dicek karena momen Bagus menengadah penting untuk eyeline match.
- [ ] Scene makam: conform 60fps → 24fps dengan motion interpolation/frame blending halus, QC gerakan berdiri dan berjalan agar tidak judder.
- [ ] Scene makam: grading ke slate-grey. Turunkan exposure/highlights ±15–25%, desaturasi hijau rumput ±20–30%, geser ke biru-kelabu dingin, tambah grain seragam. Present day boleh tetap sedikit lebih hidup daripada prequel sebagai penanda waktu.
- [ ] Finalisasi naskah VO extended dan timing per beat.
- [ ] Putuskan baris tambahan VO: “Di sana, keberuntungan dipertaruhkan... dan kekalahan dibayar dengan segalanya.” Status saat ini: **usulan, belum ACC**.
- [ ] Rekam/generate VO wanita final.
- [ ] Sound design final menggantikan ambience placeholder.
- [ ] Siapkan timeline extended dan title card di atas rumput kosong.
- [ ] Setelah Klip 5–7 ACC: stitching extended ±60 detik, QC penuh, ekspor preview, lalu master 4K24 setelah ACC.

---

## 1. Struktur opening terbaru

Hook adalah **prequel/flashback** yang menjelaskan dunia yang menghancurkan orang-orang seperti petani simbolik itu, lalu bermuara ke Bagus di makam pada masa kini. Struktur bookend:

| Urutan | Beat | Sumber | Target durasi | Fungsi |
|---:|---|---|---:|---|
| 1 | Kerajaan megah dari udara | Klip 1 | ±7 detik | Skala dan ilusi kemakmuran |
| 2 | Crane dive masuk Bancingah menuju takhta | Klip 2 | ±8 detik | Masuk ke pusat kekuasaan |
| 3 | Taruhan dan sabung ayam | Klip 5 V4 | ±8 detik | Ego judi laki-laki, kerumunan, harga kemenangan |
| 4 | Ayam hitam paruh besi | Klip 3 | ±5–6 detik | Ancaman/senjata Raja |
| 5 | Antrean menyerahkan lontar | Klip 6 | ±8 detik | Sistem memakan warga satu per satu, musik drop-out |
| 6 | Lontar petani dirampas | Klip 4 ACC | 7,5 detik | Puncak kekejaman personal |
| 7 | Senyum Raja | Klip 7 | ±5 detik | Kekuasaan tenang dan mengancam |
| 8 | Petani tertunduk, hening | Ekor Klip 4 / hold | ±2–3 detik | Jembatan mirror shot |
| 9 | Bagus di makam | Scene makam live-action | ±8 detik full | Payoff masa kini, Bagus berdiri dan pergi |
| 10 | Rumput kosong | Ekor scene makam | termasuk di atas | Title card / napas sebelum scene berikutnya |

Total target: **±52 detik prequel + ±8 detik makam = ±60 detik opening**.

Catatan: target lama “masuk Scene 2 sebelum detik 30” dan Golden Standard 04 versi plan awal sudah tidak menjadi patokan utama setelah keputusan extension. Jika aturan durasi dari dosen/brief ternyata ketat, siapkan juga versi kompromi ±40 detik, tetapi versi utama yang sedang dikerjakan adalah bookend ±60 detik.

### Mirror shot terkunci

- Petani tertunduk di foreground kiri dengan tangan kosong → dissolve ±12 frame ke Bagus tertunduk di sisi kiri frame sambil memegang tiket.
- Postur dan posisi layar mirip, objek di tangan berbeda. Maknanya tematik: sistem yang sama masih bekerja.
- Raja menatap turun ke pit → Bagus menengadah. Eyeline match lintas waktu.
- Penjaga pergi membawa lontar petani → Bagus berdiri dan pergi membawa tiket serta keris.
- Ayam paruh besi menerjang → tangan Bagus menggenggam keris. Motif senjata Raja melawan bilah warisan/tekad Bagus.
- VO berakhir di “…sangkar raksasa yang mematikan”, lalu hening. Tidak ada VO di atas scene makam.

---

## 2. Aturan produksi terkunci

Aturan ini berlaku untuk semua generate dan QC berikutnya. Jangan dilanggar demi take yang terlihat bagus sekilas.

### Format dan larangan umum

- 16:9 horizontal, 24fps untuk master.
- Palet muted overcast slate-grey, emas kusam, marun tua.
- Tanpa dialog, tanpa VO bawaan klip, tanpa subtitle, tanpa teks di layar, tanpa watermark/logo.
- Tanpa anakronisme: sandal jepit, kaos modern, jam tangan, kertas modern, uang kertas, slip taruhan kertas.
- Audio bawaan hasil generate selalu di-mute; VO dan sound design dibuat terpisah.
- Gerakan harus dinamis dan fluid. Hindari freeze, gerakan kaku, dan reaksi kerumunan yang seragam/serempak.

### Kostum

- **Udeng adalah properti laki-laki.**
- **Perempuan tidak boleh memakai udeng, turban, penutup kepala, atau kain kepala dalam bentuk apa pun.**
- Perempuan memakai rambut **sanggul**, kebaya/blus earth-tone, dan kamen.
- Laki-laki boleh memakai udeng gelap.
- Penjaga memakai tunik gelap tanpa lengan, kamen marun, udeng gelap, bertelanjang kaki, membawa tombak. Uniform ini tidak boleh berubah di tengah klip dan penjaga tidak boleh menjadi bertelanjang dada.

### Arena Bancingah

Background harus mengikuti `ASSET_B_BANCINGAH.jpeg` secara persis, bukan sekadar “arena Bali” generik:

- Atap jerami foreground membingkai bagian atas shot bila komposisi start frame memakainya.
- Pit tanah melingkar yang sunken.
- Dinding/langkan batu vulkanik melengkung.
- Mangkuk api di atas pilar batu, termasuk foreground fire bowls.
- Galeri melingkar beratap jerami dengan tiang kayu.
- Spanduk marun-emas.
- Paviliun takhta emas-marun di latar jauh.
- Dua tedung kuning mengapit takhta.
- Menara meru, pegunungan berkabut, langit kelabu mendung.
- Arena tidak boleh berubah menjadi halaman pura lain, takhta tidak boleh pindah ke pit, dan arsitektur tidak boleh drift selama klip berjalan.

### Pit, penjaga, dan kerumunan

- Di dalam pit hanya boleh ada **tepat dua ayam yang beradu sengit** dan penjaga bertombak beruniform di perimeter.
- Tidak ada handler, warga, laki-laki jongkok, atau laki-laki non-penjaga di dalam pit pada frame mana pun.
- Penonton tetap di luar langkan batu. Tangan boleh melewati langkan, badan tidak masuk pit.
- Penjaga hanya menjaga di posnya. Mereka tidak ikut bertarung, tidak menyentuh ayam, dan tidak menyentuh koin.
- Mayoritas warga fokus ke sabung ayam, bukan ke penderitaan petani.
- Hanya sedikit warga dekat yang bersimpati. Sisanya sibuk menonton, menghindar, menunduk, atau takut menunjukkan belas kasih karena takut dihukum Raja.
- Setiap warga punya aktivitas dan ekspresi sendiri. Reaksi harus staggered/asimetris, bukan semua berteriak atau menunjuk bersamaan.

### Gender, taruhan, dan ekspresi

- **Laki-laki mendominasi taruhan.** Hanya laki-laki yang melempar, menumpuk, menggeser, dan menghitung koin.
- Sekitar 70% aksi koin berasal dari barisan depan. Laki-laki barisan belakang boleh melempar, tetapi jarang: hanya 2–3 orang, masing-masing sekali.
- **Perempuan tidak pernah melempar atau menyentuh koin, tidak menunjuk agresif, tidak meraih ke pit, dan tidak berteriak**, termasuk perempuan di background.
- Penonton boleh takut, grogi, excited, tertawa, dan panik, tetapi **laki-laki lebih ekspresif daripada perempuan**.
- Laki-laki: berteriak dengan tangan terangkat, tertawa/mengejek/menunjuk, panik mengusap wajah, menggigit buku jari, menghitung koin cemas, berdebat, pengamat dingin, orang tua tenang.
- Perempuan: emosi ada tetapi tertahan dan gesturnya kecil, misalnya menutup mulut dengan selendang, memeluk keranjang/kamen, senyum excited sambil tetap duduk, tertawa berbisik, memegang lengan suami dengan khawatir, menunduk saat ayam clash, mengipas pelan.

### Proporsi koin dan lontar

- Jumlah koin yang dilempar harus sama dengan jumlah koin yang masuk/mendarat. Koin tidak boleh beranak, membelah, muncul dari udara, hujan koin, atau membentuk tumpukan sendiri di pit.
- Target Klip 5: hanya ±6–8 koin terbang selama 10 detik.
- Satu tangan melepas tepat satu koin; koin yang sama mengikuti satu busur, mendarat sekali di tepi pit/langkan, lalu diam.
- Tumpukan koin di langkan hanya boleh bertambah oleh koin yang terlihat dilempar dan mendarat di sana.
- Mayoritas aksi taruhan adalah menumpuk, menggeser, dan menghitung kepeng di langkan batu.
- Hanya kepeng perunggu kuno dan bungkusan kain. Tidak ada slip kertas atau uang kertas.
- **Surat tanah harus terbaca sebagai lembaran lontar yang digulung**: permukaan lembaran halus berlapis, ujung spiral gulungan terlihat, tali pengikat di tengah. Bukan bundel jerami, daun pisang, atau paket makanan.
- Satu lontar per orang, tidak beranak dan tidak berubah bentuk. Arah serah terima harus jelas.

### Kamera untuk klip baru

- Kamera terkunci pada komposisi start frame, hanya push-in sangat pelan.
- Tidak ada orbit, close-up mendadak, pan ke kerumunan/takhta, tilt, atau perubahan angle yang membuat arena drift.
- Foreground, pit, dan background penting harus tetap terbaca sesuai start frame.

---

## 3. Status dan brief tiap klip

### Klip 1 — The Grand Luxury Kingdom

- Status: **sudah ada**.
- File sumber yang pernah di-upload: video 3840×2160, 24fps, 10 detik, ada audio bawaan.
- Isi: aerial glide kerajaan Bali menuju Bancingah.
- Trim versi stitching awal: `4.0–9.75`.
- Untuk extended: pakai trim lebih panjang sesuai ritme final, mute audio bawaan, grade slate-grey.

### Klip 2 — The Spectacle & Hidden Tyranny at Bancingah

- Status: **sudah ada**.
- File sumber: 3840×2160, 24fps, 10 detik, ada audio bawaan.
- Isi: crane dive masuk arena Bancingah menuju Raja di takhta.
- Trim versi stitching awal: `1.5–8.5`.
- Untuk extended: pakai trim lebih panjang, mute audio bawaan, kurangi merah/oranye hangat agar match Klip 4.

### Klip 3 — The Iron-Beaked Rooster

- Status: **sudah ada**.
- File sumber: 3840×2160, 24fps, 10 detik, ada audio bawaan.
- Isi: ayam hitam raksasa paruh besi, sayap mengembang, taji terlihat, menerjang ke kamera dengan debu.
- Trim versi stitching awal: `4.2–9.37`.
- QC tetap: paruh besi dan taji baja di kaki kanan tidak boleh morphing.

### Klip 4 — The Cruel Price

- Status: **ACC, jangan generate ulang kecuali ada keputusan baru**.
- Start frame final: `ASSET_D6_PETANI_SURAT_START_FRAME.jpg`.
- Full: `HOOK_CLIP_04_CRUEL_PRICE_REVISED_V3.mp4`, 10 detik, 1248×704, 24fps, ada audio bawaan.
- Trim edit: `HOOK_CLIP_04_CRUEL_PRICE_REVISED_V3_trim7.5s_mute.mp4`, 7,5 detik, tanpa audio, desaturasi slate-grey.
- Export: `HOOK_CLIP_04_CRUEL_PRICE_FINAL_4K60.mp4`, 7,5 detik, 3840×2160, 60fps, tanpa audio, upscale + interpolasi.
- Aksi terkunci:
  - Petani enggan dan sedikit menentang saat surat tanahnya diambil paksa.
  - Penjaga emosi dan menghempaskan/mendorong tangan petani sampai genggamannya lepas. Bukan tamparan wajah dan bukan perkelahian umum.
  - Penjaga pergi membawa lontar, petani tertinggal tertunduk dengan tangan kosong.
  - Di background pit tepat dua ayam beradu sengit, penjaga hanya menjaga.
  - Mayoritas warga fokus ke sabung ayam. Hanya beberapa yang bersimpati. Buffer akhir tidak fokus ke reaksi warga; kehidupan arena berjalan going with the flow.
- Riwayat penolakan penting: take awal pernah membalik arah serah terima lontar, ada perempuan memakai udeng, dan arena tidak match `ASSET_B_BANCINGAH`. V3 adalah versi yang lolos semua koreksi itu.

### Klip 5 — The Wager

- Status: **belum ACC, V4 menunggu kuota video**.
- Start frame terkunci: `ASSET_E4_TARUHAN_START_FRAME.jpg`, dibuat langsung dari background persis `ASSET_B_BANCINGAH.jpeg`.
- Target: generate 10 detik, trim ±8 detik, mute, grade slate-grey.
- Isi: tangan dan taruhan laki-laki di foreground, tepat dua ayam beradu sengit di pit, kerumunan fokus ke pit, Raja duduk jauh di takhta.
- Riwayat:
  - V1 ditolak karena perilaku kerumunan terlalu seragam dan perempuan terlalu agresif dalam taruhan/cheering.
  - V2 ditolak karena masih ada handler di pit dan proporsi koin belum aman.
  - V3 ditolak/tidak layak karena kamera meninggalkan komposisi start frame, arena drift, penjaga kehilangan uniform gelap, tumpukan koin muncul di pit, slip mirip kertas muncul di langkan, beberapa perempuan menunjuk/berteriak, dan ada teks kecil di pojok.
- Syarat V4:
  - Kamera terkunci komposisi E4, push-in sangat pelan saja.
  - Background persis ASSET_B sepanjang klip.
  - Pit steril: hanya dua ayam + penjaga beruniform perimeter.
  - Penjaga mempertahankan uniform gelap, tombak, dan pos.
  - Laki-laki depan mendominasi koin; hanya dua laki-laki belakang melempar sekali masing-masing.
  - Total ±6–8 koin terbang; satu lepas = satu busur = satu mendarat.
  - Tidak ada tumpukan koin di pit, slip kertas, atau uang kertas.
  - Laki-laki lebih ekspresif; perempuan tertahan termasuk background, sanggul tanpa udeng, tidak melempar/menyentuh/menunjuk/berteriak.
  - Raja diam di takhta.
  - Nol dialog, VO, teks, watermark, logo, objek modern.
- QC wajib: contact sheet awal/tengah/akhir, hitung koin yang dilepas vs mendarat, cek pojok frame untuk teks, cek uniform penjaga, cek perempuan background, cek arena tidak drift.

### Klip 6 — The Queue

- Status: **start frame siap, video menunggu kuota**.
- Start frame: `ASSET_F2_ANTREAN_START_FRAME.jpg`.
- Target: generate 10 detik, trim ±8 detik, mute, grade slate-grey.
- Komposisi: antrean warga di luar langkan batu menyerahkan lontar gulungan ke penjaga; petani tua foreground memeluk lontarnya erat; perempuan sanggul tertahan; penjaga beruniform; dua ayam beradu di pit jauh; kerumunan galeri mengabaikan antrean.
- Gerakan:
  - Kamera push-in/dolly sangat pelan menyusuri antrean dan berhenti di petani tua.
  - Antrean maju selangkah demi selangkah secara asimetris.
  - Satu warga menyerahkan lontar lalu pergi tangan kosong menunduk.
  - Warga lain berbisik, menggigit bibir, menatap kosong, satu laki-laki berdebat pelan dengan penjaga.
  - Petani tua makin erat memeluk lontarnya, enggan dan takut. Lontarnya **tidak berpindah tangan di klip ini** karena perampasan terjadi di Klip 4.
  - Perempuan tertahan memegang keranjang/bungkusan, menutup mulut, atau menunduk.
  - Laki-laki lebih ekspresif tetapi tertekan takut. Tidak ada cheering dan tidak ada koin terbang.
- Mood sunyi menindas. Di editing, musik drop-out total pada beat ini; hanya gesekan lontar, langkah, dan kerumunan jauh yang acuh.
- QC: lontar terbaca sebagai lembaran digulung dengan spiral dan tali, satu per orang, tidak beranak, serah terima satu arah warga → penjaga, pit steril, uniform penjaga konsisten.

### Klip 7 — The King's Smile

- Status: **start frame G4 diterima, video menunggu kuota**.
- Start frame: `ASSET_G4_RAJA_START_FRAME.jpg`.
- Referensi pemeran: `pemeran_raja_surakrama.jpeg`.
- Target: generate 10 detik, trim ±5 detik, mute, grade slate-grey.
- Komposisi: Raja medium close-up di takhta emas, tedung kuning di belakang, pengawal soft focus, asap obor, foreground blur tangan laki-laki menuang kepeng.
- **Tanpa mahkota/headpiece/udeng.** Rambut asli pemeran terlihat penuh.
- Detail pemeran yang harus dijaga:
  - Wajah sangat bulat dan lebar, muda, dahi rendah tertutup poni.
  - Alis hitam tebal dan rendah, dekat ke mata.
  - Mata cokelat sempit tersenyum dengan lipatan bawah mata.
  - Hidung lebar dan datar, lubang hidung lebar, ujung membulat.
  - Pipi sangat penuh dan tinggi, lipatan senyum dalam.
  - Senyum lebar bibir tertutup, bibir bawah penuh, dagu kecil membulat, jawline lembut dengan sedikit fullness di bawah dagu.
  - Leher pendek tebal, kulit warm light-medium.
  - Rambut hitam sangat tebal, bergelombang, bervolume tinggi, poni jatuh ke dahi, sisi penuh menutup telinga atas.
  - Bahu lebar menurun, torso dan lengan berisi, duduk berat di takhta. Jangan dibuat ramping, lebih tua, rahang tajam, mata besar, hidung sempit, atau dibeautify.
- Gerakan:
  - Kamera hampir statis, push-in sangat pelan ke wajah Raja. Ini satu-satunya beat nyaris diam.
  - Senyum tipis mengancam, mata menatap turun ke pit, jari telunjuk mengetuk sandaran takhta pelan berirama, kepala miring sedikit.
  - Raja tidak berdiri, tidak bicara, tidak gestur besar.
  - Foreground tangan laki-laki menuang kepeng; aliran koin seimbang, koin mendarat dan diam, tidak beranak, tidak ada kertas.
  - Asap melintasi frame, api menari, tedung/spanduk bergerak pelan, pengawal diam.
- QC: kemiripan wajah/proporsi pemeran, rambut tanpa mahkota, jari dan koin tidak morphing, takhta/tedung konsisten.

### Scene makam Bagus

- Status: **footage ada, belum conform/grade final**.
- File: `.mov`, 7,87 detik, 3840×2160, 60fps, HEVC, AAC stereo 44,1kHz.
- Isi dan urutan:
  - 0,0–1,2 detik: Bagus berlutut/duduk di kiri frame, udeng hitam-emas, kaos putih, kamen coklat, saput poleng, keris di tangan kanan dekat pinggang, tiket di tangan kiri, menengadah ke kanan frame.
  - 1,2–3,5 detik: menunduk ke makam, batu makam kecil terlihat dekat bawah frame.
  - 3,5–5,8 detik: berdiri sambil tetap memegang keris dan tiket, berjalan ke arah/melewati kamera.
  - 5,8–7,9 detik: Bagus keluar di bawah frame, kamera menahan rumput kosong ±2 detik.
- PR:
  - [ ] Cek audio awal untuk suara arahan sebelum memutuskan trim.
  - [ ] Conform 60 → 24fps halus.
  - [ ] Grade slate-grey tanpa mematikan present day sepenuhnya.
  - [ ] Pertahankan kamera statis; keheningan setelah hook epik adalah pattern interrupt terakhir.
  - [ ] Title card, bila dipakai, di atas rumput kosong, bukan di atas wajah Bagus.

---

## 4. Voice over

### Naskah dasar dari plan awal

```text
Di bawah langit kerajaan yang kelabu... tidak ada tempat yang lebih ditakuti sekaligus dipuja, selain gelanggang agung milik Raja Surakrama.

Orang-orang menyebutnya... Bancingah.

Namun... bagi mereka yang telah kehilangan tanah, harga diri, dan keluarga... tempat itu adalah sebuah sangkar raksasa yang mematikan.
```

### Usulan baris tambahan untuk extension

```text
Di sana, keberuntungan dipertaruhkan... dan kekalahan dibayar dengan segalanya.
```

Status: **belum ACC**. Rencana penempatan: akhir beat taruhan Klip 5, sebelum beat antrean yang sunyi.

### Larangan VO

- Jangan pakai “Dan utang itu... diwariskan.”
- Jangan menyiratkan petani adalah ayah/leluhur/keluarga Bagus.
- VO berakhir pada “…sangkar raksasa yang mematikan”, lalu hening masuk ambience makam.
- Tidak ada VO di atas scene makam.

### Arahan suara

- Wanita dewasa 28–40 tahun, alto/rendah, hangat tetapi dingin dan menghantui.
- Bahasa Indonesia baku agung, artikulasi jelas, tempo lambat terukur.
- Jeda dramatis pada elipsis, tekanan dingin pada “Bancingah” dan “sangkar raksasa yang mematikan”.
- Generate/rekam satu take utuh agar napas dan ritme konsisten, lalu edit timing per beat.
- Platform awal yang direncanakan: Google AI Studio. Jika diganti, catat alat dan lisensi/izin suara di dokumentasi AI.

---

## 5. Musik dan sound design

Audio ambience pada stitching 25 detik masih placeholder sintetis, bukan sound design final.

Arsitektur yang direncanakan:

- Kerajaan/arena masuk: gong rendah, drone, gender/metallophone gelap.
- Taruhan/ayam: kendang heartbeat tertahan ±65–70 BPM, kerumunan menjadi bagian ritme.
- Antrean Klip 6: **musik drop-out total**. Hanya gesekan lontar, langkah, dan kerumunan jauh yang acuh.
- Perampasan/Raja: drone rendah tunggal, rebab/strings tipis, bunyi kepeng terakhir.
- Transisi makam: crowd arena fade out, angin makam masuk sebagai J-cut, lalu hening dan langkah Bagus.
- Musik tidak kembali di scene makam.

Panduan mixing awal:

- VO paling depan, sekitar -6 sampai -3 dB.
- Musik sekitar -12 dB saat tanpa VO, turun ke -20 sampai -18 dB saat VO bicara.
- Aksen SFX penting -14 sampai -10 dB di jeda VO; ambience latar sekitar -24 dB.
- Pastikan dialog/VO jernih; musik mendukung emosi, bukan memaksa emosi.

Sumber audio harus bebas royalti atau orisinal. Catat lisensi tiap track/SFX untuk kredit dan dokumentasi.

---

## 6. Editing, transisi, dan finishing

- Master timeline 3840×2160, 24fps.
- Klip generate native 1248×704/24fps di-upscale di timeline. Jangan mengklaim detail native 4K.
- Untuk Klip 4 di master 24fps, pakai native trim 24fps, bukan decimasi export 60fps.
- Cut on motion. Hindari freeze frame dan dissolve panjang, kecuali dissolve mirror petani → Bagus ±12 frame.
- Color match semua klip ke grade slate-grey Klip 4.
- Grain dan vignette ringan seragam untuk menyatukan footage AI dan live-action.
- Mute semua audio bawaan klip generate.
- QC transisi dalam gerakan penuh, bukan hanya pause di tengah fade.
- Ekspor preview 1080p untuk review sebelum master 4K24.
- Nama file final disarankan:
  - `HOOK_EP1_EXTENDED_PREVIEW_1080p.mp4`
  - `HOOK_EP1_EXTENDED_MASTER_4K24.mp4`

---

## 7. Inventaris file penting

Nama file di bawah adalah nama yang harus dicari/diserahkan saat handover. Path lokal tiap orang bisa berbeda, jadi jangan mengandalkan path absolut komputer lama.

### Aset referensi

- `ASSET_A_ISTANA.jpeg`
- `ASSET_B_BANCINGAH.jpeg`
- `ASSET_C_AYAM_HITAM.jpeg`
- `ASSET_D_PETANI_SURAT.jpeg`
- `pemeran_raja_surakrama.jpeg`

### Start frame terkunci

- `ASSET_D6_PETANI_SURAT_START_FRAME.jpg` — Klip 4 final.
- `ASSET_E4_TARUHAN_START_FRAME.jpg` — Klip 5 V4.
- `ASSET_F2_ANTREAN_START_FRAME.jpg` — Klip 6.
- `ASSET_G4_RAJA_START_FRAME.jpg` — Klip 7.

### Video yang sudah ada

- Klip 1 aerial kerajaan, 10 detik, 3840×2160/24fps.
- Klip 2 Bancingah crane dive, 10 detik, 3840×2160/24fps.
- Klip 3 ayam paruh besi, 10 detik, 3840×2160/24fps.
- `HOOK_CLIP_04_CRUEL_PRICE_REVISED_V3.mp4`
- `HOOK_CLIP_04_CRUEL_PRICE_REVISED_V3_trim7.5s_mute.mp4`
- `HOOK_CLIP_04_CRUEL_PRICE_FINAL_4K60.mp4`
- `HOOK_EP1_STITCHED_4K24.mp4` — versi 25 detik, superseded.
- `HOOK_EP1_STITCHED_PREVIEW_1080p.mp4` — preview versi 25 detik.
- Scene makam Bagus `.mov`, 7,87 detik, 3840×2160/60fps.

### Take ditolak, jangan dipakai sebagai final

- Klip 5 V1, V2, dan V3 beserta trim-nya. Simpan hanya sebagai arsip QC bila diperlukan.
- Start frame Raja G2. Ditolak karena tidak mirip pemeran.
- Start frame Raja G3. Sudah digantikan G4 tanpa mahkota.
- Start frame antrean F versi awal. Sudah digantikan F2 karena lontar belum terbaca sebagai lembaran digulung.

### Dokumen pendukung

- `Hook_1_Production_Plan.md` — plan awal dan prompt Klip 1–4.
- `HOOK_STITCHING_PLAN.md` — stitching versi 25 detik.
- `HOOK_EXTENSION_PLAN.md` — rencana extension/bookend.
- `KLIP_05_REVISION_PLAN.md` — revisi perilaku kerumunan Klip 5.
- `KLIP_05_REVISION_V3_PLAN.md` — aturan pit steril/koin dan catatan V4.
- `KLIP_06_07_GENERATION_BRIEFS.md` — brief Klip 6–7.
- Dokumen ini — status handover terbaru.

---

## 8. Struktur folder yang disarankan di VS Code / drive tim

```text
I-Bagus-Diarsa-Sangkar-Surakrama/
  README.md
  docs/
    Hook_1_Production_Plan.md
    Hook_1_Production_Plan_UPDATED_2026-12-16.md
    HOOK_EXTENSION_PLAN.md
    HOOK_STITCHING_PLAN.md
    KLIP_05_REVISION_V3_PLAN.md
    KLIP_06_07_GENERATION_BRIEFS.md
  assets/
    reference/
      ASSET_A_ISTANA.jpeg
      ASSET_B_BANCINGAH.jpeg
      ASSET_C_AYAM_HITAM.jpeg
      ASSET_D_PETANI_SURAT.jpeg
      pemeran_raja_surakrama.jpeg
    start-frames/
      ASSET_D6_PETANI_SURAT_START_FRAME.jpg
      ASSET_E4_TARUHAN_START_FRAME.jpg
      ASSET_F2_ANTREAN_START_FRAME.jpg
      ASSET_G4_RAJA_START_FRAME.jpg
  video/
    hook-clips/
    grave-scene/
    previews/
    masters/
    rejected/
  audio/
    vo/
    music/
    sfx/
    licenses/
  edit/
    project-files/
    exports/
```

Jangan commit video master besar ke Git biasa. Simpan video di drive/storage tim dan catat link atau lokasi file di README. Git/VS Code cukup untuk dokumen, prompt, checklist, dan file proyek kecil bila ukurannya masuk akal.

---

## 9. Checklist handover ke teman

- [ ] Teman menerima dokumen ini.
- [ ] Teman menerima start frame E4, F2, G4 dan referensi ASSET_B serta foto pemeran Raja.
- [ ] Teman menerima Klip 1–4, scene makam, dan stitching 25 detik sebagai referensi.
- [ ] Teman paham Klip 4 sudah ACC dan tidak perlu generate ulang.
- [ ] Teman paham Klip 5 V1–V3 ditolak dan tidak boleh dipakai final.
- [ ] Teman paham petani bukan keluarga Bagus.
- [ ] Teman paham aturan udeng/sanggul, arena persis ASSET_B, pit steril, gender taruhan, dan proporsi koin/lontar.
- [ ] Tugas pertama yang aman dikerjakan tanpa kuota video: conform/grade scene makam atau finalisasi VO/timing.
- [ ] Tugas generate berikutnya: Klip 5 V4, lalu Klip 6, lalu Klip 7, satu per satu dengan QC dan ACC sebelum lanjut.
- [ ] Setiap take baru dicatat nama file, tanggal, start frame, status ACC/reject, dan alasan reject.
- [ ] Setiap perubahan keputusan kreatif dicatat di dokumen ini dengan tanggal, jangan hanya di chat.

---

## 10. Log keputusan

| Tanggal | Keputusan | Dampak |
|---|---|---|
| 16 Des 2026 | Klip 4 V3 ACC dan diekspor 4K60 | Klip 4 terkunci, tidak generate ulang |
| 16 Des 2026 | Stitching 4 klip 25 detik selesai | Menjadi referensi, belum final |
| 16 Des 2026 | Hook 25 detik dinilai terlalu pendek | Extension ±52 detik prequel + makam |
| 16 Des 2026 | Ending hook adalah prequel scene makam | Struktur bookend dan mirror shot |
| 16 Des 2026 | Petani bukan keluarga Bagus, hanya simbol korban | Baris VO warisan dibuang |
| 16 Des 2026 | Perempuan tidak boleh memakai udeng | Sanggul wajib untuk semua perempuan |
| 16 Des 2026 | Background harus persis ASSET_B | E4 dibuat langsung dari ASSET_B |
| 16 Des 2026 | Laki-laki mendominasi taruhan, perempuan tertahan | Aturan gender Klip 5 dan kerumunan |
| 16 Des 2026 | Pit hanya penjaga + dua ayam | Handler/warga dilarang di pit |
| 16 Des 2026 | Proporsi koin harus seimbang | ±6–8 koin terbang, satu lepas satu mendarat |
| 16 Des 2026 | Klip 5 V3 tidak layak | V4 wajib kamera terkunci dan QC ketat |
| 16 Des 2026 | Surat tanah harus terbaca sebagai lembaran digulung | Start frame Klip 6 menjadi F2 |
| 16 Des 2026 | Wajah Raja harus mengikuti pemeran asli, mahkota dilepas | Start frame Klip 7 menjadi G4 |
| 16 Des 2026 | Kuota video habis sampai reset 23 Des 13.31 WITA | Generate Klip 5 V4, 6, 7 ditunda; editing tetap jalan |

---

## 11. Dokumentasi AI dan etika

- Aset referensi awal dibuat dengan Nano Banana by Gemini dari prompt orisinal tim.
- Klip video dibuat dengan Muse AI dari aset referensi tim dan start frame yang disiapkan selama produksi.
- Start frame E4, F2, dan G4 disiapkan/direvisi selama sesi produksi 16 Desember 2026.
- Foto pemeran Raja dipakai sebagai referensi identitas untuk karakter yang memang diperankan orang tersebut. Pastikan izin pemakaian wajahnya untuk film dan materi promosi sudah jelas di tim.
- VO direncanakan memakai suara sintetis generatif atau rekaman manusia dengan izin. Jangan kloning suara individu tanpa izin.
- Musik/SFX harus orisinal, bebas royalti, atau berlisensi jelas. Catat sumber dan lisensinya.
- File upscale tidak boleh diklaim sebagai native 4K. Catat resolusi sumber dan proses upscale/interpolasi bila ditanya dosen atau juri.
