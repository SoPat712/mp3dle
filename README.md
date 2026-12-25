<div align="center">

<img src="static/favicon.svg" width="96" alt="">

# mp3dle

**A daily guess-the-song game for any SoundCloud artist.**

[Play it at mp3dle.joshpatra.me](https://mp3dle.joshpatra.me)

[![CI](https://github.com/SoPat712/mp3dle/actions/workflows/ci.yml/badge.svg)](https://github.com/SoPat712/mp3dle/actions/workflows/ci.yml)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-0e6f9f)](LICENSE)

</div>

![The mp3dle player on try 3 of a Maisie Peters daily song, with her stats and favorite artists on the desktop](docs/screenshots/desktop.png)

Pick an artist and you get one of their songs, one second of it to start. You have six tries, and every wrong guess or
skip gets you a longer clip, up to 16 seconds. There's a new song every day at midnight your time, and everyone playing
that artist gets the same one.

It looks like an old desktop because music players used to be fun! The game is a player app in a window, with a Start
menu, a readme and a stats spreadsheet. On a phone the player fills the screen.

## What you can do

- Play almost any public SoundCloud artist. Search shows upload and follower counts, so you can tell which FLO is the
  real one
- Keep going after the daily song with practice rounds, which don't touch your stats or streak
- Star artists to keep them on the desktop, or in the Start menu on a phone
- See your streak and guess distribution for each artist, and share your result
- Switch between light and dark, or let it follow your system

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/find-artist.png" alt="Searching for flo, with FLO and similarly named profiles and their track and follower counts"></td>
    <td width="50%"><img src="docs/screenshots/solved-dark.png" alt="A Rex Orange County practice round solved on the second try, in dark mode"></td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/phone-light.png" width="32%" alt="An ADÉLA daily song on a phone in light mode">
  <img src="docs/screenshots/phone-dark.png" width="32%" alt="A solved FLO practice round on a phone in dark mode">
</p>

## Which songs are in it

Every public track on the artist's own profile that's at least 17 seconds long, minus the ones that wouldn't be fair:
remixes, live and acoustic versions, instrumentals, sped-up and slowed edits, covers, snippets, interviews,
commentary, and full mixtapes. Features stay in, and so does Taylor's Version. If a song was uploaded twice, it only counts once.

It works from titles, so to be entirely honest, something odd gets through now and then. If you get a daily "song" that
isn't one, please [open an issue](https://github.com/SoPat712/mp3dle/issues) with the artist and the title!

Playback is SoundCloud's own player. Some artists only allow a 30 second preview there, and some songs won't play in
every browser. I can't do much about either one, unfortunately.

## Privacy

There are no accounts, analytics or ads. Your games, stats and favorites stay in your browser, and you can clear them
from the About window. Artist searches go through this site's server to SoundCloud, and the audio comes from SoundCloud
directly, so its own privacy policy applies to the player.

## Running it yourself

You'll need Node 24 or later. There are no API keys to set up.

```bash
git clone https://github.com/SoPat712/mp3dle.git
cd mp3dle
npm install
npm run dev -- --open
```

To host your own, connect the repository to Netlify; `netlify.toml` has the build settings. One warning: mp3dle reads
the same public data SoundCloud's website uses, which isn't a documented API, so it could break if they change it.

## Contributing

Bug reports, ideas and pull requests are all welcome. [AGENTS.md](AGENTS.md) has the code layout, the checks to run and
the things that are easy to break. For a security problem, please follow [SECURITY.md](SECURITY.md) instead of opening
an issue.

## Support

mp3dle is free and open source. If you enjoy it and want to help out, there's
[Ko-fi](https://ko-fi.com/joshpatra), [Buy Me a Coffee](https://buymeacoffee.com/treeman183) and
[GitHub Sponsors](https://github.com/sponsors/SoPat712). Thank you!

## License

[GPL-3.0](LICENSE). mp3dle isn't part of SoundCloud, and the songs and artwork belong to their owners.
