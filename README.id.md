# localize

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | **Bahasa Indonesia**

Sebuah skill [Agent Skills](https://agentskills.io) (berfungsi di Claude Code, Codex, Gemini CLI, OpenCode, dan agen lain yang mendukung format ini) untuk melokalisasi situs web, aplikasi web, aplikasi seluler, dan perangkat lunak desktop ke bahasa lain, dengan pemeriksaan yang menjaga terjemahan tetap akurat.

Upaya menerjemahkan UI secara akurat gagal dengan cara yang sudah dapat ditebak: label satu kata yang diterjemahkan tanpa konteksnya, istilah produk yang diterjemahkan dengan tiga cara berbeda, `{placeholder}` yang rusak, bentuk plural yang salah untuk bahasa Rusia atau Arab, serta label bahasa Jerman yang tidak lagi muat di tombolnya. Untuk setiap risiko tersebut, skill ini menyediakan sumber konteks atau pemeriksaan:

| Risiko | Yang dilakukan skill ini |
|---|---|
| Label pendek yang ambigu | `context` menemukan di mana setiap string digunakan dalam kode |
| Istilah yang tidak konsisten | glosarium yang diterapkan oleh `check` (dengan masking untuk nama merek dan flag baris perintah, serta daftar bentuk yang diterima) |
| Placeholder dan markup yang rusak | `check` membandingkan `{x}`, `{{x}}`, `%s`, `%1$s`, `%@`, argumen ICU, tag HTML, dan pemisah baris |
| Pergeseran makna | `blind` dan `backtrans`: terjemahan balik tanpa melihat teks asli (*blind back-translation*), diurutkan berdasarkan tingkat pergeseran |
| Bentuk plural | `check` mengetahui bentuk plural yang dibutuhkan 75 bahasa, dan menandai gagal (error) pada plural ICU, grup i18next `_one`/`_few`, set gettext `msgstr[i]`, atau `<plurals>` Android yang kekurangan salah satu bentuk tersebut |
| Masalah panjang teks dan aksara | peringatan untuk string yang terlalu panjang dan teks yang tidak menggunakan aksara bahasa target; `…` di akhir yang hilang atau ditambahkan dianggap error |
| Teks bahasa Inggris yang diedit | `rekey` mempertahankan terjemahan ketika teks hanya diubah pada huruf kapital, tanda baca, atau spasi, serta mencantumkan setiap edit lainnya beserta terjemahan lamanya |
| Revisi berlebihan saat review | alur kerja ini memisahkan koreksi dari preferensi, dan `diff` mencantumkan setiap perubahan untuk reviewer |
| Varian regional | `regional` hanya menyimpan baris es-MX yang berbeda dari es, dan menolak varian aksara |
| RTL dan tata letak | daftar periksa dalam alur kerja; UI tetap harus dilihat langsung |
| Klaim keandalan | catatan status review di dalam proyek, dengan level tetap dari `machine` hingga `native-line-by-line`; teks hukum, pembayaran, dan medis wajib ditinjau oleh penutur asli |
| README dan dokumentasi | `md-split` dan `md-build` mengubah Markdown menjadi segmen (termasuk komentar kode dan teks alt gambar) lalu menyusunnya kembali, serta menandai error jika ada code span, link, atau URL yang berubah, anchor dalam halaman yang rusak, atau teks tebal yang tidak tampil dengan benar |
| Bahasa Tionghoa Sederhana dan Tradisional | peringatan untuk karakter dari aksara yang salah, serta panduan kosakata dan tipografi yang digunakan dalam zh-TW |

## Format

JSON (flat atau nested), `.arb`, `.po`/`.pot`, `.properties`, Android `strings.xml`, iOS `.strings`, `.tsv`, tabel JS atau Python yang menggunakan teks bahasa Inggris sebagai kunci, serta dokumen Markdown seperti README. Entri plural dibaca sebagai satu id per bentuk. Format lain dapat dikonversi ke JSON flat terlebih dahulu; pemeriksaan bekerja pada `{id: text}`.

## Instalasi

Clone ke folder skill yang dibaca agen Anda: `~/.agents/skills/` untuk Codex, Gemini CLI, OpenCode, dan sebagian besar agen lainnya, `~/.claude/skills/` untuk Claude Code.

```bash
git clone https://github.com/chrisye96/localize-skill ~/.agents/skills/localize
```

Lalu minta agen Anda menambahkan bahasa ke sebuah proyek ("terjemahkan aplikasi ini ke bahasa Spanyol"). Skrip ini hanya membutuhkan Python 3.8+ dan pustaka standar:

```bash
python scripts/l10n.py --help
```

## Struktur

```
SKILL.md                              alur kerja yang diikuti agen
scripts/l10n.py                       export, context, check, emit, md-split, md-build, rekey, regional, diff, blind, backtrans
references/english-keyed-tables.md    proyek yang menggunakan teks bahasa Inggris sebagai kunci
references/readme.md                  menerjemahkan README atau dokumen Markdown lainnya
references/chinese.md                 Bahasa Tionghoa Sederhana dan Tradisional: kosakata, tipografi, mengutip teks UI
references/review-status.md           catatan status review: level dan template
references/phone-remote.md            contoh kasus lengkap yang menjadi dasar pembuatan dan pengujian skill ini
tests/test_l10n.py                    python -m unittest discover -s tests
```

## Diujikan pada

Menambahkan bahasa Spanyol dan Arab ke [phone-remote](https://github.com/chrisye96/phone-remote) dalam salinan uji coba: semua pemeriksaan lolos, 79 tes bawaan proyek tersebut lolos, dan kedua bahasa diperiksa di browser dengan lebar layar ponsel. Lihat `references/phone-remote.md` untuk temuan dari uji coba tersebut.

> Dokumen ini adalah terjemahan mesin yang belum ditinjau baris demi baris oleh penutur asli. Jika terdapat perbedaan, versi [bahasa Inggris](README.md) yang berlaku.
