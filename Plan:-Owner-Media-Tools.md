# Plan: Owner Media Tools

Let owners prepare media from the website instead of SSH: generate thumbnails and process MKV sources into HLS, watch progress, and retry failures. The CLI scripts in `tools/` remain for bulk work; the web UI calls the same ffmpeg logic.

Depends on [[Plan: Foundation]] (roles, database, writable cache volume).

## What exists today

- `/api/hls/[...path]` generates HLS **on demand** when a player asks for a playlist that doesn't exist, writing to `<file>.mkv.hls/` next to the source, and reports progress to the player while it works.
- `tools/generate-hls.py` does the same in bulk from a shell, with timeouts and skips.
- `tools/generate-thumbnails.py` grabs a frame at 10% of each video.
- Production mounts media **read-only**, so on-demand generation can't actually write there. This is the main thing the Foundation's `/cache` volume fixes.

Terminology we settled on: **MKV is the raw source; HLS is the processed, play-ready form.** MP4 sources play directly and need no processing.

## Goals

1. An **Admin → Media** page listing every show/season/episode with its processing state: raw only, processing (with %), ready, failed.
2. Actions per episode, season, show, or everything: *Process to HLS*, *Generate thumbnail*, *Regenerate*, *Delete generated*.
3. A **job queue** that runs ffmpeg work one at a time (configurable), survives app restarts, and shows live progress.
4. Thumbnail picker: preview frames at a few timestamps, choose one, or upload an image for the show poster.
5. A **Rescan** button and a "new files found" indicator so the owner knows when something was added on disk.

## Design

### Job queue

```
media_jobs   id, type (hls|thumbnail|probe), episode_key, status (queued|running|done|failed|cancelled),
             progress_pct, log_tail, attempts, created_by, created_at, started_at, finished_at, error
```

- Jobs are rows; a single in-process worker loop in the Next server claims the next `queued` job (`FOR UPDATE SKIP LOCKED`) and spawns ffmpeg. Concurrency 1 by default because the server is a laptop and live transcodes for viewers compete for the same CPU. Owners can set 2.
- Progress parsed from ffmpeg's `-progress pipe:1` output (out_time vs duration), stored every few seconds, streamed to the page over Server-Sent Events.
- On app start, any `running` job is marked `failed` with "interrupted by restart" and re-queued once.
- Cancel = kill the ffmpeg process, delete partial output.
- Output goes to `/cache/hls/<episode_key>/` and `/cache/thumbnails/<episode_key>.jpg`. The player's HLS lookup and the scanner's thumbnail lookup read from the cache first.

The existing on-demand generation in the HLS route becomes "enqueue a job and tell the player it's processing" instead of running ffmpeg inside a request. That removes the long-running request and the duplicate-generation race.

### Processing settings

Per job type, with sane defaults and an owner-editable settings panel: H.264 preset/CRF, audio codec, segment length, whether to burn in or sidecar subtitles, and "skip if source is already H.264 MP4". Stored in the `settings` table under an `admin:` prefix.

### Media page

Tree view (show → season → episode) with status chips and a bulk-select toolbar. Top bar: queue summary (3 running / 12 queued), pause queue, concurrency. A "Jobs" tab lists history with logs for failed ones.

### Thumbnails

- Episode: default frame at 10%; the picker shows frames at 10/25/50/75% to choose from; stored in cache.
- Show poster: pick from any episode frame or upload an image (posters are small; store in cache, not the source library).

### Safety

- Owner-only, double-checked server-side on every job endpoint.
- Never writes into the source library; never deletes sources. "Delete generated" removes only cache output.
- Disk check before each job: refuse to start if the cache volume has under a configurable free space (default 10 GB) and surface that on the page.
- Server load indicator (1-minute load average, free disk) on the admin page so an owner can see why things are slow.

## Open questions

- Should processing to HLS be automatic for new MKV files (a watcher or periodic scan) in addition to manual? (Suggested: manual first; add "auto-process new files" as a toggle later.)
- Keep legacy `<file>.mkv.hls/` folders that already exist on disk as valid, or migrate them into the cache once? (Suggested: honour them as fallback, offer a one-click "move to cache".)
- Is a separate worker container better than an in-process loop? In-process is simpler and keeps one deployable; a worker container isolates CPU and restarts. Start in-process; the job table makes extracting a worker later straightforward.

## Proposed issues

1. `media_jobs` table and in-process worker with ffmpeg progress parsing, restart recovery, cancel. *(Feature, L)*
2. HLS route: enqueue instead of inline generation; read from cache with legacy fallback. *(Chore, S)*
3. Admin → Media page: tree with statuses, per-item and bulk actions, SSE progress. *(Feature, L)*
4. Thumbnail generation jobs and frame picker; poster upload. *(Feature, M)*
5. Processing settings panel. *(Feature, S)*
6. Rescan + new-files indicator; disk and load indicators; low-disk guard. *(Feature, S)*
7. Jobs history tab with logs. *(Feature, S)*
