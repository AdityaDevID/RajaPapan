<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-71-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-598-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-60-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **12 Des 2026, 18.16 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **71** |
| ✅ Selesai | 39 |
| 🚪 Ditinggalkan di tengah jalan | 32 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **598** |
| ♟️ Total langkah dimainkan (semua game) | 3.005 |
| 📖 Pembukaan berbeda yang muncul | 60 |
| 🎯 Rata-rata akurasi pemain (game selesai) | 91% |
| ⭐ Rata-rata bintang | 3,5 / 5 |
| 📅 Mulai tercatat | 12 Des 2026, 14.08 WIB |


## Hasil pertandingan

| Hasil | Jumlah | Porsi | |
|:--|--:|--:|:--|
| 🏆 Pemain menang | 2 | 5,1% | `█` |
| 🤝 Seri | 3 | 7,7% | `█` |
| 🤖 RajaPapanBot menang | 34 | 87,2% | `████████████` |

_Porsi dihitung dari pertandingan yang selesai. Menyerah dihitung sebagai kemenangan bot._
Pemain memegang Putih **66×** dan Hitam **5×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Pemula | 7 | 0 | 0 | 2 |
| Menengah | 47 | 2 | 0 | 26 |
| Jago | 3 | 0 | 1 | 1 |
| Maksimal | 14 | 0 | 2 | 5 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| !! Brilliant | 9 | 0,6% |
| ! Great | 45 | 3% |
| ★ Best | 805 | 53,6% |
| 📖 Book | 202 | 13,5% |
| ✓ Excellent | 132 | 8,8% |
| ✓ Good | 155 | 10,3% |
| ?! Inaccuracy | 71 | 4,7% |
| ? Mistake | 44 | 2,9% |
| ?? Blunder | 38 | 2,5% |

## ♟️ Langkah pertama (Putih)

- `e4` — 42× (59,2%)
- `d4` — 13× (18,3%)
- `f4` — 7× (9,9%)
- `Nc3` — 3× (4,2%)
- `d3` — 3× (4,2%)
- `Nf3` — 1× (1,4%)
- `g3` — 1× (1,4%)
- `c4` — 1× (1,4%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 60 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B02 | Alekhine Defense: Scandinavian Variation, Geschev Gambit | **3** | 3 / 0 | 0 | 0 | 2 |
| 2 | A03 | Bird Opening: Dutch Variation | **3** | 3 / 0 | 0 | 0 | 2 |
| 3 | C55 | Italian Game: Two Knights Defense | **3** | 3 / 0 | 0 | 0 | 1 |
| 4 | A02 | Bird Opening | **2** | 2 / 0 | 0 | 0 | 2 |
| 5 | A02 | Bird Opening: Lasker Gambit | **2** | 2 / 0 | 0 | 0 | 1 |
| 6 | A80 | Dutch Defense | **2** | 2 / 0 | 0 | 0 | 2 |
| 7 | A00 | Mieses Opening | **2** | 2 / 0 | 0 | 0 | 0 |
| 8 | B23 | Sicilian Defense: Closed, Traditional | **2** | 2 / 0 | 0 | 0 | 2 |
| 9 | B02 | Alekhine Defense: Scandinavian Variation | **1** | 1 / 0 | 0 | 0 | 0 |
| 10 | A00 | Barnes Opening | **1** | 1 / 0 | 0 | 0 | 1 |
| 11 | C27 | Bishop's Opening: Boden-Kieseritzky Gambit, Lichtenhein Defense | **1** | 1 / 0 | 0 | 0 | 0 |
| 12 | D00 | Blackmar-Diemer Gambit | **1** | 1 / 0 | 0 | 0 | 0 |
| 13 | B17 | Caro-Kann Defense: Karpov Variation | **1** | 1 / 0 | 0 | 0 | 1 |
| 14 | B11 | Caro-Kann Defense: Two Knights Attack, Mindeno Variation, Retreat Line | **1** | 1 / 0 | 0 | 0 | 1 |
| 15 | A20 | English Opening: King's English Variation | **1** | 1 / 0 | 0 | 0 | 0 |
| 16 | C47 | Four Knights Game: Scotch Variation Accepted | **1** | 1 / 0 | 0 | 0 | 1 |
| 17 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **1** | 1 / 0 | 0 | 0 | 0 |
| 18 | C00 | French Defense | **1** | 1 / 0 | 0 | 0 | 0 |
| 19 | C00 | French Defense: King's Indian Attack | **1** | 1 / 0 | 0 | 0 | 1 |
| 20 | C00 | French Defense: Knight Variation | **1** | 1 / 0 | 0 | 0 | 1 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 12 Des 2026, 18.16 WIB | 🚪 Ditinggalkan | Menengah | Zukertort Opening: Tennison Gambit | 7 |
| 12 Des 2026, 18.16 WIB | 🤖 Bot menang | Menengah | Van Geet Opening: Twyble Attack | 40 |
| 12 Des 2026, 18.11 WIB | 🚪 Ditinggalkan | Pemula | Modern Defense: Standard Defense | 36 |
| 12 Des 2026, 18.10 WIB | 🚪 Ditinggalkan | Menengah | Mieses Opening: Reversed Rat | 16 |
| 12 Des 2026, 18.09 WIB | 🚪 Ditinggalkan | Menengah | Bird Opening: Dutch Variation | 12 |
| 12 Des 2026, 18.06 WIB | 🚪 Ditinggalkan | Menengah | Mieses Opening | 8 |
| 12 Des 2026, 18.06 WIB | 🚪 Ditinggalkan | Menengah | Queen's Pawn Game | 12 |
| 12 Des 2026, 18.05 WIB | 🚪 Ditinggalkan | Menengah | English Opening: King's English Variation | 14 |
| 12 Des 2026, 18.05 WIB | 🤖 Bot menang | Menengah | Barnes Opening | 56 |
| 12 Des 2026, 18.01 WIB | 🚪 Ditinggalkan | Menengah | Bird Opening: Lasker Gambit | 10 |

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
