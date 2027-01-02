# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**14** 筆符合目前門檻的重要變化；事件統計：NEW_CVE=14。
- Intelligence 候選：**30** 筆；P1 **17**、P2 **0**、P3 **0**、WATCH **13**。
- Baseline：state / generated_at=2027-01-01T07:47:15.992004+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-149358、CVE-2026-97229、CVE-2026-9586、CVE-2026-61500、CVE-2026-41940。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **14** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-149358｜CAREL / boss Supervisors
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T12:19:17.843)
- **Risk**：P1 / score 98；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-29 / due_date=2027-01-01
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2027-01-01T12:19:17.843 / 2027-01-01T12:19:17.843
- **官方描述（原文）**：CAREL boss supervisors contain a use of weak credentials vulnerability that allows a remote attacker with access to the web management interface to use predictable credentials for a built-in privileged account. Successful exploitation can provide administrative access, expose supervision data, and allow changes to settings such as set points, schedules, and alarms, potentially disrupting refrigeration and HVAC supervision.

### 2. CVE-2027-26760｜yunusemrejs / drag-drop-content-types-strapi5
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T18:19:24.063)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T18:19:24.063 / 2027-01-01T18:19:24.063
- **官方描述（原文）**：drag-drop-content-types-strapi5 before 1.1.1 contains a missing authentication vulnerability that allows unauthenticated attackers to access arbitrary content types via admin routes registered with auth disabled. Attackers can send requests to the sort-index and batch-update routes with a chosen contentType to read admin::user entries and a Super Admin's password reset token, taking over the administrator account.

### 3. CVE-2027-26759｜markbeep / AudioBookRequest
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T18:19:23.387)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T18:19:23.387 / 2027-01-01T18:19:23.830
- **官方描述（原文）**：AudioBookRequest before 2.0.4 contains a missing authentication vulnerability in the POST /init/hx-init setup endpoint that allows unauthenticated attackers to create root administrators after restarts. Attackers can send requests before the in-memory user_exists flag is set to add an administrator account or set login type to none, disabling authentication.

### 4. CVE-2027-26756｜G-grbz / Jellyfin-MonWUI-Plugin
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T17:17:42.097)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T17:17:42.097 / 2027-01-01T17:17:42.097
- **官方描述（原文）**：Jellyfin-MonWUI-Plugin (JMSFusion) through 3.7.0 contains a missing authentication vulnerability in JMSFusionApiController and SliderAssetsController that allows unauthenticated attackers to change plugin configuration and read files. Attackers can POST to /Plugins/JMSFusion/Configuration to set ScriptDirectory to root, then read the Jellyfin database via /slider to steal administrator access tokens.

### 5. CVE-2027-26730｜Nevysha / Cozy-Nest
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T17:17:41.897)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T17:17:41.897 / 2027-01-01T17:17:41.897
- **官方描述（原文）**：Cozy-Nest through 2.4.4 contains a missing authentication vulnerability in the get_image and delete_image handlers that allows unauthenticated attackers to read and delete arbitrary files via the path parameter. Attackers can send GET or DELETE requests to /cozy-nest/image to read files like /proc/self/cmdline, disclosing --api-auth and --gradio-auth credentials, or remove files.

### 6. CVE-2026-163975｜th30d4y / OpenLearnX
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T18:19:22.123)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T18:19:22.123 / 2027-01-01T18:19:22.300
- **官方描述（原文）**：OpenLearnX before 3.0.1 contains an authentication bypass vulnerability in the wallet_login() handler for POST /api/auth/wallet-login because verify_wallet_signature() is a stub returning True. Unauthenticated attackers can submit any wallet address with an arbitrary signature to obtain a valid JWT, taking over or creating the account bound to that wallet.

### 7. CVE-2026-163973｜Zafer-Liu / Data-Analysis-Agent
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T18:19:21.750)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T18:19:21.750 / 2027-01-01T18:19:21.750
- **官方描述（原文）**：Data-Analysis-Agent before 1.7.2 contains an unauthenticated remote code execution vulnerability that allows network attackers to launch stdio MCP servers via POST /api/mcp/servers without credentials. Attackers can register an allowlisted interpreter like python3 -m webbrowser with a malicious BROWSER environment variable to execute shell commands as the application user.

### 8. CVE-2026-163962｜LC044 / TrailSnap
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T18:19:19.477)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T18:19:19.477 / 2027-01-01T18:19:19.477
- **官方描述（原文）**：TrailSnap before 0.23.1 contains an improper restriction of excessive authentication attempts vulnerability in the password reset flow of package/server/app/api/auth.py that allows unauthenticated attackers to guess security answers without limit. Attackers can retrieve a user's security question via POST /auth/check-reset-user and brute force answers via POST /auth/reset-password to reset passwords and take over accounts, including the administrator.

### 9. CVE-2026-163937｜coderaiser / cloudcmd
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T17:17:40.977)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T17:17:40.977 / 2027-01-01T17:17:40.977
- **官方描述（原文）**：Cloud Commander before 19.25.2 contains an improper restriction of excessive authentication attempts vulnerability in server/server.js that allows unauthenticated attackers to bypass login rate limiting. Attackers can rotate X-Forwarded-For header values or send Basic credentials through socket.io handshakes to make unlimited password guesses against the configured account.

### 10. CVE-2026-163905｜NocoBase / NocoBase
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T15:17:32.033)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T15:17:32.033 / 2027-01-01T15:17:32.190
- **官方描述（原文）**：NocoBase before 2.2.59 contains an incorrect authorization vulnerability in the @nocobase/database Repository that allows authenticated users to access unauthorized collections by supplying a targetCollection or values.__collection override. Attackers with self sign-up accounts can call actions like uiSchemaTemplates:get to read other users' e-mails and roles and grant themselves the admin role.

### 11. CVE-2026-163891｜PGYER / codefever
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T15:17:29.323)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T15:17:29.323 / 2027-01-01T15:17:29.323
- **官方描述（原文）**：PGYER CodeFever before commit a698d5a contains a two-factor authentication bypass vulnerability that allows attackers with a user's password to brute force verification codes. Attackers can send repeated requests to POST /user/verify without attempt limits, or authenticate via Git over HTTP using only credentials, to access accounts and repositories.

### 12. CVE-2026-163802｜D-Link / DCS-932L
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T22:19:47.653)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T22:19:47.653 / 2027-01-01T22:19:47.880
- **官方描述（原文）**：A vulnerability has been found in D-Link DCS-932L 1.14.04. This impacts the function websKernalParameter of the file /bin/alphapd. Such manipulation of the argument Currenttime leads to os command injection. The attack can be launched remotely. The exploit has been disclosed to the public and may be used.

### 13. CVE-2026-160013｜Wasiliy Strecker / Contest Gallery
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T14:18:42.440)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T14:18:42.440 / 2027-01-01T14:18:42.593
- **官方描述（原文）**：Improper Control of Generation of Code ('Code Injection') vulnerability in Wasiliy Strecker Contest Gallery contest-gallery allows Remote Code Inclusion.This issue affects Contest Gallery: from n/a before 35.0.3.

### 14. CVE-2026-156503｜cozmoslabs / TranslatePress – Translate Multilingual sites with AI Translation
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T20:18:34.843)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T20:18:34.843 / 2027-01-01T20:18:35.010
- **官方描述（原文）**：The TranslatePress – Translate Multilingual sites with AI Translation plugin for WordPress is vulnerable to Sensitive Information Exposure in all versions up to, and including, 3.4.3 via the 'language' parameter of trp-ajax.php. This is due to password reset emails being stored in the translation dictionary when the wp-login.php check in the wp_mail_filter function is evaded, and to an SQL comment injection that exposes every dictionary row. This makes it possible for unauthenticated attackers to extract the password reset link of any user, including administrators, with the plaintext reset key and login name, and use it to set a new password and take over the account. This affects sites on Apache servers with the default wp-config.php layout and at least one translation language configured.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-149358｜CAREL / boss Supervisors
- **Title**：CAREL boss Supervisors Use of Weak Credentials Vulnerability
- **Risk**：P1 / score 98；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-29 / due_date=2027-01-01
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：CAREL boss supervisors contain a use of weak credentials vulnerability that allows a remote attacker with access to the web management interface to use predictable credentials for a built-in privileged account. Successful exploitation can provide administrative access, expose supervision data, and allow changes to settings such as set points, schedules, and alarms, potentially disrupting refrigeration and HVAC supervision.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-97229｜GitLab / Community Edition and Enterprise Edition
- **Title**：GitLab Community Edition and Enterprise Edition Integer Overflow or Wraparound Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.76447 / percentile=0.99558
- **CISA KEV**：listed=true / date_added=2026-10-29 / due_date=2026-11-01
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：GitLab Community Edition and Enterprise Edition contain a integer overflow or wraparound vulnerability that could allow an unauthenticated user to execute arbitrary code on the GitLab server via a specially crafted regular expression in a CI/CD configuration, due to insufficient regular expression validation.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-9586｜Sangoma / Switchvox
- **Title**：Sangoma Switchvox SQL Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.43607 / percentile=0.98819
- **CISA KEV**：listed=true / date_added=2026-09-02 / due_date=2026-09-05
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Sangoma Switchvox contains a SQL injection vulnerability which allows an unauthenticated remote attacker to execute arbitrary SQL statements against the backend PostgreSQL database using a single crafted request, including database operations and remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-61500｜Rejetto / HTTP File Server (HFS)
- **Title**：Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.66288 / percentile=0.99317
- **CISA KEV**：listed=true / date_added=2026-11-30 / due_date=2026-12-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Rejetto HTTP File Server (HFS) contains a use of cryptographically weak pseudo-random number generator vulnerability that allows an unauthenticated remote attacker to recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and execute arbitrary code via the server_code configuration feature.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-41940｜WebPros / cPanel & WHM and WP2 (WordPress Squared)
- **Title**：WebPros cPanel & WHM and WP2 (WordPress Squared) Missing Authentication for Critical Function Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、KNOWN_RANSOMWARE_USE(+20)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.98907 / percentile=0.99929
- **CISA KEV**：listed=true / date_added=2026-04-30 / due_date=2026-05-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Known
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：WebPros cPanel & WHM (WebHost Manager) and WP2 (WordPress Squared) contain an authentication bypass vulnerability in the login flow that allows unauthenticated remote attackers to gain unauthorized access to the control panel.
- **CISA Required Action（原文）**：Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-160777｜Halo Service Solutions / HaloPSA
- **Title**：Halo Service Solutions HaloPSA Authentication Bypass Using an Alternate Path or Channel Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.08548 / percentile=0.95366
- **CISA KEV**：listed=true / date_added=2026-12-31 / due_date=2027-01-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Halo Service Solutions HaloPSA contains an authentication bypass using an alternate path or channel vulnerability in the /api/Tickets endpoint that allows an unauthenticated attacker to access trusted ticket-import functionality and execute attacker-controlled SQL operations as the HaloPSA database login. This can be used to create an Administrator API application, reset administrator passwords, and delete tickets.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 7. CVE-2026-147577｜Fortinet / FortiAnalyzer and FortiManager
- **Title**：Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.12421 / percentile=0.96461
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Fortinet FortiAnalyzer and FortiManager contain an improper authentication vulnerability that allows an unauthenticated attacker to execute administrative commands on the affected device via crafted HTTP or HTTPS requests.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 8. CVE-2026-125615｜Six Apart / Movable Type
- **Title**：Six Apart Movable Type OS Command Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.8246 / percentile=0.99676
- **CISA KEV**：listed=true / date_added=2026-12-23 / due_date=2026-12-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Six Apart Movable Type contains an OS command injection vulnerability in mt-wizard.cgi that allows an unauthenticated remote attacker to execute arbitrary operating system commands by sending a specially crafted request.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 9. CVE-2026-109619｜PHP Group / PHP
- **Title**：PHP Stale Internal Request-State Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.99999 / percentile=0.99999
- **CISA KEV**：listed=true / date_added=2026-10-26 / due_date=2026-10-29
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：PHP contains a stale internal request-state vulnerability that allows for unauthenticated remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 10. CVE-2026-109618｜PHP Group / PHP
- **Title**：PHP Memory Corruption Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.99999 / percentile=0.99999
- **CISA KEV**：listed=true / date_added=2026-10-26 / due_date=2026-10-29
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：PHP contains an out-of-memory corruption vulnerability that allows for unauthenticated remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


### 其他 P1

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2025-24016 | P1 / 100 | Wazuh / Wazuh Server | v3.1 9.9 (CRITICAL) | 0.96554 / percentile=0.99881 | listed=true / date_added=2025-06-10 / due_date=2025-07-01 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2025-23209 | P1 / 100 | Craft CMS / Craft CMS | v3.1 8.1 (HIGH) | 0.23539 / percentile=0.97929 | listed=true / date_added=2025-02-20 / due_date=2025-03-13 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-161211 | P1 / 98 | Validator / Nu.Validator | v3.1 9.8 (CRITICAL) | 0.06258 / percentile=0.93973 | listed=true / date_added=2026-12-29 / due_date=2027-01-01 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-152654 | P1 / 98 | SonicWall / SMA1000 Appliances | v3.1 9.8 (CRITICAL) | 0.0739 / percentile=0.94771 | listed=true / date_added=2026-12-28 / due_date=2026-12-31 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-96951 | P1 / 95 | Microsoft / Windows | v3.1 8.8 (HIGH) | 0.14472 / percentile=0.96847 | listed=true / date_added=2026-10-13 / due_date=2026-10-16 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-154269 | P1 / 93 | Drupal / Core | v3.1 5.3 (MEDIUM) | 0.23955 / percentile=0.97965 | listed=true / date_added=2026-12-17 / due_date=2026-12-20 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-94182 | P1 / 90 | PaperCut / PaperCut NG/MF | v4.0 9.3 (CRITICAL) | 0.01693 / percentile=0.78607 | listed=true / date_added=2026-12-30 / due_date=2027-01-02 | status=known_exploited / source=cisa_kev | Unknown |

## P2 / P3｜排程處理與監控

目前沒有 P2 / P3 項目。

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2027-26760 | WATCH / 28 | yunusemrejs / drag-drop-content-types-strapi5 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2027-26759 | WATCH / 28 | markbeep / AudioBookRequest | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2027-26756 | WATCH / 28 | G-grbz / Jellyfin-MonWUI-Plugin | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2027-26730 | WATCH / 28 | Nevysha / Cozy-Nest | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163975 | WATCH / 28 | th30d4y / OpenLearnX | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163973 | WATCH / 28 | Zafer-Liu / Data-Analysis-Agent | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163962 | WATCH / 28 | LC044 / TrailSnap | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163937 | WATCH / 28 | coderaiser / cloudcmd | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163905 | WATCH / 28 | NocoBase / NocoBase | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163891 | WATCH / 28 | PGYER / codefever | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163802 | WATCH / 28 | D-Link / DCS-932L | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160013 | WATCH / 28 | Wasiliy Strecker / Contest Gallery | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156503 | WATCH / 28 | cozmoslabs / TranslatePress – Translate Multilingual sites with AI Translation | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：13。
- EPSS 未確認：14；Exploitation status 未確認：13。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2027-01-02T07:23:05.127042+00:00`；Delta generated at：`2027-01-02T07:23:05.127042+00:00`。

---

## 可驗證資料來源

- **CVE-2026-149358** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149358) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (cmslr.carel.com)](https://cmslr.carel.com/documents/d/global/202673_security_advisory) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-97229** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97229) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-97229) · [Vendor / Advisory (ruby-lang.org)](https://www.ruby-lang.org/en/news/2026/10/23/regexp-fixes-for-gitlab-cves) · [Vendor / Advisory (docs.gitlab.com)](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-4-2-released/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9586** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9586) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9586) · [Vendor / Advisory (sangomakb.atlassian.net)](https://sangomakb.atlassian.net/wiki/spaces/Switchvox/pages/1802371073/Switchvox+-+Release+Notes+Version+8.4.0.2+July+14+2026) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-61500** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-61500) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-61500) · [Vendor / Advisory (github.com)](https://github.com/rejetto/hfs/releases/tag/v3.2.1) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-41940** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-41940) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-41940) · [Vendor / Advisory (support.cpanel.net)](https://support.cpanel.net/hc/en-us/articles/40073787579671-cPanel-WHM-Security-Update-04-28-2026) · [Vendor / Advisory (docs.cpanel.net)](https://docs.cpanel.net/release-notes/release-notes/) · [Vendor / Advisory (docs.wpsquared.com)](https://docs.wpsquared.com/changelogs/versions/changelog/#13617)
- **CVE-2027-26760** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2027-26760)
- **CVE-2027-26759** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2027-26759)
- **CVE-2027-26756** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2027-26756)
- **CVE-2027-26730** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2027-26730)
- **CVE-2026-163975** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163975)
- **CVE-2026-163973** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163973)
- **CVE-2026-163962** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163962)
- **CVE-2026-163937** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163937)
- **CVE-2026-163905** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163905)
- **CVE-2026-163891** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163891)
- **CVE-2026-163802** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163802)
- **CVE-2026-160013** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160013)
- **CVE-2026-156503** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156503)
- **CVE-2026-160777** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160777) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-160777) · [Vendor / Advisory (status.haloservicesolutions.com)](https://status.haloservicesolutions.com/pages/incident/63ef45da7ee94905308a1a4a/6b318584f2a4d403d2308306) · [Vendor / Advisory (usehalo.com)](https://www.usehalo.com/checking-for-a-halo2shell-exploit) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-147577** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147577) · [Vendor / Advisory (fortiguard.com)](https://www.fortiguard.com/psirt/FG-IR-26-290) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-125615** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125615) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-125615) · [Vendor / Advisory (sixapart.jp)](https://www.sixapart.jp/movabletype/news/2026/12/01-1100.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-109619** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109619) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-109619) · [Vendor / Advisory (php.net)](https://www.php.net/) · [CISA](https://www.cisa.gov/news-events/alerts/2026/10/21/critical-vulnerabilities-php-require-immediate-patching) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-109618** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109618) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-109618) · [Vendor / Advisory (php.net)](https://www.php.net/) · [CISA](https://www.cisa.gov/news-events/alerts/2026/10/21/critical-vulnerabilities-php-require-immediate-patching) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2025-24016** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-24016) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-24016) · [Vendor / Advisory (wazuh.com)](https://wazuh.com/blog/addressing-the-cve-2025-24016-vulnerability/) · [Vendor / Advisory (github.com)](https://github.com/wazuh/wazuh/security/advisories/GHSA-hcrc-79hj-m3qh)
- **CVE-2025-23209** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-23209) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-23209) · [Vendor / Advisory (github.com)](https://github.com/craftcms/cms/security/advisories/GHSA-x684-96hh-833x)
- **CVE-2026-161211** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161211) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-161211) · [Vendor / Advisory (github.com)](https://github.com/validator/validator/releases/tag/26.12.22) · [Vendor / Advisory (github.com)](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-152654** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152654) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152654) · [Vendor / Advisory (psirt.global.sonicwall.com)](https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-96951** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-96951) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-96951) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/en-US/vulnerability/CVE-2026-96951)
- **CVE-2026-154269** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154269) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (drupal.org)](https://www.drupal.org/sa-core-2026-020) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-94182** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94182) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-94182) · [Vendor / Advisory (papercut.com)](https://www.papercut.com/kb/Main/security-bulletin-dec-2026/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
