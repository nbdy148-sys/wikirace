# 🧭 WikiRace

Get dropped on a random Wikipedia article, then race to a target page using only the links inside articles, in as few clicks as possible.

**Play:** https://YOUR-USERNAME.github.io/wikirace/

## How to play

1. Pick a difficulty and press **Start race**.
2. You land on a random Wikipedia article. Your target is shown at the top.
3. Click links inside the article text to move between pages. No search box, no URL bar.
4. Reach the target in as few clicks (and as little time) as you can.

Every link you follow is one click. The clock pauses while a page loads, and redirects count, so if a link lands you on the target, you win.

## Difficulty

| Level  | Targets                                        | Help                                                            |
| ------ | ---------------------------------------------- | --------------------------------------------------------------- |
| Easy   | Giant hub pages (United States, Europe, Earth) | Target summary shown, target link glows when visible            |
| Medium | Well-known topics (Banana, Pizza, Chess)       | One-line hint                                                   |
| Hard   | Specific, lightly linked pages (Kevin Bacon, Quokka, Kazoo) | Title only                                         |

## Features

- Live articles from the English Wikipedia API, random start every round
- Skips disambiguation, "List of…" and near-dead-end start pages
- Breadcrumb trail while playing, full path on the result screen
- Best score per difficulty, saved in your browser
- Copy-to-clipboard result summary
- Light and dark mode, works on mobile
- One file, no build step, no dependencies, no backend

## Run it yourself

Open `index.html` in any modern browser, or host the file on any static host (GitHub Pages, Netlify, Cloudflare Pages, itch.io). It needs an internet connection to reach Wikipedia.

## Customize

Edit the `DIFFICULTIES` object at the top of the script to change targets, descriptions or colors.

## Credits

Article text and images come from [Wikipedia](https://www.wikipedia.org/) and are available under CC BY-SA and their respective licenses. This project is not affiliated with the Wikimedia Foundation.
