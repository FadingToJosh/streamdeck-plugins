# Free Game Drops for Stream Deck: help and support

Free Game Drops puts free game giveaways from the Epic Games Store, Steam, GOG and IndieGala on a Stream Deck key, a Stream Deck + dial, or the Stream Deck Neo infobar. When a giveaway is live that you haven't claimed, the key lights up and rotates through the cover art of each game, with the time left to grab it. Press it and the claim page for the game on the key opens in your browser, where you finish claiming it yourself. When everything is claimed, the key counts down to the next Epic drop.

Nothing is claimed automatically, and the plugin never asks for a store account or password.

Steam, GOG and IndieGala support is new in version 1.2.0. If you don't see those stores in the settings, update the plugin.

This folder holds the plugin's documentation. Support for all of FadingToJosh's Stream Deck plugins goes through this repository's issues. The plugin's source code isn't published here.

**Get it:** [Free Game Drops on the Elgato Marketplace](https://marketplace.elgato.com/product/free-game-drops-2b55e096-410e-4d1d-94eb-cf41677dfe71) (free).

**See it in your browser:** [demo](https://fadingtojosh.github.io/streamdeck-plugins/free-game-drops/demo/). It's a simulation: the games and their art are made-up placeholders, and time is sped up.

![Free Game Drops](images/thumbnail-1920x960.png)

![Review score badge](images/gallery-8-score.png)

## Setup

1. **Install** Free Game Drops from the [Elgato Marketplace](https://marketplace.elgato.com/product/free-game-drops-2b55e096-410e-4d1d-94eb-cf41677dfe71). Needs Windows 10+ or macOS 12+, and Stream Deck 7.6+.
2. **Place it.** Drag **Free Games** onto a key. It also works on a [Stream Deck + dial](#stream-deck--dials) and the [Neo infobar](#stream-deck-neo-infobar).
3. **Set your store country** in the key's settings if it isn't your Epic account's country, since giveaways and prices can differ by region.
4. **Pick your stores.** Epic Games Store, Steam and GOG start on. IndieGala starts off, because it's mostly small indie games, often with no end date.
5. **Optional:** skip free-to-play promos, set a minimum normal price, or turn off review scores. See [Settings](#settings).
6. **Claim.** When the key lights up, press it. The claim page for the game on the key opens in your browser, and the key moves on to the next game. On Epic that's the checkout page, where you click **Place Order**. For the other stores it's a GamerPower link that forwards to the giveaway.

There's no account or password to enter.

## Get help

- **Something isn't working?** [Open a bug report](https://github.com/FadingToJosh/streamdeck-plugins/issues/new?template=bug_report.yml) and pick Free Game Drops. Check [existing Free Game Drops issues](https://github.com/FadingToJosh/streamdeck-plugins/issues?q=is%3Aissue+%22Free+Game+Drops%22) first.
- **Idea or question?** [Open a feature request or question](https://github.com/FadingToJosh/streamdeck-plugins/issues/new?template=feature_request.yml).

## What the key shows

| Key | Meaning |
| --- | --- |
| Cover art, red stripe, `FREE 1/2` (Epic) or `STEAM 1/2`, `GOG 1/2`, `INDIEGALA 1/2` + time left | Free games you haven't claimed. A `~` before the time means it's approximate. With more than one, the key rotates every 4 seconds. |
| Epic's next game dimmed, green stripe, `✓ next` + countdown | Everything is claimed. The countdown shows days while 2 or more days remain, hours under 2 days, and hours and minutes under 2 hours. |
| Coloured number in the top-right corner | The percentage of Steam user reviews that are positive. Green 80+, light green 70 to 79, yellow 40 to 69, red below 40. |
| Grey `?` | No store could be reached. Pressing opens the free games page. |

**Press** opens the claim page (for Epic, checkout or the store page, whichever you choose in settings) for the game on the key, marks it claimed, and moves on to the next one. To open and mark every unclaimed game at once, change **Each key press opens** in settings.
**Hold** for over a second to mark the current games as unclaimed again, for example if you closed checkout without ordering. To bring back just one, click **undo** next to it in the settings.

The key can't see your game libraries, so "claimed" means "you pressed the key for it."

## Stream Deck + dials

Drag Free Games onto a dial. The touch strip shows one game at a time: cover art, title, platform or store, normal price and time left. A red stripe means unclaimed; green means everything is claimed, and the strip shows the next game with a countdown.

- **Turn** to browse the free games (or the upcoming ones once everything is claimed).
- **Press the dial or tap the strip** to open the selected game and mark it claimed.
- **Long-touch the strip** to hide that game. Untick it under Ignore in settings to bring it back.

![Stream Deck + touch strip](images/gallery-6-dial.png)

## Stream Deck Neo infobar

Drag Free Games onto the Neo's infobar. It shows how many games are left to claim and the time left on each, or, once everything is claimed, the countdown to the next drop. The infobar can't be pressed, so put the action on a key too if you want one-press checkout.

![Stream Deck Neo infobar](images/gallery-7-neo.png)

## Settings

- **When pressed, open:** Epic's checkout page or store page.
- **Each key press opens:** only the game shown (the default), or all unclaimed games, each in its own tab. Dials always open the selected game.
- **Epic Games Store, Steam, GOG, IndieGala:** turn each store on or off. Steam, GOG and IndieGala giveaways come from [GamerPower](https://www.gamerpower.com/). Offers that hand out keys through other sites are left out.
- **Skip free-to-play promos:** hides "giveaways" of games that are always free.
- **Show review score:** a badge in the corner of each game's art with the percentage of positive Steam user reviews: green 80 and up, light green 70 to 79, yellow 40 to 69, red below 40. Games that aren't on Steam under the same name, or have fewer than 10 reviews, show no badge.
- **Only games normally priced at least:** hides giveaways of games below a normal price you choose.
- **Ignore:** tick any game in the "Right now" list to hide it.
- **Store country:** the country your Epic account is set to. Giveaways and prices can differ by region.

Epic times come from the store's own UTC end dates, so daylight saving and your time zone are handled. End times for the other stores are approximate, because GamerPower doesn't give a time zone. The settings panel shows the next drop in your local time.

Requirements: Stream Deck 7.6 or later, macOS 12+ or Windows 10+.

## Privacy

The plugin collects no data and needs no login. It talks to Epic's public store endpoints and image server, GamerPower (for the other stores) and Steam (for review scores). See [PRIVACY.md](PRIVACY.md).

---

Free Game Drops is an independent project. It is not affiliated with or endorsed by Epic Games, Inc., Valve Corporation, GOG, IndieGala, GamerPower or Elgato. Epic Games and Epic Games Store are trademarks of Epic Games, Inc. Steam is a trademark of Valve Corporation; review scores come from Steam user reviews. Steam, GOG and IndieGala giveaway data comes from [GamerPower](https://www.gamerpower.com/).
