<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-96-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-800-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-80-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **13 Des 2026, 13.32 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **96** |
| ✅ Selesai | 53 |
| 🚪 Ditinggalkan di tengah jalan | 43 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **800** |
| ♟️ Total langkah dimainkan (semua game) | 3.968 |
| 📖 Pembukaan berbeda yang muncul | 80 |
| 🎯 Rata-rata akurasi pemain (game selesai) | 90% |
| ⭐ Rata-rata bintang | 3,5 / 5 |
| 📅 Mulai tercatat | 12 Des 2026, 14.08 WIB |


## Hasil pertandingan

| Hasil | Jumlah | Porsi | |
|:--|--:|--:|:--|
| 🏆 Pemain menang | 2 | 3,8% | `█` |
| 🤝 Seri | 3 | 5,7% | `█` |
| 🤖 RajaPapanBot menang | 48 | 90,6% | `█████████████` |

_Porsi dihitung dari pertandingan yang selesai. Menyerah dihitung sebagai kemenangan bot._
Pemain memegang Putih **90×** dan Hitam **6×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Pemula | 10 | 0 | 0 | 4 |
| Menengah | 61 | 2 | 0 | 36 |
| Jago | 3 | 0 | 1 | 1 |
| Maksimal | 22 | 0 | 2 | 7 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| !! Brilliant | 10 | 0,5% |
| ! Great | 54 | 2,7% |
| ★ Best | 1.030 | 52% |
| 📖 Book | 268 | 13,5% |
| ✓ Excellent | 180 | 9,1% |
| ✓ Good | 199 | 10% |
| ?! Inaccuracy | 122 | 6,2% |
| ? Mistake | 69 | 3,5% |
| ?? Blunder | 50 | 2,5% |

## ♟️ Langkah pertama (Putih)

- `e4` — 60× (62,5%)
- `d4` — 15× (15,6%)
- `f4` — 7× (7,3%)
- `d3` — 4× (4,2%)
- `Nc3` — 3× (3,1%)
- `c4` — 2× (2,1%)
- `Nf3` — 1× (1%)
- `g3` — 1× (1%)
- `Nh3` — 1× (1%)
- `b4` — 1× (1%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 80 pembukaan →](OPENINGS.md)**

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
| 10 | A00 | Mieses Opening | **2** | 2 / 0 | 0 | 0 | 0 |
| 11 | C45 | Scotch Game: Classical Variation, Intermezzo Variation | **2** | 2 / 0 | 0 | 0 | 2 |
| 12 | B02 | Alekhine Defense: Scandinavian Variation | **1** | 1 / 0 | 0 | 0 | 0 |
| 13 | A00 | Amar Opening | **1** | 1 / 0 | 0 | 0 | 0 |
| 14 | D00 | Amazon Attack | **1** | 1 / 0 | 0 | 0 | 0 |
| 15 | C27 | Bishop's Opening: Boden-Kieseritzky Gambit, Lichtenhein Defense | **1** | 1 / 0 | 0 | 0 | 0 |
| 16 | D00 | Blackmar-Diemer Gambit | **1** | 1 / 0 | 0 | 0 | 0 |
| 17 | B15 | Caro-Kann Defense: Gurgenidze System | **1** | 1 / 0 | 0 | 0 | 1 |
| 18 | B17 | Caro-Kann Defense: Karpov Variation | **1** | 1 / 0 | 0 | 0 | 1 |
| 19 | B11 | Caro-Kann Defense: Two Knights Attack, Mindeno Variation, Retreat Line | **1** | 1 / 0 | 0 | 0 | 1 |
| 20 | A13 | English Opening: Agincourt Defense | **1** | 1 / 0 | 0 | 0 | 1 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 13 Des 2026, 13.32 WIB | 🤖 Bot menang | Maksimal | Latvian Gambit: Mayet Attack, Strautins Gambit | 23 |
| 13 Des 2026, 13.25 WIB | 🚪 Ditinggalkan | Maksimal | Saragossa Opening | 12 |
| 13 Des 2026, 13.24 WIB | 🚪 Ditinggalkan | Pemula | Polish Opening: Outflank Variation | 10 |
| 13 Des 2026, 13.16 WIB | 🚪 Ditinggalkan | Menengah | Barnes Opening | 34 |
| 13 Des 2026, 07.34 WIB | 🤖 Bot menang | Menengah | Caro-Kann Defense: Gurgenidze System | 64 |
| 13 Des 2026, 04.12 WIB | 🤖 Bot menang | Menengah | Sicilian Defense: Closed, Traditional | 50 |
| 12 Des 2026, 20.36 WIB | 🚪 Ditinggalkan | Menengah | Scotch Game: Göring Gambit | 44 |
| 12 Des 2026, 20.25 WIB | 🤖 Bot menang | Menengah | King's Pawn Game: Dresden Opening | 28 |
| 12 Des 2026, 19.48 WIB | 🤖 Bot menang | Menengah | Sicilian Defense | 58 |
| 12 Des 2026, 19.41 WIB | 🤖 Bot menang | Menengah | King's Gambit Accepted: King's Knight's Gambit | 64 |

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
