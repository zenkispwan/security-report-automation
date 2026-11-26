# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**53** 筆符合目前門檻的重要變化；事件統計：EPSS_INCREASED=5、EXPLOITATION_CHANGED=1、NEW_CVE=38、NEW_KEV=10、RANSOMWARE_USE_CHANGED=1。
- Intelligence 候選：**30** 筆；P1 **11**、P2 **0**、P3 **8**、WATCH **11**。
- Baseline：state / generated_at=2026-11-25T09:24:05.890171+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-133469、CVE-2026-133323、CVE-2026-133303、CVE-2026-103406、CVE-2025-41450。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **53** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-133469｜Vates / Xen Orchestra
- **Delta event**：NEW_KEV (from=false; to=true)；EXPLOITATION_CHANGED (from=poc; to=known_exploited)；RANSOMWARE_USE_CHANGED (from=未確認; to=Unknown)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)、DELTA_EXPLOIT_ESCALATION(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01101 / percentile=0.65258
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-23T17:17:31.780 / 2026-11-26T05:18:22.960
- **官方描述（原文）**：Vates Xen Orchestra contains an improper validation of specified type of input vulnerability that could allow an unauthenticated attacker to bypass authentication and perform actions with administrative privileges via a specially crafted authentication token containing an empty JSON object.

### 2. CVE-2026-133323｜Mitel / MiCollab
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.02546 / percentile=0.85725
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-19T17:18:52.880 / 2026-11-26T05:18:21.963
- **官方描述（原文）**：Mitel MiCollab contains an improper neutralization of special elements used in an OS command (OS command injection) vulnerability in its Audio, Web, and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute arbitrary system commands.

### 3. CVE-2026-133303｜Mitel / MiCollab
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00515 / percentile=0.37111
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-19T17:18:51.670 / 2026-11-26T05:18:21.160
- **官方描述（原文）**：Mitel MiCollab contains an XML injection vulnerability in its Audio, Web, and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute arbitrary commands using pre-staged malicious content.

### 4. CVE-2026-103406｜Hewlett Packard Enterprise (HPE) / Juniper Session Smart Conductor and Session Smart Router
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.0086 / percentile=0.56019
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-10-28T17:17:25.830 / 2026-11-26T05:18:07.963
- **官方描述（原文）**：Hewlett Packard Enterprise (HPE) Juniper Session Smart Conductor and Session Smart Router contain an OS command injection vulnerability that could allow a remote attacker to execute arbitrary commands as root via a specially crafted salt minion ID.

### 5. CVE-2025-41450｜Danfoss / AK-SM 800A Series
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.00513 / percentile=0.37031
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-12-09
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2025-05-08T10:15:18.380 / 2026-11-26T05:18:07.057
- **官方描述（原文）**：Danfoss AK-SM 800A Series contains an improper authentication vulnerability that could allow an attacker to generate a web report exposing sensitive information, including internal IP addresses, usernames, and store names.

### 6. CVE-2023-25915｜Danfoss / AK-SM 800A Series
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2023-08-21T21:15:09.170 / 2026-11-26T05:17:53.213
- **官方描述（原文）**：Danfoss AK-SM 800A Series contains an improper input validation vulnerability that could allow a remote attacker to run arbitrary commands on the affected system.

### 7. CVE-2023-25914｜Danfoss / AK-SM 800A Series
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2023-08-21T21:15:08.970 / 2026-11-26T05:17:48.717
- **官方描述（原文）**：Danfoss AK-SM 800A Series contains a path traversal vulnerability that could allow an attacker to access and read underlying server system files via the XML interface.

### 8. CVE-2026-133324｜Mitel / MiCollab
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：0.00414 / percentile=0.273
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-19T17:18:53.017 / 2026-11-26T05:18:22.280
- **官方描述（原文）**：Mitel MiCollab contains a not failing securely vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to bypass authentication controls and perform unauthorized actions.

### 9. CVE-2026-133311｜Mitel / MiCollab
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 5.9 (MEDIUM)
- **EPSS**：0.00396 / percentile=0.2537
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-12-09
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-19T17:18:52.740 / 2026-11-26T05:18:21.543
- **官方描述（原文）**：Mitel MiCollab contains a weak authentication vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to access sensitive information using a specific system-generated random identifier or pre-staged content.

### 10. CVE-2026-133275｜Mitel / MiCollab
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：0.00315 / percentile=0.1686
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-19T16:21:31.033 / 2026-11-26T05:18:20.573
- **官方描述（原文）**：Mitel MiCollab contains an unrestricted upload of file with dangerous type vulnerability in the Audio, Web and Video Conferencing (AWV) component due to insufficient file type validation that could allow an unauthenticated attacker to upload arbitrary files.

### 11. CVE-2026-115560｜PHP Group / PHP
- **Delta event**：EPSS_INCREASED (from=0.73107; to=0.86584)
- **Risk**：P3 / score 60；reasons：CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.86584 / percentile=0.99826
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-19T15:17:24.610 / 2026-11-22T01:16:52.303
- **官方描述（原文）**：Session serializer mismatch can lead to remote code execution. Session upload progress, when enabled, can store attacker-controlled data in a session key using the php_binary or php_serialize session serializer. If the same session is later read with the php serializer, because session.serialize_handler is changed at runtime or differs between applications sharing a session store, bytes inside the key can be passed to the unserializer. A remote attacker able to submit a multipart upload can inject objects, which may lead to code execution when the reading application contains a suitable gadget chain, or to session corruption or denial of service. This issue affects PHP versions before 8.2.36, 8.3.* before 8.3.37, 8.4.* before 8.4.28 and 8.5.* before 8.5.13.

### 12. CVE-2026-111218｜Netgate / pfSense CE
- **Delta event**：EPSS_INCREASED (from=0.10343; to=0.20466)
- **Risk**：P3 / score 56；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.20466 / percentile=0.98045
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-10-15T19:17:34.210 / 2026-11-18T01:17:46.913
- **官方描述（原文）**：Netgate pfSense CE 2.7.0 through 2.9.0 and Plus through 26.07 contains an OS command injection vulnerability that allows authenticated users with Traffic Shaper Limiters privileges to execute root commands by tampering with the limiter number field. Attackers can submit a malicious hidden 'number' value when editing a limiter, then delete it so delete_queue() passes the unquoted value to dnctl via /bin/sh as root.

### 13. CVE-2026-111215｜Netgate / pfSense CE
- **Delta event**：EPSS_INCREASED (from=0.07513; to=0.22871)
- **Risk**：P3 / score 56；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.22871 / percentile=0.98242
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-10-15T19:17:33.757 / 2026-11-18T01:17:46.417
- **官方描述（原文）**：Netgate pfSense CE through 2.9.0 and Plus through 26.07 contains an OS command injection vulnerability that allows authenticated users to execute commands as root by supplying a crafted wireless parent interface name. Attackers with limited Wireless Edit or Interface Assignments privileges can submit values like ath0;<cmd> via interfaces_wireless_edit.php or interfaces_assign.php, which interface_wireless_clone() interpolates unescaped into an ifconfig shell command.

### 14. CVE-2026-111214｜Netgate / pfSense CE
- **Delta event**：EPSS_INCREASED (from=0.12974; to=0.32401)
- **Risk**：P3 / score 56；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.32401 / percentile=0.98726
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-10-15T19:17:33.603 / 2026-11-18T01:17:45.997
- **官方描述（原文）**：Netgate pfSense CE 2.7.0 through 2.9.0 and Plus through 26.07 contains an OS command injection vulnerability that allows authenticated users with QinQ edit privilege to run commands by storing an unvalidated parent interface name. Attackers can save a crafted 'if' value, then edit the QinQ entry so it is interpolated into ifconfig shell commands, executing commands as root.

### 15. CVE-2026-111224｜Netgate / pfSense CE
- **Delta event**：EPSS_INCREASED (from=0.05851; to=0.16215)
- **Risk**：P3 / score 50；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：0.16215 / percentile=0.97565
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-10-15T19:17:35.090 / 2026-11-18T01:17:47.790
- **官方描述（原文）**：pfSense CE through 2.9.0 and Plus through 26.07 contains an OS command injection vulnerability in the OpenVPN openvpn.connect_async.sh script that allows authenticated VPN users to execute commands as root via crafted usernames. Attackers authenticated through RADIUS or LDAP can use usernames containing single quotes and shell metacharacters to break out of the eval'd pfctl anchor name on connect or disconnect.

### 16. CVE-2026-132165｜Drupal / Core
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-26T01:17:10.290)
- **Risk**：P1 / score 78；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、RECENTLY_PUBLISHED(+8)
- **CVSS**：未確認
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-11-24 / due_date=2026-11-27
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-26T01:17:10.290 / 2026-11-26T01:17:10.290
- **官方描述（原文）**：Drupal Core contains a not failing securely vulnerability that could allow an unauthenticated attacker to take over an existing site or execute arbitrary code via the Drupal installer. Under specific conditions, the attacker can use install.php to attempt to reinstall Drupal on the site.

### 17. CVE-2026-135400｜ever-co / ever-gauzy
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T17:17:45.250)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T17:17:45.250 / 2026-11-25T20:18:37.683
- **官方描述（原文）**：Ever Gauzy is an open source business management platform for ERP, CRM, HRM, ATS, and project management. Prior to 111.44.3, per-request JWT validation in packages/core/src/lib/auth/strategies/jwt.strategy.ts accepts the result of UserService.getIfExists in packages/core/src/lib/user/user.service.ts without requiring User.isActive to be true and User.isArchived to be false. When a token contains an organizationId claim, the active and archived status check applies to the UserOrganization record rather than the User entity. After an administrator deactivates an account through PATCH /api/user/:id, an existing access token can continue to authenticate API requests at the account's previous privilege level until expiration, up to 24 hours by default. This issue is fixed in version 111.44.3.

### 18. CVE-2026-135150｜Eclipse Foundation / Eclipse Ditto
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T16:17:44.637)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T16:17:44.637 / 2026-11-25T17:17:44.093
- **官方描述（原文）**：In Eclipse Ditto versions 1.1.0 to 3.9.9, the nginx reverse proxy configurations shipped with Ditto (Helm chart, Docker Compose, Kubernetes and OpenShift deployment files) forward a client-supplied `x-ditto-pre-authenticated` header to the Ditto gateway on locations that do not apply nginx authentication, such as `/api/2/connections`. nginx selects the location based on the normalized request URI but forwards the raw URI, while the gateway does not treat an encoded slash (`%2f`) as a path separator. A crafted request path is therefore routed by nginx through such an unauthenticated location and by the gateway to the regular Things and Policies HTTP API, including routes that send live messages to devices. When pre-authentication is enabled (the default of the Helm chart and the Docker Compose setup), an unauthenticated remote attacker can impersonate arbitrary policy subjects and read, modify and delete Things, read Policies, send messages to devices and create entities. Additionally, the optional Ingress of the Helm chart (Ditto 3.9.0 to 3.9.9) routes requests directly to the gateway without setting or removing that header, and the WebSocket Ingress of the Helm chart of Ditto 3.3.0 to 3.8.15 does not set it, allowing the same impersonation without path manipulation when pre-authentication is enabled. This bypasses the fix for CVE-2026-120753.

### 19. CVE-2026-133464｜seaweedfs / seaweedfs
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T19:17:32.660)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T19:17:32.660 / 2026-11-25T19:17:32.837
- **官方描述（原文）**：SeaweedFS is a distributed storage system for files and blobs. Prior to version 4.46, FileStore.ValidatePassword in the SFTP server does not reject zero-length secrets before comparing them, causing an empty login password to match any account configured without one, such as public-key-only or certificate-only users. Because password authentication is enabled by default, a remote attacker who knows a valid username can log in without a key or secret and obtain an SFTP session with that user's home directory and path permissions. This issue is fixed in version 4.46.

### 20. CVE-2026-137057｜ggml-org / llama.cpp
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T20:18:39.307)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T20:18:39.307 / 2026-11-25T20:18:39.450
- **官方描述（原文）**：llama.cpp from b7118 before b12604 contains an integer underflow vulnerability in llama_grammar_parser::parse_sequence() that allows unauthenticated remote attackers to cause denial of service by supplying GBNF repetitions with max lower than min. Attackers can send a grammar like {5,2} in the grammar field of a llama-server /completion request, wrapping n_opt to generate endless repetition rules that hang the process and exhaust memory.

### 21. CVE-2026-136916｜danielbrendel / hortusfox-web
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T15:17:49.727)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T15:17:49.727 / 2026-11-25T16:17:47.787
- **官方描述（原文）**：HortusFox (hortusfox-web) through 6.4 contains a password reset poisoning vulnerability in UserModel::restorePassword that builds reset links from the client-controlled Host header. Unauthenticated attackers can request a reset with a forged Host header to capture the victim's reset token and take over accounts including administrators.

### 22. CVE-2026-105609｜Eclipse Foundation / Eclipse Che
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T11:17:06.773)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.3 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T11:17:06.773 / 2026-11-25T17:17:31.663
- **官方描述（原文）**：In Eclipse Che versions 7.61.0 through 7.124.0 three related defects in the SCM-OAuth flow, chain into a Medium-severity finding: 1. Open redirect (CWE-601) — `EmbeddedOAuthAPI.callback()` and the OAuth1 callback issue `307 Temporary Redirect` to whatever URL was carried in the `redirect_after_login` field of the OAuth `state` parameter. The value is fully attacker-controlled and never compared against an allow-list of permitted hosts. 2. Missing CSRF nonce in OAuth `state` (CWE-352) — `OAuthAuthenticator.prepareState()` builds the `state` parameter solely by URL-encoding the original request's query string. No random nonce is bound to the user's session, so an attacker can pre-compute a callback URL carrying _their own_ SCM authorization `code` and have a logged-in victim open it. `callback()` then stores the attacker's SCM token under the victim's Che identity (`personalAccessTokenManager.store(...)`). 3. Mutable field on a `@Singleton` (CWE-362 / CWE-488) — `EmbeddedOAuthAPI` is `@Singleton` but stores the per-request `redirect_after_login` value into the instance field `private String redirectAfterLogin`. Any user's `authenticate()` call overwrites the field for all concurrent users; the `access_denied` error-path of `callback()` then redirects to the _last writer's_ URL.

### 23. CVE-2026-97180｜ASSA ABLOY Seawing / SC-1000 WebConfig
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T13:17:33.187)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T13:17:33.187 / 2026-11-25T17:18:04.040
- **官方描述（原文）**：ASSA ABLOY Seawing SC-1000 WebConfig is vulnerable to remote command injection via HTTP request. Due to the lack of input sanitization, a privileged attacker can inject shell metacharacters in the server parameter, resulting in arbitrary command execution as the root user on the operating system. This issue was fixed in version 1.5.14.

### 24. CVE-2026-82489｜openIMIS / openIMIS
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T15:17:52.040)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T15:17:52.040 / 2026-11-25T20:17:56.077
- **官方描述（原文）**：openIMIS before 2026-10 contains an unauthenticated remote code execution vulnerability in the report module (openimis-be-report_py) where the /api/report/reportbro/preview endpoint evaluates printIf expressions server-side using simpleeval with an insufficient name-prefix blocklist. An attacker can craft an expression that reaches sys.modules['os'] via datetime.sys to execute arbitrary operating-system commands as root, and can also exploit the same endpoint's key parameter for unauthenticated arbitrary file read, enabling full host compromise including exposure of database credentials and JWT signing keys.

### 25. CVE-2026-78114｜Apache Software Foundation / Apache JSPWiki
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T11:17:13.853)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T11:17:13.853 / 2026-11-25T11:17:13.853
- **官方描述（原文）**：Session Fixation in the login flow of Apache JSPWiki versions 2.10 through 3.0.0 on all platforms. The session identifier was not replaced when a user authenticated, so an attacker who could set a known session identifier in the browser of a victim could use the same identifier after the victim logged in. Users are recommended to upgrade to version 3.0.1 (3.x) or 2.12.6 (2.x), which fix this issue.

### 26. CVE-2026-77230｜Camunda / Camunda 8
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T19:17:39.077)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T19:17:39.077 / 2026-11-25T19:17:39.077
- **官方描述（原文）**：Camunda 8.8.0 before 8.8.47, 8.9.0 before 8.9.29, 8.10.0 before 8.10.10, and 8.11.0-alpha1 contain an insecure deserialization vulnerability in the persistent web session feature, which stores session attributes as Java-serialized data in secondary storage and deserializes them via an ObjectInputStream without an ObjectInputFilter. Attackers with write access to the web session index, such as an unauthenticated Elasticsearch cluster deployed via Camunda's docker-compose files, can plant a crafted serialized object and trigger deserialization by presenting a matching session cookie, which combined with a gadget chain like the bundled Commons Collections 3.1-RC1 library can lead to code execution as the Camunda service account.

### 27. CVE-2026-137090｜emanuelmoraes-dev / build-git-clone
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T20:18:46.220)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T20:18:46.220 / 2026-11-25T20:18:46.220
- **官方描述（原文）**：build-git-clone before 1.0.4 contains an OS command injection vulnerability in the clone() function that allows attackers to execute commands by supplying crafted repository URLs. Attackers can embed shell metacharacters such as ; or $() in the url argument, which is concatenated into a sh -c command, to execute operating system commands with Node.js process privileges.

### 28. CVE-2026-137086｜Teracom / TCW122B-CM
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T20:18:45.607)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T20:18:45.607 / 2026-11-25T20:18:45.607
- **官方描述（原文）**：Teracom TCW122B-CM firmware before 4.07 contains a predictable session cookie vulnerability that allows unauthenticated remote attackers to hijack administrator sessions by guessing tick-counter-derived cookies. Attackers can predict or brute-force the 32-bit cookie from device uptime and login timing to control relays, settings, and administrator credentials.

### 29. CVE-2026-137043｜TOTOLINK / N350RT
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-26T03:16:39.110)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-26T03:16:39.110 / 2026-11-26T03:16:39.273
- **官方描述（原文）**：A security vulnerability has been detected in TOTOLINK N350RT 9.3.5u.6468_B20250827/9.3.5u.6466_B20250825. The affected element is the function setLanguageCfg of the file /cgi-bin/cstecgi.cgi. Such manipulation of the argument lang leads to authorization bypass. The attack can be executed remotely. The exploit has been disclosed publicly and may be used.

### 30. CVE-2026-136835｜Jenkins Project / Jenkins Script Security Plugin
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T17:17:50.523)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T17:17:50.523 / 2026-11-26T05:18:23.137
- **官方描述（原文）**：Jenkins Script Security Plugin 1436.v1082791135e4 and earlier does not reject @Builder annotations whose builderStrategy member names an arbitrary class when the annotation is referred to using a partially qualified class name, allowing attackers with permission to define and run sandboxed scripts, including Pipelines, to execute code outside the sandbox if a suitable class is present on the classpath of the component that evaluates the script.

### 31. CVE-2026-136823｜D-Link / R32
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T22:17:20.717)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T22:17:20.717 / 2026-11-25T22:17:20.867
- **官方描述（原文）**：A vulnerability was found in D-Link R32 1.10B02. This affects an unknown function of the file /usr/bin/httpd of the component flupl self Endpoint. Performing a manipulation of the argument fpath results in os command injection. The attack can be initiated remotely. The exploit has been made public and could be used.

### 32. CVE-2026-136706｜eGov Foundation / DIGIT Core
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T10:17:15.037)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.0078 / percentile=0.52372
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T10:17:15.037 / 2026-11-25T19:17:36.643
- **官方描述（原文）**：This vulnerability exists in the DIGIT Platform due to improper neutralization of user supplied input while constructing SQL queries and execution in the affected User and Access Control Service components. An unauthenticated remote attacker could exploit this vulnerability by sending specially crafted input through the affected API endpoint to the targeted system. Successful exploitation of this vulnerability could allow the attacker to execute arbitrary SQL queries, potentially resulting in unauthorized disclosure, modification or deletion of database information on the targeted system.

### 33. CVE-2026-135888｜Posit Software, PBC / Posit Package Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T13:17:28.230)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T13:17:28.230 / 2026-11-25T17:17:47.143
- **官方描述（原文）**：Directory traversal vulnerability in the custom-homepage asset endpoint (/__api__/custom/home/) allows remote attackers to read arbitrary files readable by the Package Manager service account via a filesystem path appended to the request URI in Posit Software, PBC Posit Package Manager: * before 2025.09.6, * 2025.12.x before 2025.12.4 * 2026.04.x before 2026.04.4 * 2026.05.x before 2026.05.2 * 2026.06.x before 2026.06.2 * 2026.08.x before 2026.08.2 * 2026.09.x before 2026.09.2 * 2026.10.x before 2026.10.2 * 2026.11.x before 2026.11.2 NOTE: In the default configuration, where Server.LandingPage is unset, request paths are resolved from the filesystem root, so no directory-traversal sequences are required and exploitation is not detected by scanners that test only for ../ sequences.

### 34. CVE-2026-135224｜MongoDB / C Driver
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T17:17:44.573)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T17:17:44.573 / 2026-11-25T17:17:44.707
- **官方描述（原文）**：The MongoDB C Driver does not confirm that the party signing a supplied certificate revocation status response is authorized to answer for the certificate being checked. An unauthenticated party that operates the TLS endpoint a client connects to can therefore have a withdrawn certificate accepted. This may result in unintended disclosure of the application's database traffic and in the loss of the revocation decision.

### 35. CVE-2026-135146｜MongoDB / Python Driver
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T18:18:50.597)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T18:18:50.597 / 2026-11-25T20:15:25.900
- **官方描述（原文）**：An improper certificate revocation check in the MongoDB Python Driver's optional TLS revocation-checking support allows an unauthenticated party that operates the network endpoint a client connects to, and that holds a revoked but still-dated certificate trusted by that client, to have the connection accepted. This may result in unintended disclosure of application credentials and other session data, and in the client treating responses from that endpoint as genuine.

### 36. CVE-2026-133973｜Hewlett Packard Enterprise (HPE) / HPE Networking Management Software AirWave
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T23:17:21.787)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T23:17:21.787 / 2026-11-25T23:17:21.787
- **官方描述（原文）**：A command injection vulnerability exists in the web-based management interface of HPE Networking Management Software (Airwave). Successful exploitation could allow an unauthenticated remote attacker to execute arbitrary commands on the underlying operating system of the affected system, impacting the confidentiality, integrity and availability of HPE Networking Management Software (AirWave).

### 37. CVE-2026-133972｜Hewlett Packard Enterprise (HPE) / HPE Networking Management Software AirWave
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T23:17:21.680)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T23:17:21.680 / 2026-11-25T23:17:21.680
- **官方描述（原文）**：A vulnerability in system functionality could allow an attacker with network access to bypass authentication. Successful exploitation could potentially allow an attacker to perform unauthorized actions, affecting system integrity and confidentiality.

### 38. CVE-2026-133971｜Hewlett Packard Enterprise (HPE) / HPE Networking Management Software AirWave
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T23:17:21.570)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T23:17:21.570 / 2026-11-25T23:17:21.570
- **官方描述（原文）**：An authentication bypass vulnerability exists in the web management interface of HPE Networking Management Software (Airwave). Successful exploitation could allow an unauthenticated remote attacker to gain unauthorized administrative access to the affected system, impacting the confidentiality and integrity of AirWave.

### 39. CVE-2026-133467｜Infinitode / CodeSafe
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T20:18:34.460)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T20:18:34.460 / 2026-11-25T20:18:34.460
- **官方描述（原文）**：CodeSafe is an open-source Python library for code encryption, decryption, and safe evaluation using Python's AST module. From versions 0.0.1 through 0.0.4, the safe_eval() function can be bypassed with indirect subscript calls such as builtins'exec', because AST validation blocks only direct calls to dangerous built-ins. An attacker who controls an expression passed to safe_eval() can execute arbitrary Python code with the permissions of the host application. This issue is fixed in version 0.0.5.

### 40. CVE-2026-133336｜chronoengine.com / ChronoForms extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-26T08:17:06.870)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-26T08:17:06.870 / 2026-11-26T08:17:06.870
- **官方描述（原文）**：Joomla Extension - chronoengine.com - Unauthenticated arbitrary file upload in ChronoForms extension 8.0.0-8.0.53 - When the Filename Provider option of a file field is used, the file extension check is performed against the original client filename instead of the final stored filename, allowing unauthenticated users to upload files with dangerous extensions. Fixed in 8.0.54.

### 41. CVE-2026-133335｜virtuemart.net / VirtueMart extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T11:17:08.870)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T11:17:08.870 / 2026-11-25T15:17:37.817
- **官方描述（原文）**：Joomla Extension - virtuemart.net - Unauthenticated local file inclusion leading to remote code execution via controller fallback in VirtueMart extension 4.0.0-4.8.7 - The main controller of the component fell back to including a controller file derived from the request without filtering the name, allowing path traversal to arbitrary local PHP files. Depending on the server setup, for example an available pearcmd.php, this could be used to execute code. The issue has been exploited in the wild. Fixed in 4.8.8.

### 42. CVE-2026-129968｜LiteSpeed Technologies / LiteSpeed Cache Plugin for Prestashop
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T13:17:26.377)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T13:17:26.377 / 2026-11-25T16:17:39.217
- **官方描述（原文）**：LiteSpeed Cache Plugin for Prestashop does not verify authenticity of "pd" parameter and uses it to render a template without checking that it is a real .tpl file. An unauthenticated attacker can send specially crafted requests to a store that cause the server to process attacker-suplied content, potentially giving the attacker full control of the store and access to customer and payment data. This issue was fixed in version 1.6.2.

### 43. CVE-2026-125812｜WP Media / WP Rocket
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T13:17:26.063)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T13:17:26.063 / 2026-11-25T16:17:38.840
- **官方描述（原文）**：Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in WP Media WP Rocket wp-rocket allows Path Traversal.This issue affects WP Rocket: from n/a before 3.24.2.

### 44. CVE-2026-114346｜PrestaHelp / phsuperpack
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T15:17:37.170)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T15:17:37.170 / 2026-11-25T16:17:35.207
- **官方描述（原文）**：The phsuperpack module for PrestaShop is vulnerable to a missing authorization check. The controller at /module/phsuperpack/pack can be accessed without login, which allows an unauthenticated remote attacker to modify the module's data and create, edit, or delete products, including the complete deletion of a product with its translations, shop associations, stock, and images. This issue was fixed in version 3.0.26.

### 45. CVE-2026-136921｜indexzero / nconf
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T15:17:50.540)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T15:17:50.540 / 2026-11-25T19:17:37.980
- **官方描述（原文）**：nconf through 1.0.0-beta.2 contains a prototype pollution vulnerability in the Memory store merge() function in lib/nconf/stores/memory.js that lacks __proto__ key rejection. Attackers controlling merge keys like '__proto__:isAdmin' or nested __proto__ properties can inject properties into Object.prototype, altering application logic or causing errors.

### 46. CVE-2026-136917｜Part-DB / Part-DB-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T15:17:49.900)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T15:17:49.900 / 2026-11-25T19:17:37.843
- **官方描述（原文）**：Part-DB (Part-DB-server) before 2.20.6 contains an open redirect vulnerability in several controllers that pass user-supplied _redirect or redirect_back parameters to redirect() without validating local paths. Attackers can craft links to endpoints like /tools/batch_eda_edit using scheme-relative or protocol-relative values that bypass the nelmio_security guard, sending authenticated victims to attacker-controlled phishing sites.

### 47. CVE-2026-136907｜CESNET / libyang
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T15:17:48.283)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T15:17:48.283 / 2026-11-25T16:17:47.647
- **官方描述（原文）**：CESNET libyang through 6.4.13 contains a return of wrong status code vulnerability in ly_in_filepath() in src/in.c that reports success when a new file cannot be opened or mapped. Attackers who make an application switch a reused input handler to a nonexistent or empty file cause it to parse the previously loaded file's data as the requested input.

### 48. CVE-2026-136733｜EduardoPires / EquinoxProject
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T20:18:38.927)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T20:18:38.927 / 2026-11-25T20:18:39.090
- **官方描述（原文）**：A weakness has been identified in EduardoPires EquinoxProject up to 1.10. This vulnerability affects the function BuildToken of the file src/Equinox.Services.Api/appsettings.Development.json of the component JWT Bearer Authentication. This manipulation of the argument SecretKey with the input fmFGn5agHZkuG2N0e1zaEJIQtGVoNN5P causes hard-coded credentials. The attack is possible to be carried out remotely. The exploit has been made available to the public and could be used for attacks. The project was informed of the problem early through an issue report but has not responded yet.

### 49. CVE-2026-136692｜dayrui / XunRuiCMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T13:17:28.970)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T13:17:28.970 / 2026-11-25T15:17:47.047
- **官方描述（原文）**：A vulnerability was identified in dayrui XunRuiCMS up to 4.7.4. The impacted element is the function down of the file dayrui/Fcms/Library/Api.php of the component Attachment Download API. Such manipulation of the argument ID leads to unrestricted upload. The attack may be performed from remote. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 50. CVE-2026-135225｜MongoDB / Ruby Driver
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T18:18:50.740)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.7 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T18:18:50.740 / 2026-11-25T20:15:25.900
- **官方描述（原文）**：An information exposure weakness in the connection string handling of the MongoDB Ruby Driver can place credential material from the application's own configuration into the text of a parsing error, where an existing redaction control does not apply. A party able to read the application's error output or logs may thereby obtain database credential text together with deployment coordinates. The condition arises entirely within the embedding application process and requires no database authentication.

### 51. CVE-2026-135139｜MongoDB / Ruby Driver
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T18:18:50.153)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T18:18:50.153 / 2026-11-25T20:18:36.900
- **官方描述（原文）**：Mongoid contains an incorrect authorization weakness in the handling of caller-supplied filters for bulk removal through a referenced association. Conditions already attached to the association can take precedence over the filter the caller supplied, so records the caller did not select may be removed. A user with basic privileges in an application built on the library may cause unintended removal of records belonging to the same parent record.

### 52. CVE-2026-133465｜nicolargo / glances
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T19:17:32.867)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T19:17:32.867 / 2026-11-25T20:18:34.213
- **官方描述（原文）**：Glances is an open-source system cross-platform monitoring tool. In versions prior to 4.5.7, the on-alert action command tokenizer in secure.py treats quote characters as argument boundaries without escaping. A monitored stat value, such as a mount point name, that is quoted in an action command template can contain a quote character that breaks out of its quote boundary and injects additional arguments into the process the action invokes. No shell operator is needed for this attack. This issue has been fixed in version 4.5.7.

### 53. CVE-2026-136723｜slowlyo / owl-admin
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-25T19:17:36.783)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-25T19:17:36.783 / 2026-11-25T20:18:38.550
- **官方描述（原文）**：A security flaw has been discovered in slowlyo owl-admin up to 4.7.6. This issue affects the function saveData of the file src/Services/AdminUserService.php of the component User Management. Performing a manipulation of the argument roles results in missing authorization. The attack is possible to be carried out remotely. The exploit has been released to the public and may be used for attacks. Upgrading to version 4.7.7 is capable of addressing this issue. The patch is named 762a32a374f68cd2cbad12c0d710dcd537f3b127. Upgrading the affected component is advised.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-133469｜Vates / Xen Orchestra
- **Title**：Vates Xen Orchestra Improper Validation of Specified Type of Input Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)、DELTA_EXPLOIT_ESCALATION(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01101 / percentile=0.65258
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Vates Xen Orchestra contains an improper validation of specified type of input vulnerability that could allow an unauthenticated attacker to bypass authentication and perform actions with administrative privileges via a specially crafted authentication token containing an empty JSON object.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-133323｜Mitel / MiCollab
- **Title**：Mitel MiCollab OS Command Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.02546 / percentile=0.85725
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab contains an improper neutralization of special elements used in an OS command (OS command injection) vulnerability in its Audio, Web, and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute arbitrary system commands.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-133303｜Mitel / MiCollab
- **Title**：Mitel MiCollab XML Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00515 / percentile=0.37111
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab contains an XML injection vulnerability in its Audio, Web, and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute arbitrary commands using pre-staged malicious content.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-103406｜Hewlett Packard Enterprise (HPE) / Juniper Session Smart Conductor and Session Smart Router
- **Title**：Hewlett Packard Enterprise (HPE) Juniper Session Smart Conductor and Session Smart Router OS Command Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.0086 / percentile=0.56019
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Hewlett Packard Enterprise (HPE) Juniper Session Smart Conductor and Session Smart Router contain an OS command injection vulnerability that could allow a remote attacker to execute arbitrary commands as root via a specially crafted salt minion ID.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2025-41450｜Danfoss / AK-SM 800A Series
- **Title**：Danfoss AK-SM 800A Series Improper Authentication Vulnerability
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.00513 / percentile=0.37031
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-12-09
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Danfoss AK-SM 800A Series contains an improper authentication vulnerability that could allow an attacker to generate a web report exposing sensitive information, including internal IP addresses, usernames, and store names.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2023-25915｜Danfoss / AK-SM 800A Series
- **Title**：Danfoss AK-SM 800A Series Improper Input Validation Vulnerability
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Danfoss AK-SM 800A Series contains an improper input validation vulnerability that could allow a remote attacker to run arbitrary commands on the affected system.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 7. CVE-2023-25914｜Danfoss / AK-SM 800A Series
- **Title**：Danfoss AK-SM 800A Series Path Traversal Vulnerability
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Danfoss AK-SM 800A Series contains a path traversal vulnerability that could allow an attacker to access and read underlying server system files via the XML interface.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 8. CVE-2026-133324｜Mitel / MiCollab
- **Title**：Mitel MiCollab Not Failing Securely Vulnerability
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：0.00414 / percentile=0.273
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab contains a not failing securely vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to bypass authentication controls and perform unauthorized actions.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 9. CVE-2026-133311｜Mitel / MiCollab
- **Title**：Mitel MiCollab Weak Authentication Vulnerability
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 5.9 (MEDIUM)
- **EPSS**：0.00396 / percentile=0.2537
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-12-09
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab contains a weak authentication vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to access sensitive information using a specific system-generated random identifier or pre-staged content.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 10. CVE-2026-133275｜Mitel / MiCollab
- **Title**：Mitel MiCollab Unrestricted Upload of File with Dangerous Type Vulnerability
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：0.00315 / percentile=0.1686
- **CISA KEV**：listed=true / date_added=2026-11-25 / due_date=2026-11-28
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mitel MiCollab contains an unrestricted upload of file with dangerous type vulnerability in the Audio, Web and Video Conferencing (AWV) component due to insufficient file type validation that could allow an unauthenticated attacker to upload arbitrary files.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


### 其他 P1

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-132165 | P1 / 78 | Drupal / Core | 未確認 | 未確認 | listed=true / date_added=2026-11-24 / due_date=2026-11-27 | status=known_exploited / source=cisa_kev | Unknown |

## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-115560 | P3 / 60 | PHP Group / PHP | v4.0 9.2 (CRITICAL) | 0.86584 / percentile=0.99826 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-111218 | P3 / 56 | Netgate / pfSense CE | v4.0 8.6 (HIGH) | 0.20466 / percentile=0.98045 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-111215 | P3 / 56 | Netgate / pfSense CE | v4.0 8.6 (HIGH) | 0.22871 / percentile=0.98242 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-111214 | P3 / 56 | Netgate / pfSense CE | v4.0 8.6 (HIGH) | 0.32401 / percentile=0.98726 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-111224 | P3 / 50 | Netgate / pfSense CE | v4.0 7.7 (HIGH) | 0.16215 / percentile=0.97565 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-135400 | P3 / 38 | ever-co / ever-gauzy | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-135150 | P3 / 38 | Eclipse Foundation / Eclipse Ditto | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-133464 | P3 / 38 | seaweedfs / seaweedfs | v3.1 9.1 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-137057 | WATCH / 30 | ggml-org / llama.cpp | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-136916 | WATCH / 30 | danielbrendel / hortusfox-web | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-105609 | WATCH / 30 | Eclipse Foundation / Eclipse Che | v4.0 8.3 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-97180 | WATCH / 28 | ASSA ABLOY Seawing / SC-1000 WebConfig | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-82489 | WATCH / 28 | openIMIS / openIMIS | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-78114 | WATCH / 28 | Apache Software Foundation / Apache JSPWiki | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-77230 | WATCH / 28 | Camunda / Camunda 8 | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-137090 | WATCH / 28 | emanuelmoraes-dev / build-git-clone | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-137086 | WATCH / 28 | Teracom / TCW122B-CM | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-137043 | WATCH / 28 | TOTOLINK / N350RT | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-136835 | WATCH / 28 | Jenkins Project / Jenkins Script Security Plugin | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |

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
- EPSS 未確認：17；Exploitation status 未確認：6。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-11-26T09:01:53.722544+00:00`；Delta generated at：`2026-11-26T09:01:53.722544+00:00`。

---

## 可驗證資料來源

- **CVE-2026-133469** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133469) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133469) · [Vendor / Advisory (docs.vates.tech)](https://docs.vates.tech/security-advisories/advisories/2026/vates-sa-2026-062/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-133323** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133323) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133323) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-133303** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133303) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133303) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-103406** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-103406) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-103406) · [Vendor / Advisory (supportportal.juniper.net)](https://supportportal.juniper.net/s/article/2026-10-On-Demand-Security-Bulletin-Session-Smart-Router-and-Session-Smart-Conductor-Multiple-internally-discovered-vulnerabilities-resolved) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2025-41450** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-41450) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-41450) · [Vendor / Advisory (danfoss.com)](https://www.danfoss.com/en/service-and-support/coordinated-vulnerability-disclosure/danfoss-security-advisories/dsa-2025-03-01) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2023-25915** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2023-25915) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (danfoss.com)](https://www.danfoss.com/en/service-and-support/coordinated-vulnerability-disclosure/danfoss-security-advisories/dsa-2023-08-01) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2023-25914** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2023-25914) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (danfoss.com)](https://www.danfoss.com/en/service-and-support/coordinated-vulnerability-disclosure/danfoss-security-advisories/dsa-2023-08-01) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-133324** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133324) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133324) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-133311** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133311) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133311) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-133275** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133275) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133275) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-115560** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115560) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-115560)
- **CVE-2026-111218** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-111218) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-111218)
- **CVE-2026-111215** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-111215) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-111215)
- **CVE-2026-111214** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-111214) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-111214)
- **CVE-2026-111224** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-111224) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-111224)
- **CVE-2026-132165** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132165) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (drupal.org)](https://www.drupal.org/sa-core-2026-017) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-135400** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135400)
- **CVE-2026-135150** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135150)
- **CVE-2026-133464** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133464)
- **CVE-2026-137057** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137057)
- **CVE-2026-136916** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136916)
- **CVE-2026-105609** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-105609)
- **CVE-2026-97180** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97180)
- **CVE-2026-82489** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82489)
- **CVE-2026-78114** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-78114)
- **CVE-2026-77230** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77230)
- **CVE-2026-137090** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137090)
- **CVE-2026-137086** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137086)
- **CVE-2026-137043** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137043)
- **CVE-2026-136835** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136835)
- **CVE-2026-136823** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136823)
- **CVE-2026-136706** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136706) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-136706)
- **CVE-2026-135888** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135888)
- **CVE-2026-135224** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135224)
- **CVE-2026-135146** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135146)
- **CVE-2026-133973** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133973)
- **CVE-2026-133972** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133972)
- **CVE-2026-133971** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133971)
- **CVE-2026-133467** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133467)
- **CVE-2026-133336** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133336)
- **CVE-2026-133335** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133335)
- **CVE-2026-129968** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129968)
- **CVE-2026-125812** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125812)
- **CVE-2026-114346** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-114346)
- **CVE-2026-136921** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136921)
- **CVE-2026-136917** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136917)
- **CVE-2026-136907** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136907)
- **CVE-2026-136733** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136733)
- **CVE-2026-136692** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136692)
- **CVE-2026-135225** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135225)
- **CVE-2026-135139** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135139)
- **CVE-2026-133465** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133465)
- **CVE-2026-136723** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136723)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
