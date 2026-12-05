# CLAUDE.md – Mini Code

Read this file before you start a task. It contains the rules for agents in this repository.

## Overview
Mini Code is a code editor in one HTML file. It runs in a browser, or as a claude.ai artifact with a project database.

## Structure
The repository follows the jelk package layout 2 (`docs/package-layout.md` in `canotir/jelk`).
- `skill/mini-code/`: the skill folder. The installer prompt zips exactly this folder. Put no other files into it.
  - `SKILL.md`: the skill `/mini-code` (new, open, list, update).
  - `assets/index.html`: the full application (HTML, CSS and JavaScript).
  - `references/integration.md`: data model and procedures for artifact mode.
  - `references/data-notes.md`: the data model version and the data changes of each version.
  - `scripts/page_check.py`: the shared page script of all jelk packages. Do not change it here. Change it in all four repositories together.
- `docs/images/`: screenshots for the README.

## Hardware
None.

## Commands
- Run: open `skill/mini-code/assets/index.html` in a browser.
- Page script: `python3 skill/mini-code/scripts/page_check.py`.
- Syntax check: extract the script and run `node --check`.
- Build: none.

## Tools
- Languages: HTML, CSS, JavaScript (ES2020, no framework).
- Formatter and linter: none at this time.
- Tests: manual tests and Playwright scripts (not in the repository).
- Branch model: `main` holds the releases. `dev` holds the development version. Use feature branches from `dev` for large changes.
- Version scheme: Semantic Versioning (MAJOR.MINOR.PATCH).

## Project rules
- Keep the application in one file. Do not add external code, fonts or images.
- Treat all data from the database and from imported files as text. Escape it before you put it into HTML.
- Do not put artifact IDs, links or personal data into the repository.
- Data model changes: obey the rules in `skill/mini-code/references/data-notes.md`. Migrations only add records or fields. The only exception is `version` in `meta/schema` (refer to `references/data-notes.md`). Change `DATA_SCHEMA` in `assets/index.html`, `references/data-notes.md` and `references/integration.md` together.

## Release
The version number is in these locations. Change all of them for each release.

| File | Location | Example |
|------|----------|---------|
| `skill/mini-code/assets/index.html` | `<meta name="mini-code-version" content="…">` in `<head>` (line 7) | `content="0.8.0"` |
| `skill/mini-code/assets/index.html` | `<meta name="jelk-package" content="mini-code@…">` in `<head>` (line 8). It must stay in the first 15 lines. | `content="mini-code@0.8.0"` |
| `skill/mini-code/SKILL.md` | Line `Jelk-package: mini-code@…`. Change it for each release, also if the skill did not change. | `Jelk-package: mini-code@0.8.0` |
| `skill/mini-code/references/data-notes.md` | Row in the table "Versions" | `| 0.8.0 | 1 | No change. |` |
| `CHANGELOG.md` | New heading at the top | `## 0.8.0 – 2026-12-06` |

The README has no version number: the installer prompt takes the newest release tag.

On a development branch, the meta tags and the `Jelk-package` line have the suffix `-dev` (for example `0.8.0-dev`). For a release, remove the suffix before you merge into `main`. The installer prompt uses only release tags, so it never installs a branch.

The welcome screen reads the version from the meta tag `mini-code-version`. No other code holds the version. The page code does not read the tag `jelk-package`.

Procedure:

1. Change the version in all locations in the table.
2. Make sure that the commands in `skill/mini-code/SKILL.md` and in the section "Skill commands" of `README.md` agree.
3. To find old version numbers, run `grep -rn "0\.7\.0" README.md skill` (use the old version). Do not change the version numbers in the history table of `references/data-notes.md` or in `CHANGELOG.md`.
4. Run `python3 skill/mini-code/scripts/page_check.py`. Its `version` must equal the `Jelk-package` line.
5. Commit. Get approval, then push.
6. The owner creates the release and the tag on GitHub, with the target `main`. The tag must point to the commit that contains the new version numbers. The git proxy of Claude sessions blocks tag pushes.

## Deviations
- This repository has no GLOBAL_AGENTS.md and no separate AGENTS.md. The owner decided on 2026-11-25 to keep all agent rules in this file.
- The code uses short names for some UI variables (for example `fs`, `cm`, `S`) to keep the single file compact.
