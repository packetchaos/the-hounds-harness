# The Hounds — HTML report (SHROUD-style, data-visual)

When you run the whole pack ("Release the Hounds"), **do not end with a bare list.** Render a
**self-contained HTML report** (a Cowork artifact or a saved `.html`) that **shows the exposure
data graphically** — the same data the hounds tag on, presented the way SHROUD did: a big
discovery number, an "exposure at a glance" ranked chart, a severity donut, and per-domain
mini-charts — *then* the tagging manifest. The manifest is the receipt; the charts are the point.

Produce it twice:
- **PLAN** (header state `PLAN`) — after discovery, before any write. Charts of what's out
  there + what the pack *would* tag. Nothing applied.
- **COMPLETE** (header state `COMPLETE`) — after an armed run. Same charts, plus per-hound
  **landed / pending / failed** and the top pressing exposures.

Fill every `{{…}}` from **real navi queries** (see `references/schema-notes.md` for the columns
and gotchas — e.g. `plugin_id` is TEXT → `CAST(... AS INTEGER)`; freshness is on `assets`, not
`vulns`). Never fabricate a number.

## Page structure (in this order)

1. **Header** — brand + state chip (PLAN / COMPLETE) + freshness (`MAX(assets.last_licensed_scan_date)`).
2. **Hero** — one big discovery number ("2,631 findings the pack triaged" / "N assets in scope").
3. **Exposure at a glance** — ranked horizontal bars, one per exposure domain (KEV, certs, EOL,
   AI, IoT, post-quantum, identity, cred-blind…), width ∝ affected-asset count. This is the
   SHROUD headline chart: *the data*, ranked by what matters.
4. **Severity distribution** — a donut (critical/high/medium/low/info) from the `vulns` histogram.
5. **Per hound** — for each hound that found something: a **small data chart of what it tags
   on**, then its tag panel (counts, and in COMPLETE, landed/pending/failed). Examples below.
6. **ACR changes** (Anubis) — table.
7. **Top pressing exposures** — ranked top-5 assets (COMPLETE).
8. **Footer** — grounded/gated/propagation note.

## Which chart shows which hound's data

| Hound | Show the data as | Source |
|---|---|---|
| Laelaps (KEV) | vertical bars = KEV assets by catalog **month** | `xrefs` dateAdded |
| Certania (certs) | vertical bars = certs expiring by **month** (12 mo); expired in red | `certs.not_valid_after` |
| Heimdall (PQ) | donut = signature-algorithm split (RSA/ECC/DSA vs PQC-safe) | `certs.signature_algorithm` |
| Charon (EOL) | ranked bars = assets per EOL product | unsupported plugins |
| Mimir (software) | ranked bars = top products by asset footprint / version sprawl | `software`+`cpes` |
| Pythia (AI) | ranked bars = AI assets by **role**; flag exposed endpoints | AI plugins/software |
| Cerberus (IoT) | ranked bars = devices by **class** (OT/ICS, camera, printer…) | signals |
| Chronos (scan) | gauge = **coverage %** (credentialed vs blind) | 104410 |
| Atlas (ownership) | gauge = **ownership coverage %**; bars = routes by owner | `vuln_route` |
| Fenrir (paths) | 3-stage funnel = footholds → reachable → crown-jewel targets | correlation |
| Sirius (groups) | ranked bars = assets per agent group | `--group` |

## Look & feel

Tenable black + lime, Space Grotesk display, hex-lime backdrop. Severity: critical `#f43f5e`,
high `#fb923c`, medium `#fbbf24`, low `#6ea8ff`, info `#8a99ad`. Verdicts: landed `#34d399`,
pending `#e7c66b`, failed `#f43f5e`. Accent `#d6f84c`.

## Template + reusable chart components (self-contained, no libraries)

```html
<!DOCTYPE html><html lang="en"><head><meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>Release the Hounds — {{PLAN|COMPLETE}}</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{--bg:#0a0b07;--panel:#12140d;--panel2:#181b10;--ink:#ececdf;--ink2:#b9bcae;--mut:#83886f;--line:#2a2c1e;--line2:#3a3d29;--accent:#d6f84c;--display:'Space Grotesk',sans-serif;--mono:'JetBrains Mono',monospace;--crit:#f43f5e;--high:#fb923c;--med:#fbbf24;--low:#6ea8ff;--info:#8a99ad;--ok:#34d399;--pending:#e7c66b}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:Inter,system-ui,sans-serif;line-height:1.55}
body::before{content:'';position:fixed;inset:0;z-index:-1;opacity:.5;background:url("data:image/svg+xml,%3Csvg%20xmlns='http://www.w3.org/2000/svg'%20width='200'%20height='174'%3E%3Cg%20fill='none'%20stroke='%23d6f84c'%20stroke-opacity='.08'%20stroke-width='1.4'%3E%3Cpath%20d='M30%208L52%2021L52%2047L30%2060L8%2047L8%2021Z'/%3E%3Cpath%20d='M120%2030L142%2043L142%2069L120%2082L98%2069L98%2043Z'/%3E%3C/g%3E%3C/svg%3E") repeat}
.wrap{max-width:1000px;margin:0 auto;padding:26px 24px 60px}
.top{display:flex;align-items:center;gap:12px;border-bottom:1px solid var(--line);padding-bottom:16px}
.brand{font-family:var(--display);font-weight:700;letter-spacing:.14em;font-size:14px}
.fresh{font-family:var(--mono);font-size:11.5px;color:var(--mut)}
.state{margin-left:auto;font-family:var(--mono);font-size:12px;letter-spacing:.14em;text-transform:uppercase;padding:5px 12px;border-radius:999px;border:1px solid var(--line2)}
.state.plan{color:var(--accent);border-color:rgba(214,248,76,.5)} .state.done{color:var(--ok);border-color:rgba(52,211,153,.5)}
.eyebrow{font-family:var(--mono);font-size:12px;letter-spacing:.18em;text-transform:uppercase;color:var(--accent);margin:26px 0 10px}
h1{font-family:var(--display);font-weight:700;font-size:clamp(30px,5vw,52px);margin:0;line-height:1.02}h1 .lime{color:var(--accent)}
.sub{color:var(--ink2);font-size:16px;max-width:660px;margin:14px 0 0}
.panel{border:1px solid var(--line);border-radius:14px;background:var(--panel);padding:20px;margin:14px 0}
.phead{display:flex;align-items:center;gap:10px;margin:0 0 12px}.phead .ic{font-size:20px}.phead h3{font-family:var(--display);font-size:17px;margin:0}.phead .code{font-family:var(--mono);font-size:10.5px;letter-spacing:.08em;text-transform:uppercase;color:var(--accent);margin-left:auto}
/* ranked horizontal bars */
.bar{display:flex;align-items:center;gap:10px;margin:8px 0}.bar .lab{flex:1;font-size:13.5px}.bar .track{width:52%;height:14px;border-radius:99px;background:var(--panel2);overflow:hidden}.bar .fill{height:100%;border-radius:99px;background:var(--accent)}.bar .n{width:52px;text-align:right;font-family:var(--mono);font-size:12.5px}
/* vertical bars / timeline */
.vbars{display:flex;align-items:flex-end;gap:8px;height:120px;margin:6px 0}
.vcol{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;gap:5px}
.vcol .vb{width:100%;border-radius:5px 5px 0 0;background:var(--accent)}.vcol .vl{font-family:var(--mono);font-size:10px;color:var(--mut)}.vcol .vn{font-family:var(--mono);font-size:10.5px;color:var(--ink2)}
/* donut (conic-gradient + mask hole) */
.donut{width:120px;height:120px;border-radius:50%;-webkit-mask:radial-gradient(circle 34px at center,transparent 98%,#000 100%);mask:radial-gradient(circle 34px at center,transparent 98%,#000 100%)}
.legend{display:flex;flex-direction:column;gap:6px;font-size:13px}.legend i{display:inline-block;width:10px;height:10px;border-radius:2px;margin-right:8px}
/* gauge (coverage %) */
.gauge{font-family:var(--display);font-weight:700;font-size:40px}.gauge.small{font-size:30px}
/* heatmap cells */
.hm{display:grid;grid-template-columns:repeat(12,1fr);gap:4px}.cell{aspect-ratio:1;border-radius:4px;border:1px solid var(--line);display:flex;align-items:center;justify-content:center;font-family:var(--mono);font-size:10px}
.strip{display:flex;gap:12px;flex-wrap:wrap;margin:24px 0}.stat{flex:1;min-width:120px;border:1px solid var(--line);border-radius:12px;background:var(--panel);padding:14px 16px}.stat .n{font-family:var(--display);font-weight:700;font-size:24px}.stat .l{color:var(--mut);font-size:12px}
.badge{font-family:var(--mono);font-size:10.5px;text-transform:uppercase;padding:2px 8px;border-radius:999px;border:1px solid var(--line2)}.b-landed{color:var(--ok)}.b-pending{color:var(--pending)}.b-failed{color:var(--crit)}
table{width:100%;border-collapse:collapse;font-size:13.5px;margin-top:8px}th,td{text-align:left;padding:9px 10px;border-bottom:1px solid var(--line)}th{font-family:var(--mono);font-size:11px;text-transform:uppercase;color:var(--mut)}
.grid2{display:grid;grid-template-columns:140px 1fr;gap:20px;align-items:center}@media(max-width:640px){.grid2{grid-template-columns:1fr}}
.note{color:var(--mut);font-size:12.5px;font-style:italic;margin-top:14px}
</style></head><body><div class="wrap">
  <div class="top"><span class="brand">🐾 THE HOUNDS</span>
    <span class="fresh">navi.db as of {{freshness}}</span>
    <span class="state {{plan|done}}">{{PLAN — nothing written | COMPLETE — applied}}</span></div>

  <div class="eyebrow">Release the Hounds · {{date}}</div>
  <h1>{{bigNumber}} <span class="lime">{{what — e.g. findings triaged / assets in scope}}.</span></h1>
  <p class="sub">{{one line — PLAN: "Here's the exposure, ranked. Nothing written — review the plan below." COMPLETE: "Applied live; allow ~30 min to propagate."}}</p>

  <!-- 1) EXPOSURE AT A GLANCE — the SHROUD headline: the data, ranked -->
  <div class="panel">
    <div class="phead"><span class="ic">🎯</span><h3>Exposure at a glance</h3><span class="code">assets affected</span></div>
    <!-- one .bar per domain; width = count/maxCount*100. Color the fill by urgency if useful. -->
    <div class="bar"><span class="lab">CISA KEV (actively exploited)</span><span class="track"><span class="fill" style="width:100%;background:var(--crit)"></span></span><span class="n">{{n}}</span></div>
    <div class="bar"><span class="lab">Certificates failing ≤12 mo</span><span class="track"><span class="fill" style="width:{{p}}%;background:var(--high)"></span></span><span class="n">{{n}}</span></div>
    <div class="bar"><span class="lab">End-of-life software</span><span class="track"><span class="fill" style="width:{{p}}%"></span></span><span class="n">{{n}}</span></div>
    <div class="bar"><span class="lab">AI / ML assets</span><span class="track"><span class="fill" style="width:{{p}}%"></span></span><span class="n">{{n}}</span></div>
    <div class="bar"><span class="lab">IoT / OT devices</span><span class="track"><span class="fill" style="width:{{p}}%"></span></span><span class="n">{{n}}</span></div>
    <div class="bar"><span class="lab">Quantum-vulnerable crypto</span><span class="track"><span class="fill" style="width:{{p}}%"></span></span><span class="n">{{n}}</span></div>
    <div class="bar"><span class="lab">Credential-blind / scan gaps</span><span class="track"><span class="fill" style="width:{{p}}%;background:var(--info)"></span></span><span class="n">{{n}}</span></div>
  </div>

  <!-- 2) SEVERITY DONUT (data) -->
  <div class="panel"><div class="phead"><span class="ic">📊</span><h3>Findings by severity</h3></div>
    <div class="grid2">
      <!-- segments MUST sum to 100; percentages from the vulns severity histogram -->
      <div class="donut" style="background:conic-gradient(var(--crit) 0 {{c}}%,var(--high) {{c}}% {{ch}}%,var(--med) {{ch}}% {{chm}}%,var(--low) {{chm}}% {{chml}}%,var(--info) {{chml}}% 100%)"></div>
      <div class="legend">
        <div><i style="background:var(--crit)"></i>Critical — {{n}}</div>
        <div><i style="background:var(--high)"></i>High — {{n}}</div>
        <div><i style="background:var(--med)"></i>Medium — {{n}}</div>
        <div><i style="background:var(--low)"></i>Low — {{n}}</div>
        <div><i style="background:var(--info)"></i>Info — {{n}}</div>
      </div>
    </div>
  </div>

  <!-- 3) PER-HOUND: data chart THEN tag manifest. Examples of the chart types: -->

  <!-- Certania: cert expiry by month (vertical bars) -->
  <div class="panel"><div class="phead"><span class="ic">🔐</span><h3>Certania — certificates expiring</h3><span class="code">Cert failure : &lt;Mon-dd-yyyy&gt;</span></div>
    <div class="vbars">
      <!-- one .vcol per month; .vb height = count/max*100%. Expired months in --crit. -->
      <div class="vcol"><span class="vn">{{n}}</span><span class="vb" style="height:{{p}}%;background:var(--crit)"></span><span class="vl">exp</span></div>
      <div class="vcol"><span class="vn">{{n}}</span><span class="vb" style="height:{{p}}%"></span><span class="vl">Jul</span></div>
      <!-- …Aug…Sep… through the 12-month window… -->
    </div>
    <div style="margin-top:10px"><span class="badge b-landed">✓ {{landed}} landed</span> <span class="badge b-pending">⏳ {{pending}} pending</span> <!-- COMPLETE only --></div>
  </div>

  <!-- Heimdall: signature-algorithm donut -->
  <div class="panel"><div class="phead"><span class="ic">⚛️</span><h3>Heimdall — crypto posture</h3><span class="code">Post-Quantum : Cipher Analysis</span></div>
    <div class="grid2">
      <div class="donut" style="background:conic-gradient(var(--crit) 0 {{rsaPct}}%,var(--high) {{rsaPct}}% {{eccPct}}%,var(--ok) {{eccPct}}% 100%)"></div>
      <div class="legend"><div><i style="background:var(--crit)"></i>RSA (quantum-broken) — {{n}}</div><div><i style="background:var(--high)"></i>ECC/DSA (broken) — {{n}}</div><div><i style="background:var(--ok)"></i>PQC-safe — {{n}}</div></div>
    </div>
  </div>

  <!-- Chronos / Atlas: a coverage gauge -->
  <div class="panel"><div class="phead"><span class="ic">🩺</span><h3>Chronos — scan coverage</h3></div>
    <div class="grid2"><div style="text-align:center"><div class="gauge" style="color:{{good?var(--ok):var(--pending)}}">{{pct}}%</div><div class="sub" style="margin:0">credentialed</div></div>
      <div class="bar"><span class="lab">Credentialed (good)</span><span class="track"><span class="fill" style="width:{{pct}}%;background:var(--ok)"></span></span><span class="n">{{n}}</span></div>
      <div class="bar"><span class="lab">Cred failure / blind</span><span class="track"><span class="fill" style="width:{{p}}%;background:var(--crit)"></span></span><span class="n">{{n}}</span></div></div>
  </div>

  <!-- Ranked-bar hounds (Laelaps by month, Charon/Mimir/Pythia/Cerberus/Sirius by group): reuse .bar rows -->

  <!-- 6) ACR changes -->
  <div class="panel"><div class="phead"><span class="ic">⚖️</span><h3>Anubis — ACR changes</h3></div>
    <table><thead><tr><th>Tag</th><th>Score</th><th>Mod</th><th>Reason</th></tr></thead><tbody>{{rows}}</tbody></table></div>

  <!-- 7) Top pressing (COMPLETE) -->
  <div class="panel"><div class="phead"><span class="ic">🔥</span><h3>Top pressing exposures</h3></div>
    <table><thead><tr><th>#</th><th>Asset</th><th>Why</th></tr></thead><tbody>{{top5 rows}}</tbody></table></div>

  <p class="note">Grounded in real navi queries · every write gated (NAVI_MCP_ALLOW_WRITES + confirm) · only Garmr removes · tags propagate in ~30 min. {{PLAN: "Nothing written — re-run ARMED to apply."}}</p>
</div></body></html>
```

## Rules

- **Charts first, manifest second.** The report must visualize the exposure data (bars, donut,
  timeline, gauge) — not just list tag counts. If a hound found 0, skip its section.
- Bars/timelines: `width|height = value / maxValue * 100`. Donut segments must sum to 100.
- **PLAN** = `state.plan`, headline about scope/exposure, no landed/pending badges.
  **COMPLETE** = `state.done`, add per-hound landed/pending/failed + top-5 pressing.
- Every number traces to a real navi query this run (see `schema-notes.md`). Log any query
  that failed and keep going; show a small "recovered" note rather than aborting.
