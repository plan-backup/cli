# plan-b-cli — AI Changelog

Not git history — the *reasoning* behind changes. Newest on top.
Format per entry: date, **Changed**, **Why**, **Affected**.

---
## 2026-09-07

- **Changed:** Restored latest R2 dump (2026-08-08, prefix `udbhabon-old`)
  into local ArangoDB 3.11.8. Gitignored local compose + `config.local.yml`.
- **Why:** Inspect the Cloudflare backup on this machine without writing
  production. plan-b-cli dump/restore image is `arangodb/arangodb:3.11.8`.
- **Affected:** local Docker volume `plan-b-cli_arangodb-local-data`;
  `.gitignore` only in git. Ask before `./command.sh save`.

## 2026-07-06
- **Changed:** Bootstrapped knowledge system for this repo.
- **Why:** Cross-LLM durable knowledge + working memory.
- **Affected:** this repo only.

Last Updated: 2026-09-07
