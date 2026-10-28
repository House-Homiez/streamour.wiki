# Getting Started

## Prerequisites

- Node.js 20 or newer (the Docker image uses 22)
- `ffmpeg` and `ffprobe` on your PATH
  - Ubuntu/Debian: `sudo apt install ffmpeg`
  - macOS: `brew install ffmpeg`
- Docker with Compose v2 if you want to run the production image locally
- `gh` (GitHub CLI) logged in, for issues, PRs and deploys

## Clone and run

```bash
git clone https://github.com/SlimeyTurtles/streamour.git
cd streamour
npm install
```

Create `.env.local`:

```
AUTH_PASSWORD=anything-you-like
MEDIA_DIR=/absolute/path/to/your/media
```

`MEDIA_DIR` defaults to `./media` inside the repo if unset. Then:

```bash
npm run dev      # http://localhost:3000, log in with AUTH_PASSWORD
```

You'll want at least one show in your media folder. Layout is in [[Media Library]]. A single `.mkv` or `.mp4` in `Some Show/Season 1/` is enough.

## Running the container locally

Same thing production runs:

```bash
cp .env.example .env     # set AUTH_PASSWORD and MEDIA_PATH (host path to media)
docker compose up -d --build
docker compose logs -f
```

## Commands

| Command | What |
|---|---|
| `npm run dev` | Dev server via `server.js` wrapper (adds timestamps to logs) |
| `npm run build` | Production build. Run before opening a PR. |
| `npm run lint` | ESLint |
| `npm run start` | Serve the production build |

## Repo map

```
app/
  api/auth/login/      POST login, DELETE logout (7-day cookie)
  api/shows/           GET: scans the media folder → shows/seasons/episodes
  api/media/[...path]/ GET/HEAD: serves files; remuxes MKV→MP4 on the fly; extracts subs
  api/hls/[...path]/   HLS playlist/segments (pre-encoded via tools/generate-hls.py)
  login/  show/[id]/  watch/  updates/   pages
lib/changelog.ts       versioned changelog that drives /updates
middleware.ts          auth cookie check
tools/                 media prep scripts (thumbnails, subtitles, conversions, HLS)
.github/workflows/     manual deploy workflows (production, staging)
docker-compose*.yml    production, plus staging override
CLAUDE.md              short conventions file read by Claude Code sessions
```
