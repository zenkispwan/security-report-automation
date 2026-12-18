# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**137** 筆符合目前門檻的重要變化；事件統計：EPSS_INCREASED=5、NEW_CVE=131、NEW_KEV=3。
- Intelligence 候選：**30** 筆；P1 **8**、P2 **0**、P3 **2**、WATCH **20**。
- Baseline：state / generated_at=2026-12-17T06:47:05.812889+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-151754、CVE-2026-133146、CVE-2026-154269、CVE-2026-132165、CVE-2025-54249。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **137** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-151754｜Barracuda Networks / Email Security Gateway (ESG)
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01145 / percentile=0.68357
- **CISA KEV**：listed=true / date_added=2026-12-17 / due_date=2026-12-20
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-16T21:22:07.210 / 2026-12-18T05:19:28.063
- **官方描述（原文）**：Barracuda Email Security Gateway (ESG) contains an OS command injection vulnerability that allows an unauthenticated remote attacker with access to the web interface to execute arbitrary operating system commands. Successful exploitation may result in root-level access to the appliance.

### 2. CVE-2026-133146｜Ping Identity / PingAM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T16:18:20.400)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-17 / due_date=2026-12-20
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-17T16:18:20.400 / 2026-12-18T05:19:22.547
- **官方描述（原文）**：Ping Identity PingAM contains an incomplete list of disallowed inputs vulnerability that could allow an attacker to register a username matching a reserved identity and gain temporary, unintended elevated access. The issue affects default, unhardened self-hosted deployments when self-service registration is exposed in the top-level realm, including certain deployments using PingIDM or ForgeOps.

### 3. CVE-2026-154269｜Drupal / Core
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T21:18:06.430)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-17 / due_date=2026-12-20
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-17T21:18:06.430 / 2026-12-18T05:19:29.780
- **官方描述（原文）**：Drupal Core contains a missing authorization vulnerability in the JSON:API component that does not sufficiently enforce access restrictions on certain data and values. An unauthenticated remote attacker could exploit this vulnerability to access and disclose information that should otherwise be restricted.

### 4. CVE-2026-132165｜Drupal / Core
- **Delta event**：EPSS_INCREASED (from=0.16849; to=0.77298)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.77298 / percentile=0.9957
- **CISA KEV**：listed=true / date_added=2026-11-24 / due_date=2026-11-27
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-26T01:17:10.290 / 2026-11-27T15:25:22.903
- **官方描述（原文）**：Drupal Core contains a not failing securely vulnerability that could allow an unauthenticated attacker to take over an existing site or execute arbitrary code via the Drupal installer. Under specific conditions, the attacker can use install.php to attempt to reinstall Drupal on the site.

### 5. CVE-2025-54249｜Adobe / Experience Manager
- **Delta event**：EPSS_INCREASED (from=0.02248; to=0.24631)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：0.24631 / percentile=0.97979
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2025-09-09T17:15:58.663 / 2026-12-17T15:21:12.363
- **官方描述（原文）**：Adobe Experience Manager contains a server-side request forgery vulnerability that could allow a low-privileged attacker to manipulate server-side requests, bypass security controls, and obtain unauthorized read access

### 6. CVE-2025-4388｜Liferay / Portal and DXP
- **Delta event**：EPSS_INCREASED (from=0.03895; to=0.16557)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.16557 / percentile=0.97152
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2025-05-06T18:15:39.000 / 2026-12-17T15:21:12.080
- **官方描述（原文）**：Liferay Portal and Liferay DXP contain a reflected cross-site scripting vulnerability in the Marketplace App Manager component that could allow an unauthenticated remote attacker to inject JavaScript that executes in a user’s browser.

### 7. CVE-2024-37152｜Argo Project / Argo CD
- **Delta event**：EPSS_INCREASED (from=0.02348; to=0.18624)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.18624 / percentile=0.97397
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2024-06-06T16:15:13.190 / 2026-12-17T15:21:09.193
- **官方描述（原文）**：Argo CD contains an improper authentication vulnerability that could allow an unauthenticated attacker to access settings through the /api/v1/settings endpoint. The affected response hides other sensitive settings but exposes the passwordPattern setting.

### 8. CVE-2023-45648｜Apache / Tomcat
- **Delta event**：EPSS_INCREASED (from=0.05883; to=0.25193)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：0.25193 / percentile=0.98023
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2023-10-10T19:15:09.690 / 2026-12-17T15:21:07.650
- **官方描述（原文）**：Apache Tomcat contains an improper input validation vulnerability in the parsing of HTTP trailer headers. An unauthenticated remote attacker can submit a specially crafted invalid trailer header that may cause Tomcat to treat a single request as multiple requests, potentially enabling HTTP request smuggling when Tomcat is deployed behind a reverse proxy.

### 9. CVE-2026-155018｜edrys-org / edrys
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:15.623)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:15.623 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：Edrys through commit 9aae4c8 contains an authentication bypass vulnerability that allows unauthenticated remote attackers to impersonate users by abusing the default 'secret' fallback in server/env.ts. Attackers who know a victim's e-mail can forge HMAC-SHA512 JWTs or compute login TOTP codes for /auth/verifyToken, authenticating as any user including class teachers.

### 10. CVE-2026-154724｜shibing624 / agentica
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:47.023)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00229 / percentile=0.14248
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:47.023 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：Agentica before 1.6.6 contains a sandbox escape vulnerability that allows attackers with sandboxed command execution to run host commands by planting a nested git repository with core.fsmonitor set. Attackers can use prompt injection to add the nested repository as a gitlink, triggering host git status to execute the fsmonitor command and access hidden files and credentials.

### 11. CVE-2026-155155｜ffalt / pdf.js-extract
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T18:18:36.447)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T18:18:36.447 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：pdf.js-extract 1.0.0 before 1.0.2 contains a path traversal vulnerability in getAttachments() that returns raw /EmbeddedFiles name-tree keys as attachment filenames. Attackers can supply a PDF with traversal sequences, absolute paths, or Windows drive paths so applications writing attachments create or overwrite files outside the intended directory.

### 12. CVE-2026-155144｜SigNoz / signoz
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T18:18:35.667)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.4 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T18:18:35.667 / 2026-12-17T19:18:38.887
- **官方描述（原文）**：SigNoz from 0.95.0 before 0.156.0 contains a server-side request forgery vulnerability that allows authenticated Editors to send backend HTTP requests to internal addresses via notification channel test endpoints. Attackers can target the unauthenticated internal ClickHouse HTTP interface with SQL in the query parameter to read and write telemetry data, bypassing role-based access control.

### 13. CVE-2026-155143｜SigNoz / signoz
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T18:18:35.460)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.4 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T18:18:35.460 / 2026-12-17T21:18:08.260
- **官方描述（原文）**：SigNoz from 0.18.0 before 0.156.0 contains an sql injection vulnerability that allows authenticated Viewer users to inject ClickHouse SQL by supplying crafted attribute key names to legacy v3/v4 query_range and autocomplete endpoints. Attackers can place a single quote in key names, filter keys, or orderBy fields to break out of literals, reading system tables and running expensive subqueries that degrade ClickHouse.

### 14. CVE-2026-155011｜ldqk / Masuit.Tools.AspNetCore
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:14.253)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:14.253 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：Masuit.Tools.AspNetCore before 2026.4.7 contains an XML entity expansion vulnerability in BodyOrDefaultBinderMiddleware.Invoke(), which parses application/xml request bodies with DTD processing enabled and no expansion limit. Unauthenticated attackers can send small XML documents declaring nested internal entities to exhaust server memory and CPU under a few concurrent requests.

### 15. CVE-2026-154878｜Dennis Bush / UFTP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T17:20:42.790)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T17:20:42.790 / 2026-12-17T21:18:07.597
- **官方描述（原文）**：A weakness has been identified in Dennis Bush UFTP up to 4.10.2/5.0.4. Affected by this issue is the function get_naks of the file client_transfer.c. Executing a manipulation of the argument section can lead to out-of-bounds write. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks. Upgrading to version 4.10.3 and 5.0.5 can resolve this issue. Upgrading the affected component is recommended. The vendor was contacted early, responded in a very professional manner and quickly released a fixed version of the affected product.

### 16. CVE-2026-154826｜MertJSX / folderhost
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:04.180)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00767 / percentile=0.573
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:04.180 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：FolderHost before 26.10.1 contains a path traversal vulnerability in WebSocket handlers because IsSafePath() checks paths only against the global storage root, not the user's scoped folder. Authenticated low-privilege users with change, extract or archive permission can supply ../ sequences to edit, overwrite, zip or unzip files in other users' scopes, including the administrator's root scope.

### 17. CVE-2026-154823｜aelassas / wexflow
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:02.077)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00523 / percentile=0.45929
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:02.077 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：Wexflow before 10.5 contains a weak password recovery vulnerability in the ResetPassword() handler for POST /api/v1/reset-password that allows any authenticated user to reset other accounts' passwords. Attackers can reset the SuperAdministrator password via the u parameter, then brute-force the predictable four-digit suffix without lockout to edit workflows that run host commands.

### 18. CVE-2026-154720｜fermiPy / fermipy
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:46.233)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00434 / percentile=0.3934
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:46.233 / 2026-12-17T22:03:10.570
- **官方描述（原文）**：fermipy 1.4.1 before 1.5.0 contains an insecure deserialization vulnerability in CastroData.create_from_yamlfile that re-parses files with yaml.unsafe_load when yaml.safe_load raises a ConstructorError. Attackers can supply a crafted CastroData likelihood or SED YAML file containing a !!python/object/apply tag to execute Python code as the loading user.

### 19. CVE-2025-71484｜Graphviz / Graphviz
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:21:13.180)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:21:13.180 / 2026-12-17T21:51:28.890
- **官方描述（原文）**：Graphviz through 16.1.3 contains a heap-based out-of-bounds write vulnerability in the TB_balance function in lib/common/ns.c that lets attackers corrupt heap memory via conflicting rank constraints. Attackers can supply a crafted DOT graph where a rank=min or rank=source subgraph shares a node with a rank=max or rank=sink subgraph, crashing dot or libgvc consumers.

### 20. CVE-2023-54428｜Graphviz / Graphviz
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:21:08.407)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:21:08.407 / 2026-12-17T21:51:28.890
- **官方描述（原文）**：Graphviz before 16.1.1 contains a use-after-free vulnerability in flat_reorder in lib/dotgen/mincross.c that installs an incomplete rank order when clustered flat edges constrain nodes. Attackers can supply a crafted DOT graph with weighted flat edges inside clusters, causing makeflatedge to read freed memory, crashing dot or corrupting heap memory.

### 21. CVE-2026-97392｜dcostenco / prism-coder
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T01:17:52.030)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T01:17:52.030 / 2026-12-18T01:17:52.030
- **官方描述（原文）**：Prism Coder provides persistent session memory for AI coding agents. Prior to version 19.2.5, the HTTP bridge forwards network requests to the internal MCP gateway without authentication. A remote caller who can reach the bridge can read persistent project context and modify stored project memory that future AI sessions use. Version 19.2.5 is listed as patched.

### 22. CVE-2026-93417｜kata-containers / kata-containers
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T22:18:16.020)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T22:18:16.020 / 2026-12-17T22:18:16.020
- **官方描述（原文）**：Kata Containers is an open source implementation of lightweight Virtual Machines (VMs) that perform like containers. In versions on the 3.x branch, Kata Containers' Dragonball virtio-blk emulation does not check that guest-supplied buffer lengths stay within mapped guest memory. An attacker who controls the guest kernel can cause out-of-bounds reads and writes in the root-privileged host shim, enabling guest-to-host escape and code execution as root on the node. Version 4.0.0 is listed as patched.

### 23. CVE-2026-74910｜RackTables development team / RackTables
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T18:18:43.970)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T18:18:43.970 / 2026-12-17T23:21:16.857
- **官方描述（原文）**：An unauthenticated remote code execution is possible in RackTables due to a combination of two weaknesses in the installer. One contributing weakness is that the function init_config() stores user-provided MySQL/MariaDB connection parameters into the installation-specific configuration file (wwwroot/inc/secret.php), but does not escape the parameter values, which enables injection of PHP code into the file. Another contributing weakness is that the function does not check whether the file already has any contents, which under specific conditions enables an attacker to overwrite the file.

### 24. CVE-2026-155242｜Google / Chrome
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T20:18:34.913)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T20:18:34.913 / 2026-12-18T05:19:31.480
- **官方描述（原文）**：Use after free in FileAPI in Google Chrome prior to 159.0.8154.112 allowed a remote attacker to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Critical)

### 25. CVE-2026-155172｜coaidev / CoAI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T18:18:40.957)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T18:18:40.957 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：CoAI through 4.0.0 contains a rate limit bypass vulnerability that allows unauthenticated attackers to evade per-IP limits by spoofing X-Forwarded-For or X-Real-IP headers, because NewEngine() never calls SetTrustedProxies. Attackers can rotate header values per request to brute-force the 6-digit email verification code on /reset and reset passwords of known accounts.

### 26. CVE-2026-155139｜Red Hat / Kernel Module Management Operator for Red Hat Openshift
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T18:18:35.277)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T18:18:35.277 / 2026-12-17T21:18:08.097
- **官方描述（原文）**：Source review identified potential node compromise through Kernel Module Management's BootModuleConfig resources. A tenant-supplied MachineConfig, pool and worker image can cause the operator to change cluster-scoped boot configuration and run a selected image with elevated node privileges. Separate Module paths involve privileged workloads and unrestricted node selection. These actions may cross the tenant's namespace and node authorization boundaries.

### 27. CVE-2026-155113｜AnthonyGress / lab-dash
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T16:19:01.777)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T16:19:01.777 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：AnthonyGress lab-dash before version 2.0.0 contains a hard-coded JWT signing secret embedded across multiple backend source files that allows unauthenticated attackers to forge valid admin JSON Web Tokens when the SECRET environment variable is not configured. Attackers can use the publicly known hardcoded secret to sign admin-role JWTs and access the /api/config endpoint to steal stored service credentials, or invoke /api/system/update-container to trigger server-side docker exec() calls, resulting in full admin access, credential theft, and remote code execution in Docker deployments.

### 28. CVE-2026-155066｜Red Hat / Red Hat OpenShift Container Platform 4.22
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T19:18:38.760)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T19:18:38.760 / 2026-12-18T05:19:29.960
- **官方描述（原文）**：Source review identified potential unauthorized hardware and managed-cluster actions in ORAN O2 IMS. Tenant-created AllocatedNode references can select a BareMetalHost in another namespace, with deletion potentially powering off and wiping the host. A separate NodeAllocationRequest name-based association can attach a tenant resource to another provisioning request and trigger managed-cluster credentials, RBAC or node operations.

### 29. CVE-2026-155010｜usesend / useSend
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:14.057)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:14.057 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：useSend before 1.11.0 contains an improper restriction of excessive authentication attempts vulnerability in its email sign-in flow that allows unauthenticated attackers to brute-force sign-in codes. Attackers can request many 5-character base36 codes for a victim's email, then submit unlimited guesses to /api/auth/callback/email to obtain an authenticated session.

### 30. CVE-2026-154998｜Red Hat / AWS Load Balancer Operator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:12.853)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:12.853 / 2026-12-17T17:20:43.220
- **官方描述（原文）**：A flaw was found in the AWS Load Balancer Operator, deployed through OpenShift Operator Lifecycle Manager v0 (OLMv0). OLMv0 role aggregation grants namespace-scoped users holding the built-in edit or admin roles write access to the TargetGroupBinding custom resource in their own namespaces. A user can set the target group ARR (spec.targetGroupARN) of a TargetGroupBinding to any AWS target group in the cluster's account. The AWS Load Balancer Controller, reconciling such bindings cluster-wide with operator-provisioned cloud credentials and no requester authorization, can then register or deregister targets on that target group. This can redirect, intercept, or disrupt traffic for workloads and AWS resources outside the user's namespace, including those of other tenants in the same account.

### 31. CVE-2026-154961｜xwiki / xwiki-platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:12.167)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:12.167 / 2026-12-17T22:18:13.733
- **官方描述（原文）**：XWiki Platform is a generic wiki platform. The Attachment Application is bundled with XWiki Standard, so every XWiki Standard instance is affected. A remote code execution vulnerability in the page AttachmentSelector can be exploited by users including guests who have view right on the wiki. This impacts the confidentiality, integrity, and availability of the whole XWiki instance. The vulnerability has been patched in XWiki 16.10.18, 17.10.9, 18.4.0 and 18.5.0-rc-1 by escaping the CSS classes containing user provided values in the macro execution. The patch from commit fd952dc5a18f86076705cfff88c06033f8e24570 https://github.com/xwiki/xwiki-platform/commit/fd952dc5a18f86076705cfff88c06033f8e24570 can be applied manually on the affected range.

### 32. CVE-2026-154890｜Red Hat / Red Hat Openshift Data Foundation 4
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:11.960)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00584 / percentile=0.49487
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:11.960 / 2026-12-17T17:20:43.047
- **官方描述（原文）**：A privilege escalation flaw was found in Operator Lifecycle Manager v0 (OLMv0) role aggregation as utilized by OpenShift Data Foundation. OLMv0 automatically aggregates permissions for operator-owned custom resources into default Kubernetes roles. A user granted an affected role through a namespace RoleBinding can create custom resources that trigger privileged actions by installed storage operators without sufficient authorization validation. Depending on the custom resource, an attacker can access sensitive storage secrets across namespaces, compromise volume snapshots, or escalate privileges to cluster administrator.

### 33. CVE-2026-154860｜BiJetSoft / BIOS Report
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:08.953)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:08.953 / 2026-12-17T15:26:09.207
- **官方描述（原文）**：A vulnerability was found in BiJetSoft BIOS Report 6.1 B20240815/7.0 B20260212. Impacted is an unknown function of the file bios/platform/common/f/u.class of the component Authentication Remember-Me Cookie Handler. The manipulation results in use of hard-coded cryptographic key . The attack may be performed from remote. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 34. CVE-2026-154844｜OpenStack / Manila
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:06.133)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.00483 / percentile=0.43233
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:06.133 / 2026-12-17T23:21:10.733
- **官方描述（原文）**：OpenStack Manila before 23.0.2 mishandles validation of IP access rules. By adding an access rule with a crafted IPv6 scope identifier to an NFS share, an authenticated project member may inject entries into the NFS exports of the machine serving the share (the manila-share manager host itself with the LVM driver), resulting in its entire root file system being exported read-write to any client and full root compromise of that machine. Only deployments running Python 3.9 or later with the LVM or generic share drivers, or out-of-tree drivers that write IP access rules into NFS export configuration, are affected.

### 35. CVE-2026-154827｜monoscope-tech / monoscope
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:04.833)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00756 / percentile=0.56952
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:04.833 / 2026-12-17T16:35:40.697
- **官方描述（原文）**：Monoscope before 0.6.32 contains an SQL injection vulnerability in the unauthenticated GET /chart_data_shot endpoint that allows remote attackers to run arbitrary SQL via the query_sql parameter. Attackers can supply crafted SQL that executes unparameterized without project_id scoping to read logs, spans, metrics, and other data of every tenant.

### 36. CVE-2026-154822｜minthcm / minthcm
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:01.853)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00678 / percentile=0.54009
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:01.853 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：MintHCM before 4.3.6 contains a weak password recovery vulnerability in AuthController::resetForgetPassword() that allows unauthenticated attackers to reset any account password by supplying an unrelated valid token. Attackers can request a reset token for their own account, then submit it to /api/reset_forget_password with username=admin to take over administrator accounts.

### 37. CVE-2026-154738｜saifyxpro / HeadlessX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:50.200)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00804 / percentile=0.58535
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:50.200 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：HeadlessX before 2.2.0 contains a missing authentication vulnerability in the dashboard catch-all API proxy route that injects DASHBOARD_INTERNAL_API_KEY without checking for a session. Unauthenticated attackers can send requests through the proxy to call backend API routes with internal privileges, creating API keys, changing configuration, managing proxies and running scrape jobs.

### 38. CVE-2026-154730｜AnalogJ / scrutiny
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:48.497)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.00644 / percentile=0.52533
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:48.497 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：Scrutiny 0.9.0 before 0.11.0 contains a Flux query injection vulnerability that allows unauthenticated attackers to inject Flux by registering devices with crafted WWNs. Attackers can submit a WWN containing a double quote via POST /api/devices/register, executing arbitrary Flux during the InfluxDB tag migration to read and write data in other buckets.

### 39. CVE-2026-154729｜nette / php-generator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:48.293)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00954 / percentile=0.63102
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:48.293 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：Nette php-generator before 4.2.5 contains a code injection vulnerability in Dumper::dumpArguments() that allows attackers to inject PHP code by supplying unvalidated array keys used as named-argument names. Attackers controlling array keys passed through the ...?: placeholder of Dumper::format(), Literal::new(), or attribute arguments can inject PHP code that executes when the generated source runs.

### 40. CVE-2026-154719｜remix-run / @remix-run/data-table
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:46.013)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00825 / percentile=0.59183
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:46.013 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：@remix-run/data-table before 1.1.0 contains a sql injection vulnerability in the sql tagged-template helper that treats any object with text and values properties as a trusted SQL fragment. Unauthenticated attackers can send a crafted JSON request body that is interpolated into sql or passed to db.exec() to inject SQL and read, modify or delete database data.

### 41. CVE-2026-154293｜XStream / XStream
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T22:18:13.203)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T22:18:13.203 / 2026-12-17T22:18:13.203
- **官方描述（原文）**：XStream's RecordConverter incorrectly bypasses the configured type-permission whitelist when deserializing XML into Java records on JDK 14+. It loads attacker-controlled classes directly using Class.forName() without validating them against the SecurityMapper allow-list. This flaw allows an attacker to load arbitrary classpath classes, execute their static initializers, and leverage existing deserialization gadgets. Ultimately, this can lead to remote code execution under the service account privileges.

### 42. CVE-2026-154142｜HAVELSAN A.Ş. / Liman MYS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:40.333)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:40.333 / 2026-12-17T22:18:12.630
- **官方描述（原文）**：Incorrect Authorization vulnerability in HAVELSAN A.Ş. Liman MYS allows Accessing Functionality Not Properly Constrained by ACLs. This issue affects Liman MYS: from 2.3.5-1136 before 2.3.7.

### 43. CVE-2026-153857｜Eclipse Foundation / Eclipse Vert.x
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:39.930)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:39.930 / 2026-12-17T22:18:12.247
- **官方描述（原文）**：In Eclipse Vert.x versions [4.0.0, 4.5.37] or [5.0.0,5.2.4], `LdapAuthentication.authenticate` in `vertx-auth-ldap` does not reject an empty password. The provider authenticates a user by binding to the LDAP server with the submitted username and password, and returns a `User` as soon as the bind succeeds. An empty password is passed to the server as is, in a simple bind, which is the default when `authenticationMechanism` is not set. A simple bind with a name and an empty password is an unauthenticated bind as defined in RFC 4513, section 5.1.2. A server that allows such binds answers with success without checking any password. The provider then reports the user as authenticated, so an attacker who can submit a login to the application can sign in as another user without knowing that user's password. Applications are affected only when the LDAP server accepts unauthenticated binds. Servers that refuse them answer with an error and the authentication fails as expected. Logins with a non-empty password are not affected: the server verifies the password as usual.

### 44. CVE-2026-153824｜Eclipse Foundation / Eclipse Vert.x
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T17:20:31.723)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T17:20:31.723 / 2026-12-17T22:18:12.140
- **官方描述（原文）**：In Eclipse Vert.x versions [5.2.0,5.2.4], In the Vert.x PostgreSQL client, the `ChannelBinding.REQUIRE` option is not enforced outside the SCRAM authentication path.\ The setting is only passed to the SCRAM session, so connections are completed when the server replies with `AuthenticationOk`, `AuthenticationCleartextPassword` or `AuthenticationMD5Password`. An attacker in a man-in-the-middle position who terminates TLS with a certificate the client accepts (for example, when the client is configured with trust-all or without hostname verification) can exploit this to impersonate the PostgreSQL server. The client completes the connection without any channel-bound exchange and, in the cleartext and MD5 cases, discloses its password or an offline-crackable MD5 response to the attacker. Versions before 5.2.0 are not affected: the `ChannelBinding` connect option was introduced in 5.2.0. Earlier versions only use channel binding opportunistically and provide no way to require it.

### 45. CVE-2026-152656｜Wren Security / Wren:IDM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:24:50.680)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00538 / percentile=0.4688
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:24:50.680 / 2026-12-17T22:18:11.443
- **官方描述（原文）**：Wren:IDM before 7.3.4 allows an unauthenticated attacker to obtain administrator access when self-service user registration is enabled. The registration service accepts identity provider data (the idpData property of a managed user) from the client, and the default managed user scripts ui/onCreateUser.js and ui/onUpdateUser.js create the identity provider profiles listed in this data with internal requests, which are not subject to authorization, without restricting the provider names to configured identity providers. An attacker can make Wren:IDM create arbitrary managed objects, including a managed user with administrator roles. In deployments with social identity providers, the same data can link a social identity to another user's account, allowing the attacker to sign in to that account. Self-service registration is disabled by default.

### 46. CVE-2026-152219｜Red Hat / Cost Management Metrics Operator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:24:46.110)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:24:46.110 / 2026-12-17T18:18:30.023
- **官方描述（原文）**：Source review identified potential credential and metrics disclosure in Cost Management Metrics Operator. Tenant-controlled path fields are concatenated with an allowed API base without ensuring the resulting destination remains trusted. A user able to change CostManagementMetricsConfig in the watched namespace may redirect uploads containing a Red Hat identity credential or cluster usage data to an attacker-controlled endpoint.

### 47. CVE-2026-151113｜PHP Group / PHP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:24:39.093)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:24:39.093 / 2026-12-18T05:19:27.917
- **官方描述（原文）**：PHP Apache module use-after-free during internal redirects. PHP running as an Apache module (apache2handler) can start and shut down a second PHP request when Apache internally redirects a request that PHP is still handling. The nested shutdown frees memory and request state that the first request continues to use. When a local ErrorDocument 400 is handled by PHP, an unauthenticated remote attacker can trigger this with a chunked multipart request with malformed framing sent to any PHP script, which can crash the worker and may allow arbitrary code execution. Other internal redirects, such as a PHP-backed ErrorDocument 500, need a trigger in the application. PHP-FPM and PHP-CGI are not affected. This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### 48. CVE-2026-151070｜PHP Group / PHP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:24:38.317)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:24:38.317 / 2026-12-18T05:19:27.787
- **官方描述（原文）**：MySQL string escaping bypass with the gb18030 charset can lead to SQL injection. The MySQL native driver (mysqlnd) does not escape a gb18030 lead byte that is not followed by a valid continuation, so the MySQL server can combine it with the backslash that PHP adds in front of a following quote. On a connection that uses the gb18030 character set, an attacker who controls a string that is escaped with mysqli_real_escape_string() or PDO::quote(), or bound to a PDO_MySQL emulated prepared statement (the default), can end the string literal and inject SQL, which can expose or modify data in the database. Statements prepared on the server and other connection character sets are not affected. This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### 49. CVE-2026-150691｜PHP Group / PHP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:24:30.927)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:24:30.927 / 2026-12-18T05:19:27.667
- **官方描述（原文）**：JIT memory corruption after a process is terminated during a compilation. While the OPcache JIT compiles a function or a trace at run time, it stores pointers to memory of the compiling process in shared memory. If that process is terminated before the compilation finishes, other PHP processes sharing the OPcache instance, as with PHP-FPM or the Apache module, use the stale pointers in their own compilations. They crash until PHP is restarted, or corrupt memory, which may allow remote code execution. The JIT has to be enabled, which is not the default, and an attacker cannot cause the termination directly. It can follow from an unrelated crash on a threaded server or from request_terminate_timeout in PHP-FPM. This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### 50. CVE-2026-150630｜PHP Group / PHP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:24:30.570)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:24:30.570 / 2026-12-18T05:19:27.543
- **官方描述（原文）**：PHP Apache module memory corruption after an included script is aborted. PHP running as an Apache module (apache2handler) continues executing a script after a PHP script that it included through virtual() or a server-side include was aborted by a fatal error, an exceeded execution time limit or, unless ignore_user_abort is enabled, a closed client connection. The aborted include leaves shared variables and the VM stack in an invalid state, so the including script can access freed values or write out of bounds. A remote attacker who can abort such an include may crash the worker, disclose process memory or execute arbitrary code with the privileges of the Apache worker. PHP-FPM and PHP-CGI are not affected. This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### 51. CVE-2026-150549｜Apache Software Foundation / Apache Traffic Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:24:27.973)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:24:27.973 / 2026-12-17T17:12:20.267
- **官方描述（原文）**：Apache Traffic Server's experimental stale_response plugin lets an unauthenticated client overflow a stack buffer in the proxy with a long X-CCExtensions-Intercept request header. This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1. Users are recommended to upgrade to version 10.2.2, which fix the issue.

### 52. CVE-2026-150537｜Apache Software Foundation / Apache Traffic Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:24:23.510)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:24:23.510 / 2026-12-17T17:12:20.267
- **官方描述（原文）**：Apache Traffic Server accepts an origin certificate whose DNS subjectAltName does not match the origin name if its Common Name matches. This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1. Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### 53. CVE-2026-150536｜Apache Software Foundation / Apache Traffic Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:24:23.117)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:24:23.117 / 2026-12-17T17:12:20.267
- **官方描述（原文）**：Apache Traffic Server treats a header name that collides with a well-known header's FNV-1a hash and length as that header, allowing request smuggling. This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1. Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### 54. CVE-2026-150532｜Apache Software Foundation / Apache Traffic Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:24:18.890)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:24:18.890 / 2026-12-17T17:12:20.267
- **官方描述（原文）**：Apache Traffic Server's prefetch plugin, with --cmcd-nor enabled, writes past a stack buffer when a client sends a CMCD nor value of a single quote. This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1. Users are recommended to upgrade to version 10.2.2, which fix the issue.

### 55. CVE-2026-150531｜Apache Software Foundation / Apache Traffic Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:24:18.537)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:24:18.537 / 2026-12-17T17:12:20.267
- **官方描述（原文）**：Apache Traffic Server can overflow a stack buffer when caching an oversized OCSP response with OCSP stapling enabled. This issue affects Apache Traffic Server: from 9.0.0 through 9.2.16, from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1. Users are recommended to upgrade to version 9.2.17 or 10.2.2, which fix the issue.

### 56. CVE-2026-150523｜Apache Software Foundation / Apache Traffic Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:24:09.087)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:24:09.087 / 2026-12-17T17:12:20.267
- **官方描述（原文）**：Apache Traffic Server's experimental wasm plugin can free a borrowed server certificate, enter a shared guest VM without its lock from a body transform, and dereference a null SSL handle on plaintext connections. This issue affects Apache Traffic Server: from 10.0.0 through 10.1.5, from 10.2.0 through 10.2.1. Users are recommended to upgrade to version 10.2.2, which fix the issue.

### 57. CVE-2026-150239｜jedrichards / rsyncwrapper
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T20:18:15.223)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T20:18:15.223 / 2026-12-17T21:55:10.300
- **官方描述（原文）**：rsyncwrapper versions prior to 4.0.0 contain an OS command injection vulnerability in lib/rsyncwrapper.js. The library always assembles the rsync invocation as a single command string and executes it through a shell, using /bin/sh -c on POSIX systems and cmd.exe /s /c on Windows. Its only sanitizer, escapeSpaces(), escapes space characters only and is applied only to the src, dest, include, exclude and excludeFirst options, while the host, port, privateKey and sshCmdArgs options are interpolated without any escaping. Shell metacharacters such as ;, |, &, $(), backticks, redirection operators and newlines therefore pass through unmodified. An attacker who can influence any option value passed to rsyncwrapper by a consuming application, such as a user-supplied file path or host name in a backup, sync or deployment service, can execute arbitrary operating system commands with the privileges of the Node.js process.

### 58. CVE-2026-149936｜Tycon Systems / TPDIN-SC48-20 V3 (switch board firmware)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T02:17:46.273)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T02:17:46.273 / 2026-12-18T02:17:46.273
- **官方描述（原文）**：TPDIN-SC48-20 V3 switch board firmware versions prior to 3.2.0 are vulnerable to improper authentication, accepting an empty SNMP community string with write access when a write-community slot is left unset, which could allow an unauthenticated attacker with network access to the SNMP service to perform write operations, including control of port power. Configuring the non-empty community strings does not resolve the issue, and SNMP cannot be disabled in affected versions.

### 59. CVE-2026-149934｜Tycon Systems / TPDIN-SC48-20 V3 (switch board firmware)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T02:17:45.927)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T02:17:45.927 / 2026-12-18T02:17:45.927
- **官方描述（原文）**：TPDIN-SC48-20 V3 switch board firmware versions prior to 3.2.0 use hard-coded credentials for Telnet and SNMP access. Telnet is enabled by default, SNMP cannot be disabled, and the factory values are reapplied on a factory reset, allowing an attacker with network access to authenticate using the known values.

### 60. CVE-2026-149933｜Tycon Systems / TPDIN-SC48-20 V3 (switch board firmware)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T02:17:45.750)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T02:17:45.750 / 2026-12-18T02:17:45.750
- **官方描述（原文）**：TPDIN-SC48-20 V3 switch board firmware versions prior to 3.2.0 are vulnerable to improper verification of firmware update authenticity, relying only on checksum and hash values rather than a cryptographic signature, which could allow an attacker able to reach the update function to install a modified firmware image that executes with every boot of the device.

### 61. CVE-2026-149932｜Tycon Systems / TPDIN-SC48-20 V3 (switch board firmware)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T02:17:45.547)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T02:17:45.547 / 2026-12-18T02:17:45.547
- **官方描述（原文）**：TPDIN-SC48-20 V3 switch board firmware versions prior to 3.2.0 are vulnerable to missing authentication on administrative functions, which could allow an unauthenticated network attacker to control physical relays, restart or reset the device, read stored configuration data including credentials, and perform other administrative actions without restriction, presenting a physical safety risk.

### 62. CVE-2026-149558｜VMware / VMware Workstation
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T17:20:28.200)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T17:20:28.200 / 2026-12-18T05:19:26.307
- **官方描述（原文）**：VMware Workstation and Fusion contain an out-of-bounds write vulnerability in the VMXNET3 virtual network adapter. A malicious actor with administrative privileges on a virtual machine with a VMXNET3 adapter may be able to exploit this issue to execute code on the host. Virtual machines using other network adapter types are not affected. VMware Workstation 26H1: fixed in 26H2 VMware Fusion 26H1: fixed in 26H2

### 63. CVE-2026-149557｜VMware / VMware Workstation
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T17:20:28.017)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T17:20:28.017 / 2026-12-18T05:19:26.157
- **官方描述（原文）**：VMware Workstation and Fusion contain a heap-overflow vulnerability in the 9PFS shared folders feature. A malicious actor with administrative privileges on a guest virtual machine with shared folders enabled may be able to exploit this issue to execute code on the host. 9PFS is disabled by default. VMware Workstation 26H1: fixed in 26H2 VMware Fusion 26H1: fixed in 26H2

### 64. CVE-2026-149556｜VMware / VMware ESX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T17:20:27.840)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T17:20:27.840 / 2026-12-18T05:19:25.993
- **官方描述（原文）**：VMware ESX, Workstation, and Fusion contain a heap out-of-bounds memory access vulnerability in the SVGA device. A malicious actor with administrative privileges on a virtual machine with 3D acceleration enabled may be able to exploit this issue to execute code on the host. VMware ESX 9.1.x.x: fixed in ESXi-9.1.2.0-25946735 VMware ESX 9.0.x.x: fixed in ESXi-9.0.2.0200-25953133 VMware ESX 8.0: fixed in ESXi80U3m-25926933 VMware Workstation 26H1: fixed in 26H2 VMware Fusion 26H1: fixed in 26H2 VMware Cloud Foundation (ESX) 5.x: fixed in 5.2.5 VMware Telco Cloud Platform (ESX) 5.0.x: affected (see advisory for remediation) VMware Telco Cloud Platform (ESX) 5.1.x: affected (see advisory for remediation)

### 65. CVE-2026-149344｜regularlabs.com / Regular Labs Library extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:23:59.710)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:23:59.710 / 2026-12-17T21:18:00.737
- **官方描述（原文）**：Joomla Extension - regularlabs.com - Unauthenticated local file inclusion leading to remote code execution via AJAX field loader in Regular Labs Library extension 1.0.0-23.9.3039 - The AJAX handler of the system plugin included a field file whose name was taken from the request without filtering, allowing path traversal to arbitrary local PHP files. Depending on the server setup, for example an available pearcmd.php, this could be used to execute code. The issue has been exploited in the wild. The Joomla 3 version of the library is end of life and no fix is available.

### 66. CVE-2026-149288｜Nokia / SR Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:23:55.370)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00321 / percentile=0.26826
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:23:55.370 / 2026-12-17T22:18:07.640
- **官方描述（原文）**：A CLI command authorization RBAC vulnerability was discovered in Nokia SR Linux in versions earlier than 26.7.3, 25.10.6 and 24.10.9. SR Linux has several commands which are only available in the CLI. An authenticated user with access to the CLI or JSON-RPC interface can execute unauthorized CLI-only commands by creating an alias to them or by entering them and then using command history to recall them.

### 67. CVE-2026-147761｜Tozed Kangwei / ZLT X300 / X300A 5G CPE Router
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T22:18:07.467)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T22:18:07.467 / 2026-12-17T22:18:07.467
- **官方描述（原文）**：The Tozed ZLT X300 5G CPE router contains an OS command injection vulnerability in the TR-069/CWMP client daemon. A specified parameter is passed unsanitized, which constructs a shell command. An attacker operating a rogue LTE base station using SDR hardware can impersonate the carrier's Auto Configuration Server (ACS) and inject arbitrary shell commands.

### 68. CVE-2026-147536｜Crebri Technologies / ERP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T22:18:06.930)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T22:18:06.930 / 2026-12-17T22:18:06.930
- **官方描述（原文）**：In all versions of Crebri ERP, an unauthenticated attacker can access the password reset token for any user allowing them to reset the password and takeover accounts.

### 69. CVE-2026-147386｜Red Hat / Red Hat Connectivity Link 1
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:23:52.280)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00801 / percentile=0.58421
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:23:52.280 / 2026-12-17T17:20:27.540
- **官方描述（原文）**：A flaw was found in Wasmtime's Cranelift code generator component. An attacker could exploit an overflow vulnerability in jump offset calculations when processing code near extreme memory boundaries. This flaw allows an attacker to cause memory corruption, potentially leading to arbitrary code execution or a denial of service (DoS).

### 70. CVE-2026-147383｜Red Hat / Red Hat Connectivity Link 1
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:23:52.020)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01063 / percentile=0.66319
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:23:52.020 / 2026-12-17T16:18:24.403
- **官方描述（原文）**：A flaw was found in Wasmtime's Cranelift code generator. A remote attacker can exploit this vulnerability by providing a WebAssembly (Wasm) module containing unusually large function frames, which causes offset calculations for stack spillslots (temporary memory storage locations) to wrap around. This integer wrapping leads to memory corruption, potentially allowing the attacker to execute arbitrary code or cause a denial of service.

### 71. CVE-2026-144285｜Netis Systems / MW5360 Router
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T00:17:47.107)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T00:17:47.107 / 2026-12-18T00:17:47.107
- **官方描述（原文）**：Netis Systems MW5360 Router contains a hidden, undocumented function in its web management interface, which could allow an unauthenticated remote attacker to gain full administrative control of the device, execute arbitrary commands, and disrupt network connectivity.

### 72. CVE-2026-143945｜nodejs / node
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T19:18:16.647)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T19:18:16.647 / 2026-12-18T02:17:45.160
- **官方描述（原文）**：A use-after-free in the JSON parser of V8, the JavaScript engine bundled with Node.js, lets malformed input corrupt process memory. When JSON.parse() rejects certain deeply nested, malformed documents, the iterative parser in JsonParser::ParseJsonValue() returns early from several syntax error paths without unwinding its continuation stack, so the per-level HandleScopes are closed out of order and a handle block that is still in use is released and later reused. The call throws a SyntaxError as expected, and catching it does not help, but the process keeps running with corrupted memory. A remote, unauthenticated attacker who can send JSON to an application, for example through a request body parsed with JSON.parse() or a framework JSON body parser, can crash the process and, as demonstrated to the project, execute arbitrary code. This vulnerability affects Node.js 26.x.

### 73. CVE-2026-138442｜ServiceNow / ServiceNow AI Platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T20:18:10.357)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T20:18:10.357 / 2026-12-17T20:18:10.357
- **官方描述（原文）**：ServiceNow has remediated a sandbox escape security issue that was identified in the ServiceNow AI Platform. This issue could enable an unauthenticated user to bypass script sandbox restrictions and execute arbitrary code on the affected instance. ServiceNow deployed an update to hosted instances, and provided the update to our partners and self-hosted customers. ServiceNow detected limited exploitation of this vulnerability prior to remediation, and customers identified as affected were notified directly. We recommend customers promptly apply appropriate updates or upgrade to a patched release if they have not already done so.

### 74. CVE-2026-138352｜Apache Software Foundation / Apache Pinot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:23:14.507)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:23:14.507 / 2026-12-17T17:20:26.417
- **官方描述（原文）**：In Apache Pinot versions 1.2.0 through 1.6.0 inclusive, the Protobuf codegen decoder allowed a realtime table configuration to select a Java JAR from a location writable by an untrusted party. A caller able to configure such a table and supply the JAR could execute arbitrary code with the operating-system privileges of the Pinot Server when it initialized the decoder. In deployments where the Controller management API was reachable and permitted anonymous table and segment writes, a remote caller could exercise those privileges without credentials. The reporter demonstrated the issue on 1.6.0. The affected range is based on release source. On December 1, 2026, the reporter verified that the fix merged into master (commit c3cf244) prevented code execution in the reported deployment. Apache Pinot 1.6.1, released December 16, 2026, is the first Apache Pinot release containing this fix. On affected releases, restrict Controller access to trusted operator and service networks, enforce Controller authentication, and limit table configuration and segment writes to trusted identities. Review realtime tables using ProtoBufCodeGenMessageDecoder. Where compatible, use ProtoBufMessageDecoder with an operator-controlled descriptor. Upgrade to Apache Pinot 1.6.1. If you use the Protobuf codegen decoder, configure the Server JVM property pinot.protobuf.codegen.decoder.allowed.jar.locations on each consuming Server before rolling out the upgrade. Allow only directories or storage prefixes writable by trusted administrators. Exclude segment storage and tenant-writable locations. The property has no effect on 1.6.0.

### 75. CVE-2026-138228｜Apache Software Foundation / Apache SpamAssassin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T17:20:25.853)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T17:20:25.853 / 2026-12-17T22:18:00.930
- **官方描述（原文）**：A remote attacker can use SpamAssassin to flood DNS blocklists and other name servers with queries by sending a crafted message. This issue affects Apache SpamAssassin: from 3.0.0 before 4.0.3. Users are recommended to upgrade to version 4.0.3, which fixes the issue.

### 76. CVE-2026-137661｜IBM / WebSphere Application Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T19:18:15.350)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T19:18:15.350 / 2026-12-17T21:17:55.473
- **官方描述（原文）**：IBM WebSphere Application Server 8.5 and 9.0 could allow a remote attacker to cause a denial of service due to missing authentication leading to arbitrary file deletion.

### 77. CVE-2026-137380｜IBM / WebSphere Extreme Scale
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T19:18:15.180)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T19:18:15.180 / 2026-12-17T19:18:15.320
- **官方描述（原文）**：IBM WebSphere Extreme Scale 8.6.1.0 through 8.6.2.2 could allow a remote authenticated attacker to obtain sensitive information due to exposure of sensitive information to an unauthorized actor.

### 78. CVE-2026-134911｜DPS Telecom / NetGuardian832-G5
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T01:17:46.360)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T01:17:46.360 / 2026-12-18T01:17:46.360
- **官方描述（原文）**：DPS Telecom NetGuardian 832A G5 associates web administrative authorization with the apparent source network address rather than a unique authenticated session. Another client whose requests appear to originate from an authorized address, such as through a shared network address or proxy, could obtain administrative access.

### 79. CVE-2026-134905｜Tenda Technology Co. / Tenda HG15 AX1500 Wi-Fi VoIP XPON ONT
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T00:17:46.133)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T00:17:46.133 / 2026-12-18T00:17:46.133
- **官方描述（原文）**：Tenda HG15 AX1500 Wi-Fi VoIP XPON ONT ships with hard-coded credentials for the administrative interface, including the super-user credential and the administrator credential. An attacker who knows or guesses these credentials can authenticate to the web management interface, or use the default super-user credential with an exposed Telnet service, to gain full administrative or root access to the device.

### 80. CVE-2026-131897｜Tenable, Inc. / Security Center
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T19:18:08.737)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T19:18:08.737 / 2026-12-17T20:49:14.270
- **官方描述（原文）**：A command injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in the import of archive files. File names inside an uploaded archive are executed without proper escaping, allowing an authenticated, remote user with administrative privileges to execute arbitrary operating system commands as the Security Center service account.

### 81. CVE-2026-131889｜Tenable, Inc. / Security Center
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T20:18:05.457)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T20:18:05.457 / 2026-12-17T22:17:58.237
- **官方描述（原文）**：A command injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in the handling of uploaded request data used by a background job. An authenticated, remote user with administrative privileges could execute arbitrary operating system commands as the Security Center service account.

### 82. CVE-2026-131888｜Tenable, Inc. / Security Center
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T20:18:05.300)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T20:18:05.300 / 2026-12-17T22:17:58.097
- **官方描述（原文）**：An SQL injection vulnerability exists in Tenable Security Center versions prior to 6.10.0 in a vulnerability analysis filter. The injected SQL runs with elevated database privileges, so an authenticated, remote user with low privileges could read data belonging to other organizations and read files on the host, and could modify data.

### 83. CVE-2026-128988｜PHP Group / PHP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:22:23.507)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:22:23.507 / 2026-12-18T05:19:22.000
- **官方描述（原文）**：Shell escaping bypass with legacy charsets can lead to command injection. escapeshellcmd(), escapeshellarg() and the escaping of the fifth argument of mail() copy the bytes of a multibyte character, as determined by the LC_CTYPE locale, without checking them for shell metacharacters, and assume that the shell uses the same charset. With a charset whose trail bytes include ASCII, such as GBK, GB18030, Big5 or Shift_JIS, selected with setlocale(), inherited by a locale-aware /bin/sh such as bash, or used as a double-byte Windows ANSI code page, a metacharacter or the closing quote can remain unescaped. An attacker who controls data escaped this way for a shell command can execute arbitrary commands with the privileges of the PHP process. This issue affects PHP versions before 8.2.37, 8.3.* before 8.3.38, 8.4.* before 8.4.29, 8.5.* before 8.5.14 and 8.6.* before 8.6.1.

### 84. CVE-2026-127226｜Govee / Govee Home cloud API (app2.govee.com)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T16:18:18.810)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T16:18:18.810 / 2026-12-17T21:51:28.890
- **官方描述（原文）**：The Govee Home cloud API (app2.govee.com) before November 16, 2026 contains an improper restriction of excessive authentication attempts vulnerability in password-reset code verification that allows unauthenticated remote attackers to take over any account whose email address is known. The verification step accepts a 4-digit code and applies no rate limiting or lockout to failed attempts, so all 10,000 codes can be tried until the reset succeeds, giving the attacker control of the account and its linked devices with no interaction from the owner. Govee fixed the issue on November 16, 2026, and the endpoint now rejects further attempts after repeated wrong codes.

### 85. CVE-2026-127225｜Govee / Govee Home
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T16:18:18.610)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T16:18:18.610 / 2026-12-17T21:51:28.890
- **官方描述（原文）**：The Govee Home Android application (com.govee.home) through 7.6.21 embeds the HS256 secret used to sign session tokens accepted by the app2.govee.com cloud API, allowing unauthenticated remote attackers to forge valid sessions for any account. An attacker who extracts the secret from the published app package can sign a token for an arbitrary accountId, and because account IDs are small sequential integers, the forged tokens can be used to take over accounts and enumerate account email addresses, device inventories including WiFi SSIDs, and home GPS coordinates stored in automations across the user base. A forged token could also be exchanged at the token refresh endpoint for a genuine 60-day session and used to share a victim's devices. Govee deployed a server-side fix on November 5, 2026, after which forged tokens are rejected.

### 86. CVE-2026-125148｜Microsoft / Microsoft Purview
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T23:19:14.153)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T23:19:14.153 / 2026-12-17T23:19:14.310
- **官方描述（原文）**：Authentication bypass by spoofing in Microsoft Purview allows an unauthorized attacker to elevate privileges over a network.

### 87. CVE-2026-123793｜LPD-MAX / LPD-503
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T22:17:56.760)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T22:17:56.760 / 2026-12-17T22:17:56.760
- **官方描述（原文）**：An unauthenticated attacker can fully view and modify the device's network and Modbus configuration through unprotected web-based interfaces.

### 88. CVE-2026-122186｜Microsoft / Microsoft Dataverse
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T23:18:24.527)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T23:18:24.527 / 2026-12-17T23:18:24.690
- **官方描述（原文）**：Improper neutralization of special elements used in an sql command ('sql injection') in Microsoft Dataverse allows an unauthorized attacker to elevate privileges over a network.

### 89. CVE-2026-119541｜IBM / CCX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T19:17:57.153)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T19:17:57.153 / 2026-12-17T21:17:48.417
- **官方描述（原文）**：IBM Content Cortex 26.0.0.0 and 26.0.1.0 could allow a remote authenticated attacker to execute arbitrary code due to improper control of code generation.

### 90. CVE-2026-119540｜IBM / CCX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T19:17:56.900)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T19:17:56.900 / 2026-12-17T20:18:00.087
- **官方描述（原文）**：IBM Content Cortex 26.0.0.0 and 26.0.1.0 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of input during web page generation.

### 91. CVE-2026-119314｜Tenable, Inc. / Identity Exposure
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T20:17:58.130)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T20:17:58.130 / 2026-12-17T20:50:28.983
- **官方描述（原文）**：A command injection vulnerability exists in the AD Events Listener of Tenable Identity Exposure on-premises versions 3.93.5 and earlier and 3.77.17 and earlier. An authenticated, remote attacker could execute arbitrary commands on the host.

### 92. CVE-2026-116373｜Apache Software Foundation / Apache SpamAssassin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T16:18:14.670)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T16:18:14.670 / 2026-12-17T22:17:56.343
- **官方描述（原文）**：A remote attacker who can connect to spamd can cause a denial of service in SpamAssassin's spamd daemon, when it runs with SSL enabled, by opening SSL connections to it. This issue affects Apache SpamAssassin: before 4.0.3. Users are recommended to upgrade to version 4.0.3, which fixes the issue. Until they can upgrade, users can use a firewall to allow connections to the spamd SSL port only from trusted IP addresses, which limits possible attackers to those addresses. spamd's own --allowed-ips option does not provide this protection.

### 93. CVE-2026-115432｜Intercede / MyID CMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:21:21.703)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:21:21.703 / 2026-12-17T22:17:55.687
- **官方描述（原文）**：SQL injection in the webpiv database selection feature of Intercede MyID CMS versions 12.0.0 through 12.18.0 allows unauthenticated attackers to read and modify database data.

### 94. CVE-2026-110683｜davidfcarr / RSVPMaker
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:21:18.517)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01134 / percentile=0.6812
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:21:18.517 / 2026-12-17T16:18:07.363
- **官方描述（原文）**：The RSVPMaker plugin for WordPress is vulnerable to unauthorized modification of data that can lead to privilege escalation due to a missing capability check in all versions up to, and including, 12.3.7 This makes it possible for unauthenticated attackers to update arbitrary options on the WordPress site. This can be leveraged to update the default role for registration to administrator and enable user registration for attackers to gain administrative user access to a vulnerable site.

### 95. CVE-2026-103947｜Tenable, Inc. / Nessus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T18:17:58.287)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T18:17:58.287 / 2026-12-18T05:19:18.863
- **官方描述（原文）**：Nessus versions prior to 10.12.5 do not sufficiently verify the integrity of plugin archives obtained through the plugin update channel. An attacker able to supply or alter the downloaded archive could cause unverified plugin content to be installed and run.

### 96. CVE-2022-51036｜Shenzhen Landray Software Co., Ltd. / Landray Office Automation (OA)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T19:17:48.820)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T19:17:48.820 / 2026-12-17T21:55:56.113
- **官方描述（原文）**：Landray OA contains an unauthenticated remote code execution vulnerability in the /data/sys-common/treexml.tmpl endpoint. The endpoint accepts an s_bean parameter that selects a server-side bean without requiring authentication. When s_bean is set to ruleFormulaValidate, the script parameter is evaluated as Java code by the formula validation engine. Unauthenticated remote attackers can submit a crafted POST request to execute arbitrary Java code and operating system commands with the privileges of the application server process. Exploitation evidence was first observed by the Shadowserver Foundation on 2026-06-26 (UTC).

### 97. CVE-2026-97375｜Athou / commafeed
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T19:18:41.473)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 4.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T19:18:41.473 / 2026-12-17T21:18:14.533
- **官方描述（原文）**：CommaFeed is a self-hosted RSS reader. The optional server-side request forgery protection in versions 7.1.0 and prior does not recognize IPv6 Unique Local Addresses or IPv4 carrier-grade NAT space as internal. An authenticated user can cause the server to make requests to reachable services in those ranges even when operators enable the protection. Version 7.2.0 is listed as patched.

### 98. CVE-2026-94466｜ChurchCRM / CRM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T19:18:41.347)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T19:18:41.347 / 2026-12-17T20:18:43.253
- **官方描述（原文）**：ChurchCRM is an open-source church management system. Prior to version 7.4.3, ChurchCRM's kiosk check-in, check-out, and notification actions verify that a device is accepted and assigned to an event, but do not verify that the targeted person belongs to its roster. An attacker able to act as an accepted kiosk can alter attendance and timeline records for people outside the roster and trigger email or SMS notifications to their families. Version 7.4.3 is listed as patched.

### 99. CVE-2026-94465｜ChurchCRM / CRM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T18:18:44.350)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T18:18:44.350 / 2026-12-17T21:18:14.303
- **官方描述（原文）**：ChurchCRM is an open-source church management system. Prior to version 7.4.3, ChurchCRM's member role change page reflects a query parameter into HTML without sanitizing or encoding it. An attacker can run script in the signed-in session of a user with Manage Groups & Roles permission who opens a crafted link. Version 7.4.3 is listed as patched.

### 100. CVE-2026-66899｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:25.833)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.6 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:25.833 / 2026-12-17T17:20:45.500
- **官方描述（原文）**：A flaw was found in QEMU's virtio-balloon device. When a guest triggers PCIe hot-unplug while the free-page-hint bottom half is running on an IOThread, the BH deletion is asynchronous and does not wait for an already-running callback to finish. The subsequent virtio_delete_queue() frees the vq->used_elems array while the IOThread BH continues to access it, resulting in a cross-thread use-after-free.

### 101. CVE-2026-16457｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:19.490)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:19.490 / 2026-12-17T16:19:02.187
- **官方描述（原文）**：A flaw was found in QEMU's packed virtqueue implementation. When a malformed descriptor on a packed virtqueue causes an error, virtio_queue_empty() does not return true for broken packed vrings unlike split vrings, causing the device handler loop to spin at 100% host CPU indefinitely.

### 102. CVE-2026-16288｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:19.270)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:19.270 / 2026-12-17T17:20:44.547
- **官方描述（原文）**：A flaw was found in QEMU's uefi-vars device. The uefi_vars_check_secure_boot() function does not guard SetupMode as read-only. A guest that has enrolled a Platform Key can write SetupMode=1 via an unauthenticated SetVariable call, re-enabling setup mode and bypassing PKCS7 verification for subsequent writes to Secure Boot key databases.

### 103. CVE-2026-155171｜CuyZ / Valinor
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T18:18:40.767)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T18:18:40.767 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：CuyZ Valinor 2.4.0 before 2.8.1 contains a key collision check bypass in KeyConverterNodeBuilder::convert() that records keys only when the converter changes them. Attackers can submit an already-converted key followed by a variant like role_ to override mapped values while raw-input WAFs, allow-lists or signature checks see the first value.

### 104. CVE-2026-155164｜KnifeLemon / Filee
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T18:18:39.253)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T18:18:39.253 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：Filee 2.4.0 before 2.7.0 contains an incomplete denylist vulnerability in LinkedContent.StripRtf() that allows attackers to bypass INCLUDEPICTURE field renaming in RTF documents. Attackers can place a \fldrslt control word before the INCLUDEPICTURE keyword so LibreOffice embeds pictures from local victim paths into converted output.

### 105. CVE-2026-155022｜GNU / LibreDWG
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:16.510)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:16.510 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：GNU LibreDWG before 0.15 contains an out-of-bounds write vulnerability in read_2004_compressed_section() in src/decode.c caused by 32-bit integer wraparound in bounds checks. Attackers can supply a crafted R2004 DWG file with malicious page address and size values that, when opened with dwgread or any application using the library, corrupts heap memory and crashes the process.

### 106. CVE-2026-155015｜ldqk / Masuit.Tools.Abstractions
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:15.060)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:15.060 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：Masuit.Tools.Abstractions before 2026.4.7 contains a hard-coded cryptographic key vulnerability in the RC2Crypt class, which uses a fixed RC2 key and IV by default. Attackers who obtain files written by EncryptToFile overloads can decrypt them with the published key and IV, recovering stored application secrets.

### 107. CVE-2026-155013｜ldqk / Masuit.Tools.Abstractions
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:14.653)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:14.653 / 2026-12-17T22:04:00.777
- **官方描述（原文）**：Masuit.Tools.Abstractions before 2026.4.7 contains a server-side request forgery protection bypass in MatchUrl() and IsExternalAddress() that treats hosts as external if any resolved address is public. Attackers controlling a domain can publish both public and private or loopback A records to pass validation and reach internal services or cloud metadata endpoints.

### 108. CVE-2026-154881｜未確認 / TinaCMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T18:18:34.787)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T18:18:34.787 / 2026-12-17T20:18:33.537
- **官方描述（原文）**：A flaw has been found in TinaCMS up to 3.15.4. This issue affects the function Save of the file packages/v4/@tinacms/tinacms/src/plugins/media/local/server/local-media.ts of the component Local Media Upload Plugin. This manipulation causes unrestricted upload. The attack can be initiated remotely. Patch name: 64e3517ec2959ca11484c35799c4f6eee2056acb. It is advisable to upgrade the affected component.

### 109. CVE-2026-154879｜Nextblock / CMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T18:18:34.180)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T18:18:34.180 / 2026-12-17T21:18:07.860
- **官方描述（原文）**：A security vulnerability has been detected in Nextblock CMS up to 0.23.11. This affects the function completeSetup of the file apps/nextblock/lib/setup/actions.ts of the component Setup Action. The manipulation of the argument resetFirst/envValues leads to missing authorization. It is possible to initiate the attack remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 110. CVE-2026-154876｜未確認 / Malwarebytes
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T17:20:42.283)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.4 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T17:20:42.283 / 2026-12-17T18:18:33.730
- **官方描述（原文）**：A vulnerability was identified in Malwarebytes 5.7.3.376 on Windows. Affected is the function DoDbMaintenanceHook in the library UpdateControllerImpl.dll of the component MBAMService Update Controller. Such manipulation leads to uncontrolled search path. The attack needs to be performed locally. The attack requires a high level of complexity. The exploitability is told to be difficult. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 111. CVE-2026-154869｜SonicJs-Org / SonicJS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:11.690)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:11.690 / 2026-12-17T17:20:41.440
- **官方描述（原文）**：A vulnerability was found in SonicJs-Org SonicJS up to 3.0.1. This vulnerability affects the function resolveCreateDocument/resolveDocuments/resolveDocument of the file packages/core/src/plugins/core-plugins/graphql-plugin/resolvers/mutations.ts of the component GraphQL Plugin. Performing a manipulation results in missing authorization. The attack is possible to be carried out remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 112. CVE-2026-154861｜Siping Jiuzhou Yitong Technology / CmsEasy
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:09.250)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:09.250 / 2026-12-17T15:26:09.510
- **官方描述（原文）**：A vulnerability was determined in Siping Jiuzhou Yitong Technology CmsEasy 7.7.7. The affected element is the function search_action of the file lib/default/archive_act.php of the component Front End Search. This manipulation of the argument search_catid causes sql injection. It is possible to initiate the attack remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### 113. CVE-2026-154828｜monoscope-tech / monoscope
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:05.050)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：0.00409 / percentile=0.37033
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:05.050 / 2026-12-17T17:20:40.383
- **官方描述（原文）**：Monoscope before 0.6.28 contains a stored cross-site scripting vulnerability in the Log Explorer that allows attackers holding a project ingest API key to inject HTML via log bodies. Attackers can submit logs through the OTLP /v1/logs endpoint containing an img tag with an onerror handler, which renders via unsafeHTML() to execute JavaScript in project members' browsers.

### 114. CVE-2026-154742｜SQLite / SQLite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:51.097)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.8 (MEDIUM)
- **EPSS**：0.00267 / percentile=0.19597
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:51.097 / 2026-12-17T17:20:38.443
- **官方描述（原文）**：SQLite through 3.55.0 built with FTS5 contains a heap buffer over-read in fts5FlushOneHash() when secure-delete is enabled, caused by fts5SegIterNext() not clearing the bDelete flag during fts5vocab scans. Attackers able to execute SQL statements can rewrite the same rowid within a transaction and read the resulting %_data blocks to disclose heap memory, including pointers, and corrupt the FTS5 index.

### 115. CVE-2026-154619｜arthajonar / voucher-management-system
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:44.397)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00623 / percentile=0.51484
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:44.397 / 2026-12-17T17:20:36.147
- **官方描述（原文）**：A vulnerability was found in arthajonar voucher-management-system up to 91e6685736e876356f55bb427669fa022bf70799. This affects the function store of the file app/Http/Controllers/VoucherController.php of the component Voucher Code Generation. Performing a manipulation results in generation of predictable numbers or identifiers. The attack is possible to be carried out remotely. The exploit has been made public and could be used. This product adopts a rolling release strategy to maintain continuous delivery. Therefore, version details for affected or updated releases cannot be specified. The project was informed of the problem early through an issue report but has not responded yet.

### 116. CVE-2026-150238｜ByteDance / @agent-infra/mcp-server-filesystem
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T16:18:32.823)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T16:18:32.823 / 2026-12-17T21:55:10.300
- **官方描述（原文）**：@agent-infra/mcp-server-filesystem through 1.2.29, an MCP filesystem server in the archived ByteDance UI-TARS-desktop project, contains a path traversal vulnerability in validatePath() that allows MCP clients, including AI agents acting on a chat prompt, to read files outside the configured allowed directories through the read_file tool. The allowed-directory check compares the normalized requested path with String.prototype.startsWith() against each allowed directory without enforcing a path separator boundary, so a sibling directory whose name begins with an allowed directory's name passes validation. For example, with --allowed-directories /home/ubuntu/folder, a read_file request for /home/ubuntu/folder_backup/test_backup.txt, or the relative path folder_backup/test_backup.txt, returns the file contents, while paths outside the shared prefix such as /home/ubuntu/another_folder are correctly denied.

### 117. CVE-2026-123069｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:22:06.167)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:22:06.167 / 2026-12-17T16:18:17.173
- **官方描述（原文）**：A use-after-free flaw was found in QEMU's KVM Xen emulation. The per-vCPU timers allocated by kvm_xen_init_vcpu() retain the owning CPUState pointer as their callback opaque, but no teardown path frees or cancels them on vCPU destruction. A guest can arm the periodic timer for a vCPU via VCPUOP_set_periodic_timer and then eject that vCPU via ACPI hotplug, leaving the armed timer pointing at a freed X86CPU object.

### 118. CVE-2025-71494｜Graphviz / Graphviz
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:21:15.040)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:21:15.040 / 2026-12-17T21:51:28.890
- **官方描述（原文）**：Graphviz before 16.1.2 contains a NULL pointer dereference vulnerability in build_ranks in lib/dotgen/mincross.c, which walks an empty cluster node list unchecked. Attackers can supply a crafted DOT graph with nested clusters and a rank=same subgraph to crash dot or libgvc-based applications.

### 119. CVE-2026-155065｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:18.073)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 3.7 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:18.073 / 2026-12-17T15:26:18.253
- **官方描述（原文）**：A flaw was found in Cockpit. The system does not properly sanitize or escape special characters in client-supplied HTTP cookie names. A remote attacker who controls a sibling host under the same domain name and tricks an authenticated user into visiting a crafted link can inject malicious cookie names into the victim's session context. This can result in arbitrary script execution in the user's browser, enabling Cross-Site Scripting (XSS).

### 120. CVE-2026-154873｜SonicJs-Org / SonicJS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T16:18:59.050)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T16:18:59.050 / 2026-12-17T17:20:41.847
- **官方描述（原文）**：A weakness has been identified in SonicJs-Org SonicJS up to 3.0.1. The impacted element is an unknown function of the file admin-content-list.template.ts of the component AI Search Plugin. This manipulation of the argument Query causes cross site scripting. The attack can be initiated remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 121. CVE-2026-154872｜SonicJs-Org / SonicJS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T16:18:58.773)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T16:18:58.773 / 2026-12-17T18:18:33.507
- **官方描述（原文）**：A security flaw has been discovered in SonicJs-Org SonicJS up to 3.0.1. The affected element is an unknown function of the file packages/core/src/routes/admin-media.ts of the component Admin Media Selector. The manipulation of the argument alt results in cross site scripting. It is possible to launch the attack remotely. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 122. CVE-2026-154871｜SonicJs-Org / SonicJS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T16:18:58.507)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T16:18:58.507 / 2026-12-17T17:20:41.647
- **官方描述（原文）**：A vulnerability was identified in SonicJs-Org SonicJS up to 3.0.1. Impacted is an unknown function of the file packages/core/src/routes/api-media.ts of the component Media Upload. The manipulation leads to cross site scripting. It is possible to initiate the attack remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 123. CVE-2026-154867｜Bigin / Scriptor
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:11.090)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.9 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:11.090 / 2026-12-17T18:18:33.290
- **官方描述（原文）**：A flaw has been found in Bigin Scriptor 2.0.0/2.0.1/2.1.0/2.2.0. Affected by this issue is some unknown functionality of the file boot/Editor/Auth/LoginAttempts.php of the component Editor Auth. This manipulation causes improper restriction of excessive authentication attempts. Remote exploitation of the attack is possible. The attack's complexity is rated as high. The exploitation is known to be difficult. The exploit has been published and may be used. Upgrading to version 2.2.1 can resolve this issue. Patch name: 3ec32add106a68f6ab11f6558642ad9791ac052c. Upgrading the affected component is advised. The vendor was contacted early about this disclosure.

### 124. CVE-2026-154866｜Bigin / Scriptor
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:10.773)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:10.773 / 2026-12-17T17:20:41.230
- **官方描述（原文）**：A vulnerability was detected in Bigin Scriptor up to 2.2.0. Affected by this vulnerability is the function constraintsFor of the file boot/Editor/Api/UploadEndpoint.php of the component Editor API Upload Endpoint. The manipulation results in unrestricted upload. The attack may be launched remotely. The exploit is now public and may be used. Upgrading to version 2.2.1 addresses this issue. The patch is identified as 3ec32add106a68f6ab11f6558642ad9791ac052c. It is recommended to upgrade the affected component. The vendor was contacted early about this disclosure.

### 125. CVE-2026-154863｜未確認 / Wazuh
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:09.960)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:09.960 / 2026-12-17T16:18:57.050
- **官方描述（原文）**：A security flaw has been discovered in Wazuh up to 4.14.10. This affects the function get_agent_conf/get_file_conf/get_agent_conf_multigroup/upload_group_configuration/upload_group_file of the file framework/wazuh/core/configuration.py. Performing a manipulation of the argument group_id results in path traversal. The attack can be initiated remotely. The exploit has been released to the public and may be used for attacks. Upgrading to version 4.14.11 mitigates this issue. The patch is named c710e6a80eb5b53f925c76242961c5f0e5bf3977. The affected component should be upgraded. The vendor was contacted early about this disclosure.

### 126. CVE-2026-154862｜未確認 / Portainer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:09.550)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:09.550 / 2026-12-17T18:18:33.070
- **官方描述（原文）**：A vulnerability was identified in Portainer up to 2.45.5. The impacted element is the function ProxyDockerRequest of the file api/http/proxy/factory/docker/transport.go of the component Docker API Proxy. Such manipulation leads to missing authorization. It is possible to launch the attack remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 127. CVE-2026-154856｜modified / eCommerce Shopsoftware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:08.110)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:08.110 / 2026-12-17T17:20:40.837
- **官方描述（原文）**：A vulnerability has been found in modified eCommerce Shopsoftware up to 3.3.0. This issue affects some unknown processing of the file admin/module_newsletter.php of the component Newsletter Module. The manipulation of the argument newsletter_body leads to cross site scripting. The attack is possible to be carried out remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 128. CVE-2026-154855｜modified / eCommerce Shopsoftware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:07.820)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.9 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:07.820 / 2026-12-17T16:18:56.593
- **官方描述（原文）**：A flaw has been found in modified eCommerce Shopsoftware up to 3.3.0. This vulnerability affects unknown code of the file checkout_process.php of the component Digital Downloads. Executing a manipulation of the argument download_key can lead to insufficiently random values. The attack can be executed remotely. The attack requires a high level of complexity. It is stated that the exploitability is difficult. The exploit has been published and may be used. Upgrading to version 3.3.1 is able to resolve this issue. Upgrading the affected component is recommended.

### 129. CVE-2026-154854｜modified / eCommerce Shopsoftware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:07.533)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:07.533 / 2026-12-17T18:18:32.690
- **官方描述（原文）**：A vulnerability was detected in modified eCommerce Shopsoftware up to 3.3.0. This affects an unknown part of the file admin/csv_backend.php of the component CSV Administration Module. Performing a manipulation of the argument CSV_CAT_DEPTH results in sql injection. Remote exploitation of the attack is possible. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 130. CVE-2026-154853｜modified / eCommerce Shopsoftware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:07.240)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:07.240 / 2026-12-17T17:20:40.633
- **官方描述（原文）**：A security vulnerability has been detected in modified eCommerce Shopsoftware up to 3.3.0. Affected by this issue is some unknown functionality of the file admin/backup.php. Such manipulation of the argument File leads to path traversal. The attack may be launched remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 131. CVE-2026-154851｜modified / eCommerce Shopsoftware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:26:06.593)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:26:06.593 / 2026-12-17T16:18:56.330
- **官方描述（原文）**：A security flaw has been discovered in modified eCommerce Shopsoftware up to 3.3.0. Affected is the function getSelectedCampaign of the file admin/includes/classes/campaigns.php of the component Admin Campaign Report. The manipulation of the argument campaign results in sql injection. The attack can be launched remotely. The exploit has been released to the public and may be used for attacks. Applying a patch is advised to resolve this issue.

### 132. CVE-2026-154617｜未確認 / Open5GS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:43.837)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00625 / percentile=0.51594
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:43.837 / 2026-12-17T18:18:32.037
- **官方描述（原文）**：A flaw has been found in Open5GS 2.7.7/2.8.0. The affected element is the function ngap_handle_error_indication of the file src/amf/ngap-handler.c of the component AMF. This manipulation causes incorrect authorization. Remote exploitation of the attack is possible. The exploit has been published and may be used. Patch name: 39211a78361c6818df4e5a38d8618873d1326e12. It is recommended to apply a patch to fix this issue.

### 133. CVE-2026-154616｜codewhale-hq / Codewhale
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:43.450)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00577 / percentile=0.49137
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:43.450 / 2026-12-17T17:20:35.930
- **官方描述（原文）**：A vulnerability was detected in codewhale-hq Codewhale up to 0.10.4. Impacted is the function select_sandbox of the file crates/sandbox/src/lib.rs of the component Linux Sandbox Selector. The manipulation results in protection mechanism failure. The attack may be launched remotely. The exploit is now public and may be used. Upgrading to version 0.10.5 is recommended to address this issue. The patch is identified as 1f3013c0d787e4b33f37daa882f8c8c5598f8485. You should upgrade the affected component.

### 134. CVE-2026-154425｜n8n-io / n8n
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:41.967)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.3 (LOW)
- **EPSS**：0.00338 / percentile=0.28848
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:41.967 / 2026-12-17T17:20:35.537
- **官方描述（原文）**：A vulnerability was determined in n8n-io n8n up to 3.6.5. This affects the function parsePolicy of the file packages/cli/src/services/workflow-review-policy.service.ts of the component workflow-reviews.ee. Executing a manipulation can lead to incorrect authorization. The attack may be launched remotely. Attacks of this nature are highly complex. The exploitability is reported as difficult. The exploit has been publicly disclosed and may be utilized. The pull request to fix this issue awaits acceptance.

### 135. CVE-2026-154424｜trycua / cua
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:41.687)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.1 (LOW)
- **EPSS**：0.00167 / percentile=0.05945
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:41.687 / 2026-12-17T19:18:37.273
- **官方描述（原文）**：A flaw has been found in trycua cua up to 0.11.18. Impacted is the function _save_credentials/_remember_token of the file libs/python/cua-sandbox/cua_sandbox/_auth.py of the component cua-sandbox. This manipulation causes incorrect permission assignment. It is possible to launch the attack on the local host. The complexity of an attack is rather high. The exploitability is considered difficult. The exploit has been published and may be used. The pull request to fix this issue awaits acceptance.

### 136. CVE-2026-154421｜opensandbox-group / OpenSandbox
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:25:41.387)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.00204 / percentile=0.10561
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:25:41.387 / 2026-12-17T18:18:31.820
- **官方描述（原文）**：A flaw has been found in opensandbox-group OpenSandbox up to 1.3.0. The impacted element is the function LoadInitialPolicyDetailed of the file components/egress/pkg/policy/persist.go of the component Egress Sidecar. Executing a manipulation can lead to incorrect authorization. The attack is restricted to local execution. The exploit has been published and may be used. Upgrading to version 1.3.1-rc.1 is sufficient to resolve this issue. This patch is called d0c3f343729836d1a98da5339801b036dacc594f. It is suggested to upgrade the affected component.

### 137. CVE-2026-132127｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T15:22:37.917)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 3.8 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T15:22:37.917 / 2026-12-17T16:18:19.167
- **官方描述（原文）**：A guest-controlled cdb_offset value in the SRP information unit is not bounds-checked before being used in vscsi_fetch_desc(). A malicious guest can set a large cdb_offset to make the PAPR virtual SCSI adapter read past the end of its fixed-size IU buffer, causing an out-of-bounds heap read. This affects the pseries machine type with the spapr-vscsi device.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-151754｜Barracuda Networks / Email Security Gateway (ESG)
- **Title**：Barracuda Email Security Gateway OS Command Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01145 / percentile=0.68357
- **CISA KEV**：listed=true / date_added=2026-12-17 / due_date=2026-12-20
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Barracuda Email Security Gateway (ESG) contains an OS command injection vulnerability that allows an unauthenticated remote attacker with access to the web interface to execute arbitrary operating system commands. Successful exploitation may result in root-level access to the appliance.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-133146｜Ping Identity / PingAM
- **Title**：Ping Identity PingAM Incomplete List of Disallowed Inputs Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-17 / due_date=2026-12-20
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Ping Identity PingAM contains an incomplete list of disallowed inputs vulnerability that could allow an attacker to register a username matching a reserved identity and gain temporary, unintended elevated access. The issue affects default, unhardened self-hosted deployments when self-service registration is exposed in the top-level realm, including certain deployments using PingIDM or ForgeOps.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-154269｜Drupal / Core
- **Title**：Drupal Core Missing Authorization Vulnerability
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-17 / due_date=2026-12-20
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Drupal Core contains a missing authorization vulnerability in the JSON:API component that does not sufficiently enforce access restrictions on certain data and values. An unauthenticated remote attacker could exploit this vulnerability to access and disclose information that should otherwise be restricted.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-132165｜Drupal / Core
- **Title**：Drupal Core Remote Code Execution Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.77298 / percentile=0.9957
- **CISA KEV**：listed=true / date_added=2026-11-24 / due_date=2026-11-27
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Drupal Core contains a not failing securely vulnerability that could allow an unauthenticated attacker to take over an existing site or execute arbitrary code via the Drupal installer. Under specific conditions, the attacker can use install.php to attempt to reinstall Drupal on the site.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2025-54249｜Adobe / Experience Manager
- **Title**：Adobe Experience Manager Server-Side Request Forgery Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：0.24631 / percentile=0.97979
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Adobe Experience Manager contains a server-side request forgery vulnerability that could allow a low-privileged attacker to manipulate server-side requests, bypass security controls, and obtain unauthorized read access
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2025-4388｜Liferay / Portal and DXP
- **Title**：Liferay Portal and DXP Cross-Site Scripting Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.16557 / percentile=0.97152
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Liferay Portal and Liferay DXP contain a reflected cross-site scripting vulnerability in the Marketplace App Manager component that could allow an unauthenticated remote attacker to inject JavaScript that executes in a user’s browser.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 7. CVE-2024-37152｜Argo Project / Argo CD
- **Title**：Argo Project Argo CD Improper Authentication Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.18624 / percentile=0.97397
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Argo CD contains an improper authentication vulnerability that could allow an unauthenticated attacker to access settings through the /api/v1/settings endpoint. The affected response hides other sensitive settings but exposes the passwordPattern setting.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 8. CVE-2023-45648｜Apache / Tomcat
- **Title**：Apache Tomcat Improper Input Validation Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：0.25193 / percentile=0.98023
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Apache Tomcat contains an improper input validation vulnerability in the parsing of HTTP trailer headers. An unauthenticated remote attacker can submit a specially crafted invalid trailer header that may cause Tomcat to treat a single request as multiple requests, potentially enabling HTTP request smuggling when Tomcat is deployed behind a reverse proxy.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-155018 | P3 / 38 | edrys-org / edrys | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-154724 | P3 / 38 | shibing624 / agentica | v4.0 9.3 (CRITICAL) | 0.00229 / percentile=0.14248 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-155155 | WATCH / 30 | ffalt / pdf.js-extract | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-155144 | WATCH / 30 | SigNoz / signoz | v4.0 8.4 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-155143 | WATCH / 30 | SigNoz / signoz | v4.0 8.4 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-155011 | WATCH / 30 | ldqk / Masuit.Tools.AspNetCore | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-154878 | WATCH / 30 | Dennis Bush / UFTP | v4.0 7.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-154826 | WATCH / 30 | MertJSX / folderhost | v4.0 7.1 (HIGH) | 0.00767 / percentile=0.573 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-154823 | WATCH / 30 | aelassas / wexflow | v4.0 8.7 (HIGH) | 0.00523 / percentile=0.45929 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-154720 | WATCH / 30 | fermiPy / fermipy | v4.0 8.5 (HIGH) | 0.00434 / percentile=0.3934 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2025-71484 | WATCH / 30 | Graphviz / Graphviz | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2023-54428 | WATCH / 30 | Graphviz / Graphviz | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-97392 | WATCH / 28 | dcostenco / prism-coder | v3.1 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-93417 | WATCH / 28 | kata-containers / kata-containers | v4.0 9.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-74910 | WATCH / 28 | RackTables development team / RackTables | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-155242 | WATCH / 28 | Google / Chrome | v3.1 9.6 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-155172 | WATCH / 28 | coaidev / CoAI | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-155139 | WATCH / 28 | Red Hat / Kernel Module Management Operator for Red Hat Openshift | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-155113 | WATCH / 28 | AnthonyGress / lab-dash | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-155066 | WATCH / 28 | Red Hat / Red Hat OpenShift Container Platform 4.22 | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-155010 | WATCH / 28 | usesend / useSend | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-154998 | WATCH / 28 | Red Hat / AWS Load Balancer Operator | v3.1 9.1 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：22。
- EPSS 未確認：20；Exploitation status 未確認：2。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-18T06:02:57.964999+00:00`；Delta generated at：`2026-12-18T06:02:57.964999+00:00`。

---

## 可驗證資料來源

- **CVE-2026-151754** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151754) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151754) · [Vendor / Advisory (trust.barracuda.com)](https://trust.barracuda.com/security/cve-2026-151754) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-133146** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133146) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (support.pingidentity.com)](https://support.pingidentity.com/s/article/SECADV202609-Privilege-Escalation-through-Self-Service-Registration-in-PingAM-and-ForgeOps-Platform-deployments) · [Vendor / Advisory (product-downloads.pingidentity.com)](https://product-downloads.pingidentity.com/browse/am/all/productId:am) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-154269** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154269) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (drupal.org)](https://www.drupal.org/sa-core-2026-020) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-132165** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132165) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-132165) · [Vendor / Advisory (drupal.org)](https://www.drupal.org/sa-core-2026-017) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2025-54249** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-54249) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-54249) · [Vendor / Advisory (helpx.adobe.com)](https://helpx.adobe.com/security/products/experience-manager/apsb25-90.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2025-4388** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-4388) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-4388) · [Vendor / Advisory (liferay.dev)](https://liferay.dev/portal/security/known-vulnerabilities/-/asset_publisher/jekt/content/CVE-2025-4388) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2024-37152** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-37152) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2024-37152) · [Vendor / Advisory (github.com)](https://github.com/argoproj/argo-cd/security/advisories/GHSA-87p9-x75h-p4j2) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2023-45648** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2023-45648) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2023-45648) · [Vendor / Advisory (tomcat.apache.org)](https://tomcat.apache.org/security-9) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-155018** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155018)
- **CVE-2026-154724** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154724) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154724)
- **CVE-2026-155155** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155155)
- **CVE-2026-155144** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155144)
- **CVE-2026-155143** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155143)
- **CVE-2026-155011** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155011)
- **CVE-2026-154878** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154878)
- **CVE-2026-154826** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154826) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154826)
- **CVE-2026-154823** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154823) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154823)
- **CVE-2026-154720** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154720) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154720)
- **CVE-2025-71484** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-71484)
- **CVE-2023-54428** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2023-54428)
- **CVE-2026-97392** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97392)
- **CVE-2026-93417** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-93417)
- **CVE-2026-74910** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-74910)
- **CVE-2026-155242** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155242)
- **CVE-2026-155172** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155172)
- **CVE-2026-155139** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155139)
- **CVE-2026-155113** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155113)
- **CVE-2026-155066** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155066)
- **CVE-2026-155010** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155010)
- **CVE-2026-154998** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154998)
- **CVE-2026-154961** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154961)
- **CVE-2026-154890** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154890) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154890)
- **CVE-2026-154860** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154860)
- **CVE-2026-154844** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154844) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154844)
- **CVE-2026-154827** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154827) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154827)
- **CVE-2026-154822** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154822) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154822)
- **CVE-2026-154738** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154738) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154738)
- **CVE-2026-154730** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154730) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154730)
- **CVE-2026-154729** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154729) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154729)
- **CVE-2026-154719** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154719) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154719)
- **CVE-2026-154293** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154293)
- **CVE-2026-154142** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154142)
- **CVE-2026-153857** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153857)
- **CVE-2026-153824** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153824)
- **CVE-2026-152656** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152656) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152656)
- **CVE-2026-152219** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152219)
- **CVE-2026-151113** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151113)
- **CVE-2026-151070** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151070)
- **CVE-2026-150691** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150691)
- **CVE-2026-150630** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150630)
- **CVE-2026-150549** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150549)
- **CVE-2026-150537** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150537)
- **CVE-2026-150536** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150536)
- **CVE-2026-150532** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150532)
- **CVE-2026-150531** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150531)
- **CVE-2026-150523** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150523)
- **CVE-2026-150239** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150239)
- **CVE-2026-149936** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149936)
- **CVE-2026-149934** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149934)
- **CVE-2026-149933** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149933)
- **CVE-2026-149932** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149932)
- **CVE-2026-149558** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149558)
- **CVE-2026-149557** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149557)
- **CVE-2026-149556** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149556)
- **CVE-2026-149344** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149344)
- **CVE-2026-149288** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149288) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149288)
- **CVE-2026-147761** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147761)
- **CVE-2026-147536** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147536)
- **CVE-2026-147386** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147386) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147386)
- **CVE-2026-147383** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147383) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147383)
- **CVE-2026-144285** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144285)
- **CVE-2026-143945** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143945)
- **CVE-2026-138442** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138442)
- **CVE-2026-138352** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138352)
- **CVE-2026-138228** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138228)
- **CVE-2026-137661** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137661)
- **CVE-2026-137380** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137380)
- **CVE-2026-134911** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134911)
- **CVE-2026-134905** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134905)
- **CVE-2026-131897** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-131897)
- **CVE-2026-131889** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-131889)
- **CVE-2026-131888** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-131888)
- **CVE-2026-128988** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128988)
- **CVE-2026-127226** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127226)
- **CVE-2026-127225** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127225)
- **CVE-2026-125148** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125148)
- **CVE-2026-123793** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123793)
- **CVE-2026-122186** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-122186)
- **CVE-2026-119541** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119541)
- **CVE-2026-119540** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119540)
- **CVE-2026-119314** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119314)
- **CVE-2026-116373** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-116373)
- **CVE-2026-115432** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115432)
- **CVE-2026-110683** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-110683) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-110683)
- **CVE-2026-103947** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-103947)
- **CVE-2022-51036** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2022-51036)
- **CVE-2026-97375** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97375)
- **CVE-2026-94466** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94466)
- **CVE-2026-94465** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94465)
- **CVE-2026-66899** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-66899)
- **CVE-2026-16457** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-16457)
- **CVE-2026-16288** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-16288)
- **CVE-2026-155171** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155171)
- **CVE-2026-155164** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155164)
- **CVE-2026-155022** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155022)
- **CVE-2026-155015** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155015)
- **CVE-2026-155013** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155013)
- **CVE-2026-154881** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154881)
- **CVE-2026-154879** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154879)
- **CVE-2026-154876** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154876)
- **CVE-2026-154869** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154869)
- **CVE-2026-154861** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154861)
- **CVE-2026-154828** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154828) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154828)
- **CVE-2026-154742** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154742) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154742)
- **CVE-2026-154619** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154619) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154619)
- **CVE-2026-150238** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150238)
- **CVE-2026-123069** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123069)
- **CVE-2025-71494** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-71494)
- **CVE-2026-155065** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155065)
- **CVE-2026-154873** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154873)
- **CVE-2026-154872** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154872)
- **CVE-2026-154871** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154871)
- **CVE-2026-154867** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154867)
- **CVE-2026-154866** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154866)
- **CVE-2026-154863** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154863)
- **CVE-2026-154862** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154862)
- **CVE-2026-154856** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154856)
- **CVE-2026-154855** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154855)
- **CVE-2026-154854** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154854)
- **CVE-2026-154853** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154853)
- **CVE-2026-154851** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154851)
- **CVE-2026-154617** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154617) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154617)
- **CVE-2026-154616** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154616) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154616)
- **CVE-2026-154425** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154425) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154425)
- **CVE-2026-154424** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154424) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154424)
- **CVE-2026-154421** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154421) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154421)
- **CVE-2026-132127** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132127)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
