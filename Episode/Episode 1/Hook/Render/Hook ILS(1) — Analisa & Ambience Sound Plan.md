# Analisa `Hook ILS(1).mp4` & Rancangan *Ambience Sound* (`00:38.0 – 00:52.96`)

**File Target:** [Hook ILS(1).mp4](file:///c:/Users/Acer/Documents/Universitas%20Udayana/Semester%203/Interpersonal%20and%20Life%20Skill/Drama/Episode/Episode%201/Hook/Render/Hook%20ILS%281%29.mp4)  
**Spesifikasi Teknis:** `1920×1080` (`16:9`) · `24.00 fps` · `HEVC` · Audio `AAC` (`-13.5 dBFS`, peak `0.0 dBFS`) · Durasi **`52.96 detik`** (`1.271` frame) · Ukuran `~52.5 MB` (`55,023,284 bytes`)  
**Metode Audit:** `rea-video` (`decompose` + `rhythm` + pengukuran RMS audio per `0.5s`) + *review visual frame-by-frame* & *review audio langsung* (`24 Desember 2026`)  
**Acuan:** [Hook 1 Production Plan.md](file:///c:/Users/Acer/Documents/Universitas%20Udayana/Semester%203/Interpersonal%20and%20Life%20Skill/Drama/Episode/Episode%201/Hook/Hook%201%20Production%20Plan.md)

---

## 1. Ringkasan Klasifikasi & Struktur Video Aktual (`9 Shot`)

> [!NOTE]
> **Koreksi Review Visual atas Deteksi Offline `rea-video`:** Karena dijalankan tanpa VLM, detektor statistik piksel `rea-video` sempat menebak `80%` *live-action*. Setelah inspeksi langsung seluruh frame tiap *shot*, **seluruh segmen `#2–#8` adalah AI Generated (`Muse AI`)** yang dijahit dengan transisi editor (`#1` bukaan *slit wipe*, `#9` potong/fade ke hitam), dan **tidak ada teks/stiker overlay** *(hasil RapidOCR `"x"`, `"江"`, `"星"`, `"4"`, `"M"` adalah false positive dari tekstur api, batu, dan bulu)*.

| Shot | Timecode | Frame (`24fps`) | Isi Visual & Transisi | VO Aktual di Track Audio | Catatan Audio Saat Ini |
|---:|---|---|---|---|---|
| **#1** | `00:00.00 – 00:00.54` | `@0 – @12` | Efek bukaan *horizontal slit wipe* dari hitam menuju lanskap | `00:00.0` VO mulai: *"Di bawah langit..."* | Musik belum masuk |
| **#2** | `00:00.54 – 00:10.00` | `@13 – @239` | *Aerial* kerajaan megah Bali (`Klip 1`), diakhiri kilatan cahaya oranye terang di `~00:10.0` | *"...kerajaan yang kelabu, tidak ada tempat yang lebih ditakuti sekaligus dipuja, selain gelanggang agung milik Raja Surakrama."* | Musik masuk di `~03.5s` |
| **#3** | `00:10.00 – 00:20.00` | `@240 – @479` | Transisi cahaya api → masuk interior *Bancingah* (`Klip 2`, dari balik bahu warga ke pit & takhta Raja) | `11.3–14.0s`: *"Orang-orang menyebutnya... Bancingah."* | Musik jeda `10.2–14.8s`, lalu lanjut |
| **#4** | `00:20.00 – 00:26.79` | `@480 – @642` | *Wide shot Bancingah* 2 ayam beradu di pit + penjaga + rakyat (`Klip 5` / arena) | `19.8–26.8s`: *"Di sana, keberuntungan dipertaruhkan, dan kekalahan dibayar dengan segalanya."* | Musik & *drone* berjalan stabil |
| **#5** | `00:26.79 – 00:33.63` | `@643 – @806` | Transisi *chromatic glitch/dissolve* → *medium close-up* kakek di galeri + 2 ayam di pit | `26.8–32.2s`: *"Namun, bagi mereka yang telah kehilangan tanah, harga diri, dan keluarga..."* | Musik & *drone* masih menerus |
| **#6** | `00:33.63 – 00:38.08` | `@807 – @913` | Antrean penyerahan *lontar* (`Klip 6`) → *fade to black* di `38.0–38.1s` | `35.3–38.8s`: *"...tempat itu adalah sebuah sangkar raksasa yang mematikan."* | Kalimat selesai di `~39.5s` |
| **#7** | `00:38.08 – 00:43.08` | `@914 – @1033` | **Raja Surakrama di takhta (`Klip 7`)** muncul dari gelap (`38.1–39.3s`), senyum tipis, mengetuk sandaran, tangan *foreground* menuang kepeng → **transisi *horizontal ripple/wave blur* (`42.80–43.10s`)** | *(Hening VO)* | **Drop level drastis ke `-30` s.d. `-34.7 dB` mulai `40.0s`** |
| **#8** | `00:43.08 – 00:52.63` | `@1034 – @1262` | **Ayam Hitam Sakti (`Klip 3`)** masuk dari kanan, berputar menghadap kamera, **membuka sayap & memamerkan taji baja (`46.0–47.0s`)**, lalu berlari/menerjang ke lensa penuh debu & bara (`47.5–52.6s`) | `48.5–52.0s`: ***"Lantas, sampai kapan kita harus menderita seperti ini?"*** | **`43.1–48.5s` masih kosong (`-33.8 dB`) tanpa SFX aksi/ambience pit!** |
| **#9** | `00:52.63 – 00:52.96` | `@1263 – @1271` | *Cut/fade* ke layar hitam (`0.33s`) | *(Hening VO)* | Ekor nada musik/dengung menutup |

---

## 2. Audit Kritis Detik Akhir & Transisi ke Ayam Hitam (`00:38.0 – 00:52.96`)

### A. Bukti Pengukuran Audio (Lubang "Kosong" `8,5 Detik`)
Hasil pengukuran RMS & Peak per `0.5 detik` dari audio aktual `Hook ILS(1).mp4`:

| Rentang Waktu | RMS Aktual | Peak | Kondisi di Video |
|---|---:|---:|---|
| `038.0s – 039.5s` | `-9.9` s.d. `-11.3 dB` | `0.0 dB` | Akhir VO *"...yang mematikan."* + denting musik |
| `039.5s – 040.0s` | `-18.6 dB` | `-3.9 dB` | Mulai turun ke jeda |
| **`040.0s – 048.5s`** | **`-30.2` s.d. `-34.7 dB`** | **`-18.6` s.d. `-26.2 dB`** | **8,5 detik penuh hampir hening** *(hanya pad/drone tipis)* padahal visual sedang transisi *ripple* ke Ayam Hitam, buka sayap, & *reveal* taji! |
| `048.5s – 052.0s` | `-10.3` s.d. `-20.2 dB` | `0.0 dB` | VO terakhir masuk (*"Lantas, sampai kapan..."*) |
| `052.0s – 053.0s` | `-12.7` s.d. `-16.6 dB` | `-1.1 dB` | Akhir terjangan ayam → hitam (belum ada *punch* penutup & *hard silence*) |

**Diagnosis:** Visual di `42.8–48.5s` sangat dramatis dan mengancam, tetapi tanpa *ambience* api/angin pit, suara kepakan sayap, hentakan cakar, dan denting logam taji, energi adegannya terasa "kempes" sebelum VO terakhir masuk.

### B. Audit Visual Transisi (`42.50s – 52.63s`)
1. **Titik Transisi `42.80s – 43.10s` (`#7 → #8`):**
   - Menggunakan efek *horizontal ripple/wave blur* (~`7–8 frame`). Secara gambar sudah menyambung mulus, namun **wajib diberi SFX *reverse-whoosh + sub-bass impact*** tepat di `42.95–43.00s` agar getaran visualnya terasa "menghantam".
2. **Pembentukan Aksi Ayam (`43.25s – 47.50s`):**
   - `43.25–44.15s`: Ayam masuk dari sisi kiri dalam siluet gelap lalu berputar memamerkan bulu hijau-biru & jengger merah (cocok untuk suara garukan cakar di tanah kering + *riser* ketegangan).
   - `46.00–47.00s`: Kedua sayap membentang lebar dan **bilah *taji* baja pada kaki kanan terlihat jelas di kiri bawah *frame*** — ini titik emas untuk **kepakan sayap berat + kilatan suara logam (*metallic scrape/ring*)**.
3. **Terjangan Akhir (`47.50s – 52.63s`):**
   - Ayam berlari lurus ke lensa dalam *slow-motion* dengan debu dan percikan bara api. Setelah VO selesai di `52.0s`, tersedia ruang `~0.6 detik` (`52.0–52.62s`) untuk *peak* geraman rendah + *beak snap*, lalu potong **hening total** di `52.62s`.

### C. Catatan Kontinuitas Minor (Untuk Verifikasi Tim)
1. **Baris VO Baru (`48.5–52.0s`):** Kalimat *"Lantas, sampai kapan kita harus menderita seperti ini?"* muncul di akhir video (belum tercatat di [Hook 1 Production Plan.md](file:///c:/Users/Acer/Documents/Universitas%20Udayana/Semester%203/Interpersonal%20and%20Life%20Skill/Drama/Episode/Episode%201/Hook/Hook%201%20Production%20Plan.md)). Pastikan ini memang final sebelum masuk `Scene 2` *(catatan: suara narator terdengar konsisten dengan VO wanita sebelumnya)*.
2. **Kostum Latar Belakang (`43.7–47.0s`):** Di latar belakang pit ayam terlihat prajurit bertelanjang dada (di aturan QC plan sebelumnya penjaga mengenakan tunik gelap). Masih aman karena latar agak buram (*shallow depth of field*), cukup dicatat bila ada QC ketat.

---

## 3. *Cue Sheet* & Rancangan *Ambience + SFX* (`00:38.0 – 00:52.96`)

Gunakan rancangan berlapis ini untuk mengisi kekosongan `8.5 detik` tanpa menabrak VO di `48.5–52.0s`:

| Timecode | Momen Visual | Layer 1: *Ambience* Ruang | Layer 2: *Foley & SFX* Presisi | Layer 3: *Underscore / Riser* | Target Level |
|---|---|---|---|---|---|
| **`00:38.5 – 00:42.8`** | Raja tersenyum tipis di takhta + *foreground* tangan menuang kepeng (`#7`) | • Desis api obor jarak dekat (*torch crackle*)<br>• Gumaman kerumunan arena yang teredam jauh (*low-pass filter `600 Hz`*) | • `39.5–41.5s`: Denting pelan **kepeng perunggu jatuh** di batu<br>• `41.0s & 41.7s`: Ketukan kuku/jari pelan di kayu sandaran takhta | Pertahankan *low drone* tipis (`-26 dB`) agar tetap dingin & mengancam | Ambience `-24 dB`<br>Foley `-18 dB` |
| **`00:42.8 – 00:43.2`** | **Transisi *horizontal ripple*** dari Takhta → Ayam Hitam | *(Crossfade cepat dari ruang takhta ke pit tanah)* | • `42.65–42.95s`: ***Reverse whoosh / breath suck***<br>• **`43.00s`:** **Dentuman *sub-bass hit* + *deep bronze gong* teredam** | Hentakan *sub-bass* menyatukan gelombang gambar | Puncak `-8 dB` |
| **`00:43.2 – 00:45.8`** | Ayam Hitam masuk & berputar menghadap kamera (`#8` awal) | • Angin rendah menyapu debu pit<br>• Letupan bara api (*ember crackle*) + gema arena batu | • `43.8s & 44.8s`: **Cakar berat menggaruk tanah kering & kerikil** | ***Low bowed cello / rebab tension riser*** naik perlahan dari `-28 dB` → `-18 dB` | Ambience `-20 dB`<br>Foley `-14 dB` |
| **`00:46.0 – 00:47.5`** | Sayap membentang penuh & **bilah taji baja terlihat** (`46.0–47.0s`) | Ambience angin pit ditahan konstan | • `46.0–47.2s`: **Kepakan sayap raksasa *slow-motion*** (suara *whoosh* bulu berat *low-mid*)<br>• **`46.3s`:** **Gesekan/kilatan bilah logam (*metallic blade ring/scrape*)** tepat saat taji tampak! | *Tension riser* terus menanjak hingga `-14 dB` | Sayap `-10 dB`<br>Logam `-12 dB` |
| **`00:47.5 – 00:52.2`** | Ayam berlari menerjang ke lensa + **VO masuk (`48.5–52.0s`)** | **Auto-Ducking:** Turunkan ambience angin & bara ke `-22 dB` saat VO bicara | • `48.0s & 49.2s`: **Hentakan langkah kaki berat berdebu** (*pitched-down thud*) di sela awal kata | Turunkan *drone* ke `-22 dB` agar VO *"Lantas, sampai kapan..."* jernih total | VO `-6 dB` s.d. `-3 dB`<br>Ambience `-22 dB` |
| **`00:52.0 – 00:52.96`** | Puncak paruh besi menerjang → potong hitam (`52.62s`) | Ambience naik singkat sepersekian detik lalu mati | • `52.15–52.55s`: **Kokok/geraman rendah (*pitched-down rooster snarl*) + *sharp metallic beak snap***<br>• **`52.62s`:** **Potong hening total (*hard silence cut*)** saat layar hitam! | *Decay* singkat atau putus serempak di `52.62s` untuk transisi dingin ke `Scene 2` | Puncak `-8 dB` → `0%` (*silence*) |

---

## 4. Kata Kunci Aset Audio Gratis (*CC0 / Bebas Royalti*)

Cari di **Pixabay Sound Effects**, **Freesound.org** *(filter `Creative Commons 0`)*, atau **YouTube Audio Library**:

- **Ambience Takhta & Pit:** `fire torch crackle loop`, `distant stadium crowd murmur` *(beri Low-Pass Filter agar terdengar teredam di balik tembok batu)*, `desert dusty wind low`
- **Transisi `42.8–43.1s`:** `reverse whoosh cinematic`, `cinematic sub bass impact`, `deep bronze gong hit`
- **Foley Raja & Kepeng (`39–42s`):** `bronze coins drop clink`, `finger tap wood`
- **Foley Ayam & Taji (`43.5–47.5s`):** `dirt gravel scrape`, `large bird wing flap slow`, `sword unsheathe metallic ring` *(turunkan pitch `-3` s.d. `-5` semitone agar berat & sinematik)*
- **Puncak Terjangan (`52.1–52.6s`):** `rooster crow` *(perlambat speed ke `0.6x–0.7x` & turunkan pitch `-6` semitone agar terdengar monster/kelam)*, `heavy thud dirt`
- **Musik *Tension Riser*:** `dark cello drone tension`, `ominous horror riser strings`

---

## 5. Checklist Mixing Cepat di Editor (`CapCut / Premiere / DaVinci`)

1. **Pisahkan 4 Track Audio:**
   - `Track 1`: VO & dialog utama (`-6 dB` s.d. `-3 dB`).
   - `Track 2`: *Ambience Bed* (`angin pit + bara api + crowd teredam`, dasar `-20 dB`, *duck* ke `-24 dB` saat VO bicara).
   - `Track 3`: SFX Aksen (`kepeng`, `whoosh + sub hit`, `kepakan sayap`, `logam taji`, `beak snap` di `-14 dB` s.d. `-8 dB`).
   - `Track 4`: *Tension Drone / Cello Riser* (`-26 dB` naik ke `-14 dB` di `46–48s`, lalu *duck* ke `-22 dB` di `48.5–52.0s`).
2. **Jangan Biarkan *Clipping*:** Pada track awal, *peak* audio sempat menyentuh `0.0 dB`. Pasang *Limiter* di master bus di `-1.5 dB` agar puncak dentuman `43.0s` & `52.3s` tetap bertenaga tanpa pecah.
3. **Jembatan ke `Scene 2`:** Manfaatkan *hard silence cut* di `52.62s` (`0.34 detik` layar hitam sebelum *cut*), lalu masukkan *ambience* angin dingin makam pelan dari `00:52.7` sebagai jembatan ke adegan Bagus di makam.
