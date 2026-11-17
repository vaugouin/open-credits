# AGENTS.md - Agent guide for open-credits

## Canary

Start every reply with "Philippe,": no exceptions, including short replies and tool summaries.

Single canonical guide for coding agents in this repository. `CLAUDE.md` only points here. What the project is and its principles: [README.md](README.md). Cinephile App ecosystem, role: acquisition; the master database is the `T_WC_OC_*` tables of the T2S MariaDB (`doc/data-model.md`, decisions on the open questions, item 1).

## Where the decisions live

The project charter (32 decisions, taken with Philippe on 2026-10-14 and 2026-10-15), the data-model task and the pilot are tracked in the backlog, not here: `%USERPROFILE%/Nestor/projets/t2s-backlog/repos/open-credits.md` (OPEN-CREDITS-001 charter, -002 data model, -003 pilot). Read the charter before changing anything structural. Beyond the README principles, an agent must not contradict these:

- **Several submissions per title** are kept side by side; consolidated credits are computed from them. A single submission is authoritative.
- Names of private individuals (crowdfunding backers, thanked persons) are stored but kept out of the public view and of contributions until the consent question is settled.
- Keep the `T_WC_OC_*` tables free of foreign keys to other `T_WC_*` tables, and the code that reads non-OC tables (layer 4 comparisons, ROLE seeding) in one module (`doc/technology-choices.md`, section 4).

## Sub-folders

`client/` (the `opencredits` package, run on the contributor's PC) and `review/` (hand-check and submission intake on the VPS, plus the `oc-importer` service) each have their own `AGENTS.md` and `README.md`: read them before changing those folders.

## Conventions

- Python with `uv`. LF line endings (`.gitattributes`).
- Table definitions: `doc/sql/OC-tables.sql` (master, T2S conventions: upper-case columns, standard columns, no foreign key constraints, native `uuid` keys) and `doc/sql/client-sqlite.sql` (client, logical names, STRICT tables with foreign keys). A column added to one is added to the other, to `doc/data-model.md` and, if it travels, to `schema/submission.schema.json`. The agent's database account cannot run DDL: Philippe runs `OC-tables.sql`.
- Never commit video files, frames, SQLite databases or secrets (`.gitignore`).
- `.sql` files that must run on the VPS follow the ecosystem rule: committed and pushed first, then `~/docker/tools/runsqlvaugouindb.sh` (see `%USERPROFILE%/Code/tools/AGENTS.md`).
- Documentation in English (public repository).
