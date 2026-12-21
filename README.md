# updater-maven

[![Latest Release](https://img.shields.io/github/v/release/SemRels/updater-maven?label=version&color=blue)](https://github.com/SemRels/updater-maven/releases/latest)
[![CI](https://github.com/SemRels/updater-maven/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/updater-maven/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/updater-maven)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/updater-maven/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/updater-maven)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/updater-maven)](https://api.reuse.software/info/github.com/SemRels/updater-maven)

Updates the project version in a Maven `pom.xml` file.

This plugin is distributed as the standalone Go binary
`semrel-plugin-updater-maven`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/updater-maven
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/updater-maven/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/updater-maven:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/updater-maven:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/updater-maven/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```


## Configuration

```yaml
plugins:
  - uses: "@semrel/updater-maven"
    phase: pre-tag
    args:
      file: "pom.xml"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Optional | Path to the Maven POM file to update. | pom.xml |
| `snapshot` | `SEMREL_PLUGIN_SNAPSHOT` | Optional | When `true`, write a Maven snapshot version ending in `-SNAPSHOT`, without a prerelease counter. | false |

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Resolved release version for the current run. |
| `SEMREL_NEXT_VERSION` | Next version computed by semrel for the release. |
| `SEMREL_DRY_RUN` | Whether semrel is running in dry-run mode. |

## Example behavior

The plugin updates the root project version and recursively follows its
`<modules>`, including modules declared in all profiles, regardless of
activation. Module project versions, parent references, and reactor dependency
versions matching the root's previous version are updated; unrelated or
independently versioned artifacts are left alone. An inherited module version
remains inherited. A root version consisting of a single property reference is
supported when the property has a literal value in the root POM. Missing
modules, unresolved property versions, and property-based module paths are
errors. Dry-run previews all affected POMs.

For snapshots, a prerelease counter is removed and `-SNAPSHOT` is the final
suffix: `1.0.0-next.1` becomes `1.0.0-next-SNAPSHOT` when `snapshot` is enabled.
Input versions already marked as snapshots are normalized even when the option
is disabled. Other versions retain their prerelease counters.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/updaters/updater-maven/
