# tm — память переводов Sprich-Kern

Данные для сайта https://sprichdeutsch2027.github.io/homework/ (шаг 6 «своего языкового движка»): пары предложений DE / EN → RU / UK,
отобранные под уровень сайта (A1–B1, до 7 слов; Tatoeba — до 12). Читает `tm.js` сайта запросами Range: `<de|en>/meta.json`, `idx.bin`,
тома `v*.bin` (корзины gzip с JSON), имена — `n00..n3f.json`. Как собрать — `tools/tm/README.md` в хранилище homework.
Обновление — одним коммитом без истории (данные пересобираются целиком).

| | записей | с ru | с uk |
|---|---|---|---|
| de | 1 644 032 | 1 602 625 | 359 999 |
| en | 3 099 276 | 3 037 224 | 345 417 |

Источники и лицензии: Tatoeba (https://tatoeba.org) — CC BY 2.0 FR; OPUS (https://opus.nlpl.eu, J. Tiedemann, 2012):
OpenSubtitles v2018 (P. Lison, J. Tiedemann, 2016; http://www.opensubtitles.org), TED2020 (CC BY-NC-ND 4.0), QED (CC BY-NC-ND 3.0).
Использование — некоммерческое, учебное.
