# Nivo releases

Public **desktop app binaries** for Nivo.

> Not to be confused with **`nivo`** (private) — that repo holds app **source code** and CI. This repo only hosts GitHub Releases (`.dmg`, `.zip`, `.tar.gz`, installers).

## Download

https://github.com/manuel-g-ferreira/nivo-releases/releases

The in-app update checker and download links point here.

## Release flow

App builds run in the private [`nivo`](https://github.com/manuel-g-ferreira/nivo) repository:

1. **Actions → Release → Run workflow** (or merge a `release/*` PR after prepare)
2. CI builds macOS, Windows, and Linux artifacts on the tagged commit
3. CI publishes the GitHub Release on **nivo-releases** (this repo)

Do not upload release assets here by hand unless you are recovering from a failed publish.

## Related

| Repo | Role |
|------|------|
| `nivo` | Private app source + release CI |
| `nivo-releases` | Public app downloads (this repo) |
| `nivo-plugins` | Private plugin source + CI |
| `nivo-plugin-catalog` | Public plugin catalog + `.nivo` binaries |
