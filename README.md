---
title: Voidlight Master Codex
type: index
status: active
pillar: soul
created: 2026-11-13
updated: 2027-01-01
tags: [voidlight, vdl, modules]
---
# Voidlight Master Codex

Sumber terpadu modul-modul **Voidlight** yang ditulis dalam format **VDL**
(Voidlight Definition Language) — format deklaratif untuk menulis framework
pengetahuan: setiap dokumen mendefinisikan modelnya sendiri, konten dipecah
menjadi unit bertipe yang komposabel, dan setiap klaim menyandang sitasi
bertipe ke modul dalil.

Repo ini dirancang sebagai rumah bersama seluruh modul Voidlight. Saat ini
berisi modul axiom, dua framework, dan modul dalil pada pillar Soul; modul
lain akan ditambahkan sebagai direktori sendiri seiring perkembangan.
Standar pemisahan module dan best practice penulisan:
[`.agents/skills/voidlight-vdl/SKILL.md`](.agents/skills/voidlight-vdl/SKILL.md).

## Isi repo

| Direktori | Isi |
| --- | --- |
| `axiom/` | **Modul axiom** — Axiom 0 (wajib vs mumkin) sebagai fondasi yang di-`based_on` framework, bukan bagian dari framework |
| `divine-alignment/` | **Divine Alignment Architecture** — arsitektur alignment ruhani: qalb sebagai penentu, kasb, qada-qadar, threat model drift; tiap layer punya dokumen sendiri |
| `human-os/` | **Human OS** — arsitektur manusia dengan metafora sistem operasi: ruh, qalb, nafs, immutable core, dan protokol maintenance-nya |
| `dalil/` | **Modul dalil kanonik** — satu sumber koordinat Al-Qur'an dan Hadits untuk semua framework (status verifikasi per entri) |
| `schema.vdl` | Model dokumen: tipe entitas, field, dan aturan komposisi |
| `vdl.toml` | Manifest build: target Markdown yang dirender (dokumen penuh + dokumen per-layer + dokumen axiom) |
| `tools/dalil-fetch.py` | Alat pengambil teks verbatim (Quran.com API + Sunnah.com) |

Dokumen ditulis dalam Bahasa Indonesia (campur istilah teknis Inggris).

## Integritas dalil

Setiap entri di `dalil/` membawa koordinat, teks Arab dari sumber kanonik,
metadata sumber, dan catatan audit (`audit_note`) sesuai bukti yang tersedia.
Terjemahan resmi, terjemahan kerja editorial, ringkasan makna, dan tafsir
yang diatribusikan dibedakan secara eksplisit. Transliterasi dapat tidak
disertakan apabila belum tersedia atau belum diperiksa. Sumber teks
dicatat per entri (Quran.com API atau tampilan ayat, Sunnah.com, dan sumber
lain yang ditelusuri); metode dan keterbatasan verifikasi didokumentasikan
dalam audit. Tidak ada teks Arab yang disusun dari ingatan.

Status `verified` dan `source_verified` harus dibaca bersama audit entri.
`source_verified` pada hadits menandai pemeriksaan keberadaan, koordinat,
matn, dan grading yang dirujuk, bukan autentikasi sanad independen atau
penilaian seluruh perawi secara mandiri. Koordinat dikutip lintas framework
lewat ID stabil (mis. `soul.revelation.quran.30.30`), sehingga satu entri
menjadi rujukan bersama dan status audit tetap dapat ditelusuri.

## Cara build

Butuh [compiler VDL](https://github.com/voidlight-labs/vdl) (Rust, install
via `cargo install --path .`). Dari root repo:

```sh
vdl validate .                                # validasi seluruh project
vdl compile .                                 # render semua target ke dist/
vdl compose . --root soul.human-os.immutable-core.fitrah   # preview satu entitas
```

Hasil render ada di `dist/` (di-gitignore). Dokumen Soul hasil render
(Human OS dan Divine Alignment) dipublikasikan lewat repositori dokumentasi
Voidlight.

## Menambah modul baru

Modul adalah direktori mandiri di root: satu sub-direktori berisi source
`.vdl` dengan `package` sendiri, didaftarkan sebagai target build di
`vdl.toml`. Sitasi ke dalil cukup memakai ID koordinat yang sudah ada.
Panduan penulisan (struktur entri, tipe passage, disiplin sitasi) ada di
[`.agents/skills/voidlight-vdl/SKILL.md`](.agents/skills/voidlight-vdl/SKILL.md).

## Posisi konten & undangan diskusi

Framework di repo ini **tidak mengklaim kebenaran final**. Ia adalah
konstruksi yang sengaja dibuka untuk dibaca, dibantah, dan diperbaiki:
klaim sumber diberi sitasi, analogi diberi label, sintesis disebut sintesis.

**Prinsip epistemik lintas Voidlight:** pengalaman, refleksi, dan cara pandang
pencetus dapat menjadi asal-usul gagasan, tetapi bukan jaminan kebenarannya.
Gagasan dibagikan sebagai konstruksi yang terbuka terhadap pengujian,
kritik, dan koreksi, bukan sebagai ukuran universal atas orang lain atau
klaim bahwa pencetus telah mencapai ideal yang ia rumuskan. Prinsip ini
berlaku untuk seluruh gagasan yang dikembangkan dalam Voidlight; standar
bukti tetap mengikuti domain masing-masing.

**Provenance intelektual:** konsep yang diwarisi dari tradisi, disiplin, atau
pemikiran terdahulu dibedakan secara eksplisit dari interpretasi dan
kontribusi Voidlight. Nyatakan asal konsep serta rujukan yang dapat
ditelusuri; jangan mengklaim penemuan atas pengetahuan yang telah ada,
menganggap satu interpretasi sebagai konsensus, atau menaikkan atribusi
yang belum terverifikasi menjadi fakta. Pelepasan kewajiban kredit personal
tidak menghapus kewajiban menjaga pengakuan dan ketelusuran sumber.

Divine Alignment berangkat dari refleksi pencetus atas berbagai tradisi
tasawuf dan tazkiyatun nafs. Kontribusi DA terletak pada sintesis hubungan
antarkonsep, integrasi konseptual, dan bahasa arsitektural untuk refleksi
orientasi penghambaan, bukan penemuan konsep-konsep yang diwarisinya atau
klaim representasi tunggal atas tradisi tasawuf.

Atribusi kepada Voidlight dimaksudkan untuk pertanggungjawaban intelektual
institusional dan ketelusuran versi, bukan klaim kepemilikan kebenaran.
Kredit personal Khayren bukan kewajiban atribusi; riwayat kontribusi tetap
merupakan bagian dari provenance.

**Kontributor auditor sangat terbuka.** Kalau Anda mau mengaudit isi (konten
framework, koordinat dalil, ketelusuran tafsir), buka issue atau PR. Koreksi
berbasis sumber akan ditelusuri ke kanoniknya dan di-sync. Panduan lengkap:
[CONTRIBUTING.md](CONTRIBUTING.md).

## Lisensi

Repo ini dual license:

- **Kode** (`tools/`, script, skills) — [MIT](LICENSE-MIT)
- **Konten dokumen** (`*.vdl`, Markdown, docs) — [CC BY 4.0](LICENSE-CONTENT):
  bebas dipakai untuk tujuan apa pun termasuk komersial, dengan kewajiban
  atribusi kepada Voidlight, link repo ini, rujukan lisensi, dan
  penandaan perubahan jika ada.
- **Teks dalil** (`dalil/`) — bukan karya pemilik repo, tidak dilisensikan
  di sini; atribusi sumber wajib, lihat [NOTICE.md](NOTICE.md).

## Terkait

- [voidlight-labs/vdl](https://github.com/voidlight-labs/vdl) — compiler VDL
  (Rust): validasi, komposisi, dan rendering Markdown
