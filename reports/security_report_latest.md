# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**158** 筆符合目前門檻的重要變化；事件統計：EXPLOITATION_CHANGED=1、NEW_CVE=155、NEW_KEV=2。
- Intelligence 候選：**30** 筆；P1 **2**、P2 **0**、P3 **11**、WATCH **17**。
- Baseline：state / generated_at=2026-12-22T07:11:38.315769+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-145459、CVE-2026-138442。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **158** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-145459｜Apple / iOS and iPadOS
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.0 (HIGH)
- **EPSS**：0.00355 / percentile=0.30893
- **CISA KEV**：listed=true / date_added=2026-12-22 / due_date=2026-12-25
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-21T21:18:02.827 / 2026-12-23T05:19:51.723
- **官方描述（原文）**：Apple iOS and iPadOS contain a SQL injection vulnerability in MobileBackup in which processing a maliciously crafted SQLite database during backup may lead to arbitrary code execution.

### 2. CVE-2026-138442｜ServiceNow / ServiceNow AI Platform
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01582 / percentile=0.7693
- **CISA KEV**：listed=true / date_added=2026-12-22 / due_date=2026-12-25
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-17T20:18:10.357 / 2026-12-23T05:19:46.783
- **官方描述（原文）**：ServiceNow AI Platform contains a use of externally-controlled input to select classes or code (“unsafe reflection”) vulnerability that allows an unauthenticated remote attacker to bypass script sandbox restrictions and execute arbitrary code on an affected instance.

### 3. CVE-2026-98432｜Linux / Linux
- **Delta event**：EXPLOITATION_CHANGED (from=unconfirmed; to=none)
- **Risk**：P3 / score 60；reasons：CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、DELTA_EXPLOIT_ESCALATION(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.85109 / percentile=0.99718
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-10-15T13:17:13.987 / 2026-12-23T05:20:02.433
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: ipv4: free inet_opt and ireq_opt after an RCU grace period tcp_v4_syn_recv_sock() transfers ownership of ireq->ireq_opt to the child socket (newinet->inet_opt) without copying it. Another cpu can concurrently process a retransmitted SYN for the same request socket, and send a SYNACK from tcp_check_req(). tcp_v4_send_synack() and inet_csk_route_req() read ireq->ireq_opt under rcu_read_lock() only, and ip_build_and_send_pkt() and ip_options_build() then read opt->optlen twice. Note that the SYNACK timer itself is not an issue: it holds a reference on its request socket, and inet_csk_reqsk_queue_drop() calls timer_delete_sync() before the child can be freed. Since commit 079096f103fa ("tcp/dccp: install syn_recv requests into ehash table"), request sockets are processed without holding the listener lock, so nothing prevents the child socket from being freed while the SYNACK is still being built. TCP child sockets do not have SOCK_RCU_FREE, and inet_sock_destruct() frees inet_opt with a plain kfree(), leading to a use-after-free in ip_options_build(). A similar issue exists with request socket migration (net.ipv4.tcp_migrate_req=1, or a BPF_SK_REUSEPORT_SELECT_OR_MIGRATE program). reqsk_timer_handler() clones the request socket with inet_reqsk_clone(), so that the old request socket and its clone share the same ireq_opt, then reqsk_migrate_reset() clears the pointer in the old one. Another cpu holding a reference on the old request socket can still be using these options (sending a SYNACK, or creating a child in tcp_v4_syn_recv_sock()) when the clone is freed, and tcp_v4_reqsk_destructor() also uses a plain kfree(). Readers already use RCU, and other paths replacing inet_opt (do_ip_setsockopt(), cipso_v4_sock_setattr()...) already use kfree_rcu(). Use kfree_rcu() in inet_sock_destruct() and tcp_v4_reqsk_destructor() as well. IPv6 is not affected by the first issue, because tcp_v6_syn_recv_sock() duplicates the options. tcp_v6_reqsk_destructor() has the same migration issue with ipv6_opt, which is only set by CALIPSO. This will be addressed in a separate patch.

### 4. CVE-2026-157999｜fabric-testbed / AMHandlers
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T17:19:14.487)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T17:19:14.487 / 2026-12-22T21:57:21.360
- **官方描述（原文）**：AMHandlers provides resource handlers for the FABRIC testbed. From version 1.5.0 through 2.0.2, its CPU pinning and NUMA tuning operational actions pass caller-supplied values to an Ansible shell task without adequate validation. An authenticated user authorized to perform one of these actions on a provisioned resource can cause commands to run on the worker node under the account used by the Aggregate Manager. Version 2.1.0 fixes the issue

### 5. CVE-2026-157907｜bpatrik / pigallery2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T16:24:13.213)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T16:24:13.213 / 2026-12-22T17:07:59.697
- **官方描述（原文）**：PiGallery2 3.5.2 before 4.0.0 contains an improper authentication vulnerability in OIDCAuthService that maps OIDC logins to local users by the email local-part. Attackers holding an account at the configured OpenID Connect provider with a matching email local-part can complete login at the oidc callback endpoint to impersonate local users, including administrators.

### 6. CVE-2026-157312｜Proxmox Server Solutions GmbH / spiceterm
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:25.067)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:25.067 / 2026-12-22T16:23:56.580
- **官方描述（原文）**：Proxmox VE spiceterm before 3.4.3 contains an integer overflow in init_spiceterm() that allows users with VM.Console permission to overflow the heap by sending unclamped terminal dimensions. Attackers can send a crafted VD_AGENT_MONITORS_CONFIG message over a SPICE console to wrap the cell buffer size and execute commands as root on the host.

### 7. CVE-2026-157279｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:18.640)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:18.640 / 2026-12-22T16:23:44.587
- **官方描述（原文）**：mcp-memory-service before 11.15.0 contains a missing authentication vulnerability in the mcp-memory-server streamable HTTP entry point that ignores configured API key or OAuth settings. When bound to a non-loopback address via MCP_HTTP_HOST, unauthenticated network attackers can call store_memory, retrieve_memory, list_memories and delete_memory to read, plant and delete memories.

### 8. CVE-2026-157278｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:18.447)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:18.447 / 2026-12-22T15:18:43.380
- **官方描述（原文）**：mcp-memory-service 5.0.4 before 13.0.0 contains a use of default credentials vulnerability in tools/docker/docker-compose.http.yml that sets MCP_API_KEY to a documented placeholder value. Unauthenticated network attackers can present the documented key to the HTTP API exposed on port 8000 to read, modify, and delete stored memories.

### 9. CVE-2026-156912｜Edimax / BR-6428NS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T16:23:37.973)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T16:23:37.973 / 2026-12-22T19:18:44.377
- **官方描述（原文）**：A vulnerability was determined in Edimax BR-6428NS 1.16. Affected is the function formUploadConfig of the file /bin/webs of the component Web Interface. This manipulation causes missing authentication. Remote exploitation of the attack is possible. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### 10. CVE-2026-156911｜Edimax / BR-6428nS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T16:23:36.777)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T16:23:36.777 / 2026-12-22T16:23:37.937
- **官方描述（原文）**：A vulnerability was found in Edimax BR-6428nS 1.16. This impacts the function formUpload of the file /bin/webs of the component Web Server. The manipulation of the argument binary results in improper verification of cryptographic signature. The attack may be launched remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 11. CVE-2026-156354｜D-Link / DCS-933L
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T13:19:22.483)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T13:19:22.483 / 2026-12-22T13:19:22.733
- **官方描述（原文）**：A flaw has been found in D-Link DCS-933L 1.14.11. This affects the function landap_change_idpassword of the component lanconfig. This manipulation causes os command injection. The attack can be initiated remotely. The exploit has been published and may be used.

### 12. CVE-2026-102659｜pheditor / pheditor
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T18:19:21.147)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T18:19:21.147 / 2026-12-22T19:18:05.917
- **官方描述（原文）**：Pheditor is a single-file editor and file manager written in PHP. In versions 2.0.1 and earlier, Pheditor's forced password-change flow checks whether the stored administrator password is still the default but does not verify the current password supplied by the requester. On an instance still using the default, an unauthenticated attacker can replace the administrator password and obtain an authenticated session without knowing the existing password. Instances no longer using the default do not meet the stated prerequisite. Version 2.0.8 fixes the issue.

### 13. CVE-2020-37293｜keymetrics / vizion
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:27.770)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:27.770 / 2026-12-22T15:52:21.850
- **官方描述（原文）**：Keymetrics vizion before 2.1.0 contains an OS command injection vulnerability in git.revert() that concatenates the revertTo() revision value into a git reset command. Attackers controlling the revision argument can inject shell metacharacters like semicolons, backticks, or $() to execute operating system commands with Node.js process privileges.

### 14. CVE-2026-77861｜basho / riak_core
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T17:19:16.340)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.01856 / percentile=0.80378
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T17:19:16.340 / 2026-12-22T21:58:10.757
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in the partition handoff receiver of riak_core, as shipped in riak_core_lite, OpenRiak riak_core, riak_core_ng and riak_core_ng_up, allows an unauthenticated remote attacker to crash a node via a crafted handoff frame. The handoff listener accepts TCP connections on the configured handoff port and hands each socket to riak_core_handoff_receiver, which decodes the payload of PT_MSG_BATCH, PT_MSG_VERIFY_NODE and PT_MSG_CONFIGURE frames with binary_to_term/1 and the PT_MSG_OLDSYNC payload with binary_to_atom/2 before any authentication takes place. A single frame that names enough previously unseen atoms fills the atom table and aborts the virtual machine, taking down the node and every application on it. This issue affects riak_core_ng_up: from 1.0.0 onward; riak_core_ng: from 1.0.0 onward; riak_core: before 3.4.2; riak_core_lite: from 0.9.0 before 0.11.2 and from 1.0.0 onward.

### 15. CVE-2026-157915｜ikaros-dev / ikaros
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T16:24:17.607)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T16:24:17.607 / 2026-12-22T20:19:32.250
- **官方描述（原文）**：Ikaros 1.2.1 before 1.2.7 contains a missing authentication vulnerability in the Subsonic-compatible /rest/** API because DefaultSubsonicService.authenticate() accepts any credentials. Unauthenticated attackers can call getArtists, search, stream, and getCoverArt to download the media library, or createPlaylist and deletePlaylist as the administrator.

### 16. CVE-2026-157865｜Arize-ai / phoenix
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T15:18:46.647)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T15:18:46.647 / 2026-12-22T16:24:05.723
- **官方描述（原文）**：Arize Phoenix 5.0.0 through 23.2.0 contains a password reset poisoning vulnerability in _initiate_password_reset() that builds reset links from the client-supplied Referer header. Unauthenticated attackers can send POST /auth/password-reset-email with a malicious Referer, capturing the victim's reset token when clicked to take over accounts, including administrators.

### 17. CVE-2026-157324｜busybox / busybox
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:30.657)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.3 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:30.657 / 2026-12-22T16:24:01.267
- **官方描述（原文）**：BusyBox httpd 1.31.0 through 1.38.0 contains an environment variable injection vulnerability that allows unauthenticated remote attackers to set HTTP_PROXY for CGI scripts via a Proxy request header. Attackers can send a Proxy header to CGI endpoints whose scripts make outbound HTTP requests, redirecting those requests and their credentials to an attacker-controlled proxy.

### 18. CVE-2026-157291｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:20.980)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:20.980 / 2026-12-22T16:23:49.047
- **官方描述（原文）**：mcp-memory-service before 13.2.1 contains an origin validation error in the mcp-memory-server entry point that skips Host and Origin validation when bound to 127.0.0.0/8 addresses other than 127.0.0.1. Attackers can use DNS rebinding from a malicious web page to send unauthenticated JSON-RPC requests and call memory tools to read, store, and delete memories.

### 19. CVE-2026-157290｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:20.783)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:20.783 / 2026-12-22T15:18:44.033
- **官方描述（原文）**：mcp-memory-service 12.4.0 before 12.9.0 contains a missing authorization vulnerability in the handle_get_prompt() prompts/get handler, which skips OAuth store scope checks. Attackers holding a token scoped to a single store can request memory_analysis, knowledge_export, memory_review or memory_cleanup prompts to read memories from unauthorized stores.

### 20. CVE-2026-157282｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:19.220)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:19.220 / 2026-12-22T16:23:45.683
- **官方描述（原文）**：mcp-memory-service before 12.10.0 contains a user interface misrepresentation vulnerability in the OAuth authorize page that hides the requesting client, redirect URI and scope. Unauthenticated attackers can register a client via open Dynamic Client Registration and phish the owner's API key consent to obtain admin-scoped tokens that read, modify and delete memories.

### 21. CVE-2026-157269｜rConfig / rConfig Core
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:16.707)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:16.707 / 2026-12-22T15:52:21.850
- **官方描述（原文）**：rConfig Core 8.0.0 before 8.3.7 and rConfig Pro 8.0.0 before 8.5.1 contain an information disclosure vulnerability because MASK_DEVICE_CREDENTIALS is applied only in DeviceController. Attackers with a non-administrative User role can query CategoryController, TaskController, or DeviceCredentialsController endpoints to read decrypted credentials for managed routers, switches and firewalls.

### 22. CVE-2026-157267｜rConfig / rConfig Core
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:16.317)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:16.317 / 2026-12-22T16:23:40.050
- **官方描述（原文）**：rConfig Core 8.0.0 before 8.3.7 contains an information disclosure vulnerability that allows authenticated users to read decrypted credentials through settings API show actions. Attackers with a non-administrative User role can request /api/settings/email/1 or /api/settings/banner/1 to obtain SMTP and default device and enable passwords in cleartext.

### 23. CVE-2026-156913｜Edimax / BR-6428nS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T17:19:12.000)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T17:19:12.000 / 2026-12-22T17:19:12.220
- **官方描述（原文）**：A vulnerability was identified in Edimax BR-6428nS 1.16. Affected by this vulnerability is the function setWAN of the file /bin/webs of the component goform. Such manipulation of the argument pppUserName leads to out-of-bounds write. The attack can be executed remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 24. CVE-2026-156910｜Edimax / IC-5150W
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T16:23:36.490)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T16:23:36.490 / 2026-12-22T20:19:22.910
- **官方描述（原文）**：A vulnerability has been found in Edimax IC-5150W, IC-5160GC, IC-7113W and IC-3140W up to 3.10. This affects an unknown function of the file /camera-cgi/private/factory.cgi. The manipulation of the argument host leads to os command injection. The attack may be initiated remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 25. CVE-2026-156903｜Qihoo 360 / S5 Robot Vacuum
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T15:18:36.633)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T15:18:36.633 / 2026-12-22T16:23:35.283
- **官方描述（原文）**：A vulnerability was detected in Qihoo 360 S5 Robot Vacuum up to 1.8.9.2976. The affected element is an unknown function of the file /app/watchDoge of the component USB Update Routine. Performing a manipulation results in os command injection. The attack is only possible with local access. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 26. CVE-2026-156340｜TOTOLINK / A950RG
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:39.960)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.01052 / percentile=0.66097
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:39.960 / 2026-12-22T19:18:40.213
- **官方描述（原文）**：A vulnerability was determined in TOTOLINK A950RG up to 4.1.2cu.5268_B20221104. Affected is the function setWiFiWdsAddConfig of the file wireless.so. Executing a manipulation of the argument wdsList can lead to stack-based buffer overflow. The attack can be launched remotely. The exploit has been publicly disclosed and may be utilized.

### 27. CVE-2026-156339｜TOTOLINK / A950RG
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T13:19:21.017)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.01171 / percentile=0.6915
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T13:19:21.017 / 2026-12-22T13:19:21.277
- **官方描述（原文）**：A vulnerability was found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. This impacts the function setIPv6LanCfg.set_DhcpSParam in the library /lib/cste_modules/ipv6.so. Performing a manipulation of the argument interfacenameds results in stack-based buffer overflow. The attack can be initiated remotely. The exploit has been made public and could be used.

### 28. CVE-2026-156337｜TOTOLINK / A950RG
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:39.697)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.01509 / percentile=0.75866
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:39.697 / 2026-12-22T19:18:39.923
- **官方描述（原文）**：A flaw has been found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. The impacted element is the function setWiFiRepeaterConfig in the library /lib/cste_modules/wireless.so. This manipulation of the argument apcliKey causes stack-based buffer overflow. It is possible to initiate the attack remotely. The exploit has been published and may be used.

### 29. CVE-2026-156255｜Linksys / Velop LN1100
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:38.630)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.01165 / percentile=0.69027
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:38.630 / 2026-12-22T19:18:38.850
- **官方描述（原文）**：A security vulnerability has been detected in Linksys Velop LN1100 1.0.9.216616. This impacts an unknown function of the file /cgi-bin/container.cgi?CMD=install of the component Web Interface CGI Handler. Such manipulation of the argument c_name leads to path traversal. It is possible to launch the attack remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 30. CVE-2026-156254｜Linksys / Velop LN1100
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:02.710)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.04274 / percentile=0.91594
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:02.710 / 2026-12-22T14:20:02.940
- **官方描述（原文）**：A weakness has been identified in Linksys Velop LN1100 1.0.9.216616. This affects the function ExecSysCommand of the component JNAP Diagnostics. This manipulation of the argument cmd/param causes os command injection. It is possible to initiate the attack remotely. The exploit has been made available to the public and could be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 31. CVE-2026-155820｜PHPCRM / StudERP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T17:19:02.250)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T17:19:02.250 / 2026-12-22T21:58:10.757
- **官方描述（原文）**：StudERP 17.1.1 contains an unrestricted file upload vulnerability in the photo field of the guru/profile/update teacher profile endpoint, which does not validate the extension or content of uploaded files and stores them in a web-accessible location where the web server executes them. Authenticated attackers with a teacher account can upload a PHP file as their profile photo and request its stored path to execute arbitrary code on the server.

### 32. CVE-2026-150083｜benoitc / hackney
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T08:19:03.110)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：0.00593 / percentile=0.49895
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T08:19:03.110 / 2026-12-22T18:19:36.433
- **官方描述（原文）**：Inefficient Algorithmic Complexity vulnerability in hackney_altsvc in benoitc hackney allows an HTTP server to consume the CPU of the client node via an Alt-Svc response header of malformed entries. hackney_altsvc:parse_entries/2 checks that the parser made progress with Rest =:= Stripped, which compares the whole remaining header by content for each entry that starts with a non-token byte. The cost of a value such as !,!,!, grows with the square of its length. hackney_altsvc:parse_and_cache/3 runs in the connection process on every response, with default options. HTTP/1.1 limits the header section to 1 MiB. HTTP/2 has no limit on the decoded header list, and Alt-Svc fields repeated through the HPACK dynamic table decode to megabytes from a header block of a few kilobytes. A client that requests such a server repeatedly stops completing its other requests. This issue affects hackney: from 4.0.1 before 4.14.0.

### 33. CVE-2026-147783｜benoitc / hackney
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T08:19:02.867)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：0.00593 / percentile=0.49895
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T08:19:02.867 / 2026-12-22T19:18:28.630
- **官方描述（原文）**：Improperly Controlled Sequential Memory Allocation vulnerability in hackney_ws in benoitc hackney allows a WebSocket server to exhaust the memory of the client node via empty non-final fragments. hackney_ws:parse_payload/9 and hackney_ws:parse_active_payload/8 keep each non-final fragment as one element of frag_buffer and count only its payload bytes against max_message_size. A fragment without payload adds an element and adds 0 to the count, so the limit is never reached, whatever its value. A server that the client connected to with hackney:ws_connect/2 can send two-byte continuation frames and never send a final frame. The hackney_ws process grows with each frame, and the application receives no message and no error. This issue affects hackney: from 4.0.1 before 4.14.0.

### 34. CVE-2026-141131｜benoitc / hackney
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T08:19:01.387)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：0.00593 / percentile=0.49895
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T08:19:01.387 / 2026-12-22T19:18:21.917
- **官方描述（原文）**：Allocation of Resources Without Limits or Throttling vulnerability in hackney_conn and hackney_altsvc in benoitc hackney allows an HTTP/2 server to exhaust the memory of the client node via a response with repeated Alt-Svc header fields. hackney starts the h2 connection without max_header_list_size, so the decoded header list of an HTTP/2 response has no limit. A header block that adds one alt-svc field to the HPACK dynamic table and then references it many times decodes to megabytes of field values from a few kilobytes on the wire. hackney_altsvc:parse_and_cache/3 runs in the connection process on every response, with default options. It joins all Alt-Svc values into one binary, with a copy of the joined tail for each field, and then trims, lower-cases and parses the whole value. One such response makes the client use gigabytes of memory, and the operating system can stop the node. This issue affects hackney: from 4.0.0 before 4.14.0.

### 35. CVE-2026-135639｜elixir-plug / plug
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:19:28.637)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:19:28.637 / 2026-12-22T19:18:19.200
- **官方描述（原文）**：Allocation of Resources Without Limits or Throttling vulnerability in plug_multipart in elixir-plug plug allows an unauthenticated remote attacker to exhaust memory via a multipart request whose parts carry many short header lines. Plug.Conn.read_part_headers/2 limits the header block of a part in bytes and does not limit its number of lines. Each parsed header holds more memory than its line occupies in the request. In src/plug_multipart.erl, :plug_multipart.parse_headers/2 builds each header name and value by appending to an empty binary, which allocates at least 256 bytes for each. Plug.Parsers.MULTIPART charges each header against its :length limit at less than the memory the header holds, and subtracts the charge only after the whole block is parsed. Any endpoint that uses Plug.Parsers with the :multipart parser is reachable. This issue affects plug: from 1.4.0-rc.0 before 1.20.5.

### 36. CVE-2026-130409｜elixir-plug / plug
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:19:26.973)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:19:26.973 / 2026-12-22T19:18:16.773
- **官方描述（原文）**：Allocation of Resources Without Limits or Throttling vulnerability in Plug.Conn.Query in elixir-plug plug allows an unauthenticated remote attacker to exhaust memory via a single request with many short, deeply nested parameter keys. The decoder allocates memory in proportion to the number of key segments in the input, not its size in bytes, and it does not limit the total number of parameters. A 1 MB urlencoded body of 10,000 keys with 32 nesting levels each, which is within the default :length limit, peaks at 217 MB of process heap. In lib/plug/conn/query.ex, Plug.Conn.Query.decode_each/2 stores every prefix of each key as its own entry in one intermediate map, and Plug.Conn.Query.decode_done/2 builds the result while that map is still live. Plug.Parsers.URLENCODED, Plug.Parsers.MULTIPART and Plug.Conn.fetch_query_params/2 pass request data to this decoder. This issue affects plug: from 1.15.0 before 1.20.5.

### 37. CVE-2026-123636｜OpenRiak / riak_kv
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T17:18:39.453)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.01211 / percentile=0.70092
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T17:18:39.453 / 2026-12-22T21:58:10.757
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in the handoff data handler of OpenRiak riak_kv allows a remote attacker to crash a node via a crafted handoff object. riak_kv_vnode:handle_handoff_data/2 decodes each object it receives during partition handoff with binary_to_term/1 in decode_binary_object/1, and again in riak_object:from_binary/3, without the safe option. The riak_core handoff receiver forwards PT_MSG_OBJ frames to the vnode without decoding them, so this decode is reachable even where the receiver's own decoding is safe, and the receiver checks no peer before forwarding unless handoff_ssl_options is set. A single object that names enough previously unseen atoms fills the atom table and aborts the virtual machine. The try/catch in handle_handoff_data/2 does not prevent this, because the atoms are interned before any pattern match fails. This issue affects riak_kv: before 3.4.2.

### 38. CVE-2026-102651｜danieleteti / delphimvcframework
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T18:19:20.570)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T18:19:20.570 / 2026-12-22T21:58:10.757
- **官方描述（原文）**：DelphiMVCFramework is an open-source framework for building RESTful services, JSON-RPC APIs, web applications and MCP servers with Delphi. In versions 3.5.0-silicon-rc4 and earlier, the JWT middleware uses a publicly known signing secret when an application enables it without providing its own secret. An unauthenticated remote attacker can forge a token accepted by those deployments and impersonate users or assume their roles. The default is present in the middleware's convenience API as well as constructors. Version 3.5.0-silicon-rc5 fixes the issue.

### 39. CVE-2026-77229｜Camunda / Camunda 8
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T20:19:35.260)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T20:19:35.260 / 2026-12-22T20:19:35.420
- **官方描述（原文）**：Camunda 8.9.0 before 8.9.18 and 8.10.0-alpha4 through 8.10.0-alpha5 contain an insecure deserialization vulnerability in the Zeebe cluster transport, where Namespaces.BASIC registers Kryo's JavaSerializer for the map entry type returned by Guava's Maps.immutableEntry. JavaSerializer delegates to java.io.ObjectInputStream, which ignores Kryo's registration allowlist, so any object graph nested in a map entry key or value is reconstructed despite setRegistrationRequired(true) on the SWIM gossip, cluster event, unicast and Raft paths. Attackers able to reach the unauthenticated cluster ports can send a crafted message that deserializes arbitrary classes and, combined with a gadget chain such as the bundled Commons Collections 3.1-RC1 library, can lead to code execution as the broker service account.

### 40. CVE-2026-67467｜NVIDIA / Dynamo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:21:18.843)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:21:18.843 / 2026-12-22T19:18:55.513
- **官方描述（原文）**：NVIDIA Dynamo for Linux contains a vulnerability where an unauthenticated network attacker could cause deserialization of untrusted data. A successful exploit of this vulnerability might lead to code execution, data tampering, denial of service, and information disclosure.

### 41. CVE-2026-47607｜NVIDIA / UFM Enterprise - GA
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:21:17.243)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:21:17.243 / 2026-12-22T19:18:54.333
- **官方描述（原文）**：NVIDIA UFM Enterprise for InfiniBand platforms contains a vulnerability in the SHARP_AM component, where a user on the compute node could cause a stack-based buffer overflow by sending crafted messages. A successful exploit of this vulnerability might lead to code execution.

### 42. CVE-2026-158336｜twentyhq / twenty
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T00:19:03.670)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T00:19:03.670 / 2026-12-23T00:19:03.833
- **官方描述（原文）**：Twenty before 2.74.0 contains an improper authentication vulnerability in workspace invitation handling that allows unauthenticated attackers to claim pending invitations by registering the invitee's email when email verification is not required. Attackers can obtain the personalInviteToken from signUp, signIn or currentUser responses and redeem it via signUpInWorkspace or password sign-in to join the workspace with the invitation's role.

### 43. CVE-2026-158298｜OpenVoiceOS / ovos-tts-plugin-cotovia
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T23:18:41.493)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T23:18:41.493 / 2026-12-22T23:18:41.493
- **官方描述（原文）**：ovos-tts-plugin-cotovia before 0.5.1a1 contains an OS command injection vulnerability in CotoviaTTSPlugin.get_tts() that interpolates the text to synthesize into a shell command run with subprocess.call(shell=True). Attackers who control spoken text, such as unauthenticated ovos-tts-server clients, can include $() or backtick command substitution to execute commands as the TTS process user.

### 44. CVE-2026-158278｜avitorio / outstatic
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T23:18:37.670)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T23:18:37.670 / 2026-12-22T23:18:37.670
- **官方描述（原文）**：Outstatic 1.5.0-canary.0 before 2.2.6 contains a cross-site scripting vulnerability in the /api/outstatic/media/* route that serves fetched GitHub files without Content-Type or CSP headers. Attackers can send signed-in editors a media link to attacker-hosted HTML or SVG files, executing script that steals the editor's session and repo-scoped GitHub token.

### 45. CVE-2026-158271｜rConfig / rConfig Core
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T23:18:36.217)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T23:18:36.217 / 2026-12-22T23:18:36.217
- **官方描述（原文）**：rConfig Core 8.0.0 before 8.3.10 and rConfig Pro 8.0.0 before 8.5.1 contain a cross-site scripting vulnerability via client-side Vue template injection on sign-in pages, allowing attackers to execute script in victims' browsers. Authenticated users can store Vue expressions in the login banner via PATCH /api/settings/banner/1, and unauthenticated attackers can craft /password/reset/{token} links to steal sign-in credentials and act within victim sessions.

### 46. CVE-2026-158270｜rConfig / rConfig Core
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T23:18:36.010)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T23:18:36.010 / 2026-12-22T23:18:36.177
- **官方描述（原文）**：rConfig Core 8.0.0 before 8.3.9 contains an improper certificate validation vulnerability in SocialiteController::redirect() that disables TLS verification when downloading SAML2 identity provider metadata. Network-positioned attackers can serve metadata containing a signing certificate they control to forge SAML sign-ins as any SSO-linked account, including administrators.

### 47. CVE-2026-158251｜Proxmox Server Solutions GmbH / libpve-network-api-perl
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T23:18:32.437)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T23:18:32.437 / 2026-12-22T23:18:32.437
- **官方描述（原文）**：Proxmox VE libpve-network-api-perl before 1.6.16 contains an OS command injection vulnerability that allows SDN administrators to execute root commands by abusing inconsistent subnet identifier parsing. Attackers holding the PVESDNAdmin role can create a subnet with shell metacharacters interpolated into ifupdown2 route or SNAT lines, executing commands as root on every cluster node.

### 48. CVE-2026-158243｜kalcaddle / kodbox
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T23:18:30.987)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T23:18:30.987 / 2026-12-22T23:18:30.987
- **官方描述（原文）**：Kodbox before 1.71.04 contains an authentication bypass vulnerability in KodSSO::checkToken() that allows unauthenticated attackers to forge identities by spoofing the Host header. Attackers can point the Host, X-Forwarded-Host, or X-Forwarded-Server header at a controlled server returning forged administrator JSON to reach the bundled Adminer database manager.

### 49. CVE-2026-158192｜Red Hat / Confidential Compute Attestation
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T21:18:10.877)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T21:18:10.877 / 2026-12-22T21:18:11.030
- **官方描述（原文）**：Source review identified potential unauthenticated cross-namespace access through Agent Sandbox's router. In the reviewed allow-all configuration, a caller able to reach the router can name another tenant's sandbox and proxy requests into it, including sandbox process-execution requests. This may bypass the sandbox network isolation that trusts the router as an authorized ingress source.

### 50. CVE-2026-158189｜Red Hat / Multicluster Global Hub
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T20:19:33.263)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T20:19:33.263 / 2026-12-22T20:19:33.437
- **官方描述（原文）**：Source review identified potential privilege escalation during Multicluster Global Hub initialization. A tenant-created MulticlusterGlobalHub or MulticlusterGlobalHubAgent can be selected as the singleton instance and cause ServiceAccounts in the tenant's namespace to receive broad cluster permissions. Additional resources can also disrupt reconciliation of an existing instance. The escalation path can expose Secrets or RBAC authority if the generated identities are usable by the tenant.

### 51. CVE-2026-158040｜Amazon / djl
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T20:19:32.890)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T20:19:32.890 / 2026-12-22T21:57:21.360
- **官方描述（原文）**：Inclusion of functionality from an untrusted control sphere in the model loading component in Amazon Deep Java Library before 0.39.0 might allow a context-dependent actor to execute arbitrary code in the process that loads the model via a model package that bundles precompiled Java classes or JAR files. To remediate this issue, users should upgrade to version 0.39.0 or later. In 0.39.0 and later, classes bundled in a model package are loaded only when DJL_LOAD_BUNDLED_CLASSES or -Dai.djl.load_bundled_classes is set, which should be enabled only for models from trusted sources.

### 52. CVE-2026-157933｜teamhanko / hanko
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T16:24:22.477)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T16:24:22.477 / 2026-12-22T16:24:23.583
- **官方描述（原文）**：Hanko before 3.1.0 contains an improper authentication vulnerability in LinkAccount() that skips the email verification check for Flow API OAuth/OIDC logins. Unauthenticated attackers can sign in at a configured provider with an unverified victim email to link the identity and receive a login token for the victim's account.

### 53. CVE-2026-157914｜lucee / Lucee
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T16:24:17.410)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T16:24:17.410 / 2026-12-22T17:07:37.763
- **官方描述（原文）**：Lucee before 5.4.4.22 and 6.0 before 6.0.1.1 contains a missing authentication vulnerability in the Admin.cfc invoke() method that lets unauthenticated attackers reach the cfadmin schedule action before password checks. Attackers can call Admin.cfc invoke with any password to create a scheduled task that writes attacker-controlled .cfm files under the web root, then request them to execute code.

### 54. CVE-2026-157894｜cypht-org / cypht
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T16:24:06.967)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T16:24:06.967 / 2026-12-22T19:18:53.300
- **官方描述（原文）**：Cypht before 2.15.0 contains an improper certificate validation vulnerability because Hm_SMTP, Hm_IMAP and Hm_Discover_Services disable verify_peer and verify_peer_name for TLS connections. Attackers positioned between the Cypht server and a mail server can present any certificate to intercept TLS sessions and capture mail credentials and message content.

### 55. CVE-2026-157866｜LibVNC / LibVNCServer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T15:18:46.830)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T15:18:46.830 / 2026-12-22T15:52:00.910
- **官方描述（原文）**：LibVNCServer through 0.9.15 contains a heap-based buffer overflow in the Tight encoder that allows connected VNC clients to read and write past buffer bounds via an inconsistent pixel format. Attackers can send SetPixelFormat with 8 or 16 bits per pixel and depth 24, select Tight or TightPNG encoding, and request framebuffer updates to leak heap memory, crash the server, or execute code.

### 56. CVE-2026-157298｜Axigen / Axigen Mail Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:22.360)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:22.360 / 2026-12-22T20:19:30.167
- **官方描述（原文）**：Axigen Mail Server before 10.6.43 and 10.7.6 contains a weak pseudo-random number generator vulnerability that exposes generator output used for security tokens to unauthenticated clients. Remote unauthenticated attackers can observe the exposed output to predict future password recovery tokens and take over accounts with a recovery method configured.

### 57. CVE-2026-157283｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:19.417)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:19.417 / 2026-12-22T20:19:29.663
- **官方描述（原文）**：mcp-memory-service before 13.6.0 contains a stored cross-site scripting vulnerability in the web dashboard app.js, where showDocumentChunks() and viewDocumentMemory() insert page labels without encoding. Attackers with write access to the memory store can save memories with HTML in page labels to execute script when users open document views, exposing API keys or OAuth tokens in localStorage.

### 58. CVE-2026-157281｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:19.027)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:19.027 / 2026-12-22T15:18:43.547
- **官方描述（原文）**：mcp-memory-service 8.5.7 before 12.1.1 contains a stored cross-site scripting vulnerability in the web dashboard app.js that inserts memory tags and types without encoding. Attackers with write access to the memory store can save memories with HTML-laden tags that execute script in Tag Management or Analytics views, exposing API keys or OAuth tokens in localStorage.

### 59. CVE-2026-157280｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:18.830)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:18.830 / 2026-12-22T20:19:29.493
- **官方描述（原文）**：mcp-memory-service 7.2.1 before 12.1.0 contains a stored cross-site scripting vulnerability in the web dashboard app.js because escapeHtml() does not encode quote characters. Attackers with memory store write access can save tags that break out of data-tag attributes and inject event handlers, stealing API keys or OAuth tokens from localStorage.

### 60. CVE-2026-157277｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:18.257)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:18.257 / 2026-12-22T20:19:29.340
- **官方描述（原文）**：mcp-memory-service before 11.11.0 contains a missing authentication vulnerability in _handle_client_credentials_grant() that issues read-write tokens to any registered confidential client without the owner's API key. Unauthenticated attackers can register a client_credentials client via /oauth/register when MCP_DCR_REGISTRATION_KEY is unset, then obtain tokens to read, modify and delete stored memories.

### 61. CVE-2026-157276｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:18.063)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:18.063 / 2026-12-22T16:23:43.480
- **官方描述（原文）**：mcp-memory-service before 11.11.0 contains a missing authentication vulnerability in the SSE transport started by run_sse() that serves /sse and /messages/ without API key or OAuth checks. When MCP_SSE_HOST binds to a non-loopback address, unauthenticated network attackers can call every MCP tool, including memory_harvest and memory_ingest, to read, store, delete memories and read host files.

### 62. CVE-2026-157275｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:17.857)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:17.857 / 2026-12-22T15:18:43.217
- **官方描述（原文）**：mcp-memory-service 10.20.0 before 11.8.2 contains an incorrect authorization vulnerability in _handle_client_credentials_grant() that issues read write tokens without validating client grant types. Unauthenticated attackers can register a client via open Dynamic Client Registration, exchange its credentials for a bearer token, and read, modify, or delete stored memories.

### 63. CVE-2026-157272｜cms-sw / cmssw
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:17.270)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:17.270 / 2026-12-22T15:52:00.910
- **官方描述（原文）**：CMSSW through CMSSW_20_0_0_patch2 contains an OS command injection vulnerability in the ECAL CondDB web application's plot.php via the run parameter. Unauthenticated attackers can inject shell metacharacters that reach popen() through get_rootplot_handle() unquoted, executing commands with web server privileges.

### 64. CVE-2026-157253｜Hamlib / Hamlib
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:24.340)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:24.340 / 2026-12-22T20:19:28.527
- **官方描述（原文）**：Hamlib before 4.7.0 contains a stack-based buffer overflow vulnerability in ampctl_parse() that allows remote unauthenticated attackers to overwrite stack memory via unbounded scanf reads. Attackers connected to the ampctld TCP port can send overlong whitespace-free arguments exceeding the 128-byte arg buffers to crash the daemon or potentially execute code.

### 65. CVE-2026-157252｜Hamlib / Hamlib
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:24.143)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:24.143 / 2026-12-22T14:20:15.040
- **官方描述（原文）**：Hamlib before 4.7.0 contains a stack-based buffer overflow vulnerability in rotctl_parse() that allows remote unauthenticated attackers to overwrite the rotctld stack via unbounded scanf reads. Attackers can send an overlong whitespace-free command argument to the rotctld TCP port, overflowing 128-byte buffers to crash the daemon or potentially execute code.

### 66. CVE-2026-157251｜Hamlib / Hamlib
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:23.943)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:23.943 / 2026-12-22T20:19:28.333
- **官方描述（原文）**：Hamlib before 4.7.0 contains a stack-based buffer overflow in rigctl_parse() that allows remote unauthenticated attackers to overwrite stack buffers via unbounded scanf reads. Attackers can send overlong whitespace-free command names or arguments to the rigctld TCP port before password checks to crash the daemon or execute code.

### 67. CVE-2026-157089｜Four-Faith / F-NR100
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T20:19:25.900)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T20:19:25.900 / 2026-12-22T20:19:27.683
- **官方描述（原文）**：A vulnerability was identified in Four-Faith F-NR100 2.0. This issue affects some unknown processing. Such manipulation leads to hard-coded credentials. The attack can be executed remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 68. CVE-2026-156901｜GL.iNet / GL-MT3000
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T15:18:35.953)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T15:18:35.953 / 2026-12-22T15:18:36.190
- **官方描述（原文）**：A weakness has been identified in GL.iNet GL-MT3000, GL-MT6000, GL-MG1300, GL-E5800, GL-BE3600, GL-BE9300, GL-BE14000, GL-BE6500, GL-MT3600BE, GL-MT5000, GL-BE10000, GL-AX1800, GL-SFT1200, GL-X3000, GL-XE3000, GL-AXT1800, GL-X2000, GL-MT2500, GL-MT2500A, GL-A1300, GL-X300B, GL-AR750, GL-AR300M, GL-AR300M16, GL-E750, GL-E750V2, GL-MT300N-V2, GL-XE300, GL-AR750S-EXT, GL-B1300, GL-MT1300, GL-X750, GL-AP1300, RM1, RM1V2, RM10, RM10RC, RM1PE, RM4PE and RMQ1. This issue affects the function commands.astrowarp.virtual_ip_info of the file cloud/astrowarp.lua of the component AstroWarp. This manipulation causes os command injection. It is possible to initiate the attack remotely. The exploit has been made available to the public and could be used for attacks. The affected component should be upgraded. The vendor was contacted early about this disclosure.

### 69. CVE-2026-156898｜GL.iNet / GL-MT3000
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:11.770)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:11.770 / 2026-12-22T20:19:22.617
- **官方描述（原文）**：A vulnerability was identified in GL.iNet GL-MT3000, GL-MT6000, GL-MG1300, GL-E5800, GL-BE3600, GL-BE9300, GL-BE14000, GL-BE6500, GL-MT3600BE, GL-MT5000, GL-BE10000, GL-AX1800, GL-SFT1200, GL-X3000, GL-XE3000, GL-AXT1800, GL-X2000, GL-MT2500, GL-MT2500A, GL-A1300, GL-X300B, GL-AR750, GL-AR300M, GL-AR300M16, GL-E750, GL-E750V2, GL-MT300N-V2, GL-XE300, GL-AR750S-EXT, GL-B1300, GL-MT1300, GL-X750, GL-AP1300, RM1, RM1V2, RM10, RM10RC, RM1PE, RM4PE and RMQ1. This affects an unknown part of the component EMQX MQTT Message Handler. The manipulation leads to incorrect authorization. The attack is possible to be carried out remotely. The attack is considered to have high complexity. It is indicated that the exploitability is difficult. Upgrading to version 3.19.14 is able to mitigate this issue. It is advisable to upgrade the affected component.

### 70. CVE-2026-156833｜D-Link / DIR-882
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T10:18:02.317)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01444 / percentile=0.74745
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T10:18:02.317 / 2026-12-22T10:18:02.550
- **官方描述（原文）**：A weakness has been identified in D-Link DIR-882 4.0.1. This vulnerability affects the function stun_udp_conn_req_handle of the file /sbin/tr069 of the component TR-069 CWMP Client. Executing a manipulation can lead to stack-based buffer overflow. The attack may be launched remotely. The exploit has been made available to the public and could be used for attacks.

### 71. CVE-2026-156546｜Red Hat / Red Hat OpenStack Platform 18.0
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T16:23:35.100)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T16:23:35.100 / 2026-12-22T16:23:35.243
- **官方描述（原文）**：A flaw was found in the OpenStack meta-operator. The operator reconciles its namespaced OpenStack custom resource from any namespace on the cluster and identifies the single authoritative instance by resource name alone, without considering the namespace it lives in. An authenticated user who holds only the standard edit or admin role in one project can create a matching resource there and cause the operator to rewrite cluster-wide role bindings and admission webhook configurations so that they point at the user's own project. This can disrupt the OpenStack control plane and allows the user to obtain permissions far beyond their project, up to full administrative control of the cluster.

### 72. CVE-2026-156447｜Yealink / MeetingBar A40
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T18:19:41.573)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：0.00342 / percentile=0.29332
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T18:19:41.573 / 2026-12-22T21:57:21.360
- **官方描述（原文）**：The file transfer service of Yealink Devices does not enforce path scope restrictions. An actor with valid credentials may read sensitive device information or overwrite files accessible within the privilege scope of the service process.

### 73. CVE-2026-155101｜MongoDB / Ops Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T18:19:39.103)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T18:19:39.103 / 2026-12-22T21:57:21.360
- **官方描述（原文）**：A Unicode case-handling mismatch in the password reset feature of MongoDB Ops Manager lets an unauthenticated party, on installations where self-registration is enabled (the default), set the password of another local user account, including the Global Owner. This may result in full administrative access to the Ops Manager installation, unauthorized reading and changing of data in every organization and project, and loss of access for the affected user.

### 74. CVE-2026-154895｜Apache Software Foundation / Apache Syncope
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T18:19:38.490)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00301 / percentile=0.24156
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T18:19:38.490 / 2026-12-22T18:19:38.653
- **官方描述（原文）**：Authorization bypass through User-Controlled key vulnerability in Apache Syncope. A delegated administrator with adequate entitlement for a realm can submit an External Resource update request that references a Connector belonging to another realm. The update request could reassign an ExternalResource to a foreign-realm connector, bypassing Realm-based delegated administration restrictions. This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0mod through 4.1.4. Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.

### 75. CVE-2026-154499｜icagenda.com / iCagenda extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T16:23:27.407)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T16:23:27.407 / 2026-12-22T18:19:38.160
- **官方描述（原文）**：Joomla Extension - icagenda.com - Authentication bypass via password hash used as login token in the Autologin plugin in iCagenda extension 3.2.0-4.0.18 - The approval email for events submitted in the frontend contained a link with the recipient's username and stored password hash. The Autologin system plugin logged in any request with a matching username and hash, without expiry or single-use limit, also in the administrator application.

### 76. CVE-2026-152139｜Apache Software Foundation / Apache Syncope
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T18:19:37.370)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00205 / percentile=0.10641
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T18:19:37.370 / 2026-12-22T18:19:37.533
- **官方描述（原文）**：Improper verification of cryptographic signature vulnerability in Apache Syncope. Apache Syncope's MSEntraJWTSSOProvider resolves a JWT to the configured internal user even when the token's audience does not include the configured Microsoft Entra application ID or when its iat, nbf, or exp claims are missing or outside the permitted validity period. An attacker possessing a valid Microsoft Entra token issued for another application in the same tenant can authenticate to Syncope as the configured user, access or modify their own account resources, and exercise any delegated entitlements. This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4. Users are recommended to upgrade to versions 4.1.5 / 4.2.0, which fix the issue.

### 77. CVE-2026-151466｜yii2-grid / yii2-grid
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:36.043)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:36.043 / 2026-12-22T19:18:29.813
- **官方描述（原文）**：yii2-grid is vulnerable to an unrestricted file upload in its export download endpoint. The endpoint has no access control, and its only integrity check is an HMAC signature that can be easily obtained: key defaults to a hard-coded value in the library, the request itself controls whether the export settings are covered by the signature, and a failed signature check returns an error message containing the correct signature. An unauthenticated remote attacker can submit a crafted export request that causes the PDF renderer to write a file to a chosen path. Writing a PHP file into the web root can lead to remote code execution. Maintainers of this project were notified early about this vulnerability, but did not respond with the details of the vulnerability or vulnerable version range. Only versions 3.1.8, 3.3.5 and 3.5.3 were tested and confirmed as vulnerable, other versions were not tested but might also be vulnerable.

### 78. CVE-2026-149110｜Perforce / Helix Authentication Service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T20:19:18.120)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T20:19:18.120 / 2026-12-22T21:57:21.360
- **官方描述（原文）**：Perforce Helix Authentication Service (HAS) 2021.2 through 2026.1 uses a sample private key that ships with the product and is publicly available as its default SAML identity provider signing key. This applies when SAML_CERT_FILE is not set and CERT_FILE still points to the bundled sample certificate. This allows an unauthenticated remote attacker to forge signed SAML assertions for any application which uses HAS as a SAML identity provider.

### 79. CVE-2026-149109｜BookStack / BookStack
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:35.353)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:35.353 / 2026-12-22T20:19:17.953
- **官方描述（原文）**：BookStack 0.28.0 before 26.12.1 contains an improper certificate validation vulnerability that allows man-in-the-middle attackers to supply malicious SAML2 IdP metadata because Saml2Service::getToolkit() fetches metadata without verifying TLS peer certificates. Attackers can inject their own X.509 signing certificate into the metadata and forge signed SAML assertions to log in as any user, including administrators.

### 80. CVE-2026-146670｜Evidian / Web Access Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T22:19:49.590)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T22:19:49.590 / 2026-12-22T22:19:49.590
- **官方描述（原文）**：Missing authentication in the WebAuthn/FIDO2 REST API of Evidian Web Access Manager (WAM) in both on-premise and SaaS deployments. A remote attacker could register an attacker-controlled FIDO2 authenticator on an arbitrary existing account and then successfully authenticate as that user, leading to account takeover.

### 81. CVE-2026-146269｜Linux / Linux
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:19:32.770)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:19:32.770 / 2026-12-23T06:18:10.163
- **官方描述（原文）**：In the Linux kernel, the following vulnerability has been resolved: smb: client: don't use server->smbd_conn without a reference or lock smbd_get_parameters(), smbd_register_mr() and smbd_debug_proc_show() used server->smbd_conn without any locking, while cifs_abort_connection() can destroy it via smbd_destroy() at any time, which frees the smbd_connection and releases the smbdirect socket. smbd_register_mr() now uses the new smbd_get_socket() and smbd_put_socket(), which take and drop a reference on the socket of server->smbd_conn under server->srv_lock via smbdirect_socket_get() and smbdirect_socket_put(). Once the connection is destroyed, the socket is no longer connected, so smbdirect_connection_register_mr_io() fails gracefully. A registered mr has its own reference counting. smbd_debug_proc_show() is called with cifs_tcp_ses_lock held, so it holds server->srv_lock instead, which prevents server->smbd_conn from being destroyed. smbd_get_parameters() returned a pointer into the socket, which can't be kept valid for the callers. Now it copies the parameters into a caller-provided struct under server->srv_lock, so each caller gets its own stable snapshot. If there's no connection (anymore), the snapshot is filled with zeros. This also fixes a possible NULL pointer dereference in smb2_negotiate_wsize() and smb2_negotiate_rsize(), which called smbd_get_parameters(server->smbd_conn) without checking server->smbd_conn, e.g. during a reconnect. The per-caller snapshot also avoids a torn read, where a concurrent connection drop could zero the parameters mid-use, e.g. underflowing a zero max_fragmented_send_size in those functions or reading max_frmr_depth as 0. smbd_send() is called under cifs_server_lock(), so it uses smbdirect_socket_get_current_parameters() directly.

### 82. CVE-2026-143863｜Apache Software Foundation / Apache Syncope
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T18:19:35.030)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.0018 / percentile=0.07553
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T18:19:35.030 / 2026-12-22T18:19:35.160
- **官方描述（原文）**：Incorrect Authorization vulnerability in Apache Syncope. It was found that, when updating a client application, Syncope did not verify that the item being changed already belonged to a realm the user was allowed to manage. A delegated administrator could therefore move such an item from a realm they do not control into their own realm and then reconfigure it. This could allow unauthorized access to sensitive setting. This issue affects Apache Syncope: from 3.0.0-M0 through 3.0.16, from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4. Users are recommended to upgrade to version 4.1.5 / 4.2.0, which fix the issue.

### 83. CVE-2026-142621｜Grafana / Grafana OSS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T21:18:08.613)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T21:18:08.613 / 2026-12-23T05:19:48.910
- **官方描述（原文）**：A race condition in Grafana's SQL expressions feature could corrupt memory in the Grafana server. A user with the Viewer role, or an anonymous visitor where anonymous access with the Viewer role is enabled, could submit a crafted SQL expression using a recursive common table expression in a grouped query, which could crash the Grafana server and could be used to execute arbitrary code as the Grafana process. SQL expressions are enabled by default from Grafana 13.1.0. Earlier affected versions are vulnerable only when the sqlExpressions feature toggle is enabled. Disabling the sqlExpressions feature toggle prevents the issue.

### 84. CVE-2026-139968｜Six Apart Ltd. / Movable Type
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-23T06:18:08.570)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-23T06:18:08.570 / 2026-12-23T06:18:08.570
- **官方描述（原文）**：Movable Type contains a code injection vulnerability, which may allow a remote unauthenticated attacker to execute arbitrary Perl code.

### 85. CVE-2026-135104｜Apache Software Foundation / Apache Syncope
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T18:19:29.683)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00224 / percentile=0.13392
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T18:19:29.683 / 2026-12-22T18:19:29.863
- **官方描述（原文）**：Improper neutralization of special elements used in a Cypher query vulnerability in Apache Syncope with Neo4j persistence. When a search value ends with a backslash, the character escapes the closing double quote in the generated Cypher query, resulting in an unterminated string literal. This vulnerability can lead to query corruption or potential Cypher injection in Neo4j-backed persistence layers. This issue affects Apache Syncope: from 4.0.8 through 4.0.9, from 4.1.3 through 4.1.4. Users are recommended to upgrade to version 4.1.5, which fixes the issue.

### 86. CVE-2026-134857｜Red Hat / Red Hat OpenShift AI 2.25
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:30.413)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:30.413 / 2026-12-22T17:18:42.133
- **官方描述（原文）**：A flaw was found in trustyai-service-operator. Overly permissive role-based access control (RBAC) permissions and missing pod specification validation allow an authenticated user to achieve privilege escalation up to full cluster administrator access. By creating an evaluation job in any cluster namespace with arbitrary volume mounts and custom containers, an attacker can access sensitive data, including cluster secrets and cryptographic signing keys.

### 87. CVE-2026-127107｜Apache Software Foundation / Apache Syncope
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T18:19:26.377)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00224 / percentile=0.13392
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T18:19:26.377 / 2026-12-22T18:19:26.527
- **官方描述（原文）**：Improper isolation or compartmentalization, Improper neutralization of special elements used in an expression language statement ('expression language injection') vulnerability in Apache Syncope. An administrator with adequate entitlements can import arbitrary BPMN process definitions via the REST API and then start the process. When a BPMN process containing a malicious delegate expression is imported and started, the expression is executed directly on the server, with no sandbox. This issue affects Apache Syncope: from 4.0.0-M0 through 4.0.9, from 4.1.0-M0 through 4.1.4. Users are recommended to upgrade to version 4.1.5, which fix this issue by rejecting BPMN definitions including invalid UEL expressions.

### 88. CVE-2026-125428｜Apache Software Foundation / Apache NimBLE
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:20.250)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:20.250 / 2026-12-22T19:18:16.420
- **官方描述（原文）**：Improper Input Validation vulnerability in Apache NimBLE LE Audio broadcast sink and Broadcast Audio Scan Service (BASS). The broadcast sink used the number of subgroups received in the Broadcast Audio Source Endpoint (BASE) without checking it against the size of the subgroups array. BASS looked up the handler for an opcode written to the Control Point characteristic using the size of the handler table in bytes instead of the number of entries, and stored the full length of Add Source and Modify Source metadata that was truncated to the metadata buffer. A nearby unauthenticated device broadcasting a specially crafted BASE could make a synchronizing sink write past the subgroups array, and a connected peer could make the host read beyond the BASS handler table and call a function pointer from out-of-bounds memory, or make the Receive State characteristic disclose memory beyond the metadata buffer, leading to memory corruption, information disclosure or denial of service. This issue requires the LE Audio broadcast sink (BLE_AUDIO_BROADCAST_SINK) or BASS (BLE_SVC_AUDIO_BASS, with a paired peer, which is possible with Just Works pairing) to be enabled. This issue affects Apache NimBLE: through 1.10.0. Users are recommended to upgrade to version 1.11.0, which fixes the issue.

### 89. CVE-2026-125427｜Apache Software Foundation / Apache Mynewt
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:20.137)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:20.137 / 2026-12-22T19:18:16.270
- **官方描述（原文）**：Stack-based Buffer Overflow vulnerability in Apache Mynewt JSON decoder (encoding/json). The decoder checked the length of decoded string values only for regular characters and not for escape sequences. A specially crafted JSON document containing a string with many escape sequences could write attacker controlled data past a buffer on the stack, leading to memory corruption, code execution or denial of service. This issue affects applications that use the JSON decoder to process untrusted input. This issue affects Apache Mynewt: through 1.15.0. Users are recommended to upgrade to version 1.16.0, which fixes the issue.

### 90. CVE-2026-125422｜Apache Software Foundation / Apache NimBLE
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:19.760)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:19.760 / 2026-12-22T19:18:15.747
- **官方描述（原文）**：Use After Free vulnerability in Apache NimBLE host Enhanced ATT (EATT). The host freed the EATT bearer context while events referencing it were still queued, and when selecting an EATT bearer for sending ATT PDUs it did not check that the bearer was already connected, so a bearer whose L2CAP channel was still being established had no channel assigned. A connected peer disconnecting an EATT channel while such an event was pending, or not responding to the L2CAP Credit Based Connection Request, could cause a use after free and a double free of buffers, or a NULL pointer dereference when a GATT procedure or notification is sent, leading to memory corruption or a device crash (denial of service). This issue requires EATT (BLE_EATT_CHAN_NUM) to be enabled, which is disabled by default. This issue affects Apache NimBLE: through 1.10.0. Users are recommended to upgrade to version 1.11.0, which fixes the issue.

### 91. CVE-2026-125417｜Apache Software Foundation / Apache NimBLE
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:19.387)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:19.387 / 2026-12-22T19:18:15.283
- **官方描述（原文）**：Improper Authentication vulnerability in Apache NimBLE host security manager. When initiating LE legacy pairing with passkey or OOB authentication, the host accepted a pairing confirm value from the peer before sending its own. During key distribution the host also accepted keys that were not negotiated and did not validate the identity address distributed by the peer. In addition, the host reported a received Pairing Failed PDU with the reserved reason 0 to the application as a successful encryption change. A malicious pairing peer could complete pairing without knowledge of the passkey or OOB data, resulting in a bond flagged as authenticated (MITM protected) with keys known to the attacker, or, even using Just Works pairing, overwrite the stored bond of another, trusted device or replace the keys of a Secure Connections bond while the bond kept its security properties. A peer could also make the application treat a link as encrypted while it was not. Legacy pairing is enabled by default; overwriting bonds requires bonding to be enabled. This issue affects Apache NimBLE: through 1.10.0. Users are recommended to upgrade to version 1.11.0, which fixes the issue.

### 92. CVE-2026-121278｜Adobe / Adobe Experience Manager 6.5 LTS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T18:19:26.053)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T18:19:26.053 / 2026-12-23T05:19:44.647
- **官方描述（原文）**：Adobe Experience Manager is affected by an Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### 93. CVE-2026-119016｜Adobe / Adobe Experience Manager Forms 6.5 (OSGi)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:08.130)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:08.130 / 2026-12-23T05:19:44.450
- **官方描述（原文）**：Adobe Experience Manager Forms is affected by a Deserialization of Untrusted Data vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### 94. CVE-2026-119015｜Adobe / Adobe Experience Manager Forms 6.5 (OSGi)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:07.930)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:07.930 / 2026-12-23T05:19:43.623
- **官方描述（原文）**：Adobe Experience Manager Forms is affected by an Improper Control of Generation of Code ('Code Injection') vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### 95. CVE-2026-11599｜Red Hat / Red Hat OpenShift AI 2.25
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:18.833)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:18.833 / 2026-12-22T20:19:11.607
- **官方描述（原文）**：A flaw was found in the Red Hat OpenShift AI (RHOAI) odh-model-controller. This controller processes a URL annotation from InferenceService resources without proper validation. A user with standard edit permissions can exploit this by setting the annotation to an attacker-controlled URL. This action causes the controller to send its Service Account (SA) bearer token to the attacker, enabling privilege escalation to cluster-admin with cluster-wide impact.

### 96. CVE-2026-113805｜Cloud Inventory / Nextworld ScanWorkX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T22:19:44.340)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T22:19:44.340 / 2026-12-22T22:19:44.340
- **官方描述（原文）**：Deserialization of untrusted data in the LabelArchive handler (AXInterface.LabelArchive.StringToObject) in Nextworld ScanWorkX 7.13.0.1 on Windows allows an unauthenticated remote attacker to execute arbitrary code in the context of the ScanWorkX service account via a crafted length-prefixed XML request to TCP port 20001 containing a base64-encoded .NET BinaryFormatter payload in the LabelArchive element, which is deserialized with no type restriction.

### 97. CVE-2026-107760｜Apache Software Foundation / Apache NimBLE
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:18.707)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:18.707 / 2026-12-22T19:18:07.203
- **官方描述（原文）**：Out-of-bounds Read vulnerability in Apache NimBLE controller when processing received extended advertising PDUs. The controller did not check that the extended header length of a received extended advertising PDU covers all header fields indicated as present. A specially crafted PDU sent by a nearby unauthenticated device could cause the controller to read beyond the received data. When active scanning is used, some of those bytes could be transmitted over the air in a scan request. This issue requires extended advertising support to be enabled and the device to be scanning. This issue affects Apache NimBLE: through 1.10.0. Users are recommended to upgrade to version 1.11.0, which fixes the issue.

### 98. CVE-2026-107235｜Apache Software Foundation / Apache Mynewt
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:18.473)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:18.473 / 2026-12-22T19:18:06.897
- **官方描述（原文）**：Stack-based Buffer Overflow vulnerability in Apache Mynewt configuration subsystem. The configuration name parser did not limit the number of name components written to a fixed size stack array and did not reject names without components. A specially crafted configuration name in a mcumgr configuration read or write request, a shell command or stored configuration could overflow a stack buffer, leading to memory corruption or denial of service. This issue affects Apache Mynewt: through 1.15.0. Users are recommended to upgrade to version 1.16.0, which fixes the issue.

### 99. CVE-2026-107233｜Apache Software Foundation / Apache Mynewt
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:18.163)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:18.163 / 2026-12-22T19:18:06.543
- **官方描述（原文）**：Improper Input Validation vulnerability in Apache Mynewt mcumgr device management subsystem. The CBOR attribute decoder (cborattr) used by mcumgr did not limit the nesting depth of skipped values, did not check that string arrays fit in the destination buffer, could leave decoded strings unterminated or uninitialized, and accepted negative values for unsigned attributes. In addition, the shell command execution handler used uninitialized arguments for requests without arguments, and the serial (UART) transport asserted on back-to-back request lines and could overflow a stack buffer when sending some responses. Specially crafted management requests could lead to memory corruption, stack exhaustion, disclosure of device memory through the echo, statistics, file system and image upload commands, or a device reset (denial of service). Some of these issues require shell command execution over the management protocol (SHELL_BRIDGE) or the serial transport (SMP_UART) to be enabled. This issue affects Apache Mynewt: through 1.15.0. Users are recommended to upgrade to version 1.16.0, which fixes the issue.

### 100. CVE-2026-102738｜ZoeyVid / NPMplus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T21:18:02.463)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T21:18:02.463 / 2026-12-22T21:58:10.757
- **官方描述（原文）**：NPMplus is a fork of Nginx Proxy Manager with expanded features. In versions 2025-12-29-b1 up to but not including 2026-07-23-r1, inconsistent trailing slashes in the nginx alias for the local avatar cache allow an unauthenticated remote attacker to read files outside the cache but within its parent directory tree. These files can include JWT signing keys, the user database, and DNS provider credentials, if present. Version 2026-07-23-r1 fixes the issue.

### 101. CVE-2021-48010｜yibn2008 / find-process
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:28.120)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:28.120 / 2026-12-22T15:52:21.850
- **官方描述（原文）**：find-process 1.0.1 before 1.4.5 contains an OS command injection vulnerability in lib/find_process.js that allows attackers to execute shell commands through an unvalidated pid value. Attackers controlling the pid passed to find('pid', value) can inject shell metacharacters like semicolons, backticks or $() into the ps command to run commands with Node.js process privileges.

### 102. CVE-2020-37292｜sh0ji / git-tags-remote
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:27.370)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:27.370 / 2026-12-22T20:19:11.010
- **官方描述（原文）**：git-tags-remote before 1.0.4 contains an OS command injection vulnerability in the lsRemoteTags() helper that allows attackers to execute commands by supplying a crafted repository argument to get() or latest(). Attackers can include shell metacharacters such as semicolons, backticks, or $() in the repository string passed to child_process.exec() to run operating system commands with Node.js process privileges.

### 103. CVE-2019-25789｜friedrith / node-wifi
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:25.317)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:25.317 / 2026-12-22T20:19:10.823
- **官方描述（原文）**：node-wifi before 2.0.12 contains an OS command injection vulnerability that allows attackers to execute operating system commands by supplying crafted ssid or password values to connect() or deleteConnection(). Attackers can close the quoted argument in nmcli, networksetup or netsh command strings run via child_process.exec() and append shell metacharacters to execute commands with Node.js process privileges.

### 104. CVE-2019-25788｜WardCunningham / wiki-plugin-datalog
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:24.877)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:24.877 / 2026-12-22T15:52:21.850
- **官方描述（原文）**：wiki-plugin-datalog 0.1.0 before 0.1.6 contains an unauthenticated OS command injection vulnerability in the GET /plugin/datalog/curl route in server/server.js. Attackers can send a url parameter containing a single quote followed by shell commands to execute commands with the wiki server process privileges.

### 105. CVE-2019-25787｜luoshaohua / require-node
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:24.487)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:24.487 / 2026-12-22T20:19:10.593
- **官方描述（原文）**：require-node 1.1.5 before 1.3.4 and 2.0.0 before 2.0.4 contains a path traversal vulnerability in getModuleInstance() in index.js that allows unauthenticated attackers to load arbitrary modules. Attackers can send ../ sequences in the POST body module name to invoke exported functions with controlled arguments, executing commands as the Node.js process.

### 106. CVE-2017-20293｜espadrine / localeval
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:21.043)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:21.043 / 2026-12-22T20:19:10.013
- **官方描述（原文）**：localeval before 15.3.0 contains a sandbox escape vulnerability in localeval() and the child.js message handler that allows attackers supplying evaluated code to break out of vm.runInNewContext(). Attackers can reach the host Function constructor through this.constructor.constructor, obtain the process object, and load child_process to execute operating system commands with Node.js process privileges.

### 107. CVE-2026-7370｜PHPCRM / PHP HR
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T17:19:16.910)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T17:19:16.910 / 2026-12-22T21:58:10.757
- **官方描述（原文）**：PHP HR 13.7.9 contains stored cross-site scripting vulnerabilities in multiple record fields that are saved without sanitization and rendered without output encoding, including the name, city, local_address and permanent_address fields of team/edit_submit/{id}, the name field of employee/edit_submit/{id}, the title field of work/work_submit, the docs field of docs/edit_submit/{id}, and fields of the asset, leave, employment history, loan, support, expenses and income submission endpoints. Authenticated low-privileged attackers can store JavaScript payloads in these fields that execute in the browser of other users, including administrators, who view the affected records.

### 108. CVE-2026-157930｜Webkul / Bagisto
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T16:24:20.963)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T16:24:20.963 / 2026-12-22T16:24:22.060
- **官方描述（原文）**：Bagisto 2.4.8 through 2.4.14 and 2.5.0 before 2.5.3 contains a cross-site request forgery vulnerability in WebMcpController::addToWishlist(), which is registered as a GET route that bypasses Laravel CSRF checks. Attackers can lure a signed-in storefront customer into following a crafted /webmcp/wishlist/add link with a product url key in the query parameter to add products to their wishlist.

### 109. CVE-2026-157906｜bpatrik / pigallery2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T16:24:13.033)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T16:24:13.033 / 2026-12-22T20:19:31.757
- **官方描述（原文）**：PiGallery2 1.5.6 before 4.0.0 contains a stored cross-site scripting vulnerability in RenderingMWs.sendFile() that serves SVG gallery files inline without Content-Security-Policy, Content-Disposition, or X-Content-Type-Options headers. Attackers who place a script-bearing SVG in a gallery folder can execute JavaScript in the application origin when signed-in users, including administrators, open its /pgapi/gallery/content link.

### 110. CVE-2026-157315｜leemonade / leemons
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:25.627)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:25.627 / 2026-12-22T16:23:57.687
- **官方描述（原文）**：Leemons through 1.23.0 contains a server-side request forgery vulnerability that allows any authenticated user to make the server send arbitrary HTTP requests by supplying the url parameter to the leebrary url-metadata endpoint. Attackers can target internal services, host-local ports or cloud instance metadata endpoints and read back the scraped title, description and image metadata.

### 111. CVE-2026-157293｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:21.377)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:21.377 / 2026-12-22T15:18:44.207
- **官方描述（原文）**：mcp-memory-service before 13.2.1 contains an HTML injection vulnerability that allows attackers with write access to store unsanitized memory_type values via PUT /api/memories/{hash} without ontology coercion. Attackers can set memory_type to arbitrary HTML that the dashboard memory-details modal renders without escapeHtml(), spoofing content when operators open crafted ?memory=<hash> links.

### 112. CVE-2026-157285｜doobidoo / mcp-memory-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:19.787)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:19.787 / 2026-12-22T16:23:46.770
- **官方描述（原文）**：mcp-memory-service 8.24.0 before 11.14.0 contains a missing authentication vulnerability in the mcp_health() handler that allows unauthenticated attackers to retrieve storage statistics. Attackers can request /mcp/health, even on deployments using API key or OAuth, to obtain memory counts, tag counts, database size, embedding model, and storage backend details.

### 113. CVE-2026-157273｜cms-sw / cmssw
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:17.450)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:17.450 / 2026-12-22T16:23:42.380
- **官方描述（原文）**：CMSSW through CMSSW_20_0_0_patch2 contains a reflected cross-site scripting vulnerability in the ECAL CondDB web application's plot.php, bad_channels.php and beam.php. Attackers can craft links with malicious run or run_num parameters echoed without HTML encoding to execute JavaScript in a victim's browser.

### 114. CVE-2026-157270｜AlchemyCMS / alchemy_cms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:16.890)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:16.890 / 2026-12-22T16:23:41.160
- **官方描述（原文）**：AlchemyCMS before 8.4.9 contains a missing authorization vulnerability in the Elements API that allows unauthenticated attackers to read elements from other sites and non-public languages. Attackers can send GET requests to /api/elements endpoints on one site's host in a multi-site installation to read published elements and ingredient data from non-public sites.

### 115. CVE-2026-157264｜pluginsGLPI / datainjection
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:15.693)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:15.693 / 2026-12-22T16:23:38.837
- **官方描述（原文）**：GLPI DataInjection plugin through 2.17.0 contains a missing authorization vulnerability in front/clientinjection.form.php that ignores the result of PluginDatainjectionModel::can() on the POST id parameter. Authenticated users with the plugin's use right can upload a CSV against another user's private injection model and run ajax/inject_batch.php to create or update items.

### 116. CVE-2026-157263｜GNU / LibreDWG
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:15.503)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:15.503 / 2026-12-22T15:52:21.850
- **官方描述（原文）**：GNU LibreDWG 0.14 before 0.15 contains a use-after-free vulnerability in src/dwg_api.c that allows attackers to crash programs by triggering stale Dwg_Object pointer dereferences in dwg_add_VIEWPORT, dwg_add_LEADER, dwg_add_DIMENSION_*, dwg_add_ATTRIB and dwg_add_Attribute. Attackers can supply a DWG file whose object count forces realloc of the dwg->object array during nested additions, causing freed heap memory reads and crashes in dwgadd or add API consumers.

### 117. CVE-2026-157250｜OpenPrinting / libppd
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:23.720)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:23.720 / 2026-12-22T15:52:00.910
- **官方描述（原文）**：OpenPrinting libppd through 2.1.1 contains a stack-based buffer under-read vulnerability in ppdCacheCreateWithPPD() that allows attackers to crash processes via crafted PPD files. Attackers can declare an out-of-range custom maximum page size so pwgFormatSizeName() leaves pwg_keyword empty, triggering an out-of-bounds read and NULL dereference that crashes cups-filters print filters.

### 118. CVE-2026-157079｜Weaver Network / e-cology
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:48.957)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:48.957 / 2026-12-22T19:18:49.180
- **官方描述（原文）**：A security flaw has been discovered in Weaver Network e-cology 9.0.0/9.00.2112.03.220528. The impacted element is the function getFromSql of the file RequestBrowserService.java of the component Public Browser API. The manipulation of the argument spellSqlWhere results in sql injection. The attack may be performed from remote. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 119. CVE-2026-157062｜claude-did-this / MCPControl
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T17:19:13.807)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T17:19:13.807 / 2026-12-22T19:18:47.847
- **官方描述（原文）**：A weakness has been identified in claude-did-this MCPControl 0.2.0. Affected is the function createHttpServer of the file src/server.ts of the component SSE Transport Server. Executing a manipulation can lead to missing authentication. It is possible to launch the attack remotely. The vendor was contacted early about this disclosure but did not respond in any way.

### 120. CVE-2026-157061｜未確認 / Domoticz
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T17:19:13.550)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T17:19:13.550 / 2026-12-22T20:19:24.903
- **官方描述（原文）**：A vulnerability was identified in Domoticz up to 2026.3. This affects the function GetJSonPage of the file main/WebServer.cpp of the component Web JSON API. Such manipulation of the argument param leads to improper authentication. The attack may be performed from remote. The exploit is publicly available and might be used. Upgrading to version 2026.4 mitigates this issue. It is suggested to upgrade the affected component.

### 121. CVE-2026-156838｜BRF-Tech / FileX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:38.323)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:38.323 / 2026-12-22T15:18:35.037
- **官方描述（原文）**：A vulnerability was found in BRF-Tech FileX up to 0.61.2. This affects the function HandleDownload of the file backend/internal/api/handlers/share.go. Performing a manipulation results in incorrect authorization. It is possible to initiate the attack remotely. The exploit has been made public and could be used. Upgrading to version 0.61.3 mitigates this issue. The patch is named dee613e3205a1789c9753b707c991d1f2010677a. Upgrading the affected component is recommended.

### 122. CVE-2026-156352｜sgl-project / SGLang
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:21.107)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:21.107 / 2026-12-22T19:18:41.073
- **官方描述（原文）**：A security vulnerability has been detected in sgl-project SGLang up to 1.0.0. Affected by this vulnerability is the function build_sampling_params of the file python/sglang/multimodal_gen/runtime/entrypoints/openai/utils.py. The manipulation of the argument Profile leads to allocation of resources. It is possible to initiate the attack remotely. The exploit has been disclosed publicly and may be used. Upgrading to version 1.0.1 addresses this issue. The identifier of the patch is 58859cd81a40909faa7fdf85aa1ac00dbbb32d3b. It is recommended to upgrade the affected component.

### 123. CVE-2026-156351｜TOTOLINK / X6000R
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T13:19:22.203)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T13:19:22.203 / 2026-12-22T13:19:22.447
- **官方描述（原文）**：A security flaw has been discovered in TOTOLINK X6000R 9.4.0cu.1360_B20241207. This affects the function setVpnAccountCfg of the file /cgi-bin/cstecgi.cgi. The manipulation results in stack-based buffer overflow. The attack can be launched remotely. The exploit has been released to the public and may be used for attacks.

### 124. CVE-2026-156349｜TOTOLINK / A950RG
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:40.817)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:40.817 / 2026-12-22T19:18:41.040
- **官方描述（原文）**：A vulnerability was determined in TOTOLINK A950RG 4.1.2cu.5268_B20221104. This affects the function setIpPortFilterRules in the library /lib/cste_modules/firewall.so of the component Firewall. This manipulation of the argument Comment causes stack-based buffer overflow. The attack can be initiated remotely. The exploit has been publicly disclosed and may be utilized.

### 125. CVE-2026-156348｜TOTOLINK / A950RG
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T13:19:21.923)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T13:19:21.923 / 2026-12-22T13:19:22.167
- **官方描述（原文）**：A vulnerability was found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. The impacted element is the function setWiFiAclAddConfig in the library /lib/cste_modules/wireless.so. The manipulation of the argument Comment results in out-of-bounds write. It is possible to launch the attack remotely. The exploit has been made public and could be used.

### 126. CVE-2026-156342｜未確認 / RT-Thread
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T13:19:21.317)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00509 / percentile=0.44974
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T13:19:21.317 / 2026-12-22T13:19:21.580
- **官方描述（原文）**：A security flaw has been discovered in RT-Thread up to 5.3.0. Affected by this issue is the function _long_handle_second of the file components/utilities/rt-link/src/rtlink.c of the component rt-link. The manipulation results in out-of-bounds write. The attack may be launched remotely. The exploit has been released to the public and may be used for attacks. The patch is identified as e69e6620322f3394f7da5c56ebfcfed408669efb. Applying a patch is advised to resolve this issue.

### 127. CVE-2026-156336｜SourceCodester / Basic Hotel Online Reservation System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T13:19:20.720)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00597 / percentile=0.50138
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T13:19:20.720 / 2026-12-22T13:19:20.973
- **官方描述（原文）**：A vulnerability was detected in SourceCodester Basic Hotel Online Reservation System 1.0. The affected element is an unknown function of the file add_query_reserve.php. The manipulation results in sql injection. The attack may be performed from remote. The exploit is now public and may be used.

### 128. CVE-2026-156272｜未確認 / SparkShop
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:39.153)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00709 / percentile=0.55247
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:39.153 / 2026-12-22T19:18:39.397
- **官方描述（原文）**：A flaw has been found in SparkShop up to 1.1.13. Impacted is the function getJWT of the file sparkshop/app/common.php of the component API JWT Authentication. This manipulation causes use of hard-coded cryptographic key . It is possible to initiate the attack remotely. The exploit has been published and may be used. Patch name: f2fd96b12c30c36ab4148e585f7a565c505edb60. It is suggested to install a patch to address this issue.

### 129. CVE-2026-156260｜rishirajsinghjhelumi / Restaurant-Management-Ordering-System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T13:19:19.440)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00547 / percentile=0.47332
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T13:19:19.440 / 2026-12-22T13:19:19.737
- **官方描述（原文）**：A vulnerability was identified in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c5dcf2b2515f57d03be62. This issue affects some unknown processing of the file menu_dine.php of the component Customer Lookup. Such manipulation of the argument cust_id leads to authorization bypass. The attack can be executed remotely. The exploit is publicly available and might be used. The project was informed of the problem early through an issue report but has not responded yet.

### 130. CVE-2026-156257｜rishirajsinghjhelumi / Restaurant-Management-Ordering-System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T13:19:19.150)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.00412 / percentile=0.37306
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T13:19:19.150 / 2026-12-22T13:19:19.400
- **官方描述（原文）**：A vulnerability has been found in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c5dcf2b2515f57d03be62. Affected by this issue is some unknown functionality of the file delete_menu.php of the component Administrative Delete Handler. The manipulation leads to sql injection. The attack may be initiated remotely. The exploit has been disclosed to the public and may be used.

### 131. CVE-2026-155821｜PHPCRM / StudERP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T17:19:02.480)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T17:19:02.480 / 2026-12-22T21:58:10.757
- **官方描述（原文）**：StudERP 17.1.1 contains stored cross-site scripting vulnerabilities in the first_name and second_name fields of the sisya/profile/update student profile endpoint and the guru/profile/update teacher profile endpoint, which are saved without sanitization and rendered without output encoding. Authenticated student or teacher attackers can store JavaScript payloads in their profile names that execute in the browser of other users, including administrators and teachers, who view the affected profile.

### 132. CVE-2026-152221｜sevenseacat / cinder
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T17:18:49.170)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：0.00427 / percentile=0.38691
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T17:18:49.170 / 2026-12-22T21:58:10.757
- **官方描述（原文）**：Incorrect Authorization vulnerability in sevenseacat cinder allows a user of a Cinder collection to learn the values of fields hidden from them by Ash field policies, and of related records hidden by read policies, via filter, search and sort input. Cinder.QueryBuilder and Cinder.Filter.Helpers build the filter, search and sort of a collection with Ash.Query.filter/2 and Ash.Query.sort/2 from plain field references that are not marked as user input. Ash applies field policies and the read policies of related resources to a filter or sort only for input references, as Ash.Query.filter_input/2 and Ash.Query.sort_input/2 build them. The query therefore runs against the real values, and the presence and order of the returned rows disclose them. Records read through Cinder still show the protected fields as forbidden. This issue affects cinder: from 0.1.0 before 0.18.2.

### 133. CVE-2021-48031｜kellyselden / rfc6902-ordered
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:28.550)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:28.550 / 2026-12-22T15:52:21.850
- **官方描述（原文）**：rfc6902-ordered 0.1.0 before 11.1.1 contains a prototype pollution vulnerability in applyPatch() that allows attackers to modify Object.prototype via __proto__ path segments in add operations. Attackers controlling both the JSON Patch and the to document can inject properties through addToObjectAtIndex(), affecting every object in the Node.js process.

### 134. CVE-2020-37291｜pierreinglebert / json-merge-patch
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:26.963)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:26.963 / 2026-12-22T15:52:21.850
- **官方描述（原文）**：json-merge-patch before 1.0.1 contains a prototype pollution vulnerability in the apply() function in lib/apply.js that fails to exclude the __proto__ key. Attackers controlling a JSON Merge Patch document, such as an HTTP PATCH body, can inject Object.prototype properties to cause denial of service or bypass application logic.

### 135. CVE-2026-49758｜malach-it / boruta
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T17:19:15.863)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：0.00465 / percentile=0.41788
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T17:19:15.863 / 2026-12-22T21:58:10.757
- **官方描述（原文）**：Missing Authorization vulnerability in malach-it boruta allows OAuth clients to revoke tokens belonging to other clients. Boruta's OAuth token revocation endpoint authenticates the requesting client and verifies that it holds the revoke grant, but does not check that the submitted access token or refresh token was originally issued to that client. Any authenticated client with the revoke grant can therefore revoke any other client's token by submitting its value to the revocation endpoint. The attacker must already possess the victim's token value (obtained through a separate channel such as log leakage, browser history, referrer disclosure, or application compromise). The consequence is denial of service against the legitimate token holder; the attacker cannot read token contents, mint new tokens, or impersonate the victim's client through this issue alone. RFC 7009 §2.1 requires the authorization server to validate that the token was issued to the requesting client. This issue affects boruta: from 2.3.2 onward.

### 136. CVE-2026-157081｜yangzongzhuan / RuoYi
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T20:19:25.117)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T20:19:25.117 / 2026-12-22T20:19:25.350
- **官方描述（原文）**：A security vulnerability has been detected in yangzongzhuan RuoYi up to 4.8.4. This impacts the function selectAuthUserAll/cancelAuthUser/cancelAuthUserAll of the file ruoyi-admin/src/main/java/com/ruoyi/web/controller/system/SysRoleController.java of the component SysRoleController. Such manipulation of the argument userIds leads to incorrect authorization. It is possible to launch the attack remotely. The exploit has been disclosed publicly and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 137. CVE-2026-157078｜Sanluan / PublicCMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:48.687)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:48.687 / 2026-12-22T19:18:48.913
- **官方描述（原文）**：A vulnerability was identified in Sanluan PublicCMS up to 6.202608.a. The affected element is the function getUserId of the file publiccms-parent/publiccms-core/src/main/java/com/publiccms/common/base/AbstractTemplateDirective.java of the component Sys.userTokenList Directive. The manipulation of the argument authUserId/userId leads to incorrect authorization. The attack is possible to be carried out remotely. The exploit is publicly available and might be used. Upgrading to version 6.202608.b is sufficient to fix this issue. The identifier of the patch is e0780efc7ba2306974e4047bddc87f559d073300. It is recommended to upgrade the affected component.

### 138. CVE-2026-157076｜WeblateOrg / weblate
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T18:19:43.170)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T18:19:43.170 / 2026-12-22T19:18:48.263
- **官方描述（原文）**：A vulnerability was found in WeblateOrg weblate 2026.11.2. This issue affects the function get_serializer_class of the file weblate/api/views.py of the component UserViewSet. Performing a manipulation results in incorrect authorization. Remote exploitation of the attack is possible. The exploit has been made public and could be used. Upgrading to version 2026.12 is capable of addressing this issue. The patch is named ab9c55f872ed8e897f900d5b45c8ca89a3ec4e4f. It is suggested to upgrade the affected component.

### 139. CVE-2026-156902｜GL.iNet / GL-MT3000
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T15:18:36.287)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.9 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T15:18:36.287 / 2026-12-22T15:18:36.530
- **官方描述（原文）**：A security vulnerability has been detected in GL.iNet GL-MT3000, GL-MT6000, GL-MG1300, GL-E5800, GL-BE3600, GL-BE9300, GL-BE14000, GL-BE6500, GL-MT3600BE, GL-MT5000, GL-BE10000, GL-AX1800, GL-SFT1200, GL-X3000, GL-XE3000, GL-AXT1800, GL-X2000, GL-MT2500, GL-MT2500A, GL-A1300, GL-X300B, GL-AR750, GL-AR300M, GL-AR300M16, GL-E750, GL-E750V2, GL-MT300N-V2, GL-XE300, GL-AR750S-EXT, GL-B1300, GL-MT1300, GL-X750, GL-AP1300, RM1, RM1V2, RM10, RM10RC, RM1PE, RM4PE and RMQ1. Impacted is an unknown function of the component gl_nas_sys. Such manipulation leads to insufficiently random values. It is possible to launch the attack remotely. This attack is characterized by high complexity. The exploitability is considered difficult. The exploit has been disclosed publicly and may be used. It is suggested to upgrade the affected component. The vendor was contacted early about this disclosure.

### 140. CVE-2026-156900｜GL.iNet / GL-MT3000
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:12.163)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.9 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:12.163 / 2026-12-22T15:18:35.617
- **官方描述（原文）**：A security flaw has been discovered in GL.iNet GL-MT3000, GL-MT6000, GL-MG1300, GL-E5800, GL-BE3600, GL-BE9300, GL-BE14000, GL-BE6500, GL-MT3600BE, GL-MT5000, GL-BE10000, GL-AX1800, GL-SFT1200, GL-X3000, GL-XE3000, GL-AXT1800, GL-X2000, GL-MT2500, GL-MT2500A, GL-A1300, GL-X300B, GL-AR750, GL-AR300M, GL-AR300M16, GL-E750, GL-E750V2, GL-MT300N-V2, GL-XE300, GL-AR750S-EXT, GL-B1300, GL-MT1300, GL-X750, GL-AP1300, RM1, RM1V2, RM10, RM10RC, RM1PE, RM4PE and RMQ1. This vulnerability affects unknown code of the component RTTY Client. The manipulation results in improper certificate validation. The attack may be performed from remote. The attack requires a high level of complexity. It is stated that the exploitability is difficult. The exploit has been released to the public and may be used for attacks. You should upgrade the affected component. The vendor was contacted early about this disclosure.

### 141. CVE-2026-156897｜usmannasir / CyberPanel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:11.503)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:11.503 / 2026-12-22T15:18:35.250
- **官方描述（原文）**：A vulnerability was determined in usmannasir CyberPanel up to 3.0.22. Affected by this issue is some unknown functionality of the file emailDelivery/views.py. Executing a manipulation can lead to missing authorization. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### 142. CVE-2026-156840｜CardForest / key-path
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T12:19:21.770)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.9 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T12:19:21.770 / 2026-12-22T14:20:10.613
- **官方描述（原文）**：A vulnerability was identified in CardForest key-path up to 0.3.2. Affected is the function compiledGetValueFromFn of the file index.js. The manipulation of the argument pathString leads to code injection. The attack can be initiated remotely. The complexity of an attack is rather high. The exploitability is told to be difficult. The exploit is publicly available and might be used. Upgrading to version 0.4.0 is able to address this issue. The identifier of the patch is 422b677ab898d8ca2dff7378fd7aaf2092271177. Upgrading the affected component is advised.

### 143. CVE-2026-156836｜code-projects / Patient Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:37.720)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:37.720 / 2026-12-22T15:18:34.790
- **官方描述（原文）**：A flaw has been found in code-projects Patient Management System 1.0. The affected element is the function informAllPatients of the file main.cpp. This manipulation causes improper validation of array index. The attack is restricted to local execution. The exploit has been published and may be used.

### 144. CVE-2026-156832｜MervinPraison / PraisonAI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T10:18:02.040)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.00213 / percentile=0.11854
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T10:18:02.040 / 2026-12-22T14:20:10.390
- **官方描述（原文）**：A security flaw has been discovered in MervinPraison PraisonAI up to 4.8.7. This affects the function _init_autonomy of the file src/praisonai-agents/praisonaiagents/agent/agent.py of the component Agent Autonomy Initialization. Performing a manipulation of the argument enabled results in incorrect authorization. The attack needs to be approached locally. The exploit has been released to the public and may be used for attacks. Upgrading to version 4.8.8 is able to mitigate this issue. The patch is named 7b0b847a4ae0b37d836f8acbdfe14f6d9bd31ddc. It is recommended to upgrade the affected component.

### 145. CVE-2026-156830｜PrefectHQ / fastmcp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T09:18:03.427)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00309 / percentile=0.25212
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T09:18:03.427 / 2026-12-22T14:20:10.163
- **官方描述（原文）**：A vulnerability was determined in PrefectHQ fastmcp up to 4.2.7. Affected by this vulnerability is the function from_function of the file fastmcp_slim/fastmcp/tools/function_tool.py of the component Function Component Metadata Handler. This manipulation of the argument enabled causes incorrect authorization. The attack can be initiated remotely. The exploit has been publicly disclosed and may be utilized. Upgrading to version 4.2.8 addresses this issue. Patch name: 3152cc0ac5700606215174fb807b8173f6913e2d. It is suggested to upgrade the affected component.

### 146. CVE-2026-156802｜SourceCodester / Product Expiry Monitoring System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T09:18:02.883)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.0034 / percentile=0.29022
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T09:18:02.883 / 2026-12-22T14:20:09.953
- **官方描述（原文）**：A vulnerability was detected in SourceCodester Product Expiry Monitoring System 1.0. The affected element is an unknown function of the file add-product.php. The manipulation of the argument txtproduct_name results in cross site scripting. The attack can be launched remotely. The exploit is now public and may be used.

### 147. CVE-2026-156800｜aitangbao / springboot-manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T08:19:03.950)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00265 / percentile=0.19179
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T08:19:03.950 / 2026-12-22T14:20:09.747
- **官方描述（原文）**：A weakness has been identified in aitangbao springboot-manager up to afac0f99d9f17f58ae7c2ccafb2fa98fa3302f59. This issue affects the function updateUserInfoMy of the file UserServiceImpl.java. Executing a manipulation can lead to improper authorization. It is possible to launch the attack remotely. The exploit has been made available to the public and could be used for attacks. This product takes the approach of rolling releases to provide continious delivery. Therefore, version details for affected and updated releases are not available. The project was informed of the problem early through an issue report but has not responded yet.

### 148. CVE-2026-156619｜rembish / TextAtAnyCost
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T07:18:20.670)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00316 / percentile=0.26067
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T07:18:20.670 / 2026-12-22T15:18:34.117
- **官方描述（原文）**：A weakness has been identified in rembish TextAtAnyCost 1.0.0. Impacted is the function xmlToText of the file src/Parser/ZippedXmlParser.php. This manipulation causes xml external entity reference. The attack is possible to be carried out remotely. The exploit has been made available to the public and could be used for attacks. The project was informed of the problem early through an issue report but has not responded yet.

### 149. CVE-2026-156373｜NousResearch / Hermes Agent
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:41.293)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:41.293 / 2026-12-22T19:18:41.520
- **官方描述（原文）**：A vulnerability was determined in NousResearch Hermes Agent up to 1.0.8. This vulnerability affects unknown code of the file approval/detection/patterns.py of the component Terminal Approval Gate. This manipulation causes incorrect authorization. The attack may be initiated remotely. The exploit has been publicly disclosed and may be utilized. The pull request to fix this issue awaits acceptance.

### 150. CVE-2026-156346｜未確認 / RT-Thread
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:40.533)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:40.533 / 2026-12-22T19:18:40.780
- **官方描述（原文）**：A flaw has been found in RT-Thread 5.2.0/5.2.1/5.2.2/5.3.0. Impacted is the function iso9660_lookup of the file components/dfs/dfs_v1/filesystems/iso9660/dfs_iso9660.c of the component iso9660 Filesystem Driver. Executing a manipulation of the argument namelen can lead to off-by-one. The attack requires local access. The exploit has been published and may be used. This patch is called 26d148c3c71f9101fb285247ce8ccb0ae3efddc1. It is advisable to implement a patch to correct this issue.

### 151. CVE-2026-156345｜未確認 / RT-Thread
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T13:19:21.627)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.00181 / percentile=0.07645
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T13:19:21.627 / 2026-12-22T13:19:21.883
- **官方描述（原文）**：A vulnerability was detected in RT-Thread up to 5.3.0. This issue affects the function ptyfs_unregister_pts of the file components/dfs/dfs_v2/filesystems/ptyfs/ptyfs.c of the component Ptyfs Filesystem Driver. Performing a manipulation results in memory leak. The attack requires a local approach. The exploit is now public and may be used. The patch is named 7c974b59fdc258afbdb19c378f250bcd95511537. To fix this issue, it is recommended to deploy a patch.

### 152. CVE-2026-156343｜未確認 / RT-Thread
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:40.250)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.0018 / percentile=0.07503
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:40.250 / 2026-12-22T19:18:40.493
- **官方描述（原文）**：A weakness has been identified in RT-Thread up to 5.3.0. This affects the function ivshmem_pci_probe of the file components/drivers/ivshmem/ivshmem.c. This manipulation causes out-of-bounds write. The attack needs to be launched locally. The exploit has been made available to the public and could be used for attacks. Patch name: 43791bbf2e618414fa6d59c56831b6909d05f611. It is suggested to install a patch to address this issue.

### 153. CVE-2026-156279｜未確認 / Paymenter
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T13:19:20.410)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：0.00331 / percentile=0.27878
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T13:19:20.410 / 2026-12-22T13:19:20.680
- **官方描述（原文）**：A vulnerability was identified in Paymenter up to 1.6.1. The affected element is an unknown function of the file themes/default/views/home.blade.php of the component Home Page. Such manipulation leads to cross site scripting. The attack can be executed remotely. The exploit is publicly available and might be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 154. CVE-2026-156277｜modified / eCommerce Shopsoftware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:39.430)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.0035 / percentile=0.30246
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:39.430 / 2026-12-22T19:18:39.663
- **官方描述（原文）**：A flaw has been found in modified eCommerce Shopsoftware 3.3.0/3.3.1. This affects the function xtc_display_banner of the file inc/xtc_display_banner.inc.php of the component Storefront Banner Display. Executing a manipulation of the argument banners_html_text can lead to cross site scripting. The attack can be launched remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 155. CVE-2026-156276｜modified / eCommerce Shopsoftware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T13:19:20.130)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：0.0035 / percentile=0.30246
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T13:19:20.130 / 2026-12-22T13:19:20.373
- **官方描述（原文）**：A vulnerability was detected in modified eCommerce Shopsoftware up to 3.3.1. Affected by this issue is some unknown functionality of the file admin/includes/modules/orders_info_blocks.php of the component Track/Trace. Performing a manipulation of the argument parcel_id results in cross site scripting. The attack can be initiated remotely. The exploit is now public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 156. CVE-2026-156258｜rishirajsinghjhelumi / Restaurant-Management-Ordering-System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T19:18:38.893)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00443 / percentile=0.4004
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T19:18:38.893 / 2026-12-22T19:18:39.113
- **官方描述（原文）**：A vulnerability was found in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c5dcf2b2515f57d03be62. This affects the function print_menu of the file view_menu.php of the component Menu Handler. The manipulation of the argument food_name results in cross site scripting. The attack may be launched remotely. The exploit has been made public and could be used. The project was informed of the problem early through an issue report but has not responded yet.

### 157. CVE-2026-156251｜lakernote / EasyAdmin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T14:20:02.433)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00347 / percentile=0.29964
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T14:20:02.433 / 2026-12-22T14:20:02.670
- **官方描述（原文）**：A vulnerability was determined in lakernote EasyAdmin up to bafac5afa544f0f6357f7f576bb28ece1b0412d8. Impacted is the function onlineUsers of the file src/main/java/com/laker/admin/module/sys/controller/LoginController.java of the component Online Users Function. Executing a manipulation can lead to missing authorization. The attack can be executed remotely. The exploit has been publicly disclosed and may be utilized. This product implements a rolling release for ongoing delivery, which means version information for affected or updated releases is unavailable. The vendor was contacted early about this disclosure but did not respond in any way.

### 158. CVE-2026-155471｜elixir-plug / plug
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-22T11:18:37.223)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.0 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-22T11:18:37.223 / 2026-12-22T19:18:32.820
- **官方描述（原文）**：Creation of Temporary File in Directory with Insecure Permissions vulnerability in Plug.Upload in elixir-plug plug allows a local user to read files that visitors upload to the application. Plug.Upload.random_file/1 creates the upload directory below the system temporary directory with File.mkdir_p/1 and each file with :file.write_file/3, and sets no permissions on either. With a umask of 022 the directory has mode 0755 and the files have mode 0644, so other users of the machine can list the directory and read each upload until the request process ends. Plug.Parsers.MULTIPART and the default upload writer of Phoenix LiveView store files through this function. This issue affects plug: from 0.1.0 before 1.21.0.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-145459｜Apple / iOS and iPadOS
- **Title**：Apple iOS and iPadOS SQL Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.0 (HIGH)
- **EPSS**：0.00355 / percentile=0.30893
- **CISA KEV**：listed=true / date_added=2026-12-22 / due_date=2026-12-25
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Apple iOS and iPadOS contain a SQL injection vulnerability in MobileBackup in which processing a maliciously crafted SQLite database during backup may lead to arbitrary code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-138442｜ServiceNow / ServiceNow AI Platform
- **Title**：ServiceNow AI Platform Unsafe Reflection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01582 / percentile=0.7693
- **CISA KEV**：listed=true / date_added=2026-12-22 / due_date=2026-12-25
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：ServiceNow AI Platform contains a use of externally-controlled input to select classes or code (“unsafe reflection”) vulnerability that allows an unauthenticated remote attacker to bypass script sandbox restrictions and execute arbitrary code on an affected instance.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-98432 | P3 / 60 | Linux / Linux | v3.1 9.8 (CRITICAL) | 0.85109 / percentile=0.99718 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-157999 | P3 / 38 | fabric-testbed / AMHandlers | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-157907 | P3 / 38 | bpatrik / pigallery2 | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-157312 | P3 / 38 | Proxmox Server Solutions GmbH / spiceterm | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-157279 | P3 / 38 | doobidoo / mcp-memory-service | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-157278 | P3 / 38 | doobidoo / mcp-memory-service | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156912 | P3 / 38 | Edimax / BR-6428NS | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156911 | P3 / 38 | Edimax / BR-6428nS | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156354 | P3 / 38 | D-Link / DCS-933L | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-102659 | P3 / 38 | pheditor / pheditor | v3.1 10.0 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2020-37293 | P3 / 38 | keymetrics / vizion | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-77861 | WATCH / 30 | basho / riak_core | v4.0 8.7 (HIGH) | 0.01856 / percentile=0.80378 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-157915 | WATCH / 30 | ikaros-dev / ikaros | v4.0 8.8 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-157865 | WATCH / 30 | Arize-ai / phoenix | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-157324 | WATCH / 30 | busybox / busybox | v4.0 8.3 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-157291 | WATCH / 30 | doobidoo / mcp-memory-service | v4.0 7.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-157290 | WATCH / 30 | doobidoo / mcp-memory-service | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-157282 | WATCH / 30 | doobidoo / mcp-memory-service | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-157269 | WATCH / 30 | rConfig / rConfig Core | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-157267 | WATCH / 30 | rConfig / rConfig Core | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156913 | WATCH / 30 | Edimax / BR-6428nS | v4.0 7.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156910 | WATCH / 30 | Edimax / IC-5150W | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156903 | WATCH / 30 | Qihoo 360 / S5 Robot Vacuum | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156340 | WATCH / 30 | TOTOLINK / A950RG | v4.0 8.5 (HIGH) | 0.01052 / percentile=0.66097 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156339 | WATCH / 30 | TOTOLINK / A950RG | v4.0 8.5 (HIGH) | 0.01171 / percentile=0.6915 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156337 | WATCH / 30 | TOTOLINK / A950RG | v4.0 8.5 (HIGH) | 0.01509 / percentile=0.75866 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156255 | WATCH / 30 | Linksys / Velop LN1100 | v4.0 8.6 (HIGH) | 0.01165 / percentile=0.69027 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-156254 | WATCH / 30 | Linksys / Velop LN1100 | v4.0 8.5 (HIGH) | 0.04274 / percentile=0.91594 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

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
- EPSS 未確認：21；Exploitation status 未確認：0。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-23T06:46:38.895183+00:00`；Delta generated at：`2026-12-23T06:46:38.895183+00:00`。

---

## 可驗證資料來源

- **CVE-2026-145459** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145459) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145459) · [Vendor / Advisory (support.apple.com)](https://support.apple.com/en-us/150281) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-138442** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138442) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-138442) · [Vendor / Advisory (support.servicenow.com)](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-98432** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-98432) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-98432)
- **CVE-2026-157999** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157999)
- **CVE-2026-157907** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157907)
- **CVE-2026-157312** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157312)
- **CVE-2026-157279** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157279)
- **CVE-2026-157278** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157278)
- **CVE-2026-156912** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156912)
- **CVE-2026-156911** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156911)
- **CVE-2026-156354** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156354)
- **CVE-2026-102659** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102659)
- **CVE-2020-37293** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2020-37293)
- **CVE-2026-77861** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77861) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-77861)
- **CVE-2026-157915** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157915)
- **CVE-2026-157865** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157865)
- **CVE-2026-157324** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157324)
- **CVE-2026-157291** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157291)
- **CVE-2026-157290** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157290)
- **CVE-2026-157282** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157282)
- **CVE-2026-157269** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157269)
- **CVE-2026-157267** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157267)
- **CVE-2026-156913** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156913)
- **CVE-2026-156910** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156910)
- **CVE-2026-156903** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156903)
- **CVE-2026-156340** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156340) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156340)
- **CVE-2026-156339** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156339) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156339)
- **CVE-2026-156337** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156337) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156337)
- **CVE-2026-156255** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156255) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156255)
- **CVE-2026-156254** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156254) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156254)
- **CVE-2026-155820** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155820)
- **CVE-2026-150083** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150083) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-150083)
- **CVE-2026-147783** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147783) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147783)
- **CVE-2026-141131** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141131) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141131)
- **CVE-2026-135639** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135639)
- **CVE-2026-130409** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130409)
- **CVE-2026-123636** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-123636) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-123636)
- **CVE-2026-102651** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102651)
- **CVE-2026-77229** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77229)
- **CVE-2026-67467** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-67467)
- **CVE-2026-47607** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-47607)
- **CVE-2026-158336** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158336)
- **CVE-2026-158298** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158298)
- **CVE-2026-158278** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158278)
- **CVE-2026-158271** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158271)
- **CVE-2026-158270** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158270)
- **CVE-2026-158251** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158251)
- **CVE-2026-158243** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158243)
- **CVE-2026-158192** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158192)
- **CVE-2026-158189** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158189)
- **CVE-2026-158040** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-158040)
- **CVE-2026-157933** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157933)
- **CVE-2026-157914** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157914)
- **CVE-2026-157894** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157894)
- **CVE-2026-157866** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157866)
- **CVE-2026-157298** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157298)
- **CVE-2026-157283** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157283)
- **CVE-2026-157281** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157281)
- **CVE-2026-157280** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157280)
- **CVE-2026-157277** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157277)
- **CVE-2026-157276** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157276)
- **CVE-2026-157275** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157275)
- **CVE-2026-157272** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157272)
- **CVE-2026-157253** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157253)
- **CVE-2026-157252** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157252)
- **CVE-2026-157251** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157251)
- **CVE-2026-157089** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157089)
- **CVE-2026-156901** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156901)
- **CVE-2026-156898** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156898)
- **CVE-2026-156833** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156833) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156833)
- **CVE-2026-156546** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156546)
- **CVE-2026-156447** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156447) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156447)
- **CVE-2026-155101** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155101)
- **CVE-2026-154895** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154895) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-154895)
- **CVE-2026-154499** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154499)
- **CVE-2026-152139** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152139) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152139)
- **CVE-2026-151466** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151466)
- **CVE-2026-149110** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149110)
- **CVE-2026-149109** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149109)
- **CVE-2026-146670** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146670)
- **CVE-2026-146269** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146269)
- **CVE-2026-143863** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143863) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-143863)
- **CVE-2026-142621** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142621)
- **CVE-2026-139968** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139968)
- **CVE-2026-135104** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135104) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-135104)
- **CVE-2026-134857** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134857)
- **CVE-2026-127107** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127107) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-127107)
- **CVE-2026-125428** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125428)
- **CVE-2026-125427** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125427)
- **CVE-2026-125422** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125422)
- **CVE-2026-125417** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125417)
- **CVE-2026-121278** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-121278)
- **CVE-2026-119016** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119016)
- **CVE-2026-119015** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119015)
- **CVE-2026-11599** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-11599)
- **CVE-2026-113805** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-113805)
- **CVE-2026-107760** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107760)
- **CVE-2026-107235** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107235)
- **CVE-2026-107233** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107233)
- **CVE-2026-102738** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102738)
- **CVE-2021-48010** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2021-48010)
- **CVE-2020-37292** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2020-37292)
- **CVE-2019-25789** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2019-25789)
- **CVE-2019-25788** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2019-25788)
- **CVE-2019-25787** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2019-25787)
- **CVE-2017-20293** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2017-20293)
- **CVE-2026-7370** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-7370)
- **CVE-2026-157930** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157930)
- **CVE-2026-157906** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157906)
- **CVE-2026-157315** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157315)
- **CVE-2026-157293** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157293)
- **CVE-2026-157285** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157285)
- **CVE-2026-157273** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157273)
- **CVE-2026-157270** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157270)
- **CVE-2026-157264** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157264)
- **CVE-2026-157263** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157263)
- **CVE-2026-157250** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157250)
- **CVE-2026-157079** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157079)
- **CVE-2026-157062** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157062)
- **CVE-2026-157061** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157061)
- **CVE-2026-156838** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156838)
- **CVE-2026-156352** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156352)
- **CVE-2026-156351** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156351)
- **CVE-2026-156349** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156349)
- **CVE-2026-156348** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156348)
- **CVE-2026-156342** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156342) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156342)
- **CVE-2026-156336** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156336) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156336)
- **CVE-2026-156272** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156272) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156272)
- **CVE-2026-156260** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156260) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156260)
- **CVE-2026-156257** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156257) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156257)
- **CVE-2026-155821** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155821)
- **CVE-2026-152221** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152221) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152221)
- **CVE-2021-48031** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2021-48031)
- **CVE-2020-37291** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2020-37291)
- **CVE-2026-49758** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-49758) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-49758)
- **CVE-2026-157081** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157081)
- **CVE-2026-157078** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157078)
- **CVE-2026-157076** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157076)
- **CVE-2026-156902** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156902)
- **CVE-2026-156900** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156900)
- **CVE-2026-156897** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156897)
- **CVE-2026-156840** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156840)
- **CVE-2026-156836** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156836)
- **CVE-2026-156832** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156832) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156832)
- **CVE-2026-156830** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156830) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156830)
- **CVE-2026-156802** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156802) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156802)
- **CVE-2026-156800** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156800) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156800)
- **CVE-2026-156619** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156619) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156619)
- **CVE-2026-156373** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156373)
- **CVE-2026-156346** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156346)
- **CVE-2026-156345** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156345) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156345)
- **CVE-2026-156343** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156343) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156343)
- **CVE-2026-156279** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156279) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156279)
- **CVE-2026-156277** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156277) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156277)
- **CVE-2026-156276** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156276) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156276)
- **CVE-2026-156258** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156258) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156258)
- **CVE-2026-156251** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156251) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-156251)
- **CVE-2026-155471** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155471)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
