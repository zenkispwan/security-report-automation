# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**114** 筆符合目前門檻的重要變化；事件統計：EXPLOITATION_CHANGED=1、NEW_CVE=110、NEW_KEV=3。
- Intelligence 候選：**30** 筆；P1 **3**、P2 **0**、P3 **3**、WATCH **24**。
- Baseline：state / generated_at=2026-12-04T01:37:02.511682+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-80326、CVE-2026-80325、CVE-2026-139934。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **114** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-80326｜Ping Identity / PingIDM
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00605 / percentile=0.5041
- **CISA KEV**：listed=true / date_added=2026-12-04 / due_date=2026-12-07
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-02T21:18:17.590 / 2026-12-05T05:19:42.313
- **官方描述（原文）**：Ping Identity PingIDM contains an improper preservation of permissions vulnerability that allows a lower privileged user to bypass field-level access controls through managed object copying. This could allow a user to obtain elevated privileges or gain unauthorized control over the application.

### 2. CVE-2026-80325｜Ping Identity / PingIDM
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00697 / percentile=0.54434
- **CISA KEV**：listed=true / date_added=2026-12-04 / due_date=2026-12-07
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-02T21:18:17.430 / 2026-12-05T05:19:42.103
- **官方描述（原文）**：Ping Identity PingIDM contains an incorrect permission assignment for critical resource vulnerability that allows an authenticated user to use policy object validation to execute arbitrary scripts on the IDM server. This could allow a user to gain unauthorized control over the application.

### 3. CVE-2026-139934｜Microsoft / Azure API Management (APIM)
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01499 / percentile=0.75151
- **CISA KEV**：listed=true / date_added=2026-12-04 / due_date=2026-12-07
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-04T00:19:11.340 / 2026-12-05T05:19:30.687
- **官方描述（原文）**：Microsoft Azure API Management contains an incorrect authorization vulnerability that allows an unauthenticated remote attacker to send specially crafted requests to affected APIM Classic instances and perform unauthorized administrative operations, including secrets-management operations.

### 4. CVE-2026-93558｜未確認 / 未確認
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=unconfirmed)
- **Risk**：WATCH / score 0；reasons：未確認
- **CVSS**：未確認
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-09-18T15:17:19.590 / 2026-12-04T07:17:31.650
- **官方描述（原文）**：Rejected reason: This CVE ID has been rejected as a duplicate of CVE-2026-142457, the CVE ID referenced by the upstream advisory GHSA-2g37-3h88-55hc for this vulnerability.

### 5. CVE-2026-77526｜NeoRazorX / facturascripts
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T18:17:39.027)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T18:17:39.027 / 2026-12-04T18:17:39.027
- **官方描述（原文）**：FacturaScripts is an open source accounting and invoicing software. From version 2025 to before version 2026.3, FacturaScripts\Core\UploadedFile::move($destiny, $destinyName) concatenates $destiny and $destinyName without normalizing the resulting path. Every caller in the codebase passes UploadedFile::getClientOriginalName() — the unsanitized client-supplied filename — as $destinyName, so an authenticated user submitting a filename containing ../ segments can write the uploaded content to any directory writable by the web-server user, escaping the intended MyFiles/ location. Because the shipped htaccess-sample (the documented production Apache configuration) excludes Dinamic/Assets/ and node_modules/ from the index.php rewrite, files written into those directories are served directly by Apache. Combined with .htaccess not being in BLOCKED_EXTENSIONS, the primitive escalates from arbitrary file write to remote code execution. This issue has been patched in version 2026.3.

### 6. CVE-2026-77432｜simukappu / activity_notification
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:59.060)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:59.060 / 2026-12-04T21:17:59.030
- **官方描述（原文）**：activity_notification provides integrated user activity notifications for Ruby on Rails. Prior to version 2.7.0, the notifications_api_controller.rb bulk endpoints (open_all and destroy_all) pass unfiltered request parameters to filtered_by_options, which passes a custom_filter value directly to ActiveRecord's where() as a raw SQL string. An unauthenticated attacker can inject arbitrary SQL conditions, enabling mass data modification, mass data deletion, and information disclosure via boolean-based exfiltration. This issue has been patched in version 2.7.0.

### 7. CVE-2026-45262｜NeoRazorX / facturascripts
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:57.307)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:57.307 / 2026-12-04T20:19:40.727
- **官方描述（原文）**：FacturaScripts is an open source accounting and invoicing software. Prior to version 2026.2, Core/Where.php::sqlColumn() exempts any field name that contains both ( and ) from identifier escaping. The two API filter builders (APIModel::getWhereValues and ApiAttachedFiles::getWhereValues) feed the raw request key ($_GET['filter'][$key]) straight into new DataBaseWhere($key, $value, '=', ...). When the model's all() reaches Where::multiSqlLegacy -> Where::sql() -> Where::sqlColumn($key), the parenthesis branch returns the attacker-controlled string unmodified. The string is concatenated into WHERE <attacker> = '<value>', which an attacker can pivot to WHERE (0)UNION SELECT ... FROM users WHERE(nick='admin')-- = 'value', leaking arbitrary columns from any table. This issue has been patched in version 2026.2.

### 8. CVE-2026-92728｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:43.973)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:43.973 / 2026-12-04T20:19:44.143
- **官方描述（原文）**：A heap out-of-bounds write flaw was found in GRUB2's DNS response parser. In recv_hook() (grub-core/net/dns.c), the address array is allocated from the DNS answer count (ancount), but A/AAAA appends across CNAME-triggered reparses do not check that capacity. The power-of-two CNAME cycle detector can lag for non-power-of-two cycle periods, allowing naddresses to exceed ancount and write past the allocated heap buffer when GRUB performs DNS resolution during boot.

### 9. CVE-2026-45263｜NeoRazorX / facturascripts
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:57.507)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.0 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:57.507 / 2026-12-04T18:17:38.403
- **官方描述（原文）**：FacturaScripts is an open source accounting and invoicing software. Prior to version 2026.2, Core/Lib/Export/CSVExport.php::writeData() wraps every cell in the configured delimiter (") and concatenates without inspecting the first character of the value. Spreadsheet applications interpret a cell that starts with =, +, -, @, \t, or \r as a formula. Because FacturaScripts only sanitises HTML metacharacters (< > " ') on save via Tools::noHtml() (Core/Tools.php:45), the formula prefix characters survive untouched all the way to the export. The downstream consumer is the admin who triggered the export, giving the attacker a reliable handoff: low-priv user plants a payload in any text field that ships in the default list export, admin downloads the CSV (all normal billing/sales/purchasing workflow), and the admin's spreadsheet client runs the formula in the admin's local context. This issue has been patched in version 2026.2.

### 10. CVE-2026-145364｜istio / istio
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T22:18:17.807)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T22:18:17.807 / 2026-12-04T22:18:17.807
- **官方描述（原文）**：Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, an operator-precedence error in convertPeerAuthentication() in pilot/pkg/serviceregistry/ambient/authorization.go omitted the workload-policy-unset guard from the mesh-level STRICT check. When a workload-level PeerAuthentication is PERMISSIVE or DISABLE with portLevelMtls: STRICT, the namespace has no STRICT policy, and the root-namespace mesh policy is STRICT, the converter can leave a dangling policy reference and let ztunnel accept plaintext on the port configured for mTLS. This issue is fixed in versions 1.30.8 and 1.31.4.

### 11. CVE-2026-145258｜ag-ui-protocol / ag-ui-adk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:31.077)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:31.077 / 2026-12-04T20:19:31.077
- **官方描述（原文）**：ag-ui-adk 0.8.0 before 0.14.0 contains a missing authentication vulnerability because add_adk_fastapi_endpoint() does not apply caller-supplied route dependencies to the POST /agents/state route. Unauthenticated remote attackers who know threadId, appName and userId values can request the route to read existing ADK session state and conversation history.

### 12. CVE-2026-145187｜Internxt / drive-server-wip
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:54.160)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:54.160 / 2026-12-04T20:19:30.410
- **官方描述（原文）**：Internxt drive-server-wip before commit 10093cb contains a missing authorization vulnerability that allows unauthenticated attackers to list privately shared or password-protected folders via the public sharing items endpoints. Attackers supplying a shared folder UUID receive child item metadata, navigation tokens, the sharing encryption key, the owner's bucket, and Bridge network credentials.

### 13. CVE-2026-145183｜mullvad / gotatun
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:52.447)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:52.447 / 2026-12-04T20:19:30.250
- **官方描述（原文）**：Mullvad gotatun 0.4.1 before 0.10.1 contains a memory exhaustion vulnerability that allows remote unauthenticated attackers to grow the handshake RateLimiter per-source-IP HashMap without bound. Attackers who know the device public key can craft handshake packets with valid MAC1 from many source addresses to exhaust process memory on devices lacking peer endpoints.

### 14. CVE-2026-145165｜fb55 / domutils
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:48.563)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:48.563 / 2026-12-04T20:19:29.477
- **官方描述（原文）**：domutils 1.3.0 before 4.1.0 contains an inefficient algorithm in removeSubsets() that allows remote attackers to cause CPU exhaustion by supplying documents with many nested or sibling nodes. Attackers can submit crafted HTML or XML processed by css-select selectAll() or cheerio find() to block the Node.js event loop for seconds.

### 15. CVE-2026-145157｜alfateam / orange-orm
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:47.060)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:47.060 / 2026-12-04T18:44:01.470
- **官方描述（原文）**：orange-orm before 5.6.1 contains an authorization bypass vulnerability that allows authenticated clients to override server-side baseFilter, readonly and disableBulkDeletes settings by supplying body.options in requests. Attackers can send JSON requests to the Express or Hono adapter endpoints setting baseFilter to null or readonly to false to read, update and bulk delete other tenants' rows.

### 16. CVE-2026-145083｜Project-MONAI / MONAI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:41.433)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:41.433 / 2026-12-04T20:19:26.603
- **官方描述（原文）**：MONAI through 1.5.2 contains a path traversal vulnerability in download_large_files that allows attackers to write files outside the bundle directory via unvalidated large_files paths. Attackers can distribute a malicious bundle whose large_files.yml uses absolute or ../ paths with attacker-controlled hashes to overwrite files like SSH authorized_keys or cron entries.

### 17. CVE-2026-145074｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:39.407)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:39.407 / 2026-12-04T20:19:25.967
- **官方描述（原文）**：SiYuan before 3.8.11 contains an improper restriction of authentication attempts that allows authenticated publish Readers to reset password-guessing throttling by authenticating to another protected document. Attackers can alternate a known password for one document with guesses against another via authFilePublishAccess to obtain its publish cookie and read protected content through getDoc.

### 18. CVE-2026-145068｜FreeRDP / FreeRDP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:38.187)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:38.187 / 2026-12-04T20:19:25.480
- **官方描述（原文）**：FreeRDP before 3.33.1 contains a denial of service vulnerability that allows malicious RDP servers to abort clients by sending RemoteFX tiles with oversized x-coordinates. Attackers can send a WireToSurface1 CAVIDEO command with a large xIdx that overflows the 16-bit limit in rfx_process_message, triggering an assertion abort that terminates the client.

### 19. CVE-2026-145059｜FreeRDP / FreeRDP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:36.360)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:36.360 / 2026-12-04T20:19:24.670
- **官方描述（原文）**：FreeRDP from 3.25.0 before 3.33.1 contains a use-after-free in the RDPEWA client because notifyWait does not join the FIDO2 worker thread when a pending WebAuthn operation is aborted. Malicious RDP servers can start a MakeCredential or GetAssertion request and disconnect, corrupting heap and stack memory in the client.

### 20. CVE-2026-145043｜stoatchat / stoatchat
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:30.900)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:30.900 / 2026-12-04T20:19:23.683
- **官方描述（原文）**：Stoatchat through 0.16.1 contains a missing authorization vulnerability in the PATCH /servers/:server/members/:member endpoint that allows any logged-in user to edit members of servers they do not belong to. Attackers can remove CanPublish, CanReceive, or JoinedAt fields to undo mutes and deafens or corrupt member documents, locking members out of servers.

### 21. CVE-2026-145020｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:25.173)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:25.173 / 2026-12-04T17:19:25.343
- **官方描述（原文）**：SiYuan from 3.8.7 before 3.8.11 contains a TLS enforcement bypass vulnerability that allows remote attackers to receive the authentication page over plaintext HTTP by adding '://' to the request query. On-path attackers can tamper with the plaintext /check-auth page to capture the workspace access code submitted to /api/system/loginAuth, gaining administrator access to notes and settings.

### 22. CVE-2026-144817｜EZVIZ / CS-C2C
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:22.023)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:22.023 / 2026-12-04T20:19:22.270
- **官方描述（原文）**：A vulnerability was found in EZVIZ CS-C2C and CS-C6c 5.3. Affected by this vulnerability is an unknown functionality of the component RTSP Service. The manipulation results in resource consumption. The attack may be performed from remote. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 23. CVE-2026-144815｜EZVIZ / CS-C2C
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:21.460)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:21.460 / 2026-12-04T20:19:21.700
- **官方描述（原文）**：A flaw has been found in EZVIZ CS-C2C and CS-C6c 5.3. This impacts an unknown function of the component RTSP Service. Executing a manipulation can lead to resource consumption. The attack can be executed remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 24. CVE-2026-144813｜Shenzhen Xiaopai Technology / LC2310-CSD53
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:20.913)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:20.913 / 2026-12-04T20:19:21.147
- **官方描述（原文）**：A flaw has been found in Shenzhen Xiaopai Technology LC2310-CSD53 1.00.18. This affects an unknown part of the component RTSP Service. Executing a manipulation can lead to denial of service. The attack may be performed from remote. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 25. CVE-2026-144743｜D-Link / DIR-878
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T15:17:32.127)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T15:17:32.127 / 2026-12-04T18:17:31.880
- **官方描述（原文）**：A vulnerability has been found in D-Link DIR-878 1.20B05. This impacts the function GetCAPTCHAsetting of the file /bin/prog.cgi of the component HNAP Handler. Such manipulation of the argument uid leads to null pointer dereference. The attack can be launched remotely. The exploit has been disclosed to the public and may be used.

### 26. CVE-2026-144585｜Veops / CMDB
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T02:17:02.020)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00705 / percentile=0.5471
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T02:17:02.020 / 2026-12-04T17:19:16.573
- **官方描述（原文）**：Veops CMDB through 2.6.2 contains a missing authorization vulnerability that allows authenticated users to create or overwrite configuration items by sending PUT /api/v0.1/ci without a ci_id, skipping the has_perm_for_ci ACL check. Attackers lacking ADD or UPDATE grants can supply a chosen ci_type and unique key such as a hostname to overwrite owner, IP address, or credential attributes of existing CIs.

### 27. CVE-2026-144412｜mullvad / gotatun
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T18:17:29.910)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T18:17:29.910 / 2026-12-04T18:17:29.910
- **官方描述（原文）**：GotaTun is a userspace WireGuard implementation in Rust. Prior to 0.10.0, an unauthenticated sender can deliver a UDP datagram larger than the default 4096-byte PacketBufPool to a Windows Device using the built-in non-windows-gro transport. In gotatun/src/device/mod.rs, Connection::set_up passes that pool to BufferedUdpReceive, and gotatun/src/udp/socket/windows.rs propagates the resulting WSAEMSGSIZE receive error. The producer task exits, the channel closes after queued packets drain, and DeviceState::handle_incoming returns successfully without recording a fatal error or restarting reception, stopping inbound handshakes and data for all peers. Source inspection indicates that reception remains stopped until the application rebuilds the connection, although recovery by rebuilding was not tested. This issue is fixed in version 0.10.0.

### 28. CVE-2026-64884｜dotCMS / dotCMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:42.260)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:42.260 / 2026-12-04T20:19:42.260
- **官方描述（原文）**：An incomplete restricted-class check in the Velocity template sandbox (SecureIntrospectorImpl) in dotCMS versions before 26.09.23-01 (25.07.10 LTS before v21) allows an authenticated back-end user who can run Velocity scripts, without administrator rights, to call methods on file-system, I/O stream and network-resource objects. The user can read and write any file the dotCMS service account can access, including signing keys and stored secrets, and execute operating-system commands on the server. This issue is distinct from SI-74. Fixed in 26.09.23-01 and later, and in 25.07.10 LTS v21. The sandbox now denies method calls on the file, path, stream, channel, file-system, URL and URI type families, including their subclasses and platform implementations.

### 29. CVE-2026-64883｜dotCMS / dotCMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:42.147)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:42.147 / 2026-12-04T20:19:42.147
- **官方描述（原文）**：Path traversal in the WebDAV interface (DotWebdavHelper and the WebDAV temporary-file COPY and MOVE handling) in dotCMS versions before 26.10.19-01 (25.07.10 LTS before v21) allows any authenticated user, including a front-end-only account, to read and write files outside the WebDAV temporary directory with the privileges of the dotCMS service account. This exposes sensitive files such as signing keys and allows remote code execution, because plugins written to the OSGi upload folder are installed automatically. Fixed in 26.10.19-01 and later, and in 25.07.10 LTS v21. WebDAV temporary storage now uses its own directory, every temporary path is confined to it, and names used to create, copy or move temporary files must be a single path segment.

### 30. CVE-2026-47677｜NeoRazorX / facturascripts
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:57.910)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:57.910 / 2026-12-04T17:19:57.910
- **官方描述（原文）**：FacturaScripts is an open source accounting and invoicing software. Prior to version 2026.3, there is an authentication bypass in FacturaScripts. /login?action=two-factor-validation accepts brute-forceable TOTP without password or CSRF protection. This issue has been patched in version 2026.3.

### 31. CVE-2026-145360｜epiral / bb-browser
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T22:18:17.273)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T22:18:17.273 / 2026-12-04T22:18:17.273
- **官方描述（原文）**：bb-browser 0.12.0 through 0.14.2 contains a missing authentication vulnerability that allows remote attackers to invoke browser commands by reaching the Pinix hub when Hub mode registers the 'browser' clip with tokenProtected false. Attackers can invoke eval, cookies, stream.start, or open with file:// URLs to run JavaScript in logged-in tabs, steal HttpOnly session cookies, and read local files such as SSH keys.

### 32. CVE-2026-145359｜mcpjungle / MCPJungle
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T22:18:17.097)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T22:18:17.097 / 2026-12-04T22:18:17.097
- **官方描述（原文）**：MCPJungle 0.1.11 through 0.4.7 contains a missing authentication vulnerability in the POST /init endpoint that allows unauthenticated attackers to initialize uninitialized enterprise-mode servers. Attackers can obtain the admin access token or switch to development mode to disable authentication, then register STDIO MCP servers for remote code execution.

### 33. CVE-2026-145153｜langchain4j / langchain4j-pgvector
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:46.360)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:46.360 / 2026-12-04T20:19:28.033
- **官方描述（原文）**：LangChain4j before 1.5.4-beta11, 1.11.12-beta19, 1.19.4-beta29, and 1.23.0-beta33 contains an injection vulnerability in embedding store metadata filters that writes non-String values into queries via toString() without escaping. Attackers who control loosely typed filter values, such as nested Lists or Maps from request JSON or LLM tool output, can inject SQL or query operators in pgvector, MariaDB, Milvus, MongoDB Atlas, or Chroma stores to read other tenants' documents or delete rows via removeAll.

### 34. CVE-2026-145055｜MervinPraison / PraisonAI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:35.507)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:35.507 / 2026-12-04T17:19:35.670
- **官方描述（原文）**：PraisonAI pip praisonai before 4.8.0, praisonaiagents and npm praisonai before 1.8.0, and praisonai-bot, praisonai-browser, praisonai-code, praisonai-deploy, praisonai-mcp and praisonai-sandbox before 0.2.0 have insecure defaults: built-in servers may bind all interfaces or accept requests without a token, file and fetch helpers lack confinement and private-address checks, and project config files are trusted. Remote attackers can invoke agent tools on exposed servers, access files outside the working folder, or fetch internal addresses, and malicious project config files can start MCP servers or load tool code.

### 35. CVE-2026-145051｜WWBN / AVideo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:33.107)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:33.107 / 2026-12-04T17:19:33.317
- **官方描述（原文）**：WWBN AVideo before 29.9.0 contains an authentication bypass vulnerability in the LoginWordPress plugin that allows unauthenticated attackers to log in as any account by matching usernames on the configured WordPress site. Attackers holding a WordPress account with the victim's username can POST credentials to login.json.php to take over AVideo accounts, including administrators.

### 36. CVE-2026-145040｜WWBN / AVideo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:29.580)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:29.580 / 2026-12-04T17:19:29.820
- **官方描述（原文）**：WWBN AVideo before 29.9.0 contains a blind sql injection vulnerability that allows unauthenticated attackers to infer database contents by supplying unsafe sort keys to the public video listing ORDER BY clause. Attackers can extract users.recoverPass password reset tokens to take over any account with a publicly listed video, including administrators.

### 37. CVE-2026-145039｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:29.193)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:29.193 / 2026-12-04T20:19:23.500
- **官方描述（原文）**：SiYuan before 3.8.11 contains a stored cross-site scripting vulnerability in the protyle asset picker's renderAssetList, which inserts unescaped asset filenames via innerHTML. Attackers can supply a .sy.zip import with a malicious filename that runs script when the victim opens the asset picker, reaching Node APIs for code execution.

### 38. CVE-2026-145038｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:28.890)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:28.890 / 2026-12-04T17:19:29.090
- **官方描述（原文）**：SiYuan 3.8.8-alpha.4 before 3.8.11 contains a stored cross-site scripting vulnerability because the unused asset cleanup dialog for encrypted notebooks does not treat imported asset names as plain text. Attackers can supply a notebook archive with crafted asset names that execute script in the SiYuan interface when a victim imports it and opens the cleanup dialog, putting desktop files at risk.

### 39. CVE-2026-145025｜getgrav / grav
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:26.177)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:26.177 / 2026-12-04T20:19:23.310
- **官方描述（原文）**：Grav API plugin before 1.1.21 validates the client-supplied admin_base_url or Origin header with PHP parse_url() but places the raw string in password reset links, so a backslash-containing URL passes the host check while browsers resolve it to an attacker host. An unauthenticated attacker who knows a user's email address can request a reset via /api/v1/auth/forgot-password, and when the victim clicks the genuine emailed link the reset token is sent to the attacker, enabling account takeover including super-admins.

### 40. CVE-2026-144956｜SpectoLabs / Hoverfly
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T15:17:34.573)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T15:17:34.573 / 2026-12-04T15:17:34.733
- **官方描述（原文）**：Hoverfly before 1.12.17 contains an improper certificate validation vulnerability in GetHttpClient in core/http.go that disables upstream TLS verification when -client-authentication-ca-cert is unset. Network attackers intercepting traffic can impersonate upstream hosts with arbitrary certificates to read client-certificate-authenticated requests and return forged responses recorded into simulations.

### 41. CVE-2026-144884｜D-Link / DIR-505
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T21:17:56.150)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T21:17:56.150 / 2026-12-04T21:17:56.377
- **官方描述（原文）**：A vulnerability was determined in D-Link DIR-505 1.10B02. The affected element is the function get_input_entries of the file webfile_cgi.cgi of the component Web UI. Executing a manipulation can lead to stack-based buffer overflow. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized.

### 42. CVE-2026-144598｜sysadminsmedia / Homebox
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T02:17:04.693)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00863 / percentile=0.59832
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T02:17:04.693 / 2026-12-04T17:19:17.073
- **官方描述（原文）**：Homebox 0.22.0-rc.2 through 0.27.1 contains an authentication bypass vulnerability in UserService.LoginOIDC that allows attackers to take over existing accounts by matching unverified OIDC email addresses. Attackers can self-register at the configured identity provider with a victim's email to log in as that user, including superusers, and rebind the account to their OIDC identity.

### 43. CVE-2026-144579｜lexiforest / curl_cffi
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T02:17:00.767)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00653 / percentile=0.527
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T02:17:00.767 / 2026-12-04T18:17:30.467
- **官方描述（原文）**：curl_cffi 0.15.0 through 0.17.0 contains a server-side request forgery protection bypass in allow_redirects='safe' mode because is_internal_ip() omits 0.0.0.0 and IPv4-mapped IPv6 addresses. Malicious remote servers can redirect requests to 0.0.0.0 or ::ffff:-prefixed addresses to reach loopback services or cloud instance metadata and read the responses.

### 44. CVE-2026-141488｜EnterpriseDB / AIDB
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T02:16:58.067)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00576 / percentile=0.48953
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T02:16:58.067 / 2026-12-04T02:16:58.067
- **官方描述（原文）**：The AIDB MCP endpoint (edb-endpoints) in AIDB 7.7.0 through 7.8.0 authenticates HTTP Basic credentials by opening a Postgres connection with them, always from the database host over the local Unix socket as the operating system user that runs Postgres. When a pg_hba.conf line matching that connection uses a method that does not check a password, such as peer, trust or ident, the connection succeeds with any password. A client that can reach the endpoint can then run SQL as the admitted role. With a common packaged line such as local all postgres peer, or local all enterprisedb peer on EDB Postgres Advanced Server, that role is a superuser, which allows reading and changing all data and running operating system commands as the Postgres service account. The endpoint is disabled by default. EDB Postgres AI Agent Factory for AWS Marketplace versions 1.0 through 1.3 ship AIDB 7.8.0 with the endpoint enabled and a peer line for the enterprisedb superuser. AIDB 7.9.0 and Agent Factory 1.4 fix the issue.

### 45. CVE-2026-136376｜joomboost.com / JoomRecipe extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T13:17:14.140)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T13:17:14.140 / 2026-12-04T15:57:56.807
- **官方描述（原文）**：Joomla Extension - joomboost.com - SQL injection in search time filters in JoomRecipe extension 1.0.0-6.9.8 - The time filters of the recipe search were not properly validated before being used in an SQL query, leading to SQL injection.

### 46. CVE-2026-136369｜joomboost.com / JoomInvoice extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T12:18:34.207)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T12:18:34.207 / 2026-12-04T15:57:56.807
- **官方描述（原文）**：Joomla Extension - joomboost.com - Unauthenticated SQL injection in JoomInvoice extension 1.0.0-6.5.2 - Inputs of the search plugins, the "My invoices" date filter and the administrator search boxes were not properly escaped before being used in SQL queries, allowing SQL injection, partly without authentication.

### 47. CVE-2026-136364｜joomboost.com / JoomMedia extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T12:18:33.730)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T12:18:33.730 / 2026-12-04T15:57:56.807
- **官方描述（原文）**：Joomla Extension - joomboost.com - Unrestricted file upload in JoomMedia extension 1.0.0-6.1.5 - The upload functionality did not restrict executable and script file types such as php, svg and html, allowing users to upload dangerous files.

### 48. CVE-2026-136358｜joomboost.com / JoomMedia extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T12:18:33.100)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T12:18:33.100 / 2026-12-04T15:57:56.807
- **官方描述（原文）**：Joomla Extension - joomboost.com - Unauthenticated SQL injection in JoomMedia extension 1.0.0-6.1.5 - The list ordering parameter on public pages was not properly validated before being used in an SQL query, allowing unauthenticated SQL injection.

### 49. CVE-2026-130609｜DİA Yazılım Sanayi ve Ticaret A.Ş. / DİA ERP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T12:18:32.770)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T12:18:32.770 / 2026-12-04T22:18:11.843
- **官方描述（原文）**：Deserialization of untrusted data vulnerability in DİA Yazılım Sanayi ve Ticaret A.Ş. DİA ERP allows Cross Frame Scripting (XFS). This issue affects DİA ERP: before e300928f495bdcd09298d641f008d713584a024a.

### 50. CVE-2026-129109｜Tigera / Calico
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:05.470)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:05.470 / 2026-12-04T17:19:05.470
- **官方描述（原文）**：Calico installations managed by the Tigera Operator install a FlexVolume driver (nodeagent~uds/uds) on every Linux node by default, and the kubelet runs this driver as root on the host whenever a pod mounts a volume that uses it. The driver read the pod UID, pod name, namespace and service account from the volume options supplied with the mount request, and used the pod UID as a component of host filesystem paths without validating it. Kubernetes reserves those option keys for the kubelet, but the driver matched option keys by case-folding, so a pod creator could supply the values through an alternate spelling of a reserved key that the Kubernetes API server does not recognize as reserved. A user who can create pods in a namespace that does not enforce the Pod Security Standards restricted profile could therefore set a pod UID containing path traversal sequences and cause the driver to bind-mount a host directory of their choice, including the node's root filesystem, read-write into their pod. This allows escape from the container to root on the node. If the pod is scheduled on a control-plane node, the attacker can also read the cluster administrator credentials and the cluster CA private key, leading to full cluster compromise. The same weakness lets the pod cause a root-owned file to be written outside the driver's own directories, and choose the pod name, namespace and service account that the driver records as the workload's identity.

### 51. CVE-2026-126111｜dotCMS / dotCMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T21:17:48.510)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T21:17:48.510 / 2026-12-04T21:17:48.510
- **官方描述（原文）**：Missing secure processing in the XSLT transformer of the Velocity $xslttool view tool in dotCMS allows a back-end user who can author Velocity code that is allowed to call the tool (the Scripting Developer role, with scripting enabled through ENABLE_SCRIPTING) to call Java methods from an XSLT stylesheet and so execute arbitrary code on the server as the dotCMS service user. Whether the code runs depends on the Java runtime's default for XSLT extension functions: it is exploitable with a default configuration on releases that run on Java 21 or earlier, which includes every 25.07.10 LTS release and mainline releases through 26.06.02-01. Mainline releases 26.06.04-01 through 26.10.29-01 run on Java 25, which blocks extension functions by default, and are exploitable only when the JVM is started with extension functions enabled. Fixed in 26.11.02-01 and later: the tool's XSLT transformer now always enables secure processing, which disables extension functions regardless of the Java version.

### 52. CVE-2026-126106｜dotCMS / dotCMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T21:17:48.013)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T21:17:48.013 / 2026-12-04T21:17:48.013
- **官方描述（原文）**：An authentication bypass in the native password check (LoginFactory.passwordMatch) in dotCMS versions before 26.11.09-01 allowed a login to succeed when the supplied password equalled the account's stored password value, for any account whose stored value was not in the current secure hash format. Accounts created through SAML single sign-on, and LDAP or CAS directory accounts on some configurations, were stored with such values. An unauthenticated attacker who knew a directory account's login name, or who obtained the stored password value of a SAML-provisioned account, could sign in as that user through the native login, the REST authentication API and other password-checking paths, including as an administrator when the account held administrative roles. Default installations that use only local accounts with hashed passwords had no affected accounts. Fixed in 26.11.09-01 and later. Passwords are now compared only through the hash verifier, reserved placeholder values are rejected, and SAML, LDAP and CAS accounts are given a secure hash of a random secret.

### 53. CVE-2026-126099｜dotCMS / dotCMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T21:17:47.130)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T21:17:47.130 / 2026-12-04T21:17:47.130
- **官方描述（原文）**：The Velocity template sandbox (SecureIntrospectorImpl) in dotCMS through 26.11.03-01, and in the 25.07 LTS line, did not stop templates from reaching servlet container internals through the request and session objects. A back-end user who can edit templates, containers or widgets, without the CMS Administrator or Scripting Developer role, could use a container object to create an embedded script interpreter and run arbitrary Java code and operating system commands on the server. The original chain is blocked from 26.10.19-01; the remaining routes to the container objects are closed in 26.11.06-03 and later, where templates can no longer unwrap the request, response or session or call methods on servlet container, script interpreter, CDI, EL or JSP types.

### 54. CVE-2026-121827｜Zohocorp / Applications Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T12:18:32.290)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T12:18:32.290 / 2026-12-04T15:48:26.767
- **官方描述（原文）**：ZohoCorp ManageEngine Applications Manager versions 182800 and below were affected by an remote command execution vulnerability in the management socket.

### 55. CVE-2026-118325｜ZKTeco / BioTime Pro
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T23:16:49.997)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T23:16:49.997 / 2026-12-04T23:16:49.997
- **官方描述（原文）**：Hard-coded cryptographic key and initialization vector in password reset token validation in ZKTeco BioTime Pro versions before 2.0.2 allows attackers to obtain BioTime Pro administrative access via reading sensitive constants within an executable followed by authentication bypass

### 56. CVE-2026-118323｜ZKTeco / BioTime Pro
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T23:16:49.740)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T23:16:49.740 / 2026-12-04T23:16:49.740
- **官方描述（原文）**：Improper neutralization of special elements used in an OS command in language-management endpoint in ZKTeco BioTime Pro versions before 2.0.2 allows remote unauthenticated attackers to execute arbitrary code via OS command injection

### 57. CVE-2026-11705｜Arista Networks / TerminAttr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:14.870)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:14.870 / 2026-12-04T21:17:42.653
- **官方描述（原文）**：On affected platforms running Arista EOS with Streaming Telemetry Agent (TerminAttr) configured to run as TerminAttrRW, system data may be modified via a crafted set of packets.

### 58. CVE-2026-115991｜dotCMS / dotCMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:13.980)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:13.980 / 2026-12-04T20:19:13.980
- **官方描述（原文）**：Exposure of sensitive information in the content lock-check endpoints (PUT /api/content/canLock and GET /api/v1/content/_canlock) in dotCMS versions before 26.10.23-02, and 25.07.10 LTS before v23, allows anyone who can read a piece of content, including anonymous visitors under the default configuration, to obtain the full account record of the user who holds the lock on that content, including the email address, password hash and pending password reset data. When a privileged user such as an administrator has publicly readable content locked, an unauthenticated attacker can take over that account. A related flaw in the forgot-password endpoint (POST /api/v1/forgotpassword) disclosed user email addresses and confirmed which user IDs exist when login by user ID is enabled. Fixed in 26.10.23-02 and later: the lock-check endpoints return only the lock owner's display name, and only to back-end users, and the forgot-password endpoint gives the same response to every valid request.

### 59. CVE-2026-115977｜dotCMS / dotCMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:12.673)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:12.673 / 2026-12-04T20:19:12.673
- **官方描述（原文）**：Improper verification of SAML responses in the bundled dotSAML plugin in dotCMS versions prior to 26.10.22-01, and 25.07.10 LTS prior to v24, allows an unauthenticated remote attacker to sign in as any user, including an administrator, on sites where SAML authentication is configured. The SAML app's default Validation Type was "None", which skipped signature verification of the SAML response and assertion, and the service provider did not enforce the audience, validity window, destination, subject confirmation (recipient and InResponseTo) and one-time-use checks required by the SAML 2.0 Web Browser SSO profile. SAML is not enabled by default. Fixed in 26.10.22-01 and later, and in 25.07.10 LTS v24. Signed responses are now required by default (a stored "None" is treated as Response and Assertion and the option is removed), and every response is checked for issuer, audience, destination, recipient, InResponseTo, validity window and replay, with an allow-list of signature algorithms.

### 60. CVE-2026-115523｜dotCMS / dotCMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:11.803)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:11.803 / 2026-12-04T20:19:11.803
- **官方描述（原文）**：Improper authorization in the legacy push-publishing endpoint and environment management actions, combined with missing file name validation in the push-publish bundle receiver, in dotCMS versions from at least 4.1.0 up to 26.10.13-01 (25.07.10 LTS before v22) allows an authenticated back-end user with only publishing-queue or maintenance tool access, without administrator rights, to register a push-publishing endpoint with an authentication key of their choosing and use it to write files outside the bundle directory on the receiving server. This leads to remote code execution as the dotCMS service account. Fixed in 26.10.19-01 and later, and in 25.07.10 LTS v22. Creating or changing push-publishing endpoints and environments now requires an administrator or access to the Configuration tool, and the bundle receiver accepts only a plain bundle file name inside the bundles directory.

### 61. CVE-2026-105104｜Elinktek / UZ801 4G LTE USB Dongle
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T03:17:04.473)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.0078 / percentile=0.57275
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T03:17:04.473 / 2026-12-04T03:17:04.473
- **官方描述（原文）**：Use of hard-coded credentials in Elinktek UZ801 4G LTE USB Dongle firmware UFI003S_V03_ZX_DD_250226 and earlier allows unauthenticated attackers to gain administrative access to any device. The firmware contains multiple hard-coded passwords for web administration, WiFi access, IMEI modification, and SIM switching functions. These credentials are identical across all manufactured devices and cannot be changed by end users, allowing attackers who obtain the credentials through reverse engineering to access administrative functions on any device.

### 62. CVE-2026-105103｜Elinktek / UZ801 4G LTE USB Dongle
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T03:17:04.313)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00808 / percentile=0.5817
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T03:17:04.313 / 2026-12-04T03:17:04.313
- **官方描述（原文）**：A backdoor in Elinktek UZ801 4G LTE USB Dongle firmware UFI003S_V03_ZX_DD_250226 and earlier allows the manufacturer to maintain persistent remote control over all sold devices via a Command and Control server (imei.elinktek.cn:8090). The device automatically connects to the C2 server every 24 hours and transmits device telemetry including IMEI, ICCID, MAC address, serial number, firmware version, and WiFi SSID. The C2 server can respond with commands to: (1) remotely reboot the device, (2) perform factory reset erasing all user data, (3) change the web admin password, (4) change the WiFi password. The API also returns MQTT broker credentials enabling real-time bidirectional communication via imei.elinktek.cn:1883. The C2 API is unauthenticated and publicly accessible, allowing any attacker who knows a device IMEI and serial number to obtain MQTT credentials and send commands. This is an intentional backdoor, not a software vulnerability, as the C2 infrastructure is actively maintained and responds to requests.

### 63. CVE-2026-105101｜Elinktek / UZ801 4G LTE USB Dongle
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T03:17:03.023)
- **Risk**：WATCH / score 28；reasons：CVSS_HIGH(+12)、EPSS_ELEVATED(+8)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：0.069 / percentile=0.94243
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T03:17:03.023 / 2026-12-04T03:17:03.023
- **官方描述（原文）**：An OS command injection vulnerability in the ping diagnostic function (InternetState.java) in Elinktek UZ801 4G LTE USB Dongle firmware UFI003S_V03_ZX_DD_250226 and earlier allows unauthenticated attackers with network access to the device web interface to execute arbitrary commands as root via the pingAddress parameter. The vulnerable code passes user input directly to Runtime.getRuntime().exec() without sanitization. The device runs Android 4.4.4 with SELinux in permissive mode, maximizing impact.

### 64. CVE-2026-77461｜oras-project / oras-dotnet
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T18:17:38.843)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T18:17:38.843 / 2026-12-04T20:19:42.927
- **官方描述（原文）**：ORAS is a tool for working with OCI Artifacts. Prior to version 0.6.0, the auth client blindly follows the realm URL from the server's WWW-Authenticate: Bearer challenge header when exchanging credentials for tokens. A malicious or compromised registry can set realm to an attacker-controlled URL, causing the client to send user credentials (username/password via Basic auth, or refresh tokens/passwords via OAuth2 POST) to that URL. This issue has been patched in version 0.6.0.

### 65. CVE-2026-61830｜rabbitmq / cluster-operator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:58.063)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:58.063 / 2026-12-04T18:17:38.730
- **官方描述（原文）**：RabbitMQ Cluster Kubernetes Operator deploys and manages RabbitMQ clusters. Prior to version 2.21.0, a namespace-scoped user with create permission on RabbitmqCluster CRs — but no create pods or pods/exec permission — can inject arbitrary shell commands via spec.rabbitmq.envConfig. The operator writes this field verbatim into a ConfigMap, which is mounted at /etc/rabbitmq/rabbitmq-env.conf and sourced as a shell script by RabbitMQ's startup. No webhook or validation exists for this field's content. This issue has been patched in version 2.21.0.

### 66. CVE-2026-145357｜Metorial / metorial-platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T22:18:16.690)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T22:18:16.690 / 2026-12-04T22:18:16.690
- **官方描述（原文）**：Metorial Platform through commit 1b5ff9b contains an egress policy bypass vulnerability in the MCP runtime OAuth client that fails to enforce tenant allowlists on token refresh and redirects. Attackers controlling an OAuth discovery document or allowlisted token endpoint can use 307/308 redirects or rewritten token endpoints to exfiltrate refresh tokens, authorization codes, and client secrets.

### 67. CVE-2026-145353｜avahi / avahi
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T22:18:15.923)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T22:18:15.923 / 2026-12-04T22:18:15.923
- **官方描述（原文）**：Avahi through 0.9-rc5 contains an origin validation error in libavahi-client that allows unprivileged local users to deliver forged org.freedesktop.Avahi signals because filter_func() never verifies the D-Bus sender. Attackers can send forged ServiceResolver.Found signals to guessable resolver object paths to crash client processes via assertion failures or spoof resolved host names, addresses, ports and TXT data.

### 68. CVE-2026-145257｜mealie-recipes / mealie
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:30.747)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:30.747 / 2026-12-04T20:19:30.950
- **官方描述（原文）**：Mealie before 3.31.0 contains an HTML injection vulnerability that allows authenticated users with GROUP_INVITE permission to inject markup into invitation emails via an unvalidated token. Attackers can supply a token containing a double quote to POST /api/households/invitations/email, breaking the href attribute to send instance-branded phishing links to chosen recipients.

### 69. CVE-2026-145237｜istio / istio
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T21:17:57.197)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T21:17:57.197 / 2026-12-04T22:18:15.510
- **官方描述（原文）**：Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, istiod validates a proxy's Kubernetes token against the cluster named by the clusterid gRPC header but previously trusted the separate node-metadata CLUSTER_ID for cluster-scoped SDS authorization and secret lookup. A workload authenticated in cluster A can claim cluster B and receive kubernetes:// TLS private keys when the same namespace and service-account name is authorized there. This issue is fixed in versions 1.30.8 and 1.31.4.

### 70. CVE-2026-145192｜requarks / Wiki.js
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:55.240)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:55.240 / 2026-12-04T18:31:44.207
- **官方描述（原文）**：Wiki.js 3.0.0 before 3.3.0 contains an authorization bypass vulnerability that allows authenticated users to create pages in denied branches by submitting non-canonical paths. Attackers can send case-varied paths to POST /_api/sites/:siteId/pages, which are normalized after the case-sensitive write:pages check, publishing pages in protected branches and disclosing existing page paths.

### 71. CVE-2026-145190｜requarks / Wiki.js
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:54.830)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:54.830 / 2026-12-04T18:31:44.207
- **官方描述（原文）**：Wiki.js 3.0.0 before 3.3.0 contains an authorization bypass vulnerability that allows authenticated users to move pages into denied branches by supplying non-canonical, case-varied destination paths. Attackers can send a PUT request to the page path endpoint with a destination like HR/Announcement, which bypasses case-sensitive page rules and is stored under the protected lowercase branch, while 409 responses disclose existing protected paths.

### 72. CVE-2026-145188｜Internxt / drive-server-wip
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:54.393)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:54.393 / 2026-12-04T20:19:30.593
- **官方描述（原文）**：Internxt drive-server-wip before commit 6b47c44 logs full request bodies from failed password-change, signup and recovery requests, exposing encrypted passwords and key material. Attackers with log access can replay a logged currentPassword ciphertext at POST /auth/login/access to authenticate as accounts lacking two-factor authentication.

### 73. CVE-2026-145185｜Internxt / drive-server-wip
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:53.287)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:53.287 / 2026-12-04T18:44:01.470
- **官方描述（原文）**：Internxt drive-server-wip before commit 6a7801c contains an insufficient session expiration vulnerability in AuthUsecases.logout, which passes a seconds TTL as milliseconds to blacklistJwt. The token's jti blacklist entry expires about 1000 times too early, so attackers holding captured JWTs can reuse them after the victim logs out.

### 74. CVE-2026-145169｜Grokability / Snipe-IT
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:49.300)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:49.300 / 2026-12-04T17:19:49.483
- **官方描述（原文）**：Snipe-IT before 8.8.0 contains a path traversal vulnerability in the user CSV importer that allows authenticated users with import permission to delete files by storing relative paths in the avatar column. Attackers can import a crafted avatar value for their own account, then update their profile to trigger deleteExistingImage and remove other users' avatars, asset images, or barcodes in the public uploads directory.

### 75. CVE-2026-145167｜fb55 / domutils
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:48.930)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:48.930 / 2026-12-04T18:29:11.153
- **官方描述（原文）**：domutils 1.1.0 before 4.1.0 contains an uncontrolled recursion vulnerability in getText(), textContent() and innerText() in src/stringify.ts that allows attackers to exhaust the call stack. Attackers can supply HTML or XML documents with about 10,000 nested levels to trigger a RangeError, failing requests or terminating the Node.js process.

### 76. CVE-2026-145163｜wekan / Wekan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:48.157)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:48.157 / 2026-12-04T18:17:35.780
- **官方描述（原文）**：Wekan 10.92 before 12.69 contains an improper authorization vulnerability in the scoped importer that allows authenticated users to reference lists, swimlanes and cards of other boards. Attackers with write access to one board can send foreign listId, swimlaneId or cardId values to the POST /api/import/zip route or importScoped method to place imported cards inconsistently and probe for existing card ids.

### 77. CVE-2026-145093｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:43.457)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:43.457 / 2026-12-04T20:19:27.673
- **官方描述（原文）**：SiYuan before 3.8.11 contains an information disclosure vulnerability because getRecentUpdatedBlocks selects the sixteen newest paragraph blocks workspace-wide before applying publish-access filtering. Authenticated publish Readers can repeatedly poll POST /api/block/getRecentUpdatedBlocks and observe reduced row counts to infer recent edits in publish-disabled documents.

### 78. CVE-2026-145090｜FreeRDP / FreeRDP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:42.870)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:42.870 / 2026-12-04T20:19:27.343
- **官方描述（原文）**：FreeRDP before 3.33.1 contains a denial of service vulnerability in the Linux FUSE clipboard that allows malicious RDP servers to abort the client via an oversized file size response. Attackers can return a FILECONTENTS_SIZE value of 2^63, triggering a signed off_t assertion in write_file_attributes() that terminates the client process.

### 79. CVE-2026-145072｜laradashboard / laradashboard
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:39.000)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:39.000 / 2026-12-04T20:19:25.810
- **官方描述（原文）**：LaraDashboard through 1.5.2 contains a protection bypass vulnerability that allows remote attackers to evade per-IP daily registration limits, honeypot, and spam-name checks by registering through the OAuth callback flow. Attackers can repeatedly complete social login with distinct provider-verified emails via SocialAuthService::createUser() to mass-create accounts for spam or resource exhaustion.

### 80. CVE-2026-145056｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:35.763)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:35.763 / 2026-12-04T20:19:24.357
- **官方描述（原文）**：SiYuan before 3.8.11 contains an information disclosure vulnerability that allows authenticated Reader users to distinguish publish-denied blocks from nonexistent blocks via /api/block/getBlockKramdowns. Attackers can submit block IDs and compare empty-value success responses against failure responses to enumerate private notes and their publish-authorization state.

### 81. CVE-2026-145054｜laradashboard / laradashboard
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:33.953)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:33.953 / 2026-12-04T18:17:35.327
- **官方描述（原文）**：LaraDashboard through 1.5.2 contains a stored cross-site scripting vulnerability that allows users with menu.edit or menu.create permissions to inject JavaScript by saving a javascript: URI as a custom menu item target. Attackers can submit the payload through the admin menu items endpoint, which MenuItem::getUrl() renders unsanitized as an href in the public navigation, executing script in visitors' and administrators' sessions.

### 82. CVE-2026-145052｜stoatchat / stoatchat
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:33.370)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:33.370 / 2026-12-04T20:19:24.200
- **官方描述（原文）**：Stoatchat before 0.16.5 contains a missing authorization vulnerability that allows webhook executors to bypass MentionEveryone and MentionRoles permission checks. Attackers holding a webhook id and token can POST @everyone, @online, or role mentions to the webhook execute endpoint to mass-ping channel members with notification spam.

### 83. CVE-2026-145050｜FreeRDP / FreeRDP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:32.840)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:32.840 / 2026-12-04T18:17:35.037
- **官方描述（原文）**：FreeRDP from 3.31.1 before 3.33.1 contains an uninitialized pointer vulnerability in the Windows client's wf_cliprdr.c that allows malicious RDP servers to trigger an invalid free by growing the clipboard format-map array. Attackers can send a 32-format CLIPRDR list followed by another list, causing clear_format_map() to free uninitialized slots and crash the client.

### 84. CVE-2026-145045｜thorsten / phpMyFAQ
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:31.413)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:31.413 / 2026-12-04T18:17:34.847
- **官方描述（原文）**：phpMyFAQ before 4.2.0-RC.2 contains a stored cross-site scripting vulnerability that allows users with FAQ_EDIT rights to bypass SvgSanitizer using non-ASCII namespace prefixes. Attackers can upload SVG files containing prefixed script elements through the admin image upload endpoint, executing script in victims' sessions, including administrators, when served without a sandbox CSP.

### 85. CVE-2026-145032｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:27.653)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:27.653 / 2026-12-04T18:17:34.220
- **官方描述（原文）**：SiYuan before 3.8.11 contains a resource exhaustion vulnerability in the unauthenticated POST /api/system/loginAuth endpoint, which decodes attacker-controlled JSON without bounding the request body size. Unauthenticated attackers can send concurrent oversized JSON bodies, such as an extremely long authCode value, to drive excessive heap allocation and delay other requests, causing partial denial of service.

### 86. CVE-2026-145030｜WWBN / AVideo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:27.260)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:27.260 / 2026-12-04T18:17:34.067
- **官方描述（原文）**：WWBN AVideo 29.0 before 29.9.0 contains a cross-site scripting vulnerability in the YPTSocket plugin because the WebSocket handler copies selfURI from the connection token without validation. Unauthenticated attackers can mint a token from getWebSocket.json.php with a malicious webSocketSelfURI and connect, injecting HTML rendered unescaped in administrators' client-presence panels.

### 87. CVE-2026-145029｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:27.033)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:27.033 / 2026-12-04T17:19:27.207
- **官方描述（原文）**：SiYuan before 3.8.11 contains an uncontrolled resource consumption vulnerability that allows authenticated Reader-role users to exhaust kernel parser capacity via the getContentWordCount endpoint. Attackers can send deeply nested div elements in the Content field, which ContentStat parses without size or depth limits, degrading API availability.

### 88. CVE-2026-145027｜FreeRDP / FreeRDP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:26.623)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:26.623 / 2026-12-04T18:17:33.903
- **官方描述（原文）**：FreeRDP before 3.33.1 contains a use-after-free vulnerability in the optional RDP2TCP client channel that allows a malicious RDP server to trigger access to freed memory during disconnect. When the client enables RDP2TCP with a local helper, attackers can send channel data and close the connection so copyThread reads the freed Plugin state, potentially crashing the client.

### 89. CVE-2026-145023｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:25.770)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:25.770 / 2026-12-04T18:17:33.730
- **官方描述（原文）**：SiYuan before 3.8.11 contains an information disclosure vulnerability that allows authenticated publish Readers to retrieve hidden inline memo content through breadcrumb labels. Attackers can send POST requests to /api/block/getBlockBreadcrumbChildren for publish-visible documents to read private memo text appended to items[].name values.

### 90. CVE-2026-144964｜kite-org / Kite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T15:17:36.143)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T15:17:36.143 / 2026-12-04T17:19:24.537
- **官方描述（原文）**：Kite before 0.19.0 contains a blind server-side request forgery vulnerability that allows any authenticated user to make the server send requests by supplying a crafted image query parameter whose first segment is treated as a registry host. Attackers can target loopback, cluster-internal services, and cloud metadata services via redirects, using status codes and errors to probe internal network reachability.

### 91. CVE-2026-144961｜rqlite / rqlite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T15:17:35.550)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T15:17:35.550 / 2026-12-04T17:19:24.187
- **官方描述（原文）**：rqlite before 10.7.5 contains an improper authorization vulnerability that allows attackers holding a join-read-only or join-read-replica credential to remove voting nodes by sending crafted non-voter join requests. Attackers with Raft port access can reuse an existing voter's node ID or address to evict it, receive the replicated log, and shrink cluster fault tolerance.

### 92. CVE-2026-144952｜Unleash / Unleash
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T15:17:33.790)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T15:17:33.790 / 2026-12-04T16:12:31.020
- **官方描述（原文）**：Unleash 8.2.0 through 8.3.1 contains a rate limit bypass vulnerability in the rate-limit-middleware matchesRule check that allows unauthenticated attackers to evade limits by using case-variant request paths. Attackers can send requests to paths like /AUTH/SIMPLE/login, which Express routes case-insensitively, to brute-force passwords and bypass password reset email limits.

### 93. CVE-2026-144885｜SourceCodester / Secured E-Voting System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T21:17:56.430)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T21:17:56.430 / 2026-12-04T22:18:14.190
- **官方描述（原文）**：A vulnerability was identified in SourceCodester Secured E-Voting System 1.0. The impacted element is an unknown function of the file voter_signup.php of the component Voter Registration. The manipulation of the argument user_image leads to unrestricted upload. The attack is possible to be carried out remotely. The exploit is publicly available and might be used.

### 94. CVE-2026-144769｜vllm-project / vLLM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:20.313)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:20.313 / 2026-12-04T18:17:32.080
- **官方描述（原文）**：A security vulnerability has been detected in vllm-project vLLM up to 0.31.0. This issue affects the function validate_transfer_block_ids of the file vllm/distributed/kv_transfer/kv_connector/v1/moriio/moriio_layout.py of the component MoRIIO Connector. Such manipulation leads to information disclosure. The attack may be performed from remote. The exploit has been disclosed publicly and may be used. The pull request to fix this issue awaits acceptance.

### 95. CVE-2026-144745｜OpenBMB / Internet of Agents
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T15:17:32.670)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T15:17:32.670 / 2026-12-04T15:17:32.900
- **官方描述（原文）**：A vulnerability was determined in OpenBMB Internet of Agents up to 9d78e88e47160eb42ee1ee8538c05e1c2c47877a. Affected by this vulnerability is the function launch_goal of the file im_client/main.py of the component Client API. Executing a manipulation of the argument goal can lead to execution with unnecessary privileges. The attack may be launched remotely. The exploit has been publicly disclosed and may be utilized. This product operates on a rolling release basis, ensuring continuous delivery. Consequently, there are no version details for either affected or updated releases. The project was informed of the problem early through an issue report but has not responded yet.

### 96. CVE-2026-144740｜yinMrsir / chunyu-cms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T13:17:16.857)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T13:17:16.857 / 2026-12-04T17:19:19.860
- **官方描述（原文）**：A weakness has been identified in yinMrsir chunyu-cms up to 1.1.0. Impacted is the function streamFile of the file Nest-server/src/modules/common/upload/upload.controller.ts of the component Video Stream Endpoint. Executing a manipulation of the argument fileName can lead to path traversal. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 97. CVE-2026-144624｜jonschlinkert / remarkable
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T02:17:10.713)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.01121 / percentile=0.67287
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T02:17:10.713 / 2026-12-04T16:12:31.020
- **官方描述（原文）**：Remarkable through 2.0.1 contains a quadratic-time denial of service vulnerability in the autolink inline rule that allows remote unauthenticated attackers to exhaust CPU by submitting crafted Markdown. Attackers can send megabyte-sized input with many unclosed '<' characters, forcing repeated slice and indexOf scans that block the Node.js event loop for tens of seconds.

### 98. CVE-2026-144610｜fushengqian / fuint
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T02:17:07.327)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：0.00638 / percentile=0.52014
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T02:17:07.327 / 2026-12-04T17:19:17.570
- **官方描述（原文）**：Fuint through commit 567e2c8 contains an insecure direct object reference vulnerability that allows authenticated merchant administrators to read other merchants' orders because BackendOrderController.info skips the merchantId ownership check. Attackers with the order:detail permission can enumerate sequential order ids in GET /backendApi/order/info/{orderId} to expose goods, amounts, payment status and buyer details.

### 99. CVE-2026-144608｜fushengqian / fuint
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T02:17:06.900)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00512 / percentile=0.45204
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T02:17:06.900 / 2026-12-04T20:19:19.490
- **官方描述（原文）**：fuint through commit 567e2c8 contains an insecure direct object reference vulnerability that allows authenticated staff of one merchant to read other merchants' member coupons by supplying arbitrary userCouponId values. Attackers can enumerate sequential IDs to obtain live redemption codes, QR codes and stored-value balances, then redeem victims' coupons at the owning merchant.

### 100. CVE-2026-144510｜未確認 / Discourse
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T06:17:36.753)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00637 / percentile=0.51983
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T06:17:36.753 / 2026-12-04T17:19:15.013
- **官方描述（原文）**：A security vulnerability has been detected in Discourse up to 2026.10.1. This affects the function UserCreator.assign_signup_fields of the file lib/user_creator.rb of the component User Signup Custom User Field Handler. The manipulation of the argument user_fields leads to dynamically-determined object attributes. The attack can be initiated remotely. The exploit has been disclosed publicly and may be used. Upgrading to version 2026.10.2 mitigates this issue. The identifier of the patch is de73bfc87b0170783fa9c577d7f814e64a212219. The affected component should be upgraded.

### 101. CVE-2026-144509｜W3 Eden / Premium Packages Plugin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T05:19:08.490)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00719 / percentile=0.55241
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T05:19:08.490 / 2026-12-04T17:19:14.790
- **官方描述（原文）**：A weakness has been identified in W3 Eden Premium Packages Plugin up to 7.3.0 on WordPress. The impacted element is an unknown function of the file src/Api/Endpoints/CheckoutEndpoint.php of the component Checkout REST API. Executing a manipulation of the argument order_id can lead to missing authorization. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks. Upgrading to version 7.3.1 is sufficient to resolve this issue. You should upgrade the affected component.

### 102. CVE-2026-45710｜NeoRazorX / facturascripts
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T18:17:38.543)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 3.5 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T18:17:38.543 / 2026-12-04T20:19:40.900
- **官方描述（原文）**：FacturaScripts is an open source accounting and invoicing software. Prior to version 2026.2, WidgetVariante::renderVariantList (Core/Lib/Widget/WidgetVariante.php:298-330) and WidgetSubcuenta::renderSubaccountList (Core/Lib/Widget/WidgetSubcuenta.php:290-321) build the <tr onclick="..."> row for each modal hit by concatenating the user-controlled referencia / codsubcuenta field directly into a single-quoted JavaScript string literal inside an HTML onclick attribute. The defender's intuition is that Tools::noHtml (called in Variante::test() and Subcuenta::test()) replaces ' with the HTML entity &#39;, neutralising the JavaScript string break. The intuition is wrong: HTML attribute parsing decodes character references before the JavaScript fragment is parsed, so &#39; becomes a literal ' in the JavaScript context. An attacker who can store a value such as 1',alert(1),'2 in Variante.referencia (no special characters required, just one apostrophe) ends up with widgetVarianteSelect('id', '1',alert(1),'2'); executing in any user's browser the moment they open the variant-picker modal. This issue has been patched in version 2026.2.

### 103. CVE-2026-145194｜Mozilla / Bleach
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:55.957)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:55.957 / 2026-12-04T18:31:44.207
- **官方描述（原文）**：Bleach through 6.4.0 contains a cross-site scripting vulnerability because clean() omits URI protocol sanitization for the object data attribute and legacy codebase, classid, code, and archive attributes. When applications allow the object tag with data, attackers can supply javascript:, data:text/html, or file: URIs that bypass allowed protocols, loading attacker-controlled content for victims.

### 104. CVE-2026-145070｜surrealdb / surrealdb
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:38.597)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:38.597 / 2026-12-04T20:19:25.660
- **官方描述（原文）**：SurrealDB before 4.0.0 lacks namespace-creation authorization checks in DDL statements such as DEFINE FUNCTION, DEFINE PARAM, and DEFINE USER ON NS. Database- or namespace-level Editors holding a WebSocket or embedded SDK session authenticated before a root administrator dropped their namespace can execute DDL to silently recreate that namespace, empty, without root privileges.

### 105. CVE-2026-144968｜ThreeMammals / Ocelot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T15:17:37.087)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T15:17:37.087 / 2026-12-04T17:19:24.863
- **官方描述（原文）**：Ocelot through 25.0.3 contains a header spoofing vulnerability in AddHeadersToRequest.SetHeadersOnDownstreamRequest that allows authenticated attackers to inject identity headers via case-sensitive lookup. Attackers can send a mapped header like X-User-Id in different letter case so their value precedes the claim value, enabling impersonation or privilege escalation downstream.

### 106. CVE-2026-144821｜gz-yami / mall4j
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T20:19:22.660)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T20:19:22.660 / 2026-12-04T22:18:13.973
- **官方描述（原文）**：A vulnerability was identified in gz-yami mall4j up to 4.0. This affects an unknown part of the file yami-shop-bean/src/main/java/com/yami/shop/bean/app/param/OrderParam.java of the component Order Handler. Such manipulation leads to improper input validation. It is possible to launch the attack remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 107. CVE-2026-144777｜itsourcecode / Stock Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T18:17:32.540)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T18:17:32.540 / 2026-12-04T20:19:20.630
- **官方描述（原文）**：A weakness has been identified in itsourcecode Stock Management System 1.0. Affected by this issue is some unknown functionality of the file /php_action/editPayment.php. Executing a manipulation of the argument orderId can lead to sql injection. The attack can be executed remotely. The exploit has been made available to the public and could be used for attacks.

### 108. CVE-2026-144775｜未確認 / NocoBase
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:22.160)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:22.160 / 2026-12-04T18:17:32.297
- **官方描述（原文）**：A vulnerability was identified in NocoBase up to 2.2.45. Affected is the function BasicAuth.lostPassword of the file packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts. Such manipulation of the argument baseURL leads to open redirect. The attack may be launched remotely. The exploit is publicly available and might be used. Upgrading to version 2.2.46 is able to address this issue. The name of the patch is fc554e179e3edc8e164a9b0f56d02981c3e1433c. Upgrading the affected component is advised.

### 109. CVE-2026-144773｜liketrek / TREK
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:21.550)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:21.550 / 2026-12-04T20:19:20.383
- **官方描述（原文）**：A vulnerability was found in liketrek TREK up to 3.4.1. This affects an unknown function of the file server/src/nest/feeds/feeds.controller.ts of the component Public Calendar Feed Handler. The manipulation results in missing authorization. The attack can be launched remotely. The exploit has been made public and could be used. Upgrading to version 4.0.0 mitigates this issue. The patch is identified as 8c8cc2a727bbe5bd921893684159e77f4435e60d. Upgrading the affected component is recommended.

### 110. CVE-2026-144771｜未確認 / SGLang
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T17:19:20.970)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T17:19:20.970 / 2026-12-04T20:19:20.140
- **官方描述（原文）**：A flaw has been found in SGLang up to 0.5.23. The affected element is the function try_match_prefix of the file session/streaming_session.py of the component Unified Radix Cache. Executing a manipulation can lead to use after free. It is possible to launch the attack remotely. The exploit has been published and may be used. The pull request to fix this issue awaits acceptance.

### 111. CVE-2026-144744｜OpenBMB / Internet of Agents
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T15:17:32.407)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T15:17:32.407 / 2026-12-04T17:19:20.087
- **官方描述（原文）**：A vulnerability was found in OpenBMB Internet of Agents up to 9d78e88e47160eb42ee1ee8538c05e1c2c47877a. Affected is the function update_triggers of the file im_client/communication/task_management.py of the component Task Manager. Performing a manipulation of the argument task_identifiers results in denial of service. The attack may be initiated remotely. The exploit has been made public and could be used. This product uses a rolling release model to deliver continuous updates. As a result, specific version information for affected or updated releases is not available. The project was informed of the problem early through an issue report but has not responded yet.

### 112. CVE-2026-144741｜yinMrsir / chunyu-cms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T13:17:17.133)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T13:17:17.133 / 2026-12-04T15:17:31.920
- **官方描述（原文）**：A security vulnerability has been detected in yinMrsir chunyu-cms up to 1.1.0. The affected element is the function JobService.analysisinvokeTarget of the file Nest-server/src/modules/monitor/job/job.service.ts of the component Monitor Job Module. The manipulation of the argument invokeTarget leads to code injection. It is possible to initiate the attack remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 113. CVE-2026-144667｜immich-app / Immich
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T02:17:12.213)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：0.00476 / percentile=0.4275
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T02:17:12.213 / 2026-12-04T17:19:18.410
- **官方描述（原文）**：Immich before 3.4.0 contains an information disclosure vulnerability that allows shared-link key holders to confirm owner asset existence by bypassing upload-access checks in the checksum duplicate lookup. Attackers can send POST /api/assets with a candidate SHA-1 in the x-immich-checksum header to learn asset IDs, including locked or trashed assets.

### 114. CVE-2026-144512｜未確認 / Discourse
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T06:17:37.440)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00496 / percentile=0.44189
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T06:17:37.440 / 2026-12-04T18:17:30.240
- **官方描述（原文）**：A flaw has been found in Discourse up to 2026.9.0. Affected is the function TopicConverter#convert_to_private_message of the file app/models/topic_converter.rb of the component Page Publishing. This manipulation causes improper access controls. The attack may be initiated remotely. The exploit has been published and may be used. Upgrading to version 2026.10.0 is able to address this issue. Patch name: c02ca7b231a478cecaa514cca7913fbb90a7b0ae. Upgrading the affected component is recommended.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-80326｜Ping Identity / PingIDM
- **Title**：Ping Identity PingIDM Improper Preservation of Permissions Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00605 / percentile=0.5041
- **CISA KEV**：listed=true / date_added=2026-12-04 / due_date=2026-12-07
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Ping Identity PingIDM contains an improper preservation of permissions vulnerability that allows a lower privileged user to bypass field-level access controls through managed object copying. This could allow a user to obtain elevated privileges or gain unauthorized control over the application.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-80325｜Ping Identity / PingIDM
- **Title**：Ping Identity PingIDM Incorrect Permission Assignment for Critical Resource Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00697 / percentile=0.54434
- **CISA KEV**：listed=true / date_added=2026-12-04 / due_date=2026-12-07
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Ping Identity PingIDM contains an incorrect permission assignment for critical resource vulnerability that allows an authenticated user to use policy object validation to execute arbitrary scripts on the IDM server. This could allow a user to gain unauthorized control over the application.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-139934｜Microsoft / Azure API Management (APIM)
- **Title**：Microsoft Azure API Management Incorrect Authorization Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01499 / percentile=0.75151
- **CISA KEV**：listed=true / date_added=2026-12-04 / due_date=2026-12-07
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft Azure API Management contains an incorrect authorization vulnerability that allows an unauthenticated remote attacker to send specially crafted requests to affected APIM Classic instances and perform unauthorized administrative operations, including secrets-management operations.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-77526 | P3 / 38 | NeoRazorX / facturascripts | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-77432 | P3 / 38 | simukappu / activity_notification | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-45262 | P3 / 38 | NeoRazorX / facturascripts | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-93558 | WATCH / 0 | 未確認 / 未確認 | 未確認 | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-92728 | WATCH / 30 | Red Hat / Red Hat Enterprise Linux 10 | v3.1 8.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-45263 | WATCH / 30 | NeoRazorX / facturascripts | v3.1 8.0 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145364 | WATCH / 30 | istio / istio | v3.1 8.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145258 | WATCH / 30 | ag-ui-protocol / ag-ui-adk | v4.0 8.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145187 | WATCH / 30 | Internxt / drive-server-wip | v4.0 8.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145183 | WATCH / 30 | mullvad / gotatun | v4.0 8.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145165 | WATCH / 30 | fb55 / domutils | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145157 | WATCH / 30 | alfateam / orange-orm | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145083 | WATCH / 30 | Project-MONAI / MONAI | v4.0 7.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145074 | WATCH / 30 | siyuan-note / siyuan | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145068 | WATCH / 30 | FreeRDP / FreeRDP | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145059 | WATCH / 30 | FreeRDP / FreeRDP | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145043 | WATCH / 30 | stoatchat / stoatchat | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145020 | WATCH / 30 | siyuan-note / siyuan | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144817 | WATCH / 30 | EZVIZ / CS-C2C | v4.0 7.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144815 | WATCH / 30 | EZVIZ / CS-C2C | v4.0 7.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144813 | WATCH / 30 | Shenzhen Xiaopai Technology / LC2310-CSD53 | v4.0 7.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144743 | WATCH / 30 | D-Link / DIR-878 | v4.0 7.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144585 | WATCH / 30 | Veops / CMDB | v4.0 7.1 (HIGH) | 0.00705 / percentile=0.5471 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144412 | WATCH / 30 | mullvad / gotatun | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-64884 | WATCH / 28 | dotCMS / dotCMS | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-64883 | WATCH / 28 | dotCMS / dotCMS | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-47677 | WATCH / 28 | NeoRazorX / facturascripts | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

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

- Intelligence items：30；缺少 Vendor：1；缺少 Product：1；缺少 Title：27。
- EPSS 未確認：26；Exploitation status 未確認：4。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-05T08:38:09.133400+00:00`；Delta generated at：`2026-12-05T08:38:09.133400+00:00`。

---

## 可驗證資料來源

- **CVE-2026-80326** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-80326) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-80326) · [Vendor / Advisory (support.pingidentity.com)](https://support.pingidentity.com/s/article/PingIDM-SECADV202607) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-80325** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-80325) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-80325) · [Vendor / Advisory (support.pingidentity.com)](https://support.pingidentity.com/s/article/PingIDM-SECADV202607) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-139934** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139934) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139934) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934) · [Vendor / Advisory (techcommunity.microsoft.com)](https://techcommunity.microsoft.com/blog/integrationsonazureblog/rotating-credentials-in-azure-api-management/4575478) · [Vendor / Advisory (learn.microsoft.com)](https://learn.microsoft.com/en-us/azure/service-health/impacted-resources-security#viewing-impacted-resources-for-security-advisories-on-the-service-health-portal) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-93558** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-93558)
- **CVE-2026-77526** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77526)
- **CVE-2026-77432** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77432)
- **CVE-2026-45262** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-45262)
- **CVE-2026-92728** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-92728)
- **CVE-2026-45263** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-45263)
- **CVE-2026-145364** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145364)
- **CVE-2026-145258** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145258)
- **CVE-2026-145187** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145187)
- **CVE-2026-145183** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145183)
- **CVE-2026-145165** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145165)
- **CVE-2026-145157** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145157)
- **CVE-2026-145083** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145083)
- **CVE-2026-145074** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145074)
- **CVE-2026-145068** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145068)
- **CVE-2026-145059** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145059)
- **CVE-2026-145043** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145043)
- **CVE-2026-145020** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145020)
- **CVE-2026-144817** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144817)
- **CVE-2026-144815** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144815)
- **CVE-2026-144813** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144813)
- **CVE-2026-144743** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144743)
- **CVE-2026-144585** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144585) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144585)
- **CVE-2026-144412** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144412)
- **CVE-2026-64884** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-64884)
- **CVE-2026-64883** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-64883)
- **CVE-2026-47677** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-47677)
- **CVE-2026-145360** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145360)
- **CVE-2026-145359** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145359)
- **CVE-2026-145153** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145153)
- **CVE-2026-145055** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145055)
- **CVE-2026-145051** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145051)
- **CVE-2026-145040** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145040)
- **CVE-2026-145039** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145039)
- **CVE-2026-145038** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145038)
- **CVE-2026-145025** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145025)
- **CVE-2026-144956** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144956)
- **CVE-2026-144884** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144884)
- **CVE-2026-144598** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144598) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144598)
- **CVE-2026-144579** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144579) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144579)
- **CVE-2026-141488** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141488) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141488)
- **CVE-2026-136376** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136376)
- **CVE-2026-136369** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136369)
- **CVE-2026-136364** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136364)
- **CVE-2026-136358** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136358)
- **CVE-2026-130609** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130609)
- **CVE-2026-129109** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129109)
- **CVE-2026-126111** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-126111)
- **CVE-2026-126106** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-126106)
- **CVE-2026-126099** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-126099)
- **CVE-2026-121827** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-121827)
- **CVE-2026-118325** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-118325)
- **CVE-2026-118323** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-118323)
- **CVE-2026-11705** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-11705)
- **CVE-2026-115991** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115991)
- **CVE-2026-115977** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115977)
- **CVE-2026-115523** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115523)
- **CVE-2026-105104** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-105104) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-105104)
- **CVE-2026-105103** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-105103) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-105103)
- **CVE-2026-105101** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-105101) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-105101)
- **CVE-2026-77461** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77461)
- **CVE-2026-61830** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-61830)
- **CVE-2026-145357** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145357)
- **CVE-2026-145353** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145353)
- **CVE-2026-145257** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145257)
- **CVE-2026-145237** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145237)
- **CVE-2026-145192** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145192)
- **CVE-2026-145190** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145190)
- **CVE-2026-145188** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145188)
- **CVE-2026-145185** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145185)
- **CVE-2026-145169** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145169)
- **CVE-2026-145167** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145167)
- **CVE-2026-145163** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145163)
- **CVE-2026-145093** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145093)
- **CVE-2026-145090** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145090)
- **CVE-2026-145072** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145072)
- **CVE-2026-145056** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145056)
- **CVE-2026-145054** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145054)
- **CVE-2026-145052** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145052)
- **CVE-2026-145050** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145050)
- **CVE-2026-145045** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145045)
- **CVE-2026-145032** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145032)
- **CVE-2026-145030** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145030)
- **CVE-2026-145029** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145029)
- **CVE-2026-145027** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145027)
- **CVE-2026-145023** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145023)
- **CVE-2026-144964** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144964)
- **CVE-2026-144961** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144961)
- **CVE-2026-144952** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144952)
- **CVE-2026-144885** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144885)
- **CVE-2026-144769** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144769)
- **CVE-2026-144745** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144745)
- **CVE-2026-144740** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144740)
- **CVE-2026-144624** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144624) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144624)
- **CVE-2026-144610** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144610) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144610)
- **CVE-2026-144608** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144608) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144608)
- **CVE-2026-144510** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144510) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144510)
- **CVE-2026-144509** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144509) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144509)
- **CVE-2026-45710** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-45710)
- **CVE-2026-145194** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145194)
- **CVE-2026-145070** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145070)
- **CVE-2026-144968** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144968)
- **CVE-2026-144821** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144821)
- **CVE-2026-144777** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144777)
- **CVE-2026-144775** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144775)
- **CVE-2026-144773** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144773)
- **CVE-2026-144771** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144771)
- **CVE-2026-144744** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144744)
- **CVE-2026-144741** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144741)
- **CVE-2026-144667** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144667) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144667)
- **CVE-2026-144512** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144512) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144512)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
