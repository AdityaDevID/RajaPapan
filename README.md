<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-395-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-2390-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-179-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **14 Des 2026, 08.21 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **395** |
| 🔌 Di antaranya dari API publik | 261 |
| ✅ Selesai | 341 |
| 🚪 Ditinggalkan di tengah jalan | 54 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **2.390** |
| ♟️ Total langkah dimainkan (semua game) | 43.503 |
| 📖 Pembukaan berbeda yang muncul | 179 |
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

- `e4` — 167× (42,3%)
- `d4` — 115× (29,1%)
- `c4` — 48× (12,2%)
- `Nf3` — 36× (9,1%)
- `f4` — 9× (2,3%)
- `d3` — 4× (1%)
- `Nc3` — 3× (0,8%)
- `g3` — 3× (0,8%)
- `b4` — 2× (0,5%)
- `h4` — 2× (0,5%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 179 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B01 | Scandinavian Defense: Marshall Variation | **28** | 0 / 0 | 0 | 0 | 0 |
| 2 | D56 | Queen's Gambit Declined: Lasker Defense | **23** | 0 / 0 | 0 | 0 | 0 |
| 3 | D02 | Queen's Pawn Game: London System | **12** | 0 / 0 | 0 | 0 | 0 |
| 4 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **11** | 3 / 0 | 0 | 0 | 2 |
| 5 | E10 | Indian Defense: Anti-Nimzo-Indian | **11** | 0 / 0 | 0 | 0 | 0 |
| 6 | A20 | English Opening: King's English Variation | **9** | 2 / 0 | 0 | 0 | 1 |
| 7 | B01 | Scandinavian Defense: Modern Variation, Gipslis Variation | **8** | 0 / 0 | 0 | 0 | 0 |
| 8 | E40 | Nimzo-Indian Defense: Rubinstein System, Taimanov Variation | **7** | 0 / 0 | 0 | 0 | 0 |
| 9 | A28 | English Opening: King's English Variation, Four Knights Variation | **6** | 0 / 0 | 0 | 0 | 0 |
| 10 | E33 | Nimzo-Indian Defense: Classical Variation, Zurich Variation | **6** | 0 / 0 | 0 | 0 | 0 |
| 11 | B01 | Scandinavian Defense: Kiel Variation | **6** | 0 / 0 | 0 | 0 | 0 |
| 12 | C45 | Scotch Game: Romanishin Variation | **6** | 1 / 0 | 0 | 0 | 1 |
| 13 | B30 | Sicilian Defense: Closed, Anti-Sveshnikov Variation | **6** | 1 / 0 | 0 | 0 | 0 |
| 14 | A05 | Zukertort Opening | **6** | 0 / 0 | 0 | 0 | 0 |
| 15 | A06 | Zukertort Opening: Tennison Gambit | **6** | 1 / 1 | 0 | 0 | 1 |
| 16 | D02 | Queen's Pawn Game: Symmetrical Variation | **5** | 0 / 0 | 0 | 0 | 0 |
| 17 | B02 | Alekhine Defense: Normal Variation | **4** | 0 / 0 | 0 | 0 | 0 |
| 18 | A03 | Bird Opening: Dutch Variation | **4** | 4 / 0 | 0 | 0 | 3 |
| 19 | A17 | English Opening: Anglo-Indian Defense, Hedgehog System | **4** | 0 / 0 | 0 | 0 | 0 |
| 20 | A28 | English Opening: King's English Variation, Four Knights Variation, Bradley Beach Variation | **4** | 0 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 14 Des 2026, 08.21 WIB | ⚫ Hitam menang | 🔌 API | Indian Defense: Knights Variation | 148 |
| 14 Des 2026, 08.18 WIB | ⚪ Putih menang | 🔌 API | English Opening: King's English Variation, Four Knights Variation, Quiet Line | 111 |
| 14 Des 2026, 08.16 WIB | ⚫ Hitam menang | 🔌 API | Four Knights Game: Spanish Variation, Double Spanish | 102 |
| 14 Des 2026, 08.14 WIB | ⚪ Putih menang | 🔌 API | Scandinavian Defense: Marshall Variation | 91 |
| 14 Des 2026, 08.13 WIB | 🤝 Seri | 🔌 API | Zukertort Opening: Ross Gambit | 198 |
| 14 Des 2026, 08.10 WIB | ⚪ Putih menang | 🔌 API | Indian Defense: Anti-Nimzo-Indian | 157 |
| 14 Des 2026, 08.07 WIB | ⚫ Hitam menang | 🔌 API | English Opening: King's English Variation, Four Knights Variation | 80 |
| 14 Des 2026, 08.05 WIB | ⚪ Putih menang | 🔌 API | Scandinavian Defense: Marshall Variation | 115 |
| 14 Des 2026, 08.03 WIB | 🤝 Seri | 🔌 API | Modern Defense: Two Knights Variation, Suttles Variation | 259 |
| 14 Des 2026, 07.58 WIB | ⚪ Putih menang | 🔌 API | Scandinavian Defense: Marshall Variation | 65 |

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
