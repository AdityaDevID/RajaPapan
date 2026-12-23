<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-19157-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-45422-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-2290-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **23 Des 2026, 12.03 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **19.157** |
| 🔌 Di antaranya dari API publik | 19.021 |
| ✅ Selesai | 19.102 |
| 🚪 Ditinggalkan di tengah jalan | 55 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **45.422** |
| ♟️ Total langkah dimainkan (semua game) | 2.512.978 |
| 📖 Pembukaan berbeda yang muncul | 2.290 |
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

- `e4` — 8.694× (45,4%)
- `d4` — 6.191× (32,3%)
- `c4` — 1.399× (7,3%)
- `Nf3` — 924× (4,8%)
- `Nc3` — 329× (1,7%)
- `f4` — 246× (1,3%)
- `b4` — 234× (1,2%)
- `b3` — 187× (1%)
- `g3` — 174× (0,9%)
- `g4` — 159× (0,8%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 2.290 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **140** | 3 / 0 | 0 | 0 | 2 |
| 2 | E10 | Indian Defense: Anti-Nimzo-Indian | **123** | 0 / 0 | 0 | 0 | 0 |
| 3 | D07 | Queen's Gambit Declined: Chigorin Defense | **113** | 0 / 0 | 0 | 0 | 0 |
| 4 | E90 | King's Indian Defense: Normal Variation, Rare Defenses | **112** | 0 / 0 | 0 | 0 | 0 |
| 5 | D38 | Queen's Gambit Declined: Ragozin Defense | **106** | 0 / 0 | 0 | 0 | 0 |
| 6 | E61 | King's Indian Defense | **94** | 0 / 0 | 0 | 0 | 0 |
| 7 | C10 | French Defense: Hecht-Reefschläger Variation | **91** | 0 / 0 | 0 | 0 | 0 |
| 8 | E11 | Bogo-Indian Defense: Haiti Variation | **90** | 0 / 0 | 0 | 0 | 0 |
| 9 | A13 | English Opening: Agincourt Defense | **71** | 1 / 0 | 0 | 0 | 1 |
| 10 | D15 | Slav Defense: Geller Gambit | **71** | 0 / 0 | 0 | 0 | 0 |
| 11 | B50 | Sicilian Defense | **70** | 1 / 0 | 0 | 0 | 1 |
| 12 | B06 | Modern Defense | **69** | 0 / 0 | 0 | 0 | 0 |
| 13 | D53 | Queen's Gambit Declined | **68** | 0 / 1 | 0 | 0 | 0 |
| 14 | A40 | Queen's Pawn Game: Modern Defense | **68** | 0 / 0 | 0 | 0 | 0 |
| 15 | B12 | Caro-Kann Defense | **65** | 0 / 0 | 0 | 0 | 0 |
| 16 | B01 | Scandinavian Defense: Marshall Variation | **61** | 0 / 0 | 0 | 0 | 0 |
| 17 | C45 | Scotch Game: Schmidt Variation | **61** | 1 / 0 | 0 | 0 | 1 |
| 18 | D02 | Queen's Pawn Game: London System | **59** | 0 / 0 | 0 | 0 | 0 |
| 19 | D00 | Blackmar-Diemer Gambit Accepted: Pietrowsky Defense | **57** | 0 / 0 | 0 | 0 | 0 |
| 20 | D00 | Queen's Pawn Game | **56** | 2 / 0 | 0 | 0 | 1 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 23 Des 2026, 12.00 WIB | 🤝 Seri | 🔌 API | Alekhine Defense: Krejcik Variation, Krejcik Gambit | 75 |
| 23 Des 2026, 12.00 WIB | 🤝 Seri | 🔌 API | Alekhine Defense: Modern Variation, Schmid Variation | 152 |
| 23 Des 2026, 12.00 WIB | ⚪ Putih menang | 🔌 API | Zukertort Opening: Queen's Gambit Invitation | 219 |
| 23 Des 2026, 12.00 WIB | 🤝 Seri | 🔌 API | Queen's Pawn Game: Colle System | 115 |
| 23 Des 2026, 12.00 WIB | ⚪ Putih menang | 🔌 API | Queen's Gambit Declined: Albin Countergambit, Spassky Variation | 119 |
| 23 Des 2026, 12.00 WIB | ⚫ Hitam menang | 🔌 API | Sicilian Defense | 124 |
| 23 Des 2026, 11.59 WIB | ⚫ Hitam menang | 🔌 API | Polish Opening: Zukertort System | 76 |
| 23 Des 2026, 11.59 WIB | 🤝 Seri | 🔌 API | French Defense: Tarrasch Variation, Open System, Main Line | 101 |
| 23 Des 2026, 11.59 WIB | 🤝 Seri | 🔌 API | Indian Defense: Medusa Gambit | 184 |
| 23 Des 2026, 11.59 WIB | ⚫ Hitam menang | 🔌 API | Sicilian Defense: Closed | 146 |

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
