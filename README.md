<p align="center">
  <img src="icon.png" alt="Melzo Upgrade" width="140">
</p>

<h1 align="center">Melzo Upgrade</h1>

<p align="center">
  <b>YouTube Music audio for Melzo.</b><br>
  Plays and downloads the song you are playing — the official recording, the official music video, or a music video uploaded by anyone.
</p>

<p align="center">
  <a href="https://github.com/prakha194/melzo--upgrade/releases/latest"><img src="https://img.shields.io/github/v/release/prakha194/melzo--upgrade?style=flat-square" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-green?style=flat-square" alt="License"></a>
  <a href="https://github.com/prakha194/melzo--upgrade/releases"><img src="https://img.shields.io/github/downloads/prakha194/melzo--upgrade/total?label=downloads&color=1DB954&style=flat-square" alt="Downloads"></a>
  <a href="https://github.com/prakha194/Melzo"><img src="https://img.shields.io/badge/made_for-Melzo-1DB954?style=flat-square" alt="Made for Melzo"></a>
</p>

🌐 **[Website: Melzo Upgrade extension](https://prakha194.github.io/Melzo/extensions.html)**

**One extension now.** This replaces the separate *Milton / YouTube Music Source* build: everything it did (direct id playback, Auto search source, download quality) lives here, on the stronger matching engine.

---

## Install

1. Melzo → **Settings → Extensions → Store**, install from `https://github.com/prakha194/melzo--upgrade`
2. **Settings → Playback → audio sources** → drag this extension **above Spotify**

3. **Other fork of myspoti, orpheon, etc also does support this extension**

## Rate it

The [Ratings issue](https://github.com/prakha194/melzo--upgrade/issues/1) is open with the `myspoti-ratings` label, so the store's **Rate it good / bad** buttons count for this extension. Vote with 👍 or 👎 there — Melzo's store shows those reactions as stars. Or tap 👍 in the extension's page inside Melzo's store.

## What it does

- **Playback** — matches the song's title, artist and length against YouTube Music's official catalogue, searching in the song's own language, and streams the AAC/M4A it finds.
- **Downloads** — the same file, saved by Melzo and kept offline.
- **Client fallback** — several YouTube clients are tried in turn, and the one that worked last time is tried first.
- **Video fallback** — if a song has no official audio track on YouTube Music, it plays the audio of the official music video instead.
- **Any music video** — when there is neither an official song nor an official music video, a music video uploaded by anyone is played, accepted only if its title matches and its length is within 8 s of the song, and never for a live, cover, remix or karaoke version.
- **Fewer round trips** — a resolve is the player plus one range check (the tail check was dropped: the head answer already carries the file's size), and a resolved song is kept for 30 minutes, up to 12 of them, so a repeat or the next song answers without a request.
- **Straight to the recording** — a song Melzo already knows by its YouTube id is played from that id, without a search, and the next song's answer is kept so pressing Next needs no request at all.
- **No match, no problem** — a song it can't match plays from Spotify as before.

## Settings

On the extension's page and in Melzo's **Settings → Playback**.

| Setting | Values | Default | What it does |
|---|---|---|---|
| Audio quality | `High`, `Medium`, `Low` | `High` | High keeps the best bitrate available, Medium aims at 128 kbps, Low takes the smallest file. It is also the ceiling for downloads: a download never comes out bigger than this |
| Search source | `Auto`, `YouTube Music`, `YouTube Video` | `Auto` | Auto goes official song → official music video → any music video; YouTube Music stops at the official song; YouTube Video starts at the music videos |
| Rate this extension | button | — | Shows where to vote: Rate it good / bad on this extension in the store, which is your 👍 or 👎 on the Ratings issue |

Permissions: *Play audio from elsewhere* (critical), *Provide downloads* (critical), *Its own settings*, *Use the internet*, *Show short messages* (the Rate button's thank-you). Hosts: `music.youtube.com`, `youtubei.googleapis.com`, `*.googlevideo.com`.

> [!NOTE]
> ### 📝 About This Repository
>
> This is the only extension now: it replaces the separate *Milton* and *YouTube Music Source* builds (`replaces` in the manifest offers to turn them off when you install this).
>
> Added on top of the original Melzo — Spotify Pro code, all without an app update:
>
> | Change | |
> |---|---|
> | 🎬 Music videos, official or uploaded by anyone | ✅ |
> | ⚡ Direct id playback and a 30-minute stream cache | ✅ |
> | ⚙️ Settings: audio quality, search source, Rate button | ✅ |
>
> ✅ **No app update needed.** Users can use it without updating their apps.
> 
## Credits

Built on other people's work, all GPL-3.0:

<p align="center">
  <a href="https://gitlab.com/solidsnakeater/youtubemusic-myspoti"><img src="https://img.shields.io/badge/streaming_engine-solidsnakeater-blue?style=flat-square" alt="solidsnakeater"></a>
  <a href="https://github.com/y-exe/orpheon-youtube-music"><img src="https://img.shields.io/badge/matching_engine-y--exe-blue?style=flat-square" alt="y-exe"></a>
</p>

- **solidsnakeater** — the streaming adaptation (`youtubemusic-myspoti`).
- **y-exe** — the original YouTube Music Download Helper: search, matching, verification.

## Licence

GPL-3.0 — see [LICENSE](LICENSE). Reuse it, keep these credits, publish your source under the same licence.

Maintained by [Prashant](https://github.com/prakha194).

<p align="center">
  <a href="https://prakha194.github.io/buy-me-a-coffee/"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee" height="44"></a>
  <a href="https://github.com/sponsors/prakha194"><img src="https://img.shields.io/badge/Sponsor_on_GitHub-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub" height="44"></a>
</p>
