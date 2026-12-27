# Drama-ILS-2026

Proyek Film Pendek **I Bagus Diarsa: Sangkar Surakrama** (Mata Kuliah *Interpersonal and Life Skill*, Semester 3 — Universitas Udayana).

## Dokumen Utama
- [Context Window.md](Context%20Window.md) — Dokumen *handoff* proyek lintas sesi (aturan, progres, dan log keputusan).
- [Draft Drama ILS 2026.docx](Draft%20Drama%20ILS%202026.docx) — Naskah master (`E 3.1`, `E 3.2`, `E 3.3`).
- [Call Sheet Sesi 1.md](Call%20Sheet%20Sesi%201.md) — Jadwal & daftar properti syuting Sesi 1.
- [Episode/Episode 1/Hook/Hook 1 Production Plan.md](Episode/Episode%201/Hook/Hook%201%20Production%20Plan.md) — Rencana produksi master Hook 1 (`Bookend ±60 detik`), aturan QC, panduan audio/editing, dan arsip prompt.

## Struktur Folder
```text
Drama/
  Asset/
    Episode 1/
      ASSET_A_ISTANA.jpeg ... ASSET_D_PETANI_SURAT.jpeg
      Reference/pemeran_raja_surakrama.jpeg
      Start Frames/ASSET_{D6,E4,F2,G4}_*_START_FRAME.jpg
    Lukisan/
  Draft/
    Golden_Standard_Film_ILS.pdf
    Sinopsis Drama I BAGUS DIARSA SANGKAR SURAKRAMA.docx
  Episode/
    Episode 1/
      Hook/
        Hook 1 Production Plan.md
        Docs/         (catatan revisi & brief Klip 5-7)
        Render/       (KLIP 1-4, V3, & Stitching/)
        Old/          (arsip video 9:16 & snapshot plan lama)
      Raw Footage/    (Scene 2.MOV)
```

> **Catatan Git:** File `.mp4` di-ignore oleh `.gitignore` (`*.mp4`) agar video render besar tidak masuk ke repository Git; bagikan aset video melalui Drive tim.
