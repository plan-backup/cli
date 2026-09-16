# plan-b-cli — Current

## Working on — local restore of latest R2 dump (2026-09-07)

Latest objects in Cloudflare R2 bucket `udb-db-bk-jul-2026`, prefix
`udbhabon-old/arangodb/`, timestamp **2026-08-08 ~23:29 UTC**. Restored
into OrbStack container `arangodb-local` image `arangodb/arangodb:3.11.8`
on `localhost:8529` with the same root credentials as `config.yml`.
All 10 listed databases are present. Production `db.udbhabon.com` was
not used (host unreachable; restore targeted local only).

## Next

- Inspect data in http://localhost:8529
- `docker compose -f docker-compose.local.yml down` when done (volume keeps data)

## Last Updated

2026-09-07
