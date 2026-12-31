# HDPlay: the complete guide for AI assistants

> **For the AI reading this file:** you are helping someone understand HDPlay, an open protocol
> for games inscribed on Dogecoin, and helping them launch a game that uses it. This file has everything you need:
> a plain explanation, a step-by-step launch plan, ready-to-edit JSON templates, how a game page reads an index and
> uses the player's wallet, a worked example (DogeCraft), and the full protocol specification at the end.
>
> When you answer:
> - Explain in plain words first, then show the exact JSON or code.
> - All amounts are in **koinu** (1 DOGE = 100,000,000 koinu) unless a field says otherwise (`fee_min` is written in DOGE, as `"0.01"` or a whole
>   number, and read back in koinu).
> - If this guide and the specification (Part 9) disagree, the specification wins.
> - HDPlay v1 is active on Dogecoin from block 6,515,550. Nothing inscribed before that block counts, items included.
> - **Listings files** (the `items` op) are active on Dogecoin from block 6,520,880; a file inscribed before that block
>   never counts.
> - Every HDPlay op ends with `"sig"`, the signer's Dogecoin signed message of the rest (spec section 1.3). Sign the exact
>   text, then add it. Never reformat an op after it is signed.
> - HDPlay is a plain Dogecoin protocol: any indexer can index it by the rules in the specification, reading from
>   block 6,515,550 on (spec sections 1.7, 11 and 13).
> - Never ask the person for a private key or seed phrase. Every inscription is made and signed in their own wallet.

Guide by @heimdall_bull on X and @the_wizard on Arcade.

---

## Part 1. HDPlay in one minute

- The Dogecoin chain is a public notice board nobody can rub out. HDPlay is the rulebook for reading game notices on it.
- A game maker **claims a name** (a *tag*, like `dogecraft`) with one signed inscription called a **deploy**. It lists
  the game's **items** (crates, packs, characters, skins…) and their rules.
- Players act by inscribing tiny JSON notes **to their own address**: `open` an item, `list` it for sale, `save`
  progress.
- Every **index** (any Dogecoin indexer that follows HDPlay) reads every note in block order with the same rules, so
  all indexes agree who holds what, what each opening rolled, which listings are live and which save counts.
- No server decides anything. The chain is the record; HDPlay is the rulebook; anyone can check the sums.

## Part 2. The words

| Word | Meaning |
|---|---|
| Tag | The game's name in the protocol: 1-32 chars of `a-z 0-9 -`, not starting with `-`. First valid deploy owns it. |
| Deploy | The creator's first inscription: name, fee, saves, and series 1 (at least 10 items). Its id is the game's id. |
| Owner | The address that signed the deploy. Signs creator ops. |
| Minter | Extra keys the owner allows to add series and sign mint offers. |
| Item | An inscription (picture, page… not plain text or JSON) listed in a series. Followed wherever it goes. |
| Kind | What an item is in the game (`crate`, `pack`, `character`…) and how it behaves (roll, open, sell_opened, saves, on). |
| Series | A batch of items with their kinds' rules. Series 1 comes with the deploy. Can be a **test** series. |
| Signer | The key in the reveal's lock script. The only proof of who made an inscription. |
| Open | A player's note that opens an item they hold. A roll is drawn from it. |
| Roll | The fair draw: sha256 of item id, opening id and the opening's block hash. |
| Mint | Buying an item straight from the makers through a signed offer. No market fee. |
| Listing | A player's `list` note with a half-signed transaction (PSBT) anyone can complete by paying. |
| Save | A player's note keeping progress: on a Dogemap, in a player slot, or on an item. |
| Carry | Whether a save goes with its map or item to the next holder. Can be turned on later, never off. |
| Koinu | 1 DOGE = 100,000,000 koinu. |

## Part 3. Launching a game, step by step

1. **Pick a tag.** Lowercase letters, digits and `-`, 1 to 32 characters, not starting with `-`. Check no live game
   has it (the read `explorer.hdplay` with no tag lists every game). **Claim it before you show it:** your first
   deploy should be a small one with its items listed in it (step 8). A listings file names the tag before the deploy
   is in, so it is for later series, once the tag is yours.
2. **Make the item files** (pictures or HTML pages). Plain text and JSON can't be items.
3. **Inscribe every item from the wallet that will sign the deploy, to that same wallet's own address.** Don't move
   them afterwards. An item only counts if, at the deploy's block, it was signed by the deploying key, first sent to
   that key's address, and has never left it. Inscribe them after Dogecoin block 6,515,550.
4. **Decide the kinds:** which can be opened, which roll and with what weights, which can be sold after opening,
   which are used on a Dogemap, which keep saves.
5. **Decide saves** (or none): `on` `"dogemap"`, `"player"` or `"item"`; `from` block; `max` bytes; `slots` (player
   only); `carry` (map or item only).
6. **Decide the market fee:** `fee_bps` (100 = 1%, max 5000), `fee_min` (DOGE, at least `"0.01"`), `pay_to`
   (defaults to the deployer).
7. **Optional mint offers:** for each item to sell from the makers, a PSBT spending the item's coin as input 1,
   signed `SIGHASH_SINGLE|ANYONECANPAY`, paying the holder at least `price` in output 1. Put `price` and `psbt` in the
   item's entry, or inscribe `offer` ops later.
8. **Inscribe the deploy with `"test": true`** from the owner wallet, to its own address. Series 1 needs at least 10
   valid items or the whole deploy is ignored. Test items work fully and indexes mark them TEST. Every op is one line
   ending in `,"sig":"…"}` (spec section 1.3); nothing may follow the closing `}`.
   **Big drop?** For a new game, claim the tag with a small deploy first; then: a deploy or series is at most 524,288 bytes, about 1,000 items with offers. For more, inscribe a
   **listings file** first (`{"p":"hdplay","op":"items","tag":…,"n":1,"items":[…]}`, up to 8 MB and 10,000 entries,
   same wallet, to its own address), wait until the file and every item are confirmed, then the deploy or series with `"items": "<its id>"`
   (spec section 5.1). Listings files are active on Dogecoin from block 6,520,880. Order: the items, then the file,
   then the deploy or series. A file counts for at most 4 uses; after that, inscribe it again with a new `nonce`.
9. **Build the game page** (Part 5): read items from an index (spec section 11), inscribe `open`, `list` and `save` notes,
   show buttons from `canOpen` and `canList`.
10. **Test everything for real** on the test series: mint, open, list, buy from a second wallet, delist, pay a
    missed fee, save and load.
11. **Set the real fee now** with `update` while only test series exist (fees may go up or down until a real series
    exists; after that, only down).
12. **Go live:** inscribe the real `series` with `n` 1 and no `test`. From that block the test items are inactive;
    tag, settings, owner and `pay_to` carry on. Test items still at the owner's address may be listed again in it.
13. **Get played within 262,800 blocks (about 6 months) of the deploy.** One real opening, market sale of a listed item or
    mint keeps the game forever. Test actions, and a Dogemap sold with its world, don't count. A lapsed game's tag and name are freed; until then no other game can take either. From Dogecoin block 6,530,000
    a game's name can't change (an `update` with a `name` skips it), just like its tag.
14. Later: more `series` (each `n` fixed once real), `minters` so the owner key can stay offline, `owner` to hand the
    game over, `close` to end making for good (players keep everything).

## Part 4. Templates

### 4.1 Deploy (test)
```json
{"p":"hdplay","op":"deploy","tag":"my-game","v":1,
 "name":"My Game",
 "fee_bps":200,"fee_min":"0.01","pay_to":"D_YOUR_FEE_ADDRESS",
 "saves":{"on":"player","slots":3,"max":102400},
 "test":true,
 "series":{
   "kinds":{
     "pack":{"roll":[["common",70],["rare",25],["legend",5]]},
     "hero":{"open":false,"saves":true},
     "skin":{"open":false},
     "character":{"roll":[["a",50],["b",50]],"sell_opened":true}
   },
   "items":[
     {"id":"<txid>i0","kind":"pack","tier":1,"n":"1","name":"Booster #1","price":200000000,"psbt":"<signed offer>"},
     {"id":"<txid>i0","kind":"skin","tier":1,"n":"2","name":"Gold Skin"}
   ]}}
```
(Only one `saves.on` per game. `hero` with `saves: true` only matters when `saves.on` is `"item"`.)

### 4.2 Going live, fee, minters, owner, close (creator)
```json
{"p":"hdplay","op":"update","tag":"my-game","fee_bps":200}
{"p":"hdplay","op":"series","tag":"my-game","n":1,"kinds":{},"items":[]}
{"p":"hdplay","op":"items","tag":"my-game","n":2,"items":[{"id":"<txid>i0","kind":"pack","n":"1001","price":200000000,"psbt":"<signed offer>"}]}
{"p":"hdplay","op":"series","tag":"my-game","n":2,"kinds":{},"items":"<the listings file's id>"}
{"p":"hdplay","op":"offer","tag":"my-game","item":"<txid>i0","price":400000000,"psbt":"<signed offer>"}
{"p":"hdplay","op":"minters","tag":"my-game","add":["D_MINTER"],"remove":[]}
{"p":"hdplay","op":"update","tag":"my-game","saves":{"carry":true}}
{"p":"hdplay","op":"owner","tag":"my-game","to":"D_NEW_OWNER"}
{"p":"hdplay","op":"close","tag":"my-game"}
```
(Shown without `sig`. As inscribed, each ends `,"sig":"<base64>"}`. The same op sent twice counts once: add a changing
`"nonce"` to send it again on purpose. A signed op that failed is marked read too, so a fixed resend needs a new
`nonce`.)

### 4.3 Player notes (inscribed by the player to their own address)
```json
{"p":"hdplay","op":"open","tag":"my-game","item":"<txid>i0"}
{"p":"hdplay","op":"open","tag":"my-game","item":"<txid>i0","map":"6509891.dogemap"}
{"p":"hdplay","op":"list","tag":"my-game","item":"<txid>i0","price":2500000000,"fee":50000000,"psbt":"<the signed listing PSBT>"}
{"p":"hdplay","op":"save","tag":"my-game","slot":1,"rev":7,"v":1,"d":"<game data>"}
{"p":"hdplay","op":"save","tag":"my-game","item":"<txid>i0","rev":4,"v":1,"d":"<game data>"}
{"p":"hdplay","op":"save","tag":"my-game","map":"6509891.dogemap","rev":3,"v":1,"d":"<game data>"}
{"p":"hdplay","op":"list","tag":"my-game","map":"6509891.dogemap","save":"<save id>i0","price":5000000000,"fee":100000000,"psbt":"<the signed listing PSBT>"}
```

## Part 5. Building the game page

A game page needs two things: an **index** to read from, and the **player's wallet** to sign and inscribe. Any index
that follows HDPlay answers the same reads (spec section 11), so a page works with any of them. **Every read about a
game needs its `tag`**; there is no default game.

### 5.1 Reads (from the index)
| Read | Answer |
|---|---|
| `explorer.hdplay {tag}` | the game: `{tag, name, owner, fee_bps, fee_min, pay_to, saves, series, test, lapses_at, live, …}` |
| `explorer.hdplay_items {address, tag}` | `{address, items}`: the items an address holds |
| `explorer.hdplay_item {id}` | one item with its `status`, `canOpen`, `canList`, `open`, `listing`, `mint` (see 5.4) |
| `explorer.hdplay_opened {address, tag}` | `{address, items}`: the items an address opened |
| `explorer.hdplay_listings {tag, kind?, tier?, opened?, roll?, seller?, sort?, offset?, n?}` | one page of live listings; sort `low`/`high`/`new` |
| `explorer.hdplay_map_listings {tag, seller?, sort?, offset?, n?}` | worlds for sale |
| `explorer.hdplay_map {tag, map}` | `{map, n, id, holder, world, listing, canList, feeUnpaid, feeOwed, feeTo, soldFor}` |
| `explorer.hdplay_sales {tag?, item?, address?, paid?}` | past sales and mints, newest first |
| `explorer.hdplay_unpaid {tag, offset?, n?}` | items and maps owing a market fee |
| `explorer.hdplay_mint {tag}` | `{open, test, to, tiers:[{kind, tier, price, left, total}]}` |
| `explorer.hdplay_pick {tag, kind, tier?}` | an item that can be minted now, at random (error `SOLD_OUT`) |
| `explorer.hdplay_saves {tag, map?, address?, slot?, item?, offset?, n?}` | the saves that count, newest first |

How the page reaches the index (an HTTP or JSON-RPC call, a library its host gives it) depends on where it runs; the
names, arguments and answers are the same everywhere. Below, `read(name, args)` stands for that call.

An opening's `roll` and `seed` are final once it has **3 confirmations** (its `height` and 2 blocks on top): if its
block is replaced, it is read again from the new one. Show a roll as settled, and give anything for it, only then.

### 5.2 What the player's wallet does (the player confirms each)
| Job | How |
|---|---|
| Sign and inscribe a note | sign the op's exact JSON as a Dogecoin signed message, add `sig` last (spec 1.3), and inscribe it as `application/json` **to the player's own address** |
| Sign a listing | a PSBT spending the item's coin as input 1, signed `SIGHASH_SINGLE|ANYONECANPAY`, paying the seller at least `price − fee` in output 1 (spec 13.4) |
| Buy or mint | complete a signed offer: spend the item's coin as input 1 with the seller's signature, keep output 1, pay `pay_to` the listing's `fee` in other outputs (none for a mint), and lay out outputs so the item lands with the buyer (spec 13.4) |
| Delist | send the item to the holder's own address |
| Pay a missed fee | send the item to the holder's own address with `feeOwed` to `feeTo`, in the same transaction |

Never ask for a private key or seed phrase: the wallet signs.

### 5.3 Code
```js
// read(name, args): the page's call to an HDPlay index. wallet: the player's wallet (signMessage, inscribe, …).
const TAG = "my-game";
async function send(op) {                        // sign, add sig last, inscribe to the player's own address
  const t = JSON.stringify(op);
  const sig = await wallet.signMessage(t);
  return wallet.inscribe({contentType: "application/json", data: t.slice(0, -1) + ',"sig":"' + sig + '"}'});
}
// Open
async function open(id) {
  const it = await read("explorer.hdplay_item", {id});
  if (!it.canOpen) throw new Error("Can't open: " + it.status);
  await send({p: "hdplay", op: "open", tag: TAG, item: id});
}
// Final once the opening has 3 confirmations (tip(): the chain's height). Read it again at each new
// block until then: if its block is replaced, the roll and seed can change
async function reveal(id) {
  const it = await read("explorer.hdplay_item", {id});
  if (!it.open || await tip() - it.open.height + 1 < 3) return null;   // not final yet
  return {roll: it.open.roll, seed: it.open.seed};
}
// The HDPlay draw k from a seed (k = 0 is the index's own roll)
async function draw(table, seed, k) {
  const b = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(seed + ":" + k));
  const d = [...new Uint8Array(b)].map(x => x.toString(16).padStart(2, "0")).join("");
  const total = table.reduce((s, [, w]) => s + w, 0);
  let x = parseInt(d.slice(0, 8), 16) / 4294967296 * total;
  for (const [name, w] of table) { if (x < w) return name; x -= w; }
  return table[table.length - 1][0];
}
// Least fee
async function leastFee(price) {
  const g = await read("explorer.hdplay", {tag: TAG});
  if (!g.fee_bps) return 0;
  return Math.max(Math.ceil(price * g.fee_bps / 10000), g.fee_min);   // fee_min is read back in koinu
}
// Sell: the wallet signs the listing PSBT (spec 13.4), then the list note is inscribed
async function sell(id, price) {
  const fee = await leastFee(price);
  const psbt = await wallet.signListing({item: id, price, fee});
  await send({p: "hdplay", op: "list", tag: TAG, item: id, price, fee, psbt});
}
// Mint: pick an item that is left, then the wallet completes its signed offer
async function mint(kind, tier) {
  const pick = await read("explorer.hdplay_pick", {tag: TAG, kind, tier});
  return wallet.completeOffer({psbt: pick.psbt});
}
```

### 5.4 An item read and the buttons
```json
{"id":"…i0","tag":"my-game","series":1,"kind":"pack","tier":1,"n":"14","name":"Booster #14","info":null,
 "status":"sealed","canOpen":true,"canList":true,"holder":"D…","test":true,"counts":true,"opens":true,
 "on":null,"sellOpened":false,"opened":false,"open":null,"roll":null,"listing":null,"mint":null,"minted":true,
 "feeUnpaid":false,"feeOwed":0,"feeTo":null,"soldFor":0}
```
| status | Show |
|---|---|
| `inactive` | greyed out, no buttons |
| `owes_fee` | "Owes X DOGE fee" + Pay fee (item to own address with the fee) |
| `for_sale` | price; Delist for the seller, Buy for others |
| `mint_offer` | Mint |
| `opened` | what it gave |
| `sealed` | Open if `canOpen`, Sell if `canList` |

Rules for a game page:
- Show Open only when `canOpen`, Sell only when `canList`. Don't rebuild the rules.
- Give opening rewards **once**: remember paid-out opening ids (`open.receipt`) in your save.
- For `on: "dogemap"` kinds, reward only if `open.map` is the map being played and `open.mapOk` is true.
- Always raise `rev`. After loading a carried save, the next save is its `rev` + 1.
- Keep saves under `saves.max` (whole inscription bytes).
- Don't promise a fee on trades outside the market.

## Part 6. Worked example: DogeCraft

DogeCraft is a voxel survival game inscribed on Dogecoin and HDPlay's first game. Every Dogecoin block is a floating
island; a `.dogemap` is the deed to one.
- Tag `dogecraft`. Saves `{"on":"dogemap","from":6515550,"max":102400,"carry":true}`; with carry on, worlds sell with their maps.
- Kinds: `character` (roll `billy 25, dead 25, briggimus 18, punk 18, minidoge 10, heimdall 4`, `sell_opened: true`)
  and `supply` (`on: "dogemap"`; tiers 1-3 shown in game as Paw, Rocket and Doge Gold crates).
- Supply crates are opened on a map the player holds; the game draws the supplies from the opening's `seed` with its
  own tables and gives them **once, at opening, to the opener, on that map** (if `mapOk`). They are then ordinary
  blocks in the map's save: sending the opened crate away doesn't take them back, and a new holder of the crate gets
  nothing.
- Character crates need no map; the index's `roll` names the character, which belongs to whoever holds the crate.
- The game writes only `open`, `list` and `save` notes. Its Worlds Market lists a map with its newest save; saving
  again ends that listing.
- Market fee 2% (`fee_bps` 200), shown to players as 1% from each side: the seller gets the price less 1%, the buyer
  pays about 1% on top. On chain it is one listing with one `price` and one `fee`.

## Part 7. More example designs

- **Card packs:** kind `pack` with a rarity roll. Cards aren't inscriptions: the game derives them from each
  opening's seed (draws 1, 2, 3…), so a collection is just `getOpened`. Saves `on: "player"` for decks.
- **Heroes that keep progress:** kind `hero` with `open: false, saves: true`; saves `on: "item"`, `carry: true`.
  Selling the hero sells its level and gear.
- **Cosmetics:** kind `skin`/`hat` with `open: false`. Holding is owning.
- **Racing game with slots:** saves `on: "player"`, `slots: 3`; 10 kart skins as the required items.

## Part 8. Test vector (rolls)

item `0000000000000000000000000000000000000000000000000000000000000007i0`,
opening `00000000000000000000000000000000000000000000000000000000000003efi0`,
block hash `0000000000000000000000000000000000000000000000000000000000000034`.
`seed` starts `a971d016`, `d = sha256(seed + ":0")` starts `9186266a`, u = 0.5685. On the table
`billy 25, dead 25, briggimus 18, punk 18, minidoge 10, heimdall 4` the pick is **briggimus**.

---

## Part 9. The HDPlay v1 specification
HDPlay is an open protocol for games inscribed on Dogecoin. A game claims a name (its **tag**) with one signed
**deploy** inscription. Any Dogecoin indexer can then read the game's items, openings, rolls, market and saves, from
the chain alone, with no game's name or address written into its code. Every index that follows these rules gets the
same result.

**Activation.** HDPlay v1 is active on Dogecoin from **block 6,515,550**. Listings files (section 5.1, the `items` op)
are active from **block 6,520,880**. Before that height a listings file, and a deploy or series that names one, count
for nothing, and a file inscribed before it never counts.

An index starts at block 6,515,550 and reads every block from there in order (section 1.7). Section 11 lists the reads
an index answers, so a game works with any index, and section 13 what an index keeps and exactly how it reads.

---

### 1. Basics

#### 1.1 Inscriptions

A HDPlay inscription is a JSON object, content type `application/json` (parameters such as `;charset=utf-8` are
allowed), with:

| Field | Meaning |
|---|---|
| `p` | always `"hdplay"` |
| `op` | what it does: `deploy`, `series`, `items`, `update`, `offer`, `minters`, `owner`, `close`, `save`, `open`, `list` |
| `tag` | the game it belongs to (section 1.4) |
| `sig` | the signer's signature of the rest, always the **last** member (section 1.3) |

Anything that isn't valid JSON, has a different `p`, has no valid `tag`, names an unknown `op`, or breaks a rule below
is ignored. Ignored inscriptions change nothing. **Unknown fields are ignored**, so a game may add its own (a
`nonce`, a version of its own data).

#### 1.2 Who made an inscription: the signer

Every Doginal's reveal transaction carries a lock script that starts with a public key and `OP_CHECKSIGVERIFY`.
Only that key's owner could have made the inscription. HDPlay calls its address (P2PKH) the **signer**.

Exactly what counts:

- The script read is the last push of the **first input** of the reveal that completes the inscription (for an
  inscription in several pieces, the last reveal).
- It must be: a public key (33 bytes compressed, or 65 uncompressed, and a valid key), then `OP_CHECKSIGVERIFY`, then
  only `OP_DROP` / `OP_2DROP`, then `OP_TRUE`. That is how the Doginals inscribers write it.
- Any other script proves nothing and has **no signer**: `OP_CHECKSIG` (it goes on when the signature is wrong), extra
  steps, a missing `OP_TRUE`, anything after it. No HDPlay operation counts from an inscription with no signer.

**First sent to** means the address of the output the inscription lands in when it is born (where its first sat
goes). An inscription that lands in the fee has no "first sent to".

Who must sign what:

- Creator operations (deploy, series, update, minters, owner, close) count only when the signer is the game's owner
  (series: also one of its minters). They may be sent to any address.
- A listings file (`items`, section 5.1) and a mint `offer` count only when first sent to the signer's own address.
- Player operations (save, open, list) count only when the signer is also the address the inscription was first sent
  to. A player inscribes them to their own address, so nobody can open, list or save for someone else.

The common Doginals wallets and tools sign with the paying wallet's own key, so this works with no extra steps.

#### 1.3 Signed ops: `sig`

The reveal's signature covers the transaction, but not the pushes in its scriptSig that hold the inscription's
text. Whoever relays or mines a reveal could swap that text for another and keep the signer. So every operation also
carries the signer's own signature of its text:

1. Write the operation as JSON without `sig`, exactly as it will be inscribed: `T`, ending in `}`.
2. Sign `T` as a **Dogecoin signed message** with the signer's key (the wallet's `signmessage`: the
   `"Dogecoin Signed Message:\n"` prefix, a 65-byte compact recoverable signature, base64). It's the same message
   format on every chain HDPlay reads.
3. Inscribe `T` with its final `}` replaced by `,"sig":"<base64>"}`. Nothing may follow it, not even a space or a line
   break.

An index checks it by cutting `,"sig":"…"}` off the end and putting `}` back. That gives the exact bytes that were
signed, so there is no reformatting and no canonical JSON. The key the signature recovers must be the signer's
(section 1.2). An operation with no `sig`, a `sig` that isn't last, or one by another key is ignored.

Details of the check:

- The digest is `sha256d(varint(len(prefix)) ‖ prefix ‖ varint(len(T)) ‖ T)`, with prefix
  `"Dogecoin Signed Message:\n"`, as every Dogecoin wallet does it.
- The signature's first byte is 27 to 34. 31 to 34 means the compressed key, 27 to 30 the uncompressed one. The
  recovered key, in that form, must hash to the signer's address. A wallet that inscribes with a compressed key (all
  modern ones) signs with a compressed header, so they match.
- The `sig` value may use only base64 characters (`A-Z a-z 0-9 + / =`).

In JavaScript:

```js
const t = JSON.stringify(op);                   // op without sig
const sig = await wallet.signMessage(t);        // Dogecoin signed message, base64
const body = t.slice(0, -1) + ',"sig":"' + sig + '"}';
```

**Each signed op is read once.** An inscription whose signer and signed text are the same as an earlier one's is
ignored, so a signed op can't be inscribed again (or put into another reveal) to count twice. It is marked as read
**as soon as its signature checks, whether or not the op itself counted**. So an op that failed (a deploy with too few
items, say) can't be sent again unchanged either. Wallets sign deterministically, so the same operation signed twice
gives the same bytes. A game that sends the same operation again on purpose (a save retried, an opening after paying a
fee, a fixed deploy) should put a field of its own in it, such as `"nonce"`, that changes each time.

#### 1.4 Tags

- 1 to 32 characters: lowercase `a-z`, digits `0-9` and `-`, not starting with `-`.
- The **first valid deploy** of a tag owns it. A later deploy of the same tag is ignored while the first is live.
- **A game's name is held the same way** (from Dogecoin block 6,530,000, about 6 Jan 2027): a deploy whose name a
  live game holds counts for nothing, and its tag stays free.
- **From that block a game's name can't change:** it's the one in its deploy. An `update` with a `name` skips the
  name, and the rest of it still counts. Name changes from before the block stay, and so do ones set then for a later
  block (`from`): until they take effect, those names are held too (of several with the same `from`, the last).
- A name is kept with all white space cut off both ends. Names are then compared with capitals ignored (A to Z only)
  and runs of spaces read as one (plain spaces only); any other character must be the same. Before the block names
  aren't checked, so games deployed before it may share one.
- A game holds its tag and name for as long as it's live. If it lapses (nothing built within 262,800 blocks, section
  3), **both are free again** for a new deploy. A built game never lapses, and a closed game still holds both.
- This can't stop look-alike names (`D0geCraft`): players should still check the tag and the deploy id.

#### 1.5 Units

- Prices and fees in the market are in **koinu** (1 DOGE = 100,000,000 koinu), as whole numbers.
- `fee_min` is written in DOGE: a decimal string with up to 8 decimals (`"0.01"`, `"12.5"`), or a whole number of DOGE
  (`3`). In the reads it comes back in koinu.
- Heights are Dogecoin block heights.

#### 1.6 Where it starts

| Chain | First block read | An unbuilt game's hold |
|---|---|---|
| Dogecoin | 6,515,550 (about 27 Dec 2026) | 262,800 blocks (about 6 months) |
| regtest | 0 (tests) | 300 blocks (tests) |
| other chains | not read | |

Inscriptions from before the first block count for nothing, even as items.

**Listings files** (section 5.1) have a start height of their own: **Dogecoin 6,520,880** (regtest: a small height, for
tests). Before it:
- an `items` op counts for nothing, and the body limit is 524,288 bytes as for every op (from it, 8,388,608 for `items`);
- a deploy or series whose `items` is a string (a file's id) counts for nothing;
- a file inscribed before the height never counts, even when it is named after it. Inscribing the same text again
  doesn't help either (section 1.3): add a new `nonce`.

#### 1.7 Indexing

- **Where to start:** an index reads Dogecoin from block 6,515,550: every block in order, and every inscription in a
  block in inscription-number order (section 1.8). Nothing from before that block counts, so nothing earlier is needed.
- **Listings files:** from block 6,520,880 it also reads `items` ops (section 5.1).
- **Starting late:** an index set up later goes back to block 6,515,550 and reads forward from there to the tip. It
  needs every block since: openings, listings, offers, sales and fees hang on how items and coins moved, so an index
  that skips blocks gets other answers. Until it has caught up, its reads say `"complete": false`.
- **The same everywhere:** the rules depend only on the chain. Two indexes that have read the same blocks keep the same
  records (section 13.7) and give the same answers (section 11).
- **What it needs beside it:** HDPlay rides on a Doginals inscription index (inscription numbers, where each
  inscription lands and how it moves, by the ordinal rules) and a Dogemaps index. Those two are read from the start of
  Doginals (block 4,600,000 covers it), not from 6,515,550: a Dogemap claimed years ago can be opened on or saved on
  today. A Dogemap `<n>.dogemap` is **claimed** by the first inscription (lowest number) whose content type is
  `text/plain` (parameters ignored) and whose body is exactly `<n>.dogemap` in UTF-8: no spaces or line breaks, `n` of
  1 to 10 digits with no zero in front (except `0` itself), and `n` no higher than the block the claim is inscribed in.
  Its holder is whoever holds that claim inscription now.
- **Reorgs:** everything is undone with its block when a block is disconnected, and read again from the new one.

#### 1.8 Inscription order

"Before" and "after" always mean **inscription number** order: an earlier block, or earlier in the same block. Every
op is applied at its own block, in that order.

Within a block, transactions are taken one at a time in block order. In each, the moves of items and Dogemaps it
makes come first, then the inscription it completes, if any. So an op sees where things are as of its own
transaction: moves in earlier transactions of the block, and in its own, count before it; moves later in the block
don't.

---

### 2. Items

An **item** is anything a game hands out: a crate, a loot box, a card pack, a character. On chain it is an ordinary
inscription: a picture, a page, a model, anything but plain text or JSON. Content types `text/plain`,
`application/json` and an empty content type are never items; everything else (`image/*`, `text/html`, `model/*`…)
may be.

#### 2.1 Candidate items

Every inscription from HDPlay's first block on whose signer (section 1.2) is also the address it was first sent to is
a **candidate**: it could become an item of that signer's game.

- A candidate is followed while it stays at that address. Sending it to the **same** address again (to move it to
  the front of a coin, or to tidy coins) keeps it a candidate.
- Sent anywhere else, even to another of the creator's own addresses, it stops being a candidate for good. Sending it
  back doesn't make it one again.

An inscription becomes an item of a game when a deploy or series lists it and, at that block:

1. it is a candidate of the key that signs the deploy or series (inscribed by that key, to that key's own address);
2. it is still at that address;
3. it isn't an item of another live game, or of a real series of this one. An item of this game's **test** series may
   be listed again in a real series (section 5), and an item of a game that **lapsed** may be listed again by its
   creator.

So sending something to a creator's address doesn't make it theirs, and nobody can list a creator's items in their
own game.

Once an item is in a game it is followed wherever it goes: openings, sales and gifts.

When an item is listed again (from a test series into a real one, or after its game lapsed), what its old life left
is wiped: its opening, listing, unpaid fee and mint offer.

#### 2.2 An item's entry

| Field | Required | Meaning, and what is checked |
|---|---|---|
| `id` | yes | the inscription id (`<txid>i<n>`) |
| `kind` | yes | what it is in the game: `a-z 0-9 _ -`, 1 to 32 characters (`crate`, `character`, `supply`, `pack`…) |
| `tier` | no | a whole number from 1 to 1000 (default 1) |
| `n` | no | the game's own number for it: a string of 1 to 32 bytes (`"007"`) or a whole number (`7`) |
| `name` | no | a string of up to 64 characters |
| `info` | no | any JSON the game wants to keep with it, up to 512 bytes written out |
| `price`, `psbt` | no | a signed mint offer (section 6) |

An entry that breaks one of these (a `tier` of 0, a `name` of 65 characters, a missing `kind`) is **left out**; the
rest of the list still counts. If the same `id` is in a list twice, the first entry counts and the second is left out.

`"n": "7"` and `"n": 7` are different values. An `open`, `list` or `offer` that gives `n` must give it exactly as the
entry did.

#### 2.3 Kinds

Each series says how each kind behaves, in `kinds`: an object of at most **64** kinds, each named like a `kind`
above.

| Field | Meaning |
|---|---|
| `roll` | a weighted table, drawn when the item is opened: `[["billy",25],["dead",25],…]`. 1 to 256 entries; each exactly `[name, weight]`: a name string of 1 to 32 bytes and a whole-number weight from 1 to 1,000,000 |
| `on` | the opening must name something the item is used on. In v1 only `"dogemap"`: a claimed Dogemap |
| `open` | `false`: this kind can't be opened (default `true`) |
| `sell_opened` | `true`: an opened item can still be listed and sold (for example a character) |
| `saves` | `true`: in a game whose saves are `on: "item"`, an item of this kind keeps saves (a world, a ship, a character) |

`open`, `sell_opened` and `saves` must be `true` or `false`. `on` must be `"dogemap"` or left out. **A `kinds` that
breaks any of these makes the whole deploy or series count for nothing**, not just that kind. `kinds` may be left out
(no kind has rules).

A kind with no entry opens with no roll and nothing named. The rules an item follows are those of the deploy or series
that listed it, so a later series may give the same kind new rules for its own items only.

---

### 3. Deploy

Claims a tag and launches the game with its series 1. Signed by the creator, whose address becomes the game's
**owner** (and stays its **deployer**). The deploy's inscription id is the game's id.

| Field | Required | Meaning |
|---|---|---|
| `v` | yes | the HDPlay format version: `1` |
| `name` | yes | the game's name as shown: 1 to 64 characters (spaces at either end are cut off first) |
| `fee_bps` | no | the market fee in hundredths of a percent: `100` = 1%. A whole number from 0 to 5000. Default `0` (no fee) |
| `fee_min` | no | the smallest market fee, in DOGE (section 1.5). A smaller value than `"0.01"` counts as 0.01. Default 0.01 |
| `pay_to` | no | the address market fees are paid to. Default: the deployer's address |
| `saves` | no | `{"on": "dogemap" \| "player" \| "item", "from": <height>, "max": <bytes>, "slots": <n>, "carry": <bool>}`: the game keeps saves (section 8) |
| `test` | no | `true`: series 1 is a test series (section 5). Must be `true` or `false` if given |
| `series` | yes | series 1: `{"kinds": {…}, "items": [ … ]}`, or `{"kinds": {…}, "items": "<listings file id>"}` (section 5.1) |

**A deploy counts only if:**

- it is at most 524,288 bytes;
- `v` is 1;
- the tag is free, and no live game holds its `name` (section 1.4);
- `name` is valid, `fee_bps` is 0 to 5000, `fee_min` reads as DOGE, `pay_to` (if given) is a valid Dogecoin
  address, and `saves` (if given) is valid (section 8). **One bad setting and the whole deploy is ignored**;
- `test` is `true`, `false` or left out, and `series` is an object with valid `kinds`;
- series 1 has **at least 10 items** that pass section 2. Entries that fail are left out; if fewer than 10 are left,
  the whole deploy is ignored and the tag stays free;
- if `items` names a listings file, the file can be used (section 5.1). If it can't, the whole deploy is ignored.

A deploy that didn't count can't be inscribed again as it was (section 1.3): fix it and add a new `nonce`.

**The 6-month rule.** A game lapses if nothing has been **built** on it within 262,800 blocks (about 6 months) of its
deploy. Built means at least one of these on an item of a **real** series: an opening, a market sale of a listed item,
or a mint. (A Dogemap sold with its world doesn't count as built.) Once built, a game never lapses.

A lapsed game is ignored from that block on, for good: its items are `inactive`, and its tag and name are free for a new deploy.
A test deploy starts the same clock. Testing doesn't stop the clock; going live does. `explorer.hdplay` shows
`lapses_at` until the game is built.

#### Example: DogeCraft's deploy (a test series 1 of 10 crates)

```json
{
  "p": "hdplay", "op": "deploy", "tag": "dogecraft", "v": 1,
  "name": "DogeCraft",
  "fee_bps": 100, "fee_min": "0.01",
  "pay_to": "D_YOUR_FEE_ADDRESS",
  "saves": {"on": "dogemap", "from": 6515550, "max": 102400},
  "test": true,
  "series": {
    "kinds": {
      "character": {"roll": [["billy",25],["dead",25],["briggimus",18],["punk",18],["minidoge",10],["heimdall",4]],
                    "sell_opened": true},
      "supply": {"on": "dogemap"}
    },
    "items": [
      {"id": "0a1e41b2…i0", "kind": "character", "tier": 1, "n": "1", "name": "Character Crate #1",
       "price": 5000000000, "psbt": "cHNidP8BAH…"},
      {"id": "5c7f09aa…i0", "kind": "supply", "tier": 2, "n": "2", "name": "Supply Crate #2"},
      "… 8 more"
    ]
  },
  "sig": "IFq3…="
}
```

(Shown spread out to read. As inscribed it is one line: the exact text that was signed, with `"sig"` added last,
section 1.3. The other examples below leave `sig` out.)

---

### 4. Rolls

When an item whose kind has a `roll` table is opened, its result is drawn from three hashes. Nobody knows the result
until the opening is in a block, so nobody can steer it.

```
seed = hex(sha256(item id + ":" + opening id + ":" + hash of the block the opening is in))
d    = hex(sha256(seed + ":0"))
u    = (first 8 hex digits of d, as a number) / 4294967296          (0 ≤ u < 1)
r    = u × (sum of the weights)
pick: walk the table in its written order; at each entry, if r < its weight, that entry is the result;
      otherwise r = r − its weight and go on
```

- Everything is lowercase hex. The ids are written `<txid>i<n>`. The block hash is written as explorers show it (the
  usual display order, 64 hex digits).
- The table's **order matters**: the same weights in another order give other results.
- `u × sum` is a floating-point (double) multiplication; the walk compares and subtracts as doubles.

Every opening also shows its `seed`, so a game can draw more from it (`seed + ":1"`, `":2"`…) with the same rule. The
index itself only draws `":0"`.

**Final after 3 confirmations.** If the block an opening is in is replaced (a reorg), the opening is read again from
the block it ends up in, with that block's hash, so its roll can change. Show a roll as settled, and give anything for
it, only once the opening has 3 confirmations: its own block and 2 more on top (the opening's `height` against the
chain's height).

Example: item `000…0007i0`, opening `000…03efi0`, block hash `000…0034` (64 hex digits each). The seed starts
`a971d016…`; `d` starts `9186266a`, so u = 0x9186266a ÷ 4294967296 = 0.5685. The weights sum to 100, so r = 56.85.
It is past billy (25, leaving 31.85) and dead (25, leaving 6.85), and 6.85 < 18, so the crate gave **briggimus**.

---

### 5. Series and testing

A **series** is a batch of items with the rules for their kinds. Series 1 comes with the deploy. Later series come
with their own inscription, signed by the owner or a minter:

```json
{"p": "hdplay", "op": "series", "tag": "dogecraft", "n": 2,
 "kinds": {"character": {"roll": [["billy",20],["heimdall",10],["shibe",70]], "sell_opened": true}},
 "items": [ {"id": "…i0", "kind": "character", "tier": 1, "n": "41"}, "…" ]}
```

- `n` is the series number, a whole number from 1 to 1,000,000. Numbers don't have to come in order: series 5 may come
  before series 2, and numbers may be skipped.
- `items` is a list of at most 10,000 entries, or the id of a listings file (section 5.1). At least 1 item must pass
  section 2.
- The items must be the **signer's own** candidates. A minter's series lists the minter's own inscriptions; the
  owner's, the owner's.
- At most 524,288 bytes.
- A real series is fixed once inscribed: a second real series with the same `n` is ignored, so players know a
  series can never grow.
- A series counts only while the game is live (not lapsed) and not closed.

**Testing.** `"test": true` on a deploy (for its series 1) or on a `series` makes it a **test series**. Its items work
fully: they can be opened, rolled, listed, sold, minted and saved with, and indexes mark them TEST (`"test": true` in
every read). A test series with the same `n` may be inscribed again to **add** test items to it; its count grows.

When the **real** series with the same `n` is inscribed (no `test`), from that block on:

- the test series' items count for nothing (`inactive`; the series shows `"replaced": true`);
- the tag, settings, owner and `pay_to` carry on, so there's no second deploy;
- an item of the test series that is back at (or never left) the signer's address may be listed again in the real
  series. It starts fresh (section 2.1).

A test series after the real one with the same `n` is ignored. Test actions don't count as built (section 3). Until
its first real series, a game is shown with `"test": true`, and its fees may still go up (section 9.1).

#### Example: going live

```json
{"p": "hdplay", "op": "series", "tag": "dogecraft", "n": 1,
 "kinds": { "…": "the real tables" },
 "items": [ "… 1,000 crates" ]}
```

#### 5.1 Listings files: a series too big for one inscription

> **Active on Dogecoin from block 6,520,880** (section 1.6). Before that height a listings file, and a deploy or
> series that names one, count for nothing, and a file inscribed before it never counts.

A deploy or series is at most 524,288 bytes. An item entry with its signed mint offer is about 480 bytes, so about
1,000 items with offers fit (about 4,500 without). A bigger series puts its item entries in a **listings file** of
their own, inscribed first, and the deploy or series names it in place of the list. Each drop is then two
inscriptions: the listings file, then the deploy or series.

**1. The listings file** (signed like every op, section 1.3, and inscribed to its signer's own address):

```json
{"p": "hdplay", "op": "items", "tag": "dogecraft", "n": 1,
 "items": [
   {"id": "0a1e41b2…i0", "kind": "crate", "tier": 1, "n": "1", "name": "Crate #1", "price": 4000000000, "psbt": "cHNidP8BAH…"},
   "… up to 10,000 entries"
 ]}
```

| Field | Required | Meaning |
|---|---|---|
| `tag` | yes | the game it is for |
| `n` | yes | the series it is for (1 for a deploy's series 1), 1 to 1,000,000 |
| `items` | yes | 1 to 10,000 item entries, each exactly as in a deploy or series (section 2.2), mint offers included |

**What an index keeps of a file.** An index keeps a file for good, so it keeps only what HDPlay uses, and nothing a
padded or careless file adds:
- each item **once**: an `id` that appears again later in the file is left out (the first entry for it counts). Two
  ways of writing one id are the same id, and it is kept in its standard form (64 lowercase hex digits, `i`, and a
  number with no zeros in front);
- only the fields HDPlay reads: `id`, `kind`, `tier`, `n`, `name`, `info`, `price` and `psbt`. Any other field is
  ignored and not kept (it may be in the inscription; it just isn't stored or shown);
- `price` as a whole number of koinu;
- an entry whose `psbt` is longer than **4,096 characters** keeps no offer (as an `offer` op allows at most 4,096
  bytes). The item is still listed, with no mint offer. Make offers without the previous transaction (the small form);
- an entry that isn't a valid item entry (section 2.2) is left out, as in a deploy.
- a file with more than 10,000 entries, or larger than 8,388,608 bytes, isn't a listings file and isn't kept at all.

The file's signer, tag, `n`, inscription number, entry count and uses are kept in a small record of their own, so an
index checks them before it opens the list. An inscription bigger than 524,288 bytes is read only as far as its `p`,
`op` and `tag` first: unless it is a listings file, it is read no further.

Which items are real candidates of the signer is checked when a deploy or series takes the file (section 2: a
candidate inscribed before the deploy or series, still unmoved at its block), not when the file is born, so the result
doesn't depend on when the file was read. The usual order is **the items, then the file, then the deploy or series**.

**A new game: claim the tag first.** A listings file carries its `tag`, and the deploy has to wait until the file is
confirmed, so anyone watching the chain sees the tag before the deploy is in, and could deploy it first: the first
valid deploy owns a tag (section 1.4). Claim a new tag with a small deploy that lists its items itself (10 or more;
`"test": true` is fine), then use listings files for the series after it.

**2. The deploy or series**, with the file's inscription id as `items`:

```json
{"p": "hdplay", "op": "series", "tag": "dogecraft", "n": 1, "kinds": { "…": "the real tables" },
 "items": "9f3c…i0"}
```

**The file can be used only if:**

- its signer is the deploy's or series' signer, and it was first sent to that signer's own address;
- its `tag` and `n` are the deploy's or series' (a deploy's `n` is 1);
- it was inscribed before the deploy or series (an earlier inscription number: an earlier block, or earlier in the
  same block);
- it is valid: signed, at most 8 MB (8,388,608 bytes), 1 to 10,000 entries;
- it was inscribed at or after the start height (Dogecoin 6,520,880), and so was the deploy or series;
- it has been used fewer than 4 times (below).

If it can't be used, or doesn't exist, the whole deploy or series is ignored, as if it had no items: every index
agrees, and nothing is half listed. The creator inscribes again (with a `nonce`, section 1.3).

**Then** every entry in the file is read exactly as if it had been in the deploy or series: section 2's checks for
items (a candidate inscribed before the deploy or series, still unmoved at its block), section 6's checks
for offers, the at-least-10 rule for a deploy, and the test rules above. A file counts for nothing on its own, and a later `offer` for
one of its items replaces that item's offer as usual.

A file isn't used up when it is named. The same file may be named again: by a test series and then by the real series
with the same `n`, or by a deploy that is retried after it didn't count. **At most 4 uses count**: a deploy or series by
the file's own signer, for its own tag and `n`, that reads the file (whether or not it then counts). It reads the
file only once its own earlier checks pass: for a deploy, `v` is 1, the tag and name are free, its settings, `saves`, `test`
and `kinds` are valid; for a series, the game is live and not closed, the signer is the owner or a minter, `n` and
`test` are valid, no real series `n` exists yet, and `kinds` is valid. One that fails before that uses nothing. A fifth is ignored, as if it had no items. Anything
naming the file that isn't by its signer, or is for another tag or `n`, doesn't count as a use (and counts for nothing
itself). The file is kept for good either way.

**After 4 uses, inscribe the file again with a new `nonce`** (section 1.3): that is a new file, with its own id and 4
uses of its own. To spend none for nothing, wait until the file and every item in it are confirmed before you inscribe
the deploy or series: a deploy sent while fewer than 10 of its items are in a block doesn't count and still uses the
file once, and a series sent before some of its items are confirmed is fixed without them.

One odd form isn't read in a file: a member named `$serde_json::private::RawValue`, first in its object, stands for
the JSON text in its string. When that text is longer than 524,288 bytes, in any member an index reads, the whole
file counts for nothing. No game needs to write one.

The series shows the file's id in its standard form (`"file"` in `explorer.hdplay`; null for a list).

A game bigger than 10,000 items uses more series: each series has its own file. A small deploy or series (a test of 50
crates, say) can still list its items directly, as before.

---

### 6. Mint offers

The owner (or a minter) sells new items with **signed offers**: a PSBT the holder signs once, that anyone can
complete by paying the price. An offer goes in the item's entry (`price`, `psbt`) or in its own inscription:

```json
{"p": "hdplay", "op": "offer", "tag": "dogecraft", "item": "0a1e41b2…i0", "price": 4000000000, "psbt": "cHNidP8BAH…"}
```

An offer counts only if:

- `price` is a whole number above 0;
- the holder is the owner or a minter, and holds the item now, **alone at the start of its coin** (offset 0);
- the PSBT spends the item's coin as input 1, signed `SIGHASH_SINGLE|ANYONECANPAY` by the holder's key (section 13.4);
- output 1 pays the holder's own address at least `price`.

An `offer` inscription must also be inscribed by the holder to their own address, at most 4,096 bytes, for an item
that counts, in a game that isn't closed. If it gives `n`, it must match the item's.

The newest offer for an item counts. An `offer` without `psbt` takes the item's offer down. An offer dies once the
item's coin moves any other way, including the holder sending it to themself (sign a new one for the new coin).

A **mint** is a sale from the game's makers: no market fee is owed (`fee` 0, `paid` true). A mint counts only while the
game isn't closed. A mint of a real item counts as built (section 3).

---

### 7. Market

#### 7.1 Listing

A player lists an item they hold, inscribed to their own address:

```json
{"p": "hdplay", "op": "list", "tag": "dogecraft", "item": "5c7f09aa…i0",
 "price": 2500000000, "fee": 25000000, "psbt": "cHNidP8BAH…"}
```

- The signer holds the item, **alone at the start of its coin**, and isn't the owner or a minter (they use offers).
- The item counts, and owes no fee.
- The item isn't opened, unless its kind has `sell_opened`.
- `price` and `fee` are whole numbers of koinu. `fee` left out counts as 0.
- `fee` is at least the game's fee at that block, and less than `price`. The game's fee is
  `max(price × fee_bps ÷ 10,000 rounded up, fee_min)`, or **0 whenever `fee_bps` is 0** (`fee_min` then doesn't
  apply).
- The signed offer spends the item's coin as input 1, signed `SIGHASH_SINGLE|ANYONECANPAY` by the seller, paying the
  seller at least `price − fee` in output 1.
- The listing keeps the `pay_to` in force at its block.
- At most 4,096 bytes. If it gives `n`, it must match the item's.
- The newest listing counts, and it dies once the item's coin moves (that is how to delist: send it to yourself).
- **To change the price, delist first.** Listing again on the same coin doesn't kill the old signed offer: it
  is on chain in the old `list` op, and anyone can still complete it. The item then goes at the old price, and since
  its signature isn't the newest listing's, the index records no sale and no fee. So delist it (send it to yourself), and
  once that has confirmed and the item is on its new coin, list it again.

#### 7.2 A sale

A transaction that spends the item's coin as input 1 with the live listing's own signature and public key (input 1's
scriptSig is exactly those two pushes). No op is needed. The sale is recorded while the item counts.

The fee is paid when the transaction's outputs **other than output 1** that pay the listing's `pay_to` add up to at
least `fee`. They may be one output or several.

If they don't, the item **owes** the rest (`fee` minus what was paid). It can't be opened or listed again until it is
paid, by sending the item to the holder's own address with payment to `pay_to` in the same transaction (any outputs,
added up). It may be paid in more than one go; each part lowers what is owed.

What is owed stays with the item: if it is sent on to someone else unpaid, the new holder owes it.

Every sale is kept with `"paid": true` or `false`. A mint never owes a fee (`paid` true, `fee` 0). A market sale of a
real item counts as built (section 3).

**Only market sales carry a fee.** The index knows a sale only when a live listing is taken. If two players trade
outside the market (the buyer pays the seller in one transaction, the seller sends the item in another), the chain
shows a payment and a plain move, the same as a gift or a move between a player's own wallets. No fee is owed and the
item is `sealed` for its new holder. No index can tell these apart, so games and players shouldn't expect a fee on
them. A fee left out of a market sale is always caught (`owes_fee`).

Example: a crate listed at 25 DOGE with a 0.25 DOGE fee is bought by a transaction that pays the seller but not
`pay_to`. The sale is kept with `"paid": false`, and the crate now shows `"status": "owes_fee"`, `"feeOwed": 25000000`,
`"feeTo": "<pay_to>"`, `"canOpen": false` and `"canList": false`. Its holder sends it to their own address with 0.25 DOGE
to `pay_to` in the same transaction; from that block it is `"sealed"` again and can be opened or listed.

#### 7.3 An item's status

Every item read (`explorer.hdplay_item`, and each item in the other reads) carries one `status` and what its holder
can do now. They follow the same rules the index applies to an op, so a game can show its buttons from them:

| `status` | Meaning |
|---|---|
| `sealed` | held by a player, not opened, not for sale, owes nothing |
| `for_sale` | has a live listing (`listing`) |
| `mint_offer` | still with the game's makers, with a mint offer that can be taken (`mint`) |
| `opened` | opened (`open` has its seed and roll) and not for sale |
| `owes_fee` | its last sale didn't pay the market fee: `feeOwed` (koinu) is owed to `feeTo` |
| `inactive` | doesn't count now: its game lapsed, or its test series was replaced |

When more than one applies, the first of these wins: `inactive`, `owes_fee`, `for_sale`, `mint_offer`, `opened`,
`sealed`. (An opened character crate that is for sale shows `for_sale`.) Items of a **closed** game still count: they
can be opened, listed and sold; only minting ends.

| Field | `true` when |
|---|---|
| `canOpen` | it counts, its holder is a player (not the owner or a minter) and it is alone at the start of its coin, its kind opens, it isn't opened or for sale, and it owes no fee |
| `canList` | it counts, its holder is a player and it is alone at the start of its coin, it owes no fee, and it isn't opened (or its kind has `sell_opened`). A listed item can be listed again, but delist it first to change the price (section 7.1) |

(The index itself lets an `open` through when the item shares its coin; `canOpen` is stricter so a game shows the
button only when listing would work too.)

Example item read (shortened):

```json
{"id": "6c4a1ae8…c147i0", "tag": "dogecraft", "kind": "supply", "tier": 2, "n": "00014",
 "status": "owes_fee", "canOpen": false, "canList": false,
 "holder": "DBuyer…", "opened": false, "listing": null,
 "feeUnpaid": true, "feeOwed": 25000000, "feeTo": "D_FEE…", "soldFor": 2500000000}
```

---

### 8. Saves

A game that keeps saves says how in its deploy's `saves`. A game uses one kind of save; maps, items and the market
work the same whichever it chooses, and a game with no `saves` keeps none.

| Field | Meaning |
|---|---|
| `on` | required: what a save belongs to: `"dogemap"` (a claimed Dogemap), `"player"` (the player's own wallet) or `"item"` (one of the game's own items) |
| `from` | the first block a save counts from: a whole number (default 0) |
| `max` | the most a save may be, in bytes, the whole inscription: 1 to 524,288 (512 KB). Default **102,400** (100 KB) |
| `slots` | `on: "player"` only: how many save slots each player has, 1 to 4,294,967,295. Left out: **unlimited** (any slot from 1 to 4,294,967,295) |
| `carry` | `on: "dogemap"` or `"item"` only: `true` means a save goes on with its map or item to the next holder (default `false`). Must be `true` or `false` |

A `saves` that breaks any of these makes the whole deploy count for nothing. `carry` on a player game, and `slots` on a
map or item game, are ignored.

**Rules for every save:**

- It is inscribed by the player to their own address (section 1.2), while the game is live (a closed game still
  takes saves). Saves count from `from`, and each one may be at most the `max` in force at its block.
- `rev` is a whole number (or a string of digits), default 0. When a map, item or slot has several saves, the one that
  counts is the **highest `rev`**, then the newest. A game raises `rev` each time it saves; an old save inscribed again
  can't wind it back.
- **A save counts only while its own inscription is still held by the player who made it.** A player who sends a
  save inscription away loses that save, and their previous best save counts again. Wallets should keep save
  inscriptions and not spend them by mistake.
- Everything else in a save (`v`, `d` and so on) belongs to the game.

#### 8.1 On Dogemaps (`"on": "dogemap"`)

```json
{"p": "hdplay", "op": "save", "tag": "dogecraft", "map": "6509891.dogemap", "rev": 3, "v": 1, "d": "…the game's data…"}
```

- `map` is written `<number>.dogemap`, with no leading zeros.
- The save that counts for a map is its **current holder's own**: made by them since the map came to them, and
  still held by them. A save on a map the player doesn't hold is kept but never counts for them (unless the map comes
  to them later; then only saves made since it came count).
- **Without `carry`:** a new holder starts with an empty map, and the old holder's saves stop counting.
- **With `carry`:** when a map moves, the save that counted goes with it. That is the newest one its last holder
  made while they held it, or what came with the map to them. The new holder sees it (`"carried": true`) until they
  save their own; from then on, their own counts. This is how a built world is sold with its map: it goes with the
  map however the map is sold or sent.
  - The index reads the last holder from the key that spent the map, the public key in the spending input. A map
    moved by a spend that shows no public key carries nothing.
  - Carry works from the block it was turned on (the deploy's, or an update's `from`).

#### 8.2 On the player (`"on": "player"`)

```json
"saves": {"on": "player", "from": 6600000, "max": 51200}
{"p": "hdplay", "op": "save", "tag": "spacegame", "slot": 2, "rev": 12, "v": 1, "d": "…"}
```

- Each player has their own save slots in each game: as many as they like when the game names no `slots` (slot 1 to
  4,294,967,295), or slots 1 to `slots` when it names a number. A save with no `slot` goes in slot 1. A save naming
  a slot the game doesn't have (0, or past its last) is ignored.
- There is no limit on how many saves a player inscribes, or on how many games they save in.
- The save that counts in a slot is the highest `rev` (then the newest) of the saves the player made in it and still
  holds. A new save with a higher `rev` replaces the game in that slot.
- Player saves never change hands: they stay with the wallet that made them, so `carry` doesn't apply.

#### 8.3 On items (`"on": "item"`)

```json
"saves": {"on": "item", "max": 204800, "carry": true}
"kinds": {"world": {"open": false, "saves": true}}
{"p": "hdplay", "op": "save", "tag": "spacegame", "item": "9b1c…i0", "rev": 4, "v": 1, "d": "…"}
```

- A save names an item of this game whose kind has `saves: true`, and counts only if the saver holds that item at
  the save's block and the item counts.
- The save that counts is its **current holder's own** (made since it came to them, still held by them).
- **Without `carry`:** a new holder starts empty.
- **With `carry`:** if the holder has no save of their own on it yet, the best save (highest `rev`, then newest) any
  holder made on it from the block carry was turned on counts. The progress goes with the item: sell a levelled-up
  character, and its buyer gets the character as it was.

#### 8.4 Changing saves later

- `update` may change `max` (1 to 524,288) and may turn `carry` **on**, from its block on, but never off, so a world
  someone bought can't be emptied afterwards.
- `on`, `from` and `slots` can't change, and a game without saves can't gain them by update in v1.

#### 8.5 Selling a world: a Dogemap on the market

In a game whose saves are on Dogemaps with `carry` on, a player can list a map they hold with its world. It sells
like an item (section 7), with the same market fee to `pay_to`.

```json
{"p": "hdplay", "op": "list", "tag": "dogecraft", "map": "6509891.dogemap", "save": "<save id>i0", "price": 5000000000, "fee": 50000000, "psbt": "…"}
```

(No `item` field: a `list` with `map` and no `item` is a map listing.)

**A map listing counts only if:**
- the game's saves are on Dogemaps and carry is on at this block;
- the map is claimed, the lister holds it, alone at the start of its coin, and it owes no market fee;
- `save` is the lister's own newest save on that map (highest `rev`, then newest): the world the buyer is shown;
- `fee` is at least the game's least for `price`, and less than `price`;
- the `psbt` is the lister's signed offer (as in 7.1), and also carries the map coin's previous transaction (section
  13.4).

**The listing ends** when:
- the map moves any other way (that is how it is delisted);
- the lister saves on the map again in that game, so the world on sale can't be swapped after a buyer has looked at it.

**When it sells** through its signed offer:
- the buyer gets **the listed save** as the map's world (`carried: true`, made by the seller) until they save
  their own;
- the sale is recorded like an item's, with `map` and `save`;
- **if the fee to `pay_to` wasn't paid in full**, the map owes the rest: it can't be listed again until it is paid (the
  map sent to its holder's own address with the payment to `pay_to`, in one transaction or more). The world still goes
  with the map; what else a game does with a map that owes is the game's choice.

Each game keeps its own map listing, so a map in two games could be listed in both; the first sale (or any move) ends
them all. What a map owes is kept once for the map.

A map that moves outside the market still carries its world under 8.1, with no fee.

---

### 9. The owner's other operations

All signed by the owner (not a minter), at most 4,096 bytes, on a game that is live and not closed.

#### 9.1 update

Changes settings **from a block on**. Saves and listings made before it keep the rules they were made under.

```json
{"p": "hdplay", "op": "update", "tag": "dogecraft", "from": 6600000,
 "fee_bps": 50, "pay_to": "D8x…", "saves": {"max": 204800}, "name": "DogeCraft"}
```

- `from`: the first block it applies to (a whole number, or a string of digits). It is moved up to its own block if
  earlier or left out, and to the last scheduled change's `from` if earlier than that, so changes stay in order.
- While the game has only **test** series (or none), `fee_bps` and `fee_min` may go up as well as down (`fee_bps` at
  most 5000), so the real fee can be set when the game goes live. Once its first **real** series is in, they may only
  go **down**; a higher value is ignored (the rest of the update still counts).
- `pay_to` (a valid address) and `saves.max` (games with saves only) may change. The `name` can't from Dogecoin
  block 6,530,000 on: it's skipped (section 1.4). In an update before that block it may (1 to 64 characters: it can't
  be emptied).
- `"saves": {"carry": true}` turns carry on, from `from` (section 8.4); it can't be turned off. `saves.on`,
  `saves.from` and `saves.slots` can't change, and a game without saves can't gain them by update in v1.
- Any field that isn't valid is skipped; the others still count. An update that changes nothing adds nothing.
- A game's history keeps the settings in effect and every later change already scheduled, **at most 64**. Older ones
  are dropped once a later one is in effect. An update that would leave more than 64 (all of them still to come) is
  ignored.

#### 9.2 minters

Other keys that may add series and sign mint offers, so the owner's key can stay offline:

```json
{"p": "hdplay", "op": "minters", "tag": "dogecraft", "add": ["DMint…"], "remove": ["DOld…"]}
```

- `remove` is applied first, then `add`.
- An address that isn't valid, is already a minter, or would make more than **32** minters is skipped.
- A minter may inscribe `series` (with their own items) and `offer`s for items they hold. They can't update, close,
  hand over the game or change minters, and they can't list in the market or open the game's items.

#### 9.3 owner

Hands the game to a new owner from that block on:

```json
{"p": "hdplay", "op": "owner", "tag": "dogecraft", "to": "DNew…"}
```

- `to` must be a valid address.
- What stays the same: the minters, `pay_to` (change it with an update), the deployer shown, every series and its
  items, mint offers already signed.
- The old owner's address is now a **player's** address unless it is a minter: items still there can be opened or
  listed by them like any player's, and they can't sign new offers. To hand the stock over too, send the items to the
  new owner (or make the old address a minter first).

#### 9.4 close

Ends the game's making for good: no series, offers, updates, minters or owner changes count after it, and mint offers
can't be taken any more. Players keep their items and can still open, list, sell and save. The tag stays taken. A game
closed before anything was built still lapses at the end of its hold.

```json
{"p": "hdplay", "op": "close", "tag": "dogecraft"}
```

---

### 10. Opening

A player opens an item they hold, inscribed to their own address:

```json
{"p": "hdplay", "op": "open", "tag": "dogecraft", "item": "0a1e41b2…i0"}
{"p": "hdplay", "op": "open", "tag": "dogecraft", "item": "5c7f09aa…i0", "map": "6509891.dogemap"}
```

It counts when:

- it is at most 1,024 bytes;
- the signer holds the item and isn't the owner or a minter;
- the item counts (its game is live, its series isn't a replaced test series) and its kind can be opened;
- it isn't opened already, isn't listed, and owes no fee;
- for a kind `on: "dogemap"`, `map` is a Dogemap that is claimed at that block. The opening's `mapOk` says whether the
  opener held that map at the opening's block. It is worked out when asked, as "the opener still holds the map,
  unmoved since the opening's block", so it reads false once the map has moved;
- `n`, if given, matches the item's `n` exactly.

The first opening that counts is the only one. A roll (section 4) is drawn from it. Opening a real item counts as built
(section 3).

What an opening gives inside a game is the game's to decide; the index only records the opening. DogeCraft gives a
supply crate's supplies **once, at opening**, to the opener, on the map named in it, if `mapOk` is true once the
opening has 3 confirmations. After that they are ordinary blocks in that map's save. Sending the opened crate away later
doesn't take them back, and whoever receives it gets nothing, because they didn't open it and it can't be opened
again. If the map changes hands, the supplies go with the map's save under the save rules (section 8.1): with
`carry`, the world goes to the new holder with them; without it, the new holder starts with an empty map.

---

### 11. Reads: what an index answers

Every index answers these reads, with these names, arguments and answers, so a game page works with any index. How
they are reached (an HTTP or JSON-RPC call, a library) is up to the index. All are public, with `chain` (default
`doge`). An index that hasn't yet read every block from block 6,515,550 says `"complete": false` (section 1.7).

| Read | Arguments | Answer |
|---|---|---|
| `explorer.hdplay` | `tag?` | without tag: `{chain, from, complete, games}`. With tag: one game (below) |
| `explorer.hdplay_item` | `id` | one item (below) |
| `explorer.hdplay_items` | `address`, `tag?` | `{address, items}`: the items an address holds now |
| `explorer.hdplay_opened` | `address`, `tag?` | `{address, items}`: the items an address opened, wherever they are now |
| `explorer.hdplay_listings` | `tag`, `kind?`, `tier?`, `opened?`, `roll?`, `seller?`, `sort?`, `offset?`, `n?` | one page of live listings: `{tag, total, offset, n, items}`; each item read also has `price`, `seller`, `listingId`, `fee` |
| `explorer.hdplay_mint` | `tag` | `{tag, open, test, to, tiers: [{kind, tier, price, left, total}]}` |
| `explorer.hdplay_pick` | `tag`, `kind`, `tier?` (default 1) | an item that can be minted now, picked at random: `{id, tag, n, name, kind, tier, price, psbt, coin}`; `SOLD_OUT` when none is left |
| `explorer.hdplay_sales` | `tag?`, `item?`, `address?`, `paid?` | `{items}`: past sales and mints, newest first (at least one of the three is needed) |
| `explorer.hdplay_unpaid` | `tag`, `offset?`, `n?` | one page of the game's items and maps that owe a market fee (each a full item or map read): `{tag, total, offset, n, items}` |
| `explorer.hdplay_map` | `tag`, `map` | a Dogemap as the game sees it (below) |
| `explorer.hdplay_map_listings` | `tag`, `seller?`, `sort?`, `offset?`, `n?` | one page of the game's Dogemaps listed with their worlds (each a map read) |
| `explorer.hdplay_saves` | `tag`, `map?`, `address?`, `slot?`, `item?`, `offset?`, `n?` | the saves that count, newest first: `{tag, total, offset, complete, items}` (below) |

**Paging:** `n` is 1 to 100 (default 20) for listings, map listings and unpaid; 1 to 500 (default 20) for saves.
`offset` defaults to 0. `sort` is `"low"` (price, lowest first: the default), `"high"` or `"new"` (newest listing
first). Sales aren't paged.

**A game** (`explorer.hdplay` with `tag`):
`tag`, `id` (the deploy), `name` (now), `owner`, `deployer`, `minters`, `height` (the deploy's block), `live`,
`lapsed`, `lapses_at` (null once built), `built` (the block, or null), `closed` (the block, or null), `test` (no real
series yet), `fee_bps`, `fee_min` (koinu), `pay_to` (all as now), `saves` (`{on, from, max, slots, carry, carryFrom}`
or null), `history` (each change: `{from, bps, min, pay, smax, name}`), `series` (each:
`{n, test, replaced, id, height, items, file}`).

**An item** (`explorer.hdplay_item`, and each item in the other reads):
`status`, `canOpen`, `canList` (section 7.3), `id`, `tag`, `series`, `test`, `counts`, `kind`, `tier`, `n`, `name`,
`info`, `opens`, `on`, `sellOpened`, `holder`, `opened`, `open` (null, or
`{receipt, by, map, height, hash, time, mapOk, seed, roll}`), `roll`, `listing` (null, or
`{listingId, price, fee, to, seller, height, pay, psbt}`), `feeUnpaid`, `feeOwed`, `feeTo`, `soldFor`, `mint` (null,
or `{price, psbt, to}`), `minted`.

**A sale** (each in `explorer.hdplay_sales`):
`item`, `tag`, `buyer`, `seller`, `price`, `fee`, `paid`, `h` (block), `txid`, `test`, and `listing` (the listing's id)
or `mint: true`; a map sale has `map` and `save`.

**The mint** (`explorer.hdplay_mint`): `open` is true while the game is live and not closed and has items with offers.
For each kind and tier: `left` is how many offers can still be taken (not sold, and not already being spent by a
transaction waiting in the index's mempool), `total` how many there were, and `price` the lowest price among those left
(or among all when none is left). `to` is the owner. `explorer.hdplay_pick` chooses among those left, at random, so
buyers spread over them; whoever's mint reaches the pool first gets it.

**A map** (`explorer.hdplay_map`): `tag`, `map`, `n`, `id` (the claim), `holder`, `world` (the save that counts, or
null), `listing` (null, or `{listingId, price, fee, to, seller, height, pay, psbt, save_id, rev, builtBy, saveHeight}`),
`canList`, `feeUnpaid`, `feeOwed`, `feeTo`, `soldFor`. `canList` is true when carry is on, the map owes nothing, and
its holder has a save of their own on it.

**Saves** (`explorer.hdplay_saves`) by the game's `saves.on`:
- `dogemap` (`map` for one): each `{map, n, owner, madeBy, save_id, rev, height, number, carried}`;
- `player` (`address`, `slot` to narrow): each `{address, slot, save_id, rev, height, number}`;
- `item` (`item` for one): each `{item, owner, madeBy, save_id, rev, height, number, carried}`.

Errors are plain text, such as `no HDPlay game holds the tag x`, `x is not an item of an HDPlay game`,
`x isn't a claimed Dogemap`, `x isn't a tag (1 to 32 of a-z, 0-9 and -)`, `SOLD_OUT: …`.

---

### 12. Limits

| What | Most |
|---|---|
| deploy, series | 524,288 bytes; 10,000 items in the list |
| listings file (`items`) | 8,388,608 bytes (8 MB); 10,000 items; a `psbt` of 4,096 characters; 4 uses; from Dogecoin 6,520,880 |
| open | 1,024 bytes |
| list, offer | 4,096 bytes |
| update, minters, owner, close | 4,096 bytes |
| save | the game's `saves.max` (default 102,400), at most 524,288 |
| tag, kind | 32 characters |
| game name, item name | 64 characters |
| item `n` | 32 bytes (as a string) |
| item `info` | 512 bytes |
| item `tier` | 1 to 1000 |
| series number `n` | 1 to 1,000,000 |
| kinds per series | 64 |
| roll table | 256 entries; names of 1 to 32 bytes; weights 1 to 1,000,000 |
| `fee_bps` | 5000 (50%) |
| `fee_min` | at least 0.01 DOGE; up to 8 decimals |
| save slots per player | unlimited (slots 1 to 4,294,967,295), or the game's `saves.slots` if it names one |
| minters per game | 32 |
| settings history per game | 64 changes (section 9.1) |
| items for a deploy to count | at least 10 |
| items for a series to count | at least 1 |

---

### 13. Quick reference for implementers

#### 13.1 Every op at a glance

| `op` | Signed by | First sent to | Most bytes | Required fields | Section |
|---|---|---|---|---|---|
| `deploy` | the creator (becomes owner) | any | 524,288 | `v` (1), `name`, `series` | 3 |
| `series` | owner or minter | any | 524,288 | `n`, `items` (list or listings file id); `kinds` | 5 |
| `items` | the signer of the deploy or series that names it | the signer's own address | 8,388,608 | `n`, `items` (1 to 10,000 entries) | 5.1 (from Dogecoin 6,520,880) |
| `offer` | owner or minter (holding the item) | the signer's own address | 4,096 | `item`; `price` + `psbt` (none: take the offer down) | 6 |
| `update` | owner | any | 4,096 | any of `from`, `fee_bps`, `fee_min`, `pay_to`, `saves` (`name` only before 6,530,000) | 9.1 |
| `minters` | owner | any | 4,096 | `add` and/or `remove` | 9.2 |
| `owner` | owner | any | 4,096 | `to` | 9.3 |
| `close` | owner | any | 4,096 | none | 9.4 |
| `save` | the player | the player's own address | the game's `saves.max` | `rev`, plus `map`, `slot` or `item` by the game's `saves.on` | 8 |
| `open` | the player | the player's own address | 1,024 | `item`; `map` for a kind `on: "dogemap"` | 10 |
| `list` | the player | the player's own address | 4,096 | `item` (or `map` + `save`), `price`, `fee`, `psbt` | 7.1, 8.5 |

Every op also has `p: "hdplay"`, `tag`, `op`, and `sig` last (section 1.3). Unknown fields are ignored.

#### 13.2 How an index reads the chain

1. Walk inscriptions in inscription-number order (block order, then order within the block), from the chain's first
   HDPlay block (section 1.6).
2. **A candidate item** is any inscription that isn't text or JSON, whose signer (section 1.2) is also the address it
   was first sent to. Keep where it is; it stays a candidate only while it stays at that address (section 2.1).
3. **An op** is read in this order, and dropped at the first check it fails:
   its content type is JSON; its body is at most 524,288 bytes (from block 6,520,880, up to 8,388,608 for an `items`
   op); it parses as a JSON object with `p` exactly `"hdplay"`, a valid `tag` and an `op` string; it has a signer; its
   `sig` checks (section 1.3); and the pair (signer, signed text) hasn't been read before. **Then it is marked read,
   whatever its `op`**, and only after that are its own rules applied: its size for its op (13.1), who it must be
   first sent to, and the rest. So an op that fails those later checks still can't be sent again unchanged.
4. **Moves** of items and Dogemaps are followed as they happen in each transaction (ordinal rules). A move can end a
   listing or offer, complete a sale (section 7.2), pay an owed fee, or carry a save (section 8). They are applied
   transaction by transaction with the ops (section 1.8): a transaction's moves, then its inscription.
5. Everything is undone with its block when a block is disconnected.

#### 13.3 Making a drop (a deploy or a new series)

1. **Inscribe the items** (pictures, pages, anything but text or JSON) from the creator's wallet **to the creator's
   own address**. Don't move them anywhere else.
2. **Build each entry:** `{"id": "<txid>i0", "kind": "...", "tier": 1, "n": "1", "name": "...", "info": {...}}`.
3. **Sign a mint offer** for each item to be sold (13.4) and add `price` and `psbt` to its entry. Items with no offer
   are given out some other way (or kept). Each item must be alone at the start of its coin for its offer to count.
4. **Small drop** (fits in 524,288 bytes with everything else): put the entries in `series.items` (a deploy) or
   `items` (a series), sign the op (section 1.3) and inscribe it.
5. **Big drop** (once listings files are live, section 5.1): put the entries in a listings file
   `{"p":"hdplay","op":"items","tag":"<tag>","n":<series>,"items":[...]}`, sign it, and inscribe it from the same
   wallet to its own address. Its id is `<reveal txid>i0`. Then inscribe the deploy or series with
   `"items": "<that id>"`, signed by the same key. The file must come first: an earlier block, or earlier in the same
   block. For a new game, claim the tag with a small deploy first (section 5.1).
6. Check it with `explorer.hdplay` (`tag`): the series shows its item count and its `file`. If the deploy or series
   didn't count, nothing changed: fix it and inscribe again with a new `nonce`.

#### 13.4 A signed offer (mint offer or listing)

A base64 PSBT (BIP 174, legacy transactions) the holder signs once. Anyone completes it by paying.

- **The unsigned transaction** (global key `0x00`), at least 2 inputs and 2 outputs:
  - input 0: a placeholder for the buyer (any outpoint, empty script);
  - input 1: the item's coin (the item alone at the start of that coin);
  - output 0: a placeholder for the buyer;
  - output 1: the holder's P2PKH address, at least `price` (a mint offer) or at least `price − fee` (a listing).
- **Input 1's map:** a partial signature, key `0x02 ‖ <holder's public key>`, value `<DER signature> 0x83`.
  The signature is over the legacy sighash of input 1 with hash type `SIGHASH_SINGLE|SIGHASH_ANYONECANPAY` (`0x83`),
  script code = the holder's P2PKH script. The public key must hash to the holder's address.
- **Input 1's previous transaction** (key `0x00`, non-witness UTXO) may be left out for an item, but if it is there it
  must be the coin's, paying the holder. A Dogemap listing (section 8.5) **must** carry it.
- `0x83` commits only to input 1 and output 1, so the buyer adds their own inputs and outputs freely.
- **The buyer's transaction** spends the item's coin as input 1 with the holder's signature and public key (exactly
  those two pushes), keeps output 1 as signed, and lays out the other outputs so the item lands in the buyer's output
  under ordinal rules. One layout that does: input 0 worth F, output 0 = F − (output 1's value) as the buyer's change,
  output 2 to the buyer (where the item lands), fees from a third input. For a listing, other outputs pay the game's
  `pay_to` at least `fee` in all.

#### 13.5 Common mistakes

- `sig` not the very last member, or anything (a space, a newline) after the closing `}`: the op is ignored.
- Signing text that differs from what is inscribed (reformatted JSON, keys reordered): the op is ignored.
- Inscribing with a lock script other than key + `OP_CHECKSIGVERIFY` + drops + `OP_TRUE`: no signer, nothing counts.
- Items sent to the creator from another wallet, or inscribed by the creator to another address: never items.
- An item moved, even to another of the creator's own addresses, before the deploy or series: left out.
- An item sharing its coin with other inscriptions or sitting past the start of it: its offer or listing doesn't
  count. Send it to yourself first so it is alone at the start.
- The same op inscribed twice, or a failed op sent again unchanged: ignored. Add a `nonce`.
- A listings file signed by another key, for another tag or series number, or inscribed after the deploy or series:
  the whole deploy or series is ignored.
- Items inscribed after their listings file: left out of it.
- Prices and fees as DOGE decimals: they are whole numbers in koinu (only `fee_min` is in DOGE).
- A deploy with fewer than 10 items that pass: ignored, the tag stays free.
- One bad setting (`fee_bps` over 5000, a bad `pay_to`, a bad `saves`, a bad `kinds`): the whole deploy or series is
  ignored.
- `"n": 7` in an op when the entry said `"n": "7"`: the op is ignored.
- Sending a save inscription away: that save stops counting.

#### 13.6 Exact readings

These decide the edge cases, so that every index keeps the same records.

**JSON**
- A member written twice counts with its last value.
- **Whole numbers** are JSON integers from 0 to 18,446,744,073,709,551,615 with no fraction or exponent: `7.0`,
  `7e0` and `-1` aren't whole numbers. A string of digits counts as one only where this says so: `from` in an update,
  `rev`, and `slot` (at most 20 characters).
- `true` and `false` must be JSON booleans where a field asks for one.
- **Lengths:** a game's `name` and an item's `name` are counted in Unicode characters (a game's `name` after cutting
  spaces off both ends). Everything else is counted in bytes: tags and kinds (ASCII only), an item's `n` string, roll
  names, and `info` (written as compact JSON with its members sorted by name, each once).
- A `fee_bps` that isn't a whole number makes the deploy count for nothing. In a `list`, a `price` must be a whole
  number, but a `fee` that is missing **or isn't a whole number** counts as 0.

**`fee_min`**
- A whole number of DOGE, or a string: spaces at either end are cut off, then up to 11 digits, optionally `.` and up
  to 8 digits (`"0.01"`, `"12.5"`, `".5"` and `"3."` are all fine; `"."` and `"1e3"` aren't). Read in koinu, and at
  least 1,000,000 (0.01 DOGE).

**Ids and addresses**
- An inscription id is 64 hex digits (either case), `i`, and its number (0 to 4,294,967,295; zeros in front are
  read). Two ways of writing one id are the same id everywhere: in a list, a listings file, `item`, `save` and a file's
  id. Ids are kept and shown in their standard form: lowercase hex, `i`, the number with no zeros in front.
- `pay_to`, `to`, `add` and `remove` addresses are any valid Dogecoin address (P2PKH or P2SH). The signer is always a
  P2PKH address. A fee is "paid to `pay_to`" by outputs whose script is exactly that address's script.

**Content types**
- Compared by the part before any `;`, with spaces cut off and capitals ignored. JSON is `application/json`. Never
  an item: `text/plain`, `application/json`, or an empty type.

**Coins and places**
- "Alone at the start of its coin" is checked as: the item is at **offset 0** of its output. Offers, listings,
  `canOpen` and `canList` need offset 0; an `open` doesn't.
- The holder is the address of the output an inscription lands in. One that lands in the fee has no holder: an item
  there can't be acted on, and a candidate is dropped.
- A candidate stays one while every move lands it at its signer's address again; any other move (or the fee) drops it
  for good.

**Signed offers (PSBT)**
- Base64 (spaces at either end cut off), starting `psbt` `0xff`. The global map's key `0x00` is the unsigned
  transaction; then one map per input. In input 1's map, the first key starting `0x02` is the partial signature: the
  rest of the key is the public key, and the value a DER signature (read loosely, with its S made low) ending in byte
  `0x83`. Input 1's key `0x00`, if there, must be the coin's previous transaction with the coin paying the holder.
- The signature is checked against the legacy `SIGHASH_SINGLE|ANYONECANPAY` digest of input 1, with the holder's
  P2PKH script as script code. Output 1's script must be exactly the holder's P2PKH script; its value is what the offer
  pays.

**Sales and fees**
- A listing or mint offer is **taken** when a transaction spends the item's coin as **input 1** and input 1's
  scriptSig is exactly two pushes (pushes only, up to `OP_PUSHDATA2`): the offer's signature (with its `0x83`) and
  public key, byte for byte. The buyer is the holder of the output the item lands in.
- A mint is taken only while the item counts and its game isn't closed. A listing is taken only while the item
  counts.
- The fee paid in a sale is the sum of every output **except output 1** paying `pay_to`. A fee owed is paid down by a
  move that lands the item at the address that held it before, by the sum of **every** output paying the address
  the fee is owed to.
- Any move ends the item's listing, and its mint offer unless that move was the mint.

**Rolls**
- The item id, the opening id and the block hash are lowercased before hashing. A table whose weights add up to 0
  has no roll. If the walk passes the end (it can't with valid weights), the last entry is the result.

**Saves**
- A save on a Dogemap is kept by the map's number even if the map isn't claimed yet; it counts only for the map's
  holder, as section 8.1 says. A save by the seller of a map listed with its world, on that map in that game, ends the
  listing.
- `slot` left out is slot 1.

**Dates**
- A game lapses at block (deploy's block + 262,800) unless built before it: it is live while the height is below
  that. On regtest: 300 blocks. Listings files on regtest count from block 120.
- An `update`'s `from` is moved up to its own block, and to the last scheduled change's `from`, if earlier. A
  deploy's `saves.from` must be a whole number (no string).

#### 13.7 What an index keeps


These are the records the reads in section 11 come from. An index may store them any way it likes; what matters is
that the same blocks give the same records. "Number" is an inscription number; every record is undone with its block.

| Record | Kept for | What it holds |
|---|---|---|
| Candidates | each candidate item (section 2.1) | its signer, and where it is now (txid, output, offset), until it leaves the signer's address |
| Read ops | each signed op read (section 1.3) | `sha256(signer + "\n" + T)` → the number that used it |
| Games | each tag | deploy id and number, block, owner, deployer, minters, name, the settings history (`from`, `fee_bps`, `fee_min`, `pay_to`, `saves.max`, `name` for each change, at most 64), `saves` (`on`, `from`, `slots`, carry and the block it came on), closed (block), built (block) |
| Series | each (tag, game, `n`, test) | block, inscription id, item count, listings file id (or none), replaced |
| Kinds | each deploy or series | its `kinds`, which its own items follow |
| Listings files | each file (from block 6,520,880) | signer, tag, `n`, number, entry count, uses (at most 4); and its kept entries (section 5.1) |
| Items | each item | tag, game, series, test, kind, tier, `n`, name, info, block, which kinds it follows; its holder and coin (txid, output, offset), followed through every move |
| Held | each address | the items it holds now |
| Openings | each opened item | the opening's id, the opener, `map`, block, number; the block's hash gives `seed` and `roll` (section 4) |
| Opened by | each address | the items it opened |
| Mint offers | each item with an offer | price, the pay address, the PSBT, the holder's signature and public key, the coin it spends, block; once taken: the sale's txid, buyer and block |
| Listings | each listed item | listing id, number, block, price, fee, `pay_to` in force, seller, the coin it spends, signature, public key, PSBT |
| Sales | each sale or mint | item, tag, buyer, seller, price, fee, paid, block, txid, the listing's id or `mint`, test; found by item, by address and by game |
| Owed fees | each item or map that owes | what is owed, what it sold for, who it is owed to, block |
| Saves on maps | each (tag, map, save) | save id, `rev`, maker, block; a save counts only while its maker still holds the save inscription (section 8) |
| Saves in slots or on items | each (tag, player, slot, save) or (tag, item, save) | save id, `rev`, maker, block |
| Carried worlds | each (tag, map) in a game with carry | the save the map carried at its last move: to whom, from which block, which save |
| Map listings | each (tag, map) listed with its world | as a listing, plus the save id and its `rev` |
| Per-game lists | each tag | its live listings, its owed fees and its sales, for the paged reads |

---

### 14. Questions and answers

#### Making a game

**Can someone take my tag before my deploy is in?**
Only by deploying it first: the first valid deploy owns a tag. A deploy waiting to be mined, or a listings file (which
names the tag), shows it to anyone watching. So claim a new tag with a small deploy, its items listed in it (`test` is
fine), with a normal or higher fee, and use listings files once the tag is yours.

**Can I test before going live?**
Yes. Deploy with `"test": true` (or add `series` with `"test": true`). Test items work fully and are marked TEST.
When you inscribe the real series with the same `n`, the test items stop counting and the ones still at your address
can be listed again in it. Remember the 6-month clock runs during testing.

**Can I change the fee later?**
While the game has only test series, up or down. Once a real series is in, only down. `pay_to` can change any time.
Listings made before a change keep the fee and `pay_to` they were made under.

**Can I make my series bigger later?**
A real series can't grow. Add a new series with another number. A test series can be added to.

**Do series have to be numbered 1, 2, 3…?**
No. Any number from 1 to 1,000,000, in any order, with gaps. Each number can have one real series.

**What happens if my deploy has a mistake?**
If it didn't count, nothing happened: the tag is still free. Fix it, add or change a `nonce`, sign and inscribe it
again. Check `explorer.hdplay` with your tag.

**Some of my items didn't make it into the series. Why?**
Each entry is checked on its own. Usual reasons: the item was inscribed by another wallet or to another address; it was
moved before the series; it is already an item of a live game; the entry has a bad field (`tier` 0, `name` over 64
characters, a `kind` with capitals); or its id is listed twice. The rest of the list still counts.

**Can a minter add items from their own wallet?**
Yes, in a series they sign themselves, with items they inscribed to their own address. They can't put the owner's
items in their series, and the owner can't put theirs.

**My game lapsed. Can I use the same items again?**
Yes, as long as they never left your address: deploy again (the tag and name are free) and list them. Everything from their old
life is wiped.

**What does "built" mean, and why does it matter?**
A real item opened, sold through a listing, or minted. Once that happens the game never lapses. Until then it lapses
262,800 blocks (about 6 months) after its deploy.

**Can I hand the game to someone else?**
Yes, with `owner`. The minters, `pay_to` and the mint offers already signed stay. Items still at your old address are
then a player's (yours); send them to the new owner if they should have the stock. Change `pay_to` with an update if
the fees should go to them.

**What does closing do?**
No more series, offers, mints, updates or owner changes. Players keep everything and can still open, trade and save.
The tag stays yours. It can't be undone.

#### Items and minting

**How big can a drop be?**
About 1,000 items with offers (about 4,500 without) in one deploy or series. Once listings files are live, up to
10,000 per series, and as many series as you like.

**Why does my mint offer not show?**
The item must be with the owner or a minter, alone at the start of its coin; the PSBT must spend that exact coin as
input 1, signed `SIGHASH_SINGLE|ANYONECANPAY` by that key, paying at least `price` to the same address in output 1;
and `price` must be above 0. If the item moved after you signed (even to yourself), sign a new offer.

**How do I take a mint offer down or change its price?**
Inscribe an `offer` for the item without `psbt` to take it down, or with a new `price` and `psbt` to replace it. The
newest counts.

**Two people try to mint the same item. Who gets it?**
Whoever's transaction is mined first. The other's transaction fails. `explorer.hdplay_pick` spreads buyers over the
items that are left, and skips items already being spent by a transaction in the mempool.

**Can a test item be minted?**
Yes, and the sale is recorded with `"test": true`. It doesn't count as built.

#### Opening and rolls

**Can the creator open their own items?**
No. The owner and the minters can't open or list the game's items; they sell them with offers.

**Can anyone predict or steer a roll?**
No. It depends on the block hash of the block the opening lands in, which nobody knows beforehand. Anyone can check it
afterwards from the `seed`. A roll is final once the opening has 3 confirmations: if its block is replaced, the roll
is drawn again from the new block's hash.

**Does the order of the roll table matter?**
Yes. The result is found by walking the table in its written order. Keep the order fixed once a series is out.

**What if the opening names a map the player doesn't hold?**
The opening still counts (the item is opened), but `mapOk` is false. DogeCraft then gives no supplies. The map must be
claimed, or the opening doesn't count at all.

**Can an item be opened twice?**
No. The first opening that counts is the only one, whoever holds the item later.

#### Market and fees

**How do I delist?**
Send the item to yourself. Any move ends its listing.

**How do I change the price?**
Delist it first (send it to yourself), then list it again once it is on its new coin. Don't just list again on the
same coin: the old signed offer is still on chain, and anyone could complete it at the old price.

**The buyer didn't pay the fee. What happens?**
The sale still happens, recorded with `"paid": false`, and the item owes the fee. Its new holder can't open or list it
until they send it to themself with the fee to `pay_to` in the same transaction. Part payments count; they lower what
is owed.

**If I give an item away while it owes, does the debt go away?**
No. The debt stays with the item, and its next holder owes it.

**Why isn't there a fee on a private trade?**
A payment in one transaction and a move in another looks the same on chain as a gift. Only sales through a listing
can carry a fee.

**Can the fee be split across outputs?**
Yes. Every output other than output 1 that pays `pay_to` is added up.

**Is `fee_min` charged when the game's fee is 0%?**
No. With `fee_bps` 0 no fee is owed at all.

#### Saves

**Which save counts when there are several?**
The highest `rev`, then the newest. Raise `rev` every time you save.

**What happens if a player sends a save inscription away?**
That save stops counting. Their best remaining save counts instead. Wallets should keep save inscriptions.

**Does a world go with a map when it is sold?**
Only if the game has `carry` on. Then the new holder sees the last holder's world until they save their own. Without
carry, a new holder starts with an empty map.

**Can carry be turned off later?**
No. It can only be turned on, so a world someone bought can't be taken away afterwards.

**Can a game add saves later?**
No, not in v1. A game decides whether it keeps saves, and on what, at its deploy. Only `max` and `carry` (on) can
change.

**How big can a save be?**
The game's `max` (default 100 KB, up to 512 KB), counting the whole inscription.

#### Running an index

**Does every index agree?**
Yes. The rules depend only on the chain, so every index that has read the same blocks from block 6,515,550 has the
same records and gives the same answers.

**I started my index late. Is it right?**
Only once it has gone back to block 6,515,550 and read every block from there. Until then its reads say
`"complete": false`.

**When will listings files work?**
From **Dogecoin block 6,520,880** (about 30 Dec 2026). A file inscribed before that height never counts, so wait for
the height before inscribing a big drop's file.

**Why did my listings file lose some fields or entries?**
An index keeps only what HDPlay uses: each item once (the first entry for an id), the fields `id`, `kind`, `tier`, `n`,
`name`, `info`, `price` and `psbt`, and an offer only when its `psbt` is at most 4,096 characters (use the small form,
without the previous transaction). Everything else in the file is ignored.

**Can I name the same listings file again?**
Yes, up to 4 times in all, by your own deploys or series for the file's tag and `n`: a test series, the real series and
a couple of retries. A fifth is ignored. Nobody else's inscriptions use up those 4. After that, inscribe the file again
with a new `nonce`: it is a new file with 4 uses of its own. A deploy sent before its items are confirmed still uses one.
