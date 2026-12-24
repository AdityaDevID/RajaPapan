<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-25491-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-49802-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-2405-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **24 Des 2026, 16.20 WIB**. Jangan diedit manual, nanti tertimpa.
>
> 📦 **Unduh dataset lengkap** (JSONL + PGN) di [Releases](https://github.com/AdityaDevID/RajaPapan/releases), dibuat otomatis tiap 100 game.

## Tentang project

RajaPapan Chess adalah website catur di mana pemain melawan **RajaPapanBot**. Tiap langkah pemain dinilai
engine Stockfish (Brilliant, Great, Best, Book, Excellent, Good, Inaccuracy, Mistake, Blunder).
Setiap pertandingan yang disimpan masuk ke repo ini sebagai data terbuka berlisensi **CC0 (domain publik)**:
pakai untuk belajar, riset, bikin bot, atau dataset latihan, tanpa perlu izin.
Selain dari website, game lengkap yang dikirim lewat **API publik** (`/review`, atau `/analyze` dan `/move` saat game berakhir) juga ikut tercatat, ditandai `src: "api"`; pengirim bisa menolak dengan `record: false`.
Yang disimpan hanya data catur (langkah, penilaian, hasil, level, pembukaan). **Tidak ada nama, IP, API key, atau identitas pemain.**

## Ringkasan

| | |
|:--|--:|
| 🎮 Total pertandingan | **25.491** |
| 🔌 Di antaranya dari API publik | 25.355 |
| ✅ Selesai | 25.436 |
| 🚪 Ditinggalkan di tengah jalan | 55 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **49.802** |
| ♟️ Total langkah dimainkan (semua game) | 3.365.972 |
| 📖 Pembukaan berbeda yang muncul | 2.405 |
| 🎯 Rata-rata akurasi pemain (game selesai) | 89% |
| ⭐ Rata-rata bintang | 3,0 / 5 |
| 📅 Mulai tercatat | 12 Des 2026, 14.08 WIB |


## Hasil pertandingan

| Hasil | Jumlah | Porsi | |
|:--|--:|--:|:--|
| 🏆 Pemain menang | 2 | 2,4% | `▏` |
| 🤝 Seri | 4 | 4,9% | `█` |
| 🤖 RajaPapanBot menang | 76 | 92,7% | `█████████████` |

_Porsi dihitung dari pertandingan yang selesai di website. Menyerah dihitung sebagai kemenangan bot. Game dari API tidak punya sisi pemain, jadi tidak ikut tabel hasil, level, dan kualitas langkah._
Pemain memegang Putih **126×** dan Hitam **10×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Pemula | 15 | 0 | 1 | 8 |
| Menengah | 85 | 2 | 0 | 53 |
| Jago | 5 | 0 | 1 | 2 |
| Maksimal | 31 | 0 | 2 | 13 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| !! Brilliant | 10 | 0,4% |
| ! Great | 64 | 2,3% |
| ★ Best | 1.483 | 52,2% |
| 📖 Book | 357 | 12,6% |
| ✓ Excellent | 273 | 9,6% |
| ✓ Good | 295 | 10,4% |
| ?! Inaccuracy | 176 | 6,2% |
| ? Mistake | 122 | 4,3% |
| ?? Blunder | 61 | 2,1% |

## ♟️ Langkah pertama (Putih)

- `e4` — 11.521× (45,2%)
- `d4` — 8.169× (32%)
- `c4` — 1.874× (7,4%)
- `Nf3` — 1.222× (4,8%)
- `Nc3` — 464× (1,8%)
- `f4` — 347× (1,4%)
- `b4` — 327× (1,3%)
- `g3` — 255× (1%)
- `b3` — 235× (0,9%)
- `g4` — 229× (0,9%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 2.405 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **177** | 3 / 0 | 0 | 0 | 2 |
| 2 | E90 | King's Indian Defense: Normal Variation, Rare Defenses | **163** | 0 / 0 | 0 | 0 | 0 |
| 3 | E10 | Indian Defense: Anti-Nimzo-Indian | **144** | 0 / 0 | 0 | 0 | 0 |
| 4 | D07 | Queen's Gambit Declined: Chigorin Defense | **142** | 0 / 0 | 0 | 0 | 0 |
| 5 | D38 | Queen's Gambit Declined: Ragozin Defense | **141** | 0 / 0 | 0 | 0 | 0 |
| 6 | E61 | King's Indian Defense | **137** | 0 / 0 | 0 | 0 | 0 |
| 7 | E11 | Bogo-Indian Defense: Haiti Variation | **129** | 0 / 0 | 0 | 0 | 0 |
| 8 | C10 | French Defense: Hecht-Reefschläger Variation | **119** | 0 / 0 | 0 | 0 | 0 |
| 9 | D53 | Queen's Gambit Declined | **92** | 0 / 1 | 0 | 0 | 0 |
| 10 | A40 | Queen's Pawn Game: Modern Defense | **89** | 0 / 0 | 0 | 0 | 0 |
| 11 | B50 | Sicilian Defense | **89** | 1 / 0 | 0 | 0 | 1 |
| 12 | D15 | Slav Defense: Geller Gambit | **88** | 0 / 0 | 0 | 0 | 0 |
| 13 | A13 | English Opening: Agincourt Defense | **82** | 1 / 0 | 0 | 0 | 1 |
| 14 | C45 | Scotch Game: Schmidt Variation | **82** | 1 / 0 | 0 | 0 | 1 |
| 15 | B06 | Modern Defense | **81** | 0 / 0 | 0 | 0 | 0 |
| 16 | D02 | Queen's Pawn Game: London System | **71** | 0 / 0 | 0 | 0 | 0 |
| 17 | B21 | Sicilian Defense: Smith-Morra Gambit Accepted | **71** | 0 / 0 | 0 | 0 | 0 |
| 18 | D00 | Blackmar-Diemer Gambit Accepted: Pietrowsky Defense | **69** | 0 / 0 | 0 | 0 | 0 |
| 19 | A56 | Benoni Defense: Hromádka System | **67** | 0 / 0 | 0 | 0 | 0 |
| 20 | B12 | Caro-Kann Defense | **65** | 0 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 24 Des 2026, 16.17 WIB | 🤝 Seri | 🔌 API | Pterodactyl Defense: Austrian, Austriadactylus Western | 119 |
| 24 Des 2026, 16.17 WIB | 🤝 Seri | 🔌 API | King's Gambit Declined: Classical Variation | 119 |
| 24 Des 2026, 16.16 WIB | 🤝 Seri | 🔌 API | Sicilian Defense: Closed, Botvinnik Defense, with f4 | 81 |
| 24 Des 2026, 16.16 WIB | ⚫ Hitam menang | 🔌 API | Caro-Kann Defense: Advance Variation, Botvinnik-Carls Defense | 126 |
| 24 Des 2026, 16.16 WIB | ⚫ Hitam menang | 🔌 API | English Opening: Agincourt Defense, Catalan Defense | 86 |
| 24 Des 2026, 16.16 WIB | ⚪ Putih menang | 🔌 API | Nimzowitsch Defense: Hornung Gambit | 119 |
| 24 Des 2026, 16.16 WIB | ⚪ Putih menang | 🔌 API | Bishop's Opening: Vienna Hybrid | 143 |
| 24 Des 2026, 16.16 WIB | ⚪ Putih menang | 🔌 API | English Opening: Jaenisch Gambit | 91 |
| 24 Des 2026, 16.16 WIB | ⚫ Hitam menang | 🔌 API | English Opening: King's English Variation, Two Knights Variation, Smyslov System | 120 |
| 24 Des 2026, 16.15 WIB | ⚫ Hitam menang | 🔌 API | Van Geet Opening: Tübingen Gambit | 138 |

## 🗂️ Cara data disimpan

```
main                    ← kamu di sini (README, statistik, lisensi)
e4, d4, Nf3, ...        ← satu branch per langkah pertama Putih
 └─ logs.json           ← game yang diawali langkah itu
 └─ e5/logs.json        ← game yang diawali 1.e4 e5
     └─ Nf3/logs.json   ← 1.e4 e5 2.Nf3 ... (sampai 12 langkah)
```

Setiap folder punya `logs.json` (jumlah game, hasil, dan 20 game terbaru) serta file `LICENSE`.
Detail skema ada di [DATA_FORMAT.md](DATA_FORMAT.md). Statistik mentah (yang dipakai README ini) ada di [stats.json](stats.json).

Contoh belajar cepat dengan `jq`:

```bash
git clone --branch e4 --single-branch https://github.com/AdityaDevID/RajaPapan.git rajapapan-e4
cd rajapapan-e4
jq '{count, results}' e5/Nf3/Nc6/logs.json     # statistik 1.e4 e5 2.Nf3 Nc6
jq -r '.games[].moves | join(" ")' logs.json   # semua game terbaru di cabang ini
```

## 📜 Lisensi & atribusi

- **Data** (semua `logs.json`, `stats.json`, README ini): [CC0 1.0 Universal](LICENSE), domain publik. Silakan dipakai bebas.
- Nama & kode ECO pembukaan: [lichess-org/chess-openings](https://github.com/lichess-org/chess-openings) (CC0).
- Penilaian langkah memakai [Stockfish](https://stockfishchess.org/) (GPLv3).
Rincian lengkap di [NOTICE.md](NOTICE.md). Mau mengutip? Lihat [CITATION.cff](CITATION.cff).

---

<div align="center">
Dibuat oleh <a href="https://github.com/AdityaDevID">AdityaDevID</a> · English: open chess game data (CC0) from RajaPapan Chess, updated automatically.
</div>
