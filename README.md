# SBOMBox GitHub Action

Generate, score, check and upload an SBOM in one step. Keyless: no secrets needed.

The action builds a Software Bill of Materials (SBOM) inside your own runner, scores it, checks it against your compliance profiles and uploads it to [SBOMBox](https://sbombox.com) with the verified repository, commit and run attached. Your source code never leaves the runner.

## Quick start

```yaml
name: SBOM
on:
  push:
    branches: [main]
  pull_request:

permissions:
  id-token: write   # keyless sign-in to SBOMBox
  contents: read

jobs:
  sbom:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: sbombox-hq/action@v1
        with:
          project: <project-uuid>
```

The action runs on Linux and macOS runners.

To set this up from your machine, create a project in [SBOMBox](https://sbombox.com), then run `sbombox login` and `sbombox init` in your repository (install with `curl -fsSL https://sbombox.com/install.sh | sh`). `init` trusts this repository's CI and writes this workflow for you.

Every run is recorded. The SBOM is uploaded *before* any quality gate fails the job, and a copy is kept as a workflow artifact, so a failed build still leaves evidence.

## Examples

**Fail the build on a low score and check compliance**

```yaml
      - uses: sbombox-hq/action@v1
        with:
          project: <project-uuid>
          fail-under: 7
          profiles: ntia-2021
```

**Fail the build when SBOMBox's policies fail**

Set policies and gates in SBOMBox (minimum score, banned licenses, known exploited vulnerabilities, compliance profiles), then let the action wait for the verdict on each upload:

```yaml
      - uses: sbombox-hq/action@v1
        with:
          project: <project-uuid>
          fail-on-gate: true
```

The SBOM is uploaded and the job summary written first, so a failed build still leaves a record. The job fails when a policy or gate fails, when SBOMBox rejects the SBOM, or when there is no verdict within `gate-timeout` seconds.

**Scan a container image instead of the source tree**

```yaml
      - uses: sbombox-hq/action@v1
        with:
          project: <project-uuid>
          image: ghcr.io/acme/api:1.4.0
          platform: linux/arm64
```

The action uses the SBOM that BuildKit attached to the image (`docker buildx build --sbom=true`) when there is one, and scans the image with syft otherwise. For private registries, run `docker/login-action` first.

**Several services in one repository**

Run `sbombox init` in each service's folder to have this written for you.

```yaml
    strategy:
      matrix:
        service: [api, web, worker]
    steps:
      - uses: actions/checkout@v7
      - uses: sbombox-hq/action@v1
        with:
          project: acme/${{ matrix.service }}
          path: services/${{ matrix.service }}
          artifact-name: sbom-${{ matrix.service }}
```

**Generate and score without an SBOMBox account**

```yaml
      - uses: sbombox-hq/action@v1
        with:
          project: local
          upload: false
          fail-under: 7
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `project` | *(required)* | SBOMBox project UUID, or `org/project` slug. Not a secret. |
| `path` | `.` | Directory to scan. Ignored when `image` is set. |
| `image` | | Container image to scan instead of a directory. |
| `platform` | `linux/amd64` | Platform of a multi-platform `image`, e.g. `linux/arm64`. |
| `format` | `cyclonedx` | SBOM format: `cyclonedx` or `spdx`. |
| `fail-under` | `0` | Fail the job if the quality score (0-10) is below this. `0` turns the gate off. |
| `fail-on-gate` | `false` | Wait for SBOMBox to check the uploaded SBOM against the project's policies and gates, and fail the job unless it passes. When the upload is skipped (for example, pull requests from forks) there is nothing to check: `gate-status` is `skipped`, a warning is printed and the job passes. Needs SBOMBox CLI 0.1.3 or newer. |
| `gate-timeout` | `300` | Seconds to wait for the verdict when `fail-on-gate` is `true`. |
| `profiles` | | Compliance profiles to check, comma-separated, e.g. `ntia-2021`. Results appear in the job summary. |
| `upload` | `auto` | `auto` uploads when the job can authenticate and skips with a notice otherwise (for example, pull requests from forks). If the upload is refused or fails (a plan limit, an untrusted CI identity, a server error), `auto` prints a warning and keeps the job green, unless `fail-on-gate` is `true`. `true` always uploads and fails the job if the upload fails. `false` never uploads. |
| `sign` | `false` | Opt in to signing. `auto` signs the SBOM keylessly with Sigstore when the job has an OIDC identity and the SBOM is uploaded; if signing fails, it warns and uploads the SBOM unsigned. `true` always signs and fails without an identity. See [Security](#security) for what signing makes public. |
| `token` | | SBOMBox API token. Leave empty to sign in keylessly with the job's OIDC identity. |
| `output` | `sbom.json` | Where to write the SBOM. |
| `artifact-name` | `sbom` | Workflow artifact holding the SBOM and score. Set one per matrix job. Empty skips the artifact. |
| `version` | *pinned* | Empty uses the CLI version pinned in this release (0.1.7 in v1.3.0), with every package checked against its SHA-256. `latest` uses SBOMBox's current version, or a CLI already on the runner. An exact version, e.g. `0.1.3`, is installed from PyPI without the hash check. |
| `generators` | *auto* | SBOM generators to install: `syft`, `cyclonedx-py`, `cyclonedx-npm`, `cdxgen`, `auto`, `all` or `none`. Add `cdxgen` for Java and Gradle projects. |
| `generator` | | Force which generator runs, in order of preference, e.g. `npm-sbom` or `cyclonedx-npm,syft`. |
| `syft-version` | `v1.57.1` | syft version to install. |
| `installer-url` | | Empty runs the installer that ships with the action. Set a URL only to run an installer from an internal mirror. |
| `api-url` | `https://api.sbombox.com` | SBOMBox API URL, for self-hosted deployments. |

The full descriptions are in [action.yml](action.yml).

## Outputs

| Output | Description |
| --- | --- |
| `sbom-path` | Path of the generated SBOM. |
| `score` | Quality score, 0-10. |
| `grade` | Letter grade for the score. |
| `uploaded` | `true` when the SBOM was uploaded. |
| `sbom-id` | ID of the uploaded SBOM in SBOMBox. |
| `provenance-level` | `P3` when signed and the signer matches the project's CI trust rules, `P2` when uploaded keylessly (identity verified by SBOMBox), `P1` with a token, `P0` otherwise. |
| `signed` | `true` when the SBOM was signed with Sigstore. |
| `bundle-path` | Path of the Sigstore bundle, when signed. |
| `policy-status` | `pass` or `fail`: the result of the `fail-under` gate. |
| `gate-status` | SBOMBox's verdict when `fail-on-gate` is `true`: `pass`, `fail`, `error` (the upload or the check failed, or the SBOM was rejected), `pending` (no verdict in time) or `skipped` (no credentials, for example pull requests from forks). Empty otherwise. |
| `gate-summary` | One-line explanation of `gate-status`. |

## Other CI systems

This repository also publishes, at the same version tags:

- **pre-commit:** blocks a commit when the SBOM score drops below your threshold. Nothing is uploaded.

  ```yaml
  repos:
    - repo: https://github.com/sbombox-hq/action
      rev: v1
      hooks:
        - id: sbombox-check
          args: ["--fail-under", "7"]
  ```

- **GitLab CI:** the same generate, score and upload flow, keyless with GitLab's OIDC token.

  ```yaml
  include:
    - remote: 'https://raw.githubusercontent.com/sbombox-hq/action/v1/gitlab/sbombox-component.yml'
  variables:
    SBOMBOX_PROJECT: "<project-uuid>"
  ```

See the [CI docs](https://sbombox.com/docs/github-action) for the full setup.

## Versioning and pinning

Releases follow [semantic versioning](https://semver.org). Each release gets an immutable tag (`v1.3.0`), and the major tag (`v1`) moves to the newest release in that line. Breaking changes only ship in a new major version.

- `@v1` gets fixes and new features automatically.
- `@v1.3.0` stays on one release.
- `@<full-commit-sha>` is the strictest option, and what most supply-chain policies require. Dependabot and Renovate can keep a SHA pin up to date.

Release notes are in [CHANGELOG.md](CHANGELOG.md).

## Security

The action never sends your source code anywhere. It needs `id-token: write` to prove the job's identity to SBOMBox and, if you turn signing on, to sign the SBOM with Sigstore.

Signing is off by default. When you set `sign` to `auto` or `true`, Sigstore records the workflow's identity (repository, workflow file, ref and commit) in its public transparency log. The SBOM itself is not published there. Leave signing off if the repository name should stay private. It never asks for a write-scoped `GITHUB_TOKEN`.

### Network access

The action fetches nothing from sbombox.com to install: the installer ships with it, and each release pins a CLI version. Runners need to reach:

- **PyPI** for the CLI and its dependencies, each checked against a SHA-256 in [`cli.lock.txt`](cli.lock.txt), and for cyclonedx-py.
- **GitHub** for uv and syft, each checked against a SHA-256 written in the installer.
- **npm** for cyclonedx-npm and cdxgen, when those generators are installed. Their install scripts don't run.
- **api.sbombox.com** to upload.
- **Package registries** (deps.dev, PyPI, npm, crates.io, RubyGems, NuGet, Maven Central and others), which the CLI asks for versions, hashes and licences missing from your lockfiles. Only package names and versions are sent, and from CLI 0.1.5 those of private packages are left out. The [privacy page](https://sbombox.com/privacy#tools) names every registry. If a registry can't be reached, the SBOM is still written. To use local files only, set `SBOMBOX_NO_ENRICH: "1"` in the step's `env`.

To report a vulnerability, see [SECURITY.md](SECURITY.md). Please don't open a public issue.

## Support

- Docs: [sbombox.com/docs](https://sbombox.com/docs)
- Questions and bug reports: [sbombox.com/contact](https://sbombox.com/contact)
- Contributing: [CONTRIBUTING.md](CONTRIBUTING.md)

## License

[Apache License 2.0](LICENSE).
