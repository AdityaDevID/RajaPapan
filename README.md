<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-280-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-1896-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-157-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **14 Des 2026, 03.06 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **280** |
| 🔌 Di antaranya dari API publik | 148 |
| ✅ Selesai | 226 |
| 🚪 Ditinggalkan di tengah jalan | 54 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **1.896** |
| ♟️ Total langkah dimainkan (semua game) | 27.416 |
| 📖 Pembukaan berbeda yang muncul | 157 |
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

- `e4` — 124× (44,3%)
- `d4` — 81× (28,9%)
- `c4` — 28× (10%)
- `Nf3` — 18× (6,4%)
- `f4` — 9× (3,2%)
- `d3` — 4× (1,4%)
- `Nc3` — 3× (1,1%)
- `g3` — 3× (1,1%)
- `b4` — 2× (0,7%)
- `h4` — 2× (0,7%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 157 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | D56 | Queen's Gambit Declined: Lasker Defense | **23** | 0 / 0 | 0 | 0 | 0 |
| 2 | B01 | Scandinavian Defense: Marshall Variation | **12** | 0 / 0 | 0 | 0 | 0 |
| 3 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **6** | 3 / 0 | 0 | 0 | 2 |
| 4 | B01 | Scandinavian Defense: Modern Variation, Gipslis Variation | **6** | 0 / 0 | 0 | 0 | 0 |
| 5 | D02 | Queen's Pawn Game: London System | **5** | 0 / 0 | 0 | 0 | 0 |
| 6 | A06 | Zukertort Opening: Tennison Gambit | **5** | 1 / 1 | 0 | 0 | 1 |
| 7 | A03 | Bird Opening: Dutch Variation | **4** | 4 / 0 | 0 | 0 | 3 |
| 8 | A17 | English Opening: Anglo-Indian Defense, Hedgehog System | **4** | 0 / 0 | 0 | 0 | 0 |
| 9 | A20 | English Opening: King's English Variation | **4** | 2 / 0 | 0 | 0 | 1 |
| 10 | A28 | English Opening: King's English Variation, Four Knights Variation | **4** | 0 / 0 | 0 | 0 | 0 |
| 11 | E10 | Indian Defense: Anti-Nimzo-Indian | **4** | 0 / 0 | 0 | 0 | 0 |
| 12 | E33 | Nimzo-Indian Defense: Classical Variation, Zurich Variation | **4** | 0 / 0 | 0 | 0 | 0 |
| 13 | E40 | Nimzo-Indian Defense: Rubinstein System, Taimanov Variation | **4** | 0 / 0 | 0 | 0 | 0 |
| 14 | D02 | Queen's Pawn Game: Symmetrical Variation | **4** | 0 / 0 | 0 | 0 | 0 |
| 15 | B30 | Sicilian Defense: Closed, Anti-Sveshnikov Variation | **4** | 1 / 0 | 0 | 0 | 0 |
| 16 | B02 | Alekhine Defense: Scandinavian Variation, Geschev Gambit | **3** | 3 / 0 | 0 | 0 | 2 |
| 17 | A00 | Barnes Opening | **3** | 2 / 0 | 0 | 0 | 1 |
| 18 | A02 | Bird Opening | **3** | 2 / 0 | 0 | 0 | 2 |
| 19 | A28 | English Opening: King's English Variation, Four Knights Variation, Bradley Beach Variation | **3** | 0 / 0 | 0 | 0 | 0 |
| 20 | A46 | Indian Defense: Knights Variation | **3** | 0 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 14 Des 2026, 03.05 WIB | ⚫ Hitam menang | 🔌 API | Queen's Pawn Game: Symmetrical Variation | 224 |
| 14 Des 2026, 03.01 WIB | ⚪ Putih menang | 🔌 API | English Opening: King's English Variation | 85 |
| 14 Des 2026, 03.00 WIB | ⚫ Hitam menang | 🔌 API | English Opening: Anglo-Indian Defense, Hedgehog System | 86 |
| 14 Des 2026, 02.52 WIB | ⚪ Putih menang | 🔌 API | Queen's Pawn Game: London System | 129 |
| 14 Des 2026, 02.50 WIB | ⚫ Hitam menang | 🔌 API | Scandinavian Defense: Icelandic-Palme Gambit | 88 |
| 14 Des 2026, 02.48 WIB | ⚫ Hitam menang | 🔌 API | Queen's Pawn Game: London System | 66 |
| 14 Des 2026, 02.47 WIB | ⚪ Putih menang | 🔌 API | Nimzo-Indian Defense: Classical Variation, Zurich Variation | 121 |
| 14 Des 2026, 02.45 WIB | ⚫ Hitam menang | 🔌 API | English Opening: King's English Variation, Four Knights Variation | 66 |
| 14 Des 2026, 02.44 WIB | ⚪ Putih menang | 🔌 API | Scandinavian Defense: Marshall Variation | 121 |
| 14 Des 2026, 02.42 WIB | ⚫ Hitam menang | 🔌 API | English Opening: King's English Variation, Three Knights System | 88 |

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
