# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**115** 筆符合目前門檻的重要變化；事件統計：EPSS_INCREASED=1、EXPLOITATION_CHANGED=2、NEW_CVE=111、NEW_KEV=2、RANSOMWARE_USE_CHANGED=1。
- Intelligence 候選：**30** 筆；P1 **3**、P2 **0**、P3 **8**、WATCH **19**。
- Baseline：state / generated_at=2026-12-14T15:02:51.334586+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-142119、CVE-2026-123903、CVE-2026-136858。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **115** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-142119｜ONLYOFFICE / Workspace
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.05861 / percentile=0.93503
- **CISA KEV**：listed=true / date_added=2026-12-15 / due_date=2026-12-18
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-07T09:18:45.063 / 2026-12-15T19:18:18.120
- **官方描述（原文）**：ONLYOFFICE Workspace contains an insufficient verification of data authenticity vulnerability in Linux deployments running on Mono. The affected authentication page does not validate the integrity of ViewState data, allowing an unauthenticated remote attacker to execute arbitrary commands with the privileges of the ONLYOFFICE service account.

### 2. CVE-2026-123903｜Broadcom / VMware vCenter Server
- **Delta event**：NEW_KEV (from=false; to=true)；EXPLOITATION_CHANGED (from=none; to=known_exploited)；RANSOMWARE_USE_CHANGED (from=未確認; to=Unknown)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)、DELTA_EXPLOIT_ESCALATION(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.20709 / percentile=0.97637
- **CISA KEV**：listed=true / date_added=2026-12-15 / due_date=2026-12-18
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-26T11:17:00.283 / 2026-12-15T19:18:13.117
- **官方描述（原文）**：Broadcom VMware vCenter Server contains an improper authentication vulnerability in VMware Directory Service (vmdir). An unauthenticated remote attacker with network access to the affected service can bypass authentication and perform unauthorized privileged directory operations, potentially allowing administrator account creation and access to sensitive vCenter SSO information.

### 3. CVE-2026-151073｜D-Link / DIR-820LW
- **Delta event**：EXPLOITATION_CHANGED (from=unconfirmed; to=none)
- **Risk**：P3 / score 43；reasons：CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、DELTA_EXPLOIT_ESCALATION(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.05193 / percentile=0.92811
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-13T16:17:49.277 / 2026-12-15T18:18:11.600
- **官方描述（原文）**：D-Link DIR-820LW rev A1 firmware through 1.01ALB12 contains an os command injection vulnerability in the ncc2 mydlink dispatcher via the api_page parameter. Unauthenticated attackers can send a crafted request with api_name=login and an api_page value containing shell metacharacters to execute arbitrary commands as root.

### 4. CVE-2026-136858｜JetBrains / TeamCity
- **Delta event**：EPSS_INCREASED (from=0.10789; to=0.685)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.685 / percentile=0.99357
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-02T22:18:30.427 / 2026-12-11T19:22:57.197
- **官方描述（原文）**：JetBrains TeamCity On-Premises contains an authorization bypass through user-controlled key vulnerability in build-agent registration that allows an unauthenticated remote attacker to impersonate and take over an authorized build agent. Successful exploitation may allow an attacker to intercept builds, access build secrets, and tamper with build results and artifacts.

### 5. CVE-2026-152163｜D-Link / DIR-629
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T16:18:57.443)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T16:18:57.443 / 2026-12-15T16:18:57.663
- **官方描述（原文）**：A vulnerability was identified in D-Link DIR-629 1.03.B01. This issue affects the function ssdpcgi_main of the file /htdocs/cgibin of the component UPnP SSDP Service. The manipulation of the argument ST leads to os command injection. Remote exploitation of the attack is possible. The exploit is publicly available and might be used.

### 6. CVE-2026-152158｜Netis / NC63
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T14:18:14.620)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T14:18:14.620 / 2026-12-15T15:18:16.970
- **官方描述（原文）**：A vulnerability was detected in Netis NC63 3.0.0.3327. Affected is the function FUN_0040e460 of the file /bin/netis.cgi. The manipulation results in missing authentication. It is possible to launch the attack remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 7. CVE-2026-151937｜DrayTek / Vigor2962
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T12:20:22.077)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T12:20:22.077 / 2026-12-15T15:18:15.663
- **官方描述（原文）**：A security flaw has been discovered in DrayTek Vigor2962, Vigor2962P, Vigor3910, Vigor3912 and Vigor3912S up to 4.4.6.3. Affected by this vulnerability is an unknown functionality of the component DrayOS DNS Response Handler. The manipulation results in stack-based buffer overflow. The attack may be launched remotely. The exploit has been released to the public and may be used for attacks. Upgrading to version 4.4.6.4 addresses this issue. Upgrading the affected component is recommended.

### 8. CVE-2026-151925｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:27.600)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00543 / percentile=0.47193
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:27.600 / 2026-12-15T16:18:55.647
- **官方描述（原文）**：BaaRai ARTEX before 0.7.1 contains an authorization bypass vulnerability that allows the planner agent to widen its own task scope by inserting company rows through add_task_scope. Attackers can use prompt injection to induce the planner into adding another company, exposing that company's assets in list_assets and, when lesson injection is enabled, its lessons across engagements.

### 9. CVE-2026-151921｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:26.900)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00587 / percentile=0.49661
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:26.900 / 2026-12-15T16:18:55.487
- **官方描述（原文）**：BaaRai ARTEX before 0.7.1 contains a validation bypass vulnerability in matchOne that causes asset interception block rules to fail open when written with non-canonical IP or domain spellings. Rules such as IPv4-mapped IPv6, upper-case or expanded IPv6, trailing-dot or Unicode IDN domains never match, letting the agent reach excluded hosts via the tool-call gate, pinned dialer, and DialSOCKS5.

### 10. CVE-2026-151568｜D-Link / DIR-505L
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:20:02.650)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01266 / percentile=0.71129
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:20:02.650 / 2026-12-15T16:18:52.077
- **官方描述（原文）**：A flaw has been found in D-Link DIR-505L 1.03.B07. Affected by this vulnerability is an unknown functionality of the component HNAP Interface. Executing a manipulation can lead to incorrect authorization. The attack may be performed from remote. The exploit has been published and may be used.

### 11. CVE-2026-151302｜Tenda / W18E
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:19.650)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.03161 / percentile=0.88588
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:19.650 / 2026-12-14T22:19:19.880
- **官方描述（原文）**：A vulnerability was identified in Tenda W18E 16.01.0.23(5258). This issue affects some unknown processing of the component httpd. The manipulation of the argument logoUrl leads to os command injection. The attack may be initiated remotely. The exploit is publicly available and might be used.

### 12. CVE-2026-152638｜EDM115 / unzip-bot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T16:19:01.807)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T16:19:01.807 / 2026-12-15T16:19:01.807
- **官方描述（原文）**：EDM115 unzip-bot before 7.4.1 contains a path traversal vulnerability in the thumbrename rename callback that lets Telegram users move files outside their download directory. Attackers can reply with crafted filenames passed unsanitized to shutil.move() and send_file() to overwrite bot configuration or code and delete arbitrary files and directories.

### 13. CVE-2026-151932｜LEOXINGU / lftools
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T23:18:06.277)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00241 / percentile=0.16023
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T23:18:06.277 / 2026-12-15T15:18:15.493
- **官方描述（原文）**：LF Tools (QGIS plugin) before 2.18.7 contains an eval injection vulnerability in the Import photos with geotag algorithm in Reamb_ImportPhotos.py, which passes GPS metadata values to eval(). Attackers can supply crafted TIFF or DNG files with Python code in GPSLatitude, GPSLongitude or GPSAltitude ASCII tags to execute code as the QGIS user during import.

### 14. CVE-2026-151931｜RhetTbull / osxphotos
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T23:18:06.080)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00254 / percentile=0.17817
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T23:18:06.080 / 2026-12-15T16:18:55.953
- **官方描述（原文）**：osxphotos through 0.78.3 contains an argument injection vulnerability in ExifTool.run_commands() that allows attackers to inject exiftool options by appending unescaped file paths to a stay_open argument stream. Attackers can place files with names containing embedded newlines and options like -if with Perl expressions into a photo library to execute commands as the user.

### 15. CVE-2026-151907｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:24.433)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00432 / percentile=0.39206
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:24.433 / 2026-12-15T16:18:54.707
- **官方描述（原文）**：BaaRai ARTEX before 0.7.2 renders untrusted Markdown in finding reports, task reports, and agent transcripts without URL restrictions, and its Content-Security-Policy lacks an img-src directive. An attacker-controlled target website can inject external Markdown image syntax via prompt injection or captured evidence, so an operator viewing the report in the web dashboard leaks credentials or session context to an attacker domain.

### 16. CVE-2026-151900｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:23.750)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：0.00388 / percentile=0.34973
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:23.750 / 2026-12-15T16:18:54.550
- **官方描述（原文）**：BaaRai ARTEX from 0.6.0 before 0.7.2 contains a sandbox bypass vulnerability in the panel target gate, which resolves every agent-written host name before any scope, pin, or approval check. Attackers using prompt injection can make the agent write host names encoding secrets, leaking workspace credentials and tokens via DNS queries to an attacker-controlled authoritative server.

### 17. CVE-2026-151897｜AllenInstitute / bmtk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T23:18:05.130)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00228 / percentile=0.14306
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T23:18:05.130 / 2026-12-15T16:18:54.393
- **官方描述（原文）**：AllenInstitute bmtk through 1.2.0 contains an eval injection vulnerability in filter_table() in ecephys_module.py that allows attackers to execute Python code via crafted filter dictionaries. Attackers can supply a simulation config or model with an ecephys_probe input whose column, operation, or value keys inject code executed by BioNet or PointNet users.

### 18. CVE-2026-151894｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:22.903)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00439 / percentile=0.39865
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:22.903 / 2026-12-15T16:18:54.080
- **官方描述（原文）**：BaaRai ARTEX before 0.7.2 contains an information disclosure vulnerability in chatbridge.SafeText that fails to drop nested markdown code fences from outbound chat bridge messages. Agent text using four-or-more backtick fences or mixed tilde/backtick fences leaks evidence such as HTTP requests, tool output and payloads to the Telegram chat provider.

### 19. CVE-2026-151885｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:21.270)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.8 (HIGH)
- **EPSS**：0.00331 / percentile=0.28126
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:21.270 / 2026-12-15T16:18:53.603
- **官方描述（原文）**：BaaRai ARTEX before 0.7.2 creates the traffic/_index directory with mode 0755 and the index.sqlite database and its -wal/-shm files with default 0644 permissions, leaving captured plaintext traffic readable outside the server UID. Unprivileged executor-UID processes, such as prompt-injected agents, or other local users can read the index to extract Authorization headers, cookies, API keys, and request and response bodies from other tasks and operator sessions.

### 20. CVE-2026-151619｜D-Link / DIR-651
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:20:05.550)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00822 / percentile=0.58979
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:20:05.550 / 2026-12-15T15:18:14.423
- **官方描述（原文）**：A vulnerability was identified in D-Link DIR-651 1.10NA B02. This affects the function callback_ccp_cfg_op of the file /cfg_op.ccp?ccp_act=save of the component ncc. The manipulation of the argument ccp_act leads to incorrect authorization. The attack can be initiated remotely. The exploit is publicly available and might be used.

### 21. CVE-2026-151540｜D-Link / R15
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T06:20:34.960)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：0.01429 / percentile=0.74298
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T06:20:34.960 / 2026-12-15T16:18:51.627
- **官方描述（原文）**：A vulnerability was identified in D-Link R15 1.22.01. This affects an unknown function of the file /bin/httpd of the component Hnap API Login. Such manipulation leads to null pointer dereference. The attack may be launched remotely. The exploit is publicly available and might be used.

### 22. CVE-2026-151530｜AzuraCast / AzuraCast
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T15:18:13.237)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00847 / percentile=0.59764
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T15:18:13.237 / 2026-12-14T18:20:13.020
- **官方描述（原文）**：AzuraCast through 0.24.1 allows OS command execution because each line of a remote playlist is passed unvalidated to Liquidsoap as an AutoDJ request URI, including entries using Liquidsoap's process: protocol. A user with only the manage station media permission on one station can add a remote playlist pointing to an attacker-hosted file containing process: entries to run shell commands as the azuracast user, gaining control of all stations and their data.

### 23. CVE-2026-151526｜AzuraCast / AzuraCast
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T15:18:11.883)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00402 / percentile=0.36459
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T15:18:11.883 / 2026-12-14T18:20:12.863
- **官方描述（原文）**：AzuraCast through 0.24.1 contains a privilege escalation vulnerability that allows users with the Administer API Keys permission to create API keys for any user, including the Super Administrator. Attackers can send a POST request to /api/admin/api-keys targeting the Super Administrator to obtain a working key, assign themselves the Super Administrator role, and keep a hidden persistent key.

### 24. CVE-2026-151517｜axios / axios
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T15:18:10.277)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00488 / percentile=0.43626
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T15:18:10.277 / 2026-12-14T18:20:12.530
- **官方描述（原文）**：Axios from 1.0.0 before 1.21.0 contains an event-loop starvation vulnerability in the Node.js HTTP adapter that allows malicious servers to cause denial of service when maxRate is below 2 bytes per second. Attackers can return a response chunk of at least 101 bytes that AxiosTransformStream repeatedly reschedules via process.nextTick, halting timers, signals, and unrelated requests.

### 25. CVE-2026-151513｜axios / axios
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T15:18:09.427)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：0.00391 / percentile=0.35254
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T15:18:09.427 / 2026-12-14T18:20:12.370
- **官方描述（原文）**：Axios 0.25.0 before 0.35.0 and 1.0.0 before 1.21.0 forwards caller-supplied Authorization and Cookie headers when its Node.js HTTP adapter follows a redirect to a strict subdomain, because the follow-redirects dependency treats subdomains as credential-safe. Attackers who control or observe a subdomain and induce a trusted host to redirect there can capture bearer tokens, API credentials, or cookie values.

### 26. CVE-2026-151496｜WWBN / AVideo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T15:18:06.107)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.0018 / percentile=0.07694
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T15:18:06.107 / 2026-12-14T18:20:11.710
- **官方描述（原文）**：WWBN AVideo before 29.10.0 contains a cross-site request forgery vulnerability in plugin/API/kill.ffmpeg.json.php and check.ffmpeg.json.php because autoCSRFGuard() exempts all /plugin/api/ paths. Attackers can lure a logged-in admin to a malicious page that submits pid values to kill in-progress ffmpeg encodes on the remote encoder server.

### 27. CVE-2026-151342｜D-Link / DIR-600L
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T23:18:03.040)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.0427 / percentile=0.91505
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T23:18:03.040 / 2026-12-15T16:18:50.300
- **官方描述（原文）**：A vulnerability was detected in D-Link DIR-600L 2.17b02. This affects an unknown function of the file /etc/services/INET/inet_ipv4.php of the component WAN DHCP Client. Performing a manipulation results in os command injection. The attacker must have access to the local network to execute the attack. The exploit is now public and may be used.

### 28. CVE-2026-150220｜Pathway / Pathway
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T18:20:02.350)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：0.00667 / percentile=0.53498
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T18:20:02.350 / 2026-12-15T00:18:12.587
- **官方描述（原文）**：Pathway versions 0.17.0 through 0.34.0 contain an insecure deserialization vulnerability in its input connectors that unpickles pw.PyObjectWrapper column values without integrity verification. Attackers who can write data to a source that a pipeline reads into a PyObjectWrapper column, such as a Kafka topic, object store bucket, file, or database table, can supply a crafted base64-encoded bincode payload that is passed to pickle.loads, executing arbitrary Python code in the Pathway engine process.

### 29. CVE-2026-83529｜rustaurius / Front End Users
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T06:20:38.480)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.0071 / percentile=0.5519
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T06:20:38.480 / 2026-12-15T12:20:27.843
- **官方描述（原文）**：The Front End Users plugin for WordPress is vulnerable to privilege escalation via account takeover in all versions up to, and including, 3.2.35 This is due to the plugin not properly validating a user's identity prior to updating their details like change arbitrary users' email addresses and passwords, including administrators, and leverage that to gain access to their account. This makes it possible for unauthenticated attackers to change arbitrary user's email addresses, including administrators, and leverage that to reset the user's password and gain access to their account. This is further exploitable when the plugin's "Include WP Users" option is enabled, allowing the attacker to authenticate as the targeted WordPress user account via the overwritten password.

### 30. CVE-2026-77126｜RTI / Connext Professional
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T16:19:12.640)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T16:19:12.640 / 2026-12-15T18:18:20.210
- **官方描述（原文）**：Use of Externally-Controlled Format String vulnerability in RTI Connext Professional (Web Integration Service) allows Format String Injection. This issue affects Connext Professional: from 7.4.0 before 7.7.0.2, from 7.3.0 before 7.3.1.8, from 6.1.2.16 before 6.1.*.

### 31. CVE-2026-75789｜Pandora FMS / Pandora ITSM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:20:08.120)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00958 / percentile=0.63102
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:20:08.120 / 2026-12-15T15:18:20.970
- **官方描述（原文）**：Missing destination and file type validation in the file uploader, combined with an AJAX authentication bypass, allows unauthenticated arbitrary file writes and remote code execution on deployments that execute uploaded files. Affects Pandora ITSM 5.0.109-260603.

### 32. CVE-2026-75788｜Pandora FMS / Pandora ITSM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:20:07.993)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00543 / percentile=0.47198
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:20:07.993 / 2026-12-15T16:19:12.267
- **官方描述（原文）**：A hardcoded shared secret and missing authentication checks in the chat API allow unauthenticated access to chat data and operations. Affects Pandora ITSM 5.0.109-260603.

### 33. CVE-2026-5421｜Nokia / Nokia Policy Controller
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T15:18:19.630)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T15:18:19.630 / 2026-12-15T15:18:19.630
- **官方描述（原文）**：A SSRF vulnerability was identified in Nokia NPC SBI Service. The exploitation of the vulnerability could lead to remote code execution by an attacker with previous access to the SBI.

### 34. CVE-2026-152762｜xwiki / xwiki-platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T17:17:58.430)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T17:17:58.430 / 2026-12-15T19:19:36.773
- **官方描述（原文）**：XWiki Platform is a generic wiki platform. A vulnerability present in the root parameter of the Children macro allows a guest user to perform remote code execution. The vulnerability impacts XWiki since 17.3.0, and since 16.10.6 on the 16.10 branch. The vulnerability has been patched in XWiki 18.4.1, 17.10.9 and 16.10.18. A vulnerable instance can be patched without upgrading by applying the changes performed in commit bde0c96af4613b29d8607c7f4b14835c60605f1b https://github.com/xwiki/xwiki-platform/commit/bde0c96af4613b29d8607c7f4b14835c60605f1b to the XWiki.ChildrenMacro page.

### 35. CVE-2026-152749｜Red Hat / Security Profiles Operator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T16:19:07.413)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T16:19:07.413 / 2026-12-15T17:17:58.273
- **官方描述（原文）**：Source review identified potential cross-tenant security-policy manipulation in Security Profiles Operator. Tenant-authored RawSelinuxProfile policy can reach privileged node policy installation without the restrictions applied to structured profiles. An AppArmorProfile naming path can also allow profiles from different namespaces to affect the same node policy. A user able to create the relevant resources may weaken confinement or disrupt workloads beyond their namespace.

### 36. CVE-2026-152697｜Red Hat / Compliance Operator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T19:19:36.360)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T19:19:36.360 / 2026-12-15T19:19:36.513
- **官方描述（原文）**：A privilege escalation flaw was found in the Compliance Operator. A user with permission to create or modify certain Compliance Operator custom resources in a namespace watched by the operator can cause it to perform cluster-level actions using its privileged service account. For example, a crafted ComplianceRemediation can cause the operator to apply a cluster-scoped resource that the user could not modify directly. Depending on the operator’s permissions and configuration, this may result in node or cluster compromise, or cluster-wide disruption. The required resource permissions may be obtained through OLMv0 role aggregation or explicit role bindings.

### 37. CVE-2026-152679｜xwiki / xwiki-platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T15:18:18.400)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T15:18:18.400 / 2026-12-15T15:18:18.400
- **官方描述（原文）**：XWiki Platform is a generic wiki platform. Three pages of WikiManager (JoinWiki, LeaveWiki and WikiActivityServiceCode) expose vulnerabilities allowing a guest user to perform remote code execution. The vulnerabilities exist since XWiki 5.3-milestone-2. The vulnerabilities have been patched in XWiki 16.10.18, 17.10.9 and 18.4.0. It's possible for an impacted instance to edit the impacted pages by performing the same changes as the ones provided in commits 81dc4e8 https://github.com/xwiki/xwiki-platform/commit/81dc4e862381e088a4d7744442d7a17c1de7e90e , 56f63dc https://github.com/xwiki/xwiki-platform/commit/56f63dc26c4af81d7b8dbd6b357982ed51d6b01f and 2d1ae1d https://github.com/xwiki/xwiki-platform/commit/2d1ae1da54a89f48026348d8dcac52f088a3a258 .

### 38. CVE-2026-152634｜schmitech / orbit
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T16:19:01.020)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T16:19:01.020 / 2026-12-15T18:18:16.910
- **官方描述（原文）**：Schmitech ORBIT before 2.23.1 contains an authentication bypass vulnerability that allows remote unauthenticated attackers to reach the /mcp endpoint by spoofing the Host header. Attackers can send Host: localhost to bypass MCPHostValidationMiddleware and invoke /admin, /auth, /api/files and /v1/chat routes without credentials.

### 39. CVE-2026-152164｜D-Link / AQUILA PRO AI M60
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T16:18:57.700)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T16:18:57.700 / 2026-12-15T16:18:57.930
- **官方描述（原文）**：A security flaw has been discovered in D-Link AQUILA PRO AI M60 1.20.B02/1.87.01. Impacted is an unknown function of the file /usr/bin/httpd of the component flupl Module Upload Handler. The manipulation of the argument filename results in os command injection. The attack can be executed remotely. The exploit has been released to the public and may be used for attacks.

### 40. CVE-2026-152162｜Trendnet / TEW-635BRM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T16:18:57.183)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T16:18:57.183 / 2026-12-15T18:18:15.393
- **官方描述（原文）**：A vulnerability was determined in Trendnet TEW-635BRM 1.00.1C. This vulnerability affects the function Edit of the file setup.cgi. Executing a manipulation of the argument pcdb_list/next_file can lead to os command injection. The attack may be launched remotely. The vendor explains: "As the product has been EOL since 2012, there is no way for us to check if such vulnerability exists or any method for us patch the potential vulnerability." This vulnerability only affects products that are no longer supported by the maintainer.

### 41. CVE-2026-152161｜Netis / NC63
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T15:18:17.837)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T15:18:17.837 / 2026-12-15T15:18:18.070
- **官方描述（原文）**：A vulnerability was found in Netis NC63 3.0.0.3327. This affects the function tools_set of the file /bin/netis.cgi of the component Ping Traceroute Diagnostic Tool. Performing a manipulation of the argument IpAddr results in os command injection. The attack may be initiated remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 42. CVE-2026-152160｜Netis / NC63
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T15:18:17.557)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T15:18:17.557 / 2026-12-15T15:18:17.800
- **官方描述（原文）**：A vulnerability has been found in Netis NC63 3.0.0.3327. Affected by this issue is some unknown functionality of the component Wake-on-LAN/WPS-PIN. Such manipulation of the argument wakeup_mac/pin_host leads to os command injection. The attack can be launched remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 43. CVE-2026-152159｜Netis / NC63
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T15:18:17.263)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T15:18:17.263 / 2026-12-15T15:18:17.520
- **官方描述（原文）**：A flaw has been found in Netis NC63 up to 3.0.0.3327. Affected by this vulnerability is the function FUN_0040f7f4 of the file skk_set.cgi. This manipulation of the argument lanIpAddr causes stack-based buffer overflow. The attack can be initiated remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 44. CVE-2026-151973｜net-snmp / net-snmp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T23:18:08.467)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01187 / percentile=0.69349
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T23:18:08.467 / 2026-12-14T23:18:08.467
- **官方描述（原文）**：Net-SNMP snmpd 5.10.pre2 before 5.10.rc2 contains a missing authorization vulnerability where Linux builds lacking netlink/route/addr.h silently drop the mibII VACM access control modules. Unauthenticated remote attackers can send SNMPv1 or SNMPv2c GET and SET requests with any community string to modify NET-SNMP-EXTEND-MIB nsExtendConfigTable and execute commands as the snmpd user.

### 45. CVE-2026-151915｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:25.870)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00641 / percentile=0.52325
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:25.870 / 2026-12-15T18:18:14.067
- **官方描述（原文）**：BaaRai ARTEX before 0.7.1 contains a TOCTOU symlink-following vulnerability in wsWrite, wsMkdir, and wsUpload in server/workspace.go that allows agents to write files outside the workspace. Attackers can plant a symlink in the task directory after the containment check to overwrite keys, other tasks, or host files as the ARTEX server user.

### 46. CVE-2026-151911｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:25.173)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00442 / percentile=0.40134
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:25.173 / 2026-12-15T18:18:13.910
- **官方描述（原文）**：BaaRai ARTEX before 0.7.1 contains an indirect prompt injection vulnerability that allows malicious scanned websites to execute shell commands by embedding instructions fetched via WebFetch. Attackers can run commands as uid 10001 in the panel container to read other engagements' credentials from world-readable transcripts and plant persistent hooks in the shared exec-home directory.

### 47. CVE-2026-151906｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:24.253)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00553 / percentile=0.4779
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:24.253 / 2026-12-15T18:18:13.753
- **官方描述（原文）**：BaaRai ARTEX before 0.7.2 fails to bind stored HTTP custom-tool secret headers and request bodies to a fixed canonical origin, allowing attackers to exfiltrate them via URL authority substitution or redirects. Attackers or prompt-injected agents can set a parameterized host to an attacker domain or trigger cross-origin 307/308 redirects to leak stored X-API-Key headers and sensitive request bodies.

### 48. CVE-2026-151883｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:20.937)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00409 / percentile=0.37152
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:20.937 / 2026-12-14T22:19:20.937
- **官方描述（原文）**：BaaRai ARTEX before 0.7.2 contains a time-of-check time-of-use race condition in the workspace file API that allows untrusted agents to reach denied platform-internal directories by swapping a file for a symlink after the Lstat check. Attackers can toggle a workspace file between a regular file and an in-root symlink, or use hard links, to make the panel read or overwrite the MITM CA private key, captured traffic, and audit logs.

### 49. CVE-2026-151682｜Red Hat / Ansible Automation Orchestrator 2026
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T18:20:14.503)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00414 / percentile=0.37635
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T18:20:14.503 / 2026-12-15T18:18:12.367
- **官方描述（原文）**：Source review identified potential custom-host authorization bypass in Automation Orchestrator Operator. A tenant-controlled ingress hostname is copied into a Route created with the operator's broader custom-host authority. A separate status field publishes digests derived from Secret data, which may provide limited information about low-entropy values.

### 50. CVE-2026-151681｜Red Hat / Red Hat Ansible Automation Platform 2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T18:20:14.320)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00523 / percentile=0.45987
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T18:20:14.320 / 2026-12-15T19:19:35.130
- **官方描述（原文）**：Source review identified potential unauthorized operator installation in Automation Portal Operator. A tenant-created portal resource can cause a Subscription in openshift-operators or a cluster-scoped ClusterExtension to install the RHDH operator. This uses broader installation authority than the tenant possesses. A plugin preflight check can also contact a tenant-selected registry from the controller.

### 51. CVE-2026-151668｜xwiki / XWiki Pro Macros
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T06:20:36.293)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00836 / percentile=0.5941
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T06:20:36.293 / 2026-12-15T15:18:14.653
- **官方描述（原文）**：XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be installed manually; only instances where it is installed are affected. Any user, including guests, can execute arbitrary code on the server through the color parameter of the Button macro, which is not escaped. A user with a standard account can also use it to inject JavaScript that runs in the browser of any user who views the page. The vulnerability has been patched in XWiki Pro Macros 1.31.3.

### 52. CVE-2026-151641｜ToolJet / ToolJet
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T15:18:14.873)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00539 / percentile=0.46962
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T15:18:14.873 / 2026-12-14T18:20:13.517
- **官方描述（原文）**：ToolJet before 4.0.11-lts contains an sql injection vulnerability that allows builder accounts to execute SQL as the ToolJet Database admin by injecting unescaped join and column default values. Attackers can inject SQL through buildJoinQuery() join_tables fields, column defaults, or privilege-check schema names to access other workspaces' tables or execute host commands when superuser.

### 53. CVE-2026-151623｜Linksys / E2500
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T12:20:19.733)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T12:20:19.733 / 2026-12-15T12:20:19.957
- **官方描述（原文）**：A vulnerability was detected in Linksys E2500 2.0.00.001. The affected element is an unknown function of the component httpd. Performing a manipulation of the argument http_passwd results in missing authentication. Remote exploitation of the attack is possible. The exploit is now public and may be used.

### 54. CVE-2026-151622｜Linksys / WRT54GL
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T12:20:19.463)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T12:20:19.463 / 2026-12-15T12:20:19.700
- **官方描述（原文）**：A security vulnerability has been detected in Linksys WRT54GL 4.30.18. Impacted is an unknown function of the component httpd. Such manipulation leads to missing authentication. The attack may be launched remotely. The exploit has been disclosed publicly and may be used.

### 55. CVE-2026-151621｜Belkin / F7D4301
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:20:06.320)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01318 / percentile=0.72177
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:20:06.320 / 2026-12-15T10:20:06.613
- **官方描述（原文）**：A weakness has been identified in Belkin F7D4301 1.00.30. This issue affects some unknown processing of the component HTTP Web Management Server. This manipulation causes missing authentication. The attack may be initiated remotely. The exploit has been made available to the public and could be used for attacks.

### 56. CVE-2026-151571｜D-Link / DIR-651
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:20:03.577)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01266 / percentile=0.71129
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:20:03.577 / 2026-12-15T10:20:03.857
- **官方描述（原文）**：A vulnerability was determined in D-Link DIR-651 1.10NA B02. This vulnerability affects unknown code of the file /mp_mode.ccp. This manipulation of the argument resetLed causes missing authorization. The attack can be initiated remotely. The exploit has been publicly disclosed and may be utilized.

### 57. CVE-2026-151308｜D-Link / DCS-6501LH
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:20.410)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.01466 / percentile=0.74943
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:20.410 / 2026-12-14T22:19:20.627
- **官方描述（原文）**：A security vulnerability has been detected in D-Link DCS-6501LH 3.03.02. The impacted element is the function aoni_product_cmd_handle of the file aoni_ipc of the component Production Test Service. Such manipulation leads to missing authentication. The attack can be executed remotely. A high complexity level is associated with this attack. The exploitability is regarded as difficult. The exploit has been disclosed publicly and may be used.

### 58. CVE-2026-150291｜AWS / DefectDetectionApplication
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:17.267)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00606 / percentile=0.50597
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:17.267 / 2026-12-15T16:18:32.363
- **官方描述（原文）**：Reliance on a user-modifiable identity attribute in a security decision in the Edge CV Portal in AWS Defect Detection Application, on deployments where portal role registry enforcement is not enabled, might allow an authenticated remote user to obtain the portal administrator role across all use cases. To remediate this issue, users should update their deployment to commit d02a182b or later on the main branch, populate the portal role registry, enable portal role registry enforcement and redeploy the portal. Registry enforcement is off by default, and the AWS-operated portal has enforced it since 2026-09-22.

### 59. CVE-2026-150126｜AWS / DefectDetectionApplication
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:16.767)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.0047 / percentile=0.42291
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:16.767 / 2026-12-15T16:18:31.373
- **官方描述（原文）**：Authorization bypass through a user-controlled bucket name in the Edge CV Portal in AWS Defect Detection Application before commit d02a182b might allow an authenticated remote user to read and write objects in Amazon S3 buckets outside their use case, via a crafted S3 location. To remediate this issue, users should update their deployment to commit d02a182b or later on the main branch and redeploy the portal. The AWS-operated portal was remediated on 2026-10-14.

### 60. CVE-2026-149917｜TYPO3 / Extension "StaticFileCache"
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T12:20:13.207)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T12:20:13.207 / 2026-12-15T12:20:13.207
- **官方描述（原文）**：The PHP file generator of the extension writes the request URI, response header values and the page content into the generated PHP cache files without proper encoding. If the setting sendCacheControlHeaderRedirectAfterCacheTimeout is enabled, which is the default since version 15.2.0, unauthenticated attackers can inject PHP code into a cache file through a crafted request URI. The code is then executed whenever the cached page is served. In addition, backend users with permission to use the HTML content element can execute PHP code through the page content, and response header values containing a backslash can also lead to code execution. Only installations with the PHP file generator (enableGeneratorPhp) enabled are affected.

### 61. CVE-2026-149353｜secunet Security Networks AG / secunet konnektor PTV6
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:19:57.950)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.00498 / percentile=0.44345
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:19:57.950 / 2026-12-15T15:18:09.430
- **官方描述（原文）**：The alternative login for the factory reset accepts a fixed response outside the reset window. An unauthenticated attacker who reaches the management port deletes all management accounts, after which a default SUPER_ADMIN account applies that is identical on every device.

### 62. CVE-2026-149352｜secunet Security Networks AG / secunet konnektor PTV6
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:19:57.773)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00566 / percentile=0.48518
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:19:57.773 / 2026-12-15T15:18:09.270
- **官方描述（原文）**：An enrolled client system passes an XPath filter that the connector evaluates with document access enabled. Through it the client reads the management key store from an internal service that requires no authentication and issues itself a token with the role SUPER_ADMIN.

### 63. CVE-2026-147453｜Eclipse Foundation / 未確認
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T18:19:54.830)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00443 / percentile=0.40219
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T18:19:54.830 / 2026-12-14T18:19:54.830
- **官方描述（原文）**：In Eclipse Mojarra versions 2.3.3.102 through 4.0.31, 4.1.0 through 4.1.22 and 5.0.0-M1 through 5.0.0-M14, the Facelets `c:set` tag evaluates the expressions in its body and then evaluates the resulting text a second time as an Expression Language expression. When the body of a `c:set` tag refers to data which a client can influence, such as a request parameter or a stored value, a client can supply an expression which the server evaluates, with access to the objects and methods reachable from the Expression Language context of the application.

### 64. CVE-2026-145393｜Apple / macOS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:18:53.537)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00948 / percentile=0.62813
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:18:53.537 / 2026-12-15T06:20:27.230
- **官方描述（原文）**：A validation issue was addressed with improved input sanitization. This issue is fixed in macOS Golden Gate 27.3, macOS Sequoia 15.8.4, macOS Tahoe 26.7.4. A remote user may cause an unexpected app termination or arbitrary code execution.

### 65. CVE-2026-138659｜Zenitel / VSFT
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T12:19:51.837)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T12:19:51.837 / 2026-12-15T15:18:04.687
- **官方描述（原文）**：The web interface (ipstweb) in Zenitel VSFT before 9.6.3.2 does not require authentication for the user-management forms, which allows remote attackers to read local user accounts, create administrative accounts, and remove access limits from protected URLs via direct requests to the user-management form endpoints.

### 66. CVE-2026-138658｜Zenitel / VSFT
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T12:19:51.710)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T12:19:51.710 / 2026-12-15T15:18:04.570
- **官方描述（原文）**：The access-limit lookup in the web interface (ipstweb) in Zenitel VSFT before 9.6.3.2 removes the trailing delimiter and the last path segment of a request URL in a single pass and never checks the URL under which the access limit is registered, which allows remote attackers to bypass authentication and execute privileged device commands, including factory reset and reboot, via a trailing slash or an additional path segment appended to a protected URL.

### 67. CVE-2026-138254｜TYPO3 / TYPO3 CMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:19:56.317)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00558 / percentile=0.48046
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:19:56.317 / 2026-12-15T12:19:51.463
- **官方描述（原文）**：Finisher options in the form framework resolve placeholders a second time, after the submitted form values have already been put in. An attacker can submit a placeholder such as {request.serverParams} in a form field that a finisher option references, for example the confirmation message or the subject of an email sent to the sender. That placeholder is then resolved against the form runtime. The attacker can use this to disclose server parameters, including environment variables, and the site configuration. If the form also contains an upload field, the attacker can delete files and folders in the file storage, up to the storage root. No authentication is needed to exploit this vulnerability.

### 68. CVE-2026-135702｜ueberauth / ueberauth_apple
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T06:20:21.510)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.00282 / percentile=0.21977
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T06:20:21.510 / 2026-12-15T16:18:10.663
- **官方描述（原文）**：Use of Less Trusted Source vulnerability in Ueberauth.Strategy.Apple in ueberauth ueberauth_apple allows an attacker with any Apple account to sign in under another user's email address via a forged user callback parameter. handle_callback!/1 in lib/ueberauth/strategy/apple.ex merges the user JSON parameter, which the browser sends unsigned, with the claims of the verified id_token. When the id_token has no email claim, the strategy keeps the email from the user parameter and returns it as auth.info.email, next to the attacker's own uid. The attacker gets such a token by signing in without the email scope. This is the default configuration, and the scope request parameter forces it otherwise. Applications that find or link accounts by auth.info.email sign the attacker in as the victim. This issue affects ueberauth_apple: from 0.4.0 before 0.6.0 and from 0.6.1 before 0.8.0.

### 69. CVE-2026-13403｜Trellix / Trellix HX Console
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T20:18:34.073)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：0.00561 / percentile=0.48215
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T20:18:34.073 / 2026-12-15T16:18:13.723
- **官方描述（原文）**：An unauthenticated user executes arbitrary commands on the Trellix HX Console 10.0.5, it exposes a PDF generation endpoint and that can be accessed without authentication by supplying an arbitrary code query parameter which causes the server side request forgery.

### 70. CVE-2026-133833｜Progress / ShareFile Storage Zones Controller
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T18:19:46.423)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00265 / percentile=0.19397
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T18:19:46.423 / 2026-12-14T18:19:46.423
- **官方描述（原文）**：In Progress ShareFile Storage Zones Controller v6.0.0 through v6.0.3, insufficient verification of the authenticity of WOPI access tokens allows a remote unauthenticated attacker to forge tokens that the WOPI service accepts, permitting unauthorized reading and modification of resources.

### 71. CVE-2026-133468｜glpi-project / glpi
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T16:18:09.117)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T16:18:09.117 / 2026-12-15T16:18:09.240
- **官方描述（原文）**：GLPI is a free asset and IT management software package. From 0.71 until 11.0.12 and 12.0.1, when GLPI is configured to authenticate users directly using variables provided by the web server, the configuration may rely on an unsecured server variable. In this case, an attacker can bypass the authentication system using a manually crafted request. The severity of the vulnerability depends on the nature of the accounts authorized to use authentication via server variables. Versions 11.0.12 and 12.0.1 patch the issue. A workaround is available. In Setup > Authentication > Others authentication methods, use a `Field storage of the login in the HTTP request` that is neither `PHP_AUTH_USER` nor a `HTTP_` prefixed value.

### 72. CVE-2026-133315｜NVIDIA / Cosmos Framework
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T14:18:02.223)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T14:18:02.223 / 2026-12-15T16:18:08.393
- **官方描述（原文）**：NVIDIA Cosmos for Linux contains a vulnerability where an attacker could cause a deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, data tampering, information disclosure, and denial of service.

### 73. CVE-2026-132473｜Apple / macOS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:18:33.180)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00852 / percentile=0.59919
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:18:33.180 / 2026-12-15T06:20:20.170
- **官方描述（原文）**：A path handling issue was addressed with improved validation. This issue is fixed in macOS Golden Gate 27.3. A remote attacker may be able to cause arbitrary code execution.

### 74. CVE-2026-129920｜NI / grpc-device
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:18:17.910)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00436 / percentile=0.39586
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:18:17.910 / 2026-12-15T15:17:59.143
- **官方描述（原文）**：There is a heap-based buffer overflow vulnerability in NI grpc-sideband due to a missing length validation when moniker streaming with sideband support is enabled in NI gRPC Device Server. This may result in denial of service or memory corruption. This vulnerability affects NI gRPC Device Server 2.20 and prior versions.

### 75. CVE-2026-129701｜Apache Software Foundation / Apache Grails Spring Security REST
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T12:19:46.407)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T12:19:46.407 / 2026-12-15T19:18:14.993
- **官方描述（原文）**：Improper Verification of Cryptographic Signature vulnerability in the encrypted JWT support of Apache Grails Spring Security REST from 7.0.0-M4 through 7.0.17, from 7.1.0 through 7.1.7, from 7.2.0 through 7.2.4, and from 8.0.0-M1 through 8.0.0 allows an unauthenticated remote attacker who has the application's RSA public key to authenticate as any user via a JWT encrypted to that key, which the plugin accepted without a signature when grails.plugin.springsecurity.rest.token.storage.jwt.useEncryptedJwt is enabled. The plugin also deserialized the principal claim of such a token, so an attacker can execute code where a class usable for that is on the application's classpath. Applications that use the default signed JWTs are not affected. This issue also affects org.grails.plugins:spring-security-rest from 1.5.0.M3 through 7.0.0-M3, released before Grails joined the ASF, for which no fix will be released. Users are recommended to upgrade to version 7.0.18, 7.1.8, 7.2.5 or 8.0.1, which fix this issue. Tokens issued before the upgrade are no longer accepted, so users have to log in again.

### 76. CVE-2026-128787｜Mitsubishi Electric Corporation / Mitsubishi Electric GX Works3
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T07:17:51.737)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00183 / percentile=0.07994
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T07:17:51.737 / 2026-12-15T15:17:58.823
- **官方描述（原文）**：Authentication Bypass Using an Alternate Path or Channel vulnerability in Mitsubishi Electric GX Works3 allows a local attacker to bypass Block Password authentication by directly opening the control program information stored in GX Works3 project files, and then view, tamper with, destroy, or delete the protected control programs information.

### 77. CVE-2026-127227｜Red Hat / New Red Hat build of Keycloak 26.4.19
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T16:18:04.720)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T16:18:04.720 / 2026-12-15T19:18:14.120
- **官方描述（原文）**：A flaw was found in Keycloak. When completing an identity provider broker login flow, Keycloak records that the flow was finished in the authentication session without tracking which user completed it. A remote attacker with a valid brokered account can manipulate the active user in the session to bypass authentication, allowing them to log in as any local user—including realm administrators—without requiring the victim's password or multi-factor authentication (MFA).

### 78. CVE-2026-120523｜未確認 / UserPro - Community and User Profile WordPress Plugin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T07:17:51.193)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T07:17:51.193 / 2026-12-15T12:19:44.960
- **官方描述（原文）**：The UserPro - Community and User Profile WordPress Plugin plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 5.1.17 via the `form_role` parameter of the `wp_ajax_nopriv_userpro_fbconnect` AJAX action. This is due to missing allow-list validation of the attacker-supplied `form_role` value in the `default_role()` function, where the only restriction is a single case-sensitive exact-match deny of the literal string `administrator`, allowing all other values — including capability-shaped strings — to be forwarded verbatim to `WP_User::set_role()`. This makes it possible for unauthenticated attackers to register a new WordPress account granted an arbitrary capability such as `create_users`, then leverage that capability via the WordPress REST API to create a full administrator account. The Facebook Connect fresh-user registration branch passes the raw `$_POST` array directly to `new_user()` without invoking the configured allow-list check, and the publicly emitted `user_pro_nonce` nonce provides no meaningful authentication barrier, making this exploitable by any attacker in possession of a valid Facebook Graph access token.

### 79. CVE-2026-119789｜Red Hat / Migration Toolkit for Virtualization
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:19:51.943)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:19:51.943 / 2026-12-15T19:18:12.803
- **官方描述（原文）**：A flaw was found in kubev2v/forklift, the upstream of Red Hat Migration Toolkit for Virtualization (MTV). A Provider's spec.secret field is an ObjectReference that carries its own namespace, and neither the provider validating webhook nor the provider controller verifies that the referenced Secret belongs to the Provider's own namespace. Because the forklift controller runs with a cluster-wide role that can read Secrets in every namespace and performs a connection test using the referenced Secret's credentials against the user-controlled provider URL, a user able to create Provider resources in one namespace can cause Secrets from other namespaces to be read and their contents (such as ServiceAccount tokens) sent to an attacker-controlled endpoint. This results in a tenant isolation bypass and information disclosure, which may lead to privilege escalation and cluster compromise.

### 80. CVE-2026-115487｜Google / MCP Toolbox
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T18:19:39.930)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：0.00326 / percentile=0.27504
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T18:19:39.930 / 2026-12-14T18:19:39.930
- **官方描述（原文）**：Missing authentication for critical function in Google MCP Toolbox (genai-toolbox) versions 0.26.0 through 1.14.0 allows unauthenticated remote attackers to execute privileged tools and modify downstream Google Cloud resources via tool-level Authorized() method overrides when UseClientOAuth is disabled.

### 81. CVE-2026-112349｜Imperial College London / WACC Reference Compiler
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T17:17:48.233)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T17:17:48.233 / 2026-12-15T17:17:48.233
- **官方描述（原文）**：Imperial College London WACC Reference Compiler, as deployed prior to the December 2026 sandboxing of emulated programs, runs user-submitted programs in the Emulate output mode of its /compile/plain HTTP API without isolating them from the host, which allows a remote unauthenticated attacker to execute arbitrary commands on the host running the service. An attacker can submit a crafted WACC program that uses a dangling reference to a freed pair, which the language runtime permits, to gain an arbitrary native read/write primitive in the emulated process and hijack control flow; because the emulated process ran with the service's privileges and host access, this resulted in command execution on the server. The maintainer addressed this by running emulated programs in an unprivileged bubblewrap sandbox with no network access, a read-only filesystem, resource limits, and a system call filter.

### 82. CVE-2026-107111｜Pandora FMS / Pandora ITSM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:19:50.557)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:19:50.557 / 2026-12-15T15:17:52.500
- **官方描述（原文）**：Missing object-level authorization and unrestricted field updates in the unauthenticated chat API allow access, modification and deletion of rooms and messages, including forged authors. Affects Pandora ITSM 5.0.109-260603.

### 83. CVE-2026-107109｜Pandora FMS / Pandora ITSM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:19:50.247)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:19:50.247 / 2026-12-15T15:17:52.370
- **官方描述（原文）**：Request-controlled authentication exceptions in the AJAX dispatcher allow unauthenticated access to protected application functions. Affects Pandora ITSM 5.0.109-260603.

### 84. CVE-2026-107105｜Trellix / Trellix HX Console
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T20:18:33.527)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T20:18:33.527 / 2026-12-15T16:17:58.623
- **官方描述（原文）**：An unauthenticated remote attacker with access to an HX Console 10.0.5, may send specially-crafted data to the HX console which bypasses all authorization controls across the application. This bypass enables uploading arbitrary files to the security content update directory with no restrictions.

### 85. CVE-2026-107101｜Trellix / Trellix HX Console
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T20:18:33.380)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00577 / percentile=0.49113
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T20:18:33.380 / 2026-12-15T16:17:58.517
- **官方描述（原文）**：An authentication bypass via host header injection vulnerability, exists in HX version 10.0.5. It leads to the attacker gaining the protected information.

### 86. CVE-2026-102440｜Bosch / Smart Home SHC2 (BSHC2)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:19:49.400)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.0059 / percentile=0.49825
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:19:49.400 / 2026-12-15T15:17:51.323
- **官方描述（原文）**：An out-of-bounds write vulnerability (CWE-787) in the Matter bridge service of the Bosch Smart Home Controller II (BSHC2) firmware versions 10.21 before 10.37.6721-6215 allows an attacker on the same local network to execute arbitrary code on the device via TCP port 2324. Code execution occurs in the context of the affected service, which does not run as root. The vulnerable service is only reachable when the Matter bridge feature is enabled.

### 87. CVE-2025-33021｜Nokia / ZTS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T15:17:48.533)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T15:17:48.533 / 2026-12-15T15:17:48.533
- **官方描述（原文）**：An input validation vulnerability was discovered in ZTS' CLI and SFTP Log Services. The vulnerability could potentially lead to remote code execution. Deployments based on Istio are not affected by the vulnerability.

### 88. CVE-2026-152640｜twentyhq / twenty
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T16:19:04.010)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T16:19:04.010 / 2026-12-15T16:19:04.533
- **官方描述（原文）**：Twenty 2.28.0 before 2.65.0 contains a stored cross-site scripting vulnerability in the Advanced Text Editor HTML block that allows authenticated Member users to execute JavaScript in other users' sessions. Attackers can store a form with two inputs named attributes in an email campaign HTML block, clobbering element.attributes so sanitizeHtmlPreview keeps on* handlers that run when users open the campaign preview.

### 89. CVE-2026-152635｜schmitech / orbit
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T16:19:01.200)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T16:19:01.200 / 2026-12-15T16:19:01.200
- **官方描述（原文）**：Schmitech ORBIT before 2.23.2 contains a missing authentication vulnerability in the /ws/voice/{adapter_name} WebSocket endpoint that allows unauthenticated attackers to open voice sessions without an API key. Attackers can omit the api_key query parameter to consume paid OpenAI Realtime or Gemini Live quota, invoke retrieval tools, and write into other tenants' conversations via session_id.

### 90. CVE-2026-151975｜gpac / gpac
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T23:18:08.850)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00166 / percentile=0.05878
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T23:18:08.850 / 2026-12-15T16:18:56.593
- **官方描述（原文）**：GPAC MP4Box through 26.07.0 contains a use-after-free vulnerability in gf_filter_packet_destroy() that allows attackers to crash the application through failed filter setup. Attackers can supply a crafted scene imported with MP4Box -add referencing a fragment-only or CGI-parameter source URL, causing freed PID structures to be read and MP4Box to crash.

### 91. CVE-2026-151917｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:26.207)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：0.00337 / percentile=0.2878
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:26.207 / 2026-12-15T16:18:55.333
- **官方描述（原文）**：BaaRai ARTEX before 0.7.1 contains an incomplete denylist in its seeded rm -rf intercept rule that allows attackers to bypass recursive deletion blocking with alternate command forms. Attackers who influence agent prompts or tool params can use split flags, uppercase -R, find -delete, or shutil.rmtree to recursively delete files.

### 92. CVE-2026-151895｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:23.080)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00322 / percentile=0.26981
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:23.080 / 2026-12-15T16:18:54.237
- **官方描述（原文）**：BaaRai ARTEX before 0.7.2 contains an incomplete fix in fuzzy_ip asset interception rules that allows agents to bypass block rules using equivalent expanded IPv6 spellings. Attackers can submit addresses like expanded loopback forms through the insert_assets handler to register blocked IPs as assets, though target-gate egress checks still apply.

### 93. CVE-2026-151890｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:22.183)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.4 (MEDIUM)
- **EPSS**：0.00148 / percentile=0.04032
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:22.183 / 2026-12-15T16:18:53.930
- **官方描述（原文）**：BaaRai ARTEX before 0.7.2 contains a time-of-check/time-of-use symlink vulnerability in writeTaskArchivePackage that allows executor-uid code to copy root-only files into task archives by swapping a run directory for a symlink. Attackers can redirect the root packer to /app/keys during compression, then read the restored jwt.key to mint operator sessions and take over the instance.

### 94. CVE-2026-151615｜TOTOLINK / N300RH
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T10:20:04.223)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00532 / percentile=0.46536
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T10:20:04.223 / 2026-12-15T15:18:14.203
- **官方描述（原文）**：A flaw has been found in TOTOLINK N300RH 6.1c.1390. This impacts an unknown function of the file /cgi-bin/ExportSettings.sh of the component lighttpd. This manipulation causes missing authorization. The attack is possible to be carried out remotely. The exploit has been published and may be used.

### 95. CVE-2026-151536｜vraj404 / Criminal-Management-System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T06:20:33.807)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00686 / percentile=0.54328
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T06:20:33.807 / 2026-12-15T16:18:51.413
- **官方描述（原文）**：A flaw has been found in vraj404 Criminal-Management-System up to 2808d057e7ddc5295519a487365b0cacfd0ba8c4. This issue affects some unknown processing. Executing a manipulation can lead to missing authentication. It is possible to launch the attack remotely. The exploit has been published and may be used. This product takes the approach of rolling releases to provide continious delivery. Therefore, version details for affected and updated releases are not available. The project was informed of the problem early through an issue report but has not responded yet.

### 96. CVE-2026-151521｜axios / axios
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T15:18:11.040)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：0.00522 / percentile=0.45887
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T15:18:11.040 / 2026-12-14T18:20:12.700
- **官方描述（原文）**：Axios from 1.12.2 before 1.21.0 contains a prototype pollution gadget in the fetch adapter that reads an inherited Object.prototype.fetch value when no own env.fetch is configured. Attackers with a separate prototype-pollution source can set a truthy value to make fetch-adapter requests fail with ERR_NOT_SUPPORT; a polluted callable could also intercept request headers and forge responses.

### 97. CVE-2026-151510｜axios / axios
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T15:18:08.797)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00418 / percentile=0.37994
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T15:18:08.797 / 2026-12-14T15:18:08.797
- **官方描述（原文）**：Axios 0.20.0 before 0.35.0 and 1.0.0 before 1.21.0 undercount request body size on the default redirect-capable Node.js HTTP/1 transport, because follow-redirects enforces maxBodyLength using UTF-16 code units while Node.js writes UTF-8 bytes. Attackers whose multibyte text an application relays through a string-emitting stream can push roughly three times the configured byte limit to the destination before rejection, consuming excess bandwidth or upload quota.

### 98. CVE-2026-151464｜rhysmorgan134 / react-carplay
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T03:17:53.033)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00532 / percentile=0.46536
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T03:17:53.033 / 2026-12-15T16:18:51.183
- **官方描述（原文）**：A flaw has been found in rhysmorgan134 react-carplay up to 4.0.5. Affected by this issue is the function sendSettings of the file src/main/Socket.ts of the component Socket.IO Service. Executing a manipulation can lead to information disclosure. The attack may be launched remotely. The exploit has been published and may be used. The project was informed of the problem early through an issue report but has not responded yet.

### 99. CVE-2026-151242｜eosphoros-ai / DB-GPT
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T19:18:31.577)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00547 / percentile=0.47418
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T19:18:31.577 / 2026-12-14T20:18:45.773
- **官方描述（原文）**：A vulnerability has been found in eosphoros-ai DB-GPT up to 0.8.3. Impacted is the function list_latest_conv/export_all_messages of the file packages/dbgpt-serve/src/dbgpt_serve/conversation/api/endpoints.py of the component Conversation API. Such manipulation of the argument user_name leads to authorization bypass. The attack can be launched remotely. The exploit has been disclosed to the public and may be used.

### 100. CVE-2026-151172｜oretnom23 / php-travel-agency-system
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T18:20:09.970)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00431 / percentile=0.39115
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T18:20:09.970 / 2026-12-14T19:18:29.710
- **官方描述（原文）**：A security flaw has been discovered in oretnom23 php-travel-agency-system up to 4e28b8f84d72420373dd15c3ae32900beb7e0635. Affected is an unknown function of the file admin/new_admin_insert.php. The manipulation results in sql injection. The attack can be launched remotely. The exploit has been released to the public and may be used for attacks. This product does not use versioning. This is why information about affected and unaffected releases are unavailable. The project was informed of the problem early through an issue report but has not responded yet.

### 101. CVE-2026-151168｜37954679 / cak-filemanagement-system
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T18:20:08.897)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00431 / percentile=0.39115
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T18:20:08.897 / 2026-12-14T18:20:09.140
- **官方描述（原文）**：A vulnerability has been found in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. The affected element is the function mysqli_query of the file admin/file_delete.php. Such manipulation of the argument file_id leads to sql injection. The attack may be performed from remote. The exploit has been disclosed to the public and may be used. This product utilizes a rolling release system for continuous delivery, and as such, version information for affected or updated releases is not disclosed. The project was informed of the problem early through an issue report but has not responded yet.

### 102. CVE-2026-151163｜37954679 / cak-filemanagement-system
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T18:20:07.490)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T18:20:07.490 / 2026-12-14T18:20:07.737
- **官方描述（原文）**：A security flaw has been discovered in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. Affected by this issue is some unknown functionality of the file admin/login_query.php. Performing a manipulation of the argument Username results in sql injection. The attack may be initiated remotely. The exploit has been released to the public and may be used for attacks. This product uses a rolling release model to deliver continuous updates. As a result, specific version information for affected or updated releases is not available. The project was informed of the problem early through an issue report but has not responded yet.

### 103. CVE-2026-151162｜lelong182 / FileManager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T18:20:07.123)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T18:20:07.123 / 2026-12-15T00:18:15.160
- **官方描述（原文）**：A vulnerability was identified in lelong182 FileManager up to a7497307d444f795d4f4186b9704c1b73204cb23. Affected by this vulnerability is the function create_folder/rename_folder of the file application/modules/filemanager/controllers/filemanager.php. Such manipulation leads to path traversal. The attack can be launched remotely. The exploit is publicly available and might be used. The project was informed of the problem early through an issue report but has not responded yet.

### 104. CVE-2026-150715｜luben / zstd-jni
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:17.853)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：0.00177 / percentile=0.07339
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:17.853 / 2026-12-14T22:19:17.853
- **官方描述（原文）**：Luben zstd-jni before 1.6.0-2 contains a missing release of resource vulnerability in ZstdCompressCtx.loadDict() and ZstdDecompressCtx.loadDict() that leaves shared locks held on failure. Attackers can repeatedly pass closed dictionaries or trigger failed native loads so close() throws "Attempt to close while in use", exhausting native memory.

### 105. CVE-2026-150713｜luben / zstd-jni
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T22:19:17.437)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.9 (MEDIUM)
- **EPSS**：0.00238 / percentile=0.15659
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T22:19:17.437 / 2026-12-15T13:17:20.077
- **官方描述（原文）**：zstd-jni before 1.6.0-2 contains a use-after-free vulnerability in ZstdCompressCtx and ZstdDecompressCtx because methods rely only on a non-exclusive shared lock in AutoCloseBase. Concurrent calls to registerSequenceProducer(), loadDict() or reset() during compress or decompress operations can free native memory in use, causing JVM crashes or heap corruption.

### 106. CVE-2026-147416｜Red Hat / Exploit Intelligence
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T14:18:08.790)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T14:18:08.790 / 2026-12-15T15:18:07.610
- **官方描述（原文）**：Netty's `AbstractByteBuf.toString(int index, int length, Charset charset)` does not check `index` and `length` against the buffer's capacity. For buffers with a backing array, `ByteBufUtil.decodeString(...)` passes `array()` and `arrayOffset() + index` directly to `new String(...)`, so only the bounds of the Java array are enforced. The array of a pooled heap buffer (`PooledByteBufAllocator`) or an adaptive heap buffer (`AdaptiveByteBufAllocator`, the default in 4.2) is the whole chunk. An out-of-range index or length therefore returns bytes from neighbouring buffers instead of throwing `IndexOutOfBoundsException`, and a negative index returns bytes preceding the buffer. `getCharSequence(...)` with a charset other than US-ASCII or ISO-8859-1, and `readString(...)`, use the same code path. Separately, `readCharSequence(int, Charset)` and `readString(int, Charset)` do not check `length` against `readableBytes()`, contrary to their Javadoc. They return the bytes between `writerIndex` and the end of the buffer, which in a pooled buffer are left over from the memory's previous use, and leave `readerIndex` greater than `writerIndex`. This also affects direct buffers. The impact is information disclosure through an out-of-bounds read. Data belonging to other pooled buffers, such as data from other requests or connections, may be exposed and then processed, logged or echoed. No path inside Netty was found that passes a peer-controlled length to these methods without first checking it. Netty's own decoders either read through `ReplayingDecoderByteBuf`, which checks bounds, or validate the length themselves. Exposure therefore depends on application code, namely custom decoders that read a length from the wire and rely on these methods throwing `IndexOutOfBoundsException`. Affected are users of `netty-buffer` that call `toString(int, int, Charset)`, `getCharSequence(...)`, `readCharSequence(...)` or `readString(...)` with lengths or indexes that are not validated by the application. The `toString`/`getCharSequence` issue is most relevant with pooled or adaptive heap buffers, while the `readCharSequence`/`readString` issue also applies to direct buffers. The affected versions are 4.1.0.Final and later in the 4.1 line, and 4.2.0.Final through 4.2.19.Final. ---

### 107. CVE-2026-104323｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T19:18:10.900)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 4.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T19:18:10.900 / 2026-12-15T19:18:11.067
- **官方描述（原文）**：A flaw was found in realmd. An unprivileged local user can send a high volume of unique domain discovery requests over the Desktop Bus (D-Bus) system interface. Because realmd creates unbounded cache entries and initiates background tasks for each new query, flooding the service with unique requests consumes excessive system memory and network sockets. This condition leads to a Denial of Service (DoS), rendering realmd unresponsive to legitimate requests.

### 108. CVE-2026-66020｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T19:19:43.553)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 2.8 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T19:19:43.553 / 2026-12-15T19:19:44.353
- **官方描述（原文）**：A use-after-free vulnerability was found in QEMU's virtio-gpu device. When a blob resource's backing storage is detached, the res->blob pointer is not cleared, leaving a stale reference to munmap'd memory. If the cursor path subsequently accesses this resource, it reads from invalid memory, potentially causing a crash or host memory disclosure.

### 109. CVE-2026-151441｜BlueBubblesApp / bluebubbles-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T02:19:48.910)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.00196 / percentile=0.09483
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T02:19:48.910 / 2026-12-15T16:18:50.920
- **官方描述（原文）**：A security flaw has been discovered in BlueBubblesApp bluebubbles-server up to 1.9.12. This affects the function configureServer/onEvent of the file packages/server/src/server/api/privateApi/PrivateApiService.ts of the component Private API TCP Service. The manipulation results in missing authentication. Attacking locally is a requirement. The exploit has been released to the public and may be used for attacks. The project was informed of the problem early through an issue report but has not responded yet.

### 110. CVE-2026-151428｜modified / eCommerce Shopsoftware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T02:19:47.290)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00349 / percentile=0.30385
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T02:19:47.290 / 2026-12-15T16:18:50.713
- **官方描述（原文）**：A flaw has been found in modified eCommerce Shopsoftware up to 3.3.0. This vulnerability affects unknown code of the file admin/content_manager.php of the component Content Manager. This manipulation of the argument content_id causes sql injection. Remote exploitation of the attack is possible. The exploit has been published and may be used. Upgrading to version 3.3.1 is able to resolve this issue. It is suggested to upgrade the affected component.

### 111. CVE-2026-151412｜weison-tech / yii2-cms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T00:18:15.813)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00347 / percentile=0.30147
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T00:18:15.813 / 2026-12-15T16:18:50.510
- **官方描述（原文）**：A security flaw has been discovered in weison-tech yii2-cms up to 1.0.2. Affected is the function behaviors of the file protected/core/modules/admin/controllers/IndexController.php of the component Admin Module. Performing a manipulation results in incorrect authorization. The attack can be initiated remotely. The exploit has been released to the public and may be used for attacks.

### 112. CVE-2026-151167｜37954679 / cak-filemanagement-system
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T18:20:08.617)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.0047 / percentile=0.42333
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T18:20:08.617 / 2026-12-15T00:18:15.363
- **官方描述（原文）**：A flaw has been found in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. Impacted is an unknown function of the file admin/logs.php. This manipulation causes cross site scripting. The attack is possible to be carried out remotely. The exploit has been published and may be used. This product adopts a rolling release strategy to maintain continuous delivery. Therefore, version details for affected or updated releases cannot be specified. The project was informed of the problem early through an issue report but has not responded yet.

### 113. CVE-2026-151159｜lelong182 / FileManager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T15:18:04.970)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T15:18:04.970 / 2026-12-14T18:20:06.727
- **官方描述（原文）**：A vulnerability has been found in lelong182 FileManager up to a7497307d444f795d4f4186b9704c1b73204cb23. This affects the function render_list_folder of the file application/modules/filemanager/controllers/filemanager.php. The manipulation of the argument folder_name leads to cross site scripting. It is possible to initiate the attack remotely. The exploit has been disclosed to the public and may be used. The project was informed of the problem early through an issue report but has not responded yet.

### 114. CVE-2026-151158｜lelong182 / FileManager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T15:18:04.703)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T15:18:04.703 / 2026-12-15T00:18:14.937
- **官方描述（原文）**：A flaw has been found in lelong182 FileManager up to a7497307d444f795d4f4186b9704c1b73204cb23. The impacted element is an unknown function. Executing a manipulation can lead to cross-site request forgery. The attack may be performed from remote. The exploit has been published and may be used. This product utilizes a rolling release system for continuous delivery, and as such, version information for affected or updated releases is not disclosed. The project was informed of the problem early through an issue report but has not responded yet.

### 115. CVE-2026-104325｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T19:18:11.103)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 3.3 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T19:18:11.103 / 2026-12-15T19:18:11.307
- **官方描述（原文）**：A flaw was found in realmd. A local user can exploit this vulnerability by sending a specially crafted message missing an interface header over the Desktop Bus (D-Bus) system. The realmd daemon fails to verify the presence of the header before processing, resulting in an unhandled error that crashes the service. Successful exploitation enables an attacker to cause a denial of service (DoS), disrupting domain discovery and authentication management functions.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-142119｜ONLYOFFICE / Workspace
- **Title**：ONLYOFFICE Workspace Insufficient Verification of Data Authenticity Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.05861 / percentile=0.93503
- **CISA KEV**：listed=true / date_added=2026-12-15 / due_date=2026-12-18
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：ONLYOFFICE Workspace contains an insufficient verification of data authenticity vulnerability in Linux deployments running on Mono. The affected authentication page does not validate the integrity of ViewState data, allowing an unauthenticated remote attacker to execute arbitrary commands with the privileges of the ONLYOFFICE service account.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-123903｜Broadcom / VMware vCenter Server
- **Title**：Broadcom VMware vCenter Server Improper Authentication Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)、DELTA_EXPLOIT_ESCALATION(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.20709 / percentile=0.97637
- **CISA KEV**：listed=true / date_added=2026-12-15 / due_date=2026-12-18
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Broadcom VMware vCenter Server contains an improper authentication vulnerability in VMware Directory Service (vmdir). An unauthenticated remote attacker with network access to the affected service can bypass authentication and perform unauthorized privileged directory operations, potentially allowing administrator account creation and access to sensitive vCenter SSO information.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-136858｜JetBrains / TeamCity
- **Title**：JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.685 / percentile=0.99357
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：JetBrains TeamCity On-Premises contains an authorization bypass through user-controlled key vulnerability in build-agent registration that allows an unauthenticated remote attacker to impersonate and take over an authorized build agent. Successful exploitation may allow an attacker to intercept builds, access build secrets, and tamper with build results and artifacts.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-151073 | P3 / 43 | D-Link / DIR-820LW | v4.0 9.3 (CRITICAL) | 0.05193 / percentile=0.92811 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-152163 | P3 / 38 | D-Link / DIR-629 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-152158 | P3 / 38 | Netis / NC63 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151937 | P3 / 38 | DrayTek / Vigor2962 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151925 | P3 / 38 | BaaRai / ARTEX | v4.0 9.3 (CRITICAL) | 0.00543 / percentile=0.47193 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151921 | P3 / 38 | BaaRai / ARTEX | v4.0 9.3 (CRITICAL) | 0.00587 / percentile=0.49661 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151568 | P3 / 38 | D-Link / DIR-505L | v4.0 9.3 (CRITICAL) | 0.01266 / percentile=0.71129 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151302 | P3 / 38 | Tenda / W18E | v4.0 9.3 (CRITICAL) | 0.03161 / percentile=0.88588 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-152638 | WATCH / 30 | EDM115 / unzip-bot | v4.0 8.8 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151932 | WATCH / 30 | LEOXINGU / lftools | v4.0 8.5 (HIGH) | 0.00241 / percentile=0.16023 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151931 | WATCH / 30 | RhetTbull / osxphotos | v4.0 8.5 (HIGH) | 0.00254 / percentile=0.17817 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151907 | WATCH / 30 | BaaRai / ARTEX | v4.0 8.7 (HIGH) | 0.00432 / percentile=0.39206 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151900 | WATCH / 30 | BaaRai / ARTEX | v4.0 8.2 (HIGH) | 0.00388 / percentile=0.34973 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151897 | WATCH / 30 | AllenInstitute / bmtk | v4.0 8.5 (HIGH) | 0.00228 / percentile=0.14306 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151894 | WATCH / 30 | BaaRai / ARTEX | v4.0 8.7 (HIGH) | 0.00439 / percentile=0.39865 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151885 | WATCH / 30 | BaaRai / ARTEX | v4.0 8.8 (HIGH) | 0.00331 / percentile=0.28126 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151619 | WATCH / 30 | D-Link / DIR-651 | v4.0 8.5 (HIGH) | 0.00822 / percentile=0.58979 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151540 | WATCH / 30 | D-Link / R15 | v4.0 7.7 (HIGH) | 0.01429 / percentile=0.74298 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151530 | WATCH / 30 | AzuraCast / AzuraCast | v4.0 8.7 (HIGH) | 0.00847 / percentile=0.59764 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151526 | WATCH / 30 | AzuraCast / AzuraCast | v4.0 8.5 (HIGH) | 0.00402 / percentile=0.36459 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151517 | WATCH / 30 | axios / axios | v4.0 8.7 (HIGH) | 0.00488 / percentile=0.43626 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151513 | WATCH / 30 | axios / axios | v4.0 8.2 (HIGH) | 0.00391 / percentile=0.35254 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151496 | WATCH / 30 | WWBN / AVideo | v4.0 7.1 (HIGH) | 0.0018 / percentile=0.07694 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-151342 | WATCH / 30 | D-Link / DIR-600L | v4.0 8.6 (HIGH) | 0.0427 / percentile=0.91505 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-150220 | WATCH / 30 | Pathway / Pathway | v4.0 7.7 (HIGH) | 0.00667 / percentile=0.53498 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-83529 | WATCH / 28 | rustaurius / Front End Users | v3.1 9.8 (CRITICAL) | 0.0071 / percentile=0.5519 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-77126 | WATCH / 28 | RTI / Connext Professional | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |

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
- EPSS 未確認：5；Exploitation status 未確認：0。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-15T19:56:02.554321+00:00`；Delta generated at：`2026-12-15T19:56:02.554321+00:00`。

---

## 可驗證資料來源

- **CVE-2026-142119** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142119) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142119) · [Vendor / Advisory (onlyoffice.com)](https://www.onlyoffice.com/blog/2026/11/onlyoffice-workspace-12-9) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-123903** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123903) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-123903) · [Vendor / Advisory (support.broadcom.com)](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-136858** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136858) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-136858) · [Vendor / Advisory (blog.jetbrains.com)](https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-151073** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151073) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151073)
- **CVE-2026-152163** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152163)
- **CVE-2026-152158** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152158)
- **CVE-2026-151937** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151937)
- **CVE-2026-151925** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151925) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151925)
- **CVE-2026-151921** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151921) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151921)
- **CVE-2026-151568** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151568) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151568)
- **CVE-2026-151302** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151302) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151302)
- **CVE-2026-152638** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152638)
- **CVE-2026-151932** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151932) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151932)
- **CVE-2026-151931** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151931) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151931)
- **CVE-2026-151907** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151907) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151907)
- **CVE-2026-151900** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151900) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151900)
- **CVE-2026-151897** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151897) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151897)
- **CVE-2026-151894** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151894) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151894)
- **CVE-2026-151885** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151885) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151885)
- **CVE-2026-151619** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151619) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151619)
- **CVE-2026-151540** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151540) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151540)
- **CVE-2026-151530** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151530) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151530)
- **CVE-2026-151526** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151526) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151526)
- **CVE-2026-151517** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151517) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151517)
- **CVE-2026-151513** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151513) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151513)
- **CVE-2026-151496** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151496) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151496)
- **CVE-2026-151342** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151342) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151342)
- **CVE-2026-150220** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150220) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150220)
- **CVE-2026-83529** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-83529) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-83529)
- **CVE-2026-77126** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77126)
- **CVE-2026-75789** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-75789) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-75789)
- **CVE-2026-75788** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-75788) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-75788)
- **CVE-2026-5421** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-5421)
- **CVE-2026-152762** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152762)
- **CVE-2026-152749** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152749)
- **CVE-2026-152697** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152697)
- **CVE-2026-152679** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152679)
- **CVE-2026-152634** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152634)
- **CVE-2026-152164** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152164)
- **CVE-2026-152162** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152162)
- **CVE-2026-152161** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152161)
- **CVE-2026-152160** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152160)
- **CVE-2026-152159** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152159)
- **CVE-2026-151973** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151973) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151973)
- **CVE-2026-151915** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151915) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151915)
- **CVE-2026-151911** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151911) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151911)
- **CVE-2026-151906** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151906) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151906)
- **CVE-2026-151883** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151883) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151883)
- **CVE-2026-151682** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151682) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151682)
- **CVE-2026-151681** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151681) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151681)
- **CVE-2026-151668** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151668) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151668)
- **CVE-2026-151641** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151641) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151641)
- **CVE-2026-151623** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151623)
- **CVE-2026-151622** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151622)
- **CVE-2026-151621** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151621) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151621)
- **CVE-2026-151571** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151571) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151571)
- **CVE-2026-151308** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151308) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151308)
- **CVE-2026-150291** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150291) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150291)
- **CVE-2026-150126** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150126) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150126)
- **CVE-2026-149917** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149917)
- **CVE-2026-149353** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149353) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149353)
- **CVE-2026-149352** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149352) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149352)
- **CVE-2026-147453** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147453) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147453)
- **CVE-2026-145393** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145393) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145393)
- **CVE-2026-138659** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138659)
- **CVE-2026-138658** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138658)
- **CVE-2026-138254** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138254) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138254)
- **CVE-2026-135702** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135702) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-135702)
- **CVE-2026-13403** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13403) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-13403)
- **CVE-2026-133833** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133833) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133833)
- **CVE-2026-133468** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133468)
- **CVE-2026-133315** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133315)
- **CVE-2026-132473** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132473) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-132473)
- **CVE-2026-129920** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129920) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129920)
- **CVE-2026-129701** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129701)
- **CVE-2026-128787** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128787) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-128787)
- **CVE-2026-127227** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127227)
- **CVE-2026-120523** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120523)
- **CVE-2026-119789** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119789)
- **CVE-2026-115487** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115487) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-115487)
- **CVE-2026-112349** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-112349)
- **CVE-2026-107111** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107111)
- **CVE-2026-107109** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107109)
- **CVE-2026-107105** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107105)
- **CVE-2026-107101** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107101) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-107101)
- **CVE-2026-102440** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102440) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-102440)
- **CVE-2025-33021** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-33021)
- **CVE-2026-152640** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152640)
- **CVE-2026-152635** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152635)
- **CVE-2026-151975** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151975) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151975)
- **CVE-2026-151917** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151917) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151917)
- **CVE-2026-151895** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151895) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151895)
- **CVE-2026-151890** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151890) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151890)
- **CVE-2026-151615** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151615) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151615)
- **CVE-2026-151536** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151536) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151536)
- **CVE-2026-151521** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151521) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151521)
- **CVE-2026-151510** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151510) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151510)
- **CVE-2026-151464** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151464) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151464)
- **CVE-2026-151242** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151242) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151242)
- **CVE-2026-151172** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151172) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151172)
- **CVE-2026-151168** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151168) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151168)
- **CVE-2026-151163** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151163)
- **CVE-2026-151162** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151162)
- **CVE-2026-150715** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150715) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150715)
- **CVE-2026-150713** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150713) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150713)
- **CVE-2026-147416** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147416)
- **CVE-2026-104323** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-104323)
- **CVE-2026-66020** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-66020)
- **CVE-2026-151441** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151441) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151441)
- **CVE-2026-151428** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151428) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151428)
- **CVE-2026-151412** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151412) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151412)
- **CVE-2026-151167** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151167) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151167)
- **CVE-2026-151159** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151159)
- **CVE-2026-151158** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151158)
- **CVE-2026-104325** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-104325)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
