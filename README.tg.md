# Дуоҳо ва азкор бо тарҷума ва транскрипсия

<p align="center"><b>Arabic · English · Русский · Тоҷикӣ</b></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <b>Тоҷикӣ</b></p>

**Азкори субҳу шом, дуоҳо аз Қуръон ва Суннат, руқя, номҳои зебои Аллоҳ (ал-Асмо-ул-Ҳусно) ва дуои хатми Қуръон — бо матни арабӣ, транслитератсия (транскрипсия) ва тарҷумаи дақиқ ба забонҳои тоҷикӣ, русӣ ва англисӣ. JSON-и ройгон ва кушода: барои ҳар бахш ва ҳар забон файли алоҳида.**

| | |
|---|---|
| **GitHub** | https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration |
| **Hugging Face** | https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration |
| **Иҷозатнома** | CC BY 4.0 |

## Мундариҷа

- [Файлҳо](#файлҳо)
- [Сарлавҳаи умумии файл](#сарлавҳаи-умумии-файл)
- [Формати бахшҳо](#формати-бахшҳо)
- [manifest.json](#manifestjson)
- [Боргирӣ ва истифода](#боргирӣ-ва-истифода)
- [Дар бораи тарҷума](#дар-бораи-тарҷума)
- [Иҷозатнома](#иҷозатнома)

## Файлҳо

Ҳар бахш файли алоҳида аст ва дар ҳар се забон шакли якхела дорад:

| Бахш | Файлҳо | Шумора |
|---|---|---|
| [Азкор](#азкор) | [Англисӣ](data/english/azkar-english-translation-transliteration.json) · [Русӣ](data/russian/azkar-russian-translation-transliteration.json) · [Тоҷикӣ](data/tajik/azkar-tajik-translation-transliteration.json) | 134 бахш, 293 зикр |
| [Дуоҳо аз Қуръон](#дуоҳо-аз-қуръон) | [Англисӣ](data/english/dua-from-quran-english-translation-transliteration.json) · [Русӣ](data/russian/dua-from-quran-russian-translation-transliteration.json) · [Тоҷикӣ](data/tajik/dua-from-quran-tajik-translation-transliteration.json) | 48, бо сура ва оят |
| [Дуоҳо аз Суннат](#дуоҳо-аз-суннат) | [Англисӣ](data/english/dua-from-sunnah-english-translation-transliteration.json) · [Русӣ](data/russian/dua-from-sunnah-russian-translation-transliteration.json) · [Тоҷикӣ](data/tajik/dua-from-sunnah-tajik-translation-transliteration.json) | 55 |
| [Руқя](#руқя) | [Англисӣ](data/english/ruqyah-english-translation-transliteration.json) · [Русӣ](data/russian/ruqyah-russian-translation-transliteration.json) · [Тоҷикӣ](data/tajik/ruqyah-tajik-translation-transliteration.json) | 12 |
| [Номҳои Аллоҳ (ал-Асмо-ул-Ҳусно)](#номҳои-аллоҳ-ал-асмо-ул-ҳусно) | [Англисӣ](data/english/names-of-allah-asma-ul-husna-english-translation.json) · [Русӣ](data/russian/names-of-allah-asma-ul-husna-russian-translation.json) · [Тоҷикӣ](data/tajik/names-of-allah-asma-ul-husna-tajik-translation.json) | 82 мақола (номҳои наздик якҷо) |
| [Дуои хатми Қуръон](#дуои-хатми-қуръон) | [Англисӣ](data/english/khatm-quran-dua-english-translation-transliteration.json) · [Русӣ](data/russian/khatm-quran-dua-russian-translation-transliteration.json) · [Тоҷикӣ](data/tajik/khatm-quran-dua-tajik-translation-transliteration.json) | 2 вариант, 57 қисм |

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

## Сарлавҳаи умумии файл

Ҳамаи 18 файл бо як сарлавҳаи якхела оғоз мешаванд; сабтҳои бахш дар `items` ҳастанд.

```json
{
  "id": "sakina-dua-from-quran-tg",
  "name": "Дуоҳо аз Қуръон бо тарҷума ва транскрипсия — тоҷикӣ",
  "description": "Дуоҳои Қуръонӣ бо нишон додани сура ва оят: матни арабӣ, транслитератсия ва тарҷумаи тоҷикӣ.",
  "section": "duas_quran",
  "language": "tg",
  "version": "1.0.0",
  "translator": "SAKINA DevGroup",
  "translated_from": "ar",
  "license": "CC BY 4.0",
  "homepage": "https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration",
  "mirror": "https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration",
  "count": 48,
  "items": [ … ]
}
```

| Майдон | Навъ | Маъно |
|---|---|---|
| `id` | string | Идентификатори файл: `sakina-<бахш>-<забон>` |
| `name` | string | Номи файл бо забони худаш |
| `description` | string | Файл чиро дар бар мегирад |
| `section` | string | `azkar`, `duas_quran`, `duas_sunnah`, `ruqyah`, `names` ё `khatm` |
| `language` | string | `en`, `ru` ё `tg` |
| `version` | string | Версияи мундариҷаи файл |
| `translator` | string | Тарҷумон |
| `translated_from` | string | `ar` барои тоҷикӣ (тарҷума аз арабӣ); `tg` барои русӣ ва англисӣ (тарҷума аз тоҷикӣ, бо матни арабӣ санҷида шудааст) |
| `license` | string | `CC BY 4.0` |
| `homepage` | string | Ҳамин репозиторий |
| `mirror` | string | Нусхаи Hugging Face |
| `count` | number | Шумораи сабтҳо (зикрҳо, дуоҳо, номҳо ё қисмҳои хатм) |
| `items` | array | Сабтҳо — формати ҳар бахш дар поён |

## Формати бахшҳо

Ҳар бахш формати сабти худро дорад. Тартиб ва `id`-ҳо дар ҳар се забон якхелаанд, бинобар ин файлҳоро сабт ба сабт муқоиса кардан мумкин аст; матни `arabic` дар ҳамаи забонҳо як аст.

### Азкор

Азкор аз рӯи ҳолатҳо — субҳ, шом, пас аз намоз, пеш аз хоб, дар сафар, ҳангоми беморӣ ва ғайра. Ҳар сабт **бахш**-е бо зикрҳои худ аст.

Файл: `data/<забон>/azkar-<забон>-translation-transliteration.json`

| Майдон | Навъ | Маъно |
|---|---|---|
| `id` | number | Рақами бахш |
| `title` | string | Номи бахш |
| `items` | array | Зикрҳои бахш |
| `items[].arabic` | string | Матни арабӣ (барои шарҳ ё ҳадисе, ки дуои арабӣ надорад, холӣ аст) |
| `items[].transliteration` | string? | Транслитератсия (агар `arabic` холӣ бошад, нест) |
| `items[].translation` | string | Тарҷума, аксар вақт бо ҳадис дар бораи фазилати зикр |
| `items[].repeat` | number? | Чанд маротиба гуфта мешавад — танҳо агар зиёда аз як бошад |

Намуна (Тоҷикӣ):

```jsonc
{
  "id": 43,
  "title": "Дуои вақти дучор шудани ба васваса дар намоз ва қироат",
  "items": [
    {
      "arabic": "أَعُوذُ بِاللَّهِ مِنَ الشَّيْطَانِ الرَّجِيمِ (ثَلاثًا)",
      "transliteration": "Аъузу биллоҳи мина-ш-шайтони-р-раҷим.",
      "translation": "Паноҳ мебарам ба Худо аз шайтони рондашуда. \nВа се бор ба самти чапи худ туф кун.",
      "repeat": 3
    }
  ]
}
```

### Дуоҳо аз Қуръон

Дуоҳо аз Қуръон, ки барои ҳар яке сура ва оят нишон дода шудааст.

Файл: `data/<забон>/dua-from-quran-<забон>-translation-transliteration.json`

| Майдон | Навъ | Маъно |
|---|---|---|
| `id` | number | Рақами дуо |
| `arabic` | string | Матни арабӣ |
| `transliteration` | string | Транслитератсия |
| `translation` | string | Тарҷума |
| `source.surah` | number | Рақами сура (1–114) |
| `source.ayah` | string | Оят ё фосила, масалан `"193–194"` |
| `source.text` | string | Манбаъ бо матни хоно |

Намуна (Тоҷикӣ):

```jsonc
{
  "id": 31,
  "arabic": "رَبِّ زِدْنِي عِلْمًا",
  "transliteration": "Рабби зидни ъилмо",
  "translation": "Парвардигоро, бар донишам бияфзо",
  "source": {
    "surah": 20,
    "ayah": "114",
    "text": "Сураи Тоҳо: ояти 114"
  }
}
```

### Дуоҳо аз Суннат

Дуоҳои Паёмбар ﷺ аз Суннат.

Файл: `data/<забон>/dua-from-sunnah-<забон>-translation-transliteration.json`

| Майдон | Навъ | Маъно |
|---|---|---|
| `id` | number | Рақами дуо |
| `arabic` | string | Матни арабӣ |
| `transliteration` | string | Транслитератсия |
| `translation` | string | Тарҷума |

Намуна (Тоҷикӣ):

```jsonc
{
  "id": 54,
  "arabic": "اللَّهُمَّ اسْتَعْمِلْنِي بِطَاعَتِكَ.",
  "transliteration": "Аллоҳумма-стаъмилнӣ фи тоъатик.",
  "translation": "Эй Аллоҳ, маро дар тоатат истифода кун."
}
```

### Руқя

Руқя аз Қуръон ва Суннат: Фотиҳа, Оят-ул-Курсӣ, Ихлос, Фалақ, Нос ва дуоҳои ҳифз. Порчаҳои Қуръон `source` доранд.

Файл: `data/<забон>/ruqyah-<забон>-translation-transliteration.json`

| Майдон | Навъ | Маъно |
|---|---|---|
| `id` | number | Рақам |
| `arabic` | string | Матни арабӣ |
| `transliteration` | string | Транслитератсия |
| `translation` | string | Тарҷума |
| `source` | object? | Сура ва оят барои порчаҳои Қуръон (мисли дуоҳо аз Қуръон) |

Намуна (Тоҷикӣ):

```jsonc
{
  "id": 3,
  "arabic": "بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ ﴿قُلْ هُوَ اللَّهُ أَحَدٌ ۞ اللَّهُ الصَّمَدُ ۞ لَمْ يَلِدْ وَلَمْ يُولَدْ ۞ وَلَمْ يَكُن لَّهُ كُفُوًا أَحَدٌ ۞﴾ [الإخلاص: ١-٤]",
  "transliteration": "Бисмиллоҳи-р-Раҳмони-р-Раҳим. Қул ҳуваллоҳу аҳад Аллоҳу-с-Самад лам ялид ва лам юлад ва лам яку-л-лаҳу куфуван аҳад",
  "translation": "Ба номи Худованди бахшандаи меҳрубон. [Эй Паёмбар] Бигӯ: «Ӯ Аллоҳ таъоло яктост. Аллоҳ таъоло бениёз аст [ва ҳама ниёзманди Ӯ ҳастанд]. На [фарзанде] зода ва на зода шудааст. Ва ҳеҷ кас ҳаммонанд ва ҳамтои Ӯ набуда ва нест».",
  "source": {
    "surah": 112,
    "ayah": "1–4",
    "text": "Сураи Ихлос: 1-4"
  }
}
```

### Номҳои Аллоҳ (ал-Асмо-ул-Ҳусно)

Номҳои зебои Аллоҳ бо шарҳ. Номҳои ба ҳам наздик дар як мақола якҷо оварда шудаанд.

Файл: `data/<забон>/names-of-allah-asma-ul-husna-<забон>-translation.json`

| Майдон | Навъ | Маъно |
|---|---|---|
| `id` | number | Рақами мақола |
| `arabic` | string | Ном бо арабӣ |
| `name` | string | Талаффузи ном |
| `meaning` | string | Маъно ва шарҳ |

Намуна (Тоҷикӣ):

```jsonc
{
  "id": 78,
  "arabic": "الوِتْرُ",
  "name": "ал-Витр",
  "meaning": "Маъно: Ягонаи беназир, ки шарике надорад ва ҳамто надорад. Ин ном дар Қуръон зикр нашудааст, вале дар ҳадисҳои саҳеҳ (суннати Паёмбар ﷺ) омадааст."
}
```

### Дуои хатми Қуръон

Дуое, ки пас аз хатми Қуръон хонда мешавад, дар ду вариант. Ҳар сабт **вариант**-е иборат аз қисмҳо аст.

Файл: `data/<забон>/khatm-quran-dua-<забон>-translation-transliteration.json`

| Майдон | Навъ | Маъно |
|---|---|---|
| `id` | number | Рақами вариант |
| `title` | string | Номи вариант |
| `parts` | array | Қисмҳои дуо бо тартиб |
| `parts[].arabic` | string | Матни арабӣ |
| `parts[].transliteration` | string | Транслитератсия |
| `parts[].translation` | string | Тарҷума |

Намуна (Тоҷикӣ):

```jsonc
{
  "id": 1,
  "title": "Маъмулӣ",
  "parts": [
    {
      "arabic": "اللَّهُمَّ ارْحَمْنِي بالقُرْءَانِ وَاجْعَلهُ لِي إِمَاماً وَنُوراً وَهُدًى وَرَحْمَةً ۞",
      "transliteration": "Аллоҳумма-рҳамни бил-Қуръони ваҷъалҳу ли имоман ва нуран ва ҳудан ва раҳматан ۞",
      "translation": "Эй Худоё, маро ба василаи Қуръон раҳм кун ва онро барои ман пешво, нур, ҳидоят ва раҳмат бигардон. ۞"
    },
    // …
  ]
}
```

## manifest.json

[`manifest.json`](manifest.json) ҳамаи файлҳоро аз рӯи забон ва бахш бо андоза ва SHA-256 нишон медиҳад — барнома метавонад танҳо файлҳои тағйирёфтаро боргирӣ кунад ва ҳар яки онро санҷад.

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

## Боргирӣ ва истифода

Ҳар файл дар GitHub ва Hugging Face дар як роҳ ҷойгир аст. Аз ҳар кадомаш истифода баред; агар яке дастрас набошад, аз дигараш гиред:

```text
https://raw.githubusercontent.com/SakinaDevGroup/dua-azkar-translation-transliteration/main/data/tajik/azkar-tajik-translation-transliteration.json
https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration/resolve/main/data/tajik/azkar-tajik-translation-transliteration.json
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

duas = load("data/tajik/dua-from-quran-tajik-translation-transliteration.json")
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

const names = await load("data/tajik/names-of-allah-asma-ul-husna-tajik-translation.json");
console.log(names.items.slice(0, 3).map((n) => `${n.arabic} — ${n.name}`).join("\n"));
```

[Sakina Quran Desktop](https://github.com/SakinaDevGroup/SakinaQuranDesktop) ин файлҳоро ҳангоми оғози аввал — аз GitHub ё, агар GitHub дастрас набошад, аз Hugging Face — боргирӣ мекунад ва бо `manifest.json` месанҷад.

## Дар бораи тарҷума

Матни тоҷикӣ маҷмӯаи худи SAKINA аст, ки аз арабӣ тарҷума шудааст. Тарҷумаҳои русӣ ва англисӣ аз ҷониби **SAKINA DevGroup** аз тоҷикӣ анҷом дода шуда, бо матни арабӣ санҷида шудаанд. Истилоҳҳои исломӣ тибқи истифодаи маъмул оварда шудаанд: *Аллоҳ*, номҳои паёмбарон дар шакли қуръонӣ (Иброҳим, Мусо, Исо…), *оят* ва ﷺ пас аз номи Паёмбар. Калимаҳое, ки барои равшанӣ илова шудаанд, дар [қавсҳои квадратӣ] оварда шудаанд.

## Иҷозатнома

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): озодона истифода, паҳн ва тағйир додан мумкин аст, аз ҷумла бо мақсадҳои тиҷоратӣ, бо зикри муаллиф — **«Дуоҳо ва азкор бо тарҷума ва транскрипсия, SAKINA DevGroup»** ва истинод ба ҳамин репозиторий. Матни арабии Қуръон, ҳадисҳо ва дуоҳо мавриди ҳуқуқи муаллиф нест.

Хато ёфтед? [Ба мо хабар диҳед](https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration/issues).
