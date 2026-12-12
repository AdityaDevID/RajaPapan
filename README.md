<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-37-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-298-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-33-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **12 Des 2026, 16.51 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **37** |
| ✅ Selesai | 22 |
| 🚪 Ditinggalkan di tengah jalan | 15 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **298** |
| ♟️ Total langkah dimainkan (semua game) | 1.888 |
| 📖 Pembukaan berbeda yang muncul | 33 |
| 🎯 Rata-rata akurasi pemain (game selesai) | 93% |
| ⭐ Rata-rata bintang | 3,5 / 5 |
| 📅 Mulai tercatat | 12 Des 2026, 14.08 WIB |


## Hasil pertandingan

| Hasil | Jumlah | Porsi | |
|:--|--:|--:|:--|
| 🏆 Pemain menang | 2 | 9,1% | `█` |
| 🤝 Seri | 3 | 13,6% | `██` |
| 🤖 RajaPapanBot menang | 17 | 77,3% | `███████████` |

_Porsi dihitung dari pertandingan yang selesai. Menyerah dihitung sebagai kemenangan bot._
Pemain memegang Putih **37×** dan Hitam **0×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Pemula | 4 | 0 | 0 | 1 |
| Menengah | 25 | 2 | 0 | 13 |
| Jago | 2 | 0 | 1 | 0 |
| Maksimal | 6 | 0 | 2 | 3 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| !! Brilliant | 8 | 0,8% |
| ! Great | 40 | 4,2% |
| ★ Best | 525 | 55,6% |
| 📖 Book | 128 | 13,5% |
| ✓ Excellent | 70 | 7,4% |
| ✓ Good | 95 | 10,1% |
| ?! Inaccuracy | 36 | 3,8% |
| ? Mistake | 23 | 2,4% |
| ?? Blunder | 20 | 2,1% |

## ♟️ Langkah pertama (Putih)

- `e4` — 31× (83,8%)
- `d4` — 3× (8,1%)
- `Nf3` — 1× (2,7%)
- `Nc3` — 1× (2,7%)
- `g3` — 1× (2,7%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 33 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B02 | Alekhine Defense: Scandinavian Variation, Geschev Gambit | **3** | 3 / 0 | 0 | 0 | 2 |
| 2 | C55 | Italian Game: Two Knights Defense | **3** | 3 / 0 | 0 | 0 | 1 |
| 3 | B02 | Alekhine Defense: Scandinavian Variation | **1** | 1 / 0 | 0 | 0 | 0 |
| 4 | C27 | Bishop's Opening: Boden-Kieseritzky Gambit, Lichtenhein Defense | **1** | 1 / 0 | 0 | 0 | 0 |
| 5 | B11 | Caro-Kann Defense: Two Knights Attack, Mindeno Variation, Retreat Line | **1** | 1 / 0 | 0 | 0 | 1 |
| 6 | A80 | Dutch Defense | **1** | 1 / 0 | 0 | 0 | 1 |
| 7 | C47 | Four Knights Game: Scotch Variation Accepted | **1** | 1 / 0 | 0 | 0 | 1 |
| 8 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **1** | 1 / 0 | 0 | 0 | 0 |
| 9 | E00 | Indian Defense: Devin Gambit | **1** | 1 / 0 | 0 | 0 | 1 |
| 10 | C55 | Italian Game: Two Knights Defense, Modern Bishop's Opening | **1** | 1 / 0 | 1 | 0 | 0 |
| 11 | C44 | King's Knight Opening: Normal Variation | **1** | 1 / 0 | 0 | 0 | 1 |
| 12 | C20 | King's Pawn Game: MacLeod Attack | **1** | 1 / 0 | 0 | 0 | 0 |
| 13 | C40 | King's Pawn Game: McConnell Defense | **1** | 1 / 0 | 0 | 0 | 1 |
| 14 | C20 | King's Pawn Game: Wayward Queen Attack | **1** | 1 / 0 | 0 | 0 | 0 |
| 15 | A00 | Lasker Simul Special | **1** | 1 / 0 | 0 | 0 | 1 |
| 16 | B07 | Modern Defense: Geller's System | **1** | 1 / 0 | 0 | 0 | 0 |
| 17 | C42 | Petrov's Defense: Karklins-Martinovsky Variation | **1** | 1 / 0 | 0 | 0 | 0 |
| 18 | C44 | Ponziani Opening: Ponziani Countergambit | **1** | 1 / 0 | 0 | 0 | 0 |
| 19 | D06 | Queen's Gambit Declined: Austrian Defense, Haberditz Variation | **1** | 1 / 0 | 1 | 0 | 0 |
| 20 | D02 | Queen's Pawn Game: Anti-Torre | **1** | 1 / 0 | 0 | 1 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 12 Des 2026, 16.51 WIB | 🤖 Bot menang | Maksimal | Caro-Kann Defense: Two Knights Attack, Mindeno Variation, Retreat Line | 32 |
| 12 Des 2026, 16.17 WIB | 🚪 Ditinggalkan | Jago | King's Pawn Game: Wayward Queen Attack | 60 |
| 12 Des 2026, 16.15 WIB | 🤖 Bot menang | Menengah | Four Knights Game: Scotch Variation Accepted | 78 |
| 12 Des 2026, 16.13 WIB | 🤝 Seri | Maksimal | Sicilian Defense: Nyezhmetdinov-Rossolimo Attack, Brooklyn Retreat Defense | 174 |
| 12 Des 2026, 15.58 WIB | 🤖 Bot menang | Maksimal | Indian Defense: Devin Gambit | 112 |
| 12 Des 2026, 15.50 WIB | 🏆 Pemain menang | Menengah | Queen's Gambit Declined: Austrian Defense, Haberditz Variation | 121 |
| 12 Des 2026, 15.41 WIB | 🚪 Ditinggalkan | Maksimal | Four Knights Game: Spanish Variation, Double Spanish | 124 |
| 12 Des 2026, 15.27 WIB | 🤝 Seri | Jago | Ruy Lopez: Morphy Defense, Møller Variation | 46 |
| 12 Des 2026, 15.26 WIB | 🚪 Ditinggalkan | Menengah | King's Pawn Game: MacLeod Attack | 60 |
| 12 Des 2026, 15.25 WIB | 🤖 Bot menang | Menengah | Lasker Simul Special | 30 |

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
