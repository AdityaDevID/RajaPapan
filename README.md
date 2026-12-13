<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-115-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-987-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-93-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **13 Des 2026, 15.39 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **115** |
| ✅ Selesai | 70 |
| 🚪 Ditinggalkan di tengah jalan | 45 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **987** |
| ♟️ Total langkah dimainkan (semua game) | 4.780 |
| 📖 Pembukaan berbeda yang muncul | 93 |
| 🎯 Rata-rata akurasi pemain (game selesai) | 89% |
| ⭐ Rata-rata bintang | 3,0 / 5 |
| 📅 Mulai tercatat | 12 Des 2026, 14.08 WIB |


## Hasil pertandingan

| Hasil | Jumlah | Porsi | |
|:--|--:|--:|:--|
| 🏆 Pemain menang | 2 | 2,9% | `▏` |
| 🤝 Seri | 4 | 5,7% | `█` |
| 🤖 RajaPapanBot menang | 64 | 91,4% | `█████████████` |

_Porsi dihitung dari pertandingan yang selesai. Menyerah dihitung sebagai kemenangan bot._
Pemain memegang Putih **107×** dan Hitam **8×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Pemula | 14 | 0 | 1 | 7 |
| Menengah | 71 | 2 | 0 | 45 |
| Jago | 5 | 0 | 1 | 2 |
| Maksimal | 25 | 0 | 2 | 10 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| !! Brilliant | 10 | 0,4% |
| ! Great | 57 | 2,4% |
| ★ Best | 1.257 | 52,7% |
| 📖 Book | 300 | 12,6% |
| ✓ Excellent | 218 | 9,1% |
| ✓ Good | 246 | 10,3% |
| ?! Inaccuracy | 148 | 6,2% |
| ? Mistake | 94 | 3,9% |
| ?? Blunder | 57 | 2,4% |

## ♟️ Langkah pertama (Putih)

- `e4` — 66× (57,4%)
- `d4` — 21× (18,3%)
- `f4` — 8× (7%)
- `d3` — 4× (3,5%)
- `Nc3` — 3× (2,6%)
- `c4` — 3× (2,6%)
- `Nf3` — 2× (1,7%)
- `g3` — 2× (1,7%)
- `b4` — 2× (1,7%)
- `Nh3` — 1× (0,9%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 93 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | A03 | Bird Opening: Dutch Variation | **4** | 4 / 0 | 0 | 0 | 3 |
| 2 | B02 | Alekhine Defense: Scandinavian Variation, Geschev Gambit | **3** | 3 / 0 | 0 | 0 | 2 |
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
| 13 Des 2026, 15.39 WIB | 🤖 Bot menang | Menengah | Grob Opening | 32 |
| 13 Des 2026, 15.36 WIB | 🤖 Bot menang | Menengah | Bird Opening: Dutch Variation | 40 |
| 13 Des 2026, 14.14 WIB | 🤝 Seri | Pemula | Indian Defense: Pawn Push Variation | 62 |
| 13 Des 2026, 14.08 WIB | 🤖 Bot menang | Maksimal | Petrov's Defense: Damiano Variation, Kholmov Gambit | 29 |
| 13 Des 2026, 14.06 WIB | 🚪 Ditinggalkan | Jago | Old Indian Defense | 45 |
| 13 Des 2026, 14.03 WIB | 🤖 Bot menang | Maksimal | English Opening: King's English Variation | 34 |
| 13 Des 2026, 14.01 WIB | 🚪 Ditinggalkan | Menengah | Duras Gambit | 38 |
| 13 Des 2026, 13.56 WIB | 🤖 Bot menang | Pemula | Indian Defense: Omega Gambit | 46 |
| 13 Des 2026, 13.50 WIB | 🤖 Bot menang | Jago | Blackmar-Diemer Gambit: Blackmar Gambit | 42 |
| 13 Des 2026, 13.49 WIB | 🤖 Bot menang | Menengah | Polish Opening: Dutch Defense | 58 |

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
