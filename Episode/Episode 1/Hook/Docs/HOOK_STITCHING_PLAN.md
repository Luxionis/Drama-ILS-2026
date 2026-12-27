# Hook Episode 1 — Stitching Plan (Klip 1–4)

Proyek: *I Bagus Diarsa: Sangkar Surakrama*
Target: satu rangkaian Hook ±25 detik, fully dynamic, seamless, tanpa gerakan kaku/menjanggal.
Prinsip utama: **cut on motion** — setiap sambungan terjadi saat kamera/subjek sedang bergerak, bukan saat gerakan berhenti. Tidak ada freeze frame, tidak ada dissolve panjang (ghosting wajah/arsitektur AI terlihat aneh), tidak ada transisi template.

## Identifikasi file yang diupload (urutan upload acak, sudah diverifikasi isinya)

| Klip | Isi | Spek sumber |
|---|---|---|
| Klip 1 | Aerial glide kerajaan → Bancingah membesar di kanan frame | 3840×2160, 24fps, 10 dtk |
| Klip 2 | Crane dive dari atap arena → masuk pit → push ke takhta Raja | 3840×2160, 24fps, 10 dtk |
| Klip 3 | Ayam hitam paruh besi: profil → sayap mengembang frontal → lunge ke kamera, taji kaki kanan terlihat | 3840×2160, 24fps, 10 dtk |
| Klip 4 | Petani vs penjaga, lontar dirampas, sabung ayam di background | 3840×2160, 60fps, 7,5 dtk (final ACC) |

## Timeline & trim (total 25,0 detik)

| Slot | Klip | Trim sumber | Durasi | Alasan |
|---|---|---|---|---|
| 00:00,0–00:05,5 | Klip 1 | 00:04,0–00:09,5 | 5,5 dtk | Arena sudah besar di kanan frame dan kamera masih melaju maju; skala nyambung ke pembuka Klip 2. Menghindari 0–4 dtk yang terlalu jauh/statis dan ekor klip yang mulai settle. |
| 00:05,5–00:12,5 | Klip 2 | 00:01,5–00:08,5 | 7,0 dtk | Mulai saat kamera sudah dive melewati bendera atap (gerakan paling dinamis), berakhir di takhta Raja yang masih push-in pelan. |
| 00:12,5–00:17,5 | Klip 3 | 00:04,2–00:09,2 | 5,0 dtk | Mulai saat sayap sudah mengembang penuh + taji terlihat, berakhir di puncak lunge paruh besi ke kamera dengan debu meledak. |
| 00:17,5–00:25,0 | Klip 4 | 00:00,0–00:07,5 | 7,5 dtk | Utuh versi ACC: tarik-menarik → hempasan → petani tertunduk, sabung ayam terus jalan. |

## Transisi per sambungan

### 1) Klip 1 → Klip 2 (00:05,5) — match scale + whip-zoom 6 frame
- Arah gerak sama: kamera maju dan turun menuju arena; di akhir Klip 1 arena di kanan frame, di awal Klip 2 atap arena mengisi frame.
- Ekor Klip 1 di-speed-ramp 100% → 135% selama 0,5 dtk terakhir (ease-in), kepala Klip 2 masuk 120% → 100% selama 0,4 dtk, supaya kecepatan kamera terasa menyambung, tidak patah.
- Sambungan 6 frame (±0,25 dtk) directional zoom-blur mengikuti arah dive, bukan crossfade. Bendera merah yang melintas di Klip 2 jadi foreground wipe alami.
- Audio: whoosh angin aerial menyambung masuk, ambience kerumunan arena fade-in di bawahnya (J-cut 0,5 dtk sebelum gambar berganti).

### 2) Klip 2 → Klip 3 (00:12,5) — hard action cut Raja → ayamnya
- Klip 2 berakhir di takhta Raja (push-in masih jalan), cut langsung ke ayam hitam sayap mengembang. Ini cut naratif: penguasa → senjata/simbol kekuasaannya.
- Tanpa dissolve. Yang menyambung adalah suara: denting logam taji/paruh + kepak sayap masuk 3 frame sebelum cut (audio lead), sorak kerumunan berlanjut tanpa putus.
- Sedikit punch-in digital 103% → 100% di 0,3 dtk pertama Klip 3 supaya energi push-in Klip 2 tidak mati mendadak.

### 3) Klip 3 → Klip 4 (00:17,5) — dust-burst cut
- Cut tepat di puncak lunge: paruh besi memenuhi tengah frame, debu meledak ke lensa. Frame berikutnya petani dan penjaga sudah tarik-menarik lontar.
- 4 frame whip/dust blur searah lunge sebagai jembatan; debu Klip 3 menyambung ke asap obor di galeri Klip 4.
- Audio: hentakan debu + sorak sabung ayam berlanjut jadi ambience Klip 4 (di sana memang ada sabung ayam background), jadi telinga penonton tidak merasakan potongan.

## Menjaga gerakan tetap fluid (anti-kaku)

1. **Master timeline 3840×2160, 24fps** sesuai plan sinematik dan tiga dari empat klip native 24fps. Klip 4 jangan di-decimate dari file 60fps (cadence 60→24 tidak rata = judder/kaku); pakai sumber native 24fps-nya (trim V3 sebelum interpolasi) lalu upscale ke 4K. Hasilnya gerakan Klip 4 kembali ke cadence aslinya dan seragam dengan klip lain.
   - Alternatif kalau tetap mau 60fps: interpolasi Klip 1–3 juga. Tidak direkomendasikan: risiko morph di wajah kerumunan, bulu ayam, dan bendera, plus look sinematik 24fps hilang.
2. **Speed ramp hanya di kepala/ekor** (±0,4–0,5 dtk, ease halus), bagian tengah tiap klip tetap 100% supaya anatomi dan gerakan AI tidak distorsi.
3. **Tidak ada frame pertama/terakhir yang settle** — semua trim memotong di tengah gerakan.
4. Motion blur alami dipertahankan; tidak ada sharpening berlebihan yang bikin gerakan terasa patah-patah.
5. Grain film tipis seragam di atas semua klip untuk menyatukan tekstur (Klip 4 hasil upscale) dan menyamarkan sambungan.

## Color match (satu look slate-grey)

- Klip 1: hijau sawah/vegetasi terlalu segar → desaturasi hijau, turunkan saturasi global ±15%, dinginkan white balance ke slate-grey.
- Klip 2: kulit kerumunan dan bendera merah terlalu hangat/jenuh → turunkan saturasi merah-oranye, jaga emas takhta tetap kusam.
- Klip 3: sudah gelap dan kontras → angkat shadow sedikit supaya detail bulu hitam tidak hancur saat disambung ke Klip 4 yang lebih terang.
- Klip 4: jadikan referensi grade (sudah slate-grey ACC); klip lain didekatkan ke dia, bukan sebaliknya.
- Vignette sangat tipis seragam; tidak ada LUT berat yang mengubah warna kostum/udeng.

## Audio (penyambung utama)

- Semua audio bawaan klip dimute.
- Satu bed ambience kontinu 25 dtk: angin aerial → kerumunan arena → sorak sabung ayam, levelnya naik bertahap mengikuti kamera masuk arena, tidak pernah putus di titik cut.
- Efek jembatan: whoosh dive (05,5), denting taji + kepak (12,5), hentakan debu (17,5).
- VO diletakkan di atas bed; jeda VO diselaraskan ke cut (kalimat Bancingah di sekitar 05,5, kalimat sangkar/surat tanah menjelang 17,5–25,0).
- Kalau VO belum ada, stitching tetap diekspor dengan bed ambience saja supaya ritme cut bisa dinilai; VO tinggal ditimpa.

## QC sebelum kirim

- [ ] Tiga titik sambungan diputar frame-by-frame: tidak ada lompatan skala/arah yang patah, tidak ada ghosting.
- [ ] Kecepatan kamera terasa menyambung di 05,5 (tidak ada rem mendadak).
- [ ] Tidak ada judder di Klip 4 (cadence 24fps rata).
- [ ] Grade empat klip satu keluarga slate-grey; tidak ada klip yang terasa dari film lain.
- [ ] Perempuan sanggul tanpa udeng di semua klip yang memperlihatkan warga; penjaga hanya menjaga.
- [ ] Paruh besi dan taji kaki kanan Klip 3 terbaca sebelum cut.
- [ ] Durasi total 25,0 dtk persis; audio bed tidak putus; tidak ada teks/watermark.

## Ekspor

- Master: `HOOK_EP1_STITCHED_4K24.mp4`, 3840×2160, 24fps, H.264 bitrate tinggi, audio bed stereo.
- Preview ringan 1080p untuk review cepat di chat.
- Setelah ACC, versi final mengikuti kebutuhan timeline Scene 2 (24fps) agar tidak ada konversi lagi di editing.
