# Privacy policy: Yard Birds for Stream Deck

Yard Birds is a Stream Deck plugin that shows what your own BirdNET-Pi or BirdNET-Go bird station is hearing. It is not affiliated with or endorsed by the Cornell Lab of Ornithology, Chemnitz University of Technology, or the BirdNET-Pi or BirdNET-Go projects.

_Last updated: 2026-12-11 (version 1.0.0)_

Yard Birds does not collect, sell, or share any personal data, and it contains no analytics, telemetry, or ads. It has no account and asks for no password.

**What it stores, and where.** Only its settings: the station type (BirdNET-Pi or BirdNET-Go), the station address you type, the minimum confidence, whether to show photos, the highlight time, how often to check, and each key's own options (sort order, rotation, which number to show). They're kept in Stream Deck's own plugin settings on your computer, unencrypted, because none of them is a secret. Detections and photos are held in memory only while Stream Deck runs and are never written to disk by the plugin. Stream Deck's plugin log on your computer records each web request the plugin makes (address and result) for troubleshooting.

**Who it talks to.**

- **Your bird station**, at the address you enter (usually on your home network). On BirdNET-Pi it reads `todays_detections.php` (today's detections, today's totals, and once a day per species, that species' history to spot first-ever detections) and `/api/v1/image/…` (the photo your station chose). On BirdNET-Go it reads `/api/v2/detections/recent`, `/api/v2/analytics/species/daily` and `/api/v2/media/image/…`. On BirdNET-Pi it keeps the PHP session cookie the station sets, so the station doesn't start a new session on every check. It only reads; it never changes anything on the station.
- **The photo host your BirdNET-Pi chose.** BirdNET-Pi stores links to photos rather than the photos, so when "Show bird photos" is on, the plugin downloads each bird's photo from that link: usually Wikimedia (`upload.wikimedia.org`) or Flickr (`live.staticflickr.com` or `farm*.static.flickr.com`). These requests carry no account or personal information beyond what any web request carries (your IP address and a user agent naming the plugin). BirdNET-Go stations serve photos themselves, so no third-party host is contacted. Turning photos off stops these requests.
- Pressing a key opens your station's web page in your default browser. Nothing else is contacted.

**Deleting your data.** Uninstalling the plugin from Stream Deck deletes its settings. Clearing the station address in the settings stops all requests.

**Contact.** Questions or requests: open an issue at https://github.com/FadingToJosh/streamdeck-plugins/issues
