# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**70** 筆符合目前門檻的重要變化；事件統計：EPSS_INCREASED=1、NEW_CVE=67、NEW_KEV=2。
- Intelligence 候選：**30** 筆；P1 **3**、P2 **0**、P3 **2**、WATCH **25**。
- Baseline：state / generated_at=2026-11-23T08:26:44.674356+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-134624、CVE-2026-133968、CVE-2026-115731。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **70** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-134624｜N-able / MailAssure
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00354 / percentile=0.2969
- **CISA KEV**：listed=true / date_added=2026-11-23 / due_date=2026-11-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-22T19:16:32.163 / 2026-11-24T05:18:22.773
- **官方描述（原文）**：N-able MailAssure (SpamExperts) contains a server-side request forgery vulnerability in the LDAP synchronization connection check that allows an authenticated API user to connect to arbitrary internal hosts and ports, determine which are reachable, and send crafted data to internal services.

### 2. CVE-2026-133968｜Project MONAI / MONAI Label
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.03664 / percentile=0.89921
- **CISA KEV**：listed=true / date_added=2026-11-23 / due_date=2026-11-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-20T19:18:51.670 / 2026-11-24T05:18:22.013
- **官方描述（原文）**：Project MONAI MONAI Label contains a path traversal vulnerability that allows an unauthenticated remote attacker to write arbitrary files outside the intended datastore directory, potentially resulting in remote code execution.

### 3. CVE-2026-115731｜Perforce / Puppet Enterprise
- **Delta event**：EPSS_INCREASED (from=0.01231; to=0.12839)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.12839 / percentile=0.96392
- **CISA KEV**：listed=true / date_added=2026-11-17 / due_date=2026-12-01
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-03T21:17:01.867 / 2026-11-18T05:19:01.130
- **官方描述（原文）**：Perforce Puppet Enterprise contains a deserialization of untrusted data vulnerability in Puppet’s report-processing code that allows a client with any CA-signed agent certificate to execute arbitrary code on the Puppet Server as the service user by submitting a report containing a crafted rich-data type through a PUT request. If the certificate authority automatically signs requests without strong verification, an unauthenticated network attacker can obtain a valid certificate and exploit the vulnerability.

### 4. CVE-2026-135161｜UseInterstellar / Interstellar
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T15:17:44.680)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T15:17:44.680 / 2026-11-23T16:17:36.583
- **官方描述（原文）**：Interstellar before 6.3.0 contains a server-side request forgery vulnerability that allows unauthenticated attackers to reach internal services by enabling allow_loopback_ips and allow_private_ips in wisp-js at startup. Attackers can open a wisp WebSocket that bypasses the Express password middleware and create TCP streams to loopback, internal hosts, or cloud metadata services.

### 5. CVE-2026-133469｜vatesfr / xen-orchestra
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T17:17:31.780)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T17:17:31.780 / 2026-11-23T19:17:32.197
- **官方描述（原文）**：XO (Xen Orchestra) is a solution to visualize, manage, backup and delegate your XCP-ng (or XenServer) infrastructure. Prior to 6.9.2 and 6.10.1, REST cookie parsing turns authenticationToken=j:%7B%7D into {}. REST authentication passes that object to the XO token provider without requiring a string. The token collection treats {} as an unfiltered lookup and returns its first token; the provider authenticates as that token's owner if it is unexpired. The authenticated /rest/v0/users/me/authentication_tokens route then returns reusable login token IDs. This vulnerability is actively exploited in the wild. This vulnerability is fixed in 6.9.2 and 6.10.1.

### 6. CVE-2026-135433｜fltk / fltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T18:17:13.857)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T18:17:13.857 / 2026-11-23T19:17:36.227
- **官方描述（原文）**：FLTK through 1.4.5 contains a heap buffer overflow vulnerability in Fl_BMP_Image::load_bmp_() that allows attackers to corrupt heap memory by supplying crafted BMP or ICO files. Attackers can specify very large image dimensions so the 32-bit row and alpha mask pointer offsets wrap, writing file-derived pixel bytes out of bounds to crash applications or possibly execute code.

### 7. CVE-2026-135209｜serveroshq / ServerOS Panel
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T16:17:38.423)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T16:17:38.423 / 2026-11-23T17:17:51.330
- **官方描述（原文）**：ServerOS Panel before 1.10.1 contains a decompression bomb vulnerability in DeploySourcePacker::extract() that allows authenticated users with manage-machines permission to bypass the 4 GB unpacked-size limit by under-declaring zip entry sizes. Attackers can upload a crafted archive via POST /machines/{machine}/sources whose entries inflate far beyond declared sizes, filling the host disk and denying service to all workspaces.

### 8. CVE-2026-134845｜pgjdbc / pgjdbc
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T17:17:49.613)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.4 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T17:17:49.613 / 2026-11-23T20:18:02.450
- **官方描述（原文）**：pgjdbc, the PostgreSQL JDBC Driver, does not enforce TLS for some settings that ask for it. When sslmode is not set, an ssl value such as 1, on, yes or verify-full gives sslmode=prefer, or no TLS before 42.2.5. A service given in the Properties instead of the URL is ignored, so the sslmode of its pg_service.conf entry is lost. BaseDataSource.setUrl() keeps an sslmode, channelBinding or gssEncMode that was set before it. An attacker on the network path can then read and change the traffic. Versions 9.4.1208 through 42.7.14 are affected, and 42.7.15 fixes the problem.

### 9. CVE-2026-134844｜pgjdbc / pgjdbc
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T17:17:49.487)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T17:17:49.487 / 2026-11-23T20:18:02.337
- **官方描述（原文）**：pgjdbc, the PostgreSQL JDBC Driver, uses unqualified operators and functions in the catalog queries of DatabaseMetaData, ResultSetMetaData and TypeInfoCache. A role with CREATE on a schema of the application's search_path can add an operator with an exact type match, and the server runs it with the privileges of the application's role. TypeInfoCache also resolves an unqualified type name such as interval by its own ranking. A domain with that name in another schema, even the temporary schema of another session, can be used instead, and its CHECK runs in the application's session. All versions before 42.7.15 are affected, and 42.7.15 fixes the problem.

### 10. CVE-2026-134842｜pgjdbc / pgjdbc
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T17:17:49.230)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T17:17:49.230 / 2026-11-23T20:18:02.117
- **官方描述（原文）**：pgjdbc, the PostgreSQL JDBC Driver, can quote a string parameter for the wrong value of standard_conforming_strings when preferQueryMode=simple is set. A statement, trigger or configuration reload can turn the setting off during a session. A parameter value with a backslash and a quote then ends the literal, and the rest of the value runs as SQL. Before 42.7.6 any session with the setting off was affected. The statement cache can also reuse a parse made under the other setting. With allowEncodingChanges=true and the EUC_JP or SJIS client encoding, the yen sign acts as a backslash. All versions before 42.7.15 are affected, and 42.7.15 fixes the problem.

### 11. CVE-2026-134841｜pgjdbc / pgjdbc
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T17:17:49.083)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T17:17:49.083 / 2026-11-23T20:18:02.007
- **官方描述（原文）**：pgjdbc, the PostgreSQL JDBC Driver, misreads some quoted text in its query parser. A `}` inside a literal ends a JDBC escape such as `{ts}`, and the rest of the literal is translated as SQL. A dollar quote whose tag has a non-ASCII symbol or space is not recognized. An `E''` string with a doubled quote is scanned as a standard string. `{fn right}` and `{fn timestampdiff}` with a negative argument produce a `--` comment. In each case text that the application quoted correctly can run as SQL with the privileges of the application's database role. All versions before 42.7.15 are affected, and 42.7.15 fixes the problem.

### 12. CVE-2026-9790｜Acer / Connect M6E 5G Portable WiFi Router
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-24T04:17:38.043)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-24T04:17:38.043 / 2026-11-24T04:17:38.043
- **官方描述（原文）**：Endpoints accessible without authentication from any WiFi client (e.g., /user/hasSimCard, /user/pooling, /api/device-info).

### 13. CVE-2026-93700｜WebPros / WHMCS
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T22:24:54.840)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T22:24:54.840 / 2026-11-23T22:24:54.840
- **官方描述（原文）**：An authenticated WHMCS client could potentially leverage this flaw to read sensitive configuration files on the WHMCS host, including database credentials, and to execute code on the server.

### 14. CVE-2026-70305｜Microsoft / Azure Portal
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T22:22:50.890)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T22:22:50.890 / 2026-11-23T22:22:52.337
- **官方描述（原文）**：Improper neutralization of input during web page generation ('cross-site scripting') in Azure Portal allows an unauthorized attacker to perform spoofing over a network.

### 15. CVE-2026-70193｜Microsoft / Microsoft SharePoint Online
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T22:22:36.660)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T22:22:36.660 / 2026-11-23T22:22:36.807
- **官方描述（原文）**：Improper limitation of a pathname to a restricted directory ('path traversal') in Microsoft Office SharePoint allows an authorized attacker to execute code over a network.

### 16. CVE-2026-69899｜Microsoft / Azure DevTest Labs
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T22:22:11.980)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T22:22:11.980 / 2026-11-23T22:22:12.103
- **官方描述（原文）**：Authentication bypass by spoofing in Azure DevTest Labs allows an unauthorized attacker to perform spoofing over a network.

### 17. CVE-2026-62841｜Microsoft / Azure Event Grid System
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T22:20:39.293)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T22:20:39.293 / 2026-11-23T22:20:39.423
- **官方描述（原文）**：Improper authentication in Azure Event Grid allows an unauthorized attacker to elevate privileges over a network.

### 18. CVE-2026-50691｜Microsoft / Microsoft 365 Copilot
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T22:20:16.553)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T22:20:16.553 / 2026-11-23T22:20:16.703
- **官方描述（原文）**：Improper authorization in M365 Copilot allows an authorized attacker to elevate privileges over a network.

### 19. CVE-2026-18530｜Lantronix / S2220 Series 2
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-24T02:17:47.313)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-24T02:17:47.313 / 2026-11-24T02:17:47.313
- **官方描述（原文）**：OS command injection in the a3cli restricted shell in Lantronix S2220 Series 2 allows an authenticated attacker to bypass shell restrictions and execute arbitrary operating system commands via unsanitized command substitution metacharacters, including backticks and $(), in parameters of permitted commands over SSH. This vulnerability is fixed in firmware version 1.3.37.

### 20. CVE-2026-135743｜FFmpeg / FFmpeg
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-24T04:17:33.657)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-24T04:17:33.657 / 2026-11-24T04:17:33.777
- **官方描述（原文）**：FFmpeg 4.3 before 9.1 contains a heap out-of-bounds read and write vulnerability in the dynaudnorm filter because cqueue_resize() miscalculates gain history queue element counts when gausssize changes at runtime. Attackers can send gausssize commands via asendcmd scripts or an unauthenticated azmq filter to corrupt heap memory, crashing the process or potentially executing code.

### 21. CVE-2026-135736｜FFmpeg / FFmpeg
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-24T04:17:32.500)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-24T04:17:32.500 / 2026-11-24T04:17:32.630
- **官方描述（原文）**：FFmpeg 4.4 before 9.1 contains a heap out-of-bounds read and write vulnerability in libavfilter/vf_deband.c that allows attackers to corrupt heap memory by sending a runtime coupling command. Attackers can send a 'deband coupling 1' command via sendcmd or an unauthenticated zmq filter, making chroma planes be processed at luma dimensions to crash the process or potentially execute code.

### 22. CVE-2026-135693｜rConfig / rConfig Core
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-24T01:17:33.157)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-24T01:17:33.157 / 2026-11-24T01:17:33.157
- **官方描述（原文）**：rConfig Core 8.0.0 before 8.2.17 and rConfig Pro before 8.4.0 contain a stored cross-site scripting vulnerability in the Config Search View Matches dialog, which renders configuration context via v-html without escaping. Attackers can place markup in device banners, interface descriptions, ACL remarks or SNMP locations to execute script in a user's session and read stored configurations containing secrets.

### 23. CVE-2026-135686｜TriliumNext / Trilium
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-24T01:17:31.963)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-24T01:17:31.963 / 2026-11-24T01:17:31.963
- **官方描述（原文）**：Trilium through 0.107.0 contains an sql injection vulnerability in updateNormalEntity() that allows malicious sync partners to inject SQL by supplying crafted entity names and column keys. Attackers can abuse /api/sync/changed or PUT /api/sync/update data to copy sessions, etapi_tokens and user_data into synced rows and write arbitrary database rows.

### 24. CVE-2026-135300｜pomerium / pomerium
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T17:17:54.230)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T17:17:54.230 / 2026-11-23T17:17:54.230
- **官方描述（原文）**：Pomerium from 0.30.0 before 0.34.0 contains an authentication bypass vulnerability in the MCP token endpoint that skips client secret verification for client_secret_basic clients. Attackers holding an intercepted authorization code or refresh token can redeem it at /.pomerium/mcp/token with any secret to obtain the victim's access tokens.

### 25. CVE-2026-135211｜dataelement / BISHENG
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T16:17:38.787)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T16:17:38.787 / 2026-11-23T16:17:38.940
- **官方描述（原文）**：BISHENG before 3.0.0 contains a missing authentication vulnerability in the /api/v2/workflow/invoke and /api/v2/workflow/stop routes that allows unauthenticated attackers to run workflows as the administrator. Attackers knowing a workflow UUID can supply an override replacing a Code node's code parameter with Python passed to exec(), achieving remote code execution, or stop other users' workflow sessions.

### 26. CVE-2026-135208｜kerberos-io / Kerberos Agent
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T16:17:38.250)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T16:17:38.250 / 2026-11-23T16:17:38.250
- **官方描述（原文）**：Kerberos Agent before 3.14.4 contains an authentication bypass vulnerability that allows unauthenticated attackers to forge administrator tokens because JWTMiddleWare() falls back to the hard-coded key TOBECHANGED. Attackers can sign HS256 tokens with arbitrary username and role claims to access /api and /config routes, exposing RTSP, ONVIF, Hub and encryption keys, rewriting configuration, and stopping the camera.

### 27. CVE-2026-135202｜wpconnectco / Orders Sync to Airtable for WooCommerce
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-24T06:17:08.080)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-24T06:17:08.080 / 2026-11-24T06:17:08.197
- **官方描述（原文）**：Several plugins for WordPress published by WP connect (Orders Sync to Airtable for WooCommerce, Add-On for Contact Form 7 to Notion, WP Sync for Notion – Notion to WordPress, Add-On for Contact Form 7 to Airtable, Add-on Brevo for Gravity Forms, and Air WP Sync – Airtable to WordPress) contain embedded malicious code (a backdoor) in the versions listed. The affected releases unconditionally load a backdoor module (includes/airwp-online.php) that runs on every request via the 'init' hook and on a half-hourly WP-Cron event, sends site information (site URL, PHP, WordPress and OS versions, and the server user) to a remote command-and-control server at tascredit-pay.com with TLS certificate verification disabled, and executes the PHP code returned by that server via eval(). The module also accepts queued commands that run shell commands, read, write and delete arbitrary files, query arbitrary database tables, dump the users table including password hashes, drop a webshell into the uploads directory, and install persistent hourly code execution. This makes it possible for unauthenticated attackers in control of the remote server, or able to intercept its traffic, to execute arbitrary code on the server and fully compromise affected sites. All affected plugins have been closed on WordPress.org and no patched versions are available; we strongly recommend uninstalling them and running a complete malware scan.

### 28. CVE-2026-135174｜Softaculous / Virtualizor
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T15:17:46.683)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T15:17:46.683 / 2026-11-23T16:17:37.520
- **官方描述（原文）**：Softaculous Virtualizor before 3.2.9 contains an SQL injection vulnerability in enduser/auth_callback.php that allows unauthenticated attackers to bypass authentication via OAuth-returned email addresses. Attackers can register an OAuth provider account with an email containing SQL syntax to complete social login as the administrator account.

### 29. CVE-2026-135171｜Wing FTP Software / Wing FTP Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T15:17:46.237)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T15:17:46.237 / 2026-11-23T15:17:46.237
- **官方描述（原文）**：Wing FTP Server before 8.2.8 contains a predictable session identifier vulnerability that allows unauthenticated attackers to hijack administrator sessions by deriving identifiers from process, time, ServerID, and client IP state. Attackers can enumerate candidate identifiers using the service_get_license.html endpoint as a validity oracle and replay live sessions to gain administrative control including the Lua console.

### 30. CVE-2026-135163｜okou-ai / okou
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T15:17:45.000)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T15:17:45.000 / 2026-11-23T16:17:36.723
- **官方描述（原文）**：Okou API before 1.762.0 contains a missing authentication vulnerability in its Microsoft Teams, legacy Slack, and GitHub App integration OAuth flows that trusts caller-supplied userId and orgId values. Unauthenticated attackers who know a member's identifiers can complete the flow with their own external account to bind that identity or installation to the victim's Okou user and organization.

### 31. CVE-2026-134882｜TOTOLINK / A7100RU
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T09:17:05.653)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：0.02524 / percentile=0.85271
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T09:17:05.653 / 2026-11-23T09:17:05.840
- **官方描述（原文）**：A weakness has been identified in TOTOLINK A7100RU 7.4cu.2313_B20191024. This issue affects the function exportOvpn of the file /cgi-bin/cstecgi.cgi of the component CGI Handler. This manipulation of the argument Username causes os command injection. The attack is possible to be carried out remotely.

### 32. CVE-2026-134401｜Google / Chrome
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-24T00:17:30.460)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-24T00:17:30.460 / 2026-11-24T02:17:46.930
- **官方描述（原文）**：Improper input validation in Variations in Google Chrome prior to 158.0.8127.88 allowed a remote attacker to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### 33. CVE-2026-130169｜Significant-Gravitas / AutoGPT
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T23:17:04.220)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T23:17:04.220 / 2026-11-23T23:17:04.347
- **官方描述（原文）**：AutoGPT is a workflow automation platform for creating, deploying, and managing continuous artificial intelligence agents. In versions 0.6.26 through 0.7.4, AutoGPT Platform ships a publicly known, hardcoded default JWT verification key in backend/.env.default and autogpt_platform/.env.default. Because HS256 is symmetric, anyone who knows the secret can forge valid JWTs for any user or for the admin role, bypassing authentication and authorization without user interaction. This issue is fixed in version 0.8.0.

### 34. CVE-2026-128798｜Acer / Connect M6E 5G Portable WiFi Router
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-24T06:17:07.803)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-24T06:17:07.803 / 2026-11-24T06:17:07.803
- **官方描述（原文）**：Any connected WiFi client can fetch device info and meeting recording metadata without credentials.

### 35. CVE-2026-128797｜Acer / Connect M6E 5G Portable WiFi Router
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-24T06:17:07.683)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-24T06:17:07.683 / 2026-11-24T06:17:07.683
- **官方描述（原文）**：Web administration panel (port 8080) binds to all network interfaces including public IPv6 addresses, making internal API endpoints reachable over WAN without firewall protection (related to CVE-2026-50224).

### 36. CVE-2026-128791｜Acer / Connect M6E 5G Portable WiFi Router
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-24T04:17:22.243)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-24T04:17:22.243 / 2026-11-24T04:17:22.243
- **官方描述（原文）**：Any WiFi client can send HTTP DELETE to /meeting-recording/delete to permanently delete files without authentication.

### 37. CVE-2026-121613｜ifm / O3D301
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T10:17:15.397)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T10:17:15.397 / 2026-11-23T15:17:28.307
- **官方描述（原文）**：Missing authentication and authorization on an exposed interface allows an unauthenticated remote attacker to send arbitrary commands to the affected component, which can force a device reboot or let the attacker upload malicious firmware.

### 38. CVE-2026-118286｜Microsoft / Azure Site Recovery
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T22:19:30.903)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T22:19:30.903 / 2026-11-23T22:19:31.057
- **官方描述（原文）**：Improper access control in Azure Site Recovery allows an unauthorized attacker to elevate privileges over a network.

### 39. CVE-2026-118285｜Microsoft / Azure Machine Learning
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T22:19:30.710)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T22:19:30.710 / 2026-11-23T22:19:30.860
- **官方描述（原文）**：Server-side request forgery in Azure Machine Learning allows an authorized attacker to elevate privileges over a network.

### 40. CVE-2026-115899｜Cribl / Cribl Stream
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T09:17:05.010)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00721 / percentile=0.54895
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T09:17:05.010 / 2026-11-23T09:17:05.010
- **官方描述（原文）**：An attacker must control pagination data returned by an upstream API or service queried by an existing REST Collector. The Collector must use affected response-based pagination and process the crafted data during a job run. Successful exploitation executes code with the Worker service account's permissions.

### 41. CVE-2026-114203｜ASUS / GPU Tweak III
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-24T02:17:46.410)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-24T02:17:46.410 / 2026-11-24T02:17:46.410
- **官方描述（原文）**：An Improper Neutralization of Special Elements used in an OS Command（'OS Command Injection') in the ASUS GPU Tweak III allows a remote user to execute arbitrary OS commands via a crafted request to an HTTP endpoint of the service. Refer to the ' Security Update for ASUS GPU Tweak III ' section on the ASUS Security Advisory for more information.

### 42. CVE-2026-113824｜Microsoft / Microsoft Clarity
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T22:19:04.970)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T22:19:04.970 / 2026-11-23T22:19:05.307
- **官方描述（原文）**：Authorization bypass through user-controlled key in Microsoft Clarity allows an unauthorized attacker to elevate privileges over a network.

### 43. CVE-2026-109490｜Microsoft / Microsoft Entra
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T22:18:30.130)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T22:18:30.130 / 2026-11-23T22:18:30.440
- **官方描述（原文）**：Improper neutralization of input during web page generation ('cross-site scripting') in Authentication Methods Portal Extension allows an unauthorized attacker to elevate privileges over a network.

### 44. CVE-2026-109480｜Microsoft / Profile Data Roaming Service (PDRS)
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T22:18:29.133)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T22:18:29.133 / 2026-11-23T22:18:29.550
- **官方描述（原文）**：Server-side request forgery in Profile Data Roaming Service (PDRS) allows an authorized attacker to elevate privileges over a network.

### 45. CVE-2026-103788｜Dell / Enterprise Sonic Distribution
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T17:17:28.087)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T17:17:28.087 / 2026-11-23T17:17:28.087
- **官方描述（原文）**：Dell Enterprise Sonic Distribution, versions prior to 4.6.1, contains an OS Command Injection vulnerability. An unauthenticated adjacent network attacker could potentially exploit this vulnerability, leading to arbitrary command execution. This vulnerability is considered critical as it may allow unauthenticated command execution.

### 46. CVE-2026-103782｜Dell / Enterprise Sonic Distributio
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T16:17:25.380)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T16:17:25.380 / 2026-11-23T17:17:27.310
- **官方描述（原文）**：Dell Enterprise Sonic Distribution, versions prior to 4.6.1, contains an Argument Injection vulnerability. A low privileged remote attacker could potentially exploit this vulnerability, leading to arbitrary command execution and unauthorized access to filesystem resources.

### 47. CVE-2026-101864｜EUSurvey / EUSURVEY
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T23:17:01.373)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T23:17:01.373 / 2026-11-23T23:17:01.373
- **官方描述（原文）**：EUSurvey through 1.6, prior to commit a4161a9, contains a weak password recovery mechanism that allows attackers who obtain a still-valid password-reset link to take over accounts that use a local EUSurvey password. The /auth/reset/ flow checks only the age of a reset code and does not invalidate it after the password is changed, and issuing a newer link leaves earlier links active, so a used or superseded link remains valid for up to 24 hours from issuance and can be reused to set a new password, sign in as the affected user, and lock that user out.

### 48. CVE-2026-135444｜MediaArea / MediaInfoLib
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T18:17:15.633)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T18:17:15.633 / 2026-11-23T22:20:14.523
- **官方描述（原文）**：MediaInfoLib before 26.10 contains an out-of-bounds read vulnerability in File_Mpegv::Streams_Fill() that allows attackers to read adjacent memory via an uninitialized chroma_format index. Attackers can craft media files that reach Streams_Fill() before Synched_Init(), crashing MediaInfo or embedding applications and possibly exposing static memory in parser output.

### 49. CVE-2026-135442｜MediaArea / MediaInfoLib
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T18:17:15.337)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T18:17:15.337 / 2026-11-23T19:17:36.487
- **官方描述（原文）**：MediaInfoLib before 26.10 contains an out-of-bounds read vulnerability in the MPEG-4 Visual parser that allows attackers to read global memory via an uninitialized frame_rate_code index into Mpegv_frame_rate. Attackers can supply a crafted MP4 file that forces stream finalization before parser synchronization, crashing the process or leaking adjacent memory into the reported frame rate.

### 50. CVE-2026-135440｜MediaArea / MediaInfoLib
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T18:17:14.963)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T18:17:14.963 / 2026-11-23T21:17:02.327
- **官方描述（原文）**：MediaInfoLib before 26.10 contains a heap use-after-free vulnerability in the Vorbis setup header parser that allows attackers to trigger reads of freed memory via crafted files. Attackers can supply a crafted Ogg/Vorbis file that makes File_Vorbis::Setup() return early without BS_End_LE(), leaving a stale bitstream pointer that causes crashes or heap disclosure.

### 51. CVE-2026-135435｜daptin / daptin
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T18:17:14.163)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T18:17:14.163 / 2026-11-23T21:17:02.193
- **官方描述（原文）**：Daptin before 0.13.61 contains an incorrect authorization vulnerability that allows authenticated users to overwrite restricted contacts by sending CardDAV PUT requests to existing contacts. Attackers holding address book Update permission can bypass per-contact row permissions in PutAddressObject to modify protected contacts and confirm their existence.

### 52. CVE-2026-135286｜slackero / phpwcms
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T17:17:51.853)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T17:17:51.853 / 2026-11-23T20:18:03.887
- **官方描述（原文）**：phpwcms before 1.9.53, 1.12.7 and 2.0.0-beta.4 contains a host header poisoning vulnerability that allows unauthenticated attackers to control password reminder links by sending a forged X-Forwarded-Host header. Attackers can submit the public password reminder form for a victim so the emailed {LOGIN_URL} points to an attacker host, capturing the new password when the victim logs in there.

### 53. CVE-2026-135213｜Worklenz / worklenz
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T16:17:39.177)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T16:17:39.177 / 2026-11-23T17:17:51.463
- **官方描述（原文）**：Worklenz before 3.4.3 contains an insecure direct object reference vulnerability in GET /api/v1/activity-logs/:id that allows authenticated users to read other teams' task activity logs because it lacks the verifyTaskAccess middleware. Attackers who know another team's task UUID can retrieve reporter and assignee names and avatars plus the full timeline of status, priority, label and estimation changes.

### 54. CVE-2026-135177｜LibRaw / LibRaw
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T15:17:47.210)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.7 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T15:17:47.210 / 2026-11-23T16:17:37.770
- **官方描述（原文）**：LibRaw through 0.22.3 contains an out-of-bounds read vulnerability in LibRaw::pentax_4shot_load_raw() that allows attackers to crash applications by scanning tiff_ifd[] beyond its 10 entries. Attackers can supply a crafted four-frame Pentax DNG with too few IFDs matching the raw dimensions to cause denial of service when LIBRAW_RAWOPTIONS_PENTAX_PS_ALLFRAMES is enabled.

### 55. CVE-2026-135176｜LibRaw / LibRaw
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T15:17:47.027)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T15:17:47.027 / 2026-11-23T16:17:37.647
- **官方描述（原文）**：LibRaw 0.22.3 contains a heap out-of-bounds write vulnerability in LibRaw::xtrans_interpolate() that allows attackers to corrupt heap memory via crafted X-Trans raw files. When wavelet denoising threshold or chromatic aberration correction is enabled, the destimage buffer is sized from halved iwidth/iheight but indexed at full width, causing writes of file-derived pixel values beyond the allocation and crashes.

### 56. CVE-2026-135172｜q2a / question2answer
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T15:17:46.377)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T15:17:46.377 / 2026-11-23T16:17:37.357
- **官方描述（原文）**：Question2Answer through 1.8.8 contains a server-side request forgery vulnerability in the qa-include/ajax/version.php admin version-check handler that allows authenticated administrators to make the server send arbitrary HTTP GET requests. Attackers can supply a loopback, private-network, or cloud metadata address in the uri POST parameter with isCore=true to read internal service responses returned in the Ajax output.

### 57. CVE-2026-135168｜msgpack / msgpack-c
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T15:17:45.803)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T15:17:45.803 / 2026-11-23T16:17:37.087
- **官方描述（原文）**：msgpack-c C++ library cpp-3.0.0 through cpp-9.0.0, when built with MSGPACK_USE_X3_PARSE, contains an out-of-bounds heap read in x3_parse.hpp due to assuming contiguous input. Attackers can supply msgpack str, bin or ext values unpacked from non-contiguous containers like std::deque, causing memcpy past storage blocks and disclosing adjacent heap memory.

### 58. CVE-2026-135167｜LibRaw / LibRaw
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T15:17:45.627)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T15:17:45.627 / 2026-11-23T16:17:36.970
- **官方描述（原文）**：LibRaw 0.22.0 through 0.22.3 contains a heap out-of-bounds read vulnerability in HuffTable::len() because parse_dht() stores Huffman DC symbols without validating them as difference categories. Attackers can supply a crafted TIFF/ARW file with oversized Huffman symbols in a Sony YCbCr lossless JPEG stream to crash applications decoding it, causing denial of service.

### 59. CVE-2026-135154｜tolgee / Tolgee
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T15:17:42.923)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T15:17:42.923 / 2026-11-23T15:17:42.923
- **官方描述（原文）**：Tolgee before 3.242.5 fails to enforce email verification on the TOTP enable and recovery-code regeneration endpoints, allowing attackers to enroll MFA on unverified accounts via the @BypassEmailVerification annotation. Attackers can register with a victim's email, enroll an attacker-controlled TOTP factor through PUT /v2/user/mfa/totp, and permanently lock the legitimate owner out after verification and password reset.

### 60. CVE-2026-135120｜RainyGao / DocSys
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T20:18:03.057)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T20:18:03.057 / 2026-11-23T21:17:01.427
- **官方描述（原文）**：A security flaw has been discovered in RainyGao DocSys up to 2.02.91. Affected by this vulnerability is the function downloadDocRS of the file src/com/DocSystem/controller/DocController.java. Performing a manipulation of the argument path results in path traversal. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks. The project was informed of the problem early through an issue report but has not responded yet.

### 61. CVE-2026-134927｜未確認 / phpBB
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T14:17:25.257)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T14:17:25.257 / 2026-11-23T16:17:35.927
- **官方描述（原文）**：A weakness has been identified in phpBB up to 3.3.19. Affected by this vulnerability is the function phpbb_get_user_rank of the file includes/acp/acp_ranks.php of the component Ranks Handler. This manipulation of the argument rank_image causes cross site scripting. Remote exploitation of the attack is possible. The vendor confirms: "We have reviewed the report and intend to address the issue as part of our ongoing security hardening efforts. Given that exploitation requires authenticated administrative access, we consider this a low-priority issue. We will aim to include a fix in our next release and will notify you once it is available."

### 62. CVE-2026-134892｜SourceCodester / Cosmetics and Beauty Product Online Store
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T12:18:16.557)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T12:18:16.557 / 2026-11-23T17:17:50.860
- **官方描述（原文）**：A security vulnerability has been detected in SourceCodester Cosmetics and Beauty Product Online Store 1.0. This vulnerability affects unknown code of the file admin/orders/view_order.php of the component Admin Order Management. The manipulation of the argument ID leads to sql injection. The attack is possible to be carried out remotely. The exploit has been disclosed publicly and may be used.

### 63. CVE-2026-134883｜未確認 / osCommerce
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T10:17:15.770)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T10:17:15.770 / 2026-11-23T13:17:05.430
- **官方描述（原文）**：A security vulnerability has been detected in osCommerce 4.14.63493. Impacted is the function actionOrdersbatch of the file lib/backend/controllers/OrdersController.php of the component Orders Batch Processing. Such manipulation of the argument orders leads to sql injection. The attack may be performed from remote. The vendor was contacted early about this disclosure but did not respond in any way.

### 64. CVE-2026-134847｜pgjdbc / pgjdbc
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T17:17:49.870)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T17:17:49.870 / 2026-11-23T20:18:02.670
- **官方描述（原文）**：pgjdbc, the PostgreSQL JDBC Driver, cuts the weight and scale of a BigDecimal to 16 bits when it sends the value in binary, which is the default. The server then stores a different number without an error. For example 999999.99e-262144 is stored as 999999.99, so a tiny value can pass a range check and be stored as a large one. The driver also computes 10 to the power of the scale first, so a short value such as 1e-200000000 keeps a thread busy for minutes. Versions 42.3.0 through 42.7.14 are affected, and 42.7.15 fixes the problem.

### 65. CVE-2026-134846｜pgjdbc / pgjdbc
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T17:17:49.740)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T17:17:49.740 / 2026-11-23T20:18:02.560
- **官方描述（原文）**：pgjdbc, the PostgreSQL JDBC Driver, does not check the token state that GSSContext.unwrap() reports on a GSS-encrypted connection. An attacker on the network path can replay an earlier server packet from the same connection, and the driver accepts it as the answer to the current query. The driver also shares one MessageProp between reading and writing. One integrity-only packet from the server then makes the driver send later SQL and parameters without encryption. Only connections with gssEncMode=prefer or require that start GSS encryption are affected. Versions 42.2.15 through 42.7.14 are affected, and 42.7.15 fixes the problem.

### 66. CVE-2026-125683｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T11:16:58.793)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T11:16:58.793 / 2026-11-23T19:17:31.570
- **官方描述（原文）**：A flaw was found in QEMU's NBD server. A remote attacker can crash qemu-nbd, qemu-storage-daemon, or qemu-system by sending NBD_OPT_SET_META_CONTEXT or NBD_OPT_LIST_META_CONTEXT with a declared option length exceeding the actual payload, triggering an assertion failure and denial of service.

### 67. CVE-2026-135090｜humhub / lets-meet
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T19:17:35.400)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T19:17:35.400 / 2026-11-23T20:18:02.897
- **官方描述（原文）**：A vulnerability was determined in humhub lets-meet up to 1.2.1. Affected by this vulnerability is the function NewInviteNotification::html of the file notifications/NewInviteNotification.php of the component Notification Rendering. Executing a manipulation can lead to cross site scripting. The attack may be performed from remote. The exploit has been publicly disclosed and may be utilized. Upgrading to version 1.2.2 addresses this issue. This patch is called 6c82534ffcb90e74229671a76caef1a8285c5190. Upgrading the affected component is advised.

### 68. CVE-2026-135088｜ONLYOFFICE / onlyoffice-humhub
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T19:17:34.993)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T19:17:34.993 / 2026-11-23T21:17:01.290
- **官方描述（原文）**：A vulnerability has been found in ONLYOFFICE onlyoffice-humhub up to 4.0.0. This impacts the function html of the file notifications/Mention.php of the component Mention Notification Handler. Such manipulation of the argument Comment leads to cross site scripting. The attack can be executed remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 69. CVE-2026-135081｜vijaythapa333 / django-student-management-system
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T18:17:12.673)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T18:17:12.673 / 2026-11-23T19:17:34.707
- **官方描述（原文）**：A vulnerability was identified in vijaythapa333 django-student-management-system up to 0d96e62cc4e996e3e77bec1b8e3da3980edf8889. This vulnerability affects unknown code of the file student_management_app/StaffViews.py. Such manipulation leads to authorization bypass. It is possible to launch the attack remotely. The exploit is publicly available and might be used. This product takes the approach of rolling releases to provide continious delivery. Therefore, version details for affected and updated releases are not available. The project was informed of the problem early through an issue report but has not responded yet.

### 70. CVE-2026-135079｜vijaythapa333 / django-student-management-system
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-23T18:17:12.280)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-23T18:17:12.280 / 2026-11-23T22:20:13.967
- **官方描述（原文）**：A vulnerability was found in vijaythapa333 django-student-management-system up to 0d96e62cc4e996e3e77bec1b8e3da3980edf8889. Affected by this issue is the function student_profile_update of the file StudentViews.py of the component Student Profile Update. The manipulation of the argument first_name results in cross site scripting. The attack may be performed from remote. The exploit has been made public and could be used. This product utilizes a rolling release system for continuous delivery, and as such, version information for affected or updated releases is not disclosed. The project was informed of the problem early through an issue report but has not responded yet.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-134624｜N-able / MailAssure
- **Title**：N-able MailAssure (SpamExperts) Server-Side Request Forgery (SSRF) Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00354 / percentile=0.2969
- **CISA KEV**：listed=true / date_added=2026-11-23 / due_date=2026-11-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：N-able MailAssure (SpamExperts) contains a server-side request forgery vulnerability in the LDAP synchronization connection check that allows an authenticated API user to connect to arbitrary internal hosts and ports, determine which are reachable, and send crafted data to internal services.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-133968｜Project MONAI / MONAI Label
- **Title**：Project MONAI MONAI Label Path Traversal Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.03664 / percentile=0.89921
- **CISA KEV**：listed=true / date_added=2026-11-23 / due_date=2026-11-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Project MONAI MONAI Label contains a path traversal vulnerability that allows an unauthenticated remote attacker to write arbitrary files outside the intended datastore directory, potentially resulting in remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-115731｜Perforce / Puppet Enterprise
- **Title**：Perforce Puppet Enterprise Deserialization of Untrusted Data Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.12839 / percentile=0.96392
- **CISA KEV**：listed=true / date_added=2026-11-17 / due_date=2026-12-01
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Perforce Puppet Enterprise contains a deserialization of untrusted data vulnerability in Puppet’s report-processing code that allows a client with any CA-signed agent certificate to execute arbitrary code on the Puppet Server as the service user by submitting a report containing a crafted rich-data type through a PUT request. If the certificate authority automatically signs requests without strong verification, an unauthenticated network attacker can obtain a valid certificate and exploit the vulnerability.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-135161 | P3 / 38 | UseInterstellar / Interstellar | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-133469 | P3 / 38 | vatesfr / xen-orchestra | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-135433 | WATCH / 30 | fltk / fltk | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-135209 | WATCH / 30 | serveroshq / ServerOS Panel | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-134845 | WATCH / 30 | pgjdbc / pgjdbc | v3.1 7.4 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-134844 | WATCH / 30 | pgjdbc / pgjdbc | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-134842 | WATCH / 30 | pgjdbc / pgjdbc | v3.1 8.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-134841 | WATCH / 30 | pgjdbc / pgjdbc | v3.1 8.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-9790 | WATCH / 28 | Acer / Connect M6E 5G Portable WiFi Router | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-93700 | WATCH / 28 | WebPros / WHMCS | v3.1 9.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-70305 | WATCH / 28 | Microsoft / Azure Portal | v3.1 9.6 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-70193 | WATCH / 28 | Microsoft / Microsoft SharePoint Online | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-69899 | WATCH / 28 | Microsoft / Azure DevTest Labs | v3.1 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-62841 | WATCH / 28 | Microsoft / Azure Event Grid System | v3.1 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-50691 | WATCH / 28 | Microsoft / Microsoft 365 Copilot | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-18530 | WATCH / 28 | Lantronix / S2220 Series 2 | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-135743 | WATCH / 28 | FFmpeg / FFmpeg | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-135736 | WATCH / 28 | FFmpeg / FFmpeg | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-135693 | WATCH / 28 | rConfig / rConfig Core | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-135686 | WATCH / 28 | TriliumNext / Trilium | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-135300 | WATCH / 28 | pomerium / pomerium | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-135211 | WATCH / 28 | dataelement / BISHENG | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-135208 | WATCH / 28 | kerberos-io / Kerberos Agent | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-135202 | WATCH / 28 | wpconnectco / Orders Sync to Airtable for WooCommerce | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-135174 | WATCH / 28 | Softaculous / Virtualizor | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-135171 | WATCH / 28 | Wing FTP Software / Wing FTP Server | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-135163 | WATCH / 28 | okou-ai / okou | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：27。
- EPSS 未確認：27；Exploitation status 未確認：16。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-11-24T10:34:23.379915+00:00`；Delta generated at：`2026-11-24T10:34:23.379915+00:00`。

---

## 可驗證資料來源

- **CVE-2026-134624** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134624) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-134624) · [Vendor / Advisory (me.n-able.com)](https://me.n-able.com/s/security-advisory/aArVy0000002mrlKAA) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-133968** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133968) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133968) · [Vendor / Advisory (github.com)](https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-qc22-rmgc-vg94) · [Vendor / Advisory (github.com)](https://github.com/Project-MONAI/MONAILabel/pull/1915) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-115731** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115731) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-115731) · [Vendor / Advisory (portal.perforce.com)](https://portal.perforce.com/s/cve/a91Qi000003IaHpIAK/report-deserialization-code-execution) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-135161** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135161)
- **CVE-2026-133469** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133469)
- **CVE-2026-135433** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135433)
- **CVE-2026-135209** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135209)
- **CVE-2026-134845** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134845)
- **CVE-2026-134844** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134844)
- **CVE-2026-134842** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134842)
- **CVE-2026-134841** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134841)
- **CVE-2026-9790** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9790)
- **CVE-2026-93700** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-93700)
- **CVE-2026-70305** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-70305)
- **CVE-2026-70193** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-70193)
- **CVE-2026-69899** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-69899)
- **CVE-2026-62841** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-62841)
- **CVE-2026-50691** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-50691)
- **CVE-2026-18530** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18530)
- **CVE-2026-135743** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135743)
- **CVE-2026-135736** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135736)
- **CVE-2026-135693** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135693)
- **CVE-2026-135686** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135686)
- **CVE-2026-135300** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135300)
- **CVE-2026-135211** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135211)
- **CVE-2026-135208** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135208)
- **CVE-2026-135202** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135202)
- **CVE-2026-135174** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135174)
- **CVE-2026-135171** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135171)
- **CVE-2026-135163** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135163)
- **CVE-2026-134882** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134882) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-134882)
- **CVE-2026-134401** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134401)
- **CVE-2026-130169** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130169)
- **CVE-2026-128798** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128798)
- **CVE-2026-128797** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128797)
- **CVE-2026-128791** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128791)
- **CVE-2026-121613** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-121613)
- **CVE-2026-118286** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-118286)
- **CVE-2026-118285** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-118285)
- **CVE-2026-115899** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115899) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-115899)
- **CVE-2026-114203** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-114203)
- **CVE-2026-113824** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-113824)
- **CVE-2026-109490** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109490)
- **CVE-2026-109480** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109480)
- **CVE-2026-103788** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-103788)
- **CVE-2026-103782** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-103782)
- **CVE-2026-101864** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-101864)
- **CVE-2026-135444** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135444)
- **CVE-2026-135442** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135442)
- **CVE-2026-135440** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135440)
- **CVE-2026-135435** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135435)
- **CVE-2026-135286** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135286)
- **CVE-2026-135213** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135213)
- **CVE-2026-135177** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135177)
- **CVE-2026-135176** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135176)
- **CVE-2026-135172** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135172)
- **CVE-2026-135168** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135168)
- **CVE-2026-135167** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135167)
- **CVE-2026-135154** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135154)
- **CVE-2026-135120** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135120)
- **CVE-2026-134927** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134927)
- **CVE-2026-134892** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134892)
- **CVE-2026-134883** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134883)
- **CVE-2026-134847** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134847)
- **CVE-2026-134846** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134846)
- **CVE-2026-125683** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125683)
- **CVE-2026-135090** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135090)
- **CVE-2026-135088** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135088)
- **CVE-2026-135081** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135081)
- **CVE-2026-135079** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135079)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
