# December 3 Cohort `context/1` Sidecars

Read-only `context/1` sidecar files (`context-sidecars/<run_folder>.json`) for the 149 issuers in the `2026-12-03` issuer library cohort. They supply `ticker`, `sector`, `country`, `current_period`, and `reporting_currency` to `credit-os2` (`feat/dec3-context-sidecar`) across Library, Coverage Workbench v2, and Credit Snapshot without modifying `runs-01.tar.gz`..`runs-05.tar.gz`, `issuers.tsv`, `SHA256SUMS`, or any archived CP-OS receipt or run hash.

## Provenance

Every field in each `context-sidecars/<run_folder>.json` file is derived solely from the archived cohort artifacts (no external lookups and no fabricated values):

- `run.pathway`, `run.case_kind`, `run.as_of`, `identity.issuer_name`, `identity.issuer_id`: exact values from `runs/<run_folder>/workflow.json["run"]`.
- `run.run_type`: `"research"`; `run.prior_period`: `""`.
- `run.current_period`: lowercase `period` column from `issuers.tsv`.
- `run.reporting_currency`: extracted from the primary money unit in each run's delivered `CP-1.md` (`US$m` → `USD`, `EURm` → `EUR`, `CADm` → `CAD`).
- `identity.ticker` and `identity.listed_equity`: `ticker` column from `issuers.tsv` and `bool(ticker)` (`issuer-1739445`, Arcosa, Inc., has empty ticker and `listed_equity: false`).
- `identity.sector` and `identity.country`: extracted from each run's delivered `CP-1A.md` (`| Issuer | Business description | Country | Sector |` table, stripping Markdown bold and inline source-file tails and normalizing `country` to the primary country name).
- Unused `context/1` sections (`deal_terms`, `quotes`, `ratings`, `research_questions`, `valuation`, `assumptions`, `attachments`) carry the schema's empty/default read-only values (`attachments.legal_documents: "none"`).

All 149 sidecar files are validated with `deploy_vii.context.load_context` and checked for exact identity parity against `workflow.json`.

### Cohort Verification Summary

- **Files**: 149/149 `context-sidecars/<run_folder>.json` (0 blank sectors, 0 blank countries)
- **Listed equity**: 148 `true`, 1 `false` (`issuer-1739445`)
- **Reporting currency**: 143 `USD`, 3 `EUR`, 3 `CAD`
- **Country**: 132 `United States`, 5 `Canada`, 4 `Ireland`, 3 `United Kingdom`, 2 `Bermuda`, 1 `Spain`, 1 `Israel`, 1 `Netherlands`

## Work PC Usage

From this cohort directory (`data/issuer-library/2026-12-03/`):

1. Verify the archived runs and sidecar checksums:

   ```bash
   sha256sum -c SHA256SUMS
   sha256sum -c SHA256SUMS.contexts
   ```

2. Extract `runs-01.tar.gz`..`runs-05.tar.gz` into the `credit-os2` `_engine/` directory:

   ```bash
   mkdir -p /path/to/credit-os2/_engine
   for archive in runs-01.tar.gz runs-02.tar.gz runs-03.tar.gz runs-04.tar.gz runs-05.tar.gz; do
     tar -xzf "$archive" -C /path/to/credit-os2/_engine
   done
   ```

3. Copy `context-sidecars/` into `_engine/context-sidecars/`:

   ```bash
   cp -R context-sidecars /path/to/credit-os2/_engine/context-sidecars
   ```

4. Verify the copied sidecar checksums from `_engine/` (optional cross-check):

   ```bash
   (cd /path/to/credit-os2/_engine && sha256sum -c /path/to/data/issuer-library/2026-12-03/SHA256SUMS.contexts)
   ```

5. Rebuild the issuer library in `credit-os2` (branch `feat/dec3-context-sidecar`):

   ```bash
   cd /path/to/credit-os2
   uv run python apps/issuer-library/update_library.py --workspace _engine
   ```
