# plan-b-cli — Handoff

## Branch

- whatever is checked out (ops restore, no CLI source change)

## Done

- Listed R2 backups; newest batch is 2026-08-08 (not 2026-07-19 / 2026-08-04).
- Started `arangodb-local` 3.11.8 via `docker-compose.local.yml`.
- Restored all 10 DBs from that dump: `apito`, `apito_prod`,
  `apito_prod_projects`, `apito_prod_saas_projects`, `central_control`,
  `prosno_saas_project`, `prottoy_saas_project`, `rosna_saas_project`,
  `suchok_saas_project`, `test`.
- Gitignored `config.local.yml` and `docker-compose.local.yml` (secrets).

## Broken / watch

- `config.yml` still points at `db.udbhabon.com:80` for production backups.
  Use `config.local.yml` (`host.docker.internal:8529`) if running the CLI
  dump/restore against the local container.
- `apito` dump from that date is nearly empty (~205 bytes).

## Next

- Browse local UI; stop compose when finished.

## Do not touch

- Do not restore into `db.udbhabon.com`.
- Do not commit `config.yml`, `config.local.yml`, or
  `docker-compose.local.yml` (secrets).

## Last Updated

2026-09-07
