# Quran Data — translations, tafsir, transliteration and Mushaf layout

<p align="center"><b>English</b> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="README.tg.md">Тоҷикӣ</a></p>

**Open Quran datasets from SAKINA DevGroup: translations of the meanings in Tajik, Russian, English and Persian, the Tajik tafsir «Osonbayon», transliterations in three scripts, surah information in Tajik, and the KFGQPC V4 Mushaf layout. Each set covers all 114 surahs and 6,236 ayahs and comes as its own zip file with one JSON file inside.**

*Маълумоти Қуръон: тарҷумаҳо, тафсир, транскрипсия · Данные Корана: переводы смыслов, тафсир, транслитерация*

| | |
|---|---|
| **GitHub** | https://github.com/SakinaDevGroup/quran-data |
| **Hugging Face (mirror)** | https://huggingface.co/datasets/SakinaDevGroup/quran-data |
| **Releases** | [v1.1](https://github.com/SakinaDevGroup/quran-data/releases/tag/v1.1) (English and Russian sets) · [v1.0](https://github.com/SakinaDevGroup/quran-data/releases/tag/v1.0) (all other sets) |
| **Used in** | [SAKINA Quran Desktop](https://github.com/SakinaDevGroup/SakinaQuranDesktop) (Windows, macOS) |

## Contents

- [What is in it, by language](#what-is-in-it-by-language)
  - [Tajik](#tajik) · [Russian](#russian) · [English](#english) · [Persian](#persian) · [Common to all languages](#common-to-all-languages-arabic)
- [Download](#download)
- [File formats](#file-formats)
- [How to use the data](#how-to-use-the-data)
- [In SAKINA Quran](#in-sakina-quran)
- [Sources and licences](#sources-and-licences)
- [Versions](#versions)

## What is in it, by language

### Tajik

| Set | File | What is inside |
|---|---|---|
| Translation — Abdulmuhammad Ayati | [`quran_tj_ayati.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_tj_ayati.zip) | Tajik translation of the meanings, 6,236 ayahs |
| Translation — Abualomuddin (with commentary) | [`quran_tj_alomuddin.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_tj_alomuddin.zip) | Tajik translation with short explanations in brackets, 6,236 ayahs |
| Translation — Pioneers | [`quran_tj_pioneers.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_tj_pioneers.zip) | Tajik translation of the meanings, 6,236 ayahs |
| Transliteration (Tajik Cyrillic) | [`quran_transliteration.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_transliteration.zip) | How every ayah is read, in Tajik letters, 6,236 ayahs |
| Tafsir «Osonbayon» | [`quran_tafsir_osonbayon.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_tafsir_osonbayon.zip) | Tajik commentary: 5,635 entries; one entry may explain a group of ayahs |
| Surah information | [`quran_metadata.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_metadata.zip) | For each of the 114 surahs: Arabic and Tajik name, Meccan or Medinan, a Tajik introduction; for every ayah its number in the Qur'an, page and juz |

### Russian

| Set | File | What is inside |
|---|---|---|
| Translation — Elmir Kuliev | [`quran_ru_kuliev.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_ru_kuliev.zip) | Russian translation of the meanings, 6,236 ayahs |
| Transliteration (Russian) | [`quran_transliteration_ru.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.1/quran_transliteration_ru.zip) | How every ayah is read, in Russian letters, 6,236 ayahs |

### English

| Set | File | What is inside |
|---|---|---|
| Translation — Saheeh International | [`quran_en_sahih.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.1/quran_en_sahih.zip) | English translation of the meanings, 6,236 ayahs (text from Tanzil.net, unchanged) |
| Transliteration (English, Latin) | [`quran_transliteration_en.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.1/quran_transliteration_en.zip) | How every ayah is read, in Latin letters with the marks ḍ ẓ ṣ ṭ ḥ ʿ ʼ and long ā ī ū, 6,236 ayahs |

### Persian

| Set | File | What is inside |
|---|---|---|
| Persian translation | [`quran_fa_translation.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_fa_translation.zip) | Persian (Farsi) translation of the meanings, 6,236 ayahs |

### Common to all languages (Arabic)

| Set | File | What is inside |
|---|---|---|
| KFGQPC V4 — word glyphs | [`qpc-v4.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/qpc-v4.zip) | 83,668 entries (every word and every ayah-number sign) with the glyph code of the KFGQPC V4 page fonts |
| KFGQPC V4 — page layout | [`qpc-v4-tajweed-pages.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/qpc-v4-tajweed-pages.zip) | The 15-line Madani Mushaf: 604 pages, 9,046 lines (surah name, basmala or a run of words) |
| Uthmani text, word by word | [`uthmani-wbw.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/uthmani-wbw.zip) | The same 83,668 entries as Unicode Arabic text in Uthmani script |

The page and juz numbers in `quran_metadata.zip` do not depend on the language either.

**Other SAKINA datasets** in their own repositories: word by word in [Tajik](https://github.com/SakinaDevGroup/quran-word-by-word-tajik), [Russian](https://github.com/SakinaDevGroup/quran-word-by-word-russian) and [Persian](https://github.com/SakinaDevGroup/quran-word-by-word-farsi); [Sahih al-Bukhari in English](https://github.com/SakinaDevGroup/sahih-al-bukhari-english-json); [azkar and duas in Russian and English](https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration); Mushaf fonts [KFGQPC V4](https://github.com/SakinaDevGroup/KFGQPC_V4_tajweed) and [Madani 1405](https://github.com/SakinaDevGroup/al_quran_madani).

## Download

Every file is a direct link:

```
https://github.com/SakinaDevGroup/quran-data/releases/download/<version>/<file>
```

The same files on the Hugging Face mirror (use it when GitHub cannot be reached):

```
https://huggingface.co/datasets/SakinaDevGroup/quran-data/resolve/main/releases/<version>/<file>
```

<details>
<summary><b>All files with size and SHA-256</b></summary>

| Version | File | Size | SHA-256 |
|---|---|---:|---|
| v1.0 | `quran_tj_ayati.zip` | 334,106 | `066685b8e7a82ea9e17756eb7bfaff7a9fefa9dce4518a7565c417a7df5585c1` |
| v1.0 | `quran_tj_alomuddin.zip` | 370,977 | `c9e24658d993bcb272ede4d6ebc989e4125b2ac8c4dd8e58ea6a7c58dd1d00e3` |
| v1.0 | `quran_tj_pioneers.zip` | 424,862 | `fdb80cdae0d42eda4c7be0be3acb947cf5faacdbc62dbf2c535bb93dbfa729e4` |
| v1.0 | `quran_transliteration.zip` | 260,214 | `3d40d4dcfa38d03d14a29380c2fe71b88d3d04abb1ca10d0beeff51a860b1a08` |
| v1.0 | `quran_tafsir_osonbayon.zip` | 2,655,657 | `bb4b90c9f37e74519a8c9503f8197053958cd05715c42f103c4054cd74899756` |
| v1.0 | `quran_metadata.zip` | 147,529 | `844cfaa54d61b59fc24f5510a9acfd028f37d8ca6035cc826bf4d14ce9e86a25` |
| v1.0 | `quran_ru_kuliev.zip` | 344,964 | `7d7eeea881cab2f7f16901f7e8bad3b5e78a7cdc09b71f204e65e228a9c3a829` |
| v1.0 | `quran_fa_translation.zip` | 414,542 | `79bb1665e180f065feafec0ad977f130f6171bdf72bc2a5700be5f309b0c61e6` |
| v1.0 | `qpc-v4.zip` | 1,085,525 | `6623c96e34675bb353e4a5d6a7ab785ede9f3d16731036acbd5744cf4870de2b` |
| v1.0 | `qpc-v4-tajweed-pages.zip` | 84,064 | `ab8d85919972c9ff643e6c92c32ae2b2e80e7512df98c5d0b16f307bbe78ae15` |
| v1.0 | `uthmani-wbw.zip` | 1,385,383 | `6f654f904e6d35827a97ee17da14bf8f534e628aedd9211d8b4f609a181ab730` |
| v1.1 | `quran_en_sahih.zip` | 300,614 | `85482e058ca43d10ed035209e27f1c4ec2250f9a9032c02bc41570cb15402694` |
| v1.1 | `quran_transliteration_en.zip` | 249,394 | `f594f181d50c3eb4a50e630f79388b8ad6ac69252dd8c21379524b93c33bcf70` |
| v1.1 | `quran_transliteration_ru.zip` | 270,381 | `dca7ea93535233f06145babacb6c95cd97d0d759a85d9aa27eb5680fab77ad54` |

</details>

To check a downloaded file, compare its SHA-256 with the table (GitHub also shows it on the release page and in its API as the asset `digest`):

```bash
shasum -a 256 quran_tj_ayati.zip                       # macOS, Linux
Get-FileHash quran_tj_ayati.zip -Algorithm SHA256      # Windows PowerShell
```

## File formats

Every zip holds one JSON file with the same name (`quran_tj_ayati.zip` → `quran_tj_ayati.json`), in UTF-8. Some files begin with a byte-order mark (BOM): read them as `utf-8-sig` in Python, or strip `﻿` in JavaScript. Surahs and ayahs are numbered from 1, as in the Mushaf.

### A. Translation keyed by surah

`quran_ru_kuliev`, `quran_tj_alomuddin`, `quran_tj_pioneers`, `quran_fa_translation` — the key is the surah number (as text), the value is the list of its ayahs:

```json
{
  "1": [
    { "verse": 1, "text": "Во имя Аллаха, Милостивого, Милосердного" },
    { "verse": 2, "text": "Хвала Аллаху, Господу миров" }
  ],
  "2": [ ... ]
}
```

### B. Surahs with ayahs

`quran_tj_ayati`, `quran_transliteration`, `quran_tafsir_osonbayon`, and all v1.1 files:

```json
{
  "data": {
    "surahs": [
      { "number": 1, "ayahs": [
        { "number": 1, "text": "Ба номи Худованди бахшояндаи меҳрубон!" },
        { "number": 2, "text": "Ситоиш Худоро, ки Парвардигори ҷаҳониён аст." }
      ] }
    ]
  }
}
```

The v1.1 files also describe themselves at the top: `id`, `title`, `language`, `source`, `license`, `homepage` (and `translator` for Saheeh International).

In the **tafsir** an entry is stored under the first ayah it explains, so some ayahs have no entry of their own (Al-Fatiha starts at ayah 2). For an ayah without an entry, take the nearest entry before it in the same surah — it covers that ayah.

### C. Surah information

`quran_metadata`:

```json
{
  "data": {
    "surahs": [
      {
        "number": 1,
        "name": "سُورَةُ ٱلْفَاتِحَةِ",
        "name_tajik": "Фотиҳа",
        "revelationType": "Маккӣ",
        "description": "Сураи 1-уми Қуръон буда, дар Маккаи мукаррама нозил шуда, аз 7 оят иборат аст. …",
        "ayahs": [
          { "numberInSurah": 1, "number": 1, "page": 1, "juz": 1 },
          { "numberInSurah": 2, "number": 2, "page": 1, "juz": 1 }
        ]
      }
    ]
  }
}
```

`revelationType` is `Маккӣ` (Meccan) or `Мадинӣ` (Medinan); `number` in an ayah is its number in the whole Qur'an (1–6236); `page` is the page of the 604-page Madani Mushaf.

### D. Words

`uthmani-wbw` and `qpc-v4` — one entry per word, keyed `surah:ayah:word`; the last entry of every ayah is its number sign. `id` runs from 1 to 83,668 through the whole Qur'an and is the same in both files.

```json
{
  "1:1:1": { "id": 1, "surah": "1", "ayah": "1", "word": "1", "location": "1:1:1", "text": "بِسْمِ" },
  "1:1:5": { "id": 5, "surah": "1", "ayah": "1", "word": "5", "location": "1:1:5", "text": "١" }
}
```

In `qpc-v4` the `text` is a glyph code (for example `ﱁ`) that is drawn only with the KFGQPC V4 font of that word's page — 604 fonts, one per page ([KFGQPC_V4_tajweed](https://github.com/SakinaDevGroup/KFGQPC_V4_tajweed)). Note that `surah`, `ayah` and `word` are strings here.

### E. Page layout

`qpc-v4-tajweed-pages` — a list of 9,046 lines of the 15-line Mushaf in reading order:

```json
[
  { "page_number": 1, "line_number": 1, "line_type": "surah_name", "is_centered": 1, "first_word_id": "", "last_word_id": "", "surah_number": 1 },
  { "page_number": 1, "line_number": 2, "line_type": "ayah", "is_centered": 1, "first_word_id": 1, "last_word_id": 5, "surah_number": "" }
]
```

`line_type` is `surah_name`, `basmallah` or `ayah`. An `ayah` line shows the words whose `id` (format D) runs from `first_word_id` to `last_word_id`; `is_centered` is 1 for a centred line. Fields that do not apply are empty strings.

## How to use the data

### Python

```python
import hashlib, io, json, urllib.request, zipfile

BASE = "https://github.com/SakinaDevGroup/quran-data/releases/download"

def load(version, file, sha256=None):
    """Download a set, check its SHA-256 and return the JSON inside."""
    data = urllib.request.urlopen(f"{BASE}/{version}/{file}").read()
    if sha256 and hashlib.sha256(data).hexdigest() != sha256:
        raise ValueError(f"{file}: checksum mismatch")
    with zipfile.ZipFile(io.BytesIO(data)) as z:
        return json.loads(z.read(file.replace(".zip", ".json")).decode("utf-8-sig"))

def ayahs(doc):
    """(surah, ayah, text) from a file of format A or B."""
    if "data" in doc:
        for s in doc["data"]["surahs"]:
            for a in s["ayahs"]:
                yield s["number"], a["number"], a["text"]
    else:
        for surah, items in doc.items():
            for a in items:
                yield int(surah), a["verse"], a["text"]

ayati = {(s, a): t for s, a, t in ayahs(load("v1.0", "quran_tj_ayati.zip"))}
print(ayati[1, 1])            # Ба номи Худованди бахшояндаи меҳрубон!

tafsir = {(s, a): t for s, a, t in ayahs(load("v1.0", "quran_tafsir_osonbayon.zip"))}
def tafsir_for(surah, ayah):
    """The entry that explains an ayah: its own, or the nearest one before it."""
    for n in range(ayah, 0, -1):
        if (surah, n) in tafsir:
            return n, tafsir[surah, n]
    return None

words = load("v1.0", "uthmani-wbw.zip")
print([w["text"] for k, w in words.items() if k.startswith("1:1:")])
# ['بِسْمِ', 'ٱللَّهِ', 'ٱلرَّحْمَـٰنِ', 'ٱلرَّحِيمِ', '١']
```

### JavaScript (Node.js 18+)

```js
// npm install fflate
import { unzipSync, strFromU8 } from 'fflate'

const BASE = 'https://github.com/SakinaDevGroup/quran-data/releases/download'

async function load(version, file) {
  const res = await fetch(`${BASE}/${version}/${file}`)
  if (!res.ok) throw new Error(`${file}: HTTP ${res.status}`)
  const files = unzipSync(new Uint8Array(await res.arrayBuffer()))
  const json = strFromU8(files[file.replace('.zip', '.json')]).replace(/^﻿/, '')
  return JSON.parse(json)
}

const sahih = await load('v1.1', 'quran_en_sahih.zip')
console.log(sahih.data.surahs[0].ayahs[0].text)
// In the name of Allah, the Entirely Merciful, the Especially Merciful.
```

### Good practice

- Show the translator's name and the source next to a translation or tafsir (see [Sources and licences](#sources-and-licences)).
- Keep the Arabic text exactly as it is: do not "correct" or normalise it.
- Check the SHA-256 of every file you download, and fall back to the Hugging Face mirror when GitHub is unavailable.

## In SAKINA Quran

[SAKINA Quran Desktop](https://github.com/SakinaDevGroup/SakinaQuranDesktop) reads these files as they are:

- **Built into the app** (work offline from the first start): Ayati, Kuliev, the Tajik transliteration, the tafsir «Osonbayon», the surah information, and the KFGQPC V4 words and page layout.
- **Downloaded when needed:** Abualomuddin, Pioneers, the Persian translation; Saheeh International and the English transliteration for English readers; the Russian transliteration for Russian readers.
- Every file is checked against its SHA-256 before it is installed. When a newer release of a file appears here, the app finds it at start and updates the downloaded copy by itself.

## Sources and licences

| Set | Source | Terms |
|---|---|---|
| Ayati, Abualomuddin, Pioneers, Kuliev, Persian translation | Translations of the meanings by their translators | The rights to each translation stay with its translator or publisher. Distributed by SAKINA DevGroup for reading and study; name the translator and this repository. |
| Tafsir «Osonbayon» | Tajik tafsir | The rights stay with its authors. Name the tafsir and this repository. |
| Saheeh International | [Tanzil.net](https://tanzil.net/trans/en.sahih) (`en.sahih`, 24 April 2011), unchanged | Tanzil terms: free for non-commercial use with attribution; the translation is © Saheeh International. |
| Tajik transliteration, surah information | SAKINA DevGroup | Open data: free to use with a link to this repository. |
| English and Russian transliteration | SAKINA DevGroup: made from the Tajik transliteration, aligned letter by letter with the Uthmani Arabic text of [Tanzil](https://tanzil.net/download/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), SAKINA DevGroup |
| KFGQPC V4 words and page layout, Uthmani words | Derived from the Mushaf of the King Fahd Glorious Qur'an Printing Complex (KFGQPC) | The Mushaf, its script and fonts belong to KFGQPC. Distributed by SAKINA DevGroup. |

The Arabic text of the Qur'an is not changed in any file.

## Versions

| Version | Date | Changes |
|---|---|---|
| [v1.1](https://github.com/SakinaDevGroup/quran-data/releases/tag/v1.1) | 2026-12-08 | Added for English and Russian readers: Saheeh International, the English and the Russian transliteration |
| [v1.0](https://github.com/SakinaDevGroup/quran-data/releases/tag/v1.0) | 2026-08-03 | First release: 11 sets — Tajik, Russian and Persian translations, Tajik transliteration, tafsir «Osonbayon», surah information, KFGQPC V4 words and page layout, Uthmani words |

A corrected set is published as a new release with the same file name.

**Found a mistake?** Please [open an issue](https://github.com/SakinaDevGroup/quran-data/issues) with the file, the surah and ayah, and what should be there.

---

© SAKINA DevGroup · [GitHub](https://github.com/SakinaDevGroup) · [Hugging Face](https://huggingface.co/SakinaDevGroup)
