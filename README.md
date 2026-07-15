# The Hounds — Pack Playbook (Skill)

**The Hounds** is a pack of exposure-management "hounds" — specialist playbooks that
run over [Tenable **navi**](https://github.com/packetchaos/navi) (`navi.db` + the
Tenable API). Each hound hunts one kind of exposure in your Tenable data and then
**tags it, calibrates its risk, or answers a question** — grounded in real navi
queries, with every write proposed for human approval.

This repository packages the pack as a Claude skill (`the-hounds/SKILL.md` plus
`references/`). It is the *domain knowledge* — what to look for, how to tag it, which
navi selector to use. Pair it with the [navi skills](https://github.com/packetchaos/navi-claude-skills)
(navi-core, navi-enrich, navi-explore, navi-mcp), which supply the *mechanics* of
driving navi.

## The pack

| Hound | Hunts |
|---|---|
| Laelaps | CISA KEV (known exploited vulnerabilities) |
| Certania | Certificates (expiry, weak crypto) |
| Heimdall | Post-quantum readiness |
| Fenrir | Attack paths (foothold → lateral → crown jewel) |
| Cerberus | IoT / OT / embedded discovery |
| Pythia | AI / ML inventory |
| Atlas | Asset ownership |
| Mimir | Software inventory |
| Charon | End-of-life / unsupported software |
| Anubis | Asset Criticality Rating (ACR) calibration |
| Chronos | Scan health |
| Sirius | Agent groups |
| Garmr | Tag removal / cleanup |
| Orthrus | MITRE ATT&CK mapping |
| Argus | Custom applications |
| Argos | Asset deep-dive |
| Sphinx | "On the Scent" overview |
| Covenant | The AI Contract |

## Operating doctrine (every hound)

1. **Grounded** — answer only from real navi results; never invent counts or findings.
2. **Propose → confirm** — show the exact navi command, the `category:value`, and the
   matched-asset count before any write. Platform writes also require
   `NAVI_MCP_ALLOW_WRITES=1`.
3. **Prefer built-in selectors** (`--xrefs`, `--cve`, `--cpe`, `--plugin/--output`,
   `--name`, `--group`) before a raw `--query`.
4. **Ephemeral vs persistent tags** — health/state tags use `remove=True`;
   classification/ownership tags are persistent.
5. **Honest coverage** — surface blind/uncredentialed hosts and stale `navi.db`.
6. **Verify** — tags take up to ~30 min to propagate; offer to confirm after writing.

## Install

Place the `the-hounds/` skill folder on your skills path (e.g. `NAVI_SKILL_DIR` or your
assistant's skills directory) alongside the navi skills, then invoke it by asking to run
a hound by name (e.g. "run Laelaps") or "release the hounds."

## Prerequisites

- [Tenable **navi**](https://github.com/packetchaos/navi) installed and synced (`navi.db`).
- The [navi skills](https://github.com/packetchaos/navi-claude-skills) for navi mechanics.
- A Tenable Vulnerability Management / Tenable One account with API keys configured for navi.

## Known limitations

- Detection is signal-based inference (especially Cerberus/Fenrir/Pythia); confirm before
  tagging.
- Results are only as fresh as `navi.db`; run `navi config update` when data looks stale.
- All platform writes are gated behind explicit confirmation and `NAVI_MCP_ALLOW_WRITES=1`.

## License

MIT — see [LICENSE](LICENSE).
