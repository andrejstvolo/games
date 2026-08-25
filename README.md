# 🎮 Games

A collection of browser games. Each game lives in its own folder as a self-contained `index.html` — no build step, just open it in a browser or serve the folder statically.

## Games

| Game | Folder | Description |
|------|--------|-------------|
| 🧪 Magic Sort | [`magic-sort/`](magic-sort/) | Water-sort puzzle: tap a bottle, pour matching colors, sort them all. Four age modes (3–5, 6–9, 10+ and a 9-color 🧙‍♂️ Grand Wizards mode for adults), animated liquid pouring, hints powered by a built-in solver, and guaranteed-solvable levels. |
| 💎 Gem Kingdom | [`gem-kingdom/`](gem-kingdom/) | Match-3 adventure: swap fruits, match 3+, create rockets, bombs and rainbow gems, collect the goal pieces before moves run out. Four age modes — including the 👑 Royal Experts 9×9 board with 7 gem types for adults — score system with combos, star ratings, fullscreen for tablets. |
| 🔆 Bastion of the Sunfall | [`bastion-of-the-sunfall/`](bastion-of-the-sunfall/) | Original 3D portrait settlement-defense (React + Three.js): lead the Warden on route expeditions with lane-choice forks, gather Aurelight, rebuild the Beacon Hearth and 3 more buildings through 5 quests, then hold the camp in a scripted Duskborn raid with the one-time Beacon Pulse. Procedural low-poly art, synthesized sound, save persistence, pause menu with reduced-motion and debug overlay. |
| ❄️ Frost Haven | [`frost-haven/`](frost-haven/) | Frozen City-style cozy survival city-builder: keep the Heart Furnace burning (its warm radius keeps survivors cozy), chop wood, mine coal, cook soup, build dorms and a clinic, clear snow tiles to find chests, forests and coal veins, and send expedition squads to rescue 3 heroes whose boosts supercharge your buildings. Day/night temperature cycle, survivor needs (warmth, hunger, energy), and a new survivor arrives every morning if there is a free bed. Four age modes — including the brutal 🧊 Blizzard Elders survival mode for adults — fullscreen for tablets. |

The root [`index.html`](index.html) is a game picker linking to all games.

Every page also has a 🎵 music toggle (shared across all games) and a fullscreen button for tablets.

## Mobile / native-app feel

All pages are installable as a home-screen web app (`manifest.json` + `icon.svg`): standalone display with no browser chrome, safe-area insets, no pull-to-refresh/bounce scrolling, and touch-optimized tap targets — on a tablet or phone it feels like a native app.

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
