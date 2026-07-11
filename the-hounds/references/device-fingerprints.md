# Device & application fingerprints — signal reference for HTTP + discovery plugins

*Shared signal reference for the hounds that classify assets, primarily **Cerberus**
(IoT/OT), and usable by **Pythia** (AI endpoints), **Mimir** (software) and **Argus**
(custom apps). Grounded in real Tenable plugin output. Every tag it implies still follows
pack doctrine: signal-based inference, propose → confirm, persistent `IoT :` tags, dedupe
by `asset_uuid`.*

## When to load
Load whenever a hound needs to turn plugin output into a **device or application class** —
Cerberus's web-UI/banner AND service-discovery signals both live here. Combine with
`schema-notes.md` (columns) and `tag-schemes.md` (canonical `category:value`).

## Signal precedence (highest → lowest confidence)
1. **mDNS service type** (66717) — self-advertised function. Near-authoritative.
2. **Device Type** (54615) — Nessus's own embedded/switch/printer verdict + confidence.
3. **Resolved OUI vendor** (35716) — Nessus maps MAC → vendor (Wyze, Amcrest, Espressif…).
4. **HTTP banner / title** (24260) — function when the device runs a web UI.
5. **OS Identification / CPE** (11936 / 45590) — corroborating hardware/OS identity.

Fuse them: sum weights per asset, band **High ≥ 6 · Med 3–5 · Low 1–2**, then subtract the
managed-host down-weights (§E). Two agreeing signals (e.g. mDNS `_sonos` + OUI Sonos)
should be treated as High regardless of arithmetic.

---

## Plugin 66717 — mDNS Detection (Local Network)  ★ best IoT signal
Output lists the mDNS hostname and advertised `_service._tcp/udp.local` names — often with
the device **model in the hostname** (e.g. `Denon-AVR-S960H`, `Sonos-000E58…`, `AMC063…`
Amcrest, `pi4-1`, `UNAS-2`). Read `vulns.output` for plugin_id `'66717'`; regex the service
tokens.

| Advertised service | Class | Weight |
|---|---|---|
| `_sonos` | AV-Audio (Sonos) | +6 |
| `_raop`, `_airplay` | AV-Audio (AirPlay receiver) | +6 |
| `_heos-audio` | AV-Audio (Denon/HEOS) | +6 |
| `_spotify-connect`, `_tidalconnect`, `_qobuz-connect` | AV-Audio (streaming endpoint) | +5 |
| `_meshcop`, `_trel`, `_srpl-tls` | Smart-home hub (Thread/Matter border router) | +5 |
| `_hap` | HomeKit accessory | +6 |
| `_googlecast` | Media/Smart-TV (Chromecast) | +6 |
| `_ipp`, `_printer`, `_pdl-datastream`, `_scanner` | Printer/Scanner | +6 |
| `_axis-video` | Camera (Axis) | +6 |
| `_adisk` | Storage/NAS (Time Machine) | +4 |
| `_smb` + `_device-info` (no `_workstation`) | Storage/NAS appliance | +3 |
| `_companion-link`, `_sleep-proxy`, `_asquic` | Apple device (Mobile / Apple TV / HomePod) | +4 |
| `_workstation`, `_ssh`, `_sftp-ssh` only | General-purpose host | 0 (neutral) |

Hostname also carries the model — prefer it when tagging (`Denon AVR-S960H` → `IoT : AV-Audio`).

## Plugin 54615 — Device Type  ★ Nessus's own verdict
Output: `Remote device type : <type>` + `Confidence level : <n>`. Map the type directly.

| Device type | Class | Weight |
|---|---|---|
| `printer` | Printer | +6 |
| `embedded` | Embedded/IoT | +5 |
| `switch`, `router`, `bridge`, `firewall`, `load-balancer` | Network/OT infra | +5 |
| `scanner` | Scanner | +5 |
| `unknown` | weak IoT hint | +1 |
| `general-purpose` | server/workstation | 0 |
| `hypervisor` | virtualisation infra | −2 |

## Plugin 35716 — Ethernet Card Manufacturer  ★ resolved OUI (use instead of a hand OUI table)
Output: `<MAC> : <Vendor>` lines — Nessus already resolves the vendor. Map vendor → class.

| Vendor contains | Class | Weight |
|---|---|---|
| `Wyze` | Camera | +6 |
| `Amcrest` | Camera | +6 |
| `Axis` | Camera | +6 |
| `WiZ` | Smart lighting | +6 |
| `Sonos` | AV-Audio | +6 |
| `D&M Holdings`, `Denon`, `Marantz` | AV-Audio | +6 |
| `Slim Devices` | AV-Audio (Squeezebox) | +5 |
| `Espressif` | Embedded / smart device (ESP32) | +5 |
| `Synology` | Storage/NAS | +6 |
| `Ubiquiti` | Network | +5 |
| `TP-Link`, `Netgear`, `D-Link` | Consumer network/IoT | +4 |
| `Amazon Technologies` | Smart device (Echo/Fire) | +5 |
| `Raspberry Pi` | Embedded/SBC | +4 |
| `Apple` | Mobile/Apple | +4 |
| `VMware`, `Xen`, `Microsoft Corporation` (Hyper-V) | virtual — **down-weight** | −4 |
| `Dell`, `HPE`/`Hewlett`, `Supermicro`, `TYAN`, `ASRock`, `Intel`, `Hon Hai` | server/generic | 0 |

## Plugin 24260 — HTTP Server Type and Version  (function when a web UI exists)
Full HTTP response: `Server:` header, `<title>`, `X-Powered-By`, `Location`, allowed methods.

**Server banner:** `AirTunes/*` → AV-Audio +6 · `Media Server (www.ui.com)` → Network(UniFi) +6
· `eSDK`,`Boost.Beast/*` → Embedded/SBC +4 · `lighttpd`,`Boa`,`GoAhead`,`mini_httpd` →
Embedded appliance +3.
**Title:** `UniFi Protect` → Camera/NVR +5 · `UniFi OS`/`UniFi` → Network +5 · `Pi-hole` →
DNS appliance +4 · `DakBoard` → Signage +4 · `Plex`/`Tautulli`/`Ombi` → Media stack +3 ·
`Setup Wizard`/`Wireless Setup` → consumer setup UI +3.

## Plugins 11936 (OS Identification) & 45590 (CPE)  (corroboration)
`11936` output gives OS string + `Confidence level` + `Method` — reuse the OS-string map:
`AXIS`→Camera, `iPhone or iPad`→Mobile, `Xbox`→Console, `F5 BIG-IP`/`iDRAC`/`NetApp`/
`Identity Services Engine`/`Fortinet`→appliance, `ESXi`/`vCenter`→hypervisor, `Linux Kernel
2.2/2.4/2.6`→legacy/embedded hint (+2). `45590` yields structured `cpe:/h:` (hardware) and
`cpe:/o:` (OS) — treat a `cpe:/h:` vendor as a +3 corroborating anchor.

## Low-yield / situational
`35711`/`35712` (UPnP), `185519`/`40448`/`14274` (SNMP sysDescr) — classic IoT/OT signals
but sparse in most credentialed estates. Keep as +3 supporting signals when present; SNMP
sysDescr is worth parsing for model strings on network/OT gear.

## E. Down-weights (keep the hunt on *unmanaged* IoT)
| Condition | Weight |
|---|---|
| Asset has a Tenable agent (`agent_uuid` set) | −5 |
| VMware/Xen/Hyper-V OUI, or ESXi/vCenter OS | −4 |
| Managed server/desktop OS (Windows Server / Win10-11 / Server 20xx) | −3 |
| Device Type `general-purpose` with `_workstation`/`_ssh` mDNS only | −2 |

## Tag mapping (canonical `IoT` category — see tag-schemes.md)
Tag only High/Med, persistent, one value per class, after confirmation:
`IoT : Camera` · `IoT : AV-Audio` · `IoT : Smart-Lighting` · `IoT : Smart-Home-Hub` ·
`IoT : Printer` · `IoT : Network` · `IoT : Storage` · `IoT : Mobile` · `IoT : Media` ·
`IoT : Signage` · `IoT : Embedded` · `IoT : OT/ICS`.
Select by UUID, e.g. Sonos speakers:
`SELECT DISTINCT asset_uuid FROM vulns WHERE plugin_id='66717' AND output LIKE '%_sonos._tcp%'`
→ `navi_enrich_tag(category="IoT", value="AV-Audio", query=..., confirm=True)`.

## Worked fusion (method)
- Denon AVR: mDNS `_heos-audio`+`_raop` (+6) · OUI D&M (+6) · 24260 `AirTunes`/`_http` (+6) · no agent → **High → `IoT : AV-Audio`**.
- Wyze/Amcrest cam: OUI Wyze/Amcrest (+6) · mDNS `_http` model `AMC…` · Device Type embedded (+5) → **High → `IoT : Camera`**.
- Apple TV / HomePod: mDNS `_meshcop`+`_trel`+`_airplay` (+6) · OUI Apple (+4) → **High → `IoT : Smart-Home-Hub`** (Thread border router).
- Cisco ISE on a VM: OS ISE (+6) − VMware OUI (−4) → **Low** → managed infra, do not auto-tag.

## Caveats
- Inference, not identity — **confirm before tagging**.
- mDNS/SSDP need an unfiltered local-network scanner on the segment; absence ≠ not-IoT.
- **OT/ICS protocols (Modbus/BACnet/DNP3/S7…) aren't in any plugin here** — use the protocol
  plugins + SNMP sysDescr for `IoT : OT/ICS`.
- Dedupe by `asset_uuid`, not IP.

## Adding more plugins later
Keep this file keyed by `## Plugin <id>`. Good next sources: `22964` (Service Detection
banners), `10863`/`51192` (SSL cert CN — device names), `93561` (Docker), WAS findings.
