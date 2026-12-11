# Taibah library files

Downloadable tafsir and translation files used by the «مصحف طيبة» Quran app. Each file is gzip NDJSON: one header object
(`format`, `item`, `version`, `source`, `license`), then one array per ayah `[sura, aya, text, notes]` for all 6236 ayat,
in Mushaf order. `text` keeps the book's words; only typesetting marks were turned into simple markup
(`<span class='aya'>﴿…﴾</span>` for quoted Quran words, `<span class='fn'>n</span>` for a footnote mark whose note is in
`notes`). An empty `text` means the author explains that ayah together with the ayat before it.

## Sources and credit

| File | Book | Source | Version | Licence |
|---|---|---|---|---|
| `saadi.ndjson.gz` | تيسير الكريم الرحمن — السعدي | [مركز تفسير للدراسات القرآنية](https://tafsir.net) — dataset [tafsircenter/tafsir-mcp-data](https://huggingface.co/datasets/tafsircenter/tafsir-mcp-data) | 2026-05-13 (file 2026-12-05, release `tafsir-2`) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `ibn_katheer.ndjson.gz` | تفسير القرآن العظيم — ابن كثير | same | 2026-05-13 (file 2026-12-05, release `tafsir-2`) | CC BY 4.0 |
| `baghawi.ndjson.gz` | معالم التنزيل — البغوي | same | 2026-05-13 | CC BY 4.0 |
| `tabari.ndjson.gz` | جامع البيان — الطبري | same | 2026-05-13 (file 2026-12-05, release `tafsir-2`) | CC BY 4.0 |
| `jalalayn.ndjson.gz` | تفسير الجلالين | [الموسوعة القرآنية quranpedia.net](https://quranpedia.net) (OsoulCenter), book 272 | 2026-08-10 | Quranpedia data licence |
| `qurtubi.ndjson.gz` | الجامع لأحكام القرآن — القرطبي | [الموسوعة القرآنية quranpedia.net](https://quranpedia.net) (OsoulCenter), book 366 | 2026-11-28 | Quranpedia data licence |

Changes made (as CC BY 4.0 asks us to say): the source tables were split into one file per book and re-formatted as
described above; footnote marks were renumbered per ayah; al-Qurtubi's printed pages were cut at the book's own ayah
headings. No words of the books were changed.

Release `tafsir-2` (al-Sa'di, Ibn Kathir and al-Tabari, file version 2026-12-05) also removes marks of the dataset's
own production that are not the books' text: in al-Tabari `[as1]`/`[as2]` and the note «أسانيد بدون هوامش هنا», «ممم بقية
السابق ممم -[n]-_» and the closing «ممم» in footnotes, and a stray «<»; in al-Sa'di «[ممم تحتاج مزيد بحث]» and «ممم سقط»; in
Ibn Kathir a stray «>»; and the print's page-foot rule «__________». Notes that stood under that rule («(*) …», «(1) …»),
and another edition's notes pasted after «---- الهوامش :» (al-Tabari 26:56), were moved to the ayah's notes. One word
swallowed by a mark was restored: al-Tabari 6:54 «وقد مضت ممم 1 لروايةُ» → «وقد مضت الروايةُ».

Quranpedia's data is the work of the Quranpedia team; its licence allows republishing with credit to
«الموسوعة القرآنية quranpedia.net», a link, and the dump's version (given above). Official source:
https://quranpedia.net and https://api.quranpedia.net only.

## Translations

| File | Translation | Source | Version | Licence |
|---|---|---|---|---|
| `malay_basmeih.ndjson.gz` | Malay translation of the meanings — Abdullah Muhammad Basmeih («Tafsir Pimpinan Ar-Rahman») | [الموسوعة القرآنية quranpedia.net](https://quranpedia.net) (OsoulCenter), book 13630, dump 2026-12-01; checked against [Tanzil](https://tanzil.net) `ms.basmeih` | 2026-12-11 (release `translation-1`) | Quranpedia data licence; Tanzil: unchanged, with credit to the translator and Tanzil.net |

The translator's words are unchanged. The Quranpedia copy was compared word for word with Tanzil's copy of the same
translation: 6229 of 6236 ayat agree, and in the 7 that differ the copy without the slip was kept (3:179, 4:140, 9:80
«munafik»; 28:86 «Al-Quran»; 92:11 «apabila»; 95:1 and 97:1 without Arabic text inside the translation). `notes` is empty.

Each release lists the SHA-256 of every file; the app checks it after download.
