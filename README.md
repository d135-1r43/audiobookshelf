# audiobookshelf

GitOps repository for a self-hosted [Audiobookshelf](https://audiobookshelf.org/) deployed as a Portainer stack.

## Deploy

1. Create the proxy network once on the host, if it doesn't exist yet: `docker network create nginx-proxy-manager`.
2. In Portainer: Stacks → Add stack → Repository, point it at this repository with compose path `docker-compose.yml`.
3. Under Environment variables → Advanced mode, paste `stack.env.example` with your values.
4. In Nginx Proxy Manager, add a proxy host for the public address → `audiobookshelf:80`, with Websockets Support and an SSL certificate.
5. Open the public address and create the root user.

## Backups

Audiobookshelf stores its library in SQLite inside the `config` volume. Use Settings → Backups in Audiobookshelf; the backups are written to the `metadata` volume (`/metadata/backups`). Back up the media folders separately.
