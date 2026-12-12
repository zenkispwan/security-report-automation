# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**67** 筆符合目前門檻的重要變化；事件統計：EPSS_INCREASED=1、EXPLOITATION_CHANGED=7、NEW_CVE=59、NEW_KEV=1、RANSOMWARE_USE_CHANGED=1。
- Intelligence 候選：**30** 筆；P1 **2**、P2 **0**、P3 **0**、WATCH **28**。
- Baseline：state / generated_at=2026-12-11T15:57:59.163747+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-140097、CVE-2026-105519。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **67** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-140097｜Vite / Vite
- **Delta event**：NEW_KEV (from=false; to=true)；EXPLOITATION_CHANGED (from=poc; to=known_exploited)；RANSOMWARE_USE_CHANGED (from=未確認; to=Unknown)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)、DELTA_EXPLOIT_ESCALATION(+15)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-11 / due_date=2026-12-14
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-30T23:17:24.230 / 2026-12-12T06:18:54.550
- **官方描述（原文）**：Vite contains an improper encoding or escaping of output vulnerability that allows an unauthenticated remote attacker to inject code through crafted module identifiers. Successful exploitation can result in arbitrary code execution.

### 2. CVE-2026-147170｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 20；reasons：CVSS_CRITICAL(+20)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00661 / percentile=0.53306
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T11:17:39.710 / 2026-12-11T19:18:03.820
- **官方描述（原文）**：MISP decodes JSON request bodies using the simdjson PHP extension whenever a simdjson decoder function is present. The simdjson_plus build (1.0.0, shipped on stock misp-docker images) and the fork it derives from size an object's PHP table from simdjson's internal member count, which caps at 16,777,215, and then append keys without a capacity check. A compressed request body carrying a JSON object larger than that limit causes decoded values to be written past a heap-allocated table in the PHP-FPM worker, corrupting the heap or crashing the process. Request bodies reach the decoder, including anonymous ones per the commit message. An authenticated user could submit a crafted compressed request body to trigger the overflow; the reporter combined this with a separate address-disclosure issue to achieve command execution in core. Affected: MISP prior to 2.5.54

### 3. CVE-2026-147264｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 12；reasons：CVSS_HIGH(+12)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00465 / percentile=0.41979
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T13:19:13.380 / 2026-12-11T22:18:18.247
- **官方描述（原文）**：MISP contains a denial of service vulnerability caused by a memory safety bug in the simdjson_plus JSON decoder (version 1.0.0) and the fork it derives from (JakubOnderka/simdjson_php). The decoder resolves object keys using a hand-written hash chain walk that reads every entry's key as a string, while numeric keys are stored without one. When a JSON object contains numeric and string keys that collide in the hash chain, the decoder reads a NULL pointer and crashes the PHP-FPM worker. Preconditions: - The vulnerable decoder build (simdjson_plus or its fork) is installed and in use - The attacker can send JSON request bodies to MISP, including to anonymous endpoints such as the CSP report endpoint Impact: - An unauthenticated attacker can crash PHP-FPM workers by sending a small crafted JSON request - Repeated exploitation can exhaust the worker pool, causing a denial of service Affected versions: MISP before 2.5.54.

### 4. CVE-2026-147022｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 12；reasons：CVSS_HIGH(+12)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：0.00364 / percentile=0.32223
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:10.440 / 2026-12-11T19:18:02.630
- **官方描述（原文）**：MISP's bundled galaxy update mechanism identified target galaxies by type rather than by UUID. When a user with galaxy editor permissions created a custom galaxy using the same type as a bundled galaxy, the update would write bundled clusters into that custom galaxy instead of the authoritative bundled galaxy. The vulnerable behavior: - The update mapped each bundled cluster file to a galaxy by type, selecting the newest galaxy of that type - A custom galaxy with a matching type could take over the bundled galaxy's clusters and updates - With distribution 3, every organisation's events showed the bundled cluster under the custom galaxy's name Security impact: - Data integrity of bundled galaxy data is compromised - A galaxy editor can cause bundled clusters to appear under their custom galaxy for all organisations - The authoritative bundled galaxy may stop receiving updates Affected version: MISP < 2.5.54

### 5. CVE-2026-147021｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 4；reasons：CVSS_MEDIUM(+4)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00472 / percentile=0.42528
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:10.230 / 2026-12-11T19:18:02.453
- **官方描述（原文）**：MISP is an open source platform for sharing threat intelligence. In affected versions the access-control configuration for the events controller marked the import-module and module-result-handling actions as open to every role and authentication key (wildcard rule). Because of this overly permissive rule, principals that should not be able to add data — read-only users and read-only API keys, whose permissions are zeroed at login — could still invoke these actions and, through freetext-format import modules, create event proposals (shadow attributes). The comparable freetext import actions already required the add permission, so this was an inconsistent authorization gap in the role-based access model rather than a missing framework. Impact: - Read-only users and read-only API keys can create event proposals they are not authorized to add, a privilege-boundary violation affecting integrity. Affected versions: MISP prior to 2.5.54.

### 6. CVE-2026-147020｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 4；reasons：CVSS_MEDIUM(+4)
- **CVSS**：v4.0 4.8 (MEDIUM)
- **EPSS**：0.00412 / percentile=0.37489
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:10.020 / 2026-12-11T19:18:02.293
- **官方描述（原文）**：MISP contains a reflected cross-site scripting vulnerability in the object row retrieval endpoint. A user-supplied route parameter is embedded into an inline script block using only HTML escaping, which does not neutralize JavaScript-significant characters such as brackets and parentheses. An attacker can craft a malicious URL that, when followed by an authenticated user with permissions to add objects, causes arbitrary JavaScript to execute in the victim's browser context. This may allow session hijacking, unauthorized actions, or data exfiltration within the scope of the victim's privileges. Affected version: MISP < 2.5.54

### 7. CVE-2026-147019｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 4；reasons：CVSS_MEDIUM(+4)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00364 / percentile=0.32225
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:09.800 / 2026-12-11T17:20:40.777
- **官方描述（原文）**：MISP's galaxy cluster and galaxy edit endpoints authorized the record identified in the request URL but then saved the record named by the UUID supplied in the request body. The body UUID was resolved by the underlying model without any visibility or authorization check, so the record that was actually modified could differ from the record that was authorized. An authenticated user holding sync or galaxy-editor privileges could therefore target an arbitrary galaxy cluster or galaxy by supplying its UUID in the request body. This allowed a sync account to rewrite, re-share, or empty any locked galaxy cluster, including clusters that were not visible to it, and to make equivalent unauthorized changes to galaxies. Affected versions: MISP prior to 2.5.54.

### 8. CVE-2026-105519｜Microsoft / Windows
- **Delta event**：EPSS_INCREASED (from=0.09476; to=0.55467)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、RECENTLY_PUBLISHED(+8)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：0.55467 / percentile=0.99101
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-10T20:17:48.760 / 2026-12-11T21:17:57.020
- **官方描述（原文）**：Microsoft Windows Internet Information Services (IIS) contains an improper resolution of path equivalence vulnerability that allows an unauthenticated attacker to execute code over a network. Successful exploitation requires an affected application to use ASP.NET Forms authentication and configuration-based access restrictions on a protected endpoint.

### 9. CVE-2026-86021｜Receipt-Wrangler / receipt-wrangler
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T22:18:24.620)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.3 (HIGH)
- **EPSS**：0.01105 / percentile=0.67342
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T22:18:24.620 / 2026-12-12T00:17:54.870
- **官方描述（原文）**：Receipt Wrangler is an application for managing receipts. Prior to 7.1.0, POST /api/group/ accepts an unsanitized group name that internal/utils/files.go incorporates into a storage path using filepath.Join. Relative traversal components can move the group directory outside the data directory. Any authenticated account with app.groups.create, granted to the default Legacy User role, can create directories and cause group receipt image or PDF uploads to be written outside the intended storage tree. The group row is committed before directory creation, so a failed creation attempt targeting an existing directory can leave a persisted group. Group deletion invokes Group.AfterDelete in internal/models/group.go, which calls os.RemoveAll on the same name-derived path and can recursively delete the targeted directory. An attacker can destroy every group's stored receipts or delete application files and render the container service unavailable; file writes retain receipt-generated names and readback is limited to the uploaded files. This issue is fixed in 7.1.0.

### 10. CVE-2026-85735｜tumf / mcp-shell-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T18:24:21.130)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：0.01182 / percentile=0.69253
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T18:24:21.130 / 2026-12-11T20:18:39.300
- **官方描述（原文）**：mcp-shell-server provides an MCP server for allowlisted shell command execution with argument validation and audit logging. Prior to 1.1.2, the Git-specific policy in src/mcp_shell_server/command_validator.py rejects only selected execution-capable git -c configuration keys, allowing other keys such as core.fsmonitor and diff.external to launch external commands. When git is permitted by ALLOW_COMMANDS or ALLOW_PATTERNS and an attacker can influence shell_execute arguments in a Git working directory, the attacker can use command-scoped Git configuration to bypass the command-name allowlist and execute arbitrary commands with the MCP server process privileges. This issue is fixed in 1.1.2.

### 11. CVE-2026-84982｜hestiacp / hestiacp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T21:20:51.843)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：0.00938 / percentile=0.6254
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T21:20:51.843 / 2026-12-11T23:17:56.300
- **官方描述（原文）**：Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.7, the HestiaCP web/edit/server/hestiaweb/index.php authorization condition combines a non-admin check with an undefined ROOT_USER comparison, causing the rejection branch to remain false for low-privilege authenticated users. An attacker can submit the panel crontab form and add a privileged scheduled HestiaCP command, allowing a target administrator password to be changed when cron runs. This issue is fixed in version 1.9.7.

### 12. CVE-2026-84980｜hestiacp / hestiacp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T21:20:51.483)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：0.01329 / percentile=0.72445
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T21:20:51.483 / 2026-12-11T23:17:56.077
- **官方描述（原文）**：Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.7, an authenticated HestiaCP user can place shell metacharacters in backup restore parameters handled by web/schedule/restore/index.php. bin/v-schedule-user-restore wraps the already shell-quoted values in an additional layer of single quotes when writing the restore command to the root-executed $HESTIA/data/queue/backup.pipe queue, so the nested quoting can be broken when the queue is processed and arbitrary commands run as root. This issue is fixed in version 1.9.7.

### 13. CVE-2026-150359｜freeDiameter / freeDiameter
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T21:20:40.820)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00942 / percentile=0.6265
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T21:20:40.820 / 2026-12-12T00:17:53.460
- **官方描述（原文）**：freeDiameter 1.1.0 before 2.0.1 contains a stack-based buffer over-read in the app_radgw auth_diam_ans() function when formatting the Error-Reporting-Host AVP. A Diameter server or agent can send an Error-Reporting-Host value of 233 bytes or more to leak stack memory into RADIUS Reply-Message attributes or crash the daemon.

### 14. CVE-2026-150355｜pyload / pyload
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:37.293)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00666 / percentile=0.53528
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:37.293 / 2026-12-11T22:18:22.480
- **官方描述（原文）**：pyLoad before 0.5.0b3.dev103 contains a newline injection vulnerability in /json/save_config that allows non-admin users with SETTINGS permission to overwrite admin-only configuration options. Attackers can embed newlines and forged section headers in the webui.theme value so pyload.cfg reloads attacker-chosen storage_folder or reconnect.script values after restart.

### 15. CVE-2026-150286｜Imou / LC-TA4D
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T23:17:50.870)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：0.00836 / percentile=0.59423
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T23:17:50.870 / 2026-12-12T00:17:53.237
- **官方描述（原文）**：A security vulnerability has been detected in Imou LC-TA4D 3.010.0000000.1.R.250704. Affected by this vulnerability is an unknown functionality of the component RTSP OPTION Request Handler. The manipulation leads to resource consumption. Remote exploitation of the attack is possible. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 16. CVE-2026-150205｜tinyhttp / res
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T17:20:49.860)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.01506 / percentile=0.75656
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T17:20:49.860 / 2026-12-11T20:29:15.527
- **官方描述（原文）**：Tinyhttp @tinyhttp/res before 2.3.3 and @tinyhttp/app before 3.0.19 contain a path traversal vulnerability in res.download() because path.resolve() runs before the sendFile() '..' check. Unauthenticated remote attackers can supply '../' or '%2e%2e%2f' sequences in request values concatenated into download() paths to read arbitrary server-readable files.

### 17. CVE-2026-150203｜avo-hq / avo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T17:20:49.470)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.01053 / percentile=0.6591
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T17:20:49.470 / 2026-12-11T20:18:09.550
- **官方描述（原文）**：Avo before 3.35.7 and 4.0.0.beta.1 before 4.5.11 contains an uncontrolled resource consumption vulnerability that allows authenticated users to exhaust server resources via an unbounded per_page parameter. Attackers can request resource index or association tables with huge per_page values, persisted in cookie or session, forcing full-table rendering that exhausts memory or request time.

### 18. CVE-2026-150137｜CESNET / libnetconf2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T17:20:49.107)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.01103 / percentile=0.67273
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T17:20:49.107 / 2026-12-11T20:29:15.527
- **官方描述（原文）**：CESNET libnetconf2 2.0.1 through 4.6.4 contains a type confusion vulnerability in nc_server_recv_hello_io() and nc_client_recv_hello_io() that allows heap out-of-bounds reads by never validating the hello root element. Authenticated SSH clients can send a known data tree such as yang-library on the netconf subsystem to crash the server, and malicious servers can crash connecting clients.

### 19. CVE-2026-150008｜open5gs / open5gs
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T17:20:46.637)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.3 (HIGH)
- **EPSS**：0.00771 / percentile=0.57395
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T17:20:46.637 / 2026-12-11T17:20:46.820
- **官方描述（原文）**：Open5GS through 2.8.0 contains a use-after-free vulnerability in the PCF that allows SBI network function peers to corrupt PCF memory by answering requests after session removal. A UDR peer delaying nudr-dr sm-data replies past pcf_sess_remove() triggers an 8-byte write into freed session memory, corrupting transaction lists and terminating the PCF.

### 20. CVE-2026-102347｜pdovhomilja / nextcrm-app
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T23:17:48.080)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.6 (HIGH)
- **EPSS**：0.00403 / percentile=0.36604
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T23:17:48.080 / 2026-12-12T00:17:52.020
- **官方描述（原文）**：NextCRM is open-source customer relationship management (CRM) software. Prior to 0.18.0, MCP project tools in lib/mcp/tools/projects.ts incorrectly use the read-like userBoardWhere() predicate, including sharedWith, to authorize board writes, and omit parent board or task authorization for several section, task, comment, and document-link operations. A low-privileged authenticated user with an MCP API token can alter or soft-delete boards shared for read access, create or change sections and tasks, move or complete tasks, and add comments. Supplying object UUIDs also permits operations outside the normal project scope; projects_get_task and projects_list_comments disclose task comments and linked document metadata, while projects_assign_document links task and document IDs without checking either object's permissions. Normal project actions restrict board writes to owners, managers, and admins, but the MCP paths do not preserve that distinction. Unauthorized deletion or completion disrupts project tracking. This issue is fixed in version 0.18.0.

### 21. CVE-2026-102343｜kunchenguid / chrome-devtools-axi
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T22:18:12.730)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.3 (HIGH)
- **EPSS**：0.00489 / percentile=0.43739
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T22:18:12.730 / 2026-12-12T00:17:51.860
- **官方描述（原文）**：chrome-devtools-axi is an AXI-compliant wrapper for chrome-devtools-mcp. Prior to 0.1.27, the persistent loopback HTTP bridge in src/bridge.ts exposes Chrome DevTools Protocol tools without authentication or Host or Origin validation. createBridgeServer forwards requests directly to handleBridgeRequest, which routes by method and path; GET /health and GET /tools are unprotected, and POST /call reaches handleCallRequest to invoke a caller-selected tool with supplied arguments. parseBridgeCallPayload parses JSON without validating Content-Type, so text/plain bodies permit state-changing cross-origin requests without a CORS preflight. While a bridge is running, a victim visiting an attacker-controlled page can be targeted by DNS rebinding to 127.0.0.1; binding only to loopback does not stop requests originating in the victim's browser. The default port is 9224, selected through DEFAULT_BASE_PORT in src/sessions.ts, and named-session ports are deterministically derived. Tool access enables evaluate_script execution in browser pages, navigate_page navigation and content reading, take_screenshot capture, and click and fill interactions. This permits reading authenticated page content and non-HttpOnly cookies, performing authenticated actions, reaching loopback, LAN or cloud-metadata services, and disrupting browser availability. HttpOnly cookies are not directly readable through document.cookie, although authenticated page access remains possible. buildTransportArgs determines the impact: isolated headless mode still permits script execution, navigation, response reading and screenshots; CHROME_DEVTOOLS_AXI_AUTO_CONNECT, CHROME_DEVTOOLS_AXI_BROWSER_URL and CHROME_DEVTOOLS_AXI_USER_DATA_DIR modes can expose the user's running browser or persistent authenticated sessions. No user interaction beyond visiting the page is required. This issue is fixed in version 0.1.27.

### 22. CVE-2026-102338｜openwrt / uhttpd
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T23:17:47.907)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.00684 / percentile=0.54279
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T23:17:47.907 / 2026-12-12T00:17:50.740
- **官方描述（原文）**：uhttpd is a small HTTP server. Prior to commit f6c2fcfa539de49ddf6de8f805110c8804602e98, client_parse_header in client.c imposes neither a header-count limit nor a cumulative-header-byte budget before blobmsg_add_string appends headers to the heap-backed cl->hdr buffer. An unauthenticated attacker with network access to the service can keep concurrent requests in the header phase by streaming header lines without a terminating empty line; the approximately 4096-byte per-line limit does not prevent cumulative growth, and incoming lines rearm the network timeout. Each connection saturates gracefully at the libubox blob ceiling of approximately 16 MiB rather than overflowing, but aggregate allocations across connections, with a default connection limit of 100, can exhaust router memory and cause the daemon to be OOM-killed. Reallocation copying also stalls the single-threaded event loop, disrupting the LuCI interface and /ubus RPC web-management plane. The demonstrated default OpenWrt setup permits access from the LAN while rejecting WAN access; no memory disclosure, integrity violation or code execution is established, and service can recover after connections close or the daemon restarts. This issue is fixed in commit f6c2fcfa539de49ddf6de8f805110c8804602e98.

### 23. CVE-2026-97386｜Micro-Novelty / IntegratedPipeline-Framework-for-Continual-learning-Machine-Learning-Models
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T22:18:25.660)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00989 / percentile=0.64103
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T22:18:25.660 / 2026-12-11T22:18:25.660
- **官方描述（原文）**：AbstractIntegratedModule is a framework for building stateful continual-learning machine learning models optimized for edge devices. From 0.1.0 until 0.8.2, the AbstractIntegratedModule P2P socket receive path calls pickle.loads on untrusted peer data before _verify_signature checks the message signature. An attacker able to reach the socket can supply crafted pickle data that executes arbitrary code before signature verification occurs. Message-signature authentication therefore cannot protect the deserialization step. Network reachability remains a prerequisite; SSL-based authentication and rate limiting are separate deployment controls, not a correction of the unsafe ordering. This issue is fixed in version 0.8.2.

### 24. CVE-2026-91031｜Sunhillo / Sureline
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T17:20:57.617)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.03734 / percentile=0.90408
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T17:20:57.617 / 2026-12-11T17:20:57.617
- **官方描述（原文）**：The affected product is vulnerable to command injection as root through a vulnerable Common Gateway Interface script. This vulnerability can be exploited by an unauthenticated user and allows a malicious user to execute arbitrary commands on the target device.

### 25. CVE-2026-86037｜Receipt-Wrangler / receipt-wrangler
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T22:18:24.790)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01027 / percentile=0.65209
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T22:18:24.790 / 2026-12-11T22:18:24.790
- **官方描述（原文）**：Receipt Wrangler is an application for managing receipts. Prior to 7.1.0, IMAP attachment handling in api/imap-client/imap_client.py uses the raw MIME Content-Disposition filename in os.path.join without restricting the result to the temporary directory. When an administrator has enabled email integration for a group, an unauthenticated sender able to email the monitored inbox can supply relative traversal components or an absolute attachment path and cause attacker-controlled attachment bytes to overwrite files accessible to the API process. Only the declared image or PDF MIME type is checked, and empty sender and subject allow-lists accept all messages by default. The same unsanitized filename also reaches downstream Go path construction in api/internal/wranglerasynq/email.go and the stored FileData.Name. Unlike HTTP multipart uploads, email attachment filenames do not receive basename normalization. Overwriting an imported Python module can execute attacker-controlled code on the next poll; the shipped root-running images permit full container compromise, while non-root deployments limit reachable files but can still expose process-owned executable code. This issue is fixed in 7.1.0.

### 26. CVE-2026-84984｜hestiacp / hestiacp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T21:20:52.183)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.01028 / percentile=0.65221
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T21:20:52.183 / 2026-12-11T21:20:52.330
- **官方描述（原文）**：Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.7, a low-privilege HestiaCP user can create a quote-bearing directory path and store it in the CUSTOM_DOCROOT, CUSTOM_PHPROOT, or FTP_PATH field of web.conf. bin/v-search-user-object evaluates matched configuration data before validating its type, so opening the panel search feature can interpret command substitution from the stored path in a root process and execute arbitrary commands as root. This issue is fixed in version 1.9.7.

### 27. CVE-2026-84981｜hestiacp / hestiacp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T21:20:51.660)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00836 / percentile=0.59421
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T21:20:51.660 / 2026-12-11T21:20:51.810
- **官方描述（原文）**：Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.5, an authenticated HestiaCP user can store crafted values in cron.conf, DNS TXT records, or mail forward addresses that are later processed by func/main.sh parse_object_kv_list. The function captures trace and command output from a sandboxed eval, splits that output, and evaluates accepted key-value lines again in the root caller, allowing command substitution in a stored value to execute as root. This issue is fixed in version 1.9.5.

### 28. CVE-2026-84979｜hestiacp / hestiacp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T21:20:51.313)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00836 / percentile=0.59421
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T21:20:51.313 / 2026-12-11T21:20:51.453
- **官方描述（原文）**：Hestia Control Panel is a lightweight and powerful control panel for the modern web. Prior to 1.9.5, an authenticated low-privilege HestiaCP user can submit a cron command that bin/v-add-cron-job processes with an unquoted echo invocation, allowing newline injection into cron.conf. func/main.sh parse_object_kv_list then captures output from a sandboxed eval and evaluates matching key-value output again in the root caller, allowing attacker-controlled command substitution to execute as root during cron synchronization. This issue is fixed in version 1.9.5.

### 29. CVE-2026-84976｜hestiacp / hestiacp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T21:20:50.547)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00969 / percentile=0.6351
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T21:20:50.547 / 2026-12-11T21:20:50.953
- **官方描述（原文）**：Hestia Control Panel is a lightweight and powerful control panel for the modern web. From 1.9.0 until 1.9.6, when the web terminal is enabled, an unauthenticated attacker can place a user|s: serialized field marker in an HTTP header that web/inc/main.php stores in the user_combined_ip value under /usr/local/hestia/data/sessions/. src/deb/web-terminal/server.js parses the same session file with plain string splitting rather than PHP serialization semantics and does not require an authenticated user field, so the injected marker can be interpreted as the root username and the root-running terminal service can spawn a root shell. This issue is fixed in version 1.9.6.

### 30. CVE-2026-77279｜OpenIdentityPlatform / OpenDJ
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T22:18:24.127)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.4 (CRITICAL)
- **EPSS**：0.01177 / percentile=0.69092
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T22:18:24.127 / 2026-12-12T00:17:54.727
- **官方描述（原文）**：OpenDJ is an LDAPv3 compliant directory service. Prior to 5.1.2, the DSMLv2 SOAP gateway, opendj-dsml-servlet, dereferences attacker-supplied xsd:anyURI values server-side without a scheme allowlist, egress filtering or a size cap, and is reachable without authentication by default. A remote unauthenticated attacker can submit a DSML add or modify request containing a URI that causes server-side requests to internal services and cloud metadata endpoints. The same dereferencing operation permits local file disclosure through file: URIs and memory-exhaustion denial of service through unbounded response reads. This issue is fixed in version 5.1.2.

### 31. CVE-2026-62261｜OpenIdentityPlatform / OpenAM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T23:17:53.947)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.01072 / percentile=0.66476
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T23:17:53.947 / 2026-12-11T23:17:54.100
- **官方描述（原文）**：Open Access Management (OpenAM) is an access management solution. Prior to 16.1.2, server-side Groovy script compilation permits compile-time transformations such as @groovy.transform.ASTTest and @Grab to execute arbitrary code before the runtime-only org.kohsuke.groovy.sandbox controls apply. CompilerConfiguration lacks a SecureASTCustomizer and does not reject these transformations. An authenticated user with script validation or creation rights in any realm, including a delegated realm administrator authorized through realm MODIFY delegation at /json/{realm}/scripts, can execute operating-system commands as the OpenAM JVM user and compromise the entire instance and every hosted realm or tenant. Validation alone triggers compilation, without persisting or executing the script through a scripting flow. The SecurityManager backstop is ineffective on modern JDKs and returns null on JDK 24 and later. This issue is fixed in version 16.1.2.

### 32. CVE-2026-150514｜wollomatic / socket-proxy
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T01:17:12.117)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00398 / percentile=0.36088
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T01:17:12.117 / 2026-12-12T01:17:12.117
- **官方描述（原文）**：Wollomatic socket-proxy 1.8.0 before 1.13.0 contains an incorrect authorization vulnerability that allows permitted clients to bypass the -allowbindmountfrom restriction because checkBindMountRestrictions inspects only versioned Docker API paths. Attackers can send unversioned POST /containers/create requests, bind-backed named volumes, VolumesFrom, or unparseable JSON bodies to mount host directories and read or modify host files.

### 33. CVE-2026-150504｜wizarrrr / wizarr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T01:17:10.210)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01085 / percentile=0.66854
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T01:17:10.210 / 2026-12-12T01:17:10.400
- **官方描述（原文）**：Wizarr 2025.7.5 before 2026.12.0 contains an authentication bypass vulnerability that allows attackers knowing an admin password to skip the passkey second factor via /complete-2fa. Attackers can submit the password to /login then POST directly to /complete-2fa to obtain an admin session controlling invitations, media server users, and stored credentials.

### 34. CVE-2026-150443｜tediousjs / tedious
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T21:20:42.370)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00743 / percentile=0.56443
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T21:20:42.370 / 2026-12-11T21:20:42.370
- **官方描述（原文）**：tedious from 1.3.0 before 20.4.2 contains an SQL injection vulnerability that allows attackers to inject T-SQL by supplying column names containing unescaped closing brackets to BulkLoad.addColumn(). When applications derive column names from attacker input, a ']' prematurely closes the delimited identifier in bulk insert SQL, letting attackers execute statements with the application's database privileges.

### 35. CVE-2026-150350｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:36.160)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:36.160 / 2026-12-11T20:18:36.347
- **官方描述（原文）**：Incus before 7.7.0 contains an authorization bypass vulnerability that allows restricted clients to create custom volumes in the default project by importing instance backups declaring dependent disk volumes. Attackers in projects with features.storage.volumes disabled can bypass project restrictions, including block.create_options passed to the filesystem formatter running as root on block storage pools.

### 36. CVE-2026-150346｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:35.283)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:35.283 / 2026-12-11T20:18:35.433
- **官方描述（原文）**：Incus before 7.7.0 fails to enforce the block.create_options restriction on instance root volumes, allowing restricted project users to pass arguments to a root-run filesystem formatter. Attackers can set the option through root disk initial. values, crafted instance backups, or migration source volume configuration to read host files on block-backed pools.

### 37. CVE-2026-150342｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:34.470)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00382 / percentile=0.34348
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:34.470 / 2026-12-11T20:18:34.643
- **官方描述（原文）**：Incus before 7.7.0 contains multiple certificate trust handling flaws that allow restricted or revoked TLS clients to gain unrestricted access to the server. Attackers can renew certificates mid-request, edit their own project restrictions, or spoof cluster forwarding identity headers to obtain root-equivalent control of every project and instance.

### 38. CVE-2026-150341｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:34.257)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00858 / percentile=0.60126
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:34.257 / 2026-12-11T20:18:34.437
- **官方描述（原文）**：Incus before 7.7.0 contains an authentication bypass vulnerability that allows remote attackers to access the API by presenting any JWT signed by the configured OIDC issuer when oidc.audience is unset. Attackers can replay tokens issued to other applications, userless tokens, or ID tokens, or claim unverified email addresses, to gain full control of the Incus server or impersonate users.

### 39. CVE-2026-150340｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:34.023)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00858 / percentile=0.60115
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:34.023 / 2026-12-11T20:18:34.223
- **官方描述（原文）**：Incus before 7.7.0 contains a path traversal and symlink-following vulnerability that allows project-scoped clients to read and write arbitrary host files as root through backups, image publishing, storage volumes and migration. Attackers can swap directories for symlinks during volume walks, abuse unvalidated image fingerprints or snapshot names, or race unpacks to fully compromise the host and its instances.

### 40. CVE-2026-150339｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:33.763)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.01183 / percentile=0.69265
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:33.763 / 2026-12-11T23:17:52.790
- **官方描述（原文）**：Incus incusd before 7.7.0 lets users confined to restricted projects reach the host because disk, unix and TPM device paths may contain '..', root-run QEMU tools follow guessed disk formats and QCOW2 backing files, and raw.idmap can bypass ID restrictions. Attackers, including local incus-user users, can mount host directories, read host files or Ceph RBD images, and gain host root.

### 41. CVE-2026-150338｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:33.543)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00775 / percentile=0.57514
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:33.543 / 2026-12-11T20:18:33.733
- **官方描述（原文）**：Incus before 7.7.0 contains a configuration injection vulnerability that allows clients to bypass project restrictions by shipping a liblxc configuration file in an image or backup volume. Attackers can create a container from a crafted image, even in restricted projects, or race profile renames to store raw.lxc and run commands as root on the host.

### 42. CVE-2026-150337｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:33.187)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00214 / percentile=0.12357
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:33.187 / 2026-12-11T20:18:33.507
- **官方描述（原文）**：Incus before 7.7.0 contains multiple flaws in incusd where root-run code trusts user-controlled resources, including unverified rsync transfer socket peers, path-based proxy socket ownership, attacker-set container directory ownership, and setuid-honoring disk staging mounts. Incus group members can gain host root by running setuid-root files from owned container directories or staging mounts, while unprivileged local users can hijack transfers, seize host files, or inject AppArmor rules when others trigger transfers, instance starts, or proxy devices.

### 43. CVE-2026-150336｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:32.707)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00676 / percentile=0.53938
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:32.707 / 2026-12-11T20:18:33.117
- **官方描述（原文）**：Incus before 7.7.0 contains a file API and SFTP helper that enters an instance's root filesystem before the C library finishes initializing, so locale and name service modules are loaded from instance-controlled files by a root process on the host. A project-restricted client can push a crafted shared object into a container or custom volume and list a directory to run code as root on the host; with syscall interception enabled, container root can also hijack the daemon database socket or read daemon memory.

### 44. CVE-2026-150334｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:31.710)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.00512 / percentile=0.45306
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:31.710 / 2026-12-11T20:18:32.117
- **官方描述（原文）**：Incus before 7.7.0 contains an authorization bypass vulnerability in storage volume, backup and bucket API paths that skip project restrictions or match objects by non-unique names. Restricted or per-object authorized clients can rename or delete other projects' backups, read record-output, access same-named custom volumes, and bypass restricted.cluster.groups.

### 45. CVE-2026-150333｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:31.233)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.00512 / percentile=0.45307
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:31.233 / 2026-12-11T20:18:31.600
- **官方描述（原文）**：Incus before 7.7.0 contains multiple authorization bypass vulnerabilities that allow restricted clients to perform instance, snapshot and image operations without the required permissions. Attackers can push live migration state that CRIU restores as root to read the server private key, alter default project images, or overwrite other instances and volumes.

### 46. CVE-2026-150331｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:30.287)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.00619 / percentile=0.51355
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:30.287 / 2026-12-11T23:17:52.487
- **官方描述（原文）**：Incus before 7.7.0 contains an information disclosure vulnerability that allows lower-privileged clients to read credentials and other projects' details through API responses, exported files and host artifacts. Read-only OpenFGA viewers can retrieve the OpenFGA token via GET /1.0 to gain administrative access, while instance viewers can obtain Ceph keys from qemu.qmp.log.

### 47. CVE-2026-150320｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:24.633)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00676 / percentile=0.53938
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:24.633 / 2026-12-11T20:18:25.007
- **官方描述（原文）**：Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted project users to read and write host devices by opening device nodes through the root file transfer helper. Attackers can import images or backups containing block or character device nodes, then use file pull or push to access host disks and take over the host.

### 48. CVE-2026-150319｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:24.193)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00742 / percentile=0.56415
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:24.193 / 2026-12-11T23:17:52.040
- **官方描述（原文）**：Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted project users to mount attacker-built filesystems over any host path by importing a filesystem stream declared as block content. Attackers can set a chosen mount point that ZFS mounts as root persistently, overlaying SSH keys, sudo or cron files, or placing setuid-root binaries to gain root on the host.

### 49. CVE-2026-150315｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:22.113)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00964 / percentile=0.63315
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:22.113 / 2026-12-11T23:17:51.893
- **官方描述（原文）**：Incus from 6.0.0 before 6.0.8 contains a configuration injection vulnerability that allows restricted clients to inject liblxc directives by placing line breaks in instance configuration keys or values. Attackers can embed line feeds or carriage returns in linux.sysctl.*, environment.*, or limits.kernel.* entries to add hooks that run as unconfined root on the host at container start.

### 50. CVE-2026-150314｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:21.603)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00779 / percentile=0.57624
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:21.603 / 2026-12-11T20:18:22.007
- **官方描述（原文）**：Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted clients, incus-user local users, or OCI image authors to execute code as host root by injecting environment variables into the privileged container start helper. Attackers can set PATH through environment.* keys or image Env to point at a setuid id-mapping helper they own, or export a bash shell function, to gain root execution on the host.

### 51. CVE-2026-137009｜hestiacp / hestiacp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T21:20:07.973)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00836 / percentile=0.59421
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T21:20:07.973 / 2026-12-11T21:20:08.137
- **官方描述（原文）**：Hestia Control Panel is a lightweight and powerful control panel for the modern web. From 1.9.0 until 1.9.8, an authenticated non-admin HestiaCP user can supply crafted snapshot or restore-target values to web/schedule/restore/incremental/index.php. bin/v-schedule-user-restore-restic receives the original argument bytes after the first shell hop and writes them unescaped into the root-executed $HESTIA/data/queue/backup.pipe queue, allowing a single quote to terminate the queued argument and inject commands that execute as root when the backup queue runs. This issue is fixed in version 1.9.8.

### 52. CVE-2026-136498｜DALIBO / PostgreSQL Anonymizer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T18:23:12.307)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00874 / percentile=0.60612
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T18:23:12.307 / 2026-12-11T18:23:12.437
- **官方描述（原文）**：PostgreSQL Anonymizer provides SECURITY DEFINER functions, owned by the role that installed the extension and executable by PUBLIC, that use unqualified type casts: anon.hash() and anon.random_hash() cast to BYTEA in anon.digest(), and the anon.pseudo_*() functions cast to TEXT in anon.projection_to_oid(). Although these functions set an empty search_path, PostgreSQL still resolves types and relations in the session temporary schema (pg_temp) before anything else. Any user able to connect and create objects in pg_temp (granted to PUBLIC by default via the TEMPORARY privilege) can create a domain named pg_temp.bytea or pg_temp.text whose CHECK constraint runs arbitrary code; when the definer function evaluates the unqualified cast, that code runs with the privileges of the extension owner, allowing escalation to superuser. The issue is fixed in PostgreSQL Anonymizer 3.4.0 and later versions.

### 53. CVE-2026-136494｜DALIBO / PostgreSQL Anonymizer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T18:23:11.807)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00955 / percentile=0.63062
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T18:23:11.807 / 2026-12-11T18:23:11.937
- **官方描述（原文）**：PostgreSQL Anonymizer contains a vulnerability that allows any login role to execute arbitrary code with the privileges of the PostgreSQL superuser who installed the extension. The eight anon.pseudo_*() pseudonymization functions are declared SECURITY DEFINER, are executable by PUBLIC, and accept a polymorphic seed argument of type ANYELEMENT. Inside the superuser security context, that seed is cast to text. A non-superuser can define a composite type and a cast to text backed by its own function in the temporary schema, then pass a value of that type to one of these functions, so that the attacker's cast function runs as the superuser. This bypasses the anon.nosuperuser and anon.restrict_to_trusted_schemas protections, which are only enforced in the masking engine. Exploitation requires that the fake-data tables have been loaded with anon.init(), the standard installation step for the pseudonymization functions. The problem is resolved in PostgreSQL Anonymizer 3.4.0 and later versions.

### 54. CVE-2026-125938｜Sungrow / Logger1000A
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T18:22:07.573)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.9 (CRITICAL)
- **EPSS**：0.00628 / percentile=0.518
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T18:22:07.573 / 2026-12-11T18:22:07.573
- **官方描述（原文）**：In Sungrow Logger1000A, the password recovery mechanism relies on hardcoded cryptographic material and predictable inputs. An attacker with knowledge of device-specific information may be able to generate valid password reset credentials and gain unauthorized access to privileged accounts.

### 55. CVE-2026-125937｜Sungrow / Logger1000A
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T18:22:07.390)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00293 / percentile=0.23341
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T18:22:07.390 / 2026-12-11T18:22:07.390
- **官方描述（原文）**：In Sungrow Logger1000A, an authenticated attacker may be able to upload and install a malicious firmware package, resulting in arbitrary code execution with elevated privileges.

### 56. CVE-2026-125936｜Sungrow / Logger1000A
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T18:22:07.210)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：0.00537 / percentile=0.46895
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T18:22:07.210 / 2026-12-11T18:22:07.210
- **官方描述（原文）**：In Sungrow Logger1000A, a privileged service account uses a predictable password-generation mechanism. If the account is enabled, an attacker may be able to derive valid credentials and obtain unauthorized access to the device with elevated privileges.

### 57. CVE-2026-121844｜Red Hat / Red Hat build of Quarkus 3.33.4.SP4
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T17:20:33.433)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.009 / percentile=0.61342
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T17:20:33.433 / 2026-12-11T21:18:01.027
- **官方描述（原文）**：A flaw was found in the Quarkus HTTP security component, which is used to protect web applications and services. The issue occurs because the security layer and the web router handle special characters in web addresses differently. An attacker can use specially crafted addresses with encoded slashes and matrix parameters to trick the security system into allowing access to protected parts of the application without authentication.

### 58. CVE-2026-121840｜Red Hat / Red Hat build of Quarkus 3.33.4.SP4
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T17:20:33.157)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.01078 / percentile=0.66649
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T17:20:33.157 / 2026-12-11T21:18:00.833
- **官方描述（原文）**：A flaw was found in the Quarkus HTTP security component, which is used to manage access controls for web applications. The issue occurs when the system incorrectly merges different security policies for the same web path, causing it to ignore required authentication rules in favor of public access rules. An unauthenticated attacker could exploit this to bypass security protections and access restricted parts of the application.

### 59. CVE-2026-102348｜pdovhomilja / nextcrm-app
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T23:17:48.247)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00524 / percentile=0.46072
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T23:17:48.247 / 2026-12-11T23:17:48.247
- **官方描述（原文）**：NextCRM is open-source customer relationship management (CRM) software. Prior to 0.18.0, the /api/invoice/rossum/get-rossum-embedded-url POST endpoint insufficiently validates the rossum_annotation_url request parameter before using the supplied URL for a backend HTTP request. An authenticated attacker, including a low-privileged user, can direct that request to an external or internal destination. When a valid Rossum integration token is available, the application automatically attaches the Rossum bearer token, allowing credential disclosure and internal network reconnaissance; the exposed token can grant access to the organization's information stored in Rossum. The published reproduction modified the token helper to simulate a valid Rossum session, so exploitation on an unmodified deployment requires confirmation of the working integration. This issue is fixed in version 0.18.0.

### 60. CVE-2025-8387｜PX-lab / Zombify
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T10:19:00.047)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00869 / percentile=0.60439
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T10:19:00.047 / 2026-12-12T10:19:01.340
- **官方描述（原文）**：The Zombify plugin for WordPress is vulnerable to arbitrary file uploads due to missing file type validation in the zf_createFileFromChunks function in all versions up to, and including, 1.7.5. This makes it possible for unauthenticated attackers to upload arbitrary files on the affected site's server which may make remote code execution possible.

### 61. CVE-2026-150307｜nezhahq / nezha
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:17.940)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00622 / percentile=0.5153
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:17.940 / 2026-12-11T23:17:51.593
- **官方描述（原文）**：Nezha before 2.8.0 contains an observable response discrepancy vulnerability that allows authenticated RoleMember users to enumerate other tenants' server IDs, including servers marked hide_for_guest. Attackers can probe the terminal, file manager, server edit, batch-delete, NAT and server-group endpoints to distinguish unknown from foreign IDs and track agent online state.

### 62. CVE-2026-150303｜actix / actix-web
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:15.813)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：0.00642 / percentile=0.52489
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:15.813 / 2026-12-11T23:17:51.440
- **官方描述（原文）**：Actix-http before 3.21.1 contains an HTTP request smuggling vulnerability in the read_trailer function of chunked.rs that accepts bare LF-terminated trailer lines instead of requiring CRLF. Attackers can pipeline a request after a bare-LF trailer line behind a lenient proxy, desynchronizing framing to poison caches or bypass front-end access controls.

### 63. CVE-2026-150295｜WWBN / AVideo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T20:18:11.727)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00284 / percentile=0.22273
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T20:18:11.727 / 2026-12-11T23:17:51.123
- **官方描述（原文）**：WWBN AVideo before 29.10.0 contains a cross-site request forgery vulnerability in CSRF-exempted encoder endpoints because useVideoHashOrLogin() falls back to session cookie authentication. Attackers can lure logged-in uploaders to submit cross-origin POSTs to aVideoEncoderNotifyIsDone.json.php or aVideoEncoderReceiveImage.json.php, activating draft videos, deleting source files, or replacing thumbnails.

### 64. CVE-2026-150133｜cacalabs / libcaca
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T17:20:48.043)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00469 / percentile=0.42334
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T17:20:48.043 / 2026-12-11T18:24:12.983
- **官方描述（原文）**：libcaca through 0.99.beta20 contains an integer overflow vulnerability in import_caca() in caca/codec/import.c that allows attackers to trigger an out-of-bounds read via crafted .caca files. Attackers can supply frame dimensions whose 32-bit width * height * 8 product wraps to zero, crashing applications or disclosing memory through exported canvases.

### 65. CVE-2026-150131｜glpi-project / GLPI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T17:20:47.633)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00676 / percentile=0.53969
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T17:20:47.633 / 2026-12-11T17:20:47.810
- **官方描述（原文）**：GLPI 11.0.0 through 11.0.14 and 12.0.0 through 12.0.3 contains a missing authorization vulnerability in the form destination 'Supervisor of the user who filled the form' actor strategy. Authenticated Self-Service users can post an arbitrary delegation_users_id to SubmitAnswerController to make another user's supervisor the ticket requester or observer, triggering notifications, SLAs and approvals.

### 66. CVE-2026-137010｜hestiacp / hestiacp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T21:20:08.163)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：0.00912 / percentile=0.61721
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T21:20:08.163 / 2026-12-12T00:17:52.973
- **官方描述（原文）**：Hestia Control Panel is a lightweight and powerful control panel for the modern web. From 1.6.0 until 1.9.8, web/inc/main.php initializes a missing $_SESSION["look"] value to an empty string, making the !isset branch in web/edit/user/index.php unreachable while the alternate impersonation branch is also false in a normal administrator session. A non-ROOT_USER administrator can consequently open and submit the account named by $_SESSION["ROOT_USER"], change that account's password, and obtain ROOT_USER-only panel capabilities. This issue is fixed in version 1.9.8.

### 67. CVE-2026-150459｜TurboGears / tg2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-11T21:20:43.850)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：0.00466 / percentile=0.42119
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-11T21:20:43.850 / 2026-12-11T23:17:53.410
- **官方描述（原文）**：TurboGears tg2 through 2.5.1 contains an eval injection vulnerability in the TGFlash JavaScript flash renderer in tg/flash.py, which passes the unsigned webflash cookie to eval without validation. Attackers able to set cookies for the application origin, such as via cookie tossing from a sibling subdomain, can run script on pages rendering flash messages.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-140097｜Vite / Vite
- **Title**：Vite Improper Encoding or Escaping of Output Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)、DELTA_EXPLOIT_ESCALATION(+15)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-11 / due_date=2026-12-14
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Vite contains an improper encoding or escaping of output vulnerability that allows an unauthenticated remote attacker to inject code through crafted module identifiers. Successful exploitation can result in arbitrary code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-105519｜Microsoft / Windows
- **Title**：Microsoft Windows Improper Resolution of Path Equivalence Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、RECENTLY_PUBLISHED(+8)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：0.55467 / percentile=0.99101
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft Windows Internet Information Services (IIS) contains an improper resolution of path equivalence vulnerability that allows an unauthenticated attacker to execute code over a network. Successful exploitation requires an affected application to use ASP.NET Forms authentication and configuration-based access restrictions on a protected endpoint.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

目前沒有 P2 / P3 項目。

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-147170 | WATCH / 20 | MISP / MISP | v4.0 9.4 (CRITICAL) | 0.00661 / percentile=0.53306 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147264 | WATCH / 12 | MISP / MISP | v4.0 8.7 (HIGH) | 0.00465 / percentile=0.41979 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147022 | WATCH / 12 | MISP / MISP | v4.0 8.2 (HIGH) | 0.00364 / percentile=0.32223 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147021 | WATCH / 4 | MISP / MISP | v4.0 5.3 (MEDIUM) | 0.00472 / percentile=0.42528 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147020 | WATCH / 4 | MISP / MISP | v4.0 4.8 (MEDIUM) | 0.00412 / percentile=0.37489 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147019 | WATCH / 4 | MISP / MISP | v4.0 5.3 (MEDIUM) | 0.00364 / percentile=0.32225 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-86021 | WATCH / 30 | Receipt-Wrangler / receipt-wrangler | v3.1 8.3 (HIGH) | 0.01105 / percentile=0.67342 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-85735 | WATCH / 30 | tumf / mcp-shell-server | v4.0 7.7 (HIGH) | 0.01182 / percentile=0.69253 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-84982 | WATCH / 30 | hestiacp / hestiacp | v3.1 8.8 (HIGH) | 0.00938 / percentile=0.6254 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-84980 | WATCH / 30 | hestiacp / hestiacp | v3.1 8.8 (HIGH) | 0.01329 / percentile=0.72445 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-150359 | WATCH / 30 | freeDiameter / freeDiameter | v4.0 7.1 (HIGH) | 0.00942 / percentile=0.6265 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-150355 | WATCH / 30 | pyload / pyload | v4.0 7.1 (HIGH) | 0.00666 / percentile=0.53528 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-150286 | WATCH / 30 | Imou / LC-TA4D | v4.0 7.7 (HIGH) | 0.00836 / percentile=0.59423 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-150205 | WATCH / 30 | tinyhttp / res | v4.0 8.7 (HIGH) | 0.01506 / percentile=0.75656 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-150203 | WATCH / 30 | avo-hq / avo | v4.0 7.1 (HIGH) | 0.01053 / percentile=0.6591 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-150137 | WATCH / 30 | CESNET / libnetconf2 | v4.0 7.1 (HIGH) | 0.01103 / percentile=0.67273 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-150008 | WATCH / 30 | open5gs / open5gs | v4.0 8.3 (HIGH) | 0.00771 / percentile=0.57395 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-102347 | WATCH / 30 | pdovhomilja / nextcrm-app | v3.1 7.6 (HIGH) | 0.00403 / percentile=0.36604 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-102343 | WATCH / 30 | kunchenguid / chrome-devtools-axi | v3.1 8.3 (HIGH) | 0.00489 / percentile=0.43739 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-102338 | WATCH / 30 | openwrt / uhttpd | v3.1 7.5 (HIGH) | 0.00684 / percentile=0.54279 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-97386 | WATCH / 28 | Micro-Novelty / IntegratedPipeline-Framework-for-Continual-learning-Machine-Learning-Models | v4.0 9.2 (CRITICAL) | 0.00989 / percentile=0.64103 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-91031 | WATCH / 28 | Sunhillo / Sureline | v4.0 9.3 (CRITICAL) | 0.03734 / percentile=0.90408 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-86037 | WATCH / 28 | Receipt-Wrangler / receipt-wrangler | v3.1 9.8 (CRITICAL) | 0.01027 / percentile=0.65209 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-84984 | WATCH / 28 | hestiacp / hestiacp | v3.1 9.9 (CRITICAL) | 0.01028 / percentile=0.65221 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-84981 | WATCH / 28 | hestiacp / hestiacp | v3.1 9.9 (CRITICAL) | 0.00836 / percentile=0.59421 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-84979 | WATCH / 28 | hestiacp / hestiacp | v3.1 9.9 (CRITICAL) | 0.00836 / percentile=0.59421 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-84976 | WATCH / 28 | hestiacp / hestiacp | v3.1 9.8 (CRITICAL) | 0.00969 / percentile=0.6351 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-77279 | WATCH / 28 | OpenIdentityPlatform / OpenDJ | v3.1 9.4 (CRITICAL) | 0.01177 / percentile=0.69092 | listed=false | status=none / source=nvd_ssvc | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：28。
- EPSS 未確認：1；Exploitation status 未確認：7。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-12T15:13:16.231842+00:00`；Delta generated at：`2026-12-12T15:13:16.231842+00:00`。

---

## 可驗證資料來源

- **CVE-2026-140097** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140097) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (github.com)](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-105519** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-105519) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-105519) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519) · [Vendor / Advisory (microsoft.com)](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-147170** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147170) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147170)
- **CVE-2026-147264** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147264) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147264)
- **CVE-2026-147022** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147022) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147022)
- **CVE-2026-147021** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147021) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147021)
- **CVE-2026-147020** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147020) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147020)
- **CVE-2026-147019** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147019) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147019)
- **CVE-2026-86021** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86021) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86021)
- **CVE-2026-85735** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-85735) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-85735)
- **CVE-2026-84982** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84982) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-84982)
- **CVE-2026-84980** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84980) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-84980)
- **CVE-2026-150359** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150359) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150359)
- **CVE-2026-150355** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150355) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150355)
- **CVE-2026-150286** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150286) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150286)
- **CVE-2026-150205** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150205) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150205)
- **CVE-2026-150203** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150203) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150203)
- **CVE-2026-150137** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150137) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150137)
- **CVE-2026-150008** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150008) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150008)
- **CVE-2026-102347** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102347) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-102347)
- **CVE-2026-102343** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102343) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-102343)
- **CVE-2026-102338** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102338) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-102338)
- **CVE-2026-97386** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97386) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-97386)
- **CVE-2026-91031** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-91031) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-91031)
- **CVE-2026-86037** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86037) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86037)
- **CVE-2026-84984** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84984) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-84984)
- **CVE-2026-84981** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84981) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-84981)
- **CVE-2026-84979** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84979) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-84979)
- **CVE-2026-84976** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84976) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-84976)
- **CVE-2026-77279** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77279) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-77279)
- **CVE-2026-62261** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-62261) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-62261)
- **CVE-2026-150514** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150514) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150514)
- **CVE-2026-150504** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150504) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150504)
- **CVE-2026-150443** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150443) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150443)
- **CVE-2026-150350** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150350)
- **CVE-2026-150346** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150346)
- **CVE-2026-150342** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150342) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150342)
- **CVE-2026-150341** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150341) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150341)
- **CVE-2026-150340** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150340) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150340)
- **CVE-2026-150339** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150339) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150339)
- **CVE-2026-150338** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150338) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150338)
- **CVE-2026-150337** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150337) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150337)
- **CVE-2026-150336** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150336) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150336)
- **CVE-2026-150334** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150334) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150334)
- **CVE-2026-150333** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150333) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150333)
- **CVE-2026-150331** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150331) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150331)
- **CVE-2026-150320** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150320) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150320)
- **CVE-2026-150319** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150319) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150319)
- **CVE-2026-150315** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150315) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150315)
- **CVE-2026-150314** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150314) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150314)
- **CVE-2026-137009** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137009) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137009)
- **CVE-2026-136498** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136498) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-136498)
- **CVE-2026-136494** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136494) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-136494)
- **CVE-2026-125938** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125938) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-125938)
- **CVE-2026-125937** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125937) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-125937)
- **CVE-2026-125936** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125936) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-125936)
- **CVE-2026-121844** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-121844) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-121844)
- **CVE-2026-121840** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-121840) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-121840)
- **CVE-2026-102348** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102348) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-102348)
- **CVE-2025-8387** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-8387) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-8387)
- **CVE-2026-150307** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150307) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150307)
- **CVE-2026-150303** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150303) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150303)
- **CVE-2026-150295** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150295) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150295)
- **CVE-2026-150133** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150133) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150133)
- **CVE-2026-150131** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150131) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150131)
- **CVE-2026-137010** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137010) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137010)
- **CVE-2026-150459** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150459) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150459)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
