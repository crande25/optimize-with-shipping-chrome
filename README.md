# Optimize with Shipping for Chrome and Edge

An extension that adds an "Optimize with shipping" button to TCGplayer's cart page and finds the split
across sellers with the lowest total, shipping included. A card moves to a seller who asks 10 cents more
if that gets rid of a $1.49 package.

Not made by TCGplayer. Read [the part about their terms](#what-it-does-on-tcgplayer) before using it.

## Install

For Chrome or Edge 121 or newer. The [install page](https://crande25.github.io/optimize-with-shipping-chrome/) has the same steps.

1. Download [the ZIP file](https://github.com/crande25/optimize-with-shipping-chrome/releases/latest/download/optimize-with-shipping-chrome.zip)
   and extract it to a folder that can stay where it is.
2. Open `chrome://extensions` (in Edge `edge://extensions`) and turn on **Developer mode**.
3. Choose **Load unpacked** and pick the extracted folder, the one with `manifest.json` in it.
4. Open your TCGplayer cart, or reload it.

Leave Developer mode on: without it the browser switches the extension off. To update, replace the files in
the folder with the newest ones, press the reload button on the extension's card, and reload the cart page.

For Firefox there is [a repository of its own](https://github.com/crande25/optimize-with-shipping-firefox), with
[its own install page](https://crande25.github.io/optimize-with-shipping-firefox/).

## Use

1. Click **Optimize with shipping** below TCGplayer's own button. If that button is ever missing, this
   one is in the bottom right corner.
2. Check that the total in the panel is the one on the cart page, choose your settings and start.
3. Look at the plan. **Show cards** lists every move. **Keep it there** leaves a card with its seller.
   Where a card would change its set or get worse, a link such as **Keep Dominaria Remastered** or
   **Keep Near Mint** prevents that. The rest is worked out again each time. If there are new or
   low-rated sellers in the plan, you can leave them out.
4. **Move cards** changes the cart. **Put the old cart back** undoes it, also later, as long as you
   haven't changed the cart since.
5. Adding a little more can make shipping free. Where $10 or less is missing, the plan says at the
   package what that does, for example "Add $0.94 for free shipping, $0.55 less in total". After the
   move, or if there is no cheaper split, these packages are listed under **What else could I add?**.
   **Shop this seller** opens the seller's shop on TCGplayer in a new tab. Move the cards first and add
   more afterwards, because a plan only fits the cart it was made for.

| Setting | Default | Meaning |
|---|---|---|
| Printing | Same set | "Any set" allows other printings. Magic and Yu-Gi-Oh! only, because in other games cards with the same name can be different cards. |
| Condition | Same or better | The worst condition you accept. |
| Keep some cards as they are | None | Cards that keep their set, their condition or both, while the settings above count for the others. To let only a few cards change, tick "All cards" and untick those few. |
| Sellers | Any seller | "Established sellers" have 100 sales or more and at least 98% positive ratings. "Verified sellers only" are those TCGplayer has verified, which usually costs more. |
| Include TCGplayer Direct | On | Cards that TCGplayer ships itself, in one package. |
| Pay extra for fewer packages | $0.00 | What one package less is worth to you. |

A kept condition can still get better. Foil or not and the language never change, with any settings.
What you keep counts for all copies of the same version, and for the copies that take their place in a
move. It is remembered, also for "Put the old cart back", until you optimize a cart without the card.

## What it does on TCGplayer

TCGplayer's [terms](https://help.tcgplayer.com/hc/en-us/articles/205004918-Terms-of-Service) do not
allow automated reading of the site without permission, and breaking them can end an account. The
extension therefore keeps to these rules:

- It runs only when you click, and only looks up cards that are in your cart.
- It sends one request at a time, at most four a second: up to about three per card to read prices,
  and two per card it moves. Prices are used again for ten minutes, so trying other settings takes
  fewer requests.
- If TCGplayer refuses a request, everything stops for at least a minute. If a request fails for
  another reason, it is repeated once after two seconds.
- It changes the cart only after you choose to move cards. It never checks out.
- New copies are added before old ones are removed. If a move is interrupted you may have a card
  twice, but none is lost, and you can finish or undo it for 24 hours.

It talks to TCGplayer only, and works out the plan in your browser. Your browser stores your
settings, the last move and, for 12 hours, what your carts have shown about TCGplayer Direct's stock.

## What it saves

The same carts, optimized by both with the same rules on December 23 and 24, 2026:

| Any set, any condition | Before | TCGplayer's cheapest full cart | This extension |
|---|---|---|---|
| 60 Commander staples | $236.73 | $133.04 in 19 packages | $105.32 in 10 packages |
| 44 Magic cards, mostly playsets | $140.10 | $46.68 in 12 packages | $28.21 in 5 packages |
| 42 Yu-Gi-Oh! cards | $208.70 | $36.84 in 12 packages | $27.79 in 6 packages |
| 27 Magic cards, Moderately Played or better | $56.75 | $35.93 in 11 packages | $24.69 in 4 packages |

| Same set and condition | Before | TCGplayer's cheapest full cart | This extension |
|---|---|---|---|
| 60 Commander staples | $236.73 | $217.67 in 13 packages | $166.10 in 14 packages |
| 56 Pokémon cards | $357.58 | $323.19 in 30 packages | $313.21 in 21 packages |
| 41 Yu-Gi-Oh! cards | $132.27 | $63.39 in 19 packages | $54.02 in 12 packages |
| 27 Magic cards | $56.75 | $50.76 in 10 packages | $39.11 in 6 packages |

The plan for the 42 Yu-Gi-Oh! cards was worked out a second time from the prices recorded then, after
the exact solver had been added. It was $28.55 before.

It also helps after TCGplayer's own optimizer: starting from the $35.93 cart above and only changing
sellers (same printings, same or better condition), it got down to $28.17 in 5 packages.

Eight of its plans, for 17 to 55 cards, were also carried out. Each time TCGplayer's cart page showed
the total the panel had promised, to the cent. Your cart will save more or less than these.

## Limits

- Tested in Firefox 162, Chrome 159 and Edge 159, not in older versions and not on phones.
- Tested with signed-out carts shipping to the United States. Signed-in carts should work the same
  way, because the extension uses the cart the page has loaded, but nobody has tried yet. The same
  goes for subscribers, whose Direct orders ship for free.
- "No cheaper split of them exists" is proven by an exact solver, but only for the listings the
  extension has read, not for all of TCGplayer. Compared with knowing every listing of 25 made-up
  markets with 2,500 or more sellers, its plans cost 0.1% more on average with the same set, and 2.2%
  in the worst case. With any set it was about 1% on average, and 13% in the worst of 186 carts.
- Working out a plan takes ten seconds at most. From about 45 different cards on, that is not always
  enough for a proof. The panel then says how much a perfect split could save at most.
- TCGplayer's search can be hours behind with the stock of TCGplayer Direct. Then the moved cart costs
  more than the plan said. The panel says so, and the next plan takes it into account.
- TCGplayer counts a Direct order as two packages if some of its cards are there on consignment. The
  panel counts one, because shipping is charged once. The total is the same.
- Sealed products, photo listings and gift cards stay with their seller. They count towards free
  shipping.
- It doesn't suggest which cards to add for free shipping, because it only looks up cards that are in
  your cart. Sellers whose shipping would get cheaper but not free are not mentioned.
- Tax is not included, as in TCGplayer's own cart.
- Browsers slow down hidden tabs, so reading prices takes longer while you look at another one.
- It uses the same requests as TCGplayer's cart page. If those change, it stops with a message and
  leaves the cart alone until it is adapted.

## Development

The folder `extension` is the extension as it runs in the browser. It is made from the
[repository for Firefox](https://github.com/crande25/optimize-with-shipping-firefox), which has the source code of both, the tests and
the changelog. Please make changes there.

## License

[MIT](LICENSE). The included solver HiGHS has [its own MIT License](extension/vendor/highs/LICENSE).
