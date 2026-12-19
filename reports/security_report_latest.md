# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**89** 筆符合目前門檻的重要變化；事件統計：EPSS_INCREASED=1、EXPLOITATION_CHANGED=2、NEW_CVE=84、NEW_KEV=10。
- Intelligence 候選：**30** 筆；P1 **12**、P2 **0**、P3 **2**、WATCH **16**。
- Baseline：state / generated_at=2026-12-18T06:02:57.964999+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-155117、CVE-2026-155112、CVE-2026-155111、CVE-2026-152079、CVE-2026-152070。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **89** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-155117｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T15:18:32.153)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-18T15:18:32.153 / 2026-12-18T22:32:08.437
- **官方描述（原文）**：Mitel MiCollab contains an untrusted search path vulnerability in the NuPoint Unified Messaging (NPM) component that could allow an authenticated local attacker to execute arbitrary commands with elevated privileges due to improper validation of externally supplied configuration files.

### 2. CVE-2026-155112｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:15.750)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-18T16:18:15.750 / 2026-12-18T22:32:08.437
- **官方描述（原文）**：Mitel MiCollab contains an OS command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an authenticated attacker to execute arbitrary commands within the context of the system due to insufficient parameter sanitization. Successful exploitation could allow the attacker to achieve remote code execution, impacting the confidentiality, integrity, and availability of the system.

### 3. CVE-2026-155111｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:15.587)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-18T16:18:15.587 / 2026-12-18T22:32:08.437
- **官方描述（原文）**：Mitel MiCollab contains an initialization of a resource with an insecure default vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute pre-staged malicious content due to an insecure web server configuration. Successful exploitation could allow arbitrary code execution in the context of the web server, potentially resulting in access to sensitive information, modification of system configuration and application data, and disruption of services.

### 4. CVE-2026-152079｜Acronis / Acronis Backup
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.0 8.8 (HIGH)
- **EPSS**：0.00818 / percentile=0.59009
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2027-01-01
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-17T15:24:44.807 / 2026-12-18T21:18:11.957
- **官方描述（原文）**：Acronis Backup plugin for cPanel & WHM contains an OS command injection vulnerability that allows for local privilege escalation.

### 5. CVE-2026-152070｜Acronis / Acronis Backup
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.0 8.8 (HIGH)
- **EPSS**：0.0014 / percentile=0.03416
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2027-01-01
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-17T15:24:42.450 / 2026-12-18T21:18:11.800
- **官方描述（原文）**：Acronis Backup plugin for cPanel & WHM contains an improper authorization vulnerability in the system log collectioon that allows for local privilege escalation.

### 6. CVE-2026-146888｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:01.110)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-18T16:18:01.110 / 2026-12-18T22:32:08.437
- **官方描述（原文）**：Mitel MiCollab contains an OS command injection vulnerability that could allow an unauthenticated remote attacker to execute arbitrary commands on the affected system due to insufficient validation of attacker-controlled input.

### 7. CVE-2026-146868｜Mitel / MiCollab and MiVoice
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T15:18:20.373)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-18T15:18:20.373 / 2026-12-18T22:31:43.000
- **官方描述（原文）**：Mitel MiCollab and MiVoice Business Solution Virtual Instance (MiVB SVI) contain an unrestricted upload of file with dangerous type vulnerability in the MiCollab Client Service component that could allow an authenticated remote attacker to upload a specially crafted file due to insufficient validation of uploaded content. Successful exploitation could allow arbitrary code execution in the context of the web server, potentially resulting in unauthorized access to sensitive information, modification of system configuration and application data, and disruption of services.

### 8. CVE-2026-146859｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:00.620)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-18T16:18:00.620 / 2026-12-18T22:32:08.437
- **官方描述（原文）**：Mitel MiCollab contains an OS command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an authenticated remote attacker with administrative privileges to execute arbitrary commands within the context of the system due to improper handling of user-controlled input. Successful exploitation could allow remote code execution, potentially impacting the confidentiality, integrity, and availability of the system.

### 9. CVE-2026-146857｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:00.427)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-18T16:18:00.427 / 2026-12-18T22:32:08.437
- **官方描述（原文）**：Mitel MiCollab contains a SQL injection vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an authenticated remote attacker with administrative privileges to conduct a SQL injection attack due to insufficient input validation. Successful exploitation could allow an attacker to execute arbitrary operating system commands, potentially impacting the confidentiality, integrity, and availability of the system.

### 10. CVE-2026-146879｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:00.943)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-18T16:18:00.943 / 2026-12-18T22:32:08.437
- **官方描述（原文）**：Mitel MiCollab contains a use of hard-coded credentials vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated remote attacker to gain unauthorized access to conferencing functionality due to embedded service account credentials. Successful exploitation could allow an attacker to create and schedule conferences, resulting in unauthorized use of conferencing resources and access to conference metadata.

### 11. CVE-2026-80325｜Ping Identity / PingIDM
- **Delta event**：EXPLOITATION_CHANGED (from=known_exploited; to=none)
- **Risk**：P3 / score 39；reasons：CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.32871 / percentile=0.98427
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T21:18:17.430 / 2026-12-18T14:47:51.830
- **官方描述（原文）**：Incorrect Permission Assignment for Critical Resource vulnerability in PingIDM allows an authenticated user to use policy object validation to execute arbitrary scripts on the IDM server. This could allow a user to gain unauthorized control over the application. New installations of versions 8.1.2, 8.0.3, and 7.5.4 are unaffected by default, but upgrading to one of these versions requires a configuration update.

### 12. CVE-2026-80326｜Ping Identity / PingIDM
- **Delta event**：EXPLOITATION_CHANGED (from=known_exploited; to=none)
- **Risk**：WATCH / score 20；reasons：CVSS_CRITICAL(+20)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02003 / percentile=0.81853
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T21:18:17.590 / 2026-12-18T14:47:41.387
- **官方描述（原文）**：Improper Preservation of Permissions vulnerability in PingIDM allows a lower privileged user to bypass field-level access controls through managed object copying. This could allow a user to obtain elevated privileges or gain unauthorized control over the application.

### 13. CVE-2026-142383｜Fortinet / FortiWeb
- **Delta event**：EPSS_INCREASED (from=0.04795; to=0.58129)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.58129 / percentile=0.9913
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-09T22:17:45.913 / 2026-12-17T15:23:22.987
- **官方描述（原文）**：Fortinet FortiWeb contains a path traversal vulnerability in the GUI that may allow an unauthenticated remote attacker to bypass authentication and execute requests as an administrator.

### 14. CVE-2026-155261｜Rocket Software / Rocket Terminal Emulator Web Edition (RTE Web)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T17:18:19.860)
- **Risk**：P1 / score 37；reasons：ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=active / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T17:18:19.860 / 2026-12-18T21:17:17.760
- **官方描述（原文）**：Rocket Terminal Emulator Web Edition (RTE Web) versions 10.1.4 and 10.2.0 allow a remote, unauthenticated attacker to make WebSocket TCP connections to any addresses accessible by a vulnerable RTE Web application. An attacker could enumerate and make TCP connections to otherwise unreachable networks and hosts.

### 15. CVE-2026-155217｜Tenda / HG9
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T07:17:49.213)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.03062 / percentile=0.88292
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T07:17:49.213 / 2026-12-18T21:18:17.477
- **官方描述（原文）**：A security vulnerability has been detected in Tenda HG9 and HG10 3.3.0-250113. This affects the function generic_ate of the file /bin/ate of the component ATE Factory Service. The manipulation leads to os command injection. The attack is possible to be carried out remotely. The exploit has been disclosed publicly and may be used.

### 16. CVE-2026-94554｜phaag / nfdump
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:42.330)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:18:42.330 / 2026-12-18T21:27:13.310
- **官方描述（原文）**：nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network devices. In versions on the 1.7.x branch prior to 1.7.9, nfdump's nfcapd collector accepts a zero-size entry in an IPFIX subTemplateMultiList without checking that the parsing loop advances. An unauthenticated exporter whose traffic the listener accepts can leave the collector spinning indefinitely and exhaust a CPU core while the process remains alive. Version 1.7.9 is listed as patched.

### 17. CVE-2026-155219｜Linksys / LN1400
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T08:17:49.233)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.0367 / percentile=0.90224
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T08:17:49.233 / 2026-12-18T16:18:18.293
- **官方描述（原文）**：A flaw has been found in Linksys LN1400, MBE7000 and MX6200 1.0.14. Affected is the function stopBlinkingNodeLed of the file setup.lua of the component JNAP StopBlinkingNodeLed. This manipulation of the argument delayTimer causes os command injection. It is possible to initiate the attack remotely. The exploit has been published and may be used.

### 18. CVE-2026-155218｜Tenda / HG9
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T08:17:48.943)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.01932 / percentile=0.81127
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T08:17:48.943 / 2026-12-18T14:18:07.580
- **官方描述（原文）**：A vulnerability was detected in Tenda HG9 and HG10 56.1.1.11. This impacts the function formImportOMCIShell of the component Boa. The manipulation of the argument File results in os command injection. The attack may be performed from remote. The exploit is now public and may be used.

### 19. CVE-2026-153038｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:11.623)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:18:11.623 / 2026-12-18T20:19:13.863
- **官方描述（原文）**：Improper certificate validation in PKI client certificate verification in LXD allows a remote client with a revoked certificate to authenticate as an administrator via presenting the revoked certificate while an expired Certificate Revocation List is configured.

### 20. CVE-2026-153031｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:11.107)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:18:11.107 / 2026-12-18T20:19:13.760
- **官方描述（原文）**：Authorization bypass through user-controlled key in instance snapshot deletion in LXD allows an authenticated user with instance edit and snapshot management permissions to delete arbitrary custom volume snapshots in the same project via spoofing volatile.attached_volumes in the instance configuration.

### 21. CVE-2026-135371｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:17:58.867)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.3 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:17:58.867 / 2026-12-18T20:19:09.050
- **官方描述（原文）**：Improper certificate validation in the lxd-convert import tool in LXD allows an unauthenticated on-path attacker to capture an active certificate-add trust token and register an attacker-controlled client certificate as a trusted and by default unrestricted identity on the target LXD server via an attacker-controlled endpoint that serves one server certificate for the operator's fingerprint approval and a different one on the later connection that carries the token.

### 22. CVE-2026-135366｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:17:58.733)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:17:58.733 / 2026-12-18T20:19:08.470
- **官方描述（原文）**：OS command injection in the PowerShell completion of the LXC command-line client in LXD allows an attacker operating a public image server that the user has configured as a remote to execute arbitrary commands with the privileges of the user's account via crafted image aliases suggested during command completion.

### 23. CVE-2026-135364｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:17:58.547)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.3 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:17:58.547 / 2026-12-18T20:19:07.833
- **官方描述（原文）**：Improper certificate validation in the LXC client in LXD allows a remote attacker to capture an active certificate-add token and register an attacker-controlled client certificate as trusted on the victim's LXD daemon via an attacker-controlled endpoint that presents a different certificate already accepted by the victim's certificate authorities.

### 24. CVE-2026-155920｜ggml-org / llama.cpp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T21:18:30.093)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T21:18:30.093 / 2026-12-18T21:18:30.263
- **官方描述（原文）**：llama.cpp b12658 through b13467 contains an out-of-bounds read and write vulnerability in deserialize_tensor() that allows unauthenticated remote attackers to bypass bounds checks using zero-stride quantized tensors. Attackers can send a GRAPH_COMPUTE request to ggml-rpc-server with a Q8_0 tensor whose nb[0] is 0 feeding a GGML_OP_DUP node to read and write server process memory.

### 25. CVE-2026-155912｜LinkPi / ENC1
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T21:18:27.530)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T21:18:27.530 / 2026-12-18T22:09:37.253
- **官方描述（原文）**：LinkPi ENC1 firmware builds 20260731 through 20260930 contain an unauthenticated OS command injection vulnerability in the /link/upgrade.php endpoint, which lacks the session.php login check. Attackers can inject shell metacharacters into the name JSON parameter of the update action, which is passed unescaped to a wget exec call, to execute commands as root.

### 26. CVE-2026-155911｜LinkPi / ENC1
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T21:18:27.337)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T21:18:27.337 / 2026-12-18T22:09:37.253
- **官方描述（原文）**：LinkPi ENC1 builds 20231130 through 20260930 contain a missing authentication vulnerability in /link/relay.php that allows unauthenticated attackers to invoke arbitrary Link\Ctx class methods via the JSON url parameter. Attackers can call Root::delResFile with a crafted data parameter that is concatenated into an exec() call to execute shell commands as root.

### 27. CVE-2026-155908｜Agenta-AI / agenta
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T21:18:26.763)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T21:18:26.763 / 2026-12-18T21:18:26.933
- **官方描述（原文）**：Agenta before 0.133.2 contains a use of default credentials vulnerability that allows unauthenticated remote attackers to gain administrator access when AGENTA_AUTH_KEY is unset or left as 'replace-me'. Attackers can send 'Authorization: Access replace-me' to /api/admin/ routes to reset passwords, create accounts and API keys, transfer organization ownership, and forge Secret tokens for any user.

### 28. CVE-2026-155706｜Hewlett Packard Enterprise (HPE) / HPE Integrated Lights-Out
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T21:18:20.500)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T21:18:20.500 / 2026-12-18T23:22:45.910
- **官方描述（原文）**：A security vulnerability in HPE Integrated Lights-Out 7, Lights-Out 6, and Lights-Out 5, IPMI-over-LAN under certain conditions may provide unauthenticated access to authentication-related information.

### 29. CVE-2026-155698｜xwiki / application-blog
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T14:18:16.090)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T14:18:16.090 / 2026-12-18T19:18:02.590
- **官方描述（原文）**：The Blog Application lets XWiki users create and manage blog posts. It is not bundled with XWiki Standard by default and must be installed manually, so only instances where it is installed are affected. Starting in version 9.4, an attacker with view right can execute arbitrary code with elevated rights by injecting specially crafted code in the reference property of several blog macros: blogPostLayoutCards, blogPostLayoutCompact, blogPostLayoutFull, blogPostLayoutImage, blogPostLayoutLink and blogpostlist. The vulnerability has been patched in Blog Application 9.15.10. The patch from commit 5c5c473fc721d16ba3fa5f440f58f4207543946a https://github.com/xwiki-contrib/application-blog/commit/5c5c473fc721d16ba3fa5f440f58f4207543946a can be applied manually as a workaround.

### 30. CVE-2026-155645｜gggeek / phpxmlrpc
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T14:18:13.127)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T14:18:13.127 / 2026-12-18T16:22:28.447
- **官方描述（原文）**：phpxmlrpc before 4.11.7 contains a PHP code injection vulnerability in Wrapper::buildWrapMethodSource that allows malicious XML-RPC servers to execute code by supplying unescaped method names. Attackers controlling or intercepting a server can return a system.listMethods name containing a single quote and PHP code, which executes via eval() when the client wraps that server.

### 31. CVE-2026-155599｜voidauth / VoidAuth
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T13:18:00.597)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T13:18:00.597 / 2026-12-18T13:18:00.777
- **官方描述（原文）**：VoidAuth through 1.19.4 contains an authentication bypass vulnerability that allows attackers to skip TOTP multi-factor authentication by enrolling passkeys through password-reset endpoints. Attackers holding a victim's password-reset link can call /api/public/reset_password/passkey/start and /end to register a passkey and log in without the TOTP code.

### 32. CVE-2026-155597｜zitadel / zitadel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T13:18:00.193)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T13:18:00.193 / 2026-12-18T13:18:00.343
- **官方描述（原文）**：ZITADEL from 4.15.2 before 4.20.8 contains a privilege escalation vulnerability that allows organization administrators to impersonate users in other organizations by creating service users with a chosen existing user ID. Attackers can supply a victim's userId via the Management API or User API v2, then issue personal access tokens, keys, or IdP links to gain the victim's roles, including IAM_OWNER.

### 33. CVE-2026-155594｜zitadel / zitadel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T13:17:59.580)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T13:17:59.580 / 2026-12-18T17:18:21.670
- **官方描述（原文）**：ZITADEL 4.2.0 before 4.20.8 does not validate that admins[].roles values supplied to the Management API V1 project-creation endpoint (POST /management/v1/projects) are project-scoped roles. An authenticated user holding the ORG_PROJECT_CREATOR or organization owner role can assign themselves IAM_OWNER or SYSTEM_OWNER, gaining control of all organizations and the instance, including deleting it.

### 34. CVE-2026-155592｜zitadel / zitadel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T13:17:59.207)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T13:17:59.207 / 2026-12-18T16:18:20.997
- **官方描述（原文）**：ZITADEL from 4.15.2 before 4.22.1 contains an authorization bypass vulnerability that allows organization administrators to take over other organizations' projects by creating a project with an existing project ID. Attackers can supply a known project ID through the Project API v2 or v2beta to modify OIDC application redirect URIs, grant roles to their users, or delete the project.

### 35. CVE-2026-155295｜TOTOLINK / X6000R
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T11:17:57.683)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T11:17:57.683 / 2026-12-18T11:17:57.960
- **官方描述（原文）**：A security vulnerability has been detected in TOTOLINK X6000R 9.4.0cu.1640_B20260528. Impacted is the function getVpnAccountCfg/setVpnAccountCfg/delVpnAccountCfg of the component shttpd. The manipulation leads to missing authentication. It is possible to initiate the attack remotely. The exploit has been disclosed publicly and may be used.

### 36. CVE-2026-155294｜TOTOLINK / X6000R
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T11:17:57.420)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T11:17:57.420 / 2026-12-18T16:18:19.147
- **官方描述（原文）**：A weakness has been identified in TOTOLINK X6000R 9.4.0cu.1640_B20260528. This issue affects some unknown processing of the file /cgi-bin/cstecgi.cgi?t=app of the component shttpd. Executing a manipulation of the argument p can lead to authentication bypass using alternate channel. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks.

### 37. CVE-2026-155221｜Amazon / djl
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T20:19:14.430)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T20:19:14.430 / 2026-12-18T21:18:17.740
- **官方描述（原文）**：Inclusion of functionality from an untrusted source exists in model loading in Amazon Deep Java Library before 0.37.0. This might allow an actor who controls a model package to run arbitrary code in the process that loads the model via Java source files bundled in the package. To remediate this issue, users should upgrade Amazon Deep Java Library to version 0.37.0 or later, where compilation of bundled Java sources is disabled by default and must be explicitly enabled.

### 38. CVE-2026-155121｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T15:18:32.687)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T15:18:32.687 / 2026-12-18T22:32:08.437
- **官方描述（原文）**：A command injection vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an unauthenticated attacker to execute arbitrary commands within the context of the system due to insufficient parameter sanitization in user and mailbox management functions. A successful exploit could allow the attacker to achieve remote code execution, with impacts to the confidentiality, integrity, and availability of the system.

### 39. CVE-2026-155120｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T15:18:32.517)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T15:18:32.517 / 2026-12-18T22:32:08.437
- **官方描述（原文）**：A command injection vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an unauthenticated attacker to execute arbitrary commands within the context of the system due to insufficient parameter sanitization. A successful exploit could allow the attacker to achieve remote code execution, with impacts to the integrity and availability of the system.

### 40. CVE-2026-155119｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T15:18:32.330)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T15:18:32.330 / 2026-12-18T22:32:08.437
- **官方描述（原文）**：A command injection vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an unauthenticated attacker to execute arbitrary commands within the context of the system due to insufficient parameter sanitization in a user-directory search function. A successful exploit could allow the attacker to achieve remote code execution, with impacts to the confidentiality, integrity, and availability of the system.

### 41. CVE-2026-155114｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:15.920)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:18:15.920 / 2026-12-18T22:32:08.437
- **官方描述（原文）**：A command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component of Mitel MiCollab through 10.3 (10.3.0.18) could allow an authenticated attacker with administrative privileges to execute arbitrary commands within the context of the system due to improper parameter sanitization. A successful exploit could allow the attacker to achieve remote code execution, with impacts to the confidentiality, integrity, and availability of the system.

### 42. CVE-2026-154903｜Red Hat / bpfman Operator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T10:17:58.683)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00601 / percentile=0.50387
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T10:17:58.683 / 2026-12-18T16:18:15.170
- **官方描述（原文）**：A flaw was found in the Red Hat eBPF Manager Operator (bpfman). When the operator is installed through Operator Lifecycle Manager (OLM) v0 on clusters with role aggregation enabled, a user holding namespace-scoped edit or admin permissions inherits the ability to create BpfApplication custom resources. The operator acts on those resources using its own privileged service account: user-supplied eBPF bytecode can be loaded into the kernel of any node the user names, including control-plane nodes, via an arbitrary OCI image reference or a node filesystem path; cross-namespace Secret reads can be performed with the operator's cluster-wide credentials; and a namespaced BpfApplication can attach eBPF programs to pods in all namespaces. A namespace tenant can use this access to compromise nodes, disclose credentials across tenants, or cause cluster-wide denial of service.

### 43. CVE-2026-153056｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:13.643)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:18:13.643 / 2026-12-18T18:19:12.510
- **官方描述（原文）**：Improper authorization and race conditions in restricted project validation in LXD allow an authenticated user in a restricted project to set disallowed configuration options (such as raw.lxc), attach unauthorized host devices, and access or overwrite cross-project storage resources via concurrent instance or profile updates and unvalidated device or storage operations, resulting in host root privilege escalation.

### 44. CVE-2026-153054｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:13.270)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:18:13.270 / 2026-12-18T18:19:12.367
- **官方描述（原文）**：Path traversal, symlink following, and race conditions in instance and volume imports, migrations, and refreshes in LXD allow an authenticated user in a restricted project to read, overwrite, or delete arbitrary host files and other projects' volumes via untrusted resource names, crafted symlinks, or concurrent operations, resulting in host root privilege escalation.

### 45. CVE-2026-153053｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:13.087)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:18:13.087 / 2026-12-18T18:19:12.223
- **官方描述（原文）**：Improper authentication, authorization, and certificate validation in LXD allow a restricted client to bypass project isolation, obtain unrestricted access or cluster secrets, and access cross-project volumes via crafted requests or certificates.

### 46. CVE-2026-153051｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:12.910)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:18:12.910 / 2026-12-18T18:19:12.080
- **官方描述（原文）**：Improper privilege management and link following in disk devices and user namespace ID mapping in LXD allow an authenticated user in a restricted project (or a local host user) to read or write host files and block devices or map containers to host UID 0 via crafted disk or ID map configurations, resulting in host root privilege escalation.

### 47. CVE-2026-153050｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:12.733)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:18:12.733 / 2026-12-18T18:19:11.943
- **官方描述（原文）**：Improper authorization in network device (NIC) handling in LXD allows an authenticated user in a restricted project to attach instances to disallowed host interfaces or networks, hijack IP addresses or network forwards, signal host processes, and disrupt host interfaces via crafted NIC configurations.

### 48. CVE-2026-153047｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:12.183)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:18:12.183 / 2026-12-18T18:19:11.793
- **官方描述（原文）**：Improper authorization in OVN network configuration in LXD allows an authenticated user in a restricted project to hijack external or cross-project IP addresses, intercept traffic, announce arbitrary BGP prefixes, and modify or view other projects' network resources via unauthorized addresses, routes, NAT entries, or peerings.

### 49. CVE-2026-153034｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:11.427)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:18:11.427 / 2026-12-18T18:19:11.633
- **官方描述（原文）**：OS command injection in xtables firewall rule teardown in LXD allows an authenticated user with container creation permissions to execute arbitrary commands as root on the host via shell metacharacters in an instance interface host name.

### 50. CVE-2026-153033｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:18:11.247)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:18:11.247 / 2026-12-18T18:19:11.477
- **官方描述（原文）**：Incorrect permission assignment for critical resource in the migration rsync receiver in LXD allows an authenticated user with container creation permissions to access host block devices via transferring device nodes during instance migration.

### 51. CVE-2026-152597｜Woostify / Woostify Pro
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T08:17:48.577)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.004 / percentile=0.36176
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T08:17:48.577 / 2026-12-18T08:17:48.730
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Woostify Woostify Pro woostify-pro allows Blind SQL Injection.This issue affects Woostify Pro: from n/a before 1.9.6.

### 52. CVE-2026-152461｜HustleWP / Ultra Addons for Contact Form 7 Pro
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T08:17:47.840)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.00522 / percentile=0.45879
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T08:17:47.840 / 2026-12-18T08:17:47.993
- **官方描述（原文）**：Unrestricted Upload of File with Dangerous Type vulnerability in HustleWP Ultra Addons for Contact Form 7 Pro ultimate-addons-for-contact-form-7-pro allows Upload a Web Shell to a Web Server.This issue affects Ultra Addons for Contact Form 7 Pro: from n/a through 1.8.25.

### 53. CVE-2026-152319｜Ali Qureshi / JSON API User
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T08:17:46.687)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00483 / percentile=0.43219
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T08:17:46.687 / 2026-12-18T19:17:58.390
- **官方描述（原文）**：Incorrect Privilege Assignment vulnerability in Ali Qureshi JSON API User json-api-user allows Privilege Escalation.This issue affects JSON API User: from n/a through 4.1.4.

### 54. CVE-2026-150940｜Christoph Vielgrader / Relevanssi Live Ajax Search
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T11:17:54.060)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T11:17:54.060 / 2026-12-18T11:17:54.293
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Christoph Vielgrader Relevanssi Live Ajax Search relevanssi-live-ajax-search allows Blind SQL Injection.This issue affects Relevanssi Live Ajax Search: from n/a through 2.6.

### 55. CVE-2026-150907｜WP Travel Engine / WP Travel Engine
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T11:17:53.743)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T11:17:53.743 / 2026-12-18T13:17:52.153
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in WP Travel Engine WP Travel Engine wp-travel-engine allows Blind SQL Injection.This issue affects WP Travel Engine: from n/a through 6.9.2.

### 56. CVE-2026-150849｜Andy Moyle / Church Admin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T11:17:53.563)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T11:17:53.563 / 2026-12-18T19:17:56.997
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in Andy Moyle Church Admin church-admin allows Object Injection.This issue affects Church Admin: from n/a through 5.1.16.

### 57. CVE-2026-150834｜WPZOOM / Social Icons Widget & Block by WPZOOM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T11:17:53.367)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T11:17:53.367 / 2026-12-18T16:18:02.360
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in WPZOOM Social Icons Widget & Block by WPZOOM social-icons-widget-by-wpzoom allows Object Injection.This issue affects Social Icons Widget & Block by WPZOOM: from n/a through 5.0.5.

### 58. CVE-2026-149350｜digital-peak.com / DPMedia extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T12:18:47.063)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T12:18:47.063 / 2026-12-18T22:57:24.813
- **官方描述（原文）**：Joomla Extension - digital-peak.com - Remote files stored in the web root with arbitrary extension, leading to code execution in DPMedia extension 1.0.0-1.22.0 - With the local media option enabled, files of remote filesystem adapters were copied into a public folder of the site without checking the file extension, allowing anyone with write access to the connected remote storage to place executable or active files such as PHP, HTML or SVG on the site. Fixed in 1.22.1.

### 59. CVE-2026-148728｜John-Michael L'Allier / Create
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T11:17:51.597)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T11:17:51.597 / 2026-12-18T11:17:51.747
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in John-Michael L'Allier Create mediavine-create allows SQL Injection.This issue affects Create: from n/a through 3.1.5.

### 60. CVE-2026-144287｜FreeRTOS / FreeRTOS-Plus-TCP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T21:18:08.550)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T21:18:08.550 / 2026-12-18T21:18:08.550
- **官方描述（原文）**：Use after free in the TCP listen handler in Amazon FreeRTOS-Plus-TCP from V4.2.0 before V4.4.3 might allow remote unauthenticated actor to crash the device or corrupt heap memory via a TCP connection request received while the device's heap is exhausted. To remediate this issue, users should upgrade to V4.4.3 and apply the fix to any forked or derivative code.

### 61. CVE-2026-144039｜Marco van Wieren / WPO365
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T13:17:49.407)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T13:17:49.407 / 2026-12-18T16:17:59.717
- **官方描述（原文）**：Incorrect Privilege Assignment vulnerability in Marco van Wieren WPO365 wpo365-login allows Privilege Escalation.This issue affects WPO365: from n/a through 45.5.

### 62. CVE-2026-138673｜EticSoft Bilgi Teknolojileri Anonim Şirketi / SanalPosPRO PrestaShop Payment Module
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T12:18:43.007)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T12:18:43.007 / 2026-12-18T22:41:03.220
- **官方描述（原文）**：Missing authentication for critical function vulnerability in EticSoft Bilgi Teknolojileri Anonim Şirketi SanalPosPRO PrestaShop Payment Module allows Authentication Bypass. This issue affects SanalPosPRO PrestaShop Payment Module: from 10.1.0 before 10.1.1.

### 63. CVE-2026-137925｜Google Cloud / Vertex AI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T12:18:42.210)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T12:18:42.210 / 2026-12-18T23:22:45.910
- **官方描述（原文）**：An Execution with Unnecessary Privileges vulnerability in custom training jobs in Google Cloud Vertex AI prior to 2026-11-09 on Google Cloud allows an authenticated attacker permitted to create custom jobs to obtain the project's Vertex AI Service Agent credentials and act with elevated service agent permissions using misconfigured Google-provided training container images. This vulnerability was patched on 09 November 2026, and no customer action is needed.

### 64. CVE-2026-132058｜Perfex / Perfex CRM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T15:18:18.023)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T15:18:18.023 / 2026-12-18T22:14:28.933
- **官方描述（原文）**：Perfex CRM is vulnerable to insecure deserialization of untrusted data at the /admin/authentication/ endpoint. The autologin ("remember me") cookie is passed to PHP's unserialize() before authentication, which allows an unauthenticated remote attacker to submit a crafted cookie and execute arbitrary code, leading to Remote Code Execution. The issue was fixed in 3.4.1. The vendor recommends upgrading to the latest release, 3.4.2, which includes other fixes as well.

### 65. CVE-2026-128971｜TrustLynx / SignBox (DMSS) archive-file-system
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T13:17:48.740)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T13:17:48.740 / 2026-12-18T23:23:48.647
- **官方描述（原文）**：The archive-file-system microservice of TrustLynx SignBox (DMSS) (Java package ee.digitalmind.dmssarchivefilesystem, artifact dmss-archive-file-system-services, default port 8096) exposes file upload (POST /api), download (GET /api/download), delete (DELETE /api) and lookup (GET /api/find) endpoints that do not require authentication. The service is an internal component intended to be reachable only by other SignBox services; in standard deployments it runs within the customer's internal network and is not exposed to untrusted networks. The service builds file paths by concatenating the storage base directory with client-supplied directory, path and filename values without rejecting '..' segments (including backslash and double URL-encoded forms) or verifying that the resolved path remains inside the storage directory. An unauthenticated remote attacker with network access to the service can read, write and delete any file accessible to the service account. Because the application files were writable by the service account, arbitrary file write can lead to code execution with the privileges of the service. This issue affects SignBox archive-file-system versions before 26.4.0.3.

### 66. CVE-2026-128899｜Secomea / GateManager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T14:18:02.317)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T14:18:02.317 / 2026-12-18T19:17:49.477
- **官方描述（原文）**：External control of file name or path vulnerability in Secomea GateManager allows File Manipulation. This issue affects GateManager: 11.9.626463021;0.

### 67. CVE-2026-128897｜Secomea / GateManager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T14:18:01.980)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T14:18:01.980 / 2026-12-18T19:17:48.673
- **官方描述（原文）**：Server-Side request forgery (SSRF) vulnerability in Secomea GateManager allows Server Side Request Forgery. This issue affects GateManager: 11.9.626463021;0.

### 68. CVE-2026-128891｜IBM / Netezza Appliance - CallHome
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T21:18:05.667)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T21:18:05.667 / 2026-12-18T21:18:05.813
- **官方描述（原文）**：IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 could allow a remote attacker to execute arbitrary code due to use of a format string with an unbounded '%s' placeholder.

### 69. CVE-2026-127164｜Canonical / LXD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:17:55.893)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:17:55.893 / 2026-12-18T18:18:48.093
- **官方描述（原文）**：In LXD, a missing authorization vulnerability allows an authenticated attacker with edit permission on a profile in an unrestricted project to execute commands as root on the host of a multi-tenant LXD server. Profile updates propagate the merged configuration to every instance that uses the profile, including instances in restricted projects, without running the restriction checks that direct instance edits enforce, as only the profile's own project is checked. This allows an attacker to add security.privileged=true or a raw.lxc pre-start hook to a profile inherited by an instance inside a project whose restricted.containers.privilege setting forbids it, launch the resulting privileged container, and execute arbitrary commands as root on the host.

### 70. CVE-2026-110515｜Secomea / GateManager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T14:17:59.057)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T14:17:59.057 / 2026-12-18T19:17:46.963
- **官方描述（原文）**：Authorization bypass through User-Controlled key vulnerability in Secomea GateManager allows Accessing Functionality Not Properly Constrained by ACLs and Exploiting Incorrectly Configured Access Control Security Levels. This issue affects GateManager: 11.9.626364010;0.

### 71. CVE-2026-155806｜CoreBunch / Instatic
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T19:18:03.013)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T19:18:03.013 / 2026-12-18T20:19:16.463
- **官方描述（原文）**：Instatic before 1.0.0 contains a missing authorization vulnerability in the site bundle export endpoint, where handleExportRoute() in server/handlers/cms/export.ts checks only the data.export capability and row ownership and loads every data table without applying the canReadTable() system-table check that the data-row API and the AI/MCP read tools enforce. An authenticated user whose role holds content.edit.any (or content.publish.any or content.manage) and data.export, but not data.system.tables.read, can send a request to /admin/api/cms/export and receive the contents of the posts, pages, components and layouts system tables, including other authors' unpublished drafts, per-entry access rules, SEO data and author user IDs that the same user cannot read through the data-row API.

### 72. CVE-2026-155762｜Lexar / F35 Pro
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T18:19:19.627)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T18:19:19.627 / 2026-12-18T21:17:17.760
- **官方描述（原文）**：Lexar F35 Pro exposes a user password in plaintext over USB. An attacker with physical possession of a drive can obtain the password and unlock the drive. Fixed in 6.8.3.

### 73. CVE-2026-155666｜allegro / Ralph
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T13:18:06.323)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T13:18:06.323 / 2026-12-18T16:24:37.097
- **官方描述（原文）**：Ralph through 20261216.1 contains a CSV injection vulnerability that allows authenticated users to embed spreadsheet formulas in exported asset fields like hostname, barcode or sn. Formulas are not neutralized by CSVReportMixin.get_response() or RalphAdminImportExportMixin, so when an administrator opens the Asset relations report or admin export, data can be exfiltrated.

### 74. CVE-2026-155646｜gggeek / phpxmlrpc
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T13:18:01.593)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T13:18:01.593 / 2026-12-18T16:22:28.447
- **官方描述（原文）**：phpxmlrpc before 4.11.7 contains an XML injection vulnerability in Value::serializeData that allows remote peers to inject XML-RPC content by supplying an unencoded php_class struct attribute. Attackers can send a struct whose php_class attribute contains encoded quotes and markup, breaking out of the attribute when proxies or relays re-serialise it to add members to outgoing messages.

### 75. CVE-2026-155644｜gggeek / phpxmlrpc
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T14:18:12.893)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T14:18:12.893 / 2026-12-18T16:22:28.447
- **官方描述（原文）**：phpxmlrpc before 4.11.7 contains an XML injection vulnerability in Value::serializeData that allows remote peers to inject XML-RPC content by supplying entity-encoded markup in dateTime.iso8601 values. In default lenient parsing mode, XMLParser::xmlrpc_ee keeps the decoded text, so applications re-serialising received values, such as proxies or relays, emit attacker markup as raw elements.

### 76. CVE-2026-155640｜Traewelling / traewelling
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T14:18:11.930)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T14:18:11.930 / 2026-12-18T16:24:37.097
- **官方描述（原文）**：Traewelling before 2026.12.12 contains a server-side request forgery vulnerability that allows unauthenticated attackers to make the server send requests via the domain parameter of /auth/redirect/mastodon. Attackers can supply a domain resolving or redirecting to internal hosts, causing OAuth application registration POST requests to reach internal network services.

### 77. CVE-2026-155293｜TOTOLINK / X6000R
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T11:17:57.090)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T11:17:57.090 / 2026-12-18T13:17:58.463
- **官方描述（原文）**：A security flaw has been discovered in TOTOLINK X6000R 9.4.0cu.1640_B20260528. This vulnerability affects the function getSysStatusCfg of the file /cgi-bin/cstecgi.cgi of the component shttpd. Performing a manipulation results in missing authentication. The attack is possible to be carried out remotely. The exploit has been released to the public and may be used for attacks.

### 78. CVE-2026-155292｜sap200 / rapydmnee
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T10:17:59.693)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T10:17:59.693 / 2026-12-18T21:18:19.207
- **官方描述（原文）**：A vulnerability was identified in sap200 rapydmnee up to 1dc3e881d195a0429e3f442d8de403146908a7cc. This affects the function RapydmneeWebhookModuleFrontController::postProcess of the file controllers/front/webhook.php of the component Webhook Handler. Such manipulation leads to insufficient verification of data authenticity. The attack can be executed remotely. The exploit is publicly available and might be used. This product implements a rolling release for ongoing delivery, which means version information for affected or updated releases is unavailable. The project was informed of the problem early through an issue report but has not responded yet.

### 79. CVE-2026-155290｜brendanheywood / moodle-local_cleanurls
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T10:17:59.170)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T10:17:59.170 / 2026-12-18T16:18:18.843
- **官方描述（原文）**：A vulnerability was found in brendanheywood moodle-local_cleanurls up to a19329bd7514e6716a9aa963ab5b00817dd34f99. Affected by this vulnerability is an unknown functionality of the file local/cleanurls/router.php. The manipulation of the argument q results in improper control of filename for include/require statement in php program. The attack may be launched remotely. The exploit has been made public and could be used. This product operates on a rolling release basis, ensuring continuous delivery. Consequently, there are no version details for either affected or updated releases. The project was informed of the problem early through an issue report but has not responded yet.

### 80. CVE-2026-155277｜rishirajsinghjhelumi / Restaurant-Management-Ordering-System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T10:17:58.897)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T10:17:58.897 / 2026-12-18T13:17:58.240
- **官方描述（原文）**：A vulnerability has been found in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c5dcf2b2515f57d03be62. Affected is an unknown function of the file admin.html of the component Administrative PHP Handler. The manipulation leads to missing authentication. The attack may be initiated remotely. The exploit has been disclosed to the public and may be used. This product uses a rolling release model to deliver continuous updates. As a result, specific version information for affected or updated releases is not available. The project was informed of the problem early through an issue report but has not responded yet.

### 81. CVE-2026-155276｜rishirajsinghjhelumi / Restaurant-Management-Ordering-System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T09:18:23.920)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00431 / percentile=0.39051
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T09:18:23.920 / 2026-12-18T21:18:18.990
- **官方描述（原文）**：A flaw has been found in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c5dcf2b2515f57d03be62. This impacts the function check_login of the file login.php. Executing a manipulation of the argument firstname can lead to sql injection. The attack can be launched remotely. The exploit has been published and may be used. This product does not use versioning. This is why information about affected and unaffected releases are unavailable. The project was informed of the problem early through an issue report but has not responded yet.

### 82. CVE-2026-155213｜DarkMatter-999 / college-management-system
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T07:17:47.827)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00561 / percentile=0.48253
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T07:17:47.827 / 2026-12-18T14:18:07.227
- **官方描述（原文）**：A vulnerability was detected in DarkMatter-999 college-management-system up to ad939821801b51a27cbcf7cf105c1346b62bbd2e. This affects an unknown function of the component Server Configuration. Performing a manipulation results in file and directory information exposure. The attack may be initiated remotely. The exploit is now public and may be used. This product uses a rolling release model to deliver continuous updates. As a result, specific version information for affected or updated releases is not available. The project was informed of the problem early through an issue report but has not responded yet.

### 83. CVE-2026-100410｜takorunikatora / chimera-scan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T16:17:53.707)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T16:17:53.707 / 2026-12-18T21:56:21.933
- **官方描述（原文）**：Chimera Scan is a cross-platform file forensic triage tool. Versions prior to 1.0.1 insert filenames and other scan-derived text into HTML reports without output encoding. An attacker who can influence a filename in material submitted for forensic analysis can cause script to execute in the analyst's browser when the analyst opens the generated report. Version 1.0.1 is listed as patched.

### 84. CVE-2026-155302｜metadist / synaplan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T12:18:49.120)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T12:18:49.120 / 2026-12-18T13:17:58.673
- **官方描述（原文）**：A security flaw has been discovered in metadist synaplan up to 5.10.1. Affected by this issue is the function pinnedResolveOption of the file backend/src/Service/Security/SsrfGuard.php of the component UrlContentService. The manipulation results in server-side request forgery. The attack can be executed remotely. The exploit has been released to the public and may be used for attacks. Upgrading to version 5.10.2 can resolve this issue. The patch is identified as 3f5f51fdc1bfbc72497c6a64569383c55f4ed5de. It is recommended to upgrade the affected component.

### 85. CVE-2026-155273｜togettoyou / hub-mirror
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T09:18:23.100)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00413 / percentile=0.37514
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T09:18:23.100 / 2026-12-18T13:17:58.017
- **官方描述（原文）**：A weakness has been identified in togettoyou hub-mirror up to 0a3cd37378e049a51b02edca7092fc6c670fff26. The affected element is an unknown function of the file .github/workflows/hub-mirror.yml of the component GitHub Actions Issue-Mirror Workflow. This manipulation of the argument content causes code injection. It is possible to initiate the attack remotely. The exploit has been made available to the public and could be used for attacks. The reported GitHub issue was closed automatically due to inactivity.

### 86. CVE-2026-155214｜deepseek-ai / deepseek-harness
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T07:17:48.340)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.00172 / percentile=0.0663
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T07:17:48.340 / 2026-12-18T16:18:18.057
- **官方描述（原文）**：A vulnerability was identified in deepseek-ai deepseek-harness up to 0.3.0-rc.3. This affects an unknown part of the file packages/sandbox/sandbox-local/src/profiles.ts. Such manipulation leads to link following. The attack must be carried out locally. The exploit is publicly available and might be used.

### 87. CVE-2026-155211｜YosysHQ / Yosys
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T06:17:49.197)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.00168 / percentile=0.0604
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T06:17:49.197 / 2026-12-18T21:18:17.197
- **官方描述（原文）**：A vulnerability has been found in YosysHQ Yosys up to 0.71. Affected by this issue is some unknown functionality of the file frontends/ast/simplify.cc of the component AST. Such manipulation leads to use after free. The attack needs to be performed locally. The exploit has been disclosed to the public and may be used. Upgrading to version 0.72 can resolve this issue. The name of the patch is 965f2753a755113b5593de0353e8522e76caffcf. The affected component should be upgraded.

### 88. CVE-2026-155205｜未確認 / RT-Thread
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T06:17:48.653)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.00159 / percentile=0.05028
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T06:17:48.653 / 2026-12-18T16:18:17.763
- **官方描述（原文）**：A security vulnerability has been detected in RT-Thread 5.3.0. This impacts the function _can_control of the file bsp/nxp/mcx/mcxa/libraries/drivers/drv_can.c of the component NXP FlexCAN CAN Driver. The manipulation of the argument hdr_bank leads to out-of-bounds write. The attack must be carried out locally. The exploit has been disclosed publicly and may be used. The identifier of the patch is 1fe0cfdb2cb5322ae344759de1ede6543e01ce15. Applying a patch is the recommended action to fix this issue.

### 89. CVE-2026-155204｜未確認 / RT-Thread
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-18T06:17:48.387)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.0016 / percentile=0.05165
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-18T06:17:48.387 / 2026-12-18T14:18:06.870
- **官方描述（原文）**：A weakness has been identified in RT-Thread up to 5.3.0. This affects the function a153_adc_enabled/a153_get_adc_value/at32_adc_enabled/at32_get_adc_value of the file bsp/nxp/mcx/mcxa/Libraries/drivers/drv_adc.c of the component NXP MCX LPADC ADC Driver. Executing a manipulation of the argument channel can lead to out-of-bounds read. The attack is restricted to local execution. The exploit has been made available to the public and could be used for attacks. This patch is called f69e2bcba38b6a4fb3ba7c24081d2c96b6aaa297. It is advisable to implement a patch to correct this issue.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-155117｜Mitel / MiCollab
- **Title**：Mitel MiCollab Untrusted Search Path Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab contains an untrusted search path vulnerability in the NuPoint Unified Messaging (NPM) component that could allow an authenticated local attacker to execute arbitrary commands with elevated privileges due to improper validation of externally supplied configuration files.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-155112｜Mitel / MiCollab
- **Title**：Mitel MiCollab OS Command Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab contains an OS command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an authenticated attacker to execute arbitrary commands within the context of the system due to insufficient parameter sanitization. Successful exploitation could allow the attacker to achieve remote code execution, impacting the confidentiality, integrity, and availability of the system.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-155111｜Mitel / MiCollab
- **Title**：Mitel MiCollab Initialization of a Resource with an Insecure Default Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab contains an initialization of a resource with an insecure default vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute pre-staged malicious content due to an insecure web server configuration. Successful exploitation could allow arbitrary code execution in the context of the web server, potentially resulting in access to sensitive information, modification of system configuration and application data, and disruption of services.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-152079｜Acronis / Acronis Backup
- **Title**：Acronis Backup OS Command Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.0 8.8 (HIGH)
- **EPSS**：0.00818 / percentile=0.59009
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2027-01-01
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Acronis Backup plugin for cPanel & WHM contains an OS command injection vulnerability that allows for local privilege escalation.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-152070｜Acronis / Acronis Backup
- **Title**：Acronis Backup Improper Authorization Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.0 8.8 (HIGH)
- **EPSS**：0.0014 / percentile=0.03416
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2027-01-01
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Acronis Backup plugin for cPanel & WHM contains an improper authorization vulnerability in the system log collectioon that allows for local privilege escalation.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-146888｜Mitel / MiCollab
- **Title**：Mitel MiCollab OS Command Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab contains an OS command injection vulnerability that could allow an unauthenticated remote attacker to execute arbitrary commands on the affected system due to insufficient validation of attacker-controlled input.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 7. CVE-2026-146868｜Mitel / MiCollab and MiVoice
- **Title**：Mitel MiCollab and MiVoice Unrestricted Upload of File with Dangerous Type Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab and MiVoice Business Solution Virtual Instance (MiVB SVI) contain an unrestricted upload of file with dangerous type vulnerability in the MiCollab Client Service component that could allow an authenticated remote attacker to upload a specially crafted file due to insufficient validation of uploaded content. Successful exploitation could allow arbitrary code execution in the context of the web server, potentially resulting in unauthorized access to sensitive information, modification of system configuration and application data, and disruption of services.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 8. CVE-2026-146859｜Mitel / MiCollab
- **Title**：Mitel MiCollab OS Command Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab contains an OS command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an authenticated remote attacker with administrative privileges to execute arbitrary commands within the context of the system due to improper handling of user-controlled input. Successful exploitation could allow remote code execution, potentially impacting the confidentiality, integrity, and availability of the system.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 9. CVE-2026-146857｜Mitel / MiCollab
- **Title**：Mitel MiCollab SQL Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab contains a SQL injection vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an authenticated remote attacker with administrative privileges to conduct a SQL injection attack due to insufficient input validation. Successful exploitation could allow an attacker to execute arbitrary operating system commands, potentially impacting the confidentiality, integrity, and availability of the system.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 10. CVE-2026-146879｜Mitel / MiCollab
- **Title**：Mitel MiCollab Use of Hard-coded Credentials Vulnerability
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab contains a use of hard-coded credentials vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated remote attacker to gain unauthorized access to conferencing functionality due to embedded service account credentials. Successful exploitation could allow an attacker to create and schedule conferences, resulting in unauthorized use of conferencing resources and access to conference metadata.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


### 其他 P1

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-142383 | P1 / 100 | Fortinet / FortiWeb | v3.1 9.8 (CRITICAL) | 0.58129 / percentile=0.9913 | listed=true / date_added=2026-12-16 / due_date=2026-12-19 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-155261 | P1 / 37 | Rocket Software / Rocket Terminal Emulator Web Edition (RTE Web) | v4.0 6.9 (MEDIUM) | 未確認 | listed=false | status=active / source=nvd_ssvc | 未確認 |

## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-80325 | P3 / 39 | Ping Identity / PingIDM | v4.0 9.3 (CRITICAL) | 0.32871 / percentile=0.98427 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-155217 | P3 / 38 | Tenda / HG9 | v4.0 9.3 (CRITICAL) | 0.03062 / percentile=0.88292 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-80326 | WATCH / 20 | Ping Identity / PingIDM | v4.0 9.3 (CRITICAL) | 0.02003 / percentile=0.81853 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-94554 | WATCH / 30 | phaag / nfdump | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-155219 | WATCH / 30 | Linksys / LN1400 | v4.0 8.5 (HIGH) | 0.0367 / percentile=0.90224 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-155218 | WATCH / 30 | Tenda / HG9 | v4.0 8.5 (HIGH) | 0.01932 / percentile=0.81127 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-153038 | WATCH / 30 | Canonical / LXD | v3.1 8.8 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-153031 | WATCH / 30 | Canonical / LXD | v4.0 7.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-135371 | WATCH / 30 | Canonical / LXD | v3.1 8.3 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-135366 | WATCH / 30 | Canonical / LXD | v4.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-135364 | WATCH / 30 | Canonical / LXD | v3.1 8.3 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-155920 | WATCH / 28 | ggml-org / llama.cpp | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155912 | WATCH / 28 | LinkPi / ENC1 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155911 | WATCH / 28 | LinkPi / ENC1 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155908 | WATCH / 28 | Agenta-AI / agenta | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155706 | WATCH / 28 | Hewlett Packard Enterprise (HPE) / HPE Integrated Lights-Out | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155698 | WATCH / 28 | xwiki / application-blog | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-155645 | WATCH / 28 | gggeek / phpxmlrpc | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：19。
- EPSS 未確認：22；Exploitation status 未確認：6。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-19T05:50:40.072446+00:00`；Delta generated at：`2026-12-19T05:50:40.072446+00:00`。

---

## 可驗證資料來源

- **CVE-2026-155117** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155117) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-155112** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155112) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-155111** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155111) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-152079** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152079) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152079) · [Vendor / Advisory (security-advisory.acronis.com)](https://security-advisory.acronis.com/advisories/SEC-12778) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-152070** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152070) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152070) · [Vendor / Advisory (security-advisory.acronis.com)](https://security-advisory.acronis.com/advisories/SEC-12765) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-146888** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146888) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-146868** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146868) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-146859** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146859) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-146857** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146857) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-146879** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146879) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-80325** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-80325) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-80325)
- **CVE-2026-80326** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-80326) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-80326)
- **CVE-2026-142383** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142383) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142383) · [Vendor / Advisory (fortiguard.com)](https://www.fortiguard.com/psirt/FG-IR-26-280) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-155261** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155261)
- **CVE-2026-155217** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155217) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155217)
- **CVE-2026-94554** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94554)
- **CVE-2026-155219** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155219) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155219)
- **CVE-2026-155218** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155218) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155218)
- **CVE-2026-153038** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153038)
- **CVE-2026-153031** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153031)
- **CVE-2026-135371** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135371)
- **CVE-2026-135366** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135366)
- **CVE-2026-135364** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135364)
- **CVE-2026-155920** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155920)
- **CVE-2026-155912** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155912)
- **CVE-2026-155911** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155911)
- **CVE-2026-155908** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155908)
- **CVE-2026-155706** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155706)
- **CVE-2026-155698** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155698)
- **CVE-2026-155645** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155645)
- **CVE-2026-155599** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155599)
- **CVE-2026-155597** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155597)
- **CVE-2026-155594** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155594)
- **CVE-2026-155592** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155592)
- **CVE-2026-155295** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155295)
- **CVE-2026-155294** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155294)
- **CVE-2026-155221** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155221)
- **CVE-2026-155121** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155121)
- **CVE-2026-155120** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155120)
- **CVE-2026-155119** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155119)
- **CVE-2026-155114** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155114)
- **CVE-2026-154903** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154903) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154903)
- **CVE-2026-153056** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153056)
- **CVE-2026-153054** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153054)
- **CVE-2026-153053** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153053)
- **CVE-2026-153051** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153051)
- **CVE-2026-153050** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153050)
- **CVE-2026-153047** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153047)
- **CVE-2026-153034** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153034)
- **CVE-2026-153033** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153033)
- **CVE-2026-152597** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152597) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152597)
- **CVE-2026-152461** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152461) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152461)
- **CVE-2026-152319** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152319) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152319)
- **CVE-2026-150940** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150940)
- **CVE-2026-150907** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150907)
- **CVE-2026-150849** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150849)
- **CVE-2026-150834** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150834)
- **CVE-2026-149350** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149350)
- **CVE-2026-148728** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148728)
- **CVE-2026-144287** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144287)
- **CVE-2026-144039** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144039)
- **CVE-2026-138673** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138673)
- **CVE-2026-137925** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137925)
- **CVE-2026-132058** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132058)
- **CVE-2026-128971** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128971)
- **CVE-2026-128899** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128899)
- **CVE-2026-128897** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128897)
- **CVE-2026-128891** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128891)
- **CVE-2026-127164** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127164)
- **CVE-2026-110515** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-110515)
- **CVE-2026-155806** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155806)
- **CVE-2026-155762** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155762)
- **CVE-2026-155666** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155666)
- **CVE-2026-155646** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155646)
- **CVE-2026-155644** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155644)
- **CVE-2026-155640** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155640)
- **CVE-2026-155293** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155293)
- **CVE-2026-155292** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155292)
- **CVE-2026-155290** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155290)
- **CVE-2026-155277** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155277)
- **CVE-2026-155276** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155276) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155276)
- **CVE-2026-155213** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155213) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155213)
- **CVE-2026-100410** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-100410)
- **CVE-2026-155302** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155302)
- **CVE-2026-155273** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155273) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155273)
- **CVE-2026-155214** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155214) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155214)
- **CVE-2026-155211** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155211) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155211)
- **CVE-2026-155205** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155205) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155205)
- **CVE-2026-155204** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155204) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155204)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
