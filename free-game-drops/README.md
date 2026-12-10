# Free Game Drops for Stream Deck: help and support

Free Game Drops puts the Epic Games Store's free game giveaways on a Stream Deck key, a Stream Deck + dial, or the Stream Deck Neo infobar. When a giveaway is live that you haven't claimed, the key lights up and rotates through the cover art of each game, with the time left to grab it. Press it and each game's checkout page opens in your browser, where you click **Place Order** yourself. When everything is claimed, the key counts down to the next drop.

Nothing is claimed automatically, and the plugin never asks for your Epic account or password.

This folder holds the plugin's documentation. Support for all of FadingToJosh's Stream Deck plugins goes through this repository's issues. The plugin's source code isn't published here.

**Get it:** [Free Game Drops on the Elgato Marketplace](https://marketplace.elgato.com/product/free-game-drops-2b55e096-410e-4d1d-94eb-cf41677dfe71) (free).

**See it in your browser:** [demo](https://fadingtojosh.github.io/streamdeck-plugins/free-game-drops/demo/). It's a simulation: the games and their art are made-up placeholders, and time is sped up.

![Free Game Drops](images/thumbnail-1920x960.png)

![Review score badge](images/gallery-8-score.png)

## Setup

1. **Install** Free Game Drops from the [Elgato Marketplace](https://marketplace.elgato.com/product/free-game-drops-2b55e096-410e-4d1d-94eb-cf41677dfe71). Needs Windows 10+ or macOS 12+, and Stream Deck 7.6+.
2. **Place it.** Drag **Free Games** onto a key. It also works on a [Stream Deck + dial](#stream-deck--dials) and the [Neo infobar](#stream-deck-neo-infobar).
3. **Set your store country** in the key's settings if it isn't your Epic account's country, since giveaways and prices can differ by region.
4. **Optional:** skip free-to-play promos, set a minimum normal price, or turn off review scores. See [Settings](#settings).
5. **Claim.** When the key lights up, press it. Each game's checkout page opens in your browser, where you click **Place Order** yourself.

There's no account or password to enter.

## Get help

- **Something isn't working?** [Open a bug report](https://github.com/FadingToJosh/streamdeck-plugins/issues/new?template=bug_report.yml) and pick Free Game Drops. Check [existing Free Game Drops issues](https://github.com/FadingToJosh/streamdeck-plugins/issues?q=is%3Aissue+%22Free+Game+Drops%22) first.
- **Idea or question?** [Open a feature request or question](https://github.com/FadingToJosh/streamdeck-plugins/issues/new?template=feature_request.yml).

## What the key shows

| Key | Meaning |
| --- | --- |
| Cover art, red stripe, `FREE 1/2` + time left | Free games you haven't claimed. With more than one, the key rotates every 4 seconds. |
| Next game's art dimmed, green stripe, `✓ next` + countdown | Everything is claimed. The countdown shows days while 2 or more days remain, hours under 2 days, and hours and minutes under 2 hours. |
| Coloured number in the top-right corner | The percentage of Steam user reviews that are positive. Green 80+, light green 70 to 79, yellow 40 to 69, red below 40. |
| Grey `?` | The store couldn't be reached. Pressing opens the free games page. |

**Press** opens the checkout page (or the store page, if you choose that in settings) for every unclaimed game, and marks them claimed.
**Hold** for over a second to mark the current games as unclaimed again, for example if you closed checkout without ordering.

The key can't see your Epic library, so "claimed" means "you pressed the key for it."

## Stream Deck + dials

Drag Free Games onto a dial. The touch strip shows one game at a time: cover art, title, platform, normal price and time left. A red stripe means unclaimed; green means everything is claimed, and the strip shows the next game with a countdown.

- **Turn** to browse the free games (or the upcoming ones once everything is claimed).
- **Press the dial or tap the strip** to open the selected game and mark it claimed.
- **Long-touch the strip** to hide that game. Untick it under Ignore in settings to bring it back.

![Stream Deck + touch strip](images/gallery-6-dial.png)

## Stream Deck Neo infobar

Drag Free Games onto the Neo's infobar. It shows how many games are left to claim and the time left on each, or, once everything is claimed, the countdown to the next drop. The infobar can't be pressed, so put the action on a key too if you want one-press checkout.

![Stream Deck Neo infobar](images/gallery-7-neo.png)

## Settings

- **When pressed, open:** the checkout page or the store page.
- **Skip free-to-play promos:** hides "giveaways" of games that are always free.
- **Show review score:** a badge in the corner of each game's art with the percentage of positive Steam user reviews: green 80 and up, light green 70 to 79, yellow 40 to 69, red below 40. Games that aren't on Steam under the same name, or have fewer than 10 reviews, show no badge.
- **Only games normally priced at least:** hides giveaways of games below a normal price you choose.
- **Ignore:** tick any game in the "Right now" list to hide it.
- **Store country:** the country your Epic account is set to. Giveaways and prices can differ by region.

Times come from the store's own UTC end dates, so daylight saving and your time zone are handled. The settings panel shows the next drop in your local time.

Requirements: Stream Deck 7.6 or later, macOS 12+ or Windows 10+.

## Privacy

The plugin collects no data and needs no login. It talks only to Epic's public store endpoints and image server. See [PRIVACY.md](PRIVACY.md).

---

Free Game Drops is an independent project. It is not affiliated with or endorsed by Epic Games, Inc. or Elgato. Epic Games and Epic Games Store are trademarks of Epic Games, Inc. Steam is a trademark of Valve Corporation; review scores come from Steam user reviews.
