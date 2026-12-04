# Batch 3 Editorial Mapping Draft (DRAFT, BELUM DIEKSEKUSI)

Status: **inventory + proposal only**. Tidak ada rename, tidak ada perubahan
`.vdl`, tidak ada commit. Eksekusi butuh (1) approval owner per mapping di
dokumen ini, dan (2) tool `vdl rename` v3 yang sudah memperbaiki 3 gap v2
(package header descendant, skip-after-ancestor-move, container passages bare
refs) atau prosedur manual surgery yang disepakati seperti di
`rename-v2-execution.md`.

Tanggal: 2026-12-04. Executor: editorial batch atas dispatch controller ZERO.

## 1. Metode dan angka

Scan penuh deklarasi entity di semua module (`axiom/`, `divine-alignment/`,
`human-os/`, `dalil/`, `riya-checker/`, `universal-inversion/`), termasuk
passages evidence (`revelation`/`synthesis`/`analogy` di `*.passages.vdl`):

- 483 deklarasi di 369 file `.vdl` (axiom 44, dalil 87, divine-alignment 245,
  human-os 39, riya-checker 16, universal-inversion 52).
- 217 kandidat mentah dari heuristik (>3 token konsep atau mengandung
  kata sambung). Partikel Arab (`al-`, `an-`, `as-`) digabung dengan tetangganya;
  kind postfix (`-protocol`, `-matrix`, `-stack`) tidak dihitung sebagai kata.
- Tiap kandidat dikurasi dengan membaca body passage-nya, lalu dipilah:
  banyak yang false positive (koordinat locator, istilah Arab, compound term).
- Hasil kurasi: **141 proposal rename** (B 12, C 20, D 94, E 14, F 1) +
  daftar conforming + daftar keputusan owner.
- Collision check programatik semua proposed new ID vs seluruh ID eksisting:
  **0 collision, 0 duplikat internal** (1 proposal direvisi saat proses:
  `authorized-exceptions` ternyata sudah dipakai intro artifact, diganti
  `authorized-exceptions-qadar`).

Pola yang dipakai (lanjutan batch 1-2): ID = konsep 1-3 kata lowercase-kebab;
prefix fungsi (`case-*`, `scenario-*`, `prereq-*`, `threat-*`, `glossary-*`);
postfix kind (`*-protocol`, `*-matrix`, `*-stack`); title = kalimat penuh;
ordinal tidak masuk ID.

## 2. Yang dianggap conforming (tidak masuk mapping)

Dikecualikan dari rename, dengan alasan:

- **Koordinat revelation** `revelation-qs-<nama-surah>-<surah>-<ayat>`
  (mis. `revelation-qs-al-anfal-8-17`): locator style, sistematis,
  self-locating. Angka dan nama surah bukan "kata konsep".
- **Pola tematik+koordinat universal-inversion** (`revelation-mitsaq-alast-7-172-173`,
  `revelation-status-khalifah-2-30`, `revelation-qad-aflaha-91-9-10`,
  `revelation-khaataman-nabiyyeen-33-40`, dst.): konsisten di module-nya.
  Catatan konvensi (bukan rename): pola ini beda dengan pola `qs-` di module
  lain. Kalau owner mau disatukan, itu keputusan terpisah berdampak besar
  (puluhan passage). Default proposal: biarkan per-module.
- **Output batch 1-2** (7 nama): `firaun-umar-istidraj`,
  `istidraj-test-vs-degradation`, `scenario-ujian-naik`, `scenario-istidraj`,
  `alignment-agent`, `boot-sequence-niat`, `statement-vs-transaction`.
  Sudah owner-approved, tidak disentuh.
- **False positive heuristik**: `as-sirr` (artikel Arab, bukan "as" Inggris),
  `synthesis-ghazali-sama` (`sama` = Arabic samā'/musik, bukan "sama"
  Indonesia), `analogy-defense-in-depth` (compound term security),
  `hold-out-vs-boot` (hold-out compound, jadi 3 konsep).
- **Container layer dengan `and`/`vs`/`by`**: `agency-and-qadar`,
  `maintenance-and-sync`, `sleep-and-death`, `secure-by-alignment`. Nama
  container adalah kontrak baca yang sudah mapan; kalau owner mau rapikan
  kelak, itu batch container terpisah.
- **`vs` names dengan ≤3 konsep + compound**: `afal-vs-dzat`,
  `agency-vs-fatalisme`, `exact-sufficiency-vs-barakah` (exact-sufficiency
  compound), `redirect-vs-deny`. Preceden batch 2 (`statement-vs-transaction`,
  `istidraj-test-vs-degradation`) menerima gaya ini.
- **Artifacts 1-3 konsep yang sehat**: `kasb-akses-kun`, `amr-input-class`,
  `dua-kelas-wujud`, `niyyah-titik-kasb`, `wujud-mumkin`, `mitsaq-alast`,
  `maut-final-commit`, `qalb-transparency-index` (kind `-index`),
  `transmutasi-fuel-redirect-protocol` (kind `-protocol`), `double-excuse-firewall`,
  `dzikr-re-acknowledgment`, `memory-config-semantics`, `lossy-translation-warning`,
  `maut-lock-in` (lock-in compound; opsional bisa `maut-lock` kelak, tidak
  diusulkan sekarang), dan sebagian besar artifact lain di riya-checker dan
  universal-inversion.

## 3. Kategori B: standardisasi locator (mechanical, low ambiguity)

Fragment kalimat yang menempel di ekor locator ID. Truncation + satu konvensi
baru untuk hadits: `revelation-hadits-<kitab>-<nomor>[-<kitab2>-<nomor2>]`,
kitab ∈ {bukhari, muslim, ibnmajah}, mengikuti pola path module dalil
(`dalil/hadith/bukhari/2272.vdl`). Nomor diambil dari field `cites` passage
terkait, bukan dari teks body.

| # | Container | Old | New | Catatan |
|---|---|---|---|---|
| B1 | axiom/axiom-zero/implikasi-awal | revelation-qs-al-ikhlas-112-1-4-surat-ini-adalah | revelation-qs-al-ikhlas-112-1-4 | |
| B2 | foundation/core-philosophy/alignment-stack | revelation-qs-al-baqarah-2-285-kutipan-dari-ayat | revelation-qs-al-baqarah-2-285 | |
| B3 | foundation/alignment-session/provisioning | revelation-qs-as-sajdah-32-9-kutipan-dari-ayat | revelation-qs-as-sajdah-32-9 | |
| B4 | foundation/entity-types/malaikat-background-service | revelation-qs-at-tahrim-66-6-kutipan-dari-ayat | revelation-qs-at-tahrim-66-6 | |
| B5 | axiom/axiom-zero/niyyah-titik-kasb | revelation-hadits-riwayat-bukhari-1-dan-muslim-1907 | revelation-hadits-bukhari-1-muslim-1907 | |
| B6 | agency-and-qadar/alignment-agent/statement-vs-transaction | revelation-hadits-riwayat-bukhari-no-2272-juga-no | revelation-hadits-bukhari-2272-muslim-2743 | cites = bukhari.2272 + muslim.2743; body juga menyebut "juga no. 3045", tidak masuk ID |
| B7 | foundation/alignment-session/maut-final-commit | revelation-hadits-riwayat-bukhari-no-3321-dan-muslim | revelation-hadits-bukhari-3321-muslim-2245 | |
| B8 | authorized-exceptions | revelation-hadits-shahih-riwayat-bukhari-dan-muslim | revelation-hadits-bukhari-4981-muslim-152 | |
| B9 | foundation/core-philosophy/lauhul-mahfuzh-map | revelation-hadits-shahih-riwayat-muslim-dari-abdullah-bin | revelation-hadits-muslim-2653 | nama sahabat tidak masuk ID |
| B10 | foundation/human-node-stack/qalb-transparency-index | revelation-hadits-sahih-riwayat-ibnu-majah-4216 | revelation-hadits-ibnmajah-4216 | |
| B11 | universal-inversion/semantic-inversion | revelation-hr-bukhari-4920-tafsir-nabi | revelation-hadits-bukhari-4920 | konteks "tafsir nabi" tetap di body |
| B12 | universal-inversion/shadow-lineage | revelation-hr-muslim-2942-dajjal-terbelenggu | revelation-hadits-muslim-2942 | konteks dajjal tetap di body |

## 4. Kategori C: revelation bernama-komentar (butuh putusan owner)

Sistemik: ±20 passage bertipe `revelation` yang body-nya KOMENTAR framework
("Ayat ini adalah...", "Karakteristik teologis: ..."), mayoritas TANPA field
`cites`. Ini warisan migrasi. Dua lapis keputusan:

1. **Rename (aman, di scope batch ini)**: nama konsep 1-3 kata.
2. **Retype revelation → synthesis (di luar scope rename)**: mengubah label
   render `[REVELATION]` menjadi `[SYNTHESIS]` = keputusan konten (label
   discipline adalah content law). Kalau owner putuskan retype, prefix ID
   ikut berubah jadi `synthesis-*` dan tabel di bawah tinggal dipakai
   core name-nya. Tanpa retype, label `[REVELATION]` untuk blok komentar
   tetap jadi catatan kualitas konten yang menggantung.

| # | Container | Old | Proposed core | Flag |
|---|---|---|---|---|
| C1 | axiom/mitsaq-alast/double-excuse-firewall | revelation-ayat-ini-menutup-dua-vektor-dalih-secara | tutup-dalih-ganda | tanpa cites; kandidat retype |
| C2 | agency-and-qadar/alignment-agent/boot-sequence-niat | revelation-niat-bukan-sekadar-parameter-input-niat-adalah | niat-titik-kasb | tanpa cites; kandidat retype |
| C3 | agency-and-qadar/alignment-agent/hold-out-vs-boot | revelation-ayat-ini-adalah-exact-sufficiency-principle | exact-sufficiency | ayat rujukan tidak eksplisit di body; kandidat retype |
| C4 | agency-and-qadar/alignment-agent/manusia-as-authorized-executor | revelation-ayat-ini-adalah-kasb-contract-per | kasb-contract | gloss atas 2:286 |
| C5 | agency-and-qadar/qadar-qada-branching/exact-sufficiency-protocol | revelation-ayat-ini-adalah-resource-allocation-principle | resource-allocation | gloss |
| C6 | agency-and-qadar/qadar-qada-branching/only-way-in | revelation-ayat-ini-bukan-harta-itu-jahat | filter-harta | gloss 26:88-89 |
| C7 | agency-and-qadar/qadar-qada-branching/the-10v-threshold | revelation-satu-kesulitan-dua-kemudahan-tapi-kemudahan | kemudahan-exact | gloss 94:5-6 |
| C8 | maintenance-and-sync/maintenance-protocols/sholat-daily-sync | revelation-bukan-kirim-request-tunggu-response-tapi | sholat-heartbeat | kandidat retype |
| C9 | maintenance-and-sync/maintenance-protocols/sholat-daily-sync | revelation-ayat-ini-adalah-alignment-maintenance-statement | maintenance-statement | gloss 29:45 |
| C10 | maintenance-and-sync/maintenance-protocols/tazkiyah-remediation | revelation-ayat-ini-adalah-alignment-success-metric | success-metric | gloss 91:9-10 |
| C11 | maintenance-and-sync/maintenance-protocols/transmutasi | revelation-ayat-ini-adalah-ownership-dissolution-command-yang | ownership-dissolution | gloss 2:156 |
| C12 | sleep-and-death/finalization/maut-lock-in | revelation-ayat-ini-adalah-alignment-finalization-principle-hany | finalization-principle | gloss 26:88-89 |
| C13 | foundation/entity-types/jin-user-node | revelation-karakteristik-teologis-punya-free-will-diuji | karakteristik-jin | kandidat retype |
| C14 | foundation/entity-types/malaikat-background-service | revelation-karakteristik-teologis-tidak-punya-free-will | karakteristik-malaikat | kandidat retype |
| C15 | foundation/entity-types/manusia-user-node | revelation-fitrah-adalah-default-alignment-configuration | fitrah-default | kandidat retype |
| C16 | foundation/alignment-session/provisioning | revelation-inisialisasi-hardware-jasad-diikuti-dengan-injection | injection-ruh | kandidat retype |
| C17 | threat-model/attack-vectors/jin-bypass-injection | revelation-jin-gak-bisa-coexist-di-dunya-beda | jin-non-coexist | kandidat retype; wording bisa diganti owner |
| C18 | threat-model/attack-vectors/malaikat-logging | revelation-monitor-dunya-untuk-setan-intrusion | malaikat-monitoring | kandidat retype |
| C19 | authorized-exceptions | revelation-tipe-jenis-dalam-qadar | tipe-eksepsi | teologis (klasifikasi mukjizat/karamah/istidraj), kandidat retype |
| C20 | sleep-and-death/finalization/tidur-suspension | revelation-alignment-token-ruh-gak-revoked-tapi | token-scope-tidur | kandidat retype |

## 5. Kategori D: distillation synthesis/analogy (per container)

Core baru mengikuti makna claim di body passage (sudah dibaca satu per satu),
bukan dari kalimat pertama ID lama. Semua tetap pakai prefix type
(`synthesis-`/`analogy-`) karena type tidak berubah.

### 5.1 axiom/axiom-zero

| Old | New |
|---|---|
| synthesis-manusia-sebagai-location-of-manifestation-makna | synthesis-lokus-manifestasi |
| synthesis-al-qur-an-konsisten-memisahkan-dua-register-proses-pen | synthesis-register-khalq-amr |
| analogy-kayak-thread-yang-menerima-signal-dari-kernel | analogy-thread-kernel |
| synthesis-ini-bukan-gradasi-bukan-makin-align-makin | synthesis-bukan-gradasi |
| synthesis-1-node-beroperasi-selamanya-di-wujud-mumkin | synthesis-operasi-selamanya |
| synthesis-posisi-kalam-framework-kasb-khalq-afal | synthesis-posisi-kasb-khalq |
| synthesis-manusia-mengakses-abstraksi-kun-dalam-scope-terbatas | synthesis-akses-kun-terbatas |
| synthesis-ini-satu-satunya-ceremony-di-seluruh-arsitektur-yang | synthesis-ceremony-alast |
| synthesis-ini-melengkapi-model-audit-di-14-3-final | synthesis-dalih-invalid-issuance |
| synthesis-semua-testimony-runtime-la-ilaha-illallah | synthesis-testimony-tawhid |
| analogy-komponen-hardware-security-yang-bentuknya-persis-tpm | analogy-tpm-enrollment |
| synthesis-v5-0-5-mendokumentasikan-fitrah-sebagai-default-alignm | synthesis-fitrah-alast-record |
| synthesis-record-alast-tidak-di-carry-sebagai-episodic-memory | synthesis-record-non-episodic |
| synthesis-kasb-tidak-tersebar-di-seluruh-proses-eksekusi | synthesis-kasb-lokal-niyyah |
| synthesis-setiap-klaim-eksistensial-tentang-node-manusia | synthesis-klaim-eksistensial |
| synthesis-node-tidak-eksis-sekali-lalu-otomatis-lanjut | synthesis-sustain-tick |
| analogy-ini-beda-dari-static-memory-allocation-dialokasikan | analogy-gc-realokasi |

Catatan: `synthesis-fitrah-alast-record` menggantikan penomoran versi
("v5-0-5-mendokumentasikan") karena ordinal/versi tidak masuk ID.

### 5.2 divine-alignment/foundation

| Old | New |
|---|---|
| synthesis-proses-token-revocation-alignment-token-ruh-ditarik | synthesis-token-revocation |
| analogy-termination-final-state-commit-ke-immutable | analogy-final-commit |
| analogy-provisioning-hardware-assembly-os-installation | analogy-provisioning-os |
| synthesis-input-sistem-menerima-divine-signal-amr-terus-menerus | synthesis-input-amr |
| synthesis-islam-adalah-arsitektur-wujud-mumkin-cara | synthesis-arsitektur-wujud-mumkin |
| synthesis-lauhul-mahfuzh-bukan-satu-garis-takdir-yang | synthesis-mahfuzh-graph |
| analogy-lauhul-mahfuzh-adalah-compiled-binary-yang-berisi | analogy-mahfuzh-binary |
| synthesis-framework-lama-v3-x-membingkai-masalah-utama-sebagai | synthesis-v3-framing |
| analogy-framework-ini-menjawab-client-wujud-mumkin-per | analogy-client-server |
| synthesis-tiga-alam-bukan-tiga-lantai-gedung-tapi | synthesis-tiga-tier-alam |
| synthesis-setiap-layer-di-atas-depends-entirely-pada | synthesis-layer-dependency |
| analogy-tier-signal-manifestation-filter | analogy-tier-filter |
| synthesis-instinct-only-gak-punya-iradah-gak-punya | synthesis-instinct-only |
| analogy-jin-node-ruh-niyyah-qalb | analogy-jin-node-stack |
| synthesis-jin-punya-read-access-ke-malakut | synthesis-jin-read-malakut |
| analogy-malaikat-adalah-infrastructure-service-kayak-dns | analogy-malaikat-service |
| synthesis-setiap-komponen-spiritual-dalam-human-node-adalah | synthesis-komponen-infra |
| analogy-human-node-bisa-dipetakan-ke-model-llm | analogy-llm-mapping |
| synthesis-nafs-bukan-musuh-yang-harus-dihancurkan | synthesis-nafs-redirect |
| synthesis-qalb-bukan-sekadar-firewall-yang-nge-block-malware | synthesis-qalb-engine |
| synthesis-qalb-adalah-dimensi-terpisah-dari-nafs-seseorang | synthesis-qalb-dimensi |

### 5.3 divine-alignment/agency-and-qadar

| Old | New |
|---|---|
| synthesis-pendekatan-keyakinan-hasil-alignment | synthesis-spektrum-agency |
| synthesis-ketika-manusia-kehilangan-alignment-nyalahin-allah-nya | synthesis-blame-recovery |
| synthesis-hadits-ini-adalah-kasb-boot-protocol-per | synthesis-kasb-boot |
| synthesis-doa-setelah-boot-bukan-request-untuk-mengubah | synthesis-doa-statement |
| synthesis-manusia-bukan-creator-dari-sebuah-aksi-melainkan | synthesis-kasib-bukan-creator |
| synthesis-node-bisa-punya-warehouse-teori-yang-penuh | synthesis-warehouse-teori |
| synthesis-qadar-bukan-cuma-fixed-points-dan-branching | synthesis-qadar-precision |
| analogy-definition-the-10v-threshold-is-the | analogy-10v-definition |
| analogy-dalam-operational-terms-exact-sufficiency-berarti-node | analogy-exact-sufficiency-ops |
| analogy-qadar-node-config-taqdir-mu-allaq-ports | analogy-qadar-diagram |
| synthesis-qadar-node-config-per-individu-yang | synthesis-mubram-muallaq |
| synthesis-pencarian-vertikal-kepada-allah-dengan-horizontal-tool | synthesis-pencarian-vertikal |

### 5.4 divine-alignment/drift-detection

| Old | New |
|---|---|
| synthesis-syirik-nggak-instan-tapi-drift-bertahap | synthesis-drift-bertahap |
| analogy-step-1-minor-ego-bruise-auto-defensive | analogy-cascade-steps |

### 5.5 divine-alignment/maintenance-and-sync

| Old | New |
|---|---|
| synthesis-individual-node-yang-sync-bareng-create-temporary | synthesis-jamaah-resonance |
| synthesis-sholat-itu-quick-scan-quarantine-file-suspicious | synthesis-puasa-safe-mode |
| synthesis-nafs-yang-kotor-bukan-cuma-slow-performance | synthesis-nafs-rootkit |
| synthesis-tazkiyah-adalah-quarantine-delete-noise | synthesis-tazkiyah-quarantine |
| synthesis-nafsu-ammarah-bukan-cuma-noise-yang-harus | synthesis-ammarah-energy |
| analogy-saat-ownership-illusion-di-break-qs-2-156-energy | analogy-auto-route-ridha |

Catatan: `nafsu-ammarah` adalah istilah teologis, tidak diterjemahkan; core
baru menyimpan istilahnya sebagai `ammarah`.

### 5.6 divine-alignment/secure-by-alignment

| Old | New |
|---|---|
| synthesis-1-divine-alignment-sebagai-state-wujud-mumkin | synthesis-applied-principles |
| synthesis-wujud-mumkin-per-0-1-dengan-state-aligned | synthesis-autoroute-reward |
| synthesis-da-i-yang-frame-sunnah-via-reward-rezeki | synthesis-target-injection |
| analogy-di-node-dengan-single-target-architecture-active-reward | analogy-reward-no-register |
| synthesis-bukan-karena-node-nya-nggak-mau-chase-reward | synthesis-reward-non-target |
| synthesis-social-media-adalah-perfect-riya-infrastructure-untuk | synthesis-riya-infrastructure |
| synthesis-node-aligned-nggak-perlu-rules-untuk-nggak | synthesis-riya-no-state |
| synthesis-pada-wujud-mumkin-per-0-1-dengan-single-target | synthesis-prerequisite-riya |
| synthesis-firaun-adalah-endpoint-drift-sebuah-wujud | synthesis-firaun-endpoint |
| synthesis-bukan-apakah-gue-rendah-hati-layer-1 | synthesis-ownerless-question |
| synthesis-node-yang-paham-framework-wujud-mumkin-per | synthesis-knowledge-ujub |
| analogy-ujub-memerlukan-operasi-matematis-ownership-claim | analogy-ownership-claim |
| synthesis-bukan-karena-node-nya-rendah-hati-tapi-karena | synthesis-claim-ownership-invalid |
| synthesis-external-detection-bukan-license-untuk-judge-atau | synthesis-detection-scope |
| analogy-node-a-kernel-aligned-single-target | analogy-node-spec |
| synthesis-node-dengan-state-aligned-sebuah-wujud | synthesis-frequency-detection |
| synthesis-semua-corruption-vectors-di-part-iii-iv-memerlukan | synthesis-immunity-prerequisite |
| synthesis-part-i-viii-mendefinisikan-arsitektur-wujud-mumkin-per | synthesis-intro-recap |
| synthesis-never-downgrade-alignment-ke-transactional-cuma-biar | synthesis-alignment-truncation |
| synthesis-framework-wujud-mumkin-per-0-1-nggak-bisa | synthesis-translasi-panic |
| synthesis-kalau-node-a-ngerasa-pinter-pas-ngomong | synthesis-kernel-leak |

Catatan: istilah teologis `riya` dan `ujub` dipertahankan di ID, tidak
diterjemahkan.

### 5.7 divine-alignment/sleep-and-death

| Old | New |
|---|---|
| synthesis-kalau-tidur-temporary-preview-tier-lain | synthesis-maut-frozen |
| synthesis-dua-defense-audit-sudah-structurally-invalid-sejak-iss | synthesis-final-commit-defense |
| synthesis-qalb-state-tier-access | synthesis-qalb-tier |
| analogy-tidur-temporary-firewall-relaxation-node-dengan | analogy-firewall-relaxation |

### 5.8 divine-alignment/threat-model

| Old | New |
|---|---|
| synthesis-istidraj-bukan-vulnerability-exploited-ia-adalah-valid | synthesis-istidraj-valid-branch |
| synthesis-nikmat-bisa-jadi-ujian-bisa-jadi-istidraj | synthesis-nikmat-ujian-istidraj |
| synthesis-jin-bypass-bukan-kejahatan-dalam-moralistic-sense | synthesis-jin-bypass-vector |
| synthesis-qalb-yang-mariidh-sebuah-wujud-mumkin | synthesis-signal-attribution |
| analogy-signal-attribution-adalah-packet-tracing-node-harus | analogy-packet-tracing |

Catatan: `istidraj` dan `qalb mariidh` istilah teologis, dipertahankan.

### 5.9 universal-inversion

| Old | New |
|---|---|
| synthesis-status-khalifah-target-inversion | synthesis-khalifah-inversion |
| synthesis-epoch-9-the-great-merge | synthesis-epoch-9-great-merge |
| synthesis-premis-dua-arsitektur-satu-medan | synthesis-premis-dua-arsitektur |
| analogy-dua-arsitektur-satu-medan | analogy-dua-arsitektur |
| synthesis-shadow-lineage-silsilah-teknik | synthesis-silsilah-teknik |
| synthesis-system-restore-tiga-titik | synthesis-restore-tiga-titik |

Catatan: `synthesis-epoch-N-*` yang lain dianggap pola sistematis
(epoch-N = locator, topik 1-2 kata) dan dibiarkan; hanya `epoch-9-the-...`
yang dibuang artikelnya. `revelation-*` universal-inversion lihat kategori F.

## 6. Kategori E: artifacts (public API, butuh approval per baris)

Artifact = kontrak URL/filename/reading order. Semua baris di tabel ini
berdampak ke path file dan semua bare/full reference ke artifact-nya.

| # | Container | Old | New | Catatan |
|---|---|---|---|---|
| E1 | agency-and-qadar/alignment-agent | manusia-as-authorized-executor-not-independent-actor | manusia-authorized-executor | konsep inti layer; kalimat lengkap tetap di title |
| E2 | qadar-qada-branching/exact-sufficiency-protocol | the-10v-threshold | threshold-10v | buang artikel |
| E3 | maintenance-protocols/transmutasi | the-redirect-mechanism | redirect-mechanism | |
| E4 | secure-by-alignment/cross-node-observation | the-phenomenon | fenomena-deteksi | flag: owner pilih bahasa (alternatif: frequency-detection) |
| E5 | secure-by-alignment/translation-protocol | the-problem | masalah-translasi | flag: alternatif translation-gap |
| E6 | secure-by-alignment/translation-protocol | the-protocol-stack | protocol-stack | kind postfix `-stack` |
| E7 | secure-by-alignment/translation-protocol | the-superiority-encoding-rule | superiority-encoding | flag: named rule; alternatif keep full term |
| E8 | case-studies/firaun-umar-istidraj | contrast-umar-bin-khattab | contrast-umar | flag: alternatif pakai prefix `case-umar` |
| E9 | case-studies/firaun-umar-istidraj | firaun-as-diagnostic-tool | firaun-diagnostik | |
| E10 | authorized-exceptions | authorized-exceptions-dalam-qadar | authorized-exceptions-qadar | BUKAN `authorized-exceptions` (sudah dipakai intro artifact); flag F untuk merge intro |
| E11 | foundation/alignment-session | provisioning-rahim-token-injection | provisioning-rahim | |
| E12 | sleep-and-death/finalization | tier-access-during-sleep | tier-access-tidur | |
| E13 | foundation/entity-types | hewan-alam-non-user-nodes | hewan-alam-non-user-node | konsistensi dengan family `manusia-user-node`, `jin-user-node` |
| E14 | human-os/seven-laws | structure-and-compassion | structure-compassion | |

## 7. Kategori F: butuh keputusan owner (tidak diusulkan final)

1. **Duplikat artifact `why-it-fails` (2 lokasi)**:
   `secure-by-alignment/case-reward-daawah/why-it-fails.vdl` dan
   `secure-by-alignment/case-social-media/why-it-fails-on-aligned-kernel.vdl`
   (catatan: file kedua nama filenya tidak sama dengan ID-nya, mismatch
   filename vs entity). Title keduanya identik: "Why It Fails on Aligned
   Kernel". Opsi: (a) merge jadi satu artifact reusable di parent
   secure-by-alignment yang di-include dua konteks, (b) rename beda:
   `why-reward-fails` dan `why-social-fails`. Merge lebih sehat secara
   arsitektur konten, tapi itu structural change, bukan rename.
2. **`only-way-in`** (agency-and-qadar/qadar-qada-branching): title "The Only
   Way In Is In". Opsi: keep (punchy, 3 token) atau `pencarian-vertikal`
   (selaras dengan passage-nya).
3. **`one-percent-and-ninety-nine-percent`** (human-os): opsi a
   `1-persen-vs-99-persen` (digit boleh, preceden `the-10v-threshold`), opsi b
   `dua-arsitektur` (lebih abstrak, kehilangan hook angka).
4. **Multi-koordinat revelation di universal-inversion** (melanggar pola
   "1 locator = 1 revelation ID"): `revelation-banjir-nuh-11-36-48-54-11-15`
   (2 koordinat), `revelation-ad-tsamud-89-6-8-7-73-79-15-80-84` (3),
   `revelation-kekuasaan-daud-sulaiman-38-30-40-34-12-14` (2),
   `revelation-misi-isa-4-171-5-116-117-4-157` (3). Opsi: (a) split per
   locator menjadi revelation terpisah (konvensi-compliant, tapi mengubah
   daftar `passages [...]` di artifact = structural), (b) keep bundel
   (pola module ini memang tematik, koordinat list jadi bagian ID).
5. **Duplikat revelation ID lintas package** (temuan scan, bukan rename):
   - `revelation-qs-asy-syu-ara-26-88-89` ada di `only-way-in` DAN
     `maut-lock-in`. Isinya BEDA: versi only-way-in memakai lafaz lama
     "Laa tanfa'usy-syahaa-idu walaa waladun", versi maut-lock-in memakai
     lafaz terkoreksi hasil audit ("Yauma la yanfa'u..."). Drift konten
     antar-duplikat; konsolidasi wajib disertai verifikasi lafaz ke module
     dalil (kandidat gate sanad-auditor).
   - `revelation-qs-az-zumar-39-42` ada di `maut-final-commit` (cites 5
     sumber) DAN `tidur-suspension` (cites 1). Opsi konsolidasi: satu
     revelation reusable + import; keputusan struktur, bukan rename.
6. **Retype kategori C** (lihat section 4): retype revelation → synthesis
   untuk ±20 blok komentar adalah keputusan konten (label render berubah).
   Kalau di-approve, jalankan sebagai sub-batch konten terpisah dengan gate
   render diff per file.
7. **Konvensi koordinat revelation**: `qs-<nama-surah>-<s>-<a>` (module lain)
   vs tematik+koordinat (universal-inversion) vs hadits baru di kategori B.
   Kalau owner mau satu pola tunggal, susun batch konvensi terpisah;
   default proposal biarkan pola per-module.

## 8. Collision check (terverifikasi programatik)

Semua proposed new ID dicek terhadap 483 deklarasi eksisting:

- 0 collision dengan ID lain (1 revisi selama kurasi: proposal awal
  `authorized-exceptions` tertabr intro artifact eksisting, diganti
  `authorized-exceptions-qadar`).
- 0 duplikat antar-proposal.
- Duplikat yang TERDETEKSI di repo (masuk F): `why-it-fails` ×2,
  `revelation-qs-asy-syu-ara-26-88-89` ×2, `revelation-qs-az-zumar-39-42` ×2.
  (Duplikat segmen numerik di dalil seperti `30` bukan masalah: itu nama
  file koordinat per kitab, unik di package masing-masing.)

## 9. Proposal konvensi alias dalil

**State sekarang.** Dalil = module registry numerik: `dalil/quran/30/30.vdl`
dengan ID `soul.revelation.quran.30.30`; `dalil/hadith/bukhari/2272.vdl` dengan
ID `soul.revelation.hadith.bukhari.2272`. Framework bodies merujuk full ID.
Dampak adopsi alias: **249 kemunculan full-ID di 91 file** (di luar module
dalil), **99 koordinat unik**. Koordinat numerik tidak boleh jadi bare name
(sesuai SKILL), jadi satu-satunya jalur pendek adalah alias via import.
Mekanismenya sudah terbukti dipakai di 2 tempat:

```vdl
# human-os.vdl (eksisting)
import soul.revelation.quran.55.33 as ar-rahman
...
    grounded_in [ar-rahman]

# universal-inversion.vdl (eksisting)
import soul.revelation.quran.7.172-173 as fitrah-pact
```

Penting: alias bersifat file-local (handle lokal di file yang meng-import),
bukan public API. Ganti nama alias hanya menyentuh file itu; ID numerik tetap
satu-satunya kontrak stabil. Jadi alias tidak butuh rename tool sama sekali.

### Opsi A: alias tematik per koordinat (owner yang namain)

Daftar registry canonical koordinat → alias, diputuskan owner sekali, lalu
tiap file meng-import sesuai kebutuhan.

```vdl
import soul.revelation.quran.30.30 as fitrah-ayah
...
    cites [fitrah-ayah, ...]
```

Pro: cites jadi self-describing secara makna ("ayah apa ini"), selaras
istilah framework, dua seed sudah ada (`ar-rahman`, `fitrah-pact`).
Kontra: biaya kurasi 99 koordinat; risiko drift penamaan kalau ada yang
namain sendiri di luar registry; boilerplate import per file.

Kandidat awal dari 10 koordinat paling sering di-cite (owner yang namain):

| Koordinat | Frekuensi | Alias usulan (draft, owner final) |
|---|---|---|
| quran.7.172-173 | 7 | fitrah-pact (sudah terpakai) |
| quran.17.85 | 7 | amr-ruh |
| quran.30.30 | 6 | fitrah-ayah |
| quran.91.9-10 | 5 | tazkiyah-ayah |
| quran.39.42 | 5 | tawaffi-ayah |
| quran.32.7 | 5 | khalq-tahapan |
| quran.26.88-89 | 5 | qalb-salim |
| quran.20.14 | 5 | sholat-dzikr |
| quran.2.286 | 5 | wus-ayah |
| quran.2.102 | 5 | sihir-jin |

### Opsi B: alias mekanis

Rule deterministik tanpa kurasi: `quran-<surah>-<ayat>` dan
`hadith-<kitab>-<nomor>`.

```vdl
import soul.revelation.quran.30.30 as quran-30-30
import soul.revelation.hadith.bukhari.2272 as hadith-bukhari-2272
...
    cites [quran-30-30]
```

Pro: zero curation, bisa di-generate script, konsisten otomatis, aman dari
drift penamaan. Kontra: gain keterbacaan kecil (masih numerik; makna tetap
harus dibaca dari konteks); blok import jadi panjang kalau satu file banyak
koordinat.

### Dampak dan rekomendasi

Dampak keduanya identik secara mekanik: 91 file menyentuh import + penggantian
inline `cites`/`grounded_in`. Tanpa alias pun semua cites valid hari ini;
ini murni editorial readability, tidak ada yang rusak kalau tidak diadopsi.

Rekomendasi: **hibrid**. Opsi A hanya untuk anchor high-frequency (top 10-15
di atas), full ID untuk sisanya. Opsi B disediakan sebagai default bila owner
tidak mau biaya kurasi. Catatan backlog (bukan bagian batch ini): kalau mau
alias tanpa boilerplate import per file, itu fitur compiler baru (alias
registry di level package); dikandidatkan ke repo compiler terpisah.

## 10. Opsi Disclaimer positioning (divine-alignment root)

**Fakta sekarang.** Disclaimer hidup di framework root body
(`divine-alignment/divine-alignment.vdl` baris 28) sebagai `## Disclaimer`
tanpa nomor, tepat setelah tagline dan core principle, sebelum include
pertama (foundation). Render di `dist/soul/divine-alignment.md` baris 22
mengkonfirmasi: keluar sebagai `## Disclaimer` unnumbered. Catatan empiris:
sibling headings di body root juga unnumbered di dist ini, jadi
`number_headings` tampaknya tidak diterapkan pada heading body root; kalau
opsi numbering dipilih, perlu verifikasi perilaku compiler dulu saat implementasi.

| Opsi | Bentuk | Pro | Kontra |
|---|---|---|---|
| 1. Ke-number ikut urutan | Disclaimer jadi section bernomor pertama | Konsisten kalau semua section ternomor; eksplisit sebagai bagian dokumen | Butuh jadi artifact/section (structural) atau prefix manual; menggeser nomor semua section berikutnya, dan prose di repo ini masih banyak memakai locator manual ("per 0.7", "di 14.3") = risiko drift locator; Disclaimer menyirat bobot sejajar section konten |
| 2. Pindah ke akhir | Closing note setelah appendix, tetap unnumbered | Halaman depan bersih, tagline langsung ke konten | Reading gate "ini model arsitektural, bukan tafsir" hilang dari depan; untuk dokumen sensitif teologis, gate di depan lebih aman |
| 3. Tetap (status quo) | Unnumbered di atas | Sesuai aturan skill (reading gate = intro prose parent, bukan artifact); zero structural risk; nol dampak locator | Tidak ada perubahan visual |

Rekomendasi: **opsi 3 (tetap)**. Kalau owner mau penegasan visual tanpa
structural change: ubah bloknya jadi blockquote callout, cukup edit prose di
framework body, tidak menyentuh struktur ID sama sekali.

## 11. Rencana eksekusi bila di-approve

Prasyarat: tool `vdl rename` v3 ready (3 gap v2 diperbaiki) ATAU prosedur
manual surgery per `rename-v2-execution.md` disepakati owner untuk batch ini.

Urutan aman (kalau semua di-approve):

1. **E dulu** (14 artifacts, public API): satu pass `vdl rename` per
   container, dry-run → write → surgery descendant → `vdl validate .`.
2. **B, C, D** (127 passages): mechanical, per-module pass dengan pola yang
   sama; passages adalah sibling file artifact-nya jadi rename-nya lokal
   per package.
3. Alias dalil (kalau opsi dipilih): bukan rename, cukup edit import +
   inline refs per file; jalan kapan saja, tidak tergantung v3.
4. Disclaimer: keputusan owner atas section 10; opsi 3 = tidak ada kerja.
5. Item F: keputusan terpisah, beberapa membutuhkan batch structural
   (merge, split, konsolidasi) dengan gate render diff dan sanad-auditor
   untuk yang menyentuh lafaz dalil.
