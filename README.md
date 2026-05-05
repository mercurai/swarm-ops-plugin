# swarm-ops-plugin

Operational reliability layer for [choir](https://github.com/mercurai/choir) swarms.

> **Status:** scaffold — bundles work pending in [choir#921](https://github.com/mercurai/choir/issues/921) (peer-watchdog), [#922](https://github.com/mercurai/choir/issues/922) (auto-rebase), [#924](https://github.com/mercurai/choir/issues/924) (telemetry).

## What it bundles

After dependencies ship:

- **peer-watchdog** (#921) — auto-kicks stale "approved+green+open" PRs every 5 min
- **auto-rebase** (#922) — rebases dependent open PRs when a baseline-file PR merges
- **merge-executor telemetry** (#924) — JSONL log per consumed signal: decision, reason, timing
- **signal-aged-out fix** (#920) — re-validate state before escalating aged signals

## Why a separate plugin

Per [choir#935](https://github.com/mercurai/choir/issues/935), the operational layer is distinct from audit-team's continuous peers. swarm-ops wraps choir without modifying core.

## Roadmap

- [ ] #920 ships → adopt fix
- [ ] #921 ships → import script + systemd timer
- [ ] #922 ships → import auto-rebase-watcher
- [ ] #924 ships → import telemetry log + `choir merge-history` integration
- [ ] systemd unit installer (`swarm-ops install`)

## Source

Will be populated from [mercurai/choir](https://github.com/mercurai/choir) `scripts/` once blockers ship.
