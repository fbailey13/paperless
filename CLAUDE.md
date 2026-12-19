# Paperless — Claude Context

## What this is
Self-hosted [Paperless-ngx](https://docs.paperless-ngx.com/) for household paperwork (taxes, insurance,
warranties, medical, etc.). Upload or drop a file in, it OCRs it, auto-tags it and makes it searchable.
No app code here: just the compose file around the upstream image.

## Stack
- `webserver`: `ghcr.io/paperless-ngx/paperless-ngx` (pinned tag), SQLite, 1 web worker, 1 task worker
- `broker`: Valkey (Redis-compatible task queue)
- No Tika/Gotenberg yet, so PDFs and images only (no Word/Excel). Adding them costs ~500 MB of RAM.
- **Auth**: Paperless's own logins. LAN only, not on Cloudflare/NPM/AdGuard.

## Ports
| Service | Port | Notes |
|---|---|---|
| webserver | 3011 | `http://192.168.68.10:3011` |

## First-time setup on corbett-lab (as `fjb`)
```bash
cd /home/fjb/docker && git clone git@github.com:fbailey13/paperless.git && cd paperless
mkdir consume export                  # so they're owned by fjb, not root
cp .env.example .env && nano .env     # set SECRET_KEY + admin password
docker compose up -d                  # pulls images, ~1 min first start
/home/fjb/docker/auto-deploy.sh paperless --mark-deployed
sudo systemctl enable --now auto-deploy@paperless.timer
```
Then log in, and delete the `PAPERLESS_ADMIN_*` lines from `.env`. Add Kellie's account in Settings → Users & Groups.

## Getting documents in
- **Web UI**: drag and drop, works from iPhone Safari.
- **iPhone app**: Swift Paperless (App Store); server `http://192.168.68.10:3011`.
- **Consume folder**: anything in `/home/fjb/docker/paperless/consume/` is imported and then removed.

## Data & backups
- `paperless_paperless-data`: SQLite DB + search index. `paperless_paperless-media`: original and archived files.
- Never `docker compose down -v`.
- **Backup**: before the nightly restic run, export, then include `/home/fjb/docker/paperless/export` in restic:
  ```bash
  cd /home/fjb/docker/paperless && docker compose exec -T webserver document_exporter ../export --delete
  ```
  The export is the official, consistent backup format (files + a manifest) and restores with `document_importer`.

## Upgrading
Bump the image tag in `docker-compose.yml` via PR; auto-deploy pulls it. Read the release notes for
breaking changes first. Don't use `:latest`, since auto-deploy only acts on new commits.
