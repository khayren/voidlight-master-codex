# Dalil Alias Registry

Status: **CANONICAL, owner-approved 2026-12-05** (86 koordinat, swap
diterapkan). Alias = interpretasi owner atas bahasan koordinat. Alias baru
wajib masuk tabel ini dulu sebelum dipakai. Eksekusi swap = ganti nama di
import line + typed refs (file-local, tidak menyentuh ID numerik dalil yang
tetap public API).

Cakupan penuh: 86 koordinat. `7-172-173` (dulu `fitrah-pact` di
universal-inversion + alias mekanis di 5 file lain) disatukan ke
`ayat-mitsaq-alast` atas keputusan owner 2026-12-05.

Konvensi penamaan (dirumuskan owner, 2026-12-04):

- **Prefix kind**: `ayat-` untuk koordinat Qur'an, `hadits-` untuk hadits.
- **Tema maksimal 2 kata**, lowercase-kebab.
- **Wajib membawa esensi dalil**, bukan label generik.
- Bonus konvensi: pasangan tema sama (ayat vs hadits) otomatis unik lewat
  prefix, tanpa suffix (contoh: `ayat-jin-mendengar` vs `hadits-jin-mendengar`).
- Aturan unik: satu nama = satu koordinat (dalam satu file tidak boleh dua
  alias sama).

## Hadits (19)

| Koordinat | Sekarang (mekanis) | Usulan | Esensi | Status |
|---|---|---|---|---|
| bukhari-1 | hadith-bukhari-1 | hadits-niyyah | Innamal a'malu bin-niyyat, induk niat | CLEAR |
| muslim-1907 | hadith-muslim-1907 | hadits-niyyah-paritas | Paralel Muslim hadits niat | CLEAR |
| bukhari-2272 | hadith-bukhari-2272 | hadits-tawassul-amal | Tiga sahabat di gua, doa via amal shalih | CLEAR |
| muslim-2743 | hadith-muslim-2743 | hadits-tawassul-muslim | Paralel Muslim kisah gua | CLEAR |
| bukhari-3321 | hadith-bukhari-3321 | hadits-ampunan-anjing | Pengampunan besar via satu kebaikan | CLEAR |
| muslim-2245 | hadith-muslim-2245 | hadits-anjing-haus | Paralel Muslim anjing haus | CLEAR |
| bukhari-4205 | hadith-bukhari-4205 | hadits-la-quwwata | Basis la quwwata illa billah | CLEAR |
| bukhari-4920 | hadith-bukhari-4920 | hadits-asal-berhala | Tafsir Nabi: nama berhala dari orang saleh | CLEAR |
| bukhari-4981 | hadith-bukhari-4981 | hadits-tanda-nabawi | Tiap nabi diberi tanda kenabian; untuk Nabi Muhammad = wahyu | REKOMENDASI (verifikasi 2026-12-04) |
| muslim-152 | hadith-muslim-152 | hadits-umat-terbanyak | Paralel; pembeda: harapan pengikut terbanyak | REKOMENDASI (verifikasi) |
| bukhari-595 | hadith-bukhari-595 | hadits-qabdh-ruh | Allah menahan ruh saat menghendaki (kisah miss Subuh + azan, versi lengkap) | REKOMENDASI (verifikasi) |
| bukhari-6320 | hadith-bukhari-6320 | hadits-doa-tidur | Doa sebelum tidur: "jika Engkau menahan jiwaku, rahmatilah" (versi Bukhari) | REKOMENDASI (verifikasi) |
| bukhari-7471 | hadith-bukhari-7471 | hadits-ruh-dikembalikan | Varian pendek 595, fokus menahan-mengembalikan ruh | REKOMENDASI (verifikasi) |
| muslim-2714a | hadith-muslim-2714a | hadits-doa-ampunan | Paralel Muslim doa tidur; pembeda redaksi: "faghfir laha" | REKOMENDASI (verifikasi) |
| bukhari-773 | hadith-bukhari-773 | hadits-jin-mendengar | Jin mendengar Al-Qur'an (versi hadits) | CLEAR |
| bukhari-99 | hadith-bukhari-99 | hadits-qalb-salim | Qalb salim (pasangan 26:88-89) | CLEAR |
| ibnmajah-4216 | hadith-ibnmajah-4216 | hadits-makhmum-qalb | Makhmum al-qalb, jujur lisan | CLEAR |
| muslim-2653 | hadith-muslim-2653 | hadits-maqadir-awal | Maqadir makhluk 50 ribu tahun sebelum penciptaan | CLEAR |
| muslim-2942 | hadith-muslim-2942 | hadits-dajjal-terbelenggu | Kisah Tamim ad-Dari, Dajjal | CLEAR |

## Al-Qur'an (67)

| Koordinat | Sekarang (mekanis) | Usulan | Esensi | Status |
|---|---|---|---|---|
| 2-7 | quran-2-7 | ayat-qalb-terkunci | Khatama Allahu ala qulubihim | CLEAR |
| 2-30 | quran-2-30 | ayat-khalifah | Penetapan status khalifah | CLEAR |
| 2-31-33 | quran-2-31-33 | ayat-nama-adam | Allah mengajari Adam nama-nama (standard definitions) | CLEAR |
| 2-102 | quran-2-102 | ayat-sihir-babil | Sihir Babil, jin | CLEAR |
| 2-156 | quran-2-156 | ayat-innalillah | Ownership dissolution, transmutasi | CLEAR |
| 2-183 | quran-2-183 | ayat-puasa-taqwa | Fardhu puasa untuk taqwa | CLEAR |
| 2-236 | quran-2-236 | ayat-mutah | Mut'ah bagi istri yang diceraikan, sesuai kemampuan masing-masing | REKOMENDASI (verifikasi) |
| 2-285 | quran-2-285 | ayat-iman | Ayat al-Iman, dengar dan taat | CLEAR |
| 2-286 | quran-2-286 | ayat-wus | Wus' (kapasitas), kasb contract | CLEAR |
| 4-157 | quran-4-157 | ayat-bantahan-salib | Penolakan penyaliban | CLEAR |
| 4-171 | quran-4-171 | ayat-isa-tauhid | Penegasan tauhid, larangan melampaui batas | CLEAR |
| 5-116-117 | quran-5-116-117 | ayat-isa-bantahan | Bantahan Isa atas klaim trinitas | CLEAR |
| 6-44 | quran-6-44 | ayat-istidraj | Lupa, nikmat dibuka, dibinasa | CLEAR |
| 7-73-79 | quran-7-73-79 | ayat-tsamud-unta | Tsamud dan unta (Al-A'raf) | CLEAR |
| 7-172 | quran-7-172 | ayat-alastu | Alastu bi rabbikum | CLEAR |
| 7-172-173 | quran-7-172-173 | ayat-mitsaq-alast | Mitsaq Alast: kesaksian fitrah seluruh keturunan Adam | APPROVED owner 2026-12-05 (menggantikan fitrah-pact) |
| 8-17 | quran-8-17 | ayat-kasb-badar | Falam taqtuluhum, locus kasb | CLEAR |
| 9-30 | quran-9-30 | ayat-anak-allah | Klaim "Uzair/Al-Masih anak Allah" | CLEAR |
| 9-104 | quran-9-104 | ayat-taubat | Allah menerima taubat | CLEAR |
| 10-90 | quran-10-90 | ayat-firaun-tenggelam | Iman Firaun saat tenggelam | CLEAR |
| 10-91 | quran-10-91 | ayat-firaun-durhaka | "Sekarang? padahal engkau durhaka" | CLEAR |
| 11-36-48 | quran-11-36-48 | ayat-kapal-nuh | Wahyu membangun dan keselamatan kapal | CLEAR |
| 11-44 | quran-11-44 | ayat-qada-amru | "Waa qdi al-amru", kapal mendarat | CLEAR |
| 13-28 | quran-13-28 | ayat-dhikr-qalb | Dhikr menenangkan qalb | CLEAR |
| 15-9 | quran-15-9 | ayat-wahyu-terproteksi | Kami sendiri menjaganya | CLEAR |
| 15-80-84 | quran-15-80-84 | ayat-tsamud-gunung | Tsamud memahat gunung (Al-Hijr) | CLEAR |
| 17-85 | quran-17-85 | ayat-ruh-amr | Ruh dari amr | CLEAR |
| 17-100 | quran-17-100 | ayat-khazanah | Khazanah rahmat Allah | CLEAR |
| 18-39 | quran-18-39 | ayat-masya-allah | Ma sha Allah, la quwwata illa billah | CLEAR |
| 20-14 | quran-20-14 | ayat-sholat-dzikr | Aqimi shalata li-dzikri | CLEAR |
| 20-88 | quran-20-88 | ayat-lembu-emas | Patung lembu bersuara | CLEAR |
| 20-97 | quran-20-97 | ayat-la-misas | Putusan atas Samiri | CLEAR |
| 20-115 | quran-20-115 | ayat-ahd-adam | Perjanjian awal dengan Adam | CLEAR |
| 21-33 | quran-21-33 | ayat-falak-masing | Matahari-bulan beredar di falaknya | CLEAR |
| 25-2 | quran-25-2 | ayat-taqdir-terukur | Faqaddarahu taqdiran | CLEAR |
| 26-88-89 | quran-26-88-89 | ayat-qalb-salim | Qalbin salimin di final evaluation | CLEAR |
| 29-45 | quran-29-45 | ayat-sholat-munkar | Sholat mencegah keji dan munkar | CLEAR |
| 30-30 | quran-30-30 | ayat-fitrah | Fitrah Allah | CLEAR |
| 32-7 | quran-32-7 | ayat-khalq-tahapan | Khalq bertahap, observable | CLEAR |
| 32-7-9 | quran-32-7-9 | ayat-khalq-adam | Rangkaian penciptaan Adam penuh | CLEAR |
| 32-9 | quran-32-9 | ayat-tiupan-ruh | Nafakha fihi mir ruhihi | CLEAR |
| 33-40 | quran-33-40 | ayat-khataman-nabi | Khaataman nabiyyeen | CLEAR |
| 34-12-14 | quran-34-12-14 | ayat-sulaiman-kuasa | Kekuasaan atas angin dan jin | CLEAR |
| 35-16-17 | quran-35-16-17 | ayat-khalq-jadid | Binasakan dan ciptakan baru, tidak sulit | CLEAR |
| 36-82 | quran-36-82 | ayat-kun-fayakun | Amruhu idza arada syai-an | CLEAR |
| 37-96 | quran-37-96 | ayat-khalq-afal | Wallahu khalaqakum wa ma ta'malun | CLEAR |
| 38-30-40 | quran-38-30-40 | ayat-daud-sulaiman | Kekuasaan Daud dan Sulaiman | CLEAR |
| 39-42 | quran-39-42 | ayat-tawaffi | Wafat dan tidur jiwa | CLEAR |
| 42-27 | quran-42-27 | ayat-rezeki-terukur | Rezeki dilapangkan secukupnya | CLEAR |
| 50-15 | quran-50-15 | ayat-cipta-ulang | Kami tidak letih dengan penciptaan pertama | CLEAR |
| 51-56 | quran-51-56 | ayat-tujuan-ibadah | Ciptakan jin-manusia untuk beribadah | CLEAR |
| 53-49 | quran-53-49 | ayat-rabbusy-syira | Tuhan bintang Syi'ra | CLEAR |
| 54-11-15 | quran-54-11-15 | ayat-pintu-taufan | Pintu air dibuka | CLEAR |
| 55-26 | quran-55-26 | ayat-kullu-faan | Kullu man alaiha faan | CLEAR |
| 55-26-27 | quran-55-26-27 | ayat-wajh-kekal | Yabqa wajhu Rabbika dzul jalali | CLEAR |
| 55-33 | ar-rahman | ayat-batas-kuasa | Jin-manusia tak mampu menembus penjuru langit-bumi kecuali dengan kekuatan Allah | REKOMENDASI (verifikasi); alternatif keep `ar-rahman` sebagai pengecualian warisan |
| 66-6 | quran-66-6 | ayat-malaikat-taat | Tidak melanggar perintah Allah | CLEAR |
| 71-23 | quran-71-23 | ayat-berhala-nuh | Wadd, Suwa', Yaghuts, Ya'uq, Nasr | CLEAR |
| 72-1 | quran-72-1 | ayat-jin-mendengar | Rombongan jin mendengar Qur'an | CLEAR |
| 82-10-11 | quran-82-10-11 | ayat-kiraman-katibin | Malaikat pencatat | CLEAR |
| 89-6-8 | quran-89-6-8 | ayat-iram-ad | Iram Zaatil Imaad | CLEAR |
| 91-9-10 | quran-91-9-10 | ayat-qad-aflaha | Qad aflaha man zakkaahaa | CLEAR |
| 94-5-6 | quran-94-5-6 | ayat-usri-yusra | Ma'al usri yusra | CLEAR |
| 107-4-5 | quran-107-4-5 | ayat-sholat-lalai | Wail lil musallin, sholat tapi lalai | CLEAR |
| 112-1-4 | quran-112-1-4 | ayat-tawhid-ikhlas | Anchor tertinggi tawhid | CLEAR |
| 114-5 | quran-114-5 | ayat-waswas-dada | Waswas ke dalam dada manusia | CLEAR |
| 114-5-6 | quran-114-5-6 | ayat-waswas-setan | Setan yang membisikkan | CLEAR |

## Hasil verifikasi FLAG (2026-12-04) - disetujui owner 2026-12-05

Semua FLAG sudah diverifikasi ke teks verbatim module dalil. Ringkasan
rekomendasi + bukti:

1. **Kluster 39:42 (maut-final-commit)**, empat hadits beda peran:
   - `bukhari-595` → **hadits-qabdh-ruh**: pernyataan Allah menahan ruh
     saat menghendaki; versi lengkap (kisah tertidur miss Subuh + perintah
     azan, dari Abu Qatadah).
   - `bukhari-7471` → **hadits-ruh-dikembalikan**: varian pendek 595
     (Kitab at-Tauhid), fokus menahan-mengembalikan.
   - `bukhari-6320` → **hadits-doa-tidur**: doa sebelum tidur "jika Engkau
     menahan jiwaku, rahmatilah" (redaksi Bukhari: Bismika Rabbi).
   - `muslim-2714a` → **hadits-doa-ampunan**: paralel Muslim, pembeda
     redaksinya "Subhanaka Allahumma" + "faghfir laha".
2. **`bukhari-4981` + `muslim-152`**: KOREKSI atas draft awal saya. Keduanya
   hadits SAMA: tiap nabi diberi tanda kenabian, untuk Nabi Muhammad = wahyu,
   berharap umat terbanyak. Audit note di passage eksplisit: JANGAN
   menisbatkan model mukjizat/karamah ke hadits ini. Usulan lama
   "karamah-wali" salah penugasan. Rekomendasi baru: `hadits-tanda-nabawi`
   (4981) dan `hadits-umat-terbanyak` (152).
3. **`2-236`**: ayat mut'ah bagi istri yang diceraikan ("bagi yang mampu
   ... bagi yang tidak mampu"). Audit note di passage: pemakaiannya di
   framework adalah ANALOGI tanggung jawab sesuai kemampuan, bukan dalil
   langsung teori agency/tawakkal. Rekomendasi: `ayat-mutah`, nama jujur
   ke isi ayat, tidak overclaim.
4. **`55-33`**: jin-manusia tak mampu menembus penjuru langit-bumi kecuali
   dengan kekuatan Allah. Rekomendasi: `ayat-batas-kuasa`; alternatif keep
   `ar-rahman` sebagai pengecualian warisan (satu-satunya alias pra-batch).

## Eksekusi setelah approve

1. Script swap: per file, ganti nama alias di import line + typed refs
   sesuai mapping mechanical → owner-approved. Kolom FLAG-OWNER (7
   koordinat) tetap memakai alias mekanis sampai owner isi, kecuali owner
   isi sekaligus sebelum eksekusi.
2. `vdl validate .` + `vdl compile .` + cek dist (harus nol diff, alias
   tidak dirender).
3. Registry ini jadi file canonical di docs/plans/ (di-commit bersama
   hasil swap). Alias baru kelak WAJIB lewat tabel ini dulu: prefix kind,
   tema maksimal 2 kata, esensi dalil, unik per koordinat.
