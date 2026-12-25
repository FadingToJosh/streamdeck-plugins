# Privacy policy: Free Game Drops for Stream Deck

Free Game Drops is a Stream Deck plugin that shows giveaways from the Epic Games Store, Steam, GOG and IndieGala. It is not affiliated with or endorsed by Epic Games, Inc., Valve Corporation, GOG, IndieGala or GamerPower.

_Last updated: 2026-12-24_

Free Game Drops does not collect, sell, or share any personal data, and it contains no analytics, telemetry, or ads. It never asks for your store accounts, password, or any login.

**What it stores, and where.** Your settings (store country, stores, filters, ignored games) and the list of current giveaways you've pressed the key for. All of it is kept in Stream Deck's own plugin settings on your computer. Entries are removed automatically after the giveaway ends or leaves the list.

**Who it talks to.** Epic's public store endpoints that the Epic Games Store website itself uses (`store-site-backend-static-ipv4.ak.epicgames.com` for giveaways) and Epic's image server (`cdn1.epicgames.com`) for cover art. When Steam, GOG or IndieGala is on, it reads the giveaway list and cover art from GamerPower (`www.gamerpower.com`). When "Show review score" is on, it also looks up each game by its title on Steam (`store.steampowered.com` and `api.steampowered.com`) to read its user review summary. These requests carry no account information. Requests go directly from your computer to Epic, Valve and GamerPower, and their own privacy policies apply to them. Pressing the key opens a page in your default browser: the store itself for Epic, or a GamerPower link that forwards to the store for the others.

**Deleting your data.** Uninstalling the plugin from Stream Deck deletes everything it stored. Holding the key clears the pressed games for the current giveaway.

**Contact.** Questions or requests: open an issue at https://github.com/FadingToJosh/streamdeck-plugins/issues
