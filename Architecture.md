# Architecture

One Next.js app in one container, plus a Postgres container beside it (Prisma, `lib/db.ts`, migrations applied on container start). The database holds the `users` and `sessions` tables but nothing reads them yet: until the Foundation work on the [[Roadmap]] lands, state that needs to persist still lives on disk (the media folder) or in the viewer's browser (`localStorage`).

## Request flow

```
browser ──► middleware.ts ─── no auth cookie ──► /login
               │ cookie ok
               ▼
        page (home / show / watch / updates)
               │
               ├── GET /api/shows            scans MEDIA_DIR → JSON tree of shows
               ├── GET /api/media/<path>     file bytes, or ffmpeg stream for MKV
               │        ?subtitle=auto|<n>   extract embedded track → VTT
               └── GET /api/hls/<path>       HLS playlist + segments (generated into /cache on first play)
```

## Pieces

- **Auth** (`app/api/auth/login`, `middleware.ts`): single shared password from `AUTH_PASSWORD`; success sets a 7-day cookie that the middleware checks on every non-login route.
- **Scanner** (`app/api/shows`): walks `MEDIA_DIR` on each call. Cheap because it's just `readdir`; no caching layer.
- **Media route** (`app/api/media/[...path]`): the interesting one.
  - Non-MKV files: plain static serving with HTTP range support (needed for seeking).
  - MKV: spawns `ffprobe` to get codec + duration, then `ffmpeg` to remux (or transcode when the codec isn't H.264) into fragmented MP4 streamed to the response. Seeking is implemented by restarting ffmpeg at an offset.
  - Subtitles: `ffmpeg` extracts the chosen embedded track and converts to VTT; external `.srt` is converted in-process.
- **HLS route** (`app/api/hls/[...path]`): what the player uses for MKV. Looks for a complete playlist in the cache volume (`/cache/hls/<Show>/<Season>/<file>.mkv/`), then for a legacy `<file>.mkv.hls/` folder next to the source, and otherwise runs `ffmpeg` to generate into the cache.
- **Paths** (`lib/media-path.ts`, `lib/cache.ts`): every route turns URL segments into a filesystem path with `resolveMediaPath()`, which refuses anything outside the media folder. `lib/cache.ts` maps a media path to its place in the cache.
- **Player** (`app/watch/page.tsx`): native `<video>`; progress saved to `localStorage` every few seconds and cleared past 95%; subtitle position/sync and volume persisted the same way; auto-plays the next episode.
- **Updates page** (`app/updates`, `lib/changelog.ts`): static data; the first entry's version is the current site version shown in the header.

## Operational shape

- Built with the multi-stage `Dockerfile` into a `node:22-alpine` runtime with `ffmpeg`; runs as a non-root user; Next standalone output.
- `docker-compose.yml` mounts the media folder read-only, mounts a writable `/cache` volume for generated HLS and thumbnails, and has a healthcheck against `/api/health`.
- Both environments and the deploy mechanics: [[Deploying]].

## Things to know before changing playback

- Every MKV viewer costs one ffmpeg process on the server for the duration of playback. Transcodes are CPU-bound; the box is a laptop.
- `Cache-Control: no-cache` on remuxed streams is deliberate; the output isn't byte-stable between runs.
- The browser only gets `video/mp4` for MKV, so `.mkv` in a URL is a hint for the player (it uses it to decide whether to request embedded subtitles), not a content type.
