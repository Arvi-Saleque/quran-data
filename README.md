# quran-data

Data files that the Amal Tracker app downloads for its Quran reader. The
app checks every file against a fixed sha256 before using it, so a file
here must never be edited in place: a new version gets the app's list
updated too.

| File | What it is | Source | Terms |
| --- | --- | --- | --- |
| `tafsir/bn-tafseer-ibn-e-kaseer.json.gz` | Tafsir Ibn Kathir in Bangla (Tafsir Publication Committee); several ayahs are often explained together. The source file has "(আরবি)" where the Arabic was | [QUL by Tarteel](https://qul.tarteel.ai/resources/tafsir) | QUL: licence not yet confirmed by QUL; file unchanged, source cited |
| `tafsir/bn-tafsir-ahsanul-bayaan.json.gz` | Tafsir Ahsanul Bayaan in Bangla (Hafiz Salahuddin Yusuf): the ayah's translation, then notes | [QUL by Tarteel](https://qul.tarteel.ai/resources/tafsir) | QUL: licence not yet confirmed by QUL; file unchanged, source cited |
| `tafsir/bn-tafsir-abu-bakr-zakaria.json.gz` | Tafsir of Dr. Abu Bakr Muhammad Zakaria in Bangla: the ayah's translation, then his notes | [QUL by Tarteel](https://qul.tarteel.ai/resources/tafsir) | QUL: licence not yet confirmed by QUL; file unchanged, source cited |
| `tafsir/bengali_mokhtasar.json.gz` | Bangla translation of Al-Mukhtasar fi Tafsir al-Quran, one short tafsir per ayah (6236 ayahs) | [QuranEnc.com](https://quranenc.com/en/browse/bengali_mokhtasar) | QuranEnc (IslamHouse) terms: text unchanged, source cited |
| `translation/en.sahih.txt.gz` | Saheeh International, English translation (Tanzil `en.sahih`, 24 April 2011), with Tanzil's notice | [Tanzil](https://tanzil.net/trans/) | Tanzil: verbatim, with its notice and a link to tanzil.net |

Formats: Tanzil files are gzip of Tanzil's text file as downloaded
(`surah|ayah|text` lines, then its notice). QUL files are gzip of QUL's JSON as downloaded
(`{"surah:ayah": {"text", "ayah_keys"?} | "first surah:ayah of its group"}`).
QuranEnc files are gzip of JSON `{"translation_key", "title", "version", "source",
"ayahs": [[sura, aya, text, footnotes], ...]}`, the text of each row exactly
as in QuranEnc's file.
