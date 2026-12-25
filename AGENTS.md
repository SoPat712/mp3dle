# Working on mp3dle

Guidance for anyone, human or coding assistant, changing this repository. `README.md` covers what the game does.

## Local notes first

If `docs/notes/AGENTS.md` exists on your machine, read it before anything else: it holds the maintainer's local working
notes and takes precedence over this file. The folder isn't part of the repository.

## What it is

A daily guess-the-song game for any SoundCloud artist, built with SvelteKit and TypeScript and deployed to Netlify.
There are no accounts and no database: progress lives in the player's browser, and two server routes read public data
from SoundCloud.

## Build and test

Node 24 or later (see `.nvmrc`).

```bash
npm ci
npm run dev        # local server
npm test           # unit tests; one file: npx vitest run src/lib/tracks.test.ts
npm run check      # types
npm run lint       # Prettier and ESLint
npm run build
```

Run the smallest test that proves a change while working, then all four checks once before committing. CI runs the same
four. The tests don't load the real SoundCloud widget, so try playback changes in a browser too.

## Layout

| Path                           | What it holds                                                                |
| ------------------------------ | ---------------------------------------------------------------------------- |
| `src/lib/Mp3dleGame.svelte`    | The player: daily and practice rounds, playback, sharing                     |
| `src/lib/retro/`               | The desktop, windows, taskbar, Start menu, artist search and shared controls |
| `src/lib/retro/tokens.css`     | Colors and fonts for light and dark                                          |
| `src/lib/tracks.ts`            | Catalog filtering, the daily pick and guess matching                         |
| `src/lib/game-state.ts`        | Saved games and stats                                                        |
| `src/lib/server/soundcloud.ts` | Artist search and catalog import                                             |
| `src/routes/api/soundcloud/`   | The two server routes, cached by Netlify                                     |

Tests sit beside the file they cover, as `name.test.ts`.

## Things that are easy to break

- **The daily song.** Everyone playing an artist on the same day gets the same song. The seed, the artist key and the
  filter rules in `tracks.ts` all decide it, so changing any of them can change today's answer.
- **Filter rules.** Every new rule needs tests for titles it removes and for similar titles it must keep.
- **Saved data.** Don't rename `localStorage` keys: people's games, stats and favorites live under them. Treat anything
  read back as untrusted and clean it up.
- **The SoundCloud widget.** Its methods throw once its iframe is gone, so stop using it before removing it.
- **SoundCloud's public data.** The interface isn't documented and can change. Show an error instead of an empty or
  made-up catalog, and only send requests to the expected SoundCloud hosts.

## Code conventions

- Prettier and ESLint settle the formatting: tabs, single quotes, 100 columns.
- Comments are short and say why. Keep them about the code: no names, conversation dates or ticket numbers.
- Use the existing windows, icons and tokens before adding new ones. Check light and dark, desktop and phone, and
  keyboard use.
- New dependencies need a good reason.

## Machine-specific settings

The app needs no API keys or environment variables. If you add a local setting, keep it in an ignored `.env` file, never
as a default in code.

## Commits and privacy

- Small commits. The subject says what changed for the player or the code, and the body says why.
- Never commit personal information, credentials, private addresses or real listening history. Released song and artist
  titles are fine in tests; use `example.com` and invented names for everything else.
- Don't commit session notes, prompts or chat logs.
- Date commits in UTC: `TZ=UTC git commit`.
