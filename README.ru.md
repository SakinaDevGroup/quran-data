# Данные Корана — переводы смыслов, тафсир, транслитерация и разметка Мусхафа

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <b>Русский</b> &nbsp;·&nbsp; <a href="README.tg.md">Тоҷикӣ</a></p>

**Открытые наборы данных Корана от SAKINA DevGroup: переводы смыслов на таджикский, русский, английский и персидский языки, таджикский тафсир «Осонбаён», транслитерация на трёх алфавитах, сведения о сурах на таджикском и разметка Мусхафа KFGQPC V4. Каждый набор охватывает все 114 сур и 6 236 аятов и лежит в отдельном zip-файле с одним JSON-файлом внутри.**

*Quran data: translations, tafsir, transliteration · Маълумоти Қуръон: тарҷумаҳо, тафсир, транскрипсия*

| | |
|---|---|
| **GitHub** | https://github.com/SakinaDevGroup/quran-data |
| **Hugging Face (зеркало)** | https://huggingface.co/datasets/SakinaDevGroup/quran-data |
| **Релизы** | [v1.1](https://github.com/SakinaDevGroup/quran-data/releases/tag/v1.1) (наборы для английского и русского) · [v1.0](https://github.com/SakinaDevGroup/quran-data/releases/tag/v1.0) (все остальные наборы) |
| **Используется в** | [SAKINA Quran Desktop](https://github.com/SakinaDevGroup/SakinaQuranDesktop) (Windows, macOS) |

## Содержание

- [Что внутри — по языкам](#что-внутри--по-языкам)
  - [Таджикский](#таджикский) · [Русский](#русский) · [Английский](#английский) · [Персидский](#персидский) · [Общие для всех языков](#общие-для-всех-языков-арабский)
- [Скачивание](#скачивание)
- [Форматы файлов](#форматы-файлов)
- [Как пользоваться данными](#как-пользоваться-данными)
- [В приложении SAKINA Quran](#в-приложении-sakina-quran)
- [Источники и лицензии](#источники-и-лицензии)
- [Версии](#версии)

## Что внутри — по языкам

### Таджикский

| Набор | Файл | Что внутри |
|---|---|---|
| Перевод — Абдулмухаммад Аяти | [`quran_tj_ayati.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_tj_ayati.zip) | Перевод смыслов на таджикский, 6 236 аятов |
| Перевод — Абуаломуддин (с пояснениями) | [`quran_tj_alomuddin.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_tj_alomuddin.zip) | Таджикский перевод с краткими пояснениями в скобках, 6 236 аятов |
| Перевод — Pioneers | [`quran_tj_pioneers.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_tj_pioneers.zip) | Перевод смыслов на таджикский, 6 236 аятов |
| Транскрипция (таджикская кириллица) | [`quran_transliteration.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_transliteration.zip) | Как читается каждый аят, таджикскими буквами, 6 236 аятов |
| Тафсир «Осонбаён» | [`quran_tafsir_osonbayon.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_tafsir_osonbayon.zip) | Таджикский тафсир: 5 635 записей; одна запись может толковать группу аятов |
| Сведения о сурах | [`quran_metadata.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_metadata.zip) | Для каждой из 114 сур: арабское и таджикское название, мекканская или мединская, вступление на таджикском; для каждого аята — его номер в Коране, страница и джуз |

### Русский

| Набор | Файл | Что внутри |
|---|---|---|
| Перевод — Эльмир Кулиев | [`quran_ru_kuliev.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_ru_kuliev.zip) | Перевод смыслов на русский, 6 236 аятов |
| Транслитерация (русская) | [`quran_transliteration_ru.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.1/quran_transliteration_ru.zip) | Как читается каждый аят, русскими буквами, 6 236 аятов |

### Английский

| Набор | Файл | Что внутри |
|---|---|---|
| Перевод — Saheeh International | [`quran_en_sahih.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.1/quran_en_sahih.zip) | Перевод смыслов на английский, 6 236 аятов (текст с Tanzil.net, без изменений) |
| Транслитерация (английская, латиница) | [`quran_transliteration_en.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.1/quran_transliteration_en.zip) | Как читается каждый аят, латиницей со знаками ḍ ẓ ṣ ṭ ḥ ʿ ʼ и долгими ā ī ū, 6 236 аятов |

### Персидский

| Набор | Файл | Что внутри |
|---|---|---|
| Персидский перевод | [`quran_fa_translation.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/quran_fa_translation.zip) | Перевод смыслов на персидский (фарси), 6 236 аятов |

### Общие для всех языков (арабский)

| Набор | Файл | Что внутри |
|---|---|---|
| KFGQPC V4 — глифы слов | [`qpc-v4.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/qpc-v4.zip) | 83 668 записей (каждое слово и каждый знак номера аята) с кодом глифа постраничных шрифтов KFGQPC V4 |
| KFGQPC V4 — разметка страниц | [`qpc-v4-tajweed-pages.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/qpc-v4-tajweed-pages.zip) | 15-строчный Мединский Мусхаф: 604 страницы, 9 046 строк (название суры, басмала или ряд слов) |
| Османский текст по словам | [`uthmani-wbw.zip`](https://github.com/SakinaDevGroup/quran-data/releases/download/v1.0/uthmani-wbw.zip) | Те же 83 668 записей арабским текстом Unicode, османским письмом |

Номера страниц и джузов в `quran_metadata.zip` тоже не зависят от языка.

**Другие наборы SAKINA** — в отдельных репозиториях: пословный перевод на [таджикский](https://github.com/SakinaDevGroup/quran-word-by-word-tajik), [русский](https://github.com/SakinaDevGroup/quran-word-by-word-russian) и [персидский](https://github.com/SakinaDevGroup/quran-word-by-word-farsi); [Сахих аль-Бухари на английском](https://github.com/SakinaDevGroup/sahih-al-bukhari-english-json); [азкары и дуа на русском и английском](https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration); шрифты Мусхафа [KFGQPC V4](https://github.com/SakinaDevGroup/KFGQPC_V4_tajweed) и [Мадани 1405](https://github.com/SakinaDevGroup/al_quran_madani).

## Скачивание

Каждый файл доступен по прямой ссылке:

```
https://github.com/SakinaDevGroup/quran-data/releases/download/<версия>/<файл>
```

Те же файлы на зеркале Hugging Face (если GitHub недоступен):

```
https://huggingface.co/datasets/SakinaDevGroup/quran-data/resolve/main/releases/<версия>/<файл>
```

<details>
<summary><b>Все файлы с размером и SHA-256</b></summary>

| Версия | Файл | Размер (байт) | SHA-256 |
|---|---|---:|---|
| v1.0 | `quran_tj_ayati.zip` | 334 106 | `066685b8e7a82ea9e17756eb7bfaff7a9fefa9dce4518a7565c417a7df5585c1` |
| v1.0 | `quran_tj_alomuddin.zip` | 370 977 | `c9e24658d993bcb272ede4d6ebc989e4125b2ac8c4dd8e58ea6a7c58dd1d00e3` |
| v1.0 | `quran_tj_pioneers.zip` | 424 862 | `fdb80cdae0d42eda4c7be0be3acb947cf5faacdbc62dbf2c535bb93dbfa729e4` |
| v1.0 | `quran_transliteration.zip` | 260 214 | `3d40d4dcfa38d03d14a29380c2fe71b88d3d04abb1ca10d0beeff51a860b1a08` |
| v1.0 | `quran_tafsir_osonbayon.zip` | 2 655 657 | `bb4b90c9f37e74519a8c9503f8197053958cd05715c42f103c4054cd74899756` |
| v1.0 | `quran_metadata.zip` | 147 529 | `844cfaa54d61b59fc24f5510a9acfd028f37d8ca6035cc826bf4d14ce9e86a25` |
| v1.0 | `quran_ru_kuliev.zip` | 344 964 | `7d7eeea881cab2f7f16901f7e8bad3b5e78a7cdc09b71f204e65e228a9c3a829` |
| v1.0 | `quran_fa_translation.zip` | 414 542 | `79bb1665e180f065feafec0ad977f130f6171bdf72bc2a5700be5f309b0c61e6` |
| v1.0 | `qpc-v4.zip` | 1 085 525 | `6623c96e34675bb353e4a5d6a7ab785ede9f3d16731036acbd5744cf4870de2b` |
| v1.0 | `qpc-v4-tajweed-pages.zip` | 84 064 | `ab8d85919972c9ff643e6c92c32ae2b2e80e7512df98c5d0b16f307bbe78ae15` |
| v1.0 | `uthmani-wbw.zip` | 1 385 383 | `6f654f904e6d35827a97ee17da14bf8f534e628aedd9211d8b4f609a181ab730` |
| v1.1 | `quran_en_sahih.zip` | 300 614 | `85482e058ca43d10ed035209e27f1c4ec2250f9a9032c02bc41570cb15402694` |
| v1.1 | `quran_transliteration_en.zip` | 249 394 | `f594f181d50c3eb4a50e630f79388b8ad6ac69252dd8c21379524b93c33bcf70` |
| v1.1 | `quran_transliteration_ru.zip` | 270 381 | `dca7ea93535233f06145babacb6c95cd97d0d759a85d9aa27eb5680fab77ad54` |

</details>

Чтобы проверить скачанный файл, сравните его SHA-256 с таблицей (GitHub тоже показывает его на странице релиза и в API как `digest` файла):

```bash
shasum -a 256 quran_tj_ayati.zip                       # macOS, Linux
Get-FileHash quran_tj_ayati.zip -Algorithm SHA256      # Windows PowerShell
```

## Форматы файлов

В каждом zip один JSON-файл с тем же именем (`quran_tj_ayati.zip` → `quran_tj_ayati.json`) в кодировке UTF-8. Некоторые файлы начинаются с метки порядка байтов (BOM): в Python читайте их как `utf-8-sig`, в JavaScript уберите `﻿`. Суры и аяты нумеруются с 1, как в Мусхафе.

### A. Перевод по номерам сур

`quran_ru_kuliev`, `quran_tj_alomuddin`, `quran_tj_pioneers`, `quran_fa_translation` — ключ — номер суры (строкой), значение — список её аятов:

```json
{
  "1": [
    { "verse": 1, "text": "Во имя Аллаха, Милостивого, Милосердного" },
    { "verse": 2, "text": "Хвала Аллаху, Господу миров" }
  ],
  "2": [ ... ]
}
```

### B. Суры с аятами

`quran_tj_ayati`, `quran_transliteration`, `quran_tafsir_osonbayon` и все файлы v1.1:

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

Файлы v1.1 вдобавок описывают себя в начале: `id`, `title`, `language`, `source`, `license`, `homepage` (и `translator` у Saheeh International).

В **тафсире** запись хранится под первым аятом, который она толкует, поэтому у некоторых аятов нет своей записи (Аль-Фатиха начинается с аята 2). Для аята без записи берите ближайшую предыдущую запись той же суры — она его и толкует.

### C. Сведения о сурах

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

`revelationType` — `Маккӣ` (мекканская) или `Мадинӣ` (мединская); `number` у аята — его номер во всём Коране (1–6236); `page` — страница 604-страничного Мединского Мусхафа.

### D. Слова

`uthmani-wbw` и `qpc-v4` — по записи на слово, ключ `сура:аят:слово`; последняя запись каждого аята — знак его номера. `id` идёт от 1 до 83 668 через весь Коран и одинаков в обоих файлах.

```json
{
  "1:1:1": { "id": 1, "surah": "1", "ayah": "1", "word": "1", "location": "1:1:1", "text": "بِسْمِ" },
  "1:1:5": { "id": 5, "surah": "1", "ayah": "1", "word": "5", "location": "1:1:5", "text": "١" }
}
```

В `qpc-v4` поле `text` — код глифа (например `ﱁ`), который рисуется только шрифтом KFGQPC V4 страницы этого слова — 604 шрифта, по одному на страницу ([KFGQPC_V4_tajweed](https://github.com/SakinaDevGroup/KFGQPC_V4_tajweed)). Обратите внимание: `surah`, `ayah` и `word` здесь — строки.

### E. Разметка страниц

`qpc-v4-tajweed-pages` — список из 9 046 строк 15-строчного Мусхафа в порядке чтения:

```json
[
  { "page_number": 1, "line_number": 1, "line_type": "surah_name", "is_centered": 1, "first_word_id": "", "last_word_id": "", "surah_number": 1 },
  { "page_number": 1, "line_number": 2, "line_type": "ayah", "is_centered": 1, "first_word_id": 1, "last_word_id": 5, "surah_number": "" }
]
```

`line_type` — `surah_name`, `basmallah` или `ayah`. Строка `ayah` показывает слова, у которых `id` (формат D) от `first_word_id` до `last_word_id`; `is_centered` равно 1 для строки по центру. Неприменимые поля — пустые строки.

## Как пользоваться данными

### Python

```python
import hashlib, io, json, urllib.request, zipfile

BASE = "https://github.com/SakinaDevGroup/quran-data/releases/download"

def load(version, file, sha256=None):
    """Скачать набор, проверить SHA-256 и вернуть JSON из архива."""
    data = urllib.request.urlopen(f"{BASE}/{version}/{file}").read()
    if sha256 and hashlib.sha256(data).hexdigest() != sha256:
        raise ValueError(f"{file}: checksum mismatch")
    with zipfile.ZipFile(io.BytesIO(data)) as z:
        return json.loads(z.read(file.replace(".zip", ".json")).decode("utf-8-sig"))

def ayahs(doc):
    """(сура, аят, текст) из файла формата A или B."""
    if "data" in doc:
        for s in doc["data"]["surahs"]:
            for a in s["ayahs"]:
                yield s["number"], a["number"], a["text"]
    else:
        for surah, items in doc.items():
            for a in items:
                yield int(surah), a["verse"], a["text"]

kuliev = {(s, a): t for s, a, t in ayahs(load("v1.0", "quran_ru_kuliev.zip"))}
print(kuliev[1, 1])           # Во имя Аллаха, Милостивого, Милосердного

tafsir = {(s, a): t for s, a, t in ayahs(load("v1.0", "quran_tafsir_osonbayon.zip"))}
def tafsir_for(surah, ayah):
    """Запись, толкующая аят: его собственная или ближайшая перед ним."""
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

const translit = await load('v1.1', 'quran_transliteration_ru.zip')
console.log(translit.data.surahs[0].ayahs[0].text)
// Бисмиллахи-р-Рахмани-р-Рахим.
```

### Рекомендации

- Указывайте имя переводчика и источник рядом с переводом или тафсиром (см. [Источники и лицензии](#источники-и-лицензии)).
- Сохраняйте арабский текст точно как есть: не «исправляйте» и не нормализуйте его.
- Проверяйте SHA-256 каждого скачанного файла, а если GitHub недоступен — берите файл с зеркала Hugging Face.

## В приложении SAKINA Quran

[SAKINA Quran Desktop](https://github.com/SakinaDevGroup/SakinaQuranDesktop) читает эти файлы без изменений:

- **Встроены в приложение** (работают без интернета с первого запуска): Аяти, Кулиев, таджикская транскрипция, тафсир «Осонбаён», сведения о сурах, слова и разметка страниц KFGQPC V4.
- **Скачиваются по мере надобности:** Абуаломуддин, Pioneers, персидский перевод; Saheeh International и английская транслитерация — для англоязычных читателей; русская транслитерация — для русскоязычных.
- Каждый файл проверяется по SHA-256 перед установкой. Когда здесь выходит новый релиз файла, приложение находит его при запуске и само обновляет скачанную копию.

## Источники и лицензии

| Набор | Источник | Условия |
|---|---|---|
| Аяти, Абуаломуддин, Pioneers, Кулиев, персидский перевод | Переводы смыслов их переводчиков | Права на каждый перевод остаются за его переводчиком или издателем. SAKINA DevGroup распространяет их для чтения и изучения; указывайте переводчика и этот репозиторий. |
| Тафсир «Осонбаён» | Таджикский тафсир | Права остаются за его авторами. Указывайте тафсир и этот репозиторий. |
| Saheeh International | [Tanzil.net](https://tanzil.net/trans/en.sahih) (`en.sahih`, 24 апреля 2011), без изменений | Условия Tanzil: бесплатно для некоммерческого использования с указанием источника; перевод © Saheeh International. |
| Таджикская транскрипция, сведения о сурах | SAKINA DevGroup | Открытые данные: можно использовать со ссылкой на этот репозиторий. |
| Английская и русская транслитерация | SAKINA DevGroup: сделаны из таджикской транскрипции, сверенной буква за буквой с османским арабским текстом [Tanzil](https://tanzil.net/download/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ru), SAKINA DevGroup |
| Слова и разметка страниц KFGQPC V4, османские слова | Получены из Мусхафа Комплекса короля Фахда по печати Священного Корана (KFGQPC) | Мусхаф, его письмо и шрифты принадлежат KFGQPC. Распространяется SAKINA DevGroup. |

Арабский текст Корана не изменён ни в одном файле.

## Версии

| Версия | Дата | Изменения |
|---|---|---|
| [v1.1](https://github.com/SakinaDevGroup/quran-data/releases/tag/v1.1) | 2026-12-08 | Добавлено для англо- и русскоязычных читателей: Saheeh International, английская и русская транслитерация |
| [v1.0](https://github.com/SakinaDevGroup/quran-data/releases/tag/v1.0) | 2026-08-03 | Первый выпуск: 11 наборов — таджикские, русский и персидский переводы, таджикская транскрипция, тафсир «Осонбаён», сведения о сурах, слова и разметка страниц KFGQPC V4, османские слова |

Исправленный набор публикуется новым релизом с тем же именем файла.

**Нашли ошибку?** [Откройте issue](https://github.com/SakinaDevGroup/quran-data/issues): файл, сура и аят, и как должно быть.

---

© SAKINA DevGroup · [GitHub](https://github.com/SakinaDevGroup) · [Hugging Face](https://huggingface.co/SakinaDevGroup)
