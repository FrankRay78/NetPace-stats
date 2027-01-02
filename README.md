# NetPace-stats

This repository keeps the [gaffer](https://github.com/FrankRay78/gaffer-claude) records of [NetPace](https://github.com/FrankRay78/NetPace)'s pull requests, and builds readable extracts from them. A record covers one run on a pull request (a chain stage, a review round, a refresh) or the pull request's close. It holds the run's cost and tokens, its findings, and its configured model and effort. The close record also holds the pull request's title, whether it merged, and the lines it changed.

NetPace sends records here by dispatching [`gaffer-record.yml`](.github/workflows/gaffer-record.yml). Nothing here reads from NetPace. Every record is a schema 2 record. They start with NetPace #664, the first pull request recorded after gaffer's schema change. The records from before the change (NetPace #662 and #663) were removed in commit `57355e9` and are still in git history.

The record schema belongs to gaffer, and so does every script that checks records or builds from them. This repository's workflows are copied unchanged from gaffer's [`stats/templates/`](https://github.com/FrankRay78/gaffer-claude/tree/main/stats/templates). They load gaffer's [`stats/stats.sh`](https://github.com/FrankRay78/gaffer-claude/blob/main/stats/stats.sh) from its `main` and contain no logic of their own. To pick up a change to the templates, copy them again. Gaffer's [`docs/chain.md`](https://github.com/FrankRay78/gaffer-claude/blob/main/docs/chain.md) documents the setup and every extract column, under *Setting up a stats repository*, *The columns of the extracts* and *The findings extract*.

## Layout

- `sources.txt` lists the repositories whose records are accepted here, one `<owner>/<name>` per line. See *Which sources are accepted*, below.
- `records/<owner>/<repo>/<pr>/` holds one JSON file per record, named `<at>-<run>-<id8>.json`:
  - `<at>` is the record's time, with its colons changed to dashes.
  - `<run>` is its run in lower case, with spaces changed to dashes (`raise-pr`, `review-2`).
  - `<id8>` is the first 8 characters of its `id`.

  A file is written once and never overwritten, so a record delivered twice is kept once.
- `out/` is **generated**. Both workflows rebuild it in full from `records/` and commit it. Do not edit it by hand, because the next rebuild overwrites the edit. It holds:
  - `costs.csv`: one row per closed pull request, newest close first, giving each stage's cost, the total tokens, the lines changed, and the risk tier.
  - `findings-counts.csv`: the same rows, with each reviewing stage's findings counts. It joins `costs.csv` on `Repo` and `PR`.
  - `findings.csv`: one row per finding any record lists, with its latest outcome.
  - `records.jsonl`: every record on its own line, with its `repo` and `pr`.

## Workflows

- **Gaffer Record** (`gaffer-record.yml`) is dispatched with a pull request number and a record bundle. It checks the bundle, writes any records not already here, rebuilds `out/` and commits once. The two workflows share one queue, so their commits land one at a time.
- **Gaffer Rebuild** (`gaffer-rebuild.yml`) rebuilds `out/` from `records/` and commits it if it changed. Run it by hand after correcting a record.

## Which sources are accepted

Only the repositories listed in [`sources.txt`](sources.txt) can have records stored here. A delivery from any other fails its **Gaffer Record** run, which names the repository, and stores nothing. The sender is not told.

- Capitals count, so spell an entry as GitHub spells the repository. If NetPace is renamed or transferred, change its entry too.
- An empty list, or one holding an invalid entry, refuses every delivery.
- After correcting the list, re-run the failed run to store its records.

The list guards against mistakes only, such as a copy of NetPace whose settings still name this repository. Gaffer's [`docs/chain.md`](https://github.com/FrankRay78/gaffer-claude/blob/main/docs/chain.md) describes the file in full, under *Setting up a stats repository*.

## Correcting a record

1. Edit the record's file under `records/` and commit it to `main`. Git keeps the original.
2. Run the **Gaffer Rebuild** workflow from the Actions tab, or with `gh workflow run gaffer-rebuild.yml -R FrankRay78/NetPace-stats`.

If the schema refuses a record file, the build fails, names the file, and leaves `out/` as it was. Do not rename a record file or change its `id`. A later delivery of the same record would then be stored a second time.
