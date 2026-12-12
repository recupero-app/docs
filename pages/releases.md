# Releases and verification

Releases are built by GitHub Actions in the public code repository from a version tag, for example `v0.1.0`. Nobody builds or uploads release files by hand.

## What a release contains

Each [release](https://github.com/recupero-app/recupero/releases) has:

| File | Content |
| :--- | :--- |
| `recupero-<version>-<target>.tar.gz` | Worker binary, licence and README for one [target](?page=installation#platforms) |
| `recupero-<version>-<target>.cdx.json` | Software bill of materials (SBOM, CycloneDX 1.5) of that binary |
| `SHA256SUMS` | SHA-256 checksums of all archives and SBOMs |

Two container images get the same version as a tag, see [Installation](?page=installation#container-images):

| Image | Content |
| :--- | :--- |
| `ghcr.io/recupero-app/recupero` | The worker, for all four platforms |
| `ghcr.io/recupero-app/recupero-web` | The configuration UI; it ships as an image only |

In addition, GitHub stores signed **attestations**:

- build provenance (SLSA) for every archive and for both images,
- an SBOM attestation for every archive and for both images. The SBOM of the UI image lists the Rust crates of `recupero-web` and its front end: [markdown-pages.js](https://github.com/schreibtischhelden/markdown-pages.js) and the libraries it brings.

Builds from the `main` branch (`edge`, `sha-<commit>`) carry build provenance and SBOM attestations for both images as well.

Releases are immutable: once published, their files cannot be replaced. Release notes list the commits since the last stable release; there is no separate changelog.

## Checking the checksums

Download the archive and `SHA256SUMS` into the same directory, then:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

The checksums show that the download is complete and unchanged. They do not prove where the file came from, because they are downloaded from the same place. The attestations do.

## Verifying attestations

You need the [GitHub CLI](https://cli.github.com/) (`gh`), signed in to any GitHub account.

An archive:

```sh
gh attestation verify recupero-0.1.0-x86_64-unknown-linux-musl.tar.gz \
  --repo recupero-app/recupero
```

The container images:

```sh
gh attestation verify oci://ghcr.io/recupero-app/recupero:0.1.0 \
  --repo recupero-app/recupero
gh attestation verify oci://ghcr.io/recupero-app/recupero-web:0.1.0 \
  --repo recupero-app/recupero
```

A successful check confirms that the file or image was built by a GitHub Actions workflow in `recupero-app/recupero`. By default `gh` checks the build provenance. To check the SBOM attestation instead, add `--predicate-type https://cyclonedx.org/bom`.

To be sure that an image tag still points to what you verified, refer to the image by its digest (`ghcr.io/recupero-app/recupero@sha256:…`) in your Compose file.

## Version numbers

Recupero uses [semantic versioning](https://semver.org/). `0.1.0` is the first stable release. Pre-releases such as `0.1.0-rc.1` are marked as such on GitHub and never become `latest`. Before 1.0, minor versions may contain incompatible changes; the release notes say so. The worker and the UI always share a version; run them at the same one.
