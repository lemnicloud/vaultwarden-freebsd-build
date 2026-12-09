# vaultwarden-freebsd-build

FreeBSD **amd64** build of [Vaultwarden](https://github.com/dani-garcia/vaultwarden) and its
web vault for the angelbase runtime catalog.

## Why this exists

Vaultwarden does not publish FreeBSD binaries. This repository builds it from source at the
upstream release tag with the `sqlite`, `postgresql` and `vendored_openssl` features, and
bundles the matching web vault build from
[`dani-garcia/bw_web_builds`](https://github.com/dani-garcia/bw_web_builds).

## Artifact

Releases are tagged `<version>` without a leading `v` (for example `1.37.5`). Publishing a
release builds and attaches:

```
vaultwarden-v<version>-freebsd-amd64.tar.zst
vaultwarden-v<version>-freebsd-amd64.tar.zst.sha256
```

The tarball's top-level directory is `vaultwarden-v<version>-freebsd-amd64/` and contains:

```
vaultwarden
web-vault/
```

The binary is a FreeBSD 15.1 x86-64 PIE. Its only non-base shared libraries are
`libpq.so.5` (PostgreSQL client), `libthr`, `libgcc_s`, `libc` and `libm`; SQLite is bundled
and OpenSSL is linked statically, so there is no `libsqlite3` or `libssl` dependency.

## Build

```sh
podman build --target output -o type=local,dest=./out \
  --build-arg VERSION=1.37.5 -f Containerfile .
```

The Containerfile uses `docker.io/freebsd/freebsd-toolchain:15.1`:

1. Installs `gmake`, `pkgconf`, `perl5` (for the vendored OpenSSL build) and
   `postgresql18-client` (for `libpq`).
2. Fetches the upstream source tarball for `${VERSION}`.
3. Downloads `rustup-init` for `x86_64-unknown-freebsd`, verifies its SHA-256, and installs
   the Rust version declared in upstream's `rust-toolchain.toml`.
4. Runs `cargo build --locked --release --features sqlite,postgresql,vendored_openssl` with
   `VW_VERSION`. GNU make is put first on `PATH` because `openssl-src` invokes `make`.
5. Reads the web vault version from upstream's `docker/DockerSettings.yaml`, downloads
   `bw_web_<version>.tar.gz` and `sha256sums.txt`, verifies the archive, and extracts it.

The `VERSION` build argument is the upstream tag. The Containerfile has a default, but the
release workflow always passes the tag being released; a leading `v` is tolerated in the
tag but the artifact and the catalog URL use the bare version.

## Release workflow

`.github/workflows/release.yml` runs on `release: published`:

- `vmactions/freebsd-vm` boots FreeBSD 15.1 amd64 and sets up podman.
- The Containerfile is built and the output is packaged as
  `vaultwarden-v<version>-freebsd-amd64.tar.zst` with the binary and `web-vault/`.
- The tarball and its `.sha256` are uploaded to the release.

There is no `workflow_dispatch` input; publishing a release is the trigger.

## Runtime use

The angelbase catalog's `runtimes/catalog/vaultwarden/setup/000.sh` downloads
`https://github.com/lemnicloud/vaultwarden-freebsd-build/releases/download/${VERSION}/<asset>`,
verifies `VERSION_SHA256`, installs `/usr/local/bin/vaultwarden`, and copies `web-vault` to
`/usr/local/share/web-vault`.

The runtime is a child of `base-15-1-r9` and declares no extra packages: the base already
provides `postgresql18-client` (`libpq`), which is the only non-base shared library the
binary needs. Outside angelbase, install `postgresql18-client` before running it.

The `angelbase-vaultwarden` entrypoint sets `ROCKET_ADDRESS=0.0.0.0` and `ROCKET_PORT` from
`PORT` (default port 8080). The catalog's environment is:

| Variable | Value |
|---|---|
| `DATA_FOLDER` | `/srv/data` |
| `IP_HEADER` | `X-Real-IP` |
| `WEB_VAULT_FOLDER` | `/usr/local/share/web-vault` |
| `DATABASE_URL` | `sqlite:///srv/data/vaultwarden.db` by default; `postgresql://` is supported |

Attach a volume at `/srv/data` for the database and attachments. The web vault directory is
read-only application content.

## Versions

`runtimes/update_versions.py` maps the `vaultwarden` runtime to this repository with an empty
tag prefix and asset pattern `vaultwarden-v{version}-freebsd-amd64.tar.zst`; the catalog pins
both the version and the digest. The current release is `1.37.5`. The web vault version
follows upstream's `docker/DockerSettings.yaml` for that release.

Vaultwarden is GPL-3.0 upstream; the web vault is the `bw_web_builds` build matching the
release. The tarball contains the binaries and web vault only.
