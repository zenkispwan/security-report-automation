# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**21** 筆符合目前門檻的重要變化；事件統計：NEW_CVE=21。
- Intelligence 候選：**30** 筆；P1 **9**、P2 **0**、P3 **1**、WATCH **20**。
- Baseline：state / generated_at=2026-12-13T13:59:40.739195+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-97229、CVE-2026-9586、CVE-2026-48356、CVE-2026-142748、CVE-2026-136858。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **21** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-151073｜D-Link / DIR-820LW
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-13T16:17:49.277)
- **Risk**：P3 / score 41；reasons：CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.1015 / percentile=0.95905
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-13T16:17:49.277 / 2026-12-13T16:17:49.277
- **官方描述（原文）**：D-Link DIR-820LW rev A1 firmware through 1.01ALB12 contains an os command injection vulnerability in the ncc2 mydlink dispatcher via the api_page parameter. Unauthenticated attackers can send a crafted request with api_name=login and an api_page value containing shell metacharacters to execute arbitrary commands as root.

### 2. CVE-2026-151563｜xwiki / XWiki Pro Macros
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T14:17:16.920)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T14:17:16.920 / 2026-12-14T14:17:16.920
- **官方描述（原文）**：XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be installed manually; only instances where it is installed are affected. Any user, including guests, can execute arbitrary code on the server through the width parameter of the Confluence Float macro, which is not escaped. The vulnerability has been patched in XWiki Pro Macros 1.31.3.

### 3. CVE-2026-151184｜Yurunsoft / YurunHttp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T03:17:45.163)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.00307 / percentile=0.25051
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T03:17:45.163 / 2026-12-14T03:17:45.163
- **官方描述（原文）**：YurunHttp before 5.1.1 contains an improper certificate validation vulnerability in the Swoole handler that skips TLS verification for HTTP/2 requests even when isVerifyCA is enabled. SwooleHttp2ConnectionPool::createConnection() performs the TLS handshake before ssl_verify_peer and ssl_cafile settings are applied, letting network-positioned attackers present any certificate to intercept and modify HTTP/2 traffic.

### 4. CVE-2026-151181｜Yurunsoft / YurunHttp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T03:17:44.623)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.0029 / percentile=0.22951
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T03:17:44.623 / 2026-12-14T03:17:44.623
- **官方描述（原文）**：YurunHttp before 5.2.0 contains an improper certificate validation vulnerability because HttpRequest::$isVerifyCA defaults to false, disabling TLS verification. Attackers in a man-in-the-middle position can present any certificate to intercept and modify HTTPS traffic, including credentials and API responses.

### 5. CVE-2026-151156｜Ruijie / ReyeeOS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T14:17:15.863)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T14:17:15.863 / 2026-12-14T14:17:16.080
- **官方描述（原文）**：A security vulnerability has been detected in Ruijie ReyeeOS 2.248. Impacted is an unknown function of the component Easydisc SON EasyDiscovery Discovery Daemon. Such manipulation of the argument networkId leads to os command injection. The attack can be executed remotely. The exploit has been disclosed publicly and may be used.

### 6. CVE-2026-151155｜NASA / SBN-Client
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T02:17:46.680)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00761 / percentile=0.57042
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T02:17:46.680 / 2026-12-14T02:17:46.680
- **官方描述（原文）**：NASA SBN-Client through v1.0_cfe_6.7 contains a stack-based buffer overflow vulnerability in recv_msg() and ingest_app_message() caused by an unchecked MsgSz header field. Attackers controlling or injecting into the SBN connection can send a header with MsgSz up to 65535 to overflow the stack buffer, crashing the client or executing code.

### 7. CVE-2026-151154｜fusionpbx / fusionpbx
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T02:17:46.480)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.03061 / percentile=0.88288
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T02:17:46.480 / 2026-12-14T02:17:46.647
- **官方描述（原文）**：FusionPBX through 5.6.5 contains an OS command injection vulnerability in the inbound fax hangup hook hangup_rx.lua that allows unauthenticated remote attackers to execute commands via a crafted caller ID name. Attackers can call an inbound fax destination with a whitespace-free shell payload that bypasses quote() and shell_esc() escaping, so os.execute() runs it as the FreeSWITCH service account.

### 8. CVE-2026-151118｜TRENDnet / TEW-635BRM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T14:17:15.597)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T14:17:15.597 / 2026-12-14T14:17:15.830
- **官方描述（原文）**：A vulnerability was found in TRENDnet TEW-635BRM up to 20261115. This affects the function addPortForward/delPortForward of the file /usr/sbin/upnpd. The manipulation of the argument NewInternalClient/NewProtocol/NewRemoteHost results in os command injection. The attack can be launched remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 9. CVE-2026-151116｜TRENDnet / TEW-635BRM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T13:17:54.030)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T13:17:54.030 / 2026-12-14T13:17:54.250
- **官方描述（原文）**：A flaw has been found in TRENDnet TEW-635BRM up to 20261115. Affected by this vulnerability is an unknown functionality of the component mini_httpd. Executing a manipulation can lead to out-of-bounds write. It is possible to launch the attack remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 10. CVE-2026-151108｜MSI / Gaming App
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T12:17:46.383)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T12:17:46.383 / 2026-12-14T12:17:46.613
- **官方描述（原文）**：A vulnerability was found in MSI Gaming App 6.2.0.98. The affected element is an unknown function in the library WinRing0x64.sys of the component WinRing0 Kernel Driver. The manipulation results in incorrect privilege assignment. The attack must be initiated from a local position. The vendor was contacted early about this disclosure but did not respond in any way.

### 11. CVE-2026-151106｜BlackVue / K970X Plus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T12:17:45.853)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T12:17:45.853 / 2026-12-14T12:17:46.083
- **官方描述（原文）**：A flaw has been found in BlackVue K970X Plus 1.003. This issue affects the function main of the file /res/System/www/blackvue_log.cgi of the component Boa CGI. Executing a manipulation of the argument path can lead to stack-based buffer overflow. The attack can be launched remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 12. CVE-2026-151105｜Fanvil / V64
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T11:19:38.390)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T11:19:38.390 / 2026-12-14T11:19:38.870
- **官方描述（原文）**：A vulnerability was detected in Fanvil V64 up to 2.12.17.7/2.12.26.1. This vulnerability affects unknown code of the component XGUI Embedded Web Server. Performing a manipulation results in os command injection. The attack can be initiated remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 13. CVE-2026-151104｜Fanvil / i16S
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T11:19:37.933)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T11:19:37.933 / 2026-12-14T11:19:38.303
- **官方描述（原文）**：A security vulnerability has been detected in Fanvil i16S up to 2.12.19. This affects an unknown part of the file /customer/bin/I10V of the component Diagnostic Endpoint. Such manipulation leads to os command injection. It is possible to launch the attack remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 14. CVE-2026-151064｜q2a / question2answer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-13T16:17:48.297)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.00477 / percentile=0.42873
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-13T16:17:48.297 / 2026-12-13T16:17:48.297
- **官方描述（原文）**：Question2Answer through 1.8.8 contains a weak password recovery vulnerability that allows unauthenticated attackers to take over accounts by reusing the emailcode embedded in mailing unsubscribe links. Attackers holding a forwarded or intercepted unsubscribe link can submit the uncleared emailcode with the victim's handle to reset.php, setting a new password and logging in as the victim.

### 15. CVE-2026-150795｜TOTOLINK / A950RG
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T05:19:35.413)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01021 / percentile=0.65042
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T05:19:35.413 / 2026-12-14T05:19:36.203
- **官方描述（原文）**：A vulnerability was found in TOTOLINK A950RG 4.1.2cu.5204_B20210112/4.1.2cu.5268_B20221104. This affects an unknown function of the file /bin/cste_sub. The manipulation results in stack-based buffer overflow. The attack can be executed remotely. The exploit has been made public and could be used.

### 16. CVE-2026-145515｜fabrikar.com / Fabrik extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T13:17:50.913)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T13:17:50.913 / 2026-12-14T13:17:50.913
- **官方描述（原文）**：Joomla Extension - fabrikar.com - Privilege escalation via Juser plugin in Fabrik 1.0.0-4.7.9 - The Juser form plugin did not properly validate submitted input, allowing a newly registered user to obtain administrator privileges.

### 17. CVE-2026-145514｜fabrikar.com / Fabrik extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T13:17:50.800)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T13:17:50.800 / 2026-12-14T13:17:50.800
- **官方描述（原文）**：Joomla Extension - fabrikar.com - Unauthenticated SQL injection in form and list processing in Fabrik 1.0.0-4.7.9, 5.0.0-5.5.0 - User-controlled values were inserted into SQL statements during form and list processing without proper escaping, allowing unauthenticated users to read or modify database content.

### 18. CVE-2026-144899｜NACEX / NACEX module for PrestaShop
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T13:17:49.513)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T13:17:49.513 / 2026-12-14T13:17:49.513
- **官方描述（原文）**：Exposure of sensitive information in the log files of the NACEX module for PrestaShop. The module stores NACEX service login credentials in plain text in these files, together with customers' contact and delivery details, order references and error messages. An unauthenticated remote attacker could access these files and obtain their contents.

### 19. CVE-2026-142142｜fabrikar.com / Fabrik extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T13:17:48.880)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T13:17:48.880 / 2026-12-14T13:17:48.880
- **官方描述（原文）**：Joomla Extension - fabrikar.com - Remote code execution via user placeholders in evaluated templates in Fabrik 1.0.0-4.7.9, 5.0.0-5.5.0 - User placeholders such as {$my->name} were inserted into evaluated PHP and SQL templates without escaping, allowing a registered user to execute arbitrary PHP code by setting a crafted display name if an administrator uses such a placeholder in an evaluated template.

### 20. CVE-2026-121015｜Shiptimize / Shiptimize for WooCommerce
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-14T11:19:04.173)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-14T11:19:04.173 / 2026-12-14T11:19:04.443
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Shiptimize Shiptimize for WooCommerce shiptimize-for-woocommerce allows Blind SQL Injection.This issue affects Shiptimize for WooCommerce: from n/a through 3.1.86.

### 21. CVE-2026-150724｜D-Link / E15
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-13T16:17:47.020)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.03605 / percentile=0.90065
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-13T16:17:47.020 / 2026-12-13T16:17:47.250
- **官方描述（原文）**：A vulnerability was determined in D-Link E15 1.20. This vulnerability affects the function nf_handle_time of the file /bin/httpd of the component DHMAPI. This manipulation of the argument NTPServer causes os command injection. Remote exploitation of the attack is possible. The exploit has been publicly disclosed and may be utilized.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-97229｜GitLab / Community Edition and Enterprise Edition
- **Title**：GitLab Community Edition and Enterprise Edition Integer Overflow or Wraparound Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.73405 / percentile=0.99503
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
- **EPSS**：0.43607 / percentile=0.98828
- **CISA KEV**：listed=true / date_added=2026-09-02 / due_date=2026-09-05
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Sangoma Switchvox contains a SQL injection vulnerability which allows an unauthenticated remote attacker to execute arbitrary SQL statements against the backend PostgreSQL database using a single crafted request, including database operations and remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-48356｜Adobe / Commerce and Magento
- **Title**：Adobe Commerce and Magento Unrestricted Upload of File with Dangerous Type Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.759 / percentile=0.99557
- **CISA KEV**：listed=true / date_added=2026-10-27 / due_date=2026-11-10
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Adobe Commerce and Magento contain an unrestricted upload of file with dangerous type vulnerability that could result in arbitrary code execution in the context of the current user, potentially gaining elevated access or control over the victim's account or session.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-142748｜Microsoft / .NET Framework
- **Title**：Microsoft .NET Framework Code Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、KNOWN_RANSOMWARE_USE(+20)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.9999 / percentile=0.99987
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Known
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft .NET Framework contains a code injection vulnerability in the ASP.NET dynamic compilation pipeline that allows an unauthenticated attacker to execute arbitrary code via a specially crafted HTTP request path processed by an affected application.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-136858｜JetBrains / TeamCity
- **Title**：JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.10789 / percentile=0.96086
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：JetBrains TeamCity On-Premises contains an authorization bypass through user-controlled key vulnerability in build-agent registration that allows an unauthenticated remote attacker to impersonate and take over an authorized build agent. Successful exploitation may allow an attacker to intercept builds, access build secrets, and tamper with build results and artifacts.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-132165｜Drupal / Core
- **Title**：Drupal Core Remote Code Execution Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.16849 / percentile=0.97235
- **CISA KEV**：listed=true / date_added=2026-11-24 / due_date=2026-11-27
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Drupal Core contains a not failing securely vulnerability that could allow an unauthenticated attacker to take over an existing site or execute arbitrary code via the Drupal installer. Under specific conditions, the attacker can use install.php to attempt to reinstall Drupal on the site.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 7. CVE-2026-129448｜Apache / Roller
- **Title**：Apache Roller Deserialization of Untrusted Data Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.51769 / percentile=0.99023
- **CISA KEV**：listed=true / date_added=2026-11-20 / due_date=2026-11-23
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Apache Roller contains a deserialization of untrusted data vulnerability that allows an unauthenticated remote attacker to execute arbitrary code via the XML-RPC endpoint, which accepts and deserializes vendor extension types before authentication. This CVE covers the same underlying vulnerability as CVE-2026-82384 but applies to a broader range of affected versions.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 8. CVE-2026-129243｜OSGeo / GeoServer
- **Title**：OSGeo GeoServer Incorrect Authorization Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 8.8 (HIGH)
- **EPSS**：0.3674 / percentile=0.98601
- **CISA KEV**：listed=true / date_added=2026-11-27 / due_date=2026-11-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：GeoServer contains an incorrect authorization vulnerability that allows an unauthenticated remote attacker to bypass service-level role checks and invoke operations protected solely by those checks via a request with a prefixed service parameter. This vulnerability can be chained with CVE-2026-129244, CVE-2026-120705, CVE-2026-129245, and CVE-2026-129242 to achieve unauthenticated remote code execution on an affected GeoServer instance.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 9. CVE-2026-120705｜OSGeo / GeoServer
- **Title**：OSGeo GeoServer XML Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 8.6 (HIGH)
- **EPSS**：0.40193 / percentile=0.98731
- **CISA KEV**：listed=true / date_added=2026-11-27 / due_date=2026-11-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：OsGeo GeoServer contains an XML injection vulnerability that allows an unauthenticated remote attacker to cause the server to read local text files accessible to the GeoServer process or fetch attacker-specified HTTP or HTTPS URLs via a crafted ID parameter in the WFS 2.0 GetFeatureById stored query. This vulnerability can be chained with CVE-2026-129244, CVE-2026-129243, CVE-2026-129245, and CVE-2026-129242 to achieve unauthenticated remote code execution on an affected GeoServer instance.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-151073 | P3 / 41 | D-Link / DIR-820LW | v4.0 9.3 (CRITICAL) | 0.1015 / percentile=0.95905 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-151563 | WATCH / 28 | xwiki / XWiki Pro Macros | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-151184 | WATCH / 28 | Yurunsoft / YurunHttp | v4.0 9.1 (CRITICAL) | 0.00307 / percentile=0.25051 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-151181 | WATCH / 28 | Yurunsoft / YurunHttp | v4.0 9.1 (CRITICAL) | 0.0029 / percentile=0.22951 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-151156 | WATCH / 28 | Ruijie / ReyeeOS | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-151155 | WATCH / 28 | NASA / SBN-Client | v4.0 9.2 (CRITICAL) | 0.00761 / percentile=0.57042 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-151154 | WATCH / 28 | fusionpbx / fusionpbx | v4.0 9.3 (CRITICAL) | 0.03061 / percentile=0.88288 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-151118 | WATCH / 28 | TRENDnet / TEW-635BRM | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-151116 | WATCH / 28 | TRENDnet / TEW-635BRM | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-151108 | WATCH / 28 | MSI / Gaming App | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-151106 | WATCH / 28 | BlackVue / K970X Plus | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-151105 | WATCH / 28 | Fanvil / V64 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-151104 | WATCH / 28 | Fanvil / i16S | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-151064 | WATCH / 28 | q2a / question2answer | v4.0 9.1 (CRITICAL) | 0.00477 / percentile=0.42873 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150795 | WATCH / 28 | TOTOLINK / A950RG | v4.0 9.3 (CRITICAL) | 0.01021 / percentile=0.65042 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145515 | WATCH / 28 | fabrikar.com / Fabrik extension for Joomla | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145514 | WATCH / 28 | fabrikar.com / Fabrik extension for Joomla | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-144899 | WATCH / 28 | NACEX / NACEX module for PrestaShop | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-142142 | WATCH / 28 | fabrikar.com / Fabrik extension for Joomla | v4.0 9.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-121015 | WATCH / 28 | Shiptimize / Shiptimize for WooCommerce | v3.1 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150724 | WATCH / 20 | D-Link / E15 | v4.0 8.5 (HIGH) | 0.03605 / percentile=0.90065 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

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
- EPSS 未確認：13；Exploitation status 未確認：21。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-14T15:02:51.334586+00:00`；Delta generated at：`2026-12-14T15:02:51.334586+00:00`。

---

## 可驗證資料來源

- **CVE-2026-97229** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97229) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-97229) · [Vendor / Advisory (ruby-lang.org)](https://www.ruby-lang.org/en/news/2026/10/23/regexp-fixes-for-gitlab-cves) · [Vendor / Advisory (docs.gitlab.com)](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-4-2-released/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9586** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9586) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9586) · [Vendor / Advisory (sangomakb.atlassian.net)](https://sangomakb.atlassian.net/wiki/spaces/Switchvox/pages/1802371073/Switchvox+-+Release+Notes+Version+8.4.0.2+July+14+2026) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-48356** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-48356) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-48356) · [Vendor / Advisory (adobe.com)](https://www.adobe.com/trust/security/products/commerce/apsb26-73.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-142748** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142748) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142748) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-136858** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136858) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-136858) · [Vendor / Advisory (blog.jetbrains.com)](https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-151073** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151073) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151073)
- **CVE-2026-151563** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151563)
- **CVE-2026-151184** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151184) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151184)
- **CVE-2026-151181** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151181) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151181)
- **CVE-2026-151156** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151156)
- **CVE-2026-151155** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151155) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151155)
- **CVE-2026-151154** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151154) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151154)
- **CVE-2026-151118** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151118)
- **CVE-2026-151116** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151116)
- **CVE-2026-151108** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151108)
- **CVE-2026-151106** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151106)
- **CVE-2026-151105** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151105)
- **CVE-2026-151104** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151104)
- **CVE-2026-151064** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151064) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-151064)
- **CVE-2026-150795** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150795) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150795)
- **CVE-2026-145515** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145515)
- **CVE-2026-145514** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145514)
- **CVE-2026-144899** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144899)
- **CVE-2026-142142** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142142)
- **CVE-2026-121015** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-121015)
- **CVE-2026-150724** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150724) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150724)
- **CVE-2026-132165** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132165) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-132165) · [Vendor / Advisory (drupal.org)](https://www.drupal.org/sa-core-2026-017) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-129448** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129448) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129448) · [Vendor / Advisory (lists.apache.org)](https://lists.apache.org/thread/cc0jck13nb9vvcmzxzwotr6n16mx28z9) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-129243** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129243) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129243) · [Vendor / Advisory (geoserver.org)](https://geoserver.org/vulnerability/2026/11/23/cve-update.html) · [Vendor / Advisory (github.com)](https://github.com/geoserver/geoserver/security/advisories/GHSA-rv5g-g2r9-58rj) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-120705** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120705) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-120705) · [Vendor / Advisory (geoserver.org)](https://geoserver.org/vulnerability/2026/11/23/cve-update.html) · [Vendor / Advisory (github.com)](https://github.com/geoserver/geoserver/security/advisories/GHSA-39mw-5chv-jh47) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
