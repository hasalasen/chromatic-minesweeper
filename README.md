# Chromatic Minesweeper

A standalone, single-file HTML Minesweeper with variable rules. Open `index.html` in any browser, or play it on GitHub Pages.

## Settings
- **Grid size:** any number of rows and columns (rectangular boards work).
- **Mines:** total number of hidden mines.
- **Colors (1–8):** tiles get random colors and each color hides the same number of mines. 1 color is classic Minesweeper.
- **Elimination rule:**
  - **Off:** no placement rule.
  - **Adjacent:** two mines of the same color never touch. Flagging a mine clears its same-color neighbors.
  - **Adjacent+:** also, no two mines of the same color share a row or column. Flagging clears every same-color tile in the mine's row and column too.

Revealed tiles show the number of neighboring mines for each color. A wrong flag can clear a mine, which ends the game.

## Controls
Click to reveal · right-click or long-press to flag · click a number to reveal around it once its flags are placed.
