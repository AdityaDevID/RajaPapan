<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-7830-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-32798-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-1703-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **21 Des 2026, 08.04 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **7.830** |
| 🔌 Di antaranya dari API publik | 7.694 |
| ✅ Selesai | 7.775 |
| 🚪 Ditinggalkan di tengah jalan | 55 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **32.798** |
| ♟️ Total langkah dimainkan (semua game) | 994.655 |
| 📖 Pembukaan berbeda yang muncul | 1.703 |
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

- `e4` — 3.532× (45,1%)
- `d4` — 2.638× (33,7%)
- `c4` — 540× (6,9%)
- `Nf3` — 414× (5,3%)
- `Nc3` — 121× (1,5%)
- `f4` — 107× (1,4%)
- `g3` — 77× (1%)
- `b4` — 76× (1%)
- `b3` — 72× (0,9%)
- `g4` — 59× (0,8%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 1.703 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B12 | Caro-Kann Defense | **63** | 0 / 0 | 0 | 0 | 0 |
| 2 | D07 | Queen's Gambit Declined: Chigorin Defense | **63** | 0 / 0 | 0 | 0 | 0 |
| 3 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **58** | 3 / 0 | 0 | 0 | 2 |
| 4 | B01 | Scandinavian Defense: Marshall Variation | **58** | 0 / 0 | 0 | 0 | 0 |
| 5 | E10 | Indian Defense: Anti-Nimzo-Indian | **57** | 0 / 0 | 0 | 0 | 0 |
| 6 | D38 | Queen's Gambit Declined: Ragozin Defense | **56** | 0 / 0 | 0 | 0 | 0 |
| 7 | A40 | Queen's Pawn Game: Modern Defense | **52** | 0 / 0 | 0 | 0 | 0 |
| 8 | D02 | Queen's Pawn Game: London System | **50** | 0 / 0 | 0 | 0 | 0 |
| 9 | C20 | King's Pawn Game | **46** | 0 / 0 | 0 | 0 | 0 |
| 10 | D00 | Queen's Pawn Game | **45** | 2 / 0 | 0 | 0 | 1 |
| 11 | E61 | King's Indian Defense | **44** | 0 / 0 | 0 | 0 | 0 |
| 12 | A13 | English Opening: Agincourt Defense | **40** | 1 / 0 | 0 | 0 | 1 |
| 13 | A40 | Horwitz Defense | **39** | 0 / 0 | 0 | 0 | 0 |
| 14 | C00 | French Defense: Normal Variation | **38** | 0 / 0 | 0 | 0 | 0 |
| 15 | A06 | Zukertort Opening | **37** | 1 / 0 | 0 | 0 | 1 |
| 16 | A45 | Indian Defense | **34** | 2 / 0 | 0 | 0 | 1 |
| 17 | E90 | King's Indian Defense: Normal Variation, Rare Defenses | **34** | 0 / 0 | 0 | 0 | 0 |
| 18 | A40 | Queen's Pawn Game | **34** | 0 / 0 | 0 | 0 | 0 |
| 19 | A20 | English Opening: King's English Variation | **33** | 2 / 0 | 0 | 0 | 1 |
| 20 | A45 | Indian Defense: Accelerated London System | **33** | 0 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 21 Des 2026, 08.02 WIB | ⚪ Putih menang | 🔌 API | Alekhine Defense: Mokele Mbembe, Vavra Defense | 137 |
| 21 Des 2026, 08.02 WIB | ⚪ Putih menang | 🔌 API | Bird Opening: Siegener Gambit | 113 |
| 21 Des 2026, 08.02 WIB | ⚫ Hitam menang | 🔌 API | Nimzowitsch Defense: Scandinavian Variation, Advance Variation | 72 |
| 21 Des 2026, 08.01 WIB | 🤝 Seri | 🔌 API | Benoni Defense: Hawk Variation | 226 |
| 21 Des 2026, 08.01 WIB | 🤝 Seri | 🔌 API | Italian Game: Bird's Attack | 222 |
| 21 Des 2026, 08.01 WIB | ⚫ Hitam menang | 🔌 API | Sicilian Defense: Lasker-Dunne Attack | 140 |
| 21 Des 2026, 08.01 WIB | ⚫ Hitam menang | 🔌 API | Indian Defense: Gedult Attack | 114 |
| 21 Des 2026, 08.01 WIB | ⚪ Putih menang | 🔌 API | King's Indian Defense: Normal Variation, Rare Defenses | 175 |
| 21 Des 2026, 08.00 WIB | ⚫ Hitam menang | 🔌 API | Indian Defense: Gedult Attack | 100 |
| 21 Des 2026, 08.00 WIB | 🤝 Seri | 🔌 API | Nimzowitsch Defense: Woodchuck Variation | 85 |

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
