# Klip 5 — The Wager, Revision Plan

Arahan user (2026-12-16):
1. Yang dominan melempar uang koin taruhan adalah **bapak-bapak** — jiwa bertaruh dan ego berjudi laki-laki lebih tinggi.
2. Warga perempuan yang menonton pembawaannya **lebih tenang**.
3. Setiap warga punya **kesibukan dan ekspresi wajah masing-masing** — tidak seragam menyoraki atau melempar koin.

Masalah take sekarang: kerumunan terlalu kompak — hampir semua orang menunjuk, menyoraki, dan ikut melempar koin, termasuk perempuan di foreground kiri yang paling agresif. Hasilnya terasa seperti koreografi, bukan kerumunan manusia.

## Pembagian perilaku kerumunan (target di frame)

### Laki-laki — penggerak taruhan (±70% aksi)
Bukan semuanya berteriak. Bagi jadi beberapa tipe yang terbaca dalam satu frame:
- **Si penjudi ego**: berdiri, dada membusung, melempar koin dengan gerakan besar, menunjuk ayam pilihannya, tertawa/mengejek lawan taruhan.
- **Si penghitung**: duduk di langkan, kepala menunduk menghitung keping satu-satu, bibir bergerak, sesekali melirik pit dengan cemas.
- **Si berdebat**: dua laki-laki saling berhadapan, tangan bergerak-gerak berargumen soal taruhan, tidak melihat pit sesaat.
- **Si tegang**: menggigit kuku / mengusap wajah / memegang udengnya, mata terkunci ke ayam, badan membungkuk ke depan.
- **Si penonton dingin**: bersandar, tangan bersilang, senyum tipis, merasa sudah tahu siapa yang menang.
- **Si tua**: duduk tenang, mengunyah sirih, mengangguk-angguk pelan mengikuti pertarungan.

### Perempuan — tenang, beragam, tidak ikut melempar koin
Sanggul, kebaya/blus earth-tone, kamen, tanpa udeng. Aktivitasnya domestik dan emosional, bukan judi:
- Memegang keranjang anyaman / bungkusan kain di pangkuan, menonton dengan wajah datar-cemas.
- Berbisik ke perempuan di sebelahnya sambil menutup mulut dengan selendang.
- Memegang lengan suaminya yang sedang berteriak, ekspresi khawatir — kontras langsung dengan ego laki-laki di sebelahnya.
- Mengipas pelan dengan kipas anyaman, mata mengikuti ayam tanpa bersuara.
- Menunduk, tidak tega melihat saat ayam clash, lalu melirik lagi.
- Satu-dua tersenyum kecil / terhibur, tapi tetap duduk dan tidak mengangkat tangan.

### Yang tidak boleh terjadi lagi
- Perempuan melempar koin, menunjuk agresif, atau berteriak menyoraki.
- Semua kepala/tangan bergerak serempak mengikuti clash ayam.
- Semua wajah bermulut terbuka. Target: dalam satu frame hanya ±30% mulut terbuka.
- Kerumunan menatap kamera.

## Staging start frame V2 (`ASSET_E2_TARUHAN_START_FRAME`)

Komposisi sama seperti V1 (arena `ASSET_B`, pit tengah, takhta latar), yang diubah distribusi manusianya:
- **Foreground bawah**: tangan-tangan yang melempar/menumpuk koin semuanya tangan laki-laki (lengan berotot, sebagian dengan gelang tali), bapak-bapak berudeng di kiri dan kanan bawah frame. Tidak ada perempuan di baris paling depan langkan.
- **Baris kedua kiri**: dua perempuan sanggul duduk tenang — satu memegang keranjang, satu memegang lengan suaminya yang berdiri berteriak. Kontras ini jadi storytelling utama di foreground.
- **Galeri kiri-kanan**: campuran tipe laki-laki di atas, diselingi perempuan duduk berbisik/mengipas/menunduk. Tidak ada blok kerumunan yang pose-nya sama.
- **Pit**: dua ayam mid-clash, handler mundur di tepi, penjaga tombak hanya menjaga di perimeter.
- **Takhta**: Raja duduk diam di latar, tedung kuning, seperti sebelumnya.

## Prompt video — perubahan dari take sebelumnya

- Ganti instruksi kerumunan generik ("shouting, pointing, reacting") dengan **daftar perilaku per kelompok** di atas, eksplisit: *"only men throw coins; women never throw coins, never point, never shout"*.
- Tambahkan larangan sinkronisasi: *"no synchronized crowd movement, no uniform cheering; each person has an individual activity and facial expression; only about a third of mouths are open"*.
- Reaksi terhadap clash ayam dibuat **berjenjang**: laki-laki penjudi meledak duluan, penghitung menunduk, perempuan menahan napas/menunduk, penonton dingin tidak bergerak. Gelombang reaksi, bukan saklar on/off.
- Kamera, ayam, penjaga, Raja, arena, grade: sama seperti take sekarang yang sudah bagus.

## Beat (10 detik → trim 8 detik)

- **0–2 dtk**: koin terakhir dilempar bapak-bapak foreground, handler melepas ayam. Perempuan foreground sudah tenang sejak frame pertama.
- **2–6 dtk**: clash pertama; penjudi ego meledak, penghitung panik menghitung ulang, perempuan memegang lengan suami / menunduk.
- **6–10 dtk**: clash beruntun; sebagian laki-laki menambah taruhan, sebagian mulai putus asa (mengusap wajah, duduk lemas), perempuan tetap tenang — ada yang mulai berbisik. Berakhir mid-action untuk cut ke Klip 3.

## QC sebelum kirim

- [ ] Semua tangan pelempar koin adalah laki-laki; nol perempuan melempar/menunjuk/berteriak.
- [ ] Perempuan semua sanggul, pembawaan tenang, aktivitas beragam.
- [ ] Minimal 5 tipe perilaku laki-laki terbaca; tidak ada gerakan serempak.
- [ ] Hanya sebagian mulut terbuka; ekspresi wajah bervariasi.
- [ ] Dua ayam bertarung sengit dan fluid sepanjang klip, debu beterbangan.
- [ ] Penjaga hanya menjaga, Raja diam di takhta, arena persis `ASSET_B`.
- [ ] Grade slate-grey, tanpa anakronisme/teks/watermark.

## Eksekusi

1. Generate start frame V2 dari `ASSET_B` + start frame V1 sebagai referensi komposisi.
2. QC gambar: distribusi gender/perilaku harus sudah benar di still — kalau still-nya masih seragam, jangan lanjut ke video.
3. Generate video 10 detik, trim 8 detik mute, QC contact sheet.
4. Kirim trim + full untuk ACC, baru lanjut Klip 6.
