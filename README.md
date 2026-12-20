<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-6210-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-29708-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-1491-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **21 Des 2026, 03.07 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **6.210** |
| 🔌 Di antaranya dari API publik | 6.074 |
| ✅ Selesai | 6.155 |
| 🚪 Ditinggalkan di tengah jalan | 55 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **29.708** |
| ♟️ Total langkah dimainkan (semua game) | 776.432 |
| 📖 Pembukaan berbeda yang muncul | 1.491 |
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

- `e4` — 2.807× (45,2%)
- `d4` — 2.070× (33,3%)
- `c4` — 429× (6,9%)
- `Nf3` — 359× (5,8%)
- `Nc3` — 94× (1,5%)
- `f4` — 83× (1,3%)
- `g3` — 63× (1%)
- `b3` — 62× (1%)
- `b4` — 49× (0,8%)
- `g4` — 47× (0,8%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 1.491 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B12 | Caro-Kann Defense | **63** | 0 / 0 | 0 | 0 | 0 |
| 2 | B01 | Scandinavian Defense: Marshall Variation | **56** | 0 / 0 | 0 | 0 | 0 |
| 3 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **52** | 3 / 0 | 0 | 0 | 2 |
| 4 | A40 | Queen's Pawn Game: Modern Defense | **52** | 0 / 0 | 0 | 0 | 0 |
| 5 | D07 | Queen's Gambit Declined: Chigorin Defense | **48** | 0 / 0 | 0 | 0 | 0 |
| 6 | E10 | Indian Defense: Anti-Nimzo-Indian | **46** | 0 / 0 | 0 | 0 | 0 |
| 7 | D02 | Queen's Pawn Game: London System | **46** | 0 / 0 | 0 | 0 | 0 |
| 8 | D00 | Queen's Pawn Game | **45** | 2 / 0 | 0 | 0 | 1 |
| 9 | C20 | King's Pawn Game | **44** | 0 / 0 | 0 | 0 | 0 |
| 10 | A40 | Horwitz Defense | **39** | 0 / 0 | 0 | 0 | 0 |
| 11 | C00 | French Defense: Normal Variation | **38** | 0 / 0 | 0 | 0 | 0 |
| 12 | A06 | Zukertort Opening | **37** | 1 / 0 | 0 | 0 | 1 |
| 13 | E61 | King's Indian Defense | **36** | 0 / 0 | 0 | 0 | 0 |
| 14 | A45 | Indian Defense | **34** | 2 / 0 | 0 | 0 | 1 |
| 15 | A40 | Queen's Pawn Game | **34** | 0 / 0 | 0 | 0 | 0 |
| 16 | A20 | English Opening: King's English Variation | **33** | 2 / 0 | 0 | 0 | 1 |
| 17 | A13 | English Opening: Agincourt Defense | **32** | 1 / 0 | 0 | 0 | 1 |
| 18 | D38 | Queen's Gambit Declined: Ragozin Defense | **31** | 0 / 0 | 0 | 0 | 0 |
| 19 | A45 | Indian Defense: Accelerated London System | **30** | 0 / 0 | 0 | 0 | 0 |
| 20 | B06 | Modern Defense | **28** | 0 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 21 Des 2026, 03.05 WIB | ⚪ Putih menang | 🔌 API | English Opening: Great Snake Variation | 161 |
| 21 Des 2026, 03.05 WIB | ⚪ Putih menang | 🔌 API | Benoni Defense: Cormorant Gambit | 99 |
| 21 Des 2026, 03.05 WIB | ⚫ Hitam menang | 🔌 API | King's Pawn Game: Busch-Gass Gambit, Chiodini Gambit | 144 |
| 21 Des 2026, 03.05 WIB | ⚫ Hitam menang | 🔌 API | Latvian Gambit: Senechaud Gambit | 132 |
| 21 Des 2026, 03.05 WIB | ⚪ Putih menang | 🔌 API | Queen's Gambit Declined: Ragozin Defense | 207 |
| 21 Des 2026, 03.05 WIB | ⚪ Putih menang | 🔌 API | Bishop's Opening: Boden-Kieseritzky Gambit, Lichtenhein Defense | 155 |
| 21 Des 2026, 03.04 WIB | ⚪ Putih menang | 🔌 API | Englund Gambit Declined: Reversed Mokele Mbembe | 207 |
| 21 Des 2026, 03.04 WIB | ⚫ Hitam menang | 🔌 API | Semi-Slav Defense: Semi-Meran Variation | 210 |
| 21 Des 2026, 03.04 WIB | ⚫ Hitam menang | 🔌 API | Scotch Game: Schmidt Variation | 188 |
| 21 Des 2026, 03.04 WIB | ⚪ Putih menang | 🔌 API | Queen's Gambit Declined: Ragozin Defense | 137 |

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
