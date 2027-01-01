# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**19** 筆符合目前門檻的重要變化；事件統計：NEW_CVE=18、NEW_KEV=1。
- Intelligence 候選：**30** 筆；P1 **12**、P2 **0**、P3 **0**、WATCH **18**。
- Baseline：state / generated_at=2026-12-31T07:34:03.540252+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-160777、CVE-2026-97229、CVE-2026-9586、CVE-2026-61500、CVE-2026-45247。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **19** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-160777｜Halo Service Solutions / HaloPSA
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01446 / percentile=0.74947
- **CISA KEV**：listed=true / date_added=2026-12-31 / due_date=2027-01-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-28T22:19:27.153 / 2027-01-01T05:19:23.013
- **官方描述（原文）**：Halo Service Solutions HaloPSA contains an authentication bypass using an alternate path or channel vulnerability in the /api/Tickets endpoint that allows an unauthenticated attacker to access trusted ticket-import functionality and execute attacker-controlled SQL operations as the HaloPSA database login. This can be used to create an Administrator API application, reset administrator passwords, and delete tickets.

### 2. CVE-2026-163768｜WGDashboard / WGDashboard
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T03:17:42.807)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T03:17:42.807 / 2027-01-01T03:17:42.807
- **官方描述（原文）**：WGDashboard 4.3.0 before 4.3.5 contains an improper restriction of excessive authentication attempts vulnerability that allows unauthenticated attackers to take over client accounts by brute-forcing six-digit reset tokens. Attackers knowing a client's email can request a token, guess all values via /client/api/resetPassword, reset the password and TOTP secret, and read WireGuard private keys.

### 3. CVE-2026-163741｜LeeMangold / OpenGRC
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T03:17:37.440)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T03:17:37.440 / 2027-01-01T03:17:37.440
- **官方描述（原文）**：OpenGRC before 1.1.0 contains a missing authentication vulnerability in the vendor portal survey access page that allows unauthenticated attackers to overwrite vendor user passwords via the setPassword() action. Attackers who know or enumerate a survey ID can take over the respondent's vendor account or register a new one, then read and modify that vendor's surveys, answers and documents.

### 4. CVE-2026-163740｜Dolibarr / Dolibarr ERP CRM
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T03:17:37.237)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T03:17:37.237 / 2027-01-01T03:17:37.407
- **官方描述（原文）**：Dolibarr ERP CRM 8.0.0 through 24.0.4 contains an authentication bypass vulnerability in check_user_password_ldap() that allows unauthenticated attackers to log in by submitting an empty password. Attackers who know a login name, including an administrator's, can exploit directories treating empty-password binds as unauthenticated success via WebDAV, SOAP, or OpenID-enabled logins to open that user's session.

### 5. CVE-2026-163684｜madarco / agentbox
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T22:19:18.117)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T22:19:18.117 / 2026-12-31T22:19:18.117
- **官方描述（原文）**：AgentBox before 0.39.0 contains an argument injection vulnerability in the relay's handleGitRpc() function that allows code inside a box to execute host commands via unsanitized git remote values. Attackers, including prompt-injected coding agents, can send a git.fetch or git.push remote beginning with a dash to run commands on the host as the AgentBox user.

### 6. CVE-2026-163672｜eanygo / SadernT
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T20:19:16.047)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T20:19:16.047 / 2026-12-31T20:19:16.047
- **官方描述（原文）**：Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in eanygo SadernT. This issue affects SadernT: 4.2.27.25 and earlier.

### 7. CVE-2026-163630｜PrzemekSkw / imagemagick-webui
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T19:18:38.280)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T19:18:38.280 / 2026-12-31T19:18:38.280
- **官方描述（原文）**：imagemagick-webui before 1.1.10 contains an authentication bypass vulnerability that allows unauthenticated attackers to forge login tokens using a default, publicly published jwt_secret value. Attackers can sign HS256 tokens for any user id to impersonate that user and read, modify, or delete their images, even with REQUIRE_LOGIN enabled.

### 8. CVE-2026-163604｜craftcms / cms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T18:19:43.733)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T18:19:43.733 / 2026-12-31T18:19:43.907
- **官方描述（原文）**：In Craft CMS 5.12.8 and 6.0.0-beta.6, RelationArgumentHandler::getIds() passes the criteria of the relatedToEntries, relatedToAssets, relatedToCategories, relatedToTags and relatedToUsers GraphQL arguments to the element type’s resolver, which calls a query method for each criteria key. When Dev Mode is off, Craft doesn’t reject fields that the type they’re selected on doesn’t define, so their arguments aren’t validated, nor are the arguments of the fields within them, but eager loading still passes them to these handlers and to eager-loading queries. A request to /actions/graphql/api can therefore call query methods such as andWhere() with raw SQL, or attachBehaviors() with arbitrary object configuration.

### 9. CVE-2026-163527｜Project-MONAI / MONAI Label
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T13:18:07.687)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T13:18:07.687 / 2026-12-31T13:18:07.687
- **官方描述（原文）**：MONAI Label 0.1.0 before 0.8.9 contains an insecure default initialization vulnerability that allows unauthenticated attackers to access the server because start_server binds to all interfaces while MONAI_LABEL_AUTH_ENABLE defaults to false. Attackers with network access can read and modify studies, images and labels through datastore endpoints and invoke administrative API operations.

### 10. CVE-2026-163495｜liusida / ComfyUI-Login
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T13:18:00.977)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T13:18:00.977 / 2026-12-31T13:18:00.977
- **官方描述（原文）**：ComfyUI-Login before 1.0.1 contains an authentication bypass vulnerability in the check_login_status middleware in password.py that skips login checks for paths ending in .js, .css, .css.map or .ico. Unauthenticated attackers can call /userdata/{file} routes with such suffixed file names to read, rename, overwrite and delete user data files including saved workflows and comfy.settings.json.

### 11. CVE-2026-163474｜stormkit-io / stormkit-io
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T13:17:56.210)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T13:17:56.210 / 2026-12-31T13:17:56.210
- **官方描述（原文）**：Stormkit before 2026.09.28.1 contains a missing authentication vulnerability in handlerInboundWebhooks() that allows unauthenticated attackers to trigger deployments by sending unsigned Git provider webhooks. Attackers knowing a connected repository name can forge pull request payloads pointing to attacker-controlled repositories, running build scripts with environment variables and Git access tokens exposed.

### 12. CVE-2026-163473｜stormkit-io / stormkit-io
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T13:17:56.010)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T13:17:56.010 / 2026-12-31T13:17:56.010
- **官方描述（原文）**：Stormkit before 2026.09.29.1 contains a missing authentication vulnerability in the GET /admin/git/github/callback handler that only validates a JWT state token also issued to anonymous visitors. Unauthenticated attackers can complete the manifest flow with their own GitHub App to overwrite GitHub credentials, taking over login, repository access, and webhook-triggered builds.

### 13. CVE-2026-163465｜guaardvark / guaardvark
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T13:17:53.927)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T13:17:53.927 / 2026-12-31T13:17:53.927
- **官方描述（原文）**：Guaardvark before 3.7.0 contains a missing authentication vulnerability in plugin control routes of backend/api/plugins_api.py because /api/plugins is absent from the auth_guard protected prefix lists. Unauthenticated remote attackers can start, stop, install and reconfigure plugins, rewriting a plugin's service_url to redirect chat and render requests to attacker-controlled servers.

### 14. CVE-2026-163464｜guaardvark / guaardvark
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T13:17:53.717)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T13:17:53.717 / 2026-12-31T13:17:53.717
- **官方描述（原文）**：Guaardvark before 3.6.0 contains a missing authentication vulnerability that allows unauthenticated remote attackers to reach POST /api/swarm/launch because auth_guard.py omits it from protected route lists. Attackers can submit a plan that swarm coding agents execute with permission prompts disabled, achieving remote code execution as the Guaardvark user.

### 15. CVE-2026-162960｜Linksys / RE6700
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T23:18:16.320)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T23:18:16.320 / 2026-12-31T23:18:16.543
- **官方描述（原文）**：A security vulnerability has been detected in Linksys RE6700 1.2.07.001. Affected is the function systemCommand/pingstart in the library mod_form.so. The manipulation of the argument command/ping_times/ping_size leads to os command injection. Remote exploitation of the attack is possible. The exploit has been disclosed publicly and may be used.

### 16. CVE-2026-162740｜ICP DAS / UA-5200
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T08:19:17.853)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.03737 / percentile=0.90511
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T08:19:17.853 / 2026-12-31T08:19:18.070
- **官方描述（原文）**：A vulnerability was determined in ICP DAS UA-5200 1.5.6.5/1.5.8.7. Affected by this issue is the function _GetWebAllLink_ of the file /app/Web/Server/ArmAngstromInstructionSet.js of the component Web Server CGI Interface. Executing a manipulation of the argument ParameterArray can lead to os command injection. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### 17. CVE-2026-162739｜ICP DAS / UA-2200
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T08:19:17.603)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.03661 / percentile=0.90315
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T08:19:17.603 / 2026-12-31T08:19:17.820
- **官方描述（原文）**：A vulnerability was found in ICP DAS UA-2200 1.5.6.5/1.5.9.2. Affected by this vulnerability is the function Lan1_SetIpv4StaticIp/Lan2_SetIpv4StaticIp of the file /app/Web/Server/ArmAngstromInstructionSet.js of the component LAN IPv4 Static IP Command. Performing a manipulation of the argument ParameterArray results in os command injection. Remote exploitation of the attack is possible. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 18. CVE-2026-160909｜joomboost.com / JoomVideos extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T16:22:07.683)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T16:22:07.683 / 2026-12-31T16:22:07.683
- **官方描述（原文）**：Joomla Extension - joomboost.com - Uploads, imports and embed codes bypass member rights, file type and quota checks in JoomVideos extension 1.0.0-6.2.0 - Not every form for uploads, imports and embed codes applied the rights of the member, the allowed file types and the quotas. The issue is fixed in version 6.2.1.

### 19. CVE-2026-156884｜Pexip / Infinity
- **Delta event**：NEW_CVE (from=未確認; to=2027-01-01T07:18:08.633)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2027-01-01T07:18:08.633 / 2027-01-01T07:18:08.633
- **官方描述（原文）**：Pexip Infinity before 41.3, plus 42.0 and 42.1, is affected by improper input validation that allows a remote attacker to trigger an abort or execute code remotely as an unprivileged user on a Pexip Infinity Conferencing Node.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-160777｜Halo Service Solutions / HaloPSA
- **Title**：Halo Service Solutions HaloPSA Authentication Bypass Using an Alternate Path or Channel Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01446 / percentile=0.74947
- **CISA KEV**：listed=true / date_added=2026-12-31 / due_date=2027-01-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Halo Service Solutions HaloPSA contains an authentication bypass using an alternate path or channel vulnerability in the /api/Tickets endpoint that allows an unauthenticated attacker to access trusted ticket-import functionality and execute attacker-controlled SQL operations as the HaloPSA database login. This can be used to create an Administrator API application, reset administrator passwords, and delete tickets.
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
- **EPSS**：0.43607 / percentile=0.98817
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
- **EPSS**：0.64275 / percentile=0.99273
- **CISA KEV**：listed=true / date_added=2026-11-30 / due_date=2026-12-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Rejetto HTTP File Server (HFS) contains a use of cryptographically weak pseudo-random number generator vulnerability that allows an unauthenticated remote attacker to recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and execute arbitrary code via the server_code configuration feature.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-45247｜Mirasvit / Mirasvit Full Page Cache Warmer
- **Title**：Mirasvit Full Page Cache Warmer Deserialization of Untrusted Data Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.8471 / percentile=0.99714
- **CISA KEV**：listed=true / date_added=2026-06-03 / due_date=2026-06-06
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Mirasvit Full Page Cache Warmer contains a deserialization of untrusted data vulnerability that could allow unauthenticated attackers to achieve remote code execution by supplying a crafted serialized PHP object in the CacheWarmer cookie.
- **CISA Required Action（原文）**：Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-41940｜WebPros / cPanel & WHM and WP2 (WordPress Squared)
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

### 7. CVE-2026-147577｜Fortinet / FortiAnalyzer and FortiManager
- **Title**：Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.12421 / percentile=0.96459
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Fortinet FortiAnalyzer and FortiManager contain an improper authentication vulnerability that allows an unauthenticated attacker to execute administrative commands on the affected device via crafted HTTP or HTTPS requests.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 8. CVE-2026-139968｜Six Apart / Movable Type
- **Title**：Six Apart Movable Type Code Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.09362 / percentile=0.9568
- **CISA KEV**：listed=true / date_added=2026-12-28 / due_date=2026-12-31
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Six Apart Movable Type contains a code injection vulnerability that may allow a remote unauthenticated attacker to execute arbitrary Perl code.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 9. CVE-2026-125615｜Six Apart / Movable Type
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

### 10. CVE-2026-109619｜PHP Group / PHP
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


### 其他 P1

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-109618 | P1 / 100 | PHP Group / PHP | v4.0 9.2 (CRITICAL) | 0.99999 / percentile=0.99999 | listed=true / date_added=2026-10-26 / due_date=2026-10-29 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2025-24016 | P1 / 100 | Wazuh / Wazuh Server | v3.1 9.9 (CRITICAL) | 0.96554 / percentile=0.99881 | listed=true / date_added=2025-06-10 / due_date=2025-07-01 | status=known_exploited / source=cisa_kev | Unknown |

## P2 / P3｜排程處理與監控

目前沒有 P2 / P3 項目。

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-163768 | WATCH / 28 | WGDashboard / WGDashboard | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163741 | WATCH / 28 | LeeMangold / OpenGRC | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163740 | WATCH / 28 | Dolibarr / Dolibarr ERP CRM | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163684 | WATCH / 28 | madarco / agentbox | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163672 | WATCH / 28 | eanygo / SadernT | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163630 | WATCH / 28 | PrzemekSkw / imagemagick-webui | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163604 | WATCH / 28 | craftcms / cms | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163527 | WATCH / 28 | Project-MONAI / MONAI Label | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163495 | WATCH / 28 | liusida / ComfyUI-Login | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163474 | WATCH / 28 | stormkit-io / stormkit-io | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163473 | WATCH / 28 | stormkit-io / stormkit-io | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163465 | WATCH / 28 | guaardvark / guaardvark | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-163464 | WATCH / 28 | guaardvark / guaardvark | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-162960 | WATCH / 28 | Linksys / RE6700 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-162740 | WATCH / 28 | ICP DAS / UA-5200 | v4.0 9.3 (CRITICAL) | 0.03737 / percentile=0.90511 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-162739 | WATCH / 28 | ICP DAS / UA-2200 | v4.0 9.3 (CRITICAL) | 0.03661 / percentile=0.90315 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160909 | WATCH / 28 | joomboost.com / JoomVideos extension for Joomla | v4.0 9.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-156884 | WATCH / 28 | Pexip / Infinity | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：18。
- EPSS 未確認：16；Exploitation status 未確認：18。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2027-01-01T07:47:15.992004+00:00`；Delta generated at：`2027-01-01T07:47:15.992004+00:00`。

---

## 可驗證資料來源

- **CVE-2026-160777** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160777) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-160777) · [Vendor / Advisory (status.haloservicesolutions.com)](https://status.haloservicesolutions.com/pages/incident/63ef45da7ee94905308a1a4a/6b318584f2a4d403d2308306) · [Vendor / Advisory (usehalo.com)](https://www.usehalo.com/checking-for-a-halo2shell-exploit) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-97229** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97229) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-97229) · [Vendor / Advisory (ruby-lang.org)](https://www.ruby-lang.org/en/news/2026/10/23/regexp-fixes-for-gitlab-cves) · [Vendor / Advisory (docs.gitlab.com)](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-4-2-released/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9586** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9586) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9586) · [Vendor / Advisory (sangomakb.atlassian.net)](https://sangomakb.atlassian.net/wiki/spaces/Switchvox/pages/1802371073/Switchvox+-+Release+Notes+Version+8.4.0.2+July+14+2026) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-61500** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-61500) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-61500) · [Vendor / Advisory (github.com)](https://github.com/rejetto/hfs/releases/tag/v3.2.1) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-45247** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-45247) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-45247) · [Vendor / Advisory (mirasvit.com)](https://mirasvit.com/package/changelog/?package=mirasvit/module-cache-warmer)
- **CVE-2026-163768** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163768)
- **CVE-2026-163741** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163741)
- **CVE-2026-163740** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163740)
- **CVE-2026-163684** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163684)
- **CVE-2026-163672** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163672)
- **CVE-2026-163630** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163630)
- **CVE-2026-163604** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163604)
- **CVE-2026-163527** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163527)
- **CVE-2026-163495** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163495)
- **CVE-2026-163474** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163474)
- **CVE-2026-163473** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163473)
- **CVE-2026-163465** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163465)
- **CVE-2026-163464** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-163464)
- **CVE-2026-162960** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162960)
- **CVE-2026-162740** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162740) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162740)
- **CVE-2026-162739** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162739) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162739)
- **CVE-2026-160909** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160909)
- **CVE-2026-156884** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156884)
- **CVE-2026-41940** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-41940) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-41940) · [Vendor / Advisory (support.cpanel.net)](https://support.cpanel.net/hc/en-us/articles/40073787579671-cPanel-WHM-Security-Update-04-28-2026) · [Vendor / Advisory (docs.cpanel.net)](https://docs.cpanel.net/release-notes/release-notes/) · [Vendor / Advisory (docs.wpsquared.com)](https://docs.wpsquared.com/changelogs/versions/changelog/#13617)
- **CVE-2026-147577** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147577) · [Vendor / Advisory (fortiguard.com)](https://www.fortiguard.com/psirt/FG-IR-26-290) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-139968** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139968) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139968) · [Vendor / Advisory (sixapart.jp)](https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html) · [Vendor / Advisory (movabletype.org)](https://movabletype.org/news/2026/12/mt-933-released.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-125615** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125615) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-125615) · [Vendor / Advisory (sixapart.jp)](https://www.sixapart.jp/movabletype/news/2026/12/01-1100.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-109619** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109619) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-109619) · [Vendor / Advisory (php.net)](https://www.php.net/) · [CISA](https://www.cisa.gov/news-events/alerts/2026/10/21/critical-vulnerabilities-php-require-immediate-patching) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-109618** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109618) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-109618) · [Vendor / Advisory (php.net)](https://www.php.net/) · [CISA](https://www.cisa.gov/news-events/alerts/2026/10/21/critical-vulnerabilities-php-require-immediate-patching) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2025-24016** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-24016) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-24016) · [Vendor / Advisory (wazuh.com)](https://wazuh.com/blog/addressing-the-cve-2025-24016-vulnerability/) · [Vendor / Advisory (github.com)](https://github.com/wazuh/wazuh/security/advisories/GHSA-hcrc-79hj-m3qh)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
