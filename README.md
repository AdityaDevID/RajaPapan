<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-110-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-937-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-89-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **13 Des 2026, 14.03 WIB**. Jangan diedit manual, nanti tertimpa.
>
> 📦 **Unduh dataset lengkap** (JSONL + PGN) di [Releases](https://github.com/AdityaDevID/RajaPapan/releases), dibuat otomatis tiap 100 game.

## Tentang project

RajaPapan Chess adalah website catur di mana pemain melawan **RajaPapanBot**. Tiap langkah pemain dinilai
engine Stockfish (Brilliant, Great, Best, Book, Excellent, Good, Inaccuracy, Mistake, Blunder).
Setiap pertandingan yang disimpan masuk ke repo ini sebagai data terbuka berlisensi **CC0 (domain publik)**:
pakai untuk belajar, riset, bikin bot, atau dataset latihan, tanpa perlu izin.
Yang disimpan hanya data catur (langkah, penilaian, hasil, level, pembukaan). **Tidak ada nama, IP, atau identitas pemain.**

## Ringkasan

| | |
|:--|--:|
| 🎮 Total pertandingan | **110** |
| ✅ Selesai | 66 |
| 🚪 Ditinggalkan di tengah jalan | 44 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **937** |
| ♟️ Total langkah dimainkan (semua game) | 4.572 |
| 📖 Pembukaan berbeda yang muncul | 89 |
| 🎯 Rata-rata akurasi pemain (game selesai) | 89% |
| ⭐ Rata-rata bintang | 3,2 / 5 |
| 📅 Mulai tercatat | 12 Des 2026, 14.08 WIB |


## Hasil pertandingan

| Hasil | Jumlah | Porsi | |
|:--|--:|--:|:--|
| 🏆 Pemain menang | 2 | 3% | `▏` |
| 🤝 Seri | 3 | 4,5% | `█` |
| 🤖 RajaPapanBot menang | 61 | 92,4% | `█████████████` |

_Porsi dihitung dari pertandingan yang selesai. Menyerah dihitung sebagai kemenangan bot._
Pemain memegang Putih **104×** dan Hitam **6×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Pemula | 13 | 0 | 0 | 7 |
| Menengah | 69 | 2 | 0 | 43 |
| Jago | 4 | 0 | 1 | 2 |
| Maksimal | 24 | 0 | 2 | 9 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| !! Brilliant | 10 | 0,4% |
| ! Great | 57 | 2,5% |
| ★ Best | 1.203 | 52,7% |
| 📖 Book | 291 | 12,7% |
| ✓ Excellent | 208 | 9,1% |
| ✓ Good | 231 | 10,1% |
| ?! Inaccuracy | 142 | 6,2% |
| ? Mistake | 86 | 3,8% |
| ?? Blunder | 56 | 2,5% |

## ♟️ Langkah pertama (Putih)

- `e4` — 65× (59,1%)
- `d4` — 19× (17,3%)
- `f4` — 7× (6,4%)
- `d3` — 4× (3,6%)
- `Nc3` — 3× (2,7%)
- `c4` — 3× (2,7%)
- `Nf3` — 2× (1,8%)
- `g3` — 2× (1,8%)
- `b4` — 2× (1,8%)
- `Nh3` — 1× (0,9%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 89 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B02 | Alekhine Defense: Scandinavian Variation, Geschev Gambit | **3** | 3 / 0 | 0 | 0 | 2 |
| 2 | A03 | Bird Opening: Dutch Variation | **3** | 3 / 0 | 0 | 0 | 2 |
| 3 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **3** | 3 / 0 | 0 | 0 | 2 |
| 4 | C55 | Italian Game: Two Knights Defense | **3** | 3 / 0 | 0 | 0 | 1 |
| 5 | B23 | Sicilian Defense: Closed, Traditional | **3** | 3 / 0 | 0 | 0 | 3 |
| 6 | A00 | Barnes Opening | **2** | 2 / 0 | 0 | 0 | 1 |
| 7 | A02 | Bird Opening | **2** | 2 / 0 | 0 | 0 | 2 |
| 8 | A02 | Bird Opening: Lasker Gambit | **2** | 2 / 0 | 0 | 0 | 1 |
| 9 | A80 | Dutch Defense | **2** | 2 / 0 | 0 | 0 | 2 |
| 10 | A20 | English Opening: King's English Variation | **2** | 2 / 0 | 0 | 0 | 1 |
| 11 | A45 | Indian Defense | **2** | 2 / 0 | 0 | 0 | 1 |
| 12 | A45 | Indian Defense: Omega Gambit | **2** | 2 / 0 | 0 | 0 | 2 |
| 13 | C20 | King's Pawn Opening | **2** | 2 / 0 | 0 | 0 | 2 |
| 14 | A00 | Mieses Opening | **2** | 2 / 0 | 0 | 0 | 0 |
| 15 | D00 | Queen's Pawn Game | **2** | 2 / 0 | 0 | 0 | 1 |
| 16 | C45 | Scotch Game: Classical Variation, Intermezzo Variation | **2** | 2 / 0 | 0 | 0 | 2 |
| 17 | B02 | Alekhine Defense: Scandinavian Variation | **1** | 1 / 0 | 0 | 0 | 0 |
| 18 | A00 | Amar Opening | **1** | 1 / 0 | 0 | 0 | 0 |
| 19 | D00 | Amazon Attack | **1** | 1 / 0 | 0 | 0 | 0 |
| 20 | C27 | Bishop's Opening: Boden-Kieseritzky Gambit, Lichtenhein Defense | **1** | 1 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 13 Des 2026, 14.03 WIB | 🤖 Bot menang | Maksimal | English Opening: King's English Variation | 34 |
| 13 Des 2026, 14.01 WIB | 🚪 Ditinggalkan | Menengah | Duras Gambit | 38 |
| 13 Des 2026, 13.56 WIB | 🤖 Bot menang | Pemula | Indian Defense: Omega Gambit | 46 |
| 13 Des 2026, 13.50 WIB | 🤖 Bot menang | Jago | Blackmar-Diemer Gambit: Blackmar Gambit | 42 |
| 13 Des 2026, 13.49 WIB | 🤖 Bot menang | Menengah | Polish Opening: Dutch Defense | 58 |
| 13 Des 2026, 13.44 WIB | 🤖 Bot menang | Menengah | Kádas Opening | 24 |
| 13 Des 2026, 13.41 WIB | 🤖 Bot menang | Menengah | Queen's Pawn Game | 28 |
| 13 Des 2026, 13.37 WIB | 🤖 Bot menang | Menengah | Zukertort Opening | 40 |
| 13 Des 2026, 13.37 WIB | 🤖 Bot menang | Pemula | Sicilian Defense: Hyperaccelerated Dragon | 62 |
| 13 Des 2026, 13.36 WIB | 🤖 Bot menang | Menengah | Indian Defense | 52 |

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
