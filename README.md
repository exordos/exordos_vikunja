<!--
Copyright 2026 Exordos marketplace contributors.
Licensed under the Apache License, Version 2.0.
-->

# Exordos Vikunja

Exordos element wrapper for Vikunja.

- Element name: `vikunja`
- Published element version: `2.8.0`
- Farm status: `VERIFIED`
- Upstream source: <https://github.com/go-vikunja/vikunja/archive/refs/tags/v2.8.0.tar.gz>

The pinned source and Elementizer build plan are recorded in
`exordos/elementizer.json`. The build fetches the upstream application source.

## Build locally

Run from the repository root with the Exordos CLI and a public SSH key:

```sh
exordos build -i ~/.ssh/id_rsa.pub -f
```

The generated artifacts go under `output/`. The `-f` option rebuilds existing
output.

## Versioning and releases

The Exordos CLI derives the build version from Git. A release tag on `HEAD`
sets the version. Without a release tag, the CLI generates a development
version.

## GitHub Actions

`.github/workflows/exordos-element.yml` calls the shared Exordos build
workflow. It runs on pushes to branches other than `master`, on tags,
and by manual dispatch. Tag builds are marked as `latest`. Configure the
repository secret `PUSH_CFG` for publishing.
