# Batch 3 Rename Execution Report

Tanggal: 2026-12-04. Scope disetujui: plan Work Mode batch 3 (F0-F4, F6),
rename-only 140 mapping dari `batch3-mapping-draft.md`. Executor: sesi
editorial batch atas dispatch controller.

## Status: DONE (gate PASS)

| Gate | Hasil | Bukti |
|---|---|---|
| `vdl validate .` | PASS | 369 files / 574 entities, nol error (baseline identik: 369/574) |
| Residual old ID | PASS | 141 old ID (B12 + C20 + D94 + E14 + 1 early) = 0 hit di semua `.vdl` |
| New ID declared | PASS | 141/141 new name ada decl-nya |
| Entity parity | PASS | 574 sebelum = 574 sesudah (rename tidak menambah/menghapus entity) |
| Render equivalence | PASS | `vdl compile .` 508 file output, diff MD5 **byte-identical** vs snapshot baseline `F:\vdl-baseline-dist-batch3` |
| Prose fidelity | PASS | Turunan dari byte-identical: tidak ada prose yang berubah |
| Commit | TIDAK DIJALANKAN | G4 tidak diberikan; working tree berisi 157 M / 25 D / 27 ?? |

## Yang dieksekusi

- **F1, artifacts (14)**: manusia-authorized-executor, threshold-10v,
  redirect-mechanism, fenomena-deteksi, masalah-translasi, protocol-stack,
  superiority-encoding, contrast-umar, firaun-diagnostik,
  authorized-exceptions-qadar, provisioning-rahim, tier-access-tidur,
  hewan-alam-non-user-node, structure-compassion. Termasuk file/folder moves
  (25 file) dan rewrite include parent.
- **F2, locator truncation (12)**: 4 revelation `qs-` kutipan + 8 hadits ke
  konvensi baru `revelation-hadits-<kitab>-<nomor>`.
- **F3, revelation commentary rename-only (20)**: prefix tetap
  `revelation-` sesuai G2 default (retype ditunda).
- **F4, passages distillation (94)**: 93 via mass pass + 1
  (`analogy-10v-definition`) dieksekusi lebih awal di pass E2 karena
  substring trap dengan nama artifact `the-10v-threshold`.

Draft mapping diperbarui selama eksekusi: +1 baris D yang tertinggal dari
versi TSV (`synthesis-ini-melengkapi-model-audit-di-14-3-final` →
`synthesis-dalih-invalid-issuance`), sehingga total D = 94.

## Deviasi prosedur (dicatat)

1. **`vdl rename` binary v0.1.0 tidak dipakai untuk eksekusi.** Probe
   dry-run/write di disposable copy menunjukkan: tool hanya rewrite decl +
   referensi; (a) TIDAK memindahkan file, (b) TIDAK rewrite package header
   passages sibling, (c) TIDAK rewrite import line di file entity sendiri,
   dan (d) MENOLAK bare reference di `includes [...]` parent ("cannot be
   rewritten ... rename it manually"), yang merupakan pola umum repo ini.
   Eksekusi memakai pola surgery batch 2 (audit grep per segmen, semua hit
   dikonfirmasi ID-context sebelum replace, lalu replace, lalu mv, lalu
   validate). Ini di luar kemampuan tool v2 yang dirujuk laporan batch 2;
   masukan untuk rename v3.
2. Compile canary dijalankan per fase (E, F2, F3, F4), bukan per pass:
   empat kali, semua zero-diff vs baseline.

## Temuan pre-existing (TIDAK disentuh, butuh keputusan owner)

1. **Filename-artifact mismatch (2)**, berasal dari commit 34d61e3:
   - `axiom/axiom-zero/mitsaq-alast/dzikr-re-acknowledgment-terhadap-record-yang-sama.vdl`
     mendeklarasikan `dzikr-re-acknowledgment` (nama file > ID).
   - `divine-alignment/secure-by-alignment/case-social-media/why-it-fails-on-aligned-kernel.vdl`
     mendeklarasikan `why-it-fails` (bagian dari duplikat F-item).
2. **Duplikat segment ID lintas package (3 grup)**: `revelation-qs-asy-syu-ara-26-88-89`
   (only-way-in vs maut-lock-in, dengan drift lafaz), `revelation-qs-az-zumar-39-42`
   (maut-final-commit vs tidur-suspension), `why-it-fails` ×2. Sudah
   didokumentasikan di section F draft mapping.

## Ditunda ke arc berikut (per plan)

- G2: retype revelation → synthesis untuk ±20 blok komentar (sub-batch
  konten, gate render label).
- G5: alias dalil (opsi hibrid/mekanis) - menunggu keputusan owner.
- F-items: merge `why-it-fails`, split multi-koordinat universal-inversion,
  konsolidasi duplikat revelation (gate sanad-auditor untuk lafaz 26:88-89),
  unifikasi konvensi koordinat revelation.
- G4: commit batch ini (working tree belum di-commit; 157 M / 25 D / 25 file
  baru hasil rename + dokumen plan).

## Delta arc kedua (keputusan owner 2026-12-04)

Owner approve lanjutan: pre-existing ikut pola baru, G4 commit gas, G5 alias
mekanis, G2 retype semua. Semua dieksekusi di arc yang sama.

### Pre-existing fix (2)

- `dzikr-re-acknowledgment-terhadap-record-yang-sama.vdl` → mv ke
  `dzikr-re-acknowledgment.vdl` (filename ikut decl; ID sudah conforming).
- Duplikat `why-it-fails` pecah jadi dua ID unik + filename match:
  `why-reward-fails` (case-reward-daawah) dan `why-social-fails`
  (case-social-media). Konsolidasi-dua-konteks (opsi merge) tidak diambil;
  kalau kelak mau merge, dua ID ini titik tempelnya.
- Duplikat revelation `26:88-89` dan `39:42` TIDAK disentuh: itu konsolidasi
  konten dengan drift lafaz (butuh gate sanad-auditor), bukan rename.

### G2 retype (20 blok)

20 revelation-komentar diretype jadi `synthesis` + prefix ID ikut berubah
(`revelation-<core>` → `synthesis-<core>`): decl line `revelation X {` →
`synthesis X {` dan seluruh referensi. Verifikasi: 40 replacement presisi
(20 decl + 20 ref), residual disk 0, dist diff = hanya baris label
`#### REVELATION` → `#### SYNTHESIS` pada 8 file render. Sisa blok
[REVELATION] di dokumen adalah revelation koordinat genuine, tidak tersentuh.

### G5 alias mekanis (opsi B)

Rule deterministik `quran-<surah>-<ayat>` dan `hadith-<kitab>-<nomor>`:

```vdl
import soul.revelation.quran.30.30 as quran-30-30
...
    cites [quran-30-30, ...]
```

Hasil: 89 file, 233 referensi typed-field (cites/grounded_in) diganti alias,
230 import line baru, 86 alias unik. 16 kemunculan full-ID yang tersisa di
repo adalah mention di PROSE (mis. "Blok dalil penuh ada di modul dalil:
soul.revelation.quran.2.31-33") dan sengaja tidak disentuh karena itu teks
yang dirender untuk pembaca. Cek eksplisit: dist TIDAK merender koordinat
cites, jadi alias nol dampak render. Typed-field leftover full-ID: 0.
Koordinat yang hanya muncul di prose (tanpa cite typed) tidak butuh alias.

### Verifikasi akhir arc kedua

- `vdl validate .`: hijau 369 files / 574 entities.
- `vdl compile .`: complete; dist diff vs baseline = 8 file (murni label
  retype), alias menambah nol diff.
- Commit: satu commit lokal di `feature/soul-vault-migration` (rename + fix
  pre-existing + retype + alias + dokumen plan). Push/PR menunggu perintah
  terpisah. Snapshot baseline `F:\vdl-baseline-dist-batch3` dihapus setelah
  PR ada, sesuai keputusan owner.
