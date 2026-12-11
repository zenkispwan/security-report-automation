# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**111** 筆符合目前門檻的重要變化；事件統計：EPSS_INCREASED=1、NEW_CVE=106、NEW_KEV=4、RANSOMWARE_USE_CHANGED=1。
- Intelligence 候選：**30** 筆；P1 **6**、P2 **0**、P3 **5**、WATCH **19**。
- Baseline：state / generated_at=2026-12-10T14:56:47.304143+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-147577、CVE-2026-136858、CVE-2026-105519、CVE-2026-0342、CVE-2026-142748。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **111** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-147577｜Fortinet / FortiAnalyzer and FortiManager
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.04002 / percentile=0.91046
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-09T22:17:53.057 / 2026-12-11T05:18:11.783
- **官方描述（原文）**：Fortinet FortiAnalyzer and FortiManager contain an improper authentication vulnerability that allows an unauthenticated attacker to execute administrative commands on the affected device via crafted HTTP or HTTPS requests.

### 2. CVE-2026-136858｜JetBrains / TeamCity
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.10789 / percentile=0.96078
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-02T22:18:30.427 / 2026-12-11T05:17:57.117
- **官方描述（原文）**：JetBrains TeamCity On-Premises contains an authorization bypass through user-controlled key vulnerability in build-agent registration that allows an unauthenticated remote attacker to impersonate and take over an authorized build agent. Successful exploitation may allow an attacker to intercept builds, access build secrets, and tamper with build results and artifacts.

### 3. CVE-2026-105519｜Microsoft / Windows
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T20:17:48.760)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：0.09476 / percentile=0.95683
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-10T20:17:48.760 / 2026-12-11T05:17:51.043
- **官方描述（原文）**：Microsoft Windows Internet Information Services (IIS) contains an improper resolution of path equivalence vulnerability that allows an unauthenticated attacker to execute code over a network. Successful exploitation requires an affected application to use ASP.NET Forms authentication and configuration-based access restrictions on a protected endpoint.

### 4. CVE-2026-0342｜Palo Alto Networks / PAN-OS
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 8.3 (HIGH)
- **EPSS**：0.01611 / percentile=0.77164
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-24
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-09T23:17:06.500 / 2026-12-11T05:17:46.280
- **官方描述（原文）**：Palo Alto Networks PAN-OS contains an improper verification of cryptographic signature vulnerability in SAML authentication that allows an unauthenticated attacker to cause a denial of service or cause the affected firewall to make unauthorized requests to internal services.

### 5. CVE-2026-142748｜Microsoft / .NET Framework
- **Delta event**：RANSOMWARE_USE_CHANGED (from=Unknown; to=Known)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、KNOWN_RANSOMWARE_USE(+20)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_RANSOMWARE_USE(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.9999 / percentile=0.99987
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Known
- **Published / Updated**：2026-12-08T18:23:30.160 / 2026-12-10T21:17:30.870
- **官方描述（原文）**：Microsoft .NET Framework contains a code injection vulnerability in the ASP.NET dynamic compilation pipeline that allows an unauthenticated attacker to execute arbitrary code via a specially crafted HTTP request path processed by an affected application.

### 6. CVE-2026-145693｜Microsoft / Exchange Server
- **Delta event**：EPSS_INCREASED (from=0.03058; to=0.23785)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.23785 / percentile=0.97943
- **CISA KEV**：listed=true / date_added=2026-12-07 / due_date=2026-12-10
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-07T19:17:39.013 / 2026-12-08T05:18:57.293
- **官方描述（原文）**：Microsoft Exchange Server contains an improper neutralization of input during web page generation vulnerability in Outlook on the web. An unauthenticated attacker can send a specially crafted email that, when viewed by a user in OWA, can execute attacker-controlled script in the user's session, allowing the attacker to read or send mail as that user.

### 7. CVE-2026-86048｜left-curve / left-curve
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:22:02.763)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：0.00452 / percentile=0.41009
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:22:02.763 / 2026-12-10T19:22:02.763
- **官方描述（原文）**：Dango is a decentralized perpetual futures exchange. From 0.20.0 until 0.28.0, process_index_price_for_pair selected the EWMA branch during non-Regular or stale sessions, and compute_impact_price used permissionless resting order-book liquidity. During recurring commodity-market closures, an unauthenticated participant could open positions against the market-making vault, repeatedly place recoverable resting orders within a price band that was itself centered on the manipulated index_price, and compound the index away from the last oracle price. compute_user_equity and compute_available_margin marked positions using index_price. Because the same index determined available margin, the participant could withdraw fabricated profit as real settlement USDC before the market reopened. Subsequent oracle normalization and liquidation could not recover the withdrawn funds and instead allocated the deficit to vault liquidity providers, existing counterparties through automatic deleveraging, and insurance. Exploitation requires sufficient closed-session duration, order-book conditions, and counterparty capacity, but requires no privileged key or oracle compromise. This issue is fixed in version 0.28.0.

### 8. CVE-2026-149491｜openremote / core
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:45.670)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00505 / percentile=0.44878
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:45.670 / 2026-12-10T19:21:41.290
- **官方描述（原文）**：OpenRemote core before 1.35.0 contains a stored cross-site scripting vulnerability that allows realm asset writers to inject markup by storing malicious direction or label values on located ThingAssets. When a superuser views the Map page, the unescaped marker HTML executes in the manager origin, letting attackers use the superuser session to create Groovy rulesets that execute commands as root inside the manager container.

### 9. CVE-2026-149408｜Finsys / dockhand
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:26.333)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.00388 / percentile=0.35013
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:26.333 / 2026-12-10T16:17:42.123
- **官方描述（原文）**：Dockhand through 1.0.58 contains an improper authorization vulnerability that allows non-admin users with settings:edit to set instance-wide helper images via POST /api/settings/general. Attackers can set default_backup_image to a malicious image that runs as root with host volume binds during backup, restore, or prune, compromising the host.

### 10. CVE-2026-149308｜D-Link / DIR-868L
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T16:17:41.287)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02466 / percentile=0.85276
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T16:17:41.287 / 2026-12-11T15:19:38.370
- **官方描述（原文）**：A vulnerability was identified in D-Link DIR-868L 2.03b01. The affected element is an unknown function of the file /htdocs/cgibin of the component ssdpcgi. Such manipulation of the argument ST leads to os command injection. It is possible to launch the attack remotely. The exploit is publicly available and might be used.

### 11. CVE-2026-100284｜Western Digital / My Cloud OS 3
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:19:51.913)
- **Risk**：P3 / score 36；reasons：CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.05029 / percentile=0.92669
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:19:51.913 / 2026-12-10T19:19:51.913
- **官方描述（原文）**：Multiple OS command injection vulnerabilities in the SNMP management CGI (/cgi-bin/snmp_mgr.cgi) of Western Digital My Cloud OS 3 firmware allow a remote, unauthenticated attacker to execute arbitrary commands with root privileges through crafted HTTP requests to the uid parameter of the cgi_SNMPv3_delete_one_record and cgi_get_SNMPv3_one_record commands, the ip parameter of the cgi_set_SNMP_v2 command, and the data parameter of the cgi_SNMPv3_modify_one_record and cgi_set_SNMPv3_one_record commands. My Cloud OS 3 is no longer supported.

### 12. CVE-2026-97393｜horilla / horilla-hr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:22:06.957)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.00725 / percentile=0.55821
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:22:06.957 / 2026-12-11T15:19:51.383
- **官方描述（原文）**：Horilla is an HR and CRM software. From 1.3.1 until 1.6.0, the media-serving view in base/views.py joins an attacker-controlled media path to MEDIA_ROOT with os.path.join without containment validation, allowing encoded traversal segments to escape the media directory. The view also trusts the attacker-controlled Referer header when deciding whether authentication is required, so an unauthenticated attacker can select a public-page path and read filesystem files accessible to the application process. This issue is fixed in version 1.6.0.

### 13. CVE-2026-87007｜fastcrw / crw
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:22:04.983)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.01329 / percentile=0.72422
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:22:04.983 / 2026-12-10T19:22:04.983
- **官方描述（原文）**：fastCRW is a fast, lightweight Rust web scraper, crawler, and search API with an MCP server for AI agents. Prior to 0.30.0, crw-server applies crw_core::url_safety only to the caller-supplied URL before a request with renderJs:true enters the Chrome or LightPanda CDP rendering tiers in crates/crw-renderer/src/cdp.rs. The shared Page.navigate path then permits browser-followed redirects, script-driven navigations, and in-page requests to proceed without another destination check, so a caller can pivot a self-hosted deployment to private, loopback, or link-local services and receive their responses through the scrape, crawl, map, extract, batch, v2, or equivalent MCP interfaces. The non-JavaScript HTTP tier is not affected because it revalidates redirect hops. This issue is fixed in version 0.30.0.

### 14. CVE-2026-87002｜chrisgurney / obsidian-note-toolbar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:22:04.157)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.0 (HIGH)
- **EPSS**：0.00271 / percentile=0.20443
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:22:04.157 / 2026-12-11T15:19:51.073
- **官方描述（原文）**：Note Toolbar is an Obsidian plugin that adds customizable, context-aware toolbars to notes. Prior to 1.34.13, Note Toolbar substitutes raw note frontmatter values referenced through {{prop_NAME}} in src/Toolbar/VariableResolver.ts replaceVars() before checking whether the resulting text begins with a {{js: ...}} directive. When the Scripting setting is enabled, an attacker who can modify a note in a shared or synchronized vault can supply a property value that JavaScriptAdapter evaluates through an unsandboxed AsyncFunction when a toolbar label, tooltip, or link references that property. Opening or viewing the note automatically renders the toolbar, so exploitation does not require a toolbar click and can execute arbitrary code with the privileges of the local Obsidian user. This issue is fixed in versions 1.34.13.

### 15. CVE-2026-86007｜bphndigitalservice / ildis
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:22:02.560)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.00665 / percentile=0.53497
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:22:02.560 / 2026-12-11T15:19:50.907
- **官方描述（原文）**：ILDIS is an Indonesian Law Documentation Information System for managing legal documents. From 4.0.0 until 4.2.0, DokumenController::actionDownload($id) in frontend/controllers/DokumenController.php concatenates attacker-controlled $id with common/dokumen and passes an existing path to sendFile() without canonicalization or containment validation. An unauthenticated attacker can use traversal sequences to retrieve local files readable by the PHP process outside the intended document directory. This issue is fixed in version 4.2.0.

### 16. CVE-2026-84466｜Sync-in / desktop
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:22:00.310)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.00943 / percentile=0.62662
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:22:00.310 / 2026-12-10T19:22:00.310
- **官方描述（原文）**：Sync-in Desktop is a full-featured application for file synchronization and server access. Prior to 2.2.0, the server diff endpoint supplied remote file paths, and core/components/handlers/parser.ts parsed the newline-delimited diff response. core/components/models/syncpath.ts implemented the vulnerable localRealPathFrom path conversion without proving that the resolved destination remained below the selected synchronization directory. A malicious configured server or compromised legitimate server could return a path containing traversal segments, while core/components/handlers/sync.ts created parent directories and renamed downloaded content to the resolved path. Download, directory creation, removal, copy, move, or property operations could therefore target user-writable locations outside the sync root. Writing attacker-controlled content to a startup or shell initialization location could produce deferred code execution when the operating system or shell later processed the file. Exploitation requires the user to have configured and authenticated the server, or compromise of an existing configured server, and is limited to filesystem locations writable by the operating-system user running the client. This issue is fixed in version 2.2.0.

### 17. CVE-2026-67532｜agentfront / frontmcp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:56.670)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:56.670 / 2026-12-11T15:19:50.583
- **官方描述（原文）**：FrontMCP is a TypeScript-first framework for the Model Context Protocol. Prior to 1.5.4, verifyTransparentToken() in libs/auth/src/jwks/jwks.service.ts decoded the unverified JWT iss claim and appended it to the allowed issuers passed to jwtVerify, making issuer validation accept any claim on a token signed by a configured JWKS key. session:verify in libs/sdk/src/auth/flows/session.verify.flow.ts accepted successful transparent-mode verification, and the transparent-mode flow did not validate JWT aud. This allowed a token issued for another service using the same identity-provider key material to be replayed against the target service. A low-privileged holder of such a token could authenticate to protected MCP or HTTP routes and access resources or perform actions exposed by the affected server without the intended issuer or service audience. The issuer flaw is in @frontmcp/auth and the audience enforcement flaw is in @frontmcp/sdk. This issue is fixed in version 1.5.4.

### 18. CVE-2026-39913｜IRAD / Inteli RIS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T20:21:27.370)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T20:21:27.370 / 2026-12-10T21:17:37.970
- **官方描述（原文）**：IRAD Inteli RIS contains a missing authentication vulnerability in its web portal that allows unauthenticated remote attackers to retrieve patient medical records by sending requests to endpoints that do not validate the user session. Attackers can supply a medical order accession number in the numeroacceso parameter to obtain scanned medical orders, or a patient identifier in the idpaciente parameter to obtain the patient's full exam list, and because both identifiers are predictable numeric values, attackers can enumerate them to collect protected health information for every patient in the system.

### 19. CVE-2026-149839｜ocelot-collab / ocelot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T20:21:26.203)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00304 / percentile=0.24777
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T20:21:26.203 / 2026-12-10T21:17:36.423
- **官方描述（原文）**：OCELOT through 26.6.1 contains a code injection vulnerability in read_lattice_elegant() in ocelot/adaptors/elegant2ocelot.py that passes lattice table values to eval() without neutralization. Attackers can craft elegant .flo or .par files with Python expressions in s, Z, or parameter value cells to execute code as the converting user.

### 20. CVE-2026-149834｜LibreYOLO / libreyolo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T20:21:25.297)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.0042 / percentile=0.38309
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T20:21:25.297 / 2026-12-10T21:17:36.263
- **官方描述（原文）**：LibreYOLO through 1.8.0 contains an unsafe deserialization vulnerability in per-family model classes such as LibreUNet and LibreYOLONAS, which call torch.load() with weights_only=False on caller-supplied model_path. Attackers can share a crafted checkpoint file, for example through a model hub, to execute Python code with user privileges during loading.

### 21. CVE-2026-149830｜kima-org / kima
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T20:21:24.380)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00283 / percentile=0.22115
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T20:21:24.380 / 2026-12-10T21:17:36.107
- **官方描述（原文）**：Kima before 6.4.3 contains an uncontrolled search path element vulnerability in KimaResults.load() that allows attackers to execute code via crafted zipped results folders. Attackers can supply a zip whose kima_model_setup.txt names showresults.py as a data file, which gets imported when load_results() runs, executing Python code as the user.

### 22. CVE-2026-149494｜axios / axios
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:46.217)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.3 (HIGH)
- **EPSS**：0.0053 / percentile=0.4645
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:46.217 / 2026-12-11T13:18:02.703
- **官方描述（原文）**：Axios from 0.31.0 before 0.35.0 contains a proxy bypass handling flaw where shouldBypassProxy ignores npm_config_no_proxy while npm_config_http_proxy still selects a proxy. Requests to loopback-equivalent hosts like localhost. or [::1] are routed through the unintended proxy, exposing request credentials and allowing forged responses.

### 23. CVE-2026-149412｜WWBN / AVideo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:27.110)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00812 / percentile=0.58673
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:27.110 / 2026-12-10T16:17:42.310
- **官方描述（原文）**：WWBN AVideo before 29.10.0 contains a server-side request forgery vulnerability in isSSRFSafeURL() that fails to block CGNAT, Azure WireServer 168.63.129.16, and IANA reserved ranges. Unauthenticated attackers can supply such addresses in the livelink parameter of plugin/LiveLinks/proxy.php to reach internal services and cloud metadata with responses reflected back.

### 24. CVE-2026-149410｜Finsys / dockhand
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:26.753)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.01352 / percentile=0.72918
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:26.753 / 2026-12-11T15:19:38.653
- **官方描述（原文）**：Dockhand through 1.0.58 contains a remote code execution vulnerability that allows users with stacks:view permission to inject reserved environment keys like PATH or LD_PRELOAD via the envVars map of the stack validate endpoint. Attackers can override PATH so the relatively invoked docker binary resolves to an attacker-controlled executable, running code as the Dockhand server user.

### 25. CVE-2026-149404｜Intermesh / Group-Office
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:25.927)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00917 / percentile=0.61866
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:25.927 / 2026-12-10T20:21:22.160
- **官方描述（原文）**：Group-Office before 6.8.181, 25.0.116, and 26.0.58 contains an arbitrary file write vulnerability in MessageController::actionSaveToFile that lets authenticated users overwrite files within file_storage_path. Attackers can supply a crafted save_to_path parameter with controlled message content to overwrite other users' files or inject customcss/javascript.js, bypassing administrator-only Custom CSS settings.

### 26. CVE-2026-149399｜HaschekSolutions / pictshare
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:24.810)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:24.810 / 2026-12-11T13:18:01.917
- **官方描述（原文）**：PictShare before 3.8.0 contains a use of less trusted source vulnerability in getUserIP() that trusts client-supplied CF-Connecting-IP, X-Forwarded-For, or Client-IP headers without verifying a trusted proxy. Unauthenticated attackers can spoof these headers to bypass MASTER_DELETE_IP and ALLOWED_SUBNET checks, deleting any uploaded file without its delete code or uploading files to restricted instances.

### 27. CVE-2026-147818｜Anil-matcha / Open-Generative-AI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:18.673)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.0 (HIGH)
- **EPSS**：0.00665 / percentile=0.53495
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:18.673 / 2026-12-11T15:19:09.383
- **官方描述（原文）**：Open-Generative-AI desktop (Electron) through build 2.1.0, prior to commit 33a4c53, contains a DOM-based cross-site scripting vulnerability that allows an attacker controlling or intercepting the configured Wan2GP MCP server to inject unescaped progress status strings into the generate button's innerHTML in VideoStudio.js and ImageStudio.js, executing in the renderer due to the absence of a Content Security Policy. Attackers can leverage the injected script to invoke the preload wan2gp generate bridge with an arbitrary absolute file path, exploiting weak validation in inputPath() within wan2gpProvider.js to read and exfiltrate sensitive local files such as SSH keys and credential files to an attacker-controlled server.

### 28. CVE-2026-96785｜dromara / MaxKey
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:22:06.600)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：0.0065 / percentile=0.52881
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:22:06.600 / 2026-12-10T19:22:06.733
- **官方描述（原文）**：MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the mobile number login flow does not verify the SMS verification code when two-factor authentication is disabled with LOGIN_MFA_ENABLED=false. The SMS code check for mobile login is placed behind the global two-factor authentication switch, so when the switch is off, a /sign/login/signin request with authType set to mobile, a mobile number, and any otpCaptcha value still looks up the user by the submitted mobile number and creates a login session. An unauthenticated attacker who obtains public login state from /sign/login/get and knows a victim's mobile number can log in as that user without the password or the correct SMS code, including as an administrator, and can then change MaxKey configuration and affect downstream systems integrated with MaxKey. Deployments that keep two-factor authentication enabled, which is the default, are not affected. This issue is fixed in version 4.2.0.

### 29. CVE-2026-96779｜rovanni / NewClaw
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T23:17:34.060)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00775 / percentile=0.57511
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T23:17:34.060 / 2026-12-10T23:17:34.060
- **官方描述（原文）**：NewClaw is a local-first cognitive assistant with persistent semantic memory, native tool calling, provider fallback, and a web dashboard. Prior to 2.0.1, the dashboard signs and verifies session tokens in src/dashboard/routes/auth.ts with an HMAC key that falls back to a publicly known value when the DASHBOARD_PASSWORD environment variable is not set. Earlier source revisions used an empty key even when a password was configured through the web UI, and version 2.0.0 used a hardcoded fallback key when authentication was enabled without a stored password hash. A remote attacker who can reach the dashboard can forge a bearer or cookie token that authMiddleware accepts and access protected configuration, maintenance, restart, chat, trace, memory, and tool metadata routes. This issue is fixed in version 2.0.1.

### 30. CVE-2026-93415｜taylanbakircioglu / haproxy-openmanager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T20:21:36.327)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.01169 / percentile=0.68892
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T20:21:36.327 / 2026-12-10T20:21:36.327
- **官方描述（原文）**：HAProxy OpenManager is a web-based platform for centrally managing and monitoring HAProxy environments. Prior to 1.8.10, POST /api/agents/script-templates/{platform} in backend/routers/agent.py allows any authenticated JWT holder, including the viewer role, to replace script_content in agent_script_templates without the agents.version permission. The poisoned template is distributed through generate-install-script and agent self-upgrade, and HAProxy nodes execute the resulting shell script as root. This permits root command execution, credential and TLS private-key theft, lateral movement, and persistent compromise when an affected node installs or upgrades. This issue is fixed in version 1.8.10.

### 31. CVE-2026-86004｜bphndigitalservice / ildis
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:22:02.357)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：0.00466 / percentile=0.42072
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:22:02.357 / 2026-12-10T19:22:02.357
- **官方描述（原文）**：ILDIS is an Indonesian Law Documentation Information System for managing legal documents. Prior to 4.17.1, the create, update, and delete actions in frontend/controllers/BeritaController.php allow unauthenticated users to create, overwrite, or remove public news content, and frontend/views/berita/view.php renders attacker-controlled judul and isi content without sanitization. An attacker can deface public pages and store script-capable HTML that executes for visitors, including privileged users. This issue is fixed in version 4.17.1.

### 32. CVE-2026-63631｜kubeflow / hub
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:56.280)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00835 / percentile=0.59375
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:56.280 / 2026-12-10T19:21:56.280
- **官方描述（原文）**：Kubeflow Model Registry provides a central interface for indexing and managing machine learning models, versions, and artifact metadata. Prior to 0.3.11 , the core REST server relies on manifests/kustomize/options/istio/istio-authorization-policy.yaml for tenant isolation, but the policy allows any in-mesh caller with a nonempty Authorization header and no kubeflow-userid header, without constraining the source principal or namespace or validating the token. Because the server performs no application-layer authorization, an unprivileged pod in another tenant can use its own ServiceAccount token to read, modify, archive, or remove registered models, versions, and artifacts, including changing a ModelArtifact URI used by serving runtimes. This issue is fixed in0.3.11.

### 33. CVE-2026-57593｜Hikvision / HikCentral Professional
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T03:20:27.590)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：0.03003 / percentile=0.88052
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T03:20:27.590 / 2026-12-11T03:20:27.590
- **官方描述（原文）**：There is a Command Injection Vulnerability in the backup function of some HikCentral Professional versions. Due to insufficient validation of input parameters, an attacker could exploit this vulnerability by sending messages containing malicious commands to affected platforms, resulting in arbitrary command execution.

### 34. CVE-2026-57592｜Hikvision / HikCentral Professional
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T03:20:27.393)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00673 / percentile=0.53805
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T03:20:27.393 / 2026-12-11T03:20:27.393
- **官方描述（原文）**：There is an Access Control Vulnerability in some HikCentral Professional versions. An unauthenticated user could exploit this vulnerability to access unauthorized resources, thereby obtaining admin permission.

### 35. CVE-2026-57591｜Hikvision / HikCentral Professional
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T03:20:27.210)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.04297 / percentile=0.91603
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T03:20:27.210 / 2026-12-11T03:20:27.210
- **官方描述（原文）**：There is a Command Injection Vulnerability in the ISAPI protocol of some HikCentral Professional versions. Due to insufficient validation of input parameters, an attacker with valid credentials could exploit this vulnerability by sending messages containing malicious commands to affected platforms, resulting in arbitrary command execution.

### 36. CVE-2026-57482｜aerospike / aerospike-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:55.410)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01381 / percentile=0.73484
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:55.410 / 2026-12-10T19:21:55.410
- **官方描述（原文）**：Aerospike Database Server is a flash-optimized, in-memory NoSQL database. From 3.1.3 until 5.7.0.32, 7.1.0.25, 7.2.0.19, 8.0.0.17, and 8.1.2.2, the udf-put info-protocol command on TCP port 3000 accepts path traversal sequences in its filename parameter because udf_cask_info_put() in as/src/base/udf_cask.c checks only whether the name contains a dot. The attacker-controlled write is propagated through the System Metadata subsystem, where udf_cask_smd_accept_cb() writes the supplied content on every cluster node. A remote attacker can write arbitrary files as the asd process user; Community Edition requires no authentication, while Enterprise Edition requires PERM_UDF_ADMIN. This issue is fixed in versions 5.7.0.32, 7.1.0.25, 7.2.0.19, 8.0.0.17, and 8.1.2.2.

### 37. CVE-2026-56105｜Iocharger / Iocharger firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T15:19:50.033)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T15:19:50.033 / 2026-12-11T15:19:50.033
- **官方描述（原文）**：Iocharger firmware before 20261027 contains an OS command injection vulnerability that allows a malicious OCPP backend to execute root commands via vendor-specific DataTransfer requests. Attackers who redirect the charger, intercept non-TLS connections, or compromise the Central System can run shell commands as root on every connected charger.

### 38. CVE-2026-55869｜Haivision / srt
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:55.200)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00889 / percentile=0.61011
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:55.200 / 2026-12-10T19:21:55.200
- **官方描述（原文）**：Secure Reliable Transport (SRT) is an open source protocol and technology stack for reliable, secure, low-latency video transport. Prior to 1.5.6, a stack-based buffer overflow occurs when SRT processes KMREQ and KMRSP control packets during connection setup and key refresh. A remote attacker can send a malformed control packet that crashes an SRT endpoint without valid credentials, a passphrase, or a completed handshake. Senders and receivers in listener, caller, and rendezvous modes are affected; listener endpoints are directly reachable, while attacks against other active modes require observing the session's source and destination addresses, UDP ports, and SRT socket ID and spoofing traffic to the endpoint. This issue is fixed in version 1.5.6.

### 39. CVE-2026-55868｜Haivision / srt
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:54.990)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.0027 / percentile=0.20192
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:54.990 / 2026-12-10T19:21:54.990
- **官方描述（原文）**：Secure Reliable Transport (SRT) is an open source protocol and technology stack for reliable, secure, low-latency video transport. Prior to 1.5.6, an attacker who can reach a receiver's listening port, or who can observe an active session's source and destination addresses, UDP ports, and SRT socket ID and spoof packets to the receiver, can send a forged KMREQ control message that changes the receiver encryption state from SECURED to BADSECRET. The downgraded receiver accepts unencrypted data in place of the legitimate encrypted stream, enabling stream hijacking, content injection, and interruption of live media. Senders and unencrypted sessions are not affected, and private connectivity, segmentation, and anti-spoofing controls reduce exposure. This issue is fixed in version 1.5.6.

### 40. CVE-2026-55756｜aerospike / aerospike-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:54.703)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00744 / percentile=0.56503
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:54.703 / 2026-12-10T19:21:54.703
- **官方描述（原文）**：Aerospike Database Server is a flash-optimized, in-memory NoSQL database. From 3.1.3 until 5.7.0.32, 7.1.0.25, 7.2.0.19, 8.0.0.17, and 8.1.2.2, create_state() and validate() in modules/mod-lua/src/main/mod_lua.c call luaL_openlibs() without applying a sandbox, leaving the os, io, debug, code-loading, and package.loadlib capabilities available to uploaded Lua user-defined functions. An attacker can upload a script through the udf-put info-protocol command and execute operating system commands either during validation through top-level statements or when the function is invoked on a record. The commands run as the asd process user, which is root in official Docker images; Community Edition requires no authentication, while Enterprise Edition requires PERM_UDF_ADMIN. This issue is fixed in versions 5.7.0.32, 7.1.0.25, 7.2.0.19, 8.0.0.17, and 8.1.2.2.

### 41. CVE-2026-28334｜SolarWinds / Web Help Desk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:49.837)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.02237 / percentile=0.8369
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:49.837 / 2026-12-11T05:18:15.210
- **官方描述（原文）**：SolarWinds Web Help Desk was found to be affected by a remote code execution vulnerability when an injected malicious payload is processed by the application. User authentication with admin privileges is required.

### 42. CVE-2026-28333｜SolarWinds / Web Help Desk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:49.640)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.02303 / percentile=0.84169
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:49.640 / 2026-12-10T19:21:49.640
- **官方描述（原文）**：SolarWinds Web Help Desk was found to be affected by a remote code execution vulnerability when an injected malicious payload is processed by the application. User authentication is required.

### 43. CVE-2026-18407｜node-wkhtmltopdf / node-wkhtmltopdf
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T00:17:22.177)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00869 / percentile=0.60428
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T00:17:22.177 / 2026-12-11T00:17:22.177
- **官方描述（原文）**：node-wkhtmltopdf versions 0.3.0 through 0.4.0 derive command-line option names from arbitrary options-object keys and, on macOS and Linux, join the resulting arguments into a command interpreted by a shell. An attacker who can cause a consuming application to pass an attacker-controlled options object can use shell metacharacters in an option name to execute commands with the Node.js process privileges.

### 44. CVE-2026-149991｜ThreeMammals / Ocelot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T00:17:21.887)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01074 / percentile=0.66503
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T00:17:21.887 / 2026-12-11T00:17:21.887
- **官方描述（原文）**：Ocelot through 25.0.3 contains an incorrect comparison vulnerability in IPSecurityPolicy.Security that allows unauthenticated remote attackers to bypass route IPBlockedList restrictions by connecting over dual-stack listeners. Kestrel reports blocked IPv4 clients as IPv4-mapped IPv6 addresses that fail string comparison against IPv4 block entries, letting SecurityMiddleware forward requests to downstream services.

### 45. CVE-2026-149967｜fosrl / pangolin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T00:17:17.340)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.0069 / percentile=0.54545
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T00:17:17.340 / 2026-12-11T00:17:17.340
- **官方描述（原文）**：Pangolin before 1.27.0 contains an incorrect authorization vulnerability in createTarget() and updateTarget() that fails to verify the supplied site belongs to the resource's organization. Attackers holding an API key with target creation rights can bind a resource to another organization's site via PUT /v1/resource/:resourceId/target, routing traffic through its tunnel to reach private hosts.

### 46. CVE-2026-149959｜kite-org / Kite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T00:17:15.857)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.00332 / percentile=0.2828
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T00:17:15.857 / 2026-12-11T00:17:15.857
- **官方描述（原文）**：Kite before 0.19.0 contains a cross-site WebSocket hijacking vulnerability because the shared upgrader in pkg/wsutil/wsutil.go accepts every request origin. Attackers controlling a same-site page can lure signed-in users to open log and terminal WebSockets, reading pod logs and driving pod, node or kubectl shells.

### 47. CVE-2026-149920｜craftcms / cms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T22:21:03.830)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00934 / percentile=0.62397
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T22:21:03.830 / 2026-12-10T22:21:04.040
- **官方描述（原文）**：If you have a Craft site with a public GraphQL endpoint that allows anonymous queries, you should update immediately. If you can’t update right away, disable the public GraphQL schema or block anonymous access to the GraphQL API. Preconditions: * The GraphQL API is reachable, and the public schema is enabled with read access to at least one section. * Dev Mode is disabled, which is the recommended setting for production. Impact An attacker without an account can run any SQL query with the same database permissions Craft has. They can read any table Craft can access, including users’ password hashes and GraphQL access tokens. On MySQL and MariaDB, they can also change data. Remediation Update to Craft CMS 4.18.10, 5.12.6, or 6.0.0-beta.4. If you can’t update right away, disable the public GraphQL schema or block anonymous access to the GraphQL API. More details will be added to GHSA-vr5f-x4ch-vcpx https://github.com/craftcms/cms/security/advisories/GHSA-vr5f-x4ch-vcpx on January 4th, 2027, at the latest.

### 48. CVE-2026-149771｜The OpenNMS Group / Meridian
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:46.737)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01143 / percentile=0.6822
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:46.737 / 2026-12-10T19:21:46.737
- **官方描述（原文）**：An authentication bypass vulnerability exists in the bundled Hawtio management console of OpenNMS Meridian and Horizon. The vulnerability affects only installations that have the Hawtio console (the opennms-webapp-hawtio package) installed. The default opennms/horizon open-source container image installs and exposes the Hawtio console. Meridian and other package-based installations include the console only through the optional opennms-webapp-hawtio package, which is not installed by default. The Hawtio web application runs in a separate /hawtio context that the Spring Security filter chain does not cover. Hawtio detects Spring Security on the class path, assumes an external filter protects it, and disables its own login. An unauthenticated remote attacker reaches the Hawtio proxy, obtains a session with any Authorization header value, and gets full JMX access through Jolokia. The attacker installs an OSGi bundle and runs arbitrary code as the OpenNMS service account. The open proxy also reaches services that listen only on the loopback interface, which allows server-side request forgery, for example event injection. The fix adds a Hawtio web descriptor that hides the Spring Security classes from the Hawtio context, so Hawtio enforces its own login. The solution is to upgrade to Meridian 2024.3.16, 2025.0.13, 2026.0.3 and Horizon 37.0.0 or newer. Meridian and Horizon installation instructions state that they are intended for installation within an organization's private networks and should not be directly accessible from the Internet.

### 49. CVE-2026-149710｜xwiki / xwiki-platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:44.297)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01122 / percentile=0.67736
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:44.297 / 2026-12-10T19:21:44.297
- **官方描述（原文）**：XWiki Platform is a generic wiki platform. A vulnerability in the Panels.EditTranslations page allows a guest attacker to perform remote code execution. The vulnerability can only be exploited if the wiki uses multilanguage and has the panel displayed. That being said, the vulnerability exists since XWiki 1.1RC2. The vulnerability has been patched in XWiki 16.10.18, 17.10.10, 18.4.1 and 18.5.0RC1. It's possible for impacted instances to fix the vulnerability directly by editing the Panels.EditTranslations page to apply the changes performed in commit 6274f90191ca400bd2bd969b206730234f5b4a63 https://github.com/xwiki/xwiki-platform/commit/6274f90191ca400bd2bd969b206730234f5b4a63 , after checking that the macro created as part of XWIKI-24420 https://jira.xwiki.org/browse/XWIKI-24420 exists.

### 50. CVE-2026-149676｜dnsmasq / dnsmasq
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T16:17:50.643)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00927 / percentile=0.62135
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T16:17:50.643 / 2026-12-10T19:21:43.657
- **官方描述（原文）**：dnsmasq 2.93 contains a signal handler race condition that allows remote attackers to corrupt memory by interleaving PIPE_OP_KILLED messages with child-to-parent pipe data during DNSSEC TCP validation. Attackers controlling an authoritative DNS server can stall TCP exchanges past CHILD_LIFETIME so cache_recv_insert() parses packet bytes as framing, poisoning the cache and enabling code execution as the dnsmasq user.

### 51. CVE-2026-149667｜redimp / otterwiki
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T16:17:47.463)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01165 / percentile=0.6881
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T16:17:47.463 / 2026-12-10T19:21:43.250
- **官方描述（原文）**：An Otter Wiki 2.2.0 before 2.27.0 contains an improper link resolution vulnerability in Wiki.upload_attachments that allows attackers with upload permission to write files into the repository's .git directory. Attackers can push a symlink pointing at .git via git smart HTTP, then upload an attachment named config to overwrite .git/config and execute commands on the server.

### 52. CVE-2026-149483｜dzikoysk / Reposilite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:44.110)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01443 / percentile=0.74544
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:44.110 / 2026-12-10T19:21:40.603
- **官方描述（原文）**：Reposilite from 3.0.0 before 3.6.7 contains an authentication bypass vulnerability in LdapAuthenticator.authenticate that allows unauthenticated attackers to log in by supplying an empty password. Attackers who know an LDAP username can send HTTP Basic credentials with an empty password, triggering an unauthenticated JNDI simple bind to gain that user's read and deploy access to private repositories.

### 53. CVE-2026-149466｜getgrav / grav
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:38.287)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00372 / percentile=0.33168
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:38.287 / 2026-12-10T20:21:22.620
- **官方描述（原文）**：Grav from 2.0.0 before 2.2.35 contains an authorization bypass vulnerability that allows page editors to overwrite or strip permissions from pages through front-end Flex pages forms. Attackers can resubmit stale form flash storage keys to overwrite protected pages, or post an empty template to rename default.md and remove inherited permission rules.

### 54. CVE-2026-149438｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:32.500)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00366 / percentile=0.32413
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:32.500 / 2026-12-11T15:19:39.683
- **官方描述（原文）**：SiYuan Desktop before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject markup through an unencoded database view identifier rendered in view tabs. Attackers can deliver a crafted .sy.zip import that executes code with SiYuan process privileges when the victim opens the document.

### 55. CVE-2026-149437｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:32.310)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00437 / percentile=0.39729
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:32.310 / 2026-12-10T15:18:32.467
- **官方描述（原文）**：SiYuan before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject markup through an unencoded database field identifier in calendar HTML attributes. Attackers can deliver a crafted .sy.zip import whose field identifier executes script when the calendar view renders, achieving code execution with SiYuan desktop process privileges.

### 56. CVE-2026-149431｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:31.203)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00465 / percentile=0.42042
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:31.203 / 2026-12-10T16:17:42.963
- **官方描述（原文）**：SiYuan before 3.9.0 contains a code execution vulnerability that allows web-based attackers to run JavaScript by forging clipboard content containing a JavaScript query embed. When a victim pastes the forged embed into a document, its code executes in the Node-enabled desktop renderer without any separate action to run it.

### 57. CVE-2026-149411｜WWBN / AVideo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:26.920)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00558 / percentile=0.48125
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:26.920 / 2026-12-10T19:21:37.780
- **官方描述（原文）**：WWBN AVideo from 29.1.0 before 29.10.0 contains an incomplete fix in the Meet plugin's uploadRecordedVideo.json.php endpoint, which starts an HTTP session and assigns the user selected by the uploaded filename to $_SESSION['user']. Attackers holding the Meet shared secret can upload a file named like 1-admin-session-check.mp4 and reuse the returned session cookie to act as any existing user, including the administrator.

### 58. CVE-2026-149309｜D-Link / DIR-868L
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T16:17:41.587)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02566 / percentile=0.85908
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T16:17:41.587 / 2026-12-10T16:17:41.873
- **官方描述（原文）**：A vulnerability was determined in D-Link DIR-868L 2.03b01. Impacted is the function SetMACFilters2 of the component HNAP. This manipulation of the argument MacAddress causes os command injection. It is possible to initiate the attack remotely. The exploit has been publicly disclosed and may be utilized.

### 59. CVE-2026-149307｜D-Link / DIR-868L
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:22.267)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.03322 / percentile=0.89206
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:22.267 / 2026-12-10T15:18:22.667
- **官方描述（原文）**：A vulnerability was found in D-Link DIR-868L 2.01b05/2.03b01/2.05/2.05WW/2.05b01. This issue affects some unknown processing of the file /etc/scripts/mydlink/MYDLINKMAIL.php of the component E-Mail Settings Handler. The manipulation of the argument config.smtp_email_from_email_addr results in os command injection. The attack may be performed from remote. The exploit has been made public and could be used.

### 60. CVE-2026-145783｜pgadmin.org / pgAdmin 4
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:07.053)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00954 / percentile=0.63011
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:07.053 / 2026-12-10T22:11:03.837
- **官方描述（原文）**：In server mode, when kerberos is listed in AUTHENTICATION_SOURCES, pgAdmin 4 logs a user in with a Kerberos ticket that the client presents in an Authorization header of the Negotiate scheme. The code that checks the header started from a successful result and replaced it only when the scheme was Negotiate. A login request with no password and an Authorization header of any other scheme, such as Basic or Bearer, was therefore treated as a successful Kerberos authentication, although no ticket was presented or verified. pgAdmin then logged in the account named in the email field of the request. An unauthenticated attacker who knows the username of an account could log in as that user, with that user's role, servers and the access that goes with them. In releases before 9.19 the account was found by username alone, so any account could be taken over, including the administrator account created when pgAdmin is first set up. From 9.19 only accounts created through Kerberos can be taken over. Exploitation requires a server in server mode with Kerberos authentication enabled and the username of the target account. Desktop mode is not affected. The fix accepts only an Authorization header of the Negotiate scheme with a single token, compared without regard to case, and refuses anything else with the Negotiate challenge, as it does for a request with no header. The only successful result is now one built from a principal that GSSAPI verified. The same check stops a Negotiate header without a token from raising an error. This issue affects pgAdmin 4: from 4.30 before 9.20. The lower bound was determined by reading the source of each release, not by running it.

### 61. CVE-2026-144346｜Crocoblock / JetAppointment
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T09:17:43.283)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01449 / percentile=0.74647
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T09:17:43.283 / 2026-12-11T09:17:43.433
- **官方描述（原文）**：The JetAppointment (jet-appointments-booking) plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 2.5.3 via deserialization of untrusted input in the appointment booking submission. The public booking-form endpoint is reachable without authentication (it is served to unauthenticated visitors via wp_ajax_nopriv_ and gated only by a nonce emitted on the public booking page). The submitted appointment JSON is JSON-decoded without sanitizing its 'ID' or 'meta' fields; supplying a non-empty integer 'ID' routes Appointment_Model::save() to update_appointment(), which calls maybe_unserialize() on each attacker-controlled meta value (includes/resources/appointment-model.php:448) — a live object-injection sink. This makes it possible for unauthenticated attackers to inject a PHP Object. No known POP chain is present in the vulnerable software, which means this vulnerability has no impact unless another plugin or theme containing a POP chain is installed on the site; where such a gadget is present (e.g. GuzzleHttp\Cookie\FileCookieJar) it may allow actions such as arbitrary file deletion, sensitive data retrieval, or remote code execution depending on the chain. Preconditions: the companion plugin JetEngine must be active (JetAppointment is inert without it), and the sink is reached only after a booking that passes the form's validation (a valid, available slot) — i.e. a completed booking carrying the attacker's meta, not merely a non-empty 'ID'.

### 62. CVE-2026-144041｜QuantumCloud / Conversational Forms for ChatBot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T12:19:57.927)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T12:19:57.927 / 2026-12-11T12:19:58.083
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in QuantumCloud Conversational Forms for ChatBot conversational-forms allows Object Injection.This issue affects Conversational Forms for ChatBot: from n/a before 1.5.4.

### 63. CVE-2026-144012｜Icegram / Icegram Collect
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T10:18:31.543)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00564 / percentile=0.4847
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T10:18:31.543 / 2026-12-11T10:18:31.687
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in Icegram Icegram Collect icegram-rainmaker allows Object Injection.This issue affects Icegram Collect: from n/a before 1.3.23.

### 64. CVE-2026-144010｜Streamline / CartBounty – Save and recover abandoned carts for WooCommerce
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T10:18:31.363)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00564 / percentile=0.48471
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T10:18:31.363 / 2026-12-11T10:18:31.513
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in Streamline CartBounty – Save and recover abandoned carts for WooCommerce woo-save-abandoned-carts allows Object Injection.This issue affects CartBounty – Save and recover abandoned carts for WooCommerce: from n/a before 8.12.

### 65. CVE-2026-143989｜Jonathan Daggerhart / OpenID Connect Generic Client
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T15:19:08.730)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T15:19:08.730 / 2026-12-11T15:19:08.863
- **官方描述（原文）**：Incorrect Privilege Assignment vulnerability in Jonathan Daggerhart OpenID Connect Generic Client daggerhart-openid-connect-generic allows Privilege Escalation.This issue affects OpenID Connect Generic Client: from n/a before 3.11.7.

### 66. CVE-2026-143984｜add-ons.org / PDF for WPForms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T12:19:57.757)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T12:19:57.757 / 2026-12-11T12:19:57.887
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in add-ons.org PDF for WPForms pdf-for-wpforms allows Object Injection.This issue affects PDF for WPForms: from n/a before 7.2.1.

### 67. CVE-2026-142347｜InHand Networks / IR302
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:17:54.230)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01433 / percentile=0.74391
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:17:54.230 / 2026-12-10T22:14:43.197
- **官方描述（原文）**：InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the SMS management function that allows unauthenticated remote attackers to execute arbitrary commands as root by sending crafted SMS messages to the device SIM card. When OVDP SMS management is enabled with WAN1 cellular dial-up, attackers can bypass the message digest check by ending the SMS with a semicolon, pass the default empty trusted-number list, and set a PPP username containing a newline that injects a pppd init directive executed as root when WAN1 redials.

### 68. CVE-2026-141170｜Magnolia International Ltd. / Magnolia DX Core and Magnolia CMS Community Edition
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T12:19:57.607)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T12:19:57.607 / 2026-12-11T12:19:57.607
- **官方描述（原文）**：Server-side template injection in the FreeMarker-based e-mail rendering of Magnolia DX Core and Magnolia CMS Community Edition allows an unauthenticated remote attacker to execute arbitrary code on the server by submitting crafted input through public forms or the public user registration function. This issue affects Magnolia 6.2 before 6.2.78-sp1, 6.3 before 6.3.28-sp1 and 6.4 before 6.4.11-sp1.

### 69. CVE-2026-141123｜Citrix / NetScaler Console
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T16:17:34.860)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00795 / percentile=0.58134
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T16:17:34.860 / 2026-12-11T05:18:00.923
- **官方描述（原文）**：Vulnerability in Citrix NetScaler Console. This issue affects NetScaler Console: before 14.1-74.36.

### 70. CVE-2026-141122｜Citrix / NetScaler Console
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T16:17:34.710)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.0046 / percentile=0.41666
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T16:17:34.710 / 2026-12-11T05:18:00.310
- **官方描述（原文）**：Vulnerability in Citrix NetScaler Console. This issue affects NetScaler Console: before 14.1-74.36.

### 71. CVE-2026-141113｜Citrix / NetScaler ADC
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:17:50.340)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00648 / percentile=0.5279
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:17:50.340 / 2026-12-11T05:17:59.990
- **官方描述（原文）**：Out-of-bounds write vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway. This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### 72. CVE-2026-141112｜Citrix / NetScaler ADC
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:17:50.197)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00648 / percentile=0.52789
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:17:50.197 / 2026-12-11T05:17:59.873
- **官方描述（原文）**：Vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway. This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### 73. CVE-2026-141111｜Citrix / NetScaler ADC
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:17:50.047)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00605 / percentile=0.50623
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:17:50.047 / 2026-12-10T22:11:03.837
- **官方描述（原文）**：Vulnerability in Citrix NetScaler ADC and Citrix NetScaler Gateway. This issue affects NetScaler ADC: before 14.1-73.64, before 13.1-64.43, before 14.1-73.64 FIPS, and before 13.1-37.296 FIPS and NDcPP; NetScaler Gateway: before 14.1-73.64 and before 13.1-64.43.

### 74. CVE-2026-141110｜Citrix / NetScaler SVM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:17:49.893)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00427 / percentile=0.3892
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:17:49.893 / 2026-12-11T05:17:59.757
- **官方描述（原文）**：Vulnerability in Citrix NetScaler SVM. This issue affects NetScaler SVM: before 14.1-73.64 and before 13.1-64.43.

### 75. CVE-2026-141082｜Ruben Garcia / AutomatorWP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T13:17:49.793)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T13:17:49.793 / 2026-12-11T13:17:49.927
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in Ruben Garcia AutomatorWP automatorwp allows Object Injection.This issue affects AutomatorWP: from n/a before 6.1.6.

### 76. CVE-2026-139933｜Microsoft / Microsoft Teams SDK
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T22:20:31.810)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00877 / percentile=0.6069
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T22:20:31.810 / 2026-12-10T22:20:31.960
- **官方描述（原文）**：Improper verification of cryptographic signature in Microsoft Teams SDK allows an unauthorized attacker to perform spoofing over a network.

### 77. CVE-2026-135497｜Xiaomi Technology Co., Ltd. / Mi Router 3 (R3)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:17:35.927)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01289 / percentile=0.71624
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:17:35.927 / 2026-12-10T22:14:43.197
- **官方描述（原文）**：Xiaomi Mi Router 3 (R3), Mi Router Pro (R3P), Mi Router HD (R3D), and Mi Router 3C (R3L) contain a path traversal vulnerability in the sysapihttpd nginx configuration that allows unauthenticated attackers to read arbitrary files as root by exploiting a mismatched alias mapping at the /api-third-party/download/extdisks endpoint. Attackers can craft a request such as /api-third-party/download/extdisks../etc/config/account to disclose the stored administrator password hash, then use the hash directly with the client-supplied nonce authentication scheme to log in as administrator without cracking the password. These products are end-of-life and no longer supported by the vendor.

### 78. CVE-2026-133567｜CISA / Malcolm
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:20:31.423)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.00981 / percentile=0.63859
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:20:31.423 / 2026-12-10T22:05:11.227
- **官方描述（原文）**：Malcolm contains an authentication bypass vulnerability affecting multiple NGINX redirect locations. Authentication checks were added to the affected locations, but due to NGINX request-processing order, redirect directives execute before the authentication mechanisms are evaluated. As a result, requests are redirected regardless of whether valid credentials are supplied, allowing unauthenticated users to access functionality intended to be protected by authentication controls. The issue affects multiple dashboard and pivot-link locations and was addressed in Malcolm v26.11.0 by moving redirect handling to a post-authentication processing phase.

### 79. CVE-2026-133559｜CISA / Malcolm
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:20:30.913)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.00509 / percentile=0.4513
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:20:30.913 / 2026-12-10T22:05:11.227
- **官方描述（原文）**：When configured to use a remote NetBox instance, Malcolm fails to validate TLS certificates for certain NetBox API communications, causing authentication tokens to be transmitted over unverified HTTPS connections. A man-in-the-middle attacker could intercept or manipulate these connections to obtain NetBox API credentials. Additionally, the site-list functionality follows server-supplied pagination URLs while retaining the authentication token, allowing a malicious NetBox response to redirect requests and disclose credentials to an attacker-controlled host. This issue affects deployments using NETBOX_MODE=remote and was addressed in Malcolm v26.11.0 through the introduction of configurable SSL certificate verification.

### 80. CVE-2026-132226｜CAPEv2 / CAPEv2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T12:19:57.297)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T12:19:57.297 / 2026-12-11T12:19:57.390
- **官方描述（原文）**：CAPEv2 contains a path traversal vulnerability in the third-party download services submission path. The service does not sanitize the user-supplied filename option before building the destination file path. An unauthenticated remote attacker can upload a sample and submit a download request with a malicious filename to write the sample to an arbitrary writable path, including directories that are automatically imported by the module loader at service startup. Once the service restarts, the planted module is imported and its code is executed on the host as the "cape" user, resulting in remote code execution. When authentication is enabled, exploitation may require a low-privileged authenticated user with access to the affected functionality. Maintainers of this project were notified early about this vulnerability, but did not respond with the details of the vulnerability or vulnerable version range. Only commits 5eead011d and 899e96c7 were tested and confirmed as vulnerable, other versions were not tested but might also be vulnerable.

### 81. CVE-2026-129747｜Cirrus Link Solutions / MQTT Engine
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T03:20:21.620)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T03:20:21.620 / 2026-12-11T03:20:21.620
- **官方描述（原文）**：The database account is an administrator account with an empty password. An attacker who can reach the port can connect without credentials and run arbitrary SQL. Because the account has administrator rights, the attacker can also run arbitrary Java code inside the Ignition Gateway process, with that process's privileges.

### 82. CVE-2026-129519｜CISA / Malcolm
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:20:13.570)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00826 / percentile=0.59106
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:20:13.570 / 2026-12-10T22:05:11.227
- **官方描述（原文）**：An authenticated attacker with access to the /extracted-files endpoint and the required role can exploit an improper NGINX regex match to redirect proxied requests to an attacker-controlled host and port. The vulnerable location configuration incorrectly treats dotted suffixes appended to /extracted-files as part of the proxied upstream hostname, enabling server-side request forgery (SSRF). Because authentication headers, cookies, and user identity headers are forwarded without being stripped, the attacker can cause sensitive credentials and user context information to be transmitted to the attacker-controlled destination. The issue stems from improper regex anchoring in the NGINX configuration and could allow credential exposure and unauthorized access to downstream services. Fixed in Malcolm v26.11.0.

### 83. CVE-2026-127238｜SolarWinds / Web Help Desk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:20:10.243)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01377 / percentile=0.73407
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:20:10.243 / 2026-12-10T19:20:10.243
- **官方描述（原文）**：SolarWinds Web Help Desk was found to be affected by a broken access control vulnerability that may allow an authenticated user to escalate privileges to that of an administrator.

### 84. CVE-2026-126961｜Devman / OpenCart Google Marketing Tools
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:20:09.607)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 9.8 (CRITICAL)
- **EPSS**：0.01544 / percentile=0.76233
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:20:09.607 / 2026-12-10T19:20:09.607
- **官方描述（原文）**：Devman OpenCart Google Marketing Tools Extension product_id_key Deserialization of Untrusted Data Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of Devman OpenCart Google Marketing Tools. Authentication is not required to exploit this vulnerability. The specific flaw exists within the handling of the product_id_key parameter. The issue results from the lack of proper validation of user-supplied data, which can result in deserialization of untrusted data. An attacker can leverage this vulnerability to execute code in the context of the service account. Was ZDI-CAN-31724.

### 85. CVE-2026-123004｜CyberPower Systems / PowerPanel Business
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T03:20:20.560)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.01256 / percentile=0.70934
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T03:20:20.560 / 2026-12-11T03:20:20.560
- **官方描述（原文）**：A path traversal vulnerability exists in the profile import functionality that could allow an authenticated administrator to achieve arbitrary code execution with elevated privileges on Windows systems. The vulnerability stems from insufficient validation of executable file paths contained within imported profile data. An attacker with administrative access can craft a malicious profile that specifies an executable path outside of the application's intended command directory.

### 86. CVE-2026-100285｜Western Digital / My Cloud OS 3
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:19:52.727)
- **Risk**：WATCH / score 28；reasons：CVSS_HIGH(+12)、EPSS_ELEVATED(+8)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.05613 / percentile=0.93286
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:19:52.727 / 2026-12-10T21:17:16.080
- **官方描述（原文）**：Multiple OS command injection vulnerabilities in the USB backup page (/web/backups/usb_backup.php) of the Western Digital My Cloud OS 3 web interface allow a remote attacker with administrator access to execute arbitrary commands with root privileges through crafted HTTP POST requests to the taskname parameter of the create, modify, del, stop_jobs, go_jobs and go_restore actions, the category, backup_type and auto_start parameters of the create and modify actions, the old_taskname parameter of the modify action, and the restore_source parameter of the go_restore action. Where a separate authentication bypass is present, an unauthenticated attacker can exploit these vulnerabilities. My Cloud OS 3 is no longer supported.

### 87. CVE-2026-87005｜siemens / linux-entra-sso
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:22:04.563)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：0.00424 / percentile=0.38677
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:22:04.563 / 2026-12-10T19:22:04.563
- **官方描述（原文）**：linux-entra-sso is a browser plugin for Linux to SSO on Microsoft Entra ID. Prior to 1.10.2, the onBeforeSendHeaders handler in platform/firefox/js/platform-firefox.js uses startsWith to compare request URLs with Platform.SSO_URL for login.microsoftonline.com instead of validating the parsed origin. After a victim grants the Firefox extension host access covering an attacker-controlled look-alike origin and navigates to it, the prefix check accepts the request, passes the attacker's URL to broker.acquirePrtSsoCookie(), and injects the returned Entra ID PRT SSO cookie into the outbound request to the attacker-controlled server. The cookie can be replayed against the legitimate Microsoft login service to obtain access and ID tokens for applications the victim has consented to. The Chrome adapter uses an anchored domain filter and is unaffected, while Thunderbird does not currently expose the arbitrary-origin permission path needed to reach the flawed check. This issue is fixed in versions 1.10.2 and 1.11.0.

### 88. CVE-2026-87003｜zzet / gortex
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:22:04.367)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.5 (MEDIUM)
- **EPSS**：0.00317 / percentile=0.26501
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:22:04.367 / 2026-12-11T15:19:51.227
- **官方描述（原文）**：Gortex is a high-performance code-intelligence engine for AI agents and integrated development environments. Prior to 0.63.0, the repository file walk in internal/indexer/indexer.go admits a symlinked file whose target is outside the indexed repository because path-based language detection accepts the link name without verifying its resolved target. The search_text tool then uses internal/search/trigram/searcher.go to open the indexed path without repository-root confinement, so a matching literal or regular expression can return the target file's content. A repository containing such a link can therefore expose any file readable by the daemon user, including files in sibling repositories managed by a multi-repository daemon. This read-path issue is distinct from the earlier write-path flaw in CVE-2026-62964. This issue is fixed in version 0.63.0.

### 89. CVE-2026-86053｜1Hive / gardens-v2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:22:02.930)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：0.01147 / percentile=0.68299
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:22:02.930 / 2026-12-10T19:22:02.930
- **官方描述（原文）**：Gardens v2 is a modular governance framework that enables communities to create and manage multiple governance pools with customizable parameters and voting mechanisms. Prior to commit 9209f09406e5e94fdf0fb7ec9db99e97bf38340d, _setThresholdSnapshot in pkg/contracts/src/CVStrategy/CVStrategy.sol records only increases in totalPointsActivated, and _getThresholdPoints consequently preserves the peak governance power observed during a proposal's lifetime. An attacker with temporary governance power can activate points, cause a target proposal to capture the inflated value, and then withdraw support and recover the capital while the proposal retains a permanently elevated execution threshold. The attack can target one proposal through allocation or affect proposals that update while the pool-wide value is inflated, causing denial of proposal execution at a net cost limited primarily to transaction fees. This issue is fixed with commit 9209f09406e5e94fdf0fb7ec9db99e97bf38340d.

### 90. CVE-2026-85991｜vshulcz / deja-vu
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T20:21:34.977)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.7 (MEDIUM)
- **EPSS**：0.00346 / percentile=0.30033
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T20:21:34.977 / 2026-12-10T21:17:40.087
- **官方描述（原文）**：deja-vu is a local memory and search tool for coding-agent session histories. Prior to 0.13.0, backupOnce and writeIfChanged in cmd/deja/install.go create credentials-bearing agent configuration backups and new configuration files with mode 0644, allowing other local users on multi-user Unix systems to read secrets stored in MCP environment blocks. Separately, resumeCommand, runResume, and formatResumeCommand in cmd/deja/resume.go accept transcript-controlled session identifiers without validation, allowing whitespace or shell metacharacters to add harness arguments under execution mode or alter commands printed for the user to paste. Imported synchronized records remain non-resumable, but attacker-influenced local transcript files or SQLite stores can trigger the command-construction weakness. These issues are fixed in version 0.13.0.

### 91. CVE-2026-149690｜CESNET / libyang
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T16:17:52.167)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00697 / percentile=0.54773
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T16:17:52.167 / 2026-12-11T15:19:42.123
- **官方描述（原文）**：CESNET libyang 6.4.13 contains an out-of-bounds read vulnerability in its JSON, XML and YANG parsers when handling bounded memory input from lyd_parse_data_mem_len() or ly_in_new_memory_chunk(). Attackers can supply crafted JSON, XML or YANG data lacking a NUL terminator, causing lexers to read past the heap buffer and crash the application.

### 92. CVE-2026-149679｜slimphp / Slim-Psr7
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T16:17:51.350)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：0.00475 / percentile=0.4276
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T16:17:51.350 / 2026-12-11T15:19:41.913
- **官方描述（原文）**：Slim-Psr7 before 1.8.2 contains an interpretation conflict vulnerability in Slim\Psr7\Uri because filterHost() never rejects hosts containing authority delimiters like @, /, ?, # or backslash. Attackers controlling the HTTP Host header can supply a value like good.com@evil.com so getHost()-based allowlist, cookie or routing checks approve one host while the serialized URI targets another.

### 93. CVE-2026-149674｜dwijitsolutions / laraadmin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T16:17:50.140)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：0.00378 / percentile=0.33835
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T16:17:50.140 / 2026-12-11T15:19:41.753
- **官方描述（原文）**：LaraAdmin through 1.13.1 contains a stored cross-site scripting vulnerability that allows authenticated users with Blog_posts create or edit access to inject scripts by saving unsanitized post content via BlogPostsController. Attackers can publish posts with script payloads rendered unescaped in blog/post.blade.php and LAFormMaker::display() to execute in browsers of visitors and Super Admins.

### 94. CVE-2026-149507｜thephpleague / commonmark
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:49.017)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:49.017 / 2026-12-11T13:18:03.000
- **官方描述（原文）**：League CommonMark before 2.10.9 contains a regular expression denial of service vulnerability that allows remote attackers to exhaust CPU by submitting crafted Markdown. Attackers can supply paragraphs with inline HTML declaration openers, repeated www. prefixes, or unterminated comments to trigger catastrophic or quadratic backtracking, especially with pcre.jit disabled.

### 95. CVE-2026-149496｜actix / actix-http
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:46.570)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.01065 / percentile=0.66239
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:46.570 / 2026-12-10T19:21:41.523
- **官方描述（原文）**：actix-http from 3.3.0 before 3.22.1 contains a denial of service vulnerability that allows unauthenticated remote attackers to hold plaintext connections open indefinitely because tcp_auto_h2c() awaits io.peek() without any deadline. Attackers can open many TCP connections that send no data, bypassing the client request timeout and exhausting file descriptors so legitimate requests go unanswered.

### 96. CVE-2026-149489｜Admidio / admidio
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:45.297)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00331 / percentile=0.28187
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:45.297 / 2026-12-11T13:18:02.550
- **官方描述（原文）**：Admidio before 5.0.19 contains a reflected cross-site scripting vulnerability in contacts_function.php and inventory.php that allows attackers to inject JavaScript through unvalidated user_uuids[] or item_uuids[] array parameters. Attackers can lure an authenticated administrator into opening a crafted delete_explain_msg link that breaks out of an onclick attribute, reading anti-CSRF tokens and performing actions like deleting members.

### 97. CVE-2026-149487｜Admidio / admidio
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:44.893)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00526 / percentile=0.46192
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:44.893 / 2026-12-10T19:21:41.053
- **官方描述（原文）**：Admidio before 5.0.19 contains an authorization bypass in ForumTopicService::savePost() that checks category edit permissions against the request-supplied topic_uuid without verifying that the supplied post belongs to that topic. Authenticated users can pair an editable topic's UUID with their own post_uuid to edit posts in categories where they lost editing access.

### 98. CVE-2026-149485｜Admidio / admidio
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:44.510)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00333 / percentile=0.28391
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:44.510 / 2026-12-11T13:18:02.390
- **官方描述（原文）**：Admidio from 5.0.0 before 5.0.19 contains an authorization bypass vulnerability that allows authenticated users to access disabled groups-roles and events modules through secondary endpoints lacking module checks. Role leaders can use members_assignment.php and members_assignment_data.php to list cross-organization users and modify role memberships, while participants read event details via events_participation.php.

### 99. CVE-2026-149476｜Admidio / admidio
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:42.337)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00526 / percentile=0.46192
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:42.337 / 2026-12-10T19:21:40.223
- **官方描述（原文）**：Admidio from 4.2.8 before 5.0.19 contains an authorization bypass vulnerability that allows authenticated child-organization category administrators to promote local categories to global scope. Attackers can add the show_in_several_organizations field to a valid category-edit request, changing cat_org_id and deleting the category's existing view-role assignment record.

### 100. CVE-2026-149474｜Admidio / admidio
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:41.873)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：0.0042 / percentile=0.38258
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:41.873 / 2026-12-11T13:18:02.230
- **官方描述（原文）**：Admidio before 5.0.19 contains an authorization bypass vulnerability in modules/messages/messages_write.php that allows unauthenticated visitors to read stored email messages due to a loose in_array() comparison. Attackers who know a message UUID can request it via the msg_uuid parameter, where guest ID 0 loosely equals false, exposing subject, recipients, and body.

### 101. CVE-2026-149401｜Intermesh / Group-Office
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:25.283)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:25.283 / 2026-12-10T19:21:37.593
- **官方描述（原文）**：Group-Office from 26.0.47 before 26.0.58 contains a missing authorization vulnerability in the PDF Editor upload.php endpoint that allows authenticated users to overwrite files they can only read. Attackers with read access to a shared file can supply its fileId and upload a PDF that File::replace() moves over the stored file, destroying the original content.

### 102. CVE-2026-146721｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T16:17:37.033)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.5 (MEDIUM)
- **EPSS**：0.00257 / percentile=0.18303
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T16:17:37.033 / 2026-12-11T15:19:08.890
- **官方描述（原文）**：A flaw was found in rsyslog's imjournal module. A local attacker with permission to write system logs can submit oversized log entries, which are loaded directly into memory before size or rate limits are enforced. This can exhaust available memory and fill the storage disk, resulting in a Denial of Service (DoS).

### 103. CVE-2026-142364｜InHand Networks / ER805
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:00.133)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.04066 / percentile=0.9117
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:00.133 / 2026-12-10T22:14:43.197
- **官方描述（原文）**：InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the VXLAN configuration function that allows authenticated attackers to execute arbitrary commands as root. Attackers can append a newline and shell syntax to the IPv4 address in the VXLAN remote field, which the tunnel service concatenates into an ip link add command passed to system() when the VXLAN tunnel is created.

### 104. CVE-2026-142363｜InHand Networks / ER805
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:17:59.920)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.04066 / percentile=0.9117
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:17:59.920 / 2026-12-10T22:14:43.197
- **官方描述（原文）**：InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the VRRP configuration function that allows authenticated attackers to execute arbitrary commands as root. Attackers can append a newline and a keepalived notify directive to a VRRP virtual IP, which passes validation that only parses the leading IPv4 address and is written by ih_vrrpd into /etc/keepalived.conf, causing keepalived to run the command as root on a VRRP state change.

### 105. CVE-2026-142360｜InHand Networks / ER805
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:17:59.303)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.04066 / percentile=0.9117
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:17:59.303 / 2026-12-10T22:14:43.197
- **官方描述（原文）**：InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the packet capture function that allows authenticated attackers to execute arbitrary commands as root. Attackers can set a WAN interface alias containing a single quote and shell syntax, then start a file-mode packet capture, which places the alias inside a single-quoted mkdir command passed to system().

### 106. CVE-2026-142355｜InHand Networks / ER805
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:17:57.980)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.04066 / percentile=0.91169
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:17:57.980 / 2026-12-10T22:14:43.197
- **官方描述（原文）**：InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the IPsec configuration function that allows authenticated attackers to execute arbitrary commands as root. Attackers can place shell syntax in an IPsec configuration name, which ipsecwatcher3 concatenates into a command passed to system() when the configuration is deleted.

### 107. CVE-2026-142354｜InHand Networks / IR302
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:17:55.990)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.04066 / percentile=0.9117
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:17:55.990 / 2026-12-10T22:14:43.197
- **官方描述（原文）**：InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the DDNS configuration function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can embed newlines in the DDNS custom URL to inject an Inadyn checkip-command directive into the Inadyn configuration, which Inadyn executes as root when it checks the WAN address.

### 108. CVE-2026-142352｜InHand Networks / IR302
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:17:55.457)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.03967 / percentile=0.90976
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:17:55.457 / 2026-12-10T22:14:43.197
- **官方描述（原文）**：InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the WDS configuration function that allows authenticated attackers with configuration privileges to execute arbitrary commands as root. Attackers can place $() command substitution in the WDS SSID, which is inserted into a double-quoted iwpriv command passed to system() when Wi-Fi restarts.

### 109. CVE-2026-149311｜itsourcecode / Restaurant Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T19:21:36.463)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.0044 / percentile=0.40047
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T19:21:36.463 / 2026-12-10T19:21:36.760
- **官方描述（原文）**：A security flaw has been discovered in itsourcecode Restaurant Management System 1.0. The impacted element is an unknown function of the file /admin/payment_save.php. Performing a manipulation of the argument ID results in sql injection. The attack can be initiated remotely. The exploit has been released to the public and may be used for attacks.

### 110. CVE-2026-149306｜Skilltrust / Skill-Detector
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:22.017)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.00221 / percentile=0.13258
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:22.017 / 2026-12-10T19:21:36.210
- **官方描述（原文）**：A vulnerability has been found in Skilltrust Skill-Detector up to 0.13.0. This vulnerability affects the function discoverImpl of the file pkg/scanner/discover.go of the component Scanner File Discovery. The manipulation leads to protection mechanism failure. Local access is required to approach this attack. The exploit has been disclosed to the public and may be used. The project was informed of the problem early through an issue report but has not responded yet.

### 111. CVE-2026-149305｜Berserk-hub150 / skillhawk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T15:18:21.763)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00409 / percentile=0.37228
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T15:18:21.763 / 2026-12-10T20:21:21.963
- **官方描述（原文）**：A flaw has been found in Berserk-hub150 skillhawk up to 0.2.1. This affects the function shouldScanFile of the file src/scanner.js of the component Skill Scanner. Executing a manipulation can lead to protection mechanism failure. The attack can be executed remotely. The exploit has been published and may be used. The pull request to fix this issue awaits acceptance.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-147577｜Fortinet / FortiAnalyzer and FortiManager
- **Title**：Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.04002 / percentile=0.91046
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Fortinet FortiAnalyzer and FortiManager contain an improper authentication vulnerability that allows an unauthenticated attacker to execute administrative commands on the affected device via crafted HTTP or HTTPS requests.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-136858｜JetBrains / TeamCity
- **Title**：JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.10789 / percentile=0.96078
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：JetBrains TeamCity On-Premises contains an authorization bypass through user-controlled key vulnerability in build-agent registration that allows an unauthenticated remote attacker to impersonate and take over an authorized build agent. Successful exploitation may allow an attacker to intercept builds, access build secrets, and tamper with build results and artifacts.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-105519｜Microsoft / Windows
- **Title**：Microsoft Windows Improper Resolution of Path Equivalence Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：0.09476 / percentile=0.95683
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft Windows Internet Information Services (IIS) contains an improper resolution of path equivalence vulnerability that allows an unauthenticated attacker to execute code over a network. Successful exploitation requires an affected application to use ASP.NET Forms authentication and configuration-based access restrictions on a protected endpoint.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-0342｜Palo Alto Networks / PAN-OS
- **Title**：Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 8.3 (HIGH)
- **EPSS**：0.01611 / percentile=0.77164
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-24
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Palo Alto Networks PAN-OS contains an improper verification of cryptographic signature vulnerability in SAML authentication that allows an unauthenticated attacker to cause a denial of service or cause the affected firewall to make unauthorized requests to internal services.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-142748｜Microsoft / .NET Framework
- **Title**：Microsoft .NET Framework Code Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、KNOWN_RANSOMWARE_USE(+20)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_RANSOMWARE_USE(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.9999 / percentile=0.99987
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Known
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft .NET Framework contains a code injection vulnerability in the ASP.NET dynamic compilation pipeline that allows an unauthenticated attacker to execute arbitrary code via a specially crafted HTTP request path processed by an affected application.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-145693｜Microsoft / Exchange Server
- **Title**：Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.23785 / percentile=0.97943
- **CISA KEV**：listed=true / date_added=2026-12-07 / due_date=2026-12-10
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft Exchange Server contains an improper neutralization of input during web page generation vulnerability in Outlook on the web. An unauthenticated attacker can send a specially crafted email that, when viewed by a user in OWA, can execute attacker-controlled script in the user's session, allowing the attacker to read or send mail as that user.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-86048 | P3 / 38 | left-curve / left-curve | v4.0 9.5 (CRITICAL) | 0.00452 / percentile=0.41009 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149491 | P3 / 38 | openremote / core | v4.0 9.4 (CRITICAL) | 0.00505 / percentile=0.44878 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149408 | P3 / 38 | Finsys / dockhand | v4.0 9.0 (CRITICAL) | 0.00388 / percentile=0.35013 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149308 | P3 / 38 | D-Link / DIR-868L | v4.0 9.3 (CRITICAL) | 0.02466 / percentile=0.85276 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-100284 | P3 / 36 | Western Digital / My Cloud OS 3 | v4.0 9.3 (CRITICAL) | 0.05029 / percentile=0.92669 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-97393 | WATCH / 30 | horilla / horilla-hr | v3.1 7.5 (HIGH) | 0.00725 / percentile=0.55821 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-87007 | WATCH / 30 | fastcrw / crw | v3.1 7.5 (HIGH) | 0.01329 / percentile=0.72422 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-87002 | WATCH / 30 | chrisgurney / obsidian-note-toolbar | v3.1 7.0 (HIGH) | 0.00271 / percentile=0.20443 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-86007 | WATCH / 30 | bphndigitalservice / ildis | v3.1 7.5 (HIGH) | 0.00665 / percentile=0.53497 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-84466 | WATCH / 30 | Sync-in / desktop | v3.1 7.5 (HIGH) | 0.00943 / percentile=0.62662 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-67532 | WATCH / 30 | agentfront / frontmcp | v3.1 8.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-39913 | WATCH / 30 | IRAD / Inteli RIS | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149839 | WATCH / 30 | ocelot-collab / ocelot | v4.0 8.5 (HIGH) | 0.00304 / percentile=0.24777 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149834 | WATCH / 30 | LibreYOLO / libreyolo | v4.0 8.5 (HIGH) | 0.0042 / percentile=0.38309 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149830 | WATCH / 30 | kima-org / kima | v4.0 8.5 (HIGH) | 0.00283 / percentile=0.22115 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149494 | WATCH / 30 | axios / axios | v4.0 8.3 (HIGH) | 0.0053 / percentile=0.4645 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149412 | WATCH / 30 | WWBN / AVideo | v4.0 8.7 (HIGH) | 0.00812 / percentile=0.58673 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149410 | WATCH / 30 | Finsys / dockhand | v4.0 8.7 (HIGH) | 0.01352 / percentile=0.72918 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149404 | WATCH / 30 | Intermesh / Group-Office | v4.0 7.1 (HIGH) | 0.00917 / percentile=0.61866 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149399 | WATCH / 30 | HaschekSolutions / pictshare | v4.0 8.8 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147818 | WATCH / 30 | Anil-matcha / Open-Generative-AI | v4.0 7.0 (HIGH) | 0.00665 / percentile=0.53495 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-96785 | WATCH / 28 | dromara / MaxKey | v4.0 10.0 (CRITICAL) | 0.0065 / percentile=0.52881 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-96779 | WATCH / 28 | rovanni / NewClaw | v3.1 9.8 (CRITICAL) | 0.00775 / percentile=0.57511 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-93415 | WATCH / 28 | taylanbakircioglu / haproxy-openmanager | v3.1 9.9 (CRITICAL) | 0.01169 / percentile=0.68892 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

## 建議行動

### 24 小時內
- 以資產清冊、CMDB 或 SBOM 比對所有 P1 與 CISA KEV 項目是否存在於環境；本報告未取得組織資產清冊，因此實際曝險狀態為**未確認**。
- 對已列 CISA KEV 的項目，依本報告列出的 **CISA Required Action（原文）** 與官方來源核對後執行；不要由本報告自行推定適用版本。

### 本週內
- 檢視 P2 / P3 與 WATCH 項目的 NVD / vendor 來源，確認實際使用版本與官方處置；compact intelligence 未提供結構化受影響版本時，一律視為**未確認**。
- 對 exploitation status 為 `unconfirmed` 的項目持續等待官方或可信來源更新；EPSS 不作為『已遭利用』的證據。

### 持續監控
- 持續比較 KEV、EPSS、CVSS 與 exploitation status 的跨日變化；只有資料來源狀態變更才更新對應事實。
- Google Search grounding 恢復後，才允許 LLM 以有 citation 的方式補充 vendor advisory、修補與近期攻擊脈絡。

## 產業影響

本 Facts-only 模式**不進行未驗證的產業攻擊歸因**。是否影響台灣金融、製造、科技、政府或關鍵基礎設施，必須與組織自身的 CMDB、SBOM、軟體清冊及外網暴露面比對；目前輸入未提供該類組織資產資料，因此實際產業/組織受影響狀態為**未確認**。

## 資料品質與未確認事項

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：24。
- EPSS 未確認：3；Exploitation status 未確認：4。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-11T15:57:59.163747+00:00`；Delta generated at：`2026-12-11T15:57:59.163747+00:00`。

---

## 可驗證資料來源

- **CVE-2026-147577** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147577) · [Vendor / Advisory (fortiguard.com)](https://www.fortiguard.com/psirt/FG-IR-26-290) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-136858** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136858) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-136858) · [Vendor / Advisory (blog.jetbrains.com)](https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-105519** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-105519) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-105519) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519) · [Vendor / Advisory (microsoft.com)](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-0342** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-0342) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-0342) · [Vendor / Advisory (security.paloaltonetworks.com)](https://security.paloaltonetworks.com/CVE-2026-0342) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-142748** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142748) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142748) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-145693** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145693) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145693) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693) · [Vendor / Advisory (techcommunity.microsoft.com)](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588?utm_source=chatgpt.com) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-86048** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86048) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86048)
- **CVE-2026-149491** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149491) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149491)
- **CVE-2026-149408** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149408) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149408)
- **CVE-2026-149308** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149308) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149308)
- **CVE-2026-100284** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-100284) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-100284)
- **CVE-2026-97393** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97393) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-97393)
- **CVE-2026-87007** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-87007) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-87007)
- **CVE-2026-87002** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-87002) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-87002)
- **CVE-2026-86007** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86007) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86007)
- **CVE-2026-84466** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84466) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-84466)
- **CVE-2026-67532** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-67532)
- **CVE-2026-39913** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-39913)
- **CVE-2026-149839** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149839) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149839)
- **CVE-2026-149834** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149834) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149834)
- **CVE-2026-149830** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149830) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149830)
- **CVE-2026-149494** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149494) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149494)
- **CVE-2026-149412** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149412) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149412)
- **CVE-2026-149410** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149410) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149410)
- **CVE-2026-149404** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149404) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149404)
- **CVE-2026-149399** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149399)
- **CVE-2026-147818** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147818) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147818)
- **CVE-2026-96785** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-96785) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-96785)
- **CVE-2026-96779** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-96779) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-96779)
- **CVE-2026-93415** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-93415) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-93415)
- **CVE-2026-86004** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86004) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86004)
- **CVE-2026-63631** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-63631) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-63631)
- **CVE-2026-57593** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-57593) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-57593)
- **CVE-2026-57592** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-57592) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-57592)
- **CVE-2026-57591** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-57591) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-57591)
- **CVE-2026-57482** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-57482) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-57482)
- **CVE-2026-56105** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-56105)
- **CVE-2026-55869** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-55869) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-55869)
- **CVE-2026-55868** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-55868) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-55868)
- **CVE-2026-55756** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-55756) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-55756)
- **CVE-2026-28334** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-28334) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-28334)
- **CVE-2026-28333** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-28333) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-28333)
- **CVE-2026-18407** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18407) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-18407)
- **CVE-2026-149991** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149991) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149991)
- **CVE-2026-149967** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149967) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149967)
- **CVE-2026-149959** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149959) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149959)
- **CVE-2026-149920** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149920) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149920)
- **CVE-2026-149771** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149771) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149771)
- **CVE-2026-149710** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149710) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149710)
- **CVE-2026-149676** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149676) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149676)
- **CVE-2026-149667** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149667) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149667)
- **CVE-2026-149483** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149483) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149483)
- **CVE-2026-149466** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149466) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149466)
- **CVE-2026-149438** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149438) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149438)
- **CVE-2026-149437** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149437) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149437)
- **CVE-2026-149431** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149431) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149431)
- **CVE-2026-149411** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149411) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149411)
- **CVE-2026-149309** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149309) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149309)
- **CVE-2026-149307** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149307) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149307)
- **CVE-2026-145783** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145783) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145783)
- **CVE-2026-144346** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144346) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144346)
- **CVE-2026-144041** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144041)
- **CVE-2026-144012** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144012) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144012)
- **CVE-2026-144010** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144010) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144010)
- **CVE-2026-143989** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143989)
- **CVE-2026-143984** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143984)
- **CVE-2026-142347** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142347) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142347)
- **CVE-2026-141170** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141170)
- **CVE-2026-141123** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141123) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141123)
- **CVE-2026-141122** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141122) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141122)
- **CVE-2026-141113** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141113) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141113)
- **CVE-2026-141112** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141112) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141112)
- **CVE-2026-141111** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141111) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141111)
- **CVE-2026-141110** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141110) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141110)
- **CVE-2026-141082** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141082)
- **CVE-2026-139933** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139933) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139933)
- **CVE-2026-135497** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135497) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-135497)
- **CVE-2026-133567** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133567) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133567)
- **CVE-2026-133559** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133559) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133559)
- **CVE-2026-132226** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132226)
- **CVE-2026-129747** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129747)
- **CVE-2026-129519** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129519) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129519)
- **CVE-2026-127238** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127238) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-127238)
- **CVE-2026-126961** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-126961) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-126961)
- **CVE-2026-123004** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123004) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-123004)
- **CVE-2026-100285** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-100285) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-100285)
- **CVE-2026-87005** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-87005) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-87005)
- **CVE-2026-87003** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-87003) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-87003)
- **CVE-2026-86053** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86053) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86053)
- **CVE-2026-85991** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-85991) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-85991)
- **CVE-2026-149690** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149690) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149690)
- **CVE-2026-149679** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149679) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149679)
- **CVE-2026-149674** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149674) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149674)
- **CVE-2026-149507** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149507)
- **CVE-2026-149496** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149496) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149496)
- **CVE-2026-149489** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149489) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149489)
- **CVE-2026-149487** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149487) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149487)
- **CVE-2026-149485** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149485) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149485)
- **CVE-2026-149476** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149476) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149476)
- **CVE-2026-149474** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149474) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149474)
- **CVE-2026-149401** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149401)
- **CVE-2026-146721** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146721) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-146721)
- **CVE-2026-142364** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142364) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142364)
- **CVE-2026-142363** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142363) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142363)
- **CVE-2026-142360** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142360) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142360)
- **CVE-2026-142355** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142355) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142355)
- **CVE-2026-142354** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142354) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142354)
- **CVE-2026-142352** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142352) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142352)
- **CVE-2026-149311** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149311) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149311)
- **CVE-2026-149306** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149306) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149306)
- **CVE-2026-149305** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149305) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149305)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
