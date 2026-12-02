# Home Server

Production and staging run on a single Ubuntu 24.04 machine on Avinh's home network. This page is intentionally light on specifics because the wiki is public. Connection details, ports, and the per-app allocation table live in a registry file on the server itself and in Avinh's private notes.

## What's on it

- Docker (Compose v2). Each app is its own compose project with its own port block. Streamour's project is the app plus a Postgres container; see [[Deploying]].
- One self-hosted GitHub Actions runner **per repo** (runner registrations are repo-scoped on personal accounts). Each runs as a systemd service.
- nginx + Let's Encrypt and a Cloudflare Tunnel for public hostnames.
- A large RAID1 volume at `/mnt/storage` holding the media library. The root disk is ~100 GB and fills up; see below.

## Database backups

Cron on the server runs `tools/backup-db.sh` from the deploy directory every night at 03:30. It writes a compressed `pg_dump` of production's database to `/mnt/storage/backups/streamour/streamour-<date>-<time>.dump` and deletes dumps older than 14 days. Output goes to `~/streamour-backup.log`. The cron entry is (re)installed by every **Deploy production** run, so the script and schedule are whatever `main` says.

The database holds accounts, sessions and everyone's watch progress. The media library and the `/cache` volume are not backed up by this: the cache is regenerable, and the library is on the RAID.

## Torrent downloads (Mullvad)

Downloads run on the server, not on a laptop. Compose project `streamour-downloads` in `~/streamour-downloads` (source in the repo: `downloads/docker-compose.yml`; it is not part of the app deploy):

| Container | What it is | Web UI (LAN only) |
|---|---|---|
| `streamour-downloads-vpn` | Gluetun: a WireGuard tunnel to Mullvad. Exit country is `MULLVAD_COUNTRY` (USA when unset). | |
| `streamour-downloads-qbittorrent` | The torrent client. | `http://192.168.68.64:3006` (user `admin`) |
| `streamour-downloads-prowlarr` | Torrent search. **Indexers are added here**, by Avinh. | `http://192.168.68.64:3007` |

qBittorrent and Prowlarr share the VPN container's network, so the tunnel is their only way out; if the VPN stops they are offline. Nothing else on the server uses the VPN.

**From Streamour.** The Downloads page (permission "can download new shows") searches through Prowlarr and starts torrents in qBittorrent. The app reaches both as `downloads` on a private Docker network, `streamour-downloads-link` (172.31.250.0/28): `docker-compose.downloads.yml`, switched on by `COMPOSE_FILE` in `~/streamour/.env`. qBittorrent skips its login only for 172.31.250.8/29 on that network; production is fixed at `.10`, staging at `.11`. From the LAN it still asks for a password. `PROWLARR_API_KEY` in `~/streamour/.env` is Prowlarr's own key (Settings → General).

**Staging uses the same torrent client and the real media folder.** A download or upload started on staging is real. Use a show name like `Zz Test` and remove it afterwards.

- First sign-in to qBittorrent: it prints a temporary password, `docker logs streamour-downloads-qbittorrent 2>&1 | grep "temporary password"`; set your own under Tools → Options → WebUI.
- Finished downloads are saved into `/mnt/storage/media/<Show>/Season <N>/`; unfinished ones stay in `/mnt/storage/torrents/incomplete`. Folders are group-writable (`UMASK=002`) so the Upload page can add to them.
- Streamour downloads only video and subtitle files and moves nested files up into the season folder, because the library only reads files directly in it.
- Mullvad has no port forwarding, so downloading works but seeding is limited.
- The Internet Archive indexer in Prowlarr is there for testing with public-domain files. Its search is slow and sometimes times out.

| Task | Command (in `~/streamour-downloads`) |
|---|---|
| Start / apply changes | `docker compose --env-file ~/streamour/.env up -d` |
| Stop | `docker compose --env-file ~/streamour/.env down` |
| Check the exit IP | `docker exec streamour-downloads-qbittorrent curl -s https://am.i.mullvad.net/json` (`mullvad_exit_ip` must be true) |
| Torrent client or search has no network after the VPN container was recreated | `docker restart streamour-downloads-qbittorrent streamour-downloads-prowlarr` |
| New install: create the private network | `docker network create --subnet 172.31.250.0/28 streamour-downloads-link` |

Values in `~/streamour/.env`: `MULLVAD_KEY` is the **PrivateKey** from a downloaded Mullvad WireGuard `.conf` (the key shown on Mullvad's website is the public one and does not work); `MULLVAD_ADDRESS` is the IPv4 part of `Address` in the same file. A tunnel that sends but never receives means the key is wrong.

## Uploads

The Upload page (permission "can upload shows") writes into the media folder through a second, writable mount of it (`/media-rw`, `docker-compose.uploads.yml`, also switched on by `COMPOSE_FILE`). The app's normal `/media` mount stays read-only. A file is assembled in `/mnt/storage/media/.uploads/` and moved into its season only when complete; abandoned parts are deleted after a day.

nginx for streamour.net still has the default 1 MB request limit, so the browser falls back to 1 MB pieces. Adding `client_max_body_size 16m;` to the `streamour.net` server block makes uploads faster (4 MB pieces).

## Access

Avinh can SSH in with a key. The second developer currently has no server access and shouldn't need it: deploys go through the GitHub Actions workflows. If you need something on the box (logs, a restart, disk cleanup), open a Chore on the board and tag Avinh.

## Runbook

**Deploy job stuck in "queued" while the runner shows online and idle.**
On first connect GitHub pushes a mandatory runner self-update. If it fails (we've seen this when the disk was full), the runner stays on the old version and GitHub silently never dispatches to it. Fix on the server, in the runner's directory:

```
sudo systemctl stop <runner service>
rm -rf bin externals _work/_update
tar xzf ~/actions-runner/actions-runner-linux-x64-<latest>.tar.gz
sudo systemctl start <runner service>
```

**Root disk full / build fails with "no space left on device".**
Docker's build cache grows a few GB a week from on-box image builds. A weekly cron prunes it; run it manually if needed:

```
docker builder prune -f --keep-storage 4GB && docker image prune -f
```

Never `docker image prune -a`: it deletes other apps' images.

**Container "unhealthy" but the site works.**
The compose healthcheck must target `127.0.0.1`, not `localhost` (which resolves to IPv6 inside the Alpine image while Next listens on IPv4). Fixed in October 2026; if it comes back, check the healthcheck URL.

**Where production's media lives.**
On the RAID at `/mnt/storage/media`, mounted read-only into the container. If the library looks empty, check that the mount is present (`findmnt /mnt/storage`) before suspecting the app.

**Check that backups are happening.**

```
ls -lh /mnt/storage/backups/streamour | tail -3
tail -5 ~/streamour-backup.log
```

A missing night usually means the RAID wasn't mounted or the Postgres container was down at 03:30; the log says which. Run `~/streamour/tools/backup-db.sh` by hand to take one now (do this before any deploy that carries a risky migration).

**Try a restore (safe, goes to staging).**
Start a staging deploy, then on the server:

```
~/streamour/tools/restore-db.sh /mnt/storage/backups/streamour/<file>.dump
```

With no second argument it restores into staging's database and prints the user and session counts. Staging then has production's accounts until it tears itself down.

**Restore production.**
This replaces everything in production's database with the dump.

```
cd ~/streamour
docker compose -p streamour stop streamour
tools/restore-db.sh /mnt/storage/backups/streamour/<file>.dump streamour-postgres   # asks you to type the container name
docker compose -p streamour start streamour
```

If the dump is older than the newest migration, the app applies the missing migrations when it starts. Anything people watched after the dump was taken is lost.
