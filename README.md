<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-247-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-1720-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-151-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **14 Des 2026, 01.25 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **247** |
| 🔌 Di antaranya dari API publik | 115 |
| ✅ Selesai | 193 |
| 🚪 Ditinggalkan di tengah jalan | 54 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **1.720** |
| ♟️ Total langkah dimainkan (semua game) | 23.121 |
| 📖 Pembukaan berbeda yang muncul | 151 |
| 🎯 Rata-rata akurasi pemain (game selesai) | 89% |
| ⭐ Rata-rata bintang | 3,0 / 5 |
| 📅 Mulai tercatat | 12 Des 2026, 14.08 WIB |


## Hasil pertandingan

| Hasil | Jumlah | Porsi | |
|:--|--:|--:|:--|
| 🏆 Pemain menang | 2 | 2,5% | `▏` |
| 🤝 Seri | 4 | 5,1% | `█` |
| 🤖 RajaPapanBot menang | 73 | 92,4% | `█████████████` |

_Porsi dihitung dari pertandingan yang selesai di website. Menyerah dihitung sebagai kemenangan bot. Game dari API tidak punya sisi pemain, jadi tidak ikut tabel hasil, level, dan kualitas langkah._
Pemain memegang Putih **122×** dan Hitam **10×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Pemula | 15 | 0 | 1 | 8 |
| Menengah | 82 | 2 | 0 | 51 |
| Jago | 5 | 0 | 1 | 2 |
| Maksimal | 30 | 0 | 2 | 12 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| !! Brilliant | 10 | 0,4% |
| ! Great | 64 | 2,4% |
| ★ Best | 1.412 | 51,9% |
| 📖 Book | 341 | 12,5% |
| ✓ Excellent | 259 | 9,5% |
| ✓ Good | 283 | 10,4% |
| ?! Inaccuracy | 172 | 6,3% |
| ? Mistake | 116 | 4,3% |
| ?? Blunder | 61 | 2,2% |

## ♟️ Langkah pertama (Putih)

- `e4` — 115× (46,6%)
- `d4` — 74× (30%)
- `c4` — 18× (7,3%)
- `Nf3` — 12× (4,9%)
- `f4` — 8× (3,2%)
- `d3` — 4× (1,6%)
- `Nc3` — 3× (1,2%)
- `g3` — 3× (1,2%)
- `b4` — 2× (0,8%)
- `h4` — 2× (0,8%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 151 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | D56 | Queen's Gambit Declined: Lasker Defense | **23** | 0 / 0 | 0 | 0 | 0 |
| 2 | B01 | Scandinavian Defense: Marshall Variation | **9** | 0 / 0 | 0 | 0 | 0 |
| 3 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **6** | 3 / 0 | 0 | 0 | 2 |
| 4 | B01 | Scandinavian Defense: Modern Variation, Gipslis Variation | **5** | 0 / 0 | 0 | 0 | 0 |
| 5 | A03 | Bird Opening: Dutch Variation | **4** | 4 / 0 | 0 | 0 | 3 |
| 6 | B30 | Sicilian Defense: Closed, Anti-Sveshnikov Variation | **4** | 1 / 0 | 0 | 0 | 0 |
| 7 | B02 | Alekhine Defense: Scandinavian Variation, Geschev Gambit | **3** | 3 / 0 | 0 | 0 | 2 |
| 8 | A00 | Barnes Opening | **3** | 2 / 0 | 0 | 0 | 1 |
| 9 | A17 | English Opening: Anglo-Indian Defense, Hedgehog System | **3** | 0 / 0 | 0 | 0 | 0 |
| 10 | A20 | English Opening: King's English Variation | **3** | 2 / 0 | 0 | 0 | 1 |
| 11 | E10 | Indian Defense: Anti-Nimzo-Indian | **3** | 0 / 0 | 0 | 0 | 0 |
| 12 | A46 | Indian Defense: Knights Variation | **3** | 0 / 0 | 0 | 0 | 0 |
| 13 | C55 | Italian Game: Two Knights Defense | **3** | 3 / 0 | 0 | 0 | 1 |
| 14 | A50 | Mexican Defense: Horsefly Gambit | **3** | 0 / 0 | 0 | 0 | 0 |
| 15 | E33 | Nimzo-Indian Defense: Classical Variation, Zurich Variation | **3** | 0 / 0 | 0 | 0 | 0 |
| 16 | E40 | Nimzo-Indian Defense: Rubinstein System, Taimanov Variation | **3** | 0 / 0 | 0 | 0 | 0 |
| 17 | B01 | Scandinavian Defense: Kiel Variation | **3** | 0 / 0 | 0 | 0 | 0 |
| 18 | C45 | Scotch Game: Romanishin Variation | **3** | 1 / 0 | 0 | 0 | 1 |
| 19 | B20 | Sicilian Defense | **3** | 3 / 0 | 0 | 0 | 2 |
| 20 | B23 | Sicilian Defense: Closed, Traditional | **3** | 3 / 0 | 0 | 0 | 3 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 14 Des 2026, 01.25 WIB | ⚪ Putih menang | 🔌 API | Scandinavian Defense: Modern Variation, Gipslis Variation | 183 |
| 14 Des 2026, 01.21 WIB | 🤝 Seri | 🔌 API | English Opening: King's English Variation, Four Knights Variation, Bradley Beach Variation | 238 |
| 14 Des 2026, 01.17 WIB | ⚪ Putih menang | 🔌 API | Scandinavian Defense: Marshall Variation | 117 |
| 14 Des 2026, 01.15 WIB | ⚫ Hitam menang | 🔌 API | Indian Defense: Knights Variation | 140 |
| 14 Des 2026, 01.12 WIB | ⚪ Putih menang | 🔌 API | Scandinavian Defense: Modern Variation, Gipslis Variation | 65 |
| 14 Des 2026, 01.11 WIB | ⚫ Hitam menang | 🔌 API | Queen's Pawn Game: Symmetrical Variation | 108 |
| 14 Des 2026, 01.09 WIB | ⚪ Putih menang | 🔌 API | Scandinavian Defense: Modern Variation, Gipslis Variation | 105 |
| 14 Des 2026, 01.07 WIB | ⚫ Hitam menang | 🔌 API | Sicilian Defense: Closed, Anti-Sveshnikov Variation | 58 |
| 14 Des 2026, 01.06 WIB | ⚪ Putih menang | 🔌 API | Indian Defense: Anti-Nimzo-Indian | 71 |
| 14 Des 2026, 01.05 WIB | ⚫ Hitam menang | 🔌 API | Sicilian Defense: Closed, Anti-Sveshnikov Variation | 246 |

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
