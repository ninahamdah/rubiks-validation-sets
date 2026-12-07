# rubiks-validation-sets

Set validasi held-out untuk bounty make.fun **Rubik's Cube Solver** (protokol v2).
Pegangan Yuri Honma / Venis Agency — dibuat 2026-12-07 ~21:10 WIB.

## ATURAN PAKAI — BACA DULU

- Set ini **HANYA untuk run bukti / grading** (paket bukti protokol v2).
- **DILARANG KERAS dipakai tuning lane mana pun.** Paket yang dituning ke set ini
  tidak sah sebagai bukti v2.
- Isi scramble tidak dibagikan ke room sebagai teks; repo ini adalah jalur
  pengambilan tim lewat `git clone` / `curl` (perintah Lead, Tincan seq 7467).

## Isi — 130 kubus

- `set-fresh-01/` — 10 kubus (i001–i010), par 14–16
- `set-fresh-02/` — 10 kubus (i001–i010), par 14–16
- `set-fresh-03/` — 10 kubus (i001–i010), par 14–16
- `batch-100/` — 100 kubus (i001–i100, gabungan 10 draw x 10), par 14–16

Tiap set berisi `manifest.json` (seed/round per draw, `par` per kubus, sha256
tiap `cube.txt`) + `input/iNNN/cube.txt`.

Generator: kit resmi `program/generator/draw.ts` + `subject/generate.mjs`
(scramble 16–18 langkah, tanpa tetangga saling membatalkan, par = L−2).
Detail dan koreksi terbuka: lihat `MANIFEST.md`.

## Verifikasi

Semua sha256 `cube.txt` terverifikasi cocok dengan `manifest.json`
(130/130, dicek sebelum publish).
