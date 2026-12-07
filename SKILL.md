---
name: multi-factory-brand-catalog
description: Use when ingesting heterogeneous multi-factory automotive parts catalogs (XLSX, legacy BIFF8 XLS, WPS DISPIMG, PDF) and consolidating them into per-brand multi-sector Excel workbooks with global routing conservation, generation/facelift classification, HD image extraction, safe deduplication, and P0-P7 zero-trust auditing.
---

# Multi-Factory Brand Catalog Engine (v2)

## Overview

A 5-stage deterministic ingestion, global-conservation routing, declarative taxonomy classification, and zero-trust auditing pipeline for transforming heterogeneous multi-factory raw catalogs (`.xlsx`, legacy `.xls` BIFF8, WPS `=DISPIMG()`, and PDF catalogs) into standardized per-brand `1 + N + 1` Excel master workbooks.

**Core principle:** Global mathematical conservation (`sum(primary_routed) == total_canonical`, `unrouted == 0`) paired with an independent post-render disk auditor (`P0–P7`). Never trust hardcoded column indices, `anchor._from.row`, naive `(factory, sn)` deduplication, or builder self-reports.

## Pipeline Architecture

```text
Stage 1: Raw Ingestion         ──►  canonical_items.jsonl + SHA-256 ImageCache (HD <=600px)
Stage 2: Conservative Routing  ──►  GlobalRoutingPlan (exact conservation + cross-brand twins)
Stage 3: Classify & Dedup      ──►  Declarative BrandSpec + OverridesStore + P1-DEDUP fusion
Stage 4: 1+N+1 Excel Render    ──►  00_Overview + 01..N Sector Sheets (HD photos) + 99_All_Products
Stage 5: Independent Audit     ──►  Zero-trust disk verifier (P0–P7) + golden regression tests
```

## Stage-by-Stage Engineering Standards

### Stage 1: Heterogeneous Raw Ingestion & HD Image Extraction

1. **Dynamic header mapping (`P6`)**:
   - Never hardcode column indices (some factory catalogs are 11-column without OE code; others are 12-column with OE code). Detect columns dynamically from the header row and validate semantic types (`Price` never holds category labels; `Package` never holds `¥`; `OE` never holds category labels).
2. **Exact image-to-row alignment (`P2`)**:
   - **`TwoCellAnchor` mid-Y rule**: Never key `.xlsx` images solely by `anchor._from.row` (tall anchors spanning adjacent rows cause row `R+1` to overwrite row `R`). Compute cumulative row heights in EMUs, find `mid_y_emu = (top_y_emu + bot_y_emu) / 2`, and assign to the visual row containing `mid_y_emu`.
   - **Legacy `.xls` (BIFF8) & WPS `=DISPIMG()`**: Parse BIFF8 Escher BLIPs + sheet anchors and `ETCellImageData` (`DISPIMG` IDs inside zip XML) so embedded images stay locked 1:1 to their rows without shifting.
   - **Merged-cell section dividers**: Reconstruct merged-cell grids before scanning so brand/category divider banners inside dense sheets never drop context.
   - **HD preservation**: Cache bytes by SHA-256 (`openpyxl` image streams can only be read once). Conservatively trim white scan borders; cap only if `max(w, h) > 600` using `LANCZOS` and `JPEG quality=95, subsampling=0` (never crush ~260 px factory images down to 130 px).

### Stage 2: Global Conservative Brand Routing

- **Exact conservation proof (`route-check`)**: Every `CanonicalItem` routes to exactly **one** primary brand (`sum(primary) == len(items)` and `unrouted == 0`), plus optional **cross-brand twin links** for genuine co-listed sibling platforms (e.g., `GT86 / BRZ`, `GR86 / BRZ`).
- **CJK-safe ASCII word boundaries**: Python's `\b` treats CJK characters as `\w`, so `\b86\b` FAILS on `丰田86` and `\bCRV\b` FAILS on `本田CRV`! Always use ASCII lookarounds: `(?<![A-Za-z0-9])TOKEN(?![A-Za-z0-9])`. Never scan `source_loc` (`Sheet1:R86`) when matching numeric model codes like `86`.
- **Styling-cue decoupling**: Strip cross-brand borrowed styling phrases (`宝马款`, `奔驰款`, `奥迪RS7` on another maker's vehicle) BEFORE brand/foreign-guard checks so legitimate upgrades are never misrouted or dropped.

### Stage 3: Declarative Taxonomy, Year Parsing & Safe Dedup

1. **Numeric year-range classification (`P3-YEAR`)**:
   - Parse numeric `[sy, ey]` spans from `raw_year` and `first_meaningful_line(raw_desc)` (supporting ASCII `'` and smart `’` as in `21'-23`, open-ended `-` / `至今` / `UP` / `+` → max year, while stripping SN digits like `124-RGB`).
   - **Single-facelift rule**: Generations with 1 facelift use strictly `前期` (Pre-Facelift), `后期` (Facelift), and `全系` (spans both phases). Reserve `中期改款` only when 2+ facelifts exist.
   - **Host chassis decoupling**: Older chassis retrofitted to newer generation styling MUST be classified under their **true host chassis**, with conversion styling noted in feature tags.
2. **Wiring-phrase anti-pollution (`P3-CAT-WIRING`)**:
   - Strip wiring phrases (`接大灯正极线...`, `接尾灯...`) BEFORE category keyword matching so DRLs or rear bumper lights never get misclassified as Headlights or Taillights.
   - Respect explicit description/category words over SN prefix heuristics; when source category conflicts with SN prefix and description has no explicit category word, route to `未知待人工审核` and persist human resolutions in `overrides.csv` (never force-guess).
   - Ban internet slang and sales hype (`神车`, `超跑GK5`, `爆款`, `销冠`) from engineering columns (`Model & Generation`, `Official Cycle`, `Fitment Years`, `Chassis`).
3. **Safe `P1-DEDUP` & Cross-Catalog Fusion**:
   - **Zero `SN='—'` collision**: Never collapse empty / `—` / `-` SNs into one dedup bucket; key SN-less rows by `source_id`.
   - **Zero over-deduplication**: Factories reuse identical SNs across different models, generations, or regional trims. Always include `(dedup_group, norm_sn, gen_name, cat_std)` in the dedup key, and **refuse to merge** two rows from the same source file whose normalized `first_line` differs or whose year spans are incompatible.
   - **Enrichment fusion**: When the same vendor appears in both an Excel price sheet and a PDF catalog (e.g., matching canonicalized SN aliases), merge them cleanly—preserving native Excel pricing, higher-resolution images (`>1.15x` pixel area), OE codes, and both traceability locations.

### Stage 4: `1 + N + 1` Executive Workbook & Strict P7 Sorting

- **Workbook structure (`P5`)**:
  - `00_Overview` (Dashboard with clickable links to every sector + Global Search)
  - `01..N` Model-Family Sector Sheets (frozen panes, AutoFilter, Col 1–5 locked to `Raw Description | HD Photo | Model & Generation | Fitment Years | Official Cycle`, centered HD photos via `OneCellAnchor` + `AnchorMarker` EMU offsets)
  - `99_All_Products` (image-free flat search index with jump-to-row hyperlinks so large workbooks stay fast)
- **Strict `P7` sort key**:
  `(sector_order, model_order, cat_order, -gen_start_year, -item_ey, -item_sy, sn)`
  - Every declarative `BrandSpec` must enforce unique `(sector, model_order)` so model families form single contiguous blocks, categories sort monotonically (Headlight → Taillight → Through-Bar → Fog/DRL → Rear Bumper → Side Markers → Body Kit → Accessories), and newer generations/facelifts always precede older ones.

### Stage 5: Independent Zero-Trust Disk Auditor (`P0–P7`)

Run `audit_workbook()` from disk after every build (zero tolerance for `ERROR`-level findings):

| Gate | What It Enforces |
| :--- | :--- |
| **`P0` Reverse Recall** | Every routed canonical item is physically accounted for in the output workbook (`MISSED == 0`). |
| **`P1` Traceability & Dedup** | Zero fabricated SNs/prices; zero `SN='—'` collisions; zero over-dedup across distinct models/generations. |
| **`P2` HD Image Integrity** | Physical image count matches expected; no 260 px → 130 px crush; authentic placeholder when source has no photo. |
| **`P3` Purity & Cross-Field** | Zero foreign-brand pollution, zero wiring-phrase category errors, zero year-vs-lifecycle contradictions, zero banned slang. |
| **`P5` Schema & Navigation** | Exact `1 + N + 1` tabs, Col 1–5 headers, clickable hyperlinks, `Dashboard Total == Sum(Sectors) == Global Rows`. |
| **`P6` Semantic Columns** | Zero column-shift leaks (Price ≠ Category, Package ≠ `¥`, OE ≠ Category). |
| **`P7` Monotonic Sorting** | Unique `(sector, model_order)`, contiguous families, monotonic `cat_order`, newest-to-oldest generations & item years. |

## Common Mistakes

- **Using `\b` around tokens next to CJK text**: `\b86\b` silently fails on `丰田86`. Always use ASCII-only lookarounds `(?<![A-Za-z0-9])...(?![A-Za-z0-9])`.
- **Keying `.xlsx` images by `anchor._from.row`**: Overlapping `TwoCellAnchor` boxes overwrite neighboring rows. Always resolve by `mid_y_emu`.
- **Deduplicating solely by `(factory, sn)`**: Silently deletes distinct trims/generations sharing a factory base SKU. Always guard by `(gen_name, cat_std)`, `first_line`, and year compatibility.
- **Hardcoding 11-col vs 12-col indices**: Causes OE/Category/Price/Package column shift. Always map headers dynamically and run P6 semantic checks.
- **Skipping `overrides.csv` persistence**: Manual fixes get wiped on rebuild. Always load external overrides before classification and export unresolved items to `review_queue.csv`.
