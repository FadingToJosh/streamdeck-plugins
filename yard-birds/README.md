# Yard Birds for Stream Deck: help and support

Yard Birds shows what your backyard bird station is hearing on a Stream Deck key, a Stream Deck + dial, or the Stream Deck Neo infobar. It works with **BirdNET-Pi** and **BirdNET-Go** stations on your own network. There's no MQTT broker to set up and nothing to install on the station.

This folder holds the plugin's documentation. Support for all of FadingToJosh's Stream Deck plugins goes through this repository's issues. The plugin's source code isn't published here.

**Status:** in testing, not on the Elgato Marketplace yet.

**See it in your browser:** [demo](https://fadingtojosh.github.io/streamdeck-plugins/yard-birds/demo/). It's a simulation: the birds are simple placeholder drawings and time is sped up.

![Yard Birds](images/thumbnail-1920x960.png)

## What it shows

| Action | Key | Stream Deck + dial | Neo infobar |
| --- | --- | --- | --- |
| **Latest Bird** | The last bird heard: photo, name, how long ago, and the station's confidence. | Turn to browse the last 50 birds. | Latest bird, time since and confidence. |
| **Today's Birds** | Each species heard today with a count badge. Press for the next one, or let it rotate. | Turn to browse today's species. | Selected species and today's species count. |
| **Bird Count** | A big number: species today, detections today, last hour, or all-time species. | Turn to switch the number. | Species and detections today. |

**Highlights:**

- A **gold NEW badge** (and gold bar) marks a species your station has never heard before.
- A **green bar** on Latest Bird marks a species' first call of the day, for as long as you choose (30 minutes by default).

![New species highlight](images/gallery-2-new.png)

## Setup

1. **Install** the plugin: double-click the `.streamDeckPlugin` file. Needs Windows 10+ or macOS 12+, and Stream Deck 7.6+.
2. **Place it.** In Stream Deck, open the **Yard Birds** category and drag **Latest Bird**, **Today's Birds** or **Bird Count** onto a key. All three also work on a [Stream Deck + dial](#stream-deck--dials) and the [Neo infobar](#stream-deck-neo-infobar).
3. **Point it at your station.** Click the key to open its settings. Under **Your bird station**:
   - **Station software:** BirdNET-Pi or BirdNET-Go.
   - **Station address:** the address you open your station at in a browser on this PC. BirdNET-Pi: for example `192.168.1.50` or `birdnetpi.local`. BirdNET-Go: include the port, for example `192.168.1.50:8080`.
   - Press **Save and test**. The line under it should say **Connected** with today's species and detections, and the latest bird.
4. **Optional:** under **What to show**, set **Minimum confidence**, **Highlight a species' first call of the day for**, **Show bird photos**, and **Check for new birds every**. These are shared by all Yard Birds keys.
5. **Per key:** Today's Birds has **Order** and **Move to the next species every**; Bird Count has **Big number**.

If a `.local` name doesn't work, use the station's IP address, and give the station a fixed address in your router so it doesn't change.

## Using it

| Where | Press | Hold or long-touch | Turn |
| --- | --- | --- | --- |
| Latest Bird key | Open this bird on your station | Check now | |
| Today's Birds key | Next species | Open this species on your station | |
| Bird Count key | Open today's detections on your station | Check now | |
| Latest Bird dial | Open this bird | Check now | Browse the last 50 birds |
| Today's Birds dial | Open this species | Change sort order | Browse today's species |
| Bird Count dial | Open today's detections | Check now | Switch the big number |

### Stream Deck + dials

![Dials](images/gallery-3-dial.png)

### Stream Deck Neo infobar

The Neo infobar is display only.

![Neo infobar](images/gallery-4-neo.png)

## What the key shows when something is wrong

| Key | Meaning |
| --- | --- |
| `SET UP ?` | No station address yet. Open the key's settings. |
| `BIRDS …` Listening | Waiting for the first answer from the station. |
| `STATION !` Can't reach station | The station didn't answer. The settings panel shows why (address not found, connection refused, timed out, or a login was asked for). |
| A name on a plain colored key | Photos are off, or the station has no photo for that species. |

## How it works

- **BirdNET-Pi** (Nachtzuster's fork and the original): Yard Birds reads the same pages your station's own website uses: today's detections, today's totals, and the station's photo for each species. To tell whether a species is new, it asks the station once a day for that species' history. It never changes anything on the station.
- **BirdNET-Go:** Yard Birds uses BirdNET-Go's built-in web API. Stations in **private mode** (login required) aren't supported yet.
- **Times:** BirdNET-Pi reports local times without a time zone, so Yard Birds reads them in your PC's time zone. If your PC and your station are set to different time zones, "how long ago" will be off. BirdNET-Go times carry their zone and are always right.
- **Photos** come from your station. A BirdNET-Pi only stores a link to each photo (on Wikimedia or Flickr), so the plugin downloads the photo from there. Turn photos off to avoid that.

## Get help

- **Something isn't working?** [Open a bug report](https://github.com/FadingToJosh/streamdeck-plugins/issues/new?template=bug_report.yml) and pick Yard Birds. Include your station type and what the settings panel says under **Save and test**.
- **Idea or question?** [Open a feature request or question](https://github.com/FadingToJosh/streamdeck-plugins/issues/new?template=feature_request.yml).
- **Privacy:** [privacy policy](PRIVACY.html).

---

Yard Birds is not affiliated with or endorsed by the Cornell Lab of Ornithology, Chemnitz University of Technology, or the BirdNET-Pi or BirdNET-Go projects.
