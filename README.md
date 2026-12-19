# quran-data

Data files that the Amal Tracker app downloads for its Quran reader. The
app checks every file against a fixed sha256 before using it, so a file
here must never be edited in place: a new version gets the app's list
updated too.

| File | What it is | Source | Terms |
| --- | --- | --- | --- |
| `tafsir/bengali_mokhtasar.json.gz` | Bangla translation of Al-Mukhtasar fi Tafsir al-Quran, one short tafsir per ayah (6236 ayahs) | [QuranEnc.com](https://quranenc.com/en/browse/bengali_mokhtasar) | QuranEnc (IslamHouse) terms: text unchanged, source cited |

Format: gzip of JSON `{"translation_key", "title", "version", "source",
"ayahs": [[sura, aya, text, footnotes], ...]}`, the text of each row exactly
as in QuranEnc's file.
