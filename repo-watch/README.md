# Repo Watch for Stream Deck: help and support

Repo Watch is a Stream Deck plugin that tells you when GitHub repositories you follow have **something new you haven't seen yet**: commits, releases, new issues, new pull requests, failed CI on the default branch, and review requests for you. It also shows each repo's stars, flashes "+N" when new ones arrive, and celebrates star milestones. Press a key to open what changed, and hold it to mark it seen. You choose per repo what it alerts on.

This folder holds the plugin's documentation. Support for all of FadingToJosh's Stream Deck plugins goes through this repository's issues. The plugin's source code isn't published here.

**Try it in your browser:** [interactive demo](https://fadingtojosh.github.io/streamdeck-plugins/repo-watch/demo/) (a simulation that uses the plugin's real key drawing).

## Setup

1. **Install** Repo Watch from the [Elgato Marketplace](https://marketplace.elgato.com/product/repo-watch-cff997bb-5b9d-49e8-9189-a388d11728e0). It's free. Needs Windows 10+ or macOS 12+, and Stream Deck 7.6+. Its actions are in the **Repo Watch** category.
2. **Drag Repo Tracker onto a key** (or a Stream Deck + dial) for each repository you want to follow.
3. **Pick the repo.** In the key's settings, type it into **Tracked repos** as `owner/repo` and click **Add**. A full github.com link works too. The new repo is selected under **This key → Repository**. Everything already in the repo counts as seen, so only changes after you add it light up the key.
4. **Choose the alerts** under **Alert on**: Commits, Releases, New issues, New PRs, Failed CI, Review requests and Stars. All of them are on for a new repo.
5. **Optional: add a token.** Public repos work without one but are checked less often. Private repos and review requests need one. Click **Create a read-only token on GitHub**, paste the token into **Token** and click **Save**. See [Creating a read-only token](#creating-a-read-only-token).
6. **Optional:** set **Check every** (15 minutes by default) and **Language**.
7. **Optional: add Update Alert** to a key, a dial or the Neo infobar. It counts every tracked repo with something new and cycles through them.

Then press a lit key to open what changed, and hold it to mark it seen. See the [Quick reference](#quick-reference).

## Get help

- **Something isn't working?** [Open a bug report](https://github.com/FadingToJosh/streamdeck-plugins/issues/new?template=bug_report.yml). Check [existing Repo Watch issues](https://github.com/FadingToJosh/streamdeck-plugins/issues?q=is%3Aissue+%22Repo+Watch%22) first.
- **Idea or question?** [Open a feature request or question](https://github.com/FadingToJosh/streamdeck-plugins/issues/new?template=feature_request.yml).
- **Never paste your token** into an issue. If you think you've exposed it, revoke it in your [GitHub token settings](https://github.com/settings/personal-access-tokens) and make a new one.

## Creating a read-only token

A token is optional for public repos and required for private ones and for review request alerts. Without one, the plugin checks less often to stay inside GitHub's limit of 60 requests an hour. The token is stored unencrypted in Stream Deck's settings on your computer (see the [privacy policy](PRIVACY.md)), so make it fine-grained, read-only, limited to the repos you track, and expiring. The guide shows how, and what to do if your organization blocks fine-grained tokens:

[English](token-guide/en.md) · [Deutsch](token-guide/de.md) · [Español](token-guide/es.md) · [Français](token-guide/fr.md) · [日本語](token-guide/ja.md) · [한국어](token-guide/ko.md) · [Português](token-guide/pt.md) · [Русский](token-guide/ru.md) · [简体中文](token-guide/zh_CN.md)

The translations are machine-generated. If you spot a mistake, please open an issue.

## Quick reference

| | Key | Stream Deck + dial |
| --- | --- | --- |
| **Repo Tracker**: open the most urgent new change (failed run, PR, issue, release, commits) | Press | Press, or tap the strip |
| **Repo Tracker**: totals when nothing is new | Press | Press |
| **Repo Tracker**: mark seen | Hold ~0.5 s | Hold, or long-touch the strip |
| **Update Alert**: next repo with changes | Press | Turn, or press |
| **Update Alert**: mark the shown repo seen | Hold | Hold, or long-touch |
| **Update Alert**: mark all seen | Hold on the count | Hold on the count |

On a Stream Deck Neo, Update Alert can go on the Infobar. It shows the count and cycles through updated repos. The Infobar is display-only.

Requirements: Stream Deck 7.6 or later, macOS 12+ or Windows 10+.

## Privacy

The plugin collects no data. It talks only to GitHub's API. See [PRIVACY.md](PRIVACY.md).

---

Repo Watch is an independent project. It is not affiliated with or endorsed by GitHub, Inc. or Elgato. GitHub is a trademark of GitHub, Inc.
