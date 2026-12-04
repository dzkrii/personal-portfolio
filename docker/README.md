# Docker Setup — personal-portfolio

Static Astro site (`fatahul.my.id`) served by Caddy (`caddy:2.11.9-alpine`) on internal HTTP port `8080` as non-root UID `1001`.

## Contract

- **Image**: `ghcr.io/dzkrii/personal-portfolio`
- **Network**: external `web` (service hostname `portfolio:8080`)
- **Port (local override)**: `127.0.0.1:8203 -> 8080`
- **Database**: None
- **Runtime data**: None (static build output baked into `/srv`)

## Local Build & Verification

```bash
docker compose -f docker/compose.yml -f docker/compose.local.yml up -d --build
curl -I http://127.0.0.1:8203/
docker compose -f docker/compose.yml -f docker/compose.local.yml down
```

## Production Deployment

1. Ensure external network `web` exists (`docker network create web`).
2. Start the container:
   ```bash
   docker compose -f docker/compose.yml up -d
   ```
3. Central Caddy (`infra` repo) should handle TLS, `www.fatahul.my.id` redirect, and reverse proxy to `portfolio:8080`:
   ```caddyfile
   www.fatahul.my.id {
   	redir https://fatahul.my.id{uri} permanent
   }

   fatahul.my.id {
   	reverse_proxy portfolio:8080
   }
   ```
   Internal caching headers (`/_astro/*`, `/fonts/*`, HTML `must-revalidate`, `/_headers` 404, custom `/404.html`) and compression (`gzip`) are mirrored by the container's `docker/Caddyfile`.
## Production Deployment (OVH)

The production stack is managed from the private infra repository. After a merge to main, the Docker workflow publishes the image to GHCR. For the production pull and restart procedure, see the personal stack instructions in the infra repository.

