# Duas & Azkar with Translation and Transliteration (Arabic · English · Russian)

**Dua and dhikr with translation and transliteration: morning and evening azkar, duas from the Qur’an and the Sunnah, ruqyah, the Beautiful Names of Allah (Asma ul Husna) and the khatm dua — the original Arabic text, transliteration and a careful English or Russian translation, as free open JSON.**

*Дуа и азкары с переводом и транскрипцией: арабский текст, транслитерация и перевод на русский и английский.*

[Русская версия ниже](#русский) · Mirror: [Hugging Face](https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration)

| File | Language | Contents |
|---|---|---|
| [`data/dua-azkar-russian-translation-transliteration.json`](data/dua-azkar-russian-translation-transliteration.json) | Russian | Arabic · transliteration · Russian translation |
| [`data/dua-azkar-english-translation-transliteration.json`](data/dua-azkar-english-translation-transliteration.json) | English | Arabic · transliteration · English translation |
| [`manifest.json`](manifest.json) | — | version, size and SHA-256 of every file |

Each file is complete on its own and contains:

| Section | Count |
|---|---|
| Azkar (morning, evening, prayer, sleep, travel, illness and more) | 134 categories, 293 azkar |
| Duas from the Qur’an (with surah and ayah) | 48 |
| Duas from the Sunnah | 55 |
| Ruqyah | 12 |
| The Names of Allah, with their meaning | 82 entries (related names are grouped together) |
| Dua for completing the Qur’an (khatm) | 2 versions, 57 parts |

The translations were made by **SAKINA DevGroup** from SAKINA’s Tajik collection, checked against the Arabic. Islamic terms follow established usage: *Allah* (not “God”), the prophets by their Qur’anic names (Ibrahim, Musa, Isa…), *ayah*, and ﷺ after the name of the Prophet. Words added for clarity are in [square brackets].

## Format

```jsonc
{
  "id": "sakina-dua-azkar-en",
  "name": "Duas and Azkar with Translation and Transliteration — Arabic, English, transliteration (SAKINA)",
  "language": "en",
  "version": "1.0.0",
  "translator": "SAKINA DevGroup",
  "translated_from": "tg",
  "license": "CC BY 4.0",
  "counts": { "azkar_categories": 134, "azkar": 293, "duas_quran": 48, "duas_sunnah": 55, "ruqya": 12, "names": 82, "khatm_parts": 57 },

  "azkar": [
    { "id": 1, "title": "Morning adhkar",
      "items": [ { "arabic": "…", "transliteration": "…", "translation": "…", "repeat": 3 } ] }
  ],
  "duas": {
    "quran":  [ { "id": 1, "arabic": "…", "transliteration": "…", "translation": "…",
                  "source": { "surah": 2, "ayah": "67", "text": "Surah Al-Baqarah 2:67" } } ],
    "sunnah": [ … ],
    "ruqya":  [ … ]
  },
  "names": [ { "id": 1, "arabic": "اَللهُ جَلَّ جَلَالُه", "name": "Allah", "meaning": "…" } ],
  "khatm": [ { "id": 1, "title": "Standard", "parts": [ { "arabic": "…", "transliteration": "…", "translation": "…" } ] } ]
}
```

- `repeat` — how many times the zikr is said (only when more than once).
- `source` — for duas from the Qur’an and ruqyah: surah number, ayah (or range, e.g. `"193–194"`) and a readable reference.
- Order and `id`s are the same in both languages, so the files can be joined item by item.

## Download

| | GitHub | Hugging Face |
|---|---|---|
| Russian | `https://raw.githubusercontent.com/SakinaDevGroup/dua-azkar-translation-transliteration/main/data/dua-azkar-russian-translation-transliteration.json` | `https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration/resolve/main/data/dua-azkar-russian-translation-transliteration.json` |
| English | `https://raw.githubusercontent.com/SakinaDevGroup/dua-azkar-translation-transliteration/main/data/dua-azkar-english-translation-transliteration.json` | `https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration/resolve/main/data/dua-azkar-english-translation-transliteration.json` |

```python
import json, urllib.request
url = "https://raw.githubusercontent.com/SakinaDevGroup/dua-azkar-translation-transliteration/main/data/dua-azkar-english-translation-transliteration.json"
data = json.load(urllib.request.urlopen(url))
print(data["names"][0]["arabic"], "—", data["names"][0]["name"])
```

Check a download against `sha256` in [`manifest.json`](manifest.json). [Sakina Quran Desktop](https://github.com/SakinaDevGroup/SakinaQuranDesktop) downloads these files on first launch, from GitHub or, if GitHub is unreachable, from Hugging Face.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): free to use, share and adapt, including commercially, with attribution — **“Duas & Azkar with Translation and Transliteration, SAKINA DevGroup”** and a link to this repository. The Arabic text of the Qur’an, the hadith and the duas is not subject to copyright.

If you find a mistake, please [open an issue](https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration/issues).

---

<a id="русский"></a>

# Дуа и азкары с переводом и транскрипцией (арабский · русский · английский)

**Дуа и зикры с переводом и транскрипцией: утренние и вечерние азкары, дуа из Корана и Сунны, рукья, прекрасные имена Аллаха (аль-Асма уль-Хусна) и дуа по завершении Корана — арабский текст, транслитерация (транскрипция) и перевод на русский и английский язык, в открытом формате JSON.**

| Файл | Язык | Содержание |
|---|---|---|
| [`data/dua-azkar-russian-translation-transliteration.json`](data/dua-azkar-russian-translation-transliteration.json) | русский | арабский текст · транслитерация · русский перевод |
| [`data/dua-azkar-english-translation-transliteration.json`](data/dua-azkar-english-translation-transliteration.json) | английский | арабский текст · транслитерация · английский перевод |
| [`manifest.json`](manifest.json) | — | версия, размер и SHA-256 каждого файла |

В каждом файле: 134 раздела азкаров (293 зикра), 48 дуа из Корана (с указанием суры и аята), 55 дуа из Сунны, 12 текстов рукьи, имена Аллаха с толкованием (82 статьи; близкие по смыслу имена объединены) и два варианта дуа по завершении Корана (57 частей).

Перевод выполнен **SAKINA DevGroup** с таджикского собрания SAKINA и сверен с арабским текстом. Термины переданы так, как принято у мусульман: *Аллах* (а не «Бог»), имена пророков — в коранической форме (Ибрахим, Муса, Иса…), *аят*, ﷺ после имени Пророка. Слова, добавленные для ясности, даны в [квадратных скобках].

Структура файлов описана выше (раздел **Format**); порядок и `id` в обоих языках совпадают.

**Лицензия:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ru) — можно свободно использовать, распространять и изменять, в том числе в коммерческих целях, с указанием авторства: «Дуа и азкары с переводом и транскрипцией, SAKINA DevGroup» и ссылкой на этот репозиторий.

Нашли ошибку? [Сообщите нам](https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration/issues).
