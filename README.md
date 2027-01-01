# Language

Materials for the Learn app, one folder per language.

## English/audio

Voice recordings, one folder per deck:

- `English/audio/<deck>/words` — single words
- `English/audio/<deck>/phrases` — example sentences
- `English/audio/<deck>/stories/<story>` — story sentences, in order
- `English/audio/<deck>/manifest.json` — which file says which text
- `English/audio/index.json` — the list of decks

Every file is named after the text it says. Voice: Kokoro `af_heart`.

## Russian/audio

The same layout as `English/audio`, for the Russian side of each deck: the first
translation of a word, the translated examples and the translated story sentences.

Every file is named after the text it says. Voice: Silero v5 `xenia`.

## app

`app/learn.json` tells the Learn app which version is current:

- `latest` — the newest version; an older build shows «Вышла новая версия»
- `minimum` — the oldest version that may still be used; an older build shows «Обновите приложение» and nothing else
- `url` — the page the «Обновить» button opens (https only)

A version is the build date, `year.month.day`, as the app shows it in its settings.
