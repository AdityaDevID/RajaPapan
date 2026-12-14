<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-811-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-5436-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-351-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **14 Des 2026, 13.59 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **811** |
| 🔌 Di antaranya dari API publik | 676 |
| ✅ Selesai | 757 |
| 🚪 Ditinggalkan di tengah jalan | 54 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **5.436** |
| ♟️ Total langkah dimainkan (semua game) | 88.294 |
| 📖 Pembukaan berbeda yang muncul | 351 |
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
Pemain memegang Putih **125×** dan Hitam **10×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Pemula | 15 | 0 | 1 | 8 |
| Menengah | 84 | 2 | 0 | 53 |
| Jago | 5 | 0 | 1 | 2 |
| Maksimal | 31 | 0 | 2 | 13 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| !! Brilliant | 10 | 0,4% |
| ! Great | 64 | 2,3% |
| ★ Best | 1.449 | 51,9% |
| 📖 Book | 352 | 12,6% |
| ✓ Excellent | 269 | 9,6% |
| ✓ Good | 293 | 10,5% |
| ?! Inaccuracy | 175 | 6,3% |
| ? Mistake | 121 | 4,3% |
| ?? Blunder | 61 | 2,2% |

## ♟️ Langkah pertama (Putih)

- `e4` — 354× (43,6%)
- `d4` — 245× (30,2%)
- `c4` — 82× (10,1%)
- `Nf3` — 74× (9,1%)
- `f4` — 13× (1,6%)
- `Nc3` — 11× (1,4%)
- `b4` — 6× (0,7%)
- `g3` — 5× (0,6%)
- `d3` — 4× (0,5%)
- `g4` — 4× (0,5%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 351 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B01 | Scandinavian Defense: Marshall Variation | **41** | 0 / 0 | 0 | 0 | 0 |
| 2 | D02 | Queen's Pawn Game: London System | **26** | 0 / 0 | 0 | 0 | 0 |
| 3 | D56 | Queen's Gambit Declined: Lasker Defense | **23** | 0 / 0 | 0 | 0 | 0 |
| 4 | E10 | Indian Defense: Anti-Nimzo-Indian | **15** | 0 / 0 | 0 | 0 | 0 |
| 5 | B01 | Scandinavian Defense: Modern Variation, Gipslis Variation | **15** | 0 / 0 | 0 | 0 | 0 |
| 6 | A20 | English Opening: King's English Variation | **14** | 2 / 0 | 0 | 0 | 1 |
| 7 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **12** | 3 / 0 | 0 | 0 | 2 |
| 8 | D00 | Queen's Pawn Game | **12** | 2 / 0 | 0 | 0 | 1 |
| 9 | C20 | King's Pawn Game | **10** | 0 / 0 | 0 | 0 | 0 |
| 10 | A06 | Zukertort Opening | **10** | 1 / 0 | 0 | 0 | 1 |
| 11 | A45 | Indian Defense | **9** | 2 / 0 | 0 | 0 | 1 |
| 12 | B01 | Scandinavian Defense: Kiel Variation | **9** | 0 / 0 | 0 | 0 | 0 |
| 13 | B30 | Sicilian Defense: Closed, Anti-Sveshnikov Variation | **9** | 1 / 0 | 0 | 0 | 0 |
| 14 | E40 | Nimzo-Indian Defense: Rubinstein System, Taimanov Variation | **8** | 0 / 0 | 0 | 0 | 0 |
| 15 | A05 | Zukertort Opening | **8** | 0 / 0 | 0 | 0 | 0 |
| 16 | B12 | Caro-Kann Defense | **7** | 0 / 0 | 0 | 0 | 0 |
| 17 | A28 | English Opening: King's English Variation, Four Knights Variation | **7** | 0 / 0 | 0 | 0 | 0 |
| 18 | A46 | Indian Defense: Knights Variation | **7** | 0 / 0 | 0 | 0 | 0 |
| 19 | A40 | Queen's Pawn Game: Modern Defense | **7** | 0 / 0 | 0 | 0 | 0 |
| 20 | C45 | Scotch Game: Romanishin Variation | **7** | 1 / 0 | 0 | 0 | 1 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 14 Des 2026, 13.59 WIB | ⚪ Putih menang | 🔌 API | Queen's Gambit Accepted: Central Variation, McDonnell Defense | 105 |
| 14 Des 2026, 13.59 WIB | ⚪ Putih menang | 🔌 API | Queen's Pawn Game: Chigorin Variation, Alburt Defense | 173 |
| 14 Des 2026, 13.58 WIB | ⚪ Putih menang | 🔌 API | Indian Defense: Anti-Nimzo-Indian | 99 |
| 14 Des 2026, 13.58 WIB | ⚪ Putih menang | 🔌 API | Zukertort Opening: St. George Defense | 63 |
| 14 Des 2026, 13.59 WIB | ⚪ Putih menang | 🔌 API | Caro-Kann Defense | 103 |
| 14 Des 2026, 13.55 WIB | ⚪ Putih menang | 🔌 API | English Defense: Perrin Variation | 135 |
| 14 Des 2026, 13.58 WIB | ⚪ Putih menang | 🔌 API | King's Indian Attack | 49 |
| 14 Des 2026, 13.58 WIB | ⚪ Putih menang | 🔌 API | Nimzowitsch Defense: Kennedy Variation, Herford Gambit | 51 |
| 14 Des 2026, 13.58 WIB | ⚪ Putih menang | 🔌 API | King's Indian Defense | 49 |
| 14 Des 2026, 13.56 WIB | ⚫ Hitam menang | 🔌 API | French Defense: St. George Defense, Three Pawn Attack | 98 |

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
