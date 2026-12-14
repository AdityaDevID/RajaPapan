<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-952-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-6538-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-402-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **14 Des 2026, 14.41 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **952** |
| 🔌 Di antaranya dari API publik | 817 |
| ✅ Selesai | 898 |
| 🚪 Ditinggalkan di tengah jalan | 54 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **6.538** |
| ♟️ Total langkah dimainkan (semua game) | 104.321 |
| 📖 Pembukaan berbeda yang muncul | 402 |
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

- `e4` — 411× (43,2%)
- `d4` — 291× (30,6%)
- `c4` — 92× (9,7%)
- `Nf3` — 87× (9,1%)
- `f4` — 17× (1,8%)
- `Nc3` — 14× (1,5%)
- `b4` — 7× (0,7%)
- `g3` — 5× (0,5%)
- `d3` — 4× (0,4%)
- `g4` — 4× (0,4%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 402 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B01 | Scandinavian Defense: Marshall Variation | **42** | 0 / 0 | 0 | 0 | 0 |
| 2 | D02 | Queen's Pawn Game: London System | **27** | 0 / 0 | 0 | 0 | 0 |
| 3 | D56 | Queen's Gambit Declined: Lasker Defense | **23** | 0 / 0 | 0 | 0 | 0 |
| 4 | A20 | English Opening: King's English Variation | **16** | 2 / 0 | 0 | 0 | 1 |
| 5 | E10 | Indian Defense: Anti-Nimzo-Indian | **16** | 0 / 0 | 0 | 0 | 0 |
| 6 | B01 | Scandinavian Defense: Modern Variation, Gipslis Variation | **15** | 0 / 0 | 0 | 0 | 0 |
| 7 | D00 | Queen's Pawn Game | **14** | 2 / 0 | 0 | 0 | 1 |
| 8 | A06 | Zukertort Opening | **14** | 1 / 0 | 0 | 0 | 1 |
| 9 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **12** | 3 / 0 | 0 | 0 | 2 |
| 10 | A45 | Indian Defense | **11** | 2 / 0 | 0 | 0 | 1 |
| 11 | C20 | King's Pawn Game | **11** | 0 / 0 | 0 | 0 | 0 |
| 12 | B12 | Caro-Kann Defense | **10** | 0 / 0 | 0 | 0 | 0 |
| 13 | B01 | Scandinavian Defense: Kiel Variation | **10** | 0 / 0 | 0 | 0 | 0 |
| 14 | A40 | Queen's Pawn Game: Modern Defense | **9** | 0 / 0 | 0 | 0 | 0 |
| 15 | B30 | Sicilian Defense: Closed, Anti-Sveshnikov Variation | **9** | 1 / 0 | 0 | 0 | 0 |
| 16 | A05 | Zukertort Opening | **9** | 0 / 0 | 0 | 0 | 0 |
| 17 | B10 | Caro-Kann Defense | **8** | 0 / 0 | 0 | 0 | 0 |
| 18 | E40 | Nimzo-Indian Defense: Rubinstein System, Taimanov Variation | **8** | 0 / 0 | 0 | 0 | 0 |
| 19 | A40 | Queen's Pawn Game | **8** | 0 / 0 | 0 | 0 | 0 |
| 20 | A28 | English Opening: King's English Variation, Four Knights Variation | **7** | 0 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 14 Des 2026, 14.41 WIB | ⚫ Hitam menang | 🔌 API | French Defense: Carlson Gambit | 86 |
| 14 Des 2026, 14.41 WIB | ⚫ Hitam menang | 🔌 API | Indian Defense: Knights Variation, Alburt-Miles Variation | 208 |
| 14 Des 2026, 14.40 WIB | ⚫ Hitam menang | 🔌 API | English Opening: Anglo-Indian Defense, Queen's Indian Variation | 204 |
| 14 Des 2026, 14.40 WIB | ⚪ Putih menang | 🔌 API | Nimzowitsch Defense: Woodchuck Variation | 103 |
| 14 Des 2026, 14.39 WIB | ⚫ Hitam menang | 🔌 API | Van't Kruijs Opening | 124 |
| 14 Des 2026, 14.39 WIB | ⚫ Hitam menang | 🔌 API | French Defense: Knight Variation, Franco-Hiva Gambit | 86 |
| 14 Des 2026, 14.39 WIB | ⚪ Putih menang | 🔌 API | Nimzowitsch Defense: Scandinavian Variation, Bogoljubow Variation, Nimzowitsch Gambit | 97 |
| 14 Des 2026, 14.39 WIB | ⚪ Putih menang | 🔌 API | Caro-Kann Defense | 87 |
| 14 Des 2026, 14.38 WIB | ⚪ Putih menang | 🔌 API | Nimzowitsch Defense: Kennedy Variation, de Smet Gambit | 111 |
| 14 Des 2026, 14.38 WIB | ⚪ Putih menang | 🔌 API | Alekhine Defense: Spielmann Gambit | 65 |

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
