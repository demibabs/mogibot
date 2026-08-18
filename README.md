# mogimogimogi

## <https://mogimogimogi.com>

## purpose

mogimogimogi is a discord stats bot for mario kart world lounge. it takes players' lounge stats and synthesizes them into shareable and customizable cards. here's an example:

each command comes with a bunch of filter buttons that you can use to get stats over a specific time period, and/or only for a specific match type.

this repo contains all of the code for both the bot and the website, which are in the `/bot` and `/site` folders respectively.

## how to use the bot

anyone can use mogimogimogi as long as they are in a discord server that has it. if you'd like to add it to your own server, you can do so [using this link](https://discord.com/oauth2/authorize?client_id=1424099836042543226).

_this bot does not track normal online worldwides_. for it to track a player's stats, they need to have played matches in mario kart world competitive lounge, which is organized in [this discord server](https://discord.com/invite/WR6JKPn2v9). you have to go through a bit of a process to sign up, including someone manually verifying you. however, it's very active and you will play against strong opponents (even low ranked lounge players are usually much better than normal online players), so i'd recommend it if you enjoy mkw.

## stack

### bot

the bot code is written in [javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript), using [discord.js](https://discord.js.org/).

to produce the image cards, [node-canvas](https://github.com/automattic/node-canvas) is used for drawing, [chart.js](https://www.chartjs.org/) is used for charts, and [patternomaly](https://github.com/ashiguruma/patternomaly) is used for the chart patterns.

the deployed version uses [postgres](https://www.postgresql.org/) to persistently store player match data and favorites.

### site

the site uses an [express](https://expressjs.com/) server to serve its pages and assets.

it also has a few endpoints used for the stats on the hero, along with the demos on the commands page, which reuse the bot's card renderers.

the actual site uses plain [html](https://developer.mozilla.org/en-US/docs/Web/HTML) and javascrpt, along with [tailwindcss](https://tailwindcss.com/) for styling.

## commands

`/stats [player]` displays a card full of general player statistics.

`/rank-stats [player]` displays a table of a player's performance vs opponents of different ranks.

`/notables [player]` highlights a player's best and worst mogis based on a few factors.

`/customize` lets you, well, customize how your cards look across the three above commands.

`/head-to-head [player1] [player2]` compares two players' performances across mogis where they both competed.

`/leaderboard` ranks everyone in a discord server by mmr.

`/about-me` shows some additional info about the bot for those curious.

all stats commands let you select players by either their lounge name, lounge id, or discord id. you can also leave `[player]` (or in the case of `/head-to-head`, `[player2]`) blank, and it'll default to yourself (as long as your lounge account and discord are linked)

## development

if you'd like to run locally, first:

```bash
git clone https://github.com/demibabs/mogimogimogi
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

and finally, to start everything (on port 3000 by default), run:

```bash
npm run dev
```

by default, it will store match tables in `/bot/data` (even though the deployed version uses postgres, it works fine without it).
