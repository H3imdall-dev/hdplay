# HDPlay

**An open protocol for on-chain games on Dogecoin.**

HDPlay v1 is active on Dogecoin from **block 6,515,550**. Listings files are active from **block 6,520,880**.

With HDPlay, a game can:

- **Deploy** its own rules and settings, signed by its makers
- **Issue items** in series: cards, crates, packs, skins, anything
- **Open packs and crates fairly**: every roll comes from a block hash, so anyone can check it
- **Trade on a built-in market**: signed offers, with the game's fee tracked by the index
- **Mint** straight from the makers
- **Save games on chain**, carried with Dogemaps when they are sold

It is a plain Dogecoin protocol. No middleman, and no one to ask: any indexer can follow the same rules from the start block and get the same answers, and any developer can build a game on it.

## Read the book

**On chain:** the book is inscribed on Dogecoin as the name site **`doge/hdplay.doge`**. Type that into the address bar of
[Arcade Browser](https://github.com/H3imdall-dev/arcade-browser) to read it straight from the chain.

**On the web:**

[![HDPlay for Shibes](cover.png)](https://h3imdall-dev.github.io/hdplay/book.html)

**[Open the book](https://h3imdall-dev.github.io/hdplay/book.html)**: *HDPlay for Shibes*, a page-turning guide for players, game makers and indexer builders, with a Listen button.

**[Open the basic site](https://h3imdall-dev.github.io/hdplay/)**: the same guide on one scrolling page.

## Files

| File | What it is |
|---|---|
| [`HDPLAY-FOR-AI.md`](HDPLAY-FOR-AI.md) | The full specification plus a plain guide in one file. Every rule an index needs, what it keeps, and the reads a game page calls. Hand it to any AI assistant and ask how to launch your game. |
| [`book.html`](book.html) | The book, as one self-contained HTML file |
| [`index.html`](index.html) | The basic one-page site |

## For indexer builders

Start at block 6,515,550 and read every inscription from there. You also need a Doginals inscription index and a Dogemaps index, read from the start of Doginals (block 4,600,000). Sections 1.7, 11 and 13 of the spec cover where to start, the reads an index answers, the exact reading rules and everything an index keeps.

## Credits

Guide by [@heimdall_bull](https://x.com/heimdall_bull) on X and @the_wizard on Arcade.
