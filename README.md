# credfeto-photos

Immich Docker Compose config

## Immich version

- Immich: both Immich images use `${IMMICH_VERSION:-release}`, so `IMMICH_VERSION` in the host's `.env` chooses the major version, and the hourly `update` only pulls releases of that major version. The mobile apps must be v3 or newer to talk to a v4 server. The expected value in `.env`:

  ```sh
  # Immich major version for both Immich images
  IMMICH_VERSION=v4
  ```

- Database: PostgreSQL 19, as `ghcr.io/immich-app/postgres:19-vectorchord1.5.0` pinned by digest. The cluster lives in `/data/photos/db/19`: the `immich-database-data` volume is mounted on `/var/lib/postgresql` and `PGDATA` is set to `/var/lib/postgresql/19` (not the image default `/var/lib/postgresql/19/docker`, which would start an empty cluster). `/data/photos/db/14.bak` is the archived Postgres 14 cluster. For a future major Postgres version, run that version's `-upgrade` image once to convert the cluster, then switch to the plain tag with `PGDATA` moved to the new version's directory (check it with `show data_directory` before switching). Take a fresh `pg_dumpall` before changing the database image.
- Cache: the external volume `immich-server-cache` (`/data/photos/cache`) is mounted as `/cache` in `immich_server`, for ephemeral data Immich can download again (reverse geocoding data, for example). It needs no backup.
- Passkeys: turn on passkey login in Administration > Settings > Authentication. Each user then registers a passkey under User Settings > Passkeys, and the login page shows "Login with passkey".

## Storage

Every container mount apart from `/etc/localtime` is an external named Docker volume. `update` creates each one with the local driver, bind-backed to a directory under `/data/photos`:

| Volume                 | Directory              | Mounted in                           |
|------------------------|------------------------|--------------------------------------|
| `immich-photo-data`    | `/data/photos/library` | `immich_server` (`/data`)            |
| `immich-database-data` | `/data/photos/db`      | `immich_postgres`                    |
| `immich-server-cache`  | `/data/photos/cache`   | `immich_server` (`/cache`)           |
| `immich-model-cache`   | `/data/photos/models`  | `immich_machine_learning` (`/cache`) |

Only the library has a disk of its own; the database, the model cache and the server cache are on the root disk. The upgrade to Immich v4 adds a few hundred MB of cache, briefly needs about twice the database size while Postgres 19 converts it, and downloads the v2 machine learning models (roughly 1-2 GB). Once smart search and face detection work again on v4, remove the old v1 models from `/data/photos/models` so only the active revision is kept.

## Updates

`update` brings the host in line with the repo. `photos-update.timer` runs it once an hour (through `photos-update.service`, as root), so image, compose, `.env` and script changes all take the same path. Each run:

1. Pulls the checkout with `git pull --ff-only`, as the checkout's owner, and runs the pulled `update` once more when the pull changed it.
2. Creates any missing data directories and volumes (see "Storage").
3. Runs `docker compose pull`, then `docker compose up -d --remove-orphans`, which recreates only the containers whose image or config changed, and removes the images a pull replaced.
4. Installs the NAS backup and update units when they changed.
5. On a manual run, or when the checkout is at a commit `update` has not applied yet (the firewall sync timer pulls it too), re-applies the host firewall, the NAS backup settings and the nginx config. A timer run with nothing new stops after step 4.

When nothing changed, a run recreates nothing. Any failed step makes it exit non-zero, so a failed run shows in `systemctl --failed` until the next one succeeds.

The timer fires at `HH:MM:00` every hour, with no random delay, and a slot missed while the host was off is not caught up. The minute `MM` comes from `.env`:

- `UPDATE_MINUTE`, a number from 0 to 59, for example `UPDATE_MINUTE=17`.
- When that is unset, the minute field of the host's old `WATCHTOWER_SCHEDULE`, so each host keeps its old Watchtower slot: 6 fields with seconds first (`0 17 * * * *`) or 5 fields (`17 * * * *`) both give 17.
- When neither is set, 48, the old Watchtower default.

A minute that is not a single number (such as `*/15` or `@hourly`) stops `update` with an error; set `UPDATE_MINUTE` then. `systemd/update-minute` works the minute out, and `update` renders the timer on every run and reinstalls and restarts it when it changed, so a change to `.env` takes effect on the next run.

To update by hand, run `./update` from the checkout as a user with sudo (each step that needs root goes through sudo) or as root, or start the service:

```sh
sudo systemctl start photos-update.service
```

Both take `/run/photos-update.lock`, and so does `photos-firewall-sync`, so no two of them pull the checkout at once: a manual run started while another holds the lock says so and stops, a timer run waits up to 2 minutes for the lock and is skipped if it is still held (exit 75, which the service counts as success), and a firewall-sync run that finds it held skips (the update applies the firewall itself). To see the schedule and the last runs:

```sh
systemctl list-timers photos-update.timer
sudo journalctl -u photos-update --since -1d
```

`git pull` runs as the checkout's owner without an SSH agent (sudo and the timer both drop it), so the owner must be able to pull `origin` without a prompt.

## Host names and certificate

The names the site is served under come from `PHOTOS_HOSTNAMES` in `.env` (full names, comma separated; see `.env.example`). No host name is kept in the repository. `update` runs `nginx/configure`, which:

- renders `nginx/nginx.conf` from `nginx/nginx.conf.template`, with the names as `server_name`;
- regenerates the self-signed certificate (`certs/generate`) when its subjectAltName no longer matches the list, or when there is none yet.

The rendered `nginx.conf`, the OpenSSL config and the certificate files are generated per host and not tracked. After the certificate changes, trust it again with `certs/trust-certs`. Check it with:

```sh
openssl x509 -noout -ext subjectAltName -in certs/photos.local.crt
```

## Host firewall

`update` runs `firewall/configure`, which locks the photos host down for ingress and egress, the same way as the DNS, monitoring and key servers:

| Filter                               | Traffic                     | Allowed                                                                                                                                                                                                             |
|--------------------------------------|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `pho_ingress` (nftables)             | LAN -> published port       | Immich (tcp 2283) from the reverse proxies only, since the web UI and the phone apps use `photos.markridgwell.com` through Traefik                                                                                  |
| `host_out` (nftables `pho_egress`)   | host -> anywhere            | DNS to the fleet's DNS servers, NTP to the router, HTTPS to the proxies, journald uploads to monitoring, SSH (rsync) to the NAS, GitHub, ghcr.io, Docker Hub, Cloudflare, chaotic-aur, pkgstats, the Arch WKD, ICMP |
| `docker_fwd` (nftables `pho_egress`) | containers -> outside world | DNS, HTTPS to the proxies, GitHub (Immich's release check), Hugging Face (machine learning model downloads), ghcr.io, Docker Hub and Cloudflare (Watchtower)                                                        |

SSH to the host is left to the host's base configuration. Postgres, Redis and the machine learning service are only reached over the compose network and publish no ports.

Ingress is an nftables table of its own (`firewall/ingress.nft.template`, loaded by `photos-ingress-firewall.service` before Docker starts) because firewalld accepts Docker's translated traffic before its policies run. Egress is a table of its own too: the whole table, address sets included, is replaced in a single `nft -f` transaction, so a refresh never makes firewalld reload, and a ruleset that fails to load leaves the previous one in place.

Two timers keep it current:

- `photos-egress-refresh.timer` (30 seconds after boot, then every 10 minutes) rebuilds the table's address sets for destinations without a stable address: names resolved from DNS (a name that does not resolve keeps its last good addresses), plus GitHub's and Cloudflare's published ranges (`firewall/github-egress-ranges` and `firewall/cloudflare-egress-ranges`). It only loads the table when it differs from the loaded one.
- `photos-firewall-sync.timer` (every 15 minutes) pulls the checkout and re-runs `firewall/configure` when anything under `firewall/` changed since the commit it last applied. It holds the `update` lock while it runs and skips when `update` is running. Container changes still wait for `update`.

The `Repo: Update egress ranges` workflow regenerates the two range files daily and commits any change to main, refusing a list that has shrunk by more than a fifth.

`PHOTOS_FIREWALL_ENFORCE` in `.env` is the only switch. Unset or anything other than `true` is observation mode: every rule is in place, but traffic that matches none of them still flows and is logged with the prefix `pho-ingress-unmatched:`, `pho-egress-unmatched:` or `pho-egress-docker-unmatched:` (rate-limited to 30 a minute). Run in observation mode first and check the journal for anything legitimate that is not covered:

```sh
sudo journalctl -k --since -1d | grep -E 'pho-[a-z-]+-unmatched'
```

then set `PHOTOS_FIREWALL_ENFORCE=true` and run `./update`. Check `curl -fsS https://photos.markridgwell.com/api/server/ping` from another host straight after enforcing. A new or changed machine learning model is downloaded on first use, so after changing models in the Immich settings, check the log for new `pho-egress-docker-unmatched:` lines. To see the live egress rules:

```sh
sudo nft list table inet pho_egress
```

## NAS backup

`immich-nas-backup.timer` runs `backup/immich-nas-backup` every 30 minutes. It copies Immich's media to the NAS (nas-02) whenever it is online, so the copy runs on Saturdays, when the NAS is powered on. Each run:

1. Skips straight away if the last successful copy was less than 6 hours ago (`/var/lib/immich-nas-backup/last-success`), so it copies once per Saturday window.
2. Tries a TCP connection to the NAS on port 22, with a 5 second timeout. If that fails, it logs `NAS offline, skipped` and exits successfully.
3. Runs `rsync -a --partial --inplace --no-owner --no-group` over SSH from the library directory (`/data/photos/library`) to `PHOTOS_NAS_USER@PHOTOS_NAS_HOST:PHOTOS_NAS_PATH/`.

What is copied: `library/` (the originals), `upload/`, `profile/` and `backups/` (Immich's own nightly database dumps), including Immich's `.immich` marker files. `thumbs/` and `encoded-video/` are not copied, because Immich regenerates them. Nothing is ever deleted on the NAS: a file removed from Immich stays in the backup.

Settings in `.env` (optional; the defaults apply when they are unset):

| Setting           | Default                  | Meaning                                          |
|-------------------|--------------------------|--------------------------------------------------|
| `PHOTOS_NAS_HOST` | `192.168.220.18`         | The NAS; the host firewall allows SSH to it      |
| `PHOTOS_NAS_USER` | `bk-immich`              | The DSM user, with write access to the path only |
| `PHOTOS_NAS_PATH` | `/volume2/Photos/Immich` | Where the copy goes                              |

`update` installs and enables the units. The first time, it creates the SSH key `ssh/id_immich_nas` (ed25519, never committed) and prints its public half. Add that line to `bk-immich`'s `~/.ssh/authorized_keys` on the NAS (the DSM rsync service must be enabled). The service passes the key in with `LoadCredential=` and learns the NAS's host key on its first connection (`/var/lib/immich-nas-backup/known_hosts`). To print the public key again: `cat ssh/id_immich_nas.pub`.

To run it by hand (the 6-hour rule still applies; delete `/var/lib/immich-nas-backup/last-success` to force a copy) and see the result:

```sh
sudo systemctl start immich-nas-backup
sudo journalctl -u immich-nas-backup --since -1h
```

The service runs as root, because the files belong to the Immich container, with the file system read-only apart from its state directory. A run has no time limit: the first copy is about 90G.
