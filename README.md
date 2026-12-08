# NetPace-stats

Where the [gaffer](https://github.com/FrankRay78/gaffer-claude) records of [NetPace](https://github.com/FrankRay78/NetPace)'s pull requests are kept, and where their readable extracts are built. A record is one run on a pull request (a chain stage, a review round, a refresh) or its close. It holds the run's cost, findings counts, configured model and effort, and, on the close record, the title, whether it merged and the lines it changed.

NetPace pushes records here by dispatching [`gaffer-record.yml`](.github/workflows/gaffer-record.yml). Nothing here reads from NetPace. The records start with the first ones NetPace shipped after it switched to this repository. Nothing from before the switch was imported. The record schema, and every script that checks records or builds from them, belong to gaffer. This repository's workflows are copied unchanged from gaffer's [`templates/stats-repo/`](https://github.com/FrankRay78/gaffer-claude/tree/main/templates/stats-repo). They load gaffer's scripts from its `main` and contain no logic of their own. To pick up a change to the templates, copy them again. The contract all three repositories build against is [gaffer-claude#143](https://github.com/FrankRay78/gaffer-claude/issues/143).

## Layout

- `records/<owner>/<repo>/<pr>/` holds one JSON file per record, named `<at>-<run>-<id8>.json`: the record's time with its colons made dashes, its run in lower case with spaces made dashes (`raise-pr`, `review-2`), and the first 8 characters of its `id`. A file is written once and never overwritten, so a record delivered twice is kept once.
- `out/` is **generated**. Every file in it is rebuilt from `records/` and committed by a workflow. Do not edit it by hand, because the next rebuild overwrites the edit. It holds `costs.md` and `costs.csv` (one row per closed pull request), `records.jsonl` (every record flattened, with `repo` and `pr`), and `open.md` (the pull requests that have records but no `Closed` record).

## Workflows

- **Gaffer Record** (`gaffer-record.yml`) is dispatched with a pull request number and a record bundle. It checks the bundle, writes any records not already here, rebuilds `out/` and commits once. The two workflows share one queue, so their commits land one at a time.
- **Gaffer Rebuild** (`gaffer-rebuild.yml`) rebuilds `out/` from `records/` and commits it if it changed. Run it by hand after correcting a record.

## Correcting a record

1. Edit the record's file under `records/` and commit it to `main`. Git keeps the original.
2. Run the **Gaffer Rebuild** workflow from the Actions tab, or with `gh workflow run gaffer-rebuild.yml -R FrankRay78/NetPace-stats`.

Do not rename a record file or change its `id`. A later delivery of the same record would then be stored a second time.
