<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-131-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-1073-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-100-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **13 Des 2026, 17.21 WIB**. Jangan diedit manual, nanti tertimpa.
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
| 🎮 Total pertandingan | **131** |
| 🔌 Di antaranya dari API publik | 10 |
| ✅ Selesai | 84 |
| 🚪 Ditinggalkan di tengah jalan | 47 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **1.073** |
| ♟️ Total langkah dimainkan (semua game) | 6.752 |
| 📖 Pembukaan berbeda yang muncul | 100 |
| 🎯 Rata-rata akurasi pemain (game selesai) | 89% |
| ⭐ Rata-rata bintang | 2,9 / 5 |
| 📅 Mulai tercatat | 12 Des 2026, 14.08 WIB |


## Hasil pertandingan

| Hasil | Jumlah | Porsi | |
|:--|--:|--:|:--|
| 🏆 Pemain menang | 2 | 2,7% | `▏` |
| 🤝 Seri | 4 | 5,3% | `█` |
| 🤖 RajaPapanBot menang | 69 | 92% | `█████████████` |

_Porsi dihitung dari pertandingan yang selesai di website. Menyerah dihitung sebagai kemenangan bot. Game dari API tidak punya sisi pemain, jadi tidak ikut tabel hasil, level, dan kualitas langkah._
Pemain memegang Putih **112×** dan Hitam **9×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Pemula | 15 | 0 | 1 | 8 |
| Menengah | 75 | 2 | 0 | 48 |
| Jago | 5 | 0 | 1 | 2 |
| Maksimal | 26 | 0 | 2 | 11 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| !! Brilliant | 10 | 0,4% |
| ! Great | 58 | 2,3% |
| ★ Best | 1.325 | 52,6% |
| 📖 Book | 309 | 12,3% |
| ✓ Excellent | 237 | 9,4% |
| ✓ Good | 261 | 10,4% |
| ?! Inaccuracy | 158 | 6,3% |
| ? Mistake | 103 | 4,1% |
| ?? Blunder | 58 | 2,3% |

## ♟️ Langkah pertama (Putih)

- `e4` — 71× (54,2%)
- `d4` — 29× (22,1%)
- `f4` — 8× (6,1%)
- `d3` — 4× (3,1%)
- `Nc3` — 3× (2,3%)
- `c4` — 3× (2,3%)
- `Nf3` — 2× (1,5%)
- `g3` — 2× (1,5%)
- `b4` — 2× (1,5%)
- `h4` — 2× (1,5%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 100 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | D56 | Queen's Gambit Declined: Lasker Defense | **7** | 0 / 0 | 0 | 0 | 0 |
| 2 | A03 | Bird Opening: Dutch Variation | **4** | 4 / 0 | 0 | 0 | 3 |
| 3 | B02 | Alekhine Defense: Scandinavian Variation, Geschev Gambit | **3** | 3 / 0 | 0 | 0 | 2 |
| 4 | C49 | Four Knights Game: Spanish Variation, Double Spanish | **3** | 3 / 0 | 0 | 0 | 2 |
| 5 | C55 | Italian Game: Two Knights Defense | **3** | 3 / 0 | 0 | 0 | 1 |
| 6 | B23 | Sicilian Defense: Closed, Traditional | **3** | 3 / 0 | 0 | 0 | 3 |
| 7 | A00 | Barnes Opening | **2** | 2 / 0 | 0 | 0 | 1 |
| 8 | A02 | Bird Opening | **2** | 2 / 0 | 0 | 0 | 2 |
| 9 | A02 | Bird Opening: Lasker Gambit | **2** | 2 / 0 | 0 | 0 | 1 |
| 10 | D00 | Blackmar-Diemer Gambit: Blackmar Gambit | **2** | 2 / 0 | 0 | 0 | 2 |
| 11 | A80 | Dutch Defense | **2** | 2 / 0 | 0 | 0 | 2 |
| 12 | A20 | English Opening: King's English Variation | **2** | 2 / 0 | 0 | 0 | 1 |
| 13 | A45 | Indian Defense | **2** | 2 / 0 | 0 | 0 | 1 |
| 14 | A45 | Indian Defense: Omega Gambit | **2** | 2 / 0 | 0 | 0 | 2 |
| 15 | A00 | Kádas Opening | **2** | 2 / 0 | 0 | 0 | 2 |
| 16 | C33 | King's Gambit Accepted: Bishop's Gambit, Bogoljubow Defense | **2** | 0 / 0 | 0 | 0 | 0 |
| 17 | C20 | King's Pawn Opening | **2** | 2 / 0 | 0 | 0 | 2 |
| 18 | A00 | Mieses Opening | **2** | 2 / 0 | 0 | 0 | 0 |
| 19 | D00 | Queen's Pawn Game | **2** | 2 / 0 | 0 | 0 | 1 |
| 20 | C45 | Scotch Game: Classical Variation, Intermezzo Variation | **2** | 2 / 0 | 0 | 0 | 2 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 13 Des 2026, 17.19 WIB | 🤝 Seri | 🔌 API | Queen's Gambit Declined: Lasker Defense | 197 |
| 13 Des 2026, 17.18 WIB | 🤝 Seri | 🔌 API | Queen's Gambit Declined: Lasker Defense | 196 |
| 13 Des 2026, 17.19 WIB | 🤝 Seri | 🔌 API | Queen's Gambit Declined: Lasker Defense | 199 |
| 13 Des 2026, 17.18 WIB | 🤝 Seri | 🔌 API | Queen's Gambit Declined: Lasker Defense | 193 |
| 13 Des 2026, 17.18 WIB | 🤝 Seri | 🔌 API | Queen's Gambit Declined: Lasker Defense | 194 |
| 13 Des 2026, 17.17 WIB | 🤝 Seri | 🔌 API | Queen's Gambit Declined: Lasker Defense | 191 |
| 13 Des 2026, 17.17 WIB | 🤝 Seri | 🔌 API | Queen's Gambit Declined: Lasker Defense | 188 |
| 13 Des 2026, 17.10 WIB | 🚪 Belum selesai | 🔌 API | King's Gambit Declined: Norwalde Variation, Schubert Variation | 20 |
| 13 Des 2026, 16.58 WIB | 🤝 Seri | 🔌 API | King's Gambit Accepted: Bishop's Gambit, Bogoljubow Defense | 164 |
| 13 Des 2026, 16.58 WIB | 🤝 Seri | 🔌 API | King's Gambit Accepted: Bishop's Gambit, Bogoljubow Defense | 165 |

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
