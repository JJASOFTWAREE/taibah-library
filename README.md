# Taibah library files

Downloadable tafsir files used by the «مصحف طيبة» Quran app. Each file is gzip NDJSON: one header object
(`format`, `item`, `version`, `source`, `license`), then one array per ayah `[sura, aya, text, notes]` for all 6236 ayat,
in Mushaf order. `text` keeps the book's words; only typesetting marks were turned into simple markup
(`<span class='aya'>﴿…﴾</span>` for quoted Quran words, `<span class='fn'>n</span>` for a footnote mark whose note is in
`notes`). An empty `text` means the author explains that ayah together with the ayat before it.

## Sources and credit

| File | Book | Source | Version | Licence |
|---|---|---|---|---|
| `saadi.ndjson.gz` | تيسير الكريم الرحمن — السعدي | [مركز تفسير للدراسات القرآنية](https://tafsir.net) — dataset [tafsircenter/tafsir-mcp-data](https://huggingface.co/datasets/tafsircenter/tafsir-mcp-data) | 2026-05-13 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `ibn_katheer.ndjson.gz` | تفسير القرآن العظيم — ابن كثير | same | 2026-05-13 | CC BY 4.0 |
| `baghawi.ndjson.gz` | معالم التنزيل — البغوي | same | 2026-05-13 | CC BY 4.0 |
| `tabari.ndjson.gz` | جامع البيان — الطبري | same | 2026-05-13 | CC BY 4.0 |
| `jalalayn.ndjson.gz` | تفسير الجلالين | [الموسوعة القرآنية quranpedia.net](https://quranpedia.net) (OsoulCenter), book 272 | 2026-08-10 | Quranpedia data licence |
| `qurtubi.ndjson.gz` | الجامع لأحكام القرآن — القرطبي | [الموسوعة القرآنية quranpedia.net](https://quranpedia.net) (OsoulCenter), book 366 | 2026-11-28 | Quranpedia data licence |

Changes made (as CC BY 4.0 asks us to say): the source tables were split into one file per book and re-formatted as
described above; footnote marks were renumbered per ayah; al-Qurtubi's printed pages were cut at the book's own ayah
headings. No words of the books were changed.

Quranpedia's data is the work of the Quranpedia team; its licence allows republishing with credit to
«الموسوعة القرآنية quranpedia.net», a link, and the dump's version (given above). Official source:
https://quranpedia.net and https://api.quranpedia.net only.

Each release lists the SHA-256 of every file; the app checks it after download.
