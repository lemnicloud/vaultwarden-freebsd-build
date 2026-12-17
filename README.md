# vaultwarden-freebsd-build

[![Release workflow](https://github.com/lemnicloud/vaultwarden-freebsd-build/actions/workflows/release.yml/badge.svg)](https://github.com/lemnicloud/vaultwarden-freebsd-build/actions/workflows/release.yml)
[![License: BSD-3-Clause](https://img.shields.io/badge/license-BSD--3--Clause-blue.svg)](LICENSE)

A FreeBSD **amd64** build of [Vaultwarden](https://github.com/dani-garcia/vaultwarden) and its web vault, published as release archives.

It is used by [angelbase](https://angelbase.ai.id), a Heroku/fly.io-style platform that runs services in FreeBSD jails, for its `vaultwarden` runtime. See the [user documentation](https://angelbase.ai.id/docs/) for the platform. Anyone who needs a FreeBSD Vaultwarden binary can use the releases directly.

## Why this exists

Vaultwarden does not publish FreeBSD binaries. This repository builds it from source at the upstream release tag with the `sqlite`, `postgresql` and `vendored_openssl` features, and bundles the matching web vault build from [`dani-garcia/bw_web_builds`](https://github.com/dani-garcia/bw_web_builds).

It is one of angelbase's FreeBSD binary builds, alongside [`pocketbase-freebsd-build`](https://github.com/lemnicloud/pocketbase-freebsd-build), [`wkhtmltopdf-freebsd-build`](https://github.com/lemnicloud/wkhtmltopdf-freebsd-build) and [`workerd-freebsd-build`](https://github.com/lemnicloud/workerd-freebsd-build). The runtime definition lives in the [`runtimes`](https://github.com/lemnicloud/runtimes/tree/master/catalog/vaultwarden) catalog.

## Artifact

Releases are tagged `<version>` without a leading `v` (for example `1.37.5`). Publishing a release builds and attaches:

```text
vaultwarden-v<version>-freebsd-amd64.tar.zst
vaultwarden-v<version>-freebsd-amd64.tar.zst.sha256
```

The tarball's top-level directory is `vaultwarden-v<version>-freebsd-amd64/` and contains:

```text
vaultwarden
web-vault/
LICENSE.txt               Vaultwarden's license (AGPL-3.0)
LICENSE-web-vault.txt     the web vault's license (GPL-3.0, from bw_web_builds)
```

The binary is a FreeBSD 15.1 x86-64 PIE. Its only non-base shared libraries are `libpq.so.5` (PostgreSQL client), `libthr`, `libgcc_s`, `libc` and `libm`; SQLite is bundled and OpenSSL is linked statically, so there is no `libsqlite3` or `libssl` dependency.

## Build

Build on a **FreeBSD 15.1 amd64** host with `podman` (the container base is FreeBSD):

```sh
podman build --target output -o type=local,dest=./out \
  --build-arg VERSION=1.37.5 -f Containerfile .
./out/vaultwarden --version
```

The `Containerfile` uses `docker.io/freebsd/freebsd-toolchain:15.1`:

1. Installs `gmake`, `pkgconf`, `perl5` (for the vendored OpenSSL build) and `postgresql18-client` (for `libpq`).
2. Fetches the upstream source tarball for `${VERSION}`.
3. Downloads `rustup-init` for `x86_64-unknown-freebsd`, verifies its SHA-256, and installs the Rust version declared in upstream's `rust-toolchain.toml`.
4. Runs `cargo build --locked --release --features sqlite,postgresql,vendored_openssl` with `VW_VERSION`. GNU make is put first on `PATH` because `openssl-src` invokes `make`.
5. Reads the web vault version from upstream's `docker/DockerSettings.yaml`, downloads `bw_web_<version>.tar.gz` and `sha256sums.txt`, verifies the archive, and extracts it.

`VERSION` is the upstream tag. The Containerfile has a default, but the release workflow always passes the tag being released; a leading `v` is tolerated in the tag, but the artifact and the catalog URL use the bare version.

## Release

[Upstream releases](.github/workflows/upstream.yml) checks the latest stable upstream release every six hours. It automatically builds and publishes a newer version after FreeBSD binary and package checks pass. Failed builds retry on the next check. Existing releases with missing assets require repair. Run **Upstream releases** manually to check now, or run **Release** with a bare version to build an artifact. Select **publish** on the default branch to create a release.

Alternatively, create a GitHub release whose tag is the upstream Vaultwarden version, without a leading `v` (for example `1.37.5`), and publish it; the workflow attaches the archive and checksum. For the workflow's steps:

[`.github/workflows/release.yml`](.github/workflows/release.yml) runs on `release: published`:

1. `vmactions/freebsd-vm` boots FreeBSD 15.1 amd64 and sets up podman.
2. The Containerfile is built and the output is packaged as `vaultwarden-v<version>-freebsd-amd64.tar.zst` with the binary, `web-vault/` and the two license files. The step fails if any of them is missing.
3. The tarball and its `.sha256` are uploaded to the release.

There is no `workflow_dispatch` trigger; publishing a release is the only trigger.

## Verify an artifact

```sh
sha256 -c vaultwarden-v1.37.5-freebsd-amd64.tar.zst.sha256
tar -tf vaultwarden-v1.37.5-freebsd-amd64.tar.zst
file vaultwarden-v1.37.5-freebsd-amd64/vaultwarden
```

`file` should report a FreeBSD x86-64 ELF PIE. `web-vault/` should contain `index.html` and the web vault assets, and the archive root should hold both license files.

## Use in angelbase

The catalog's [`vaultwarden` runtime](https://github.com/lemnicloud/runtimes/tree/master/catalog/vaultwarden) (`setup/000.sh`) downloads the release asset for the pinned `VERSION`, verifies `VERSION_SHA256`, installs `/usr/local/bin/vaultwarden`, and copies `web-vault` to `/usr/local/share/web-vault`.

The runtime is a child of `base-15-1-r9` and declares no extra packages: the base already provides `postgresql18-client` (`libpq`), the only non-base shared library the binary needs. Outside angelbase, install `postgresql18-client` before running it.

The `angelbase-vaultwarden` entrypoint sets `ROCKET_ADDRESS=0.0.0.0` and `ROCKET_PORT` from `PORT` (default port 8080). The catalog's environment is:

| Variable | Value |
|---|---|
| `DATA_FOLDER` | `/srv/data` |
| `IP_HEADER` | `X-Real-IP` |
| `WEB_VAULT_FOLDER` | `/usr/local/share/web-vault` |
| `DATABASE_URL` | `sqlite:///srv/data/vaultwarden.db` by default; `postgresql://` is supported |

Attach a volume at `/srv/data` for the database and attachments. The web vault directory is read-only application content. See the [runtime guide](https://github.com/lemnicloud/runtimes/blob/master/catalog/vaultwarden/README.md).

## Versions

[`update_versions.py`](https://github.com/lemnicloud/runtimes/blob/master/update_versions.py) in the runtimes repository maps the `vaultwarden` runtime to this repository with an empty tag prefix and asset pattern `vaultwarden-v{version}-freebsd-amd64.tar.zst`; the catalog pins both the version and the digest. The current catalog release is `1.37.5`. The web vault version follows upstream's `docker/DockerSettings.yaml` for that release.

## Contributing

Issues and pull requests are welcome, for example for a build failure on a new Vaultwarden release. Keep changes to the Containerfile and workflow small and say how you tested them. A change to what the build produces should be explained in the pull request.

## Security

Report vulnerabilities in this repository's build files privately as described in [SECURITY.md](SECURITY.md). Vulnerabilities in Vaultwarden or the web vault belong to their upstream projects.

## License

The build scripts and documentation in this repository are BSD-3-Clause; see [LICENSE](LICENSE).

The artifacts carry their upstream licenses:

- The Vaultwarden server is AGPL-3.0. The release archive contains its `LICENSE.txt`.
- The web vault, built by [`bw_web_builds`](https://github.com/dani-garcia/bw_web_builds), is GPL-3.0. The archive contains `LICENSE-web-vault.txt`, taken from `bw_web_builds` at the matching tag.

Keep both license texts with any redistribution. The AGPL's section 13 applies to a modified version that users interact with over a network, including hosted use; see the license text for what it requires.
