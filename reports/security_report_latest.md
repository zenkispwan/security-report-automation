# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**140** 筆符合目前門檻的重要變化；事件統計：EPSS_INCREASED=8、NEW_CVE=130、NEW_KEV=2。
- Intelligence 候選：**30** 筆；P1 **12**、P2 **0**、P3 **7**、WATCH **11**。
- Baseline：state / generated_at=2026-11-30T09:16:17.978911+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-61500、CVE-2026-125160、CVE-2026-96951、CVE-2026-9586、CVE-2026-9198。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **140** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-61500｜Rejetto / HTTP File Server (HFS)
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.05981 / percentile=0.9346
- **CISA KEV**：listed=true / date_added=2026-11-30 / due_date=2026-12-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-07-13T18:16:29.903 / 2026-12-01T11:32:37.183
- **官方描述（原文）**：Rejetto HTTP File Server (HFS) contains a use of cryptographically weak pseudo-random number generator vulnerability that allows an unauthenticated remote attacker to recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and execute arbitrary code via the server_code configuration feature.

### 2. CVE-2026-125160｜TYPO3 / TYPO3 CMS
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：0.01119 / percentile=0.67056
- **CISA KEV**：listed=true / date_added=2026-11-30 / due_date=2026-12-14
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-17T11:17:25.030 / 2026-12-01T11:39:03.143
- **官方描述（原文）**：TYPO3 CMS contains a generation of error message containing sensitive information vulnerability that could allow an unauthenticated remote attacker to disclose upload storage paths and determine the public URL of attacker-uploaded files, potentially enabling cross-site scripting under affected configurations.

### 3. CVE-2026-96951｜Microsoft / Windows
- **Delta event**：EPSS_INCREASED (from=0.00976; to=0.13093)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：0.13093 / percentile=0.96445
- **CISA KEV**：listed=true / date_added=2026-10-13 / due_date=2026-10-16
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-10-13T19:22:07.760 / 2026-10-29T16:20:22.137
- **官方描述（原文）**：Microsoft Windows Shell contains a command injection vulnerability that allows an unauthorized attacker to bypass a security feature over a network.

### 4. CVE-2026-9586｜Sangoma / Switchvox
- **Delta event**：EPSS_INCREASED (from=0.18979; to=0.43607)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.43607 / percentile=0.98765
- **CISA KEV**：listed=true / date_added=2026-09-02 / due_date=2026-09-05
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-07-17T17:17:18.150 / 2026-10-24T20:10:00.137
- **官方描述（原文）**：Sangoma Switchvox contains a SQL injection vulnerability which allows an unauthenticated remote attacker to execute arbitrary SQL statements against the backend PostgreSQL database using a single crafted request, including database operations and remote code execution.

### 5. CVE-2026-9198｜IBM / Langflow
- **Delta event**：EPSS_INCREASED (from=0.28658; to=0.70879)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.70879 / percentile=0.99408
- **CISA KEV**：listed=true / date_added=2026-08-04 / due_date=2026-08-07
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-07-17T18:17:17.340 / 2026-10-24T20:10:00.137
- **官方描述（原文）**：Langflow contains a code injection vulnerability that allows unauthenticated attackers to achieve full remote code execution on default Langflow deployments.

### 6. CVE-2026-9082｜Drupal / Core
- **Delta event**：EPSS_INCREASED (from=0.15701; to=0.90766)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.90766 / percentile=0.99803
- **CISA KEV**：listed=true / date_added=2026-05-22 / due_date=2026-05-27
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-05-20T20:16:41.230 / 2026-10-07T19:17:45.637
- **官方描述（原文）**：Drupal Core contains a SQL injection vulnerability that could allow for privilege escalation and remote code execution via specially crafted requests sent with the database abstraction API.

### 7. CVE-2026-86950｜Apple / Multiple Products
- **Delta event**：EPSS_INCREASED (from=0.00953; to=0.27372)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：0.27372 / percentile=0.98098
- **CISA KEV**：listed=true / date_added=2026-09-29 / due_date=2026-10-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-09-28T20:17:11.193 / 2026-10-27T12:29:30.297
- **官方描述（原文）**：Apple iOS, macOS, and iPadOS contain an out-of-bounds write vulnerability in CoreGraphics that may lead to arbitrary code execution.

### 8. CVE-2026-129448｜Apache / Roller
- **Delta event**：EPSS_INCREASED (from=0.24159; to=0.51769)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.51769 / percentile=0.98969
- **CISA KEV**：listed=true / date_added=2026-11-20 / due_date=2026-11-23
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-17T11:17:28.190 / 2026-11-21T05:18:11.013
- **官方描述（原文）**：Apache Roller contains a deserialization of untrusted data vulnerability that allows an unauthenticated remote attacker to execute arbitrary code via the XML-RPC endpoint, which accepts and deserializes vendor extension types before authentication. This CVE covers the same underlying vulnerability as CVE-2026-82384 but applies to a broader range of affected versions.

### 9. CVE-2026-109619｜PHP Group / PHP
- **Delta event**：EPSS_INCREASED (from=0.20754; to=0.99999)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.99999 / percentile=1.0
- **CISA KEV**：listed=true / date_added=2026-10-26 / due_date=2026-10-29
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-10-21T14:17:09.823 / 2026-11-24T14:27:34.097
- **官方描述（原文）**：PHP contains a stale internal request-state vulnerability that allows for unauthenticated remote code execution.

### 10. CVE-2026-109618｜PHP Group / PHP
- **Delta event**：EPSS_INCREASED (from=0.45083; to=0.99999)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.99999 / percentile=0.99999
- **CISA KEV**：listed=true / date_added=2026-10-26 / due_date=2026-10-29
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-10-21T14:17:09.357 / 2026-11-24T14:27:42.290
- **官方描述（原文）**：PHP contains an out-of-memory corruption vulnerability that allows for unauthenticated remote code execution.

### 11. CVE-2026-129243｜OSGeo / GeoServer
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T18:18:30.483)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.8 (HIGH)
- **EPSS**：0.71195 / percentile=0.99417
- **CISA KEV**：listed=true / date_added=2026-11-27 / due_date=2026-11-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-30T18:18:30.483 / 2026-11-30T20:54:53.117
- **官方描述（原文）**：GeoServer contains an incorrect authorization vulnerability that allows an unauthenticated remote attacker to bypass service-level role checks and invoke operations protected solely by those checks via a request with a prefixed service parameter. This vulnerability can be chained with CVE-2026-129244, CVE-2026-120705, CVE-2026-129245, and CVE-2026-129242 to achieve unauthenticated remote code execution on an affected GeoServer instance.

### 12. CVE-2026-120705｜OSGeo / GeoServer
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T18:18:29.670)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.6 (HIGH)
- **EPSS**：0.2124 / percentile=0.97648
- **CISA KEV**：listed=true / date_added=2026-11-27 / due_date=2026-11-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-30T18:18:29.670 / 2026-11-30T20:55:31.557
- **官方描述（原文）**：OsGeo GeoServer contains an XML injection vulnerability that allows an unauthenticated remote attacker to cause the server to read local text files accessible to the GeoServer process or fetch attacker-specified HTTP or HTTPS URLs via a crafted ID parameter in the WFS 2.0 GetFeatureById stored query. This vulnerability can be chained with CVE-2026-129244, CVE-2026-129243, CVE-2026-129245, and CVE-2026-129242 to achieve unauthenticated remote code execution on an affected GeoServer instance.

### 13. CVE-2026-140385｜thorsten / phpMyFAQ
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T15:18:03.123)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T15:18:03.123 / 2026-12-01T16:18:19.300
- **官方描述（原文）**：phpMyFAQ from 4.1.7 before 4.1.12 contains an authentication bypass vulnerability that allows attackers holding a prior valid WebAuthn assertion to replay it by matching only an unsigned challenge field. Attackers can request a fresh challenge via /api/webauthn/prepare-login and set the unsigned clientData.challenge to it while reusing the signed clientDataJSON, obtaining a new login session.

### 14. CVE-2026-140348｜MervinPraison / PraisonAI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T15:17:56.163)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T15:17:56.163 / 2026-12-01T16:18:17.603
- **官方描述（原文）**：PraisonAI before 0.3.155 contains an authentication bypass vulnerability that allows unauthenticated attackers to access protected handlers by requesting unprefixed routes. AuthEnforcementMiddleware only checks paths under /api/, so attackers can call /agents, /teams, /sessions and /run to read configuration, create sessions and execute agents.

### 15. CVE-2026-140263｜TOTOLINK / X6000R
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T11:18:56.213)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01965 / percentile=0.80965
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T11:18:56.213 / 2026-12-01T14:18:21.313
- **官方描述（原文）**：A security vulnerability has been detected in TOTOLINK X6000R 9.4.0cu.1640_B20260528. This affects the function sub_4151C0 of the file cstecgi.cgi of the component shttpd. The manipulation of the argument action leads to missing authentication. Remote exploitation of the attack is possible. The exploit has been disclosed publicly and may be used.

### 16. CVE-2026-140097｜vitejs / vite
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T23:17:24.230)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.01834 / percentile=0.79537
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T23:17:24.230 / 2026-12-01T15:17:54.737
- **官方描述（原文）**：Vite is a frontend tooling framework for JavaScript. From 4.0.0 until 6.4.6, 7.3.8, 8.1.7, 8.2.5, and 8.3.7 in Vite, and prior to 1.5.1 in vite-plus, a network-exposed development server embeds request-derived module identifiers from the __vite-browser-external:<suffix> and __vite-optional-peer-dep:<suffix> virtual modules into trusted generated JavaScript without escaping. A remote unauthenticated attacker can inject an import that adds an outside file to the server.fs module allow list and can reach server-side evaluation through new Worker or import.meta.glob processing, allowing disclosure of local files and arbitrary code execution in the development-server process. This issue is fixed in Vite 6.4.6, 7.3.8, 8.1.7, 8.2.5, and 8.3.7, and in vite-plus 1.5.1.

### 17. CVE-2026-138424｜TOTOLINK / N350RT
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T13:17:48.490)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01351 / percentile=0.72314
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T13:17:48.490 / 2026-11-30T18:18:55.250
- **官方描述（原文）**：A vulnerability has been found in TOTOLINK N350RT 9.3.5u.6466/9.3.5u.6468. Affected by this vulnerability is an unknown functionality of the file cstecgi.cgi of the component Web Management Interface. The manipulation of the argument action leads to missing authentication. The attack is possible to be carried out remotely. The exploit has been disclosed to the public and may be used.

### 18. CVE-2026-138417｜Tenda / AX9
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T11:17:44.947)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.0277 / percentile=0.86708
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T11:17:44.947 / 2026-11-30T13:17:47.797
- **官方描述（原文）**：A vulnerability was determined in Tenda AX9 22.03.01.46. This issue affects the function system of the file /goform/setMacFilterCfg of the component Web Management Backend. Executing a manipulation of the argument macFilterType can lead to os command injection. It is possible to launch the attack remotely. The exploit has been publicly disclosed and may be utilized.

### 19. CVE-2026-137189｜datalayer / jupyter-mcp-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T19:17:56.423)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00442 / percentile=0.40142
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T19:17:56.423 / 2026-12-01T14:18:12.997
- **官方描述（原文）**：Jupyter MCP Server is a Model Context Protocol server for Jupyter. Prior to 2.1.3, ManagementRouteSecurityMiddleware in jupyter_mcp_server/server.py checks request.url.hostname rather than the actual TCP peer before permitting access to /api/connect, /api/stop, and /api/healthz. Starlette derives that hostname from the client-supplied Host header, so a remote caller can supply a localhost Host value to pass the check. The server binds to all network interfaces by default. In --insecure-mcp-noauth mode, the caller can replace the active Jupyter backend configuration; in --mcp-token mode the state-changing routes still require a valid bearer token, while the health route remains reachable. This issue is fixed in 2.1.3.

### 20. CVE-2026-66024｜chatwoot / chatwoot
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T19:17:59.317)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.3 (HIGH)
- **EPSS**：0.00585 / percentile=0.49301
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T19:17:59.317 / 2026-12-01T14:18:22.540
- **官方描述（原文）**：Chatwoot before 4.17.0 contains a server-side request forgery vulnerability that allows unauthenticated attackers to make the server issue HTTP requests to arbitrary hosts by exploiting missing Twilio request signature validation on the /twilio/callback endpoint. Attackers who know a channel's AccountSid and phone number can post a forged inbound message with an attacker-controlled MediaUrl0 value, causing the server to download the resource with the channel's Twilio credentials attached as HTTP Basic auth, enabling access to internal services, cloud metadata endpoints, and theft of Twilio credentials.

### 21. CVE-2026-140389｜thorsten / phpMyFAQ
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T15:18:03.780)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T15:18:03.780 / 2026-12-01T16:18:19.427
- **官方描述（原文）**：phpMyFAQ 4.1.11 does not invalidate a user's previously issued pmf-remember-me cookie when the password is changed via self-service change, administrator change, or forgot-password reset. Attackers holding a stolen pre-change remember-me cookie can continue to log in as the victim for up to the cookie's two-week lifetime.

### 22. CVE-2026-140129｜Tenda / CP3
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T07:17:17.587)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：0.00697 / percentile=0.54299
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T07:17:17.587 / 2026-12-01T14:18:20.593
- **官方描述（原文）**：A vulnerability was detected in Tenda CP3 31.1.9.91. The impacted element is an unknown function of the component RTSP Service. The manipulation results in resource consumption. The attack may be performed from remote. The exploit is now public and may be used.

### 23. CVE-2026-140040｜WAVLINK / WL-WN530BE1-A
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T04:17:20.420)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.01905 / percentile=0.80323
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T04:17:20.420 / 2026-12-01T14:18:19.910
- **官方描述（原文）**：A vulnerability was detected in WAVLINK WL-WN530BE1-A M30BE1_V251117. The affected element is the function port_forward of the file /protocol.csp of the component ioos. Performing a manipulation of the argument Name results in os command injection. Remote exploitation of the attack is possible. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 24. CVE-2026-140037｜gpac / gpac
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T20:17:57.573)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00566 / percentile=0.48349
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T20:17:57.573 / 2026-12-01T15:17:53.097
- **官方描述（原文）**：GPAC through 26.07.0 contains a stack-based buffer overflow in SDP_IsDynamicPayload() in src/ietf/sdp.c that allows attackers to overflow a 10-byte stack buffer via out-of-range rtpmap payload types. Attackers can supply a crafted SDP file or malicious RTSP DESCRIBE response with an oversized a=rtpmap payload type to crash GPAC, causing denial of service.

### 25. CVE-2026-140010｜j9t / html-minifier-next
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T22:17:30.870)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00483 / percentile=0.43235
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T22:17:30.870 / 2026-12-01T14:18:19.333
- **官方描述（原文）**：HTML Minifier Next is a configurable HTML minifier and the enhanced successor to HTML Minifier. Prior to html-minifier-next 9.1.2, and from html-minifier 3.1.1 until 5.0.1, minify() in src/htmlminifier.js uses ambiguous regular expressions that can repeatedly rescan ignored or custom-fragment content. The ignoreCustomFragments whitespace-splitting variant dates to html-minifier 3.1.1, while html-minifier 5.0.0 carries both that variant and the RE_LAST_HTML_TAG variant used for htmlmin:ignore content. With collapseWhitespace enabled, a long htmlmin:ignore block without a matching tag reaches RE_LAST_HTML_TAG when the ignore-block placeholder and intervening text are followed by a real element; independently, a long whitespace run in a default custom fragment reaches the whitespace-splitting expression. Either form can cause quadratic regular-expression backtracking and occupy a CPU core for seconds or minutes. This issue is fixed in html-minifier-next 9.1.2 and html-minifier 5.0.1.

### 26. CVE-2026-140005｜faye / websocket-driver-node
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T22:17:30.120)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.00608 / percentile=0.50506
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T22:17:30.120 / 2026-12-01T14:18:19.040
- **官方描述（原文）**：websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.0, pong payloads are used directly as property names in an ordinary JavaScript callback object, allowing inherited Object properties to be selected even when no matching ping callback was registered. An unauthenticated remote peer can send a pong whose payload names a property such as __proto__ or hasOwnProperty, causing the driver to call a non-callback value or an unbound built-in method and crash the process on Node.js v22 and below. This issue is fixed in version 0.8.0.

### 27. CVE-2026-139990｜glpi-project / GLPI
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T19:17:59.113)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00691 / percentile=0.54086
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T19:17:59.113 / 2026-12-01T14:18:18.183
- **官方描述（原文）**：GLPI 11.0.0 before 11.0.9 contains an unauthenticated sql injection vulnerability in the planning availability check via the begin and end parameters. Attackers can send genical and checkavailability parameters to front/planning.php, bypassing authentication, and inject time-based blind SQL to extract database contents.

### 28. CVE-2026-139989｜jncraton / languagemodels
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T19:17:58.953)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00481 / percentile=0.43105
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T19:17:58.953 / 2026-12-01T14:18:18.023
- **官方描述（原文）**：Languagemodels 1.0.0 contains a template injection vulnerability in Config.use_hf_model that allows remote attackers to execute code by supplying a malicious Hugging Face model chat_template. Attackers who control a model repository can craft a chat_template in tokenizer_config.json that reaches the os module through the unsandboxed jinja2 environment, running commands with the victim process privileges.

### 29. CVE-2026-139905｜Intego / NetUpdate
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T17:18:54.050)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.3 (HIGH)
- **EPSS**：0.00116 / percentile=0.0177
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T17:18:54.050 / 2026-11-30T18:18:57.067
- **官方描述（原文）**：Intego NetUpdate through X9 contains a time-of-check time-of-use race condition that allows local unprivileged users to escalate privileges by replacing a verified update package before root installation. Attackers can swap the user-writable .pkg in /private/tmp after validateBase64Signature:key: succeeds with an unsigned package whose preinstall script runs as root.

### 30. CVE-2026-138436｜TRENDnet / TEW-824DRU
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T16:17:22.017)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.03949 / percentile=0.90673
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T16:17:22.017 / 2026-11-30T18:18:55.790
- **官方描述（原文）**：A vulnerability was identified in TRENDnet TEW-824DRU 1.00b18. Affected by this issue is some unknown functionality of the file /cgi/ssi. The manipulation of the argument syslog_server leads to os command injection. It is possible to initiate the attack remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 31. CVE-2026-138416｜D-Link / R15
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T11:17:44.730)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.02259 / percentile=0.83472
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T11:17:44.730 / 2026-11-30T18:18:54.967
- **官方描述（原文）**：A vulnerability was found in D-Link R15 1.22.01. This vulnerability affects the function save_CSID_SetDeviceSettings of the file /bin/httpd of the component DHMAPI. Performing a manipulation of the argument TZLocation results in command injection. It is possible to initiate the attack remotely. The exploit has been made public and could be used.

### 32. CVE-2026-137185｜vitali87 / code-graph-rag
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T19:17:55.780)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.3 (HIGH)
- **EPSS**：0.00234 / percentile=0.15391
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T19:17:55.780 / 2026-12-01T14:18:12.733
- **官方描述（原文）**：Code Graph RAG is an AI-powered knowledge graph and retrieval system for querying, understanding, and editing multi-language codebases. In 0.0.844 and earlier, execute_shell_command in codebase_rag/tools/shell_command.py validates only the base command, not the program launched by allowlisted xargs. Its dangerous-pattern filter misses Python interpreter code using modules such as subprocess instead of importing os, allowing an unlisted interpreter to execute arbitrary code. An attacker influencing a model-issued command can execute code outside the project root as the process user after human approval in default mode, or without approval in --yolo mode. The noninteractive shell wrapper does not allow xargs. This issue is fixed in 0.0.845.

### 33. CVE-2026-102735｜Flux159 / mcp-server-kubernetes
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T18:18:29.373)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.00338 / percentile=0.29226
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T18:18:29.373 / 2026-12-01T14:18:06.153
- **官方描述（原文）**：mcp-server-kubernetes is a Model Context Protocol server for Kubernetes cluster management. Prior to version 4.0.8, the SSE transport of mcp-server-kubernetes does not validate the Host header of incoming requests, which makes it vulnerable to DNS rebinding. This issue has been patched in version 4.0.8.

### 34. CVE-2026-99895｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:20:24.763)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:20:24.763 / 2026-12-01T06:17:56.320
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: libceph: fix out-of-bounds reads from repeated CRUSH bucket entries decode_choose_arg() assumes that its destination is zero-initialized. Although decode_choose_args() zeroes the argument array, it does not reject a repeated bucket_index and can decode into an already populated entry. Repeating a bucket with weight_set_size=0 preserves its existing weight_set pointer but clears the count. Placement then reads weight_set[-1].weights and dereferences the resulting pointer. A malformed monitor OSDMap triggers this during RBD placement: BUG: KASAN: slab-out-of-bounds in crush_bucket_choose+0xdd1/0xf90 Read of size 8 at addr ffff88800290df70 by task init/75 Reject populated arguments before decoding another entry, so the error path can free their original allocations.

### 35. CVE-2026-99894｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:20:24.620)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:20:24.620 / 2026-12-01T06:17:56.153
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: libceph: initialize CRUSH choose argument weights Initialize the CRUSH choose argument weight-set array before decoding so entries start in a defined state while the decoder fills them.

### 36. CVE-2026-99891｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:20:24.167)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:20:24.167 / 2026-12-01T06:17:55.973
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: ceph: bound name skips in ceph_mdsmap_decode() by the message end ceph_mdsmap_decode() reads two remote u32 name lengths and advances its parser cursor without checking that either string remains in the message. On a 32-bit client, a sufficiently large length can wrap the cursor below `end`. The following numerical bounds check then succeeds and dereferences the wrapped address. Use ceph_decode_skip_n() for both names so the remaining bytes are checked before the cursor advances. The issue produced a page fault in ceph_mdsmap_decode twice on the tested i386 baseline. The same frame was rejected without a fault twice after this change, while a normal MDSMap continued to be accepted.

### 37. CVE-2026-99858｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:20:19.493)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01712 / percentile=0.78063
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:20:19.493 / 2026-12-01T06:17:53.840
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: nvmet-rdma: fix out-of-bounds write in nvmet_rdma_map_sgl_inline() nvmet_rdma_map_sgl_inline() bounds the host-supplied in-capsule SGL offset with "off + len > inline_data_size", evaluated in 64-bit arithmetic. off is taken straight from the host SGL descriptor (le64_to_cpu(sgl->addr)) and len is promoted to 64-bit, so the sum wraps: an off within len of 2^64 makes it small and the check passes. off is then used as page_idx = off / PAGE_SIZE to index the fixed-size rsp->cmd->inline_sg[] array (NVMET_RDMA_MAX_INLINE_SGE entries), so a crafted offset yields an out-of-bounds scatterlist index that is written through in nvmet_rdma_use_inline_sg(). The mapping runs while handling a received capsule, before the command executes, so a remote RDMA peer can reach it (the Connect capsule is a write and takes this path on a queue that has no controller yet). The host controls only the low bits of the resulting displacement, so the expected impact is an out-of-bounds write that faults the target (remote denial of service). This wrap was reported, with a KASAN reproduction, on linux-nvme in May, and the check below was suggested in that thread. The fix that was applied, 48c0162f647b, reworked how the offset is mapped but kept the original check, and its page index turns a wrapped offset into an out-of-bounds index into inline_sg[]. Reject the offset before it can wrap. Found independently by static analysis with AI assistance, not reproduced at runtime.

### 38. CVE-2026-90958｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T23:17:27.523)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.0062 / percentile=0.51031
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T23:17:27.523 / 2026-11-30T23:17:27.640
- **官方描述（原文）**：A flaw was found in FreeIPA. When AD-trust/SMB support is enabled, SMB/NTLM authentication does not increment the account-lockout failure counter used by Kerberos authentication, allowing an attacker to make unlimited password-guessing attempts against an account over SMB without triggering the configured lockout policy.

### 39. CVE-2026-81068｜Dell / Secure Connect Gateway - Virtual Edition
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T11:17:46.143)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00402 / percentile=0.3655
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T11:17:46.143 / 2026-11-30T13:17:50.603
- **官方描述（原文）**：Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper Certificate Validation vulnerability. An unauthenticated local attacker could potentially exploit this vulnerability, leading to Denial of service and Information exposure.

### 40. CVE-2026-141091｜GiveWP / Seamless Donations
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T11:18:57.780)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T11:18:57.780 / 2026-12-01T12:17:33.233
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in GiveWP Seamless Donations allows Blind SQL Injection. This issue affects Seamless Donations: from n/a through 5.3.

### 41. CVE-2026-140422｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T15:18:09.283)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T15:18:09.283 / 2026-12-01T15:18:09.283
- **官方描述（原文）**：ARTEX 0.4.0 before 0.5.0 contains an authentication bypass vulnerability that allows unauthenticated remote attackers to claim the admin account by calling the first-run /api/auth/init endpoint without a setup token. Attackers can set the admin password on uninitialized instances exposed on port 8787 to control tasks, findings, uploaded files, stored LLM API keys, and task credentials.

### 42. CVE-2026-140412｜zitadel / zitadel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T15:18:07.587)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T15:18:07.587 / 2026-12-01T16:18:20.463
- **官方描述（原文）**：ZITADEL 4.0.0 before 4.20.3 completes OIDC and SAML authorization requests without requiring a login client holding session.link to verify the session, allowing completion with unauthenticated sessions. Unauthenticated attackers knowing a victim's login name can obtain tokens via Login V2, and authenticated users can spoof x-zitadel-login-client on CreateCallback and CreateResponse, enabling account takeover.

### 43. CVE-2026-140409｜zitadel / zitadel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T15:18:07.103)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T15:18:07.103 / 2026-12-01T15:18:07.217
- **官方描述（原文）**：ZITADEL from 4.0.0 before 4.20.3 contains a missing authentication vulnerability in Login V2 that allows unauthenticated attackers to invoke internal server functions running with the Login V2 service account. Attackers knowing a user ID can trigger invite or verification emails with attacker-controlled links to capture codes and take over accounts lacking authentication methods.

### 44. CVE-2026-140406｜TryGhost / Ghost
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T15:18:06.610)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T15:18:06.610 / 2026-12-01T15:18:06.610
- **官方描述（原文）**：Ghost from 1.0.0-alpha.8 before 6.76.0 contains a brute-force protection bypass that lets unauthenticated attackers exceed configured attempt limits via concurrent requests. Attackers can make excess staff sign-in, 2FA verification code, member sign-in email, and private site access attempts to guess credentials or verification codes.

### 45. CVE-2026-140365｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T15:17:59.417)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T15:17:59.417 / 2026-12-01T15:17:59.417
- **官方描述（原文）**：ARTEX 0.4.0 before 0.5.1 lacks rate limiting, lockout, or backoff on POST /api/auth/login and accepts 8-character admin passwords. Remote unauthenticated attackers can make unlimited password guesses against the network-exposed admin account to take over tasks, files, stored LLM API keys, and credentials.

### 46. CVE-2026-140281｜RVC-Boss / GPT-SoVITS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T00:17:15.420)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.0082 / percentile=0.5841
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T00:17:15.420 / 2026-12-01T15:17:55.757
- **官方描述（原文）**：GPT-SoVITS through 20250606v2pro contains an unsafe deserialization vulnerability in the api.py /set_model endpoint that allows unauthenticated attackers to load arbitrary model checkpoints. Attackers can set gpt_model_path or sovits_model_path to a crafted pickle file readable by the server, triggering torch.load with weights_only=False to execute code as the server process user.

### 47. CVE-2026-140094｜Red Hat / Red Hat OpenShift Container Platform 4
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T02:18:04.507)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00277 / percentile=0.21615
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T02:18:04.507 / 2026-12-01T02:18:04.640
- **官方描述（原文）**：A flaw was found in openshift-apiserver. Incomplete authorization checks in the TemplateInstance instantiation mechanism allow requests to specify arbitrary group memberships without proper validation. An authenticated attacker with standard template creation permissions (such as the default self-provisioner role) can exploit this flaw by submitting a TemplateInstance request containing forged administrative groups (e.g., system:cluster-admins). Because the openshift-controller-manager trusts these unvalidated groups when processing the request, the attacker can cause the system to perform actions with elevated rights. This flaw allows an attacker to achieve privilege escalation, potentially gaining full administrative control over the cluster.

### 48. CVE-2026-140016｜faye / websocket-driver-ruby
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T22:17:31.647)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00806 / percentile=0.57953
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T22:17:31.647 / 2026-11-30T22:17:31.647
- **官方描述（原文）**：websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.9.0, message parsing for draft75 and draft76 WebSocket connections could incorrectly handle a short crafted byte sequence. An unauthenticated remote client could use this parsing flaw to duplicate an application message or crash the server. Draft protocols are disabled by default after the fix and require allow_drafts: true to enable. This issue is fixed in version 0.9.0.

### 49. CVE-2026-140004｜faye / websocket-driver-node
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T22:17:29.970)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00638 / percentile=0.51907
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T22:17:29.970 / 2026-12-01T14:18:18.860
- **官方描述（原文）**：websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.0, a bug in the draft75 and draft76 message parser mishandles a short crafted byte sequence. An unauthenticated remote client can send this sequence over a legacy WebSocket connection, causing a received message to be emitted twice or causing the server process to crash. This issue is fixed in version 0.8.0.

### 50. CVE-2026-139877｜sidorares / mysql2
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T17:18:52.200)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.00626 / percentile=0.51347
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T17:18:52.200 / 2026-11-30T17:18:52.200
- **官方描述（原文）**：mysql2 before 3.25.0 contains an sql injection vulnerability in Connection.format() and Connection.escape() because quotes are always backslash-escaped regardless of session SQL mode. When NO_BACKSLASH_ESCAPES is enabled, attackers can pass crafted values through ? placeholders in connection.query() to close string literals and append SQL, disclosing or modifying data.

### 51. CVE-2026-139872｜Armatiek / XSLWeb
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T17:18:51.417)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01164 / percentile=0.68166
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T17:18:51.417 / 2026-11-30T17:18:51.417
- **官方描述（原文）**：Armatiek XSLWeb through 4.2.0 contains a path traversal vulnerability in the unzip XPath extension function that allows attackers to write files outside the extraction directory via crafted archive entries. Attackers can supply archives with ../ sequences or absolute paths processed by ZipUtils.unzipStream() to overwrite XSLT stylesheets in webapp directories, leading to remote code execution.

### 52. CVE-2026-139768｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:20:09.750)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01175 / percentile=0.68429
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:20:09.750 / 2026-12-01T06:17:48.683
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: dlm: fix buffer overflow from negative len in dlm_search_rsb_tree commit 080e5563f878c ("dlm: validate length in dlm_search_rsb_tree") only checks for len > DLM_RESNAME_MAXLEN, which does not catch negative values. While the input 'len' can be negative and a negative int passed to memcpy() is implicitly converted to a large size_t, causing a stack buffer overflow on the key[] array. Fix this by changing the 'len' parameter type from int to unsigned int. This ensures negative values from callers are implicitly converted to large unsigned values that are caught by the existing len > DLM_RESNAME_MAXLEN check.

### 53. CVE-2026-139281｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:18:51.293)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.01045 / percentile=0.6508
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:18:51.293 / 2026-12-01T06:17:41.350
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: netfilter: nf_conntrack: avoid truncating IPv6 nexthdr offset find_prev_fhdr() returns the offset of the Next Header field before an IPv6 Fragment header through an int pointer, but stores the offset in a u8 local. An extension header chain can put this field beyond byte 255, causing the offset to wrap before it is saved in the fragment queue. Reassembly later uses the wrapped value to update the preceding Next Header field. This overwrites another byte in the IPv6 header chain and can make conntrack parse a different transport tuple from the one used by IPv6 local delivery. A two-fragment packet can, for example, be recorded as UDP destination port 53 while its payload is delivered to UDP port 9999. Use int for the working offset, matching the output argument and the other offset variables in this path.

### 54. CVE-2026-139121｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:18:23.640)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01264 / percentile=0.70532
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:18:23.640 / 2026-12-01T06:17:35.957
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: blk-mq: exit the hctxs of a queue under tag_list_lock blk_mq_update_nr_hw_queues() exits and replaces the hctxs of every queue on set->tag_list under tag_list_lock. blk_mq_exit_queue() exits its hctxs without the lock and only then takes the queue off the list, so an update running at the same time exits them again and sets up new ones that nobody exits. del_gendisk() is kept away by update_nr_hwq_lock, disk_release() of a never added disk and blk_mq_destroy_queue() are not, and nvme_alloc_ns() drops such a disk when it finds the queues frozen by a reset. Hold tag_list_lock for both steps.

### 55. CVE-2026-139120｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:18:23.227)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01223 / percentile=0.69601
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:18:23.227 / 2026-12-01T06:17:35.810
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: blk-mq: set up a queue under tag_list_lock blk_mq_init_allocated_queue() only takes tag_list_lock at the end, when it adds the queue to the set. Before that it sizes the queue by set->nr_hw_queues, hands out set->tags[], maps by set->map[], and blk_mq_map_swqueue() frees tags of the set. An update clearing the maps at that time makes the new queue free tags that all the other queues share. An NVMe controller reset during a namespace scan does exactly that. Take the lock before the first look at the set. An update can be part of error handling, so the allocations under the lock must not wait for IO: memalloc_noio_save(), as in add_disk_fwnode().

### 56. CVE-2026-139115｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:18:20.430)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01295 / percentile=0.71166
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:18:20.430 / 2026-12-01T06:17:35.643
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: block/rnbd-srv: don't free the device on a sysfs error rnbd_srv_create_dev_sysfs() drops the only kobject reference on its error paths, and the release function frees the rnbd_srv_dev. process_msg_open() keeps using it and ends in destroy_device() with a list_del() and a second kfree(). This doesn't need memory pressure: a client opening a device while its last mapping goes away gets -EEXIST from kobject_add() against the old directory. Only undo kobject_add() on failure and leave the reference to destroy_device(). Initialise the kobject once, the next open retries.

### 57. CVE-2026-139113｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:18:20.167)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01215 / percentile=0.694
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:18:20.167 / 2026-12-01T06:17:35.310
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: rnbd-srv: fix use-after-free on two CLOSE messages process_msg_close() looks the sess_dev up with a kref, drops it right away, and only then takes the session mutex for the teardown. A session has several connections handled by different workers, so two CLOSE messages for the same ID both finish the lookup before either one tears the sess_dev down, and the second one works on freed memory. Any host that can open a device on the server can do that. Take the mutex first and look the ID up with xa_load() under it. The second CLOSE then finds nothing.

### 58. CVE-2026-139112｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:18:20.033)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01278 / percentile=0.70815
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:18:20.033 / 2026-12-01T06:17:35.143
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: rnbd-srv: publish the sess_dev at the end of OPEN rnbd_sess_dev_alloc() stores the empty sess_dev in the XArray as its first step. An IO message with the new ID from another connection can find it before bdev_file is set, or hold a reference while a failing OPEN frees it after a mere RCU grace period. Both are reachable from any host that can open a device. Reserve the ID with a NULL entry and store the sess_dev once nothing can fail anymore. The error path still erases the ID, and no longer needs synchronize_rcu().

### 59. CVE-2026-138871｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:17:43.847)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.01384 / percentile=0.72981
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:17:43.847 / 2026-12-01T06:17:29.450
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: nilfs2: validate directory position after llseek in readdir nilfs_readdir() uses ctx->pos, which userspace can set to an arbitrary value via llseek, as an offset into the directory folio and parses whatever bytes sit there as a directory entry. A position pointing into the middle of an entry -- or at unused bytes of a corrupted image that the page validator never inspected -- makes dir_emit() copy up to 255 (name_len) bytes from a bogus entry, possibly reading past the end of the folio and returning unrelated memory contents to userspace. Snap unaligned positions onto a valid entry boundary by walking the rec_len chain from the chunk start before parsing, as ext2 does in ext2_validate_entry(). [ryusuke: fixed offset wrap-around in nilfs_validate_entry() and conformed AI tag to guidelines]

### 60. CVE-2026-138816｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:17:35.480)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:17:35.480 / 2026-12-01T06:17:28.097
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: nvme-rdma: don't complete a request after a bogus remote invalidation When a remote invalidation names an rkey that is not the one we handed out for this request, nvme_rdma_process_nvme_rsp() logs and schedules error recovery, then falls through to nvme_rdma_end_request(). The request is completed with req->mr never invalidated, and nvme_rdma_unmap_data() hands it back with ib_mr_pool_put(), which only puts it on a list. The rkey stays valid and still maps the pages the completed read filled, so a controller that sent the bogus invalidation can write into those pages after pread() has returned. Return instead, the way the local invalidation path below already does, and leave the request for error recovery to cancel.

### 61. CVE-2026-138670｜TOTOLINK / X6000R
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T18:18:56.440)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01167 / percentile=0.68239
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T18:18:56.440 / 2026-12-01T14:18:15.123
- **官方描述（原文）**：A weakness has been identified in TOTOLINK X6000R up to 9.4.0cu.1458_B20250708. The impacted element is the function setStaticDhcpRules/arp_bind of the file /usr/sbin/shttpd. Executing a manipulation of the argument ip can lead to authentication bypass using alternate channel. The attack can be launched remotely.

### 62. CVE-2026-138407｜Beetel / 777VR1 Broadband Router
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T09:17:23.320)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01092 / percentile=0.66393
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T09:17:23.320 / 2026-11-30T09:17:23.480
- **官方描述（原文）**：A vulnerability has been found in Beetel 777VR1 Broadband Router 01.00.09/01.00.09_55. This issue affects some unknown processing of the component Router Management Console. The manipulation leads to improper authentication. It is possible to initiate the attack remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 63. CVE-2026-138244｜TYPO3 / Extension "Import & Export"
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T11:18:54.307)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00671 / percentile=0.53288
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T11:18:54.307 / 2026-12-01T11:18:54.307
- **官方描述（原文）**：The pre-processors GenerateFileResource and GenerateUploadFile copy a file named in a record field into a storage. The target file name of the copy was not checked. An attacker could place a file with a PHP-executable name, loaded from a URL, in a public directory, which leads to remote code execution. Exploitation requires an import that uses the pre-processors GenerateFileResource or GenerateUploadFile on data an attacker can influence, for example a CSV or XML feed of a third party. No TYPO3 account is required.

### 64. CVE-2026-137903｜Yirmibeş Yazılım ve Danışmanlık / MY ERP
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:17:31.367)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00388 / percentile=0.34998
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:17:31.367 / 2026-11-30T14:17:31.367
- **官方描述（原文）**：Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Yirmibeş Yazılım ve Danışmanlık MY ERP allows SQL Injection. This issue affects MY ERP: before 1.204.

### 65. CVE-2026-137199｜moxystudio / node-cross-spawn
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T21:17:25.533)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.0101 / percentile=0.64089
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T21:17:25.533 / 2026-11-30T21:17:25.533
- **官方描述（原文）**：cross-spawn is a cross-platform solution for Node.js spawn and spawnSync. Prior to 6.0.7 and 7.1.0, Windows applications that pass untrusted arguments to commands routed through cmd.exe can be vulnerable because cross-spawn did not account for the second cmd.exe parse performed when a batch file outside node_modules/.bin forwards its arguments. A crafted argument could break out of its quotes and execute arbitrary commands through npm.cmd, globally installed package shims, or user batch files. Trailing dots or spaces could bypass batch-file detection. A percent-delimited variable in an argument could be expanded when an environment variable with the same name followed by a caret existed, and an exclamation-delimited variable could be expanded when delayed expansion was enabled in the registry. Other platforms and the intentionally unescaped options.shell mode are not affected. This issue is fixed in versions 6.0.7 and 7.1.0.

### 66. CVE-2026-137182｜tinyauthapp / tinyauth
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T18:18:38.170)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00824 / percentile=0.58483
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T18:18:38.170 / 2026-12-01T14:18:12.630
- **官方描述（原文）**：Tinyauth is an authentication and authorization server. From 5.0.5 until 5.2.0, the /api/auth/nginx endpoint trusts a client-supplied X-Original-URL header when selecting application access controls in Nginx or Nginx Proxy Manager configurations that do not overwrite or remove that header. An unauthenticated attacker can reference another application's public path to bypass authentication, and a restricted authenticated user can reference an authorized application to bypass application-specific restrictions. This issue is fixed in version 5.2.0.

### 67. CVE-2026-137180｜LanternOps / breeze
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T18:18:37.827)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.0065 / percentile=0.52448
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T18:18:37.827 / 2026-11-30T18:18:37.827
- **官方描述（原文）**：Breeze is an open source IT platform combining remote monitoring and management, professional services automation, and a governed AI operator. Prior to 0.115.0, the Breeze agent replaced {{param}} placeholders with raw parameter strings before executing saved scripts through bash, pwsh -File, python3, or cmd /C. A principal with scripts:execute but without scripts:write could provide a value interpreted as code, bypassing the agent denylist through POST /scripts/:id/execute, the AI run_script tool, or the automation run_script action. This issue is fixed in version 0.115.0.

### 68. CVE-2026-137179｜espressif / arduino-esp32
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T18:18:37.680)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00805 / percentile=0.57927
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T18:18:37.680 / 2026-11-30T18:18:37.680
- **官方描述（原文）**：arduino-esp32 is an Arduino core for the ESP32, ESP32-S2, ESP32-S3, ESP32-C3, ESP32-C6 and ESP32-H2 microcontrollers. Prior to 3.3.12 and in 4.0.0-alpha1, WebServer::authenticate(const char *username, const char *password) parses an arbitrary non-empty Authorization value matching the configured username as OTHER_AUTH, and the built-in plaintext authenticator returns the configured password instead of rejecting the unsupported scheme. A remote unauthenticated attacker can therefore access HTTP endpoints protected by WebServer::authenticate(username, password) or AuthenticationMiddleware with a plaintext password, potentially exposing or modifying configuration, credentials, administrative functions, or device controls. Custom authentication callbacks and authenticateBasicSHA1() are not affected. This issue is fixed in versions 3.3.12 and 4.0.0.

### 69. CVE-2026-137019｜Privasys / enclave-os-mini-wasm
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T17:18:44.900)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T17:18:44.900 / 2026-12-01T14:18:11.793
- **官方描述（原文）**：Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to enclave-os-mini-wasm version 0.53.0 and enclave-cluster version 0.8.0, Enclave OS Mini accepted a caller-chosen user_handle during FIDO2 registration and interpolated it through user_key into the application role-store namespace without validation. A handle naming the reserved manifest control key could overwrite the manifest with a valid JSON default-roles array, empty the user manifest, and cause get_user_roles_with_bootstrap to treat a later registration as the first user and grant the admin role. The issue affects applications that combine FIDO2 self-registration with app-auth roles and accept client-chosen handles, and its scope is limited to the affected application's role assignments. This issue is fixed in enclave-os-mini-wasm version 0.53.0 and enclave-cluster version 0.8.0.

### 70. CVE-2026-137018｜Privasys / enclave-os-mini
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T17:18:44.737)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T17:18:44.737 / 2026-11-30T17:18:44.737
- **官方描述（原文）**：Enclave OS Mini is a Rust-based runtime for confidential applications inside Intel SGX enclaves. Prior to base version 0.25.0 and vault version 0.33.0, Enclave OS Mini's verify_oidc_token function in builds without the wasm feature decoded a JWT payload without verifying its signature. Issuer, audience, and expiration checks therefore evaluated attacker-controlled claims, allowing a remote unauthenticated caller to forge OIDC sub and roles claims and authorize vault operations, including listing or exporting another subject's keys when policy conditions were met. RA-TLS authenticated the channel but did not authenticate the bearer token, and OIDC step-up fields were read from the same unverified payload. This issue is fixed in base version 0.25.0 and vault version 0.33.0.

### 71. CVE-2026-129771｜TYPO3 / Extension "GSB Core"
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T11:18:52.270)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00986 / percentile=0.634
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T11:18:52.270 / 2026-12-01T11:18:52.270
- **官方描述（原文）**：The extension replaces the token check of the multisite backend login from the extension multisite_belogin. That login signs a backend user into another site after a cross-site preview. The replacement did not compare the submitted token with the token that was issued, so the check passed whenever a valid token existed for the given backend user. An unauthenticated attacker who knows a backend user ID could therefore log in as that user, including as an administrator. The new session takes over the multi-factor authentication state of the user's session. Exploitation requires that the login path is reachable on a site host and that the targeted backend user has started a cross-site preview shortly before, as the token is valid for only 20 seconds. Previews on the same host do not create a token.

### 72. CVE-2026-129715｜Osalabs / phpMiniAdmin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T11:18:52.130)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：0.00895 / percentile=0.60593
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T11:18:52.130 / 2026-12-01T16:18:13.077
- **官方描述（原文）**：Authentication bypass due to implicit type conversion in phpMiniAdmin, versions 1.9.150108 through 1.9.240801, both inclusive. phpMiniAdmin compares the received password with the configured one using a non-strict comparison. If the configured password is interpreted as a numeric value, a remote attacker could submit a different string that PHP treats as equivalent and log in without valid credentials. The session grants access to the administrative interface and allows the execution of SQL queries or the import and export of data within the permissions of the database account.

### 73. CVE-2026-129107｜Mettler-Toledo / SevenExcellence pH meter line
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T09:17:39.220)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00581 / percentile=0.49142
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T09:17:39.220 / 2026-12-01T15:17:48.823
- **官方描述（原文）**：An unauthenticated remote attacker can obtain hard-coded credentials from exported device data and leverage them to gain administrative access to the affected device.

### 74. CVE-2026-127148｜CODESYS / Control RTE (SL)
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T09:17:19.433)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00965 / percentile=0.62694
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T09:17:19.433 / 2026-11-30T09:17:19.433
- **官方描述（原文）**：The CmpChannelMgr and CmpChannelMgrEmbedded components of the CODESYS Control runtime system performs improper length checking when handling online service packets, resulting in an out-of-bounds write. By sending a specially crafted packet, an unauthenticated remote attacker can exploit this flaw to execute arbitrary code on the affected product.

### 75. CVE-2026-127071｜CODESYS / Control RTE (SL)
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T09:17:18.507)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00564 / percentile=0.48226
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T09:17:18.507 / 2026-11-30T09:17:18.507
- **官方描述（原文）**：The affected products contain a use-after-free vulnerability in the WebSocket handling of the web server component. An unauthenticated remote attacker can send specially crafted WebSocket frames to trigger access to a previously released connection object. Successful exploitation may result in remote code execution if the attacker has previously obtained sufficient information about the memory layout of the runtime process on the targeted device.

### 76. CVE-2026-126628｜Apache Software Foundation / Apache Unomi
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T11:17:41.880)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T11:17:41.880 / 2026-11-30T15:19:11.550
- **官方描述（原文）**：Missing Authentication for Critical Function vulnerability in Apache Unomi. This issue affects Apache Unomi: from 2.0.0 before 3.1.0, from 4.0.0-rc1 before 4.0.0. Only deployments with GraphQL enabled are affected; GraphQL is disabled by default. Users are recommended to upgrade to version 3.1.0 or 4.0.0, which fix this issue.

### 77. CVE-2026-125615｜Six Apart Ltd. / Movable Type
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T08:17:13.447)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.0213 / percentile=0.82474
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T08:17:13.447 / 2026-12-01T08:17:13.447
- **官方描述（原文）**：Movable Type contains an OS command injection vulnerability. Arbitrary OS commands may be executed by sending a specially crafted request to mt-wizard.cgi.

### 78. CVE-2026-124997｜frogerme / WP Remote Users Sync
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T06:17:23.540)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00678 / percentile=0.53581
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T06:17:23.540 / 2026-12-01T06:17:23.663
- **官方描述（原文）**：The WP Remote Users Sync plugin for WordPress is vulnerable to Privilege Escalation via Account Takeover in versions up to, and including, 2.3.0. The `handle_notification()` function in the Password sync action resolves the target user exclusively by login string via `get_user_by('login', $data['username'])` and performs no cross-site identity attestation — such as email, numeric ID, or UUID mapping — and no role parity check before passing the peer-supplied password to `wp_set_password()`, meaning a signed low-privilege password-reset event is blindly applied to any higher-privileged local account that shares the same login name. This makes it possible for authenticated attackers with Subscriber-level access on the source site to overwrite the password hash of an Administrator account on the target peer site that shares the attacker's `user_login`, then authenticate as that Administrator to gain full administrative control of the target site. Exploitation requires both sites to be intentionally configured as trusted peers with the Password sync direction enabled, public Subscriber registration open on the source site, and an Administrator account on the target site sharing the exact `user_login` of the attacker's Subscriber account on the source site. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.

### 79. CVE-2026-119224｜Reprise Software, Inc. / Reprise License Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T15:17:15.067)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00796 / percentile=0.57626
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T15:17:15.067 / 2026-11-30T15:17:15.067
- **官方描述（原文）**：A stack-based buffer overflow in the embedded web server of Reprise Software Reprise License Manager, allows an unauthenticated remote attacker to cause denial of service and potentially execute code via an oversized HTTP Cookie header. The session and authorization routine copies the attacker-supplied header value into a fixed-size stack buffer without sufficient bounds checking, before any authentication decision.

### 80. CVE-2026-116770｜Absolute Software / Host Group Updater Tool
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T20:17:45.170)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.0066 / percentile=0.5287
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T20:17:45.170 / 2026-11-30T21:17:15.703
- **官方描述（原文）**：The Host Group Updater, a standalone tool available with Secure Access prior to 14.10, has a security vulnerability that discloses protected information. An adversary in a privileged position can use this to impact the Secure Access system. This tool is EOL, Absolute has not released a new version to address this vulnerability. Customers with the Host Group Updater tool installed should update to server 14.10 or later where the tool’s functionality is integrated into the server console and then uninstall the tool.

### 81. CVE-2026-115422｜Red Hat / Red Hat Enterprise Linux 7 Extended Lifecycle Support
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T23:17:22.990)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.0085 / percentile=0.59263
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T23:17:22.990 / 2026-12-01T14:18:06.540
- **官方描述（原文）**：A flaw was found in 389 Directory Server. The Virtual List View (VLV) candidate-list construction evaluates LDAP search filters without enforcing attribute access controls, then publishes the resulting candidate count in the VLV response control. A client permitted to issue VLV requests can submit chosen ordering assertions against protected attributes and observe changes in contentCount, disclosing protected attribute values without read or search permission on those attributes.

### 82. CVE-2026-108122｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T23:17:22.700)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.0064 / percentile=0.51995
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T23:17:22.700 / 2026-12-01T15:17:47.983
- **官方描述（原文）**：A flaw was found in FreeIPA. When NT hash generation is disabled, the `ipaNTHash` attribute written on the next password change is a predictable all-zero value instead of being left unset. FreeIPA's Samba passdb backend accepts this value without validating its contents, allowing a remote attacker who knows a valid username to authenticate as that user via Samba NTLM pass-the-hash, without a password. On servers configured for Active Directory trust, this can allow impersonation of privileged accounts and unauthorized access to, or modification of, cross-forest trust configuration.

### 83. CVE-2026-108044｜Weidmueller / u-link VPN-Client
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T13:17:10.617)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T13:17:10.617 / 2026-12-01T15:17:47.853
- **官方描述（原文）**：An unauthenticated remote attacker can use the routing service of the VPN client, which runs with elevated privileges, to modify the Windows routing table. The route validation is ineffective, which allows redirection of network traffic.

### 84. CVE-2026-108043｜Weidmueller / u-link VPN-Client
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T13:17:10.470)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T13:17:10.470 / 2026-12-01T13:17:10.470
- **官方描述（原文）**：An unauthenticated remote attacker who controls the server responses (e.g. through a man-in-the-middle position or a compromised server) can inject arbitrary OpenVPN options into the command line of openvpn.exe and write server-controlled files to arbitrary paths, which leads to code execution in the context of the logged-in user.

### 85. CVE-2026-107934｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T23:17:22.543)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00568 / percentile=0.48428
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T23:17:22.543 / 2026-11-30T23:17:22.660
- **官方描述（原文）**：A privilege escalation from host to domain admin vulnerability was found in the FreeIPA project. The krbPrincipalMatch matching rule used to enforce Kerberos principal name uniqueness does not perform RFC 4517 insignificant-space normalization, allowing a user who controls a service principal (such as an enrolled host) to create a principal whose krbCanonicalName, krbPrincipalName, or ipaKrbPrincipalAlias differs from a protected name (e.g. admin@REALM) only by leading, trailing, or duplicated whitespace. Uniqueness enforcement treats this as a different name and permits the write, while the KDC, the native LDAP attribute comparison, and the SASL-to-DN identity map all treat the whitespace as insignificant and resolve the padded name to the real privileged principal. This allows an attacker to obtain a Kerberos ticket for the impersonated identity, leading to full administrative access over the realm.

### 86. CVE-2026-100100｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:17:28.693)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01391 / percentile=0.73132
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:17:28.693 / 2026-12-01T06:17:22.830
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: nvmet: require authentication before property set I/O queues do not perform independent DH-HMAC-CHAP authentication. They instead rely on authentication of the controller's admin queue. Fabrics property commands, however, are dispatched before the general admin command authentication check. An unauthenticated peer can consequently set CC.EN, connect an I/O queue, and access a namespace after admin CONNECT reported that authentication was required. Reject PROPERTY_SET until the admin queue has authenticated. Targets without a configured authentication key are unchanged. This was found by source review with AI assistance. A localhost NVMe/TCP wire reproducer retrieved a known 4 KiB namespace block in two independent boots without completing AUTH_SEND or AUTH_RECEIVE. With this change, PROPERTY_SET returned NVME_SC_AUTH_REQUIRED and the namespace data was not returned; the no-authentication control continued to work.

### 87. CVE-2026-100051｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:17:23.007)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01104 / percentile=0.66702
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:17:23.007 / 2026-12-01T06:17:21.607
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: rds: fix out-of-bounds conn_path walks via handshake exthdrs Both the lane and the connection-generation negotiation are driven by extension headers in handshake packets, and both are processed unconditionally, even on transports that are not multipath capable. A non-MP connection (t_mp_capable unset) owns exactly one rds_conn_path slot, so a peer claiming up to RDS_MPATH_WORKERS lanes makes every subsequent fan-out walk conn->c_path[0..7] at 504-byte strides past the single allocated slot (KASAN: "Read of size 8 in rds_conn_path_connect_if_down"); the generation negotiation opens a similar out-of-bounds walk on the same array. Only process handshake extension headers when the connection's transport is multipath capable, so a peer can never make us walk lanes that do not exist. Both call sites in rds_recv_incoming() are gated. This is a port of the Oracle UEK fix for the same issue, picked up where Paula's series of the same change left off. This issue was discovered by Tencent CodeBuddy Security.

### 88. CVE-2023-54425｜Kedacom / Phoenix Surveillance Platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T19:17:42.600)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01066 / percentile=0.65688
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T19:17:42.600 / 2026-11-30T19:17:42.600
- **官方描述（原文）**：Kedacom Phoenix surveillance platform streaming media server through 1R2SP8Fix5L contains an unrestricted file upload vulnerability in the /pmc-bin/upload_fcgi endpoint that allows unauthenticated attackers to write arbitrary files outside the intended upload directory. Attackers can send a multipart POST request with path traversal sequences in the uploadDir parameter and an arbitrary uploadName, such as a .php file with an image Content-Type, to place a web shell in the web root and execute arbitrary code on the server. Exploitation evidence was first observed by the Shadowserver Foundation on 2025-01-20.

### 89. CVE-2026-140587｜SourceCodester / Drug Recommendation System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T14:18:22.070)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T14:18:22.070 / 2026-12-01T16:18:21.763
- **官方描述（原文）**：A vulnerability was detected in SourceCodester Drug Recommendation System 1.0. The impacted element is an unknown function of the file Admin/add_user.php of the component User Management. Performing a manipulation of the argument txtpassword results in sql injection. The attack is possible to be carried out remotely. The exploit is now public and may be used.

### 90. CVE-2026-140578｜Anurag-cod4fun / Voting-System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T12:17:32.883)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T12:17:32.883 / 2026-12-01T14:18:21.673
- **官方描述（原文）**：A security flaw has been discovered in Anurag-cod4fun Voting-System up to 40d49f5728c5936dd5bef9c91ba76a0c67b395f6. This issue affects some unknown processing of the file login/adminlogin.php. The manipulation of the argument Password results in sql injection. The attack may be launched remotely. The exploit has been released to the public and may be used for attacks. This product operates on a rolling release basis, ensuring continuous delivery. Consequently, there are no version details for either affected or updated releases. The patch is identified as 512281238ddbd93b72a8e6b8282ea50fb20123bc. It is best practice to apply a patch to resolve this issue. The vendor was contacted early, responded in a very professional manner and quickly released a fixed version of the affected product.

### 91. CVE-2026-140577｜Anurag-cod4fun / Voting-System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T12:17:32.673)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T12:17:32.673 / 2026-12-01T13:17:14.840
- **官方描述（原文）**：A vulnerability was identified in Anurag-cod4fun Voting-System up to 40d49f5728c5936dd5bef9c91ba76a0c67b395f6. This vulnerability affects the function Login of the file login/login.php. The manipulation of the argument email leads to sql injection. The attack may be initiated remotely. The exploit is publicly available and might be used. This product uses a rolling release model to deliver continuous updates. As a result, specific version information for affected or updated releases is not available. The identifier of the patch is 512281238ddbd93b72a8e6b8282ea50fb20123bc. Applying a patch is the recommended action to fix this issue. The vendor was contacted early, responded in a very professional manner and quickly released a fixed version of the affected product.

### 92. CVE-2026-140394｜gohugoio / hugo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T15:18:04.590)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T15:18:04.590 / 2026-12-01T16:18:19.697
- **官方描述（原文）**：Hugo after 0.140.2 and before 0.170.0 contains a stored cross-site scripting vulnerability in the highlight shortcode and transform.Highlight template function, which write the wrapperClass option unescaped into the wrapping div's class attribute. Content authors can supply a wrapperClass value that closes the attribute and appends a script element, executing JavaScript in visitors' browsers under the site's origin.

### 93. CVE-2026-140393｜actix / actix-http
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T15:18:04.450)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T15:18:04.450 / 2026-12-01T16:18:19.553
- **官方描述（原文）**：actix-http before 3.21.2, the HTTP library underlying Actix Web, contains a denial of service vulnerability in its HTTP/1 dispatcher because received bytes clear the keep-alive timer while the request head timer applies only to a connection's first request. Unauthenticated remote attackers can send one byte of a second request on keep-alive connections to hold them open indefinitely, exhausting file descriptors and blocking new connections.

### 94. CVE-2026-140380｜siyuan-note / siyuan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T15:18:02.100)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T15:18:02.100 / 2026-12-01T16:18:19.060
- **官方描述（原文）**：SiYuan before 3.8.11 contains an information disclosure vulnerability that allows authenticated publish Reader users to retrieve anchor phrases from password-gated notes via the /api/ref/getBackmentionDoc endpoint. Attackers can supply a known public defID and accessible refTreeID to obtain private anchor text in data.keywords without knowing the note password.

### 95. CVE-2026-140262｜ngzxing / IntellectKindergarten_Managamenet_System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T11:18:56.017)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00469 / percentile=0.42222
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T11:18:56.017 / 2026-12-01T16:18:17.190
- **官方描述（原文）**：A weakness has been identified in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. Affected by this issue is some unknown functionality of the file forgetPasswordProcess.php. Executing a manipulation of the argument email can lead to sql injection. The attack may be launched remotely. The exploit has been made available to the public and could be used for attacks. This product operates on a rolling release basis, ensuring continuous delivery. Consequently, there are no version details for either affected or updated releases.

### 96. CVE-2026-140257｜Campcodes / Online Hotel Reservation System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T09:17:39.557)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00417 / percentile=0.38028
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T09:17:39.557 / 2026-12-01T14:18:21.097
- **官方描述（原文）**：A vulnerability was determined in Campcodes Online Hotel Reservation System 1.0. This impacts an unknown function of the file admin/edit_query_room.php of the component Admin Panel. This manipulation of the argument room_type/price causes missing authorization. The attack can be initiated remotely. The exploit has been publicly disclosed and may be utilized.

### 97. CVE-2026-140256｜Pharmacy / POS Pharmacy System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T09:17:39.357)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00403 / percentile=0.36663
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T09:17:39.357 / 2026-12-01T15:17:55.530
- **官方描述（原文）**：A vulnerability was found in Pharmacy POS Pharmacy System 1.0. This affects the function pq of the file main/deletecustomer.php. The manipulation of the argument ID results in missing authorization. It is possible to launch the attack remotely. The exploit has been made public and could be used.

### 98. CVE-2026-140128｜Baison / E3 Omni-Channel Retail Platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T07:17:17.330)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00376 / percentile=0.33688
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T07:17:17.330 / 2026-12-01T15:17:55.257
- **官方描述（原文）**：A flaw has been found in Baison E3 Omni-Channel Retail Platform up to 2.5.1. Affected is an unknown function of the component KHATTACH Controller. Executing a manipulation of the argument retObjs can lead to sql injection. It is possible to launch the attack remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 99. CVE-2026-140124｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T03:17:14.987)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：0.00435 / percentile=0.39594
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T03:17:14.987 / 2026-12-01T15:17:55.087
- **官方描述（原文）**：A flaw was found in glib2. When an application initiates a connection to an untrusted D-Bus endpoint, a malicious peer can transmit an excessively long authentication line without a terminating newline. Because the GDBus client does not enforce a maximum line length during authentication, the process continuously allocates memory until it is terminated or crashes, resulting in a Denial of Service (DoS).

### 100. CVE-2026-140121｜gpac / gpac
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T00:17:14.917)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.8 (MEDIUM)
- **EPSS**：0.00143 / percentile=0.03839
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T00:17:14.917 / 2026-12-01T14:18:20.460
- **官方描述（原文）**：GPAC through 26.07.0 contains a NULL pointer dereference vulnerability in mp4_mux_cenc_update() in src/filters/mux_isom.c that allows attackers to crash the process. Attackers can supply a crafted MP4 file with malformed Common Encryption signaling that leaves cenc_ki unset, crashing MP4Box during import and causing denial of service.

### 101. CVE-2026-140043｜frangoteam / FUXA
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T05:18:40.660)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00704 / percentile=0.5456
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T05:18:40.660 / 2026-12-01T15:17:54.423
- **官方描述（原文）**：A vulnerability was found in frangoteam FUXA up to 1.3.5. This impacts the function updateDeviceValues of the file server/runtime/index.js of the component Socket.IO Runtime. The manipulation results in denial of service. The attack may be performed from remote. The exploit has been made public and could be used. Upgrading to version 1.3.6 will fix this issue. The patch is identified as 6f8a0dfd00a23279160a8711a44940ef38ea6a3c. Upgrading the affected component is recommended.

### 102. CVE-2026-140036｜gpac / gpac
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T20:17:57.400)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.8 (MEDIUM)
- **EPSS**：0.00429 / percentile=0.3903
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T20:17:57.400 / 2026-11-30T20:17:57.530
- **官方描述（原文）**：GPAC through 26.07.0 contains a NULL pointer dereference vulnerability in gf_scene_ns_new() in src/compositor/scene_ns.c that passes unchecked gf_url_concatenate() results to strchr(). Attackers can supply a crafted XMT scene whose Background2D node references a media object with an unresolvable or over-long URL to crash MP4Box, causing denial of service.

### 103. CVE-2026-139984｜walinejs / Waline
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T04:17:20.227)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00458 / percentile=0.41413
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T04:17:20.227 / 2026-12-01T15:17:52.653
- **官方描述（原文）**：A weakness has been identified in walinejs Waline up to 1.43.6. The affected element is an unknown function of the component OAuth Login Callback Handler. Executing a manipulation of the argument Type can lead to improper input validation. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure.

### 104. CVE-2026-139904｜Intego / NetUpdate
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T17:18:53.890)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.7 (MEDIUM)
- **EPSS**：0.00217 / percentile=0.12907
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T17:18:53.890 / 2026-12-01T13:17:14.660
- **官方描述（原文）**：Intego NetUpdate through X9 contains an authentication bypass vulnerability in the root daemon com.intego.netupdated that allows local unprivileged users to impersonate trusted clients by exploiting PID reuse. Attackers can race the PID-based code signature check in verifyXPCConnection to call setNetUpdateSettings:completionHandler: and overwrite root-owned settings, redirecting the updater to locally supplied packages.

### 105. CVE-2026-139890｜KunAgent / Kun
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T01:17:10.623)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00431 / percentile=0.39219
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T01:17:10.623 / 2026-12-01T15:17:52.177
- **官方描述（原文）**：A weakness has been identified in KunAgent Kun up to 0.4.5. Affected by this issue is the function buildWorkflowHookRun of the file kun/src/hooks/hook-config.ts of the component Workflow Hooks. Executing a manipulation can lead to improper authorization. The attack may be launched remotely. The exploit has been made available to the public and could be used for attacks. Upgrading to version 0.4.6 can resolve this issue. This patch is called f90bb8be469248bc3b2677c66b4260793e0aa380. It is recommended to upgrade the affected component.

### 106. CVE-2026-139886｜ApodexAI / FrontierAgent
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T23:17:23.883)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.8 (MEDIUM)
- **EPSS**：0.00149 / percentile=0.04321
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T23:17:23.883 / 2026-12-01T15:17:52.017
- **官方描述（原文）**：A vulnerability has been found in ApodexAI FrontierAgent up to 0.1.0. The impacted element is the function PermissionStore.load of the file apodex/permissions.py. The manipulation leads to improper authorization. An attack has to be approached locally. The identifier of the patch is f603d6d985ff383c6d941e3bac9485cb99f00b9d. To fix this issue, it is recommended to deploy a patch.

### 107. CVE-2026-139883｜jez500 / PriceBuddy
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T17:18:53.050)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.0066 / percentile=0.52827
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T17:18:53.050 / 2026-11-30T19:17:58.337
- **官方描述（原文）**：PriceBuddy before 1.0.59 contains a missing authorization vulnerability that allows unauthenticated users to refresh any product's prices through the products fetch route. Attackers can iterate sequential product IDs with only a session and CSRF token to trigger scrapes, overwrite price caches, send notifications, and consume AI scraping resources.

### 108. CVE-2026-139874｜banq / jivejdon
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T17:18:51.727)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00289 / percentile=0.23069
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T17:18:51.727 / 2026-12-01T15:17:51.700
- **官方描述（原文）**：Jivejdon through 5.0 contains an IP spoofing vulnerability in IPForwardingFilter that allows unauthenticated attackers to forge client addresses via untrusted X-Forwarded-For headers. Attackers can send arbitrary X-Forwarded-For values to evade IP bans, bypass throttles in RegisterCodeAction and UploadShowAction, and repeat votes in MessageDigAction.

### 109. CVE-2026-139873｜banq / jivejdon
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T17:18:51.577)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：0.00435 / percentile=0.39589
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T17:18:51.577 / 2026-11-30T19:17:58.210
- **官方描述（原文）**：Jivejdon through 5.0 contains a stored cross-site scripting vulnerability that allows authenticated attackers to inject script by saving unsanitized profile properties via /account/protected/accountProfileSave. Attackers can store malicious property values rendered unencoded by profileView.jsp and blog/header.jsp to execute script in browsers of users and administrators viewing their profile.

### 110. CVE-2026-139861｜itsourcecode / Stock Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T23:17:23.310)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00373 / percentile=0.33329
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T23:17:23.310 / 2026-12-01T14:18:16.060
- **官方描述（原文）**：A vulnerability was determined in itsourcecode Stock Management System 1.0. Affected is an unknown function of the file php_action/fetchSelectedBrand.php. Executing a manipulation of the argument brandId can lead to sql injection. The attack may be performed from remote. The exploit has been publicly disclosed and may be utilized.

### 111. CVE-2026-139860｜itsourcecode / Stock Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T22:17:28.673)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00373 / percentile=0.3333
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T22:17:28.673 / 2026-12-01T15:17:51.483
- **官方描述（原文）**：A vulnerability was found in itsourcecode Stock Management System 1.0. This impacts an unknown function of the file php_action/fetchOrderData.php. Performing a manipulation of the argument orderId results in sql injection. The attack is possible to be carried out remotely. The exploit has been made public and could be used.

### 112. CVE-2026-139856｜Dromara / Jpom
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T21:17:30.590)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00377 / percentile=0.33731
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T21:17:30.590 / 2026-12-01T14:18:15.760
- **官方描述（原文）**：A security vulnerability has been detected in Dromara Jpom up to 2.11.13. Impacted is the function listPage of the file BaseDbService.java. The manipulation of the argument order_field leads to sql injection. The attack may be initiated remotely. The exploit has been disclosed publicly and may be used. Upgrading to version 2.11.14 is recommended to address this issue. The identifier of the patch is 7800cff9c2b988423f48037aaf65996504e86791. It is recommended to upgrade the affected component.

### 113. CVE-2026-138437｜Tiandy / Easy7 Integrated Management Platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T16:17:22.230)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00451 / percentile=0.40931
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T16:17:22.230 / 2026-11-30T17:18:50.290
- **官方描述（原文）**：A security flaw has been discovered in Tiandy Easy7 Integrated Management Platform up to 20261031. This affects the function getAllControllers of the file /Easy7/rest/deGate/getAllControllers. The manipulation of the argument serviceId results in sql injection. It is possible to launch the attack remotely. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 114. CVE-2026-138433｜Zylon / PrivateGPT
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T15:17:29.077)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.0061 / percentile=0.50583
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T15:17:29.077 / 2026-11-30T16:17:21.483
- **官方描述（原文）**：A vulnerability has been found in Zylon PrivateGPT up to 0.6.2. This impacts the function retrieve_relevant of the file private_gpt/server/chunks/chunks_service.py of the component Chunks API. Such manipulation of the argument limit/prev_next_chunks leads to allocation of resources. The attack can be executed remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 115. CVE-2026-138432｜Zylon / PrivateGPT
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T15:17:28.717)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.0061 / percentile=0.50583
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T15:17:28.717 / 2026-11-30T18:18:55.660
- **官方描述（原文）**：A flaw has been found in Zylon PrivateGPT up to 0.6.2. This affects the function ingest_bin_data of the file private_gpt/server/ingest/ingest_service.py of the component Ingest API. This manipulation of the argument File causes resource consumption. Remote exploitation of the attack is possible. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 116. CVE-2026-138431｜kalcaddle / kodbox
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T15:17:28.237)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00356 / percentile=0.31388
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T15:17:28.237 / 2026-12-01T13:17:14.187
- **官方描述（原文）**：A vulnerability was detected in kalcaddle kodbox up to 1.68.10. The impacted element is the function fileGet of the file app/controller/explorer/share.class.php of the component Explorer. The manipulation of the argument path results in server-side request forgery. The attack may be launched remotely. The exploit is now public and may be used.

### 117. CVE-2026-138429｜sosedoff / pgweb
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:17:34.560)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.0065 / percentile=0.52449
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:17:34.560 / 2026-11-30T15:17:26.047
- **官方描述（原文）**：A weakness has been identified in sosedoff pgweb up to 0.17.0. Impacted is the function RunQuery of the file pkg/api/routes.go of the component API. Executing a manipulation of the argument Query can lead to missing authentication. The attack can be launched remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 118. CVE-2026-138427｜SourceCodester / Real Estate Property Listing App
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T14:17:34.110)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00641 / percentile=0.52034
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T14:17:34.110 / 2026-12-01T13:17:13.367
- **官方描述（原文）**：A vulnerability was identified in SourceCodester Real Estate Property Listing App 1.0. This vulnerability affects unknown code of the file admin/login.php of the component Admin Login. Such manipulation leads to hard-coded credentials. It is possible to launch the attack remotely. The exploit is publicly available and might be used.

### 119. CVE-2026-138412｜0957822 / reserve-system
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T10:16:47.043)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.0041 / percentile=0.37366
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T10:16:47.043 / 2026-11-30T18:18:54.793
- **官方描述（原文）**：A security vulnerability has been detected in 0957822 reserve-system ad5e485ad450fdf51485ff4753fbd63e40699152. Affected is an unknown function of the file includes/reserve.inc.php. The manipulation of the argument first leads to sql injection. Remote exploitation of the attack is possible. The exploit has been disclosed publicly and may be used. This product follows a rolling release approach for continuous delivery, so version details for affected or updated releases are not provided. The project was informed of the problem early through an issue report but has not responded yet.

### 120. CVE-2026-138402｜anshikasharma09 / Blood-Bank-Management-System
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T09:17:23.120)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00467 / percentile=0.42136
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T09:17:23.120 / 2026-11-30T13:17:47.507
- **官方描述（原文）**：A vulnerability was determined in anshikasharma09 Blood-Bank-Management-System up to 39e2aab0cd81a811e520cb63caab68d9dc28583f. Affected by this issue is some unknown functionality of the file deleteit.php. Executing a manipulation of the argument Search can lead to sql injection. The attack may be launched remotely. The exploit has been publicly disclosed and may be utilized. This product operates on a rolling release basis, ensuring continuous delivery. Consequently, there are no version details for either affected or updated releases.

### 121. CVE-2026-137196｜isaacs / node-glob
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T21:17:25.057)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：0.00834 / percentile=0.58778
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T21:17:25.057 / 2026-11-30T22:17:27.937
- **官方描述（原文）**：Glob matches files using patterns the shell uses. From 13.0.5 until 14.0.6, the Ignore class in src/ignore.ts does not pass braceExpandMax to minimatch while using optimizationLevel: 2, so attacker-influenced ignore patterns can amplify into more globparts than the regular pattern path permits and cause quadratic work in secondPhasePreProcess(). Applications that accept untrusted ignore patterns can therefore experience disproportionate event-loop CPU consumption and denial of service. This issue is fixed in version 14.0.6.

### 122. CVE-2026-135494｜BishopFox / sliver
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T16:18:15.353)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T16:18:15.353 / 2026-12-01T16:18:15.487
- **官方描述（原文）**：Sliver versions 1.5.27 through 1.7.9, fixed in commit cfc3f58, contain an unchecked type assertion in the multiplayer gRPC audit interceptor that allows an authenticated operator to crash the entire teamserver. The getActiveTarget function in server/transport/middleware.go asserts that the top-level Request field of each JSON-marshaled unary request is an object, but clientpb.BeaconTask.Request is a byte array that marshals to a base64 string, so a GetBeaconTaskContent or CancelBeaconTask call with a non-empty Request field triggers a panic. No interceptor recovers the panic, so the teamserver process exits, disconnecting all operators and dropping every session and beacon connection, and the request can be repeated.

### 123. CVE-2026-140270｜itsourcecode / Stock Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T11:18:57.027)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T11:18:57.027 / 2026-12-01T14:18:21.477
- **官方描述（原文）**：A vulnerability was identified in itsourcecode Stock Management System 1.0. This affects an unknown function of the file /php_action/removeCategories.php of the component Category Management. The manipulation of the argument categoriesId leads to sql injection. The attack can be initiated remotely. The exploit is publicly available and might be used.

### 124. CVE-2026-140269｜itsourcecode / Stock Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T11:18:56.837)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T11:18:56.837 / 2026-12-01T16:18:17.337
- **官方描述（原文）**：A vulnerability was determined in itsourcecode Stock Management System 1.0. The impacted element is an unknown function of the file php_action/removeBrand.php. Executing a manipulation of the argument brandId can lead to sql injection. It is possible to launch the attack remotely. The exploit has been publicly disclosed and may be utilized.

### 125. CVE-2026-140099｜digitalbazaar / forge
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T23:17:24.540)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 3.7 (LOW)
- **EPSS**：0.00281 / percentile=0.22088
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T23:17:24.540 / 2026-12-01T15:17:54.900
- **官方描述（原文）**：Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.4, pki.privateKeyFromPem() and pki.privateKeyFromAsn1() ignore the RSAPrivateKey version and otherPrimeInfos fields and interpret a multi-prime RSA private key as a two-prime key. Signing then uses CRT values for only the first two primes, producing an invalid signature from which an observer can recover a factor of the modulus and reduce the effective strength of the key; two-prime keys are not affected. This issue is fixed in 1.4.4.

### 126. CVE-2026-140056｜yangzongzhuan / RuoYi
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T06:17:50.593)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00242 / percentile=0.16458
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T06:17:50.593 / 2026-12-01T14:18:20.197
- **官方描述（原文）**：A security vulnerability has been detected in yangzongzhuan RuoYi up to 4.8.3. The affected element is the function menuItem of the file ruoyi-admin/src/main/resources/static/ruoyi/index.js of the component Menu Management Sidebar Tab Renderer. The manipulation of the argument menuName leads to cross site scripting. It is possible to initiate the attack remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 127. CVE-2026-139981｜未確認 / PerfreeBlog
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T03:17:13.980)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00255 / percentile=0.18258
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T03:17:13.980 / 2026-12-01T14:18:17.860
- **官方描述（原文）**：A flaw has been found in PerfreeBlog up to 4.0.11. This affects an unknown part of the file CodegenController.java of the component Codegen Module. This manipulation causes missing authorization. The attack may be initiated remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 128. CVE-2026-139980｜未確認 / PerfreeBlog
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T03:17:13.777)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00278 / percentile=0.21663
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T03:17:13.777 / 2026-12-01T15:17:52.510
- **官方描述（原文）**：A vulnerability was detected in PerfreeBlog up to 4.0.11. Affected by this issue is the function buildPage of the file MyBatisUtils.java. The manipulation of the argument Field results in sql injection. The attack can be launched remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 129. CVE-2026-139895｜itsourcecode / Stock Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T02:18:03.820)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00289 / percentile=0.23081
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T02:18:03.820 / 2026-12-01T14:18:17.693
- **官方描述（原文）**：A vulnerability was determined in itsourcecode Stock Management System 1.0. The impacted element is an unknown function of the file fetchOrderData.php. Executing a manipulation of the argument orderId can lead to sql injection. It is possible to launch the attack remotely. The exploit has been publicly disclosed and may be utilized.

### 130. CVE-2026-139891｜KunAgent / Kun
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T01:17:10.833)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.00152 / percentile=0.04589
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T01:17:10.833 / 2026-12-01T14:18:17.530
- **官方描述（原文）**：A security vulnerability has been detected in KunAgent Kun up to 0.4.5. This affects the function launchResumeTurn of the file kun/src/loop/interrupted-turn-coordinator.ts of the component Turn Resume. The manipulation leads to incorrect authorization. The attack can only be performed from a local environment. The exploit has been disclosed publicly and may be used. Upgrading to version 0.4.6 is able to mitigate this issue. The identifier of the patch is 1491099133a0518ffa5b8f8d3c08940d5f938879. Upgrading the affected component is advised.

### 131. CVE-2026-139887｜nanocoai / NanoClaw
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T00:17:14.233)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.00162 / percentile=0.05681
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T00:17:14.233 / 2026-12-01T14:18:17.343
- **官方描述（原文）**：A vulnerability was found in nanocoai NanoClaw up to 2026.11.0. This affects the function readEnvFile of the file src/env.ts of the component Lockdown. The manipulation results in improper check for unusual conditions. Attacking locally is a requirement. The exploit has been made public and could be used. The pull request to fix this issue awaits acceptance.

### 132. CVE-2026-138440｜SkeekS / CMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T17:18:50.820)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.9 (LOW)
- **EPSS**：0.00667 / percentile=0.53119
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T17:18:50.820 / 2026-11-30T18:18:55.923
- **官方描述（原文）**：A vulnerability was detected in SkeekS CMS up to 6.4.9.92. Impacted is the function actionAuthByEmailCode of the file src/controllers/AuthController.php. Performing a manipulation of the argument email_code results in improper restriction of excessive authentication attempts. The attack may be initiated remotely. The complexity of an attack is rather high. The exploitability is considered difficult. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 133. CVE-2026-138439｜himalsimkhada / webui
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T17:18:50.633)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00516 / percentile=0.45407
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T17:18:50.633 / 2026-12-01T14:18:14.990
- **官方描述（原文）**：A security vulnerability has been detected in himalsimkhada webui 0.1.0. This issue affects the function api_logout of the file app.py. Such manipulation leads to improper session invalidation after user logout. The attack can be launched remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 134. CVE-2026-138435｜Kingsoft / WPS Meeting
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T16:17:21.820)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00332 / percentile=0.28396
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T16:17:21.820 / 2026-12-01T13:17:14.343
- **官方描述（原文）**：A vulnerability was determined in Kingsoft WPS Meeting 2.4.0. Affected by this vulnerability is the function parsingUrl of the file chunk-common.js of the component Kmeeting Url-Scheme Deep-Link Handler. Executing a manipulation of the argument Login can lead to code injection. The attack may be performed from remote. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### 135. CVE-2026-138423｜youseries / UReport
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T13:17:48.293)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00365 / percentile=0.32354
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T13:17:48.293 / 2026-12-01T13:17:13.213
- **官方描述（原文）**：A flaw has been found in youseries UReport up to 2.2.9. Affected is the function convertJson of the file ureport2-console/src/main/java/com/bstek/ureport/console/html/HtmlPreviewServletAction.java of the component Html Preview. Executing a manipulation can lead to HTML injection. The attack can be executed remotely. The exploit has been published and may be used. The project was informed of the problem early through an issue report but has not responded yet.

### 136. CVE-2026-138420｜youseries / UReport
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T12:18:03.847)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00315 / percentile=0.26379
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T12:18:03.847 / 2026-11-30T18:18:55.113
- **官方描述（原文）**：A weakness has been identified in youseries UReport up to 2.2.9. The impacted element is the function buildExceptionMessage of the file ureport2-console/src/main/java/com/bstek/ureport/console/html/HtmlPreviewServletAction.java of the component HTML Preview Report Renderer. This manipulation causes HTML injection. The attack may be initiated remotely. The exploit has been made available to the public and could be used for attacks. The project was informed of the problem early through an issue report but has not responded yet.

### 137. CVE-2026-138419｜youseries / UReport
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T12:18:03.643)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00315 / percentile=0.26378
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T12:18:03.643 / 2026-11-30T12:18:03.793
- **官方描述（原文）**：A security flaw has been discovered in youseries UReport up to 2.2.9. The affected element is the function buildTitle of the file HtmlPreviewServletAction.java of the component HTML Preview. The manipulation of the argument _u results in HTML injection. The attack can be launched remotely. The exploit has been released to the public and may be used for attacks. The project was informed of the problem early through an issue report but has not responded yet.

### 138. CVE-2026-138415｜youseries / UReport
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T11:17:44.520)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00287 / percentile=0.22796
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T11:17:44.520 / 2026-12-01T13:17:13.063
- **官方描述（原文）**：A vulnerability has been found in youseries UReport up to 2.2.9. This affects the function toHtml of the file ureport2-core/src/main/java/com/bstek/ureport/definition/searchform/InputComponent.java of the component Search-Form Input Component. Such manipulation of the argument label leads to cross site scripting. The attack may be performed from remote. The exploit has been disclosed to the public and may be used. The project was informed of the problem early through an issue report but has not responded yet.

### 139. CVE-2026-138413｜DarkMatter-999 / college-management-system
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T10:16:47.263)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.00406 / percentile=0.36967
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T10:16:47.263 / 2026-11-30T13:17:47.650
- **官方描述（原文）**：A vulnerability was detected in DarkMatter-999 college-management-system up to ad939821801b51a27cbcf7cf105c1346b62bbd2e. Affected by this vulnerability is an unknown functionality of the file admin/api/course-edit.php of the component Admin Course Management. The manipulation of the argument course_code results in cross site scripting. The attack can be executed remotely. The exploit is now public and may be used. This product implements a rolling release for ongoing delivery, which means version information for affected or updated releases is unavailable. The project was informed of the problem early through an issue report but has not responded yet.

### 140. CVE-2026-138400｜itsourcecode / Stock Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-11-30T09:17:22.707)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00318 / percentile=0.26665
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-30T09:17:22.707 / 2026-11-30T21:17:30.300
- **官方描述（原文）**：A vulnerability has been found in itsourcecode Stock Management System 1.0. Affected is an unknown function of the file /php_action/createCategories.php. Such manipulation of the argument categoriesName leads to sql injection. The attack can be launched remotely. The exploit has been disclosed to the public and may be used.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-61500｜Rejetto / HTTP File Server (HFS)
- **Title**：Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.05981 / percentile=0.9346
- **CISA KEV**：listed=true / date_added=2026-11-30 / due_date=2026-12-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Rejetto HTTP File Server (HFS) contains a use of cryptographically weak pseudo-random number generator vulnerability that allows an unauthenticated remote attacker to recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and execute arbitrary code via the server_code configuration feature.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-125160｜TYPO3 / TYPO3 CMS
- **Title**：TYPO3 CMS Information Disclosure Vulnerability
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：0.01119 / percentile=0.67056
- **CISA KEV**：listed=true / date_added=2026-11-30 / due_date=2026-12-14
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：TYPO3 CMS contains a generation of error message containing sensitive information vulnerability that could allow an unauthenticated remote attacker to disclose upload storage paths and determine the public URL of attacker-uploaded files, potentially enabling cross-site scripting under affected configurations.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-96951｜Microsoft / Windows
- **Title**：Microsoft Windows Command Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：0.13093 / percentile=0.96445
- **CISA KEV**：listed=true / date_added=2026-10-13 / due_date=2026-10-16
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft Windows Shell contains a command injection vulnerability that allows an unauthorized attacker to bypass a security feature over a network.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-9586｜Sangoma / Switchvox
- **Title**：Sangoma Switchvox SQL Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.43607 / percentile=0.98765
- **CISA KEV**：listed=true / date_added=2026-09-02 / due_date=2026-09-05
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Sangoma Switchvox contains a SQL injection vulnerability which allows an unauthenticated remote attacker to execute arbitrary SQL statements against the backend PostgreSQL database using a single crafted request, including database operations and remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-9198｜IBM / Langflow
- **Title**：IBM Langflow Code Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.70879 / percentile=0.99408
- **CISA KEV**：listed=true / date_added=2026-08-04 / due_date=2026-08-07
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Langflow contains a code injection vulnerability that allows unauthenticated attackers to achieve full remote code execution on default Langflow deployments.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-9082｜Drupal / Core
- **Title**：Drupal Core SQL Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.90766 / percentile=0.99803
- **CISA KEV**：listed=true / date_added=2026-05-22 / due_date=2026-05-27
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Drupal Core contains a SQL injection vulnerability that could allow for privilege escalation and remote code execution via specially crafted requests sent with the database abstraction API.
- **CISA Required Action（原文）**：Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 7. CVE-2026-86950｜Apple / Multiple Products
- **Title**：Apple Multiple Products Out-of-Bounds Write Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：0.27372 / percentile=0.98098
- **CISA KEV**：listed=true / date_added=2026-09-29 / due_date=2026-10-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Apple iOS, macOS, and iPadOS contain an out-of-bounds write vulnerability in CoreGraphics that may lead to arbitrary code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 8. CVE-2026-129448｜Apache / Roller
- **Title**：Apache Roller Deserialization of Untrusted Data Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.51769 / percentile=0.98969
- **CISA KEV**：listed=true / date_added=2026-11-20 / due_date=2026-11-23
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Apache Roller contains a deserialization of untrusted data vulnerability that allows an unauthenticated remote attacker to execute arbitrary code via the XML-RPC endpoint, which accepts and deserializes vendor extension types before authentication. This CVE covers the same underlying vulnerability as CVE-2026-82384 but applies to a broader range of affected versions.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 9. CVE-2026-109619｜PHP Group / PHP
- **Title**：PHP Stale Internal Request-State Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.99999 / percentile=1.0
- **CISA KEV**：listed=true / date_added=2026-10-26 / due_date=2026-10-29
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：PHP contains a stale internal request-state vulnerability that allows for unauthenticated remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 10. CVE-2026-109618｜PHP Group / PHP
- **Title**：PHP Memory Corruption Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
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
| CVE-2026-129243 | P1 / 100 | OSGeo / GeoServer | v4.0 8.8 (HIGH) | 0.71195 / percentile=0.99417 | listed=true / date_added=2026-11-27 / due_date=2026-11-30 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-120705 | P1 / 100 | OSGeo / GeoServer | v3.1 8.6 (HIGH) | 0.2124 / percentile=0.97648 | listed=true / date_added=2026-11-27 / due_date=2026-11-30 | status=known_exploited / source=cisa_kev | Unknown |

## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-140385 | P3 / 38 | thorsten / phpMyFAQ | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140348 | P3 / 38 | MervinPraison / PraisonAI | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140263 | P3 / 38 | TOTOLINK / X6000R | v4.0 9.3 (CRITICAL) | 0.01965 / percentile=0.80965 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140097 | P3 / 38 | vitejs / vite | v4.0 9.1 (CRITICAL) | 0.01834 / percentile=0.79537 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-138424 | P3 / 38 | TOTOLINK / N350RT | v4.0 9.3 (CRITICAL) | 0.01351 / percentile=0.72314 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-138417 | P3 / 38 | Tenda / AX9 | v4.0 9.3 (CRITICAL) | 0.0277 / percentile=0.86708 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-137189 | P3 / 38 | datalayer / jupyter-mcp-server | v4.0 9.3 (CRITICAL) | 0.00442 / percentile=0.40142 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-66024 | WATCH / 30 | chatwoot / chatwoot | v4.0 8.3 (HIGH) | 0.00585 / percentile=0.49301 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140389 | WATCH / 30 | thorsten / phpMyFAQ | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140129 | WATCH / 30 | Tenda / CP3 | v4.0 7.7 (HIGH) | 0.00697 / percentile=0.54299 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140040 | WATCH / 30 | WAVLINK / WL-WN530BE1-A | v4.0 8.6 (HIGH) | 0.01905 / percentile=0.80323 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140037 | WATCH / 30 | gpac / gpac | v4.0 7.1 (HIGH) | 0.00566 / percentile=0.48349 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140010 | WATCH / 30 | j9t / html-minifier-next | v4.0 8.7 (HIGH) | 0.00483 / percentile=0.43235 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140005 | WATCH / 30 | faye / websocket-driver-node | v3.1 7.5 (HIGH) | 0.00608 / percentile=0.50506 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-139990 | WATCH / 30 | glpi-project / GLPI | v4.0 8.7 (HIGH) | 0.00691 / percentile=0.54086 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-139989 | WATCH / 30 | jncraton / languagemodels | v4.0 8.5 (HIGH) | 0.00481 / percentile=0.43105 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-139905 | WATCH / 30 | Intego / NetUpdate | v4.0 7.3 (HIGH) | 0.00116 / percentile=0.0177 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-138436 | WATCH / 30 | TRENDnet / TEW-824DRU | v4.0 8.5 (HIGH) | 0.03949 / percentile=0.90673 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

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
- EPSS 未確認：3；Exploitation status 未確認：0。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-01T16:51:58.204006+00:00`；Delta generated at：`2026-12-01T16:51:58.204006+00:00`。

---

## 可驗證資料來源

- **CVE-2026-61500** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-61500) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-61500) · [Vendor / Advisory (github.com)](https://github.com/rejetto/hfs/releases/tag/v3.2.1) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-125160** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125160) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-125160) · [Vendor / Advisory (news.typo3.com)](https://news.typo3.com/security/advisory/typo3-core-sa-2026-029) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-96951** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-96951) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-96951) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/en-US/vulnerability/CVE-2026-96951)
- **CVE-2026-9586** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9586) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9586) · [Vendor / Advisory (sangomakb.atlassian.net)](https://sangomakb.atlassian.net/wiki/spaces/Switchvox/pages/1802371073/Switchvox+-+Release+Notes+Version+8.4.0.2+July+14+2026) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9198** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9198) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9198) · [Vendor / Advisory (ibm.com)](https://www.ibm.com/support/pages/node/7278927) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9082** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9082) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9082) · [Vendor / Advisory (drupal.org)](https://www.drupal.org/sa-core-2026-004)
- **CVE-2026-86950** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86950) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86950) · [Vendor / Advisory (support.apple.com)](https://support.apple.com/en-us/149226) · [Vendor / Advisory (support.apple.com)](https://support.apple.com/en-us/149228) · [Vendor / Advisory (support.apple.com)](https://support.apple.com/en-us/149229) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-129448** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129448) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129448) · [Vendor / Advisory (lists.apache.org)](https://lists.apache.org/thread/cc0jck13nb9vvcmzxzwotr6n16mx28z9) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-109619** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109619) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (php.net)](https://www.php.net/) · [CISA](https://www.cisa.gov/news-events/alerts/2026/10/21/critical-vulnerabilities-php-require-immediate-patching) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-109618** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109618) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (php.net)](https://www.php.net/) · [CISA](https://www.cisa.gov/news-events/alerts/2026/10/21/critical-vulnerabilities-php-require-immediate-patching) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-129243** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129243) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129243) · [Vendor / Advisory (geoserver.org)](https://geoserver.org/vulnerability/2026/11/23/cve-update.html) · [Vendor / Advisory (github.com)](https://github.com/geoserver/geoserver/security/advisories/GHSA-rv5g-g2r9-58rj) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-120705** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120705) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-120705) · [Vendor / Advisory (geoserver.org)](https://geoserver.org/vulnerability/2026/11/23/cve-update.html) · [Vendor / Advisory (github.com)](https://github.com/geoserver/geoserver/security/advisories/GHSA-39mw-5chv-jh47) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-140385** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140385)
- **CVE-2026-140348** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140348)
- **CVE-2026-140263** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140263) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140263)
- **CVE-2026-140097** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140097) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140097)
- **CVE-2026-138424** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138424) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138424)
- **CVE-2026-138417** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138417) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138417)
- **CVE-2026-137189** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137189) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137189)
- **CVE-2026-66024** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-66024) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-66024)
- **CVE-2026-140389** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140389)
- **CVE-2026-140129** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140129) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140129)
- **CVE-2026-140040** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140040) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140040)
- **CVE-2026-140037** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140037) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140037)
- **CVE-2026-140010** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140010) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140010)
- **CVE-2026-140005** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140005) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140005)
- **CVE-2026-139990** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139990) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139990)
- **CVE-2026-139989** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139989) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139989)
- **CVE-2026-139905** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139905) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139905)
- **CVE-2026-138436** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138436) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138436)
- **CVE-2026-138416** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138416) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138416)
- **CVE-2026-137185** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137185) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137185)
- **CVE-2026-102735** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102735) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-102735)
- **CVE-2026-99895** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-99895)
- **CVE-2026-99894** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-99894)
- **CVE-2026-99891** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-99891)
- **CVE-2026-99858** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-99858) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-99858)
- **CVE-2026-90958** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-90958) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-90958)
- **CVE-2026-81068** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-81068) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-81068)
- **CVE-2026-141091** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141091)
- **CVE-2026-140422** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140422)
- **CVE-2026-140412** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140412)
- **CVE-2026-140409** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140409)
- **CVE-2026-140406** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140406)
- **CVE-2026-140365** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140365)
- **CVE-2026-140281** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140281) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140281)
- **CVE-2026-140094** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140094) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140094)
- **CVE-2026-140016** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140016) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140016)
- **CVE-2026-140004** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140004) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140004)
- **CVE-2026-139877** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139877) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139877)
- **CVE-2026-139872** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139872) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139872)
- **CVE-2026-139768** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139768) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139768)
- **CVE-2026-139281** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139281) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139281)
- **CVE-2026-139121** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139121) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139121)
- **CVE-2026-139120** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139120) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139120)
- **CVE-2026-139115** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139115) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139115)
- **CVE-2026-139113** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139113) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139113)
- **CVE-2026-139112** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139112) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139112)
- **CVE-2026-138871** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138871) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138871)
- **CVE-2026-138816** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138816)
- **CVE-2026-138670** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138670) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138670)
- **CVE-2026-138407** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138407) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138407)
- **CVE-2026-138244** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138244) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138244)
- **CVE-2026-137903** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137903) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137903)
- **CVE-2026-137199** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137199) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137199)
- **CVE-2026-137182** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137182) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137182)
- **CVE-2026-137180** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137180) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137180)
- **CVE-2026-137179** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137179) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137179)
- **CVE-2026-137019** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137019)
- **CVE-2026-137018** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137018)
- **CVE-2026-129771** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129771) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129771)
- **CVE-2026-129715** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129715) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129715)
- **CVE-2026-129107** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129107) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129107)
- **CVE-2026-127148** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127148) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-127148)
- **CVE-2026-127071** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127071) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-127071)
- **CVE-2026-126628** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-126628)
- **CVE-2026-125615** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125615) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-125615)
- **CVE-2026-124997** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-124997) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-124997)
- **CVE-2026-119224** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119224) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-119224)
- **CVE-2026-116770** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-116770) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-116770)
- **CVE-2026-115422** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115422) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-115422)
- **CVE-2026-108122** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-108122) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-108122)
- **CVE-2026-108044** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-108044)
- **CVE-2026-108043** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-108043)
- **CVE-2026-107934** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107934) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-107934)
- **CVE-2026-100100** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-100100) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-100100)
- **CVE-2026-100051** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-100051) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-100051)
- **CVE-2023-54425** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2023-54425) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2023-54425)
- **CVE-2026-140587** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140587)
- **CVE-2026-140578** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140578)
- **CVE-2026-140577** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140577)
- **CVE-2026-140394** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140394)
- **CVE-2026-140393** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140393)
- **CVE-2026-140380** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140380)
- **CVE-2026-140262** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140262) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140262)
- **CVE-2026-140257** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140257) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140257)
- **CVE-2026-140256** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140256) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140256)
- **CVE-2026-140128** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140128) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140128)
- **CVE-2026-140124** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140124) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140124)
- **CVE-2026-140121** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140121) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140121)
- **CVE-2026-140043** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140043) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140043)
- **CVE-2026-140036** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140036) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140036)
- **CVE-2026-139984** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139984) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139984)
- **CVE-2026-139904** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139904) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139904)
- **CVE-2026-139890** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139890) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139890)
- **CVE-2026-139886** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139886) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139886)
- **CVE-2026-139883** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139883) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139883)
- **CVE-2026-139874** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139874) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139874)
- **CVE-2026-139873** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139873) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139873)
- **CVE-2026-139861** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139861) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139861)
- **CVE-2026-139860** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139860) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139860)
- **CVE-2026-139856** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139856) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139856)
- **CVE-2026-138437** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138437) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138437)
- **CVE-2026-138433** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138433) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138433)
- **CVE-2026-138432** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138432) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138432)
- **CVE-2026-138431** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138431) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138431)
- **CVE-2026-138429** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138429) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138429)
- **CVE-2026-138427** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138427) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138427)
- **CVE-2026-138412** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138412) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138412)
- **CVE-2026-138402** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138402) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138402)
- **CVE-2026-137196** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137196) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137196)
- **CVE-2026-135494** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135494)
- **CVE-2026-140270** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140270)
- **CVE-2026-140269** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140269)
- **CVE-2026-140099** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140099) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140099)
- **CVE-2026-140056** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140056) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140056)
- **CVE-2026-139981** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139981) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139981)
- **CVE-2026-139980** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139980) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139980)
- **CVE-2026-139895** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139895) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139895)
- **CVE-2026-139891** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139891) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139891)
- **CVE-2026-139887** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139887) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139887)
- **CVE-2026-138440** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138440) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138440)
- **CVE-2026-138439** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138439) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138439)
- **CVE-2026-138435** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138435) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138435)
- **CVE-2026-138423** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138423) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138423)
- **CVE-2026-138420** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138420) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138420)
- **CVE-2026-138419** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138419) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138419)
- **CVE-2026-138415** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138415) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138415)
- **CVE-2026-138413** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138413) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138413)
- **CVE-2026-138400** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138400) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138400)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
