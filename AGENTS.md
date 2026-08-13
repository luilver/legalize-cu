# AGENTS.md

## What this repo is

A **data-only** repository: Cuban legislation as Markdown, one file per law under `cu/`. There is no application code, no build/test/lint tooling, no CI, and nothing to run.

## Content is generated — don't hand-edit statutory text

Files are produced by the Legalize pipeline (source PDFs from the Gaceta Oficial de la República de Cuba, Constitute, and MINJUS). Content corrections belong upstream (fix `manifest.json`/`convert.py`, regenerate, re-commit); direct edits here will be overwritten. Commits are styled `[new]` (first publication of a law) and `[reform]` (amendment of an existing law).

## File layout

- `cu/Constitucion-2019.md` — Constitution, derived from Constitute ES HTML.
- `cu/Ley-NN-AAAA.md` / `cu/Ley-NNN-AAAA.md` — rank `ley` or `codigo` (e.g. `cu/Ley-59-1987-Codigo-Civil.md`, `cu/Ley-169-2024.md`).
- `cu/Decreto-Ley-NN-AAAA.md` / `cu/Decreto-NN-AAAA.md` — rank `decreto_ley` / `decreto`.
- Filename year = the law's own (approval) year, not the Gaceta publication year (e.g. `Ley-150-2022`, published 2023-09-13). Exception: the Constitution uses the proclamation year.

## Frontmatter schema

Stable schema per file: `title`, `identifier` (matches filename), `country: "cu"`, `rank` (`constitucion`, `ley`, `codigo`, `decreto_ley`, `decreto`), `publication_date`, `last_updated`, `status: "in_force"`, `source`, `journal_issue`, optional `notes`.

- `publication_date` = the official Gaceta issue date from the masthead (e.g. `2023-09-13`), **not** the approval date and **not** a date guess. `journal_issue` records the issue, e.g. `No. 87 Ordinaria de 2023`.
- For consolidated/book editions (`Ley-65`), keep the law's original date in `publication_date` only when the file is the original publication; otherwise record the edition's Gaceta issue and explain in `notes`.
- Article headings are emitted as `###### Artículo N` (six hashes); `bis`/`ter` variants keep the number and append the suffix (`###### Artículo 231 bis`).

## Shell gotchas

- `cu/` is small (~53 files); plain `ls cu` is fine, but never shell-glob whole repos if the file count grows.
- `rg -h` prints ripgrep help; use `rg --no-filename` for filenameless output.
- All files currently have `status: "in_force"`, so `status` is not yet a useful filter.

## Regeneration workflow

Artifacts live in `/tmp/legalize-cu/` (NOT in this git repo): `manifest.json` (source of truth for metadata), `convert.py` (PDF→Markdown converter), `pdfs/`, `test/` (generated output), `regen.py`. To rebuild:

```
python3 /tmp/legalize-cu/regen.py   # regenerates 53 files under /tmp/legalize-cu/test/
```

Then run the integrity gate: 53/53 files convert with 0 failures, only the documented genuine-gap files may lack articles, no masthead/ToC/GOC furniture lines, and known invariants hold (Ley-143 = 840 articles, Ley-145 = 124, Ley-59 = 528 keys with bis). Promote `test/*.md` → `cu/*.md` and commit each law with `[new]` in publication-date order.
