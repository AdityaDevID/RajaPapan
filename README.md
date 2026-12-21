<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-10479-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-36682-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-1915-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **21 Des 2026, 16.21 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **10.479** |
| 🔌 Di antaranya dari API publik | 10.343 |
| ✅ Selesai | 10.424 |
| 🚪 Ditinggalkan di tengah jalan | 55 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **36.682** |
| ♟️ Total langkah dimainkan (semua game) | 1.353.395 |
| 📖 Pembukaan berbeda yang muncul | 1.915 |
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

- `e4` — 4.780× (45,6%)
- `d4` — 3.441× (32,8%)
- `c4` — 711× (6,8%)
- `Nf3` — 529× (5%)
- `Nc3` — 181× (1,7%)
- `f4` — 141× (1,3%)
- `b4` — 106× (1%)
- `g3` — 103× (1%)
- `b3` — 103× (1%)
- `g4` — 88× (0,8%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 1.915 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **76** | 3 / 0 | 0 | 0 | 2 |
| 2 | D07 | Queen's Gambit Declined: Chigorin Defense | **73** | 0 / 0 | 0 | 0 | 0 |
| 3 | E10 | Indian Defense: Anti-Nimzo-Indian | **69** | 0 / 0 | 0 | 0 | 0 |
| 4 | D38 | Queen's Gambit Declined: Ragozin Defense | **67** | 0 / 0 | 0 | 0 | 0 |
| 5 | B12 | Caro-Kann Defense | **63** | 0 / 0 | 0 | 0 | 0 |
| 6 | B01 | Scandinavian Defense: Marshall Variation | **58** | 0 / 0 | 0 | 0 | 0 |
| 7 | D02 | Queen's Pawn Game: London System | **56** | 0 / 0 | 0 | 0 | 0 |
| 8 | E61 | King's Indian Defense | **54** | 0 / 0 | 0 | 0 | 0 |
| 9 | A40 | Queen's Pawn Game: Modern Defense | **52** | 0 / 0 | 0 | 0 | 0 |
| 10 | E90 | King's Indian Defense: Normal Variation, Rare Defenses | **47** | 0 / 0 | 0 | 0 | 0 |
| 11 | E11 | Bogo-Indian Defense: Haiti Variation | **46** | 0 / 0 | 0 | 0 | 0 |
| 12 | C20 | King's Pawn Game | **46** | 0 / 0 | 0 | 0 | 0 |
| 13 | D00 | Queen's Pawn Game | **45** | 2 / 0 | 0 | 0 | 1 |
| 14 | A13 | English Opening: Agincourt Defense | **44** | 1 / 0 | 0 | 0 | 1 |
| 15 | C10 | French Defense: Hecht-Reefschläger Variation | **40** | 0 / 0 | 0 | 0 | 0 |
| 16 | A40 | Horwitz Defense | **39** | 0 / 0 | 0 | 0 | 0 |
| 17 | B06 | Modern Defense | **39** | 0 / 0 | 0 | 0 | 0 |
| 18 | C00 | French Defense: Normal Variation | **38** | 0 / 0 | 0 | 0 | 0 |
| 19 | A20 | English Opening: King's English Variation | **37** | 2 / 0 | 0 | 0 | 1 |
| 20 | A06 | Zukertort Opening | **37** | 1 / 0 | 0 | 0 | 1 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 21 Des 2026, 16.18 WIB | ⚫ Hitam menang | 🔌 API | Sicilian Defense: O'Kelly Variation, Yerevan System | 106 |
| 21 Des 2026, 16.18 WIB | 🤝 Seri | 🔌 API | King's Gambit Declined: Falkbeer Countergambit, Modern Transfer | 161 |
| 21 Des 2026, 16.17 WIB | ⚪ Putih menang | 🔌 API | Sodium Attack: Celadon Variation | 121 |
| 21 Des 2026, 16.17 WIB | 🤝 Seri | 🔌 API | Nimzo-Larsen Attack: English Variation | 63 |
| 21 Des 2026, 16.17 WIB | ⚪ Putih menang | 🔌 API | King's Gambit Accepted: King's Knight's Gambit | 167 |
| 21 Des 2026, 16.17 WIB | 🤝 Seri | 🔌 API | French Defense: Franco-Hiva Gambit Accepted | 82 |
| 21 Des 2026, 16.17 WIB | ⚫ Hitam menang | 🔌 API | Queen's Gambit Declined: Cambridge Springs Defense, Bogoljubow Variation | 174 |
| 21 Des 2026, 16.17 WIB | ⚫ Hitam menang | 🔌 API | Queen's Pawn Game: Chandler Gambit | 126 |
| 21 Des 2026, 16.17 WIB | ⚪ Putih menang | 🔌 API | Sicilian Defense: O'Kelly Variation, Normal System, Cortlever Gambit | 135 |
| 21 Des 2026, 16.16 WIB | 🤝 Seri | 🔌 API | Blackmar-Diemer Gambit Declined: Gedult Defense | 122 |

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
