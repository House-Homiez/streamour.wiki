# Home Server

Production and staging run on a single Ubuntu 24.04 machine on Avinh's home network. This page is intentionally light on specifics because the wiki is public. Connection details, ports, and the per-app allocation table live in a registry file on the server itself and in Avinh's private notes.

## What's on it

- Docker (Compose v2). Each app is its own compose project with its own port block. Streamour's project is the app plus a Postgres container; see [[Deploying]].
- One self-hosted GitHub Actions runner **per repo** (runner registrations are repo-scoped on personal accounts). Each runs as a systemd service.
- nginx + Let's Encrypt and a Cloudflare Tunnel for public hostnames.
- A large RAID1 volume at `/mnt/storage` holding the media library. The root disk is ~100 GB and fills up; see below.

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
