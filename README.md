# Duas & Azkar with Translation and Transliteration

<p align="center"><b>Arabic · English · Русский · Тоҷикӣ</b></p>

<p align="center"><b>English</b> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="README.tg.md">Тоҷикӣ</a></p>

**Morning and evening azkar, duas from the Qur’an and the Sunnah, ruqyah, the Beautiful Names of Allah (Asma ul Husna) and the dua for completing the Qur’an (khatm) — each with the original Arabic text, transliteration and a careful translation into English, Russian and Tajik. Free, open JSON, one file per section and language.**

| | |
|---|---|
| **GitHub** | https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration |
| **Hugging Face** | https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration |
| **License** | CC BY 4.0 |

## Contents

- [Files](#files)
- [Common file header](#common-file-header)
- [Section formats](#section-formats)
- [manifest.json](#manifestjson)
- [Download and use](#download-and-use)
- [About the translations](#about-the-translations)
- [License](#license)

## Files

Every section is a separate file, in the same form in all three languages:

| Section | Files | Count |
|---|---|---|
| [Azkar (adhkar)](#azkar-adhkar) | [English](data/english/azkar-english-translation-transliteration.json) · [Russian](data/russian/azkar-russian-translation-transliteration.json) · [Tajik](data/tajik/azkar-tajik-translation-transliteration.json) | 134 categories, 293 azkar |
| [Duas from the Qur’an](#duas-from-the-quran) | [English](data/english/dua-from-quran-english-translation-transliteration.json) · [Russian](data/russian/dua-from-quran-russian-translation-transliteration.json) · [Tajik](data/tajik/dua-from-quran-tajik-translation-transliteration.json) | 48, with surah and ayah |
| [Duas from the Sunnah](#duas-from-the-sunnah) | [English](data/english/dua-from-sunnah-english-translation-transliteration.json) · [Russian](data/russian/dua-from-sunnah-russian-translation-transliteration.json) · [Tajik](data/tajik/dua-from-sunnah-tajik-translation-transliteration.json) | 55 |
| [Ruqyah](#ruqyah) | [English](data/english/ruqyah-english-translation-transliteration.json) · [Russian](data/russian/ruqyah-russian-translation-transliteration.json) · [Tajik](data/tajik/ruqyah-tajik-translation-transliteration.json) | 12 |
| [Names of Allah (Asma ul Husna)](#names-of-allah-asma-ul-husna) | [English](data/english/names-of-allah-asma-ul-husna-english-translation.json) · [Russian](data/russian/names-of-allah-asma-ul-husna-russian-translation.json) · [Tajik](data/tajik/names-of-allah-asma-ul-husna-tajik-translation.json) | 82 entries (related names grouped) |
| [Khatm al-Qur’an dua](#khatm-al-quran-dua) | [English](data/english/khatm-quran-dua-english-translation-transliteration.json) · [Russian](data/russian/khatm-quran-dua-russian-translation-transliteration.json) · [Tajik](data/tajik/khatm-quran-dua-tajik-translation-transliteration.json) | 2 versions, 57 parts |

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

## Common file header

All 18 files start with the same header; the section’s entries are in `items`.

```json
{
  "id": "sakina-dua-from-quran-en",
  "name": "Duas from the Quran with Translation and Transliteration — English",
  "description": "Supplications from the Qur’an with surah and ayah: Arabic text, transliteration and English translation.",
  "section": "duas_quran",
  "language": "en",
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

| Field | Type | Meaning |
|---|---|---|
| `id` | string | File id: `sakina-<section>-<language>` |
| `name` | string | Title of the file in its language |
| `description` | string | What the file contains |
| `section` | string | `azkar`, `duas_quran`, `duas_sunnah`, `ruqyah`, `names` or `khatm` |
| `language` | string | `en`, `ru` or `tg` |
| `version` | string | Version of the file’s content |
| `translator` | string | Who translated it |
| `translated_from` | string | `ar` for Tajik (translated from the Arabic); `tg` for English and Russian (translated from the Tajik and checked against the Arabic) |
| `license` | string | `CC BY 4.0` |
| `homepage` | string | This repository |
| `mirror` | string | The Hugging Face mirror |
| `count` | number | Number of entries (azkar, duas, names or khatm parts) |
| `items` | array | The entries — see the formats below |

## Section formats

Each section has its own item format. Order and `id`s are the same in all three languages, so the files can be matched item by item; the `arabic` text is identical in every language.

### Azkar (adhkar)

Azkar grouped by occasion — morning, evening, after the prayer, before sleep, travel, illness and more. Each item is a **category** with its azkar.

File: `data/<language>/azkar-<language>-translation-transliteration.json`

| Field | Type | Meaning |
|---|---|---|
| `id` | number | Category number |
| `title` | string | Category title |
| `items` | array | The azkar of the category |
| `items[].arabic` | string | Arabic text (empty for a note or hadith that has no Arabic dua) |
| `items[].transliteration` | string? | Transliteration (absent when `arabic` is empty) |
| `items[].translation` | string | Translation, often followed by the hadith on its virtue |
| `items[].repeat` | number? | How many times it is said — only when more than once |

Example (English):

```jsonc
{
  "id": 43,
  "title": "Dua against the whispers of Shaytan in prayer and recitation",
  "items": [
    {
      "arabic": "أَعُوذُ بِاللَّهِ مِنَ الشَّيْطَانِ الرَّجِيمِ (ثَلاثًا)",
      "transliteration": "Aʿuzu billāhi mina-sh-shaytāni-r-rajim.",
      "translation": "I seek refuge in Allah from Satan the outcast.\nAnd spit (dryly) to your left three times.",
      "repeat": 3
    }
  ]
}
```

### Duas from the Qur’an

Duas from the Qur’an, each with the surah and ayah it comes from.

File: `data/<language>/dua-from-quran-<language>-translation-transliteration.json`

| Field | Type | Meaning |
|---|---|---|
| `id` | number | Dua number |
| `arabic` | string | Arabic text |
| `transliteration` | string | Transliteration |
| `translation` | string | Translation |
| `source.surah` | number | Surah number (1–114) |
| `source.ayah` | string | Ayah, or a range such as `"193–194"` |
| `source.text` | string | Readable reference |

Example (English):

```jsonc
{
  "id": 31,
  "arabic": "رَبِّ زِدْنِي عِلْمًا",
  "transliteration": "Rabbi zidni ʿilmā",
  "translation": "My Lord, increase me in knowledge.",
  "source": {
    "surah": 20,
    "ayah": "114",
    "text": "Surah Ta-Ha 20:114"
  }
}
```

### Duas from the Sunnah

Duas of the Prophet ﷺ from the Sunnah.

File: `data/<language>/dua-from-sunnah-<language>-translation-transliteration.json`

| Field | Type | Meaning |
|---|---|---|
| `id` | number | Dua number |
| `arabic` | string | Arabic text |
| `transliteration` | string | Transliteration |
| `translation` | string | Translation |

Example (English):

```jsonc
{
  "id": 54,
  "arabic": "اللَّهُمَّ اسْتَعْمِلْنِي بِطَاعَتِكَ.",
  "transliteration": "Allāhumma-staʿmilnī fi tāʿatik.",
  "translation": "O Allah, employ me in Your obedience."
}
```

### Ruqyah

Ruqyah from the Qur’an and the Sunnah: al-Fatiha, Ayat al-Kursi, al-Ikhlas, al-Falaq, an-Nas and duas of protection. Passages from the Qur’an have a `source`.

File: `data/<language>/ruqyah-<language>-translation-transliteration.json`

| Field | Type | Meaning |
|---|---|---|
| `id` | number | Number |
| `arabic` | string | Arabic text |
| `transliteration` | string | Transliteration |
| `translation` | string | Translation |
| `source` | object? | Surah and ayah, for passages from the Qur’an (same form as in duas from the Qur’an) |

Example (English):

```jsonc
{
  "id": 3,
  "arabic": "بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ ﴿قُلْ هُوَ اللَّهُ أَحَدٌ ۞ اللَّهُ الصَّمَدُ ۞ لَمْ يَلِدْ وَلَمْ يُولَدْ ۞ وَلَمْ يَكُن لَّهُ كُفُوًا أَحَدٌ ۞﴾ [الإخلاص: ١-٤]",
  "transliteration": "Bismillāhi-r-Rahmāni-r-Rahim. Qul huwallāhu ahad Allāhu-s-Samad lam yalid wa lam yulad wa lam yaku-l-lahu kufuwan ahad",
  "translation": "In the name of Allah, the Most Gracious, the Most Merciful. Say: “He is Allah, the One. Allah, the Self-Sufficient [on whom all depend]. He neither begets nor is born, and there is none comparable to Him.”",
  "source": {
    "surah": 112,
    "ayah": "1–4",
    "text": "Surah Al-Ikhlas 112:1–4"
  }
}
```

### Names of Allah (Asma ul Husna)

The Beautiful Names of Allah with their meaning. Closely related names are given together in one entry.

File: `data/<language>/names-of-allah-asma-ul-husna-<language>-translation.json`

| Field | Type | Meaning |
|---|---|---|
| `id` | number | Entry number |
| `arabic` | string | The name in Arabic |
| `name` | string | Pronunciation of the name |
| `meaning` | string | Meaning and explanation |

Example (English):

```jsonc
{
  "id": 78,
  "arabic": "الوِتْرُ",
  "name": "Al-Witr",
  "meaning": "Meaning: The One, the Unique, who has no partner and no equal. This name is not mentioned in the Qur’an, but it is narrated in authentic hadiths of the Prophet ﷺ."
}
```

### Khatm al-Qur’an dua

The dua read on completing the Qur’an, in two versions. Each item is a **version** made of parts.

File: `data/<language>/khatm-quran-dua-<language>-translation-transliteration.json`

| Field | Type | Meaning |
|---|---|---|
| `id` | number | Version number |
| `title` | string | Version name |
| `parts` | array | The parts of the dua, in order |
| `parts[].arabic` | string | Arabic text |
| `parts[].transliteration` | string | Transliteration |
| `parts[].translation` | string | Translation |

Example (English):

```jsonc
{
  "id": 1,
  "title": "Standard",
  "parts": [
    {
      "arabic": "اللَّهُمَّ ارْحَمْنِي بالقُرْءَانِ وَاجْعَلهُ لِي إِمَاماً وَنُوراً وَهُدًى وَرَحْمَةً ۞",
      "transliteration": "Allāhumma-rhamni bil-Qurʿāni wajʿalhu li imāman wa nuran wa hudan wa rahmatan ۞",
      "translation": "O Allah, have mercy on me through the Qur’an, and make it for me a leader, a light, guidance and mercy. ۞"
    },
    // …
  ]
}
```

## manifest.json

[`manifest.json`](manifest.json) lists every file by language and section with its size and SHA-256, so an app can download only what changed and check each file.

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

## Download and use

Every file is on GitHub and on Hugging Face at the same path. Use either; if one is unreachable, take the other:

```text
https://raw.githubusercontent.com/SakinaDevGroup/dua-azkar-translation-transliteration/main/data/english/azkar-english-translation-transliteration.json
https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration/resolve/main/data/english/azkar-english-translation-transliteration.json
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

duas = load("data/english/dua-from-quran-english-translation-transliteration.json")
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

const names = await load("data/english/names-of-allah-asma-ul-husna-english-translation.json");
console.log(names.items.slice(0, 3).map((n) => `${n.arabic} — ${n.name}`).join("\n"));
```

[Sakina Quran Desktop](https://github.com/SakinaDevGroup/SakinaQuranDesktop) downloads these files on its first start — from GitHub or, if GitHub is unreachable, from Hugging Face — and checks them against `manifest.json`.

## About the translations

The Tajik text is SAKINA’s own collection, translated from the Arabic. The English and Russian translations were made by **SAKINA DevGroup** from the Tajik and checked against the Arabic. Islamic terms follow established usage: *Allah* (not “God”), the prophets by their Qur’anic names (Ibrahim, Musa, Isa…), *ayah*, and ﷺ after the name of the Prophet. Words added for clarity are in [square brackets].

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): free to use, share and adapt, including commercially, with attribution — **“Duas & Azkar with Translation and Transliteration, SAKINA DevGroup”** and a link to this repository. The Arabic text of the Qur’an, the hadith and the duas is not subject to copyright.

Found a mistake? Please [open an issue](https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration/issues).
