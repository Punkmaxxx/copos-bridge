# CoPOS Bridge — HANDOFF

**Architecture invariant (user-confirmed 2026-12-31):** CoPOS has **no working inventory** — it only supplies sales and spoilage movement (plus item/price master data). Barcode Inventory is the source of truth for real-world counts; Spoilage Tracker mirrors shelf/back lots. Never treat CoPOS `qty_on_hand`/`copos_counts` as authoritative stock; count snapshots/files are reference checks, `Export INYYYYMM.TXT` pushes BI counts to CoPOS, and the CoPOS item-import Qty (QOH) field defaults off in every UI. Analytics (`analytics-v1`) is strictly read-only: no writes to inventory, spoilage, CoPOS, price batches, workflow or ledger data, and no new schema/migration.


Architecture, decisions, pitfalls, verification status, and next steps.

## What this repo is

`copos-bridge` translates between the local grocery data stores
(`barcode-inventory` per-aisle SQLite DBs, `spoilage-tracker` expirations) and
the CoPOS POS system's tab-delimited file interfaces:

```
 local barcode-inventory DBs            CoPOS
 ┌────────────────────────┐   export   ┌──────────────────────────────┐
 │ products (per aisle)   │ ─────────► │ ITMCAT.TXT  ITEMS###.TXT     │
 │ spoilage data (future) │  mapping   │ IPTMP###.TXT                 │
 └────────────────────────┘            └──────────────────────────────┘
 ┌────────────────────────┐   import   ┌──────────────────────────────┐
 │ products (fill/overwr) │ ◄───────── │ item file, movement, counts, │
 │ target copos-import.db │   plan +   │ pricing, sale file, TLOG     │
 └────────────────────────┘   apply    └──────────────────────────────┘
```

Everything is stdlib-only Python 3.10+; runtime data is git-ignored.

## Analytics Dashboard (2027-01-01 — latest)

- **Pure read-only engine (`analytics.py`, mirrored JS `analytics-v1`)**: desktop mirror of the shared web Analytics tab with matching fields, formulas, JavaScript-compatible `jsnum` rounding, deterministic ordering, insight codes/text and health contract for identical fixtures.
- **Inputs:** Barcode Inventory products/on-hand snapshot (canonical primary product per UPC ranked stocked/non-default/described/qty, category/vendor/db-slug exact case-insensitive scope, nullish SRP/cost fallbacks to item prices, stock cost/SRP values), Spoilage Tracker active lots (skip spoilage markers/deleted, `quantity - thrown_away` or `remaining`, candidate-key/registry matching, orphan lots as Unmapped when unfiltered), staged CoPOS daily movement rows covering current + previous periods (active CoPOS item matcher, code/alt-code/PLU/registry mapping, unmatched as Unmapped when unfiltered), and optional health inputs.
- **Params/period:** `normalize_params` (`days`/`range_days`/`horizon_days` 1–365 default 30, category <=120, vendor <=120, `db_slugs` lower dedupe <=50, limit 1–500 default 200); deterministic `params_text` (`{days} days · category … · vendor … · aisles …`); strict UTC `YYYY-MM-DD` (else UTC today) with current `today-(D-1)..today` and previous period immediately before.
- **Model (`analytics-v1`):** `period`, `summary.current`/`previous` (`units_sold`, `revenue`, `cogs`, `gross_profit`, `margin_pct`, `items_sold`, `days_with_sales`, `avg_daily_units`, `avg_daily_revenue`, `qty_spoiled`, `shrink_rate_pct`), `summary.delta` + `delta_pct` (units/revenue/gross/shrink), `summary.inventory` (`items_in_scope`, on-hand/shelf/back units, stock cost/SRP value, out-of-stock/negative counts, categories/vendors/aisles, expiring 7d/14d units, expired units, spoilage at-risk value), `summary.health` (price sync `{drift_rows, clean, matched, local_only, copos_only}` + replenishment `{order_lines, order_units, estimated_order_cost, by_status, vendors_with_orders}` only; local desktop data-quality findings are intentionally excluded), `daily` (D ascending entries), `by_category`/`by_aisle`/`by_vendor` rollups (include inventory-only products, deterministic revenue/units/name sorting, vendor cap 50), `top_sellers` (plus `rows_total`/`rows_returned`), `spoilage` top items + expiring/expired lots (<=14d, cap 100), and exact-order `insights` (`no_sales`, `negative_stock`, `expired_stock`, `expiring_soon`, `out_of_stock`, `high_shrink`, `sales_drop`, `sales_growth`, `price_drift`, `replenishment`).
- **Exports/text:** `analytics_text`; `export_analytics_json` (indent 2, trailing newline, directory/no `.json` → `analytics.json`); `export_daily_csv` header `date,units_sold,revenue,cogs,gross_profit,qty_spoiled,items_sold`; `export_top_csv` header `upc,description,category,db_slug,vendor,units_sold,revenue,cogs,gross_profit,margin_pct,qty_spoiled,on_hand,srp,cost`; CSV CRLF + formula-injection guard. No new schema/migration; analytics never writes any live data.
- **CLI:** `copos_bridge_cli.py analytics [--days 30 --category --vendor --db-scope DB --copos-db X --spoilage-db Y --store Z --today YYYY-MM-DD --limit 200 --rows 30 --out FILE --csv FILE --csv-top FILE]` (+ inherited `--json`, `--barcode-dir`, `--mapping`); opens the bridge store when `--store` is given or the default store file exists, builds from sources with health, prints `ANALYTICS DASHBOARD` text or exports JSON/daily CSV/top CSV.
- **Desktop Qt + Tk Analytics tabs:** added after Replenish and before Registry (Qt tab count 13); CoPOS SQLite/Spoilage DB/Store DB path inputs, Days/Category/Vendor/Aisles filters, Refresh analytics, summary/meta/assumptions/read-only hint, compare table, category/aisle/vendor tables (Tk combined breakdown tree), top sellers table, spoilage/expiring tables, insights label, JSON/daily CSV/top CSV export; local read-only preview/export only, shared multi-user Analytics UI lives in the web CoPOS Bridge → Analytics tab.
- **Tests:** copos-bridge **95/95** + integration **1/1** (new `test_analytics_model_cli_exports_and_filters`, `test_analytics_tk_tab`); bridge Qt **52/52** (new `AnalyticsTabTests`); web **203/203**; shell **`spoiled-rotten-shell-v96`**. Field-readiness pass (2027-01-02): synthetic 2-day movement simulation (sales/spoilage, new aisle inventory, new lots/dates, zero-padded PLU, unmatched quick-add, backups) passed 76 checks; field-fixture parity across analytics/replenishment/scenario/sell-by was 0 diffs; daily-movement reapply uses stable Default marker source (no extra backup); analytics matches PLU candidate keys; desktop sell-by normalizes raw spoilage rows; CLI `--store` works globally before `analytics`; live read-only browser smoke of all pages/bridge tabs showed no JS errors; standalone Android builds/tests passed. No production rows modified.

## Full repo code audit (2027-01-01 — latest)

- **Regression matrix all green (re-run after audit fixes unless noted):** web **200/200** (`node --test tests/*.test.mjs`), all first-party JS `node --check` clean, Worker index import OK; copos-bridge **93/93** + integration **1/1**, bridge Qt **51/51**; `barcode-inventory` Tk **185/185**, Qt **199/199**, suiteqt **55/55**; `spoilage-tracker` Tk **74/74**, Qt **59/59**, suiteqt **54/54**; `copos-sim` Tk **47/47**, Qt **40/40**, suiteqt **54/54**; `pyside6-conversion` staging `run_tests.sh` exit 0 (389 tests per README); Python `compileall` OK for all upstream app repos; `grocerystack` audit OK + sync UP TO DATE; `groceryslim` web **120/120**, audit OK + sync UP TO DATE.
- **Audit fixes:** Python desktop models now use JavaScript-compatible half-up rounding via `jsnum.py` (`scenario_lab.py`, `replenishment.py`, `sell_by.py`, `price_sync.py`, `count_reconcile.py`, `daily_close.py`) — closes web/desktop parity drift on `.5` cases; scenario/replenishment spoilage-lot input now accepts both raw `quantity - thrown_away` rows and normalized `remaining` rows; replenishment recent daily movement keys are canonicalized; parity regression assertions added for odd rates and lot remaining; public docs/example configs scrubbed of leaked Worker deployment IDs and personal email.
- **Live safety verification (read-only):** `/api/health` 200, shell **`spoiled-rotten-shell-v93`**, live bridge Replenish/Scenario Lab markers + app.js syntax OK; new endpoints unauth 401 (`/api/replenishment`, `/api/scenario-lab`, `/api/scenario-lab/runs`, `/api/ops-ledger`, `/api/data-quality/inbox`, `/api/mapping-registry`); production D1 `spoilage-tracker-db` has all expected tables/columns for migrations 0025–0028 (registry, inbox dismissals/task source columns, `ops_ledger`, `scenario_lab_runs`), `copos-tracker-db` has `copos_amend_backups`/`copos_amend_backup_rows`; no production rows modified by the audit. Second independent audit pass: hardened ops-ledger sync/record and DQ dismiss/restore permissions (manager/admin/token only), added aisle-restricted filtering on shared catalog + replenishment/scenario/ops/DQ reads and request-scope 403s, fixed mapping-registry delete validation and made replace-import non-destructive, added CSV formula-injection guards, scenario facet null guard + ownership-aware delete button, LIKE-wildcard escaping, DQ sync race handling; aligned desktop/web PLU-suffix matching, inactive-item exclusion, null-quantity lot handling, zero-price fallback, margin rounding formula, strict UTC dates and count-export half-up rounding; regression assertions added. Remaining low-risk notes: migration 0026 is not rerunnable (SQLite ALTER ADD COLUMN), ledger FNV/hash watermark edge cases, and staging remains the older base reference.
- **Honest notes:** `pyside6-conversion` staging stays the base reference snapshot (its CoPOS bridge UI does not include the later upstream tabs; upstream `copos-bridge` is source of truth); `spoilage-tracker-data` is intentionally private and tracks the runtime snapshot for scheduled email/lookup workflows.

## Replenishment & Par Suggestions (2026-12-31)

- **Read-only replenishment engine (`replenishment.py`, mirrored JS `web/public/co-pos/lib/replenishment.js`)**: `par-v1` model over Barcode Inventory stock, Spoilage Tracker lots/expiry, and CoPOS sales/movement velocity + prices via the bridge/simulator, plus shared mapping-registry aliases. No new table/migration: pure projection/export only; **never changes stock, orders, prices, CoPOS data or batches**.
- **Model:** params `lead_days` (default 3, 0–60), `safety_days` (3, 0–60), `par_days` (10, 1–120; effective par cover max(par_days, lead+safety+1)), `fallback_par_units` (6), `fallback_reorder_floor` (2), optional `category`, `vendor`, `db_slugs`. With velocity (recent staged daily movement 30d first, then CoPOS item sales_30d/3mo/6mo): daily rate, ROP = ceil(rate × (lead+safety)), par = ceil(rate × effective par days), FEFO lot-capacity spoilage risk within the par horizon subtracted from usable stock, projected stock at delivery = max(0, usable − rate×lead), order up to par minus projected delivery stock; statuses `order_now`/`count_first`/`watch`/`overstock`/`no_order`, priorities urgent/high/medium/low, statuses/reasons/action/estimated cost. **No velocity:** explicit inventory-only fallback (par 6u, floor 2u, low confidence); negative stock is always `count_first` (no order until counted). CoPOS has no working inventory and only supplies movement/prices.
- **Desktop Qt + Tk Replenish tab** (after Scenario Lab): CoPOS/Spoilage DB paths, lead/safety/par days, fallback par/floor, category/vendor/aisles filters, Suggest button, status/hide-no-order filters (Qt), order-by-vendor table, item suggestion table, JSON/CSV export; local preview only, shared team UI lives in web `Replenish` tab.
- **CLI:** `copos_bridge_cli.py replenish [--lead-days --safety-days --par-days --fallback-par --fallback-floor --category --vendor --db-scope --today --limit --rows --out --csv --copos-db --spoilage-db]` (+ inherited `--json`); prints `REPLENISHMENT & PAR SUGGESTIONS` or exports JSON/CSV.
- **Tests:** copos-bridge **93/93** + integration 1/1 (new `test_replenish_suggestions_cli_and_fallback`, `test_replenish_tk_tab`); Qt **51/51** (new `ReplenishTabTests`); web **200/200** (`copos-replenishment.test.mjs` 3 tests); shell `spoiled-rotten-shell-v93`.

## Scenario Lab (2026-12-31 — latest)

- **Read-only what-if projection engine (`scenario_lab.py`, mirrored JS `web/public/co-pos/lib/scenario_lab.js`)**: linear-v1 model combining Barcode Inventory stock, Spoilage Tracker active lots/expiry windows, CoPOS sales velocity (`sales_30d` → `sales_3mo` → `sales_6mo`, independent of recent-sales overrides) and prices, shared mapping-registry aliases, and optional category/aisle scope. Levers: horizon 1–365 days (default 14), demand ±(-90..500)%, SRP (-90..500)%, cost (-90..500)%, shrink/waste (-100..500)%; FEFO lot-capacity spoilage risk, stockout/reorder vs on-hand, ending stock, margin, by-category/by-aisle rollups, highlights (profit up/down, spoilage risk, stockout, reorder). **Preview/save never mutates any live data** (inventory, spoilage, CoPOS items/prices, movement, batches).
- **Desktop Qt + Tk Scenario Lab tab** (after Ops Ledger): CoPOS DB + Spoilage DB paths, name/date-independent local preview with horizon, demand/SRP/cost/shrink %, category and aisle-scope inputs, Preview, summary baseline vs scenario vs Δ, compare table, highlights, item projection table, Export JSON/CSV. Desktop is local preview/export; saved shared scenarios and team compare live in the **web Scenario Lab** tab (migration 0028 `scenario_lab_runs`).
- **CLI:** `copos_bridge_cli.py scenario [--horizon-days/--days N --demand-pct --price-pct --cost-pct --shrink-pct --category --db-scope DB --today YYYY-MM-DD --limit N --rows N --out FILE --csv FILE --copos-db X --spoilage-db Y]` (+ inherited `--json`); prints `SCENARIO LAB` summary/rows or exports projection JSON / rows CSV. `--out` JSON includes `params` and full `projection`.
- **Guardrail:** CoPOS has no working inventory and only supplies sales velocity/prices; Barcode Inventory stock + Spoilage lots are the physical basis for units/stockout/expiry; the model is explicitly an assumption-based linear what-if, not a forecast or live mutation.
- **Tests:** copos-bridge **91/91** + integration 1/1 (new `test_scenario_lab_projection_cli_and_exports` and `test_scenario_lab_tk_tab`); Qt **50/50** (new `ScenarioLabTabTests`); web **197/197** (`copos-scenario-lab.test.mjs` 3 tests); shell `spoiled-rotten-shell-v90`.

## Unified Operations Ledger (2026-12-31 — latest)

- **Shared Worker ledger** (spoilage-tracker/web migration `0027_ops_ledger.sql`, applied in production): one chronological idempotent event log `ops_ledger` with `event_key`, `occurred_at`, `store_day`, `source_system`, `source_app`, `category` (`inventory/spoilage/bridge/copos/movement/counts/pricing/workflow/inbox/registry/email/admin/sync/backup/other`), `action`, `outcome`, actor/role, aisle, entity/ref/detail, `qty_delta`/`amount_delta`, before/after JSON, correlation/source refs, metadata. Existing `activity_log` calls dual-write in real time (`users.js` logActivity → `ops_ledger_core.js`); `POST /api/ops-ledger/sync` backfills/ingests `activity_log`, price batches & lines, CoPOS daily movement reports/applied lines, CoPOS amendment backups, mapping-registry provenance, workflow tasks/notes and category-change requests idempotently (`INSERT OR IGNORE` by deterministic keys); `/api/ops-ledger/record` accepts explicit API/desktop events (≤200/request). `GET /api/ops-ledger` filters by `from/to/category/source/outcome/db_slug/actor/search/entity_key/reference/correlation_id`, paginates (`limit` ≤500, `format=csv` ≤5000), returns summary (by category/source/outcome/aisle, qty/amount sums, earliest/latest/last ingested). Requires migration 0027 (503 pre-migration).
- **Desktop local preview (`ops_ledger.py`)**: maps the bridge staging store `audit_log` (import/export apply, daily movement apply, count reconciliation apply, price sync apply/pull, amend apply/restore) to the same event shape with `op:v1:local-audit:<id>` keys, category/search filters, summary, `UNIFIED OPS LEDGER` text, JSON/CSV export. Qt/Tk **Ops Ledger** tab (after Work Inbox) shows the local preview with filters and export; CLI `copos_bridge_cli.py ops-ledger [--limit --category --search --rows --out --csv]` (+ inherited `--json`) does the same. Full cross-system ledger/UI/export lives in the **web CoPOS Bridge → Ops Ledger** tab; desktop events can be pushed via `POST /api/ops-ledger/record` (explicit event keys supported, duplicates skipped).
- **Web Ops Ledger tab** (`#tabOpsLedger`, `#opsLedgerPanel`): auto-syncs existing logs on first open; filters (from/to date, category, source, aisle, outcome, search, limit), summary cards, pagination (Newer/Older), entry detail with expandable before/after + metadata, CSV download via server (`format=csv`), JSON download of current filtered view (≤2000), sync/refresh/log.
- **Invariant preserved:** ledger records facts; Barcode Inventory remains real-world count source and CoPOS has no working inventory (sales/movement/catalog data only).
- **Tests:** copos-bridge **89/89** + integration 1/1 (new local ledger preview/filter/export/CLI + Tk Ops Ledger tab tests); Qt **49/49** (new `OpsLedgerTabTests`); web **194/194** (`tests/copos-ops-ledger.test.mjs` 3 tests); shell `spoiled-rotten-shell-v89`.

## Data-Quality Work Inbox (2026-12-31 — latest)

- **Local findings engine (`dq_inbox.py`)** combines the 10.10 App ↔ CoPOS catalog audit (price/description drift, missing/app-only items, CoPOS-only movers/items), Barcode Inventory data quality (negative stock, missing metadata, duplicate UPCs across aisles), Spoilage Tracker parity/orphan lots/expired lots, Sell-By Risk high items, expired CoPOS sale windows, and shared mapping-registry gaps (missing aisle location map, unmapped categories). Each finding has a deterministic idempotent key `dq:v1:<kind>:<db_slug>:<code>` matching the web worker's pure builder (`web/public/co-pos/lib/dq_inbox.js`), severity/priority, task type (`counts`/`markdowns`/`custom`), aisle/UPC/source refs, detail and suggested fix.
- **Desktop Qt + Tk Work Inbox tab** (after Price Sync): CoPOS DB + Spoilage DB paths, Refresh findings, severity/kind filters (Qt), summary, table, **Export JSON** and **Export CSV…** (`data-quality-work-inbox.json/.csv`). It is a local preview/export; pushing findings into the shared, multi-user workflow task inbox is done from the **web CoPOS Bridge → Work Inbox tab** (assignee username, select/all, idempotent sync; done tasks are not reopened).
- **CLI:** `python3 copos_bridge_cli.py data-quality [--copos-db X --spoilage-db Y --today YYYY-MM-DD --limit N --rows N --out FILE --csv FILE]` (`--json` is inherited from common); prints `DATA-QUALITY WORK INBOX` text or exports JSON/CSV with the same finding keys.
- **Invariant preserved:** Barcode Inventory owns real-world counts; CoPOS has no working inventory and only contributes movement/sales/catalog data; findings such as negative stock, parity mismatch and expired lots are framed as Barcode Inventory/Spoilage actions (reason-gated count reconciliation / spoilage check).
- **Tests:** copos-bridge Tk **87/87** + integration 1/1 (new `test_data_quality_work_inbox_findings_sources_exports_and_cli` and `test_work_inbox_tk_tab`); Qt **48/48** (new `WorkInboxTabTests`); web **191/191**. Shared workflow task schema gained `source_system/source_ref/source_key/finding_kind/last_seen_at` via spoilage-tracker migration **0026** (unique partial index on `source_key`).

## Shared Mapping Registry (2026-12-31 — latest)

- **One shared registry schema** replaces browser-local mapping as source of truth: category mapping, aisle/location map, PLU alias registry and field provenance. Web stores it centrally in D1 (`mapping_registry_settings/categories/locations/aliases/provenance`, migration `0025_mapping_registry.sql`); desktop stores the same normalized sections in `copos-mapping.json` via `MappingConfig` + `mapping_registry.py`; both exchange JSON (web Download/Import JSON, desktop Export/Import JSON, CLI `registry export/import`). Legacy browser `copos_bridge_mapping_v1` can be migrated once via `Migrate browser mapping → registry`; localStorage remains offline fallback only.
- **Category mapping:** Export tab edits now call `POST /api/mapping-registry/category` (shared cloud registry) and render from `registryToMapping()`; auto-map new merges into registry; values still validate code ≤8, description ≤30, deterministic auto codes fallback.
- **Aisle/location map:** `db_slug/db_label → copos_department/copos_location/note/active`; export writes `Location` on CoPOS item rows from the active mapping (both Python `build_export_rows` and JS `buildCoposExport`); CLI `registry location --slug …`.
- **PLU alias registry:** explicit `canonical_key ↔ alias_code` links (`plu/alt_code/upc/gtin/vendor`, active flag). Matching now augments automatic GTIN/PLU candidates in Sell-By Risk, Price Sync, Count Reconciliation (Python + JS) and bulk import/count compare (`translator.build_import_plan` / `compare_counts`, JS `compareCounts`); matched rows report `match_method: "alias"` where appropriate (price/sell use existing method naming). Web handlers load registry from D1 automatically; desktop UI/CLI pass `app.mapping`.
- **Field provenance:** `entity_type/entity_key/field_name/value/source_system/source_ref/confidence/seen_at/updated_at/updated_by`; automatic records are written by desktop count apply (`Barcode Inventory count reconciliation`), desktop price pull (`CoPOS price sync`), web counts apply (`Barcode Inventory count reconciliation`), and web price-batch apply (`Price batch` `#id`); manual entries/removals via Registry tab or CLI `registry provenance`.
- **Desktop Qt + Tk:** new **Registry** tab after Price Sync: summary, Refresh, Import/Export registry JSON, add/remove location mappings, PLU aliases, and provenance records; category mapping remains in Export tab. Shared code `mapping_registry.py` with `registry_snapshot`, `import_registry`, `set_category/location`, `add_alias/remove_alias`, `record_provenance`, `alias_candidates`, `location_for`, `registry_text`.
- **CLI:** `copos_bridge_cli.py registry show|export|import|category|location|alias|provenance|settings` with `--file`, `--name/--slug/--code/--department/--margin/--active/--delete/--canonical/--alias/--alias-kind/--entity-type/--entity-key/--field/--value/--source/--source-ref/--key`, plus `--json`. `sell-by`, `count-reconcile`, `price-sync` load the mapping registry automatically.
- **Tests:** copos-bridge **85/85** + integration 1/1 (new registry core/export/location/provenance, alias integration across sell-by/price-sync/counts, Tk registry tab); Qt **47/47** (new `RegistryTabTests`). Web mirror: `public/co-pos/lib/registry.js` + `src/mapping_registry.js`; web tests **188/188**. Migration 0025 applied to production D1; shell `spoiled-rotten-shell-v87` (SW includes `/co-pos/lib/registry.js`); Worker redeployed; live `/api/health` 200, live app.js syntax OK, unauth `/api/mapping-registry` 401.

## Count Reconciliation + Price Sync (2026-12-31 — latest)

- **Count reconciliation (`count_reconcile.py`)** extends the staged-count compare with the full three-system picture. `load_copos_counts()` reads the simulator `counts` table (or `stage_counts_from_copos_db()` stages it for the existing `compare_counts` path) without touching the store on read; `INYYYYMM.TXT` files still use the existing `import_counts_file`. `build_count_reconciliation()` / `reconcile_counts()` add per-row Spoilage Tracker lot totals (shelf/back/total, FEFO-aware remaining), `spoilage_delta` + `spoilage_mismatch` (local inventory ↔ tracked ST lots parity flag), variance direction (`short`/`over`), suggested reasons, and **reason requirement** (`to_apply` only when every variance row has a reason from `VARIANCE_REASONS`: spoilage_waste, unrecorded_sales, receiving, theft_shrink, count_error, other).
- **Apply (`apply_count_reconciliation`)** validates reasons (rejects missing/unknown codes), calls `translator.apply_counts` with `extra_files=[spoilage_path]` so the BackupLedger snapshot includes both touched inventory DBs and `spoilage.db`, then aligns tracked Spoilage Tracker lots to the new inventory shelf/back split date-preserving (`daily_movement._reconcile_spoilage_stock`; shelf and back lots both brought to target, expiry dates kept, new placeholder lots dated 9999-12-31 only if needed), marks spoilage sync dirty, and logs activity/reasons. Returns `spoilage_reconciled` and `spoilage_error` if any. Inventory/ST never drift apart on a count apply.
- **Reverse direction:** `build_count_export()` builds a CoPOS `INYYYYMM.TXT` from the local inventory (canonical dedupe, selected DB scope, INT quantity totals) using the same COUNT_COLUMNS/format writer; CLI `export-counts`.
- **Price sync / drift audit (`price_sync.py`)**: `load_copos_price_items()` reads `items`/`copos_items` price+sale fields read-only; `score_price_sync()`/`build_price_sync()` match via exact/alt/PLU alias keys and compare inventory SRP/Cost with CoPOS `unit_srp`/`unit_cost`, tolerance, margin, missing-price flags, local-only/CoPOS-only counts, sale window state (`active`/`expired`/`upcoming`) and member sale. Rows include direction capabilities (`can_push_local`, `can_pull_copos`), deltas and suggested action. `price_push_text()` writes `IPTMP001.TXT` (8.1 pricing format) for mismatch rows; `apply_price_sync_to_inventory()` pulls CoPOS SRP/Cost into local modern product rows (legacy lowest/highest fallback) with a BackupLedger snapshot and audit log.
- **CLI:** `count-reconcile [files...] [--month YYYYMM] [--copos-db PATH] [--spoilage-db PATH] [--db-scope ...] [--reason CODE|--reason-map JSON] [--apply] [--json]`; `export-counts [--month] [--out DIR|FILE] [--db-scope ...]`; `price-sync [--copos-db PATH] [--today YYYY-MM-DD] [--tolerance] [--limit] [--out DIR] [--direction local_to_copos|copos_to_local] [--fields srp,cost --apply] [--json]`. Output is human-readable text or JSON; applies require explicit reasons for count variances.
- **Desktop Qt + Tk parity:** Qt and legacy Tk now have **Counts** and **Price Sync** tabs after Sell-By Risk. Counts tab: simulator/spoilage DB paths, month, Load CoPOS counts, Import INYYYYMM file, Reconcile staged, per-variance Reason selection (Qt combo per row; Tk reason combobox + set selected/all), Apply reconciled counts, Export INYYYYMM, summary/status + reconciliation table. Price Sync tab: CoPOS DB path, Refresh price audit, Pull CoPOS → inventory, Export IPTMP001, summary/status + drift table. Both use the shared Export/Import DB scope.
- **Tests:** copos-bridge **82/82** (9 skipped; new tests in `DailyCloseSellByTests`: count stage/export/reasons/apply/ST parity; price audit/export/pull; Tk GUI count+price tabs under Xvfb) + integration 1/1; copos-bridge Qt **46/46** (new `CountPriceTabTests`: count tab reasons/apply/spoilage/export; price tab audit/pull/export). Web mirror: `counts_reconcile.js` + `price_sync.js` pure + `src/count_reconcile.js`/`src/price_sync.js`; web tests **184/184**.

## Daily Close + Sell-By Risk (2026-12-31 — latest)

- **Daily Close (`daily_close.py`)** pulls the selected period's net sales directly from the local CoPOS simulator SQLite DB (`items` + `sales_headers`/`sales_lines`, read-only) instead of requiring a manual 3.21 report file, builds the same Option 3.21 Daily Sales (Movement) By Item rows (Qty Sold = net S−R non-voided; Qty Spoiled 0 because the simulator has no waste stream), stages it in the bridge store and feeds the existing `daily_movement.build_daily_movement_preview` / `apply_daily_movement` pipeline (shelf-first then backstock, negatives preserved, Default staging, tracked spoilage-lot reconciliation, idempotent per period, BackupLedger snapshot). A 3.21 file remains available via `--source file`/Import ← CoPOS.
- **Qty Spoiled reconciliation:** `daily_close.spoilage_reconciliation()` compares the report's Qty Spoiled (units) with Spoilage Tracker manual throw-aways (`thrown_away > 0` on normal stock lots whose `updated_at` date is in the period; `entry_mode='spoilage'` daily markers excluded), returning matched / `copos_higher` / `spoilage_tracker_higher` rows + summary. Preview and apply attach `spoilage_reconciliation`; CLI and both desktop tabs print/show it. Recommends logging/handling differences before closing.
- **Sell-By Risk (`sell_by.py`)** is a read-only three-system report: Barcode Inventory stock (aisle, on-hand, shelf/back) + CoPOS item sales (`sales_6mo`/last sold and recent staged daily movement for a true 30-day rate) + Spoilage Tracker active stock lots (remaining, earliest expiry). It chooses the primary aisle row (stocked, non-Default first), matches UPCs via exact + PLU alias candidates, and produces rows scored `critical` (expired stock), `high` (expiry within window and units unlikely to sell before expiry, or no sales), `medium` (expiring soon, no-sales overstock, slow overstock) and `low/reorder` (out of stock with sales); fields include at-risk units, days left, daily rate/basis, days of supply, stock value, suggested action; summary counts/at-risk value. Includes orphan spoilage lots with no inventory row.
- **CLI:** `copos_bridge_cli.py daily-close [--source copos-db|file] [--from --to --date] [--copos-db PATH] [--spoilage-db PATH] [--db-scope ...] [--apply] [--json]`; `copos_bridge_cli.py sell-by [--days 14 --limit 100 --copos-db --spoilage-db --today --json]`. `--copos-db` defaults to `COPOS_SIM_DB`/`COPOS_DB_PATH` or sibling `../copos-sim/copos-sim.db`; spoilage defaults via `SPOILAGE_STORE` or sibling `../spoilage-tracker/spoilage.db`.
- **Desktop Qt + legacy Tk:** two new tabs in both apps after Import: **Daily Close** (source/spoilage DB paths, From/Thru default yesterday, Preview/Apply, Add new UPCs to Default, summary/status, entries table, spoil reconciliation table) and **Sell-By Risk** (paths, expiry window, max rows, Refresh, risk table + summary). Both use scope checkboxes shared with Export/Import and the same `daily_close`/`sell_by` modules. Tk is a thin parity surface (verified by `test_daily_close_and_sell_by_tk_tabs` under Xvfb).
- **Tests:** copos-bridge **79/79** (9 skipped; new `DailyCloseSellByTests`: build/stage, preview/apply/reconcile/idempotency, risk report, pure expired/PLU/reorder, Tk GUI tabs) + integration 1/1; copos-bridge Qt **44/44** (new `DailyCloseSellByTabTests`: Daily Close preview/reconcile/apply + Sell-By Risk refresh). Web mirror: `copos_daily_close.js` + `sell_by_risk.js` + `public/co-pos/lib/sell_by.js` (same scoring); web tests **179/179**.

## Spoilage expiry days → CoPOS `Default # Expiration Days` (2026-12-31 — latest)

- **Export mapping:** `translator.load_spoilage_expiry_days(barcode_dir)` finds the Spoilage Tracker store via `$SPOILAGE_STORE`, a sibling `spoilage.db`, or `<sandbox>/spoilage-tracker/spoilage.db`, and reads per-UPC delivery lots (`expiration_date - recorded_at`, excluding `entry_mode='spoilage'` informational markers and deleted rows). `load_local_catalog` attaches `expiry_days` per canonical product key; `build_export_rows` uses it for `Default # Expiration Days` and falls back to the mapping's `default_expiry_days` (usually blank) when there is no lot. Same fallback in web `buildCoposExport` using `expiry_days` attached by `loadBridgeCatalog`.
- **Web catalog:** `copos_bridge.js::loadBridgeCatalog` runs a guarded D1 aggregate over `expirations` and attaches `expiry_days` to each product; if the table/column is absent it silently falls back to the blank mapping default. This is the first planned spoilage → CoPOS data feed: product shelf-life is carried into the 74-column item template instead of being lost.
- **Tests:** copos-bridge **74/74** (new `SpoilageExpiryExportTests` 2 tests); web **173/173** (new `copos-fidelity.test.mjs` buildCoposExport expiry test + `copos-lookup.test.mjs` catalog endpoint expiry test). Shell **`spoiled-rotten-shell-v83`**; no D1 migration, no production data written. The simulator **3.21 Daily Sales Movement export** (local + web) now emits the bridge's 43-column `parse_daily_movement_report` layout so the daily shelf-first / spoilage-aware deduction can be tested end to end.

## Unknown-product dialog + granular per-user permissions (2026-12-30 — latest)

- **Unknown-product scan dialog (web + local):** scanning any UPC absent from the reference databases now opens a dialog with **"This product isn't in the database, please add this item with the Barcode Inventory App. Make sure you're in the right aisle/database when adding new items."** and two buttons: **Open Barcode Inventory** and **Cancel**. Web goes to `/inventory/?add=<UPC>` (inventory deep-link opens Add product prefilled); local Qt/Tk use new `inventory_link.py` to launch sibling `barcode-inventory/scanner_app.py --add-upc <UPC>`. The open button is disabled with a note when the account lacks `canCreateProducts`; Cancel closes and returns to scan. Applies to every scan mode; 404 only.
- **Granular permissions system:** migration `0024_user_permissions.sql` (`users.permissions` JSON overrides) applied to production D1 after backing up users rows to scratch `users-pre-0024.json`. 27-permission catalog with Admin/Manager/Staff/Read-only presets; workflow Users dialog (web form + Qt/Tk UserEditor) has grouped per-user toggles, role-change resets, and a guard keeping at least one active user with `Manage users & permissions`. Server enforces `canCreateProducts`, `canRemoveStock`, `canResetStock`, metadata overrides, price batches/category changes; spoilage desktop guards throw-away with `canRemoveStock`, inventory check/audit with `canResetStock`, write checks via shared presets.
- **Tests/deploy:** spoilage Tk **74/74**, spoilage Qt **59/59**, web **167/167** (new `permissions.test.mjs` + dialog/deep-link UI parity tests; slim **119/119**), barcode Tk **180/180**, barcode Qt **198/198**, suiteqt **55/55**, copos-bridge **72/72** + Qt **42/42**, copos-sim **44/44** + Qt **39/39**. Worker **`redacted-id`**, shell **`spoiled-rotten-shell-v81`**, `/api/health` 200, live `/sw.js` v80, live `/spoilage/` includes `unknownProductModal`/`unknownOpenInventoryBtn`/**Open Barcode Inventory**. No production data rows written by these changes (migration only).
## Shared workflow user permissions sync (2026-12-30)

- Synced canonical `suiteqt/workflow_ui.py` from `pyside6-conversion` so the desktop workflow Users dialog shows the grouped per-user permission toggles/reset behavior. Bridge logic unchanged; tests **72/72** (9 skipped), Qt **42/42**.
## Alphabetical database scope/source order (2026-12-29)

- `translator.load_local_catalog` now orders `database_files`/`databases` alphabetically by display label (case-insensitive) instead of reading legacy `order.json`, so CoPOS Bridge database scope checkboxes, target pickers and local catalog listings are A–Z. The web bridge catalog query in `copos_bridge.js` uses `ORDER BY d.label COLLATE NOCASE` for the same A–Z dropdown list.
- Tests: **72/72** (9 skipped; new `test_catalog_databases_sorted_alphabetically_regardless_of_saved_order`).
## Alphabetical database dropdowns (2026-12-29)

- **Spoilage & shared catalogs:** desktop Tk (`spoilage_app.py::_refresh_source_choices`) and Qt (`spoilage_qt/app.py` source filter + move-to-aisle chooser) sort `catalog.labels` case-insensitively for dropdowns while `ReferenceCatalog` keeps its load order for lookup/CLI parity. Web `/spoilage/` `/api/spoilage/meta`/`/api/meta` labels now `ORDER BY source COLLATE NOCASE`; shared `/inventory/`/CoPOS DB lists sort `label COLLATE NOCASE` (inventory, data-quality, bridge catalog, app-source/sim, users/workflow/sync).
- **Tests/deploy:** spoilage Tk **72/72**, spoilage Qt **59/59** (workflow test now feeds reversed `order.json` and expects alphabetical `Dairy, Produce`), web **163/163** (slim **115/115**), copos-bridge **72/72**, copos-sim **44/44**. Worker **`redacted-id`**, shell unchanged **`spoiled-rotten-shell-v79`** (no public asset change), `/api/health` 200. No D1 migration.
## Default auto-add check covers every aisle + PLU aliases (2026-12-29)

- **No Default duplicates for existing aisle products:** `movement_defaults.catalog_existing_keys` now adds scale-style PLU cross-check aliases (`plu_crosscheck_plu_keys`) for existing zero-padded unmatched (`not_found` / empty-title) aisle products, and `build_new_items` checks candidate movement codes against both their canonical key and PLU aliases (symmetric in web `buildDefaultNewItems`). A movement UPC already present in any aisle database — including via PLU reference or when that database is outside the selected update scope — is never imported as a new Default product; only genuinely unmatched numeric codes are staged in `default` for manual sorting.
- **Tests/deploy:** copos-bridge **71/71** (9 skipped; new `test_daily_movement_default_new_skips_plu_match_in_out_of_scope_database`), web **163/163** (new `daily movement does not add a PLU match already in an out-of-scope aisle to Default`; slim **115/115**). Worker **`redacted-id`**, shell **`spoiled-rotten-shell-v79`**, `/api/health` 200. No D1 migration; no production rows written.

## Negative stock across every database — movement matching prefers the real aisle (2026-12-29)

- **Root cause fixed:** daily movement matching (`_pick_local`) could select a stale **Default** duplicate instead of the sorted aisle row when a UPC existed in both databases (Default sorts earlier and often had a title while the new aisle row was still `not_found`, or all scores tied). Those aisle databases never went negative because their movement rows were being applied to the Default copy. Matching now prefers a non-Default database after stock (`qty > 0`) and before title/qty ties, so movement updates the proper aisle product; positive stock in Default still wins if Default is the stocked row. Sales/spoilage then subtract shelf stock first and backstock after, and inventory can go negative (`quantity_on_hand` and `shelf_stock` negative with `back_stock = 0`, preserving `shelf + back = quantity_on_hand`) in every database.
- **Default staging still works:** unmatched numeric UPCs still auto-add to the `default` database for manual sorting; the full-catalog key check keeps existing UPCs (including out-of-scope databases) from being duplicated into Default.
- **Tests/deploy:** copos-bridge **70/70** (9 skipped; new `test_daily_movement_prefers_proper_database_over_default_duplicate`: same UPC in `default.db` and `grocery.db` → grocery `−4/−4/back 0`, Default unchanged `0`); spoilage web **161/161** (new `daily movement prefers proper aisle database over a Default duplicate and goes negative there`; slim **114/114**, CoPOS tests excluded). Web Worker **`redacted-id`**, shell **`spoiled-rotten-shell-v78`**, `/api/health` 200. No D1 migration; no production rows written by this fix.

## Daily movement takes sold units from shelf stock first (2026-12-29)

- **Shelf-first split with live spoilage placement:** daily movement already deducts Qty Sold and Qty Spoiled shelf-first then backstock (`_split_for_target`/`splitForTarget`; negative totals expose negative shelf stock). It now also reads the Spoilage Tracker's tracked stock-lot shelf/backstock totals per UPC (excluding informational `entry_mode='spoilage'` markers): when they add up to the inventory row's `quantity_on_hand` — e.g. after web-only **Back-stocker** moves, which update spoilage shelf/back counts without changing totals — preview and apply start from that current shelf/back split instead of a stale inventory split, then take sold/spoiled units out of shelf stock first and backstock afterwards. Inventory rows and Spoilage lots finish with the same shelf/back split. Falls back to the inventory row split when totals disagree or no tracked lots exist.
- **Tests/deploy:** copos-bridge **69/69** (9 skipped; new `test_daily_movement_shelf_first_then_backstock_with_spoilage_split`: inventory 0 shelf / 18 backstock + spoilage 6 shelf / 12 backstock, sold 9 → 0 shelf / 9 backstock in inventory and spoilage; fixture tracked lots aligned to inventory split); spoilage web **160/160** (slim **114/114**, CoPOS tests excluded; new API preview/apply test `daily movement uses current spoilage shelf split and subtracts sold shelf first then backstock`). Web Worker **`redacted-id`**, shell unchanged **`spoiled-rotten-shell-v77`**; `/api/health` 200. No D1 migration; no production rows written.

## PLU reference prefix cross-check (2026-12-28)

- **Rule:** zero-padded PLU-style UPCs with 5+ leading zeros now also translate scale-style codes carrying one trailing check/sequence digit after the CoPOS PLU: significant 4-, 6- or 8-digit forms drop the final digit (`000000800235 → 80023`, `000000506670 → 50667`, `000000003032 → 303`); existing last-3–6-digit suffix and full stripped candidates are retained. `normalize.plu_crosscheck_candidates`/`plu_crosscheck_plu_keys`, web `public/co-pos/lib/format.js` and `copos-sim/copos_sim_db.py` mirror the rule; the prefix candidate is tried first for even-length significant codes.
- **Integrated paths:** Populate from CoPOS lookup (`translator.lookup_copos_items` + web lookup; `match_method: "plu_suffix"`), bulk item imports (`build_import_plan` / JS `buildImportPlan`, incomplete/not-found local rows only), counts compare/apply (`compare_counts` / JS `compareCounts` with `match_method`), daily movement preview/apply (`daily_movement._local_index/_pick_local` + JS `buildIndex/pickProduct/pure preview`, so matched PLU sales do not create Default rows), Amend CoPOS DB, and CoPOS simulator `find_item`. Populate dialogs show **Matched via PLU cross-check (CoPOS PLU N)**.
- **Verified:** real local/CoPOS examples `000000800235 → 80023 GEORGES MILL MILLSTONE WASH RIND` and `000000506670 → 50667 APRICOT RESERVES`; tests copos-bridge **68/68** (+ integration 1 = 69), bridge Qt **42/42**, web **151/151**, copos-sim **43/43**. Live Worker **`redacted-id`**, shell **`spoiled-rotten-shell-v69`** (slim **`groceryslim-shell-v18`**); live read-only lookup matched both examples via `plu_suffix`, authenticated daily preview matched both signed rows with `default_new=0`, no production rows written.

## Automatic Default database capture for new movement UPCs (2026-12-28 — latest)

- **Policy:** importing a CoPOS movement report (Option 3.21 daily sales/spoilage OR legacy 18-column movement) automatically adds every numeric UPC/PLU that does not exist in **any** local inventory database into the catch-all `default` database for manual sorting into its proper aisle/category. Existing products are untouched; non-numeric codes are skipped; counts are deduped by canonical code. The helper lives in new `movement_defaults.py` and maps `description→title`, `brand`, `vendor/vendor_code→vendor`, `pack_size→size`, `current_unit_srp→srp`, `current_unit_cost→cost`, `lookup_status='not_found'`, zero quantity/shelf/back, blank category/GPC, `manually_populated=0`, and does not queue lookups. It creates `<barcode dir>/default.db` with the current barcode schema when missing and maps fields onto older `manufacturer/lowest_price` schemas when present.
- **Daily movement:** `build_daily_movement_preview(..., add_new_default=True, catalog_all=...)` returns `totals.default_new`, top-level `default_new_items` and `entries[].default_new`; desktop Qt/Tk status and log line show “N new UPC(s) will be added to Default database”; CLI prints `New items → Default database: N UPC(s) will be added automatically for manual sorting`; web preview summary card `New items → Default` + meta line and per-row `add to Default` pill. Apply inserts the pending Default rows, includes `default.db` in the `import-daily-movement` BackupLedger snapshot (`existed:false` when it creates the file; restore removes it), records the report period's Qty Sold/Qty Spoiled on newly added Default rows so same-period re-imports remain delta-idempotent, and returns `default_new`, `default_added`, `default_skipped`, `default_db`, `default_items`. Default ON everywhere with opt-outs: desktop Qt/Tk **Add new UPCs to Default** checkbox, web `#dailyAddDefault` / `add_new_default:false`, CLI `--no-default-new`.
- **Web apply:** `src/copos_daily_movement.js` checks the full cloud catalog (not just selected scope) before creating Default rows, ensures the `inventory_databases` `default` row exists in D1 if absent, inserts `inventory_products` with `db_slug='default'`, records `copos_daily_movement_applied` `db_slug='default'` rows for the new UPCs, and returns `default_new`/`default_added`/`default_items`; unmatched rows still get spoilage markers and remain reported in `not_found` (not in the selected scope).
- **Legacy 18-column movement (desktop generic Import tab):** preview plan carries `movement_default_count` / `movement_default_items` and status/log shows `N movement new → Default`; apply adds pending rows to `default.db` under the existing `import-items` backup (including `default.db` when pending) and returns `default_added`/`default_items`. **Movement UPCs → Default** checkbox defaults on in Qt and Tk.
- **Tests/deploy:** copos-bridge **66/66** + integration **1/1** = 67, bridge Qt **42/42**, web **147/147**; new assertions cover daily preview count + apply/default row mapping + opt-out + CLI, legacy Tk generic preview/apply/opt-out, Qt generic and daily checkboxes. Live deploy **2026-12-28**: Worker **`redacted-id`**, shell **`spoiled-rotten-shell-v68`** (slim **`groceryslim-shell-v17`**); no D1 migration; `/api/health` 200, unauth daily preview 401, `/sw.js` v68, `/co-pos/bridge/` has `dailyAddDefault`, `/co-pos/bridge/app.js` has `defaultTxt`/`default_new`, `/co-pos/lib/daily.js` has `buildDefaultNewItems`; authenticated fixture preview against `default` scope returned `totals.default_new=4` and `default_new` flags (no production data written).

## Top-10 movement preview + negative stock exposure (2026-12-27 — latest)

- **Preview before import:** desktop Qt/Tk Import tab shows a **Movement preview — top 10 products** card above the import plan, populated from staged files before matching. Daily movement ranks by `Qty Sold` (columns: rank, code/UPC, description, units, on-sale, spoiled, sales $, match, local DB, stock after; unmatched report rows included); legacy 18-column movement ranks by 6-month units sold. Web `/co-pos/bridge/` adds `#dailyTopWrap` rendered from preview/apply `top_products` (`dailyMovementTopProducts` in `public/co-pos/lib/daily.js`); CLI `import-daily-movement` preview and `import-file` print the top-10 list.
- **Negative stock allowed:** daily movement preview/apply no longer clamps `target = current − deltaSold − deltaSpoiled` at zero. Negative targets are stored (shelf = target, back = 0; `shelf + back = quantity_on_hand` still holds), preview totals report `negative_rows`/`negative_units`, apply returns `negative`/`negative_items`, and Qt/Tk status + confirmation dialogs and web notices call out exposed negative rows. Spoilage lots still clamp at zero and informational spoilage markers remain. Barcode Inventory desktop SQLite, cloud sync, web API/UI accept and display negative stock (`Negative (N)` quick filter, red negative quantity cells, negative values allowed in edit/bulk dialogs) so over-sold movement numbers are visible for correction. Tests: copos-bridge **65/65** + integration **1/1**; bridge Qt **41/41**; web **139/139**; inventory Tk **179/179**, Qt **194/194**; staging **380/380**; shell **v64** (Worker `redacted-id`).

## Daily movement import (2026-12-27)

- **Option 3.21 parser** (`copos_formats.py`): `detect_kind` returns `daily_movement` before the legacy 18-column movement detection when the 44-column Daily Sales (Movement) By Item header has `Qty Sold` + `Qty Spoiled` (or the title mentions Daily Sales Movement By Item). `parse_daily_movement_report` reads the report preamble (`Created On`, `From Date`, `Thru Date`, filters, basis, `Include Spoilage Figures`, `Incl S/O Sales`, summary `#Sold/$Sold/$Cost/$Profit/Avg Margin`), all 44 row columns (leading-apostrophe item codes stripped; numeric columns coerced; date columns normalized) and the `Report Totals` row. From/Thru dates are required and become the report period.
- **Staging store** (`store.py`): new tables `daily_movement_reports` (per-period metadata/totals/source), `daily_movement` (all 44 fields + raw_json per item), `daily_movement_applied` (per period + target inventory DB path + UPC applied Qty Sold / Qty Spoiled). Re-importing a period replaces its staged rows & metadata; `BridgeStore.daily_movement_report(s)`, `daily_movement_rows`, `applied_daily_movement`, `record_daily_movement_applied`.
- **Apply semantics** (`daily_movement.py`, shared by CLI/Tk/Qt): preview matches the report against the local catalog using canonical code rules and selected DB scope; stock target = `current − (Qty Sold − prior Qty Sold) − (Qty Spoiled − prior Qty Spoiled)` (rounded whole units; **no clamp at 0** — negative targets are exposed and written with shelf = target, back = 0; positive targets split shelf-first `new_back = min(old_back, target)` so shelf+back=quantity_on_hand always holds). Applying first writes a **BackupLedger `import-daily-movement` snapshot** of every touched aisle DB and `spoilage.db`. Inventory writes set shelf/back/quantity/updated_at/updated_by on `products` (or `qty_on_hand` on a CoPOS-sim `items` table). Spoilage writes reconcile pre-existing tracked stock lots FIFO to the new shelf/back targets (decrease consumes earliest expiration lots, increase extends latest or creates a donor lot, deleted lots get `sync_deleted` tombstones) and upsert one informational **`entry_mode='spoilage'`** throw-away entry per report UPC/period (`quantity == thrown_away`, date = report `Thru Date`, deterministic `client_key=copos-dm-<start>-<end>-<upc>`, note "CoPOS daily movement spoilage · span · Qty Spoiled (thrown away): n · description") for all numeric report codes, including unmatched deli/service items; stale markers are removed on correction. Spoilage `meta` dirty/revision is bumped. Re-importing the same period is delta-idempotent; identical re-apply makes no backup and no writes; higher cumulative report quantities apply only the delta; downward corrections add back.
- **Spoilage app marker handling** (`spoilage-tracker/spoilage_db.py` + `web/src/spoilage.js`, `web/src/stock_parity.js`): `ENTRY_MODES`/`normalizeEntryMode` now include `spoilage`; entry snapshots/row signatures/cloud sync/undo preserve it; stock totals, `apply_inventory_override`, inventory-check/audit/undo deletions, and web `reconcileSpoilageStockFromInventory` ignore `entry_mode='spoilage'` rows so they never get allocated stock or deleted by recount/audit. They display in the spoilage list as zero-remaining thrown-away entries and are counted under thrown-away quantities where applicable.
- **CLI** (`copos_bridge_cli.py`): `import-daily-movement FILE... [--apply] [--spoilage-db PATH] [--date YYYY-MM-DD] [--db-scope DB]` and `daily-movement [--date] [--upc] [--json]`; `status` reports staged daily movement rows/reports. Desktop Qt + legacy Tk Import tabs add **Preview daily movement** / **Apply daily movement** with confirmation and summary; `SPOILAGE_STORE` or sibling `../spoilage-tracker/spoilage.db` default.
- **Web `/co-pos/bridge/`**: Import parser detects `daily_movement` (`public/co-pos/lib/daily.js` + `format.js` detectTextKind); `#dailyMovementOptions` panel previews via `POST /api/copos/bridge/import/daily-movement/preview` (server-side matching + prior applied deltas) and applies in 100-row chunks via `POST /api/copos/bridge/import/daily-movement` (`final` chunk supplies `marker_set` for stale-marker cleanup). `GET /api/copos/bridge/daily-movement` returns stored reports/metadata/totals/rows (date/from/to/upc/limit filters) for suite reporting; server implementation `src/copos_daily_movement.js`; migration **`0021_copos_daily_movement.sql`** in main `spoilage-tracker-db` (`copos_daily_movement_reports`, `copos_daily_movements`, `copos_daily_movement_applied`). Apply uses the same delta semantics, writes cloud inventory + D1 `expirations` (`entry_mode='spoilage'` markers), calls `reconcileSpoilageStockFromInventory` for previously tracked UPCs, stores all report rows/metadata, and logs `copos-bridge-daily-movement`.
- **Fixtures/tests**: new synthetic `fixtures/pack-daily-movement/` (5 rows: 3 matched incl. spoilage/while-on-sale, fractional unmatched PLU + unmatched deli, metadata/totals, no real store data). Tests: copos-bridge **63/63** (58 prior + 4 core/CLI + Tk GUI = 63) + integration **1/1** = 64; Qt **41/41**; spoilage Tk **60/60**, Qt **53/53**, suiteqt **54/54**, web **136/136** (130 prior + 6 daily movement tests); staging **379/379**; slim suite counts and `.deb` refreshed after sync. **Live deploy (2026-12-27):** Worker `redacted-id` (spoilage-tracker/web) serves `/co-pos/bridge/` daily movement UI + APIs; main D1 migration `0021_copos_daily_movement.sql` applied; shell v63. No production movement import was applied to store data (feature deploy only). Upstream commit `d365df9`; stack `66adf4f`; slim `0f7bf9b`.

## PySide6 desktop UI port-back (2026-12-24)

- **One consistent dropdown arrow (2026-12-25):** shared `suiteqt/theme.py` gives every `QComboBox` and menu button a matching bundled arrow image (`::down-arrow` / `::menu-indicator`, native indicator hidden, `suiteqt/assets/arrow-{down,up}-{light,dark}.png (the up variants drive QSpinBox/QDoubleSpinBox counters too)`); `menu_button()` strips literal `▾`/`▼` so exactly one arrow shows; columns buttons use `hasMenu` padding. Applied to all shared theme copies; tests suiteqt 54/54, bridge Qt 40/40.
- **PLU suffix cross-check for zero-padded UPCs (2026-12-24):** `normalize.py` adds `is_zero_padded_plu`, `plu_crosscheck_candidates`, `plu_crosscheck_plu_keys` (5+ leading zeros → last 3–6 digit PLU codes + `.PLU` forms). `translator.lookup_copos_items` and `copos_amend` use them as fallback candidates (`match_method: "plu_suffix"`); `build_import_plan` cross-matches incomplete/not-found padded local rows only and skips ambiguous collisions; web `/api/copos/bridge/lookup`, bulk plan and amend mirror the same rules. Verified real examples `000000050128 → 50128 POTATO SALAD`, `000000050111 → 50111 TURKEY & BRIE SANDWICH`; tests now bridge **58/58 + integration 1 = 59**, web **122/122**, `copos-sim` **43/43**.
- **Modern-minimal Graphite + Teal UI refresh (2026-12-24):** shared
  `suiteqt` palette/QSS now uses neutral graphite surfaces, a restrained teal
  accent, flat 1px cards/8px radii, 6px controls, regular-weight button text,
  compact combobox styling and a native-titlebar color-scheme hint; dialog
  `button_row` wraps via `FlowLayout`. Legacy Tk bridge palette moved to the
  same Graphite + Teal light tokens. Qt tests **40/40** and Tk+integration
  **56/56** remain green.
- **Compact non-bold buttons (2026-12-24):** shared `suiteqt/theme.py` button
  typography now uses `0.84×` base font, weight 400 (primary 500), 4×9px
  padding; labels no longer clip in dialogs/toolbars. Tests unchanged (Qt 40,
  suiteqt 54, Tk+integration 56).
- **`bridge_app.py` launches the PySide6 (Qt 6 Widgets) UI by default** via
  `copos_bridge_qt.app.main()`; the Tk module stays importable
  (`test_copos_bridge.py` imports its classes/messagebox patches unchanged) and
  is the one-release escape hatch (`--legacy-tk`, `GROCERY_UI=tk` / `tkinter`;
  PySide6 import failure warns and falls back to Tk).
- **New layout:** `copos_bridge_qt/` (`app.py`, `export_tab.py`, `import_tab.py`,
  `amend_tab.py`, `qt_dialogs.py`, `qt_logic.py`, `qt_models.py`,
  `qt_widgets.py`, `tests/`), shared `suiteqt/` (byte-identical across the four
  desktop repos) + `suiteqt/tests/` (framework 36, workflow UI 14, cross-app
  integration 4; CoPOS scenarios skip when sibling repos are absent). Data
  modules (`translator.py`, `normalize.py`, `copos_formats.py`, `store.py`,
  `backups.py`, `copos_xlsx.py`, optional `copos_amend.py`) are untouched;
  `qt_logic.py` still resolves them through `suiteqt.upstream`.
- **GUI feature wave:** Help → Settings… (or `Ctrl+,`) opens the shared
  `SettingsDialog` (theme light/dark/system, table font size, default aisle,
  confirm-before-delete via `ask_yes_no`); theme applies live and the shared
  `suiteqt` dark palette/QSS ships in this repo's byte-identical copy; the
  activity log collapses via **Hide log / Show log** (persisted
  `ui/copos_bridge/log_collapsed`); the Amend warning banner uses the shared
  theme-aware `warning_*` colors and `warnText`/`amendWarn` QSS instead of
  hardcoded light colors. Tests: `copos_bridge_qt` **40**, `suiteqt` **54**.
- **Workflow polish:** QSettings window state + last tab, drag-drop CoPOS
  files to Import, Mapping unsaved guard, Ctrl+Tab/Ctrl+Shift+Tab/F5 tab
  shortcuts, Help→Keyboard shortcuts/Health & diagnostics. Tests:
  `copos_bridge_qt` 39, `suiteqt` 45.
- **Table UX + parity fixes:** Status pill delegates, copy selection/context
  menu, toasts, uniform Interactive headings, click-to-sort on every bridge
  table (asc/desc indicator, numeric-aware, selection retained), Import
  Reload using the Import tab path (syncing Export tab), and atomic Amend
  applied status text (no "Preview reset" flash). Tests: `copos_bridge_qt`
  37, `suiteqt` 40.
- **Parity:** complete three-tab desktop bridge parity (Export → CoPOS,
  Import ← CoPOS incl. XLSX, Amend CoPOS DB with backups restore/delete/prune)
  with upstream defaults preserved: `barcode_dir` sibling
  `barcode-inventory/databases` / sim-DB fallback, `copos-mapping.json`,
  `copos-bridge.db`, sibling `copos-sim/copos-sim.db` for Amend. CLI keeps
  `--barcode-dir`, `--mapping`/`--mapping-path`, `--store`/`--store-path` and
  adds `--copos-db` plus optional `--data-dir` (redirects defaults under a
  chosen writable dir for tests/demos; `main()` no longer auto-prepares demo
  copies).
- **Tests (2026-12-24, all green):** `test_copos_bridge.py` **58/58** + integration **1** = **59** (clean under `-W error::ResourceWarning`).
  `test_integration_copos_sim.py` **1/1** under Xvfb;
  `copos_bridge_qt/tests` **40/40**; `suiteqt/tests` **54/54** (offscreen, temp
  synthetic data, no network):
  `QT_QPA_PLATFORM=offscreen python3 -m unittest discover -s copos_bridge_qt/tests -q`
  and `… -s suiteqt/tests -q` (run with the PySide6 venv interpreter).
- **Remaining / next:** field sign-off then retire Tk escape hatch/modules;
  Linux `.deb` PySide6 runtime + data-root split; Windows PyInstaller onedir +
  per-user Inno Setup on Windows CI. Web behavior unchanged.

## Current snapshot (2026-12-22 — authoritative)

- **Amend CoPOS DB (2026-12-22):** New desktop tab **Amend CoPOS DB** (`copos_amend.py` + `bridge_app.py`) and web tab **Amend CoPOS DB** (`spoilage-tracker/web/public/co-pos/lib/amend.js`, `src/copos_amend.js`, new `public/co-pos/bridge/` panel) permanently update a CoPOS database's `items` from CoPOS export files so it can be the running source of truth for new pricing/product movement. Supported kinds: CoPOS 4.1 `.xlsx` / `ITEMS###.TXT` item snapshots (all fields; blank cells never wipe existing values), `IPTMP###.TXT` pricing (unit_cost/unit_srp/qty_case/case_cost/case_retail), 18-col movement report (`sales_6mo`, `date_last_sold`, `date_added`), and `SA######.TXT` sale files (`sale_price`, `sale_cost`, `sale_starts`, `sale_ends`). Field groups: product / pricing / movement / stock (stock off by default); allow-new-items off by default; matching via GTIN/PLU/alt-code variants. Preview shows update / unchanged / new / not-found counts and old → new field changes. Nothing writes until ack checkbox + explicit confirmation. **Automatic backups:** desktop `apply_copos_amend` creates a `BackupLedger` `amend-copos` snapshot before writes and reuses existing **Backups…** Restore (kind `amend-copos`); web creates a cloud backup in `copos-tracker-db` (`copos_amend_backups` + `copos_amend_backup_rows`, migration `0018_copos_amend_backups.sql`, applied to `COPOS_DB` only), lists backups in the tab, and admins can Restore (overwrites affected rows/deletes created rows, creates a `pre-restore` safety backup first). Web apply is chunked (500 rows) with preview/backup/apply/finalize/restore endpoints; optimistic `rev` expected checks reject concurrent changes with 409 and keep backup. Verify logic lives in `tests/copos-amend.test.mjs` (4 tests) + desktop `TestCoposAmend`/`TestAmendGui`; production Worker **`redacted-id`**, shell **`spoiled-rotten-shell-v49`**.
- **Read-only per-UPC lookup (2026-12-21):** `translator.lookup_copos_items(copos_db_path, raw_upcs)` reads local `../copos-sim/copos-sim.db` read-only, matches CoPOS item code or `alt_code` via UPC candidates, returns normalized item fields + category description/match count; used as desktop inventory Populate from CoPOS offline fallback; `test_copos_bridge` now 50 tests (adds `TestCoposLookupReadOnly`, verifies file bytes unchanged). Web equivalent read-only `/api/copos/bridge/lookup` queries `copos-tracker-db`.
- Working tree clean on `main`; docs current; desktop + web parity verified. Production Worker **`redacted-id`**, shell cache **`spoiled-rotten-shell-v49`**.
- Tests: `test_copos_bridge.py` **55/55** (Xvfb; +5 amend tests incl. GUI), integration **1** pass (56 total; suite clean under `-W error::ResourceWarning`); sibling web suite **112/112**; desktop inventory **171/171**, spoilage **57/57**, copos-sim **42/42**.
- **Audit test hygiene (2026-12-23):** closed the SQLite connection used by the backup-ledger test so the combined suite passes under `-W error::ResourceWarning`.
- **New-item safety:** web `optNoNew` defaults checked; Apply with `apply_new:true` prompts "Are you sure you want to write X new items?" (new CoPOS codes × targets; Cancel is a no-op). Desktop `apply_new_var` defaults False; `_apply_clicked` askyesno confirmation when enabled, Cancel logs and returns no-op.
- **Targets / multi-write:** web Import target dropdown follows checked **2. Databases to match/update (import scope)** (checked DBs individually + **Write selected databases (N)** when >1 + New database label…; **Deselect all databases** clears scope). Single target is target-only; multi-write plans matched entries for every selected DB containing the UPC and new entries targeting every selected DB (created in each unless Create new items is off; no new DB creation in multi mode). Server handles `write_mode:"selected"` + `db_slugs`; single mode stays target-only.
- **Desktop source:** `default_barcode_dir()` prefers `barcode-inventory/databases` when aisle DBs exist (copos-sim.db only fallback); Import tab has Database / source bar (entry, Folder…, DB file…, Barcode DBs, Reload); Xvfb smoke verified 18 scope vars/targets.
- **Earlier layers retained:** clean adapter contract + synthetic fixtures, pre-write backup ledger/Restore CLI+GUI (20 per target), field/heading-only imports (Vendor/Cost/Price/etc), XLSX/counts/ZIP, CoPOS simulator database backend, web `/co-pos/bridge/` in `spoilage-tracker/web`.
- Older dated notes below are chronological history; any old deploy IDs/counts/behavior they mention are superseded by this snapshot.

## Development history (newest-first; historical notes)

- **New-item safety (2026-12-20):** web `optNoNew` defaults checked; Apply import with `apply_new:true` confirms "Are you sure you want to write X new items?" (X = new CoPOS codes × targets, Cancel no-op). Desktop `apply_new_var` defaults False; `_apply_clicked` confirms with askyesno when enabled and logs cancellation. Tests bridge 50/50 (+ GUI default-off + confirm-cancel test); web 89/89; Worker `redacted-id`, shell v41.
- **Import target/scope fixes (2026-12-20; current behavior in snapshot above):** desktop default source now prefers `barcode-inventory/databases` and Import tab has Database / source bar; web target dropdown follows checked scope with **Write selected databases** multi-write + **Deselect all databases** (formerly all-DB single-target mode was superseded). Tests bridge 50/50, web 89/89.

- Working tree on `main`, docs current with a concise **Features** list in
  `README.md` and architecture/decisions here.
- **Clean adapter contract + reversible backups (2026-12-20):** added
  `docs/ADAPTER_CONTRACT.md` (templates/file layouts, canonical keys, local
  current+legacy ↔ CoPOS field maps, import merge rules, backup/ledger/restore
  contract, fixture-pack descriptions), header-only `docs/templates/*.TXT` +
  `TLOG-FIELD-LAYOUT.txt`, deterministic synthetic `fixtures/pack-basic/`
  (all supported layouts) and `fixtures/pack-edge/` (PLU, pack suffix,
  invalid check digit, blank QOH/cost, leading apostrophe, dirty taxable
  flags) with `manifest.json` size/sha256/expected kinds, and `backups.py`
  (`BackupLedger`: SQLite online-backup snapshots before writes +
  `manifest.json` + `backups/copos-bridge-ledger.jsonl`, sha256 verification,
  existence flags for import-created files, restore with pre-restore safety
  snapshot + removal of created files, retention newest 20 per target +
  manual delete/prune). `translator.apply_import_plan` / `apply_counts`
  create and finalize ledger entries; CLI `backups list|restore|delete|prune`
  and GUI header **Backups…** dialog (`BackupsDialog`) list/restore/delete/
  prune. Docs in `copos-sim`/`spoilage-tracker` link the contract. Tests:
  **copos-bridge 48/48** (42 prior + 6 backup/fixture/GUI tests), integration
  1, **copos-sim 42/42**, web **69/69** (data quality also landed in sibling).
  Note: local SQLite bridge/copos-sim file targets are covered by the
  pre-write backup contract; web `/co-pos/` imports write D1 and remain
  audit-logged (not SQLite snapshots).
- Current barcode-inventory schema supported end to end: reads `vendor`, `srp`,
  `cost`, `shelf_stock`, `back_stock` with legacy fallback; export uses local
  `cost` for `unit_cost` when present (else margin); import maps logical
  `price` to `srp` on current DBs and to `lowest_price`/`highest_price` on
  legacy DBs. **Audit fix (2026-12-19):** applying inventory counts or
  quantity overwrites on current-schema DBs preserves back stock and recomputes
  shelf stock to equal `quantity_on_hand`; new rows get `shelf_stock=qty`,
  `back_stock=0` (verified with scratch round-trip `SPLIT_OK`). **Audit parity
  fixes (2026-12-19):** count comparison now applies the same best-stocked
  duplicate row as the web bridge (previously first listed), and filling an
  existing target row with an empty `srp` on the current barcode schema now
  maps the planned `lowest_price` correctly (legacy `lowest_price`/`highest_price`
  DBs unchanged); added regression tests (`test_copos_bridge.py` 39 tests).

- **Second audit fixes (2026-12-19):** matched rows now resolve staged category-file descriptions (filling empty local categories and surfacing conflicts) and show the category display in preview; TLOG parsing groups headers/lines by type/date/doc number (interleaved records no longer mis-group) and stages orphan lines with synthetic headers; return `time` uses `return_time`, numeric field parsing is tolerant of non-numeric values, mixed WAL/SHM files are copied in backup fallback, `apply_import_plan` commits all touched DBs once at the end, GUI invalidates/re-previews stale plans when files/fields/target change, and category display/duplicate rank numeric comparison/URI escaping are fixed. New tests cover interleaving, orphans and staged-category fills.
- **Parity + database scope + XLSX/counts/ZIP (2026-12-20):** desktop and web
  bridge now have Export/Import **database scope** selectors (desktop shared
  checkboxes; CLI `--db-scope`; web shared picker; API `db_slugs`), so
  single-database imports only match/update that database (existing target
  outside scope is refused; new target label stays explicit). Desktop gained
  CoPOS `.xlsx/.xlsm` item import (`copos_xlsx.py`, tested with a synthetic
  workbook), Compare counts / Apply counts buttons (same best-stocked duplicate
  and backups as CLI/web), Save ZIP… export packaging, Reset auto codes, and an
  editable target combobox; web gained stored-ITMCAT category reference for
  item preview/apply, sale/movement/TLOG summary parsers (`format.js`/`plan.js`,
  TLOG net of returns), shared import database picker and selected-scope target
  choices. Added regression tests proving sequential price → vendor/cost
  imports preserve all three fields (desktop CoPOS sim DB, desktop scope apply,
  plus local D1 API check) and database-scope plan/count filtering in web Node
  tests. Working tree committed/pushed after this pass; see root HANDOFF for
  the dedicated Cloudflare D1 split.
- **CoPOS simulator database backend (2026-12-20; superseded preference — current default prefers `barcode-inventory/databases` when aisle DBs exist, sim DB fallback):** `default_barcode_dir()` then preferred the built sibling `../copos-sim/copos-sim.db`; `load_local_catalog()` auto-detects a `.db` file as a CoPOS `items` database (also supports a single barcode-inventory `products` DB), while folders keep the existing multi-DB products path. Top GUI field is now **Database (CoPOS sim .db or barcode-inventory folder)** with **DB file… / Folder… / Sim DB / Reload**; changing it switches databases for that preview/import without persisting, and restarting or **Sim DB** returns to the built simulator DB. Imports onto a CoPOS DB apply selected fields directly to `items` (description, brand_code, vendor_code, category_code, pack_size, unit_srp, unit_cost, qty_on_hand), insert new items with sequential `item_int`, fill empty target rows only, and back up next to the DB under `<dirname>/backups/copos-bridge-<ts>/`; counts apply update `qty_on_hand`. Export previews from the sim DB. New tests cover CoPOS DB catalog/export, isolated vendor/cost/price amend with backup, new insert/fill-empty, and count apply. Tests at that stage: `test_copos_bridge.py` 39 + integration 1 (now 42 + 1).
- **Vendor/cost field imports (2026-12-20):** added `vendor` (CoPOS `Vendor Code` / `Vendor` / `Vendor Name`) and `cost` (`Unit Cost` / `Cost`) to `FIELD_SPECS` alongside the existing fields. Matched rows fill empty vendor/cost and report differing values as conflicts; `--overwrite`/GUI overwrite amends them, while `--no-new`/Create new items off keeps changes to existing entries. New rows filled by restricted selections include only selected keys; legacy DBs without vendor/cost columns are gated by schema capability (vendor maps to manufacturer where applicable). GUI Import tab now uses an 8-checkbox 4x2 grid with Vendors only / Costs only / Prices only / All fields presets and adds our/CoPOS vendor and cost columns to the preview. Web bridge has the same checkboxes/presets and API field handling. Tests at that stage: `test_copos_bridge.py` 35 + integration 1; web `npm test` 57/57 (now 42 + 1 and 60/60). Live-tested vendor-only and cost-only updates on disposable D1 and amended existing vendor/cost without touching price.
- **Web version (2026-12-19):** bridge also runs in the
  `spoilage-tracker/web` Worker/D1 site at
  `https://spoiled-rotten.date/co-pos/bridge/` (portal `/co-pos/`). Exports the
  cloud Barcode Inventory catalog (database picker, editable mapping persisted
  per browser, ITMCAT/ITEMS/IPTMP/manifest + ZIP); imports CoPOS 4.1 `.xlsx` /
  ITEMS / IPTMP price rows / counts with field checkboxes (`Prices only`, all
  fields), overwrite/qty/no-new switches, local preview plan, batched safe
  apply and counts preserve shelf/back split. Browser-verified on disposable D1
  (export generation/ZIP download; item import plan; prices-only overwrite
  6.49; new target DB creation as admin; counts 8→9 with shelf/back 7/2;
  unknown count not found). Web limits: no TLOG/sale-file/movement import,
  category writes to inventory, live CoPOS sync; new DB creation requires
  admin. Web tests `npm test` 60/60 include shared codec coverage
  (`tests/copos.test.mjs`; web now also parses sale/movement/TLOG summaries and
  stages ITMCAT categories as an import reference, while the shared database
  scope picker restricts item/count matching). Desktop suite is 48 tests
  (4 GUI skips headless, all run under `xvfb-run`) + integration 1. See
  `spoilage-tracker/web/README.md` → "CoPOS area".
- Latest local real-catalog dry run: 1,200 products → 1,197 CoPOS items / 38
  categories / 162 priced rows (read-only; output to `/tmp`). Production
  barcode-inventory schema migration `0008_product_fields.sql` is applied.

## CoPOS research provenance (public sources)

Formats were implemented from CoPOS's publicly published documentation and
templates (no CoPOS source/binaries are included here):

- Item Template (74 columns, preamble/header layout): `CoPOS-Item-Template-3.xlsx`
  from https://copos.com/downloads/templates/
- Item Category template / ITMCAT.TXT rules:
  https://copos.com/resources/knowledge-base/importing-item-categories/
- Item database / PLU / units / margin notes:
  https://copos.com/resources/knowledge-base/how-to-manage-your-item-database-4-1/
- Pricing file IPTMP###.TXT, Sale file SA######.TXT, Movement template,
  In-Store Location file, Catalog template, CoSAT Inventory Worksheet — from
  the same Templates page.
- Transaction Log (TLOG) specification, May 2021:
  https://www.copos.com/wp-content/uploads/2021/06/Sample-Transaction-Data-from-CoPOS.pdf
  (S H 104 fields / S L 36 / R H 40 / R L 22; `txMMDDYY.txt`).
- Manual (6.1.3 export count `INYYYYMM.TXT` naming, 6.8 export items, 10.6
  file import/export, generic exports):
  https://www.copos.com/wp-content/uploads/2014/06/CoPOS-Manual-Draft.pdf
- CoPOS package `COA.LZH` (public download, 4.3, Dec 2026) was fetched to
  `/tmp/copos-research` **for format research only**. It is a proprietary
  DataTree/MUMPS runtime (`COOPGLB.DAT`, `COOPRTN.DAT`, `COOPOBI.DAT`,
  `COOPHDQ.DAT`). It is not redistributed and is not needed to run anything
  here. A full faithful clone of that runtime is not practical/appropriate;
  the companion `copos-sim` repo is a clean-room test double of the documented
  file behaviour.

## Module map

| Module | Responsibility |
| --- | --- |
| `copos_formats.py` | Constants: 74 item columns, 5 category cols, 7 pricing cols, 9 sale-file cols, 18 movement cols, location cols, count aliases, catalog cols; TLOG field names (104/36/40/22) and layouts; tolerant TSV reader (preamble/header/positional), TSV writer, TLOG parser/writer; `detect_kind()` filename+content sniffing |
| `normalize.py` | `canonical_code`, `split_pack_suffix`, `gtin_check_digit/valid/make_gtin`, `display_upc`, `parse_number`, `parse_yn/yn`, `parse_date_iso/format_date_us`, `clean_text`, `brand_code`, `receipt_description`, `category_code_for`, `category_description`, `guess_random_weight`, `clean_size`, `split_keywords` |
| `store.py` | `BridgeStore` SQLite staging: schema (`copos_items`, `copos_categories`, `sales`, `sale_lines`, `sale_sheet`, `movement`, `counts`, `links`, `audit_log`, `meta`), idempotent upserts (blank import cells never clobber existing values; duplicate item_code updates in place), TLOG document replace, sales summary |
| `copos_xlsx.py` | Stdlib CoPOS 4.1 `.xlsx/.xlsm` item export reader used by desktop bridge `parse_copos_items_xlsx_file` (header aliases, serial dates, apostrophe cleanup, dirty Y-tax tolerances, streaming `iterparse`) |
| `translator.py` | `load_local_catalog`, `MappingConfig`, `dedupe_catalog`, `build_export_rows`, `export_files`, `parse_copos_items_file`, `build_import_plan`, `apply_import_plan`, per-kind importers, `compare_counts`, `apply_counts`, `IMPORT_HANDLERS`, `import_any_file`, default path helpers |
| `bridge_app.py` | Tkinter GUI (two tabs + activity log), thin over translator |
| `copos_bridge_cli.py` | Argparse CLI (incl. `backups list|restore|delete|prune`) |
| `backups.py` | Reversible pre-write snapshot manifest + JSONL ledger + restore/prune/delete |
| `docs/` / `fixtures/` | Clean adapter contract, header templates, synthetic pack-basic/pack-edge fixture packs |
| `samples/` | Synthetic files generated using the codecs (not copied from CoPOS templates) |
| `test_copos_bridge.py` | 49 offline tests incl. GUI smoke, scope/XLSX/counts GUI, current-schema compatibility, backup ledger/restore/retention, synthetic fixture packs, Backups dialog, and new-item default/confirmation dialog |
| `test_integration_copos_sim.py` | Cross-repo round trip with `../copos-sim` |

### Design decisions worth remembering

1. **One canonical key space** (`normalize.canonical_code`): GTIN-14 zero-pad,
   `PLU:n`, `RAW:...`. Matching across dirty 12/13-digit variants and PLUs
   happens on this key. Vendor pack suffixes (`UPC-2`) split into base+pack
   hint before canonicalisation.
2. **Fill-empty by default, conflicts never silently overwrite.** `_plan_matched`
   produces `fill` (local empty) and `conflicts` (both differ). `apply_import_plan`
   applies fill; overwrite only when `overwrite=True`. Brand codes fill an
   empty brand only and never conflict with a local brand name. Price is a
   single logical field (`price`) expanded to `srp` on current barcode-inventory
   databases (18+ fields with `vendor`/`srp`/`cost`) or to
   `lowest_price`/`highest_price` on legacy schema databases; reads accept both
   schemas (`vendor` falls back to `manufacturer`; `srp` falls back to the old
   price pair).
3. **QOH semantics**: `qty_on_hand` in parsed CoPOS rows is `None` when the
   source cell is blank (so a re-import can't zero stock) and `float` when
   supplied (explicit 0 stays 0). Staging inserts coalesce None→0.0; matched
   updates touch quantity only under `overwrite_qty`.
4. **Links for every matched/new entry**, including skipped unchanged rows —
   `apply_import_plan` upserts a `links` row for matched entries before any
   no-field-change skip. (Fixed during testing: previously skipped rows left
   no link.)
5. **Conflict summary counts are plan-wide**, not only rows that changed
   (fixed during testing).
6. **Backups via SQLite online backup API** (`_backup_db_files`) into
   `<barcode-dir>/backups/copos-bridge-<timestamp>/`; every apply creates a
   backup dir even when all changes are skipped (cheap; consistent WAL).
7. **Staging upserts preserve previous values for blank cells** (template
   imports commonly carry only a subset of columns) and coerce the two NOT NULL
   key columns to `''` (fixes IntegrityError when a pricing/movement patch
   arrives without alt canonical key).
8. **TLOG re-import replaces each transaction** keyed by
   `(txn_type, txn_date, txn_no, register_no)` and lines by
   `(txn_type, txn_date, txn_no, register_no, line_no)` — idempotent.
9. **Detection**: item template also contains a "Sale Unit Price" column, so
   `detect_kind` checks item-template headers (Item Category Code / Department
   #) before sale-file headers. Fixed in both repos' codecs (they each carry a
   copy for independence).
10. **Field/heading-only imports**: `FIELD_SPECS` maps eight local fields
    (`title`, `brand`, `vendor`, `category`, `size`, `price`, `cost`,
    `qty_on_hand`) to their
    local columns and accepted CoPOS headings/aliases.
    `resolve_field_selection()` accepts keys/headings/aliases (comma strings,
    lists, repeated CLI flags; `None`/`all` → all fields; `[]`/unknown raise
    ValueError). `build_import_plan(..., fields=...)` stores
    `plan["selected_fields"]` (sorted list or None) and passes it into
    `_plan_matched`/`_plan_new`, which only populate `fill`/`conflicts`/new
    product keys for selected fields. `apply_import_plan` gates quantity writes
    on `qty_on_hand` being selected AND `overwrite_qty`, records `fields` in
    the summary/audit, and only fill-empty updates existing target rows for
    keys present in the new-product dict. CLI: `import-items` accepts
    `--fields/--headings/--only` (`action="append"`), plus a `fields`
    subcommand listing the mapping. GUI: eight `field_vars` checkbuttons + `All
    fields`/`Vendors only`/`Costs only`/`Prices only` presets; `selected_import_fields()` returns sorted
    keys or None (all); `set_import_fields()` handles programmatic/heading
    selections; `apply_import()` re-previews automatically if the ticked
    selection differs from the stored plan. New-item rows created under a
    restricted selection contain only those fields (other columns default,
    lookup_status not_found unless title selected); use `--no-new` when only
    updating existing prices.
11. **GUI**: Tkinter style "clam", light macOS-ish palette; mapping table
    double-click opens `open_mapping_dialog(category)`; programmatic
    `set_mapping_entry` drives the same save path; static testable methods
    `reload_export_preview`, `generate_export`, `add_import_files`,
    `preview_import`, `apply_import` avoid dialogs. Import preview uses files
    selected for items; non-item files are imported into staging and logged.
12. **Target database**: default `mapping.data.target_label` / GUI combobox
    (existing labels + `copos-import`). `apply_import_plan` creates the target
    DB lazily only when new items are actually added; an existing target row
    is filled-empty only, never overwritten.

### GUI screenshot checks (Xvfb, 1400×900)

- Bridge: initial layout had clipped header store label / category-code header
  ("≤" glyph width), crowded preview columns, long summary line overflow.
  Fixed by shortening header subtitle, widening mapping code column to 135px,
  widening import preview columns/action to 240px, setting summary
  `wraplength=1140`, re-labelling "CoPOS code (max 8)". The Import tab gained
  the field-selection row (eight checkboxes + All fields / Vendors only /
  Costs only / Prices only presets + heading hint line); re-checked via Xvfb screenshot with Prices-only ticked:
  all controls visible/aligned, no overlap, preview table scrolls horizontally.
  Re-verify after any layout change via `/tmp` screenshot recipe (ffmpeg
  x11grab crop to `winfo_rootx/rooty/width/height`).
- Sim: dark CRT theme verified — main menu, register, items table readable,
  no clipping (the "X" in the center of captures is the X11 mouse cursor, not
  a widget).

## Verification status

- `python3 -m unittest test_copos_bridge -v` — **50 tests, pass**
  (`xvfb-run` for GUI smoke; headless skips just that test). Field-selection
  tests cover heading resolution, price-only plan/apply/overwrite (including
  qty untouched even with `--overwrite-qty` unless Qty is selected), qty-only
  selection gating, CLI `fields`/`--fields`/`--headings`/unknown-heading
  errors, GUI Prices-only flow + re-preview + no-fields error, and the new
  current-schema test (`vendor`/`srp`/`cost` read, local-cost export, `srp`
  import, legacy columns absent).
- `python3 -m unittest test_integration_copos_sim -v` — 1 test, pass with
  sibling `../copos-sim`.
- Real local catalog checked with
  `copos_bridge_cli.py export --out /tmp/cb-out` against
  `../barcode-inventory/databases` (1200 products → 1197 items after merging
  3 duplicate GTINs, 38 categories, 162 priced rows) without modifying local
  DBs (only read-only connections for load; output to `/tmp`).
- Sim suite: `python3 -m unittest test_copos_sim -v` — **42 tests, pass**
  (all 42 pass under `xvfb-run`; 6 display/GUI subtests skip headless).

## Operational pitfalls

- **Field selection gates writes, not matching**: `--fields "Unit SRP"` still
  matches every CoPOS row by canonical GTIN/alt code; non-selected fields are
  simply absent from `fill`/`conflicts` and never written. New rows created
  under a restricted selection only contain the selected fields (e.g. price-only
  new rows have blank title and `lookup_status='not_found'`) — use
  `--no-new` / untick *Create new items* if you only want to update existing
  products. Selecting the Qty field alone does not write quantities until
  `--overwrite-qty` (or *Overwrite quantities*) is also enabled; conversely
  `--overwrite-qty` does nothing if Qty is not selected (or `fields` is all).
  Empty selection (`--fields ""`, or no GUI checkboxes ticked) raises an error
  rather than being treated as "all". GUI previews are tied to the ticked
  fields: `apply_import` re-previews when the checkboxes changed since the last
  preview.

- **Run with barcode-inventory/desktop apps closed** before applying imports
  or counts; they hold WAL connections. The SQLite backup API handles WAL
  consistency for backups, but writing while the app is open risks app-level
  cache/outbox divergence.
- **The bridge does not create cloud-sync outbox ops.** Local edits are made
  directly in the SQLite DBs; the barcode-inventory desktop app picks them up
  in its normal next Sync Data/cloud refresh (or Live Mode conflict handling).
  For live multi-user shifts, prefer importing during off-hours or sync from
  the desktop afterwards.
- **CoPOS compatibility is spec-based.** Before a large import, test with a
  small file on real CoPOS or on the simulator. Item template column count and
  order are strict (74); category file limits (code 8, description 30, margin
  5) are enforced by CoPOS and truncated/warned here.
- **`order.json` label handling**: labels come from DB filenames
  (`chips.db` → "Chips") and saved order when present; the bridge mirrors
  barcode-inventory's slug/display label behaviour.
- **Do not commit runtime artifacts**: `copos-bridge.db*`, `copos-mapping.json`
  (may contain store-specific codes), `copos-out/`, `__pycache__/`. Only
  `copos-mapping.example.json` and `samples/` are tracked.
- **`samples/` is generated**, not copied from CoPOS templates. Regenerate via
  a short script using `copos_formats.write_table_file` if formats change.

## How to test with real CoPOS exports

1. From CoPOS: option 4.1 export list (text/Excel), 4.2 category export, 6.8
   export items, 6.1.3 export count, 10.6.2 item/member exports, or the
   transaction log via FTP (ask CoPOS support).
2. `python3 copos_bridge_cli.py classify <files>` — confirm detection.
3. `python3 copos_bridge_cli.py import-items <files>` — inspect preview
   (matched/new/conflicts) before `--apply`.
4. Copy a few real DBs to a scratch folder (`--barcode-dir /tmp/scratch-db`)
   and apply there first; compare `databases/backups/...` with originals.
5. For TLOG: `import-tlog txMMDDYY.txt` then `report` — sanity-check gross,
   tax, net, top items, unmatched codes. If field alignment is off, inspect
   `fmt.parse_tlog_text` raw index mapping (the spec is 1-based field numbers →
   list index order; `TLOG_SALE_HEADER` etc.).

## Roadmap / next steps

- **Spoilage → CoPOS**: map `spoilage.db` expirations to CoPOS `Default #
  Expiration Days` / sale flags; expiry-report annotations on items; probably
  needs CoPOS template support confirmation.
- **Catalog template (`SKU, Brand, Description, Pack, Size, UPC..., MSRP`)
  import**: parser exists (`fmt.parse_catalog_text`, sample fixture in tests);
  add a translator importer to enrich local brand/size/price and handle
  `UPC-2` pack multipliers.
- **Member file import/export** (Membership Template) if membership joins
  become relevant.
- **Vendor/cost-aware pricing**: current barcode-inventory now has `cost` and
  `vendor`, and export already uses local `cost` for `unit_cost` when present
  (falling back to margin). Remaining: add a CoPOS `Unit Cost` → local `cost`
  import field and map CoPOS vendor codes onto the local `vendor` field/case
  fields. If cost is absent, mapping still derives cost from margin.
- **Sale file export** from spoilage red-flag suggestions (CoPOS `SA######.TXT`)
  and direct `IPTMP###.TXT` price updates from local price edits.
- **Optional web UI** on Cloudflare/D1 if the portable workflow needs it (no
  cloud dependency today).
- **Better count reconciliation**: CoPOS count export column layout varies by
  version; add aliases from real store samples.
- **Watch CoPOS export format versions** (template v4.2+; current CoPOS 4.4
  released Dec 2026) — re-check Templates page for column additions.
