<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-178-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-1320-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-124-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **13 Des 2026, 21.58 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **178** |
| 🔌 Di antaranya dari API publik | 48 |
| ✅ Selesai | 125 |
| 🚪 Ditinggalkan di tengah jalan | 53 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **1.320** |
| ♟️ Total langkah dimainkan (semua game) | 13.227 |
| 📖 Pembukaan berbeda yang muncul | 124 |
| 🎯 Rata-rata akurasi pemain (game selesai) | 89% |
| ⭐ Rata-rata bintang | 3,0 / 5 |
| 📅 Mulai tercatat | 12 Des 2026, 14.08 WIB |


## Hasil pertandingan

| Hasil | Jumlah | Porsi | |
|:--|--:|--:|:--|
| 🏆 Pemain menang | 2 | 2,6% | `▏` |
| 🤝 Seri | 4 | 5,1% | `█` |
| 🤖 RajaPapanBot menang | 72 | 92,3% | `█████████████` |

_Porsi dihitung dari pertandingan yang selesai di website. Menyerah dihitung sebagai kemenangan bot. Game dari API tidak punya sisi pemain, jadi tidak ikut tabel hasil, level, dan kualitas langkah._
Pemain memegang Putih **120×** dan Hitam **10×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Pemula | 15 | 0 | 1 | 8 |
| Menengah | 81 | 2 | 0 | 50 |
| Jago | 5 | 0 | 1 | 2 |
| Maksimal | 29 | 0 | 2 | 12 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| !! Brilliant | 10 | 0,4% |
| ! Great | 64 | 2,4% |
| ★ Best | 1.406 | 52,1% |
| 📖 Book | 337 | 12,5% |
| ✓ Excellent | 257 | 9,5% |
| ✓ Good | 279 | 10,3% |
| ?! Inaccuracy | 169 | 6,3% |
| ? Mistake | 115 | 4,3% |
| ?? Blunder | 60 | 2,2% |

## ♟️ Langkah pertama (Putih)

- `e4` — 87× (48,9%)
- `d4` — 53× (29,8%)
- `f4` — 8× (4,5%)
- `c4` — 8× (4,5%)
- `d3` — 4× (2,2%)
- `Nf3` — 3× (1,7%)
- `Nc3` — 3× (1,7%)
- `g3` — 2× (1,1%)
- `b4` — 2× (1,1%)
- `h4` — 2× (1,1%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 124 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | D56 | Queen's Gambit Declined: Lasker Defense | **23** | 0 / 0 | 0 | 0 | 0 |
| 2 | A03 | Bird Opening: Dutch Variation | **4** | 4 / 0 | 0 | 0 | 3 |
| 3 | B02 | Alekhine Defense: Scandinavian Variation, Geschev Gambit | **3** | 3 / 0 | 0 | 0 | 2 |
| 4 | A00 | Barnes Opening | **3** | 2 / 0 | 0 | 0 | 1 |
| 5 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **3** | 3 / 0 | 0 | 0 | 2 |
| 6 | C55 | Italian Game: Two Knights Defense | **3** | 3 / 0 | 0 | 0 | 1 |
| 7 | B23 | Sicilian Defense: Closed, Traditional | **3** | 3 / 0 | 0 | 0 | 3 |
| 8 | A06 | Zukertort Opening: Tennison Gambit | **3** | 1 / 1 | 0 | 0 | 1 |
| 9 | A02 | Bird Opening | **2** | 2 / 0 | 0 | 0 | 2 |
| 10 | A02 | Bird Opening: Lasker Gambit | **2** | 2 / 0 | 0 | 0 | 1 |
| 11 | D00 | Blackmar-Diemer Gambit: Blackmar Gambit | **2** | 2 / 0 | 0 | 0 | 2 |
| 12 | A80 | Dutch Defense | **2** | 2 / 0 | 0 | 0 | 2 |
| 13 | A20 | English Opening: King's English Variation | **2** | 2 / 0 | 0 | 0 | 1 |
| 14 | A45 | Indian Defense | **2** | 2 / 0 | 0 | 0 | 1 |
| 15 | A45 | Indian Defense: Omega Gambit | **2** | 2 / 0 | 0 | 0 | 2 |
| 16 | A00 | Kádas Opening | **2** | 2 / 0 | 0 | 0 | 2 |
| 17 | C33 | King's Gambit Accepted: Bishop's Gambit, Bogoljubow Defense | **2** | 0 / 0 | 0 | 0 | 0 |
| 18 | C20 | King's Pawn Opening | **2** | 2 / 0 | 0 | 0 | 2 |
| 19 | A50 | Mexican Defense: Horsefly Gambit | **2** | 0 / 0 | 0 | 0 | 0 |
| 20 | A00 | Mieses Opening | **2** | 2 / 0 | 0 | 0 | 0 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 13 Des 2026, 21.58 WIB | ⚪ Putih menang | 🔌 API | Mexican Defense: Horsefly Gambit | 161 |
| 13 Des 2026, 21.56 WIB | 🚪 Ditinggalkan | Menengah | Latvian Gambit Accepted: Bilguer Variation | 74 |
| 13 Des 2026, 21.56 WIB | 🤖 Bot menang | Menengah | Zukertort Opening: Tennison Gambit | 30 |
| 13 Des 2026, 21.56 WIB | ⚫ Hitam menang | 🔌 API | Indian Defense: Knights Variation | 170 |
| 13 Des 2026, 21.53 WIB | ⚪ Putih menang | 🔌 API | Nimzo-Indian Defense: Classical Variation, Zurich Variation | 137 |
| 13 Des 2026, 21.50 WIB | ⚫ Hitam menang | 🔌 API | Zukertort Opening: Queenside Fianchetto Variation | 156 |
| 13 Des 2026, 21.48 WIB | ⚪ Putih menang | 🔌 API | English Opening: King's English Variation, Four Knights Variation, Fianchetto Line | 77 |
| 13 Des 2026, 21.47 WIB | 🚪 Ditinggalkan | Menengah | Sicilian Defense: Old Sicilian | 48 |
| 13 Des 2026, 21.40 WIB | ⚪ Putih menang | 🔌 API | Mexican Defense: Horsefly Gambit | 149 |
| 13 Des 2026, 21.38 WIB | ⚫ Hitam menang | 🔌 API | English Opening: Four Knights System, Nimzowitsch Variation | 168 |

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
