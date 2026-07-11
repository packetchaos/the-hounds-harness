# navi.db — schema crib & query gotchas

Read before writing SQL for the hounds. These are the traps that bite real runs. When in
doubt, `PRAGMA table_info("<table>")` first, or wrap a query in a fallback — **log and keep
going, never abort** (per the doctrine).

## Gotchas (the ones that actually break runs)

- **`plugin_id` is stored as TEXT.** For numeric comparisons, ranges, or ordering, cast:
  `CAST(plugin_id AS INTEGER)`. For `IN (...)` membership, quote the ids as strings
  (`plugin_id IN ('19506','104410')`) — that matches TEXT directly and is faster.
- **Freshness lives on `assets`, not `vulns`.** Per-asset last scan =
  `assets.last_licensed_scan_date`. Finding recency = `vulns.last_found`. There is **no**
  `last_licensed_scan_date` on `vulns` — that column error is the classic mistake.
- **KEV is in `vulns.xrefs`.** `xrefs LIKE '%CISA-KNOWN-EXPLOITED%'`; the KEV dateAdded is the
  xref id (`YYYY/MM/DD`) embedded in that string.
- **`severity` may be integer (0–4) or text.** Normalize: 4=critical, 3=high, 2=medium,
  1=low, 0=info; also accept the text forms. Don't assume one encoding.
- **`certs.not_valid_after` is not a clean date.** Formats vary — OpenSSL
  (`Apr 03 16:07:23 2027 GMT`), ISO, slashed. Parse robustly; do **not** rely on SQLite
  `date()` over it directly.
- **`vuln_route.plugin_list` is a stringified list** (e.g. `['51192','187315']`). Parse the
  ids out; tag routes by that plugin set (`plugin_id IN (...)`), never by `--route_id`
  (that resolves via the API at write time and can time out).
- **Tables may be absent** on a given tenant/license (e.g. `certs`, `cpes`, `apps`,
  `findings` for WAS). Check existence (`SELECT name FROM sqlite_master WHERE type='table'
  AND name='<t>'`) and skip gracefully with a logged note.

## Compact schema crib (columns the hounds use)

| Table | Key columns the hounds read |
|---|---|
| `assets` | `uuid`, `hostname`, `ip_address`, `operating_system`, `acr`, `network`, `fqdn`, `last_licensed_scan_date`, `url` |
| `vulns` | `asset_uuid`, `plugin_id` (TEXT), `plugin_name`, `plugin_family`, `severity`, `vpr`, `cves`, `xrefs`, `output`, `last_found`, `state`, `port` |
| `tags` | `asset_uuid`, `tag_key`, `tag_value` |
| `certs` | `asset_uuid`, `common_name`, `not_valid_after`, `not_valid_before`, `signature_algorithm`, `key_length`, `organization` |
| `software` | `asset_uuid`, `software_string` (NVR: name-version-release) |
| `cpes` | `asset_uuid`, `cpe_string` |
| `vuln_route` | `route_id`, `app_name`, `vuln_type`, `total_vulns`, `plugin_list` |
| `vuln_paths` | `path`, `plugin_id`, `asset_uuid` |
| `epss` | `cve`, EPSS score column (probe with `db_info` if unsure) |

For the authoritative, full schema use the navi skills (`navi-core` / `navi://schema/{table}`).
This crib is just the fast path for the hounds; verify a column exists before relying on it.

## Safe patterns

- Count assets for a signature: `SELECT COUNT(DISTINCT asset_uuid) FROM vulns WHERE ...`.
- Severity histogram: `SELECT severity, COUNT(*) FROM vulns GROUP BY severity` then normalize.
- Freshness banner: `SELECT MAX(last_licensed_scan_date) FROM assets` (fallback:
  `SELECT MAX(last_found) FROM vulns`).
- Always prefer built-in selectors for the *write*; use raw SQL for the *read/report* numbers.
