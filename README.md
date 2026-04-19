# nwv-islamic-data

Static JSON data mirror for [Nusrat Wali Ventures](https://nusratwaliventures.com) — English Quran tafsir and canonical hadith collections, served via jsDelivr.

## Why this exists

We use Islamic text data on our site (Quran tafsir panels, hadith browser). Rather than depending on third-party CDNs whose availability we don't control, we mirror a filtered English subset into this repo and serve it from our own jsDelivr URL.

## What's inside

### `tafsir/`

English-language Quran tafsirs, one directory per edition, organized as `{edition-slug}/{surah}/{ayah}.json` and `{edition-slug}/{surah}.json` (whole-surah aggregate).

10 editions included:

| Slug | Tafsir |
|---|---|
| `en-tafisr-ibn-kathir` | Tafsir Ibn Kathir (abridged) |
| `en-al-jalalayn` | Tafsir al-Jalalayn |
| `en-tafsir-maarif-ul-quran` | Ma'arif al-Quran — Mufti Shafi |
| `en-tazkirul-quran` | Tazkirul Quran — Wahiduddin Khan |
| `en-tafsir-ibn-abbas` | Tanwîr al-Miqbâs — attributed to Ibn Abbas |
| `en-al-qushairi-tafsir` | Lataif al-Ishara — al-Qushairi |
| `en-tafsir-al-tustari` | Tafsir al-Tustari |
| `en-kashani-tafsir` | Kashani Tafsir |
| `en-kashf-al-asrar-tafsir` | Kashf al-Asrar |
| `en-asbab-al-nuzul-by-al-wahidi` | Asbab al-Nuzul — al-Wahidi |

Index: [`tafsir/editions.json`](tafsir/editions.json).

### `hadith/editions/`

English translations of ten canonical hadith collections.

| Directory | Collection |
|---|---|
| `eng-bukhari` | Sahih al-Bukhari |
| `eng-muslim` | Sahih Muslim |
| `eng-abudawud` | Sunan Abi Dawud |
| `eng-tirmidhi` | Jami' at-Tirmidhi |
| `eng-nasai` | Sunan an-Nasa'i |
| `eng-ibnmajah` | Sunan Ibn Majah |
| `eng-malik` | Muwatta Malik |
| `eng-nawawi` | 40 Hadith of an-Nawawi |
| `eng-qudsi` | 40 Hadith Qudsi |
| `eng-dehlawi` | 40 Hadith of Shah Waliullah Dehlawi |

Each collection directory contains files named `{hadith_number}.json` (and a minified `{hadith_number}.min.json`). There's also a full-collection `eng-{collection}.json` and its minified `.min.json` variant at `hadith/editions/`.

Index: [`hadith/editions.json`](hadith/editions.json).

## Serving via jsDelivr

Base URL: `https://cdn.jsdelivr.net/gh/fauwadwali-oss/nwv-islamic-data@main/`

Examples:

```
# Ibn Kathir commentary on Ayat al-Kursi (2:255)
https://cdn.jsdelivr.net/gh/fauwadwali-oss/nwv-islamic-data@main/tafsir/en-tafisr-ibn-kathir/2/255.json

# Available English tafsirs
https://cdn.jsdelivr.net/gh/fauwadwali-oss/nwv-islamic-data@main/tafsir/editions.json

# Sahih al-Bukhari hadith #1 ("Actions are by intention")
https://cdn.jsdelivr.net/gh/fauwadwali-oss/nwv-islamic-data@main/hadith/editions/eng-bukhari/1.json

# Full Sahih al-Bukhari collection (minified)
https://cdn.jsdelivr.net/gh/fauwadwali-oss/nwv-islamic-data@main/hadith/editions/eng-bukhari.min.json

# Hadith collections index
https://cdn.jsdelivr.net/gh/fauwadwali-oss/nwv-islamic-data@main/hadith/editions.json
```

For a specific commit (recommended for production to avoid surprises on re-pushes), replace `@main` with a short commit SHA: `@<7-char-sha>`.

## Attribution

This repository redistributes data from two upstream open-source projects without modification:

- **Tafsir data** — from [spa5k/tafsir_api](https://github.com/spa5k/tafsir_api), a REST-style mirror of Quran tafsirs assembled from public-domain and scholarly sources. English subset copied.
- **Hadith data** — from [fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api), English translations of canonical collections. English subset copied.

Please refer to the upstream repositories for the full list of sources, scholars, and translators. All tafsir and hadith text is the intellectual work of the respective classical scholars and modern translators; this mirror exists purely for serving convenience.

## License

Code/schema in this repo (the README, directory layout): MIT.

Underlying Islamic text content: governed by upstream sources' terms — predominantly public-domain classical works and freely redistributable translations. If you are a rights holder and believe any content should not be mirrored, please open an issue.

### `similar/`

Pre-computed similar-verse indexes used by the Quran reader. Each file maps a `verse_key` (e.g. `2:255`) to a list of up to 10 neighbors.

- `similar/semantic.json` — top-10 neighbors by semantic meaning. Generated with `intfloat/multilingual-e5-small` sentence embeddings over a concatenation of 4 English translations (Yusuf Ali, Pickthall, Hilali & Khan, Taqi Usmani). `sim` is cosine similarity in the [0, 1] range.
- `similar/roots.json` — top-10 neighbors by shared Arabic roots. Built from the Quranic Arabic Corpus morphology (Kais Dukes, University of Leeds, v0.4). `sim` is IDF-weighted Jaccard overlap on trilateral roots; `shared_roots` lists up to 4 of the overlapping roots as Buckwalter transliteration (e.g. `rHm` = ر ح م).

Typical usage pattern is to fetch both files once, then merge their neighbor sets per verse.

