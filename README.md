<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-77-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-645-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-65-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **12 Des 2026, 18.48 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **77** |
| ✅ Selesai | 42 |
| 🚪 Ditinggalkan di tengah jalan | 35 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **645** |
| ♟️ Total langkah dimainkan (semua game) | 3.211 |
| 📖 Pembukaan berbeda yang muncul | 65 |
| 🎯 Rata-rata akurasi pemain (game selesai) | 90% |
| ⭐ Rata-rata bintang | 3,5 / 5 |
| 📅 Mulai tercatat | 12 Des 2026, 14.08 WIB |


## Hasil pertandingan

| Hasil | Jumlah | Porsi | |
|:--|--:|--:|:--|
| 🏆 Pemain menang | 2 | 4,8% | `█` |
| 🤝 Seri | 3 | 7,1% | `█` |
| 🤖 RajaPapanBot menang | 37 | 88,1% | `████████████` |

_Porsi dihitung dari pertandingan yang selesai. Menyerah dihitung sebagai kemenangan bot._
Pemain memegang Putih **72×** dan Hitam **5×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Pemula | 9 | 0 | 0 | 4 |
| Menengah | 49 | 2 | 0 | 27 |
| Jago | 3 | 0 | 1 | 1 |
| Maksimal | 16 | 0 | 2 | 5 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| !! Brilliant | 10 | 0,6% |
| ! Great | 46 | 2,9% |
| ★ Best | 850 | 53% |
| 📖 Book | 217 | 13,5% |
| ✓ Excellent | 140 | 8,7% |
| ✓ Good | 165 | 10,3% |
| ?! Inaccuracy | 83 | 5,2% |
| ? Mistake | 50 | 3,1% |
| ?? Blunder | 43 | 2,7% |

## ♟️ Langkah pertama (Putih)

- `e4` — 46× (59,7%)
- `d4` — 14× (18,2%)
- `f4` — 7× (9,1%)
- `Nc3` — 3× (3,9%)
- `d3` — 3× (3,9%)
- `c4` — 2× (2,6%)
- `Nf3` — 1× (1,3%)
- `g3` — 1× (1,3%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 65 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B02 | Alekhine Defense: Scandinavian Variation, Geschev Gambit | **3** | 3 / 0 | 0 | 0 | 2 |
| 2 | A03 | Bird Opening: Dutch Variation | **3** | 3 / 0 | 0 | 0 | 2 |
| 3 | C55 | Italian Game: Two Knights Defense | **3** | 3 / 0 | 0 | 0 | 1 |
| 4 | A02 | Bird Opening | **2** | 2 / 0 | 0 | 0 | 2 |
| 5 | A02 | Bird Opening: Lasker Gambit | **2** | 2 / 0 | 0 | 0 | 1 |
| 6 | A80 | Dutch Defense | **2** | 2 / 0 | 0 | 0 | 2 |
| 7 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **2** | 2 / 0 | 0 | 0 | 1 |
| 8 | A00 | Mieses Opening | **2** | 2 / 0 | 0 | 0 | 0 |
| 9 | B23 | Sicilian Defense: Closed, Traditional | **2** | 2 / 0 | 0 | 0 | 2 |
| 10 | B02 | Alekhine Defense: Scandinavian Variation | **1** | 1 / 0 | 0 | 0 | 0 |
| 11 | D00 | Amazon Attack | **1** | 1 / 0 | 0 | 0 | 0 |
| 12 | A00 | Barnes Opening | **1** | 1 / 0 | 0 | 0 | 1 |
| 13 | C27 | Bishop's Opening: Boden-Kieseritzky Gambit, Lichtenhein Defense | **1** | 1 / 0 | 0 | 0 | 0 |
| 14 | D00 | Blackmar-Diemer Gambit | **1** | 1 / 0 | 0 | 0 | 0 |
| 15 | B17 | Caro-Kann Defense: Karpov Variation | **1** | 1 / 0 | 0 | 0 | 1 |
| 16 | B11 | Caro-Kann Defense: Two Knights Attack, Mindeno Variation, Retreat Line | **1** | 1 / 0 | 0 | 0 | 1 |
| 17 | A13 | English Opening: Agincourt Defense | **1** | 1 / 0 | 0 | 0 | 1 |
| 18 | A20 | English Opening: King's English Variation | **1** | 1 / 0 | 0 | 0 | 0 |
| 19 | C47 | Four Knights Game: Scotch Variation Accepted | **1** | 1 / 0 | 0 | 0 | 1 |
| 20 | C00 | French Defense | **1** | 1 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 12 Des 2026, 18.47 WIB | 🤖 Bot menang | Menengah | Four Knights Game: Spanish Variation, Double Spanish | 62 |
| 12 Des 2026, 18.43 WIB | 🚪 Ditinggalkan | Maksimal | Sicilian Defense: Closed, Anti-Sveshnikov Variation | 18 |
| 12 Des 2026, 18.42 WIB | 🤖 Bot menang | Pemula | King's Pawn Opening | 46 |
| 12 Des 2026, 18.41 WIB | 🚪 Ditinggalkan | Maksimal | French Defense: Two Knights Variation | 8 |
| 12 Des 2026, 18.39 WIB | 🤖 Bot menang | Pemula | English Opening: Agincourt Defense | 42 |
| 12 Des 2026, 18.36 WIB | 🚪 Ditinggalkan | Menengah | Amazon Attack | 30 |
| 12 Des 2026, 18.16 WIB | 🚪 Ditinggalkan | Menengah | Zukertort Opening: Tennison Gambit | 7 |
| 12 Des 2026, 18.16 WIB | 🤖 Bot menang | Menengah | Van Geet Opening: Twyble Attack | 40 |
| 12 Des 2026, 18.11 WIB | 🚪 Ditinggalkan | Pemula | Modern Defense: Standard Defense | 36 |
| 12 Des 2026, 18.10 WIB | 🚪 Ditinggalkan | Menengah | Mieses Opening: Reversed Rat | 16 |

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
