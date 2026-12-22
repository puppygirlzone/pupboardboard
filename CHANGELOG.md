# Changelog

What changed in each release of pupboard. Versions follow [semantic versioning](https://semver.org): the last number is for fixes, the middle one for new features, and the first one for changes that would break an existing setup (none so far).

Downloads: [Releases](https://github.com/puppygirlzone/pupboardboard/releases). Docker: `ghcr.io/puppygirlzone/pupboardboard` (`latest`, or a version such as `1.3`).

## [Unreleased]

### Changed
- The licence is now MIT + NO CLAUDE. Releases before this stay GPL v3 or later.

## [1.6.1] - 2026-11-20

### Fixed
- Gaming: Roblox play is now counted when you play through **Cordial** or **Quadra** on Linux, not just Sober. Bloxstrap and Fishstrap on Windows keep working. pupboard reads every client it finds, so switching clients doesn't lose any time.

## [1.6.0] - 2026-11-20

### Added
- Gaming: **Roblox**. Each Roblox experience you play shows up next to your Steam games, with how long you played it this week, in the list and the donut chart. If Roblox runs on the same computer as pupboard (Windows, macOS, or Sober on Linux), just add your profile link in Settings → Gaming (Roblox). To count play on your phone or console too, add a Roblox login cookie (see docs/Customise.md). Roblox keeps no play history, so counting starts when you set it up.

### Changed
- The Settings page is split into tabs (Gaming, Music, Media, News and General) instead of one long scroll. Each tab is named after the dashboard card it changes. One **Save all** button, always in reach at the bottom, saves every tab at once; tabs with unsaved changes get a dot, and if something needs fixing the page opens that tab and puts the cursor in the field. The page remembers the tab you were on.
- Settings: the Music card's help now says the real order “Automatic” picks services in (Navidrome, then Spotify direct, then ListenBrainz).

## [1.5.0] - 2026-11-18

Thanks to Bird for testing "On this PC" on Windows.

### Added
- Music: an optional **On this PC** line shows the song a music player on your computer is playing, with its album art (Linux and Windows, when pupboard runs on that computer). Turn it on in Settings → Music card, or `LOCAL_NOW_PLAYING=on`. Your stats still come from your music service.

## [1.4.2] - 2026-11-18

### Fixed
- Steam game art and your profile picture no longer flash as empty boxes with text when you open the overview or switch to Gaming. Pictures are loaded ahead of time and kept ready, and one that is still loading shows a soft tile instead of a white box.

## [1.4.1] - 2026-11-13

### Changed
- Easier updates for the downloads: every zip now unzips to a folder called just `pupboard`. On Windows, extract a new version over the old one and choose to replace the files; your settings, feeds and gaming history are kept.

## [1.4.0] - 2026-11-12

Thanks to Bird for testing pupboard and suggesting everything in this release: launching games from Steam, keeping background apps out of your hours, smoother text, and the Settings page fixes.

### Added
- Gaming: click a game's name to launch it in Steam (on a computer with Steam installed; your browser asks the first time). Prefer the Steam store page? Choose it in Settings → Gaming (`STEAM_LINKS=store`).

### Fixed
- Gaming: apps that run in the background, such as Soundpad, Bongo Cat and Wallpaper Engine, no longer count as games or flood your hours. Change the list in Settings → Gaming, or with `STEAM_HIDE` ("none" counts everything).
- Text could look jagged or pixelated around the edges on normal-density screens; letters now keep their smooth shape.
- Settings: the "Showing now" line under the Music and Media card choices no longer overlaps the dropdown.
- Settings: the Spotify buttons sit at the bottom of their box, with Disconnect as a small red button on the right; the "Connected since" date that got in the way is gone.

## [1.3.1] - 2026-11-12

### Changed
- The secret-word box (five taps on the greeting) is one joined pill: the text field with the OK button as its end, and no extra highlight ring.
- Every release now has readable notes, collected in `CHANGELOG.md` (also included in the downloads).

## [1.3.0] - 2026-11-12

### Added
- **Deal prices in your currency:** choose US dollars, Australian dollars or British pounds in Settings → Game deals (`DEALS_CURRENCY`).
  - Steam sales show Steam's real local price. A game that's on sale in the US but not where you are is left out.
  - **GOG sales**, a new section, priced in your currency.
  - **Epic's free games** with their real local "was" price.
  - Free games from other stores only have a US price, so theirs is converted at the day's exchange rate (European Central Bank, via Frankfurter) and marked "≈".
  - Still no accounts or keys.

### Changed
- If Steam's local prices can't be fetched, the US price is shown and labelled "US$" rather than hiding the deal.
- The test suite is leaner (183 → 107 tests) with the same checks.

## [1.2.0] - 2026-11-12

### Added
- A **menu button** (≡) in the top bar: the theme picker, day/night switch and Settings slide out of it.
- More hidden surprises. Tap the greeting five times to try a secret word (works on phones).

### Fixed
- A broken or hostile news feed could freeze pupboard for minutes; feeds are now read in a way that stays fast on any input.
- Spotify could sign you out at random when its sign-in refreshed; it now refreshes once at a time.
- When a source sends a huge response, pupboard stops reading it as soon as it's too big, instead of loading it all first.
- Some numbers from Jellyfin weren't escaped before being shown.
- Switching Steam accounts no longer mixes the two accounts' play history in "last 7 days".
- A malformed request to the Settings page could hang instead of getting an error.

### Security
- When pupboard only listens on your own computer (the download's default), it now refuses requests that use any other host name, which stops a web page from reading your stats through your browser.

## [1.1.0] - 2026-11-12

### Added
- **Spotify**, two ways: through [ListenBrainz](https://listenbrainz.org) (no keys, just a username) or directly with Spotify sign-in (needs Premium and your own free Spotify developer app).
- **Letterboxd:** films you've watched, with ratings and posters. Just a username.
- **Game deals:** free-to-keep PC games and the best Steam sales, with nothing to set up.
- Choose which service fills the Music and Media cards in Settings; "Automatic" picks the first one set up.
- Steam accepts your **profile link** (or custom name) instead of the 17-digit SteamID.

### Changed
- Default news feeds are now gaming: Steam News, GamingOnLinux, r/GameDeals and Rock Paper Shotgun. Your own feed list isn't affected.
- Without Jellyfin, the Media card shows game deals instead of "Not set up".

## [1.0.0] - 2026-11-12

First public release.

### Added
- Animated stats homepage for Steam playtime, Navidrome music, Jellyfin media and RSS/Atom news, with themes, day/night mode and an animated dot-grid background.
- **Download and double-click** zips for Windows, macOS and Linux with Node.js included, and a **Settings page** in the browser, so no terminal or `.env` editing is needed.
- **Docker image** on ghcr.io (amd64 and arm64), with Compose and Dockge support.
- Copes with unreliable services: timeouts, retries, cached data marked **Offline** or **Partial**, and "—" instead of a misleading 0.

[Unreleased]: https://github.com/puppygirlzone/pupboardboard/compare/v1.6.1...HEAD
[1.6.1]: https://github.com/puppygirlzone/pupboardboard/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/puppygirlzone/pupboardboard/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/puppygirlzone/pupboardboard/compare/v1.4.2...v1.5.0
[1.4.2]: https://github.com/puppygirlzone/pupboardboard/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/puppygirlzone/pupboardboard/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/puppygirlzone/pupboardboard/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/puppygirlzone/pupboardboard/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/puppygirlzone/pupboardboard/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/puppygirlzone/pupboardboard/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/puppygirlzone/pupboardboard/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/puppygirlzone/pupboardboard/releases/tag/v1.0.0
