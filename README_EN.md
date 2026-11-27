# rclona

[中文](./README.md)

rclona is a backup panel for cloud drives, built on [rclone](https://rclone.org): it syncs files between drives on a schedule, pinpoints the failing stage when a backup fails, and notifies via Telegram.

Supports Cloudflare R2, Koofr, S3-compatible storage, WebDAV, and local directories.

## Features

- Scheduled mirror, one-way add, and two-way sync
- Multiple folder mappings per task
- File filters and path-based exclusions
- Five-stage execution with failure pinpointing
- Daily 03:00 drive connectivity checks
- Telegram failure and recovery notifications
- Backup encryption, version retention, delete safeguards
- Dry-run preview and change summaries
- Config export and import (full backup)
- Chinese UI, one-command Docker deploy

## Quick Start

Requirements: Docker and Docker Compose v2, 512 MB memory or more.

1. Clone the repository:

```bash
git clone https://github.com/obview/rclona.git
cd rclona
```

2. Copy the config:

```bash
cp .env.example .env
```

3. Start:

```bash
docker compose up -d --build
```

Then open `http://<server IP>:8080` and set the account password on first open.

Use `docker compose ps` to confirm the container status is Up.

## Configuration

Configuration lives in `.env`, copied from `.env.example` before first deploy.

| Variable | Description | Default |
| --- | --- | --- |
| `PANEL_PORT` | Panel port | `8080` |
| `PANEL_USER` | Panel login username | `admin` |
| `PANEL_PASSWORD` | Panel login password; leave empty to set it on first open | Empty |
| `TZ` | Timezone; applies to scheduled backups and health checks | `Asia/Shanghai` |

After changing the port, run `docker compose up -d` to apply it.

## Notes

- The default sync mode is mirror: the target directory is made identical to the source, and extra files in the target are deleted.
  Select one-way add or two-way sync when creating a task to change this.
- `- /:/host:ro` in `docker-compose.yml` is enabled by default: it mounts the server root directory read-only at `/host` inside the container for backing up local server files.
  To disable it, comment out the line and rebuild with `docker compose up -d`.

## Development

Single-container deployment: a Vite + React frontend served by the gateway, a Node gateway handling auth, scheduling, and notifications, and rclone v1.75.2 running in `rcd` mode. Data is stored in the `/data` volume.

```bash
cd frontend && npm install && npm run dev    # Frontend dev server
cd gateway && npm install && npm start       # Gateway; requires a local rclone binary
cd gateway && npm run test:e2e               # End-to-end tests
```

## License

MIT
