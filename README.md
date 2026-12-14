<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-2061-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-14550-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-663-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **14 Des 2026, 21.08 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **2.061** |
| 🔌 Di antaranya dari API publik | 1.925 |
| ✅ Selesai | 2.006 |
| 🚪 Ditinggalkan di tengah jalan | 55 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **14.550** |
| ♟️ Total langkah dimainkan (semua game) | 236.509 |
| 📖 Pembukaan berbeda yang muncul | 663 |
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

- `e4` — 913× (44,3%)
- `d4` — 658× (31,9%)
- `c4` — 172× (8,3%)
- `Nf3` — 171× (8,3%)
- `Nc3` — 32× (1,6%)
- `f4` — 28× (1,4%)
- `b3` — 22× (1,1%)
- `g3` — 20× (1%)
- `e3` — 10× (0,5%)
- `b4` — 8× (0,4%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 663 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B12 | Caro-Kann Defense | **52** | 0 / 0 | 0 | 0 | 0 |
| 2 | B01 | Scandinavian Defense: Marshall Variation | **52** | 0 / 0 | 0 | 0 | 0 |
| 3 | D02 | Queen's Pawn Game: London System | **39** | 0 / 0 | 0 | 0 | 0 |
| 4 | C20 | King's Pawn Game | **33** | 0 / 0 | 0 | 0 | 0 |
| 5 | A40 | Queen's Pawn Game: Modern Defense | **32** | 0 / 0 | 0 | 0 | 0 |
| 6 | D00 | Queen's Pawn Game | **31** | 2 / 0 | 0 | 0 | 1 |
| 7 | C00 | French Defense: Normal Variation | **26** | 0 / 0 | 0 | 0 | 0 |
| 8 | A20 | English Opening: King's English Variation | **25** | 2 / 0 | 0 | 0 | 1 |
| 9 | A45 | Indian Defense | **25** | 2 / 0 | 0 | 0 | 1 |
| 10 | A40 | Queen's Pawn Game | **25** | 0 / 0 | 0 | 0 | 0 |
| 11 | E10 | Indian Defense: Anti-Nimzo-Indian | **24** | 0 / 0 | 0 | 0 | 0 |
| 12 | A06 | Zukertort Opening | **24** | 1 / 0 | 0 | 0 | 1 |
| 13 | D56 | Queen's Gambit Declined: Lasker Defense | **23** | 0 / 0 | 0 | 0 | 0 |
| 14 | A40 | Horwitz Defense | **22** | 0 / 0 | 0 | 0 | 0 |
| 15 | A45 | Indian Defense: Accelerated London System | **20** | 0 / 0 | 0 | 0 | 0 |
| 16 | A13 | English Opening: Agincourt Defense | **19** | 1 / 0 | 0 | 0 | 1 |
| 17 | B10 | Caro-Kann Defense | **18** | 0 / 0 | 0 | 0 | 0 |
| 18 | B00 | Nimzowitsch Defense: Mikenas Variation | **17** | 0 / 0 | 0 | 0 | 0 |
| 19 | B01 | Scandinavian Defense: Modern Variation, Gipslis Variation | **17** | 0 / 0 | 0 | 0 | 0 |
| 20 | B00 | Nimzowitsch Defense | **16** | 0 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 14 Des 2026, 21.08 WIB | ⚫ Hitam menang | 🔌 API | Modern Defense: Two Knights Variation, Suttles Variation | 122 |
| 14 Des 2026, 21.07 WIB | ⚫ Hitam menang | 🔌 API | English Opening: King's English Variation | 92 |
| 14 Des 2026, 21.07 WIB | ⚫ Hitam menang | 🔌 API | Neo-Grünfeld Defense: with Nf3 | 90 |
| 14 Des 2026, 21.07 WIB | ⚫ Hitam menang | 🔌 API | Nimzo-Larsen Attack: Polish Variation | 68 |
| 14 Des 2026, 21.07 WIB | ⚪ Putih menang | 🔌 API | English Opening: Symmetrical Variation | 117 |
| 14 Des 2026, 21.06 WIB | ⚪ Putih menang | 🔌 API | Philidor Defense: Exchange Variation | 109 |
| 14 Des 2026, 21.06 WIB | ⚫ Hitam menang | 🔌 API | Sicilian Defense: French Variation | 80 |
| 14 Des 2026, 21.06 WIB | ⚪ Putih menang | 🔌 API | Nimzowitsch Defense: Mikenas Variation | 115 |
| 14 Des 2026, 21.05 WIB | ⚪ Putih menang | 🔌 API | Van Geet Opening: Reversed Nimzowitsch | 77 |
| 14 Des 2026, 21.05 WIB | ⚫ Hitam menang | 🔌 API | Nimzowitsch Defense: Kennedy Variation | 102 |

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
