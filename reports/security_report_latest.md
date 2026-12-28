# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**21** 筆符合目前門檻的重要變化；事件統計：NEW_CVE=21。
- Intelligence 候選：**30** 筆；P1 **9**、P2 **0**、P3 **0**、WATCH **21**。
- Baseline：state / generated_at=2026-12-27T06:45:07.049168+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-97229、CVE-2026-9586、CVE-2026-86934、CVE-2026-48356、CVE-2026-147577。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **21** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-160697｜LeedRSS / Leed
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T05:19:40.997)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T05:19:40.997 / 2026-12-28T05:19:40.997
- **官方描述（原文）**：LeedRSS Leed before 1.16.1 allows unauthenticated remote code execution because the installPlugin action in action.php omits an authentication check, allowing a remote user to invoke Plugin::install() in Plugin.class.php with an arbitrary archive URL that is extracted into the plugins/ directory and automatically included via common.php when declared with @type component.

### 2. CVE-2026-160694｜ITfoxtec / ITfoxtec.Identity.Saml2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T05:19:40.343)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T05:19:40.343 / 2026-12-28T05:19:40.343
- **官方描述（原文）**：ITfoxtec.Identity.Saml2 before 4.23.1 verifies the signature of an HTTP-Redirect binding message over a query string rebuilt by its own regex-based parser, but reads the SAML message itself from the web framework's parsed query collection. A remote attacker who holds any HTTP-Redirect SAMLResponse signed by a trusted identity provider, for example a signed LogoutResponse, can place a forged, unsigned SAMLResponse in front of it with a percent-encoded parameter name or a second '?' in the query string. The signature check passes on the genuine message and the forged one is processed, which allows authentication as any user at a service provider whose assertion consumer service accepts GET requests, as in the project's sample application. The ASP.NET Core (MvcCore) and .NET Framework (Mvc) packages are affected.

### 3. CVE-2026-160692｜geode-sdk / Geode Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T04:18:04.263)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T04:18:04.263 / 2026-12-28T04:18:04.263
- **官方描述（原文）**：Geode Server (geode-sdk/server) 0.1.0 before 0.61.3 keys GitHub device-flow login attempts by client IP address, and the POST /v1/login/github endpoint returns an existing unexpired login attempt to any client with the same IP address. A remote attacker who shares a public IP address with a victim (for example, behind CGNAT, a VPN, or a campus or corporate network), or who spoofs the victim's IP address, can obtain the victim's login attempt identifier and poll POST /v1/login/github/poll to receive the victim's Geode session once the victim completes GitHub authorization, resulting in account takeover.

### 4. CVE-2026-160691｜geode-sdk / Geode Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T04:18:04.037)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T04:18:04.037 / 2026-12-28T04:18:04.037
- **官方描述（原文）**：Geode Server (geode-sdk/server) 0.39.2 before 0.61.2 treats a GitHub app installation token scoped to a single repository, including a GitHub Actions GITHUB_TOKEN, as proof of the repository owner's identity when the POST /v1/login/github/token endpoint cannot determine a user from the submitted token. A remote attacker who can run a GitHub Actions workflow in any repository owned by the victim (for example, as a collaborator or as a contributor whose pull requests trigger workflows), or who obtains a leaked token for such a repository, can exchange the token for a Geode authentication token and take over the repository owner's Geode account. For repositories owned by an organization, the attacker gains access to the organization's Geode account, which is created if it does not exist.

### 5. CVE-2026-160690｜geode-sdk / Geode Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T04:18:03.797)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T04:18:03.797 / 2026-12-28T04:18:03.797
- **官方描述（原文）**：Geode Server (geode-sdk/server) 0.36.0 before 0.61.2 does not verify that a GitHub access token submitted to the POST /v1/login/github/token endpoint was issued to the server's own OAuth application. A remote attacker who obtains any valid GitHub access token for a victim's account, including a token with no scopes (for example, by getting the victim to authorize an attacker-controlled OAuth application), can exchange it for a Geode authentication token and take over the victim's Geode account, including verified developer, index staff, or administrator accounts that can publish or approve mod and loader updates.

### 6. CVE-2026-160675｜polterguy / magic
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T02:19:24.430)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T02:19:24.430 / 2026-12-28T02:19:24.430
- **官方描述（原文）**：Magic before 24.5.19 contains an unverified password change vulnerability in the magic.auth.change-password slot that allows attackers to reset passwords without the old password or role verification. Attackers can register as root through a self-registration flow issuing server-signed tokens, then call PUT /magic/system/auth/change-password to take over the real root account.

### 7. CVE-2026-160657｜ChangemakerStudios / Papercut-SMTP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T02:19:20.943)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T02:19:20.943 / 2026-12-28T02:19:20.943
- **官方描述（原文）**：Papercut SMTP 8.0.0 before 8.1.1 contains a missing authentication vulnerability in the PUT /api/rules handler that allows unauthenticated attackers to store Invoke Process rules. Attackers can set ProcessToRun and ProcessCommandLine values, then send one SMTP message to execute an arbitrary program as the service user.

### 8. CVE-2026-160651｜tg123 / sshpiper
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T02:19:19.840)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T02:19:19.840 / 2026-12-28T02:19:19.840
- **官方描述（原文）**：sshpiper before 1.6.4 contains an authentication bypass vulnerability in the kubernetes and yaml plugins, whose TestPassword() functions return true without configured htpasswd or authorized_keys. Unauthenticated remote attackers connecting with a matching username can log in with any password and reach upstream hosts or pods using stored keys, secrets or pods/exec access.

### 9. CVE-2026-160639｜skyhook-io / radar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T00:19:12.723)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T00:19:12.723 / 2026-12-28T00:19:12.910
- **官方描述（原文）**：Radar 1.4.4 before 1.21.5 contains a remote code execution vulnerability that allows users who can edit Secrets to run commands via untrusted kubeconfig exec plugins in handleCAPIClusterConnect(). Attackers can plant a malicious <cluster>-kubeconfig Cluster API Secret whose exec plugin runs on the operator's workstation upon Connect, exposing kubeconfig and cloud credentials.

### 10. CVE-2026-160603｜Mercury / MAX1500G
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T07:18:29.130)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T07:18:29.130 / 2026-12-28T07:18:29.467
- **官方描述（原文）**：A vulnerability was detected in Mercury MAX1500G 1.0_1.0.3_Build_20240624_Rel.41062. This vulnerability affects unknown code of the component dms. The manipulation results in os command injection. The attack may be launched remotely. The vendor was contacted early about this disclosure but did not respond in any way.

### 11. CVE-2026-160579｜NASA / CryptoLib
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-27T14:19:51.233)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-27T14:19:51.233 / 2026-12-27T14:19:51.233
- **官方描述（原文）**：NASA CryptoLib through 1.5.2 contains a key/nonce reuse vulnerability in Crypto_increment() that silently resets an overflowing Security Association IV counter to zero and returns success. Attackers observing TC, TM or AOS links using short IV fields can exploit AES-GCM nonce reuse after about 2^32 frames to recover plaintext relationships and forge authenticated frames.

### 12. CVE-2026-160567｜Pajand / opencoop
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-27T14:19:44.177)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-27T14:19:44.177 / 2026-12-27T14:19:44.177
- **官方描述（原文）**：OpenCOOP opencode-plugin before 1.15.0 contains a missing authentication vulnerability in host mode that allows remote attackers to dispatch MCP tool calls on /mcp, /sse and /messages without authenticating. Attackers reaching the 0.0.0.0 listener or public tunnel can call read_file and write_file to read and overwrite workspace files, and abuse /ui/api to read configuration and generate team invites.

### 13. CVE-2026-160555｜Ccapton / brook-web
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-27T14:19:41.713)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-27T14:19:41.713 / 2026-12-27T14:19:41.713
- **官方描述（原文）**：brook-web through 1.1 contains an OS command injection vulnerability in the AddPort resource that allows unauthenticated attackers to execute commands via /api/addport. Attackers can inject shell metacharacters into the username or password parameter, which start_service() concatenates into os.system() calls, executing commands as the brook-web process.

### 14. CVE-2026-160551｜shuyudao / sadfile
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-27T14:19:40.917)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-27T14:19:40.917 / 2026-12-27T14:19:40.917
- **官方描述（原文）**：SadFile through 2.0 contains an execution after redirect vulnerability in islogin() in function/function.php that allows unauthenticated attackers to bypass authentication because execution continues after redirecting. Attackers can send requests to function/api.php and function/postshare.php to read storage access and secret keys via getPolicyInfo, change the administrator password, rename files, delete storage policies, and create shares.

### 15. CVE-2026-160487｜TRENDnet / TEW-632BRP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T03:18:03.160)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T03:18:03.160 / 2026-12-28T03:18:03.417
- **官方描述（原文）**：A security vulnerability has been detected in TRENDnet TEW-632BRP 1.10B32. Impacted is the function httpd_main of the file /sbin/httpd of the component HNAP Handler. Such manipulation leads to missing authorization. It is possible to launch the attack remotely. The exploit has been disclosed publicly and may be used. TRENDnet confirmed that the TEW-632BRP has been EOL since 2012 and that there is no way for them to check whether the vulnerability exists or any method for them to patch it, confirming that no fix is planned for this product. This vulnerability only affects products that are no longer supported by the maintainer.

### 16. CVE-2026-160320｜QiYou / iYouInstaller
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-27T22:19:00.970)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-27T22:19:00.970 / 2026-12-27T22:19:01.180
- **官方描述（原文）**：A flaw has been found in QiYou iYouInstaller 7.2.0.187. Affected by this vulnerability is the function sub_140001754 in the library JYWinRing0.sys of the component Kernel-Mode Driver. Executing a manipulation of the argument PhysicalAddress/AlignNumer/AlignSize can lead to improper access controls. It is possible to launch the attack on the local host. The vendor announced early, that they "aim to complete remediation and publish the fixed version by November 18, 2026."

### 17. CVE-2026-160317｜Tektronix / Series DPO
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-27T22:19:00.697)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-27T22:19:00.697 / 2026-12-27T22:19:00.920
- **官方描述（原文）**：A vulnerability was detected in Tektronix Series DPO up to 2.24.4/2.26.13/2.28.19. Affected is an unknown function of the component SetSFPAdapterInfo daemon. Performing a manipulation results in os command injection. Remote exploitation of the attack is possible. Upgrading to version 2.30.14 is able to address this issue. It is advisable to upgrade the affected component.

### 18. CVE-2026-160180｜Linksys / E5600
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-27T14:19:39.937)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-27T14:19:39.937 / 2026-12-27T14:19:40.160
- **官方描述（原文）**：A security vulnerability has been detected in Linksys E5600 1.1.0.26. The impacted element is an unknown function of the component mod_session. Such manipulation leads to improper authentication. The attack may be launched remotely. The exploit has been disclosed publicly and may be used.

### 19. CVE-2026-160176｜D-Link / DCS-6501LH
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-27T13:18:01.753)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-27T13:18:01.753 / 2026-12-27T13:18:01.973
- **官方描述（原文）**：A vulnerability was found in D-Link DCS-6501LH 3.03.02. This affects the function mydlink_set_hostname of the component aoni_ipc. Performing a manipulation results in os command injection. It is possible to initiate the attack remotely. The exploit has been made public and could be used.

### 20. CVE-2026-157206｜thinkm / MiAPS Hybrid
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T05:19:38.513)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T05:19:38.513 / 2026-12-28T05:19:38.513
- **官方描述（原文）**：Path traversal: '/absolute/pathname/here' and Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in thinkm MiAPS Hybrid allows Path Traversal and SQL Injection. This issue affects MiAPS Hybrid: from MiAPS Enterprise Server 5.0.0 before MiAPS Enterprise Server 5.1.0.

### 21. CVE-2026-138599｜Pexip / Infinity
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T02:19:18.320)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T02:19:18.320 / 2026-12-28T02:19:18.320
- **官方描述（原文）**：Pexip Infinity before 41.2, plus 42.0, is affected by improper input validation that allows a remote attacker to execute code remotely as an unprivileged user on a Pexip Infinity Conferencing Node.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-97229｜GitLab / Community Edition and Enterprise Edition
- **Title**：GitLab Community Edition and Enterprise Edition Integer Overflow or Wraparound Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.76447 / percentile=0.99555
- **CISA KEV**：listed=true / date_added=2026-10-29 / due_date=2026-11-01
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：GitLab Community Edition and Enterprise Edition contain a integer overflow or wraparound vulnerability that could allow an unauthenticated user to execute arbitrary code on the GitLab server via a specially crafted regular expression in a CI/CD configuration, due to insufficient regular expression validation.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-9586｜Sangoma / Switchvox
- **Title**：Sangoma Switchvox SQL Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.43607 / percentile=0.98811
- **CISA KEV**：listed=true / date_added=2026-09-02 / due_date=2026-09-05
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Sangoma Switchvox contains a SQL injection vulnerability which allows an unauthenticated remote attacker to execute arbitrary SQL statements against the backend PostgreSQL database using a single crafted request, including database operations and remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-86934｜Claris / FileMaker Server
- **Title**：Claris FileMaker Server Authorization Bypass Through User-Controlled Key Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.10487 / percentile=0.96005
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Claris FileMaker Server contains an authorization bypass vulnerability that could allow a request containing an extended privilege header to bypass the disabled Custom Web Publishing with XML setting and access the XML Web Publishing interface.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-48356｜Adobe / Commerce and Magento
- **Title**：Adobe Commerce and Magento Unrestricted Upload of File with Dangerous Type Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.76999 / percentile=0.99567
- **CISA KEV**：listed=true / date_added=2026-10-27 / due_date=2026-11-10
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Adobe Commerce and Magento contain an unrestricted upload of file with dangerous type vulnerability that could result in arbitrary code execution in the context of the current user, potentially gaining elevated access or control over the victim's account or session.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-147577｜Fortinet / FortiAnalyzer and FortiManager
- **Title**：Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.12421 / percentile=0.96437
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Fortinet FortiAnalyzer and FortiManager contain an improper authentication vulnerability that allows an unauthenticated attacker to execute administrative commands on the affected device via crafted HTTP or HTTPS requests.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-142383｜Fortinet / FortiWeb
- **Title**：Fortinet FortiWeb Path Traversal Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.78185 / percentile=0.99592
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Fortinet FortiWeb contains a path traversal vulnerability in the GUI that may allow an unauthenticated remote attacker to bypass authentication and execute requests as an administrator.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 7. CVE-2026-139934｜Microsoft / Azure API Management (APIM)
- **Title**：Microsoft Azure API Management Incorrect Authorization Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.11676 / percentile=0.96286
- **CISA KEV**：listed=true / date_added=2026-12-04 / due_date=2026-12-07
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft Azure API Management contains an incorrect authorization vulnerability that allows an unauthenticated remote attacker to send specially crafted requests to affected APIM Classic instances and perform unauthorized administrative operations, including secrets-management operations.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 8. CVE-2026-125615｜Six Apart / Movable Type
- **Title**：Six Apart Movable Type OS Command Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.8246 / percentile=0.99675
- **CISA KEV**：listed=true / date_added=2026-12-23 / due_date=2026-12-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Six Apart Movable Type contains an OS command injection vulnerability in mt-wizard.cgi that allows an unauthenticated remote attacker to execute arbitrary operating system commands by sending a specially crafted request.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 9. CVE-2026-123903｜Broadcom / VMware vCenter Server
- **Title**：Broadcom VMware vCenter Server Improper Authentication Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.83139 / percentile=0.99685
- **CISA KEV**：listed=true / date_added=2026-12-15 / due_date=2026-12-18
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Broadcom VMware vCenter Server contains an improper authentication vulnerability in VMware Directory Service (vmdir). An unauthenticated remote attacker with network access to the affected service can bypass authentication and perform unauthorized privileged directory operations, potentially allowing administrator account creation and access to sensitive vCenter SSO information.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

目前沒有 P2 / P3 項目。

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-160697 | WATCH / 28 | LeedRSS / Leed | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160694 | WATCH / 28 | ITfoxtec / ITfoxtec.Identity.Saml2 | v3.1 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160692 | WATCH / 28 | geode-sdk / Geode Server | v4.0 9.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160691 | WATCH / 28 | geode-sdk / Geode Server | v4.0 9.5 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160690 | WATCH / 28 | geode-sdk / Geode Server | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160675 | WATCH / 28 | polterguy / magic | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160657 | WATCH / 28 | ChangemakerStudios / Papercut-SMTP | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160651 | WATCH / 28 | tg123 / sshpiper | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160639 | WATCH / 28 | skyhook-io / radar | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160603 | WATCH / 28 | Mercury / MAX1500G | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160579 | WATCH / 28 | NASA / CryptoLib | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160567 | WATCH / 28 | Pajand / opencoop | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160555 | WATCH / 28 | Ccapton / brook-web | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160551 | WATCH / 28 | shuyudao / sadfile | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160487 | WATCH / 28 | TRENDnet / TEW-632BRP | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160320 | WATCH / 28 | QiYou / iYouInstaller | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160317 | WATCH / 28 | Tektronix / Series DPO | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160180 | WATCH / 28 | Linksys / E5600 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-160176 | WATCH / 28 | D-Link / DCS-6501LH | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-157206 | WATCH / 28 | thinkm / MiAPS Hybrid | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-138599 | WATCH / 28 | Pexip / Infinity | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：21。
- EPSS 未確認：21；Exploitation status 未確認：21。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-28T07:36:14.652195+00:00`；Delta generated at：`2026-12-28T07:36:14.652195+00:00`。

---

## 可驗證資料來源

- **CVE-2026-97229** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97229) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-97229) · [Vendor / Advisory (ruby-lang.org)](https://www.ruby-lang.org/en/news/2026/10/23/regexp-fixes-for-gitlab-cves) · [Vendor / Advisory (docs.gitlab.com)](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-4-2-released/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9586** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9586) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9586) · [Vendor / Advisory (sangomakb.atlassian.net)](https://sangomakb.atlassian.net/wiki/spaces/Switchvox/pages/1802371073/Switchvox+-+Release+Notes+Version+8.4.0.2+July+14+2026) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-86934** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86934) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86934) · [Vendor / Advisory (support.claris.com)](https://support.claris.com/s/answerview?anum=000049217&language=en_US) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-48356** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-48356) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-48356) · [Vendor / Advisory (adobe.com)](https://www.adobe.com/trust/security/products/commerce/apsb26-73.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-147577** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147577) · [Vendor / Advisory (fortiguard.com)](https://www.fortiguard.com/psirt/FG-IR-26-290) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-160697** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160697)
- **CVE-2026-160694** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160694)
- **CVE-2026-160692** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160692)
- **CVE-2026-160691** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160691)
- **CVE-2026-160690** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160690)
- **CVE-2026-160675** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160675)
- **CVE-2026-160657** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160657)
- **CVE-2026-160651** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160651)
- **CVE-2026-160639** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160639)
- **CVE-2026-160603** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160603)
- **CVE-2026-160579** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160579)
- **CVE-2026-160567** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160567)
- **CVE-2026-160555** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160555)
- **CVE-2026-160551** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160551)
- **CVE-2026-160487** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160487)
- **CVE-2026-160320** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160320)
- **CVE-2026-160317** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160317)
- **CVE-2026-160180** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160180)
- **CVE-2026-160176** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160176)
- **CVE-2026-157206** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157206)
- **CVE-2026-138599** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138599)
- **CVE-2026-142383** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142383) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142383) · [Vendor / Advisory (fortiguard.com)](https://www.fortiguard.com/psirt/FG-IR-26-280) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-139934** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139934) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139934) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934) · [Vendor / Advisory (techcommunity.microsoft.com)](https://techcommunity.microsoft.com/blog/integrationsonazureblog/rotating-credentials-in-azure-api-management/4575478) · [Vendor / Advisory (learn.microsoft.com)](https://learn.microsoft.com/en-us/azure/service-health/impacted-resources-security#viewing-impacted-resources-for-security-advisories-on-the-service-health-portal) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-125615** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125615) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-125615) · [Vendor / Advisory (sixapart.jp)](https://www.sixapart.jp/movabletype/news/2026/12/01-1100.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-123903** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123903) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-123903) · [Vendor / Advisory (support.broadcom.com)](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
