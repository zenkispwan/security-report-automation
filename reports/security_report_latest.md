# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**120** 筆符合目前門檻的重要變化；事件統計：CVSS_CHANGED=1、NEW_CVE=119。
- Intelligence 候選：**30** 筆；P1 **0**、P2 **0**、P3 **7**、WATCH **23**。
- Baseline：state / generated_at=2026-12-21T06:39:55.371958+00:00 / available=true。
- 目前 compact intelligence 中沒有 P1 項目。

## Daily Delta｜自上一份報告的重要變化

本次共有 **120** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-156537｜Guard-Core / guard-core
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:33.637)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:33.637 / 2026-12-21T17:18:18.400
- **官方描述（原文）**：Guard Core before 3.13.0 contains an authentication bypass vulnerability in the require_auth and api_key_auth decorators because validate_auth_header accepts any Bearer or Basic prefixed value without validating credentials. Unauthenticated remote attackers can send arbitrary Bearer, Basic, or API-key header values to access protected endpoints in FastAPI Guard and other adapter applications.

### 2. CVE-2026-156530｜Openpanel-dev / openpanel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:29.290)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:29.290 / 2026-12-21T15:38:30.400
- **官方描述（原文）**：OpenPanel before 3.38.0 contains a sandbox escape vulnerability in the webhook JavaScript template validator that allows project members with write access to execute host-realm code. Attackers can shadow globalThis and Reflect via callback parameters and rebind built-ins under allowlisted method names to reach the host Function, executing commands and reading worker database, ClickHouse and Redis credentials.

### 3. CVE-2026-156316｜floci-io / floci
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:55.047)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00963 / percentile=0.63456
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:55.047 / 2026-12-21T20:18:38.700
- **官方描述（原文）**：Floci 1.5.10 before 2.7.0 contains an improper privilege management vulnerability in CodeBuild emulation that allows unauthenticated attackers to take over the Docker host. Attackers can set privilegedMode in CreateProject or privilegedModeOverride in StartBuild to run privileged build containers, mount host block devices, and execute commands as root.

### 4. CVE-2026-156281｜TOTOLINK / CA3000X-PoE
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:02.987)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01487 / percentile=0.75472
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:02.987 / 2026-12-21T15:38:03.270
- **官方描述（原文）**：A weakness has been identified in TOTOLINK CA3000X-PoE 9.4.0cu.905. This affects an unknown function of the file /usr/sbin/shttpd of the component shttpd Request Dispatcher. Executing a manipulation of the argument t/p can lead to improper authentication. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks.

### 5. CVE-2026-156256｜Linksys / Velop LN1100
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:01.850)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.04158 / percentile=0.91379
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:01.850 / 2026-12-21T15:38:02.073
- **官方描述（原文）**：A vulnerability was detected in Linksys Velop LN1100 1.0.9.216616/1.0.1.213146/1.0.8.216033. Affected is the function sub_13778 of the file /usr/bin/btsetup of the component BLE btsetup Provisioning GATT Service. Performing a manipulation of the argument X-JNAP-Authorization results in os command injection. The attack can be initiated remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 6. CVE-2026-155390｜ShaneIsrael / fireshare
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T18:19:58.233)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T18:19:58.233 / 2026-12-21T22:27:03.357
- **官方描述（原文）**：Fireshare facilitates self-hosted media and link sharing. Prior to version 1.7.9, an SSRF vulnerability where logged-in people can direct the server to send GET requests to arbitrary IP addresses or websites and even obtain the info downloaded through a separate API call, causing undesired information leaks and actions by malicious actors. If LDAP is not enabled, admin privilege is required to exploit this vulnerability. If LDAP is enabled with LDAP_ADMIN_GROUP properly set, then both non-admins and admins can exploit this vulnerability. This issue has been patched in version 1.7.9.

### 7. CVE-2026-150277｜dedicatedcode / reitti
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:18:53.797)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:18:53.797 / 2026-12-21T22:27:03.357
- **官方描述（原文）**：Reitti is a personal location tracking and analysis application. Reitti allows users to create custom map styles. Prior to version 5.8.0, two independent flaws combine into a complete attack chain. First, missing authorization check on the `shared` parameter.`MapStylesSettingsController.buildFromParams()` reads `shared` directly from request parameters and does not check the caller's role. An ordinary `ROLE_USER` can create a style with `shared=TRUE`. Second, style names cause stored XSS. `MapStyleControllerAdvice` serializes all styles to JSON, and six templates write that JSON into a `<script>` block using the unescaped Thymeleaf expression `/*[(${mapStylesJson})]*/`. A style name containing `</script><script>...</script>` closes the script block and executes arbitrary JavaScript. Because `findAll()` returns shared styles to all users, an ordinary user can plant persistent script that executes in other users' sessions, including administrators'. The attacker does not need to send a link or lure the victim into clicking an attacker-controlled link; the victim only needs to use Reitti normally. Version 5.8.0 patches the issue.

### 8. CVE-2026-94552｜phaag / nfdump
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T20:19:41.370)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T20:19:41.370 / 2026-12-21T22:08:40.730
- **官方描述（原文）**：nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network devices. Prior to version 1.7.9, `nfcapd` accepts an IPFIX Options Template whose attacker-controlled field lengths make the 16-bit cumulative record offset wrap from 65,535 to zero. A second IPFIX data set selecting that template reaches an integer division by the wrapped `optionSize` before the existing zero check. The process terminates with `SIGFPE`. The trigger consists of two UDP datagrams, 34 and 21 bytes. No authentication, local account, file upload, or collector-operator action is required after the listener accepts the exporter's source address. The same root cause reaches two handlers: NBAR option data and interface-name option data. There is no evidence of memory corruption, data disclosure, or code execution. The proven impact is repeatable denial of service of the collector process. Version 1.7.9 contains a patch.

### 9. CVE-2026-75073｜NASA-AMMOS / MMGIS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T16:18:40.480)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T16:18:40.480 / 2026-12-21T22:08:40.730
- **官方描述（原文）**：MMGIS through 5.5.5 contains an authorization bypass vulnerability in the POST /api/draw/merge endpoint, which checks that the caller may edit the destination Draw file but does not check that the polygon features being merged belong to that file. An authenticated user can merge features from another user's private Draw file into their own file, copying the victim's geometry, and with a victim feature as prop_id its properties, into a file the attacker can read.

### 10. CVE-2026-75069｜NASA-AMMOS / MMGIS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T16:18:39.690)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T16:18:39.690 / 2026-12-21T22:08:40.730
- **官方描述（原文）**：MMGIS before 5.5.5 contains an authorization bypass vulnerability in the POST /api/files/getfile endpoint, where a request with an array of Draw file IDs is authorized if at least one of the files is readable by the caller, after which the features of every listed file are returned. An authenticated user can include one of their own file IDs alongside the ID of another user's private Draw file to read the private file's contents.

### 11. CVE-2026-156777｜yiisoft / db-pgsql
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T18:20:24.887)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T18:20:24.887 / 2026-12-21T22:09:51.460
- **官方描述（原文）**：Yiisoft db-pgsql 2.0.0 before 2.1.0 contains an SQL injection vulnerability in MultiRangeValueBuilder::build() that concatenates multirange array elements into a quoted SQL literal without escaping or parameter binding. Authenticated users controlling array values passed to PostgreSQL multirange columns via insert(), insertBatch(), update() or upsert() can close the literal and append SQL to change their role or copy password hashes.

### 12. CVE-2026-156674｜sinamics / ztnet
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:19:03.493)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:19:03.493 / 2026-12-21T22:27:03.357
- **官方描述（原文）**：ZTNET is a self-hosted panel for managing ZeroTier controllers and Central accounts. Prior to version 0.8.6, its tRPC endpoint `org.getOrgById` only verifies that the caller is a READ_ONLY (lowest-privilege) member of the target organization, and then queries via Prisma `include: { users: true, webhooks: true, ... }` and returns verbatim all scalar fields of every `User` row in the organization. Any user holding the READ_ONLY role can, with a single HTTP request, obtain the bcrypt password hashes, `twoFactorSecret`, `tempPassword`, `twoFactorRecoveryCodes`, and other credential material of the organization administrator and other members. Version 0.8.6 patches the issue.

### 13. CVE-2026-156558｜LewisOrton / tailremote
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:36.200)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.4 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:36.200 / 2026-12-21T17:18:19.453
- **官方描述（原文）**：TailRemote 2.0.0 before 2.3.0 on Linux contains a missing authentication vulnerability in the loopback control API that trusts requests based only on loopback peer address. Other local users can send POST /api/direct without a token to enable the Direct Network listener and obtain the access token, then control the victim's desktop session.

### 14. CVE-2026-156548｜0xJacky / nginx-ui
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:34.023)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:34.023 / 2026-12-21T17:18:18.550
- **官方描述（原文）**：Nginx UI before 2.9.0 contains a missing authorization vulnerability in the cluster node proxy middleware that allows authenticated users to bypass secure-session step-up by sending an X-Node-ID header. Attackers without fresh OTP or passkey verification can invoke protected peer operations like configuration writes, nginx restart, and auto-backups that upload encrypted backups and decryption keys to attacker-chosen S3 endpoints.

### 15. CVE-2026-156535｜Openpanel-dev / openpanel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:32.250)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:32.250 / 2026-12-21T15:38:33.380
- **官方描述（原文）**：OpenPanel before 3.0.0 contains an authentication bypass in password-protected public share links because the tRPC share router and share service treat the mere presence of an unsigned shared-{type}-{shareId} cookie as proof of password verification. Unauthenticated attackers who know a public shareId can send an arbitrary cookie value to access protected overviews, dashboards, reports, visitor lists, and live analytics.

### 16. CVE-2026-156534｜docling-project / docling
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:31.063)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:31.063 / 2026-12-21T16:17:21.683
- **官方描述（原文）**：Docling before 2.142.1 contains an improper handling of highly compressed data vulnerability in ImageResourceLoader that allows attackers to exhaust memory by supplying decompression bomb images. Attackers can embed a small PNG declaring about 170 million pixels in HTML, Markdown, AsciiDoc or JATS documents with image fetching enabled, consuming over 2 GB per image and denying service.

### 17. CVE-2026-156347｜TOTOLINK / A950RG
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:22.393)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.01892 / percentile=0.80747
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:22.393 / 2026-12-21T15:38:23.563
- **官方描述（原文）**：A vulnerability has been found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. The affected element is the function parse_upgserver_info of the file /bin/cloudupdate_check of the component cloudupdate_check. The manipulation of the argument magicid/url leads to os command injection. It is possible to initiate the attack remotely. The exploit has been disclosed to the public and may be used.

### 18. CVE-2026-156338｜TOTOLINK / A950RG
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:15.760)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.01171 / percentile=0.69128
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:15.760 / 2026-12-21T15:38:17.733
- **官方描述（原文）**：A vulnerability has been found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. This affects the function setPortForwardRules in the library /lib/cste_modules/firewall.so of the component Firewall. Such manipulation of the argument Comment leads to stack-based buffer overflow. It is possible to launch the attack remotely. The exploit has been disclosed to the public and may be used.

### 19. CVE-2026-156241｜Linksys / Velop LN1100
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:39.627)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.03738 / percentile=0.90434
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:39.627 / 2026-12-21T15:38:00.740
- **官方描述（原文）**：A security flaw has been discovered in Linksys Velop LN1100 1.0.9.216616. This impacts the function BTRequestGetSmartConnectStatus of the file /etc/init.d/run_central.sh of the component JNAP Action Handler. Performing a manipulation of the argument pin results in os command injection. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 20. CVE-2026-156238｜Linksys / Velop LN1100
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:38.610)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.02008 / percentile=0.81936
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:38.610 / 2026-12-21T15:38:00.447
- **官方描述（原文）**：A vulnerability was found in Linksys Velop LN1100 1.0.9.216616. The affected element is the function Ol_SetSmartConnectServer in the library libolympus_api.so of the component SmartConnect. The manipulation of the argument uuid results in os command injection. The attack can be executed remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 21. CVE-2026-156225｜Edimax / BR-6208AC
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:35.183)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00561 / percentile=0.48201
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:35.183 / 2026-12-21T15:37:59.197
- **官方描述（原文）**：A vulnerability was detected in Edimax BR-6208AC up to 1.03. Impacted is the function formPPPoESetup of the file /www/form/form_wan.cgi of the component PPPoE Configuration Handler. The manipulation of the argument pppUserName results in stack-based buffer overflow. The attack may be launched remotely. The exploit is now public and may be used.

### 22. CVE-2026-156219｜Linksys / WRT320N
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:33.400)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.01001 / percentile=0.64655
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:33.400 / 2026-12-21T15:37:57.887
- **官方描述（原文）**：A flaw has been found in Linksys WRT320N 1.0.05.002. This affects the function validate_forward_single of the file apply.cgi of the component Single Port Forwarding Validator. Executing a manipulation of the argument enable can lead to buffer overflow. The attack can be executed remotely. The exploit has been published and may be used.

### 23. CVE-2026-156216｜D-Link / DAP-2310
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:32.590)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.01801 / percentile=0.79717
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:32.590 / 2026-12-21T15:37:57.667
- **官方描述（原文）**：A weakness has been identified in D-Link DAP-2310 1.00_o772. Impacted is the function ExeShell of the file /sbin/atp of the component Web Backend. This manipulation of the argument exeshell causes os command injection. The attack may be initiated remotely. The exploit has been made available to the public and could be used for attacks.

### 24. CVE-2026-156187｜yaronf / httpsign
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:26.657)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：0.00323 / percentile=0.26922
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:26.657 / 2026-12-21T15:37:56.170
- **官方描述（原文）**：Yaronf httpsign before 0.7.1 contains an integrity check validation bypass in WrapHandler and Client that skips Content-Digest body verification when components carry key or tr parameters. Attackers positioned between signer and verifier can replace the message body while forwarding original signature fields, causing verification to succeed over tampered content.

### 25. CVE-2026-156184｜Zipstack / unstract
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:26.010)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00693 / percentile=0.54652
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:26.010 / 2026-12-21T15:37:55.990
- **官方描述（原文）**：Unstract before 0.207.0 uses a default INTERNAL_SERVICE_API_KEY that allows unauthenticated attackers to bypass authentication on internal API paths. Attackers can send the default bearer token with any X-Organization-ID header to internal views like /internal/v1/api-deployments/ and read other tenants' records.

### 26. CVE-2026-155816｜MladenSU / cli-mcp-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:18:57.883)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:18:57.883 / 2026-12-21T20:18:34.077
- **官方描述（原文）**：cli-mcp-server through 0.2.5 contains a path confinement bypass vulnerability in the _is_path_safe function, which checks that a resolved path is inside ALLOWED_DIR with a plain string prefix comparison and no path separator boundary. Attackers who can supply commands to the run_command tool, such as through a prompt-injected MCP client, can use the default allowlisted commands like cat and ls to read and list files in any sibling directory whose name begins with the ALLOWED_DIR path, for example /app2 or /app-backup when ALLOWED_DIR is /app.

### 27. CVE-2026-155758｜Google / AngularJS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:18:57.270)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:18:57.270 / 2026-12-21T22:08:40.730
- **官方描述（原文）**：A Cross-Site Scripting (XSS) vulnerability has been identified in AngularJS, which allows attackers to run arbitrary JavaScript in an application's origin, when a user clicks an '<area>' element (the clickable region of an image map) whose link URL the attacker controls. AngularJS sanitizes link URLs that aren't trusted, such as the 'href' of '<a>' and '<area>' elements, so that 'javascript:' URLs can't run. However, due to a bug, the 'href' of '<area>' elements is not sanitized when bound with attribute interpolation, 'ngHref' or 'ngAttrHref', so an attacker who controls such a URL can run arbitrary JavaScript in the application's origin when a user clicks the area. This issue affects AngularJS versions 1.0.5 to 1.0.8 and 1.1.3 and greater. Note: The AngularJS project was already End-of-Life when this CVE was published and will not receive any updates to address this issue. For more information see the End-of-Life announcement (https://docs.angularjs.org/misc/version-support-status).

### 28. CVE-2026-87751｜Unknown / WooCommerce Live Preview
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:19:11.540)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00342 / percentile=0.29355
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:19:11.540 / 2026-12-21T22:09:51.460
- **官方描述（原文）**：The WooCommerce Live Preview WordPress plugin before 3.0.0 does not validate the type or extension of uploaded files before writing them to a publicly accessible directory, allowing unauthenticated users to upload arbitrary files, including PHP ones, and run code on the server. On hosts that prevent PHP execution in the uploads directory, the same flaw still allows arbitrary HTML and SVG files to be hosted on the site, leading to stored XSS.

### 29. CVE-2026-86704｜Unknown / PasswordFree
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:19:11.207)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00186 / percentile=0.08205
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:19:11.207 / 2026-12-21T22:09:51.460
- **官方描述（原文）**：The PasswordFree WordPress plugin before 1.1.8 does not correctly verify the login code on one of its REST routes, allowing unauthenticated attackers to obtain a session for any user of the site, including administrators.

### 30. CVE-2026-85269｜Google Cloud / Dataproc Metastore
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:19:11.063)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:19:11.063 / 2026-12-21T22:08:40.730
- **官方描述（原文）**：A Deserialization of Untrusted Data vulnerability in the Thrift metastore expression processing component in Google Cloud Dataproc Metastore (2.3.6 and 3.1.2) prior to 2026-11-26 and Cloud Dataproc (2.3) image versions prior to 2.3.42 on Google Cloud Platform allows an unauthenticated attacker with network access to the Thrift endpoint to execute arbitrary code using a crafted serialized partition filter expression. This vulnerability was patched on 26 November 2026 for the managed Dataproc Metastore service, and no customer action is needed for managed instances.

### 31. CVE-2026-70625｜Teable / Teable
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T21:18:11.910)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T21:18:11.910 / 2026-12-21T22:09:51.460
- **官方描述（原文）**：Teable self-hosted 1.7.0 through 1.10.0, including release build release.2026-12-19T13-35-10Z.4428, contains an insecure default initialization vulnerability in the backend authentication configuration that allows unauthenticated remote attackers to forge valid authentication tokens. When neither BACKEND_JWT_SECRET nor SECRET_KEY is set, the backend signs and verifies JWTs with a built-in secret that is published in the project's public source code, and the instance starts with only a log warning. The vendor's standalone Docker example ships with SECRET_KEY commented out. An attacker who knows a valid user ID or base ID can sign a token with the public secret to impersonate that user, including an instance administrator, or to obtain owner permissions on that base, allowing them to read, modify, and delete its data.

### 32. CVE-2026-157039｜ZONE Wallet / Zone Wallet App
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T03:18:04.220)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T03:18:04.220 / 2026-12-22T03:18:04.220
- **官方描述（原文）**：The Zone Wallet App developed by ZONE Wallet has a Use of Weak Credentials vulnerability. Unauthenticated remote attackers can forge user identity credentials to replace a target user's biometric verification data, obtain a valid access token for that user and take over the account.

### 33. CVE-2026-157037｜ZONE Wallet / Zone Wallet App
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T03:18:03.877)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T03:18:03.877 / 2026-12-22T03:18:03.877
- **官方描述（原文）**：The Zone Wallet App developed by ZONE Wallet has a Missing Authorization vulnerability. Unauthenticated remote attackers can forge identity credentials and invoke functions not intended for them to change account binding information and take over accounts.

### 34. CVE-2026-157032｜OpenSignLabs / OpenSign
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T03:18:02.900)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T03:18:02.900 / 2026-12-22T03:18:03.070
- **官方描述（原文）**：OpenSign before 3.3.1 contains an improper restriction of excessive authentication attempts vulnerability in the AuthLoginAsMail cloud function that allows unauthenticated attackers to obtain session tokens. Attackers who know a victim's email can request an OTP via SendOTPMailV1 and brute-force the 4-digit code to take over any account, including administrators.

### 35. CVE-2026-157031｜joeferner / redis-commander
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T03:18:02.717)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T03:18:02.717 / 2026-12-22T03:18:02.717
- **官方描述（原文）**：Redis-commander 0.7.0 before 1.0.2 contains a missing authentication vulnerability in createApp() that disables authentication when only SSO JWT sign-in is configured without static HTTP Basic credentials. Unauthenticated attackers can call API v3 and legacy routes directly or obtain session tokens via /api/v3/auth/sso or empty-credential signin to read, modify, delete keys and run Redis commands.

### 36. CVE-2026-156964｜khoj-ai / khoj
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T23:19:11.217)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T23:19:11.217 / 2026-12-21T23:19:11.217
- **官方描述（原文）**：Khoj 1.42.0 before 2.0.0 contains an insecure default configuration that exposes the computer service's VNC port 5900 on all interfaces with a hard-coded password. Unauthenticated remote attackers can log in to the VNC desktop and use passwordless sudo to gain root code execution and reach other Khoj services.

### 37. CVE-2026-156935｜SModelS / smodels
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T23:19:05.353)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T23:19:05.353 / 2026-12-21T23:19:05.353
- **官方描述（原文）**：SModelS before 3.3.0 contains an eval injection vulnerability in DatabaseServer.lookUpResult() that allows unauthenticated attackers to execute code by sending crafted query packets. Attackers who can connect to the unauthenticated database server socket can place Python code in the last colon-separated query field to run code as the server user.

### 38. CVE-2026-156925｜ikaros-dev / ikaros
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T23:19:03.420)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T23:19:03.420 / 2026-12-21T23:19:03.587
- **官方描述（原文）**：Ikaros 0.11.0 before 1.2.7 contains a missing authentication vulnerability that allows unauthenticated attackers to access Spring Boot Actuator endpoints because /actuator/** requests match no security filter chain. Attackers can read management data, change logger levels, and retrieve the plaintext super-master password from /actuator/logfile to log in to the /console administration interface.

### 39. CVE-2026-156789｜Hacker-Valley-Media / Interceptor
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T18:20:27.737)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T18:20:27.737 / 2026-12-21T22:09:51.460
- **官方描述（原文）**：Interceptor before 2.1.2 contains a missing origin validation vulnerability in startWsServer that allows remote attackers to control the browser extension by connecting to daemon WebSocket port 19222 without Origin checks or credentials. Attackers can lure users to a malicious web page, or reach the port from the local network before 1.0.3, to send evaluate, cookies_get and screenshot actions to run script in tabs and read cookies and page content.

### 40. CVE-2026-156781｜authlib / joserfc
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T18:20:26.000)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T18:20:26.000 / 2026-12-21T20:18:47.193
- **官方描述（原文）**：Authlib joserfc 1.7.7 before 1.8.0 contains an incomplete denylist in OctBinding.import_from_bytes() that accepts certificates and prefixed public keys as HMAC secrets. Unauthenticated attackers who know public key material passed to OctKey.import_key() or an oct JWK k value can forge HS256 tokens the application accepts.

### 41. CVE-2026-156605｜TOTOLINK / A3700R
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T04:18:01.547)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T04:18:01.547 / 2026-12-22T04:18:01.807
- **官方描述（原文）**：A flaw has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. Affected by this issue is some unknown functionality of the file /cgi-bin/cstecgi.cgi of the component Web Management Interface. Executing a manipulation can lead to backdoor. The attack can be launched remotely. The exploit has been published and may be used.

### 42. CVE-2026-156603｜TOTOLINK / X6000R
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T04:18:00.973)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T04:18:00.973 / 2026-12-22T04:18:01.197
- **官方描述（原文）**：A security vulnerability has been detected in TOTOLINK X6000R 9.4.0cu.1360_B20241207. Affected is an unknown function of the file /usr/sbin/cloudupdate_check. Such manipulation leads to os command injection. It is possible to launch the attack remotely. The exploit has been disclosed publicly and may be used.

### 43. CVE-2026-156590｜D-Link / DIR-868L
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T02:19:13.243)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T02:19:13.243 / 2026-12-22T02:19:13.470
- **官方描述（原文）**：A security vulnerability has been detected in D-Link DIR-868L 2.03B01/2.05B02. Affected by this issue is some unknown functionality of the file IPV4.DSLITE.php of the component DS-Lite DHCPv6 AFTR Configuration Scripts. The manipulation leads to os command injection. The attack can be initiated remotely. The exploit has been disclosed publicly and may be used.

### 44. CVE-2026-156589｜TRENDnet / TV-IP751WIC
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T01:18:08.760)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T01:18:08.760 / 2026-12-22T01:18:09.083
- **官方描述（原文）**：A weakness has been identified in TRENDnet TV-IP751WIC 1.03.03. Affected by this vulnerability is the function landap_authentication of the file /bin/lanconfig. Executing a manipulation can lead to stack-based buffer overflow. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks.

### 45. CVE-2026-156588｜TRENDnet / TEW-751DR
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T01:18:08.493)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T01:18:08.493 / 2026-12-22T01:18:08.720
- **官方描述（原文）**：A security flaw has been discovered in TRENDnet TEW-751DR 1.03B03. Affected is the function genacgi_main of the file /htdocs/cgibin of the component UPnP Event Handler. Performing a manipulation of the argument service results in os command injection. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks.

### 46. CVE-2026-156587｜TRENDnet / TV-IP121W
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T01:18:08.230)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T01:18:08.230 / 2026-12-22T01:18:08.457
- **官方描述（原文）**：A vulnerability was identified in TRENDnet TV-IP121W 1.1.1 Build 36. This impacts an unknown function. Such manipulation leads to hard-coded credentials. The attack may be performed from remote. The exploit is publicly available and might be used.

### 47. CVE-2026-156577｜alerta / alerta
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:40.173)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:40.173 / 2026-12-21T18:20:19.257
- **官方描述（原文）**：Alerta 8.6.0 before 9.1.1 contains a missing authorization vulnerability in the permission decorator that lets unauthenticated attackers reach write and admin API routes. When AUTH_REQUIRED and ALLOW_READONLY are enabled, attackers can call routes like DELETE /key/<key> and PUT /perm/<perm_id>, list users, and reset administrator passwords to take over the instance.

### 48. CVE-2026-156570｜xtekky / gpt4free
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:38.703)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:38.703 / 2026-12-21T20:18:41.977
- **官方描述（原文）**：gpt4free through 9.2.8 contains a missing authentication vulnerability in the POST /mcp JSON-RPC endpoint that allows unauthenticated remote attackers to execute shell commands via the shell_execute tool. Attackers can send a tools/call request to containerized deployments lacking G4F_API_KEY, where safe mode is disabled, to run arbitrary commands as the container user.

### 49. CVE-2026-156569｜webmin / webmin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:38.493)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:38.493 / 2026-12-21T18:20:18.623
- **官方描述（原文）**：Webmin through 2.680 contains an authentication bypass vulnerability in miniserv's full PAM conversation login that allows unauthenticated attackers to forge successful logins via whitespace field injection. Attackers can insert spaces and extra fields into the Host header or username so a failed PAM login is parsed as success, gaining root sessions and executing OS commands.

### 50. CVE-2026-156555｜WGDashboard / WGDashboard
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:35.490)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:35.490 / 2026-12-21T18:20:17.500
- **官方描述（原文）**：WGDashboard before 4.3.5 contains a race condition in the auth_req hook that stores API key validation in process-wide DashboardConfig.APIAccessed state, enabling authentication bypass. Unauthenticated attackers can send invalid login requests to POST /api/authenticate while a valid API key request runs concurrently, obtaining an administrator session.

### 51. CVE-2026-156554｜daptin / daptin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:35.267)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:35.267 / 2026-12-21T17:18:19.080
- **官方描述（原文）**：Daptin before 0.13.85 contains an authentication bypass vulnerability that allows unauthenticated attackers to impersonate administrators by writing to an exposed, unauthenticated Olric cache listener. Attackers can store forged jwt-prefixed tokens that CheckExtractedJWT() accepts without signature validation, or delete OTP and rate-limit keys to replay one-time codes.

### 52. CVE-2026-156532｜Openpanel-dev / openpanel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:30.633)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:30.633 / 2026-12-21T18:20:16.323
- **官方描述（原文）**：OpenPanel before 3.16.2 decodes images fetched from caller-supplied URLs in its unauthenticated /misc/og and /misc/favicon endpoints with sharp (libvips), which selects its decoder by magic bytes despite a Content-Type check. Remote attackers can serve crafted images that trigger libvips memory corruption, executing code in the API container and accessing secrets and the database.

### 53. CVE-2026-156489｜pydantic / logfire
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:18:58.950)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.0086 / percentile=0.60336
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:18:58.950 / 2026-12-21T22:09:51.460
- **官方描述（原文）**：When an application instrumented with logfire.instrument_mcp() from the Logfire Python SDK calls a tool of an MCP server, the name of the tool is used as part of the message template of the created span. As this name is provided by the MCP server, the message template used by Logfire can be controlled by the server, which can result in denial of service or arbitrary code execution. With version 1 of the mcp package, instrument_mcp() wraps the BaseSession.send_request() method to create a span for every request. For tool calls, the wrapper appends the name of the tool to the string passed to Logfire.span() as the message template, which is then formatted using the attributes of the span. These attributes include the request object. Logfire message templates follow the str.format() syntax, meaning fields can perform attribute and item lookups on these attributes, and can specify a format spec. A tool call is affected if the MCP server isn't trusted and the tool is called using the name advertised by the server, for example when the application lists the tools of the server with session.list_tools() and passes one of the returned names to session.call_tool(). Version 2 of the mcp package isn't affected, as instrument_mcp() does nothing there. The Claude Agent SDK integration built the message template of tool spans in a similar way, and was fixed in the same commit. Affected are applications using logfire.instrument_mcp() with version 1 of the mcp package, and calling tools of MCP servers they don't trust (such as remote or sandboxed servers). The impact is data disclosure if the attacker gains access to the formatted logs, arbitrary code execution under some conditions, and denial of service with certain complex string formatting patterns. The issue was fixed in commit 473677179b1e47308fcd87210ef2177e1caa8ac5. Message template formatting was further restricted in commits 137643a582fe978e122ece1a5c5bdd6e09ab91dc (6.0.1) and 0cac3ba7a049686b329ab334343e820dac593788 (6.1.0). As a workaround, only connect to trusted MCP servers, or validate the names of the tools (e.g. against the [a-zA-Z0-9_-]+ pattern) before calling them.

### 54. CVE-2026-156488｜pydantic / logfire
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:18:58.757)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00838 / percentile=0.59611
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:18:58.757 / 2026-12-21T22:09:51.460
- **官方描述（原文）**：When an application logs a user-controlled mapping through the LogfireLoggingHandler of the Logfire Python SDK, as in logger.info('signup from %(username)s', json_body), the keys of the mapping can overwrite the attributes the handler uses internally. As a result, the message template used by Logfire can be user-controlled, which can result in denial of service or arbitrary code execution. When a mapping is passed as the args of a logging call, the fill_attributes() method merges all of its keys into the attributes of the log record, after having set the attributes Logfire uses internally (such as the message and the message template). emit() then reads the message template back from the merged attributes and passes it to Logfire.log(), which under some conditions formats it using the attributes of the record. Logfire message templates follow the str.format() syntax, meaning fields can perform attribute and item lookups on these attributes, and can specify a format spec. Two kinds of logging calls are affected if the keys of the mapping are user-controlled (e.g. a parsed JSON body): a '%(key)s' style message with a mapping as args, such as logger.info('signup from %(username)s', json_body), and a message without any placeholder with a mapping as args, such as logger.info('webhook received', payload). Positional arguments, as in logger.info('form: %s', form), and the 'extra' argument aren't affected. The Loguru handler (only with enqueue=True) and the structlog processor are affected in a similar way, when user-controlled keys are passed as keyword arguments. The impact is data disclosure if the attacker gains access to the formatted logs, arbitrary code execution under some conditions, and denial of service with certain complex string formatting patterns. The issue was fixed in commit 342a5122117345abd03ebc42711620ca4fa0f2e6. Message template formatting was further restricted in commits 137643a582fe978e122ece1a5c5bdd6e09ab91dc (6.0.1) and 0cac3ba7a049686b329ab334343e820dac593788 (6.1.0). As a workaround, don't pass mappings with user-controlled keys as logging args: pass them as a positional argument, as in logger.info('form: %s', form), or remove the keys starting with 'logfire.' beforehand.

### 55. CVE-2026-156441｜Quantum / CatDV
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:26.247)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00597 / percentile=0.50124
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:26.247 / 2026-12-22T05:20:07.533
- **官方描述（原文）**：Quantum CatDV Server before 10.8.1 does not properly restrict creation of user accounts. A remote attacker can create an account (e.g., an administrator user account) and use it to obtain authenticated access to the application, as exploited in the wild in December 2026. This product was formerly named Square Box (aka Squarebox) CatDV.

### 56. CVE-2026-156317｜floci-io / floci
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:55.273)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00936 / percentile=0.62629
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:55.273 / 2026-12-21T18:20:15.380
- **官方描述（原文）**：Floci 1.5.8 before 2.7.0 contains an external control of file path vulnerability in Lambda hot-reload that allows unauthenticated attackers to access the Docker host filesystem. Attackers can call CreateFunction or UpdateFunctionCode with Code.S3Bucket set to hot-reload and an absolute host path in Code.S3Key to bind-mount it at /var/task, reading host files and writing them before 2.2.0.

### 57. CVE-2026-156302｜securo-finance / securo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:51.763)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00416 / percentile=0.37667
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:51.763 / 2026-12-21T18:20:14.543
- **官方描述（原文）**：Securo 0.15.0 before 0.19.0 contains a stored cross-site scripting vulnerability because _validate_file in attachment_service.py checks only extension and size, trusting uploader-supplied Content-Type. Authenticated members with write access can upload HTML named invoice.pdf with type text/html, stealing other members' localStorage session tokens when opened.

### 58. CVE-2026-156301｜saifyxpro / HeadlessX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:51.570)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00719 / percentile=0.55631
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:51.570 / 2026-12-21T20:18:37.743
- **官方描述（原文）**：HeadlessX before 2.2.0 contains a default credentials vulnerability where its Docker Compose stack exposes PostgreSQL and Redis on all interfaces with weak or no authentication. Unauthenticated network attackers can log in to PostgreSQL as postgres:postgres or connect to passwordless Redis to read or alter API keys, job results, and job queue state.

### 59. CVE-2026-156245｜TRENDnet / TEW-921DAP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:48.620)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.0129 / percentile=0.71831
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:48.620 / 2026-12-21T09:50:48.873
- **官方描述（原文）**：A flaw has been found in TRENDnet TEW-921DAP 2.13B02/2.18B03. This affects an unknown part of the file /www/cgi/ssi of the component Action Dispatcher. This manipulation causes missing authentication. The attack may be initiated remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 60. CVE-2026-156226｜Netis / NC63
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:35.457)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.0091 / percentile=0.61786
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:35.457 / 2026-12-21T09:50:35.683
- **官方描述（原文）**：A flaw has been found in Netis NC63 3.0.0.3327. The affected element is the function FUN_00402f84 of the file netis.cgi. This manipulation causes stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit has been published and may be used.

### 61. CVE-2026-156212｜TOTOLINK / A7100RU
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:31.483)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00977 / percentile=0.63938
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:31.483 / 2026-12-21T09:50:31.740
- **官方描述（原文）**：A vulnerability was found in TOTOLINK A7100RU up to 7.4cu.2313_B20191024. Affected by this issue is the function setDiagnosisCfg of the file /cgi-bin/cstecgi.cgi. Performing a manipulation of the argument ip results in stack-based buffer overflow. It is possible to initiate the attack remotely. The exploit has been made public and could be used.

### 62. CVE-2026-156211｜TOTOLINK / X5000R
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:31.110)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01263 / percentile=0.71283
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:31.110 / 2026-12-21T09:50:31.447
- **官方描述（原文）**：A vulnerability has been found in TOTOLINK X5000R 9.1.0cu.2350_B20230313/9.1.0cu.2415_B20250515. Affected by this vulnerability is an unknown functionality of the file /cgi-bin/cstecgi.cgi. Such manipulation of the argument p leads to improper authentication. The attack may be performed from remote. The exploit has been disclosed to the public and may be used.

### 63. CVE-2026-156196｜TOTOLINK / A720R
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:28.300)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00996 / percentile=0.64487
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:28.300 / 2026-12-21T09:50:28.567
- **官方描述（原文）**：A security vulnerability has been detected in TOTOLINK A720R 4.1.5cu.532_B20210610. The affected element is the function UploadCustomModule of the file /cgi-bin/cstecgi.cgi. Such manipulation of the argument File leads to missing authentication. The attack can be executed remotely. The exploit has been disclosed publicly and may be used.

### 64. CVE-2026-155815｜yzfly / mcp-python-interpreter
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:18:57.693)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:18:57.693 / 2026-12-21T22:09:51.460
- **官方描述（原文）**：mcp-python-interpreter versions 1.2.4 through 1.2.5 contain a missing authentication vulnerability in the streamable-http and sse transports, which bind to 0.0.0.0:8000 by default and expose the run_python_code tool without any authentication. The run_python_code tool passes caller-supplied Python to eval() and exec() in the server process with full builtins. When the HTTP transport is enabled, as it is by default in the project's Dockerfile with DNS rebinding protection disabled, any unauthenticated network client can complete the MCP handshake and call run_python_code to execute arbitrary code with the privileges of the server process.

### 65. CVE-2026-155389｜ShaneIsrael / fireshare
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T18:19:58.050)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T18:19:58.050 / 2026-12-21T22:27:03.357
- **官方描述（原文）**：Fireshare facilitates self-hosted media and link sharing. Prior to version 1.7.8, an unauthenticated LDAP Injection in app/server/fireshare/auth.py for the username field, allowing authentication bypass and directory enumeration. This issue has been patched in version 1.7.8.

### 66. CVE-2026-154685｜joomcoder.com / JoomCCK extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T17:18:15.467)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T17:18:15.467 / 2026-12-21T22:09:51.460
- **官方描述（原文）**：Joomla Extension - joomcoder.com - Privilege escalation through user group selection in Register field in JoomCCK extension 1.0-6.4.4 - The Register field of the Extended version accepted the user group of a new account from the request, allowing unauthenticated users to register an account in any user group, including Super Users, on sites that use the field in a form. The issue is fixed in version 6.4.5.

### 67. CVE-2026-154684｜joomcoder.com / JoomCCK extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T17:18:15.337)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T17:18:15.337 / 2026-12-21T22:09:51.460
- **官方描述（原文）**：Joomla Extension - joomcoder.com - Unauthenticated SQL injection in Multi-level select and Geo fields in JoomCCK extension 1.0-6.4.4 - Methods of the Multi-level select field and the Geo field of the Extended version could be called through the field AJAX endpoints without a permission check and used request values in database queries without proper escaping, allowing unauthenticated users to inject SQL. The issue is fixed in version 6.4.5.

### 68. CVE-2026-154683｜joomcoder.com / JoomCCK extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T17:18:15.157)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T17:18:15.157 / 2026-12-21T22:09:51.460
- **官方描述（原文）**：Joomla Extension - joomcoder.com - Unauthenticated OS command injection in Audio field in JoomCCK extension 1.0-6.4.4 - The file conversion method of the Audio field could be called through the field AJAX endpoints without a permission check and passed a file name to the shell without escaping, allowing unauthenticated users to execute operating system commands. The issue is fixed in version 6.4.5.

### 69. CVE-2026-154392｜Sonatype / Nexus Repository 3
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T17:18:12.727)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T17:18:12.727 / 2026-12-22T05:20:05.110
- **官方描述（原文）**：Nexus Repository 3 does not properly invalidate format-specific bearer tokens when a local user account is deleted. If an account with the same user ID is created later, a token issued for the deleted account can authenticate as the new account and gain its privileges.

### 70. CVE-2026-152738｜WebPros / Sitejet Builder for cPanel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T22:19:26.163)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T22:19:26.163 / 2026-12-21T22:27:03.357
- **官方描述（原文）**：Argument injection in Sitejet Builder for cPanel before 4.15.6 allows remote attackers to execute arbitrary commands as the hosting account user.

### 71. CVE-2026-152231｜Apache Software Foundation / Apache Syncope
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:36:08.580)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:36:08.580 / 2026-12-21T15:36:08.727
- **官方描述（原文）**：Improper neutralization of special elements used in an expression language statement ('expression language injection') vulnerability in Apache Syncope. Some annotations placed on Groovy Implementations are processed directly by the application framework, outside the sandbox. A delegated administrator with adequate entitlements could therefore craft a Groovy implementation that causes the server to execute arbitrary commands with the privileges of the Syncope process, or to read server configuration values. This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4. Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.

### 72. CVE-2026-147724｜Bricksforge / Bricksforge
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T05:20:04.503)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T05:20:04.503 / 2026-12-22T05:20:04.707
- **官方描述（原文）**：The Bricksforge plugin for WordPress is vulnerable to Unauthenticated Arbitrary File Upload leading to Remote Code Execution in all versions up to, and including, 4.1.0. Bricksforge's 3D Model element registers an 'add_attachment' hook that, for any newly created attachment ending in .zip, extracts the archive server-side with ZipArchive::extractTo() into the web-served directory wp-content/uploads/bricksforge/models/{attachment_id}/ (which has no .htaccess or index.php guard). The plugin only CHECKS that one archive entry name contains '.glb'/'.gltf'; it then extracts ALL entries - arbitrary .php files included - without validating entry names or extensions. Separately, the Pro Forms upload routes /wp-json/bricksforge/v1/form_file_upload and /form_submit are gated only by a wp_rest nonce, which is exposed to unauthenticated visitors. Chaining both, an unauthenticated attacker submits a crafted ZIP (a dummy .glb plus a PHP webshell) through a public Pro Form whose file field accepts the 'zip' type; the file is added to the Media Library, add_attachment fires, unzip_model() extracts the webshell to a publicly reachable path, and requesting it yields remote code execution in the web-server context.

### 73. CVE-2026-140457｜Hitachi / Hitachi Replication Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T06:19:38.277)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T06:19:38.277 / 2026-12-22T06:19:38.277
- **官方描述（原文）**：Missing Authentication for Critical Functionality Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00.

### 74. CVE-2026-140456｜Hitachi / Hitachi Replication Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T06:19:38.103)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T06:19:38.103 / 2026-12-22T06:19:38.103
- **官方描述（原文）**：Heap-based Buffer Overflow Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00.

### 75. CVE-2026-140455｜Hitachi / Hitachi Replication Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T06:19:37.930)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T06:19:37.930 / 2026-12-22T06:19:37.930
- **官方描述（原文）**：Stack-based Buffer Overflow Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00.

### 76. CVE-2026-140454｜Hitachi / Hitachi Replication Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T06:19:37.753)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T06:19:37.753 / 2026-12-22T06:19:37.753
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an OS Command Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00.

### 77. CVE-2026-140453｜Hitachi / Hitachi Replication Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T06:19:37.550)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T06:19:37.550 / 2026-12-22T06:19:37.550
- **官方描述（原文）**：External Control of File Name Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00.

### 78. CVE-2026-140452｜Hitachi / Hitachi Replication Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T06:19:37.380)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T06:19:37.380 / 2026-12-22T06:19:37.380
- **官方描述（原文）**：External Control of File Name Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00.

### 79. CVE-2026-140451｜Hitachi / Hitachi Replication Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T06:19:37.213)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T06:19:37.213 / 2026-12-22T06:19:37.213
- **官方描述（原文）**：External Control of File Name Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00.

### 80. CVE-2026-140450｜Hitachi / Hitachi Replication Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T06:19:37.047)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T06:19:37.047 / 2026-12-22T06:19:37.047
- **官方描述（原文）**：Improper Limitation of a Pathname to a Restricted Directory Vulnerability in Hitachi Replication Manager. This issue affects Hitachi Replication Manager: before 9.0.3-00.

### 81. CVE-2026-134176｜Apache Software Foundation / Apache Roller
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:35:49.593)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:35:49.593 / 2026-12-22T05:20:03.820
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an Expression Language Statement ('Expression Language Injection') vulnerability in Apache Roller 6.1.6 through 6.1.7. The installer took its page title from the request and looked it up as a message key, and the Struts framework evaluated part of an unknown key as an OGNL expression, so an unauthenticated attacker could run commands on the server with a single request to a site whose setup is complete. Logged-in weblog owners could do the same through other authoring pages. Users are recommended to upgrade to Apache Roller 6.1.8, which fixes the issue.

### 82. CVE-2026-75065｜NASA-AMMOS / MMGIS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T16:18:38.710)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T16:18:38.710 / 2026-12-21T22:08:40.730
- **官方描述（原文）**：MMGIS before 5.5.5 contains an incorrect authorization vulnerability in the POST /api/configure/updateGeneralOptions endpoint, which is protected only by the generic Admin check rather than a SuperAdmin check. A mission-scoped Admin (permission 110) can overwrite the instance-wide General Options, which the permission model reserves for SuperAdmin (111), changing settings that apply to every mission and user of the deployment.

### 83. CVE-2026-156531｜Openpanel-dev / openpanel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:30.440)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:30.440 / 2026-12-21T20:18:41.017
- **官方描述（原文）**：OpenPanel before 3.38.2 contains a sensitive information exposure vulnerability in its ingest pipeline, which stores every query parameter, URL fragment, full external referrer, and outgoing link href from tracked pages in Kafka and ClickHouse without filtering. Any project member can query stored properties such as __query and __hash to obtain password-reset tokens, OAuth codes, access tokens, or payment session ids and hijack the corresponding accounts.

### 84. CVE-2026-156516｜dahaltn / php-basic-photo-cms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:18:59.380)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:18:59.380 / 2026-12-21T20:18:40.547
- **官方描述（原文）**：A vulnerability has been found in dahaltn php-basic-photo-cms up to 02746c9705225b92fa4177978a50f15ecaa2af74. This affects the function find_by_id of the file full_photo.php. The manipulation of the argument ID leads to sql injection. The attack is possible to be carried out remotely. The exploit has been disclosed to the public and may be used. This product adopts a rolling release strategy to maintain continuous delivery. Therefore, version details for affected or updated releases cannot be specified. The vendor was contacted early about this disclosure but did not respond in any way.

### 85. CVE-2026-156350｜TOTOLINK / X6000R
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:23.603)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.0076 / percentile=0.57116
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:23.603 / 2026-12-21T15:38:24.970
- **官方描述（原文）**：A vulnerability was identified in TOTOLINK X6000R 9.4.0cu.1360_B20241207. The impacted element is the function getCrpcConfig of the file /cgi-bin/cstecgi.cgi of the component shttpd. The manipulation leads to missing authentication. The attack can be initiated remotely. The exploit is publicly available and might be used.

### 86. CVE-2026-156341｜woider / ArticleCMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:17.797)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00458 / percentile=0.41259
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:17.797 / 2026-12-21T15:38:20.370
- **官方描述（原文）**：A vulnerability was identified in woider ArticleCMS up to 2b548eecb82e7e902aea445e377c204a9a36dba2. Affected by this vulnerability is the function ajaxUploadImage of the file application/admin/controller/Ajax.php of the component Admin Ajax Controller. The manipulation leads to unrestricted upload. The attack may be initiated remotely. The exploit is publicly available and might be used. The project was informed of the problem early through an issue report but has not responded yet.

### 87. CVE-2026-156335｜SQLite / SQLite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:59.120)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00214 / percentile=0.12113
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:59.120 / 2026-12-21T17:18:18.090
- **官方描述（原文）**：SQLite before 3.55.0 built with SQLITE_ENABLE_HIDDEN_COLUMNS contains a heap buffer over-read in sqlite3Insert() caused by miscalculating the INTEGER PRIMARY KEY position. Attackers able to execute SQL can create tables with hidden columns preceding an INTEGER PRIMARY KEY and insert without a column list to read heap memory, corrupt rowids, or crash applications.

### 88. CVE-2026-156334｜SQLite / SQLite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:58.917)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.8 (MEDIUM)
- **EPSS**：0.00229 / percentile=0.14192
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:58.917 / 2026-12-21T17:18:17.913
- **官方描述（原文）**：SQLite before 3.55.0 with FTS3 or FTS4 enabled contains a divide by zero vulnerability in fts3EvalAverageDocsize() that allows attackers to crash the process via crafted %_stat values. Attackers can supply a crafted FTS4 database with a negative document count to trigger a fatal integer division fault during MATCH query deferred phrase evaluation.

### 89. CVE-2026-156332｜SQLite / SQLite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:58.503)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00253 / percentile=0.17449
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:58.503 / 2026-12-21T17:18:17.740
- **官方描述（原文）**：SQLite 3.52.0 before 3.55.0 contains an integer overflow in qrfEscape() in ext/qrf/qrf.c that causes a heap buffer overflow in the sqlite3 command-line shell. In builds with an enlarged SQLITE_MAX_LENGTH, attackers can supply values with over a billion control characters to overwrite heap memory and crash the shell during -escape symbol output.

### 90. CVE-2026-156331｜SQLite / SQLite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:58.297)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.8 (MEDIUM)
- **EPSS**：0.0021 / percentile=0.11486
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:58.297 / 2026-12-21T17:18:17.537
- **官方描述（原文）**：SQLite 3.53.7 before 3.55.0 contains a memory leak in sqlite3WhereRightJoinLoop() that fails to free duplicated WHERE expressions when the nested RIGHT JOIN limit is exceeded. Attackers able to execute SQL can repeatedly submit queries with 100 or more nested RIGHT JOINs to leak memory and increase host process memory use.

### 91. CVE-2026-156329｜SQLite / SQLite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:57.883)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.8 (MEDIUM)
- **EPSS**：0.00253 / percentile=0.17449
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:57.883 / 2026-12-21T17:18:17.373
- **官方描述（原文）**：SQLite 3.35.0 before 3.55.0 contains an uncontrolled recursion vulnerability in execSql() in src/vacuum.c that runs returned CRE or INS rows without verifying a SELECT. Attackers can supply a crafted database whose sqlite_schema holds a self-returning INSERT ... SELECT ... RETURNING statement, causing stack overflow and crash when VACUUM runs.

### 92. CVE-2026-156328｜SQLite / SQLite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:57.663)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.8 (MEDIUM)
- **EPSS**：0.00253 / percentile=0.17449
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:57.663 / 2026-12-21T17:18:17.210
- **官方描述（原文）**：SQLite before 3.55.0 with the R-Tree extension contains an uncontrolled recursion vulnerability in removeNode() and deleteCell() because fixLeafParent() does not bound parent chain length. Attackers can supply a crafted database whose %_parent shadow table chains thousands of nodes back to the root, causing stack overflow crashes when R-Tree rows are deleted.

### 93. CVE-2026-156315｜floci-io / floci
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:54.750)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00536 / percentile=0.46736
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:54.750 / 2026-12-21T15:38:04.847
- **官方描述（原文）**：Floci before 2.2.0 contains a blind server-side request forgery vulnerability in the SNS Subscribe action that allows unauthenticated attackers to make the host send POST requests to internal addresses. Attackers can subscribe an http or https endpoint pointing to link-local or cloud metadata addresses, triggering SubscriptionConfirmation and Publish POST requests to probe internal services.

### 94. CVE-2026-156307｜CoreBunch / Instatic
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:52.847)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00433 / percentile=0.39216
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:52.847 / 2026-12-21T20:18:38.167
- **官方描述（原文）**：Instatic 0.0.21 before 1.0.0 contains an incorrect authorization vulnerability in handleRowTable that allows authenticated users to move rows into unauthorized destination tables. Attackers with a custom move-and-publish role can send PATCH requests to the row table endpoint to place published rows into built-in pages or posts tables served publicly.

### 95. CVE-2026-156306｜CoreBunch / Instatic
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:52.607)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00426 / percentile=0.38639
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:52.607 / 2026-12-21T15:38:04.310
- **官方描述（原文）**：Instatic 0.0.15 before 0.0.22 contains an insufficient session expiration vulnerability that allows revoked users to retain site access because handleCollabSocketUpgrade checks capabilities only during the WebSocket handshake. Suspended, signed-out, or demoted users can keep an open /admin/api/cms/site-socket connection to continue reading and modifying site drafts.

### 96. CVE-2026-156303｜chibisafe / chibisafe
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:51.967)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00472 / percentile=0.42299
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:51.967 / 2026-12-21T15:38:04.117
- **官方描述（原文）**：Chibisafe 6.3.0 before 7.0.0 contains an authorization bypass vulnerability in the POST /api/files/album/add endpoint that allows authenticated users to modify albums they do not own. Attackers who know another user's album UUID can add their own files to it, altering that user's private or publicly shared album contents.

### 97. CVE-2026-156294｜WebThingsIO / WebThings Gateway
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:50.113)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00418 / percentile=0.37878
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:50.113 / 2026-12-21T15:38:03.490
- **官方描述（原文）**：WebThings Gateway before 2.1.0 contains an incorrect authorization vulnerability in scopeAllowsRequest in src/jwt-middleware.ts that accepts /things collection writes from any token scoped under /things. Attackers holding a readwrite OAuth token scoped to a single thing can send PATCH or POST /things requests to set other things' PINs or credentials and create new things.

### 98. CVE-2026-156250｜LobeHub / LobeChat
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:01.250)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00654 / percentile=0.53
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:01.250 / 2026-12-21T15:38:01.513
- **官方描述（原文）**：A vulnerability was found in LobeHub LobeChat up to 1.143.3. This issue affects the function checkAuth of the file src/app/api/openai/createBizOpenAI/auth.ts of the component API Route Handler. Performing a manipulation results in missing authentication. Remote exploitation of the attack is possible. The exploit has been made public and could be used.

### 99. CVE-2026-156231｜TOTOLINK / A3700R
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:36.963)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.01891 / percentile=0.8073
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:36.963 / 2026-12-21T15:37:59.767
- **官方描述（原文）**：A security flaw has been discovered in TOTOLINK A3700R 9.1.2u.6322_20220609. Affected by this vulnerability is the function forceupg of the file /usr/sbin/cloudupdate_check. The manipulation of the argument url results in os command injection. It is possible to launch the attack remotely. The exploit has been released to the public and may be used for attacks.

### 100. CVE-2026-156222｜rishirajsinghjhelumi / Restaurant-Management-Ordering-System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:34.217)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00263 / percentile=0.18898
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:34.217 / 2026-12-21T15:37:58.930
- **官方描述（原文）**：A security flaw has been discovered in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c5dcf2b2515f57d03be62. This affects the function check_booking_contact of the file ask_contact_dine.php of the component Customer Contact Lookup. Performing a manipulation of the argument Contact results in sql injection. The attack can be initiated remotely. The exploit has been released to the public and may be used for attacks. Continious delivery with rolling releases is used by this product. Therefore, no version details of affected nor updated releases are available. The project was informed of the problem early through an issue report but has not responded yet.

### 101. CVE-2026-156198｜sslcommerz / SSLCommerz-Opencart
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:28.970)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00223 / percentile=0.13308
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:28.970 / 2026-12-21T15:37:56.790
- **官方描述（原文）**：A flaw has been found in sslcommerz SSLCommerz-Opencart up to 3.0.2. This affects the function callback of the file catalog/controller/extension/payment/SSLCommerce.php of the component Payment Module Callback Handler. Executing a manipulation of the argument tran_id can lead to insufficient verification of data authenticity. The attack may be performed from remote. The exploit has been published and may be used. The project was informed of the problem early through an issue report but has not responded yet.

### 102. CVE-2026-156185｜voidauth / VoidAuth
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:26.210)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00449 / percentile=0.4058
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:26.210 / 2026-12-21T20:18:36.810
- **官方描述（原文）**：VoidAuth before 1.19.4 contains an observable response discrepancy vulnerability in the POST /api/public/send_password_reset handler that allows unauthenticated attackers to enumerate accounts. Attackers can submit candidate usernames or emails and distinguish HTTP 404 from HTTP 200 emailSent responses to identify valid accounts.

### 103. CVE-2026-155812｜jsreport / phantom-html-to-pdf
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T18:19:58.933)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T18:19:58.933 / 2026-12-21T22:09:51.460
- **官方描述（原文）**：phantom-html-to-pdf through 0.8.3 contains a path traversal vulnerability in lib/conversion.js, where the caller-supplied tmpId option is joined into the temporary HTML, header, footer and PDF file paths under tmpDir without validation. When an application passes attacker-controlled input as tmpId, an attacker can use ../ sequences to create or overwrite files ending in html.html, header.html or footer.html in any directory writable by the process, with the HTML content supplied to the conversion request. The package is unmaintained, its repository is archived, and no fixed version is available.

### 104. CVE-2026-155759｜Google / AngularJS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:18:57.470)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.4 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:18:57.470 / 2026-12-21T22:08:40.730
- **官方描述（原文）**：A Cross-Site Scripting (XSS) vulnerability has been identified in AngularJS, which allows attackers to get an application to load resources, such as templates, from hosts that it doesn't trust, by putting the text of a trusted resource URL matcher in the URL's userinfo. The '$sceDelegateProvider#trustedResourceUrlList()' method allows defining matchers for trusted resource URLs (such as those used to load templates, scripts or '<iframe>' documents), where the '*' wildcard is intended to match within a part of a URL, but not across parts. However, '*' can also match across the userinfo (e.g. 'user:password@') and the host, so a matcher with a '*' after other text in the host part can be tricked into matching URLs on unintended hosts: For example, 'https://myapp-*.example.com/**' also matches 'https://myapp-x@evil.example.com/' (whose host is 'evil.example.com'), and 'https://example.com:*/**' also matches 'https://example.com:x@evil/' (whose host is 'evil'). As a result, an attacker who controls a resource URL can get the application to load resources from hosts that it doesn't trust. This issue affects AngularJS versions greater than or equal to 1.2.0-rc.3. Note: The AngularJS project was already End-of-Life when this CVE was published and will not receive any updates to address this issue. For more information see the End-of-Life announcement (https://docs.angularjs.org/misc/version-support-status).

### 105. CVE-2026-150801｜Openpanel-dev / openpanel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:36:01.490)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:36:01.490 / 2026-12-21T20:18:32.780
- **官方描述（原文）**：OpenPanel before 3.17.1 contains an origin validation bypass in isOriginAllowed that builds unanchored regular expressions from wildcard allowed origins, so *.foo.com matches a.foo.com.evil.com. Attackers can send ingest requests from attacker-controlled hosts containing the allowed domain string to be admitted as ingest clients without a client secret.

### 106. CVE-2026-150800｜Openpanel-dev / openpanel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:36:01.223)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:36:01.223 / 2026-12-21T15:36:01.400
- **官方描述（原文）**：OpenPanel from 2.3.0 before 3.17.1 contains a stored cross-site scripting vulnerability that allows unauthenticated attackers to run JavaScript in the dashboard origin through crafted session replay recordings. Attackers can post arbitrary rrweb events using the public client id, and the UNSAFE_replayCanvas iframe executes the script when a dashboard member opens the replay.

### 107. CVE-2026-133441｜Google / AngularJS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T19:18:35.670)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 4.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T19:18:35.670 / 2026-12-21T22:08:40.730
- **官方描述（原文）**：A Regular expression Denial of Service (ReDoS) vulnerability has been identified in AngularJS, which allows attackers to make an application unresponsive for a long time, by getting it to match a specially-crafted URL against a resource URL string matcher with multiple '*' wildcards. The '$sceDelegateProvider#trustedResourceUrlList()' and '$sceDelegateProvider#bannedResourceUrlList()' methods allow defining string matchers for resource URLs (such as those used to load templates, scripts or '<iframe>' documents), which can contain the '*' and '**' wildcards and are converted to regular expressions internally. However, due to a bug, the regular expression generated for string matchers with multiple '*' wildcards (e.g. 'https://example.com/scripts/*-v*.js') has a super-linear runtime, so matching an attacker-controlled URL against such a matcher can block the application for a long time. This issue affects AngularJS versions 1.5.10 to 1.5.11 and 1.6.0-rc.2 and greater. Note: The AngularJS project was already End-of-Life when this CVE was published and will not receive any updates to address this issue. For more information see the End-of-Life announcement (https://docs.angularjs.org/misc/version-support-status).

### 108. CVE-2026-156240｜Linksys / Velop LN1100
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:39.140)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.03823 / percentile=0.90637
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:39.140 / 2026-12-21T09:50:39.567
- **官方描述（原文）**：A vulnerability was identified in Linksys Velop LN1100 1.0.9.216616. This affects the function BTRequestStartSmartConnectClient of the file /etc/init.d/run_central.sh of the component JNAP Action Handler. Such manipulation of the argument setupAP leads to os command injection. The attack may be performed from remote. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 109. CVE-2026-156239｜Linksys / Velop LN1100
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:38.873)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.03738 / percentile=0.90434
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:38.873 / 2026-12-21T09:50:39.097
- **官方描述（原文）**：A vulnerability was determined in Linksys Velop LN1100 1.0.9.216616. The impacted element is the function BTRequestGetSmartConnectStatus of the file /etc/init.d/run_central.sh of the component JNAP Action Handler. This manipulation of the argument pin causes os command injection. The attack is possible to be carried out remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### 110. CVE-2026-156353｜sgl-project / SGLang
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:25.010)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00466 / percentile=0.41881
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:25.010 / 2026-12-21T15:38:26.220
- **官方描述（原文）**：A vulnerability was detected in sgl-project SGLang up to 1.0.0. Affected by this issue is the function create_video of the file python/sglang/multimodal_gen/runtime/entrypoints/openai/video_api.py. The manipulation of the argument diffusers_kwargs results in improper input validation. It is possible to launch the attack remotely. The exploit is now public and may be used. Upgrading to version 1.0.1 can resolve this issue. The patch is identified as d40775ee966db10ba6c176cb5776456797ec71f3. Upgrading the affected component is advised.

### 111. CVE-2026-156344｜未確認 / RT-Thread
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:20.460)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.0018 / percentile=0.07527
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:20.460 / 2026-12-21T15:38:22.330
- **官方描述（原文）**：A security vulnerability has been detected in RT-Thread up to 5.3.0. This vulnerability affects the function rt_usbh_attatch_instance of the file components/legacy/usb/usbhost/core/usbhost_core.c of the component Legacy USB Host Stack. Such manipulation leads to out-of-bounds write. The attack needs to be performed locally. The exploit has been disclosed publicly and may be used. The name of the patch is 5114bfecc77b3f433edb8db776b7e5e7ce776f35. A patch should be applied to remediate this issue.

### 112. CVE-2026-156278｜未確認 / Paymenter
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:02.683)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00412 / percentile=0.37277
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:02.683 / 2026-12-21T15:38:02.940
- **官方描述（原文）**：A vulnerability was determined in Paymenter up to 1.6.1. Impacted is the function sendInAppNotification of the file app/Helpers/NotificationHelper.php of the component Notification Templates. This manipulation of the argument in_app_title/in_app_body causes improper neutralization of special elements used in a template engine. Remote exploitation of the attack is possible. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### 113. CVE-2026-156275｜modified / eCommerce Shopsoftware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:02.383)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00357 / percentile=0.31187
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:02.383 / 2026-12-21T15:38:02.640
- **官方描述（原文）**：A security vulnerability has been detected in modified eCommerce Shopsoftware up to 3.3.0. Affected by this vulnerability is an unknown functionality of the file admin/includes/modules/new_attributes_include.php of the component Product Attributes. Such manipulation of the argument option_order_by leads to sql injection. It is possible to launch the attack remotely. The exploit has been disclosed publicly and may be used. Upgrading to version 3.3.1 addresses this issue. The name of the patch is 14650f4892dcb93d1b42073222f85ad50b90309b. Upgrading the affected component is recommended.

### 114. CVE-2026-156259｜rishirajsinghjhelumi / Restaurant-Management-Ordering-System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:02.107)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00443 / percentile=0.40068
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:02.107 / 2026-12-21T15:38:02.340
- **官方描述（原文）**：A vulnerability was determined in rishirajsinghjhelumi Restaurant-Management-Ordering-System. This vulnerability affects unknown code of the file ask_contact_booking.php. This manipulation of the argument Contact causes cross site scripting. Remote exploitation of the attack is possible. The exploit has been publicly disclosed and may be utilized. The project was informed of the problem early through an issue report but has not responded yet.

### 115. CVE-2026-156253｜lakernote / EasyAdmin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T15:38:01.553)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00316 / percentile=0.26125
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T15:38:01.553 / 2026-12-21T15:38:01.817
- **官方描述（原文）**：A security flaw has been discovered in lakernote EasyAdmin up to bafac5afa544f0f6357f7f576bb28ece1b0412d8. The impacted element is the function toPage of the file src/main/java/com/laker/admin/framework/model/PageVO.java. The manipulation of the argument orderBy results in sql injection. The attack may be performed from remote. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 116. CVE-2026-156234｜ikhsan3adi / absensi-sekolah-qr-code
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:37.780)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00709 / percentile=0.5525
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:37.780 / 2026-12-21T15:38:00.107
- **官方描述（原文）**：A vulnerability was detected in ikhsan3adi absensi-sekolah-qr-code up to 2.0.3. This vulnerability affects the function photosRestore of the file app/Controllers/Admin/Backup.php of the component Admin Backup Photo Restore Endpoint. Performing a manipulation of the argument file_backup_photos results in path traversal. The attack may be initiated remotely. The exploit is now public and may be used. Upgrading to version 2.0.4 is able to resolve this issue. The patch is named 699eda7f1aae72ac5f096c83b9c03227d7fb1687. The affected component should be upgraded.

### 117. CVE-2026-156228｜未確認 / GPAC
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:35.987)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.0042 / percentile=0.38076
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:35.987 / 2026-12-21T15:37:59.487
- **官方描述（原文）**：A vulnerability was found in GPAC up to 26.07.0. This affects the function avi_parse_input_file of the file src/media_tools/avilib.c of the component AVI File Parser. Performing a manipulation results in out-of-bounds write. The attack is possible to be carried out remotely. The exploit has been made public and could be used. The patch is named f09eee3628cc66c71ce9567522dbe8c44e22d4fb. Applying a patch is the recommended action to fix this issue.

### 118. CVE-2026-156213｜auntvt / Timo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:31.773)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00404 / percentile=0.36526
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:31.773 / 2026-12-21T15:37:57.447
- **官方描述（原文）**：A vulnerability was determined in auntvt Timo 2.0.3. This affects the function picture of the file admin/src/main/java/com/linln/admin/system/controller/UserController.java of the component System User Management. Executing a manipulation of the argument p can lead to path traversal. It is possible to launch the attack remotely. The exploit has been publicly disclosed and may be utilized. The project was informed of the problem early through an issue report but has not responded yet.

### 119. CVE-2026-156201｜modified / eCommerce Shopsoftware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-21T09:50:29.823)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00458 / percentile=0.41261
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-21T09:50:29.823 / 2026-12-21T15:37:57.007
- **官方描述（原文）**：A vulnerability was determined in modified eCommerce Shopsoftware up to 3.3.0. Affected by this vulnerability is the function edit_cross_sell of the file admin/includes/classes/categories.php of the component Category Handler. This manipulation of the argument current_product_id causes sql injection. The attack can be initiated remotely. The exploit has been publicly disclosed and may be utilized. Upgrading to version 3.3.1 addresses this issue. Patch name: 5cb9d6e85d16208d6d388098dc8cb708f8c1c91c. It is advisable to upgrade the affected component.

### 120. CVE-2026-155111｜Mitel / MiCollab
- **Delta event**：CVSS_CHANGED (from=8.1; to=9.8)
- **Risk**：P1 / score 98；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_CVSS_INCREASE(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01771 / percentile=0.79372
- **CISA KEV**：listed=true / date_added=2026-12-18 / due_date=2026-12-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-18T16:18:15.587 / 2026-12-21T14:52:08.013
- **官方描述（原文）**：Mitel MiCollab contains an initialization of a resource with an insecure default vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute pre-staged malicious content due to an insecure web server configuration. Successful exploitation could allow arbitrary code execution in the context of the web server, potentially resulting in access to sensitive information, modification of system configuration and application data, and disruption of services.


## P1｜立即優先處理

目前沒有 P1 項目。

## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-156537 | P3 / 38 | Guard-Core / guard-core | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156530 | P3 / 38 | Openpanel-dev / openpanel | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156316 | P3 / 38 | floci-io / floci | v4.0 9.3 (CRITICAL) | 0.00963 / percentile=0.63456 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156281 | P3 / 38 | TOTOLINK / CA3000X-PoE | v4.0 9.3 (CRITICAL) | 0.01487 / percentile=0.75472 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156256 | P3 / 38 | Linksys / Velop LN1100 | v4.0 9.3 (CRITICAL) | 0.04158 / percentile=0.91379 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-155390 | P3 / 38 | ShaneIsrael / fireshare | v3.1 9.1 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-150277 | P3 / 38 | dedicatedcode / reitti | v3.1 9.0 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-94552 | WATCH / 30 | phaag / nfdump | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-75073 | WATCH / 30 | NASA-AMMOS / MMGIS | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-75069 | WATCH / 30 | NASA-AMMOS / MMGIS | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156777 | WATCH / 30 | yiisoft / db-pgsql | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156674 | WATCH / 30 | sinamics / ztnet | v3.1 8.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156558 | WATCH / 30 | LewisOrton / tailremote | v4.0 8.4 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156548 | WATCH / 30 | 0xJacky / nginx-ui | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156535 | WATCH / 30 | Openpanel-dev / openpanel | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156534 | WATCH / 30 | docling-project / docling | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156347 | WATCH / 30 | TOTOLINK / A950RG | v4.0 8.6 (HIGH) | 0.01892 / percentile=0.80747 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156338 | WATCH / 30 | TOTOLINK / A950RG | v4.0 8.5 (HIGH) | 0.01171 / percentile=0.69128 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156241 | WATCH / 30 | Linksys / Velop LN1100 | v4.0 8.5 (HIGH) | 0.03738 / percentile=0.90434 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156238 | WATCH / 30 | Linksys / Velop LN1100 | v4.0 8.6 (HIGH) | 0.02008 / percentile=0.81936 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156225 | WATCH / 30 | Edimax / BR-6208AC | v4.0 8.5 (HIGH) | 0.00561 / percentile=0.48201 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156219 | WATCH / 30 | Linksys / WRT320N | v4.0 8.5 (HIGH) | 0.01001 / percentile=0.64655 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156216 | WATCH / 30 | D-Link / DAP-2310 | v4.0 8.6 (HIGH) | 0.01801 / percentile=0.79717 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156187 | WATCH / 30 | yaronf / httpsign | v4.0 8.2 (HIGH) | 0.00323 / percentile=0.26922 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156184 | WATCH / 30 | Zipstack / unstract | v4.0 8.7 (HIGH) | 0.00693 / percentile=0.54652 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-155816 | WATCH / 30 | MladenSU / cli-mcp-server | v4.0 8.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-155758 | WATCH / 30 | Google / AngularJS | v3.1 7.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-87751 | WATCH / 28 | Unknown / WooCommerce Live Preview | v3.1 9.8 (CRITICAL) | 0.00342 / percentile=0.29355 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-86704 | WATCH / 28 | Unknown / PasswordFree | v3.1 9.8 (CRITICAL) | 0.00186 / percentile=0.08205 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-85269 | WATCH / 28 | Google Cloud / Dataproc Metastore | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：30。
- EPSS 未確認：16；Exploitation status 未確認：1。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-22T07:11:38.315769+00:00`；Delta generated at：`2026-12-22T07:11:38.315769+00:00`。

---

## 可驗證資料來源

- **CVE-2026-156537** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156537)
- **CVE-2026-156530** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156530)
- **CVE-2026-156316** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156316) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156316)
- **CVE-2026-156281** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156281) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156281)
- **CVE-2026-156256** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156256) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156256)
- **CVE-2026-155390** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155390)
- **CVE-2026-150277** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150277)
- **CVE-2026-94552** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94552)
- **CVE-2026-75073** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-75073)
- **CVE-2026-75069** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-75069)
- **CVE-2026-156777** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156777)
- **CVE-2026-156674** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156674)
- **CVE-2026-156558** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156558)
- **CVE-2026-156548** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156548)
- **CVE-2026-156535** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156535)
- **CVE-2026-156534** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156534)
- **CVE-2026-156347** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156347) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156347)
- **CVE-2026-156338** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156338) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156338)
- **CVE-2026-156241** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156241) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156241)
- **CVE-2026-156238** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156238) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156238)
- **CVE-2026-156225** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156225) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156225)
- **CVE-2026-156219** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156219) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156219)
- **CVE-2026-156216** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156216) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156216)
- **CVE-2026-156187** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156187) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156187)
- **CVE-2026-156184** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156184) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156184)
- **CVE-2026-155816** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155816)
- **CVE-2026-155758** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155758)
- **CVE-2026-87751** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-87751) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-87751)
- **CVE-2026-86704** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86704) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86704)
- **CVE-2026-85269** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-85269)
- **CVE-2026-70625** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-70625)
- **CVE-2026-157039** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157039)
- **CVE-2026-157037** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157037)
- **CVE-2026-157032** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157032)
- **CVE-2026-157031** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157031)
- **CVE-2026-156964** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156964)
- **CVE-2026-156935** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156935)
- **CVE-2026-156925** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156925)
- **CVE-2026-156789** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156789)
- **CVE-2026-156781** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156781)
- **CVE-2026-156605** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156605)
- **CVE-2026-156603** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156603)
- **CVE-2026-156590** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156590)
- **CVE-2026-156589** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156589)
- **CVE-2026-156588** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156588)
- **CVE-2026-156587** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156587)
- **CVE-2026-156577** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156577)
- **CVE-2026-156570** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156570)
- **CVE-2026-156569** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156569)
- **CVE-2026-156555** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156555)
- **CVE-2026-156554** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156554)
- **CVE-2026-156532** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156532)
- **CVE-2026-156489** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156489) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156489)
- **CVE-2026-156488** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156488) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156488)
- **CVE-2026-156441** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156441) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156441)
- **CVE-2026-156317** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156317) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156317)
- **CVE-2026-156302** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156302) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156302)
- **CVE-2026-156301** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156301) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156301)
- **CVE-2026-156245** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156245) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156245)
- **CVE-2026-156226** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156226) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156226)
- **CVE-2026-156212** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156212) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156212)
- **CVE-2026-156211** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156211) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156211)
- **CVE-2026-156196** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156196) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156196)
- **CVE-2026-155815** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155815)
- **CVE-2026-155389** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155389)
- **CVE-2026-154685** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154685)
- **CVE-2026-154684** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154684)
- **CVE-2026-154683** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154683)
- **CVE-2026-154392** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154392)
- **CVE-2026-152738** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152738)
- **CVE-2026-152231** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152231)
- **CVE-2026-147724** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147724)
- **CVE-2026-140457** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140457)
- **CVE-2026-140456** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140456)
- **CVE-2026-140455** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140455)
- **CVE-2026-140454** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140454)
- **CVE-2026-140453** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140453)
- **CVE-2026-140452** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140452)
- **CVE-2026-140451** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140451)
- **CVE-2026-140450** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140450)
- **CVE-2026-134176** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134176)
- **CVE-2026-75065** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-75065)
- **CVE-2026-156531** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156531)
- **CVE-2026-156516** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156516)
- **CVE-2026-156350** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156350) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156350)
- **CVE-2026-156341** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156341) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156341)
- **CVE-2026-156335** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156335) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156335)
- **CVE-2026-156334** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156334) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156334)
- **CVE-2026-156332** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156332) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156332)
- **CVE-2026-156331** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156331) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156331)
- **CVE-2026-156329** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156329) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156329)
- **CVE-2026-156328** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156328) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156328)
- **CVE-2026-156315** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156315) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156315)
- **CVE-2026-156307** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156307) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156307)
- **CVE-2026-156306** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156306) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156306)
- **CVE-2026-156303** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156303) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156303)
- **CVE-2026-156294** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156294) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156294)
- **CVE-2026-156250** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156250) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156250)
- **CVE-2026-156231** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156231) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156231)
- **CVE-2026-156222** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156222) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156222)
- **CVE-2026-156198** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156198) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156198)
- **CVE-2026-156185** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156185) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156185)
- **CVE-2026-155812** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155812)
- **CVE-2026-155759** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155759)
- **CVE-2026-150801** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150801)
- **CVE-2026-150800** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150800)
- **CVE-2026-133441** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133441)
- **CVE-2026-156240** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156240) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156240)
- **CVE-2026-156239** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156239) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156239)
- **CVE-2026-156353** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156353) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156353)
- **CVE-2026-156344** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156344) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156344)
- **CVE-2026-156278** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156278) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156278)
- **CVE-2026-156275** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156275) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156275)
- **CVE-2026-156259** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156259) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156259)
- **CVE-2026-156253** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156253) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156253)
- **CVE-2026-156234** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156234) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156234)
- **CVE-2026-156228** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156228) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156228)
- **CVE-2026-156213** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156213) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156213)
- **CVE-2026-156201** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156201) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156201)
- **CVE-2026-155111** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155111) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155111) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
