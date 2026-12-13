<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-354-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-2204-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-170-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **14 Des 2026, 06.21 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **354** |
| 🔌 Di antaranya dari API publik | 220 |
| ✅ Selesai | 300 |
| 🚪 Ditinggalkan di tengah jalan | 54 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **2.204** |
| ♟️ Total langkah dimainkan (semua game) | 37.677 |
| 📖 Pembukaan berbeda yang muncul | 170 |
| 🎯 Rata-rata akurasi pemain (game selesai) | 89% |
| ⭐ Rata-rata bintang | 3,0 / 5 |
| 📅 Mulai tercatat | 12 Des 2026, 14.08 WIB |


## Hasil pertandingan

| Hasil | Jumlah | Porsi | |
|:--|--:|--:|:--|
| 🏆 Pemain menang | 2 | 2,5% | `▏` |
| 🤝 Seri | 4 | 4,9% | `█` |
| 🤖 RajaPapanBot menang | 75 | 92,6% | `█████████████` |

_Porsi dihitung dari pertandingan yang selesai di website. Menyerah dihitung sebagai kemenangan bot. Game dari API tidak punya sisi pemain, jadi tidak ikut tabel hasil, level, dan kualitas langkah._
Pemain memegang Putih **124×** dan Hitam **10×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Pemula | 15 | 0 | 1 | 8 |
| Menengah | 84 | 2 | 0 | 53 |
| Jago | 5 | 0 | 1 | 2 |
| Maksimal | 30 | 0 | 2 | 12 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| !! Brilliant | 10 | 0,4% |
| ! Great | 64 | 2,3% |
| ★ Best | 1.442 | 51,9% |
| 📖 Book | 350 | 12,6% |
| ✓ Excellent | 268 | 9,6% |
| ✓ Good | 290 | 10,4% |
| ?! Inaccuracy | 174 | 6,3% |
| ? Mistake | 119 | 4,3% |
| ?? Blunder | 61 | 2,2% |

## ♟️ Langkah pertama (Putih)

- `e4` — 154× (43,5%)
- `d4` — 103× (29,1%)
- `c4` — 39× (11%)
- `Nf3` — 29× (8,2%)
- `f4` — 9× (2,5%)
- `d3` — 4× (1,1%)
- `Nc3` — 3× (0,8%)
- `g3` — 3× (0,8%)
- `b4` — 2× (0,6%)
- `h4` — 2× (0,6%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 170 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | D56 | Queen's Gambit Declined: Lasker Defense | **23** | 0 / 0 | 0 | 0 | 0 |
| 2 | B01 | Scandinavian Defense: Marshall Variation | **22** | 0 / 0 | 0 | 0 | 0 |
| 3 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **10** | 3 / 0 | 0 | 0 | 2 |
| 4 | D02 | Queen's Pawn Game: London System | **9** | 0 / 0 | 0 | 0 | 0 |
| 5 | B01 | Scandinavian Defense: Modern Variation, Gipslis Variation | **8** | 0 / 0 | 0 | 0 | 0 |
| 6 | A20 | English Opening: King's English Variation | **6** | 2 / 0 | 0 | 0 | 1 |
| 7 | E10 | Indian Defense: Anti-Nimzo-Indian | **6** | 0 / 0 | 0 | 0 | 0 |
| 8 | E40 | Nimzo-Indian Defense: Rubinstein System, Taimanov Variation | **6** | 0 / 0 | 0 | 0 | 0 |
| 9 | A06 | Zukertort Opening: Tennison Gambit | **6** | 1 / 1 | 0 | 0 | 1 |
| 10 | A28 | English Opening: King's English Variation, Four Knights Variation | **5** | 0 / 0 | 0 | 0 | 0 |
| 11 | E33 | Nimzo-Indian Defense: Classical Variation, Zurich Variation | **5** | 0 / 0 | 0 | 0 | 0 |
| 12 | D02 | Queen's Pawn Game: Symmetrical Variation | **5** | 0 / 0 | 0 | 0 | 0 |
| 13 | C45 | Scotch Game: Romanishin Variation | **5** | 1 / 0 | 0 | 0 | 1 |
| 14 | B30 | Sicilian Defense: Closed, Anti-Sveshnikov Variation | **5** | 1 / 0 | 0 | 0 | 0 |
| 15 | A05 | Zukertort Opening | **5** | 0 / 0 | 0 | 0 | 0 |
| 16 | B02 | Alekhine Defense: Normal Variation | **4** | 0 / 0 | 0 | 0 | 0 |
| 17 | A03 | Bird Opening: Dutch Variation | **4** | 4 / 0 | 0 | 0 | 3 |
| 18 | A17 | English Opening: Anglo-Indian Defense, Hedgehog System | **4** | 0 / 0 | 0 | 0 | 0 |
| 19 | A28 | English Opening: King's English Variation, Four Knights Variation, Bradley Beach Variation | **4** | 0 / 0 | 0 | 0 | 0 |
| 20 | A50 | Mexican Defense: Horsefly Gambit | **4** | 0 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 14 Des 2026, 06.20 WIB | ⚫ Hitam menang | 🔌 API | Modern Defense: Lizard Defense, Mittenberger Gambit | 56 |
| 14 Des 2026, 06.19 WIB | ⚪ Putih menang | 🔌 API | Indian Defense: Anti-Nimzo-Indian | 193 |
| 14 Des 2026, 06.16 WIB | ⚫ Hitam menang | 🔌 API | Scotch Game: Lolli Variation | 106 |
| 14 Des 2026, 06.14 WIB | ⚪ Putih menang | 🔌 API | Nimzo-Indian Defense: Three Knights Variation | 101 |
| 14 Des 2026, 06.12 WIB | ⚫ Hitam menang | 🔌 API | Queen's Pawn Game: Zukertort Variation | 174 |
| 14 Des 2026, 06.03 WIB | ⚫ Hitam menang | 🔌 API | Sicilian Defense: Closed, Anti-Sveshnikov Variation | 206 |
| 14 Des 2026, 05.59 WIB | ⚪ Putih menang | 🔌 API | Nimzo-Indian Defense: Rubinstein System, Taimanov Variation | 123 |
| 14 Des 2026, 05.57 WIB | ⚫ Hitam menang | 🔌 API | English Opening: Anglo-Dutch Defense | 142 |
| 14 Des 2026, 05.55 WIB | ⚪ Putih menang | 🔌 API | Scandinavian Defense: Marshall Variation | 167 |
| 14 Des 2026, 05.52 WIB | ⚫ Hitam menang | 🔌 API | English Opening: King's English Variation, Four Knights Variation, Bradley Beach Variation | 96 |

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
