# Tree Evolution — GitHub Pages package

This package contains two connected Tree Evolution experiences.

## What opens when someone visits the website

- `index.html` redirects to `play.html`, the playable Emerald Forest platform game.
- `play.html` is the game: move, jump, collect acorns, meet wildlife and restore three saplings.
- `ecosystem.html` keeps the original ecosystem evolution simulator available.

## Publish on GitHub Pages

1. Extract this ZIP on your device.
2. Open your `Tree-revolution` GitHub repository.
3. Upload the **contents inside the extracted folder** to the repository's main branch (the files must be at the repository root, not inside an extra `tree_evolution` folder).
4. Keep the `assets` folder and its subfolders exactly as they are. In particular, the game loads images from `assets/sprites/`.
5. When GitHub asks, replace the existing files. Commit the changes to `main`.
6. In Settings → Pages, use branch `main` and folder `/ (root)`.
7. Open the repository's GitHub Pages URL and refresh it. The homepage should open the Emerald Forest game.

## Important files

- `index.html` — homepage redirect to the playable game.
- `play.html` — playable Emerald Forest game screen.
- `prototype.js` — game logic for the playable forest.
- `prototype.css` — styling for the playable forest.
- `assets/sprites/` — character and tree images used by the playable forest.
- `ecosystem.html` — original evolution simulator.
- `game.js` and `style.css` — simulator logic and styling.

## Controls

Desktop: A/D or Left/Right to move, Space to jump, E to interact or restore a sapling.

Mobile: use the on-screen ◀, ▲, ▶ and E controls below the game.

## Save data

The playable game stores its progress in the browser's local storage on the current device/browser. It does not currently sync saves to an online account or across devices.

## Local code checks

From the extracted project folder, run:

```bash
node --check game.js
node --check prototype.js
node smoke-test.cjs
```

The smoke test checks the ecosystem simulator's core game rules. It does not guarantee that every visual or touch interaction works identically on every device.
