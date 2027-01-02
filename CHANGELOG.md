# Changelog

Notable changes to the SBOMBox GitHub Action, the pre-commit hook and the GitLab CI component. Releases follow [semantic versioning](https://semver.org), and the major tag (`v1`) always points at the newest `v1.x.y`.

## v1.3.0

### Development packages are left out (CLI 0.1.7)

- **SBOMs list what you ship.** With v1.2.0, packages for development and tests could be listed as part of your software, for pnpm, uv, Poetry, PDM, requirements files, Bun, Bundler, Cargo, Mix, Dart and some projects without a lockfile.
- **More complete Java and .NET.** More kinds of Gradle, Maven and Ant builds are followed without running them, and .NET projects with several target frameworks.
- **SPDX files pass SPDX's own validator** in more cases: projects without dependencies, and those that name Rust, Ruby or another product with a hyphen. Vulnerabilities in such products are matched now.
- The names of your own packages are not sent to public registries when `path` is one folder of a repository.

The [0.1.6](https://github.com/SBOMBox-HQ/cli/releases/tag/v0.1.6) and [0.1.7](https://github.com/SBOMBox-HQ/cli/releases/tag/v0.1.7) release notes list everything.

**Before you upgrade:** expect fewer packages, and another score. If you use `fail-under` or `fail-on-gate`, run this release once without them and check the result.

### Action and GitLab component

- **An SBOM without components is not graded.** The job summary says "not graded" instead of F. `fail-under` passes if the SBOM states that the project has no third-party packages, and fails if the SBOM is merely empty.
- **A refused upload says why.** When a newer CLI was out, the message named that instead of the reason, such as a repository that is not trusted.
- The pinned CLI no longer tells you to upgrade it. It is upgraded with the action.
- `cyclonedx-npm` is installed when npm has no `npm sbom` command: npm before 9.9, and 10.0 and 10.1.

## v1.2.0

### More complete SBOMs (CLI 0.1.5)

- **Projects without a lockfile.** Maven, Gradle and .NET projects are followed through the public registries without running your build. For about 20 other package managers, a version range becomes the newest release it allows. Commit a lockfile to list the versions you build with.
- **More than 100 more formats**, including C and C++ builds, device builds, Dockerfiles, Kubernetes, Terraform, CI files, WordPress and Drupal.
- **Private packages** that a lockfile, a package manager setting or `private_packages` in `.sbombox.yml` marks as private are no longer looked up in public registries.
- The same commit gives the same SBOM, unless a version range has a newer release.

**Before you upgrade:** SBOMs can list more components than before. If you use `fail-under` or `fail-on-gate`, run this release once without them and check the result.

### Installer

- Every Python script that the action and the GitLab component run uses isolated mode (`python3 -I`), so a file in your repository cannot replace a standard module.

## v1.1.0

### Nothing fetched from sbombox.com at run time

- The installer ships with the action. Each release pins a CLI version (0.1.4 in this release), and every package it installs is checked against its SHA-256 (`cli.lock.txt`). uv and syft are checked against SHA-256 values written in the installer, and npm installs run with `--ignore-scripts`.
- `version` now defaults to that pinned, hash-checked CLI. `latest` keeps the old behaviour: SBOMBox's current version, or a CLI already on the runner.
- `installer-url` now defaults to empty, which runs the installer shipped with the action. Set it only to use a mirror.
- Each use of the action installs into its own directory under `RUNNER_TEMP`. Nothing goes in `~/.local/bin`, and a second use in the same job is not shadowed by the first.

### More complete SBOMs (CLI 0.1.4)

- The pinned CLI fills in versions, SHA-256 hashes, licences, suppliers and the dependency graph from your lockfiles, for Python, JavaScript, Go, Rust, Java and Gradle, .NET, Ruby, PHP, Swift, Dart, CocoaPods, Elixir and Conan projects. Swift, Dart, CocoaPods, Elixir, Conan and Haskell projects are now detected.
- It then asks deps.dev and each ecosystem's registry (PyPI, npm, crates.io, RubyGems, NuGet, Maven Central and others) for what is still missing. Only package names and versions are sent, and if a registry cannot be reached the SBOM is still written. On a runner that can only reach allow-listed hosts, allow those registries, or set `SBOMBOX_NO_ENRICH: "1"` in the step's `env` to use local files only.

### Signing, opt-in

- New `sign` input (`false`, `auto` or `true`). It is off by default. With `auto`, the action signs the SBOM keylessly with [Sigstore](https://www.sigstore.dev) when the job has an OIDC identity and the SBOM is uploaded. SBOMBox then records the upload as `P3` (signed) when the signer matches the project's CI trust rules. `true` always signs and fails without an identity.
- Signing is off by default because it records the workflow's identity (repository, workflow file, ref and commit) in Sigstore's public transparency log. The SBOM itself is not published there.
- Signing needs SBOMBox CLI 0.1.3 or newer, which is the pinned default. With an older CLI (`version: latest` or an exact older version), `auto` skips signing with a notice and `true` fails the job.
- `auto` is best effort: if signing fails (for example Sigstore or the OIDC endpoint is unreachable), the action prints a warning and uploads the SBOM unsigned. `true` fails the job instead.
- New outputs `signed` and `bundle-path`. `provenance-level` can now be `P3`.
- The Sigstore bundle (`<output>.sigstore.json`) is kept in the workflow artifact next to the SBOM.

### Fail on SBOMBox's verdict, opt-in

- New `fail-on-gate` input (default `false`). With `true`, the action waits up to `gate-timeout` seconds (default 300) for SBOMBox to check the uploaded SBOM against the project's policies and gates, writes the verdict to the job summary, and fails the job unless it passes. New outputs `gate-status` and `gate-summary`.
- Without credentials (pull requests from forks), there is nothing to check: `gate-status` is `skipped`, a warning is printed and the job passes.
- Once credentials exist, any failure to upload or to read the verdict sets `gate-status` to `error` and fails the job, even with `upload: auto`, so a rejected SBOM cannot skip the gate.
- Needs SBOMBox CLI 0.1.3 or newer. With an older CLI the job fails with a message rather than skipping the check.

### Uploads

- `upload: auto` turns an upload that is refused or fails into a warning and keeps the job green, unless `fail-on-gate` is on. This covers plan limits, an untrusted CI identity, server errors and signing that is not on the plan.

### GitLab CI component

- It now declares `spec: inputs`. Pipelines that set `SBOMBOX_*` variables still work.
- New inputs: `generator`, `generators`, `profiles`, `image` and `job-image`.
- Signing and the gate work as in the action: `SBOMBOX_SIGN` (off by default, the bundle kept as a job artifact), `SBOMBOX_FAIL_ON_GATE` and `SBOMBOX_WAIT_TIMEOUT`. A merge request pipeline running in a fork counts as having no credentials.
- The job image is pinned by digest, and the installer and lock files come from this release's tag, each checked against its SHA-256.
- Results are written to `artifacts:reports:dotenv`, and `sbombox-score.json` is kept as an artifact.

### Other

- `actions/upload-artifact` updated to v7.0.2.

## v1.0.0

First public release.

- Generate an SBOM from a directory or a container image, in CycloneDX or SPDX.
- Score it, with an optional `fail-under` quality gate.
- Check compliance profiles such as `ntia-2021`, with results in the job summary.
- Upload to SBOMBox keylessly with the job's OIDC identity, or with an API token. The upload happens before the quality gate, so failed builds still leave a record.
- Keep the SBOM and score as a workflow artifact.
- pre-commit hook `sbombox-check` and a GitLab CI component, published from this repository at the same tags.
