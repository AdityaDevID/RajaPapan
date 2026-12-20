<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-7474-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-32123-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-1662-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **21 Des 2026, 06.59 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **7.474** |
| 🔌 Di antaranya dari API publik | 7.338 |
| ✅ Selesai | 7.419 |
| 🚪 Ditinggalkan di tengah jalan | 55 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **32.123** |
| ♟️ Total langkah dimainkan (semua game) | 945.990 |
| 📖 Pembukaan berbeda yang muncul | 1.662 |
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

- `e4` — 3.364× (45%)
- `d4` — 2.534× (33,9%)
- `c4` — 507× (6,8%)
- `Nf3` — 396× (5,3%)
- `Nc3` — 113× (1,5%)
- `f4` — 103× (1,4%)
- `g3` — 75× (1%)
- `b4` — 70× (0,9%)
- `b3` — 66× (0,9%)
- `g4` — 56× (0,7%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 1.662 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B12 | Caro-Kann Defense | **63** | 0 / 0 | 0 | 0 | 0 |
| 2 | D07 | Queen's Gambit Declined: Chigorin Defense | **59** | 0 / 0 | 0 | 0 | 0 |
| 3 | B01 | Scandinavian Defense: Marshall Variation | **58** | 0 / 0 | 0 | 0 | 0 |
| 4 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **57** | 3 / 0 | 0 | 0 | 2 |
| 5 | E10 | Indian Defense: Anti-Nimzo-Indian | **55** | 0 / 0 | 0 | 0 | 0 |
| 6 | A40 | Queen's Pawn Game: Modern Defense | **52** | 0 / 0 | 0 | 0 | 0 |
| 7 | D38 | Queen's Gambit Declined: Ragozin Defense | **51** | 0 / 0 | 0 | 0 | 0 |
| 8 | D02 | Queen's Pawn Game: London System | **50** | 0 / 0 | 0 | 0 | 0 |
| 9 | C20 | King's Pawn Game | **46** | 0 / 0 | 0 | 0 | 0 |
| 10 | D00 | Queen's Pawn Game | **45** | 2 / 0 | 0 | 0 | 1 |
| 11 | A13 | English Opening: Agincourt Defense | **40** | 1 / 0 | 0 | 0 | 1 |
| 12 | E61 | King's Indian Defense | **40** | 0 / 0 | 0 | 0 | 0 |
| 13 | A40 | Horwitz Defense | **39** | 0 / 0 | 0 | 0 | 0 |
| 14 | C00 | French Defense: Normal Variation | **38** | 0 / 0 | 0 | 0 | 0 |
| 15 | A06 | Zukertort Opening | **37** | 1 / 0 | 0 | 0 | 1 |
| 16 | A45 | Indian Defense | **34** | 2 / 0 | 0 | 0 | 1 |
| 17 | A40 | Queen's Pawn Game | **34** | 0 / 0 | 0 | 0 | 0 |
| 18 | A20 | English Opening: King's English Variation | **33** | 2 / 0 | 0 | 0 | 1 |
| 19 | A45 | Indian Defense: Accelerated London System | **33** | 0 / 0 | 0 | 0 | 0 |
| 20 | E90 | King's Indian Defense: Normal Variation, Rare Defenses | **32** | 0 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 21 Des 2026, 06.57 WIB | ⚪ Putih menang | 🔌 API | Dutch Defense: Classical Variation | 165 |
| 21 Des 2026, 06.56 WIB | ⚪ Putih menang | 🔌 API | Amar Opening: Paris Gambit, Gent Gambit | 59 |
| 21 Des 2026, 06.56 WIB | 🤝 Seri | 🔌 API | Ruy Lopez: Steinitz Defense, Nimzowitsch Attack | 176 |
| 21 Des 2026, 06.56 WIB | 🤝 Seri | 🔌 API | Sicilian Defense: Moscow Variation | 163 |
| 21 Des 2026, 06.56 WIB | ⚫ Hitam menang | 🔌 API | Grob Opening: Spike Attack | 150 |
| 21 Des 2026, 06.56 WIB | 🤝 Seri | 🔌 API | French Defense: La Bourdonnais Variation, Reuter Gambit | 101 |
| 21 Des 2026, 06.56 WIB | ⚫ Hitam menang | 🔌 API | Polish Opening: King's Indian Variation, Schiffler Attack | 102 |
| 21 Des 2026, 06.55 WIB | ⚪ Putih menang | 🔌 API | Torre Attack: Fianchetto Defense, Euwe Variation | 89 |
| 21 Des 2026, 06.55 WIB | 🤝 Seri | 🔌 API | Italian Game: Classical Variation, Giuoco Pianissimo | 162 |
| 21 Des 2026, 06.54 WIB | ⚪ Putih menang | 🔌 API | Sicilian Defense: Kan Variation, Knight Variation | 115 |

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
