# syntax=docker/dockerfile:1
# Build context: personal-portfolio repository root.

FROM node:24.22.3-bookworm-slim AS build
WORKDIR /src
ENV CI=true \
    ASTRO_TELEMETRY_DISABLED=1

COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund

COPY . .
RUN npm run build && rm -f /src/dist/_headers

FROM caddy:2.11.9-alpine AS runtime
RUN addgroup -g 1001 -S portfolio && \
    adduser -u 1001 -S -G portfolio -H -D portfolio && \
    mkdir -p /data/caddy /config/caddy /srv && \
    chown -R portfolio:portfolio /data /config /srv

COPY --chown=portfolio:portfolio docker/Caddyfile /etc/caddy/Caddyfile
COPY --from=build --chown=portfolio:portfolio /src/dist /srv

USER portfolio

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:8080/ || exit 1
