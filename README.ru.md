# Дуа и азкары с переводом и транскрипцией

<p align="center"><b>Arabic · English · Русский · Тоҷикӣ</b></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <b>Русский</b> &nbsp;·&nbsp; <a href="README.tg.md">Тоҷикӣ</a></p>

**Утренние и вечерние азкары, дуа из Корана и Сунны, рукья, прекрасные имена Аллаха (аль-Асма уль-Хусна) и дуа по завершении Корана (хатм) — с арабским текстом, транслитерацией (транскрипцией) и выверенным переводом на русский, английский и таджикский языки. Свободный открытый JSON: отдельный файл для каждого раздела и языка.**

| | |
|---|---|
| **GitHub** | https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration |
| **Hugging Face** | https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration |
| **Лицензия** | CC BY 4.0 |

## Содержание

- [Файлы](#файлы)
- [Общий заголовок файла](#общий-заголовок-файла)
- [Формат разделов](#формат-разделов)
- [manifest.json](#manifestjson)
- [Скачивание и использование](#скачивание-и-использование)
- [О переводе](#о-переводе)
- [Лицензия](#лицензия)

## Файлы

Каждый раздел — отдельный файл, одинаковый по форме во всех трёх языках:

| Раздел | Файлы | Количество |
|---|---|---|
| [Азкары](#азкары) | [Английский](data/english/azkar-english-translation-transliteration.json) · [Русский](data/russian/azkar-russian-translation-transliteration.json) · [Таджикский](data/tajik/azkar-tajik-translation-transliteration.json) | 134 разделов, 293 зикра |
| [Дуа из Корана](#дуа-из-корана) | [Английский](data/english/dua-from-quran-english-translation-transliteration.json) · [Русский](data/russian/dua-from-quran-russian-translation-transliteration.json) · [Таджикский](data/tajik/dua-from-quran-tajik-translation-transliteration.json) | 48, с сурой и аятом |
| [Дуа из Сунны](#дуа-из-сунны) | [Английский](data/english/dua-from-sunnah-english-translation-transliteration.json) · [Русский](data/russian/dua-from-sunnah-russian-translation-transliteration.json) · [Таджикский](data/tajik/dua-from-sunnah-tajik-translation-transliteration.json) | 55 |
| [Рукья](#рукья) | [Английский](data/english/ruqyah-english-translation-transliteration.json) · [Русский](data/russian/ruqyah-russian-translation-transliteration.json) · [Таджикский](data/tajik/ruqyah-tajik-translation-transliteration.json) | 12 |
| [Имена Аллаха (аль-Асма уль-Хусна)](#имена-аллаха-аль-асма-уль-хусна) | [Английский](data/english/names-of-allah-asma-ul-husna-english-translation.json) · [Русский](data/russian/names-of-allah-asma-ul-husna-russian-translation.json) · [Таджикский](data/tajik/names-of-allah-asma-ul-husna-tajik-translation.json) | 82 статьи (близкие имена объединены) |
| [Дуа по завершении Корана (хатм)](#дуа-по-завершении-корана-хатм) | [Английский](data/english/khatm-quran-dua-english-translation-transliteration.json) · [Русский](data/russian/khatm-quran-dua-russian-translation-transliteration.json) · [Таджикский](data/tajik/khatm-quran-dua-tajik-translation-transliteration.json) | 2 варианта, 57 частей |

```text
data/
├── english/
│   ├── azkar-english-translation-transliteration.json
│   ├── dua-from-quran-english-translation-transliteration.json
│   ├── dua-from-sunnah-english-translation-transliteration.json
│   ├── ruqyah-english-translation-transliteration.json
│   ├── names-of-allah-asma-ul-husna-english-translation.json
│   └── khatm-quran-dua-english-translation-transliteration.json
├── russian/
│   ├── azkar-russian-translation-transliteration.json
│   ├── dua-from-quran-russian-translation-transliteration.json
│   ├── dua-from-sunnah-russian-translation-transliteration.json
│   ├── ruqyah-russian-translation-transliteration.json
│   ├── names-of-allah-asma-ul-husna-russian-translation.json
│   └── khatm-quran-dua-russian-translation-transliteration.json
└── tajik/
    ├── azkar-tajik-translation-transliteration.json
    ├── dua-from-quran-tajik-translation-transliteration.json
    ├── dua-from-sunnah-tajik-translation-transliteration.json
    ├── ruqyah-tajik-translation-transliteration.json
    ├── names-of-allah-asma-ul-husna-tajik-translation.json
    └── khatm-quran-dua-tajik-translation-transliteration.json
manifest.json
```

## Общий заголовок файла

Все 18 файлов начинаются с одинакового заголовка; записи раздела — в `items`.

```json
{
  "id": "sakina-dua-from-quran-ru",
  "name": "Дуа из Корана с переводом и транскрипцией — русский перевод",
  "description": "Мольбы из Корана с указанием суры и аята: арабский текст, транслитерация и русский перевод.",
  "section": "duas_quran",
  "language": "ru",
  "version": "1.0.0",
  "translator": "SAKINA DevGroup",
  "translated_from": "tg",
  "license": "CC BY 4.0",
  "homepage": "https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration",
  "mirror": "https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration",
  "count": 48,
  "items": [ … ]
}
```

| Поле | Тип | Значение |
|---|---|---|
| `id` | string | Идентификатор файла: `sakina-<раздел>-<язык>` |
| `name` | string | Название файла на его языке |
| `description` | string | Что содержит файл |
| `section` | string | `azkar`, `duas_quran`, `duas_sunnah`, `ruqyah`, `names` или `khatm` |
| `language` | string | `en`, `ru` или `tg` |
| `version` | string | Версия содержимого файла |
| `translator` | string | Кто перевёл |
| `translated_from` | string | `ar` у таджикского (перевод с арабского); `tg` у русского и английского (перевод с таджикского, сверенный с арабским) |
| `license` | string | `CC BY 4.0` |
| `homepage` | string | Этот репозиторий |
| `mirror` | string | Зеркало на Hugging Face |
| `count` | number | Число записей (зикров, дуа, имён или частей хатма) |
| `items` | array | Записи — формат каждого раздела ниже |

## Формат разделов

У каждого раздела свой формат записи. Порядок и `id` во всех трёх языках одинаковы, поэтому файлы можно сопоставлять запись за записью; текст `arabic` во всех языках один и тот же.

### Азкары

Азкары по случаям — утром, вечером, после намаза, перед сном, в пути, при болезни и т. д. Каждая запись — **раздел** со своими зикрами.

Файл: `data/<язык>/azkar-<язык>-translation-transliteration.json`

| Поле | Тип | Значение |
|---|---|---|
| `id` | number | Номер раздела |
| `title` | string | Название раздела |
| `items` | array | Зикры раздела |
| `items[].arabic` | string | Арабский текст (пустой у пояснения или хадиса без арабского дуа) |
| `items[].transliteration` | string? | Транслитерация (нет, если `arabic` пустой) |
| `items[].translation` | string | Перевод, часто с хадисом о достоинстве зикра |
| `items[].repeat` | number? | Сколько раз произносится — только если больше одного |

Пример (Русский):

```jsonc
{
  "id": 43,
  "title": "Дуа при наущениях шайтана в намазе и при чтении Корана",
  "items": [
    {
      "arabic": "أَعُوذُ بِاللَّهِ مِنَ الشَّيْطَانِ الرَّجِيمِ (ثَلاثًا)",
      "transliteration": "Аʼузу биллахи мина-ш-шайтани-р-раджим.",
      "translation": "Прибегаю к Аллаху от шайтана, побиваемого камнями.\nИ трижды сплюнь (сухим плевком) влево.",
      "repeat": 3
    }
  ]
}
```

### Дуа из Корана

Мольбы из Корана, у каждой указаны сура и аят.

Файл: `data/<язык>/dua-from-quran-<язык>-translation-transliteration.json`

| Поле | Тип | Значение |
|---|---|---|
| `id` | number | Номер дуа |
| `arabic` | string | Арабский текст |
| `transliteration` | string | Транслитерация |
| `translation` | string | Перевод |
| `source.surah` | number | Номер суры (1–114) |
| `source.ayah` | string | Аят или диапазон, например `"193–194"` |
| `source.text` | string | Ссылка в читаемом виде |

Пример (Русский):

```jsonc
{
  "id": 31,
  "arabic": "رَبِّ زِدْنِي عِلْمًا",
  "transliteration": "Рабби зидни ʼилма",
  "translation": "Господь мой, приумножь моё знание.",
  "source": {
    "surah": 20,
    "ayah": "114",
    "text": "Сура «Та Ха» (20), аят 114"
  }
}
```

### Дуа из Сунны

Мольбы Пророка ﷺ из Сунны.

Файл: `data/<язык>/dua-from-sunnah-<язык>-translation-transliteration.json`

| Поле | Тип | Значение |
|---|---|---|
| `id` | number | Номер дуа |
| `arabic` | string | Арабский текст |
| `transliteration` | string | Транслитерация |
| `translation` | string | Перевод |

Пример (Русский):

```jsonc
{
  "id": 54,
  "arabic": "اللَّهُمَّ اسْتَعْمِلْنِي بِطَاعَتِكَ.",
  "transliteration": "Аллахумма-стаʼмилни фи таʼатик.",
  "translation": "О Аллах, сделай меня совершающим дела покорности Тебе."
}
```

### Рукья

Рукья из Корана и Сунны: аль-Фатиха, аят аль-Курси, аль-Ихлас, аль-Фалак, ан-Нас и дуа о защите. У отрывков из Корана есть `source`.

Файл: `data/<язык>/ruqyah-<язык>-translation-transliteration.json`

| Поле | Тип | Значение |
|---|---|---|
| `id` | number | Номер |
| `arabic` | string | Арабский текст |
| `transliteration` | string | Транслитерация |
| `translation` | string | Перевод |
| `source` | object? | Сура и аят для отрывков из Корана (как в дуа из Корана) |

Пример (Русский):

```jsonc
{
  "id": 3,
  "arabic": "بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ ﴿قُلْ هُوَ اللَّهُ أَحَدٌ ۞ اللَّهُ الصَّمَدُ ۞ لَمْ يَلِدْ وَلَمْ يُولَدْ ۞ وَلَمْ يَكُن لَّهُ كُفُوًا أَحَدٌ ۞﴾ [الإخلاص: ١-٤]",
  "transliteration": "Бисмиллахи-р-Рахмани-р-Рахим. Кул хуваллаху ахад Аллаху-с-Самад лам ялид ва лам юлад ва лам яку-л-лаху куфуван ахад",
  "translation": "Во имя Аллаха, Милостивого, Милосердного. Скажи: «Он — Аллах Единый, Аллах Самодостаточный [в Котором нуждаются все]. Он не родил и не был рождён, и нет никого, равного Ему».",
  "source": {
    "surah": 112,
    "ayah": "1–4",
    "text": "Сура «Аль-Ихлас» (112), аяты 1–4"
  }
}
```

### Имена Аллаха (аль-Асма уль-Хусна)

Прекрасные имена Аллаха с толкованием. Близкие по смыслу имена даны вместе, в одной статье.

Файл: `data/<язык>/names-of-allah-asma-ul-husna-<язык>-translation.json`

| Поле | Тип | Значение |
|---|---|---|
| `id` | number | Номер статьи |
| `arabic` | string | Имя по-арабски |
| `name` | string | Произношение имени |
| `meaning` | string | Значение и толкование |

Пример (Русский):

```jsonc
{
  "id": 78,
  "arabic": "الوِتْرُ",
  "name": "аль-Витр",
  "meaning": "Значение: Единственный, Бесподобный, у Которого нет ни сотоварища, ни подобного. Этого имени нет в Коране, но оно приводится в достоверных хадисах Пророка ﷺ."
}
```

### Дуа по завершении Корана (хатм)

Дуа, которое читают по завершении Корана, в двух вариантах. Каждая запись — **вариант**, состоящий из частей.

Файл: `data/<язык>/khatm-quran-dua-<язык>-translation-transliteration.json`

| Поле | Тип | Значение |
|---|---|---|
| `id` | number | Номер варианта |
| `title` | string | Название варианта |
| `parts` | array | Части дуа по порядку |
| `parts[].arabic` | string | Арабский текст |
| `parts[].transliteration` | string | Транслитерация |
| `parts[].translation` | string | Перевод |

Пример (Русский):

```jsonc
{
  "id": 1,
  "title": "Обычный",
  "parts": [
    {
      "arabic": "اللَّهُمَّ ارْحَمْنِي بالقُرْءَانِ وَاجْعَلهُ لِي إِمَاماً وَنُوراً وَهُدًى وَرَحْمَةً ۞",
      "transliteration": "Аллахумма-рхамни бил-Курʼани ваджʼалху ли имаман ва нуран ва худан ва рахматан ۞",
      "translation": "О Аллах, помилуй меня ради Корана и сделай его для меня предводителем, светом, руководством и милостью. ۞"
    },
    // …
  ]
}
```

## manifest.json

[`manifest.json`](manifest.json) перечисляет все файлы по языкам и разделам с размером и SHA-256 — приложение может скачивать только изменённые файлы и проверять каждый.

```jsonc
{
  "id": "dua-azkar-translation-transliteration",
  "version": "1.1.0",
  "format": 1,
  "files": {
    "en": {
      "azkar": {
        "path": "data/english/azkar-english-translation-transliteration.json",
        "size": 240181,
        "sha256": "b2f51d8ab0142c23840fbdd7b685ef2e89522829e2bc75fa15bc90a8c8c91831"
      },
      …
    },
    "ru": {
      …
    },
    "tg": {
      …
    }
  }
}
```

## Скачивание и использование

Каждый файл лежит на GitHub и на Hugging Face по одному и тому же пути. Используйте любой; если один недоступен — берите другой:

```text
https://raw.githubusercontent.com/SakinaDevGroup/dua-azkar-translation-transliteration/main/data/russian/azkar-russian-translation-transliteration.json
https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration/resolve/main/data/russian/azkar-russian-translation-transliteration.json
```

**Python**

```python
import json, urllib.request

MIRRORS = [
    "https://raw.githubusercontent.com/SakinaDevGroup/dua-azkar-translation-transliteration/main/",
    "https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration/resolve/main/",
]

def load(path):
    for base in MIRRORS:  # GitHub first, Hugging Face if GitHub is unreachable
        try:
            return json.load(urllib.request.urlopen(base + path, timeout=20))
        except Exception:
            continue
    raise RuntimeError("both mirrors are unreachable")

duas = load("data/russian/dua-from-quran-russian-translation-transliteration.json")
for d in duas["items"][:3]:
    print(d["arabic"], "—", d["translation"], "(" + d["source"]["text"] + ")")
```

**JavaScript**

```js
const MIRRORS = [
  "https://raw.githubusercontent.com/SakinaDevGroup/dua-azkar-translation-transliteration/main/",
  "https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration/resolve/main/",
];

async function load(path) {
  for (const base of MIRRORS) {
    try {
      const res = await fetch(base + path);
      if (res.ok) return await res.json();
    } catch {}
  }
  throw new Error("both mirrors are unreachable");
}

const names = await load("data/russian/names-of-allah-asma-ul-husna-russian-translation.json");
console.log(names.items.slice(0, 3).map((n) => `${n.arabic} — ${n.name}`).join("\n"));
```

[Sakina Quran Desktop](https://github.com/SakinaDevGroup/SakinaQuranDesktop) скачивает эти файлы при первом запуске — с GitHub или, если GitHub недоступен, с Hugging Face — и проверяет их по `manifest.json`.

## О переводе

Таджикский текст — собственное собрание SAKINA, переведённое с арабского. Русский и английский переводы выполнены **SAKINA DevGroup** с таджикского и сверены с арабским текстом. Термины переданы так, как принято у мусульман: *Аллах* (а не «Бог»), имена пророков — в коранической форме (Ибрахим, Муса, Иса…), *аят*, ﷺ после имени Пророка. Слова, добавленные для ясности, даны в [квадратных скобках].

## Лицензия

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ru): можно свободно использовать, распространять и изменять, в том числе в коммерческих целях, с указанием авторства — **«Дуа и азкары с переводом и транскрипцией, SAKINA DevGroup»** и ссылкой на этот репозиторий. Арабский текст Корана, хадисов и дуа не является объектом авторского права.

Нашли ошибку? [Сообщите нам](https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration/issues).
