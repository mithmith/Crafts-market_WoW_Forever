<p align="center">
  <a href="https://mithmith.github.io/Crafts-market_WoW_Forever/"><img src="images/forever_crafting_market.webp" width="100%" alt="Forever Crafting Market"></a>
</p>

<p align="center">
  <a href="https://mithmith.github.io/Crafts-market_WoW_Forever/">
    <img alt="Open the calculator" src="https://img.shields.io/badge/Open_the_calculator-GitHub_Pages-eabb7a?style=for-the-badge&amp;labelColor=0e2124&amp;logo=githubpages&amp;logoColor=eabb7a">
  </a>
  <a href="README.RU.md">
    <img alt="Русский" src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-README.RU-eabb7a?style=for-the-badge&amp;labelColor=0e2124">
  </a>
</p>

**Arcanite or Legionite?** Your transmute is up, you’ve got 15g in your bags, and Legionite sells for more. Can you afford the mats?

**Forever Crafting Market** shows you what to buy, how many to craft, and how much gold you’ll keep after the auction cut. It runs in your browser. No addon or Battle.net login required.

The recipes and prices here are only for **WoW Forever**. They can differ from Classic Era and other versions.

## Pick a profession

| Calculator | What you can check |
| --- | --- |
| <img src="images/readme/alchemy.jpg" width="28" height="28" alt=""> **[Alchemy](https://mithmith.github.io/Crafts-market_WoW_Forever/forever_alchemy.html)** | Is Arcanite or Legionite worth my transmute today? |
| <img src="images/readme/engineering.jpg" width="28" height="28" alt=""> **[Engineering](https://mithmith.github.io/Crafts-market_WoW_Forever/forever_engineering.html)** | Can I still make gold if I get the minimum yield on every craft? |
| <img src="images/readme/blacksmithing.jpg" width="28" height="28" alt=""> **[Blacksmithing](https://mithmith.github.io/Crafts-market_WoW_Forever/forever_blacksmithing.html)** | Should I buy bars or smelt my own ore? |
| <img src="images/readme/tailoring.jpg" width="28" height="28" alt=""> **[Tailoring](https://mithmith.github.io/Crafts-market_WoW_Forever/forever_tailoring.html)** | How much is left on a bag sale if I have to buy the Mooncloth? |
| <img src="images/readme/leatherworking.jpg" width="28" height="28" alt=""> **[Leatherworking](https://mithmith.github.io/Crafts-market_WoW_Forever/forever_leatherworking.html)** | Who teaches this pattern, and do I need a specialization? |
| <img src="images/readme/cooking.jpg" width="28" height="28" alt=""> **[Cooking](https://mithmith.github.io/Crafts-market_WoW_Forever/forever_cooking.html)** | What can I cook with the fish I just caught? |

Choose your **region, realm type and faction**, click **Refresh prices**, then check the timestamp below the settings. The language switch at the top right applies to every profession.

## So which bar gets the cooldown?

Open [Alchemy](https://mithmith.github.io/Crafts-market_WoW_Forever/forever_alchemy.html) and select **Greater Transmutations**. Here’s the EU Normal Alliance auction house on December 21, 2026.

![Two transmutes on the same market. Legionite paid more, but Arcanite cost less to make](images/readme/market-en.png)

**With 15g in my bags, I’d make Arcanite.** A Heavy Thorium Bar and a Fel Crystal for Legionite cost 19g 29s 9c. For Arcanite, 14g 35s 80c covered both the mats and the deposit.

With enough gold for either craft, it’s a closer call. Legionite paid **41s 10c more** per cooldown. Arcanite had a better return on the gold invested, and GoldScout estimated that almost five times as many Arcanite Bars sold that day.

<details>
<summary><strong>How did Arcanite come out to 8g 79s 81c profit?</strong></summary>

One Thorium Bar cost 25s 80c and an Arcane Crystal cost 13g 80s. Sell the Arcanite Bar for 24g 5s 90c and the AH takes 1g 20s 29c. Subtract the cut and 14g 5s 80c in mats. You keep **8g 79s 81c**.

You need another 30s to post the auction. You get that deposit back when it sells. If you usually have to relist, set the number of failed auctions in the batch settings.

![Arcanite cost breakdown, shopping list and 24-hour profit history](images/readme/arcanite-en.png)

</details>

## Before you hit the AH

- **What’s moving?** Click **Profitable** to sort by D/S. That’s estimated units sold in 24 hours divided by units listed now. A D/S of 2 means roughly twice as many sold in a day as are currently up for sale.
- **Bags full of cloth or leather?** Search for a material. Try `Runecloth`, `Рунная ткань` or `14047`. Click an item name. The card compares buying the finished item with crafting it and shows the cheaper shopping list.
- **Missing a recipe?** Click **?** beside the item for known trainers, vendors, quests or drops. Click the icon to open Wowhead.
- **How many mats do I need?** Set your budget, open a craft and click **Add to list**. Add more recipes and export the combined shopping list as CSV. Star anything you want to find again.

<details>
<summary><strong>Why is a profitable craft missing from the list?</strong></summary>

Each profession has its own minimums. A craft has to meet all three.

| Profession | ROI | Profit per craft | Sold in 24h |
| --- | ---: | ---: | ---: |
| Alchemy | 10% | 3s | 10 |
| Engineering | 15% | 5s | 5 |
| Blacksmithing | 15% | 20s | 3 |
| Tailoring | 15% | 15s | 5 |
| Leatherworking | 15% | 15s | 5 |
| Cooking | 10% | 1s | 20 |

Batch sizes are calculated separately for each recipe. If two batches each fit your budget, check the combined cost in the shopping list before buying both.

</details>

## What to double-check in game

[GoldScout](https://auctionhouse.tk.gg/data/) estimates sales from auction snapshots. Someone might buy out the cheap mats while you’re flying back to town. Before a big purchase, check the price, the quantity available at that price and whether you can trade the finished item. The calculator can’t see your character, so check your recipes and cooldowns too.

By default, the sale estimate uses the lower of the cheapest listing and the 24-hour average. A dash means the calculator is missing data.

**Prefer to run it locally?** [Download the ZIP](https://github.com/mithmith/Crafts-market_WoW_Forever/archive/refs/heads/main.zip), extract it and open `index.html`. Offline, you’ll get the bundled prices. Your browser saves your favorites, settings and shopping list.

[Found a bug?](https://github.com/mithmith/Crafts-market_WoW_Forever/issues/new) Include the profession, item, market and snapshot time. An in-game screenshot helps track down the difference.
