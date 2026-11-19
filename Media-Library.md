# Media Library

## Folder layout the scanner expects

```
<MEDIA_DIR>/
└── Show Name/
    ├── thumbnail.jpg (or .png)      # show poster, shown on the home grid
    └── Season 1/                    # folder name must match /^season\s+\d+$/i
        ├── 01 - Episode Name.mkv    # episode video
        ├── 01 - Episode Name.srt    # optional external subtitles (same base name)
        └── 01 - Episode Name.jpg    # optional episode thumbnail
```

- Shows with no `Season N` folder, or season folders with no video files, are hidden.
- Episodes sort by filename, so zero-pad the episode number.
- The show `id` in URLs is the folder name lower-cased with spaces → `-`.

## Formats

| Video | How it plays |
|---|---|
| MKV, H.264 | Remuxed to fragmented MP4 on the fly by ffmpeg (fast, lossless) |
| MKV, H.265 / VP9 / AV1 | Transcoded to H.264 on the fly (CPU-heavy; consider pre-encoding) |
| MP4 | Served directly with range requests |

Subtitles, in priority order:

1. External `.srt` next to the video (converted to VTT on the fly), or external `.vtt`.
2. Embedded tracks in the MKV (English preferred, else first track), extracted on request.

Known gap: as of October 2026 the scanner only lists `.mkv` episodes, so `.mp4` shows are invisible. Tracked as a P0 bug on the board; this page describes the intended behaviour.

## Where the library lives in production

Production's `MEDIA_PATH` points at a directory on the server's large RAID volume, mounted read-only into the container at `/media`. Adding a show is just copying folders there; the scanner reads the filesystem on every request, so no restart is needed.

## Preparing media

Scripts in `tools/` (Python 3, need `ffmpeg`):

| Script | Purpose |
|---|---|
| `generate-thumbnails.py` | Episode thumbnails from a frame of each video |
| `generate-subtitles.py` | Auto-generate subtitles |
| `convert-srt-to-vtt.py` | SRT → VTT conversion |
| `convert-videos.sh` | Batch re-encode (e.g. HEVC → H.264) so playback doesn't transcode live |
| `generate-hls.py` | Pre-encode to HLS segments next to the source (`<file>.mkv.hls/`, the legacy location; still served by `/api/hls`). Needs a writable media folder, so not usable against production's read-only mount. |
| `fix-mobile-streaming.py` | Mobile compatibility fixes |

## Generated files live in the cache, not here

The app never writes into the media folder (production mounts it read-only). HLS output and generated thumbnails go to a separate cache volume that mirrors this layout:

```
<cache>/hls/Show Name/Season 1/01 - Episode Name.mkv/playlist.m3u8, segmentNNN.ts
<cache>/thumbnails/Show Name/thumbnail.jpg
<cache>/thumbnails/Show Name/Season 1/01 - Episode Name.jpg
```

A thumbnail in the cache is served in place of one at the same path in the media folder. Deleting anything under the cache is safe; it is regenerated on demand.

Pre-encoding HEVC sources to H.264 is worth it: live transcoding on the server is the slowest path and affects everyone streaming at the same time.
