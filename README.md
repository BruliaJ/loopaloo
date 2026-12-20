# Loopaloo

A cursive handwriting game for kids. Friendly pals teach every lowercase and capital letter stroke by stroke, then joined words, names, and silly stories to read in cursive.

**Lesson paths**
- **Little Letters**: all 26 lowercase letters (watch, trace, write on your own, read)
- **Joined Words**: linking letters into words
- **Big Capitals**: all 26 capitals, names, and capitalization rules
- **Story Time**: funny stories written in cursive, with reading questions
- **Print to Cursive**: see a word in print and write it in cursive (Easy with a dotted guide, Hard with none)

**Extras**
- **My Words**: type or say any word, or a name to practice, and your pal teaches it (names are never saved)
- **Challenges**: 3 stars on a lesson unlocks a write-from-memory (or no-peeking story) challenge with a trophy
- **Pals and worlds**: Flower Garden, Mermaid Cove, Truck Town and Dragon Peaks, 12 pals each, unlocked as you play; unlock all 12 to design your own in the Pal Maker
- **Skins**: hats, accessories (necklaces, bow ties, shades and more), pens and paper, each with a mini-game power
- **Mini-games** with seasonal looks, streak dance parties, stickers and coins

It's a single static page (`index.html`) with no build step needed to host it. Fonts and icons are bundled, so it doesn't depend on any outside service.

## Editing

Source lives in `src/`:
- `glyphs.js`: the cursive letter shapes (centerlines) and word layout
- `pals.js`: the mermaid, truck, dragon and flower characters
- `games.js`: world backdrops and mini-games
- `page.html`: everything else, with `/*GLYPHS*/` and `/*GAMES*/` placeholders

Rebuild `index.html` after editing:

```bash
cd src && bash build.sh
```

Progress (stars, coins, skins) is saved in the browser's local storage on each device.

## Apps and offline
- The website can be installed to a phone's home screen and works offline (`manifest.webmanifest`, `sw.js`).
- To build the iPhone/iPad and Android apps with Capacitor, see [docs/APP_STORE.md](docs/APP_STORE.md).
- Draft privacy policy: `privacy.html`.
