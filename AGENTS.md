# Agent guidance

## Context

This repository uses [Upptime](https://upptime.js.org) to monitor
[Axone](https://axone.xyz) services and publish their status at
<http://status.axone.xyz/> through GitHub Actions and GitHub Pages.

## Changes

- Configure monitored sites and the status website in `.upptimerc.yml`.
- Do not manually edit the generated status table in `README.md` or generated
  Upptime workflows. Check whether other status data is generated before editing it.
- Preserve monitoring history unless its removal is explicitly requested.

## Verification and commits

- Consult `.github/workflows/lint.yml` and run checks appropriate to the change.
- Follow `commitlint.config.mjs` when proposing or writing commit messages: use an
  allowed gitmoji prefix and a sentence-case subject.
