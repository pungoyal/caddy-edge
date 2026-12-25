# AGENTS.md

## Checks

- Run `shellcheck scripts/*.sh actions/*.sh test/*.sh`, `test/site_test.sh`, and `actionlint` (pass `-ignore "could not read reusable workflow file"` for `examples/instance/.github/workflows/*.yml`).
- Assert every `actions/deploy` behaviour in `.github/workflows/ci.yml`'s `deploy` job.

## Invariants

- No real hostnames, addresses, or secrets; user deployments live in separate repos based on `examples/instance`.
- Ship only `compose.yaml`, `.env`, and `caddy/` (`previous/` holds rollback). No host scripts; deploy and rollback logic stays in `actions/deploy/action.yml`.
- `deploy/compose.yaml` mounts `./caddy:/etc/caddy:ro`, and deploy empties and refills `caddy/` in place. Never mount single files or replace the directory (Caddy would keep reading the old inode).
- Apply Caddy config changes with `caddy reload`; recreate the container only when `compose.yaml` or `.env` changes.
- New deploy vars need one line each in `deploy/.env.example`, `actions/deploy/action.yml` (input + `Assemble` `env:`), and `actions/validate/action.yml` if required by `deploy/compose.yaml`. Required vars use `${VAR:?}` (no fallback); `.env` values disallow `'` and newlines.
- Sites import `hardened` or `hardened-app-policy` and proxy via `import app`; `test/sites/` fixtures are the only exception.
- Require nothing on the host beyond Docker (with Compose) and standard Ubuntu tools (`tar`, `find`, `cp`).
- CI never uses real hostnames or a public CA: `actions/validate/action.yml` injects `local_certs` after `skip_install_trust` in `deploy/caddy/Caddyfile`, and `ci.yml`'s `deploy` job serves `localhost`.
- Form input becomes Caddy config only via `scripts/site.sh` (pattern-validated). Pass action inputs via `env:`, never `${{ ... }}` interpolation.

## Releases, dependencies & docs

- Action inputs are public API: removing or renaming one is breaking (note in `CHANGELOG.md`; bump minor while `< 1.0`).
- Pin actions to commit SHAs and images to digests. Let Renovate update them; fix `renovate.json` instead of bumping by hand.
- Update affected docs (`README.md`, `deploy/caddy/sites/README.md`, `examples/instance/README.md`, `docs/index.html`, `AGENTS.md`) in the same PR. `docs/` is served by GitHub Pages from `main`: one HTML file, no build, no external requests, nothing beyond `README.md`.
- Write docs, comments, errors, and commits for new readers: state what and why (or what not to change back), not history. PR titles state the end state.
