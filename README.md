<p align="center">
  <a href="https://mithmith.github.io/Crafts-market_WoW_Forever/">
    <img src="images/cover_main.png" alt="Forever Crafting Market" width="100%">
  </a>
</p>

# Forever Crafting Market

<p align="center">
  <a href="https://mithmith.github.io/Crafts-market_WoW_Forever/">
    <img alt="Open project" src="https://img.shields.io/badge/Open_project-GitHub_Pages-eabb7a?style=for-the-badge&amp;labelColor=0e2124&amp;logo=githubpages&amp;logoColor=eabb7a">
  </a>
  <a href="README.RU.md">
    <img alt="Русский" src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-README.RU-eabb7a?style=for-the-badge&amp;labelColor=0e2124">
  </a>
</p>

In World of Warcraft: Forever a finished item can look expensive on the auction house, yet after materials, the cut, and the deposit the craft still loses money. Some reagents are cheaper from a vendor, some are cheaper to craft yourself, and doing that by eye takes a long time.

**Forever Crafting Market** takes auction prices, works out the recipe cost, and picks a batch size. The repository currently has two pages: leatherworking and tailoring.

These are ordinary HTML files. You do not need an addon, a character, or a project build.

## How to use it

Open [`forever_leatherworking.html`](forever_leatherworking.html) or [`forever_tailoring.html`](forever_tailoring.html) in a browser. Offline, the page calculates from the bundled snapshot. Fresh prices, icons, and tooltips need the internet: the data comes from [auctionhouse.tk.gg](https://auctionhouse.tk.gg/data/).

First choose the region, realm type, and faction. The Refresh prices button asks for a new snapshot. The bundled data uses the EU, Normal, Alliance auction house.

After that you can switch the language, the sale price estimate, and whether to buy from an NPC or craft the materials. The Batch calculation, fee and deposit block sets the budget, demand share, craft limit, and auction house rates. The starting values are a 50 gold budget, 10% demand share, 50 craft limit, 5% fee, and a 24 hour listing.

Search understands Russian and English names, plus the item ID. You can filter the table, hide unprofitable recipes, and keep only favorites. Clicking a name opens the cost breakdown and the history for the last day. The icon opens Wowhead, and hovering shows the description.

The shopping list collects the selected recipes and can download a CSV.

## How profit is calculated

For each recipe the page tries whole batches within the budget, the limit, and the chosen share of daily sales. It keeps the option with the highest positive profit, including the deposit on every listing.

Material cost is chosen from three paths. You can buy it on the auction house, buy it from an NPC, or craft it in whole batches while leftover materials are reused. The page takes one reagent entirely from one source. It also does not cost several recipes together.

The price in the table is the lowest listed auction price. The data has no confirmed sales. GoldScout rebuilds 24 hour sales from auction snapshots.

The Profitable filter uses ROI from 15%, profit from 15 silver, and sales from 5 items per day.

## How far to trust the numbers

Market snapshots update about once an hour. GoldScout marks RP and RP-PvP as estimated. Hardcore may have no listings.

The calculation does not know whether the character has learned the recipe, whether the item is bound, or whether the NPC currently has the goods. That still needs a check in game.

On the eu-2-111 control snapshot, the leatherworking page with default settings gives 513 rows, 234 estimates, 13 profitable recipes, and 38 batches. The bundled tailoring catalog has 418 recipes.

Settings, favorites, and the shopping list are stored in the browser.
