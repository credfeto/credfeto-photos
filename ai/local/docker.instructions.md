# Docker Instructions (local)

[Back to Local Instructions Index](index.md)

## Container data volumes

- Persistent or cache data for any container uses an **external named Docker volume**: declare it in the top-level `volumes:` section of `docker-compose.yml` with `name: immich-<purpose>` and `external: true`.
- The `update` script creates each volume alongside the existing ones with `docker volume create` (local driver, `--opt type=none --opt o=bind --opt device=/data/photos/<dir>`), after creating its directory.
- Never use `./<dir>` (or other host path) bind mounts for container data, even when upstream examples such as Immich's migration guide show one. Adapt upstream compose snippets to this pattern.
