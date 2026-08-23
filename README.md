# 🎮 Games

A collection of browser games. Each game lives in its own folder as a self-contained `index.html` — no build step, just open it in a browser or serve the folder statically.

## Games

| Game | Folder | Description |
|------|--------|-------------|
| 🧪 Magic Sort | [`magic-sort/`](magic-sort/) | Water-sort puzzle for kids: tap a bottle, pour matching colors, sort them all. Three age modes (3–5, 6–9, 10+), animated liquid pouring, hints powered by a built-in solver, and guaranteed-solvable levels. |
| 💎 Gem Kingdom | [`gem-kingdom/`](gem-kingdom/) | Match-3 adventure for kids: swap fruits, match 3+, create rockets, bombs and rainbow gems, collect the goal pieces before moves run out. Three age modes, star ratings, fullscreen for tablets. |
| 🏰 Tower Defense | [`tower-defense/`](tower-defense/) | Tower defense for kids: build arrow, cannon and frost towers, upgrade them, and stop ghosts, bats, snails and dragons before they reach the castle. Three age modes, wave bonuses, fullscreen for tablets. |

The root [`index.html`](index.html) is a game picker linking to all games.

Every page also has a 🎵 music toggle (shared across all games) and a fullscreen button for tablets.

## Adding a new game

1. Create a new folder, e.g. `my-game/`
2. Put a self-contained `index.html` inside it
3. Add a card to the root `index.html` picker and a row to the table above

## Play locally

```bash
python3 -m http.server 8000
# open http://localhost:8000 and pick a game
```

(Opening any game's `index.html` directly also works. The only external dependency is the hls.js CDN script used for the optional background music stream.)
