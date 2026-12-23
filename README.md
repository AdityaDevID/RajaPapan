<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-20082-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-46126-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-2309-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **23 Des 2026, 14.55 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **20.082** |
| 🔌 Di antaranya dari API publik | 19.946 |
| ✅ Selesai | 20.027 |
| 🚪 Ditinggalkan di tengah jalan | 55 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **46.126** |
| ♟️ Total langkah dimainkan (semua game) | 2.637.478 |
| 📖 Pembukaan berbeda yang muncul | 2.309 |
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

- `e4` — 9.118× (45,4%)
- `d4` — 6.464× (32,2%)
- `c4` — 1.457× (7,3%)
- `Nf3` — 966× (4,8%)
- `Nc3` — 355× (1,8%)
- `f4` — 259× (1,3%)
- `b4` — 248× (1,2%)
- `g3` — 192× (1%)
- `b3` — 191× (1%)
- `g4` — 167× (0,8%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 2.309 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **150** | 3 / 0 | 0 | 0 | 2 |
| 2 | E10 | Indian Defense: Anti-Nimzo-Indian | **126** | 0 / 0 | 0 | 0 | 0 |
| 3 | E90 | King's Indian Defense: Normal Variation, Rare Defenses | **116** | 0 / 0 | 0 | 0 | 0 |
| 4 | D07 | Queen's Gambit Declined: Chigorin Defense | **116** | 0 / 0 | 0 | 0 | 0 |
| 5 | D38 | Queen's Gambit Declined: Ragozin Defense | **111** | 0 / 0 | 0 | 0 | 0 |
| 6 | E61 | King's Indian Defense | **106** | 0 / 0 | 0 | 0 | 0 |
| 7 | E11 | Bogo-Indian Defense: Haiti Variation | **97** | 0 / 0 | 0 | 0 | 0 |
| 8 | C10 | French Defense: Hecht-Reefschläger Variation | **94** | 0 / 0 | 0 | 0 | 0 |
| 9 | D15 | Slav Defense: Geller Gambit | **73** | 0 / 0 | 0 | 0 | 0 |
| 10 | B50 | Sicilian Defense | **72** | 1 / 0 | 0 | 0 | 1 |
| 11 | A13 | English Opening: Agincourt Defense | **71** | 1 / 0 | 0 | 0 | 1 |
| 12 | B06 | Modern Defense | **71** | 0 / 0 | 0 | 0 | 0 |
| 13 | A40 | Queen's Pawn Game: Modern Defense | **70** | 0 / 0 | 0 | 0 | 0 |
| 14 | D53 | Queen's Gambit Declined | **68** | 0 / 1 | 0 | 0 | 0 |
| 15 | B12 | Caro-Kann Defense | **65** | 0 / 0 | 0 | 0 | 0 |
| 16 | C45 | Scotch Game: Schmidt Variation | **64** | 1 / 0 | 0 | 0 | 1 |
| 17 | D00 | Blackmar-Diemer Gambit Accepted: Pietrowsky Defense | **61** | 0 / 0 | 0 | 0 | 0 |
| 18 | D02 | Queen's Pawn Game: London System | **61** | 0 / 0 | 0 | 0 | 0 |
| 19 | B01 | Scandinavian Defense: Marshall Variation | **61** | 0 / 0 | 0 | 0 | 0 |
| 20 | D00 | Queen's Pawn Game | **58** | 2 / 0 | 0 | 0 | 1 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 23 Des 2026, 14.51 WIB | ⚫ Hitam menang | 🔌 API | French Defense: Banzai-Leong Gambit, Pinova Gambit | 144 |
| 23 Des 2026, 14.51 WIB | ⚫ Hitam menang | 🔌 API | Ponziani Opening: Vukovic Gambit | 148 |
| 23 Des 2026, 14.50 WIB | ⚪ Putih menang | 🔌 API | Pirc Defense: Austrian Attack | 191 |
| 23 Des 2026, 14.50 WIB | ⚫ Hitam menang | 🔌 API | Van Geet Opening: Novosibirsk Variation | 114 |
| 23 Des 2026, 14.50 WIB | ⚫ Hitam menang | 🔌 API | Four Knights Game: Spanish Variation, Double Spanish | 122 |
| 23 Des 2026, 14.50 WIB | 🤝 Seri | 🔌 API | English Opening: King's English Variation, Reversed Closed Sicilian | 177 |
| 23 Des 2026, 14.49 WIB | ⚪ Putih menang | 🔌 API | Sicilian Defense: O'Kelly Variation, Normal System, Smith-Morra Line | 147 |
| 23 Des 2026, 14.49 WIB | ⚫ Hitam menang | 🔌 API | Indian Defense: Budapest Gambit Accepted, Fajarowicz Defense, Steiner Variation | 124 |
| 23 Des 2026, 14.49 WIB | ⚫ Hitam menang | 🔌 API | Anderssen's Opening | 122 |
| 23 Des 2026, 14.49 WIB | ⚫ Hitam menang | 🔌 API | Queen's Indian Defense: Kasparov Variation | 100 |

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
