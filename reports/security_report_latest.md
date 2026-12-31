# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**130** 筆符合目前門檻的重要變化；事件統計：CVSS_CHANGED=3、NEW_CVE=119、NEW_KEV=8。
- Intelligence 候選：**30** 筆；P1 **8**、P2 **0**、P3 **4**、WATCH **18**。
- Baseline：state / generated_at=2026-12-30T07:29:55.149834+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-94182、CVE-2026-160619、CVE-2026-13403、CVE-2026-107105、CVE-2026-107101。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **130** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-94182｜PaperCut / PaperCut NG/MF
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.0076 / percentile=0.5711
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-02
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-10T05:20:13.563 / 2026-12-31T05:19:38.693
- **官方描述（原文）**：PaperCut NG/MF contains a weak authentication vulnerability in its Release Station XML-RPC functionality that can allow an unauthenticated remote attacker to obtain a valid authentication token and access protected application functionality.

### 2. CVE-2026-160619｜PaperCut / MF
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01479 / percentile=0.75516
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-02
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-29T00:18:45.793 / 2026-12-31T05:19:36.863
- **官方描述（原文）**：PaperCut MF contains a deserialization of untrusted data vulnerability that can allow an attacker able to place a crafted file in a sensitive location to execute arbitrary code with Application Server privileges.

### 3. CVE-2026-13403｜Trellix / Trellix HX Console
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：0.00679 / percentile=0.54019
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-02
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-14T20:18:34.073 / 2026-12-31T05:19:36.080
- **官方描述（原文）**：Trellix HX Console contains a server-side request forgery vulnerability in an unauthenticated PDF generation endpoint. An unauthenticated remote attacker can supply an arbitrary code query parameter that causes server-side requests and permits arbitrary command execution. This vulnerability can be chained with CVE-2026-107101 and CVE-2026-107105.

### 4. CVE-2026-107105｜Trellix / Trellix HX Console
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00798 / percentile=0.58412
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-02
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-14T20:18:33.527 / 2026-12-31T05:19:35.630
- **官方描述（原文）**：Trellix HX Console contains an authentication bypass using an alternate path or channel vulnerability. An unauthenticated remote attacker with network access to an affected HX Console may send specially crafted data to bypass application authorization controls and upload arbitrary files to the security-content update directory. This vulnerability can be chained with CVE-2026-107101 and CVE-2026-13403.

### 5. CVE-2026-107101｜Trellix / Trellix HX Console
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00808 / percentile=0.58717
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-02
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-14T20:18:33.380 / 2026-12-31T05:19:34.173
- **官方描述（原文）**：Trellix HX Console contains an authentication bypass by spoofing vulnerability caused by improper Host header validation. An unauthenticated remote attacker can inject a crafted Host header to bypass authentication and gain access to protected information. This vulnerability can be chained with CVE-2026-107105 and CVE-2026-13403.

### 6. CVE-2026-160616｜PaperCut / PaperCut NG/MF
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.0054 / percentile=0.46749
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-29T00:18:45.430 / 2026-12-31T05:19:36.530
- **官方描述（原文）**：PaperCut NG/MF contains an insufficient granularity of access control vulnerability in an external API that allows an authenticated nonprivileged attacker to modify restricted configuration and security settings.

### 7. CVE-2026-149566｜Broadcom / VMware vCenter
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.2 (HIGH)
- **EPSS**：0.01263 / percentile=0.71444
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-02
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-17T17:20:29.443 / 2026-12-31T05:19:36.260
- **官方描述（原文）**：Broadcom VMware vCenter contains an OS command injection vulnerability in the sendmail workflow that allows an authenticated attacker with administrative privileges and network access to execute arbitrary commands on vCenter.

### 8. CVE-2026-160618｜PaperCut / NG/MF
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 5.9 (MEDIUM)
- **EPSS**：0.00613 / percentile=0.5077
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-29T00:18:45.673 / 2026-12-31T05:19:36.707
- **官方描述（原文）**：PaperCut MF contains an external control of file name or path vulnerability that can allow a privileged attacker to write attacker-controlled content to locations writable by the Application Server account.

### 9. CVE-2026-162631｜eProsima / Fast-DDS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T18:19:39.847)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T18:19:39.847 / 2026-12-30T21:18:54.777
- **官方描述（原文）**：eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, a remote unauthenticated sender can include a malformed EDS_* static endpoint property in an SPDP DATA(p) participant announcement when Static Endpoint Discovery is enabled. EDPStaticProperty::fromProperty parses an unbounded number of dot-separated integer segments into a four-byte entity ID, and an unsigned index underflow permits attacker-controlled writes beyond that stack buffer, causing a crash and potentially code execution. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### 10. CVE-2026-162129｜Vantiva / SBG10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T12:19:21.480)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T12:19:21.480 / 2026-12-30T19:18:34.077
- **官方描述（原文）**：A security flaw has been discovered in Vantiva SBG10 9.1.103AA72. This issue affects the function cmWEB_ValidCredential in the library libarris_web.so of the component CM Web UI credential handler. Performing a manipulation of the argument credential results in stack-based buffer overflow. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks. The vendor explains: "The cited SURFboard device is no longer supported or in production and is not sold through our authorized retail channels. Units may still be available through third-party sellers; however, such sales do not change the device's support status or extend its product lifecycle. Because the device is out of support, we do not provide ongoing maintenance, security updates, or firmware updates for it. We recommend replacing it with a currently supported product." This vulnerability only affects products that are no longer supported by the maintainer.

### 11. CVE-2026-162124｜Universidad de Chile / SUCHAI Flight Software
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T11:18:02.397)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T11:18:02.397 / 2026-12-30T16:19:14.907
- **官方描述（原文）**：A flaw has been found in Universidad de Chile SUCHAI Flight Software up to 3.0.0.rc-2. Affected is the function tm_merge_file of the file src/system/cmdTM.c. Executing a manipulation of the argument file_name can lead to os command injection. The attack may be launched remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 12. CVE-2026-162121｜Mercury / MAC1200R
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:09.207)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02824 / percentile=0.87437
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:09.207 / 2026-12-30T16:19:14.683
- **官方描述（原文）**：A weakness has been identified in Mercury MAC1200R 2.0_150228/2.0_161124. The impacted element is an unknown function of the file /bin/ated. This manipulation causes os command injection. The attack can be initiated remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 13. CVE-2026-162669｜LibVNC / LibVNCServer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T19:18:46.307)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T19:18:46.307 / 2026-12-31T02:19:28.030
- **官方描述（原文）**：LibVNCServer through 0.9.15 contains a heap-based buffer overflow in server-side scaling because rfbNewFramebuffer() does not invalidate cached scaled screens reused by rfbScalingFind(). Clients requesting scaling via SetScale or PalmVNCSetScaleFactor can trigger out-of-bounds writes in rfbScaledScreenUpdateRect() after framebuffer format changes, crashing the server or executing code.

### 14. CVE-2026-162657｜samanhappy / mcphub
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T19:18:43.977)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T19:18:43.977 / 2026-12-30T21:18:59.857
- **官方描述（原文）**：MCPHub 0.12.6 before 1.3.2 contains a regular expression injection vulnerability in the prompts/get handler in src/services/mcpPrompts.ts, allowing authenticated clients to cause denial of service. Attackers can send prompts/get requests with catastrophic-backtracking argument names interpolated unescaped into RegExp, blocking the Node.js event loop for all sessions.

### 15. CVE-2026-162648｜eProsima / Fast-DDS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T18:19:41.580)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T18:19:41.580 / 2026-12-30T21:18:57.250
- **官方描述（原文）**：eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, a remote unauthenticated client can open many idle connections to a plain TCP listener, consuming one thread and file descriptor per connection without a pending-connection cap or effective idle cleanup. The resources remain pinned and escalating connections can cause an unhandled thread-creation exception that terminates the participant. This issue is mitigated in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3 when TLS client certificate verification is enabled as documented.

### 16. CVE-2026-162588｜pdm-project / pdm
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T16:19:26.707)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T16:19:26.707 / 2026-12-30T21:18:52.230
- **官方描述（原文）**：PDM 2.7.0 before 2.30.0 contains an external control of configuration vulnerability in Core._inject_cli_args() that injects pyproject.toml [tool.pdm.options] arguments into any subcommand. Attackers can lure users into running pdm config or pdm self in a malicious repository to overwrite global settings like pypi.url or install attacker-chosen packages.

### 17. CVE-2026-162582｜feathersjs / @feathersjs/knex
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T16:19:25.573)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T16:19:25.573 / 2026-12-30T21:18:50.980
- **官方描述（原文）**：Feathers @feathersjs/knex before 5.1.0 contains an information disclosure vulnerability that allows authenticated users to read protected fields by aliasing columns in the $select query filter. Attackers can supply entries like 'password as x' that knex parses as aliased columns, exposing password hashes or reset tokens hidden by resolveExternal or protect.

### 18. CVE-2026-162564｜UPC / Ravada
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T16:19:21.873)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.9 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T16:19:21.873 / 2026-12-30T17:18:18.360
- **官方描述（原文）**：UPC Ravada contains an unauthenticated remote code execution vulnerability in the rvd_front web frontend. The /login_openid endpoint trusts client-supplied OIDC_CLAIM_preferred_username and OIDC_CLAIM_at_hash HTTP request headers without validating an OpenID Connect token, allowing a remote attacker to obtain a session as an arbitrary existing user or, when automatic user creation is enabled (the default), as a newly created user. The /user_settings endpoint then stores the language parameter without validation and passes it to the languages() helper of Mojolicious::Plugin::I18N, which interpolates the value into a Perl string eval. By supplying a crafted language value containing a double quote, an attacker can execute arbitrary Perl code and operating system commands with the privileges of the rvd_front process.

### 19. CVE-2026-162535｜cas-bigdatalab / piflow
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T14:21:06.513)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T14:21:06.513 / 2026-12-30T15:18:12.250
- **官方描述（原文）**：Piflow 2.0.0 through 2.0.1 contains a missing authentication vulnerability in download_workspace_file() that allows unauthenticated attackers to read workspace files. Attackers can send GET /workspace/download requests with another user's user_id and relative path parameters to retrieve files from private workspaces.

### 20. CVE-2026-162433｜christianhelle / refitter
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T12:19:27.857)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T12:19:27.857 / 2026-12-30T15:18:11.393
- **官方描述（原文）**：Refitter before 2.4.1 contains a code injection vulnerability that allows attackers to inject C# code by supplying unescaped OpenAPI schema property names, discriminator values, defaults, or enum entries. Attackers can craft an OpenAPI document that injects code such as a [ModuleInitializer] method, executing in the build environment and in applications loading the generated assembly.

### 21. CVE-2026-162177｜Mercury / MNVR816
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T15:18:10.977)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T15:18:10.977 / 2026-12-30T16:19:16.183
- **官方描述（原文）**：A vulnerability was detected in Mercury MNVR816 3.0.1.0.6. This vulnerability affects unknown code of the file /usr/bin/dsd. The manipulation of the argument timezone results in stack-based buffer overflow. It is possible to launch the attack remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 22. CVE-2026-162133｜Achal Dhir / Open DHCP Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T13:18:13.390)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T13:18:13.390 / 2026-12-30T16:19:15.537
- **官方描述（原文）**：A flaw has been found in Achal Dhir Open DHCP Server 2.01. This affects the function procHTTP of the file OpenDHCPServer.cpp of the component HTTP Interface. This manipulation causes missing release of resource. The attack may be initiated remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 23. CVE-2026-162047｜3cky / mbusd
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T08:19:37.800)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：0.00703 / percentile=0.55007
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T08:19:37.800 / 2026-12-30T16:19:14.137
- **官方描述（原文）**：A vulnerability was found in 3cky mbusd up to 0.5.3. Affected is the function conn_loop of the file src/conn.c of the component TTY response parser. The manipulation results in out-of-bounds read. The attack can be executed remotely. The exploit has been made public and could be used. Upgrading to version 0.5.4 is able to address this issue. The patch is identified as 76109477ae6e9e975d82a799a6138b15f004af50. Upgrading the affected component is recommended.

### 24. CVE-2026-82030｜invoiceninja / invoiceninja
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T18:19:44.377)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T18:19:44.377 / 2026-12-30T18:19:44.377
- **官方描述（原文）**：Invoice Ninja through 5.14.3 contains a two-factor authentication bypass vulnerability in the OAuth login endpoint POST /api/v1/oauth_login. The password login calls verifyTwoFactor() before returning an API token, but the Google, Microsoft, and Apple sign-in paths in existingOauthUser(), handleGoogleOauth(), and loginOrCreateFromSocialite() log the user in and return an API token without checking whether the account has two-factor authentication enabled. Attackers who obtain a valid sign-in token for the victim's linked Google, Microsoft, or Apple identity can log in without the one-time password and gain full access to the victim's Invoice Ninja account.

### 25. CVE-2026-71999｜Robustel / M1200
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T17:18:20.977)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T17:18:20.977 / 2026-12-30T17:18:20.977
- **官方描述（原文）**：Robustel M1200 firmware before 5.3.7 contains an OS command injection vulnerability in the /weblogin endpoint that allows unauthenticated remote attackers to execute arbitrary commands as root. When username validation or authentication fails, weblogin.lua concatenates the original, unvalidated username parameter into a double-quoted argument of a /usr/bin/black_box command run through os.execute, where shell command substitution remains active. Attackers can send a login request with a username containing $(...) command substitution to execute commands in the root nginx process.

### 26. CVE-2026-68774｜Siemens / RUGGEDCOM RMC8388 V5.X
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T21:19:09.243)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T21:19:09.243 / 2026-12-30T21:19:09.243
- **官方描述（原文）**：A vulnerability has been identified in RUGGEDCOM RMC8388 V5.X (All versions < V5.10.0), RUGGEDCOM RS416Pv2 V5.X (All versions < V5.10.0), RUGGEDCOM RS416v2 V5.X (All versions < V5.10.0), RUGGEDCOM RS900 (32M) V5.X (All versions < V5.10.0), RUGGEDCOM RS900G (32M) V5.X (All versions < V5.10.0), RUGGEDCOM RSG2100 (32M) V5.X (All versions < V5.10.0), RUGGEDCOM RSG2100P (32M) V5.X (All versions < V5.10.0), RUGGEDCOM RSG2288 V5.X (All versions < V5.10.0), RUGGEDCOM RSG2300 V5.X (All versions < V5.10.0), RUGGEDCOM RSG2300P V5.X (All versions < V5.10.0), RUGGEDCOM RSG2488 V5.X (All versions < V5.10.0), RUGGEDCOM RSG907R (All versions < V5.10.0), RUGGEDCOM RSG908C (All versions < V5.10.0), RUGGEDCOM RSG909R (All versions < V5.10.0), RUGGEDCOM RSG910C (All versions < V5.10.0), RUGGEDCOM RSG920P V5.X (All versions < V5.10.0), RUGGEDCOM RSL910 (All versions < V5.10.0), RUGGEDCOM RST2228 (All versions < V5.10.0), RUGGEDCOM RST2228P (All versions < V5.10.0), RUGGEDCOM RST916C (All versions < V5.10.0), RUGGEDCOM RST916P (All versions < V5.10.0). Affected devices do not properly validate the signature algorithm of TLS certificates, accepting certificates signed with cryptographically weak algorithms (MD5, SHA1_RSA, SHA224_RSA) during TLS handshake processing. This could allow an unauthenticated remote attacker to perform a man-in-the-middle attack against the TLS server of the affected device, compromising the confidentiality and integrity of communications.

### 27. CVE-2026-52351｜ILIAS / ILIAS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T04:18:04.780)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T04:18:04.780 / 2026-12-31T04:18:04.950
- **官方描述（原文）**：ILIAS before 9.20, 10 before 10.8 and 11 before 11.1 allows SQL injection in the MyStaff lists. ilTable2GUI::determineOffsetAndOrder() takes the sort field from an attacker-controlled table navigation request parameter, for example myst_lu_table_nav, and the in_array($order, $this->sortable_fields) allowlist is only applied when that parameter is empty, so setting it bypasses the allowlist. The unvalidated value is then concatenated into the ORDER BY clause of raw queries in ilMStListUsers::getData(), ilMStListCourses::getData(), and ilMStListCompetencesSkills::getData(). This allows arbitrary database content to be read, including password hashes and active session identifiers from usr_data and usr_session, which enables takeover of an administrator session. Because the manipulated sort value is persisted in the session by storeProperty(), the injected ORDER BY keeps executing on subsequent requests. (ILIAS 8 is also affected.)

### 28. CVE-2026-162920｜Yuzu tech / Kroki
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T05:19:38.447)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T05:19:38.447 / 2026-12-31T05:19:38.623
- **官方描述（原文）**：Kroki Server before 0.37.1 has an unauthenticated remote command execution vulnerability in the default TikZ rendering endpoint. Kroki removes PostScript specials only from the top-level DVI file before invoking dvisvgm. An attacker-controlled TeX document can write a virtual-font file in the renderer's permitted temporary working directory. dvisvgm resolves that file after Kroki's sanitizer has completed, and executes its character packet as a nested DVI fragment. A nested PostScript special can therefore reach the Ghostscript-backed handler and execute an attacker-supplied OS command. The issue is reachable through POST /tikz/svg without authentication in the stock official image with secure mode enabled. 0.37.1 fixes the issue by rendering the sanitized DVI from an attacker-free directory. Attack prerequisites are only network access to the default TikZ endpoint. No authentication, user interaction, unsafe-mode setting, plugin, account, companion service, or writable host mount is required. The impact is that an unauthenticated remote attacker can execute arbitrary commands as the kroki container user, compromising confidentiality, integrity, and availability within that account's authority. (Container escape, host compromise, and privilege escalation have not been demonstrated and are not claimed.)

### 29. CVE-2026-162918｜OpenSID / OpenSID
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T05:19:38.017)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T05:19:38.017 / 2026-12-31T05:19:38.017
- **官方描述（原文）**：OpenSID before 2607.0.1 exposes the PlaywrightController test-support endpoints (/playwright/artisan, /playwright/query, /playwright/select and /playwright/user) without any authentication or authorization check. The controller only verifies that ENVIRONMENT is "development" or "testing" (or that demo mode is enabled), so any remote unauthenticated attacker who can reach an instance running in such a configuration - which includes the project's Docker deployment, where CI_ENV is set to development - can invoke arbitrary Laravel Artisan commands and execute arbitrary SQL statements, including writes, against the application database. This permits disclosure and modification of all stored data (for example, user password hashes, the application key, SMTP credentials, and third-party API tokens) and execution of destructive commands such as migrate:fresh or db:wipe, resulting in a complete loss of confidentiality, integrity, and availability of the application and its database.

### 30. CVE-2026-162911｜MIKO / MikoPBX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T04:18:04.053)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T04:18:04.053 / 2026-12-31T04:18:04.053
- **官方描述（原文）**：MikoPBX 2021.1.54 before 2026.12.32 contains a dialplan injection vulnerability that allows unauthenticated attackers to inject Asterisk applications by embedding unfiltered SIP call data in ExecIf() and $[...] expressions. Attackers calling through a trunk can send a crafted caller number containing ')' and ':' characters to add a MixMonitor application that executes OS commands as root.

### 31. CVE-2026-162910｜MIKO / MikoPBX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T04:18:03.860)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T04:18:03.860 / 2026-12-31T04:18:03.860
- **官方描述（原文）**：MikoPBX 2026.1.223 before 2026.12.32 contains a stored cross-site scripting vulnerability that allows attackers with SIP extension credentials to inject scripts via the device User-Agent header. When administrators view the employee page, unescaped User-Agent values from getStatus and getHistory run in their session, enabling REST API calls including system:executeBashCommand as root.

### 32. CVE-2026-162901｜Dolibarr / dolibarr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T03:18:13.363)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T03:18:13.363 / 2026-12-31T03:18:13.823
- **官方描述（原文）**：Dolibarr ERP CRM 18.0.0 through 24.0.4 contains an authentication bypass vulnerability in google_oauthcallback.php that reads the id_token email claim without checking it exists. Unauthenticated attackers with any accepted Google account can supply a state parameter omitting the email scope, causing User::fetch() with an empty email to log them in as the single user, normally the administrator.

### 33. CVE-2026-162900｜wangwanjie / gately
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T03:18:13.170)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T03:18:13.170 / 2026-12-31T03:18:13.170
- **官方描述（原文）**：Gately 0.3.0 before 0.8.3 contains an authentication bypass vulnerability in GitHub sign-in that allows attackers to spoof allowed identities by matching numeric IDs. Attackers can register a GitHub account whose login name equals an allow-listed numeric account ID, which allowed() in internal/thirdauth/allow.go accepts, to obtain an administrator console session.

### 34. CVE-2026-162896｜oauth2-proxy / oauth2-proxy
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T03:18:12.383)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T03:18:12.383 / 2026-12-31T03:18:12.383
- **官方描述（原文）**：OAuth2 Proxy 7.5.1 before 7.15.5 contains an authentication bypass vulnerability that allows unauthenticated attackers to reach protected resources by exploiting inconsistent skip-auth path interpretation in isAllowedPath() and GetRequestPath(). Attackers can send paths with encoded dot segments, leading double slashes, or servlet matrix parameters that match --skip-auth-route or --skip-auth-regex exemptions while downstream components resolve them to protected resources.

### 35. CVE-2026-162892｜croffasia / itsaplan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T03:18:11.630)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T03:18:11.630 / 2026-12-31T03:18:11.630
- **官方描述（原文）**：Itsaplan through 2.2.0 contains an improper restriction of excessive authentication attempts vulnerability in packages/auth/src/index.ts that keys sign-in rate limits on the client-supplied X-Forwarded-For header. Unauthenticated attackers can rotate X-Forwarded-For values on each POST /api/auth/sign-in/email request to make unlimited password guesses against any account, including administrators.

### 36. CVE-2026-162891｜LibreChat / LibreChat
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T03:18:11.437)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T03:18:11.437 / 2026-12-31T03:18:11.597
- **官方描述（原文）**：LibreChat before 0.9.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to sign in as other users by supplying unverified provider emails during Discord or OpenID login. Attackers can set a victim's email unverified on their own Discord or OpenID account to hijack Discord-registered or unbound pre-created OpenID accounts, including administrators, and bypass registration.allowedDomains.

### 37. CVE-2026-162888｜semaphoreui / Semaphore UI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T03:18:10.860)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T03:18:10.860 / 2026-12-31T03:18:11.020
- **官方描述（原文）**：Semaphore UI before 2.20.23 contains an improper certificate validation vulnerability in tryFindLDAPUser() in api/login.go, which hardcodes InsecureSkipVerify when ldap_needtls is enabled. Man-in-the-middle attackers can present any certificate to capture bind DN and user passwords, and forge LDAP bind responses to log in as any user including administrators.

### 38. CVE-2026-162879｜polterguy / magic
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T03:18:09.103)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T03:18:09.103 / 2026-12-31T03:18:09.103
- **官方描述（原文）**：Magic before 23.5.19 contains a path traversal vulnerability in the unauthenticated download-pdf and download-txt endpoints that allows attackers to read any file under the files/ root via ../ sequences in the file parameter. Attackers can read files/config/appsettings.json to obtain the magic:auth:secret signing key, forge a root JWT, and execute Hyperlambda code through the evaluator endpoint.

### 39. CVE-2026-162826｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T01:18:22.520)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T01:18:22.520 / 2026-12-31T01:18:22.687
- **官方描述（原文）**：BaaRai ARTEX 0.7.2 contains a remote code execution vulnerability because sandboxCheckBrowserInput inspects only URL arguments and ignores the filename argument of shared-browser MCP tools. A malicious scanned page can steer the agent into browser_network_request writing attacker bytes into the panel, planting a PKCS#11 module that Chromium loads to run code as the executor.

### 40. CVE-2026-162819｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T01:18:21.077)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T01:18:21.077 / 2026-12-31T01:18:21.297
- **官方描述（原文）**：BaaRai ARTEX 0.7.2 contains a sandbox escape vulnerability that allows remote attackers to execute server-side JavaScript in the panel process by abusing unfiltered shared-browser Playwright MCP tools. Attacker-influenced target content can prompt-inject agents into calling browser_run_code_unsafe, browser_file_upload or browser_drop to access other engagements' workspaces, browser profiles and audit data.

### 41. CVE-2026-162809｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T01:18:19.023)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T01:18:19.023 / 2026-12-31T01:18:19.190
- **官方描述（原文）**：BaaRai ARTEX before 0.7.3 contains an improper certificate validation vulnerability that allows man-in-the-middle attackers to impersonate the configured HTTPS global egress proxy because InsecureSkipVerify and SslInsecure are enabled. Attackers intercepting the direct/pinned and recorder upstream paths can capture Basic Proxy-Authorization credentials sent after CONNECT and read or alter proxied traffic.

### 42. CVE-2026-162808｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T01:18:18.827)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T01:18:18.827 / 2026-12-31T01:18:18.993
- **官方描述（原文）**：BaaRai ARTEX from 0.5.1 before 0.7.3 contains a rate limit bypass vulnerability that allows remote attackers to brute force the admin password by rotating IPv6 addresses. The loginLimiter.allow function keys buckets on full client addresses, so attackers can send POST requests to /api/auth/login from one /64 without triggering 429 responses.

### 43. CVE-2026-162663｜sadoyan / aralez
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T19:18:45.207)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T19:18:45.207 / 2026-12-30T21:19:02.383
- **官方描述（原文）**：Aralez before 0.96.2 contains an incorrect authorization vulnerability in ForwardAuth::validate() that sets X-Forwarded-Uri to the auth endpoint path instead of the requested path. Unauthenticated attackers can bypass path-based auth rules when the auth service permits its own endpoint, reading protected responses and invoking protected upstream operations.

### 44. CVE-2026-162644｜eProsima / Fast-DDS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T18:19:40.497)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T18:19:40.497 / 2026-12-30T18:19:40.497
- **官方描述（原文）**：eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, an unauthenticated sender can provide a one-to-three-byte DATA_FRAG single-fragment sample. CacheChange_t::calculate_required_fragmented_payload_size allocates only the payload length, while setFragmentSize unconditionally writes a four-byte fragment index into that buffer, causing an out-of-bounds heap write and possible process termination. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### 45. CVE-2026-162635｜Libre Space Foundation / upsat-ecss-services
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T06:18:18.030)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T06:18:18.030 / 2026-12-31T06:18:18.510
- **官方描述（原文）**：A weakness has been identified in Libre Space Foundation upsat-ecss-services up to 616003e52e2ab282054b89c1dfac0b4bd0f96e1b. Impacted is the function power_control_api of the file platform/adcs/power_ctrl.c of the component ADCS Power Control Telecommand Handler. This manipulation causes stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit has been made available to the public and could be used for attacks. This product follows a rolling release approach for continuous delivery, so version details for affected or updated releases are not provided. The vendor was contacted early about this disclosure but did not respond in any way.

### 46. CVE-2026-162585｜ycode / ycode
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T16:19:26.137)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T16:19:26.137 / 2026-12-30T22:19:16.780
- **官方描述（原文）**：Ycode before 1.45.11 contains a missing authorization vulnerability that allows unauthenticated attackers to gain designer access because resolveRole() in lib/roles.ts assigns roleless Supabase accounts a default role. Attackers can self-register using the public Supabase anon key to read form submissions, modify and publish site custom code, and create API keys and MCP tokens.

### 47. CVE-2026-162577｜develon2015 / Youtube-dl-REST
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T16:19:24.450)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T16:19:24.450 / 2026-12-30T16:19:24.450
- **官方描述（原文）**：Youtube-dl-REST through commit 77078080f2f8cfdcc046f172b6c5e40329b6d773 contains an OS command injection vulnerability in the POST /y2b/subtitle handler because locale validation is commented out. Unauthenticated remote attackers can submit a locale value with a single quote and shell metacharacters, interpolated into a yt-dlp command run via execSync, to execute commands as the service user.

### 48. CVE-2026-162574｜puemos / Craftplan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T16:19:23.837)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T16:19:23.837 / 2026-12-30T16:19:24.037
- **官方描述（原文）**：Craftplan before 0.6.2 contains an incorrect privilege assignment vulnerability that allows unauthenticated attackers to create administrator accounts by supplying an unconstrained role argument during registration. Attackers can submit user[role]=admin in a POST to /auth/user/password/register, sign in without email confirmation, and read or modify users, settings and business records.

### 49. CVE-2026-162566｜openDCIM / openDCIM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T16:19:22.250)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T16:19:22.250 / 2026-12-30T16:19:22.250
- **官方描述（原文）**：openDCIM 20.01 before 26.02 contains an authentication bypass vulnerability in login_ldap.php that accepts the default LDAP_Debug_Password emergency credential regardless of configured authentication mode. Unauthenticated attackers can POST username dcim and password dcimadmin on SAML or OIDC installations to obtain site administrator sessions without the identity provider.

### 50. CVE-2026-162487｜COPA-DATA / zenon
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T12:19:38.420)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T12:19:38.420 / 2026-12-30T18:19:37.367
- **官方描述（原文）**：COPA-DATA zenon uses default credentials for the built-in zenOnSrv account of the ZENON_2022 SQL Server instance. An unauthenticated remote attacker with network access to the instance can use these credentials to access the product databases it hosts. This issue affects zenon before 16 build 714421.

### 51. CVE-2026-162484｜COPA-DATA / zenon
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T12:19:37.740)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T12:19:37.740 / 2026-12-30T17:18:17.857
- **官方描述（原文）**：In COPA-DATA zenon, STRATONRT.EXE, which listens on TCP port 1200, does not properly validate file names supplied in file operation requests. An unauthenticated remote attacker can use directory traversal sequences to read and delete arbitrary files on the drive used by STRATONRT.EXE, and to create or overwrite files, including executables, anywhere within the top-level directory of its working path. These operations are performed in the security context of the user running STRATONRT.EXE. This issue affects zenon before 16 build 714421.

### 52. CVE-2026-162435｜fosrl / pangolin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T12:19:28.593)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T12:19:28.593 / 2026-12-30T19:18:40.547
- **官方描述（原文）**：Pangolin before 1.29.0 contains an authentication bypass vulnerability in isPathAllowed() path rule matching that allows unauthenticated attackers to evade resource authentication by using ..; path segments. Attackers can request paths like /public/..;/admin/ that match a Bypass Auth rule while servlet containers such as Tomcat route them to protected backend resources.

### 53. CVE-2026-162432｜projectnessie / nessie
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T12:19:27.550)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T12:19:27.550 / 2026-12-30T19:18:40.393
- **官方描述（原文）**：Nessie before 0.110.2 contains an authentication bypass vulnerability in NessieAuthMechanism.authenticate() because checkPath() matches anonymous paths against the raw request path instead of the normalized path. Unauthenticated remote attackers can send requests starting with an anonymous prefix like /nessie-openapi containing dot segments to reach protected Nessie REST API endpoints.

### 54. CVE-2026-162399｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:10.000)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01626 / percentile=0.77689
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:10.000 / 2026-12-30T10:18:10.187
- **官方描述（原文）**：A flaw was found in the redis resource agent in resource-agents, which is used to manage Redis or Valkey servers in Pacemaker clusters. The agent processes the managed server's INFO response in an unsafe way, allowing a client of the managed server to execute arbitrary commands as root on the cluster node. An attacker needs client access to the managed server with permission to run a small set of database commands; on servers without authentication configured, any client that can reach the server port can exploit this flaw to gain root privileges on the cluster node.

### 55. CVE-2026-162357｜Ubiquiti Inc / Cloud Keys
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T09:18:21.883)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：0.00663 / percentile=0.53283
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T09:18:21.883 / 2026-12-30T18:19:32.860
- **官方描述（原文）**：A malicious actor with access to the network could, under certain conditions, exploit a Session Isolation vulnerability found in UniFi OS to bypass authentication and gain unauthorized access to the host device.

### 56. CVE-2026-162356｜Ubiquiti Inc / Cloud Keys
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T09:18:21.713)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：0.00517 / percentile=0.45257
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T09:18:21.713 / 2026-12-30T18:19:31.750
- **官方描述（原文）**：A malicious actor with access to the network and low privileges could exploit a Missing Authorization vulnerability found in UniFi OS to obtain sensitive information that could be used to make unauthorized changes to user accounts in an external directory.

### 57. CVE-2026-162355｜Ubiquiti Inc / Cloud Keys
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T09:18:21.523)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：0.00524 / percentile=0.45742
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T09:18:21.523 / 2026-12-30T17:18:16.157
- **官方描述（原文）**：A malicious actor with access to the network and low privileges could exploit an External Control of File Name or Path vulnerability found in UniFi OS to obtain sensitive information that could be used to make unauthorized changes to user accounts in an external directory.

### 58. CVE-2026-162122｜Universidad de Chile / SUCHAI Flight Software
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:09.480)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02824 / percentile=0.87437
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:09.480 / 2026-12-30T10:18:09.707
- **官方描述（原文）**：A security vulnerability has been detected in Universidad de Chile SUCHAI Flight Software up to 3.0.0.rc-2. This affects the function obc_system of the file src/system/cmdOBC.c of the component OBC Command Handler. Such manipulation leads to os command injection. The attack can be launched remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 59. CVE-2026-160789｜dibi / dibi
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T16:19:11.640)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T16:19:11.640 / 2026-12-30T16:19:11.640
- **官方描述（原文）**：dibi from 2.3.0 before 4.2.9 and 5.x before 5.1.3 contains an SQL injection vulnerability in Translator::cb() that allows attackers to execute arbitrary SQL by supplying crafted values for the %lmt or %ofs modifiers inside a disabled %if block. When a conditional block is disabled, the translator writes the raw limit or offset argument into the SQL comment it emits for that block, so a value containing */ closes the comment and the remaining text is executed as part of the query. Applications are affected when they pass untrusted input to %lmt or %ofs and the surrounding %if block is disabled for a reason other than that value.

### 60. CVE-2026-160460｜ClickHouse / Langfuse
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T17:18:11.910)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T17:18:11.910 / 2026-12-30T17:18:11.910
- **官方描述（原文）**：An issue has been discovered in Langfuse that, under certain conditions, could allow an authenticated user with dataset-editing permissions to execute arbitrary code on the Langfuse worker. A user can provide a specially crafted field mapping and dataset schema that lead to arbitrary code execution within the shared worker process, exposing data belonging to other projects and organizations in the same deployment.

### 61. CVE-2026-160019｜Bas Elbers / Invoices for WooCommerce
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T13:18:12.663)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T13:18:12.663 / 2026-12-30T19:18:12.703
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in Bas Elbers Invoices for WooCommerce woocommerce-pdf-invoices allows Object Injection.This issue affects Invoices for WooCommerce: from n/a through 3.2.1.

### 62. CVE-2026-159755｜Dimitri Grassi / Salon booking system
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T13:18:12.100)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T13:18:12.100 / 2026-12-30T19:18:11.840
- **官方描述（原文）**：Incorrect Privilege Assignment vulnerability in Dimitri Grassi Salon booking system salon-booking-system allows Privilege Escalation.This issue affects Salon booking system: from n/a through 10.33.2.

### 63. CVE-2026-159752｜Cryout Creations / Parabola
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T08:19:36.050)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.00425 / percentile=0.38233
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T08:19:36.050 / 2026-12-30T16:19:10.717
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Cryout Creations Parabola parabola allows Blind SQL Injection.This issue affects Parabola: from n/a through 2.4.3.

### 64. CVE-2026-159748｜plainware / Locatoraid Store Locator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:08.487)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.00674 / percentile=0.5377
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:08.487 / 2026-12-30T16:19:10.427
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in plainware Locatoraid Store Locator locatoraid allows SQL Injection.This issue affects Locatoraid Store Locator: from n/a through 3.9.77.

### 65. CVE-2026-159746｜WP Mailster / WP Mailster
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T13:18:11.097)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T13:18:11.097 / 2026-12-30T13:18:11.870
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in WP Mailster WP Mailster wp-mailster allows SQL Injection.This issue affects WP Mailster: from n/a through 1.9.2.0.

### 66. CVE-2026-159735｜Designinvento / DirectoryPress
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T08:19:35.860)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.00425 / percentile=0.38233
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T08:19:35.860 / 2026-12-30T08:19:36.013
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Designinvento DirectoryPress directorypress allows Blind SQL Injection.This issue affects DirectoryPress: from n/a through 3.7.1.

### 67. CVE-2026-159730｜Ruben Garcia / AutomatorWP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T13:18:10.703)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T13:18:10.703 / 2026-12-30T16:19:10.130
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in Ruben Garcia AutomatorWP automatorwp allows Object Injection.This issue affects AutomatorWP: from n/a through 6.1.7.

### 68. CVE-2026-159725｜Groundhogg / Groundhogg
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:08.130)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.00674 / percentile=0.5377
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:08.130 / 2026-12-30T10:18:08.280
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Groundhogg Groundhogg groundhogg allows SQL Injection.This issue affects Groundhogg: from n/a through 4.14.3.

### 69. CVE-2026-159722｜Viszt Péter / Csomagpontok és szállítási címkék WooCommerce-hez
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T08:19:35.650)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00426 / percentile=0.38361
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T08:19:35.650 / 2026-12-30T19:18:11.263
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in Viszt Péter Csomagpontok és szállítási címkék WooCommerce-hez hungarian-pickup-points-for-woocommerce allows Object Injection.This issue affects Csomagpontok és szállítási címkék WooCommerce-hez: from n/a through 4.3.5.

### 70. CVE-2026-159678｜Podlove org / Podlove Podcast Publisher
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:07.910)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.00674 / percentile=0.5377
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:07.910 / 2026-12-30T19:18:11.120
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Podlove org Podlove Podcast Publisher podlove-podcasting-plugin-for-wordpress allows SQL Injection.This issue affects Podlove Podcast Publisher: from n/a through 4.5.10.

### 71. CVE-2026-159675｜Cyberchimps / Responsive
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T08:19:35.480)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.00365 / percentile=0.31794
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T08:19:35.480 / 2026-12-30T16:19:09.830
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Cyberchimps Responsive responsive allows Blind SQL Injection.This issue affects Responsive: from n/a through 6.5.5.

### 72. CVE-2026-159673｜Cryout Creations / Tempera
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T08:19:35.290)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.00365 / percentile=0.31793
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T08:19:35.290 / 2026-12-30T08:19:35.440
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Cryout Creations Tempera tempera allows Blind SQL Injection.This issue affects Tempera: from n/a through 1.8.4.

### 73. CVE-2026-159389｜ShortPixel / ShortPixel Image Optimizer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:07.717)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00849 / percentile=0.60084
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:07.717 / 2026-12-30T16:19:09.537
- **官方描述（原文）**：Improper Control of Generation of Code ('Code Injection') vulnerability in ShortPixel ShortPixel Image Optimizer shortpixel-image-optimiser allows Remote Code Inclusion.This issue affects ShortPixel Image Optimizer: from n/a through 6.6.3.

### 74. CVE-2026-159305｜Ultimate Member / JobBoardWP – Job Board Listings and Submissions
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:07.057)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.00674 / percentile=0.53771
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:07.057 / 2026-12-30T10:18:07.680
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Ultimate Member JobBoardWP – Job Board Listings and Submissions jobboardwp allows Blind SQL Injection.This issue affects JobBoardWP – Job Board Listings and Submissions: from n/a through 1.3.7.

### 75. CVE-2026-158972｜WordLift Srl / WordLift
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:06.847)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00582 / percentile=0.49177
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:06.847 / 2026-12-30T19:18:09.897
- **官方描述（原文）**：Incorrect Privilege Assignment vulnerability in WordLift Srl WordLift wordlift allows Privilege Escalation.This issue affects WordLift: from n/a through 3.54.20.

### 76. CVE-2026-158502｜Pepro Dev. Group / PeproDev Ultimate Invoice
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:06.663)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.0068 / percentile=0.54038
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:06.663 / 2026-12-30T16:19:08.933
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in Pepro Dev. Group PeproDev Ultimate Invoice pepro-ultimate-invoice allows Object Injection.This issue affects PeproDev Ultimate Invoice: from n/a through 3.2.56.

### 77. CVE-2026-157155｜KaizenCoders / Update URLs & Quick and Easy way to search old links and replace them with new links in WordPress
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:06.480)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00564 / percentile=0.48117
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:06.480 / 2026-12-30T10:18:06.630
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in KaizenCoders Update URLs & Quick and Easy way to search old links and replace them with new links in WordPress update-urls allows Object Injection.This issue affects Update URLs & Quick and Easy way to search old links and replace them with new links in WordPress: from n/a before 1.5.6.

### 78. CVE-2026-157129｜Jegstudio / Gutenverse
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T08:19:32.910)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.00416 / percentile=0.37389
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T08:19:32.910 / 2026-12-30T08:19:33.053
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Jegstudio Gutenverse gutenverse allows Blind SQL Injection.This issue affects Gutenverse: from n/a through 4.2.6.

### 79. CVE-2026-156502｜ZKTeco / DL-852Q28B-LP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T11:18:01.030)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T11:18:01.030 / 2026-12-30T17:18:11.660
- **官方描述（原文）**：ZKTeco DL-852Q28B-LP camera is vulnerable to Path Traversal in the file-read function. An unauthenticated attacker can use traversal sequences to bypass authentication and read arbitrary files on the server. This issue was fixed in version 5.0.2.1 20261216.

### 80. CVE-2026-152453｜impleCode / Product Catalog Simple
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:40.530)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:40.530 / 2026-12-31T07:18:40.713
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in impleCode Product Catalog Simple post-type-x allows Blind SQL Injection.This issue affects Product Catalog Simple: from n/a through 1.9.3.

### 81. CVE-2026-147485｜Alchemy / Phraseanet
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T13:18:06.833)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T13:18:06.833 / 2026-12-30T17:18:10.183
- **官方描述（原文）**：Path traversal in Alchemy Phraseanet 4.1.20 and lower allowing an authenticated remote attacker to write arbitrary file outside the intended directory and execute arbitrary code as app user by overwriting www/api.php file.

### 82. CVE-2026-128816｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:40.147)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:40.147 / 2026-12-31T07:18:40.147
- **官方描述（原文）**：OS Command Injection in the WebAllCommandSh function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 83. CVE-2026-128815｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:40.013)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:40.013 / 2026-12-31T07:18:40.013
- **官方描述（原文）**：OS Command Injection in the TestLine function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 84. CVE-2026-128814｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:39.880)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:39.880 / 2026-12-31T07:18:39.880
- **官方描述（原文）**：OS Command Injection in the ReadRuntimeData and WriteRuntimeData function API endpoints of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 85. CVE-2026-128813｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:39.733)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:39.733 / 2026-12-31T07:18:39.733
- **官方描述（原文）**：OS Command Injection in the GenerateHttpsCertificate function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 86. CVE-2026-128812｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:39.547)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:39.547 / 2026-12-31T07:18:39.547
- **官方描述（原文）**：OS Command Injection in the MqttConnectionTest function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 87. CVE-2026-128811｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:39.370)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:39.370 / 2026-12-31T07:18:39.370
- **官方描述（原文）**：OS Command Injection in the Curl function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 88. CVE-2026-128810｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:39.243)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:39.243 / 2026-12-31T07:18:39.243
- **官方描述（原文）**：OS Command Injection in the archive operation function API endpoints of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 89. CVE-2026-128809｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:39.100)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:39.100 / 2026-12-31T07:18:39.100
- **官方描述（原文）**：OS Command Injection in the file operation function API endpoints of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 90. CVE-2026-128808｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:38.960)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:38.960 / 2026-12-31T07:18:38.960
- **官方描述（原文）**：OS Command Injection in the VariableInformation API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 91. CVE-2026-128807｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:38.817)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:38.817 / 2026-12-31T07:18:38.817
- **官方描述（原文）**：OS Command Injection in the SetAIEnable function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 92. CVE-2026-128806｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:38.670)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:38.670 / 2026-12-31T07:18:38.670
- **官方描述（原文）**：OS Command Injection in the TestTelegram function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 93. CVE-2026-128805｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:38.533)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:38.533 / 2026-12-31T07:18:38.533
- **官方描述（原文）**：OS Command Injection in the TestEmail function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 94. CVE-2026-128804｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:38.390)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:38.390 / 2026-12-31T07:18:38.390
- **官方描述（原文）**：OS Command Injection in the SetTime function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 95. CVE-2026-128803｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:38.267)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:38.267 / 2026-12-31T07:18:38.267
- **官方描述（原文）**：OS Command Injection in the SetHostname function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 96. CVE-2026-128802｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:38.130)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:38.130 / 2026-12-31T07:18:38.130
- **官方描述（原文）**：OS Command Injection in the Ping function API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 97. CVE-2026-128801｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:37.997)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:37.997 / 2026-12-31T07:18:37.997
- **官方描述（原文）**：OS Command Injection in the Tools API endpoint of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to execute arbitrary OS commands with root privileges.

### 98. CVE-2026-128800｜ICP DAS Co., Ltd. / U-7526M firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T07:18:37.560)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T07:18:37.560 / 2026-12-31T07:18:37.560
- **官方描述（原文）**：Missing Authentication for Critical Function in the web management API of ICP DAS U-7526M firmware version before 16.0.3.0 allows remote attackers to invoke administrative functions via crafted API requests.

### 99. CVE-2026-103161｜HCL Software / BigFix Server Automation
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T16:19:07.497)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T16:19:07.497 / 2026-12-30T17:18:07.373
- **官方描述（原文）**：HCL BigFix Server Automation is affected by a Cleartext Transmission of Sensitive Information vulnerability in its SA REST API, which could allow an attacker capable of monitoring network traffic to intercept data over an unencrypted communication channel, enabling the unauthorized capture of credentials, authentication tokens, or other confidential data. CVSS v3.1 Base Score: 9.1 (Critical)

### 100. CVE-2022-51038｜VirtoCommerce / vc-platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-31T03:18:06.590)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-31T03:18:06.590 / 2026-12-31T03:18:06.590
- **官方描述（原文）**：Virto Commerce Platform 3.0.0 before 3.216.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to forge JWT access tokens using a hard-coded signing key. Attackers can sign tokens with the shipped virtocommerce.pfx key carrying the __administrator role to list accounts and create administrator accounts via the platform API.

### 101. CVE-2026-162672｜SQLite / SQLite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T19:18:47.060)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T19:18:47.060 / 2026-12-30T21:19:06.300
- **官方描述（原文）**：SQLite through 3.55.0 contains a protection mechanism failure in tabIsReadOnly() that allows attackers to bypass SQLITE_DBCONFIG_DEFENSIVE by writing to virtual table shadow tables through triggers. Attackers able to create tables, triggers and enable foreign keys can fire a trigger from a virtual table's foreign key cascade to overwrite FTS4, FTS5 or R-Tree shadow table contents.

### 102. CVE-2026-162666｜opengeos / GeoLibre
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T19:18:45.740)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T19:18:45.740 / 2026-12-30T21:19:03.623
- **官方描述（原文）**：GeoLibre server API 3.3.0 before 3.17.0 contains an incorrect authorization vulnerability because can_manage_project() and can_transfer_project() skip the organization adminIpAllowlist check. Attackers with an organization administrator token connecting from outside the allowlist can send PATCH /api/projects/{id} or POST /api/projects/{id}/transfers to publish or transfer members' private projects.

### 103. CVE-2026-162622｜eProsima / Fast-DDS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T18:19:38.993)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T18:19:38.993 / 2026-12-30T21:18:53.453
- **官方描述（原文）**：eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to 2.6.13, 2.14.8, 3.2.6, and 3.6.3, a remote unauthenticated peer can send a DATA_FRAG submessage with fragmentSize set to zero, causing the reader to mark a recycled TopicPayloadPool entry as fully assembled without copying payload bytes. The reader can then deliver stale data left in that pool entry as a valid application sample, resulting in limited disclosure and modification of delivered data. This issue is fixed in versions 2.6.13, 2.14.8, 3.2.6, and 3.6.3.

### 104. CVE-2026-162567｜academico-sis / academico
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T16:19:22.443)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T16:19:22.443 / 2026-12-30T21:18:47.153
- **官方描述（原文）**：Academico 4.0.0 before 4.3.1 contains a missing authorization vulnerability in EnrollStudent.php that allows teachers to enroll students in other teachers' courses by skipping the enroll-in-course gate check. Teachers holding enrollments.view without enrollments.edit can open the student enroll page and enroll any student in courses taught by other teachers.

### 105. CVE-2026-162529｜penpot / penpot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T14:21:05.183)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T14:21:05.183 / 2026-12-30T15:18:12.087
- **官方描述（原文）**：Penpot before 2.19.6 and 2.20.0 before 2.20.2 contains a missing authorization vulnerability in the legacy binfile v1 importer that allows authenticated users to link other teams' files to their libraries. Attackers can import a crafted v1 bundle with a known victim file UUID in :v1/rels to create relation rows and expose the victim file name.

### 106. CVE-2026-162493｜halo-dev / halo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T14:21:03.930)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T14:21:03.930 / 2026-12-30T15:18:11.927
- **官方描述（原文）**：Halo 2.20.16 before 2.28.2 contains an information disclosure vulnerability in handleEnableUser() and handleDisableUser() that returns unredacted User extensions including credentials. Authenticated operators with enable or disable permissions can call the users enable or disable endpoints to obtain Argon2 password hashes and encrypted TOTP secrets for offline cracking.

### 107. CVE-2026-162460｜fosrl / pangolin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T12:19:37.097)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T12:19:37.097 / 2026-12-30T15:18:11.743
- **官方描述（原文）**：Pangolin 1.21.1 before 1.29.0 contains an authorization bypass vulnerability in getBatchedStatusHistory() that allows authenticated users to read other organizations' status history by supplying foreign entity IDs. Attackers can pass sequential siteIds, resourceIds or healthCheckIds to the site, resource and health-check status-history endpoints to expose outage windows, uptime percentages and enumerate existing IDs.

### 108. CVE-2026-162457｜samugit83 / RedAmon
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T12:19:36.157)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T12:19:36.157 / 2026-12-30T16:19:20.643
- **官方描述（原文）**：RedAmon 2.1.0 before 8.2.1 contains an improper link resolution vulnerability in the CodeFix navigation tools github_find_references, github_find_definition and github_repo_map that allows attackers to read files outside the repository. Attackers controlling a processed repository can commit symlinks to /proc/self/environ or other container files, leaking credentials like INTERNAL_API_KEY, NEO4J_PASSWORD and DATABASE_URL into the LLM context.

### 109. CVE-2026-162442｜SQLite / SQLite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T12:19:30.797)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T12:19:30.797 / 2026-12-30T16:19:19.840
- **官方描述（原文）**：SQLite 3.55.0 contains an uncontrolled recursion vulnerability in sqlite3ExprCodeGeneratedColumn() in src/expr.c that allows attackers to exhaust the stack by bypassing expression depth limits. Attackers can supply a database file or SQL defining chained VIRTUAL generated columns wrapping deeply nested function calls to crash the host process.

### 110. CVE-2026-162439｜fabriziosalmi / caddy-waf
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T12:19:29.863)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T12:19:29.863 / 2026-12-30T15:18:11.580
- **官方描述（原文）**：caddy-waf before 0.4.21 contains a fail-open vulnerability in Middleware.Provision() that skips loading WAF rules, blacklists, whitelists and rate limits when the log file cannot be opened. Unauthenticated remote attackers can send requests that configured rules, IP and DNS blacklists, and rate limits should block, because Caddy serves traffic with nothing enforced.

### 111. CVE-2026-162414｜b4rtaz / distributed-llama
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T23:21:05.370)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T23:21:05.370 / 2026-12-30T23:21:05.633
- **官方描述（原文）**：A vulnerability was determined in b4rtaz distributed-llama up to 0.17.1. The impacted element is the function NnNetwork::serve of the file src/nn/nn-network.cpp. This manipulation causes null pointer dereference. The attack can be initiated remotely. Upgrading to version 0.17.2 is sufficient to resolve this issue. Patch name: 88e1cf3435a97c66472089afb5a2ba88f8144ea9. Upgrading the affected component is advised.

### 112. CVE-2026-162198｜wangrongding / SuperHive
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T19:18:37.400)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T19:18:37.400 / 2026-12-30T21:18:40.860
- **官方描述（原文）**：A vulnerability has been found in wangrongding SuperHive up to 0.9.7. Affected by this issue is the function isLocal of the file apps/server/src/local-access.ts of the component Local Access Check. Such manipulation of the argument isLocal leads to authentication bypass by spoofing. It is possible to launch the attack remotely. The exploit has been disclosed to the public and may be used.

### 113. CVE-2026-162174｜Libre Space Foundation / upsat-ecss-services
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T14:21:03.333)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T14:21:03.333 / 2026-12-30T16:19:15.957
- **官方描述（原文）**：A security flaw has been discovered in Libre Space Foundation upsat-ecss-services up to 616003e52e2ab282054b89c1dfac0b4bd0f96e1b. Affected by this vulnerability is the function mass_storage_storeFile/su_next_cmd/su_cmd_handler of the file services/mass_storage_service.c of the component ECSS Mass Storage Service/SU Script Scheduler. Performing a manipulation results in improper input validation. The attack is possible to be carried out remotely. The exploit has been released to the public and may be used for attacks. This product adopts a rolling release strategy to maintain continuous delivery. Therefore, version details for affected or updated releases cannot be specified. The vendor was contacted early about this disclosure but did not respond in any way.

### 114. CVE-2026-162123｜Universidad de Chile SPEL lab / SUCHAI Flight Software
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:09.740)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00735 / percentile=0.56215
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:09.740 / 2026-12-30T19:18:33.673
- **官方描述（原文）**：A vulnerability was detected in Universidad de Chile SPEL lab SUCHAI Flight Software up to 3.0.0.rc-2. This impacts the function tm_send_file of the file src/system/cmdTM.c of the component Telemetry File Transfer Commands. Performing a manipulation of the argument file_name results in path traversal. The attack may be initiated remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 115. CVE-2026-162085｜Jeecg / JeecgBoot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T09:18:20.700)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00544 / percentile=0.46961
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T09:18:20.700 / 2026-12-30T19:18:32.320
- **官方描述（原文）**：A vulnerability was identified in Jeecg JeecgBoot up to 3.9.6. Affected by this issue is some unknown functionality of the component JimuReport. Such manipulation of the argument imageUrl/dbDriver leads to improper authentication. The attack may be performed from remote. The exploit is publicly available and might be used.

### 116. CVE-2026-162046｜cwalter-at / freemodbus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T08:19:37.533)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00293 / percentile=0.22895
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T08:19:37.533 / 2026-12-30T19:18:30.300
- **官方描述（原文）**：A vulnerability has been found in cwalter-at freemodbus up to 1.6.0-24-ga9ec789. This impacts the function eMBFuncReadFileRecord/eMBFuncWriteFileRecord of the file modbus/functions/mbfuncfile.c of the component Modbus File Record Function Handlers. The manipulation leads to out-of-bounds write. Remote exploitation of the attack is possible. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 117. CVE-2026-162044｜Four-Faith / Water Conservancy Informatization Platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T08:19:36.993)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00539 / percentile=0.46691
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T08:19:36.993 / 2026-12-30T16:19:13.927
- **官方描述（原文）**：A vulnerability was detected in Four-Faith Water Conservancy Informatization Platform 1.0. The impacted element is an unknown function of the file /stAlarmConfigure/index.do/../../statistic/download.do. Performing a manipulation of the argument fileName results in path traversal. The attack may be initiated remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 118. CVE-2026-160741｜OpenEEBUS Project / OpenEEBUS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T12:19:17.257)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T12:19:17.257 / 2026-12-30T17:18:12.480
- **官方描述（原文）**：An authorization vulnerability in the OpenEEBUS library allows a trusted EEBUS peer to interfere with bindings and subscriptions belonging to other trusted peers, potentially resulting in unauthorized modification of data and disruption of communication. Exploitation requires an established trust relationship with the affected device and a deployment involving multiple trusted peers. The actual impact depends on the integration of the library and any additional security controls implemented by the consuming application.

### 119. CVE-2026-162411｜SourceCodester / Comment System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T22:19:15.827)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T22:19:15.827 / 2026-12-31T00:21:55.847
- **官方描述（原文）**：A flaw has been found in SourceCodester Comment System 1.0. This issue affects some unknown processing of the file endpoint/add-reply.php of the component Reply Creation Endpoint. Executing a manipulation of the argument replier/reply can lead to cross site scripting. The attack may be performed from remote. The exploit has been published and may be used.

### 120. CVE-2026-162408｜SourceCodester / Comment System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T21:18:45.540)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T21:18:45.540 / 2026-12-30T22:19:14.997
- **官方描述（原文）**：A weakness has been identified in SourceCodester Comment System 1.0. Affected by this issue is some unknown functionality of the file endpoint/add-comment.php. This manipulation of the argument commentator/comment causes cross site scripting. Remote exploitation of the attack is possible. The exploit has been made available to the public and could be used for attacks.

### 121. CVE-2026-162201｜未確認 / vgmstream
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T20:19:53.780)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T20:19:53.780 / 2026-12-30T21:18:42.133
- **官方描述（原文）**：A vulnerability was identified in vgmstream r2117/r2168. This issue affects the function ww2ogg_generate_vorbis_setup of the file src/coding/vorbis_custom_utils_wwise.c of the component Wwise Vorbis Parser. The manipulation leads to infinite loop. The attack may be initiated remotely. The exploit is publicly available and might be used. The reported GitHub issue was closed with the reason "completed". However, it was not possible to determine the PR or commit which could have fixed this issue.

### 122. CVE-2026-162190｜letta-ai / letta-code
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T18:19:23.730)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T18:19:23.730 / 2026-12-30T21:18:38.220
- **官方描述（原文）**：A vulnerability was detected in letta-ai letta-code up to 0.34.129. Affected by this issue is the function validateMemoryFileFrontmatter of the file src/memory-frontmatter.ts of the component Memory Subsystem. Performing a manipulation results in improper input validation. It is possible to initiate the attack remotely. The exploit is now public and may be used. The existence of this vulnerability is still disputed at present. The project explains: "Letta Code is a local agent harness that runs shell commands and edits files with the host user's privileges. Permission modes, tool approval prompts, shell/memory-directory allowlists, and memory pre-commit/frontmatter hooks are explicitly documented as best-effort user conveniences to reduce accidental actions, not security boundaries; operators who require hard isolation are directed to run Letta Code inside an external VM or container."

### 123. CVE-2026-162132｜Achal Dhir / Open DHCP Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T13:18:13.123)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T13:18:13.123 / 2026-12-30T19:18:34.287
- **官方描述（原文）**：A vulnerability was detected in Achal Dhir Open DHCP Server 2.01. The impacted element is the function sdmess of the file OpenDHCPServer.cpp of the component BOOTP/DHCP. The manipulation results in out-of-bounds read. The attacker must have access to the local network to execute the attack. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 124. CVE-2026-162127｜未確認 / Scada-LTS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T11:18:03.277)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T11:18:03.277 / 2026-12-30T16:19:15.120
- **官方描述（原文）**：A vulnerability was determined in Scada-LTS 2.7.8.1/2.8.0. This affects the function notifyWatchdog of the file src/org/scada_lts/web/mvc/api/components/is_alive/TimeFromServer.java of the component Alive API Module. This manipulation causes server-side request forgery. The attack is possible to be carried out remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### 125. CVE-2026-162126｜未確認 / Scada-LTS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T11:18:03.027)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T11:18:03.027 / 2026-12-30T19:18:33.877
- **官方描述（原文）**：A vulnerability was found in Scada-LTS 2.7.1.1/2.7.2/2.7.5.2/2.7.8.1/2.8.0. Affected by this issue is the function saveUser of the file src/com/serotonin/mango/web/dwr/UsersDwr.java of the component UsersDwr DWR Service. The manipulation of the argument usersProfileId results in improper privilege management. The attack can be executed remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 126. CVE-2026-162088｜asashnov / libayemu
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T10:18:08.937)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 0.9 (LOW)
- **EPSS**：0.00224 / percentile=0.1319
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T10:18:08.937 / 2026-12-30T19:18:32.523
- **官方描述（原文）**：A security vulnerability has been detected in asashnov libayemu up to 271375838ca8. This issue affects the function ayemu_vtx_load/lh5_decode of the file src/vtxfile.c of the component Vtx/Lha5. The manipulation leads to heap-based buffer overflow. The attack needs to be performed locally. The exploit has been disclosed publicly and may be used. Continious delivery with rolling releases is used by this product. Therefore, no version details of affected nor updated releases are available. The vendor was contacted early about this disclosure but did not respond in any way.

### 127. CVE-2026-162086｜Jeecg / JeecgBoot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-30T09:18:20.977)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00364 / percentile=0.31721
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-30T09:18:20.977 / 2026-12-30T16:19:14.393
- **官方描述（原文）**：A security flaw has been discovered in Jeecg JeecgBoot up to 3.9.1. This affects the function getClass of the file jeecg-boot/jeecg-module-system/jeecg-system-biz/src/main/java/org/jeecg/modules/quartz/service/impl/QuartzJobServiceImpl.java of the component QuartzJobServiceImpl. Performing a manipulation of the argument jobClassName results in use of externally-controlled input to select classes or code. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks. Upgrading to version 3.9.2 is able to mitigate this issue. The patch is named a47410231accabecc8a744b9de52fe57fb048815. It is advisable to upgrade the affected component.

### 128. CVE-2026-161288｜digitalbazaar / forge
- **Delta event**：CVSS_CHANGED (from=7.4; to=9.1)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、DELTA_CVSS_INCREASE(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00482 / percentile=0.42835
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T23:18:34.020 / 2026-12-31T04:11:32.457
- **官方描述（原文）**：Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. From 1.4.3 until 1.4.5, pki.verifyCertificateChain() compares wildcard dNSName values literally with excluded name-constraint subtrees. A constrained CA holder can issue a certificate such as a wildcard for a parent domain that node-forge accepts even though application host matching treats it as valid for a specifically excluded host, enabling impersonation of a name the CA was forbidden to certify. This issue is fixed in version 1.4.5.

### 129. CVE-2026-161317｜digitalbazaar / forge
- **Delta event**：CVSS_CHANGED (from=5.9; to=7.5)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、DELTA_CVSS_INCREASE(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.00421 / percentile=0.37927
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T23:18:36.463 / 2026-12-31T04:12:47.467
- **官方描述（原文）**：Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. From 1.4.3 until 1.4.5, pki.verifyCertificateChain() compares directoryName attributes without decoding UTF8String, BMPString, UniversalString, and TeletexString values consistently, and extracts some URI hosts differently from WHATWG URL parsers. A constrained CA holder can issue a certificate whose excluded or nonpermitted name node-forge compares as a different value, while the application or another component interprets the intended directory name or URI host, causing the certificate to be accepted outside the CA's permitted scope. This issue is fixed in version 1.4.5.

### 130. CVE-2026-161312｜digitalbazaar / forge
- **Delta event**：CVSS_CHANGED (from=4.2; to=5.4)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、DELTA_CVSS_INCREASE(+8)
- **CVSS**：v3.1 5.4 (MEDIUM)
- **EPSS**：0.00538 / percentile=0.46651
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T23:18:35.640 / 2026-12-31T04:12:16.460
- **官方描述（原文）**：Forge, also called node-forge, is a native implementation of Transport Layer Security in JavaScript. Prior to 1.4.5, forge.form.serialize() follows inherited properties while building its result from bracketed or dotted form field names. A page using the forge.all browser bundle and jQuery can have Object.prototype or Object modified when attacker-controlled HTML contributes a field name containing proto or constructor[prototype], allowing inherited authorization-like flags or methods to be changed and page logic or availability to be affected. This issue is fixed in version 1.4.5.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-94182｜PaperCut / PaperCut NG/MF
- **Title**：PaperCut NG/MF Weak Authentication Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.0076 / percentile=0.5711
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-02
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：PaperCut NG/MF contains a weak authentication vulnerability in its Release Station XML-RPC functionality that can allow an unauthenticated remote attacker to obtain a valid authentication token and access protected application functionality.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-160619｜PaperCut / MF
- **Title**：PaperCut MF Deserialization of Untrusted Data Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01479 / percentile=0.75516
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-02
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：PaperCut MF contains a deserialization of untrusted data vulnerability that can allow an attacker able to place a crafted file in a sensitive location to execute arbitrary code with Application Server privileges.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-13403｜Trellix / Trellix HX Console
- **Title**：Trellix HX Console Server-Side Request Forgery Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：0.00679 / percentile=0.54019
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-02
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Trellix HX Console contains a server-side request forgery vulnerability in an unauthenticated PDF generation endpoint. An unauthenticated remote attacker can supply an arbitrary code query parameter that causes server-side requests and permits arbitrary command execution. This vulnerability can be chained with CVE-2026-107101 and CVE-2026-107105.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-107105｜Trellix / Trellix HX Console
- **Title**：Trellix HX Console Authentication Bypass Using an Alternate Path or Channel Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00798 / percentile=0.58412
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-02
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Trellix HX Console contains an authentication bypass using an alternate path or channel vulnerability. An unauthenticated remote attacker with network access to an affected HX Console may send specially crafted data to bypass application authorization controls and upload arbitrary files to the security-content update directory. This vulnerability can be chained with CVE-2026-107101 and CVE-2026-13403.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-107101｜Trellix / Trellix HX Console
- **Title**：Trellix HX Console Authentication Bypass by Spoofing Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00808 / percentile=0.58717
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-02
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Trellix HX Console contains an authentication bypass by spoofing vulnerability caused by improper Host header validation. An unauthenticated remote attacker can inject a crafted Host header to bypass authentication and gain access to protected information. This vulnerability can be chained with CVE-2026-107105 and CVE-2026-13403.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-160616｜PaperCut / PaperCut NG/MF
- **Title**：PaperCut NG/MF Insufficient Granularity of Access Control Vulnerability
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.0054 / percentile=0.46749
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：PaperCut NG/MF contains an insufficient granularity of access control vulnerability in an external API that allows an authenticated nonprivileged attacker to modify restricted configuration and security settings.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 7. CVE-2026-149566｜Broadcom / VMware vCenter
- **Title**：Broadcom VMware vCenter OS Command Injection Vulnerability
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.2 (HIGH)
- **EPSS**：0.01263 / percentile=0.71444
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-02
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Broadcom VMware vCenter contains an OS command injection vulnerability in the sendmail workflow that allows an authenticated attacker with administrative privileges and network access to execute arbitrary commands on vCenter.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 8. CVE-2026-160618｜PaperCut / NG/MF
- **Title**：PaperCut MF External Control of File Name or Path Vulnerability
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 5.9 (MEDIUM)
- **EPSS**：0.00613 / percentile=0.5077
- **CISA KEV**：listed=true / date_added=2026-12-30 / due_date=2027-01-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：PaperCut MF contains an external control of file name or path vulnerability that can allow a privileged attacker to write attacker-controlled content to locations writable by the Application Server account.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-162631 | P3 / 38 | eProsima / Fast-DDS | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162129 | P3 / 38 | Vantiva / SBG10 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162124 | P3 / 38 | Universidad de Chile / SUCHAI Flight Software | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162121 | P3 / 38 | Mercury / MAC1200R | v4.0 9.3 (CRITICAL) | 0.02824 / percentile=0.87437 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-162669 | WATCH / 30 | LibVNC / LibVNCServer | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162657 | WATCH / 30 | samanhappy / mcphub | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162648 | WATCH / 30 | eProsima / Fast-DDS | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162588 | WATCH / 30 | pdm-project / pdm | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162582 | WATCH / 30 | feathersjs / @feathersjs/knex | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162564 | WATCH / 30 | UPC / Ravada | v4.0 8.9 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162535 | WATCH / 30 | cas-bigdatalab / piflow | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162433 | WATCH / 30 | christianhelle / refitter | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162177 | WATCH / 30 | Mercury / MNVR816 | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162133 | WATCH / 30 | Achal Dhir / Open DHCP Server | v4.0 7.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-162047 | WATCH / 30 | 3cky / mbusd | v4.0 7.7 (HIGH) | 0.00703 / percentile=0.55007 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-82030 | WATCH / 28 | invoiceninja / invoiceninja | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-71999 | WATCH / 28 | Robustel / M1200 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-68774 | WATCH / 28 | Siemens / RUGGEDCOM RMC8388 V5.X | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-52351 | WATCH / 28 | ILIAS / ILIAS | v3.1 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-162920 | WATCH / 28 | Yuzu tech / Kroki | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-162918 | WATCH / 28 | OpenSID / OpenSID | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-162911 | WATCH / 28 | MIKO / MikoPBX | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：22。
- EPSS 未確認：20；Exploitation status 未確認：6。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-31T07:34:03.540252+00:00`；Delta generated at：`2026-12-31T07:34:03.540252+00:00`。

---

## 可驗證資料來源

- **CVE-2026-94182** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94182) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-94182) · [Vendor / Advisory (papercut.com)](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-160619** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160619) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-160619) · [Vendor / Advisory (papercut.com)](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-13403** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13403) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-13403) · [Vendor / Advisory (trellix.com)](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-107105** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107105) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-107105) · [Vendor / Advisory (trellix.com)](https://www.trellix.com/trust/information-security/security-advisory/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-107101** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107101) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-107101) · [Vendor / Advisory (trellix.com)](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-160616** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160616) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-160616) · [Vendor / Advisory (papercut.com)](https://www.papercut.com/kb/Main/security-bulletin-dec-2026/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-149566** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149566) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149566) · [Vendor / Advisory (support.broadcom.com)](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-160618** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160618) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-160618) · [Vendor / Advisory (papercut.com)](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-162631** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162631)
- **CVE-2026-162129** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162129)
- **CVE-2026-162124** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162124)
- **CVE-2026-162121** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162121) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162121)
- **CVE-2026-162669** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162669)
- **CVE-2026-162657** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162657)
- **CVE-2026-162648** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162648)
- **CVE-2026-162588** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162588)
- **CVE-2026-162582** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162582)
- **CVE-2026-162564** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162564)
- **CVE-2026-162535** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162535)
- **CVE-2026-162433** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162433)
- **CVE-2026-162177** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162177)
- **CVE-2026-162133** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162133)
- **CVE-2026-162047** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162047) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162047)
- **CVE-2026-82030** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82030)
- **CVE-2026-71999** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-71999)
- **CVE-2026-68774** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-68774)
- **CVE-2026-52351** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-52351)
- **CVE-2026-162920** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162920)
- **CVE-2026-162918** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162918)
- **CVE-2026-162911** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162911)
- **CVE-2026-162910** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162910)
- **CVE-2026-162901** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162901)
- **CVE-2026-162900** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162900)
- **CVE-2026-162896** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162896)
- **CVE-2026-162892** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162892)
- **CVE-2026-162891** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162891)
- **CVE-2026-162888** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162888)
- **CVE-2026-162879** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162879)
- **CVE-2026-162826** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162826)
- **CVE-2026-162819** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162819)
- **CVE-2026-162809** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162809)
- **CVE-2026-162808** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162808)
- **CVE-2026-162663** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162663)
- **CVE-2026-162644** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162644)
- **CVE-2026-162635** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162635)
- **CVE-2026-162585** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162585)
- **CVE-2026-162577** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162577)
- **CVE-2026-162574** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162574)
- **CVE-2026-162566** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162566)
- **CVE-2026-162487** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162487)
- **CVE-2026-162484** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162484)
- **CVE-2026-162435** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162435)
- **CVE-2026-162432** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162432)
- **CVE-2026-162399** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162399) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162399)
- **CVE-2026-162357** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162357) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162357)
- **CVE-2026-162356** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162356) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162356)
- **CVE-2026-162355** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162355) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162355)
- **CVE-2026-162122** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162122) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162122)
- **CVE-2026-160789** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160789)
- **CVE-2026-160460** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160460)
- **CVE-2026-160019** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160019)
- **CVE-2026-159755** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159755)
- **CVE-2026-159752** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159752) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159752)
- **CVE-2026-159748** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159748) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159748)
- **CVE-2026-159746** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159746)
- **CVE-2026-159735** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159735) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159735)
- **CVE-2026-159730** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159730)
- **CVE-2026-159725** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159725) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159725)
- **CVE-2026-159722** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159722) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159722)
- **CVE-2026-159678** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159678) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159678)
- **CVE-2026-159675** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159675) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159675)
- **CVE-2026-159673** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159673) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159673)
- **CVE-2026-159389** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159389) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159389)
- **CVE-2026-159305** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159305) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159305)
- **CVE-2026-158972** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158972) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-158972)
- **CVE-2026-158502** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158502) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-158502)
- **CVE-2026-157155** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157155) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-157155)
- **CVE-2026-157129** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157129) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-157129)
- **CVE-2026-156502** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156502)
- **CVE-2026-152453** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152453)
- **CVE-2026-147485** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147485)
- **CVE-2026-128816** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128816)
- **CVE-2026-128815** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128815)
- **CVE-2026-128814** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128814)
- **CVE-2026-128813** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128813)
- **CVE-2026-128812** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128812)
- **CVE-2026-128811** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128811)
- **CVE-2026-128810** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128810)
- **CVE-2026-128809** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128809)
- **CVE-2026-128808** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128808)
- **CVE-2026-128807** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128807)
- **CVE-2026-128806** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128806)
- **CVE-2026-128805** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128805)
- **CVE-2026-128804** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128804)
- **CVE-2026-128803** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128803)
- **CVE-2026-128802** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128802)
- **CVE-2026-128801** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128801)
- **CVE-2026-128800** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128800)
- **CVE-2026-103161** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-103161)
- **CVE-2022-51038** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2022-51038)
- **CVE-2026-162672** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162672)
- **CVE-2026-162666** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162666)
- **CVE-2026-162622** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162622)
- **CVE-2026-162567** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162567)
- **CVE-2026-162529** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162529)
- **CVE-2026-162493** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162493)
- **CVE-2026-162460** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162460)
- **CVE-2026-162457** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162457)
- **CVE-2026-162442** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162442)
- **CVE-2026-162439** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162439)
- **CVE-2026-162414** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162414)
- **CVE-2026-162198** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162198)
- **CVE-2026-162174** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162174)
- **CVE-2026-162123** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162123) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162123)
- **CVE-2026-162085** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162085) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162085)
- **CVE-2026-162046** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162046) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162046)
- **CVE-2026-162044** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162044) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162044)
- **CVE-2026-160741** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160741)
- **CVE-2026-162411** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162411)
- **CVE-2026-162408** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162408)
- **CVE-2026-162201** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162201)
- **CVE-2026-162190** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162190)
- **CVE-2026-162132** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162132)
- **CVE-2026-162127** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162127)
- **CVE-2026-162126** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162126)
- **CVE-2026-162088** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162088) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162088)
- **CVE-2026-162086** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162086) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-162086)
- **CVE-2026-161288** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161288) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-161288)
- **CVE-2026-161317** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161317) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-161317)
- **CVE-2026-161312** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161312) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-161312)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
