<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-2256-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-15905-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-694-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **14 Des 2026, 22.22 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **2.256** |
| 🔌 Di antaranya dari API publik | 2.120 |
| ✅ Selesai | 2.201 |
| 🚪 Ditinggalkan di tengah jalan | 55 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **15.905** |
| ♟️ Total langkah dimainkan (semua game) | 261.375 |
| 📖 Pembukaan berbeda yang muncul | 694 |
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

- `e4` — 1.000× (44,3%)
- `d4` — 728× (32,3%)
- `c4` — 185× (8,2%)
- `Nf3` — 183× (8,1%)
- `Nc3` — 34× (1,5%)
- `f4` — 29× (1,3%)
- `g3` — 26× (1,2%)
- `b3` — 26× (1,2%)
- `e3` — 10× (0,4%)
- `b4` — 8× (0,4%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 694 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B12 | Caro-Kann Defense | **55** | 0 / 0 | 0 | 0 | 0 |
| 2 | B01 | Scandinavian Defense: Marshall Variation | **52** | 0 / 0 | 0 | 0 | 0 |
| 3 | D02 | Queen's Pawn Game: London System | **39** | 0 / 0 | 0 | 0 | 0 |
| 4 | A40 | Queen's Pawn Game: Modern Defense | **39** | 0 / 0 | 0 | 0 | 0 |
| 5 | D00 | Queen's Pawn Game | **37** | 2 / 0 | 0 | 0 | 1 |
| 6 | C20 | King's Pawn Game | **36** | 0 / 0 | 0 | 0 | 0 |
| 7 | C00 | French Defense: Normal Variation | **30** | 0 / 0 | 0 | 0 | 0 |
| 8 | A20 | English Opening: King's English Variation | **28** | 2 / 0 | 0 | 0 | 1 |
| 9 | A45 | Indian Defense | **28** | 2 / 0 | 0 | 0 | 1 |
| 10 | A06 | Zukertort Opening | **28** | 1 / 0 | 0 | 0 | 1 |
| 11 | A40 | Queen's Pawn Game | **27** | 0 / 0 | 0 | 0 | 0 |
| 12 | A40 | Horwitz Defense | **26** | 0 / 0 | 0 | 0 | 0 |
| 13 | A45 | Indian Defense: Accelerated London System | **25** | 0 / 0 | 0 | 0 | 0 |
| 14 | E10 | Indian Defense: Anti-Nimzo-Indian | **24** | 0 / 0 | 0 | 0 | 0 |
| 15 | D56 | Queen's Gambit Declined: Lasker Defense | **23** | 0 / 0 | 0 | 0 | 0 |
| 16 | A13 | English Opening: Agincourt Defense | **20** | 1 / 0 | 0 | 0 | 1 |
| 17 | B10 | Caro-Kann Defense | **19** | 0 / 0 | 0 | 0 | 0 |
| 18 | B01 | Scandinavian Defense: Modern Variation, Gipslis Variation | **19** | 0 / 0 | 0 | 0 | 0 |
| 19 | D00 | Queen's Pawn Game: Accelerated London System, Steinitz Countergambit | **18** | 0 / 0 | 0 | 0 | 0 |
| 20 | B00 | Nimzowitsch Defense | **17** | 0 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 14 Des 2026, 22.22 WIB | ⚪ Putih menang | 🔌 API | Hungarian Opening: Dutch Defense | 131 |
| 14 Des 2026, 22.22 WIB | ⚫ Hitam menang | 🔌 API | French Defense: Normal Variation | 96 |
| 14 Des 2026, 22.22 WIB | ⚪ Putih menang | 🔌 API | Queen's Pawn Game: Accelerated London System, Steinitz Countergambit | 77 |
| 14 Des 2026, 22.21 WIB | ⚪ Putih menang | 🔌 API | King's Pawn Game: Tayler Opening | 83 |
| 14 Des 2026, 22.21 WIB | ⚫ Hitam menang | 🔌 API | Benoni Defense: French Benoni | 178 |
| 14 Des 2026, 22.20 WIB | ⚪ Putih menang | 🔌 API | Queen's Gambit Declined: Semi-Tarrasch Defense, Pillsbury Variation | 157 |
| 14 Des 2026, 22.19 WIB | ⚫ Hitam menang | 🔌 API | Benko Gambit Accepted: Fully Accepted Variation | 264 |
| 14 Des 2026, 22.19 WIB | 🤝 Seri | 🔌 API | Alekhine Defense: Scandinavian Variation, Geschev Gambit | 144 |
| 14 Des 2026, 22.19 WIB | ⚫ Hitam menang | 🔌 API | English Opening: Symmetrical Variation | 122 |
| 14 Des 2026, 22.18 WIB | 🤝 Seri | 🔌 API | King's Pawn Game: Mengarini's Opening | 292 |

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
