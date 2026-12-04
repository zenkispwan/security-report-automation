# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**111** 筆符合目前門檻的重要變化；事件統計：EPSS_INCREASED=1、EXPLOITATION_CHANGED=1、NEW_CVE=109、NEW_KEV=1。
- Intelligence 候選：**30** 筆；P1 **2**、P2 **0**、P3 **2**、WATCH **26**。
- Baseline：state / generated_at=2026-12-02T22:15:20.083939+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-87887、CVE-2026-61500。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **111** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-87887｜Acronis / Acronis Backup
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T15:17:16.633)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-03 / due_date=2026-12-17
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-03T15:17:16.633 / 2026-12-03T20:07:55.643
- **官方描述（原文）**：Acronis Backup plugin for cPanel & WHM and Acronis Backup extension for Plesk contain an incorrect authorization vulnerability that allows for sensitive information disclosure.

### 2. CVE-2026-123903｜VMware / VMware vCenter Server
- **Delta event**：EXPLOITATION_CHANGED (from=unconfirmed; to=none)
- **Risk**：P3 / score 54；reasons：CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EXPLOIT_ESCALATION(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.20709 / percentile=0.97596
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-11-26T11:17:00.283 / 2026-12-03T16:17:51.903
- **官方描述（原文）**：VMware vCenter contains an authentication bypass vulnerability in the VMware Directory Service. Broadcom has evaluated the severity of this issue to be in the Critical severity range with a maximum CVSSv3 base score of 9.8. Affected versions: VMware vCenter Server 9.1.x.x: fixed in 9.1.2 VMware vCenter Server 9.0.x.x: fixed in 9.0.2.0300 VMware vCenter Server 8.0: fixed in 8.0 U3m VMware Cloud Foundation 5.x: fixed in 5.2.5 VMware Telco Cloud Platform 3.0: fixed in KB463501 VMware Telco Cloud Platform 4.x: fixed in KB463501 VMware Telco Cloud Platform 5.0.x: fixed in KB463501 VMware Telco Cloud Platform 5.1.x: fixed in KB463501 VMware Telco Cloud Platform 5.2: fixed in KB463501 VMware Telco Cloud Infrastructure 3.0: fixed in KB463501

### 3. CVE-2026-61500｜Rejetto / HTTP File Server (HFS)
- **Delta event**：EPSS_INCREASED (from=0.06452; to=0.5532)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.5532 / percentile=0.9905
- **CISA KEV**：listed=true / date_added=2026-11-30 / due_date=2026-12-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-07-13T18:16:29.903 / 2026-12-01T20:19:12.590
- **官方描述（原文）**：Rejetto HTTP File Server (HFS) contains a use of cryptographically weak pseudo-random number generator vulnerability that allows an unauthenticated remote attacker to recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and execute arbitrary code via the server_code configuration feature.

### 4. CVE-2026-144233｜rabbitmq / rabbitmq-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:06.810)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:06.810 / 2026-12-03T17:18:10.233
- **官方描述（原文）**：RabbitMQ rabbitmq-server 4.2.9 before 4.2.13, 4.3.3 before 4.3.8, and 4.4.0 before 4.4.1 lacks caller authentication on the management plugin's /js/oidc-oauth/token-endpoint proxy, which relays requests to the OAuth2 provider with the broker's client secret. Unauthenticated attackers can POST client_credentials or password grants with chosen scopes to mint JWTs accepted by the management API and AMQP 0-9-1 listener.

### 5. CVE-2026-144437｜michaelrsweet / pappl
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T21:18:12.893)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T21:18:12.893 / 2026-12-03T22:17:32.303
- **官方描述（原文）**：PAPPL through 1.4.13 contains a divide-by-zero vulnerability in papplJobFilterImage() in pappl/job-filter.c that allows unauthenticated remote attackers to crash the printer application. Attackers can submit an IPP Print-Job with a tiny image declaring very high resolution, yielding a zero scaled dimension that triggers SIGFPE and aborts all in-progress jobs.

### 6. CVE-2026-144407｜intlify / vue-i18n
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T20:17:47.813)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T20:17:47.813 / 2026-12-03T21:18:12.560
- **官方描述（原文）**：Vue I18n is the internationalization plugin for Vue.js. In versions 9.14.5 and 10.0.8, and from 11.1.10 until 11.4.19 and 12.0.0-alpha.4 until 12.0.0-alpha.10, sanitizeTranslatedHtml() in packages/shared/src/sanitize.ts parses attributes with regular expressions that disagree with the browser tokenizer when an unquoted attribute value contains a quote. When escapeParameter is enabled and an attacker-controlled translation is rendered as HTML through v-html or server rendering, the translation can cause the sanitizer to consume the opening quote of a real href or src attribute as part of a false attribute, leaving a javascript: URL unchecked. The browser then recognizes the executable URL, which can produce DOM XSS in the application origin, including an iframe form that requires no user interaction. Escaped interpolation parameters alone cannot create the required value shape. This issue is fixed in versions 11.4.19 and 12.0.0-alpha.10.

### 7. CVE-2026-144303｜faye / websocket-driver-node
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T18:17:26.903)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T18:17:26.903 / 2026-12-03T21:18:09.537
- **官方描述（原文）**：websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.3, an application following the documented Node HTTP upgrade integration can pass a nonempty Node HTTP upgrade body to driver.io.write(body) before driver.start() initializes the RFC 6455 parser. An unauthenticated remote client can place WebSocket frame data in the same TCP chunk as the handshake headers, causing websocket.http() to process the body through uninitialized parser state, throw an uncaught exception, and crash the process. This issue is fixed in version 0.8.3.

### 8. CVE-2026-144302｜faye / websocket-driver-node
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T18:17:26.737)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T18:17:26.737 / 2026-12-03T21:18:09.363
- **官方描述（原文）**：websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.3, after a server calls close(), the parser continues accepting client message data while waiting for the peer's Close response but does not enforce maxLength as it normally would. An unauthenticated client can ignore the server's Close frame and continue a large message over a half-open TCP connection, causing indefinite buffering, memory exhaustion, and a server crash. This issue is fixed in version 0.8.3.

### 9. CVE-2026-144294｜faye / websocket-driver-ruby
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T18:17:26.387)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T18:17:26.387 / 2026-12-03T19:17:30.863
- **官方描述（原文）**：websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.9.2, after a server calls close(), the closing parser state can continue accepting message data from a client that ignores the Close frame without enforcing max_length. A client can exploit a half-open TCP connection to send an oversized message while the server waits for the peer's Close response, causing unbounded buffering and an unauthenticated remote server crash. This issue is fixed in version 0.9.2.

### 10. CVE-2026-144292｜cure53 / DOMPurify
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T18:17:26.073)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T18:17:26.073 / 2026-12-03T21:18:09.247
- **官方描述（原文）**：DOMPurify is a DOM-only cross-site scripting sanitizer for HTML, MathML, and SVG. Prior to 3.5.0, DOMPurify.sanitize() with SAFE_FOR_TEMPLATES can return attacker-controlled markup whose brace fragments remain separated during sanitization but become adjacent when nested form elements are reparsed through innerHTML. A template engine that compiles the reparsed DOM can evaluate the reconstructed expression, allowing arbitrary JavaScript execution in the page origin. Plain unsplit template expressions remain scrubbed, and exploitation requires the sanitized output to be reparsed and compiled by a template engine. This issue is fixed in version 3.5.0.

### 11. CVE-2026-144254｜rabbitmq / rabbitmq-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:13.390)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:13.390 / 2026-12-03T17:18:11.273
- **官方描述（原文）**：RabbitMQ 3.13.0 before 3.13.19, 4.0.0 before 4.0.24, 4.1.0 before 4.1.15, 4.2.0 before 4.2.10, and 4.3.0 before 4.3.5 allow a management user with the administrator tag to execute arbitrary BEAM functions without the Erlang cookie, because global-parameter names become node atoms, DELETE /api/reset/:node contacts nodes before checking cluster membership, and OTP 27's legacy cookie digest is not bound to peer identity. An attacker interns attacker-controlled node names via /api/global-parameters, sends concurrent reset requests to open two outbound distribution handshakes, reflects the cookie digest between them, and invokes arbitrary functions through rex.

### 12. CVE-2026-144234｜rabbitmq / rabbitmq-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:07.010)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:07.010 / 2026-12-03T17:18:10.407
- **官方描述（原文）**：RabbitMQ Server 3.13.0 before 3.13.22, 4.1.0 before 4.1.18, 4.2.0 before 4.2.13, 4.3.0 before 4.3.8, and 4.4.0 before 4.4.1 contains a cross-site request forgery vulnerability in the Management API, which relies solely on HTTP Basic authentication without anti-CSRF tokens and accepts state-changing requests with a text/plain or missing Content-Type. Attackers can host cross-site HTML forms or no-cors fetch requests that avoid CORS preflight and reuse a victim's cached Basic credentials to publish or consume messages.

### 13. CVE-2026-143935｜Edimax / BR-6208AC
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T21:18:04.990)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T21:18:04.990 / 2026-12-03T21:18:05.257
- **官方描述（原文）**：A vulnerability has been found in Edimax BR-6208AC 1.03. This affects the function formWlbasic of the file /goform/formWlbasic of the component Web-based Configuration Interface. Such manipulation of the argument rootAPmac leads to os command injection. The attack may be launched remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 14. CVE-2026-143882｜Edimax / BR-6208AC
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T20:17:45.097)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T20:17:45.097 / 2026-12-03T21:18:04.733
- **官方描述（原文）**：A weakness has been identified in Edimax BR-6208AC 1.03. This issue affects some unknown processing of the file /bin/webs of the component Web Management Server. Executing a manipulation can lead to out-of-bounds read. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 15. CVE-2026-142710｜TRENDnet / TEW-821DAP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T08:17:37.047)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：0.00621 / percentile=0.51242
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T08:17:37.047 / 2026-12-03T16:18:03.503
- **官方描述（原文）**：A vulnerability was found in TRENDnet TEW-821DAP 1.12B01. This affects the function do_setkey_from_pd of the file /secmark1524.cgi of the component ssi. The manipulation results in null pointer dereference. The attack can be executed remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 16. CVE-2026-142708｜TRENDnet / TEW-821DAP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T08:17:36.653)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.03277 / percentile=0.88806
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T08:17:36.653 / 2026-12-03T21:18:00.723
- **官方描述（原文）**：A flaw has been found in TRENDnet TEW-821DAP 1.12B01. The affected element is the function icp_upload_img of the file /icp_upload_img.cgi of the component Internal Captive Portal. Executing a manipulation of the argument filename can lead to os command injection. The attack may be launched remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 17. CVE-2026-142693｜walt.id / waltid-identity Wallet API v2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T01:17:54.790)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T01:17:54.790 / 2026-12-03T16:18:02.700
- **官方描述（原文）**：walt.id Wallet API v2 before 1.2.1 contains an unauthenticated server-side request forgery vulnerability in the resolve-offer endpoint that fetches attacker-chosen credential issuer metadata. Attackers can redirect the metadata fetch to internal hosts and read leaked response bodies in API errors, including cloud instance-role credentials.

### 18. CVE-2026-93648｜Zimbra / Zimbra Collaboration Suite (ZCS)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T12:18:09.127)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T12:18:09.127 / 2026-12-03T21:31:59.380
- **官方描述（原文）**：A stored cross-site scripting vulnerability in the Classic Web Client of Zimbra Collaboration Suite (ZCS) allows an unauthenticated email sender to execute JavaScript through a crafted iCalendar organizer address. When a signed-in recipient opens the invitation and selects Propose New Time, the free/busy Scheduler inserts the stored organizer address into HTML without encoding it. The script can read mailbox data and perform authenticated actions as the recipient. Group Calendar must be enabled, but no existing meeting or automatic calendar insertion is required. ZCS 10.1.0 through 10.1.21 are affected.

### 19. CVE-2026-93646｜Zimbra / Zimbra Collaboration Suite (ZCS)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T12:18:08.993)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T12:18:08.993 / 2026-12-03T21:31:59.380
- **官方描述（原文）**：An authorization vulnerability in the OnlyOffice integration of Zimbra Collaboration Suite (ZCS) allows an editor-session JSON Web Token to authorize an arbitrary DocBuilder script. The service accepts the editor token under a shared signing key without checking that it grants access to DocBuilder. An ordinary mailbox user can obtain such a token from an accessible document, and an unauthenticated attacker can obtain one from an existing supported public Briefcase document. The exposed native file APIs permit access to files available to the Unix zimbra account and, on the affected bundled converter layout, arbitrary command execution as that account without victim interaction. ZCS 10.1.16 through 10.1.20 are affected. ZCS 10.1.21 blocks the demonstrated public DocBuilder route and hardens the converter directory, but does not change the underlying token-authorization logic.

### 20. CVE-2026-93027｜Veeam / Backup and Replication
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T19:17:38.330)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T19:17:38.330 / 2026-12-03T21:43:56.947
- **官方描述（原文）**：A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Viewer role to cause a stored SSH credential to authenticate to an attacker-controlled server, and allows a user with the Backup Operator role to execute arbitrary commands with root privileges on managed Linux hosts using stored credentials, due to missing authorization checks on SSH connector interfaces of the backup service. This issue exists because of an incomplete fix for CVE-2026-21670.

### 21. CVE-2026-93025｜Veeam / Backup and Replication
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T19:17:38.153)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T19:17:38.153 / 2026-12-03T21:43:56.947
- **官方描述（原文）**：A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Viewer role to enumerate stored credential records and test guessed passwords against them through the backup service remote interface, because the credential management service does not enforce server-side authorization. This can be used to recover saved credentials for protected infrastructure.

### 22. CVE-2026-88253｜Unisoc (Shanghai) Technologies Co., Ltd. / Android
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T08:17:41.320)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00521 / percentile=0.458
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T08:17:41.320 / 2026-12-03T08:17:41.320
- **官方描述（原文）**：Memory Corruption when processing a malformed JPEG image due to a missing bounds check.

### 23. CVE-2026-87904｜Veeam / Backup and Replication
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T19:17:35.863)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T19:17:35.863 / 2026-12-03T21:43:56.947
- **官方描述（原文）**：A missing authorization check in the SSH file transfer interface of Veeam Backup & Replication allows an authenticated user with the Backup Operator role to make the backup service connect over SSH to an attacker-chosen host using a stored credential and write the retrieved file to an arbitrary path on the backup server. Because the write is performed by the backup service running as LocalSystem, this can be leveraged to execute arbitrary code as SYSTEM.

### 24. CVE-2026-77308｜in-toto / witness
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T00:19:19.330)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T00:19:19.330 / 2026-12-04T00:19:19.330
- **官方描述（原文）**：Witness is a pluggable framework for software supply chain risk management. Prior to version 0.11.0, the witness CLI auto-loads .witness.yaml from the current working directory on every invocation (default config path at options/root.go:29, loaded by initConfig at cmd/config.go:46). In CI/CD pipelines that check out untrusted Pull Requests, an attacker can include a .witness.yaml that redirects attestation uploads to an attacker-controlled server with sensitive variable filtering disabled, exfiltrating all CI environment variables including secrets. This issue has been patched in version 0.11.0.

### 25. CVE-2026-77291｜JanssenProject / jans
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:18.260)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:18.260 / 2026-12-03T17:18:13.243
- **官方描述（原文）**：The Janssen Project is an open-source identity and access management (IAM) platform. Prior to version 2.2.0, there is a reflected XSS vulnerability (JavaScript context) in EndSessionUtils. This issue has been patched in version 2.2.0.

### 26. CVE-2026-75119｜IBM / iDb2 Mirror for i
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T02:18:55.240)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00563 / percentile=0.48275
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T02:18:55.240 / 2026-12-03T15:17:15.763
- **官方描述（原文）**：IBM iDb2 Mirror for i 7.4, 7.5, and 7.6 could allow a remote attacker to execute arbitrary CL commands due to improper authorization using user-supplied input.

### 27. CVE-2026-60051｜MB connect line / mbNET/mbNET.rokey
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T08:17:40.670)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00616 / percentile=0.50981
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T08:17:40.670 / 2026-12-03T08:17:40.670
- **官方描述（原文）**：An unauthenticated remote attacker can use static login data for the devices MQTT service allowing changing arbitrary device configs. This can result in a total loss of confidentiality, integrity and availability.

### 28. CVE-2026-19216｜Synology / Central Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T07:17:29.120)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00886 / percentile=0.60481
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T07:17:29.120 / 2026-12-03T07:17:29.257
- **官方描述（原文）**：An improper neutralization of special elements used in an SQL command vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticated users to read or write arbitrary files and conduct denial-of-service attacks in DSM.

### 29. CVE-2026-19215｜Synology / Central Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T07:17:28.940)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00886 / percentile=0.60482
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T07:17:28.940 / 2026-12-03T07:17:29.070
- **官方描述（原文）**：An improper neutralization of special elements used in an SQL command vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticated users to read or write arbitrary files and conduct denial-of-service attacks in DSM.

### 30. CVE-2026-19214｜Synology / Central Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T07:17:28.730)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00886 / percentile=0.60481
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T07:17:28.730 / 2026-12-03T07:17:28.893
- **官方描述（原文）**：An improper neutralization of special elements used in an SQL command vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticated users to read or write arbitrary files and conduct denial-of-service attacks in DSM.

### 31. CVE-2026-18919｜Synology / Central Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T07:17:28.533)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00779 / percentile=0.57225
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T07:17:28.533 / 2026-12-03T07:17:28.687
- **官方描述（原文）**：An improper neutralization of special elements used in an SQL command vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticated users to read or write arbitrary files and conduct denial-of-service attacks in DSM.

### 32. CVE-2026-18168｜IBM / Financial Transaction Manager (FTM)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T20:17:49.257)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T20:17:49.257 / 2026-12-03T21:18:13.923
- **官方描述（原文）**：IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 through 4.0.11.1 could allow a remote attacker to execute arbitrary code due to improper neutralization of user-controlled input during JavaScript evaluation.

### 33. CVE-2026-18160｜IBM / Financial Transaction Manager (FTM)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T20:17:49.070)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T20:17:49.070 / 2026-12-03T20:17:49.227
- **官方描述（原文）**：IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 through 4.0.11.1 could allow a remote attacker to execute arbitrary code due to missing authentication for critical functions.

### 34. CVE-2026-18158｜IBM / Financial Transaction Manager (FTM)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T20:17:48.740)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T20:17:48.740 / 2026-12-03T21:18:13.770
- **官方描述（原文）**：IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 through 4.0.11.1 could allow a remote attacker to execute arbitrary code due to deserialization of untrusted data.

### 35. CVE-2026-18155｜IBM / Financial Transaction Manager (FTM)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T20:17:48.553)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T20:17:48.553 / 2026-12-03T20:17:48.703
- **官方描述（原文）**：IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 through 4.0.11.1 and could allow a remote attacker to execute arbitrary code due to deserialization of untrusted data.

### 36. CVE-2026-144500｜esa / asn1scc
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T00:19:17.710)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T00:19:17.710 / 2026-12-04T00:19:17.857
- **官方描述（原文）**：ASN1SCC before 4.7.0.1 contains a buffer overflow vulnerability in Xer_DecodePrimitiveElement() in asn1crt/asn1crt_encoding_xer.c, the XER runtime that the compiler emits alongside generated C decoders, which copies the text content of an XML element into the caller's buffer until the next '<' without any length limit. The runtime decodes INTEGER, REAL, BOOLEAN, ENUMERATED, NULL, OCTET STRING, BIT STRING and OBJECT IDENTIFIER values through fixed stack buffers of 256 to 2048 bytes, and character strings directly into the decoded value. Attackers who supply crafted XER input to an application using decoders generated with -XER by an affected version can overflow these buffers with overlong element content, crashing the decoder or potentially executing code. Decoders generated by affected versions remain vulnerable until they are regenerated with a fixed version and rebuilt.

### 37. CVE-2026-144499｜esa / asn1scc
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T00:19:17.523)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T00:19:17.523 / 2026-12-04T00:19:17.670
- **官方描述（原文）**：ASN1SCC before 4.7.0.1 contains an out-of-bounds write vulnerability in the SequenceOf_decode template in StgC/xer_c.stg, which generates XER decoders for SEQUENCE OF types that store each decoded element at arr[i] in a loop running until the closing tag and compare the element count with the type's maximum size only after the loop ends. Attackers who supply crafted XER input with more elements than the SIZE constraint allows to an application using decoders generated with -XER by an affected version can write attacker-controlled element values past the end of the fixed-size array, corrupting adjacent memory, crashing the decoder or potentially executing code. Decoders generated by affected versions remain vulnerable until they are regenerated with a fixed version and rebuilt.

### 38. CVE-2026-144304｜certifi / python-certifi
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T18:17:27.080)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T18:17:27.080 / 2026-12-03T18:17:27.080
- **官方描述（原文）**：Certifi is a curated collection of Root Certificates for validating the trustworthiness of SSL certificates while verifying the identity of TLS hosts. From 2019.03.09 until 2026.10.18, the certifi root certificate store included emSign root certificates with intermediates revoked after key compromise. An attacker able to intercept network traffic and present a certificate chaining through the compromised hierarchy could impersonate a trusted TLS host, exposing or altering protected communications. This issue is fixed in version 2026.10.18.

### 39. CVE-2026-143966｜Nik Neural AI Inc. / Nik Voice Ticketing AI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T14:19:13.973)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T14:19:13.973 / 2026-12-03T14:19:13.973
- **官方描述（原文）**：Nik Voice Ticketing AI before 1.2.5 contains an unrestricted file upload vulnerability that allows unauthenticated attackers to upload PHP files via the /nikvotia/v1/submit REST route. Attackers can send a PHP file as the 'audio' parameter with an audio Content-Type, bypassing disabled type checks, then request it from wp-content/uploads to execute code as the web server user.

### 40. CVE-2026-142691｜Dolibarr / Dolibarr ERP CRM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T01:17:54.457)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T01:17:54.457 / 2026-12-03T19:17:28.933
- **官方描述（原文）**：Dolibarr ERP CRM 8.0.0 through 24.0.4 contains an authentication bypass and path traversal vulnerability in htdocs/dav/fileserver.php that allows unauthenticated attackers to write arbitrary files when DAV_ALLOW_PUBLIC_DIR is enabled. Attackers can upload a file to the public directory, then MOVE or COPY it using %2e%2e segments in the Destination header to plant PHP files for remote code execution.

### 41. CVE-2026-141455｜xylus / WP Event Aggregator: Import Eventbrite events, Meetup events, social events and any iCal Events into Event Calendar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T07:17:24.770)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.0169 / percentile=0.77842
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T07:17:24.770 / 2026-12-03T07:17:25.233
- **官方描述（原文）**：The WP Event Aggregator: Import Eventbrite events, Meetup events, social events and any iCal Events into Event Calendar plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 1.9.5 via the 'atts' parameter parameter. This is due to insufficient sanitization of the atts parameter, where sanitize_text_field() and esc_attr() fail to strip the ']' character, allowing shortcode attribute breakout before do_shortcode() execution. This makes it possible for unauthenticated attackers to execute code on the server. The only authorization gate is a nonce verified via check_ajax_referer(), but that nonce is emitted to every frontend page for anonymous visitors via wp_localize_script, rendering it ineffective as an access control.

### 42. CVE-2026-139934｜Microsoft / Azure API Management (APIM)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T00:19:11.340)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T00:19:11.340 / 2026-12-04T00:19:11.473
- **官方描述（原文）**：Incorrect authorization in Azure API Management allows an unauthorized attacker to elevate privileges over a network.

### 43. CVE-2026-137837｜Zimbra / Zimbra Collaboration Suite (ZCS)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T12:18:06.233)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T12:18:06.233 / 2026-12-03T21:31:59.380
- **官方描述（原文）**：A stored cross-site scripting vulnerability in the XML sanitizer of Zimbra Collaboration Suite (ZCS) allows an unauthenticated sender to execute JavaScript through a crafted XML attachment. XHtmlDocumentHandler preserves xml-stylesheet processing instructions and attacker-controlled data URIs. When a signed-in recipient opens the attachment inline, the browser applies the embedded XSLT and generates active HTML after server-side sanitization has completed. The resulting script executes in the Zimbra origin and can read mailbox data or perform authenticated actions. ZCS 10.1.0 through 10.1.21 are affected.

### 44. CVE-2026-137836｜Zimbra / Zimbra Collaboration Suite (ZCS)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T12:18:06.113)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T12:18:06.113 / 2026-12-03T21:31:59.380
- **官方描述（原文）**：A stored cross-site scripting vulnerability in the XML sanitizer of Zimbra Collaboration Suite (ZCS) allows an unauthenticated sender to execute JavaScript through a crafted XML attachment. The SAX parser decodes character references in text nodes, and XHtmlDocumentHandler writes the resulting characters without XML escaping. An application/xml attachment can therefore become active SVG markup when Zimbra serves the sanitized content inline. A signed-in recipient who opens the attachment executes the script in the Zimbra origin, allowing mailbox data access and authenticated actions. ZCS 10.1.0 through 10.1.21 are affected. The text-node sink remains after the 10.1.20 attribute-encoding correction for CVE-2026-33370.

### 45. CVE-2026-137835｜Zimbra / Zimbra Collaboration Suite (ZCS)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T12:18:05.990)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T12:18:05.990 / 2026-12-03T21:31:59.380
- **官方描述（原文）**：A stored cross-site scripting vulnerability in the bundled Attach Mail Zimlet of Zimbra Collaboration Suite (ZCS) allows an unauthenticated sender to execute JavaScript through a crafted email From display name. When a signed-in Classic Web Client user opens the Attach Mail picker, the picker automatically lists messages from the selected folder and inserts the decoded sender name into HTML without encoding it. A delivered message in that folder can therefore execute script during list rendering, allowing access to mailbox data and authenticated actions as the recipient. ZCS 10.1.0 through 10.1.21 are affected.

### 46. CVE-2026-137834｜Zimbra / Zimbra Collaboration Suite (ZCS)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T12:18:05.853)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T12:18:05.853 / 2026-12-03T21:31:59.380
- **官方描述（原文）**：A stored cross-site scripting vulnerability in the Classic Web Client of Zimbra Collaboration Suite (ZCS) allows an unauthenticated email sender to execute JavaScript through a crafted iCalendar RESOURCE attendee address. When automatic invitation insertion and Calendar resource/GAL support are enabled, Classic retains the decoded address and inserts it without HTML encoding into the Resources row of the read-only appointment view. The payload executes when the signed-in recipient opens the event, allowing access to mailbox data and authenticated actions as that user. ZCS 10.1.0 through 10.1.21 are affected.

### 47. CVE-2026-136858｜JetBrains / TeamCity
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T22:18:30.427)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.0154 / percentile=0.75748
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T22:18:30.427 / 2026-12-03T05:19:08.990
- **官方描述（原文）**：In JetBrains TeamCity before 2026.3, 2026.2.3, 2026.1.7 authentication bypass during agent registration allowed takeover of authorized build agents

### 48. CVE-2026-13660｜Synology / Central Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T07:17:23.807)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：0.00647 / percentile=0.52421
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T07:17:23.807 / 2026-12-03T07:17:24.133
- **官方描述（原文）**：A missing authorization vulnerability in Central Management System package in DSM before 3.2.0-1257 allows remote authenticated users to write arbitrary files and conduct denial-of-service attacks in DSM.

### 49. CVE-2026-133343｜onlinecommunityhub.nl / ochSubscriptions extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T14:18:52.210)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T14:18:52.210 / 2026-12-03T14:18:52.210
- **官方描述（原文）**：Joomla Extension - onlinecommunityhub.nl - Unauthenticated SQL injection in products and categories views in ochSubscriptions extension 1.0.0-6.1.0 - Array request parameters used for product, category and tag filters in the products and categories views were concatenated into SQL queries without casting or quoting, allowing unauthenticated visitors to inject SQL.

### 50. CVE-2026-133300｜Microsoft / Azure Center for SAP Solutions
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T00:19:11.157)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T00:19:11.157 / 2026-12-04T00:19:11.307
- **官方描述（原文）**：Incorrect authorization in Azure Center for SAP Solutions allows an unauthorized attacker to execute code over a network.

### 51. CVE-2026-13136｜Synology / Synology MailPlus Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T02:18:53.950)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.01637 / percentile=0.77142
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T02:18:53.950 / 2026-12-03T02:18:54.060
- **官方描述（原文）**：An incorrect authorization in the remote service of Synology MailPlus Server before 4.0.1-21663 and 4.0.1-31663 allows remote attackers to read or write arbitrary files and conduct denial-of-service attacks in DSM.

### 52. CVE-2026-125618｜IBM / Aspera HTTP Gateway
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T04:18:08.107)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00718 / percentile=0.55199
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T04:18:08.107 / 2026-12-03T16:17:55.147
- **官方描述（原文）**：IBM Aspera HTTP Gateway 1.4.1 through 2.3.5 could allow an unauthenticated user to execute arbitrary commands with elevated privileges on the system due to improper validation of user supplied input.

### 53. CVE-2026-121835｜IBM / AIX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T02:18:51.277)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01944 / percentile=0.80861
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T02:18:51.277 / 2026-12-03T19:17:17.157
- **官方描述（原文）**：IBM AIX 7.2, and 7.3 and VIOS 4.1 could allow a remote attacker to execute arbitrary commands due to improper neutralization of special elements used in an OS command.

### 54. CVE-2026-119356｜IBM / Concert
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T03:18:40.310)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00328 / percentile=0.27981
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T03:18:40.310 / 2026-12-03T21:05:29.873
- **官方描述（原文）**：IBM Concert 1.0 through 3.0.1.1 could allow a remote attacker to bypass security restrictions due to improper verification of token signatures.

### 55. CVE-2026-119106｜IBM / AIX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T02:18:50.697)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01035 / percentile=0.64938
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T02:18:50.697 / 2026-12-03T02:18:50.807
- **官方描述（原文）**：IBM AIX 7.2, and 7.3 and VIOS 4.1 could allow a remote attacker to execute arbitrary code due to a heap-based buffer overflow.

### 56. CVE-2026-118743｜Microsoft / Microsoft Copilot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-04T00:19:10.760)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T00:19:10.760 / 2026-12-04T00:19:10.923
- **官方描述（原文）**：Server-side request forgery in Microsoft Copilot allows an authorized attacker to elevate privileges over a network.

### 57. CVE-2026-115689｜Apache Software Foundation / Apache Camel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T12:18:01.280)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T12:18:01.280 / 2026-12-03T12:18:01.397
- **官方描述（原文）**：Improper Authentication vulnerability in Apache Camel Netty HTTP component. This issue affects Apache Camel: from 4.0.0 before 4.18.6, from 4.19.0 before 4.22.3, from 4.23.0 before 4.24.0. In Apache Camel camel-netty-http, when NettyHttpSecurityConfiguration is configured on the component, endpoints created by the component shared the same configuration instance. When an endpoint URI specified securityConfiguration.* options (such as disabling authentication for a public route), the component's shared security configuration object was mutated in place. As a result, other routes sharing the component's security configuration could have their authentication disabled or altered, allowing unauthorized callers to access protected endpoints without credentials. Upgrade to Apache Camel 4.24.0, which fixes the issue. Users on the 4.22.x LTS release stream should upgrade to 4.22.3. Users on the 4.18.x LTS release stream should upgrade to 4.18.6.

### 58. CVE-2026-115555｜IBM / Langflow OSS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T03:18:39.747)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00772 / percentile=0.57029
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T03:18:39.747 / 2026-12-03T15:16:55.290
- **官方描述（原文）**：IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote authenticated attacker to execute arbitrary code due to improper control of code generation during the import of arbitrary Python modules.

### 59. CVE-2026-115550｜IBM / Langflow OSS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T03:18:39.603)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00819 / percentile=0.58508
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T03:18:39.603 / 2026-12-03T20:17:32.593
- **官方描述（原文）**：IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of special elements used in code ('code injection') related to an in-process sandbox escape via AST filter bypass.

### 60. CVE-2026-108183｜IBM / i
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T21:17:52.920)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T21:17:52.920 / 2026-12-03T21:17:53.077
- **官方描述（原文）**：IBM i 7.3, 7.4, 7.5, and 7.6 could allow an unauthenticated remote attacker to execute arbitrary commands in Advanced Job Scheduler for i. By sending specially crafted network requests to the service, a bad actor could exploit this vulnerability to execute arbitrary operating system commands.

### 61. CVE-2026-108145｜Veeam / Backup and Replication
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T19:17:16.027)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T19:17:16.027 / 2026-12-03T21:43:56.947
- **官方描述（原文）**：A vulnerability in Veeam Backup & Replication allows an authenticated user with the Backup Operator role to execute arbitrary commands on the backup server with the privileges of the Veeam Backup Service, which is SYSTEM on Windows-based servers. The job management interface of the backup service lets this role modify backup job options, including the pre-job script command, even though the role is not permitted to edit jobs. The user can then start the job to run the injected command.

### 62. CVE-2026-108144｜Veeam / Backup and Replication
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T19:17:15.907)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T19:17:15.907 / 2026-12-03T21:43:56.947
- **官方描述（原文）**：A vulnerability in Veeam Backup & Replication allows an unauthenticated remote attacker to obtain Backup Administrator privileges on a Windows-based backup server while an Enterprise Manager registration is pending. The Enterprise Manager certificate update service is reachable without authentication and trusts a certificate thumbprint supplied by the caller instead of deriving it from the certificate data. An attacker can therefore register their own certificate as the Enterprise Manager signing key and request access tokens on its behalf.

### 63. CVE-2026-107670｜Veeam / ONE
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T19:17:15.330)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T19:17:15.330 / 2026-12-03T21:43:56.947
- **官方描述（原文）**：A vulnerability allowing a low-privileged local user to execute arbitrary commands with the privileges of the Veeam ONE Data Collection Service account.

### 64. CVE-2026-107668｜Veeam / ONE
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T19:17:15.110)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T19:17:15.110 / 2026-12-03T21:43:56.947
- **官方描述（原文）**：A vulnerability allowing a low-privileged local user to write arbitrary files on the Veeam ONE server with the privileges of the Veeam ONE Analytics Service, which can be leveraged to escalate privileges.

### 65. CVE-2026-105479｜Veeam / Backup and Replication
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T19:17:13.750)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T19:17:13.750 / 2026-12-03T21:43:56.947
- **官方描述（原文）**：A vulnerability in the Veeam Updater component of Veeam Backup & Replication on Linux-based backup servers and the Veeam Software Appliance allows an attacker who holds an Updater token to execute arbitrary commands as root. Files inside an uploaded update bundle are processed before the bundle signature is validated.

### 66. CVE-2025-15660｜Synology / Synology MailPlus Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T02:18:49.883)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：0.00811 / percentile=0.5824
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T02:18:49.883 / 2026-12-03T02:18:50.023
- **官方描述（原文）**：A use of cryptographically weak pseudo-random number generator (PRNG) in the redis of Synology MailPlus Server before 4.0.0-21657 and 4.0.0-31657 allows adjacent attackers to read or write arbitrary files and conduct denial-of-service attacks in DSM.

### 67. CVE-2026-77416｜JanssenProject / jans
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:18.693)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:18.693 / 2026-12-03T17:18:13.413
- **官方描述（原文）**：The Janssen Project is an open-source identity and access management (IAM) platform. Prior to version 2.3.0, RegisterParamsValidator.validateRedirectUris() validates a client-supplied sector_identifier_uri by checking only that its URI scheme equals "https" -- there is no host/IP validation. The server then makes a direct outbound GET request to this attacker-supplied URL. Notably, even the scheme check does not gate the request: there is no continue/return after "valid = false" is set, so the outbound request fires regardless of scheme. An attacker able to reach the Dynamic Client Registration endpoint can direct the auth server to make requests to arbitrary internal hosts (cloud metadata endpoints, internal admin APIs, unauthenticated internal services). This issue has been patched in version 2.3.0.

### 68. CVE-2026-144406｜intlify / vue-i18n
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T20:17:47.600)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.4 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T20:17:47.600 / 2026-12-03T21:18:12.363
- **官方描述（原文）**：Vue I18n is the internationalization plugin for Vue.js. In versions 9.14.5 and 10.0.8, and from 11.1.10 until 11.4.22 and 12.0.0-alpha.4 until 12.0.0-alpha.13, sanitizeTranslatedHtml() in packages/shared/src/sanitize.ts does not track the HTML element stack when escapeParameter is enabled. During SSR, an attacker-controlled translation can leave HTML, SVG, or MathML elements open, or close elements outside the translation, causing later page markup to be parsed in the attacker-selected context. Script execution requires a later inline script whose text contains attacker-controlled data and no intervening element that leaves SVG parsing; character-reference decoding can then let the data terminate a JavaScript string and execute in the application origin. Otherwise, the manipulated parser state can hide the page, capture later form controls, or absorb subsequent content. Client-only fragment rendering is not affected. This issue is fixed in versions 11.4.22 and 12.0.0-alpha.13.

### 69. CVE-2026-144291｜isaacs / node-glob
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T17:18:11.640)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T17:18:11.640 / 2026-12-03T21:18:09.103
- **官方描述（原文）**：Glob matches files using patterns the shell uses. Prior to 14.0.6, the glob ignore option composes absolute ignore patterns by inserting an escaped root/cwd path into a new glob string in src/ignore.ts, but the escape operation does not preserve braces as literal characters. When an affected application uses an absolute ignore rule and processes a brace-containing root/cwd path, the path is brace-expanded during re-parsing, the ignore matcher no longer matches the real literal path, and files intended to be excluded can be returned to the caller. This issue is fixed in version 14.0.6.

### 70. CVE-2026-144252｜rabbitmq / rabbitmq-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:12.870)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:12.870 / 2026-12-03T21:18:07.717
- **官方描述（原文）**：RabbitMQ rabbitmq-server 3.13.0 before 3.13.19, 4.0.0 before 4.0.24, 4.1.0 before 4.1.15, 4.2.0 before 4.2.10, and 4.3.0 before 4.3.5 returns unredacted dynamic shovel definitions from the per-shovel management HTTP API while authorizing reads with only the monitoring tag. An authenticated monitoring user with vhost access can request GET /api/shovels/vhost/{vhost}/{name} to obtain cleartext src-uri and dest-uri credentials for the shovel's source and destination brokers.

### 71. CVE-2026-144248｜rabbitmq / rabbitmq-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:12.127)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:12.127 / 2026-12-03T21:18:07.453
- **官方描述（原文）**：RabbitMQ Server 3.13.x before 3.13.20, 4.0.x before 4.0.25, 4.1.x before 4.1.16, 4.2.x before 4.2.11, and 4.3.x before 4.3.6 contains an insufficient session expiration vulnerability in the STOMP adapter, which does not terminate an authenticated consumer when the OAuth JWT used for CONNECT expires. Clients that subscribe while the token is valid continue receiving MESSAGE frames after expiry, exposing queue message payloads beyond the intended credential lifetime.

### 72. CVE-2026-144246｜rabbitmq / rabbitmq-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:11.770)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:11.770 / 2026-12-03T17:18:10.927
- **官方描述（原文）**：RabbitMQ 4.1.0 before 4.1.17, 4.2.0 before 4.2.12, and 4.3.0 before 4.3.7 does not enforce the 255-byte shortstr key limit when converting nested maps in AMQP 1.0 application properties to AMQP 0.9.1 field tables, causing a content_properties_shortstr_overflow that tears down consumer connections. A user with only write permission on a shared exchange can publish such a message, repeatedly disconnecting AMQP 0.9.1 consumers of bound queues and causing unbounded broker log growth.

### 73. CVE-2026-144240｜rabbitmq / rabbitmq-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:11.040)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.7 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:11.040 / 2026-12-03T21:18:07.227
- **官方描述（原文）**：The amqp10_client Erlang AMQP 1.0 client library 3.13.0 before 3.13.21, 4.1.0 before 4.1.17, 4.2.0 before 4.2.12, and 4.3.0 before 4.3.7 fails to redact SASL credentials because amqp10_client_connection:format_status/1 only matches {plain, User, Pwd}, not the stored {plaintext, Bin} or {encrypted, Bin} shape. Attackers with access to crash dumps or sys:get_status output can recover broker passwords when no obfuscation secret is configured, which is the library default.

### 74. CVE-2026-143970｜tt-rss / Tiny Tiny RSS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T14:19:14.613)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T14:19:14.613 / 2026-12-03T17:18:09.587
- **官方描述（原文）**：Tiny Tiny RSS before commit ca8a496 contains an incorrect authorization vulnerability in Handler_Public::rss() that validates share keys without checking the stored is_cat value. Unauthenticated attackers holding a single-feed share URL can replay the key with is_cat=1 to export the owner's matching category, including private unshared feeds.

### 75. CVE-2026-143969｜CodeWithCJ / SparkyFitness
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T14:19:14.447)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T14:19:14.447 / 2026-12-03T16:18:05.703
- **官方描述（原文）**：SparkyFitness before 1.12.0 contains a mass assignment vulnerability that allows authenticated users to modify mfaTotpEnabled, mfaEmailEnabled and lastLoginAt fields through the POST /api/auth/update-user endpoint. Attackers can set MFA flags without enrolling a TOTP secret or verifying email, misrepresenting their account's MFA state in the mfa-factors endpoint and admin views.

### 76. CVE-2026-143958｜SigNoz / signoz-mcp-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T12:18:07.997)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T12:18:07.997 / 2026-12-03T21:18:05.310
- **官方描述（原文）**：SigNoz signoz-mcp-server before 0.18.0 contains a server-side request forgery vulnerability that allows unauthenticated attackers to choose the backend origin via the X-SigNoz-URL header or signoz_url form field. Attackers can send requests to /mcp with any SIGNOZ-API-KEY value when no instance URL allowlist is set, probing internal hosts and ports through returned HTTP status codes.

### 77. CVE-2026-143869｜OpenBMB / Internet of Agents
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T20:17:44.557)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T20:17:44.557 / 2026-12-03T21:18:04.483
- **官方描述（原文）**：A weakness has been identified in OpenBMB Internet of Agents up to 9d78e88e47160eb42ee1ee8538c05e1c2c47877a. Impacted is the function websocket_chatlist of the file im_server/app.py of the component Frontend WebSocket Handler. Executing a manipulation can lead to missing authentication. The attack may be performed from remote. The exploit has been made available to the public and could be used for attacks. This product utilizes a rolling release system for continuous delivery, and as such, version information for affected or updated releases is not disclosed. The project was informed of the problem early through an issue report but has not responded yet.

### 78. CVE-2026-143861｜Deloitte / Digital-T-Suite Enterprise Tax Platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T19:17:29.293)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T19:17:29.293 / 2026-12-03T21:18:03.987
- **官方描述（原文）**：A vulnerability has been found in Deloitte Digital-T-Suite Enterprise Tax Platform up to 20261025. Affected by this vulnerability is an unknown functionality of the file /utility/eureka/apps. The manipulation leads to missing authentication. The attack may be initiated remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 79. CVE-2026-143826｜未確認 / NocoBase
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:05.400)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:05.400 / 2026-12-03T21:18:01.960
- **官方描述（原文）**：A security flaw has been discovered in NocoBase up to 2.3.0-beta.29. This affects an unknown function of the file ws-server.ts of the component WebSocket Gateway. Performing a manipulation results in uncaught exception. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks. The patch is named d80a2fb151a87fec54d5b5a14d31a950619d8bae. It is recommended to apply a patch to fix this issue.

### 80. CVE-2026-143814｜Jinher / OA
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T14:19:11.720)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T14:19:11.720 / 2026-12-03T17:18:07.103
- **官方描述（原文）**：A vulnerability was identified in Jinher OA 1.0. Affected by this issue is the function GetTypeNameByID of the file LeaveTypeEdit.aspx of the component Dossier Handler. Such manipulation of the argument ID leads to sql injection. The attack can be executed remotely. The exploit is publicly available and might be used.

### 81. CVE-2026-143812｜NANO Security / NANO Antivirus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T14:19:11.123)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.2 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T14:19:11.123 / 2026-12-03T21:18:01.347
- **官方描述（原文）**：A vulnerability was found in NANO Security NANO Antivirus 1.0.358.510. Affected is an unknown function in the library nanokrn64.sys. The manipulation results in null pointer dereference. The attack must be initiated from a local position. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 82. CVE-2026-143811｜未確認 / Survey Project
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T13:17:07.600)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T13:17:07.600 / 2026-12-03T15:17:12.997
- **官方描述（原文）**：A vulnerability has been found in Survey Project up to 2.5. This impacts the function ProcessRequest of the file connectors/ashx/filemanager.ashx of the component Filemanager. The manipulation of the argument mode leads to unrestricted upload. The attack may be initiated remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 83. CVE-2026-143810｜Icereed / paperless-gpt
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T13:17:07.383)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T13:17:07.383 / 2026-12-03T16:18:04.420
- **官方描述（原文）**：A security vulnerability has been detected in Icereed paperless-gpt up to 0.31.0. The affected element is the function renderOCRPromptOverride of the file ocr_prompt.go. Such manipulation leads to improper neutralization of special elements used in a template engine. It is possible to launch the attack remotely. The exploit has been disclosed publicly and may be used. The project was informed of the problem early through an issue report but has not responded yet.

### 84. CVE-2026-143808｜agent0ai / agent-zero
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T12:18:07.343)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T12:18:07.343 / 2026-12-03T21:18:01.050
- **官方描述（原文）**：A weakness has been identified in agent0ai agent-zero up to 2.16. Impacted is an unknown function of the component API Authentication Middleware. This manipulation causes missing authentication. It is possible to initiate the attack remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 85. CVE-2026-142777｜Softdeluxe / Free Download Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T02:18:54.703)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.8 (MEDIUM)
- **EPSS**：0.00248 / percentile=0.172
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T02:18:54.703 / 2026-12-03T15:17:12.793
- **官方描述（原文）**：Free Download Manager for Windows through 6.26.2.6190 contains a Mark-of-the-Web bypass vulnerability that allows attackers to evade Windows security warnings by omitting the Zone.Identifier stream on downloads. Attackers can lure users into downloading malicious scripts, executables, or macro-enabled Office documents that run without SmartScreen checks, open-file warnings, or Protected View.

### 86. CVE-2026-142707｜TRENDnet / TEW-821DAP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T08:17:36.377)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00539 / percentile=0.46872
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T08:17:36.377 / 2026-12-03T15:17:12.510
- **官方描述（原文）**：A vulnerability was detected in TRENDnet TEW-821DAP 1.12B01. Impacted is the function wlan_profile of the file /www/cgi/ssi of the component EAP JSON-RPC API. Performing a manipulation of the argument bssid results in uninitialized resource. The attack may be initiated remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 87. CVE-2026-142706｜TRENDnet / TEW-821DAP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T07:17:27.370)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00693 / percentile=0.54306
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T07:17:27.370 / 2026-12-03T16:18:03.280
- **官方描述（原文）**：A security vulnerability has been detected in TRENDnet TEW-821DAP 1.12B01. This issue affects the function eap_process_request of the file /www/cgi/ssi of the component EAP JSON-RPC Management API. Such manipulation leads to missing authentication. The attack can be launched remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 88. CVE-2026-142696｜未確認 / Textpattern CMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T06:17:59.400)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00328 / percentile=0.27901
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T06:17:59.400 / 2026-12-03T16:18:02.883
- **官方描述（原文）**：A vulnerability was determined in Textpattern CMS up to 4.9.1. Affected by this vulnerability is the function file_download of the file textpattern/vendors/Textpattern/Tag/Syntax/File.php of the component File Download Tag. Executing a manipulation of the argument sort can lead to sql injection. The attack may be performed from remote. The exploit has been publicly disclosed and may be utilized. Upgrading to version 4.9.2 addresses this issue. It is suggested to upgrade the affected component.

### 89. CVE-2026-142694｜kurtmckee / feedparser
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T01:17:54.957)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：0.00333 / percentile=0.28532
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T01:17:54.957 / 2026-12-03T15:17:12.237
- **官方描述（原文）**：feedparser through 6.0.14 contains a cross-site scripting vulnerability in HTMLSanitizer.unknown_starttag() that allows javascript: URIs to bypass sanitization because scheme checks apply only to href attributes. Attackers controlling a consumed feed can embed javascript: URIs in SVG xlink:href or form action attributes to execute script in the rendering application's origin.

### 90. CVE-2026-142690｜mage-ai / Mage AI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T06:17:58.953)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T06:17:58.953 / 2026-12-03T20:17:43.737
- **官方描述（原文）**：A vulnerability was detected in mage-ai Mage AI up to 0.9.81. The impacted element is the function create of the file mage_ai/api/resources/ProjectResource.py of the component Project Creation API. The manipulation of the argument repo_path results in path traversal. The attack may be launched remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 91. CVE-2026-142595｜Automattic / mongoose
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T22:18:36.720)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：0.00562 / percentile=0.482
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T22:18:36.720 / 2026-12-03T17:18:04.753
- **官方描述（原文）**：Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment. From 6.0.0 until 6.13.13, 7.8.14, 8.24.10, and 9.12.2, Mongoose's sanitizeFilter rejects only a small named set of top-level operators and does not recursively inspect undocumented operators such as $_internalSchemaXor and $_internalSchemaCond. Applications that pass attacker-controlled filter keys to queries while relying on sanitizeFilter can therefore accept nested selectors such as $ne or $regex, allowing authentication bypass, disclosure of protected values through boolean queries, or unintended updates and deletions. Applications that construct filters from individual primitive values are not affected by this bypass. This issue is fixed in versions 6.13.13, 7.8.14, 8.24.10, and 9.12.2.

### 92. CVE-2026-142526｜livealvi / Car-Rental-Service-Php-Project
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T02:18:54.303)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00395 / percentile=0.35817
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T02:18:54.303 / 2026-12-03T16:18:01.683
- **官方描述（原文）**：A flaw has been found in livealvi Car-Rental-Service-Php-Project up to 4748996172b6546e5e6922b40c64538dff04255a. This vulnerability affects unknown code of the file Controller/AdminController/add_car_handler.php. This manipulation of the argument img_file causes unrestricted upload. It is possible to initiate the attack remotely. The exploit has been published and may be used. This product is using a rolling release to provide continious delivery. Therefore, no version details for affected nor updated releases are available. The vendor was contacted early about this disclosure but did not respond in any way.

### 93. CVE-2026-142476｜Webkul / Bagisto
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T01:17:53.707)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00551 / percentile=0.47548
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T01:17:53.707 / 2026-12-03T16:18:01.460
- **官方描述（原文）**：A vulnerability has been found in Webkul Bagisto up to 2.4.10. The impacted element is the function prepareForCart of the file packages/Webkul/Product/src/Type/Simple.php of the component Shop Cart. Such manipulation leads to unrestricted upload. The attack may be performed from remote. The exploit has been disclosed to the public and may be used. Upgrading to version 2.4.11 is sufficient to resolve this issue. It is advisable to upgrade the affected component.

### 94. CVE-2026-142474｜Shenzhen Hugsun Technology / HS86Pro14
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T00:18:07.003)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00221 / percentile=0.13597
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T00:18:07.003 / 2026-12-03T19:17:27.503
- **官方描述（原文）**：A vulnerability was found in Shenzhen Hugsun Technology HS86Pro14 E1010.667.FE. Affected by this issue is some unknown functionality of the file FotaUpdate.apk of the component FOTA OTA Update Client. Performing a manipulation results in download of code without integrity check. The attack can be initiated remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 95. CVE-2026-142473｜Shenzhen Hugsun Technology / HS86Pro14
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T00:18:06.800)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00346 / percentile=0.30217
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T00:18:06.800 / 2026-12-03T15:17:10.787
- **官方描述（原文）**：A vulnerability has been found in Shenzhen Hugsun Technology HS86Pro14 E1010.667.FE. Affected by this vulnerability is the function HttpUtils of the file FactoryTest.apk of the component com.francis.frank.factorytest. Such manipulation leads to hard-coded credentials. It is possible to launch the attack remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 96. CVE-2026-142472｜Shenzhen Hugsun Technology / OTT OTA Management Platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T23:18:39.910)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00544 / percentile=0.47142
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T23:18:39.910 / 2026-12-03T15:17:10.617
- **官方描述（原文）**：A vulnerability was detected in Shenzhen Hugsun Technology OTT OTA Management Platform 2026.11. This impacts an unknown function of the file /api/v1/admin/device-model-options of the component Administrative REST API. The manipulation results in missing authentication. The attack may be performed from remote. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 97. CVE-2026-144255｜rabbitmq / rabbitmq-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:13.650)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:13.650 / 2026-12-03T17:18:11.470
- **官方描述（原文）**：RabbitMQ 3.13.x before 3.13.20, 4.0.x before 4.0.25, 4.1.x before 4.1.16, 4.2.x before 4.2.10, and 4.3.x before 4.3.5 crash in the x-consistent-hash exchange when the exchange has two or more buckets and the hash-header value is an empty AMQP field array. An authenticated attacker with write access can publish a persistent message with an empty array header that dead-letters through the exchange, repeatedly crashing the victim classic queue process until its supervisor exhausts restart attempts.

### 98. CVE-2026-144250｜rabbitmq / rabbitmq-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:12.503)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:12.503 / 2026-12-03T17:18:11.103
- **官方描述（原文）**：RabbitMQ Server 3.13.x before 3.13.20, 4.0.x before 4.0.25, 4.1.x before 4.1.16, 4.2.x before 4.2.11, and 4.3.x before 4.3.6 contains an information disclosure vulnerability in the Stream management plugin, whose consumers endpoint checks vhost existence before enforcing vhost-level authorization. Authenticated management users without permissions on a vhost can request GET /api/stream/consumers/:vhost and compare 200 versus 404 responses to enumerate other tenants' vhost names.

### 99. CVE-2026-144238｜rabbitmq / rabbitmq-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:10.627)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:10.627 / 2026-12-03T17:18:10.587
- **官方描述（原文）**：RabbitMQ rabbitmq-server 4.2.0 before 4.2.13, 4.3.0 before 4.3.8, and 4.4.0 before 4.4.1 contains an insufficient session expiration flaw: when rabbitmq_auth_backend_cache wraps rabbit_auth_backend_oauth2, a previously accepted JWT stays valid past its exp time until the cache TTL elapses. A holder of the expired token can issue new management HTTP requests in that window using its former permissions, such as reading queue messages or creating administrator users.

### 100. CVE-2026-143864｜InfiniFlow / RAGFlow
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T19:17:30.063)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T19:17:30.063 / 2026-12-03T21:18:04.240
- **官方描述（原文）**：A vulnerability was identified in InfiniFlow RAGFlow up to 1.0.0. This vulnerability affects the function ResolveTemplateJinja of the file internal/agent/runtime/template_jinja.go of the component Canvas StringTransform Handler. Such manipulation of the argument script leads to improper neutralization of special elements used in a template engine. The attack can be executed remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 101. CVE-2026-143857｜kekingcn / kkFileView
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T18:17:22.920)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T18:17:22.920 / 2026-12-03T21:18:03.480
- **官方描述（原文）**：A weakness has been identified in kekingcn kkFileView up to 5.0.2. The impacted element is the function urlEncoderencode of the file WebUtils.java of the component Online Preview. This manipulation of the argument url causes cross site scripting. It is possible to initiate the attack remotely. The exploit has been made available to the public and could be used for attacks. Upgrading to version 5.0.3 is sufficient to resolve this issue. Upgrading the affected component is advised.

### 102. CVE-2026-143828｜Ignite Realtime / Openfire
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T17:18:07.980)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T17:18:07.980 / 2026-12-03T17:18:08.267
- **官方描述（原文）**：A security vulnerability has been detected in Ignite Realtime Openfire up to 5.1.2. Affected is the function processAuthorizationAnswer of the file xmppserver/src/main/java/org/jivesoftware/openfire/pubsub/PubSubEngine.java. The manipulation leads to missing authorization. The attack can be initiated remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 103. CVE-2026-143824｜krayin / laravel-crm
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T16:18:04.650)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T16:18:04.650 / 2026-12-03T17:18:07.507
- **官方描述（原文）**：A vulnerability was determined in krayin laravel-crm up to 2.2.8. The affected element is an unknown function of the file packages/Webkul/Admin/src/Resources/views/mail/view.blade.php of the component Mail Handler. This manipulation causes cross site scripting. The attack is possible to be carried out remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### 104. CVE-2026-142711｜YouPin898 / UURent
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T09:18:28.253)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.00235 / percentile=0.15533
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T09:18:28.253 / 2026-12-03T15:17:12.650
- **官方描述（原文）**：A vulnerability was determined in YouPin898 UURent 3.2.39.232. This impacts an unknown function in the library usafe.sys of the component Minifilter Driver. This manipulation causes improper authentication. The attack is restricted to local execution. The exploit has been publicly disclosed and may be utilized.

### 105. CVE-2026-142697｜未確認 / Textpattern CMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T07:17:25.730)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00316 / percentile=0.26526
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T07:17:25.730 / 2026-12-03T15:17:12.367
- **官方描述（原文）**：A vulnerability was identified in Textpattern CMS up to 4.9.1. Affected by this issue is the function check_url_title of the file textpattern/include/txp_article.php of the component Article Editor. The manipulation of the argument url_title leads to sql injection. It is possible to initiate the attack remotely. The exploit is publicly available and might be used. Upgrading to version 4.9.2 can resolve this issue. Upgrading the affected component is recommended.

### 106. CVE-2026-142689｜YunaiV / ruoyi-vue-pro
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T06:17:58.750)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T06:17:58.750 / 2026-12-03T15:17:12.080
- **官方描述（原文）**：A weakness has been identified in YunaiV ruoyi-vue-pro up to 2026.10. Impacted is the function createPointRecord of the file MemberPointRecordServiceImpl.java of the component Mall Member Point Deduction. Executing a manipulation can lead to race condition. The attack can be launched remotely. The exploit has been made available to the public and could be used for attacks. Upgrading to version 2026.11 is recommended to address this issue. This patch is called 64d68433ed77ccdde6b1652845d2d1efc1d08ca7. Upgrading the affected component is recommended.

### 107. CVE-2026-142688｜YunaiV / ruoyi-vue-pro
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T05:19:11.037)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T05:19:11.037 / 2026-12-03T16:18:02.467
- **官方描述（原文）**：A security flaw has been discovered in YunaiV ruoyi-vue-pro up to 2026.10. This issue affects the function updatePriceDecr of the file BrokerageUserMapper.java of the component Brokerage Withdrawal Handler. Performing a manipulation results in time-of-check time-of-use. The attack can be initiated remotely. The exploit has been released to the public and may be used for attacks. Upgrading to version 2026.11 is capable of addressing this issue. The patch is named 64d68433ed77ccdde6b1652845d2d1efc1d08ca7. It is suggested to upgrade the affected component.

### 108. CVE-2026-142686｜YunaiV / ruoyi-vue-pro
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T04:18:11.790)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T04:18:11.790 / 2026-12-03T20:17:43.503
- **官方描述（原文）**：A vulnerability was determined in YunaiV ruoyi-vue-pro up to 2026.10. This affects an unknown part of the file AppTradeOrderSettlementReqVO.java of the component yudao-module-trade. This manipulation of the argument Count causes improper input validation. It is possible to initiate the attack remotely. The exploit has been publicly disclosed and may be utilized. Upgrading to version 2026.11 is able to mitigate this issue. Patch name: 64d68433ed77ccdde6b1652845d2d1efc1d08ca7. You should upgrade the affected component.

### 109. CVE-2026-142608｜Automattic / mongoose
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T23:18:40.517)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 0.0 (NONE)
- **EPSS**：0.00573 / percentile=0.48793
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T23:18:40.517 / 2026-12-03T15:17:11.603
- **官方描述（原文）**：Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment. From 6.3.5 until 6.13.13, Mongoose treats a plain object with an own _bsontype property as a BSON value, allowing forged ObjectID values to replay an identifier from a preceding database command when that command has a compatible layout and buffer offset, or to store and disclose other command-buffer fragments, while forged BSONRegExp values bypass String-path filtering. Applications that pass request-derived values into ObjectId or String queries and writes can consequently read, modify, or delete documents accessed by another request under the compatible-layout condition, store and disclose fragments such as reset codes or API keys without that identifier-replay condition, or execute unintended regular-expression matches even when sanitizeFilter or common MongoDB sanitizers are enabled. This issue is fixed in version 6.13.13.

### 110. CVE-2026-142527｜OPTIMUM-LINKUP / Latest-Optimum-School-System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T02:18:54.500)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00384 / percentile=0.34608
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T02:18:54.500 / 2026-12-03T15:17:11.217
- **官方描述（原文）**：A vulnerability has been found in OPTIMUM-LINKUP Latest-Optimum-School-System 744d2a6c790e2d0435f0b46cf9e7b66c55d0b0a8/3e40ca4100caef91be158f4364e19a7d2f428b9d. This issue affects the function update of the file application/controllers/Updater.php. Such manipulation leads to unrestricted upload. It is possible to launch the attack remotely. The exploit has been disclosed to the public and may be used. This product takes the approach of rolling releases to provide continious delivery. Therefore, version details for affected and updated releases are not available. The vendor was contacted early about this disclosure but did not respond in any way.

### 111. CVE-2026-142479｜Webkul / Bagisto
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-03T01:17:53.920)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00538 / percentile=0.46824
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-03T01:17:53.920 / 2026-12-03T15:17:10.927
- **官方描述（原文）**：A vulnerability was found in Webkul Bagisto up to 2.4.10. The affected element is the function uploadSwatchImage of the file packages/Webkul/Attribute/src/Repositories/AttributeOptionRepository.php of the component Catalog Attribute Option Swatch Upload. The manipulation of the argument swatch_value results in unrestricted upload. The attack may be performed from remote. The exploit has been made public and could be used. Upgrading to version 2.4.11 is sufficient to fix this issue. The patch is identified as ba23555af3601087589a5e5f6d7573818ba88d45. It is suggested to upgrade the affected component.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-87887｜Acronis / Acronis Backup
- **Title**：Acronis Acronis Backup Incorrect Authorization Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-03 / due_date=2026-12-17
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Acronis Backup plugin for cPanel & WHM and Acronis Backup extension for Plesk contain an incorrect authorization vulnerability that allows for sensitive information disclosure.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-61500｜Rejetto / HTTP File Server (HFS)
- **Title**：Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.5532 / percentile=0.9905
- **CISA KEV**：listed=true / date_added=2026-11-30 / due_date=2026-12-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Rejetto HTTP File Server (HFS) contains a use of cryptographically weak pseudo-random number generator vulnerability that allows an unauthenticated remote attacker to recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and execute arbitrary code via the server_code configuration feature.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-123903 | P3 / 54 | VMware / VMware vCenter Server | v3.1 9.8 (CRITICAL) | 0.20709 / percentile=0.97596 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-144233 | P3 / 38 | rabbitmq / rabbitmq-server | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-144437 | WATCH / 30 | michaelrsweet / pappl | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144407 | WATCH / 30 | intlify / vue-i18n | v3.1 7.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144303 | WATCH / 30 | faye / websocket-driver-node | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144302 | WATCH / 30 | faye / websocket-driver-node | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144294 | WATCH / 30 | faye / websocket-driver-ruby | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144292 | WATCH / 30 | cure53 / DOMPurify | v4.0 7.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144254 | WATCH / 30 | rabbitmq / rabbitmq-server | v4.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-144234 | WATCH / 30 | rabbitmq / rabbitmq-server | v4.0 7.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-143935 | WATCH / 30 | Edimax / BR-6208AC | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-143882 | WATCH / 30 | Edimax / BR-6208AC | v4.0 7.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142710 | WATCH / 30 | TRENDnet / TEW-821DAP | v4.0 7.7 (HIGH) | 0.00621 / percentile=0.51242 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142708 | WATCH / 30 | TRENDnet / TEW-821DAP | v4.0 8.5 (HIGH) | 0.03277 / percentile=0.88806 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142693 | WATCH / 30 | walt.id / waltid-identity Wallet API v2 | v4.0 7.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-93648 | WATCH / 28 | Zimbra / Zimbra Collaboration Suite (ZCS) | v3.1 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-93646 | WATCH / 28 | Zimbra / Zimbra Collaboration Suite (ZCS) | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-93027 | WATCH / 28 | Veeam / Backup and Replication | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-93025 | WATCH / 28 | Veeam / Backup and Replication | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-88253 | WATCH / 28 | Unisoc (Shanghai) Technologies Co., Ltd. / Android | v3.1 9.8 (CRITICAL) | 0.00521 / percentile=0.458 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-87904 | WATCH / 28 | Veeam / Backup and Replication | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-77308 | WATCH / 28 | in-toto / witness | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-77291 | WATCH / 28 | JanssenProject / jans | v3.1 9.3 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-75119 | WATCH / 28 | IBM / iDb2 Mirror for i | v3.1 9.8 (CRITICAL) | 0.00563 / percentile=0.48275 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-60051 | WATCH / 28 | MB connect line / mbNET/mbNET.rokey | v4.0 9.3 (CRITICAL) | 0.00616 / percentile=0.50981 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-19216 | WATCH / 28 | Synology / Central Management System | v3.1 9.9 (CRITICAL) | 0.00886 / percentile=0.60481 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-19215 | WATCH / 28 | Synology / Central Management System | v3.1 9.9 (CRITICAL) | 0.00886 / percentile=0.60482 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-19214 | WATCH / 28 | Synology / Central Management System | v3.1 9.9 (CRITICAL) | 0.00886 / percentile=0.60481 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：28。
- EPSS 未確認：20；Exploitation status 未確認：10。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-04T01:37:02.511682+00:00`；Delta generated at：`2026-12-04T01:37:02.511682+00:00`。

---

## 可驗證資料來源

- **CVE-2026-87887** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-87887) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (security-advisory.acronis.com)](https://security-advisory.acronis.com/advisories/SEC-12645) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-61500** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-61500) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-61500) · [Vendor / Advisory (github.com)](https://github.com/rejetto/hfs/releases/tag/v3.2.1) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-123903** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123903) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-123903)
- **CVE-2026-144233** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144233)
- **CVE-2026-144437** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144437)
- **CVE-2026-144407** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144407)
- **CVE-2026-144303** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144303)
- **CVE-2026-144302** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144302)
- **CVE-2026-144294** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144294)
- **CVE-2026-144292** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144292)
- **CVE-2026-144254** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144254)
- **CVE-2026-144234** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144234)
- **CVE-2026-143935** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143935)
- **CVE-2026-143882** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143882)
- **CVE-2026-142710** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142710) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142710)
- **CVE-2026-142708** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142708) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142708)
- **CVE-2026-142693** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142693)
- **CVE-2026-93648** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-93648)
- **CVE-2026-93646** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-93646)
- **CVE-2026-93027** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-93027)
- **CVE-2026-93025** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-93025)
- **CVE-2026-88253** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-88253) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-88253)
- **CVE-2026-87904** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-87904)
- **CVE-2026-77308** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77308)
- **CVE-2026-77291** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77291)
- **CVE-2026-75119** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-75119) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-75119)
- **CVE-2026-60051** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-60051) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-60051)
- **CVE-2026-19216** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-19216) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-19216)
- **CVE-2026-19215** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-19215) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-19215)
- **CVE-2026-19214** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-19214) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-19214)
- **CVE-2026-18919** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18919) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-18919)
- **CVE-2026-18168** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18168)
- **CVE-2026-18160** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18160)
- **CVE-2026-18158** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18158)
- **CVE-2026-18155** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18155)
- **CVE-2026-144500** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144500)
- **CVE-2026-144499** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144499)
- **CVE-2026-144304** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144304)
- **CVE-2026-143966** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143966)
- **CVE-2026-142691** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142691)
- **CVE-2026-141455** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141455) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141455)
- **CVE-2026-139934** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139934)
- **CVE-2026-137837** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137837)
- **CVE-2026-137836** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137836)
- **CVE-2026-137835** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137835)
- **CVE-2026-137834** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137834)
- **CVE-2026-136858** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136858) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-136858)
- **CVE-2026-13660** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13660) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-13660)
- **CVE-2026-133343** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133343)
- **CVE-2026-133300** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133300)
- **CVE-2026-13136** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13136) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-13136)
- **CVE-2026-125618** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125618) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-125618)
- **CVE-2026-121835** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-121835) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-121835)
- **CVE-2026-119356** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119356) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-119356)
- **CVE-2026-119106** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119106) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-119106)
- **CVE-2026-118743** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-118743)
- **CVE-2026-115689** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115689)
- **CVE-2026-115555** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115555) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-115555)
- **CVE-2026-115550** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115550) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-115550)
- **CVE-2026-108183** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-108183)
- **CVE-2026-108145** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-108145)
- **CVE-2026-108144** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-108144)
- **CVE-2026-107670** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107670)
- **CVE-2026-107668** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107668)
- **CVE-2026-105479** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-105479)
- **CVE-2025-15660** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-15660) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2025-15660)
- **CVE-2026-77416** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77416)
- **CVE-2026-144406** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144406)
- **CVE-2026-144291** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144291)
- **CVE-2026-144252** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144252)
- **CVE-2026-144248** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144248)
- **CVE-2026-144246** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144246)
- **CVE-2026-144240** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144240)
- **CVE-2026-143970** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143970)
- **CVE-2026-143969** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143969)
- **CVE-2026-143958** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143958)
- **CVE-2026-143869** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143869)
- **CVE-2026-143861** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143861)
- **CVE-2026-143826** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143826)
- **CVE-2026-143814** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143814)
- **CVE-2026-143812** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143812)
- **CVE-2026-143811** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143811)
- **CVE-2026-143810** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143810)
- **CVE-2026-143808** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143808)
- **CVE-2026-142777** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142777) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142777)
- **CVE-2026-142707** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142707) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142707)
- **CVE-2026-142706** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142706) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142706)
- **CVE-2026-142696** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142696) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142696)
- **CVE-2026-142694** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142694) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142694)
- **CVE-2026-142690** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142690)
- **CVE-2026-142595** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142595) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142595)
- **CVE-2026-142526** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142526) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142526)
- **CVE-2026-142476** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142476) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142476)
- **CVE-2026-142474** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142474) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142474)
- **CVE-2026-142473** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142473) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142473)
- **CVE-2026-142472** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142472) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142472)
- **CVE-2026-144255** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144255)
- **CVE-2026-144250** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144250)
- **CVE-2026-144238** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144238)
- **CVE-2026-143864** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143864)
- **CVE-2026-143857** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143857)
- **CVE-2026-143828** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143828)
- **CVE-2026-143824** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143824)
- **CVE-2026-142711** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142711) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142711)
- **CVE-2026-142697** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142697) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142697)
- **CVE-2026-142689** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142689)
- **CVE-2026-142688** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142688)
- **CVE-2026-142686** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142686)
- **CVE-2026-142608** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142608) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142608)
- **CVE-2026-142527** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142527) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142527)
- **CVE-2026-142479** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142479) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142479)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
