# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**144** 筆符合目前門檻的重要變化；事件統計：NEW_CVE=140、NEW_KEV=4。
- Intelligence 候選：**30** 筆；P1 **4**、P2 **0**、P3 **2**、WATCH **24**。
- Baseline：state / generated_at=2026-12-23T06:46:38.895183+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-156441、CVE-2026-144980、CVE-2026-125615、CVE-2026-156442。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **144** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-156441｜Quantum / CatDV
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00817 / percentile=0.59096
- **CISA KEV**：listed=true / date_added=2026-12-23 / due_date=2026-12-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-21T15:38:26.247 / 2026-12-24T05:19:00.290
- **官方描述（原文）**：Quantum CatDV Server contains a missing authentication for critical function vulnerability that allows a remote unauthenticated attacker to create a user account, including an administrator account, and use the account to obtain authenticated access to the application.

### 2. CVE-2026-144980｜Six Apart / Movable Type
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00759 / percentile=0.5719
- **CISA KEV**：listed=true / date_added=2026-12-23 / due_date=2026-12-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-23T06:18:08.963 / 2026-12-24T05:18:59.607
- **官方描述（原文）**：Six Apart Movable Type contains an observable discrepancy vulnerability in its Data API that allows a remote, unauthenticated attacker to obtain sensitive information through list endpoints.

### 3. CVE-2026-125615｜Six Apart / Movable Type
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.26413 / percentile=0.98109
- **CISA KEV**：listed=true / date_added=2026-12-23 / due_date=2026-12-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-01T08:17:13.447 / 2026-12-24T05:18:56.207
- **官方描述（原文）**：Six Apart Movable Type contains an OS command injection vulnerability in mt-wizard.cgi that allows an unauthenticated remote attacker to execute arbitrary operating system commands by sending a specially crafted request.

### 4. CVE-2026-156442｜Quantum / CatDV
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：0.00457 / percentile=0.41259
- **CISA KEV**：listed=true / date_added=2026-12-23 / due_date=2026-12-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-21T15:38:27.427 / 2026-12-24T05:19:00.493
- **官方描述（原文）**：Quantum CatDV Server contains an improper neutralization of special elements used in an SQL command vulnerability that allows a highly privileged authenticated user to impact application confidentiality and integrity over the network.

### 5. CVE-2026-158539｜D-Link / DIR-823X
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T17:18:15.987)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T17:18:15.987 / 2026-12-23T17:18:16.217
- **官方描述（原文）**：A vulnerability has been found in D-Link DIR-823X 250416. This impacts an unknown function of the file /usr/sbin/goahead. Such manipulation of the argument sessionid leads to missing authentication. The attack may be launched remotely. The exploit has been disclosed to the public and may be used.

### 6. CVE-2026-14284｜keras-team / keras-team/keras
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:28.467)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:28.467 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：A vulnerability in keras-team/keras versions prior to 3.12.3 and 3.15.0 allows for arbitrary code execution when deserializing attacker-controlled configurations using keras.Model.from_config() or keras.Sequential.from_config(). Specifically, a Lambda layer configuration that omits the 'module' key is routed to a legacy deserializer, which fails to enforce safe-mode protections. This results in the execution of marshalled Python bytecode during model graph construction. The issue arises because the safe_mode parameter defaults to None, which is treated as falsy, allowing the deserialization to proceed without safeguards. Other deserialization methods, such as keras.saving.load_model() and keras.models.model_from_json(), are not affected as they establish a SafeModeScope(True).

### 7. CVE-2026-18339｜keras-team / keras-team/keras
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:45.303)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:45.303 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：A vulnerability in keras-team/keras version 3.14.1 allows an attacker to cause memory exhaustion in the KerasFileEditor by opening a maliciously crafted weights or model file. The vulnerability arises due to the file editor's unbounded memory allocation when processing untrusted files. The issue stems from the absence of decompression-ratio checks, lack of cumulative memory budget enforcement, and an integer overflow in size computation. This can lead to the allocation of gigabytes of memory from a small malicious file, potentially causing a denial-of-service (DoS) condition. This vulnerability impacts workflows that involve inspecting untrusted model files before loading them, as well as any tooling or continuous integration systems that process uploaded models.

### 8. CVE-2026-158991｜jez500 / PriceBuddy
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T18:19:27.527)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.3 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T18:19:27.527 / 2026-12-23T19:18:29.890
- **官方描述（原文）**：PriceBuddy 1.0.50 before 1.1.2 contains a server-side request forgery vulnerability in POST /api/meta-extraction that allows authenticated token holders to reach internal hosts. Attackers can submit a public URL that redirects or DNS-rebinds to loopback, internal services, or cloud metadata, reading responses via caller-supplied regex, xpath, or json scrape strategies.

### 9. CVE-2026-158943｜rohitg00 / agentmemory
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T17:18:22.620)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T17:18:22.620 / 2026-12-23T17:18:22.620
- **官方描述（原文）**：agentmemory before 0.9.18 contains an origin validation error in the viewer server that allows remote attackers to reach the authenticated REST API proxy by never validating the Host header. Attackers can lure users to a malicious page and use DNS rebinding to point a hostname at 127.0.0.1, reading the full memory store or invoking write routes via proxyToRestApi().

### 10. CVE-2026-158886｜Osmocom / libosmocore
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:55.967)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:55.967 / 2026-12-23T17:18:19.337
- **官方描述（原文）**：Osmocom libosmocore 1.13.0 through 1.14.2 contains a NULL pointer dereference vulnerability in iofd_handle_segmented_read() in src/core/osmo_io.c that passes a NULL message buffer to read callbacks. Remote unauthenticated attackers can crash osmo-bsc by sending a 3-octet IPA header declaring an oversized payload to its Abis/IP OML or RSL port.

### 11. CVE-2026-158880｜tirth8205 / code-review-graph
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:54.737)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:54.737 / 2026-12-23T17:18:18.943
- **官方描述（原文）**：code-review-graph before 2.4.0 contains a path traversal vulnerability in get_review_context() that allows attackers to read arbitrary files by supplying traversal sequences or absolute paths in changed_files. Attackers can steer the MCP tool call through instructions planted in a reviewed repository to read SSH keys, tokens and configuration files returned in source_snippets.

### 12. CVE-2026-158544｜TOTOLINK / A950RG
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T17:18:16.777)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T17:18:16.777 / 2026-12-23T18:19:23.920
- **官方描述（原文）**：A vulnerability was determined in TOTOLINK A950RG 4.1.2cu.5268_B20221104. The impacted element is the function setWiFiWdsAddConfig of the file /lib/cste_modules/wireless.so. Executing a manipulation of the argument wdsList can lead to stack-based buffer overflow. The attack may be launched remotely. The exploit has been publicly disclosed and may be utilized.

### 13. CVE-2026-158536｜TOTOLINK / N300RT
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:45.590)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:45.590 / 2026-12-23T17:18:15.767
- **官方描述（原文）**：A security vulnerability has been detected in TOTOLINK N300RT V3.4.0-B20201026.2033/V3.4.0-B20250430.1049. The affected element is the function formSiteSurveyProfile of the component Boa Web Server. The manipulation of the argument ssid0 leads to os command injection. The attack can be initiated remotely. The exploit has been disclosed publicly and may be used.

### 14. CVE-2026-158533｜TOTOLINK / N350RT
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T13:18:23.120)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T13:18:23.120 / 2026-12-23T13:18:23.357
- **官方描述（原文）**：A vulnerability was identified in TOTOLINK N350RT 9.3.5u.6466_B20250825. This vulnerability affects the function setPasswordCfg of the file cstecgi.cgi. Such manipulation of the argument admpass leads to stack-based buffer overflow. The attack may be performed from remote. The exploit is publicly available and might be used.

### 15. CVE-2026-158317｜karakeep-app / karakeep
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:48.437)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:48.437 / 2026-12-23T17:18:15.450
- **官方描述（原文）**：Karakeep is a self-hostable bookmarking app. Before 0.35.0, avatar cleanup can pass an unvalidated image value stored during email signup to the local filesystem asset store. On installations with self-registration enabled, a low-privileged user can cause deletion outside the user’s asset directory, including other users’ files and the application’s SQLite database. S3-backed installations are not affected by this filesystem traversal. Version 0.35.0 fixes the issue.

### 16. CVE-2026-156610｜SolDevelo / Worklogs - Time Tracking and Reports for Jira Data Center
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T18:19:21.877)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T18:19:21.877 / 2026-12-23T19:18:11.833
- **官方描述（原文）**：SolDevelo Worklogs 1.6.9-jira11 for Jira Data Center allows an authenticated user to request worklogs by issue ID through POST /rest/com.soldevelo.apps.worklogs/1.0/issue/worklogs without a per-issue Browse Projects authorization check. Worklogs from restricted projects may be returned, including comments and author information.

### 17. CVE-2026-15364｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:45.140)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:45.140 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK versions up to 3.10.0-rc1 are affected by a vulnerability in the GDFA symmetrization routine for word alignments. The routine rescans the entire source-length-by-target-length grid on every growth round, and performs another full grid scan during a second pass. The grid dimensions are independent integer parameters that are not validated against the actual alignment contents, allowing attackers to supply large integers and trivial alignment data to force quadratic-time iterations. This can result in seconds to minutes of CPU usage per request, potentially blocking concurrent requests and taking the service offline. The vulnerability is classified under CWE-407: Inefficient Algorithmic Complexity.

### 18. CVE-2026-15363｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:44.963)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:44.963 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in its categorized Markdown corpus reader, specifically in the blockquote and list readers. These readers perform quadratic-time operations when processing Markdown documents due to inefficient algorithmic complexity (CWE-407). For each top-level block in a document, the readers perform two full-list scans of the token list, which grows with the document size. This makes the processing time proportional to the square of the document size. A service that uses these readers to process untrusted or user-supplied Markdown can be subjected to a denial-of-service (DoS) attack, where crafted documents cause significant CPU usage, potentially taking the service offline. This vulnerability is exploitable without authentication, special configuration, or large payloads, making it a realistic threat for services handling user-generated Markdown content.

### 19. CVE-2026-14599｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:30.757)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:30.757 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：A vulnerability in the `Expression.simplify` function of the semantic module in nltk/nltk version 3.10.0-rc1 allows for uncontrolled resource consumption. The issue arises during the simplification of logic and lambda-calculus expressions by beta reduction. When the lambda body references its bound variable more than once, the argument is duplicated, leading to an exponentially large normal form. This results in exponential CPU and memory consumption, potentially causing a denial of service (DoS) by exhausting system resources. The vulnerability can be exploited via the public parse-and-simplify interface without requiring authentication or user interaction.

### 20. CVE-2026-14598｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:30.590)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:30.590 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：A vulnerability in NLTK version 3.10.0-rc1 allows for a Regular Expression Denial of Service (ReDoS) attack in the `Text.findall` token search functionality. The issue arises from the transformation of token-regex queries into regular expressions with quantified groups, which are applied multi-position over a corpus. When processing a crafted input with a long run of quantified tokens and no following match, the engine performs quadratic rescans, leading to excessive CPU consumption. This vulnerability can be exploited to cause a denial of service in applications that expose the token-regex search or concordance over user-supplied text or queries. No authentication or user interaction is required for exploitation.

### 21. CVE-2026-14597｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:30.433)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:30.433 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in the Hungarian Snowball stemmer where an uncaught index error occurs when processing an empty string. This issue arises because the Hungarian Snowball stemmer does not include an empty-string guard, unlike other Snowball languages. An attacker could exploit this vulnerability to crash an application stemming Hungarian text derived from untrusted input, where an empty token can result from tokenization. This vulnerability does not require authentication or user interaction and is considered a low-severity edge-case robustness issue.

### 22. CVE-2026-14595｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:30.280)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:30.280 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in the skip-gram generator where the number of skip-grams per window grows polynomially in the skip distance and combinatorially in the gram size. This behavior, combined with the lack of parameter bounds or validation against sequence length, allows a tiny token list with a modest gram size and skip distance to produce an excessive number of tuples, leading to CPU and memory exhaustion. This vulnerability can be exploited by passing user-influenced skip parameters or a fixed large skip distance with attacker-controlled text into the generator, resulting in a denial-of-service condition. No authentication or user interaction is required to exploit this issue.

### 23. CVE-2026-14594｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:30.127)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:30.127 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in the `Tree.un_chomsky_normal_form` method. The un-binarization process involves recursive structural comparisons for removing artificial Chomsky-normal-form nodes, leading to quadratic time complexity. This inefficiency can be exploited by an attacker supplying a small normal-form tree, causing the un-binarization pass to consume excessive CPU resources. This results in a denial of service (DoS) condition, where a worker core can be pinned for seconds or minutes depending on the input size. The vulnerability requires the application to un-binarize a parse tree or normal-form treebank entry derived from untrusted input, with no authentication or user interaction required.

### 24. CVE-2026-14593｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:29.957)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:29.957 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in its segmentation metrics, specifically in the window-difference and pk metrics. The implementation involves sliding a window across the segmentation and counting boundary symbols over the window slice, which is linear in the window size and runs once per position. With the window size proportional to half the segmentation length, the total computational complexity becomes quadratic in the segmentation length. Additionally, the per-position slice count is recomputed from scratch each time rather than being maintained incrementally, leading to inefficiency. This vulnerability can result in a denial of service, as processing large segmentations (e.g., about a megabyte) can consume significant CPU resources, potentially pinning a worker. The issue arises when these metrics are computed on segmentation output derived from untrusted text, without requiring authentication or user interaction.

### 25. CVE-2026-14591｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:29.787)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:29.787 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a divide-by-zero vulnerability in the pk segmentation metric. When the window size is not supplied, the metric calculates it by dividing the length by twice the count of the boundary symbol in the reference. If the reference contains no boundary symbol, this results in a zero divisor, causing an uncaught divide-by-zero error. This issue can lead to a denial of service when processing segmentation output derived from untrusted text. No authentication or user interaction is required to exploit this vulnerability.

### 26. CVE-2026-14590｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:29.623)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:29.623 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：In nltk/nltk version 3.10.0-rc1, the NomBank instance parser fails to validate the sentence-number, word-number, and predicate fields in corpus lines. This results in an uncaught exception when processing malformed lines, causing the parser to abort iteration over the entire corpus. This vulnerability can be exploited by providing a single malformed line in a NomBank file, leading to a denial of service. No authentication or user interaction is required to trigger this issue.

### 27. CVE-2026-14589｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:29.453)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:29.453 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：In nltk/nltk version 3.10.0-rc1, the PropBank instance parser fails to validate the sentence-number and word-number fields, as well as arguments split on a separator. This results in an uncaught exception when processing malformed corpus lines. The issue causes the entire corpus iteration to abort if a single malformed line is encountered. This vulnerability can be exploited when an application processes user-supplied or third-party data in the PropBank format, requiring no authentication or user interaction.

### 28. CVE-2026-14588｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:29.283)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:29.283 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：In NLTK version 3.10.0-rc1, the LEPOR word aligner contains two vulnerabilities. First, an uncaught error occurs when a hypothesis token appears two or more times in the reference, leading to an out-of-range error due to improper initialization of a match-flag list. Second, the aligner exhibits quadratic complexity, as it counts occurrences of each hypothesis token in the reference in a manner that scales poorly with input length. These issues can result in a denial of service (DoS) when processing untrusted hypothesis text. No authentication or user interaction is required to exploit these vulnerabilities.

### 29. CVE-2026-14579｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:29.110)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:29.110 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 is vulnerable to a Denial of Service (DoS) issue in its CoNLL and CMUdict corpus readers. These readers fail to validate the shape of a corpus line before splitting or indexing it, leading to an uncaught exception when encountering a malformed line. This exception propagates out of the standard public reader method, aborting iteration over the entire corpus. The vulnerability can be triggered by a single malformed line in a corpus file, provided the application reads user-supplied or third-party data in these formats. No authentication or user interaction is required to exploit this issue.

### 30. CVE-2026-14578｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:28.947)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:28.947 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：A vulnerability in NLTK version 3.10.0-rc1 allows a denial of service (DoS) condition in the CHILDESCorpusReader.convert_age method. The issue arises from a NULL pointer dereference caused by an uncaught NoneType dereference when the method processes malformed age strings. Specifically, the method matches input strings against a rigid pattern and immediately dereferences the match result without verifying its success. If the match fails, an uncaught attribute error is raised, leading to a crash. This vulnerability can be exploited if an application calls the helper method on attacker-controlled strings. No authentication or user interaction is required to exploit this issue. The internal corpus walk is unaffected and does not crash.

### 31. CVE-2026-14577｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:28.797)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:28.797 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：A vulnerability in the phonetic alignment function of nltk/nltk version 3.10.0-rc1 allows for a denial of service (DoS) attack. The function uses a similarity matrix with quadratic complexity relative to the input length and a recursive helper function without a depth bound. An attacker can exploit this by providing long input strings, causing excessive CPU consumption and eventually triggering an uncaught recursion error that crashes the application. This issue requires no authentication or user interaction and is classified as a secondary-severity vulnerability.

### 32. CVE-2026-14576｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:28.633)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:28.633 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in its first-order theorem provers, specifically in the `prove` method of the resolution and tableau provers. The `prove` method lacks iteration caps, clause or branch limits, and timeouts, allowing attacker-supplied formulas to drive unbounded proof searches. This results in a denial-of-service condition: the resolution prover saturates an ever-growing clause list, pinning a CPU core indefinitely, while the tableau prover either crashes with an uncaught recursion error or hangs indefinitely depending on the stack size. This vulnerability can be exploited in services that process untrusted logical input, such as natural-language-inference back-ends or semantic search systems, where a single malicious request can stall or crash the worker. No authentication or user interaction is required to exploit this issue.

### 33. CVE-2026-13263｜keras-team / keras-team/keras
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:27.993)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.0 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:27.993 / 2026-12-23T17:18:05.160
- **官方描述（原文）**：In keras-team/keras version 3.15.0, the dataset loaders `keras.datasets.imdb.load_data` and `keras.datasets.reuters.load_data` use `np.load` with `allow_pickle=True`, which can lead to arbitrary code execution when loading maliciously crafted `.npz` files. This issue arises because these loaders rely on object-dtype arrays, which are serialized as pickle blobs. While similar vulnerabilities were addressed in other dataset loaders (e.g., mnist, boston_housing, california_housing) by setting `allow_pickle=False`, this fix cannot be directly applied to imdb and reuters due to their reliance on pickled object arrays. The vulnerability is classified as Low to Moderate severity, as the default configuration includes a pinned SHA256 hash that mitigates straightforward substitution attacks. However, the exposure remains in scenarios where the hash does not protect, such as compromised upstream artifacts or downstream wrappers that bypass the hash gate.

### 34. CVE-2026-13123｜keras-team / keras-team/keras
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:27.673)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:27.673 / 2026-12-23T17:18:05.013
- **官方描述（原文）**：In keras 3.15.0, the functions keras.utils.get_file with extract=True and keras.utils.extract_archive are vulnerable to a symlink directory traversal issue. The containment check for extracted files is implemented incorrectly, allowing an attacker to craft a malicious TAR archive containing a symlink and a file path that traverses outside the intended extraction directory. This vulnerability can be exploited to write files to arbitrary locations, potentially leading to remote code execution by placing files in auto-executed locations such as Python .pth files, shell rc files, or autostart entries.

### 35. CVE-2026-12929｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:26.063)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:26.063 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in the METEOR scoring implementation. The word aligner compares every hypothesis token against every reference token, and when the hypothesis and reference share no tokens, the shrink step does not execute. This results in a nested loop running the full product of the hypothesis length and the reference length. Additionally, two subsequent stages rerun the same full scan over the leftover lists, with one stage also performing synonym lookups. This inefficient algorithmic complexity (CWE-407) allows an attacker to cause a denial of service (DoS) by submitting low-overlap text, which ties up a worker core for tens of seconds per scoring request. Repeated requests can exhaust the worker pool. No authentication or user interaction is required to exploit this vulnerability.

### 36. CVE-2026-12928｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:25.890)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:25.890 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in the NgramCounter component where memory allocation is unbounded during the training of a language model on attacker-controlled corpora. The n-gram counter stores every n-gram of every order in a nested dictionary tree without a cap on the number of entries. This allows an attacker to supply a corpus with a high number of distinct tokens, causing memory allocation proportional to the number of distinct n-grams. This can lead to memory exhaustion, triggering the out-of-memory killer and potentially taking down the worker and co-located processes on the host. The vulnerability requires no authentication or user interaction and is triggered when the model's fit method is called on the attacker-supplied corpus.

### 37. CVE-2026-12886｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:25.123)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:25.123 / 2026-12-23T17:18:04.513
- **官方描述（原文）**：NLTK version 3.10.0-rc1 is vulnerable to uncontrolled resource consumption in its ChartParser and its subclasses. When parsing a token sequence against a context-free grammar, a highly ambiguous grammar can cause the number of parses to grow exponentially with the sentence length. This results in unbounded runtime or memory exhaustion, leading to a denial of service. The vulnerability can be exploited by providing a tiny, untrusted grammar and a short sentence as input. This issue affects any endpoint that parses user-supplied sentences with user-supplied grammars, requiring no authentication, user interaction, or non-default configuration.

### 38. CVE-2026-12873｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:24.963)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:24.963 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 is vulnerable to a quadratic time and memory Denial of Service (DoS) in the `resolve_anaphora` function of the Discourse Representation Theory (DRT) module. The vulnerability arises from the function's inefficient handling of pronoun conditions and discourse referents, where each pronoun condition scans all referents and builds a candidate list, leading to time and memory usage proportional to the square of the number of referents. This allows a small structured input string to consume excessive CPU and memory resources, potentially causing out-of-memory errors or process pinning. The issue can be exploited through the public parse-and-resolve interface without requiring authentication, user interaction, or non-default configurations.

### 39. CVE-2026-12871｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:24.807)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.0 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:24.807 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：A vulnerability in the `data.retrieve` function of nltk/nltk version 3.10.0-rc1 allows an attacker to bypass the file-access sandbox and perform arbitrary file writes. The function uses the built-in `open` for output paths instead of routing writes through the library's centralized file-access sentinel. This bypass neutralizes the file-access enforcement policy, enabling the creation of arbitrary local files outside the allowed data roots. An attacker can control both the destination path and the content, potentially leading to remote code execution through planted auto-executed files.

### 40. CVE-2026-12870｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:24.640)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:24.640 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：A vulnerability in the `phrase_extraction` function of NLTK versions up to 3.10.0-rc1 allows for a denial of service (DoS) attack due to inefficient algorithmic complexity. The function extracts all consistent phrase pairs from a source and target sentence and a word alignment, with the maximum phrase length defaulting to the full sentence length. This results in a quadratic number of phrase pairs being enumerated, each storing a phrase string proportional to the sentence length, leading to cubic total work and memory usage. A modest sentence pair (a few hundred to a thousand words) can consume significant CPU time and memory, potentially causing the process to be pinned or terminated due to out-of-memory conditions. This vulnerability requires no authentication, user interaction, or non-default configuration to exploit.

### 41. CVE-2026-12861｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:23.990)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:23.990 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：In NLTK version 3.10.0-rc1, the `everygrams` utility in the `nltk.util` module is vulnerable to a denial of service due to improper validation of the default `max_len` parameter. By default, the `max_len` parameter expands to the full sequence length, causing the utility to generate all n-grams of every length up to the input length. Materializing the output results in memory allocation proportional to the cube of the input length. A small input of a few thousand tokens can exhaust system memory, leading to a denial of service. This vulnerability can be triggered without authentication, user interaction, or non-default configuration.

### 42. CVE-2026-12840｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:23.827)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:23.827 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 is vulnerable to a denial-of-service (DoS) attack due to inefficient algorithmic complexity in its semantic model evaluation. The evaluate method processes logic formulas with recursive satisfaction checking, where nested quantifiers iterate over the entire domain and recurse into sub-formulas. This results in computational work proportional to the domain size raised to the power of the nesting depth. An attacker can craft a small formula with deeply nested quantifiers to exhaust CPU resources, causing unbounded computation. This vulnerability is exploitable without authentication, user interaction, or non-default configurations.

### 43. CVE-2026-12839｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:23.653)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:23.653 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in the ConfusionMatrix type where a short input sequence with all-distinct values can cause a quadratic memory allocation. The ConfusionMatrix constructor builds and retains a dense matrix whose dimensions are determined by the number of distinct values across the reference and test sequences. This results in memory exhaustion and a denial of service (DoS) when the number of distinct values is large, as the memory usage grows quadratically with the distinct-value count. This issue can be triggered without authentication, user interaction, or non-default configuration.

### 44. CVE-2026-12838｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:23.490)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:23.490 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 is vulnerable to a quadratic-memory denial-of-service (DoS) in the `edit_distance` function. The function allocates a dynamic-programming matrix proportional to the product of the lengths of the two input strings, leading to excessive memory consumption. This vulnerability can be exploited by providing two moderately-long attacker-controlled strings, resulting in memory exhaustion and a denial-of-service condition. The issue arises because the function unnecessarily materializes the full matrix instead of using a more memory-efficient approach, such as two rolling rows. No authentication, user interaction, or non-default configuration is required to exploit this vulnerability.

### 45. CVE-2026-12837｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:23.317)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:23.317 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：A vulnerability in the alignment type parsing of word-alignment strings in the GIZA interchange format in nltk/nltk version 3.10.0-rc1 allows for unbounded memory allocation. The left index of each pair is converted with an unbounded integer conversion, and the maximum left index is used as the size of a dense list. This can result in a multi-gigabyte allocation from a single crafted pair with a large left index, leading to a denial of service. The issue is caused by the allocation of dense lists sized by the largest left index rather than the number of pairs, resulting in significant memory amplification. This vulnerability can be exploited without authentication, user interaction, or non-default configuration.

### 46. CVE-2026-12836｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:23.157)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:23.157 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK versions up to 3.10.0-rc1 are vulnerable to an exponential Regular Expression Denial of Service (ReDoS) in the XMLCorpusView module. The vulnerability arises from the use of a regular expression with catastrophic backtracking in the `_VALID_XML_RE` pattern. This pattern is used to validate fragments of XML corpus files read by the engine. An attacker can exploit this by providing a maliciously crafted corpus file, causing the validation process to consume excessive CPU resources. A single 250-byte malicious file can monopolize a CPU core indefinitely, leading to a denial of service. This issue affects applications that process untrusted corpora using the standard reader API, without requiring authentication, user interaction, or non-default configurations.

### 47. CVE-2026-12833｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:22.833)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:22.833 / 2026-12-23T16:19:43.637
- **官方描述（原文）**：NLTK versions up to 3.10.0-rc1 are vulnerable to a Regular Expression Denial of Service (ReDoS) in the CCG lexicon parser. The parser processes combinatory categorial grammar lexicons and uses a module-level regular expression that exhibits quadratic complexity when parsing lines containing long runs of equals or dash characters without a closing arrow character. This results in excessive backtracking, causing significant CPU consumption. An attacker can exploit this vulnerability by supplying a specially crafted CCG lexicon, leading to a denial of service condition. No authentication, user interaction, or non-default configuration is required to exploit this issue.

### 48. CVE-2026-12830｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:22.513)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:22.513 / 2026-12-23T16:19:43.293
- **官方描述（原文）**：NLTK version 3.10.0-rc1 is vulnerable to a Denial of Service (DoS) attack due to an inefficient algorithmic complexity in the RIBES machine-translation metric. The vulnerability arises from the eager materialization of n-grams and subsequent operations that result in a worst-case quartic time complexity. This allows an attacker to send a small, unauthenticated request to any RIBES-scoring endpoint, consuming significant CPU resources and exhausting memory. This can lead to service unavailability or worker crashes. No authentication, user interaction, or non-default configuration is required to exploit this vulnerability.

### 49. CVE-2026-12829｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:22.350)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:22.350 / 2026-12-23T16:19:43.143
- **官方描述（原文）**：A vulnerability in the VADER sentiment analyzer of nltk/nltk version 3.10.0-rc1 allows for a remote denial of service (DoS) attack. The issue arises from the algorithmic complexity of the scoring function, which processes user-supplied text. The function's core loop performs a linear index lookup for each token in a token list, resulting in quadratic time complexity. An attacker can exploit this by sending a moderate-sized HTTP request containing a few hundred kilobytes of distinct words, which ties up a CPU core for several seconds. Multiple concurrent requests can exhaust the worker pool, rendering the service offline. This vulnerability does not require authentication, user interaction, or non-default configurations.

### 50. CVE-2026-12678｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:21.587)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.0 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:21.587 / 2026-12-23T16:19:42.563
- **官方描述（原文）**：A vulnerability in NLTK version 3.10.0-rc1 allows arbitrary native code execution when the Boxer module is configured with a relative bin_dir. Boxer locates its external candc and boxer executables from the caller-supplied bin_dir constructor argument and executes them using a subprocess call. If bin_dir is a relative path, the resulting program path contains a path separator, leading to the execution of binaries in the current working directory instead of consulting PATH. An attacker who can place malicious files named candc and boxer in the application's current working directory can exploit this behavior to execute arbitrary code as the user running the application. This vulnerability requires the application to construct Boxer with a relative bin_dir and for the attacker to have write access to the application's current working directory.

### 51. CVE-2026-12677｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:21.423)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.0 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:21.423 / 2026-12-23T16:19:42.413
- **官方描述（原文）**：A vulnerability in the NLTK library, version 3.10.0-rc1, allows for arbitrary native code execution due to an untrusted search path issue in the Senna pipeline. The pipeline constructs the path to the external Senna executable by combining a caller-supplied directory with a fixed platform-specific binary name and executes it using a subprocess call. If the caller-supplied directory is a relative path, such as the current working directory, an attacker can place a malicious executable with the platform's Senna binary name in the application's current working directory. This executable will be executed as a native program, leading to arbitrary code execution. The vulnerability requires the application to construct the Senna pipeline with a relative directory argument and for the attacker to have write access to the application's current working directory.

### 52. CVE-2026-12676｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:21.270)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.0 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:21.270 / 2026-12-23T16:19:42.280
- **官方描述（原文）**：A vulnerability in NLTK version 3.10.0-rc1 allows for arbitrary code execution due to an untrusted search path in the Weka classifier module. The module prioritizes the current working directory when searching for the weka.jar file, allowing an attacker to place a malicious weka.jar in the working directory. This malicious file is executed by the Java Virtual Machine (JVM) when the Weka classifier is used for classification or training. The vulnerability does not require any environment variable or non-default argument, making it a genuine untrusted search path and unverified code load issue. Exploitation requires the attacker to have write access to the application's current working directory.

### 53. CVE-2026-12675｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:21.110)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.0 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:21.110 / 2026-12-23T16:19:42.147
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in the ReppTokenizer module where an untrusted search path is used to execute an external REPP binary. The program path is constructed by joining a chosen directory and a fixed subpath, which includes a separator. This causes the subprocess call to execute the binary relative to the current working directory instead of searching the PATH. An attacker with the ability to write an executable at the specified subpath within the application's current working directory can achieve arbitrary code execution.

### 54. CVE-2026-12674｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:20.943)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:20.943 / 2026-12-23T16:19:42.000
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in its downloader module where a lexical containment check fails to resolve symbolic links. This allows an attacker to create a symlink within the download directory that points outside of it, enabling arbitrary file writes with attacker-controlled content. The vulnerability can lead to remote code execution by writing malicious content to sensitive files such as shell startup files, SSH authorized-keys files, cron files, or autostart entries. The issue arises because the lexical check does not use realpath to resolve symlinks, unlike the ZIP extraction path, which is hardened against such attacks.

### 55. CVE-2026-12641｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:20.633)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.0 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:20.633 / 2026-12-23T16:19:40.993
- **官方描述（原文）**：A vulnerability in NLTK version 3.10.0 allows for remote code execution due to the way the MaltParser component handles the current working directory search path. Specifically, the application collects all JAR files in the current working directory and adds them to the Java classpath before executing the MaltParser main class. An attacker with the ability to write to the application's current working directory can introduce malicious JAR files with specific names (e.g., log4j, libsvm, liblinear, maltparser) that are loaded and executed in the Java Virtual Machine (JVM). This vulnerability can be exploited in scenarios where writable working directories are used, such as web-application working directories, data-pipeline scratch directories, upload-staging directories, or shared multi-user directories.

### 56. CVE-2026-12637｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:19.990)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:19.990 / 2026-12-23T16:19:40.437
- **官方描述（原文）**：A Regular Expression Denial of Service (ReDoS) vulnerability exists in the TextTilingTokenizer component of nltk version 3.10.0. The tokenize() method of TextTilingTokenizer uses a paragraph-break regex to identify paragraph breaks in input text. When processing input containing a long run of horizontal whitespace without a blank line, the regex's finditer function exhibits quadratic backtracking behavior. This results in O(n^2) complexity, where n is the length of the input. An attacker can exploit this vulnerability by providing specially crafted input, causing significant CPU exhaustion and denial of service. This issue affects applications that use TextTilingTokenizer for topic segmentation on untrusted input.

### 57. CVE-2026-12499｜huggingface / huggingface/transformers
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:19.823)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:19.823 / 2026-12-23T16:19:40.293
- **官方描述（原文）**：In huggingface/transformers versions prior to 5.12.0, a vulnerability in the `generate()` function allows arbitrary code execution when the `custom_generate` parameter is set to a local directory. The function imports and executes the `custom_generate/generate.py` file from the specified directory without requiring the `trust_remote_code` flag to be set to `True`. This bypasses the documented security control that is intended to prevent execution of untrusted code. The issue arises due to a combination of defects in the `load_custom_generate` function, including improper handling of local paths, a trust resolver that does not raise errors for local code, and the discarding of the resolver's return value. An attacker with control over the directory content can exploit this vulnerability to execute arbitrary OS commands, access in-process secrets, and perform other malicious actions within the victim's process.

### 58. CVE-2026-10614｜huggingface / huggingface/transformers
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:17.440)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 7.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:17.440 / 2026-12-23T17:18:03.440
- **官方描述（原文）**：huggingface/transformers v5.9.0 contains a vulnerability in the `compressed-tensors` quantization configuration. Specifically, the `sparsity_config.format` field in `config.json` is attacker-controlled and passed without validation to the `compressed_tensors` registry. This allows an attacker to specify a `"<file_path>:<attribute>"` plugin spec, leading to arbitrary file execution via the `exec_module` function during quantizer setup. This vulnerability enables remote code execution in the victim's process when loading a model repository using the `AutoModelForCausalLM.from_pretrained` API, even with `trust_remote_code` set to False. No valid model weights are required for exploitation, as the attack occurs before weights are loaded.

### 59. CVE-2026-19495｜IBM / Security Verify Access
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:52.577)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:52.577 / 2026-12-23T17:18:27.127
- **官方描述（原文）**：IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to forge security tokens due to improper authentication.

### 60. CVE-2026-19235｜Mysoft Dijital Dönüşüm A.Ş. / Kargo CRM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:45.507)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:45.507 / 2026-12-23T17:18:26.980
- **官方描述（原文）**：Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Mysoft Dijital Dönüşüm A.Ş. Kargo CRM allows SQL Injection. This issue affects Kargo CRM: from 03.045 before 04.0268.

### 61. CVE-2026-19180｜XONA / CSG
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:58.907)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:58.907 / 2026-12-23T16:19:52.463
- **官方描述（原文）**：Missing authentication for critical function vulnerability in XONA CSG. This issue affects CSG: 5.3.0.

### 62. CVE-2026-17205｜IBM / Security Verify Access
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:51.510)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:51.510 / 2026-12-24T05:19:02.343
- **官方描述（原文）**：IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to bypass authentication due to improper authentication and certificate validation.

### 63. CVE-2026-16995｜IBM / Security Verify Access
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:51.320)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:51.320 / 2026-12-24T05:19:02.170
- **官方描述（原文）**：IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to execute arbitrary code due to unsafe deserialization of Java objects.

### 64. CVE-2026-16820｜IBM / Security Verify Access
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:50.977)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:50.977 / 2026-12-23T17:18:26.463
- **官方描述（原文）**：IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to bypass authentication and impersonate other users due to improper validation of user-controlled attributes.

### 65. CVE-2026-159194｜Forgejo / Forgejo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T01:18:07.420)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T01:18:07.420 / 2026-12-24T01:18:07.617
- **官方描述（原文）**：Forgejo before 15.0.15 and 16.x before 17.0.5 allows execution of an attacker-supplied workflow with a pull_request_target event (with access to repository secrets) because a pull request can be created with an unintended Git reference as a base branch, as exploited in the wild in December 2026.

### 66. CVE-2026-159174｜Tanq16 / local-content-share
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T00:19:25.260)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T00:19:25.260 / 2026-12-24T00:19:25.260
- **官方描述（原文）**：Tanq16 local-content-share through 37 contains a path traversal vulnerability in the /raw/, /download/, /delete/, /edit/ and /rename/ handlers in main.go. Unauthenticated remote attackers can send encoded ../ sequences that filepath.Join resolves outside data/ to read, overwrite, delete or rename server-accessible files.

### 67. CVE-2026-159160｜pb33f / libopenapi-validator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T00:19:22.547)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T00:19:22.547 / 2026-12-24T00:19:22.547
- **官方描述（原文）**：Pb33f libopenapi-validator before 0.16.3 contains an authentication bypass vulnerability that allows unauthenticated attackers to evade security requirements by exploiting segment-unaware server base path prefix stripping. Attackers can send requests like /apistatus that compatibilityCandidates() and stripBaseFromPath() validate as a public operation, while the root router dispatches them to authenticated handlers.

### 68. CVE-2026-159159｜pb33f / libopenapi-validator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T00:19:22.363)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T00:19:22.363 / 2026-12-24T00:19:22.363
- **官方描述（原文）**：libopenapi-validator before 0.16.3 contains an authentication bypass vulnerability in ValidateHttpRequest path matching because the radix tree lookupRecursive() compares escaped path segments without percent-decoding. Unauthenticated attackers can send percent-encoded paths that validate against public parameterized operations while Go routers dispatch them to handlers requiring authentication.

### 69. CVE-2026-159153｜blacklight / platypush
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T00:19:21.163)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T00:19:21.163 / 2026-12-24T00:19:21.163
- **官方描述（原文）**：Platypush before 1.4.2 contains a path traversal vulnerability in the unauthenticated GET /resources/<path> route that allows attackers to read files by bypassing an unnormalized startswith() check. Attackers can send ..%2f sequences to read config.yaml and main.db, then replay plaintext session tokens on /execute with shell.exec to run commands.

### 70. CVE-2026-159152｜facileManager / facileManager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T00:19:20.973)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T00:19:20.973 / 2026-12-24T00:19:20.973
- **官方描述（原文）**：facileManager before 6.0.11 contains a missing authentication vulnerability in the client-installer branch of admin-servers.php that allows unauthenticated attackers to retrieve stored ssh_* options. Attackers can request ssh=key_priv using the fixed default account key to obtain the SSH private key and gain root on managed servers as fm_user.

### 71. CVE-2026-159138｜kirschbaum-development / eloquent-power-joins
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T00:19:17.540)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T00:19:17.540 / 2026-12-24T00:19:17.540
- **官方描述（原文）**：Kirschbaum-development eloquent-power-joins before 4.4.0 contains an sql injection vulnerability that allows attackers to inject SQL by supplying a crafted aggregation argument to orderByPowerJoins(). Attackers controlling a forwarded sort aggregation value can inject SQL into the selectRaw() SELECT clause to read data from any table the database connection can access.

### 72. CVE-2026-159120｜MongoDB / Ops Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T22:19:20.443)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T22:19:20.443 / 2026-12-23T22:19:20.443
- **官方描述（原文）**：A flaw in password reset handling in the Ops Manager login service can expose a valid password reset credential to an unauthenticated party. This affects user accounts that have no local password stored, which can happen after an instance moves from external authentication (LDAP, SAML or OIDC) to local authentication. An unauthenticated party could then set a new password on such an account and gain access with all of that user's privileges.

### 73. CVE-2026-158987｜goshs-labs / goshs
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T18:19:26.753)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T18:19:26.753 / 2026-12-23T18:19:26.917
- **官方描述（原文）**：goshs 2.0.0 before 2.1.9 contains a missing authentication vulnerability in the Check() startup guard that allows unauthenticated attackers to reach command execution and catcher modes when basic auth credentials are empty. Attackers can target servers configured with a -b value of ':' or empty config credentials, sending command messages over the /?ws websocket to execute commands as the goshs user.

### 74. CVE-2026-158986｜goshs-labs / goshs
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T18:19:26.550)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T18:19:26.550 / 2026-12-23T18:19:26.720
- **官方描述（原文）**：goshs 2.0.0 before 2.1.9 contains an authentication bypass vulnerability that allows unauthenticated attackers to log in by supplying the stored bcrypt hash as the password. Attackers who obtain the hash from startup logs, process command lines, or config files can authenticate over FTP, SFTP or SMB to read and write files in the served directory.

### 75. CVE-2026-158947｜cocoindex-io / cocoindex
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T17:18:23.407)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T17:18:23.407 / 2026-12-23T17:18:23.407
- **官方描述（原文）**：CocoIndex 1.0.0-alpha.7 before 1.0.4 contains an sql injection vulnerability in its Postgres and SQLite target connectors, which quote table, schema and column identifiers without escaping embedded double quotes. Attackers controlling table_name, pg_schema_name or column names passed to table_target(), declare_table_target() or mount_table_target() can close the identifier and run SQL with the connector's privileges.

### 76. CVE-2026-158933｜Gravitee / Gravitee API Management
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T17:18:20.503)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T17:18:20.503 / 2026-12-23T17:18:20.503
- **官方描述（原文）**：Gravitee API Management 4.4.0 before 4.10.44, 4.11.0 before 4.11.41, 4.12.0 before 4.12.35, 4.13.0 before 4.13.13, and 4.14.0 before 4.14.3 contains a stored cross-site scripting vulnerability in the Next Developer Portal that lets API owners inject scripts via AsciiDoc and Markdown pages passed to bypassSecurityTrustHtml(). Attackers with OWNER rights on a single API can publish a page containing a raw HTML passthrough block with an onerror handler to hijack an administrator's Management API session and grant themselves the ORGANIZATION ADMIN role.

### 77. CVE-2026-158924｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:50.620)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:50.620 / 2026-12-24T05:19:01.990
- **官方描述（原文）**：A command injection vulnerability, MTLVULN-1694, has been identified in the Audio, Web, and Video Conferencing (AWV) component of Mitel MiCollab which, if successfully exploited, could allow an unauthenticated attacker to conduct a command injection attack due to insufficient parameter sanitization. A successful exploit of this vulnerability could allow an attacker to execute arbitrary commands and potentially gain control of the system.

### 78. CVE-2026-158923｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:50.450)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:50.450 / 2026-12-24T05:19:01.820
- **官方描述（原文）**：A command injection vulnerability, MTLVULN-1667, has been identified in the MiCollab Client Service component of Mitel MiCollab and MiVoice Business Solution Virtual Instance (MiVB SVI) which, if successfully exploited, could allow an unauthenticated attacker to conduct a command injection attack due to improper certificate validation. A successful exploit of this vulnerability could allow an attacker to execute arbitrary commands within the context of the system.

### 79. CVE-2026-158921｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:50.277)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:50.277 / 2026-12-24T05:19:01.640
- **官方描述（原文）**：A command injection vulnerability, MTLVULN-1666, has been identified in the Feedback Module of the MiCollab Client Service component of Mitel MiCollab and MiVoice Business Solution Virtual Instance (MiVB SVI) which, if successfully exploited, could allow an unauthenticated attacker to conduct a command injection attack due to insufficient parameter sanitization. A successful exploit of this vulnerability could allow an attacker to execute arbitrary commands within the context of the system.

### 80. CVE-2026-158912｜Mitel / MiCollab
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:50.097)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:50.097 / 2026-12-24T05:19:01.397
- **官方描述（原文）**：A command injection vulnerability, MTLVULN-1631, has been identified in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab which, if successfully exploited, could allow an unauthenticated attacker to conduct a command injection attack due to insufficient parameter sanitization. A successful exploit of this vulnerability could allow an attacker to execute arbitrary commands within the context of the system.

### 81. CVE-2026-158897｜shy3130 / tick-stock-panel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:57.410)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:57.410 / 2026-12-23T15:31:57.433
- **官方描述（原文）**：tick-stock-panel before 0.1.86 contains a code injection vulnerability that allows unauthenticated attackers to bypass strategy code safety checks by sending a client-controlled strict flag set to false. Attackers can save Python strategies through POST /api/strategies/code/save, or use dunder attribute chains to evade the AST denylist, and the code runs via exec_module on the host.

### 82. CVE-2026-158883｜Gravitee / Gravitee API Management
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:55.297)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:55.297 / 2026-12-23T17:18:19.130
- **官方描述（原文）**：Gravitee API Management through 4.9.42, 4.10.x before 4.10.48, 4.11.x before 4.11.45, 4.12.x before 4.12.39, 4.13.x before 4.13.18, and 4.14.x before 4.14.7 contains a stored cross-site scripting vulnerability in application and V2 API descriptions rendered by the legacy Developer Portal. Authenticated users can bypass HtmlSanitizer.sanitize(), whose unSanitizeAllowedChars() restores encoded angle brackets, to run script in administrators' browsers and change their email, create Management API tokens, or grant organization ADMIN.

### 83. CVE-2026-158879｜InsForge / InsForge
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:54.533)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:54.533 / 2026-12-23T15:18:54.700
- **官方描述（原文）**：InsForge through 2.3.5 contains an authentication bypass vulnerability in findOrCreateThirdPartyUser() that links OAuth identities to existing accounts by unverified provider email. Unauthenticated attackers can register a victim's email on Discord or GitHub without verification, sign in, and obtain a persistent session for the victim's account.

### 84. CVE-2026-158827｜moghtech / Komodo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:52.467)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:52.467 / 2026-12-23T17:18:18.467
- **官方描述（原文）**：Komodo 2.0.0 before 2.4.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to act as an API key owner by supplying any X-API-SECRET value. Attackers knowing a key value can call UpdatePassword or CreateApiKey on /auth/manage because the secret, expiry, and enabled state are not verified, enabling account takeover.

### 85. CVE-2026-158813｜milvus-io / milvus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:49.667)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:49.667 / 2026-12-23T15:31:37.770
- **官方描述（原文）**：Milvus 2.6.16 before 2.6.25 and 3.0.0 before 3.0.3 contains a missing authentication vulnerability in HandleAlterConfig() that allows unauthenticated attackers to write arbitrary etcd configuration keys via /management/config/alter. Attackers reaching management port 9091 can disable authorizationEnabled to read, modify or delete data, change superUsers, and redirect access logs to write files.

### 86. CVE-2026-158779｜Smart Gateways B.V. / Smart Meter Gateway
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T13:18:26.270)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T13:18:26.270 / 2026-12-23T15:21:03.503
- **官方描述（原文）**：Smart Gateways Smart Meter Gateway firmware through 2026120201 contains a default credentials vulnerability that allows unauthenticated remote attackers to gain administrative access through the web interface. Attackers can log in with the unchanged default admin:smartgateways credentials, which stay active after commissioning without enforced password changes, to take administrative control of the gateway.

### 87. CVE-2026-158540｜Tenda / AC8
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T17:18:16.250)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T17:18:16.250 / 2026-12-23T17:18:16.487
- **官方描述（原文）**：A vulnerability was found in Tenda AC8 02.03.01.90_multi. Affected is an unknown function of the file /goform/setWizard. Performing a manipulation of the argument wifiSSID/wifiPwd results in stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit has been made public and could be used.

### 88. CVE-2026-158537｜Tenda / FH1201
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:49.053)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:49.053 / 2026-12-23T16:19:49.277
- **官方描述（原文）**：A vulnerability was detected in Tenda FH1201 1.2.0.19(946). The impacted element is the function getwebuserpwd of the file /bin/httpd of the component Web Server. The manipulation of the argument mitPASSWORD results in improper authentication. The attack can be launched remotely. The exploit is now public and may be used.

### 89. CVE-2026-158535｜TOTOLINK / N350RT
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:43.660)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:43.660 / 2026-12-23T14:19:43.947
- **官方描述（原文）**：A weakness has been identified in TOTOLINK N350RT 9.3.5u.6466_B20250825/9.3.5u.6468_84ad6c0_B20250827. Impacted is an unknown function of the file cstecgi.cgi. Executing a manipulation of the argument topicurl can lead to missing authentication. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks.

### 90. CVE-2026-158191｜Red Hat / Confidential Compute Attestation
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T17:18:14.817)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T17:18:14.817 / 2026-12-23T19:18:18.217
- **官方描述（原文）**：A tenant with only namespace-scoped edit can create, edit, or delete PeerPod resources custom resources in their own namespace. Peerpods This gives tenants the ability to delete custom PeerPods that name an arbitrary cloud instance ID and cause the operator to terminate that VM using the cluster's cloud credentials, regardless of VM ownership

### 91. CVE-2026-157122｜Thinking Software Technology / EFence
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T08:20:06.667)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00644 / percentile=0.52642
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T08:20:06.667 / 2026-12-23T18:19:22.500
- **官方描述（原文）**：EFence developed by Thinking Software Technology has a SQL Injection vulnerability, allowing unauthenticated remote attackers to inject arbitrary SQL commands to read, modify, and delete database contents.

### 92. CVE-2026-157121｜Thinking Software Technology / EFence
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T08:20:06.493)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00644 / percentile=0.52642
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T08:20:06.493 / 2026-12-23T18:19:22.343
- **官方描述（原文）**：EFence developed by Thinking Software Technology has a SQL Injection vulnerability, allowing unauthenticated remote attackers to inject arbitrary SQL commands to read, modify, and delete database contents.

### 93. CVE-2026-155832｜NocoBase / NocoBase
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T21:18:40.977)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T21:18:40.977 / 2026-12-23T21:18:41.167
- **官方描述（原文）**：NocoBase @nocobase/plugin-block-template from 1.7.0 prior to 2.2.59 contains a privilege escalation vulnerability in the blockTemplates:link action, which any signed-in user may call because the plugin grants every blockTemplates action to the loggedIn role and passes the request values unfiltered to repository.create() on the blockTemplateLinks collection. Attackers with an account holding the default member role, which open sign-up grants by default, can send nested association values through uiSchemas to roles and users to create a role with permission on rolesUsers and assign their own account the built-in admin role.

### 94. CVE-2026-155818｜Zbtlink / WG3526
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T19:18:10.250)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T19:18:10.250 / 2026-12-23T19:18:10.250
- **官方描述（原文）**：Zbtlink WG3526 firmware 26.08.08 and Zbtlink Z8103AX firmware 26.08.06 contain an unauthenticated OS command injection in the set_wifi_client operation of the /cgi-bin/webapi CGI interface. The handler inserts the request's macaddr parameter into an awk program without sanitization while handling a request that fails access token validation, so a crafted macaddr value that injects an awk system() call is executed before the access token error is returned. A remote unauthenticated attacker can send a single crafted request to execute arbitrary commands as root, with no credentials, session, or token. Sekoia has observed exploitation attempts against this endpoint since late November.

### 95. CVE-2026-155723｜IBM / Cloud Pak for Data
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T22:19:19.203)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T22:19:19.203 / 2026-12-23T22:19:19.350
- **官方描述（原文）**：IBM Cloud Pak for Data 5.4.0 is vulnerable to code injection and enables an advisory with platform admin privilege to achieve complete compromise of the Cloud Pak for Data platform through multiple attack vectors.

### 96. CVE-2026-154989｜storejextensions.org / JRealtime Analytics extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:47.457)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:47.457 / 2026-12-23T17:18:06.017
- **官方描述（原文）**：Joomla Extension - storejextensions.org - Unauthenticated SQL injection in heatmap view in JRealtime Analytics extension 1.0.0-3.16.5 - The search filter of the frontend heatmap view was used in an SQL query without escaping. The view performs no login or permission check and is reachable without a menu item. The issue is fixed in version 3.17.

### 97. CVE-2026-154967｜yootheme.com / YOOtheme Pro extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:47.333)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:47.333 / 2026-12-23T17:18:05.770
- **官方描述（原文）**：Joomla Extension - yootheme.com - Unauthenticated remote code execution via GraphQL directives in YOOtheme Pro 4.5.0-4.5.36, 5.0.0-5.0.59 - Insufficient validation of directives in GraphQL queries of the page builder allowed an internal directive to be used in layout queries. In combination with the customizer preview handling, an unauthenticated attacker can execute arbitrary PHP functions. The issue is fixed in versions 4.5.37 and 5.0.60.

### 98. CVE-2026-154786｜open-webui / open-webui
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T01:18:05.280)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T01:18:05.280 / 2026-12-24T01:18:05.280
- **官方描述（原文）**：Open WebUI is a self-hosted artificial intelligence platform designed to operate entirely offline. Starting in version 0.13.0 and prior to version 0.13.5, the Browser tab's terminal preview proxy normalizes the page path only after adding the preview-session prefix. With Tool Servers enabled, a page controlled by an attacker and opened by a user with access to a configured terminal server can escape the preview path and reach non-administrative terminal API operations using the connection's credentials. The resulting access includes file operations and code execution with the terminal service account's privileges, not access to the Open WebUI parent page or the terminal administrator API. Preview authorization has no expiry and survives preview closure, sign-out, and restart unless the user's terminal connection access or account is removed. This issue is fixed in 0.13.5.

### 99. CVE-2026-144413｜Barn2 / WooCommerce Multiple Email Recipients
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T07:18:06.143)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00434 / percentile=0.39318
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T07:18:06.143 / 2026-12-23T07:18:06.533
- **官方描述（原文）**：The WooCommerce Multiple Email Recipients plugin for WordPress is vulnerable to Privilege Escalation via Account Takeover in all versions up to, and including, 1.2.16 This is due to the `add_multiple_email_recipients()` function falling back to reading the `_wmep_email_2` parameter directly from `$_REQUEST` — without any capability check or ownership verification — when the target user has no stored `_wmep_email_*` user meta, allowing the attacker-controlled address to be appended to the `$to` recipient string passed to `wp_mail()`. The only protective gate is a WooCommerce lost-password nonce printed on the public unauthenticated form, which is not bound to any specific user and can therefore be scraped and replayed in a single request without any victim interaction. This makes it possible for unauthenticated attackers to inject their own email address into the `customer_reset_password` email flow — which has additional recipients enabled by default — receive the password-reset message containing the reset key, user ID, and login for any targeted account including administrators, and use it to reset that account's password and achieve full account takeover. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.

### 100. CVE-2026-133008｜Yordam Bilişim Teknoloji Dan. Eğit. ve Elekt. Sist. San. Tic. A.Ş. / Yordam Medya Arşiv Yönetim Otomasyonu
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T09:18:08.760)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00522 / percentile=0.45884
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T09:18:08.760 / 2026-12-23T18:19:15.820
- **官方描述（原文）**：Unrestricted upload of file with dangerous type vulnerability in Yordam Bilişim Teknoloji Dan. Eğit. Ve Elekt. Sist. San. Tic. A.Ş. Yordam Medya Arşiv Yönetim Otomasyonu allows Upload a Web Shell to a Web Server. This issue affects Yordam Medya Arşiv Yönetim Otomasyonu: before V.2.1.3.

### 101. CVE-2026-13261｜IBM / Security Verify Access
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:45.103)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:45.103 / 2026-12-23T16:19:45.253
- **官方描述（原文）**：IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 in certain configurations may provide weaker than expected cryptographic validation of user supplied data.

### 102. CVE-2026-125351｜IBM / Verify Identity Access
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:38.733)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:38.733 / 2026-12-24T05:18:55.990
- **官方描述（原文）**：IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 and IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 could allow a remote unauthenticated attacker to execute arbitrary systems commands due to an improper neutralization of special elements used in a template engine.

### 103. CVE-2026-123821｜DRIMO / DRIMO CMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T12:18:17.457)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T12:18:17.457 / 2026-12-23T16:19:38.393
- **官方描述（原文）**：DRIMO CMS provides an alternative method of gaining access to the system. The functionality is executed every time a login attempt fails. It takes the form of a hard-coded login and password that always grant access to the system. A remote unauthenticated attacker who obtains or guesses these credentials can log in, take full control of the system and access all data stored on it. Product is in End Of Life phase and will not receive any updates.

### 104. CVE-2026-102883｜esm-dev / esm.sh
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T01:18:02.033)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T01:18:02.033 / 2026-12-24T01:18:02.140
- **官方描述（原文）**：esm.sh is a no-build content delivery network (CDN) for web development. In versions 137_4 and earlier, when esm.sh builds a malicious npm package, its JSON-module resolver can use an unchecked package entry path to read outside the package directory. The server can return readable JSON files in the generated module, disclosing host data such as configuration secrets if present. The vulnerable branch embeds the file contents in its served module. This issue has been fixed in version 138.

### 105. CVE-2026-158988｜requarks / Wiki.js
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T18:19:26.960)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T18:19:26.960 / 2026-12-23T19:18:29.723
- **官方描述（原文）**：Wiki.js 3.0.0 before 3.7.0 contains an incorrect authorization vulnerability in the GET /_api/sites/:siteId/watching route that checks read access only when a watch is created. Authenticated users who watched a page before losing read access, or before it returned to draft, can keep retrieving its current title, description, path, locale and update time.

### 106. CVE-2026-158958｜HolyArrs / HolyArrs
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T17:18:25.497)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T17:18:25.497 / 2026-12-23T17:18:25.497
- **官方描述（原文）**：HolyArrs before 1.3.19 contains an improper case sensitivity handling vulnerability in originOf() and keyOrigin() same-server checks that lets attackers redirect stored secrets to look-alike hosts. Settings-permission users or crafted Sonarr, Radarr or Lidarr backups can use U+0130 hostnames that strings.ToLower folds to ASCII, receiving Plex tokens, API keys, qBittorrent passwords and notification tokens.

### 107. CVE-2026-158955｜HolyArrs / HolyArrs
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T17:18:24.920)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T17:18:24.920 / 2026-12-23T17:18:24.920
- **官方描述（原文）**：HolyArrs before 1.3.20 contains an improper privilege management vulnerability that allows admin-scoped API key holders to create browser sign-in credentials through the password and two-factor setup routes. Attackers can set a first password on passwordless accounts or enroll their own two-factor secret to gain full browser sessions and lock out owners.

### 108. CVE-2026-158877｜Graphify-Labs / graphify
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:54.140)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:54.140 / 2026-12-23T17:18:18.773
- **官方描述（原文）**：Graphify before 0.9.70 contains a local file read vulnerability in _cpp_preprocess() that allows attackers to read victim files via crafted Fortran #include directives. Attackers can supply a repository with capital-F Fortran sources including absolute or ../ paths, inlining files like SSH keys into graph.json, reports, exports, and LLM context.

### 109. CVE-2026-158830｜openvitae-tech / blackboard-lms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:53.030)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:53.030 / 2026-12-23T17:18:18.623
- **官方描述（原文）**：Blackboard LMS from commit 97596fe through commit 9fe7d64 contains a missing authorization vulnerability in MaterialsController#index that allows authenticated users to view course materials. Attackers can request the materials listing for any course ID, bypassing policy, tenant and enrollment checks, to obtain ActiveStorage download links to other partners' files.

### 110. CVE-2026-158824｜SimpleMachines / SMF
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:51.880)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:51.880 / 2026-12-23T17:18:18.303
- **官方描述（原文）**：Simple Machines Forum (SMF) 2.1.0 before 2.1.8 contains a server-side request forgery vulnerability in profileSaveAvatarData() that allows authenticated members to reach internal hosts via the userpicpersonal URL. Attackers holding the default profile_remote_avatar permission can make the server request loopback, private, or cloud metadata endpoints, probe internal services, and store image-typed internal responses as avatars.

### 111. CVE-2026-158800｜freedesktop / poppler
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T15:18:47.180)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T15:18:47.180 / 2026-12-23T17:18:17.043
- **官方描述（原文）**：Poppler pdftohtml through 26.12.0 contains a cross-site scripting vulnerability in HtmlFontAccu::CSStyle() that writes unescaped PDF /BaseFont names into generated style elements. Attackers can craft a PDF whose font name uses #xx escapes to inject </style> and HTML markup, executing script in browsers viewing complex or single-page HTML output.

### 112. CVE-2026-158780｜Smart Gateways B.V. / Smart Meter Gateway
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T13:18:26.457)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T13:18:26.457 / 2026-12-23T15:21:03.503
- **官方描述（原文）**：Smart Gateways Smart Meter Gateway firmware through 2026120201 contains a stored cross-site scripting vulnerability in the get_mqtt_settings endpoint's custom_MQTT_SERVER_input parameter. Authenticated attackers can save an HTML or JavaScript payload as the MQTT server value, which executes in browsers of users viewing the MQTT settings page.

### 113. CVE-2026-158552｜Xorux / LPAR2RRD
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T19:18:24.233)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T19:18:24.233 / 2026-12-23T19:18:24.517
- **官方描述（原文）**：A vulnerability has been found in Xorux LPAR2RRD up to 8.07. This vulnerability affects unknown code of the file /lpar2rrd-cgi/upgrade.sh of the component Upgrade Handler. The manipulation of the argument upgfile leads to download of code without integrity check. The attack can be initiated remotely. The exploit has been disclosed to the public and may be used. Upgrading to version 8.08 is able to resolve this issue. You should upgrade the affected component.

### 114. CVE-2026-158321｜mealie-recipes / mealie
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T16:19:48.630)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T16:19:48.630 / 2026-12-23T17:18:15.603
- **官方描述（原文）**：Mealie is a self-hosted recipe manager and meal planner. Before 3.31.0, partial recipe updates resolve an ingredient’s referencedRecipe without checking group membership. An authenticated user with permission to edit a recipe can receive the contents of a private recipe from another group in the update response, including ingredients and instructions, even though direct access to that recipe is denied. Version 3.31.0 fixes the issue.

### 115. CVE-2026-153512｜未確認 / 未確認
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T19:18:07.517)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T19:18:07.517 / 2026-12-23T19:18:07.517
- **官方描述（原文）**：A Cross-Site Scripting (XSS) vulnerability has been discovered in Redactror JS 4 and prior versions in the WYSIWYG editor library. The library fails to sanitize tags, attributes, and event handlers, which allows JavaScript execution within the editor.

### 116. CVE-2026-15224｜huggingface / huggingface/transformers
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:44.570)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:44.570 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：huggingface/transformers versions 5.11.0 through 5.12.0 are vulnerable to arbitrary file read due to improper handling of `tokenizer_config.json` in the `AutoTokenizer.from_pretrained` method. An attacker can inject malicious file paths into the `tokenizer_config.json` file, causing the library to read arbitrary local files when loading a tokenizer. This vulnerability can be exploited without requiring `trust_remote_code=True`, allowing attackers to probe file existence, disclose sensitive file contents, or cause denial of service by targeting large or special files. The issue is resolved in version 5.13.0.

### 117. CVE-2026-13124｜keras-team / keras-team/keras
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:27.837)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:27.837 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：In keras-team/keras version 3.15.0, the `keras.saving.load_model()` function is vulnerable to a decompression bomb attack. When loading a `.keras` file, the function reads the `config.json` file using `zf.open(name).read()`, which allocates memory for the file's declared uncompressed size. A maliciously crafted `.keras` file with a highly compressed `config.json` can cause excessive memory allocation, leading to an out-of-memory (OOM) crash. Additionally, if the bomb is stored as `model.weights.h5`, it can result in disk exhaustion by extracting the decompressed payload to a temporary file. This vulnerability can be exploited to crash services or pipelines that load untrusted `.keras` models, including model inference servers, batch pipelines, CI systems, and multi-tenant platforms. The issue occurs before model construction and is independent of `safe_mode`, requiring no authentication or special privileges.

### 118. CVE-2026-13118｜keras-team / keras-team/keras
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:27.343)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:27.343 / 2026-12-23T17:18:04.867
- **官方描述（原文）**：In keras-team/keras version 3.15.0, the `safe_get_h5_dataset` function, used by the `model.load_weights` and `keras.saving.load_model` methods, fails to validate the declared shape of HDF5 datasets against the actual stored size on disk. This allows an attacker to craft a malicious HDF5 file with a declared shape that requires an enormous memory allocation, while the actual file size remains minimal. When such a file is loaded, it triggers an out-of-memory condition, leading to a denial of service. This vulnerability can be exploited by distributing malicious model files through model sharing platforms or repositories.

### 119. CVE-2026-12926｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:25.673)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:25.673 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in the `jaro_similarity` function, where the algorithm exhibits cubic-time complexity when processing near-matching strings. This inefficiency arises from a nested loop structure combined with a linear factor for flagging positions, leading to excessive CPU usage. An attacker can exploit this by providing small, near-identical strings as input, causing significant delays in processing and potentially exhausting system resources when multiple requests are made concurrently. This vulnerability is classified under CWE-407: Inefficient Algorithmic Complexity.

### 120. CVE-2026-12919｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:25.467)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:25.467 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK versions up to 3.10.0-rc1 are vulnerable to a quadratic Regular Expression Denial of Service (ReDoS) in the feature-structure module. The vulnerability arises from the renaming of variables in a feature structure, which uses a regular expression to strip trailing numbers from variable names. When a variable name contains a long run of digits not at the end of the string, the regular expression engine backtracks excessively, resulting in quadratic time complexity. This issue can be exploited by an attacker providing a specially crafted feature-structure string, leading to high CPU consumption and denial of service. The vulnerability affects applications that parse, unify, or rename untrusted feature structures, and does not require authentication, user interaction, or non-default configurations.

### 121. CVE-2026-12890｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:25.287)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:25.287 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：A vulnerability in the semantic module of nltk/nltk version 3.10.0-rc1 allows for a quadratic Regular Expression Denial of Service (ReDoS) attack. The issue arises when parsing a valuation string, where a regular expression used to split lines exhibits quadratic time complexity due to backtracking. An attacker can exploit this by providing a specially crafted valuation string containing a long run of the separator's leading character, causing excessive CPU consumption and a denial of service. This vulnerability affects applications that load model valuations from untrusted input, requiring no authentication, user interaction, or non-default configuration.

### 122. CVE-2026-128861｜Red Hat / Red Hat Enterprise Linux 6
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T19:18:05.030)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.7 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T19:18:05.030 / 2026-12-23T19:18:05.200
- **官方描述（原文）**：A flaw was found in spice. A malicious guest using the QXL display path can submit a drawable with self_bitmap=1 and an out-of-bounds self_bitmap_area. The rectangle was never validated against the target surface, so the software canvas reads host-process heap memory outside the surface backing store when snapshotting the drawable. The captured bytes are composited into the guest-visible primary surface, so a guest with kernel-level access and a QXL device can read adjacent host heap memory, resulting in host-to-guest information disclosure. A negative-extent rectangle can instead abort the SPICE worker, which runs inside the QEMU process in typical deployments, denying service to that virtual machine.

### 123. CVE-2026-12868｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:24.477)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:24.477 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in the Cistem stemmer where the stemming process exhibits quadratic time complexity. The issue arises because the algorithm rebuilds the entire remaining string during each iteration of a loop that removes one or two trailing characters. This inefficiency can be exploited by crafting a single word with repeated strippable suffixes, causing the algorithm to perform an excessive number of iterations. An attacker can use this to create a denial of service (DoS) condition by submitting a single over-long token, which can pin a CPU core for an extended period. This vulnerability does not require authentication, user interaction, or non-default configurations.

### 124. CVE-2026-12867｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:24.313)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 4.7 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:24.313 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：A vulnerability in NLTK version 3.10.0-rc1 allows unauthorized file reads due to the DependencyGraph.load method bypassing the library's centralized file-access enforcement policy. This issue occurs because the method directly uses the built-in open function to access caller-supplied filenames, bypassing the sandbox intended to confine file access to designated data roots. This vulnerability can expose sensitive file content to unauthorized actors in multi-tenant or web-based pipelines where user-influenced filenames are passed to the loader. The impact is limited to read-only access to file content.

### 125. CVE-2026-12864｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:24.150)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:24.150 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：In NLTK version 3.10.0-rc1, the grammar-generation function in the `nltk/parse/generate.py` module is vulnerable to uncontrolled resource consumption (CWE-400). By default, the function uses a large depth and applies no limit on the number of sentences generated, allowing a recursive grammar to produce an exponential or doubly-exponential number of derivations. This can result in a denial of service (DoS) condition, where the process hangs indefinitely or exhausts memory. The vulnerability can be triggered by a small, untrusted recursive grammar input, requiring no authentication, user interaction, or non-default configuration.

### 126. CVE-2026-12835｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:22.990)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:22.990 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in its downloader's stale-cleanup routine. The vulnerability arises from a lexical containment check that does not resolve symlinks, allowing an attacker to exploit a recursive deletion operation. If the unzip directory is a symlink pointing outside the download directory, the cleanup process recursively deletes the symlink's target, leading to arbitrary file and directory deletion outside the intended scope. This issue can result in the destruction of user data, removal of configuration or security-relevant files, and denial of service. Exploitation requires write access to a shared download directory and the victim running the normal download for the affected package.

### 127. CVE-2026-12792｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:22.170)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:22.170 / 2026-12-23T16:19:43.000
- **官方描述（原文）**：In NLTK version 3.10.0-rc1, the BNC, CHILDES, and Semcor XML corpus readers bypass the file-access sandbox by passing file path pointers directly to the standard library XML parser. This bypasses the symlink-resolving containment check, allowing symlinks within the corpus root to point to files outside the root. If a victim loads an attacker-supplied corpus directory containing such symlinks, the readers disclose the full content of the targeted files. This vulnerability allows unauthorized disclosure of files accessible to the application's process, violating the intended sandbox restrictions.

### 128. CVE-2026-12791｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:21.927)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 4.7 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:21.927 / 2026-12-23T16:19:42.850
- **官方描述（原文）**：A vulnerability in NLTK version 3.10.0-rc1 allows for a path traversal attack due to a mismatch in path normalization between the centralized validator and the standard library ZIP extraction. This issue occurs in the hardened extractor's `extract` and `extract-all` methods, where a member path containing a dot-dot component is validated differently than it is written. An attacker can exploit this vulnerability to perform an arbitrary file write outside the intended extraction root with attacker-controlled content. This can lead to further exploitation, such as targeting user-writable startup, configuration, or plugin files for code execution. The vulnerability requires a pre-existing symlink under the extraction root and a malicious archive with a crafted member path containing an interior dot-dot component.

### 129. CVE-2026-12790｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:21.750)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:21.750 / 2026-12-23T16:19:42.707
- **官方描述（原文）**：NLTK version 3.10.0-rc1 is affected by an unbounded recursion vulnerability in the PorterStemmer's consonant test. When processing a token consisting of consecutive 'y' characters, the recursion depth can exceed the Python interpreter's recursion limit, resulting in an uncaught recursion error. This can lead to a denial of service (DoS) condition, as the process or worker handling the request crashes. The vulnerability can be exploited by submitting a single oversized token to any application that uses the PorterStemmer to process untrusted text, such as in search indexing or natural language processing pipelines.

### 130. CVE-2026-12642｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:20.790)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:20.790 / 2026-12-23T16:19:41.140
- **官方描述（原文）**：NLTK version 3.10.0 is vulnerable to a denial of service (DoS) attack due to uncontrolled recursion in its recursive-descent parsers and tree traversals. The vulnerability allows attacker-supplied input to cause unbounded recursion, leading to an uncaught RecursionError that crashes the application. Affected components include the logic parser, feature-structure reader, feature-grammar reader, dependency-graph tree builder, and tree display and comparison paths. Payloads as small as a few hundred bytes to approximately 10 KB can trigger the issue, with crashes occurring during parsing or subsequent operations such as display, logging, or equality comparisons. No authentication or non-default configuration is required to exploit this vulnerability.

### 131. CVE-2026-12640｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:20.477)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:20.477 / 2026-12-23T16:19:40.860
- **官方描述（原文）**：NLTK version 3.10.0 is vulnerable to a denial of service (DoS) attack due to XML entity expansion in its corpus readers. The vulnerability arises from the use of the standard library xml.etree.ElementTree for parsing untrusted corpus XML files, which allows internal entity expansion. This can lead to a Billion-Laughs attack, causing memory exhaustion. Affected methods include `xml()`, `words()`, and `raw()` in the XMLCorpusReader class and other related readers. An attacker can exploit this vulnerability by providing a malicious XML corpus file with nested-entity DTDs, resulting in significant memory amplification and potential out-of-memory termination of the application. No authentication or non-default configuration is required for exploitation.

### 132. CVE-2026-12638｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:20.150)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:20.150 / 2026-12-23T16:19:40.580
- **官方描述（原文）**：NLTK version 3.10.0 is vulnerable to a denial of service (DoS) attack due to improper handling of highly compressed data. The library does not enforce limits on uncompressed size or compression ratio when reading or extracting zip members. This allows a small, maliciously crafted archive to expand to arbitrary memory or disk usage. Memory exhaustion can occur when the zip path pointer's open() method reads the full member into memory, or when the on-demand zip file's read() method performs an unbounded read. Disk exhaustion can occur when the downloader's unzip routine extracts members without size caps. These vulnerabilities can be exploited when reading a zip-backed corpus from an untrusted source, downloading from a malicious mirror, or when a malicious zip file is placed in a shared NLTK data directory.

### 133. CVE-2026-12075｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:19.500)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:19.500 / 2026-12-23T17:18:04.377
- **官方描述（原文）**：A vulnerability in nltk version 3.9.4 allows a DNS rebinding attack to bypass the SSRF filter in `nltk.pathsec.urlopen`, which is used by `nltk.download` and `nltk.data.load`. The SSRF filter, even in strict ENFORCE mode, fails to prevent this bypass due to independent hostname resolution during validation and connection phases. An attacker controlling DNS for a hostname can return a public IP during validation and an internal or loopback IP during connection, enabling full-response SSRF. This vulnerability can expose sensitive internal resources, such as cloud instance metadata services, potentially leading to cloud account compromise.

### 134. CVE-2026-12074｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:19.340)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 6.2 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:19.340 / 2026-12-23T17:18:04.233
- **官方描述（原文）**：A vulnerability in nltk version 3.9.4 allows for path traversal in the FramenetCorpusReader.frame() method. The caller-supplied frame name is interpolated into a file path that is read using the built-in open() function, bypassing the nltk.pathsec sandbox, even when ENFORCE=True is set. This allows an attacker to read arbitrary XML files outside the intended corpus root, with their parsed content returned to the caller. The vulnerability also affects the doc() and lexical-unit file loader methods, which can be exploited via a malicious or crafted corpus index. This issue poses a significant risk in scenarios where untrusted input is routed into the affected methods or when untrusted FrameNet corpora are loaded.

### 135. CVE-2026-12072｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:19.180)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 4.7 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:19.180 / 2026-12-23T17:18:04.087
- **官方描述（原文）**：A vulnerability in NKJPCorpusReader in nltk/nltk version 3.9.4 allows for path traversal and symlink following, enabling out-of-sandbox arbitrary file reads. The issue arises because caller-supplied fileids or root values are concatenated and opened with the built-in open() function without containment checks. This bypasses the nltk.pathsec sandbox, even when ENFORCE=True is set. Attackers can exploit this vulnerability to read files outside the intended corpus root, including sensitive files, by passing specially crafted fileids or symlinks. The vulnerability also provides a filesystem reconnaissance primitive by disclosing the existence and readability of arbitrary files.

### 136. CVE-2026-12061｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:19.000)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:19.000 / 2026-12-23T17:18:03.937
- **官方描述（原文）**：A Regular Expression Denial of Service (ReDoS) vulnerability exists in nltk/nltk version 3.9.4, specifically in the ReviewsCorpusReader module. The vulnerability arises from an unbounded feature-label sub-pattern in the FEATURES regex, which backtracks quadratically on a long bracket-less line. This allows an attacker to craft a single malicious line in a reviews corpus that causes the reviews(), features(), and sents() methods to consume CPU resources quadratically in relation to the line length. This can result in a denial of service, particularly in applications that process untrusted or user-supplied corpus content. The issue is resolved in version v3.10.0-rc1.

### 137. CVE-2026-102753｜appneta / tcpreplay
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T18:19:15.243)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.6 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T18:19:15.243 / 2026-12-23T19:18:04.117
- **官方描述（原文）**：Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.4 and earlier, and version 4.6.0-beta1, Tcpreplay misjudges IPv6 header boundaries while locating the transport-layer header. Processing a capture containing malformed IPv6 packets can cause a heap out-of-bounds read and crash the program. The read occurs in get_layer4_v6 during parsing of captured traffic. Versions 4.5.5 and 4.6.0-beta2 fix the issue.

### 138. CVE-2026-158549｜Hippyll / StaffManagementSystem
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T18:19:24.757)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T18:19:24.757 / 2026-12-23T19:18:23.727
- **官方描述（原文）**：A security vulnerability has been detected in Hippyll StaffManagementSystem up to e86f42664ccfff9bcc515503ae68de28d811b74f. Affected by this vulnerability is the function handlePrintStaffInfo of the file server/handleClient.c. Such manipulation of the argument staffname leads to authorization bypass. The attack may be performed from remote. The exploit has been disclosed publicly and may be used. This product utilizes a rolling release system for continuous delivery, and as such, version information for affected or updated releases is not disclosed. The project was informed of the problem early through an issue report but has not responded yet.

### 139. CVE-2026-158183｜Tencent / TNN
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T08:20:07.760)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00432 / percentile=0.3909
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T08:20:07.760 / 2026-12-23T13:18:21.920
- **官方描述（原文）**：A vulnerability was determined in Tencent TNN up to 0.3.0. Affected by this vulnerability is the function tnn::ncnn::Deserializer::GetRaw in the library source/tnn/interpreter/ncnn/serializer.h of the component Deserializer. This manipulation of the argument weight_data_size causes heap-based buffer overflow. It is possible to initiate the attack remotely. The exploit has been publicly disclosed and may be utilized. The vendor explains: "The framework’s security model treats local model files as trusted inputs, operating on the assumption that users will only load models they have trained themselves or verified. Within this trust boundary, the framework does not perform additional validation of the contents of these model files."

### 140. CVE-2026-158157｜infosave2007 / Amnezia VPN Web Panel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T07:18:08.357)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00484 / percentile=0.43313
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T07:18:08.357 / 2026-12-23T13:18:21.687
- **官方描述（原文）**：A flaw has been found in infosave2007 Amnezia VPN Web Panel up to 2.0.1. This vulnerability affects the function verify/createApiToken/revokeApiToken of the file inc/JWT.php of the component JWT API Token Authentication. This manipulation causes session expiration. It is possible to initiate the attack remotely. The exploit has been published and may be used.

### 141. CVE-2026-158154｜infosave2007 / Amnezia VPN Web Panel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T07:18:07.080)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.02603 / percentile=0.86255
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T07:18:07.080 / 2026-12-23T13:18:21.463
- **官方描述（原文）**：A weakness has been identified in infosave2007 Amnezia VPN Web Panel 2.0.0/2.0.1. Affected by this vulnerability is the function applyBackupData of the file inc/VpnServer.php of the component Backup Import Endpoint. Executing a manipulation of the argument container_name can lead to os command injection. The attack can be executed remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 142. CVE-2026-15225｜huggingface / huggingface/transformers
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:44.783)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 2.5 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:44.783 / 2026-12-23T15:20:21.210
- **官方描述（原文）**：A vulnerability in huggingface/transformers v5.12.1 allows path traversal via the `transformers_weights` configuration field in the `from_pretrained` method. The issue arises when a model configuration specifies a weights-filename field, which is joined onto the model directory and opened without proper validation. This allows a malicious local model directory to cause the loader to open checkpoint-format files outside the model directory. The vulnerability can lead to cross-tenant weight disclosure in multi-tenant model hosting scenarios, weight-source confusion, out-of-directory checkpoint reads, and filesystem reconnaissance through a file-existence oracle for arbitrary checkpoint-format paths.

### 143. CVE-2026-12831｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:22.673)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 2.5 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:22.673 / 2026-12-23T16:19:43.450
- **官方描述（原文）**：NLTK version 3.10.0-rc1 contains a vulnerability in the custom_distance utility where it opens a caller-supplied filename using the built-in open function instead of routing through the library's centralized file-access sentinel. This bypasses the file-access enforcement policy, allowing unauthorized reads of arbitrary local files accessible to the process. This vulnerability is particularly impactful in multi-tenant or web-based pipelines where a sandbox is expected to confine file access to designated data roots. The issue is read-only and depends on configurations where user-supplied filenames are programmatically passed to the function.

### 144. CVE-2026-12639｜nltk / nltk/nltk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T14:19:20.313)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 3.3 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T14:19:20.313 / 2026-12-23T16:19:40.717
- **官方描述（原文）**：A Regular Expression Denial of Service (ReDoS) vulnerability exists in NLTK version 3.10.0 within the SensevalCorpusReader._fixXML function. The vulnerability arises from a quadratic regular expression substitution in the _fixXML() helper function, which is used to normalize Senseval's pseudo-XML before parsing. This substitution can lead to excessive CPU consumption when processing specially crafted corpus files. An attacker can exploit this vulnerability by providing a malicious Senseval-format corpus file, causing significant delays or service disruption. This issue affects applications that load and process untrusted or user-supplied Senseval-format corpora using the instances(), raw(), or bundled senseval corpus accessors.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-156441｜Quantum / CatDV
- **Title**：Quantum CatDV Server Missing Authentication for Critical Function Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00817 / percentile=0.59096
- **CISA KEV**：listed=true / date_added=2026-12-23 / due_date=2026-12-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Quantum CatDV Server contains a missing authentication for critical function vulnerability that allows a remote unauthenticated attacker to create a user account, including an administrator account, and use the account to obtain authenticated access to the application.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-144980｜Six Apart / Movable Type
- **Title**：Six Apart Movable Type Observable Discrepancy Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00759 / percentile=0.5719
- **CISA KEV**：listed=true / date_added=2026-12-23 / due_date=2026-12-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Six Apart Movable Type contains an observable discrepancy vulnerability in its Data API that allows a remote, unauthenticated attacker to obtain sensitive information through list endpoints.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-125615｜Six Apart / Movable Type
- **Title**：Six Apart Movable Type OS Command Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.26413 / percentile=0.98109
- **CISA KEV**：listed=true / date_added=2026-12-23 / due_date=2026-12-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Six Apart Movable Type contains an OS command injection vulnerability in mt-wizard.cgi that allows an unauthenticated remote attacker to execute arbitrary operating system commands by sending a specially crafted request.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-156442｜Quantum / CatDV
- **Title**：Quantum CatDV Server Improper Neutralization of Special Elements used in an SQL Command Vulnerability
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：0.00457 / percentile=0.41259
- **CISA KEV**：listed=true / date_added=2026-12-23 / due_date=2026-12-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Quantum CatDV Server contains an improper neutralization of special elements used in an SQL command vulnerability that allows a highly privileged authenticated user to impact application confidentiality and integrity over the network.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-158539 | P3 / 38 | D-Link / DIR-823X | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14284 | P3 / 38 | keras-team / keras-team/keras | v3.0 9.8 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-18339 | WATCH / 30 | keras-team / keras-team/keras | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-158991 | WATCH / 30 | jez500 / PriceBuddy | v4.0 8.3 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-158943 | WATCH / 30 | rohitg00 / agentmemory | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-158886 | WATCH / 30 | Osmocom / libosmocore | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-158880 | WATCH / 30 | tirth8205 / code-review-graph | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-158544 | WATCH / 30 | TOTOLINK / A950RG | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-158536 | WATCH / 30 | TOTOLINK / N300RT | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-158533 | WATCH / 30 | TOTOLINK / N350RT | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-158317 | WATCH / 30 | karakeep-app / karakeep | v3.1 8.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156610 | WATCH / 30 | SolDevelo / Worklogs - Time Tracking and Reports for Jira Data Center | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-15364 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-15363 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14599 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14598 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14597 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14595 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14594 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14593 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14591 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14590 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14589 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14588 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14579 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-14578 | WATCH / 30 | nltk / nltk/nltk | v3.0 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：26。
- EPSS 未確認：26；Exploitation status 未確認：0。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-24T06:55:17.952988+00:00`；Delta generated at：`2026-12-24T06:55:17.952988+00:00`。

---

## 可驗證資料來源

- **CVE-2026-156441** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156441) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156441) · [Vendor / Advisory (quantum.com)](https://www.quantum.com/en/service-support/downloads-and-firmware/catdv) · [Vendor / Advisory (squarebox.com)](https://www.squarebox.com/download/ServerReleaseNotes.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-144980** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144980) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144980) · [Vendor / Advisory (sixapart.jp)](https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-125615** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125615) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-125615) · [Vendor / Advisory (sixapart.jp)](https://www.sixapart.jp/movabletype/news/2026/12/01-1100.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-156442** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156442) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156442) · [Vendor / Advisory (quantum.com)](https://www.quantum.com/en/service-support/downloads-and-firmware/catdv) · [Vendor / Advisory (squarebox.com)](https://www.squarebox.com/download/ServerReleaseNotes.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-158539** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158539)
- **CVE-2026-14284** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14284)
- **CVE-2026-18339** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18339)
- **CVE-2026-158991** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158991)
- **CVE-2026-158943** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158943)
- **CVE-2026-158886** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158886)
- **CVE-2026-158880** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158880)
- **CVE-2026-158544** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158544)
- **CVE-2026-158536** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158536)
- **CVE-2026-158533** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158533)
- **CVE-2026-158317** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158317)
- **CVE-2026-156610** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156610)
- **CVE-2026-15364** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-15364)
- **CVE-2026-15363** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-15363)
- **CVE-2026-14599** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14599)
- **CVE-2026-14598** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14598)
- **CVE-2026-14597** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14597)
- **CVE-2026-14595** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14595)
- **CVE-2026-14594** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14594)
- **CVE-2026-14593** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14593)
- **CVE-2026-14591** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14591)
- **CVE-2026-14590** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14590)
- **CVE-2026-14589** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14589)
- **CVE-2026-14588** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14588)
- **CVE-2026-14579** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14579)
- **CVE-2026-14578** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14578)
- **CVE-2026-14577** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14577)
- **CVE-2026-14576** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14576)
- **CVE-2026-13263** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13263)
- **CVE-2026-13123** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13123)
- **CVE-2026-12929** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12929)
- **CVE-2026-12928** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12928)
- **CVE-2026-12886** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12886)
- **CVE-2026-12873** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12873)
- **CVE-2026-12871** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12871)
- **CVE-2026-12870** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12870)
- **CVE-2026-12861** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12861)
- **CVE-2026-12840** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12840)
- **CVE-2026-12839** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12839)
- **CVE-2026-12838** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12838)
- **CVE-2026-12837** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12837)
- **CVE-2026-12836** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12836)
- **CVE-2026-12833** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12833)
- **CVE-2026-12830** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12830)
- **CVE-2026-12829** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12829)
- **CVE-2026-12678** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12678)
- **CVE-2026-12677** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12677)
- **CVE-2026-12676** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12676)
- **CVE-2026-12675** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12675)
- **CVE-2026-12674** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12674)
- **CVE-2026-12641** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12641)
- **CVE-2026-12637** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12637)
- **CVE-2026-12499** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12499)
- **CVE-2026-10614** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-10614)
- **CVE-2026-19495** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-19495)
- **CVE-2026-19235** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-19235)
- **CVE-2026-19180** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-19180)
- **CVE-2026-17205** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-17205)
- **CVE-2026-16995** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-16995)
- **CVE-2026-16820** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-16820)
- **CVE-2026-159194** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159194)
- **CVE-2026-159174** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159174)
- **CVE-2026-159160** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159160)
- **CVE-2026-159159** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159159)
- **CVE-2026-159153** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159153)
- **CVE-2026-159152** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159152)
- **CVE-2026-159138** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159138)
- **CVE-2026-159120** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159120)
- **CVE-2026-158987** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158987)
- **CVE-2026-158986** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158986)
- **CVE-2026-158947** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158947)
- **CVE-2026-158933** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158933)
- **CVE-2026-158924** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158924)
- **CVE-2026-158923** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158923)
- **CVE-2026-158921** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158921)
- **CVE-2026-158912** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158912)
- **CVE-2026-158897** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158897)
- **CVE-2026-158883** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158883)
- **CVE-2026-158879** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158879)
- **CVE-2026-158827** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158827)
- **CVE-2026-158813** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158813)
- **CVE-2026-158779** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158779)
- **CVE-2026-158540** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158540)
- **CVE-2026-158537** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158537)
- **CVE-2026-158535** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158535)
- **CVE-2026-158191** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158191)
- **CVE-2026-157122** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157122) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-157122)
- **CVE-2026-157121** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157121) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-157121)
- **CVE-2026-155832** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155832)
- **CVE-2026-155818** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155818)
- **CVE-2026-155723** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155723)
- **CVE-2026-154989** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154989)
- **CVE-2026-154967** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154967)
- **CVE-2026-154786** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154786)
- **CVE-2026-144413** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144413) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144413)
- **CVE-2026-133008** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133008) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133008)
- **CVE-2026-13261** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13261)
- **CVE-2026-125351** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125351)
- **CVE-2026-123821** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123821)
- **CVE-2026-102883** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102883)
- **CVE-2026-158988** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158988)
- **CVE-2026-158958** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158958)
- **CVE-2026-158955** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158955)
- **CVE-2026-158877** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158877)
- **CVE-2026-158830** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158830)
- **CVE-2026-158824** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158824)
- **CVE-2026-158800** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158800)
- **CVE-2026-158780** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158780)
- **CVE-2026-158552** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158552)
- **CVE-2026-158321** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158321)
- **CVE-2026-153512** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153512)
- **CVE-2026-15224** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-15224)
- **CVE-2026-13124** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13124)
- **CVE-2026-13118** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13118)
- **CVE-2026-12926** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12926)
- **CVE-2026-12919** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12919)
- **CVE-2026-12890** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12890)
- **CVE-2026-128861** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128861)
- **CVE-2026-12868** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12868)
- **CVE-2026-12867** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12867)
- **CVE-2026-12864** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12864)
- **CVE-2026-12835** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12835)
- **CVE-2026-12792** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12792)
- **CVE-2026-12791** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12791)
- **CVE-2026-12790** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12790)
- **CVE-2026-12642** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12642)
- **CVE-2026-12640** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12640)
- **CVE-2026-12638** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12638)
- **CVE-2026-12075** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12075)
- **CVE-2026-12074** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12074)
- **CVE-2026-12072** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12072)
- **CVE-2026-12061** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12061)
- **CVE-2026-102753** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102753)
- **CVE-2026-158549** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158549)
- **CVE-2026-158183** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158183) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-158183)
- **CVE-2026-158157** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158157) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-158157)
- **CVE-2026-158154** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158154) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-158154)
- **CVE-2026-15225** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-15225)
- **CVE-2026-12831** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12831)
- **CVE-2026-12639** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-12639)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
