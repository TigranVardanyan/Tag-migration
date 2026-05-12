# Tag Migration Notebook

This repository contains a production-oriented Jupyter notebook that migrates tags and tag history between SystemLink workspaces when system or asset ownership has changed.

## What the notebook does

1. Queries systems from **System Management** and assets from **Asset Management**.
2. Queries matching tags from **Tag Service** using path filters described in the HLD.
3. Detects workspace mismatches between owners (system/asset) and tags.
4. Reads full historical data using **Tag Historian** continuation tokens.
5. Recreates or updates tags in the target workspace.
6. Writes historical values in configurable batches with throttling delay.
7. Validates migration by comparing source and destination history counts.
8. Deletes source tags only after successful validation.

## Files

- `Tag migration script.ipynb` – end-to-end migration workflow with reusable functions and docstrings.
- `Tag Migration script.md` – high-level design and migration requirements.
- `nitag.yaml` – Tag Service OpenAPI reference.
- `nitaghistorian.yaml` – Tag Historian API reference.
- `niapm.json` – Asset Management API reference.
- `nisysmgmt.json` – Systems Management API reference.

## Required environment variables

- `SYSTEMLINK_API_KEY` – API key for SystemLink services.
- `SYSTEMLINK_HTTP_URI` – Base HTTP URI for the deployment (for example `https://server`).

## Optional environment variables

- `DRY_RUN` (default: `true`) – when true, performs discovery and planning only.
- `TARGET_WORKSPACES` – comma-separated list of workspace IDs to include.
- `DEBUG_TAG_PREFIX` – migrate only tags with this path prefix.
- `HISTORY_READ_PAGE_SIZE` (default: `1000`) – page size for history query.
- `HISTORY_WRITE_BATCH_SIZE` (default: `1000`) – write batch size.
- `WRITE_BATCH_DELAY_SEC` (default: `1.0`) – delay between history write batches.

## Recommended execution flow

1. Run notebook with `DRY_RUN=true` and inspect `summary` output.
2. Validate candidate count and workspace mappings.
3. Re-run with `DRY_RUN=false` during maintenance window.
4. Review `tag_migration_summary` scrapbook artifact for audit results.

## Developer notes

- The notebook is intentionally function-centric to support testability and review.
- Each API interaction is wrapped with retry logic and explicit error propagation.
- Functions include docstrings so behavior and expected payloads are clear during maintenance.
