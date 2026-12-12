# Format data

Repo: https://github.com/AdityaDevID/RajaPapan · Lisensi data: CC0 1.0

## Struktur

- Branch `main`: README.md, OPENINGS.md, stats.json (semua otomatis), plus file statis (LICENSE, NOTICE.md, CITATION.cff, file ini).
- Satu branch per langkah pertama Putih (`e4`, `d4`, `Nf3`, ...). Tiap branch berdiri sendiri (tanpa riwayat main).
- Dalam branch, jalur folder = urutan langkah (notasi SAN tanpa `+` dan `#`), maksimal 12 langkah.
  Contoh: `e5/Nf3/Nc6/logs.json` = game yang diawali 1.e4 e5 2.Nf3 Nc6.

## logs.json

```json
{
 "count": 42,
 "results": { "1-0": 10, "0-1": 25, "1/2-1/2": 5, "*": 2 },
 "games": [ /* 20 game terbaru yang melewati folder ini */ ]
}
```

- `count`: jumlah game unik yang melewati urutan langkah ini.
- `results`: hitungan hasil PGN. `*` = game ditinggalkan sebelum selesai.

Satu entri di `games`:

| Field | Arti |
|:--|:--|
| `date` | waktu simpan (UTC, ISO 8601) |
| `gid` | id game acak (game yang sama tidak dihitung dua kali) |
| `end` | `mate`, `draw`, `resign`, atau `abandon` |
| `result` | `1-0`, `0-1`, `1/2-1/2`, atau `*` |
| `color` | warna pemain: `w` atau `b` |
| `level` | level bot: `250` Pemula, `60` Menengah, `20` Jago, `0` Maksimal |
| `moves` | daftar langkah SAN, lengkap dari awal |
| `ratings` | penilaian per langkah (sejajar dengan `moves`); `null` untuk langkah bot |
| `stats` | `hints`, `undos`, `stars` (0-5), `points`, `acc` (akurasi %), `opening`, `eco` |

Penilaian: `brilliant`, `great`, `best`, `book`, `excellent`, `good`, `inacc`, `mistake`, `blunder`.

Server memutar ulang setiap game dari posisi awal sebelum disimpan: langkah ilegal ditolak, dan
`opening`/`eco` dihitung server dari buku lichess (bukan dari klien).
Penilaian (`ratings`), akurasi, dan poin dikirim browser, jadi anggap sebagai data self-reported.

## stats.json

Agregat seluruh repo (dipakai untuk README): `games`, `finished`, `abandoned`, `plies`, `nodes`,
`results`, `out` (sudut pandang pemain), `levels`, `ratings`, `firstMoves`, `openings`
(kunci `ECO|Nama`), dan `recent` (150 game terakhir, dipakai untuk mengganti snapshot game yang sama).
