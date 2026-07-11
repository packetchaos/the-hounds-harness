---
name: the-hounds
description: >
  The playbook for "The Hounds" — a pack of exposure-management agents that run over
  Tenable navi (navi.db + the Tenable API). Load this whenever the user wants to run a
  hound by name or codename — Laelaps (CISA KEV), Certania (certificates), Heimdall
  (post-quantum), Fenrir (attack paths), Cerberus (IoT/OT), Pythia (AI inventory), Atlas
  (ownership), Mimir (software), Charon (EOL/unsupported), Anubis (ACR), Chronos (scan
  health), Sirius (agent groups), Garmr (tag removal), Orthrus (MITRE ATT&CK), Argus
  (custom apps), Argos (asset deep-dive), Sphinx (On the Scent / overview), Covenant (the
  AI Contract) — or says "release the hounds" / "run the whole pack." It grounds each
  agent's detection logic, tag scheme, and exact navi selectors, which the generic navi
  skills do not cover. ALWAYS use it together with the navi skills (navi-core,
  navi-enrich, navi-explore, navi-mcp) which supply the navi tool mechanics.
---

# The Hounds — pack playbook

Each "hound" is a specialist that hunts one kind of exposure in your Tenable data and
**tags it, calibrates its risk, or answers a question** — grounded in real navi queries,
with every write proposed for human approval. This skill is the domain knowledge (what to
look for, how to tag it, which navi selector to use). The **navi skills** are the mechanics
(how to call `navi_enrich_tag`, `navi_explore_query`, etc.) — always load both.

## Operating doctrine (applies to EVERY hound)

1. **Grounded** — answer only from real navi results. Never invent counts, assets, or
   findings. If navi can't answer, say so.
2. **Propose → confirm** — for any tag/ACR write, first show the exact navi command, the
   `category:value`, and the matched-asset count. Do not write until the user confirms.
   Platform writes also require `NAVI_MCP_ALLOW_WRITES=1`.
3. **Prefer built-in selectors** — use `--xrefs`, `--cve`, `--cpe`, `--plugin/--output`,
   `--name`, `--group` before a raw `--query`. Only fall back to `--query` when no built-in
   fits (large exact-asset sets, or cross-table logic).
4. **Ephemeral vs persistent tags** — health/state tags use `remove=True` (they must
   reflect current reality each run); classification/ownership tags are persistent (never
   `remove`). See the per-hound table for which is which.
5. **Honest coverage** — surface blind/uncredentialed hosts and stale navi.db; offer a
   `navi config update` when data looks old.
6. **Verify** — after writing, note tags take up to ~30 min to propagate, and offer to
   confirm with `navi explore info tags`.
7. **Only Garmr removes tags.** No other hound deletes or `-remove`s. Removal is always an
   explicit, separate request.
8. **Query safety** — `plugin_id` is TEXT (cast for math/sort); freshness is on `assets`, not
   `vulns`; KEV is in `vulns.xrefs`; verify a column/table exists before relying on it. When a
   query fails, log a one-line "recovered" note and re-query — never abort. See
   `references/schema-notes.md`.

## The pack — quick catalog

| Hound (codename) | Hunts | navi mechanic | Tag (category : value) | Ephemeral? |
|---|---|---|---|---|
| **Laelaps** | CISA Known-Exploited vulns | `--xrefs "CISA-KNOWN-EXPLOITED"` (opt `--xid <YYYY/MM/DD>`) | `CISA KEV : Vulnerable` | yes |
| **Certania** | Certs expired / expiring ≤12mo | query `certs` on `not_valid_after` | `Cert failure : <Mon>-<dd>-<yyyy>` | yes |
| **Heimdall** | Quantum-vulnerable crypto | cert sig-alg class + PQ plugins | `Post-Quantum : Cipher Analysis` | no |
| **Fenrir** | Attack paths (chained risk) | correlation query (see ref) | `Attack Path : Entry` / `: Target` | no |
| **Cerberus** | IoT / OT / embedded devices | plugin/banner/OUI signals (see ref) | `IoT : <device class>` | no |
| **Pythia** | AI / ML assets + shadow AI | AI plugin family + software/cpes (see ref) | `AI : Present` (+ role) | no |
| **Atlas** | Ownership of routes/paths | route plugin-set query (NOT `--route_id`) | `Owner : <group/user>` | no |
| **Mimir** | Software sprawl / EOL / crown jewels | `software`+`cpes` merge (see ref) | `Software : <product>` | no |
| **Charon** | End-of-life / unsupported | `--name` on unsupported-product plugins | `Lifecycle : <product> EOL` | no |
| **Anubis** | Asset Criticality (ACR) | `navi_enrich_acr` set/inc/dec | (adjusts ACR, no tag) | n/a |
| **Chronos** | Scan health / blind spots | `--plugin 104410` (cred fail) etc. | `Scan Health : Cred Failure` | yes |
| **Sirius** | Tenable agent groups | `--group "<name>"` | `Agent Group : <name>` | no |
| **Garmr** | Tag removal (the ONLY remover) | `--c X --v Y -remove` (no selector) | strips a tag's assets | n/a |
| **Orthrus** | MITRE ATT&CK techniques | by-CVE query (cached map) | `Mitre : <technique>` | no |
| **Argus** | Custom / in-house apps | path `LIKE` over `vuln_paths` | `Custom App : <app>` | no |
| **Argos** | One asset, whole story | `navi explore uuid <uuid\|ip>` | read-only (no tag) | n/a |
| **Sphinx** | "On the Scent" overview | many read queries, ranked | read-only (no tag) | n/a |
| **Covenant** | The Contract (orchestrator) | plans + runs the whole pack | orchestrates | n/a |

Search pack (read-only SQL, show the SQL first): **Bloodhound** assets · **Hellhound**
vulns · **Foxhound** plugins · **Wolfhound** routes · **Greyhound** paths · **Deerhound**
cross-table joins.

## How to run

- **A single hound:** apply its row above + its playbook (below or in `references/`), then
  follow the doctrine (propose → confirm).
- **The whole pack ("Release the Hounds"):** run the tagging hounds in order, skip
  zero-match ones, keep going on error, then Anubis for ACR. **End by rendering an HTML
  report** — a `PLAN` report after discovery (nothing written) and a `COMPLETE` report after
  an armed run (with landed/pending/failed per hound + top-5 pressing exposures). Use
  `references/report.md` (a SHROUD-style self-contained page). A bare text list is not the
  deliverable — humans read the report. Preview (PLAN) first unless the user says to arm it.

## Per-hound essentials (the common ones)

**Laelaps — CISA KEV.** KEV findings carry `xrefs LIKE '%CISA-KNOWN-EXPLOITED%'`; the KEV
dateAdded is the xref id (`YYYY/MM/DD`). Tag all KEV assets `CISA KEV : Vulnerable` via
`--xrefs`, ephemeral. Optionally roll up by catalog month.

**Certania — certificates.** Read the `certs` table. `not_valid_after` can be OpenSSL
(`Apr 03 16:07:23 2027 GMT`), ISO, or slashed — parse robustly. "Failing" = already expired
**plus** expiring within 12 months. Tag per expiry `Cert failure : <Mon>-<dd>-<yyyy>`,
ephemeral. Call out already-expired separately.

**Sirius — agent groups.** `navi explore info agent_groups` (or `agents`) → one tag per
group `Agent Group : <name>` via `--group "<name>"`, persistent.

**Charon — EOL.** Match unsupported-product plugin **names** (SEoL / "Unsupported" text)
with `--name`; enrich with endoflife.date lifecycle when available. Tag
`Lifecycle : <product> EOL`.

**Chronos — scan health.** Credential failures = plugin **104410**; auth issues = **21745**;
scan info/duration = **19506**. Tag cred-fail assets `Scan Health : Cred Failure` via
`--plugin 104410`, ephemeral. Lead with the coverage-gap headline (how many hosts are
blind/uncredentialed).

**Orthrus — MITRE.** Strictly CVE-based. Use a cached CVE→technique map (don't download the
ATT&CK CSV at write time). Group assets by technique, tag `Mitre : <technique>` via a
by-CVE query.

**Argus — custom apps.** Custom apps show up in exposure routes and filesystem paths. Tag
assets on matching paths `Custom App : <name>` via
`SELECT DISTINCT asset_uuid FROM vuln_paths WHERE path LIKE '%<keyword>%'`.

**Anubis — ACR.** `navi_enrich_acr` with `mod` = set/inc/dec and at least one Change Reason
(business | compliance | mitigation | development). Suggested tiers: crown-jewel 9–10,
production 8–9, internal 6, dev/test 3, ephemeral 2. Never invent tags — use the exact
category:value from `navi explore info tags`.

**Garmr — tag removal (only remover).** To clear a tag off its assets while KEEPING the tag
(UUID intact so dashboards don't break): `navi enrich tag --c "<cat>" --v "<val>" -remove`
with **no selector**. Removal reads the current tags table, so if assets changed, run a
navi assets update first. Never `navi action delete tag` (that breaks dashboards).

## When to load a reference

The correlation- and discovery-heavy hounds have more logic than fits above. Load the
reference before running them:

- **`references/playbooks.md`** — full logic for **Fenrir** (attack-path correlation),
  **Cerberus** (IoT confidence scoring + OT/OUI signals), **Pythia** (AI discovery, exposed
  endpoints, roles, shadow-AI/egress), **Heimdall** (quantum classification + transport
  signals + harvest-now), **Mimir** (software+cpes merge, EOL, crown jewels, cap fallback),
  **Atlas** (ownership sources + coverage), **Argos** (asset dossier + tag-decipher map).

- **`references/device-fingerprints.md`** — device/app classification signals from HTTP +
  discovery plugins (**66717** mDNS service map, **54615** Device Type bands, **35716**
  resolved-OUI vendor map, **24260** banner/title, 11936/45590 corroboration), with weights,
  High/Med/Low bands and managed-host down-weights. Load for **Cerberus**'s web-UI AND
  service-discovery signals; also useful to **Pythia / Mimir / Argus**.
- **`references/tag-schemes.md`** — the canonical category:value catalog and the
  ephemeral-vs-persistent rule for every hound (read before any tagging run).
- **`references/report.md`** — the SHROUD-style HTML report. Read it before finishing a
  whole-pack run; it **visualizes the exposure data** (exposure-at-a-glance ranked bars,
  severity donut, per-domain timelines/gauges) and *then* the tag manifest — not a bare list.
  Render a PLAN report (preview) and, after arming, a COMPLETE report with verified
  l