<div align="center">

# ♞ RajaPapan Chess — Data Pertandingan

**Arsip terbuka semua pertandingan melawan RajaPapanBot (Stockfish 19).**
Setiap langkah dicatat, dinilai, dan dibuka untuk siapa saja yang ingin belajar.

![Lisensi](https://img.shields.io/badge/data-CC0%201.0-brightgreen)
![Pertandingan](https://img.shields.io/badge/pertandingan-7-blue)
![Langkah dipelajari](https://img.shields.io/badge/langkah%20dipelajari-48-orange)
![Pembukaan](https://img.shields.io/badge/pembukaan-7-purple)

</div>

> 🔄 **README ini diperbarui otomatis** oleh server setiap ada pertandingan baru yang tersimpan.
> Terakhir diperbarui: **12 Des 2026, 14.34 WIB**. Jangan diedit manual, nanti tertimpa.

## Tentang project

RajaPapan Chess adalah website catur di mana pemain melawan **RajaPapanBot**. Tiap langkah pemain dinilai
engine Stockfish (Brilliant, Great, Best, Book, Excellent, Good, Inaccuracy, Mistake, Blunder).
Setiap pertandingan yang disimpan masuk ke repo ini sebagai data terbuka berlisensi **CC0 (domain publik)**:
pakai untuk belajar, riset, bikin bot, atau dataset latihan, tanpa perlu izin.
Yang disimpan hanya data catur (langkah, penilaian, hasil, level, pembukaan). **Tidak ada nama, IP, atau identitas pemain.**

## Ringkasan

| | |
|:--|--:|
| 🎮 Total pertandingan | **7** |
| ✅ Selesai | 6 |
| 🚪 Ditinggalkan di tengah jalan | 1 |
| 🧠 Langkah dipelajari (urutan langkah unik, kedalaman ≤ 12) | **48** |
| ♟️ Total langkah dimainkan (semua game) | 234 |
| 📖 Pembukaan berbeda yang muncul | 7 |
| 🎯 Rata-rata akurasi pemain (game selesai) | 95% |
| ⭐ Rata-rata bintang | 1,3 / 5 |
| 📅 Mulai tercatat | 12 Des 2026, 14.08 WIB |


## Hasil pertandingan

| Hasil | Jumlah | Porsi | |
|:--|--:|--:|:--|
| 🏆 Pemain menang | 0 | 0% | `▏` |
| 🤝 Seri | 0 | 0% | `▏` |
| 🤖 RajaPapanBot menang | 6 | 100% | `██████████████` |

_Porsi dihitung dari pertandingan yang selesai. Menyerah dihitung sebagai kemenangan bot._
Pemain memegang Putih **7×** dan Hitam **0×**.

### Per level bot

| Level | Game | Pemain menang | Seri | Bot menang |
|:--|--:|--:|--:|--:|
| Menengah | 7 | 0 | 0 | 6 |

## 🧠 Kualitas langkah pemain

| Penilaian | Jumlah | Porsi |
|:--|--:|--:|
| ! Great | 3 | 2,6% |
| ★ Best | 68 | 58,1% |
| 📖 Book | 22 | 18,8% |
| ✓ Excellent | 4 | 3,4% |
| ✓ Good | 11 | 9,4% |
| ?! Inaccuracy | 3 | 2,6% |
| ? Mistake | 3 | 2,6% |
| ?? Blunder | 3 | 2,6% |

## ♟️ Langkah pertama (Putih)

- `e4` — 7× (100%)

## 📖 Pembukaan yang sudah dimainkan

Pembukaan yang muncul di pertandingan melawan bot, urut dari yang paling sering (20 teratas).
**[Lihat semua 7 pembukaan →](OPENINGS.md)**

| # | ECO | Pembukaan | Muncul | Kamu Putih / Hitam | Menang pemain | Seri | Menang bot |
|--:|:--:|:--|--:|:--:|--:|--:|--:|
| 1 | B02 | Alekhine Defense: Scandinavian Variation, Geschev Gambit | **1** | 1 / 0 | 0 | 0 | 0 |
| 2 | C44 | King's Knight Opening: Normal Variation | **1** | 1 / 0 | 0 | 0 | 1 |
| 3 | C45 | Scotch Game: Fraser Variation | **1** | 1 / 0 | 0 | 0 | 1 |
| 4 | C45 | Scotch Game: Romanishin Variation | **1** | 1 / 0 | 0 | 0 | 1 |
| 5 | B50 | Sicilian Defense | **1** | 1 / 0 | 0 | 0 | 1 |
| 6 | B23 | Sicilian Defense: Closed | **1** | 1 / 0 | 0 | 0 | 1 |
| 7 | B50 | Sicilian Defense: Modern Variations | **1** | 1 / 0 | 0 | 0 | 1 |

## 🕒 Pertandingan terbaru

| Waktu | Hasil | Level | Pembukaan | Langkah |
|:--|:--|:--|:--|--:|
| 12 Des 2026, 14.34 WIB | 🤖 Bot menang | Menengah | Sicilian Defense: Modern Variations | 22 |
| 12 Des 2026, 14.31 WIB | 🤖 Bot menang | Menengah | Sicilian Defense: Closed | 64 |
| 12 Des 2026, 14.30 WIB | 🤖 Bot menang | Menengah | Scotch Game: Romanishin Variation | 66 |
| 12 Des 2026, 14.27 WIB | 🤖 Bot menang | Menengah | King's Knight Opening: Normal Variation | 4 |
| 12 Des 2026, 14.26 WIB | 🤖 Bot menang | Menengah | Sicilian Defense | 6 |
| 12 Des 2026, 14.26 WIB | 🤖 Bot menang | Menengah | Scotch Game: Fraser Variation | 24 |
| 12 Des 2026, 14.08 WIB | 🚪 Ditinggalkan | Menengah | Alekhine Defense: Scandinavian Variation, Geschev Gambit | 48 |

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
