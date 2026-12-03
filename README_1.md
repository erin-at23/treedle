# Treedle 🌲

A daily Wordle-style game where every answer is a Stanford word: dorms, buildings, landmarks, traditions and campus life.

## Play

Open `index.html` in a browser. It's a single self-contained file with no build step.

To host it for free, enable **GitHub Pages** (Settings → Pages → deploy from the `main` branch, root folder).

## Editing words

The answer list is the `WORDS` array near the top of the `<script>` in `index.html`. Each entry is `["WORD", "fun fact shown after the game"]`. Words must be exactly 5 letters.

To force the answer for a specific day, add it to `OVERRIDES`:

```js
const OVERRIDES = {"2026-12-02": "FLOMO"};
```
