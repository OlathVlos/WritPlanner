# Changelog

## 1.0.3 — 2026-12-20
- Prices on **Auto** now come from whichever source was **updated most recently**: GoldScout, Gold Capped, Auctionator or Writ Planner's own scan (TSM comes after them, as it has no scan time). Before, GoldScout always went first, so if the GoldScout Companion app hadn't run for a few days you got old prices even after a fresh Auctionator scan. If the newest source has no price for an item, the next one is used. Settings shows which source Auto is using.
- New price source: **Gold Capped** (read through its public API). Pick it in Settings or leave Auto to use it when it's the newest.
- New **My crates** page (under My writs): lists the Waylaid Crates in your bags and bank, the Merchant's Favor they're worth, and the cheapest fill for each one. Materials you already have in your bags or bank count as free and are shared out between crates. Shows your Favor balance before and after, flags crates in the bank or above your level, and can send the materials you still need to Auctionator. Hover a crate for every fill option.
- The **Writ Planner** button on the auction house now sits just above the window's top-right corner. It used to go at the end of the bottom tab row, where other addons' tabs (Gold Capped, TSM, Auctionator and others) could push it off screen or hide it.

## 1.0.2 — 2026-12-12
Updated for the WoW Forever hotfix of 8 December 2026:
- Writ reputation is now 175 (Journeyman), 225 (Expert) and 300 (Artisan), up from 75 / 125 / 200.
- Writs are **one-time quests**: Writ Planner reads which ones your character has completed from the quest log and leaves them out of every plan for good. The "one hand-in per day" reminders are gone; extra copies of a completed writ are flagged so you can sell them.
- Expert writs need level 20 and Artisan writs level 35; plans skip writs your level can't do yet, and the tooltip says why.
- Tooltips and run totals show the gold each writ pays back when handed in (up to 1g / 2g 50s / 6g).
- **Road to Exalted** is no longer day by day: it takes the cheapest writs you haven't done, each once, until Exalted, and groups them into steps that end at each new standing. Any step can be loaded as a run. The budget is now a total budget. If you run out of writs it says where you'd stop.
- New **Quests** button on Road to Exalted counts the 7,000 rep from the two new one-time quests, You're Hired! and Special Deliveries.
- How to use has a "What changed on 8 December" section.

## 1.0.1 — 2026-12-09
- My writs: the Danger and Item cost columns no longer overlap.
- Plan your run and Find writs show the item cost and the writ cost in their own columns, next to the total. Both sort on click. "have" means you already have it (or are not buying it in your Writs setting).
- New **How to use** page explaining the Writs options (Buy writ + item / item only / writ only) and the Crates options (I have the crates / Buy crates on the AH), with worked examples. The Writs and Crates button tooltips point to it.
- Error log: Writ Planner now records its own problems (with the time, what it was doing and how often it happened). Type /writplan errors to see them, /writplan errors clear to empty the log. Errors are still passed on to BugSack or the game's error popup.
- New **My writs** page: every writ in your bags or bank, read automatically (nothing to type in), in route order by continent and zone. Each one shows its rep, the item to hand in (and whether you have it), who takes it and where, the danger level for your level, and what the item still costs.
- Writs or items in your bank are marked "in bank" so you know to take them out first. Plans and the checklist still go by your bags.
- Totals for rep waiting and items still to buy, with notes for spare copies, writs already handed in today and writs that give no rep for your faction.
- Waypoints for every writ on the page (TomTom, or a map pin at the first one without it) and a one-click Auctionator list for the missing items.
- Writ tooltips also show how many writs and items are in your bank.
- Merchant's Favor: a search box for crates or fill materials, like the website.

## 1.0.0 — 2026-11-26
- First release for WoW Forever (Interface 16001).
- Plan your run: cheapest gold per rep within your budget, rep target (dropdown: next standing, 250–5000, or no target) and level. Faction, rep and prices follow your character automatically.
- Reminder that each named writ can only be handed in once a day (tooltips, Plan your run, Road to Exalted).
- Plan your run headings sort on click: tick columns (not ticked / ticked first), Name and Zone and NPC A–Z / Z–A, Rep and Cost low–high / high–low; third click returns to planned order.
- Auto-ticking checklist (writ in bags, items in bags, turned in today) with manual ticks and Clear ticks; resets at the daily reset. Danger level (Deadly/Risky/Even/Easy/Trivial) has its own column. Tooltips show how many are listed on the AH.
- Road to Exalted: a day-by-day plan from your current rep to Exalted at current prices, with an optional daily budget, the standings reached each day, and one click to load today's writs. Click any day for its items, item and writ prices (live), cost and rep, and send that day's shopping list to Auctionator. Each named writ is handed in at most once a day; spare copies and items in your bags are used up on later days before buying more.
- Merchant's Favor: every Waylaid Crate ranked by gold per Favor with its cheapest fill at live prices (hover for all options), Favor balance, reward goals, crates-in-bags-first planning with an optional buy-crates-on-AH mode, and an Auctionator list.
- Run complete banner, Clear run, Plan another run today.
- Find writs: Writ, Item, Turn-in NPC, Tier, Rep, Continent and Zone filters (one search at a time, like the website), Clear filters and Reset all. Click a writ to add it to or remove it from your run. Click a column heading to sort (Writ A–Z / Z–A; Zone A–Z / Z–A; Rep, Level, Cost and /100 rep low–high / high–low).
- Shopping list, with one-click export to an Auctionator shopping list.
- Prices from GoldScout, Auctionator or TradeSkillMaster when installed. No prices are bundled; without a price addon it runs in rep-only mode.
- Licensed GPL-3.0-or-later (turn-in data derived from QuestieDB; see NOTICE.md).
- TomTom waypoints (or a Blizzard map pin without TomTom).
- Optional auction house scan for players without a price addon (read-only, throttled, only on button press; about 25 seconds for the whole auction house), saved per realm and faction; a Writ Planner button at the end of the auction house tab row (left-click open, right-click scan).
- Standalone window: opens anywhere and doesn't close other windows. Minimap button, Addon Compartment entry, /writplan.
