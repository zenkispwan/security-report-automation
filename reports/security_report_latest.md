# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**88** 筆符合目前門檻的重要變化；事件統計：EPSS_INCREASED=3、EXPLOITATION_CHANGED=1、NEW_CVE=64、NEW_KEV=22、RANSOMWARE_USE_CHANGED=1。
- Intelligence 候選：**30** 筆；P1 **25**、P2 **0**、P3 **0**、WATCH **5**。
- Baseline：state / generated_at=2026-12-16T11:59:11.894785+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-86934、CVE-2026-58073、CVE-2026-58072、CVE-2026-145705、CVE-2026-142383。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **88** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-86934｜Claris / FileMaker Server
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00315 / percentile=0.261
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-09-23T18:17:09.847 / 2026-12-16T21:22:49.097
- **官方描述（原文）**：Claris FileMaker Server contains an authorization bypass vulnerability that could allow a request containing an extended privilege header to bypass the disabled Custom Web Publishing with XML setting and access the XML Web Publishing interface.

### 2. CVE-2026-58073｜Veeam / Service Provider Console
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：0.00317 / percentile=0.26279
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-08-04T17:16:56.930 / 2026-12-16T21:22:38.843
- **官方描述（原文）**：Veeam Service Provider Console contains an authentication bypass using an alternate path or channel vulnerability that could allow an unauthenticated attacker to impersonate a managed agent and obtain that agent’s credentials.

### 3. CVE-2026-58072｜Veeam / Service Provider Console
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.00474 / percentile=0.42537
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-08-04T17:16:56.633 / 2026-12-16T21:22:38.560
- **官方描述（原文）**：Veeam Service Provider Console contains a path traversal vulnerability that could allow an attacker to write arbitrary files to the management server, potentially resulting in remote code execution.

### 4. CVE-2026-145705｜Microsoft / Windows
- **Delta event**：NEW_KEV (from=false; to=true)；EXPLOITATION_CHANGED (from=none; to=known_exploited)；RANSOMWARE_USE_CHANGED (from=未確認; to=Unknown)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)、DELTA_EXPLOIT_ESCALATION(+15)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.76908 / percentile=0.99562
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-08T18:24:07.037 / 2026-12-16T22:22:09.533
- **官方描述（原文）**：Microsoft Windows contains an out-of-bounds read vulnerability in HTTP.sys that allows an unauthenticated remote attacker to disclose sensitive memory by sending crafted HTTP requests.

### 5. CVE-2026-142383｜Fortinet / FortiWeb
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.02469 / percentile=0.85287
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-09T22:17:45.913 / 2026-12-16T21:21:30.743
- **官方描述（原文）**：Fortinet FortiWeb contains a path traversal vulnerability in the GUI that may allow an unauthenticated remote attacker to bypass authentication and execute requests as an administrator.

### 6. CVE-2026-131524｜Cisco / Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T17:17:53.093)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-16T17:17:53.093 / 2026-12-16T21:21:24.260
- **官方描述（原文）**：Cisco Secure Firewall ASA Software and Secure Firewall FTD Software contain a heap-based buffer overflow vulnerability that could allow an unauthenticated, remote attacker to execute arbitrary code on an affected device.

### 7. CVE-2026-120017｜SAP / NetWeaver AS ABAP and ABAP Platform
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.0044 / percentile=0.39881
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-10T01:17:16.803 / 2026-12-16T21:21:06.983
- **官方描述（原文）**：SAP NetWeaver AS ABAP and ABAP Platform contain an improper verification of cryptographic signature vulnerability that, under certain configurations, could allow an unauthenticated attacker to bypass authentication and impersonate users, including privileged accounts. Successful exploitation could result in full system compromise, potentially affecting connected systems.

### 8. CVE-2025-46337｜ADOdb / ADOdb
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.00771 / percentile=0.57396
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2025-05-01T18:15:57.510 / 2026-12-16T21:19:31.150
- **官方描述（原文）**：ADOdb contains an SQL injection vulnerability that could allow an attacker to execute arbitrary SQL statements when an application connects to a PostgreSQL database and passes user-supplied data to the affected pg_insert_id() method.

### 9. CVE-2025-4123｜Grafana / Grafana
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 6.1 (MEDIUM)
- **EPSS**：0.97396 / percentile=0.99898
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2025-05-22T08:15:52.720 / 2026-12-16T21:19:31.313
- **官方描述（原文）**：Grafana contains a cross-site scripting involving client-side path traversal and an open redirect vulnerability where an attacker could redirect a user to a site hosting a malicious frontend plugin, resulting in arbitrary JavaScript execution in the user’s browser. If the Grafana Image Renderer plugin is installed, the open redirect could also enable server-side request forgery and unauthorized reading of resources.

### 10. CVE-2025-29927｜Vercel / Next.js
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.99225 / percentile=0.99937
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2025-03-21T15:15:42.660 / 2026-12-16T21:19:30.840
- **官方描述（原文）**："Vercel Next.js contains an improper authorization vulnerability that could allow an attacker to bypass authorization checks when an application relies on Next.js middleware to enforce them. This could allow unauthorized access to protected application resources.

### 11. CVE-2024-38474｜Apache / HTTP Server
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.02456 / percentile=0.85204
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2024-07-01T19:15:04.760 / 2026-12-16T21:19:30.437
- **官方描述（原文）**：Apache HTTP Server contains an improper encoding or escaping of output vulnerability in mod_rewrite that could allow an attacker to execute scripts in directories permitted by the server configuration but not directly reachable by a URL, or disclose the source of scripts intended to execute as CGI. Exploitability depends on the server’s rewrite rules and configuration.

### 12. CVE-2024-3157｜Google / Chromium
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：0.00857 / percentile=0.60125
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2024-04-10T19:15:49.623 / 2026-12-16T21:19:30.600
- **官方描述（原文）**：Google Chromium contains an out-of-bounds write vulnerability in the Compositing component that may allow a remote attacker who has compromised the GPU process to potentially perform a sandbox escape via specific UI gestures. This vulnerability could affect multiple web browsers that utilize Chromium, including, but not limited to, Google Chrome, Microsoft Edge, and Opera.

### 13. CVE-2022-0342｜Zyxel / Multiple Firewalls
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.94874 / percentile=0.99861
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2022-03-28T13:15:07.747 / 2026-12-16T21:19:27.690
- **官方描述（原文）**：Zyxel USG/ZyWALL, USG FLEX, ATP, VPN, and NSG series firewalls contain an improper authentication vulnerability in the CGI program due to a lack of a proper access control mechanism. An unauthenticated remote attacker could exploit this vulnerability to bypass web authentication and obtain administrative access to an affected device.

### 14. CVE-2026-41225｜F5 / BIG-IP
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.00367 / percentile=0.32401
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-05-13T16:16:44.777 / 2026-12-16T21:22:33.450
- **官方描述（原文）**：F5 BIG-IP contains an incorrect use of privileged APIs vulnerability in iControl REST that could allow a highly privileged, authenticated attacker with at least the Manager role to create configuration objects that run arbitrary commands.

### 15. CVE-2024-37152｜Argo Project / Argo CD
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.02348 / percentile=0.84501
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2024-06-06T16:15:13.190 / 2026-12-16T21:19:30.260
- **官方描述（原文）**：Argo CD contains an improper authentication vulnerability that could allow an unauthenticated attacker to access settings through the /api/v1/settings endpoint. The affected response hides other sensitive settings but exposes the passwordPattern setting.

### 16. CVE-2023-45648｜Apache / Tomcat
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、EPSS_ELEVATED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：0.05883 / percentile=0.93535
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2023-10-10T19:15:09.690 / 2026-12-16T21:19:29.770
- **官方描述（原文）**：Apache Tomcat contains an improper input validation vulnerability in the parsing of HTTP trailer headers. An unauthenticated remote attacker can submit a specially crafted invalid trailer header that may cause Tomcat to treat a single request as multiple requests, potentially enabling HTTP request smuggling when Tomcat is deployed behind a reverse proxy.

### 17. CVE-2022-32793｜Apple / Multiple Products
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.0119 / percentile=0.69458
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2022-08-24T20:15:08.627 / 2026-12-16T21:19:29.517
- **官方描述（原文）**：Apple iOS, iPadOS, macOS, tvOS, and watchOS contain an out-of-bounds write vulnerability in the GPU Drivers component that may allow an application to disclose kernel memory.

### 18. CVE-2022-26771｜Apple / Multiple Products
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.8 (HIGH)
- **EPSS**：0.01104 / percentile=0.6736
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2022-05-26T20:15:09.930 / 2026-12-16T21:19:28.797
- **官方描述（原文）**：Apple iOS, iPadOS, watchOS, and tvOS contain a memory corruption vulnerability that could allow a malicious application to execute arbitrary code with kernel privileges. Apple identifies the affected component as IOSurfaceAccelerator.

### 19. CVE-2025-54249｜Adobe / Experience Manager
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：0.02248 / percentile=0.83772
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2025-09-09T17:15:58.663 / 2026-12-16T21:19:31.870
- **官方描述（原文）**：Adobe Experience Manager contains a server-side request forgery vulnerability that could allow a low-privileged attacker to manipulate server-side requests, bypass security controls, and obtain unauthorized read access

### 20. CVE-2025-4576｜Liferay / Portal and DXP
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00648 / percentile=0.52672
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2025-08-08T16:15:27.463 / 2026-12-16T21:19:31.687
- **官方描述（原文）**：Liferay Portal and Liferay DXP contain a reflected cross-site scripting vulnerability in the blogs component that could allow an unauthenticated remote attacker to inject JavaScript into a blog entry’s cover image caption. The script could execute in a user’s browser.

### 21. CVE-2025-4388｜Liferay / Portal and DXP
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.03895 / percentile=0.90748
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2025-05-06T18:15:39.000 / 2026-12-16T21:19:31.510
- **官方描述（原文）**：Liferay Portal and Liferay DXP contain a reflected cross-site scripting vulnerability in the Marketplace App Manager component that could allow an unauthenticated remote attacker to inject JavaScript that executes in a user’s browser.

### 22. CVE-2024-25608｜Liferay / Portal and DXP
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 6.1 (MEDIUM)
- **EPSS**：0.00968 / percentile=0.635
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2024-02-20T10:15:08.530 / 2026-12-16T21:19:30.000
- **官方描述（原文）**：Liferay Portal and Liferay DXP contain an open redirect vulnerability that could allow a remote attacker to bypass redirect validation and send users to an arbitrary external URL.

### 23. CVE-2026-142119｜ONLYOFFICE / Workspace
- **Delta event**：EPSS_INCREASED (from=0.05861; to=0.26456)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.26456 / percentile=0.9809
- **CISA KEV**：listed=true / date_added=2026-12-15 / due_date=2026-12-18
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-07T09:18:45.063 / 2026-12-16T05:18:49.803
- **官方描述（原文）**：ONLYOFFICE Workspace contains an insufficient verification of data authenticity vulnerability in Linux deployments running on Mono. The affected authentication page does not validate the integrity of ViewState data, allowing an unauthenticated remote attacker to execute arbitrary commands with the privileges of the ONLYOFFICE service account.

### 24. CVE-2026-140097｜Vite / Vite
- **Delta event**：EPSS_INCREASED (from=0.04779; to=0.56382)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.56382 / percentile=0.99093
- **CISA KEV**：listed=true / date_added=2026-12-11 / due_date=2026-12-14
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-30T23:17:24.230 / 2026-12-14T14:52:23.253
- **官方描述（原文）**：Vite contains an improper encoding or escaping of output vulnerability that allows an unauthenticated remote attacker to inject code through crafted module identifiers. Successful exploitation can result in arbitrary code execution.

### 25. CVE-2026-123903｜Broadcom / VMware vCenter Server
- **Delta event**：EPSS_INCREASED (from=0.20709; to=0.8524)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.8524 / percentile=0.9972
- **CISA KEV**：listed=true / date_added=2026-12-15 / due_date=2026-12-18
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-26T11:17:00.283 / 2026-12-16T05:18:45.507
- **官方描述（原文）**：Broadcom VMware vCenter Server contains an improper authentication vulnerability in VMware Directory Service (vmdir). An unauthenticated remote attacker with network access to the affected service can bypass authentication and perform unauthorized privileged directory operations, potentially allowing administrator account creation and access to sensitive vCenter SSO information.

### 26. CVE-2026-73691｜ICT Innovations / ICTBroadcast
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T15:18:11.343)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T15:18:11.343 / 2026-12-16T22:22:32.310
- **官方描述（原文）**：ICTBroadcast before 7.3.01 contains an OS command injection vulnerability that allows authenticated administrators to execute arbitrary operating system commands. The campaign_id parameter of the campaign log viewer in log.php (action campaign_view) is placed without sanitization into a shell_exec() command, and the command output is reflected in the response. Similar unsanitized request values, including target_group and contact_group_id, reach shell commands in contact.php, contact_group.php and document.php. Attackers can execute commands as the asterisk service user and escalate to root through the passwordless sudo entry the product ships.

### 27. CVE-2026-154484｜SigNoz / signoz
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:29.390)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.4 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:29.390 / 2026-12-16T21:22:29.573
- **官方描述（原文）**：SigNoz from 0.52.0 before 0.154.1 contains a ClickHouse sql injection vulnerability that allows authenticated Viewer users to inject SQL through variables sent to legacy /api/v1/messaging-queues/kafka endpoints. Attackers can place single quotes in topic, partition, consumer_group, or service_name values to bypass filters, read reachable ClickHouse tables, and degrade ClickHouse performance.

### 28. CVE-2026-154202｜venomous-maker / Grav
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:20:16.530)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:20:16.530 / 2026-12-16T15:18:09.013
- **官方描述（原文）**：venomous-maker Grav before 1.19.3 contains an uncontrolled recursion vulnerability in XmlParser.element(), YamlParser.flow() and TomlParser.value() that recurse without depth limits. Attackers can submit deeply nested XML, YAML or TOML documents to exhaust the stack and terminate the entire HttpServer process.

### 29. CVE-2026-154146｜未確認 / HestiaCP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:21.983)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:21.983 / 2026-12-16T22:22:21.503
- **官方描述（原文）**：A vulnerability was determined in HestiaCP up to 1.10.5. This issue affects the function add_web_config of the file func/domain.sh. This manipulation of the argument v-custom-doc-folder causes os command injection. The attack is possible to be carried out remotely. The exploit has been publicly disclosed and may be utilized. Upgrading to version 1.10.6 is capable of addressing this issue. Patch name: 0f589cc2496bd3bdd85d2d473993e6a636cea6bb. It is advisable to upgrade the affected component.

### 30. CVE-2026-154139｜Tenda / AC6
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T18:19:16.427)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T18:19:16.427 / 2026-12-16T21:22:21.270
- **官方描述（原文）**：A vulnerability was identified in Tenda AC6 15.03.05.16. The impacted element is the function R7WebsSecurityHandler of the file /goform/ate of the component ATE Service. The manipulation leads to os command injection. The exploit is publicly available and might be used.

### 31. CVE-2026-153404｜TOTOLINK / EX200
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:20:09.870)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:20:09.870 / 2026-12-16T17:17:57.960
- **官方描述（原文）**：A vulnerability was found in TOTOLINK EX200 5.2.3c.7200_B20190524. This impacts the function get_action of the file /bin/cste_sub. Performing a manipulation results in stack-based buffer overflow. The attack can be initiated remotely. The exploit has been made public and could be used.

### 32. CVE-2026-153403｜TOTOLINK / EX200
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:20:09.567)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:20:09.567 / 2026-12-16T15:18:04.393
- **官方描述（原文）**：A vulnerability has been found in TOTOLINK EX200 V5.2.3c.7200_B20190524. This affects the function strcpy of the file cstecgi.cgi. Such manipulation of the argument postapIpAddr leads to buffer overflow. It is possible to launch the attack remotely. The exploit has been disclosed to the public and may be used.

### 33. CVE-2026-153402｜TOTOLINK / EX200
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T12:18:31.943)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T12:18:31.943 / 2026-12-16T22:22:20.740
- **官方描述（原文）**：A flaw has been found in TOTOLINK EX200 5.2.3c.7200_B20190524. The impacted element is the function Form_Login of the file /bin/lighttpd of the component Management Service. This manipulation of the argument flag causes stack-based buffer overflow. It is possible to initiate the attack remotely. The exploit has been published and may be used.

### 34. CVE-2026-152984｜markmini1234 / ARTEX-Ultra
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:20:09.013)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:20:09.013 / 2026-12-16T15:18:03.770
- **官方描述（原文）**：ARTEX-Ultra through commit e71b3b3 contains an indirect prompt injection vulnerability that allows remote attackers to execute shell commands by bypassing the untrusted-content check in Guard.postToolUse. Attackers controlling a fetched website can embed instructions that evade ScanContent's six fixed regexes, steering Bash, Monitor or custom command tool calls without human approval.

### 35. CVE-2026-88821｜Eclipse Foundation / Eclipse GlassFish
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T17:17:59.187)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T17:17:59.187 / 2026-12-16T17:17:59.187
- **官方描述（原文）**：In Eclipse Grizzly Memcached versions before 1.4.1, the client deserializes cache values whose flags mark them as Java objects using ObjectInputStream without any ObjectInputFilter. A party that can write to the memcached server, control a memcached node, or tamper with the plaintext memcached traffic can return a crafted value in response to a get request and trigger arbitrary Java deserialization in the application JVM, which can lead to remote code execution when a suitable gadget chain is on the classpath, or to denial of service.

### 36. CVE-2026-86568｜Microchip / eCos
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T17:17:59.047)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T17:17:59.047 / 2026-12-16T17:17:59.047
- **官方描述（原文）**：A vulnerability in Microchip eCos, Microchip VSC6810 CEServices, Microchip VSC6812 WebStaX, Microchip VSC6813 SMBStaX, and Microchip VSC6815 IStaX allows Query System for Information. This issue affects eCos: through 3.66; VSC6810 CEServices: before 2026.09; VSC6812 WebStaX: before 2026.09; VSC6813 SMBStaX: before 2026.09; VSC6815 IStaX: before 2026.09.

### 37. CVE-2026-73689｜ICT Innovations / ICTBroadcast
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T15:18:10.960)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T15:18:10.960 / 2026-12-16T15:18:10.960
- **官方描述（原文）**：ICTBroadcast before 7.3.01 contains an unauthenticated SQL injection vulnerability in the response.php delivery and inbound webhook that allows remote attackers to read and modify the application database. The webhook requires no authentication and is protected only by an MD5 token computed from request-supplied values, which an attacker can forge. The sid (spool_id) parameter is then concatenated without sanitization into SQL queries against the spool table, and the endpoint's OK or Failed response acts as a boolean oracle. Attackers can extract operator and administrator credentials, gateway and SIP secrets, call records and contact lists.

### 38. CVE-2026-28706｜econolite / Econolite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:31.093)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:31.093 / 2026-12-16T21:22:31.093
- **官方描述（原文）**：An unsafe default password exists for the Linux root user of Econolite Cobalt 03.02.20. Successful recovery of `/etc/shadow` enables an attacker to crack the cryptographically weak password hash to the root account, shared across devices. An attacker can authenticate with default credentials to trigger this vulnerability.

### 39. CVE-2026-154632｜Red Hat / Red Hat 3scale API Management Platform 2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T22:22:28.163)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T22:22:28.163 / 2026-12-16T22:22:28.340
- **官方描述（原文）**：Source review identified potential credential disclosure in 3scale Operator. Tenant-controlled resource references can make the operator read credentials from another namespace and send them to a tenant-selected endpoint, including through Tenant master credential configuration. Other audit paths involve restore ServiceAccounts with Secret and Pod-exec permissions, backup references and workload images. Consequences depend on the referenced credentials and the operator's effective access.

### 40. CVE-2026-154162｜hessu / aprsc
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:20:11.263)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:20:11.263 / 2026-12-16T14:20:11.263
- **官方描述（原文）**：aprsc 2.0.20 before 3.0.2 contains a heap-based out-of-bounds write in filter_parse_one_callsignset() that allows unauthenticated attackers to corrupt memory via extended callsign-set filters. Attackers can send one login line to port 14580 with a long callsign-set filter followed by short same-type filters, crashing the server and corrupting filter list pointers.

### 41. CVE-2026-154161｜Valve / Source SDK 2013
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:20:11.073)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:20:11.073 / 2026-12-16T15:18:07.193
- **官方描述（原文）**：Valve Source SDK 2013 before commit f7095e3 contains an incorrect authorization vulnerability in the CC_Ent_Create handler that lets unprivileged players apply arbitrary keyvalues to spawned entities. On servers with sv_cheats 1, attackers can create a logic_auto entity whose OnMapSpawn output runs VScript to spawn point_servercommand, set rcon_password, and take over the server console.

### 42. CVE-2026-154160｜D-Link / DIR-615
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T23:17:49.007)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T23:17:49.007 / 2026-12-16T23:17:49.233
- **官方描述（原文）**：A vulnerability was identified in D-Link DIR-615 5.11RU. This vulnerability affects the function FUN_0042cf54 of the file /sbin/httpd of the component HTTP Request Handler. The manipulation of the argument SOAPAction leads to buffer overflow. The attack is possible to be carried out remotely. The exploit is publicly available and might be used.

### 43. CVE-2026-153406｜TOTOLINK / EX200
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T15:18:04.607)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T15:18:04.607 / 2026-12-16T15:18:04.833
- **官方描述（原文）**：A vulnerability was identified in TOTOLINK EX200 5.2.3c.7200_B20190524. Affected by this vulnerability is the function setPasswordCfg of the file /tmp/loginAuth of the component Page Authentication. The manipulation of the argument admpass/oldadmpass leads to improper access controls. The attack may be initiated remotely. The exploit is publicly available and might be used.

### 44. CVE-2026-153405｜Tenda / AC18
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:20:10.170)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:20:10.170 / 2026-12-16T14:20:10.470
- **官方描述（原文）**：A vulnerability was determined in Tenda AC18 15.03.05.19. Affected is the function tpi_set_user_policy of the component netctrl. Executing a manipulation can lead to os command injection. The attack can be launched remotely. The exploit has been publicly disclosed and may be utilized.

### 45. CVE-2026-153354｜Wikimedia Foundation / MediaWiki - ExternalData Extension
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:20.380)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:20.380 / 2026-12-16T21:37:00.313
- **官方描述（原文）**：Improper Control of Generation of Code ('Code Injection') vulnerability in Wikimedia Foundation MediaWiki - ExternalData Extension. This vulnerability is associated with program files includes/EDParsesParams.php. This issue affects MediaWiki - ExternalData Extension: before commit 85bb4a561936.

### 46. CVE-2026-152186｜oban-bg / oban_web
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:20:06.433)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:20:06.433 / 2026-12-16T21:22:09.187
- **官方描述（原文）**：Use of Hard-coded Cryptographic Key vulnerability in oban-bg oban_web (the standalone ghcr.io/oban-bg/oban-dash image) allows an unauthenticated attacker to take full control of the dashboard via a forged LiveView session. The standalone app under standalone/ sets a constant secret_key_base in standalone/config/runtime.exs and a constant LiveView signing salt, so every copy of the image signs and accepts the same session tokens. The /live socket is mounted on ObanDash.Endpoint, outside the router pipeline that runs ObanDash.BasicAuth, and the dashboard's access level travels in the signed session. An attacker who runs the public image, copies the session token from their own dashboard and joins the victim's /live socket with it gets full access, whatever BASIC_AUTH_USER, BASIC_AUTH_PASS and OBAN_READ_ONLY say. They can read all job args and cancel, retry or delete the connected application's jobs. Applications that mount the oban_web dashboard in their own endpoint, with their own secret, are not exposed. This issue affects oban_web: from 2.11.8 before 2.13.4.

### 47. CVE-2026-151754｜Barracuda Networks / Email Security Gateway (ESG)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:07.210)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:07.210 / 2026-12-16T21:22:07.210
- **官方描述（原文）**：Improper neutralization of special elements used in an OS command in a mail log-related web endpoint in Barracuda Email Security Gateway builds before 9.4.0.033 allows unauthenticated remote attackers to execute operating-system commands with the privileges of the web service via causing crafted mail metadata to appear in a log processed by this endpoint. Exploitation requires the crafted log entry to be accepted and processed.

### 48. CVE-2026-151314｜Wikimedia Foundation / MediaWiki - ExternalData Extension
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:01.653)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:01.653 / 2026-12-16T21:37:00.313
- **官方描述（原文）**：Improper Access Control vulnerability in Wikimedia Foundation MediaWiki - ExternalData Extension. This vulnerability is associated with program files i18n/en.json, i18n/qqq.json, includes/parsers/EDParserArchive.php. This issue affects MediaWiki - ExternalData Extension: before commit f3cd4d513d0f.

### 49. CVE-2026-149931｜Amazon / KiroCrew
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:21:42.017)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:21:42.017 / 2026-12-16T21:21:42.017
- **官方描述（原文）**：Incomplete list of disallowed inputs in the workflow script sandbox in Kiro Crew before 0.8.0 might allow a remote unauthenticated actor to run arbitrary commands as the account running the Kiro Crew gateway, outside the agent sandbox, via crafted content. To remediate this issue, users should upgrade to Kiro Crew version 0.8.0 or later, then rotate the dashboard token signing key and any credentials accessible to the account running the gateway.

### 50. CVE-2026-149818｜Google / gRPC Python (grpcio)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T18:18:52.200)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T18:18:52.200 / 2026-12-16T21:21:41.677
- **官方描述（原文）**：A use after free and an uncaught exception in the AsyncIO server (grpc.aio) of gRPC Python (grpcio) allow a remote attacker who can connect to the server to cause a denial of service and, on servers with registered methods, memory corruption that can lead to remote code execution, via an HTTP/2 request whose :path header (the method name) is not valid UTF-8. The request is processed before server interceptors and handlers run, including any authentication they perform. Turning the memory corruption into code execution also requires other RPCs that the attacker has open on the same server.

### 51. CVE-2026-149334｜joomboost.com / JoomCRM extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-17T00:18:41.343)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T00:18:41.343 / 2026-12-17T00:18:41.343
- **官方描述（原文）**：Joomla Extension - joomboost.com - SQL injection in lead notifier in JoomCRM extension 1.0.0-6.4.9 - The lead notifier used form field values in SQL statements.

### 52. CVE-2026-149330｜vi-solutions / Visforms extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T23:17:47.290)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T23:17:47.290 / 2026-12-16T23:17:47.407
- **官方描述（原文）**：Joomla Extension - vi-solutions - Unauthenticated SQL injection in reload task through input placeholders in Visforms extension 1.0.0-5.6.6, 6.0.0-6.2.3, 6.3.0-6.3.0 - The fix for CVE-2026-129402 was incomplete: escaped values of input placeholders in SQL field statements were inserted as regular expression replacement text, which could revert the escaping and allowed unauthenticated attackers to inject SQL through the public reload task.

### 53. CVE-2026-149327｜hikashop.com / HikaShop extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T23:17:46.880)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T23:17:46.880 / 2026-12-16T23:17:46.880
- **官方描述（原文）**：Joomla Extension - hikashop.com - Payment notification bypass through debug output in CardSave payment plugin in HikaShop extension < 6.8.5 - With the debug option enabled, the CardSave payment plugin returned the order data, the merchant password and the expected hash in the response to rejected payment notifications, allowing unauthenticated attackers to forge a valid notification and mark orders as paid.

### 54. CVE-2026-146805｜tzportfolio.com / TZ Portfolio+ extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T23:17:46.150)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T23:17:46.150 / 2026-12-16T23:17:46.150
- **官方描述（原文）**：Joomla Extension - tzportfolio.com - Unauthenticated SQL injection in portfolio view in TZ Portfolio+ extension 2.2.5-2.7.3 - The shownIds request value was used in an SQL query of the portfolio view without integer casting.

### 55. CVE-2026-146801｜tzportfolio.com / TZ Portfolio extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T22:22:11.570)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T22:22:11.570 / 2026-12-16T22:22:11.570
- **官方描述（原文）**：Joomla Extension - tzportfolio.com - Unauthenticated SQL injection in portfolio and search views in TZ Portfolio extension 4.0.0-4.1.2 - The shownIds, igCatId and igTagId request values and the keys of the fields request array were used in SQL queries of the portfolio and search views without integer casting.

### 56. CVE-2026-145683｜未確認 / PgBouncer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T15:17:57.960)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T15:17:57.960 / 2026-12-16T21:21:35.157
- **官方描述（原文）**：In transaction and statement pooling mode, PgBouncer before 1.26.2 can release a server connection back to the pool while its client is still forwarding a packet to it. The rest of that packet is then sent to whichever server connection next reuses the same slot, including one in another pool authenticated as a different user. An authenticated client can use this to execute SQL as another user, in another database.

### 57. CVE-2026-145680｜未確認 / PgBouncer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T15:17:57.477)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T15:17:57.477 / 2026-12-16T21:21:34.710
- **官方描述（原文）**：PgBouncer before 1.26.2 accepts a SCRAM login with an empty password for users whose stored password is empty. This includes users listed in auth_file without a password, users removed from auth_file followed by a reload, and, when auth_user is set, password-less entries such as the built-in pgbouncer user for which auth_query returns no row. An unauthenticated remote attacker can log in as such a user.

### 58. CVE-2026-145679｜未確認 / PgBouncer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T15:17:57.317)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T15:17:57.317 / 2026-12-16T21:21:34.570
- **官方描述（原文）**：In PgBouncer 1.25.0 through 1.26.1, with auth_type = hba and an HBA file containing ldap rules for non-replication connections, the wrong HBA rule is checked for replication connections. An unauthenticated remote attacker can use this to log in as any user that has no entry in auth_file.

### 59. CVE-2026-145678｜未確認 / PgBouncer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T15:17:57.127)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T15:17:57.127 / 2026-12-16T21:21:34.437
- **官方描述（原文）**：In PgBouncer 1.6.0 through 1.26.1, when auth_query returns a NULL password for a user, the string "md5" is stored as that user's password and accepted as valid. With the default auth_query, this applies to roles whose password has expired; with any auth_query, to roles without a password. An unauthenticated remote attacker who knows the name of such a role can log in as that role. This defeats the fix for CVE-2025-2291.

### 60. CVE-2026-142108｜M-Files Corporation / M-Files Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T15:17:56.530)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T15:17:56.530 / 2026-12-16T21:21:30.237
- **官方描述（原文）**：Improper certificate validation in the LDAP authentication of M-Files Server before versions 26.12.18044.8, 26.8 LTS SR2, 26.2 LTS SR3, 25.8 LTS SR6 allows an attacker in a privileged network position to capture user credentials.

### 61. CVE-2026-140986｜Eclipse Foundation / Eclipse GlassFish
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T17:17:55.337)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T17:17:55.337 / 2026-12-16T17:17:55.337
- **官方描述（原文）**：In Eclipse Grizzly versions before 5.0.4, the HTTP/2 implementation does not decode the rest of a request header block after rejecting one of its fields with a stream error (for example, a header value containing a horizontal tab, which RFC 9113 allows), nor certain header blocks it does not process (for example, blocks for unknown streams or streams ignored after GOAWAY, and blocks over the maximum header list size). The connection stays open while the HPACK dynamic table falls out of sync with the peer's encoder. When Grizzly runs behind a reverse proxy that multiplexes requests from several clients onto one upstream HTTP/2 connection, later requests can be decoded with header fields that belong to other clients' requests. An attacker can use this to have their request processed with another client's headers, such as authorization headers or cookies, and so bypass authentication.

### 62. CVE-2026-124849｜trustedfirmware.org / TrustedFirmware-M
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T12:18:19.550)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T12:18:19.550 / 2026-12-16T12:18:19.550
- **官方描述（原文）**：Trusted Firmware-M (TF-M) contains an incorrect Image Signal Processor (ISP) security configuration in the Arm Corstone-320 platform implementation. TF-M grants Non-secure software access to the Mali-C55 ISP control registers but does not configure the ISP memory master to issue Non-secure transactions. Consequently, a Non-secure application can use the ISP to write to Secure memory, bypassing the intended TrustZone isolation boundary. Successful exploitation can result in privileged Secure code execution, compromising the confidentiality, integrity and availability of Secure services.

### 63. CVE-2026-122034｜Kong Inc. / Kong Mesh
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T16:18:51.540)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T16:18:51.540 / 2026-12-16T21:21:10.893
- **官方描述（原文）**：Server-side request forgery in the dataplane Envoy admin inspection of Kong Mesh allows a party that controls a connected dataplane to obtain the control plane's bootstrap administrator token.

### 64. CVE-2026-122002｜Kong Inc. / Kong Mesh
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T16:18:51.190)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T16:18:51.190 / 2026-12-16T21:21:10.790
- **官方描述（原文）**：Missing authorization in the global control plane of Kong Mesh allows a client that can open a KDS connection to install an API token signing key and issue administrator tokens for that control plane.

### 65. CVE-2026-121878｜Siemens / SICAM FSI Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:19:59.600)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:19:59.600 / 2026-12-16T21:21:10.647
- **官方描述（原文）**：A vulnerability has been identified in SICAM FSI Manager (All versions < V1.5.0). Hard-Coded Credentials Authentication Bypass which could allow an unauthenticated remote attacker to execute arbitrary code

### 66. CVE-2026-94469｜ChurchCRM / CRM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:54.577)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:54.577 / 2026-12-16T21:22:54.577
- **官方描述（原文）**：ChurchCRM is an open-source church management system. Prior to version 7.4.3, ChurchCRM's dashboard renders a stored family address from the API into an unescaped HTML attribute in the Recently Added or Recently Updated Families widget. A user with record add or edit permission, or an unauthenticated user where self-registration is enabled, can cause script to run in the session of a signed-in user who views the dashboard while that family is listed. Version 7.4.3 is listed as patched.

### 67. CVE-2026-94464｜ChurchCRM / CRM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T17:17:59.337)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T17:17:59.337 / 2026-12-16T21:22:54.343
- **官方描述（原文）**：ChurchCRM is an open-source church management system. Prior to version 7.4.3, ChurchCRM's Donated Item Editor places a stored item name into an HTML attribute without context-appropriate encoding. A finance-enabled user can save a name that runs script in another finance-enabled user's session when that user reopens the item for editing. Version 7.4.3 is listed as patched.

### 68. CVE-2026-74231｜Themeum / WP Mega Menu
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:46.030)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:46.030 / 2026-12-16T21:22:46.030
- **官方描述（原文）**：Themeum WP Mega Menu plugin for WordPress versions 1.4.2 and prior contains a missing authorization vulnerability in multiple AJAX handlers, including save_item_panel_column, wpmm_add_widget_to_item, wpmm_reorder_items, wpmm_reorder_row, and wpmm_reorder_col, that perform neither a capability check nor a nonce check. Authenticated attackers with Subscriber-level access can modify the wpmm_layout post meta of arbitrary posts and create arbitrary widget options, corrupting the site's menu configuration, and because no nonce is verified the same requests can be forged against a logged-in administrator.

### 69. CVE-2026-63321｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:40.700)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:40.700 / 2026-12-16T21:22:40.880
- **官方描述（原文）**：A flaw was found in QEMU's virtio-net RSC receive path. The length check uses host_hdr_len but the subsequent Ethernet header dereference uses guest_hdr_len. When RSC is enabled with a network backend that supplies raw Ethernet frames, a short frame can pass the length check but cause an out-of-bounds read at the guest header offset.

### 70. CVE-2026-58582｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:39.443)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:39.443 / 2026-12-16T22:22:29.983
- **官方描述（原文）**：A flaw was found in QEMU's uefi-vars device. The print_policy_entry() debug function uses an unbounded while loop to print a variable policy name, but policy names are explicitly allowed to be non-NUL-terminated. A registered policy with a non-NUL-terminated name causes a heap out-of-bounds read during subsequent variable operations.

### 71. CVE-2026-18494｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:30.360)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:30.360 / 2026-12-16T21:22:30.540
- **官方描述（原文）**：A flaw was found in QEMU's sPAPR watchdog implementation. The H_WATCHDOG hypercall accepts watchdogNumber 0, which causes an array index underflow when computing &spapr->wds[watchdogNumber - 1], resulting in out-of-bounds memory access.

### 72. CVE-2026-16271｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:29.970)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:29.970 / 2026-12-16T22:22:28.637
- **官方描述（原文）**：A flaw was found in QEMU's QXL display device. The CREATE_PRIMARY surface creation path does not validate that the guest-controlled stride is at least width * bytes_per_pixel. A stride smaller than expected causes the display refresh to read past the allocated QXL RAM region.

### 73. CVE-2026-154430｜reactiveui / Refit
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:28.100)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:28.100 / 2026-12-16T22:22:27.113
- **官方描述（原文）**：Refit before 18.2.1 and Refit.Reflection 14.0.0-beta.1 before 18.2.1 contain a path traversal vulnerability because route parameter values escaped with Uri.EscapeDataString keep '.' and '..' dot segments. Attackers controlling route or catch-all {**path} parameter values can retarget requests to other paths on the same host, reaching unintended API endpoints with the client's credentials and headers.

### 74. CVE-2026-154348｜blueprintue / blueprintue-self-hosted-edition
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T18:19:19.133)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T18:19:19.133 / 2026-12-16T21:22:26.167
- **官方描述（原文）**：blueprintUE Self-Hosted Edition 1.0.0 before 4.3.13 contains a stored CSS injection vulnerability in Pin.prototype.convertColorToRgbaCssFromValue() in render.js that copies LinearColor alpha values unvalidated into inline rgba() styles. Unauthenticated attackers can craft a blueprint Pin DefaultValue appending background-image:url() declarations, causing visitors' browsers to contact attacker servers and disclose IP addresses and request metadata.

### 75. CVE-2026-154201｜venomous-maker / Grav
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:20:16.333)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:20:16.333 / 2026-12-16T15:18:08.810
- **官方描述（原文）**：venomous-maker Grav before 1.19.3 contains a cross-site scripting vulnerability in MarkdownRenderer.url() in lib/text/markdown.grav, which strips only spaces and tabs before blocklist checks. Attackers submitting Markdown rendered by Markdown.toHtml() in safe mode can prefix a javascript: link target with a C0 control character to execute script in victims' browsers on click.

### 76. CVE-2026-154179｜getrebuild / rebuild
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:20:14.747)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:20:14.747 / 2026-12-16T15:18:08.400
- **官方描述（原文）**：REBUILD through 4.5.7 contains an authorization bypass vulnerability in ModelExtrasController record-meta, record-history and record-last-modified handlers that skip role-based query filtering and read privilege checks. Authenticated low-privileged users can supply record ids outside their data scope to read owners, departments, sharing users, revision history and modification times.

### 77. CVE-2026-154178｜feincms / feincms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:20:14.567)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:20:14.567 / 2026-12-16T15:18:08.180
- **官方描述（原文）**：FeinCMS before 26.12.1 contains a missing authorization vulnerability in the assign_category and save_as_zipfile media library admin actions, which declare no allowed permissions. Authenticated staff users with only the medialibrary.view_mediafile permission can submit these actions to add media files to categories and trigger zip exports.

### 78. CVE-2026-154174｜CursorTouch / Windows-MCP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T14:20:13.793)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T14:20:13.793 / 2026-12-16T15:18:07.973
- **官方描述（原文）**：Windows-MCP 0.7.5 before 0.8.7 contains a time-of-check time-of-use race condition in the Scrape tool SSRF protection, allowing DNS rebinding to bypass address validation. Attackers controlling DNS can return a public address to validate_url() and a loopback or internal address to requests.get(), fetching internal services and returning responses.

### 79. CVE-2026-154152｜SourceCodester / Document Tracking System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:23.283)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:23.283 / 2026-12-16T21:22:23.507
- **官方描述（原文）**：A vulnerability was detected in SourceCodester Document Tracking System 1.0. This impacts an unknown function of the file sample_data.php. The manipulation results in active debug code. The attack can be launched remotely. The exploit is now public and may be used.

### 80. CVE-2026-154151｜SourceCodester / Expense Tracker
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:23.010)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:23.010 / 2026-12-16T22:22:21.983
- **官方描述（原文）**：A security vulnerability has been detected in SourceCodester Expense Tracker 1.0. This affects an unknown function of the file seed.php. The manipulation leads to missing authentication. The attack can be initiated remotely. The exploit has been disclosed publicly and may be used.

### 81. CVE-2026-154150｜itsourcecode / Electronic Judging System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:22.760)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:22.760 / 2026-12-16T22:22:21.763
- **官方描述（原文）**：A weakness has been identified in itsourcecode Electronic Judging System 1.0. The impacted element is an unknown function of the file db/cultural.sql. Executing a manipulation can lead to file and directory information exposure. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks.

### 82. CVE-2026-154020｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T18:19:15.653)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T18:19:15.653 / 2026-12-16T21:22:20.750
- **官方描述（原文）**：A flaw was found in the file-psd plugin in GIMP. When loading a crafted PSD, the quick-mask channel path can read and free an alpha channel name pointer outside the bounds of the alpha_names array. Opening such a file can crash the plug-in.

### 83. CVE-2026-123070｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T18:18:46.417)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T18:18:46.417 / 2026-12-16T21:21:15.317
- **官方描述（原文）**：A flaw was found in QEMU's KVM Xen event channel emulation. xen_physdev_eoi_pirq() and xen_physdev_query_pirq() access the PIRQ bitmap and array using a guest-controlled PIRQ number without first checking that it is within the allocated bounds, resulting in a heap out-of-bounds read.

### 84. CVE-2026-154149｜itsourcecode / Electronic Judging System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T21:22:22.493)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T21:22:22.493 / 2026-12-16T21:22:22.720
- **官方描述（原文）**：A security flaw has been discovered in itsourcecode Electronic Judging System 1.0. The affected element is an unknown function of the file session.php of the component Admin Back-Office Session Gate. Performing a manipulation results in missing authorization. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks.

### 85. CVE-2026-153594｜itsourcecode / Laundry Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T17:17:58.173)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T17:17:58.173 / 2026-12-16T22:22:21.237
- **官方描述（原文）**：A vulnerability has been found in itsourcecode Laundry Management System 1.0. This affects an unknown part of the file /navbar.php. The manipulation of the argument page leads to cross site scripting. The attack is possible to be carried out remotely. The exploit has been disclosed to the public and may be used.

### 86. CVE-2026-153409｜itsourcecode / Sales and Inventory System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T15:18:05.330)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T15:18:05.330 / 2026-12-16T15:18:06.977
- **官方描述（原文）**：A weakness has been identified in itsourcecode Sales and Inventory System 1.0. This affects an unknown part of the file /pages/inv_del.php. This manipulation of the argument ID causes sql injection. Remote exploitation of the attack is possible. The exploit has been made available to the public and could be used for attacks. The project was informed of the problem early through an issue report but has not responded yet.

### 87. CVE-2026-153408｜itsourcecode / Sales and Inventory System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T15:18:04.877)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T15:18:04.877 / 2026-12-16T22:22:20.983
- **官方描述（原文）**：A security flaw has been discovered in itsourcecode Sales and Inventory System 1.0. Affected by this issue is some unknown functionality of the file /pages/emp_transac.php. The manipulation of the argument firstname results in sql injection. The attack may be launched remotely. The exploit has been released to the public and may be used for attacks. The project was informed of the problem early through an issue report but has not responded yet.

### 88. CVE-2026-153401｜oritera / Cairn
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T12:18:31.683)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.8 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T12:18:31.683 / 2026-12-16T14:20:09.347
- **官方描述（原文）**：A vulnerability was detected in oritera Cairn 0.1.0/0.2.0/0.2.1. The affected element is an unknown function of the file cairn/src/cairn/dispatcher/runtime/containers.py. The manipulation results in improper authorization. The attack needs to be approached locally. The exploit is now public and may be used. The project was informed of the problem early through an issue report but has not responded yet.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-86934｜Claris / FileMaker Server
- **Title**：Claris FileMaker Server Authorization Bypass Through User-Controlled Key Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00315 / percentile=0.261
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Claris FileMaker Server contains an authorization bypass vulnerability that could allow a request containing an extended privilege header to bypass the disabled Custom Web Publishing with XML setting and access the XML Web Publishing interface.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-58073｜Veeam / Service Provider Console
- **Title**：Veeam Service Provider Console Authentication Bypass Using an Alternate Path or Channel Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：0.00317 / percentile=0.26279
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Veeam Service Provider Console contains an authentication bypass using an alternate path or channel vulnerability that could allow an unauthenticated attacker to impersonate a managed agent and obtain that agent’s credentials.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-58072｜Veeam / Service Provider Console
- **Title**：Veeam Service Provider Console Path Traversal Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.00474 / percentile=0.42537
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Veeam Service Provider Console contains a path traversal vulnerability that could allow an attacker to write arbitrary files to the management server, potentially resulting in remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-145705｜Microsoft / Windows
- **Title**：Microsoft Windows Out-of-bounds Read Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)、DELTA_EXPLOIT_ESCALATION(+15)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.76908 / percentile=0.99562
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft Windows contains an out-of-bounds read vulnerability in HTTP.sys that allows an unauthenticated remote attacker to disclose sensitive memory by sending crafted HTTP requests.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-142383｜Fortinet / FortiWeb
- **Title**：Fortinet FortiWeb Path Traversal Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.02469 / percentile=0.85287
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Fortinet FortiWeb contains a path traversal vulnerability in the GUI that may allow an unauthenticated remote attacker to bypass authentication and execute requests as an administrator.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-131524｜Cisco / Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software
- **Title**：Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software Heap-based Buffer Overflow Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Cisco Secure Firewall ASA Software and Secure Firewall FTD Software contain a heap-based buffer overflow vulnerability that could allow an unauthenticated, remote attacker to execute arbitrary code on an affected device.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 7. CVE-2026-120017｜SAP / NetWeaver AS ABAP and ABAP Platform
- **Title**：SAP NetWeaver AS ABAP and ABAP Platform Improper Verification of Cryptographic Signature Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.0044 / percentile=0.39881
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：SAP NetWeaver AS ABAP and ABAP Platform contain an improper verification of cryptographic signature vulnerability that, under certain configurations, could allow an unauthenticated attacker to bypass authentication and impersonate users, including privileged accounts. Successful exploitation could result in full system compromise, potentially affecting connected systems.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 8. CVE-2025-46337｜ADOdb / ADOdb
- **Title**：ADOdb SQL Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.00771 / percentile=0.57396
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：ADOdb contains an SQL injection vulnerability that could allow an attacker to execute arbitrary SQL statements when an application connects to a PostgreSQL database and passes user-supplied data to the affected pg_insert_id() method.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 9. CVE-2025-4123｜Grafana / Grafana
- **Title**：Grafana Cross-Site Scripting and Open Redirect Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 6.1 (MEDIUM)
- **EPSS**：0.97396 / percentile=0.99898
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Grafana contains a cross-site scripting involving client-side path traversal and an open redirect vulnerability where an attacker could redirect a user to a site hosting a malicious frontend plugin, resulting in arbitrary JavaScript execution in the user’s browser. If the Grafana Image Renderer plugin is installed, the open redirect could also enable server-side request forgery and unauthorized reading of resources.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 10. CVE-2025-29927｜Vercel / Next.js
- **Title**：Vercel Next.js Improper Authorization Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.99225 / percentile=0.99937
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**："Vercel Next.js contains an improper authorization vulnerability that could allow an attacker to bypass authorization checks when an application relies on Next.js middleware to enforce them. This could allow unauthorized access to protected application resources.
- **CISA Required Action（原文）**：Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


### 其他 P1

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2024-38474 | P1 / 100 | Apache / HTTP Server | v3.1 9.8 (CRITICAL) | 0.02456 / percentile=0.85204 | listed=true / date_added=2026-12-16 / due_date=2026-12-19 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2024-3157 | P1 / 100 | Google / Chromium | v3.1 9.6 (CRITICAL) | 0.00857 / percentile=0.60125 | listed=true / date_added=2026-12-16 / due_date=2026-12-30 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2022-0342 | P1 / 100 | Zyxel / Multiple Firewalls | v3.1 9.8 (CRITICAL) | 0.94874 / percentile=0.99861 | listed=true / date_added=2026-12-16 / due_date=2026-12-19 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-41225 | P1 / 97 | F5 / BIG-IP | v4.0 8.6 (HIGH) | 0.00367 / percentile=0.32401 | listed=true / date_added=2026-12-16 / due_date=2026-12-19 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2024-37152 | P1 / 97 | Argo Project / Argo CD | v3.1 7.5 (HIGH) | 0.02348 / percentile=0.84501 | listed=true / date_added=2026-12-16 / due_date=2026-12-19 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2023-45648 | P1 / 97 | Apache / Tomcat | v3.1 5.3 (MEDIUM) | 0.05883 / percentile=0.93535 | listed=true / date_added=2026-12-16 / due_date=2026-12-19 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2022-32793 | P1 / 97 | Apple / Multiple Products | v3.1 7.5 (HIGH) | 0.0119 / percentile=0.69458 | listed=true / date_added=2026-12-16 / due_date=2026-12-19 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2022-26771 | P1 / 97 | Apple / Multiple Products | v3.1 7.8 (HIGH) | 0.01104 / percentile=0.6736 | listed=true / date_added=2026-12-16 / due_date=2026-12-19 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2025-54249 | P1 / 89 | Adobe / Experience Manager | v3.1 6.5 (MEDIUM) | 0.02248 / percentile=0.83772 | listed=true / date_added=2026-12-16 / due_date=2026-12-30 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2025-4576 | P1 / 89 | Liferay / Portal and DXP | v4.0 6.9 (MEDIUM) | 0.00648 / percentile=0.52672 | listed=true / date_added=2026-12-16 / due_date=2026-12-19 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2025-4388 | P1 / 89 | Liferay / Portal and DXP | v4.0 6.9 (MEDIUM) | 0.03895 / percentile=0.90748 | listed=true / date_added=2026-12-16 / due_date=2026-12-19 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2024-25608 | P1 / 89 | Liferay / Portal and DXP | v3.1 6.1 (MEDIUM) | 0.00968 / percentile=0.635 | listed=true / date_added=2026-12-16 / due_date=2026-12-30 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-142119 | P1 / 100 | ONLYOFFICE / Workspace | v3.1 9.8 (CRITICAL) | 0.26456 / percentile=0.9809 | listed=true / date_added=2026-12-15 / due_date=2026-12-18 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-140097 | P1 / 100 | Vite / Vite | v4.0 9.1 (CRITICAL) | 0.56382 / percentile=0.99093 | listed=true / date_added=2026-12-11 / due_date=2026-12-14 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-123903 | P1 / 100 | Broadcom / VMware vCenter Server | v3.1 9.8 (CRITICAL) | 0.8524 / percentile=0.9972 | listed=true / date_added=2026-12-15 / due_date=2026-12-18 | status=known_exploited / source=cisa_kev | Unknown |

## P2 / P3｜排程處理與監控

目前沒有 P2 / P3 項目。

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-73691 | WATCH / 30 | ICT Innovations / ICTBroadcast | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-154484 | WATCH / 30 | SigNoz / signoz | v4.0 8.4 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-154202 | WATCH / 30 | venomous-maker / Grav | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-154146 | WATCH / 30 | 未確認 / HestiaCP | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-154139 | WATCH / 30 | Tenda / AC6 | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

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

- Intelligence items：30；缺少 Vendor：1；缺少 Product：0；缺少 Title：5。
- EPSS 未確認：6；Exploitation status 未確認：0。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-17T06:47:05.812889+00:00`；Delta generated at：`2026-12-17T06:47:05.812889+00:00`。

---

## 可驗證資料來源

- **CVE-2026-86934** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86934) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86934) · [Vendor / Advisory (support.claris.com)](https://support.claris.com/s/answerview?anum=000049217&language=en_US) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-58073** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58073) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-58073) · [Vendor / Advisory (veeam.com)](https://www.veeam.com/kb4893) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-58072** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58072) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-58072) · [Vendor / Advisory (veeam.com)](https://www.veeam.com/kb4893) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-145705** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145705) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145705) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-142383** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142383) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142383) · [Vendor / Advisory (fortiguard.com)](https://www.fortiguard.com/psirt/FG-IR-26-280) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-131524** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-131524) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (sec.cloudapps.cisco.com)](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-120017** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120017) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-120017) · [Vendor / Advisory (me.sap.com)](https://me.sap.com/notes/3849308) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2025-46337** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-46337) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-46337) · [Vendor / Advisory (github.com)](https://github.com/ADOdb/ADOdb/security/advisories/GHSA-8x27-jwjr-8545) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2025-4123** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-4123) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-4123) · [Vendor / Advisory (grafana.com)](https://grafana.com/security/security-advisories/cve-2025-4123/) · [Vendor / Advisory (grafana.com)](https://grafana.com/blog/2025/05/23/grafana-security-release-medium-and-high-severity-security-fixes-for-cve-2025-4123-and-cve-2025-3580/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2025-29927** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-29927) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-29927) · [Vendor / Advisory (github.com)](https://github.com/vercel/next.js/security/advisories/GHSA-f82v-jwr5-mffw) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2024-38474** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-38474) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2024-38474) · [Vendor / Advisory (httpd.apache.org)](https://httpd.apache.org/security/vulnerabilities_24.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2024-3157** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-3157) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2024-3157) · [Vendor / Advisory (chromereleases.googleblog.com)](https://chromereleases.googleblog.com/2024/04/stable-channel-update-for-desktop_10.html) · [Vendor / Advisory (issues.chromium.org)](https://issues.chromium.org/issues/331237485) · [Vendor / Advisory (lists.fedoraproject.org)](https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/5EW66LXDACTB5FCHLUPZOGD2KA2J62Q2/) · [Vendor / Advisory (lists.fedoraproject.org)](https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/EVEJEW7UCSUSK2J2FYQRZZPI74P2D3JP/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2022-0342** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2022-0342) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2022-0342) · [Vendor / Advisory (zyxel.com)](https://www.zyxel.com/support/Zyxel-security-advisory-for-authentication-bypass-vulnerability-of-firewalls.shtml) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-41225** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-41225) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-41225) · [Vendor / Advisory (my.f5.com)](https://my.f5.com/manage/s/article/K000160916) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2024-37152** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-37152) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2024-37152) · [Vendor / Advisory (github.com)](https://github.com/argoproj/argo-cd/security/advisories/GHSA-87p9-x75h-p4j2) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2023-45648** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2023-45648) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2023-45648) · [Vendor / Advisory (tomcat.apache.org)](https://tomcat.apache.org/security-9) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2022-32793** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2022-32793) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2022-32793) · [Vendor / Advisory (support.apple.com)](https://support.apple.com/en-us/HT213345) · [Vendor / Advisory (support.apple.com)](https://support.apple.com/en-us/HT213340) · [Vendor / Advisory (support.apple.com)](https://support.apple.com/en-us/HT213342) · [Vendor / Advisory (support.apple.com)](https://support.apple.com/en-us/HT213346) · [Vendor / Advisory (support.apple.com)](https://support.apple.com/kb/HT213446) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2022-26771** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2022-26771) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2022-26771) · [Vendor / Advisory (support.apple.com)](https://support.apple.com/en-us/HT213258) · [Vendor / Advisory (support.apple.com)](https://support.apple.com/en-us/HT213253) · [Vendor / Advisory (support.apple.com)](https://support.apple.com/en-us/HT213254) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2025-54249** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-54249) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-54249) · [Vendor / Advisory (helpx.adobe.com)](https://helpx.adobe.com/security/products/experience-manager/apsb25-90.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2025-4576** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-4576) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-4576) · [Vendor / Advisory (liferay.dev)](https://liferay.dev/portal/security/known-vulnerabilities/-/asset_publisher/jekt/content/CVE-2025-4576) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2025-4388** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-4388) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-4388) · [Vendor / Advisory (liferay.dev)](https://liferay.dev/portal/security/known-vulnerabilities/-/asset_publisher/jekt/content/CVE-2025-4388) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2024-25608** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-25608) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2024-25608) · [Vendor / Advisory (liferay.dev)](https://liferay.dev/portal/security/known-vulnerabilities/-/asset_publisher/jekt/content/cve-2024-25608) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-142119** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142119) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142119) · [Vendor / Advisory (onlyoffice.com)](https://www.onlyoffice.com/blog/2026/11/onlyoffice-workspace-12-9) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-140097** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140097) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140097) · [Vendor / Advisory (github.com)](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-123903** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123903) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-123903) · [Vendor / Advisory (support.broadcom.com)](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-73691** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-73691)
- **CVE-2026-154484** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154484)
- **CVE-2026-154202** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154202)
- **CVE-2026-154146** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154146)
- **CVE-2026-154139** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154139)
- **CVE-2026-153404** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153404)
- **CVE-2026-153403** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153403)
- **CVE-2026-153402** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153402)
- **CVE-2026-152984** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152984)
- **CVE-2026-88821** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-88821)
- **CVE-2026-86568** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86568)
- **CVE-2026-73689** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-73689)
- **CVE-2026-28706** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-28706)
- **CVE-2026-154632** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154632)
- **CVE-2026-154162** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154162)
- **CVE-2026-154161** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154161)
- **CVE-2026-154160** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154160)
- **CVE-2026-153406** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153406)
- **CVE-2026-153405** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153405)
- **CVE-2026-153354** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153354)
- **CVE-2026-152186** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152186)
- **CVE-2026-151754** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151754)
- **CVE-2026-151314** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151314)
- **CVE-2026-149931** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149931)
- **CVE-2026-149818** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149818)
- **CVE-2026-149334** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149334)
- **CVE-2026-149330** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149330)
- **CVE-2026-149327** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149327)
- **CVE-2026-146805** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146805)
- **CVE-2026-146801** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146801)
- **CVE-2026-145683** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145683)
- **CVE-2026-145680** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145680)
- **CVE-2026-145679** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145679)
- **CVE-2026-145678** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145678)
- **CVE-2026-142108** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142108)
- **CVE-2026-140986** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140986)
- **CVE-2026-124849** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-124849)
- **CVE-2026-122034** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-122034)
- **CVE-2026-122002** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-122002)
- **CVE-2026-121878** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-121878)
- **CVE-2026-94469** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94469)
- **CVE-2026-94464** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94464)
- **CVE-2026-74231** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-74231)
- **CVE-2026-63321** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-63321)
- **CVE-2026-58582** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58582)
- **CVE-2026-18494** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18494)
- **CVE-2026-16271** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-16271)
- **CVE-2026-154430** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154430)
- **CVE-2026-154348** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154348)
- **CVE-2026-154201** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154201)
- **CVE-2026-154179** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154179)
- **CVE-2026-154178** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154178)
- **CVE-2026-154174** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154174)
- **CVE-2026-154152** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154152)
- **CVE-2026-154151** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154151)
- **CVE-2026-154150** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154150)
- **CVE-2026-154020** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154020)
- **CVE-2026-123070** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123070)
- **CVE-2026-154149** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154149)
- **CVE-2026-153594** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153594)
- **CVE-2026-153409** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153409)
- **CVE-2026-153408** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153408)
- **CVE-2026-153401** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153401)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
