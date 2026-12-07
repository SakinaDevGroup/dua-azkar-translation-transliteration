# Duas & Azkar with Translation and Transliteration (Arabic · English · Russian)

**Dua and dhikr with translation and transliteration: morning and evening azkar, duas from the Qur’an and the Sunnah, ruqyah, the Beautiful Names of Allah (Asma ul Husna) and the khatm dua. Each comes with the original Arabic text, transliteration and a careful English or Russian translation, as free open JSON.**

*Дуа и азкары с переводом и транскрипцией: арабский текст, транслитерация и перевод на русский и английский. [Описание на русском ниже](#русский).*

Mirror: [Hugging Face](https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration)

## Files

Every section is a separate file, in the same form in both languages:

| Section | English | Russian | Count |
|---|---|---|---|
| Azkar (adhkar) | [azkar-english-translation-transliteration.json](data/english/azkar-english-translation-transliteration.json) | [azkar-russian-translation-transliteration.json](data/russian/azkar-russian-translation-transliteration.json) | 134 categories, 293 azkar |
| Duas from the Qur’an | [dua-from-quran-english-translation-transliteration.json](data/english/dua-from-quran-english-translation-transliteration.json) | [dua-from-quran-russian-translation-transliteration.json](data/russian/dua-from-quran-russian-translation-transliteration.json) | 48 |
| Duas from the Sunnah | [dua-from-sunnah-english-translation-transliteration.json](data/english/dua-from-sunnah-english-translation-transliteration.json) | [dua-from-sunnah-russian-translation-transliteration.json](data/russian/dua-from-sunnah-russian-translation-transliteration.json) | 55 |
| Ruqyah | [ruqyah-english-translation-transliteration.json](data/english/ruqyah-english-translation-transliteration.json) | [ruqyah-russian-translation-transliteration.json](data/russian/ruqyah-russian-translation-transliteration.json) | 12 |
| Names of Allah (Asma ul Husna) | [names-of-allah-asma-ul-husna-english-translation.json](data/english/names-of-allah-asma-ul-husna-english-translation.json) | [names-of-allah-asma-ul-husna-russian-translation.json](data/russian/names-of-allah-asma-ul-husna-russian-translation.json) | 82 entries (related names grouped) |
| Khatm al-Qur’an dua | [khatm-quran-dua-english-translation-transliteration.json](data/english/khatm-quran-dua-english-translation-transliteration.json) | [khatm-quran-dua-russian-translation-transliteration.json](data/russian/khatm-quran-dua-russian-translation-transliteration.json) | 2 versions, 57 parts |

[`manifest.json`](manifest.json) lists every file with its size and SHA-256.

The translations were made by **SAKINA DevGroup** from SAKINA’s Tajik collection and checked against the Arabic. Islamic terms follow established usage: *Allah* (not “God”), the prophets by their Qur’anic names (Ibrahim, Musa, Isa…), *ayah*, and ﷺ after the name of the Prophet. Words added for clarity are in [square brackets].

## Format

Each file has the same header and an `items` list:

```jsonc
{
  "id": "sakina-dua-from-quran-en",
  "name": "Duas from the Quran with Translation and Transliteration — English",
  "description": "…",
  "section": "duas_quran",
  "language": "en",
  "version": "1.0.0",
  "translator": "SAKINA DevGroup",
  "translated_from": "tg",
  "license": "CC BY 4.0",
  "count": 48,
  "items": [
    { "id": 1, "arabic": "…", "transliteration": "…", "translation": "…",
      "source": { "surah": 2, "ayah": "67", "text": "Surah Al-Baqarah 2:67" } }
  ]
}
```

| Section | Item |
|---|---|
| azkar | `{ id, title, items: [{ arabic, transliteration, translation, repeat? }] }`: a category and its azkar |
| duas_quran, ruqyah | `{ id, arabic, transliteration, translation, source? }`, where `source` gives surah, ayah (or a range like `"193–194"`) and a readable reference |
| duas_sunnah | `{ id, arabic, transliteration, translation }` |
| names | `{ id, arabic, name, meaning }` |
| khatm | `{ id, title, parts: [{ arabic, transliteration, translation }] }` |

`repeat` is how many times a zikr is said (given only when more than once). Order and `id`s are the same in both languages, so the files can be matched item by item.

## Download

```text
https://raw.githubusercontent.com/SakinaDevGroup/dua-azkar-translation-transliteration/main/data/english/azkar-english-translation-transliteration.json
https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration/resolve/main/data/english/azkar-english-translation-transliteration.json
```

```python
import json, urllib.request
base = "https://raw.githubusercontent.com/SakinaDevGroup/dua-azkar-translation-transliteration/main/"
names = json.load(urllib.request.urlopen(base + "data/english/names-of-allah-asma-ul-husna-english-translation.json"))
for n in names["items"][:3]:
    print(n["arabic"], "—", n["name"])
```

[Sakina Quran Desktop](https://github.com/SakinaDevGroup/SakinaQuranDesktop) downloads these files on first launch, from GitHub or, if GitHub is unreachable, from Hugging Face, and checks them against `manifest.json`.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): free to use, share and adapt, including commercially, with attribution: **“Duas & Azkar with Translation and Transliteration, SAKINA DevGroup”** and a link to this repository. The Arabic text of the Qur’an, the hadith and the duas is not subject to copyright.

Found a mistake? Please [open an issue](https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration/issues).

---

<a id="русский"></a>

# Дуа и азкары с переводом и транскрипцией (арабский · русский · английский)

**Дуа и зикры с переводом и транскрипцией: утренние и вечерние азкары, дуа из Корана и Сунны, рукья, прекрасные имена Аллаха (аль-Асма уль-Хусна) и дуа по завершении Корана. Всё это дано с арабским текстом, транслитерацией (транскрипцией) и переводом на русский и английский язык, в открытом формате JSON.**

Каждый раздел — отдельный файл в папке [`data/russian`](data/russian) (русский) и [`data/english`](data/english) (английский):

| Раздел | Файл (русский) | Количество |
|---|---|---|
| Азкары | [azkar-russian-translation-transliteration.json](data/russian/azkar-russian-translation-transliteration.json) | 134 раздела, 293 зикра |
| Дуа из Корана | [dua-from-quran-russian-translation-transliteration.json](data/russian/dua-from-quran-russian-translation-transliteration.json) | 48, с указанием суры и аята |
| Дуа из Сунны | [dua-from-sunnah-russian-translation-transliteration.json](data/russian/dua-from-sunnah-russian-translation-transliteration.json) | 55 |
| Рукья | [ruqyah-russian-translation-transliteration.json](data/russian/ruqyah-russian-translation-transliteration.json) | 12 |
| Имена Аллаха с толкованием | [names-of-allah-asma-ul-husna-russian-translation.json](data/russian/names-of-allah-asma-ul-husna-russian-translation.json) | 82 статьи (близкие имена объединены) |
| Дуа по завершении Корана (хатм) | [khatm-quran-dua-russian-translation-transliteration.json](data/russian/khatm-quran-dua-russian-translation-transliteration.json) | 2 варианта, 57 частей |

Перевод выполнен **SAKINA DevGroup** с таджикского собрания SAKINA и сверен с арабским текстом. Термины переданы так, как принято у мусульман: *Аллах* (а не «Бог»), имена пророков — в коранической форме (Ибрахим, Муса, Иса…), *аят*, ﷺ после имени Пророка. Слова, добавленные для ясности, даны в [квадратных скобках]. Структура файлов описана выше (раздел **Format**).

**Лицензия:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ru): можно свободно использовать, распространять и изменять, в том числе в коммерческих целях, с указанием авторства («Дуа и азкары с переводом и транскрипцией, SAKINA DevGroup») и ссылкой на этот репозиторий.

Нашли ошибку? [Сообщите нам](https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration/issues).
