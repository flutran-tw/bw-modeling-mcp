# Changelog

## [2.4.0~franzz1] - 2027-01-01

- Merge upstream v2.4.0 into bw-migration (search by change date `changed_from`/`changed_to`, hierarchy `node_type: "subtree"` and time-dependent node validity, `bw_get_program_variant`, `bw_delete_adso_data_all`, ODP DataSources and `bw_replicate_datasource`, `bw_move_transport_objects`/`bw_reassign_transport_task`, descriptions in the logon language on classic metadata reads, axios/hono/node-forge advisories).
- Impact: read tools now refuse parameters they do not declare (before, they were ignored). Checked every call shape argo's `bw-audit` sends (`bw_find` metadata_tables/system_profile/source_systems/search/afo_workbooks, `bw_read` area/trcs/adso/hcpr/query/variable/alvl/iobj/rsds): none is refused.
- Conflicts in `src/tools/metadata_sql.ts`, `metadata_planning.ts` and `metadata_chainlog.ts`: our logon-language `pickText` and upstream's new one do the same thing. Took upstream's (adds `langColumn` and `pickTexts`) and dropped our copy and the `sharedPickText` wrapper in planning; the planning callers already take `pickText`'s result as is upstream.
- Conflict in `src/tools/metadata_tables.ts` (imports): kept our `metadata_amdp`/`metadata_3x` imports and added upstream's `program_variant` import.
- No other fork-side adaptation needed. The 3.x reads (UPDR/ISTS/ISFS/ISTD), the AMDP read, the RSFOBUEV000 formula block, the flutran-tw repository URLs in README and package.json and standard certs are untouched. `npm install && npm run build` and `npm test` (16/16) pass.

## [2.3.0~franzz2] - 2026-12-29

- `bw_find` operation=metadata_tables `TRFN` now prints the text of formula rules. Formula steps have a row in RSTRANSTEPROUT (KIND `FORMULA`) but no source in RSAABAP: the formula builder keeps the text in RSFOBUEV000.FORMULA, keyed by FORMID = that CODEID. They are listed in the Routines section as `FORMULA (rule n, step m, code id …)`. Read-only; a release without the table logs it and carries on.
- Upstream touch point, to re-check on each merge: the RSFOBUEV000 block after the RSTRANSTEPSCRIPT loop in `readTransformation` (`src/tools/metadata_tables.ts`).

## [2.3.0~franzz1] - 2026-12-09

- Merge upstream v2.3.0 into bw-migration (query conditions, reusable filters/structures/key figures, key figure folders, `bw_copy_query_component`, `bw_generate_query`, runtime properties, key figure type change, `fast-xml-parser` 4.x to 5.12.1).
- Conflict in `src/tools/query.ts` (`parseQueryDocument`, `XMLParser` options): kept our `processEntities: QUERY_ENTITIES` and added upstream's `tagValueProcessor` (keeps `Qry:value` as text, e.g. period `01.2020`). Both options apply.
- No fork-side adaptation needed. Our 3.x additions (UPDR/ISTS/ISFS/ISTD, flutran-tw references, standard certs) and the AMDP read are untouched. `npm install && npm run build` pass.

## [2.2.0~franzz1] - 2026-12-08

- Merge upstream v2.2.0 into bw-migration (BPC Business Process Flow tools, `bw_check_query_component`, namespace fixes, `BW_OAUTH_SIGNING_SECRET`, SECURITY.md).
- No merge conflicts; our 3.x additions (UPDR/ISTS/ISFS/ISTD, flutran-tw references, standard certs) and the AMDP read are untouched.
- No fork-side adaptation needed. `npm install && npm run build` pass.
- Fork `main` was still at v2.1.0 on origin and was fast-forwarded to v2.2.0 (v2.1.1 was already merged into bw-migration as 2.1.1~franzz1).

## [2.1.1~franzz2] - 2026-11-27

- Read the source of generated-class routines through `bw_read_metadata_tables` (`bw_find` operation=metadata_tables) with `object_type=AMDP` and the transformation id, in `src/tools/metadata_amdp.ts`. BW/4HANA keeps AMDP (SQLScript) start, end, expert and field routines as methods of the generated class `/BIC/…_M`, which `TRFN` (RSAABAP) does not return. The class and method names come from the transformation definition (`classNameM`, `methodNameM`), the class source from ADT (active version, then inactive), and the result is JSON with one entry per routine: kind, rule, class, method, language (`amdp` or `abap`), code, target fields. Read-only.
- Upstream touch points, to re-check on each merge: `import`, `SUPPORTED`, `NAME_WIDTHS` and `case 'AMDP'` in `src/tools/metadata_tables.ts`, and two description lines in `src/index.ts`.

## [2.1.1~franzz1] - 2026-11-27

- Merge upstream v2.1.1 into bw-migration.
- Conflict in `src/index.ts` (`bw_read_metadata` InfoPackage description): kept our 3.x text (UPDR/ISTS/ISFS/ISTD) and added upstream's new wording on the error messages and files of red requests.

## [2.1.0~franzz1] - 2026-11-25

- Merge upstream v2.1.0 into bw-migration.
- Drop our own TLS handling (`BW_CA_FILE`, `BW_TLS_INSECURE`): upstream now verifies the certificate by default, takes an in-house CA as a PEM file through `NODE_EXTRA_CA_CERTS`, and switches the check off with `BW_TLS_VERIFY=off`. `start-bw-mcp.mjs` sets `NODE_EXTRA_CA_CERTS` to `rootca.pem` and restarts itself, since Node reads that variable only at startup.

## [2.0.0~franzz2] - 2026-11-19

- Read the 3.x data flow from its metadata tables through `bw_read_metadata_tables` (`bw_find` operation=metadata_tables), in `src/tools/metadata_3x.ts`. Classic SAP BW only; none of these objects is in the search index:
  - `UPDR` update rules: target, InfoSource, key figure rules with update and calculation type, characteristic rules (identical sets printed once), global part, start routine and rule routines as ABAP source. A provider name lists the update rules that load it.
  - `ISTS` transfer rules: DataSource, InfoSource, field rules and routines. A DataSource name lists its DataSource-to-InfoSource assignments.
  - `ISFS` 3.x DataSources: type, delta, InfoSource fed, whether a 7.x DataSource (RSDS) of the same name exists; export DataSources (`8*`) flagged as generated.
  - `ISTD` 3.x InfoSources: communication structure fields, DataSources and data targets.
  - A pattern such as `*` lists each type with the version of every object: `A` runs, `M` is an unactivated change, `D` is Business Content never installed.
- `bw_system_profile` adds a `Software:` line with the installed SAP_BW / SAP_BASIS (or DW4CORE) release and support package from CVERS, and S4CORE for BW embedded in S/4HANA (`src/tools/software.ts`). `Server version` is the modeling backend number of the systeminfo service, not the SAP_BW release.

## [2.0.0~franzz1] - 2026-11-13

- Merge upstream v2.0.0 into bw-migration, retaining verified TLS with BW_CA_FILE and stdio scope restrictions.
- Cover focused/full MCP read-only behavior, legacy call scope enforcement and TLS defaults with offline regression tests.
- Classic BW transformation and DTP definitions remain available through bw_find operation=metadata_tables.

## [1.9.1~franzz1] - 2026-11-05

- Verify TLS against BW CA
- Split Scope (read/edit) of MCP actions
