# Hook Episode 1 — Extension Plan

Proyek: *I Bagus Diarsa: Sangkar Surakrama*
Basis: `Hook_1_Production_Plan.md` + stitching 25 detik yang sudah jadi (`HOOK_EP1_STITCHED_4K24.mp4`)

## Masalahnya

Untuk short film 3–4 menit, hook 25 detik memang terasa seperti trailer yang lewat begitu saja: kerajaan → arena → ayam → petani, semuanya bagus, tapi penonton belum sempat *peduli*. Belum ada taruhan yang terasa, belum ada manusia yang kalah selain satu petani, dan Raja Surakrama belum terasa sebagai antagonis yang aktif — dia baru duduk.

Tapi hook juga tidak boleh jadi film sendiri. Patokannya:

| Versi | Durasi hook | Porsi dari film 3,5 menit | Catatan |
|---|---|---|---|
| Sekarang | 25 dtk | ~12% | Terlalu pendek, terasa seperti intro logo |
| **Rekomendasi** | **±55 dtk** | **~26%** | Cukup untuk membangun dunia + taruhan + emosi, protagonis tetap muncul sebelum menit pertama |
| Maksimal | 75 dtk | ~36% | Hanya kalau Scene 2 dipersingkat; risiko penonton menunggu Bagus terlalu lama |

Catatan jujur: plan awal menargetkan masuk Scene 2 sebelum detik 30 (Golden Standard 04). Versi 55 detik melanggar target itu secara sadar. Kalau GS04 dinilai kaku oleh pengampu, pakai versi kompromi 40 detik (buang Beat 5 dan persingkat Beat 2). Plan di bawah adalah versi 55 detik.

## Prinsip perpanjangan

1. **Bukan memperlambat klip lama, tapi menambah beat cerita.** Slow-motion dan trim panjang dari klip yang sama akan terasa kaku — persis yang kita hindari di stitching.
2. **Setiap 7–9 detik ada pattern interrupt**: skala berubah (aerial → wajah → tangan → ayam), atau suara berubah (riuh → hening mendadak).
3. **Tiga pertanyaan dibuka, tidak dijawab**: Siapa yang menang? Siapa yang membayar? Apa hubungan tiket usang Bagus dengan semua ini?
4. **Raja harus melakukan sesuatu**, bukan hanya duduk: satu gestur kecil yang menunjukkan dia menikmati kekalahan rakyatnya.
5. **Petani diberi "sebelum" dan "sesudah"**: datang membawa lontar dengan harapan → antre → dirampas → berjalan keluar dengan tangan kosong. Emosi butuh busur, bukan satu momen.
6. Semua aturan terkunci dari revisi Klip 4 tetap berlaku: perempuan sanggul tanpa udeng, arena persis `ASSET_B_BANCINGAH`, penjaga hanya menjaga, warga fokus ke sabung ayam, gerakan dinamis-fluid, slate-grey, tanpa teks/dialog/anakronisme.

## Beat sheet rekomendasi — 55 detik

| Timecode | Beat | Visual | Sumber | VO / Audio |
|---|---|---|---|---|
| 00:00–00:07 | **1. Ilusi kemakmuran** | Aerial kerajaan, pasar, asap dapur, pancuran, jembatan lotus, Bancingah membesar | Klip 1, trim lebih panjang (2,0–9,0) | Gong rendah, angin. VO masuk di 00:03: *"Di bawah langit kerajaan yang kelabu..."* |
| 00:07–00:15 | **2. Masuk sangkar** | Crane dive melewati bendera ke dalam arena, push ke takhta Raja diapit tedung kuning | Klip 2, trim 1,0–9,0 | Riuh kerumunan naik. VO: *"...tidak ada tempat yang lebih ditakuti sekaligus dipuja, selain gelanggang agung milik Raja Surakrama."* |
| 00:15–00:23 | **3. Taruhannya** *(BARU)* | Tangan-tangan warga melempar keping/koin taruhan, handler melepas dua ayam, ayam bertarung sengit, kerumunan meledak | **Klip 5 baru** dari `ASSET_B` + start frame pit Klip 4 | Kendang jantung 65–70 BPM, sorak, kepak sayap. Tanpa VO — biarkan penonton merasakan candunya |
| 00:23–00:31 | **4. Senjata raja** | Ayam hitam paruh besi: sayap mengembang, taji kaki kanan berkilat, lunge ke kamera | Klip 3, trim 2,5–10,0 | Kokok pitched-down, gesekan logam. VO: *"Orang-orang menyebutnya... Bancingah."* Jeda 1 detik setelahnya |
| 00:31–00:39 | **5. Antrean yang kalah** *(BARU)* | Deretan petani/warga antre menyerahkan lontar dan barang berharga ke meja penjaga; petani tua kita maju selangkah, menggenggam lontarnya erat | **Klip 6 baru** dari `ASSET_D` + `ASSET_B` | Musik ritmis berhenti mendadak. Hanya gemerisik lontar, langkah kaki, sorak jauh yang tidak peduli |
| 00:39–00:47 | **6. Harga yang kejam** | Tarik-menarik, hempasan tangan penjaga, lontar dirampas, petani tertunduk; sabung ayam terus jalan di background | Klip 4 ACC, utuh 7,5 dtk + buffer asap | VO: *"Namun... bagi mereka yang telah kehilangan tanah, harga diri, dan keluarga..."* |
| 00:47–00:52 | **7. Raja menikmati** *(BARU, pendek)* | Close-up Raja: senyum tipis, jari mengetuk sandaran takhta mengikuti sorak; keping kemenangan dituang di meja taruhan di foreground buram | **Klip 7 baru** dari `ASSET_B` (crop takhta) | VO selesai: *"...tempat itu adalah sebuah sangkar raksasa yang mematikan."* Satu denting keping terakhir, lalu hening |
| 00:52–00:55 | **8. Jembatan ke Bagus** | Asap obor memenuhi frame → cross-dissolve ke makam; match cut objek: lontar yang dirampas → tiket sabung ayam usang di tangan Bagus | Buffer Klip 4 + `Scene 2.MOV` | J-cut angin makam + serangga senja. Gong decay habis |

Total: **55 detik**, masuk Scene 2 di ±00:55, Bagus sudah tampil penuh sebelum 01:00.

## Yang perlu digenerate baru (hanya 3 klip pendek)

Semua mengikuti pipeline yang sudah terbukti: start frame dari aset terkunci → generate 10 detik → trim → QC → stitching 4K24.

1. **Klip 5 — The Wager (taruhan & pertarungan)**
   - Start frame: pit `ASSET_B` dengan dua ayam mid-clash (basis `ASSET_D6` tanpa foreground petani), tangan warga di balustrade melempar keping taruhan.
   - Aksi: handler melepas ayam, dua ayam bertarung sengit dan fluid, debu beterbangan, warga fokus total ke pit, penjaga tombak hanya menjaga di perimeter.
   - Perempuan sanggul tanpa udeng. Trim 8 detik.

2. **Klip 6 — The Queue (antrean penyerahan)**
   - Start frame baru: antrean petani/warga earth-tone di galeri batu, masing-masing menggenggam lontar/bungkusan, meja penjaga di ujung; petani tua kita di depan antrean.
   - Aksi: antrean maju selangkah demi selangkah, kepala tertunduk, satu warga di depan menyerahkan lontar dan berjalan pergi dengan tangan kosong; kamera dolly pelan menyusuri antrean dan berhenti di petani kita yang menggenggam lontarnya makin erat. Ini "sebelum" yang membuat Klip 4 menyakitkan.
   - Trim 8 detik.

3. **Klip 7 — The King's Smile (5 detik saja)**
   - Start frame: crop takhta dari `ASSET_B`, Raja medium close-up diapit tedung kuning.
   - Aksi: hampir diam — senyum tipis perlahan, jari mengetuk, mata tidak berkedip menatap pit. Kontras ketenangan Raja vs kerumunan yang meledak adalah poinnya; ini satu-satunya beat yang boleh nyaris statis, dan justru karena itu terasa mengancam.
   - Trim 5 detik.

Klip 1–3 dipakai ulang dengan trim lebih panjang dari file 10 detik yang sudah ada — tidak perlu generate ulang. Klip 4 tetap versi ACC.

## VO versi extended

Struktur asli dipertahankan sebagai jangkar; tambahan hanya jeda dan satu kalimat jembatan di Beat 3/5 agar VO tidak menabrak momen tanpa kata:

```text
Di bawah langit kerajaan yang kelabu... tidak ada tempat yang lebih ditakuti sekaligus dipuja, selain gelanggang agung milik Raja Surakrama.

Di sana, keberuntungan dipertaruhkan... dan kekalahan dibayar dengan segalanya.

Orang-orang menyebutnya... Bancingah.

Namun... bagi mereka yang telah kehilangan tanah, harga diri, dan keluarga... tempat itu adalah sebuah sangkar raksasa yang mematikan.
```

Kalimat kedua diletakkan di akhir Beat 3 (taruhan), sebelum hening Beat 5. Durasi VO total ±30–35 detik tersebar di 55 detik, sisanya napas visual dan SFX — sesuai Golden Standard 12, musik dan VO tidak memaksa emosi.

## Musik & suara

Mengikuti arsitektur di plan awal, diperpanjang:
- Beat 1–2: gong rendah + drone + gender minor.
- Beat 3–4: kendang jantung 65–70 BPM naik, sorak kerumunan jadi instrumen.
- Beat 5: **drop-out total** — ini pattern interrupt terkuat di hook. Hening setelah riuh membuat antrean terasa seperti hukuman.
- Beat 6–7: satu drone + rebab/strings tipis, denting keping terakhir.
- Beat 8: fade ke ambience makam.

## Risiko & mitigasi

- **Protagonis telat muncul** → Bagus tampil sebelum 01:00 dan tiketnya jadi match cut penutup hook, jadi hook terasa *tentang dia* secara retroaktif.
- **Klip baru tidak match grade/arena** → start frame dari aset terkunci + QC yang sama seperti Klip 4 (udeng, arena, fluid, morph) sebelum stitching.
- **Hook terasa seperti film terpisah** → warna, grain, dan bed ambience yang sama dengan stitching sekarang; Scene 2 di-grade mendekat seperti panduan plan awal.
- **GS04 (masuk Scene 2 sebelum 00:30)** → versi kompromi 40 detik: buang Beat 5, Klip 5 dipersingkat jadi 5 detik, trim Klip 1–3 kembali ke durasi sekarang. Emosi berkurang, tapi struktur tetap utuh.

## Urutan eksekusi

1. Generate start frame Klip 5, 6, 7 → QC gambar dulu (murah, cepat).
2. Generate Klip 5, 6, 7 satu per satu → QC per klip seperti Klip 4.
3. Re-stitching 55 detik dari Klip 1–7 + bed ambience baru.
4. VO extended direkam/generate utuh satu take, diletakkan mengikuti beat sheet.
5. Jembatan asap → Scene 2 + color match makam.

---

## Revisi 2026-12-16 — Hook adalah prequel Scene makam (file .mov dari user)

User mengklarifikasi: rangkaian hook di detik-detik penghujung adalah **prequel** dari scene live-action yang diupload (Bagus di makam). File terverifikasi: **7,87 detik, 3840×2160, 60fps, HEVC, ada audio**.

Isi scene tersebut (high-angle statis di rumput hijau):
- **0,0–1,2 dtk:** Bagus berlutut/duduk di kiri frame, udeng hitam-emas, kaos putih, kamen coklat + saput poleng, tangan kanan memegang keris di pinggang, tangan kiri memegang tiket/kertas kecil. Ia menengadah ke kanan atas.
- **1,2–3,5 dtk:** Ia menundukkan kepala ke arah makam (batu gelap kecil di bawah frame), postur tertunduk.
- **3,5–5,8 dtk:** Ia bangkit berdiri, masih menggenggam keris dan tiket, berjalan ke arah kamera.
- **5,8–7,9 dtk:** Bagus keluar frame bawah; kamera menahan rumput kosong ±2 detik.

### Konsekuensi untuk struktur hook

Hook bukan lagi "intro dunia lalu masuk cerita", tapi **flashback/prequel yang menjelaskan kenapa Bagus berlutut di makam sambil memegang tiket**. Maka struktur terbaik adalah **bookend**:

1. **Hook prequel ±52 detik** (Beat 1–7 di atas, tanpa Beat 8 versi lama).
2. **Return ke masa kini ±8 detik**: scene makam diputar utuh sebagai payoff, bukan sekadar transisi.
3. Total pembuka film ±60 detik; Bagus tampil penuh dan mengambil keputusan (bangkit lalu pergi) sebelum menit pertama berakhir. Rumput kosong di akhir jadi ruang title card atau napas sebelum scene berikutnya.

### Mirror shot: prequel ↔ makam

Ini kunci emosinya — penonton harus merasakan masa lalu menimpa masa kini tanpa perlu dijelaskan:

| Prequel (hook) | Masa kini (makam) | Fungsi |
|---|---|---|
| Petani tertunduk di kiri foreground, tangan kosong setelah lontar dirampas (akhir Klip 4) | Bagus tertunduk di kiri frame, tangan kiri memegang tiket (1,2–3,5 dtk) | Postur dan posisi frame sama; yang berubah hanya isi tangannya: lontar hilang, tiket tersisa. Cross-dissolve 12 frame di postur tertunduk ini adalah transisi utama |
| Penjaga membawa lontar keluar frame kanan | Bagus bangkit dan berjalan keluar frame bawah | Dulu kekuasaan yang pergi membawa milik keluarga; sekarang Bagus yang pergi membawa tekad |
| Raja menatap turun ke pit, senyum tipis (Klip 7) | Bagus menengadah ke kanan atas (0,0–1,2 dtk) | Eyeline match lintas waktu: yang ditatap Raja dari atas, kini menatap balik dari bawah |
| Ayam paruh besi lunge ke kamera (Klip 3) | Tangan kanan Bagus menggenggam keris di pinggang sepanjang scene | Senjata raja vs keris warisan; motif bilah yang berlawanan |

### Urutan akhir yang direvisi

- **00:47–00:52 Klip 7 The King's Smile** seperti plan, VO berakhir *"...sangkar raksasa yang mematikan."*
- **00:52–00:55** Kembali sebentar ke petani tertunduk (buffer Klip 4) dalam hening; sorak arena memudar, angin makam masuk (J-cut).
- **00:55–01:03 Scene makam utuh**: dissolve di postur tertunduk → Bagus menengadah, menunduk, bangkit, berjalan keluar, rumput kosong ditahan. Tanpa VO. Musik tidak masuk lagi; hanya ambience makam dan langkah kaki.
- Title card (kalau ada) diletakkan di atas rumput kosong 2 detik terakhir, bukan di atas wajah Bagus.

**Dikonfirmasi user (2026-12-16): petani di Klip 4 bukan keluarga Bagus, ia simbol korban.** Maka baris warisan (*"Dan utang itu... diwariskan."*) **tidak dipakai**. Mirror shot petani → Bagus adalah cermin tematik, bukan hubungan darah: petani mewakili semua yang pernah dihancurkan sangkar, dan Bagus di makam adalah generasi berikutnya yang menghadapi sangkar yang sama. VO ditutup tanpa baris tambahan — setelah *"...sangkar raksasa yang mematikan."* biarkan hening dan ambience makam yang berbicara. Kalau tetap ingin satu baris penutup, arahnya ke sistem yang berlanjut, bukan warisan keluarga, misalnya: *"Dan sangkar itu... masih menunggu mangsa berikutnya."* Rekomendasi: tanpa baris tambahan, hening lebih kuat.

### Penyesuaian teknis scene makam

- **Framerate:** sumber 60fps, master 24fps. Jangan decimate mentah (judder saat Bagus bangkit/berjalan); pakai motion interpolation ke 24fps atau frame blending halus, lalu QC gerakan bangkitnya.
- **Grade:** hijau rumput dan kaos putih jauh lebih terang/jenuh dari hook. Turunkan exposure/highlight 15–25%, desaturasi hijau 20–30%, geser ke slate-grey dingin, grain seragam — sesuai panduan color-match plan awal. Kontrasnya jangan dihilangkan total: masa kini boleh terasa sedikit lebih hidup dari prequel yang kelabu, itu justru penanda waktu.
- **Audio:** audio scene kontinu (mean −33 dB), tidak ada hening bersih. Periksa apakah ada aba-aba/dialog di 1 detik pertama sebelum memutuskan trim; plan awal menyebut potong 0–1,2 dtk, tapi itu membuang momen Bagus menengadah yang penting untuk eyeline match. Kalau 1 detik pertama bersih, pertahankan utuh.
- **Kamera statis vs hook dinamis:** pertahankan. Setelah 52 detik gerakan kamera epik, diamnya kamera makam adalah pattern interrupt terakhir — penonton dipaksa duduk bersama Bagus.
