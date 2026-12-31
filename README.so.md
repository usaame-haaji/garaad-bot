# Garaad Bot

Bot Discord ah oo tartan aqooneed ku qabta Af-Soomaali. Waxa uu leeyahay ciyaaro keli ah, duel, kooxo iyo dhaqaale Coins ah.

[Read in English](README.md)

**[Shan su’aal bogga ku tijaabi](https://usaamehaaji.pages.dev/garaad-bot/)**

![Bogga Garaad Bot, oo su’aal leh](docs/screenshot.png)

## Waxa ciyaartoydu samayn karaan

| Qaybta | Amarrada |
| --- | --- |
| Tartan aqooneed | `?solo`, `?quiz`, `?duel @user`, `?duel 2v2` |
| Tartan weyn | `?isdiiwaangeli` isku diiwaangeli, `?gal` ku biir |
| Ciyaaro kale | `?tiro`, `?miino`, `?find`, `?sheeko`, `?td`, `?slots` |
| Coins | `?shaqo`, `?jeeb`, `?give`, `?rob`, `?cf`, `?rich` |
| Bangiyo | `?bank`, `?banks`, `?d`, `?w`, `?cb` |
| Dukaanka | `?shop`, `?buy`, `?open`, `?inventory`, `?equip`, `?sell` |
| Profile | `?profile`, `?level`, `?top`, `?missions`, `?today` |
| Sheeko gaar ah | `?sec @user` |

`?caawin` ayaa liiska oo dhan ku tusaya gudaha Discord.

Bot-ku wuxuu la socdaa 650 su'aalood oo Solo ah iyo 402 su'aalood oo Duel ah.

## Rakibidda

1. Rakib Node.js 18.17 ama ka cusub.
2. [Discord Developer Portal](https://discord.com/developers/applications) bot ka samee, kadibna shid **Message Content Intent**.
3. Terminal-ka ku qor:

```bash
git clone https://github.com/usaame-haaji/garaad-bot.git
cd garaad-bot
npm install
cp .env.example .env   # kadib token-kaaga ku dar
npm start
```

`MONGO_URI` waa ikhtiyaari. Haddii aanad gelin, bot-ku faylal JSON ah ayuu xogta ku kaydiyaa.

Abaalmarinnada iyo xaddidaadaha waxay ku jiraan `src/config.js`. Discord ID-gaaga geli `data/admin.json` si aad admin u noqoto.

## Ku darista su'aalo

Su'aalaha waxay ku jiraan `data/questions/`:

```json
{ "question": "Su'aal?", "options": ["A", "B", "C", "D"], "correct": "A" }
```

```json
{ "question": "Cirka buluug yahay?", "type": "tf", "correct": true }
```

`correct: true` macnaheedu waa in bayaanku **run** yahay, `false` waa **been**.

## Sheekada gaarka ah

`?sec @user` wuxuu labada qof isugu gudbiyaa DM-ka bot-ka. Dadka kale ee server-ku ma arki karaan. Bot-ku wuu akhriyaa fariimaha si uu u gudbiyo, sidaas darteed ma aha end-to-end encryption.
