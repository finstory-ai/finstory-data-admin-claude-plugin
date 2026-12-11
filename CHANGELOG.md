# Changelog

All notable changes to the finstory data admin plugin are recorded here. The version is the one in `.claude-plugin/plugin.json`.

## 1.0.6 (2026-12-11)

- README: the role rules and the Team and Enterprise steps now match finstory's help site, which it links for the steps with pictures. A power user may also manage source connections and schedules, and on Team and Enterprise every member adds the plugin, because Claude's organization marketplaces take only private repositories (INBOX-330). It also says which file layout Claude loads, with a first example prompt that fits it, which plan each job needs, where to read what a source system needs first, and that Claude can then load it every month. The privacy link now opens the part of the privacy policy about Claude.
- `scripts/check-tools.mjs` also fails when a skill names a skill that is neither this plugin's nor the finstory plugin's, as `board-story` was (INBOX-331). 1.0.4 and 1.0.5 are first published with this version.

## 1.0.5 (2026-11-07)

- All three skills and the README: stories are now the finstory plugin's `finstory-scroll-story` skill, as finstory retires page-by-page stories and the finstory plugin drops `board-story`. `scripts/tools.snapshot.json` drops the finstory connector's removed page tools (KAN-564).

## 1.0.4 (2026-10-23)

- `restate-structure`: the connector's `upsert_members` can now move an existing subtotal or account to another parent, or to another place among its parent's children, after the same check; a move is marked as moving figures. `attach_shared_members` adds derived links (an account's figures reversed, or as movements) beside shared ones, and changes a link that already exists instead of skipping it. A subtotal still can't be deleted from here.

## 1.0.3 (2026-10-16)

- `restate-structure` and `build-model`: the connector's `create_rollup_members` is now `upsert_members`. It creates subtotals as before, after a check that writes nothing, and it can also correct an existing subtotal's or account's name, account type and sign. The skill says when a correction changes figures. A subtotal still can't be deleted from here, and an account's first home still can't move.

## 1.0.2 (2026-10-07)

- `load-data`: a load can add to a slice instead of replacing it (`begin_data_load` with `mode` "append", for new accounts, entities or periods). The skill asks which the user wants, skips the rollback copy because nothing is deleted, and handles an upload refused as `duplicate_keys` by showing the rows and asking before adding to figures that are already there. Where the connector has no `mode` yet, every load still replaces.

## 1.0.1 (2026-10-07)

- `load-data`: the check of the upload route now runs after `begin_data_load` (which returns the upload URL) and before the confirmation, and passes only on a 401 "upload_token_required" answer. Any other answer, a 404 included, stops the load before anything is deleted.

## 1.0.0 (2026-10-01)

First release.

- Bundles the finstory data admin connector (`https://mcp.finstory.ai/mcp-data-admin`) through `.mcp.json`.
- Adds the `load-data` skill: loads a budget, forecast, actuals or a one-period correction from a workbook or CSV, with every question asked and every load confirmed against measured figures.
- Adds the `restate-structure` skill: restates accounts or entities under a second structure from a mapping, with the outline approved while it is still empty and the totals checked against the mapping.
- Adds the `build-model` skill: builds a model from a source system such as Adaptive or NetSuite, with a preview and a confirmation before each sync, load and schedule.
- Checked against the Data Admin connector's 29 tools (`scripts/check-tools.mjs`).
