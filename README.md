<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-2213-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-15632-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-689-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **14 Des 2026, 22.03 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **2.213** |
| 🔌 Di antaranya dari API publik | 2.077 |
| ✅ Selesai | 2.158 |
| 🚪 Ditinggalkan di tengah jalan | 55 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **15.632** |
| ♟️ Total langkah dimainkan (semua game) | 256.046 |
| 📖 Pembukaan berbeda yang muncul | 689 |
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

- `e4` — 980× (44,3%)
- `d4` — 714× (32,3%)
- `c4` — 182× (8,2%)
- `Nf3` — 180× (8,1%)
- `Nc3` — 34× (1,5%)
- `f4` — 29× (1,3%)
- `b3` — 25× (1,1%)
- `g3` — 24× (1,1%)
- `e3` — 10× (0,5%)
- `b4` — 8× (0,4%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 689 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B12 | Caro-Kann Defense | **53** | 0 / 0 | 0 | 0 | 0 |
| 2 | B01 | Scandinavian Defense: Marshall Variation | **52** | 0 / 0 | 0 | 0 | 0 |
| 3 | D02 | Queen's Pawn Game: London System | **39** | 0 / 0 | 0 | 0 | 0 |
| 4 | A40 | Queen's Pawn Game: Modern Defense | **39** | 0 / 0 | 0 | 0 | 0 |
| 5 | D00 | Queen's Pawn Game | **36** | 2 / 0 | 0 | 0 | 1 |
| 6 | C20 | King's Pawn Game | **35** | 0 / 0 | 0 | 0 | 0 |
| 7 | C00 | French Defense: Normal Variation | **29** | 0 / 0 | 0 | 0 | 0 |
| 8 | A20 | English Opening: King's English Variation | **28** | 2 / 0 | 0 | 0 | 1 |
| 9 | A45 | Indian Defense | **28** | 2 / 0 | 0 | 0 | 1 |
| 10 | A06 | Zukertort Opening | **28** | 1 / 0 | 0 | 0 | 1 |
| 11 | A40 | Queen's Pawn Game | **26** | 0 / 0 | 0 | 0 | 0 |
| 12 | A40 | Horwitz Defense | **25** | 0 / 0 | 0 | 0 | 0 |
| 13 | A45 | Indian Defense: Accelerated London System | **25** | 0 / 0 | 0 | 0 | 0 |
| 14 | E10 | Indian Defense: Anti-Nimzo-Indian | **24** | 0 / 0 | 0 | 0 | 0 |
| 15 | D56 | Queen's Gambit Declined: Lasker Defense | **23** | 0 / 0 | 0 | 0 | 0 |
| 16 | A13 | English Opening: Agincourt Defense | **20** | 1 / 0 | 0 | 0 | 1 |
| 17 | B10 | Caro-Kann Defense | **19** | 0 / 0 | 0 | 0 | 0 |
| 18 | B01 | Scandinavian Defense: Modern Variation, Gipslis Variation | **19** | 0 / 0 | 0 | 0 | 0 |
| 19 | B00 | Nimzowitsch Defense | **17** | 0 / 0 | 0 | 0 | 0 |
| 20 | B00 | Nimzowitsch Defense: Mikenas Variation | **17** | 0 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 14 Des 2026, 22.03 WIB | ⚫ Hitam menang | 🔌 API | Queen's Pawn Game: Accelerated London System, Steinitz Countergambit | 162 |
| 14 Des 2026, 22.02 WIB | ⚪ Putih menang | 🔌 API | King's Indian Attack: Symmetrical Defense | 81 |
| 14 Des 2026, 22.01 WIB | ⚫ Hitam menang | 🔌 API | Sicilian Defense: O'Kelly Variation, Aronin System | 92 |
| 14 Des 2026, 22.01 WIB | ⚪ Putih menang | 🔌 API | English Opening: King's English Variation | 99 |
| 14 Des 2026, 22.01 WIB | ⚪ Putih menang | 🔌 API | Rat Defense: Small Center Defense | 43 |
| 14 Des 2026, 21.59 WIB | ⚪ Putih menang | 🔌 API | Sicilian Defense: O'Kelly Variation, Normal System, Zagorovsky Line | 117 |
| 14 Des 2026, 21.59 WIB | 🤝 Seri | 🔌 API | English Opening: King's English Variation, Kramnik-Shirov Counterattack | 181 |
| 14 Des 2026, 21.59 WIB | ⚫ Hitam menang | 🔌 API | Indian Defense: Lazard Gambit | 66 |
| 14 Des 2026, 21.59 WIB | ⚫ Hitam menang | 🔌 API | Bishop's Opening: Boi Variation | 198 |
| 14 Des 2026, 21.59 WIB | ⚫ Hitam menang | 🔌 API | English Opening: Agincourt Defense | 108 |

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
