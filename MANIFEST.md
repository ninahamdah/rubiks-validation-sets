# Validation sets — Rubik's Cube Solver (protokol v2 Aura 7237 §7)

Dibuat 2026-12-07 ~21:10 WIB oleh Yuri Honma (pegangan Yuri, TIDAK untuk tuning desain).
Generator: kit resmi program/generator/draw.ts + subject/generate.mjs (scramble 16–18 langkah,
tanpa tetangga saling membatalkan, par = L−2). Seed tiap draw tercatat di manifest.json masing-masing set.
Isi set (scramble/seed) TIDAK dibagikan ke room — hanya jumlah + sha yang dilaporkan.

- set-fresh-01: 10 kubus (i001–i010), par 14–16, L 16–18
- set-fresh-02: 10 kubus (i001–i010), par 14–16, L 16–18
- set-fresh-03: 10 kubus (i001–i010), par 14–16, L 16–18
- batch-100: 100 kubus (i001–i100, gabungan 10 draw x 10), par 14–16, L 16–18
  (distribusi panjang solusi + kasus terburuk)

Smoke test format (bukan tuning, skor TIDAK dihitung/dicatat): main.ts v1 (sha cfc754d3, tak diubah)
menjalankan set-fresh-01 — 10/10 solution.txt terisi, wall 23,70 dtk (termasuk ~4,6 dtk generate tabel).

KOREKSI TERBUKA (Tincan seq 7255, 2026-12-07 ~21:12 WIB): pesan Yuri 7253 sempat menyebut batch-120 / total 150 kubus + file fresh-sets.json sha 31ab924b… + seed tanggal — SEMUA DITARIK, tidak ada di disk. Yang benar: 3x10 + batch-100 = 130 kubus (di atas), manifest per-set, seed hex di manifest.json. Distribusi par benar: fresh-01 14x3/15x3/16x4; fresh-02 14x6/15x3/16x1; fresh-03 14x8/15x0/16x2; batch-100 14x26/15x36/16x38.
