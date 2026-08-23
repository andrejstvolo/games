# 🎮 Games

A collection of browser games. Each game lives in its own folder as a self-contained `index.html` — no build step, just open it in a browser or serve the folder statically.

## Games

| Game | Folder | Description |
|------|--------|-------------|
| ✨ Magic Sort | [`magic-sort/`](magic-sort/) | Water-sort puzzle for kids: tap a bottle, pour matching colors, sort them all. Three age modes (3–5, 6–9, 10+), animated liquid pouring, hints powered by a built-in solver, and guaranteed-solvable levels. |

## Adding a new game

1. Create a new folder, e.g. `my-game/`
2. Put a self-contained `index.html` inside it
3. Add a row to the table above

## Play locally

```bash
cd magic-sort
python3 -m http.server 8000
# open http://localhost:8000
```

(Opening `index.html` directly also works — there are no external dependencies.)
