# mogimogimogi

## <https://mogimogimogi.com>

## purpose

mogimogimogi is a discord stats bot for mario kart world lounge. it takes players' lounge stats and synthesizes them into shareable and customizable cards. it's in over 600 discord servers, tracking over 1 million competitive races.

here's an example:

<img width="1059" height="871" alt="shortcat's stats card" src="https://github.com/user-attachments/assets/6e99f568-b386-4fec-8961-3b1c32594ab3" />

each command comes with a bunch of filter buttons that you can use to get stats over a specific time period, and/or only for a specific match type.

this repo contains all of the code for both the bot and the website, which are in the `/bot` and `/site` folders respectively.

## how to use the bot

anyone can use mogimogimogi as long as they are in a discord server that has it. if you'd like to add it to your own server, you can do so [using this link](https://discord.com/oauth2/authorize?client_id=1424099836042543226).

_this bot does not track normal online worldwides_. for it to track a player's stats, they need to have played matches in mario kart world competitive lounge, which is organized in [this discord server](https://discord.com/invite/WR6JKPn2v9). you have to go through a bit of a process to sign up, including someone manually verifying you. however, it's very active and you will play against strong opponents (even low ranked lounge players are usually much better than normal online players), so i'd recommend it if you enjoy mkw.

## commands

### stats

`/stats [player]` displays a card full of general player statistics, along with mmr charts split by 12 player and 24 player matches. the chart will be green or red if you select certain fiters or for matches before the season 2 mmr split. otherwise it'll be colored according to the appropriate rank.

<img width="1024" height="576" alt="user's stats card" src="https://github.com/user-attachments/assets/57dd72d4-82d0-4336-ad53-82c18a7b9d41" />

### rank-stats

`/rank-stats [player]` displays a table of a player's performance vs opponents of different ranks. at the bottom, it shows the best player one has beaten and the worst they've lost to, judged by mmr at the time of the matchup.

<img width="1024" height="576" alt="user's rank-stats card" src="https://github.com/user-attachments/assets/f7fd4d6d-bcbe-410f-86dc-c0b468ccc31a" />

### notables

`/notables [player]` highlights a player's best and worst mogis based on a few factors. it also shows the user a random comedic message with each stat.

<img width="1024" height="576" alt="user's notables card" src="https://github.com/user-attachments/assets/b00b28aa-9041-4c51-ab0a-acac90ecf331" />

### customize

`/customize` lets you, well, customize how your cards look across the three above commands. you can add your favorite character and vehicle, which will appear on the headers, and your favorite track, which will be on the backgrounds.

<img width="594" height="254" alt="user using /customize" src="https://github.com/user-attachments/assets/52515193-892b-4777-bb0f-8280c390d603" />

### head-to-head

`/head-to-head [player1] [player2]` compares two players' performances across mogis where they both competed, regardless of whether they were teammates or opponents.

<img width="1024" height="576" alt="head-to-head card between two players" src="https://github.com/user-attachments/assets/3ebbdcc8-e9e7-4aee-af05-12f48ff128b8" />

### leaderboard

`/leaderboard` ranks everyone in a discord server by mmr.

<img width="1280" height="720" alt="server leaderboard" src="https://github.com/user-attachments/assets/01f6aa75-0585-4c7c-9e09-f8f6dc835f43" />

### about-me

`/about-me` shows some additional info about the bot for those curious.

<img width="359" height="350" alt="about me example" src="https://github.com/user-attachments/assets/b320307d-2f1a-4a6d-8e7b-b386c168c8b6" />

all stats commands let you select players by either their lounge name, lounge id, or discord id. you can also leave `[player]` (or in the case of `/head-to-head`, `[player2]`) blank, and it'll default to yourself (as long as your lounge account and discord are linked)

## stack

### bot

the bot code is written in [javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript), using [discord.js](https://discord.js.org/).

to produce the image cards, [node-canvas](https://github.com/automattic/node-canvas) is used for drawing, [chart.js](https://www.chartjs.org/) is used for charts, and [patternomaly](https://github.com/ashiguruma/patternomaly) is used for the chart patterns.

the deployed version uses [postgres](https://www.postgresql.org/) to persistently store player match data and favorites.

### site

the site uses an [express](https://expressjs.com/) server to serve its pages and assets.

it also has a few endpoints used for the stats on the hero, along with the command demos on the commands page, which reuse the bot's card renderers.

the actual site uses plain [html](https://developer.mozilla.org/en-US/docs/Web/HTML) and javascript, along with [tailwindcss](https://tailwindcss.com/) for styling.

## development

if you'd like to run locally, first:

```bash
git clone https://github.com/demibabs/mogimogimogi
cd mogimogimogi
npm install
```

next, follow only step 1 of discord’s [getting-started guide](https://docs.discord.com/developers/quick-start/getting-started) to create an application and bot.

then install your bot into a test server.

after that, go onto the app's bot page and enable the server members intent, which is required for it to work.

see `.env.example` for how to configure your `.env` file.

then, to deploy the slash commands to your test server, run:

```bash
npm run deploy:dev
```

this will also deploy some special dev-only commands, which are mostly self explanatory. most important is `/reload`, which refreshes the commands according to your most recent code changes (otherwise you'd have to restart the bot to test code changes).

and finally, to start everything, run:

```bash
npm run dev
```

this starts both the bot and the site, on [localhost:3000](http://localhost:3000) by default.

by default, it will store match tables in `/bot/data` (even though the deployed version uses postgres, it has filesystem-based storage as a backup if that's not configured).
