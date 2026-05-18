# AGENTS.md

Guidance for agents working in `marginalia-fonts`.

## Project Role

This repo is the release and packaging space for fonts consumed by Marginalia firmware. Keep it focused on font assets,
manifests, release notes, and generated artifacts needed by firmware font download/install flows.

## Guidelines

- Do not commit bulky generated outputs unless they are intended release artifacts.
- Keep filenames and manifest entries stable; firmware and docs may reference them by URL.
- When changing downloadable font artifacts, update checksums, sizes, and release notes together.
- Coordinate firmware-side font registry or installer changes in `marginalia-firmware`.
- Prefer scripts and repeatable generation over hand-edited binary artifacts.

