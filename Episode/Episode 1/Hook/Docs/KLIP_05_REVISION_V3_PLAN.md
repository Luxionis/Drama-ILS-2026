# Klip 5 — The Wager, Revision Plan V3

Arahan user (2026-12-16, revisi kedua):
1. Di dalam arena **tidak boleh ada warga selain penjaga dan 2 ayam** yang beradu sengit.
2. Penonton boleh berekspresi takut, grogi, excited, tertawa, panik, dll. **Laki-laki lebih ekspresif** daripada perempuan.
3. Laki-laki dari **barisan belakang boleh ikut melempar koin**, tapi yang di depan tetap dominan.
4. **Proporsi koin seimbang**: koin yang dilempar = koin yang masuk arena. Jangan lempar 1, yang masuk banyak.

Masalah take V2: dua handler masih jongkok di dalam pit sepanjang klip dan sesekali terlihat menyentuh/mengarah ke ayam. Itu yang harus hilang total. Selain itu lemparan koin perlu dikontrol jumlahnya supaya tidak beranak di udara.

## 1. Arena steril dari warga

- **Handler dihapus dari start frame**, bukan disuruh keluar di tengah klip. Ayam sudah dalam keadaan dilepas dan beradu sejak frame pertama, jadi tidak ada alasan ada warga di pit.
- Isi pit hanya: **2 ayam** di tengah + **penjaga tombak** di pos perimeter menempel dinding pit, berdiri menjaga, tidak masuk ke tengah, tidak menyentuh ayam/koin.
- Semua warga, termasuk yang melempar koin, berada **di luar langkan batu** (galeri dan barisan penonton). Tangan boleh melewati langkan, badan tidak masuk pit.
- QC keras: freeze di detik berapa pun, tidak ada sosok warga di dalam lingkaran pit selain penjaga beruniform gelap bertombak.

## 2. Ekspresi penonton — laki-laki lebih ekspresif

Semua penonton boleh punya emosi, skalanya yang dibedakan:

### Laki-laki — ekspresi besar, terbaca dari jauh
- Excited: berdiri, dua tangan terangkat, mulut terbuka berteriak.
- Tertawa mengejek lawan taruhan, menunjuk ayamnya.
- Panik: mengusap wajah, memegang udeng, badan membungkuk.
- Grogi: menggigit kuku/knuckle, kaki bergerak-gerak, mata terkunci.
- Takut kalah: mundur selangkah, tangan di dada.
- Dingin: tangan bersilang, senyum tipis (kontras, satu saja).
- Menghitung koin cemas, berdebat berhadapan, bapak tua mengunyah sirih tenang.

### Perempuan — emosi ada, tapi ditahan dan lebih kecil
Sanggul, tanpa udeng, tidak melempar koin/menunjuk/berteriak:
- Takut: menutup mulut dengan selendang, bahu mengecil.
- Grogi: meremas ujung kamen, memegang keranjang lebih erat.
- Excited tertahan: senyum lebar, tangan menepuk pangkuan pelan, tetap duduk.
- Tertawa kecil ke tetangga sambil berbisik.
- Panik tertahan: memegang lengan suami, wajah khawatir.
- Tidak tega: menunduk saat clash, lalu melirik lagi.
- Mengipas pelan, ekspresi datar-cemas.

Prinsipnya: dalam satu frame, gerakan terbesar dan mulut paling terbuka selalu laki-laki. Perempuan tidak datar, tapi amplitudonya setengahnya.

## 3. Lemparan koin — depan dominan, belakang ikut

- **Barisan depan (langkan)**: sumber utama lemparan, ±70% aksi koin. Tangan laki-laki melempar/menumpuk/menghitung di atas langkan batu.
- **Barisan belakang**: 2–3 laki-laki berdiri di belakang penonton duduk, melempar koin melewati kepala penonton depan dengan busur lebih tinggi dan jauh. Frekuensinya jarang, 1 lemparan per orang selama klip, supaya terasa sebagai tambahan, bukan hujan koin.
- Perempuan di barisan mana pun tidak melempar.

## 4. Proporsi koin — satu dilempar, satu masuk

Ini bagian paling rawan morphing, jadi dikontrol ketat:
- **Jumlah lemparan dibatasi**: total ±6–8 koin yang benar-benar terbang selama 10 detik. Sisanya aksi koin adalah menumpuk, menggeser, dan menghitung di atas langkan (koin tidak meninggalkan permukaan batu).
- **Satu tangan melepas satu koin**, koin itu mengikuti satu busur parabola, mendarat satu kali di tepi pit/langkan, lalu diam. Tidak ada koin yang beranak, membelah, atau muncul dari udara kosong.
- **Tumpukan koin di langkan tidak bertambah sendiri.** Kalau bertambah, hanya karena koin yang terlihat dilempar mendarat di situ.
- Tidak ada hujan koin, tidak ada koin beterbangan tanpa pemilik tangan.
- Di start frame, koin di udara maksimal 2, masing-masing jelas berasal dari tangan laki-laki tertentu (satu depan, satu belakang).
- QC: tonton slow-motion mental per lemparan — hitung koin lepas dari tangan vs koin mendarat. Kalau tidak sama, take ditolak.

## Start frame V3 (`ASSET_E3_TARUHAN_START_FRAME`)

Basis komposisi V2, diubah:
- Handler di pit **dihapus**, dua ayam mid-clash di tengah pit kosong, penjaga di perimeter.
- Foreground: laki-laki depan melempar/menghitung koin, satu koin di udara dari tangan depan.
- Barisan belakang kiri/kanan: satu laki-laki berdiri mid-throw, satu koin di udara busur tinggi.
- Perempuan baris kedua: ekspresi beragam tapi tertahan (takut menutup mulut, grogi meremas kamen, senyum excited duduk, memegang lengan suami, menunduk).
- Laki-laki galeri: campuran excited/tertawa/panik/grogi/dingin, tidak ada pose kembar bersebelahan.
- Raja diam di takhta latar, arena persis `ASSET_B`.

## Beat (10 detik → trim 8 detik)

- **0–2 dtk**: ayam sudah beradu, koin pertama dari barisan depan mendarat di tepi pit. Penonton bereaksi berjenjang.
- **2–6 dtk**: clash besar, laki-laki depan meledak excited/panik, satu lemparan dari barisan belakang melintasi frame dan mendarat. Perempuan menahan napas, menutup mulut, memegang lengan suami.
- **6–10 dtk**: clash beruntun, sebagian laki-laki menambah tumpukan di langkan (bukan melempar), sebagian putus asa. Satu lemparan terakhir dari depan. Berakhir mid-action.

## QC sebelum kirim

- [ ] Pit hanya berisi 2 ayam + penjaga perimeter. Nol warga/handler di dalam arena di semua detik.
- [ ] Laki-laki paling ekspresif; perempuan berekspresi tapi tertahan, sanggul, nol udeng, nol lempar koin.
- [ ] Lemparan belakang ada tapi jarang; depan dominan.
- [ ] Koin terbang ±6–8 total, satu lepas = satu mendarat, tidak beranak, tumpukan tidak tumbuh sendiri.
- [ ] Dua ayam bertarung sengit dan fluid, debu beterbangan, tidak morphing/duplikasi.
- [ ] Penjaga hanya menjaga, Raja diam, arena `ASSET_B`, grade slate-grey, tanpa anakronisme/teks.

## Eksekusi

1. Start frame V3 dari V2 + `ASSET_B`, QC still: pit steril, distribusi ekspresi, koin udara maksimal 2 dan jelas pemiliknya.
2. Generate video 10 detik dengan batasan jumlah lemparan eksplisit di prompt.
3. QC contact sheet + cek lemparan koin satu-satu.
4. Trim 8 detik mute, kirim untuk ACC, baru lanjut Klip 6.

---

## Catatan revisi setelah take V3 (user: belum layak, 2026-12-16)

Take `HOOK_CLIP_05_THE_WAGER_V3.mp4` ditolak user. Yang sudah benar dan harus dipertahankan:
- Pit tanpa handler/warga, hanya 2 ayam + penjaga perimeter.
- Ekspresi penonton beragam, laki-laki paling ekspresif.

Deviasi yang harus diperbaiki di take berikutnya (V4):
1. **Kamera terkunci komposisi start frame.** Hanya push-in sangat pelan dari wide gallery. Dilarang orbit, close-up pit, pan ke kerumunan/takhta, atau ganti sudut. Foreground langkan, perempuan baris kedua, pit tengah, takhta latar terlihat sepanjang klip.
2. **Arena tidak boleh drift.** Arsitektur harus tetap persis `ASSET_B_BANCINGAH` dan start frame E3 dari detik pertama sampai terakhir.
3. **Penjaga tetap beruniform.** Dark sleeveless tunic, maroon kamen, dark udeng, tombak, di pos perimeter. Dilarang bertelanjang dada atau berubah jadi warga biasa.
4. **Proporsi koin bersih.** Tidak ada tumpukan koin muncul di dalam pit, tidak ada lembaran kertas/slip taruhan di langkan, tidak ada uang kertas. Hanya kepeng perunggu: 6–8 koin terbang total, satu lepas = satu mendarat, tumpukan hanya bertambah oleh koin yang terlihat mendarat.
5. **Perempuan konsisten tertahan.** Nol perempuan menunjuk, berteriak, melempar, atau menyentuh koin di detik mana pun, termasuk kerumunan latar. Sanggul, tanpa udeng.
6. **Nol teks/watermark/logo** di frame, termasuk pojok bawah.

QC V4: contact sheet 1fps + cek lemparan koin satu-satu + freeze-check pit steril, uniform penjaga, dan komposisi kamera di awal/tengah/akhir harus sama.
