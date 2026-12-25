# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**24** 筆符合目前門檻的重要變化；事件統計：EPSS_INCREASED=1、NEW_CVE=23。
- Intelligence 候選：**30** 筆；P1 **7**、P2 **0**、P3 **2**、WATCH **21**。
- Baseline：state / generated_at=2026-12-24T06:55:17.952988+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-125615、CVE-2026-97229、CVE-2026-9586、CVE-2026-86934、CVE-2026-48356。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **24** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-125615｜Six Apart / Movable Type
- **Delta event**：EPSS_INCREASED (from=0.26413; to=0.74634)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.74634 / percentile=0.99518
- **CISA KEV**：listed=true / date_added=2026-12-23 / due_date=2026-12-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-01T08:17:13.447 / 2026-12-24T05:18:56.207
- **官方描述（原文）**：Six Apart Movable Type contains an OS command injection vulnerability in mt-wizard.cgi that allows an unauthenticated remote attacker to execute arbitrary operating system commands by sending a specially crafted request.

### 2. CVE-2026-159278｜Lookyloo / PlaywrightCapture
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T09:18:11.407)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00643 / percentile=0.52629
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T09:18:11.407 / 2026-12-24T09:18:11.407
- **官方描述（原文）**：PlaywrightCapture, a browser-based capture library used by Lookyloo, contains an improper access control vulnerability in its route interception logic. The library uses Playwright route handlers to block access to local files (file:// URLs) and local network resources during page capture. However, these route handlers were registered on individual pages via page.route() rather than on the browser context via page.context.route(). When a submitted HTML document opens a new window (e.g., via window.open()), the new window is a separate page that does not inherit the page-level route interception, allowing it to access local files such as /etc/passwd or configuration files containing credentials (e.g., config/generic.json with admin passwords in plain text). The captured content, including the file contents, is recorded in the HAR archive and made available for download by the submitting user via the export endpoint. This affects Lookyloo deployments that accept anonymous document submissions, as the vulnerability requires no authentication to exploit. The same bypass also allows new windows to reach web services on the internal network.

### 3. CVE-2026-159263｜ail-project / LacusCore
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T08:19:33.613)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00891 / percentile=0.61396
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T08:19:33.613 / 2026-12-24T08:19:33.613
- **官方描述（原文）**：LacusCore, the capture engine used by Lacus and Lookyloo, includes an 'only_global_lookups' setting (enabled by default) that is intended to prevent server-side captures of private or loopback IP addresses. In affected versions the guard that enforces this setting is conditioned on the absence of a user-supplied proxy: the private-IP check is skipped entirely whenever a proxy object is present in the capture request. An unauthenticated remote attacker who can submit a capture job (e.g. via the /submit endpoint) can therefore supply a proxy whose server address resolves to a loopback or private-range host, or supply a proxy object with a 'bypass' entry naming an internal host so that the headless browser connects to it directly. The capture engine then fetches the internal resource on the attacker's behalf and returns the resulting page content, HAR archive, and screenshot through the normal export endpoints. This constitutes a Server-Side Request Forgery that allows anonymous disclosure of services reachable only from the Lookyloo server or its internal network, such as unauthenticated admin interfaces or cloud instance-metadata endpoints. No authentication, special configuration changes, or user interaction are required; the default configuration is sufficient. The vulnerability affects LacusCore prior to 1.28.10 and the dependent Lacus and Lookyloo applications that bundle it.

### 4. CVE-2026-159327｜pandora-analysis / pandora
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T10:17:21.233)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.8 (HIGH)
- **EPSS**：0.00637 / percentile=0.52316
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T10:17:21.233 / 2026-12-24T10:17:21.233
- **官方描述（原文）**：The pandora malware analysis framework's TAR extraction worker in pandora/workers/extractor.py records extracted file paths using the raw tarinfo.name from archive entries rather than the sanitized path produced by Python's tarfile data filter. Although the actual extraction call correctly applies filter='data' to safely extract archive members, the subsequent path computation used to track extracted files (dest_dir / tarinfo.name) relies on the untrusted, unsanitized name from the archive. A maliciously crafted TAR archive containing entries with path traversal sequences (such as ../) or absolute paths could cause the framework to record file paths that resolve outside the intended extraction directory. Depending on how the extracted file paths are used in subsequent analysis steps, this could lead to incorrect file tracking, unintended file access, or information disclosure.

### 5. CVE-2026-159262｜Lookyloo / lookyloo-models
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T08:19:33.410)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00572 / percentile=0.48876
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T08:19:33.410 / 2026-12-24T08:19:33.410
- **官方描述（原文）**：The ProxySettings Pydantic model in lookyloo-models accepted a user-supplied 'bypass' field that was passed through to Playwright's browser context as a list of hosts to access without the configured proxy. Lookyloo's only_global_lookups setting (enabled by default) is intended to prevent capture of URLs pointing to private or internal IP addresses such as 127.0.0.1. However, this validation is skipped when a proxy is provided in the capture request. An unauthenticated remote attacker could exploit this by submitting a capture request to the /submit endpoint with a proxy configuration that includes a 'bypass' value set to an internal hostname or IP address (e.g., 127.0.0.1). This causes Playwright to connect directly to the internal service without routing through the proxy, bypassing the private-IP restriction. The attacker can then retrieve the response content, HAR data, and screenshots of the internal page via the /bin/<uuid>/export endpoint. This allows reading pages from services that are only reachable from the Lookyloo server or its internal network, including cloud metadata endpoints and unauthenticated admin interfaces. The vulnerability affects Lookyloo v1.43.2 with LacusCore 1.28.4 and the develop branch at commit 4173b6e with LacusCore 1.28.8, using default settings.

### 6. CVE-2026-159640｜Dokploy / dokploy
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-25T03:18:14.733)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-25T03:18:14.733 / 2026-12-25T03:18:14.900
- **官方描述（原文）**：Dokploy 0.28.0 before 0.31.0 contains an OS command injection and path traversal vulnerability in generateApplyPatchesCommand() that allows authenticated users to inject shell commands via an unsanitized patch filePath. Attackers with service create permission can store a patch via patch.create or patch.saveFileAsPatch containing command substitution or ../ sequences to execute commands or modify files outside the code directory during deployment.

### 7. CVE-2026-159580｜argoproj / argo-cd
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T21:18:09.010)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T21:18:09.010 / 2026-12-24T21:18:09.010
- **官方描述（原文）**：Argo CD from 2.8.0 before 2.10.0 fails to enforce the --allowed-scm-providers allowlist for Bitbucket Cloud and Azure DevOps pull request generators. Non-admin users who can manage ApplicationSets can point generators at attacker-controlled hosts with a tokenRef to leak secrets like argocd-secret and mint admin tokens.

### 8. CVE-2026-159568｜argoproj / argo-cd
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T21:18:06.773)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T21:18:06.773 / 2026-12-24T21:18:06.773
- **官方描述（原文）**：Argo CD from 1.2.0 before 3.4.19, 3.5.x before 3.5.13, and 3.6.x before 3.6.7 contains a stored cross-site scripting vulnerability in the unauthenticated /api/badge endpoint, which inserts Application health status, sync status, and revision fields into the badge SVG without escaping. A user permitted to create Applications can plant script markup in these fields that executes on the Argo CD origin with the session of any logged-in user who opens the badge URL.

### 9. CVE-2026-159564｜argoproj / argo-cd
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T21:18:05.987)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T21:18:05.987 / 2026-12-24T21:18:05.987
- **官方描述（原文）**：Argo CD from 2.1.0 before 3.4.19, 3.5.13, and 3.6.7 contains an argument injection vulnerability that allows authenticated users with applications,get permission to execute commands in repo-server via a Kustomize helmCharts releaseName. Attackers can upload a Kustomization through GetManifestsWithFiles setting releaseName to --post-renderer=/bin/sh, piping attacker-controlled rendered YAML to the shell to expose repository contents and credentials.

### 10. CVE-2026-159562｜argoproj / argo-cd
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T21:18:05.800)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T21:18:05.800 / 2026-12-24T21:18:05.800
- **官方描述（原文）**：Argo CD 1.8.0 before 3.4.19, 3.5.0 before 3.5.13, and 3.6.0 before 3.6.7 lets the repo-server, and the commit-server when the Source Hydrator is enabled, follow committed symbolic links into their clone's .git directory because the symlink check does not reject links into .git. An attacker who can push to a tracked repository can symlink kustomization.yaml, the Helm dependency marker, or hydrated output files into .git to overwrite HEAD, so a committed Git configuration runs arbitrary commands as the server user on the next fetch.

### 11. CVE-2026-159443｜facileManager / facileManager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T14:19:41.143)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T14:19:41.143 / 2026-12-24T14:19:41.143
- **官方描述（原文）**：facileManager before 6.0.11 contains an sql injection vulnerability that allows unauthenticated attackers to inject SQL through POST parameter names in admin-servers.php client registration. Attackers can use the default account key with addserial and update_from_client to read password hashes and SSH private keys via buildconf.php and activate unapproved servers.

### 12. CVE-2026-159426｜certimate-go / certimate
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T14:19:37.820)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T14:19:37.820 / 2026-12-24T14:19:37.820
- **官方描述（原文）**：Certimate through 0.4.42 contains a key exchange without entity authentication vulnerability that allows network attackers to impersonate SSH targets because the internal/tools/ssh client uses ssh.InsecureIgnoreHostKey() and defaults host key checking to none. Man-in-the-middle attackers between Certimate and a deployment target can capture configured SSH passwords, receive deployed certificate private keys, and run or alter deployment commands.

### 13. CVE-2026-159425｜certimate-go / certimate
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T14:19:37.633)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T14:19:37.633 / 2026-12-24T19:18:28.693
- **官方描述（原文）**：Certimate before 0.4.41 contains an improper certificate validation vulnerability in bizUploadNodeExecutor.Execute() that disables TLS verification when Upload workflow nodes download certificates and private keys from URLs. Man-in-the-middle attackers can present any certificate to read downloaded private keys or substitute attacker-chosen certificates and keys that Certimate stores and deploys.

### 14. CVE-2026-159421｜convex / convex-auth
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T14:19:36.853)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T14:19:36.853 / 2026-12-24T14:19:36.853
- **官方描述（原文）**：Convex Auth 0.0.25 before 0.0.98 contains an improper restriction of excessive authentication attempts in verifyCodeAndSignInImpl() and verifyCodeOnly() that allows unauthenticated attackers to bypass sign-in rate limits. Attackers can submit sign-in requests carrying only a code param to brute-force short OTP, email verification, or password reset codes and sign in as the matched user.

### 15. CVE-2026-159420｜convex / convex-auth
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T14:19:36.670)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T14:19:36.670 / 2026-12-24T14:19:36.670
- **官方描述（原文）**：Convex Auth before 0.0.100 contains an improper restriction of excessive authentication attempts in verifyCodeAndSignInImpl() that keys failed-attempt limits on the client-supplied email param. Unauthenticated attackers can submit trimmed or case-varied email variants, each with separate counters, to brute-force emailed verify or reset codes and sign in as the user.

### 16. CVE-2026-159417｜convex / convex-auth
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T14:19:36.070)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T14:19:36.070 / 2026-12-24T14:19:36.070
- **官方描述（原文）**：Convex Auth before 0.0.99 contains an improper authentication vulnerability in createVerificationCodeImpl() that lets unauthenticated attackers take over accounts by supplying an email parameter to phone providers. Attackers can submit a victim's email alongside their own phone number to sign in as the victim, or mark arbitrary phone numbers as verified on their own account.

### 17. CVE-2026-155576｜joomcoder.com / JoomCCK extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T13:18:01.253)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T13:18:01.253 / 2026-12-24T13:18:01.253
- **官方描述（原文）**：Joomla Extension - joomcoder.com - Unauthenticated remote code execution through file fields in JoomCCK extension 1.0-6.4.8 - The record copy task processed submitted file names of upload fields before the field access check and copied files without validating the source path or the target file extension. In combination with an Image field in upload mode, unauthenticated users can place an uploaded file with a PHP extension in the upload folder. The issue is fixed in version 6.4.9.

### 18. CVE-2026-128955｜Dell / System Update
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T14:19:33.940)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T14:19:33.940 / 2026-12-24T14:19:33.940
- **官方描述（原文）**：Dell System Update, versions prior to 2.3.0.2, contains a Stack-based Buffer Overflow vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to execute arbitrary code.

### 19. CVE-2026-128953｜Dell / System Update
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T14:19:33.767)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T14:19:33.767 / 2026-12-24T19:18:10.600
- **官方描述（原文）**：Dell System Update, versions prior to 2.3.0.2, contains an Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability to read, modify and delete arbitrary files.

### 20. CVE-2026-113346｜NEC Platforms, Ltd / UC Suite Contact Center, UC Suite InControl
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-25T06:18:20.670)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-25T06:18:20.670 / 2026-12-25T06:18:20.670
- **官方描述（原文）**：Missing Critical Step in Authentication in NEC Platforms,Ltd UNIVERGE SV9100 UC Suite V7.7.3 and earlier allows an unauthenticated third party to gain unauthorized access to information on the server and execute arbitrary programs.

### 21. CVE-2020-37295｜joeyism / node-git-lib
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T14:19:32.363)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T14:19:32.363 / 2026-12-24T14:19:32.363
- **官方描述（原文）**：node-git-lib through 1.6.0 contains an OS command injection vulnerability in the add() function in git.js that concatenates the files argument into a git add command. Attackers who control the value passed to add() can inject shell metacharacters such as semicolons to execute operating system commands with Node.js process privileges.

### 22. CVE-2026-159276｜Lookyloo / lookyloo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T09:18:11.200)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00598 / percentile=0.50317
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T09:18:11.200 / 2026-12-24T09:18:11.200
- **官方描述（原文）**：Lookyloo's anonymous "pull from another instance" feature (website/web/__init__.py, __get_remote_capture) is intended to restrict outbound requests to a configured pull_allow_list of hostnames. The allow-list check can be bypassed in at least two ways, allowing an unauthenticated attacker to cause the Lookyloo web server to issue HTTP requests to arbitrary internal or loopback hosts that the allow-list was meant to block. First, the check compared urlsplit(root_url).hostname against the allow-list. Because urlsplit treats the text after the last '@' as the host while the underlying HTTP client (requests/urllib3) terminates the authority component at a backslash, a URL of the form http://INTERNAL:PORT\@ALLOWED/ passes the hostname comparison but causes the actual HEAD/GET requests to be sent to INTERNAL:PORT. Second, the pull_capture_uuid parameter was used unsanitised to build URLs via urljoin; a value such as //INTERNAL:PORT/x is preserved as a network-path reference, so the status and export GET requests are directed to an attacker-chosen host and path regardless of the allow-listed domain. Preconditions: pull_allow_list is non-empty (the default configuration ships a placeholder entry); the attacker knows at least one allowed hostname; for the second variant the allowed host must respond to HEAD / with a success status. No authentication is required. Security impact: unauthenticated Server-Side Request Forgery from the Lookyloo server to internal and loopback addresses. GET redirects are followed, so an attacker-controlled server can redirect to arbitrary internal URLs. If the targeted internal service returns a Lookyloo-format export, it is imported as a new capture readable by the attacker. Error text and response timing can be used to probe whether internal ports are open, closed, or unresolvable.

### 23. CVE-2026-159268｜Lookyloo / lookyloo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T09:18:10.960)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00555 / percentile=0.47934
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T09:18:10.960 / 2026-12-24T09:18:10.960
- **官方描述（原文）**：Lookyloo is a web application for monitoring and analyzing web captures. In versions prior to 1.43.3, the investigator endpoints, including POST /tables/<table_name>/<value> (post_table), are accessible without authentication. When an unauthenticated user submits a request with a non-empty search[value] parameter to endpoints such as /tables/hostnameTable/<value>, the application performs an unbounded Redis index scan (zscan_iter without count or limit) to retrieve all capture UUIDs associated with the queried value. It then synchronously rebuilds the har2tree tree for each capture whose pickle is not yet cached, blocking the gunicorn sync worker for the duration of each rebuild. The vulnerability is compounded by three factors: (1) the index scan has no pagination or limit, returning all UUIDs for the queried hostname, domain, TLD, IP, or URL; (2) tree rebuilds are performed synchronously in the request-handling worker via asyncio.run(_create_pickle()), with cost proportional to the number of uncached captures; (3) the Flask-Caching guard keys on request.path, so varying the <value> parameter always produces a cache miss. An unauthenticated attacker can identify high-capture-count hostnames through public pages and send concurrent requests to saturate the worker pool, causing denial of service. The impact is availability-only; no confidentiality or integrity loss occurs.

### 24. CVE-2026-159260｜Lookyloo / lookyloo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-24T08:19:33.207)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00416 / percentile=0.37668
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T08:19:33.207 / 2026-12-24T08:19:33.207
- **官方描述（原文）**：Lookyloo's CapturesIndex._build_cname_chain function in lookyloo/capturecache.py resolves CNAME chains by iterating over a dictionary of known CNAME mappings using an unbounded while True loop. The loop lacks both a visited-hostname set and a maximum chain length cap. When DNS responses produce a cycle — for example, when A-record and AAAA-record lookups for two hostnames yield mutual CNAME targets (a.example.test CNAME b.example.test and b.example.test CNAME a.example.test) — the loop never terminates. Because _build_cname_chain is called after the SIGALRM-based timeout context has already exited, the capture timeout does not interrupt the infinite loop. The result is unbounded memory growth until the process is terminated by the OOM killer. The background capture-indexing worker repeatedly crashes when processing the affected capture, causing a persistent denial of service. The vulnerability is reachable through unauthenticated capture submission endpoints when the attacker controls DNS for domains included in submitted captures.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-125615｜Six Apart / Movable Type
- **Title**：Six Apart Movable Type OS Command Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.74634 / percentile=0.99518
- **CISA KEV**：listed=true / date_added=2026-12-23 / due_date=2026-12-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Six Apart Movable Type contains an OS command injection vulnerability in mt-wizard.cgi that allows an unauthenticated remote attacker to execute arbitrary operating system commands by sending a specially crafted request.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-97229｜GitLab / Community Edition and Enterprise Edition
- **Title**：GitLab Community Edition and Enterprise Edition Integer Overflow or Wraparound Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.76447 / percentile=0.99557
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
- **EPSS**：0.43607 / percentile=0.98811
- **CISA KEV**：listed=true / date_added=2026-09-02 / due_date=2026-09-05
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Sangoma Switchvox contains a SQL injection vulnerability which allows an unauthenticated remote attacker to execute arbitrary SQL statements against the backend PostgreSQL database using a single crafted request, including database operations and remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-86934｜Claris / FileMaker Server
- **Title**：Claris FileMaker Server Authorization Bypass Through User-Controlled Key Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.10487 / percentile=0.96007
- **CISA KEV**：listed=true / date_added=2026-12-16 / due_date=2026-12-19
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Claris FileMaker Server contains an authorization bypass vulnerability that could allow a request containing an extended privilege header to bypass the disabled Custom Web Publishing with XML setting and access the XML Web Publishing interface.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-48356｜Adobe / Commerce and Magento
- **Title**：Adobe Commerce and Magento Unrestricted Upload of File with Dangerous Type Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.759 / percentile=0.99544
- **CISA KEV**：listed=true / date_added=2026-10-27 / due_date=2026-11-10
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Adobe Commerce and Magento contain an unrestricted upload of file with dangerous type vulnerability that could result in arbitrary code execution in the context of the current user, potentially gaining elevated access or control over the victim's account or session.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-147577｜Fortinet / FortiAnalyzer and FortiManager
- **Title**：Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.10608 / percentile=0.96038
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Fortinet FortiAnalyzer and FortiManager contain an improper authentication vulnerability that allows an unauthenticated attacker to execute administrative commands on the affected device via crafted HTTP or HTTPS requests.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 7. CVE-2026-145717｜F5 / BIG-IP APM
- **Title**：F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.13865 / percentile=0.96731
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：F5 BIG-IP Access Policy Manager (APM) contains an improper neutralization of directives in dynamically evaluated code vulnerability when APM is provisioned and a Virtual Desktop Infrastructure (VDI) profile is configured. An unauthenticated remote attacker can send crafted requests that cause the Traffic Management Microkernel (TMM) to execute attacker-supplied code.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-159278 | P3 / 38 | Lookyloo / PlaywrightCapture | v4.0 9.2 (CRITICAL) | 0.00643 / percentile=0.52629 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-159263 | P3 / 38 | ail-project / LacusCore | v4.0 9.2 (CRITICAL) | 0.00891 / percentile=0.61396 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-159327 | WATCH / 30 | pandora-analysis / pandora | v4.0 7.8 (HIGH) | 0.00637 / percentile=0.52316 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-159262 | WATCH / 30 | Lookyloo / lookyloo-models | v4.0 8.7 (HIGH) | 0.00572 / percentile=0.48876 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-159640 | WATCH / 28 | Dokploy / dokploy | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-159580 | WATCH / 28 | argoproj / argo-cd | v4.0 9.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-159568 | WATCH / 28 | argoproj / argo-cd | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-159564 | WATCH / 28 | argoproj / argo-cd | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-159562 | WATCH / 28 | argoproj / argo-cd | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-159443 | WATCH / 28 | facileManager / facileManager | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-159426 | WATCH / 28 | certimate-go / certimate | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-159425 | WATCH / 28 | certimate-go / certimate | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-159421 | WATCH / 28 | convex / convex-auth | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-159420 | WATCH / 28 | convex / convex-auth | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-159417 | WATCH / 28 | convex / convex-auth | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-155576 | WATCH / 28 | joomcoder.com / JoomCCK extension for Joomla | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-128955 | WATCH / 28 | Dell / System Update | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-128953 | WATCH / 28 | Dell / System Update | v3.1 9.0 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-113346 | WATCH / 28 | NEC Platforms, Ltd / UC Suite Contact Center, UC Suite InControl | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2020-37295 | WATCH / 28 | joeyism / node-git-lib | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-159276 | WATCH / 22 | Lookyloo / lookyloo | v4.0 6.9 (MEDIUM) | 0.00598 / percentile=0.50317 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-159268 | WATCH / 22 | Lookyloo / lookyloo | v4.0 6.9 (MEDIUM) | 0.00555 / percentile=0.47934 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-159260 | WATCH / 22 | Lookyloo / lookyloo | v4.0 6.9 (MEDIUM) | 0.00416 / percentile=0.37668 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：23。
- EPSS 未確認：16；Exploitation status 未確認：14。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-25T07:14:22.454350+00:00`；Delta generated at：`2026-12-25T07:14:22.454350+00:00`。

---

## 可驗證資料來源

- **CVE-2026-125615** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125615) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-125615) · [Vendor / Advisory (sixapart.jp)](https://www.sixapart.jp/movabletype/news/2026/12/01-1100.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-97229** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97229) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-97229) · [Vendor / Advisory (ruby-lang.org)](https://www.ruby-lang.org/en/news/2026/10/23/regexp-fixes-for-gitlab-cves) · [Vendor / Advisory (docs.gitlab.com)](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-4-2-released/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9586** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9586) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9586) · [Vendor / Advisory (sangomakb.atlassian.net)](https://sangomakb.atlassian.net/wiki/spaces/Switchvox/pages/1802371073/Switchvox+-+Release+Notes+Version+8.4.0.2+July+14+2026) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-86934** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86934) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86934) · [Vendor / Advisory (support.claris.com)](https://support.claris.com/s/answerview?anum=000049217&language=en_US) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-48356** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-48356) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-48356) · [Vendor / Advisory (adobe.com)](https://www.adobe.com/trust/security/products/commerce/apsb26-73.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-159278** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159278) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159278)
- **CVE-2026-159263** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159263) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159263)
- **CVE-2026-159327** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159327) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159327)
- **CVE-2026-159262** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159262) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159262)
- **CVE-2026-159640** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159640)
- **CVE-2026-159580** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159580)
- **CVE-2026-159568** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159568)
- **CVE-2026-159564** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159564)
- **CVE-2026-159562** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159562)
- **CVE-2026-159443** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159443)
- **CVE-2026-159426** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159426)
- **CVE-2026-159425** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159425)
- **CVE-2026-159421** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159421)
- **CVE-2026-159420** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159420)
- **CVE-2026-159417** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159417)
- **CVE-2026-155576** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155576)
- **CVE-2026-128955** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128955)
- **CVE-2026-128953** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128953)
- **CVE-2026-113346** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-113346)
- **CVE-2020-37295** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2020-37295)
- **CVE-2026-159276** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159276) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159276)
- **CVE-2026-159268** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159268) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159268)
- **CVE-2026-159260** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159260) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159260)
- **CVE-2026-147577** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147577) · [Vendor / Advisory (fortiguard.com)](https://www.fortiguard.com/psirt/FG-IR-26-290) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-145717** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145717) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145717) · [Vendor / Advisory (my.f5.com)](https://my.f5.com/manage/s/article/K000163963) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
