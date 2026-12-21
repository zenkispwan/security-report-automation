# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**35** 筆符合目前門檻的重要變化；事件統計：CVSS_CHANGED=1、NEW_CVE=34。
- Intelligence 候選：**30** 筆；P1 **0**、P2 **0**、P3 **0**、WATCH **30**。
- Baseline：state / generated_at=2026-12-20T05:48:01.145075+00:00 / available=true。
- 目前 compact intelligence 中沒有 P1 項目。

## Daily Delta｜自上一份報告的重要變化

本次共有 **35** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-91976｜vatesfr / xen-orchestra
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T23:16:05.690)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00648 / percentile=0.52722
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T23:16:05.690 / 2026-12-20T23:16:05.690
- **官方描述（原文）**：Xen Orchestra xo-server-auth-ldap before 0.10.14 contains an authentication bypass vulnerability that allows remote attackers to sign in as any LDAP user by passing a null password to session.signIn. The null value skips empty-password checks and becomes an LDAP unauthenticated simple bind, letting attackers who know a login name gain that account's access, including XO administrator privileges.

### 2. CVE-2026-91974｜vatesfr / xen-orchestra
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T23:16:05.313)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00809 / percentile=0.58683
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T23:16:05.313 / 2026-12-20T23:16:05.313
- **官方描述（原文）**：xoa-updater before 0.53.0, the Xen Orchestra Appliance update service, lacks authentication on the /api/updater WebSocket endpoint because xo-server's setUpProxies() forwards WebSocket upgrades without checking the user's session. Unauthenticated attackers can call update() with an attacker-controlled URL serving a malicious npm package and its own SHA-1 digest to execute code as root.

### 3. CVE-2026-86036｜weechat / weechat
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T23:05:27.320)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.00878 / percentile=0.60866
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T23:05:27.320 / 2026-12-20T23:05:27.320
- **官方描述（原文）**：WeeChat (Wee Enhanced Environment for Chat) is a free chat client. In versions 4.3.0 through 4.9.3, WeeChat's relay password-hash handler has no case for the plain algorithm and returns its initial success result without checking a password. An unauthenticated attacker who can reach a password-protected relay using the affected authentication configuration can obtain an authenticated relay session without knowing the password. Version 4.9.4 is patched.

### 4. CVE-2026-18088｜IBM / Financial Transaction Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:22:27.167)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:22:27.167 / 2026-12-20T21:22:27.323
- **官方描述（原文）**：IBM Financial Transaction Manager (FTM) 4.0.6.0 - 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 - 4.0.11.2 could allow a remote attacker to obtain sensitive information and perform unauthorized actions due to cross-site scripting.

### 5. CVE-2026-156192｜Symetrix / Edge Audio DSP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:17:18.820)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:17:18.820 / 2026-12-20T21:17:19.040
- **官方描述（原文）**：A security flaw has been discovered in Symetrix Edge Audio DSP 1.26. This issue affects the function IsUserAuthenticated of the component arc_mix_cgi/arc_web_cgi/dialer_cgi. The manipulation results in improper authentication. The attack may be launched remotely. The vendor was contacted early about this disclosure but did not respond in any way.

### 6. CVE-2026-156191｜Symetrix / Edge Audio DSP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:17:18.577)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:17:18.577 / 2026-12-20T21:17:18.790
- **官方描述（原文）**：A vulnerability was identified in Symetrix Edge Audio DSP 1.26. This vulnerability affects the function IsUserAuthenticated of the component arc_mix_cgi. The manipulation of the argument Instance leads to stack-based buffer overflow. The attack may be initiated remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 7. CVE-2026-156190｜Symetrix / Edge Audio DSP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:17:18.323)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:17:18.323 / 2026-12-20T21:17:18.543
- **官方描述（原文）**：A vulnerability was determined in Symetrix Edge Audio DSP 1.26. This affects an unknown part of the component arc_mix_cgi. Executing a manipulation can lead to os command injection. The attack can be launched remotely. The vendor was contacted early about this disclosure but did not respond in any way.

### 8. CVE-2026-156161｜coder / coder
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:17:13.980)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00597 / percentile=0.50148
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:17:13.980 / 2026-12-20T21:17:14.167
- **官方描述（原文）**：Coder before 2.29.30, 2.30.0 before 2.34.22, 2.35.0 before 2.37.15, 2.38.0 before 2.38.11, and 2.39.0 before 2.39.5 contains a race condition in first-user setup, which checks the user count without a lock before creating the site owner. Unauthenticated attackers can send concurrent POST /api/v2/users/first requests or first-time GitHub/OIDC sign-ins during initial setup to create an extra site owner account.

### 9. CVE-2026-156144｜grokability / snipe-it
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:17:10.553)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00511 / percentile=0.45137
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:17:10.553 / 2026-12-20T21:17:10.723
- **官方描述（原文）**：Snipe-IT before 8.8.1 contains a CSS sanitizer bypass vulnerability in show_custom_css() that allows authenticated superusers to load external resources via unsanitized image-set() and image() functions. Attackers can combine attribute selectors with background-image rules to exfiltrate CSRF tokens character-by-character, enabling account takeover of other superusers.

### 10. CVE-2026-156125｜grokability / snipe-it
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:17:06.997)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01017 / percentile=0.65089
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:17:06.997 / 2026-12-20T21:17:07.183
- **官方描述（原文）**：Grokability Snipe-IT before 8.8.1 contains an authentication bypass vulnerability in LoginController::loginViaRemoteUser that allows unauthenticated attackers to log in as any user by spoofing HTTP headers. When login_remote_user_header_name is set to an HTTP_-prefixed value, attackers can send the matching header on GET /login to hijack superuser sessions without MFA or audit logging.

### 11. CVE-2026-156111｜http4k / http4k
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:17:04.403)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00621 / percentile=0.51376
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:17:04.403 / 2026-12-20T21:17:04.567
- **官方描述（原文）**：http4k-format-fory from 6.58.0.0 before 6.65.0.0-ee contains an insecure deserialization vulnerability because its standardConfig() disables Fory class registration, allowing unauthenticated attackers to instantiate arbitrary classes. Attackers can embed server-classpath class names in binary HTTP or WebSocket bodies processed by Fory.autoBody(), Fory.asA(), or WsMessage.auto() to invoke gadget constructors for code execution or file access.

### 12. CVE-2026-156109｜opentofu / opentofu
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:17:03.920)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.00553 / percentile=0.47717
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:17:03.920 / 2026-12-20T21:17:03.920
- **官方描述（原文）**：OpenTofu before 1.12.13 and 1.13.0 before 1.13.11 does not enforce the configured bastion_host_key in its SSH communicator, because the bastion SSH client configuration is built with the target's host_key instead. Attackers able to impersonate or redirect the bastion endpoint can present a different host key and forward the connection to an attacker-controlled target, receiving provisioner commands and uploaded content.

### 13. CVE-2026-156080｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:56.130)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00212 / percentile=0.1174
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:56.130 / 2026-12-20T21:16:57.630
- **官方描述（原文）**：SiYuan before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject HTML through number formatting text in database fields. Attackers can distribute crafted notebooks that, when imported and opened in database views or the block attribute panel, execute code with the user's permissions in the Electron desktop app.

### 14. CVE-2026-156054｜WWBN / AVideo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:51.113)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00367 / percentile=0.3226
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:51.113 / 2026-12-20T21:16:51.277
- **官方描述（原文）**：WWBN AVideo before 29.11.0 contains a stored cross-site scripting vulnerability in the Live plugin restream-logs admin view that allows authenticated streamers to inject scripts via the unescaped logFile value. Attackers owning a restream destination can submit a crafted logFile through the add.json.php restreamer callback to execute JavaScript in an administrator's session and perform administrative actions.

### 15. CVE-2026-156044｜WWBN / AVideo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:49.183)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00797 / percentile=0.58313
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:49.183 / 2026-12-20T21:16:49.343
- **官方描述（原文）**：AVideo before 29.11.0 contains a cross-site scripting vulnerability where anonymous socket clients relay forged socketLiveONCallback messages whose html reaches jQuery's element constructor. Attackers can obtain an anonymous WebSocket token and broadcast crafted markup to run JavaScript in every open page including admins, enabling account takeover and plugin-based code execution.

### 16. CVE-2026-156043｜WWBN / AVideo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:48.990)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00435 / percentile=0.39338
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:48.990 / 2026-12-20T21:16:49.150
- **官方描述（原文）**：AVideo before 29.11.0 contains a cross-site scripting vulnerability where socket-callback escaping sanitizers fail to handle arrays and double quotes. Unauthenticated attackers obtain anonymous socket tokens and send forged socketUserNotificationCallback or aiSocketMessage messages to run JavaScript in victims' browsers.

### 17. CVE-2026-156015｜ellite / Wallos
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:34.687)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00623 / percentile=0.51488
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:34.687 / 2026-12-20T21:16:34.843
- **官方描述（原文）**：Wallos before 5.11.3 contains an information disclosure vulnerability that allows unauthenticated attackers to download the SQLite database stored at db/wallos.db inside the web root on Apache deployments. Attackers can request /db/wallos.db to obtain password hashes, plaintext API keys, TOTP secrets, SMTP and OAuth credentials, and notification tokens to take over accounts.

### 18. CVE-2026-155991｜Linksys / MR6350
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:30.050)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00486 / percentile=0.43416
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:30.050 / 2026-12-20T21:16:30.263
- **官方描述（原文）**：A weakness has been identified in Linksys MR6350 up to 1.1.3.216943. Affected by this vulnerability is the function verify_linksys_header of the file /usr/sbin/fwcc of the component Firmware Update. This manipulation causes improper verification of cryptographic signature. It is possible to initiate the attack remotely. The exploit has been made available to the public and could be used for attacks.

### 19. CVE-2026-155989｜Linksys / MR6350
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:29.530)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02978 / percentile=0.87993
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:29.530 / 2026-12-20T21:16:29.760
- **官方描述（原文）**：A vulnerability was identified in Linksys MR6350 1.1.3.216612/1.1.3.216943. This impacts an unknown function of the file /usr/sbin/sct_server. The manipulation leads to os command injection. The attack is possible to be carried out remotely. The exploit is publicly available and might be used.

### 20. CVE-2026-155984｜TRENDnet / TEW-921DAP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:28.190)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01234 / percentile=0.70615
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:28.190 / 2026-12-20T21:16:28.410
- **官方描述（原文）**：A security vulnerability has been detected in TRENDnet TEW-921DAP 2.18B03. This vulnerability affects unknown code of the file /www/cgi/ssi. The manipulation leads to missing authentication. The attack can be initiated remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 21. CVE-2026-155983｜TRENDnet / TEW-921DAP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:27.943)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01333 / percentile=0.72679
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:27.943 / 2026-12-20T21:16:28.160
- **官方描述（原文）**：A weakness has been identified in TRENDnet TEW-921DAP up to 2.18B03. This affects the function cloud_user_list_add of the file /www/json/get_func.lua of the component JSON Dispatcher. Executing a manipulation of the argument captive_portal.config.cloud_user_list_add can lead to missing authentication. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 22. CVE-2026-155981｜TRENDnet / TEW-921DAP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:27.433)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02828 / percentile=0.8735
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:27.433 / 2026-12-20T21:16:27.650
- **官方描述（原文）**：A vulnerability was identified in TRENDnet TEW-921DAP up to 2.13B02. Affected by this vulnerability is the function download_pic of the file /www/json/get_func.lua. Such manipulation of the argument url leads to os command injection. The attack may be performed from remote. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 23. CVE-2026-155980｜TRENDnet / TEW-921DAP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:27.183)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.0263 / percentile=0.86336
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:27.183 / 2026-12-20T21:16:27.403
- **官方描述（原文）**：A vulnerability was determined in TRENDnet TEW-921DAP 2.13B02/2.18B03. Affected is the function handle_request of the file /www/json/ezmesh_connect.lua. This manipulation of the argument dpp_info causes os command injection. The attack is possible to be carried out remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### 24. CVE-2026-155756｜ConnectWise / R1Soft Server Backup Manager; Continuity Backup
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:17.097)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00931 / percentile=0.62446
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:17.097 / 2026-12-20T21:16:17.097
- **官方描述（原文）**：A condition in the R1Soft Server Backup and Continuity Backup Manager agent authentication process involving predictable pseudorandom values may allow an unauthenticated remote party to authenticate as a trusted Backup Manager. Successful authentication may allow commands to be executed with the privileges of the affected agent. Partners with publicly exposed clients can mitigate exposure by restricting inbound access to TCP port 1167 to trusted management networks only. This issue is addressed in R1Soft Server Backup version 6.18.8.275 and Continuity Backup Agent versions 6.18.8.275 (Linux) and 6.18.8.274 (Windows).

### 25. CVE-2026-155441｜MIT / krb5
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:06.143)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00766 / percentile=0.57296
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:06.143 / 2026-12-20T21:16:06.143
- **官方描述（原文）**：In MIT krb5 (aka Kerberos 5) 1.22.4, an authenticated attacker can cause kadmind to free an invalid pointer during a password-change request.

### 26. CVE-2026-155382｜jo-duchan / tapflow
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:05.170)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00967 / percentile=0.63551
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:05.170 / 2026-12-20T21:16:05.170
- **官方描述（原文）**：Tapflow is a self-hosted platform for streaming iOS and Android simulators. In versions up to and including 0.26.1, the relay's serveStatic handler joins an unnormalized request path to the dashboard directory without verifying that the resolved path remains inside that directory. An unauthenticated client who can reach the relay can read files available to its process, including the database and persisted JWT secret, which can enable account impersonation and token creation. Version 0.27.0 fixes the issue.

### 27. CVE-2026-153060｜Kubernetes / cluster-api-provider-azure
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:14:29.033)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00591 / percentile=0.49831
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:14:29.033 / 2026-12-20T21:14:29.033
- **官方描述（原文）**：A security issue was discovered in Cluster API Provider Azure (CAPZ) where the namespace field of AzureClusterIdentity.spec.clientSecret was not validated against the identity's own namespace. On management clusters where non-cluster-admin users can create or update AzureClusterIdentity objects, a tenant can reference a service principal credentials Secret in another namespace they cannot read. Because the CAPZ controller has cluster-wide Secret access, it uses those credentials to authenticate to Azure and copies them into <cluster>-aso-secret and azure.json Secrets in the tenant's namespace (allowedNamespaces does not prevent this because the tenant owns the identity). This issue is fixed in v1.26.3, v1.27.2, and v1.28.2.

### 28. CVE-2026-153059｜Kubernetes / cluster-api-provider-azure
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:14:28.867)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：0.00547 / percentile=0.47363
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:14:28.867 / 2026-12-20T21:14:28.867
- **官方描述（原文）**：A security issue was discovered in Cluster API Provider Azure (CAPZ) versions 1.18.0 and later where setting AzureClusterIdentity.spec.certPath causes the CAPZ controller manager to read an arbitrary file from its own pod filesystem, and the ASO credential controller copies the file contents into the <cluster>-aso-secret Secret in the cluster's namespace. On management clusters where non-cluster-admin users can create or update AzureClusterIdentity objects, a tenant can read any file readable by the controller, including its Kubernetes ServiceAccount token (which can read and write Secrets across the management cluster) and any mounted Azure workload identity token. This issue is fixed in v1.26.3, v1.27.2, and v1.28.2.

### 29. CVE-2026-152407｜8theme.com / XStore
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:13:57.477)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.004 / percentile=0.36117
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:13:57.477 / 2026-12-20T21:13:57.617
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in 8theme.com XStore xstore allows Blind SQL Injection.This issue affects XStore: from n/a before 9.7.12.

### 30. CVE-2026-150035｜Kubernetes / cluster-api-provider-azure
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:11:34.620)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00488 / percentile=0.4357
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:11:34.620 / 2026-12-20T21:11:34.620
- **官方描述（原文）**：A security issue was discovered in Cluster API Provider Azure (CAPZ) where AzureClusterIdentity.spec.allowedNamespaces was enforced only in the AzureCluster and AzureManagedControlPlane controllers. Other controllers that convert an AzureClusterIdentity into credentials did not check allowedNamespaces. On a multi-tenant management cluster, a user who can create Cluster API objects in one namespace could reference an AzureClusterIdentity in another namespace whose allowedNamespaces excludes theirs, allowing them to read copied service principal secrets or certificates from <cluster>-aso-secret and <machine>-azure-json Secrets in their own namespace, or act as that identity in Azure across all supported identity types. This issue is fixed in v1.26.3, v1.27.2, and v1.28.2.

### 31. CVE-2026-127465｜Oracle Corporation / OpenGrok
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T20:42:52.293)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T20:42:52.293 / 2026-12-20T20:42:52.423
- **官方描述（原文）**：Vulnerability in the OpenGrok product of Oracle Open Source Projects. The supported version that is affected is 1.15.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise OpenGrok. Successful attacks of this vulnerability can result in takeover of OpenGrok. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### 32. CVE-2026-108370｜IBM / TRIRIGA Application Platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T20:14:21.467)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00849 / percentile=0.59954
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T20:14:21.467 / 2026-12-20T20:14:21.650
- **官方描述（原文）**：IBM TRIRIGA Application Platform 5.0.0 through 5.0.10 could allow a remote unauthenticated attacker to execute arbitrary code on the system due to the deserialization of untrusted data.

### 33. CVE-2026-155990｜Linksys / MR6350
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:29.793)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.0367 / percentile=0.90242
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:29.793 / 2026-12-20T21:16:30.020
- **官方描述（原文）**：A security flaw has been discovered in Linksys MR6350 1.1.3.216943. Affected is the function BTRequestGetSmartConnectStatus of the component JNAP btsmartconnect. The manipulation of the argument pin results in os command injection. The attack may be performed from remote. The exploit has been released to the public and may be used for attacks.

### 34. CVE-2026-155988｜Linksys / MR6350
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-20T21:16:29.233)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.0374 / percentile=0.90431
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-20T21:16:29.233 / 2026-12-20T21:16:29.500
- **官方描述（原文）**：A vulnerability was determined in Linksys MR6350 1.1.3.216612/1.1.3.216943. This affects an unknown function of the file /usr/sbin/offline-notifier.cron. Executing a manipulation can lead to os command injection. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized.

### 35. CVE-2026-155356｜stumpapp / Stump
- **Delta event**：CVSS_CHANGED (from=5.1; to=8.5)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、DELTA_CVSS_INCREASE(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00614 / percentile=0.5104
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-17T23:21:11.487 / 2026-12-20T21:16:03.060
- **官方描述（原文）**：Stump before 0.1.15 contains a stored cross-site scripting vulnerability in the MarkdownPreview component that allows authenticated users with EDIT_METADATA permission to inject raw HTML into book descriptions rendered via rehype-raw without sanitization. Attackers can embed iframe srcdoc payloads in descriptions or imported EPUB metadata to execute JavaScript in viewers' browsers, including the server owner, and create API keys as them.


## P1｜立即優先處理

目前沒有 P1 項目。

## P2 / P3｜排程處理與監控

目前沒有 P2 / P3 項目。

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-91976 | WATCH / 28 | vatesfr / xen-orchestra | v4.0 9.2 (CRITICAL) | 0.00648 / percentile=0.52722 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-91974 | WATCH / 28 | vatesfr / xen-orchestra | v4.0 9.3 (CRITICAL) | 0.00809 / percentile=0.58683 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-86036 | WATCH / 28 | weechat / weechat | v3.1 10.0 (CRITICAL) | 0.00878 / percentile=0.60866 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-18088 | WATCH / 28 | IBM / Financial Transaction Manager | v3.1 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156192 | WATCH / 28 | Symetrix / Edge Audio DSP | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156191 | WATCH / 28 | Symetrix / Edge Audio DSP | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156190 | WATCH / 28 | Symetrix / Edge Audio DSP | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156161 | WATCH / 28 | coder / coder | v4.0 9.2 (CRITICAL) | 0.00597 / percentile=0.50148 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156144 | WATCH / 28 | grokability / snipe-it | v4.0 9.3 (CRITICAL) | 0.00511 / percentile=0.45137 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156125 | WATCH / 28 | grokability / snipe-it | v4.0 9.3 (CRITICAL) | 0.01017 / percentile=0.65089 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156111 | WATCH / 28 | http4k / http4k | v4.0 9.2 (CRITICAL) | 0.00621 / percentile=0.51376 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156109 | WATCH / 28 | opentofu / opentofu | v4.0 9.0 (CRITICAL) | 0.00553 / percentile=0.47717 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156080 | WATCH / 28 | siyuan-note / siyuan | v4.0 9.3 (CRITICAL) | 0.00212 / percentile=0.1174 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156054 | WATCH / 28 | WWBN / AVideo | v4.0 9.3 (CRITICAL) | 0.00367 / percentile=0.3226 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156044 | WATCH / 28 | WWBN / AVideo | v4.0 9.3 (CRITICAL) | 0.00797 / percentile=0.58313 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156043 | WATCH / 28 | WWBN / AVideo | v4.0 9.3 (CRITICAL) | 0.00435 / percentile=0.39338 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156015 | WATCH / 28 | ellite / Wallos | v4.0 9.3 (CRITICAL) | 0.00623 / percentile=0.51488 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155991 | WATCH / 28 | Linksys / MR6350 | v4.0 9.3 (CRITICAL) | 0.00486 / percentile=0.43416 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155989 | WATCH / 28 | Linksys / MR6350 | v4.0 9.3 (CRITICAL) | 0.02978 / percentile=0.87993 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155984 | WATCH / 28 | TRENDnet / TEW-921DAP | v4.0 9.3 (CRITICAL) | 0.01234 / percentile=0.70615 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155983 | WATCH / 28 | TRENDnet / TEW-921DAP | v4.0 9.3 (CRITICAL) | 0.01333 / percentile=0.72679 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155981 | WATCH / 28 | TRENDnet / TEW-921DAP | v4.0 9.3 (CRITICAL) | 0.02828 / percentile=0.8735 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155980 | WATCH / 28 | TRENDnet / TEW-921DAP | v4.0 9.3 (CRITICAL) | 0.0263 / percentile=0.86336 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155756 | WATCH / 28 | ConnectWise / R1Soft Server Backup Manager; Continuity Backup | v3.1 9.8 (CRITICAL) | 0.00931 / percentile=0.62446 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155441 | WATCH / 28 | MIT / krb5 | v3.1 9.9 (CRITICAL) | 0.00766 / percentile=0.57296 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155382 | WATCH / 28 | jo-duchan / tapflow | v3.1 9.8 (CRITICAL) | 0.00967 / percentile=0.63551 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-153060 | WATCH / 28 | Kubernetes / cluster-api-provider-azure | v3.1 9.9 (CRITICAL) | 0.00591 / percentile=0.49831 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-153059 | WATCH / 28 | Kubernetes / cluster-api-provider-azure | v3.1 9.6 (CRITICAL) | 0.00547 / percentile=0.47363 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-152407 | WATCH / 28 | 8theme.com / XStore | v3.1 9.3 (CRITICAL) | 0.004 / percentile=0.36117 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150035 | WATCH / 28 | Kubernetes / cluster-api-provider-azure | v3.1 9.9 (CRITICAL) | 0.00488 / percentile=0.4357 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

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
- EPSS 未確認：4；Exploitation status 未確認：30。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-21T06:39:55.371958+00:00`；Delta generated at：`2026-12-21T06:39:55.371958+00:00`。

---

## 可驗證資料來源

- **CVE-2026-91976** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-91976) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-91976)
- **CVE-2026-91974** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-91974) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-91974)
- **CVE-2026-86036** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86036) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86036)
- **CVE-2026-18088** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18088)
- **CVE-2026-156192** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156192)
- **CVE-2026-156191** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156191)
- **CVE-2026-156190** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156190)
- **CVE-2026-156161** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156161) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156161)
- **CVE-2026-156144** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156144) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156144)
- **CVE-2026-156125** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156125) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156125)
- **CVE-2026-156111** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156111) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156111)
- **CVE-2026-156109** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156109) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156109)
- **CVE-2026-156080** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156080) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156080)
- **CVE-2026-156054** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156054) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156054)
- **CVE-2026-156044** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156044) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156044)
- **CVE-2026-156043** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156043) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156043)
- **CVE-2026-156015** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156015) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156015)
- **CVE-2026-155991** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155991) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155991)
- **CVE-2026-155989** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155989) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155989)
- **CVE-2026-155984** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155984) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155984)
- **CVE-2026-155983** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155983) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155983)
- **CVE-2026-155981** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155981) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155981)
- **CVE-2026-155980** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155980) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155980)
- **CVE-2026-155756** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155756) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155756)
- **CVE-2026-155441** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155441) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155441)
- **CVE-2026-155382** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155382) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155382)
- **CVE-2026-153060** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153060) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-153060)
- **CVE-2026-153059** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153059) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-153059)
- **CVE-2026-152407** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152407) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152407)
- **CVE-2026-150035** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150035) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150035)
- **CVE-2026-127465** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127465)
- **CVE-2026-108370** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-108370) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-108370)
- **CVE-2026-155990** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155990) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155990)
- **CVE-2026-155988** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155988) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155988)
- **CVE-2026-155356** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155356) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155356)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
