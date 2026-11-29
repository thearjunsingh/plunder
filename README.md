# 🏴‍☠️ Plunder Academy

An interactive, single-file tutorial for the board game **Plunder: A Pirate's Life**.

- **Learn:** 13 short lessons, each with a hands-on drill: counting Plunder Points, spinning the compasses, outfitting a ship, a build shop, a sailing puzzle, storm checks, an island and ship combat simulator with live odds, treasure, merchant trading, and rolling for doubles.
- **Practice:** a full two-player game against "Captain Redbeard" on a 12×12 map, with a coach that explains each rule the first time it comes up.
- **Quiz:** 10 random questions from a pool of 12, with explanations.
- **Rules:** a one-page cheat sheet for game night.

No build step and no dependencies. Everything lives in `index.html`, including the hand-painted artwork, which is embedded as compressed images (about 1 MB total). The page only loads two Google Fonts from the internet. Lesson progress and your best quiz score are saved in the browser.

## Publish on GitHub Pages

1. Create a new repository (for example `plunder-academy`) and upload `index.html` and this `README.md`.
2. Go to **Settings → Pages**. Under **Source**, choose **Deploy from a branch**, then pick `main` and `/ (root)`.
3. After a minute, the site is live at `https://<your-username>.github.io/plunder-academy/`.

## How the practice game differs from the box

The practice game uses the official two-player setup: 2 treasure tokens, no Merchant islands, first to 10 PP (a 7 PP quick game is also available). It simplifies a few things:

- The map is a fixed, symmetric 12×12 layout rather than shuffled tiles.
- There's no trading, threatening or bribing with the computer. Those rules are covered in the lessons.
- The treasure cards are samples written for this app.
- Dice are standard 1–6.
- The storm covers a 3×3 area. Storm crossing fees are paid automatically from your most plentiful cards.
- You go first. In the box, the last player to pick an island goes first.
- The fortress island takes up two spaces in a row, so the map is very slightly closer to the rival's side.

---

Unofficial fan project, not affiliated with Lost Boy Entertainment. *Plunder: A Pirate's Life* is designed by KC Schrimpl.
