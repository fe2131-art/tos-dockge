# Dockge for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Dockge](https://github.com/louislam/dockge) — a Docker Compose stack
manager with a fancy web UI: create, edit, start, stop and update
your Compose stacks, with real-time progress and terminal output —
for TerraMaster NAS devices running TOS 7.0+.

Dockge talks to the Docker engine through the Docker socket (mounted
read-only) to manage your stacks, and stores your stack definitions
as plain `compose.yaml` files in the app's data folder. Packaged from
the official Dockge Docker image (MIT license). By default no login
is configured: the first time you open the app, a setup page asks you
to create a username and password — there is no default password, so
create your account right away and keep the app on your trusted
network.

## Package contents

The submitted package (`dockge-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide, Chapter 9 (Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `dockge-fe2131art.lang` | Multilingual listing text (26 languages) |
| `dockge-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`louislam/dockge:1.5.0` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. Stack definitions are
stored under `/opt/stacks` (mounted separately so they persist) in
addition to the app data folder, following the upstream compose file.
The image ships its own healthcheck (`extra/healthcheck`).

Web UI port: **18103** (host) → 5001 (container).

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/dockge/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.
