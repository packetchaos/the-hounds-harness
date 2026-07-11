# The Hounds — canonical tag schemes

Read before any tagging run. This is the authoritative `category : value` catalog and the
**ephemeral vs persistent** rule per hound. Consistency matters — dashboards, access groups,
and the Contract all key off these exact strings.

## Ephemeral vs persistent — the rule

- **Ephemeral (`remove=True`)** — health/state that must reflect *current reality* on each
  run. Re-running clears the old membership and re-applies, so fixed assets drop off.
  Use for: **Laelaps** (KEV), **Certania** (cert expiry), **Chronos** (scan health).
- **Persistent (no `remove`)** — stable classifications that shouldn't churn. Use for
  everything else (IoT, AI, Software, Lifecycle, Owner, Agent Group, Post-Quantum, Mitre,
  Custom App, Attack Path).
- **ACR** (Anubis) sets criticality, not a tag.
- **Never** delete a tag value to "refresh" it — that changes its UUID and breaks downstream
  references. Only **Garmr** removes, via `-remove` (clears assets, keeps the tag/UUID).

## Catalog

| Hound | Category | Value pattern | Selector | Ephemeral |
|---|---|---|---|---|
| Laelaps | `CISA KEV` | `Vulnerable` | `--xrefs "CISA-KNOWN-EXPLOITED"` | ✅ |
| Certania | `Cert failure` | `<Mon>-<dd>-<yyyy>` (cert expiry) | `--query` over `certs` | ✅ |
| Chronos | `Scan Health` | `Cred Failure` | `--plugin 104410` | ✅ |
| Sirius | `Agent Group` | `<group name>` | `--group "<name>"` | ❌ |
| Charon | `Lifecycle` | `<product> EOL` | `--name "<unsupported text>"` | ❌ |
| Mimir | `Software` | `<product>` | UUID `--query` or `--plugin+regex` | ❌ |
| Mimir | `Software EOL` / `Crown Jewel` / `Software Risk` | `<product>` / `<role>` | — | ❌ |
| Pythia | `AI` | `Present` | plugin family / software / cpes | ❌ |
| Pythia | `AI Role` / `AI Exposed` / `AI ATLAS` | `<role>` / `<port>` / `<Txxxx>` | — | ❌ |
| Cerberus | `IoT` | `<device class>` | plugin/output built-ins | ❌ |
| Heimdall | `Post-Quantum` | `Cipher Analysis` (+ `Harvest-Now`) | `--plugin` / `--query` | ❌ |
| Orthrus | `Mitre` | `<technique / impact>` | by-CVE `--query` | ❌ |
| Atlas | `Owner` | `<group/user>` | route plugin-set `--query` | ❌ |
| Argus | `Custom App` | `<app name>` | path `LIKE --query` | ❌ |
| Fenrir | `Attack Path` | `Entry` / `Target` | correlation `--query` | ❌ |
| Anubis | (ACR change, not a tag) | score + set/inc/dec + reason | `navi_enrich_acr` | n/a |
| Garmr | (removes any tag's assets) | — | `--c X --v Y -remove` | n/a |

## Naming discipline

- Keep category and value **exactly** as above — the Contract's per-agent policy, the
  tag-compare, and verification all match on these strings.
- Use spaces around the colon only in display (`Category : Value`); the underlying tag is
  `category` + `value` (navi joins them). Match the existing tenant convention if one is
  already in place (`navi explore info tags`).
- One asset can carry many tags from many hounds — that's expected; Argos deciphers them.

## Verify after tagging

Every tagging run should end with: run `navi explore info tags`, confirm the new
`category:value` appears (it lands only after ~30-min propagation), and report landed vs
pending. Removals (Garmr) can't be confirmed by presence alone — the value may persist with
zero assets; check the navi.db asset count after the next sync instead.
