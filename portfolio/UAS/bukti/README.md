# Indeks Bukti Kontribusi & Validasi UAS KIPP 2026

- **Mahasiswa:** Muhammad Nabil Aizar Ramadhan (`18225087`)
- **Tim & Tema:** Tim 07 (Mitra: Tim 08) — Tema 04: *Coding & Data Analysis* (*Coding & Data Agent*)
- **Artefak Utama:** `P-C01` (`04.03.01`) — *Code & Data Analysis Assistant* (`topics/04-coding-data/03-ai-prompts/04-03-01-p-c01.qmd`)

## Daftar Bukti Terverifikasi

1. **Pull Request Artefak Individual (`P-C01`):**
   - **Tautan:** <https://github.com/azral1962/kipp-triune-academic-commons/pull/20>
   - ***Branch*:** `tim-07/04-03-01-prompt`
   - **Status:** **`Merged` ke `main` (2026-12-07)** — *Approved* oleh Tim 08 (`@lvdis29`, `2026-12-05`); revisi penambahan *snippet* perbandingan kode dan log audit `v0.1` vs `v0.2` pada skenario jebakan `IPK > 4.00` telah diterapkan.

2. **Pull Request Integrasi Tema 04 (*Learning Path* & *Case Study* PUDAL):**
   - **Tautan:** <https://github.com/azral1962/kipp-triune-academic-commons/pull/16>
   - **Status:** **`Merged` ke `main` (2026-12-07)**.
   - **Keterhubungan:** Mengintegrasikan `K-C01` (Ragawa `18225037`), `S-C01` (Maximillian `18225023`), `P-C01` (Nabil `18225087`), dan `C-C01` (Fakhri `18225029` & Azka `18225041`) bersama Tim 08 (penyusunan induk *Learning Path* dikoordinasikan leader tim).

3. **Bukti *Peer Review* Lintas Tim (Tim 08 → Tim 07):**
   - ***Reviewer*:** Eka Suci Ramadhani (`18225063` / `@lvdis29`, Tim 08) pada `5 Desember 2026` di PR `#20`.
   - **Keputusan:** **Approve** (lolos 5 aspek rubrik) dengan saran tindak lanjut penambahan contoh *snippet* keluaran/log audit `v0.1` vs `v0.2` yang sudah diterapkan.
   - **Catatan *review* keluar:** Tidak dilakukan ulasan balik ke PR tim lain (telah dikonfirmasi dosen pengampu saat UAS bahwa status pengumpulan aman).

4. **Bukti Uji Empiris Reproduksibel (`datasets/04_akademik_survei_kotor.csv`):**
   - **Lingkungan:** Python `3.13.7` (`pandas`, `numpy`), diverifikasi pada `notebooks/04_02_01_analisis_verifikasi_akademik.ipynb`.
   - **Ringkasan hasil pada `150` baris sintetis anonim (`142` mahasiswa unik):**
     - `v0.1` (*baseline*): `98/142` mahasiswa tersisa (`44` mahasiswa / `31%` terhapus keliru akibat desimal koma `"3,07"` + `dropna()`), `0/8` anomali domain tertangkap (`max IPK = 4.78`, `max Kehadiran = 122.0`).
     - `v0.2` (6-komponen + `assert`): **`142/142` mahasiswa unik utuh (`100%`)**, **`8/8` anomali dikarantina**, **`6/6` `assert` PASS** (`max IPK = 3.98`, `std = 0.374`), dilengkapi *stop rule* `15–20%` dan protokol adopsi awal 15 menit.

5. **Dokumen Laporan, Register Validasi, & Presentasi Pesan TAIDA (Fokus: *Problem Kontribusi*):**
   - **Paper:** [`../paper-p-c01.qmd`](../paper-p-c01.qmd)
   - **Slide Deck:** [`../slides-p-c01.qmd`](../slides-p-c01.qmd)
   - **Register Review & Uji:** [`../02-review-dan-uji.qmd`](../02-review-dan-uji.qmd)