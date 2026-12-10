# NetPace-stats

This is where the [gaffer](https://github.com/FrankRay78/gaffer-claude) records of [NetPace](https://github.com/FrankRay78/NetPace)'s pull requests are kept.

## Status: cleared for gaffer's new record schema

Gaffer is being upgraded, and the upgrade changes the record schema in ways that break compatibility. The repository was cleared on 2026-12-10 because the old records would not fit the new schema. It holds no records and no generated `out/` files until NetPace ships records in the new schema.

The cleared records were for NetPace pull requests #662 and #663. They are still in git history. Commit `d53adcf` is the last commit that has them.

## Workflows

The two workflows in `.github/workflows/` are still the ones from the old gaffer templates, so they still accept old-schema records:

- **Gaffer Record** (`gaffer-record.yml`)
- **Gaffer Rebuild** (`gaffer-rebuild.yml`)

Do not dispatch either workflow until the new templates replace them, or old-schema records will come back. When the upgraded gaffer ships its new [`templates/stats-repo/`](https://github.com/FrankRay78/gaffer-claude/tree/main/templates/stats-repo), copy those workflows over these files unchanged. Then rewrite this README to describe the new layout.
