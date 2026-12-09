# Film Studio Tycoon (prototype)

A small management game: run a Bollywood-style film studio. All names are fictional.

## Play it
Open `index.html` in any browser (phone or desktop). No build step, no dependencies.
Progress is saved in the browser (`localStorage`).

## How a round works
1. Pick a genre (some are trending, some are cold).
2. Cast 1-2 leads (star power vs acting skill vs fee).
3. Hire a director and a music composer.
4. Split the budget: production, songs, marketing.
5. Choose a release date (festivals = bigger crowds + tougher rivals).
6. See the box office, critic rating, a random event, and your profit or loss.

Win: reach 100 Fame. Lose: cash falls below the cost of the cheapest possible film.

## Tuning
All numbers live in `index.html`: the data tables at the top and `evaluate()`.
The box-office scale is the `0.30` in `const opening = ...`.

## Getting it onto Android later
Wrap this folder with Capacitor (`npx cap add android`) or a simple WebView app.
This is separate from the ShaadiSwap app in the parent folder.
