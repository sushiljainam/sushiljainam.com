# sushiljainam.com

Personal site at [sushiljainam.com](https://sushiljainam.com), served by GitHub Pages from this repo (`CNAME`). Plain static HTML, no build step.

## What's here

| Path | What it is |
| --- | --- |
| `index.html` | Home page: profile links, plus links to [tools.sushiljainam.com](https://tools.sushiljainam.com) and the Android apps page |
| `apks/` | Android apps page: one card per app with version, SHA-256 and download button |
| `resume/` | Resume page |
| `janmotsav/` | Hindi invitation card. `render-names.sh` renders one PNG per baby name into `janmotsav/out/` (gitignored) |
| `birth-celebration/` | Invitation page |

The web tools aren't in this repo. They live in their own repos and are deployed by `tools-hub` to tools.sushiljainam.com.

## Publishing

Commit, then push (via GitHub Desktop). GitHub Pages serves the new version within a minute or two.

## Releasing an APK

1. Create a GitHub release on this repo tagged `<app>-v<version>` (for example `siddhi-chess-v1.1`) and attach `<app>-<version>.apk`.
2. Update the app's card in `apks/index.html`: version, download URL and SHA-256 (`shasum -a 256 <file>.apk`).
3. Commit (`apks: <App> <version>`) and push.

## Analytics

The home page uses GA4 through `GA_ID` in `index.html`. It's empty for now, so nothing is sent; see `KANBAN.md`.

## To do

See [KANBAN.md](KANBAN.md).
