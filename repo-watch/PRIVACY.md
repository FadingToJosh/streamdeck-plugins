# Privacy policy: Repo Watch for Stream Deck

Repo Watch is a Stream Deck plugin that tracks GitHub repositories. It is not affiliated with or endorsed by GitHub, Inc.

_Last updated: 2026-12-01_

Repo Watch does not collect, sell, or share any personal data, and it contains no analytics, telemetry, or ads.

**What it stores, and where.** The list of repositories you track, what you've marked as seen, your polling interval, your language choice, and (if you add one) your GitHub personal access token. All of it is kept in Stream Deck's own plugin settings on your computer. The token is never shown back in the settings panel.

**How your token is stored.** Your token is stored unencrypted in Stream Deck's local settings on your computer. It is sent only to api.github.com over HTTPS. Repo Watch adds no encryption of its own, so any program running under your user account, or anyone who gets a copy of those settings (for example from a backup or a synced profile folder), could read it. That's why the setup guide asks for a fine-grained, read-only token limited to the repositories you track and with an expiry date: if it leaks, it can only read those repositories until it expires.

**Who it talks to.** Only GitHub's REST API (`api.github.com`), over HTTPS, to read commits, releases, issues, pull requests, GitHub Actions workflow runs, review requests and star counts for the repositories you added. Requests go directly from your computer to GitHub. GitHub's own privacy statement applies to those requests. Pressing a key, or the settings panel's **Create a read-only token on GitHub** button, opens a github.com page in your default browser.

**Deleting your data.** Remove a repo in the plugin's settings to delete its tracking state. Save an empty token field to delete the token. Uninstalling the plugin from Stream Deck deletes everything it stored. Deleting the token from the plugin doesn't revoke it: to do that, delete it in your GitHub token settings (https://github.com/settings/personal-access-tokens, or https://github.com/settings/tokens for a classic token).

**Contact.** Questions or requests: open an issue at https://github.com/FadingToJosh/streamdeck-plugins/issues
