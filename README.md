# Garaad Bot

A Discord quiz bot in Somali, with solo games, duels, team games and a coin economy.

[Ku akhri Af-Soomaali](README.so.md)

**[Play five questions on its page](https://usaamehaaji.pages.dev/garaad-bot/)**

![The page of Garaad Bot, with a quiz question](docs/screenshot.png)

*Garaad* is Somali for "intellect". Players earn IQ and XP by answering questions, and Coins by working, winning and trading.

## What players can do

| Area | Commands |
| --- | --- |
| Quizzes | `?solo`, `?quiz`, `?duel @user`, `?duel 2v2` |
| Tournaments | `?isdiiwaangeli` to sign up, `?gal` to join |
| Other games | `?tiro` (guess the number), `?miino` (minesweeper), `?find` (find the imposter), `?sheeko` (two truths and a lie), `?td`, `?slots` |
| Coins | `?work`, `?jeeb`, `?give`, `?rob`, `?cf`, `?rich` |
| Banks | `?bank`, `?banks`, `?d`, `?w`, `?cb` |
| Shop | `?shop`, `?buy`, `?open`, `?inventory`, `?equip`, `?sell` |
| Profile | `?profile`, `?level`, `?top`, `?missions`, `?today` |
| Private chat | `?sec @user` |

`?help` shows the full list inside Discord.

The bot ships with 650 solo questions and 402 duel questions.

## Set it up

You need Node.js 18.17 or newer and a bot from the [Discord Developer Portal](https://discord.com/developers/applications), with **Message Content Intent** turned on.

```bash
git clone https://github.com/usaame-haaji/garaad-bot.git
cd garaad-bot
npm install
cp .env.example .env   # then add your token
npm start
```

| Variable | Needed | What it is for |
| --- | --- | --- |
| `TOKEN` | Yes | The Discord bot token |
| `MONGO_URI` | No | Saves player data in MongoDB. Without it, the bot uses JSON files |
| `BACKUP_REPO`, `BACKUP_TOKEN` | No | Backs up player data to a GitHub repository every hour. Use a **private** one |
| `SAVER_CHANNEL_ID` | No | The channel for economy commands |
| `PORT` | No | Opens a health check, for hosts such as Railway |

Prizes, waiting times and limits are in `src/config.js`. Put your own Discord ID in `data/admin.json` to be the admin.

## Add questions

Questions are in `data/questions/`. There are two kinds:

```json
{ "question": "Su'aal?", "options": ["A", "B", "C", "D"], "correct": "A" }
```

```json
{ "question": "Cirka buluug yahay?", "type": "tf", "correct": true }
```

## How it is organised

```
index.js            Starts the bot, the database and the timers
data/commands/      One file for each command
data/questions/     The questions
src/handlers/       Messages, buttons and scheduled jobs
src/games/          The rules of each game
src/economy/        Coins, banks and the market
src/utils/          Shared helpers
```

## License

[ISC](LICENSE)
