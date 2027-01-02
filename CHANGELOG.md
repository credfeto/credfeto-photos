# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELEASED SECTION and not a specific release
-->

## [Unreleased]
### Security
- Firewall: the reverse proxies' Servers VLAN addresses are no longer allowed, only their DMZ ones
- Firewall: the reverse proxies' DMZ VLAN addresses are allowed alongside their Servers VLAN ones
- Host ingress and egress firewall (`firewall/configure`); log-only until PHOTOS_FIREWALL_ENFORCE=true
### Added
- Added .ai-instructions and ai/local/index.md from cs-template standard
- Nightly-style rsync of Immich originals and DB dumps to the NAS when it is online
### Fixed
- nginx and certificate host names come from PHOTOS_HOSTNAMES in .env; the retired name is removed
- egress takes a lock and uses a unique temp file, so concurrent runs no longer FileNotFoundError
- `./update` re-runs itself after `git pull`, so changes to it take effect on the same run
- firewall/sync holds the ./update lock, so it and photos-update never git pull at the same time
### Changed
- Postgres: plain 19 image, keeping the existing cluster in /data/photos/db/19 via PGDATA
- Enabled immich-server healthcheck, matching upstream's v3.0.0 docker-compose.yml
- Watchtower cleans up old images and updates on an overridable WATCHTOWER_SCHEDULE
- Host egress firewall is one atomically loaded nftables table instead of firewalld policies
- GitHub Actions - use shared commit action in update-egress-ranges workflow
- Immich v4 (passkeys) and Postgres 19; all data and cache mounts are external named volumes
- Hourly photos-update.timer runs ./update at UPDATE_MINUTE, replacing Watchtower
### Deprecated
### Removed
- Unused photos-backup units
### Deployment Changes

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.  Changes should be moved from [Unreleased] into here as they are merged into the appropriate release branch
-->

## [0.0.0] - Project created
