# The Hounds — deep playbooks

Detailed logic for the correlation- and discovery-heavy hounds. Load when running one of
these. Everything stays grounded (real navi queries) and gated (propose → confirm).

---

## 🕸️ Fenrir — attack-path analysis

Chains three signals into ranked paths: **foothold → lateral movement → crown-jewel target**.

1. **Exploitable footholds** — assets with a KEV or critical finding (xref
   CISA-KNOWN-EXPLOITED, or severity critical / high VPR).
2. **Weak identity** — default/blank/anonymous creds, non-expiring passwords (plugin
   **83303**), guest enabled (**10860**), SNMP default community (**41028**), SSH password
   auth (**149334**).
3. **Reachability (inferred)** — same `/24` subnet as a foothold **and** shared/credential
   reuse. This is **inferred from subnet + creds, not observed traffic** — always say so.
4. **Target** = an asset with `ACR >= 7` reachable from a foothold.

Rank paths by (exploitability × identity weakness × proximity to a crown jewel). Tag
entries `Attack Path : Entry`, targets `Attack Path : Target` (persistent). Report the top
paths as entry → pivot → target with the evidence for each hop.

---

## 🐾 Cerberus — IoT / OT / embedded discovery

Confidence-scored fusion, not a single plugin. Sum weighted signals per asset, then band
High / Med / Low:

- **Web-UI / banner + service discovery** — embedded HTTP UIs (**plugin 24260**), mDNS service types (**66717**), Nessus **Device Type** (54615), and resolved OUI vendor (35716). See `references/device-fingerprints.md` for weighted signal maps, fusion, and the managed-host down-weight.
- **Service discovery** — UPnP/SSDP, mDNS service types (`_ipp`, `_printer`, `_axis`, …).
- **OT / ICS protocols** (strong signal): Modbus, BACnet, DNP3, EtherNet/IP, S7/SIMATIC,
  CODESYS, Profinet → class **OT/ICS**.
- **OUI vendor → class** map from MAC prefixes (camera, printer, VoIP, medical, PLC).
- **Down-weight** assets that are credentialed / have an agent / are clearly managed
  servers (they're usually not the unmanaged IoT you're hunting).

Output a device list with per-asset confidence + the triggering signals. Tag
`IoT : <device class>` (e.g. `IoT : OT/ICS`, `IoT : Camera`), persistent. Be explicit that
detection is signal-based inference; confirm before tagging.

---

## 🤖 Pythia — AI inventory

Discover AI/ML across **five** sources, then classify and govern:

1. Tenable **AI plugin family**.
2. **software** table — curated AI/ML catalog (frameworks, model servers, vector DBs).
3. **cpes** table — AI-native dev tools (Cursor, Claude Code, Copilot, Tabnine, Codeium,
   Windsurf, Aider, Cody + OpenAI/Ollama/Anthropic); match on the `:product` CPE boundary
   to avoid false positives (e.g. `libwayland-cursor`).
4. **Plugin name/output** — distinct AI terms, with a false-positive blocklist.
5. **Exposed endpoints** — network-detected AI services by distinctive port/keyword:
   Ollama **11434**, Jupyter **8888**, Ray **8265**, ComfyUI **8188**, LM Studio 1234,
   Gradio/Streamlit/MLflow/vLLM/Triton/Open WebUI. Use port-context regex (`:P`, `P/tcp`),
   not bare substring; only truly-unique ports are port-eligible.

Anything outside the sanctioned set = **shadow AI**. Classify by **role** (GPU/Training,
Model Serving, Vector DB/RAG, Notebook, MLOps, LLM API client, AI Dev Tool). Tag
`AI : Present` + `AI Role : <role>`; flag exposed/unauth as `AI Exposed`; optionally map to
MITRE **ATLAS** techniques. Suggested ACR: Serving 9, Vector/GPU/MLOps 8, Notebook 7, LLM
client 6. Frame egress honestly (capability + configured destinations, not proven
exfiltration).

---

## ⚛️ Heimdall — post-quantum crypto

Classify every `certs.signature_algorithm` by quantum risk:

- **Quantum-broken** (Shor's — key length irrelevant): RSA, ECC/ECDSA, DSA, DH.
- **PQC-safe**: ML-KEM, ML-DSA, SLH-DSA (FIPS 203/204/205).

Then:
- **Harvest-now-decrypt-later** — future-dated broken certs valid beyond a horizon (>3/5/7
  years), ranked by years-remaining × ACR weight.
- **Transport signals** — TLS no-PQ ciphers (**277650**), TLS classical-only KEX
  (**277654**), SSH classical-only KEX (**70657**), SSH SHA-1 HMAC (**153588**), deprecated
  TLS 1.0/1.1 (**56984**).
- **Crypto-agility** — OpenSSH ≥ 9 / OpenSSL ≥ 3.2 = PQC-ready; older = upgradable/legacy.

Tag `Post-Quantum : Cipher Analysis` (assets on PQ plugins) and, for the priority set,
`Post-Quantum : Harvest-Now`. Persistent. Offer the CNSA 2.0 / NIST timeline as context.

---

## 📦 Mimir — software analyzer

Merge **software + cpes** into one product map (badge each product with its source:
software / cpes / both; report a delta metric for what either source alone would miss).
Parse RPM/NVR strings (`name-version-release`) into product + version. Surface:

- **Version sprawl** (most distinct versions), **most-deployed**, **single-install** rarities.
- **EOL / behind-latest** via endoflife.date (cached, ~7-day TTL, graceful fallback).
- **Crown-jewel software** → suggested ACR via a role map.
- **Risk leaderboard** — products ranked by KEV/critical-exposed assets.

Tag `Software : <product>` (and `Software EOL:*`, `Crown Jewel:*`, `Software Risk:*`).
**Cap rule:** past ~1999 matched UUIDs, tag by `--plugin <id> --output "<product>" -regex`
(server-side) instead of a UUID `--query`; small sets can use the precise UUID query.

---

## 🧭 Atlas — ownership assignment

Sources for assignable owners (in order): `navi explore info users`, `user_groups`,
`agent_groups` (navi primary; Tenable MCP as backup/validation). Show exposure **routes**
(`vuln_route`) and filesystem **paths**. The user describes ownership in plain English; map
each route/path to an owner and tag every asset on it `Owner : <group/user>` (persistent, no
remove).

**Tag by the route's plugin set, not `--route_id`** — `--route_id` resolves assets via the
Tenable API at write time and can time out. Instead:
`SELECT DISTINCT asset_uuid FROM vulns WHERE plugin_id IN (<route's plugin_list>)`.
Report **ownership coverage %** (share of the attack surface with an owner assigned).

---

## 🔦 Argos — asset deep-dive (read-only)

Given a UUID **or** IP, run `navi explore uuid <target>` and query navi.db for the full
dossier: identity (hostname, IP, OS, network, ACR), all tags, vulns (severity, VPR, CVEs),
software, certs. Produce a **0–100 risk read** (severity mix + KEV/exploitable + tag
weight). The differentiator: **decipher each tag** — name what it means and which hound
raised it:

| Tag category contains | Hound | Meaning |
|---|---|---|
| CISA KEV / KEV | Laelaps | actively exploited — patch first |
| Cert failure / CertExpiry | Certania | expiring/failed certificate |
| Post-Quantum | Heimdall | quantum-vulnerable crypto |
| Mitre | Orthrus | maps to an ATT&CK technique |
| Lifecycle / EOL | Charon | end-of-life software |
| IoT | Cerberus | unmanaged edge device |
| Scan Health | Chronos | scan blind spot (e.g. cred fail) |
| AI | Pythia | AI/ML surface |
| Owner | Atlas | has an accountable owner (good) |
| Agent Group | Sirius | segmentation |
| NHI / Service Account / Identity | Janus | machine/identity risk |

Cl