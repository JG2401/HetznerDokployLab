# [Paperclip](https://paperclip.ing)

## paperclip

### General

- Compose Path: `./projects/paperclip/docker-compose.yml`
- Image: `ghcr.io/paperclipai/paperclip:latest` (official stable channel)

### Environment

Set these variables in Dokploy. Use a URL-safe value for `POSTGRES_PASSWORD`
(for example, generate one with `openssl rand -hex 32`).

- `POSTGRES_PASSWORD`: required PostgreSQL password
- `PAPERCLIP_PUBLIC_URL`: required full URL users will use, such as `https://paperclip.example.com`
- `BETTER_AUTH_SECRET`: required random secret for login sessions; generate with `openssl rand -hex 32`
- `PAPERCLIP_TOOL_ACTION_SIGNING_SECRET`: required independent secret for signed tool actions; generate with `openssl rand -hex 32`
- `POSTGRES_USER`: optional; defaults to `paperclip`
- `POSTGRES_DB`: optional; defaults to `paperclip`

Keep the generated secrets stable across restarts and do not commit them to the
repository.

### Domains

- Service Name: `paperclip`
- Container Port: `3100`
- HTTPS: `true`
- Certificate Provider: `Let's Encrypt`

### Backups

Back up both persistent volumes:

- `paperclip-data` — Paperclip data, workspaces, and uploads
- `paperclip-db` — PostgreSQL database

Configure at least one LLM provider in Paperclip before running agents.
