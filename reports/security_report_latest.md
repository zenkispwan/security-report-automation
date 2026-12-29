# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**76** 筆符合目前門檻的重要變化；事件統計：EXPLOITATION_CHANGED=2、NEW_CVE=71、NEW_KEV=3。
- Intelligence 候選：**30** 筆；P1 **3**、P2 **0**、P3 **4**、WATCH **23**。
- Baseline：state / generated_at=2026-12-28T07:36:14.652195+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-152654、CVE-2026-139968、CVE-2026-155261。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **76** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-152654｜SonicWall / SMA1000 Appliances
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01991 / percentile=0.81857
- **CISA KEV**：listed=true / date_added=2026-12-28 / due_date=2026-12-31
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-17T20:18:28.637 / 2026-12-29T05:19:53.813
- **官方描述（原文）**：SonicWall SMA1000 Appliances contain an authentication bypass using an alternate path or channel in the management console REST API vulnerability. A remote unauthenticated attacker with access to the management interface can read appliance configuration and modify security-relevant settings; when SSH is reachable, exploitation may enable takeover of the underlying operating system.

### 2. CVE-2026-139968｜Six Apart / Movable Type
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02231 / percentile=0.83826
- **CISA KEV**：listed=true / date_added=2026-12-28 / due_date=2026-12-31
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-23T06:18:08.570 / 2026-12-29T05:19:50.493
- **官方描述（原文）**：Six Apart Movable Type contains a code injection vulnerability that may allow a remote unauthenticated attacker to execute arbitrary Perl code.

### 3. CVE-2026-155261｜Rocket Software / Rocket Terminal Emulator
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00584 / percentile=0.49252
- **CISA KEV**：listed=true / date_added=2026-12-28 / due_date=2026-12-31
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-18T17:18:19.860 / 2026-12-29T05:19:56.440
- **官方描述（原文）**：Rocket Software Rocket Terminal Emulator Web Edition (RTE Web) contains a missing authentication for critical function vulnerability that could allow a remote, unauthenticated attacker to use the vulnerable application as a proxy to establish TCP connections via WebSocket to any address accessible by the application, including otherwise unreachable networks and hosts.

### 4. CVE-2026-160415｜volumio / Volumio
- **Delta event**：EXPLOITATION_CHANGED (from=unconfirmed; to=none)
- **Risk**：P3 / score 43；reasons：CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、DELTA_EXPLOIT_ESCALATION(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.05458 / percentile=0.93182
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-26T22:18:40.837 / 2026-12-28T14:19:35.680
- **官方描述（原文）**：Volumio before 4.264 contains an OS command injection vulnerability that allows unauthenticated attackers to invoke plugin methods through the Socket.IO callMethod event handler. Attackers reaching port 3000 can inject shell commands into methods like setTimezone() or setHostname(), executing them via execSync as the volumio user or as root.

### 5. CVE-2026-159327｜pandora-analysis / pandora
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 12；reasons：CVSS_HIGH(+12)
- **CVSS**：v4.0 7.8 (HIGH)
- **EPSS**：0.00718 / percentile=0.55538
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-24T10:17:21.233 / 2026-12-28T19:18:27.133
- **官方描述（原文）**：The pandora malware analysis framework's TAR extraction worker in pandora/workers/extractor.py records extracted file paths using the raw tarinfo.name from archive entries rather than the sanitized path produced by Python's tarfile data filter. Although the actual extraction call correctly applies filter='data' to safely extract archive members, the subsequent path computation used to track extracted files (dest_dir / tarinfo.name) relies on the untrusted, unsanitized name from the archive. A maliciously crafted TAR archive containing entries with path traversal sequences (such as ../) or absolute paths could cause the framework to record file paths that resolve outside the intended extraction directory. Depending on how the extracted file paths are used in subsequent analysis steps, this could lead to incorrect file tracking, unintended file access, or information disclosure.

### 6. CVE-2026-161180｜marcpope / borgbackupserver
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T18:19:54.187)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T18:19:54.187 / 2026-12-28T19:18:41.860
- **官方描述（原文）**：Borg Backup Server is a GUI manager for multiple Borg endpoints. Prior to 2.94.1, an authenticated non-admin user with access to an agent and the agent-scoped manage_plans permission can execute operating-system commands on the associated client machine by placing Borg's --content-from-command option in a backup plan's advanced_options field, or as a line in the newline-separated directories field, and placing a command plus its arguments in the directories field. The server stores both fields without a security allowlist, BorgCommandBuilder appends them to the Borg argument list without an end-of-options delimiter, and the agent executes Borg without validating the arguments. The default Linux systemd unit runs the agent as root. This issue is fixed in version 2.94.1.

### 7. CVE-2026-160897｜authorizerdev / authorizer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:05.343)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:05.343 / 2026-12-28T21:18:25.080
- **官方描述（原文）**：Authorizer 2.0.0-rc.1 before 2.5.4 contains an MFA bypass vulnerability that lets attackers obtain challenge sessions from ResendOTP by supplying only an e-mail or phone number. Attackers who can read a victim's e-mail or SMS can submit the code to VerifyOTP for full access tokens, bypassing TOTP, passkeys, and lock_mfa.

### 8. CVE-2026-160850｜gggeek / phpxmlrpc
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:19:55.380)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:19:55.380 / 2026-12-28T18:19:48.687
- **官方描述（原文）**：phpxmlrpc before 4.11.8 contains a PHP code injection vulnerability in Wrapper::buildWrapMethodSource() that allows malicious XML-RPC servers to inject code via unescaped method signature types. Attackers can return system.methodSignature type strings containing the */ sequence to close generated doc comments, executing PHP in the client when return_source wrapper code is loaded.

### 9. CVE-2026-161201｜smallvec / smallvec
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T19:18:44.387)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T19:18:44.387 / 2026-12-28T19:18:44.387
- **官方描述（原文）**：SmallVec is a Rust vector optimization that stores a small number of items inline. In version 2.0.0-beta.5, From<Cow<'_, [Item]>> for SmallVec<Item, INLINE, Global> in src/conversions.rs handles Cow::Owned by adopting the source Vec allocation without preventing that Vec from being dropped. The source Vec therefore destroys its elements and frees the allocation before the returned SmallVec is used, leaving the returned value with dangling ownership that can cause unintended reads, memory corruption, a crash, or a second free when used or dropped. This issue is fixed in version 2.0.0-rc.1.

### 10. CVE-2026-161190｜arangodb / python-arango
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T19:18:42.530)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T19:18:42.530 / 2026-12-28T21:18:27.167
- **官方描述（原文）**：python-arango is the official Python driver for ArangoDB. From 7.6.1 until 8.3.4, build_filter_conditions() in arango/utils.py inserts caller-controlled filter field names into AQL query text rather than passing the names as bind parameters. Applications that pass untrusted dictionary keys to Collection.find(), Collection.update_match(), Collection.replace_match(), or Collection.delete_match() can have their intended query filters altered. Depending on the operation, this can expose, modify, replace, or delete documents outside the intended match. This issue is fixed in version 8.3.4.

### 11. CVE-2026-161176｜jo-duchan / tapflow
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T18:19:53.477)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T18:19:53.477 / 2026-12-28T21:18:26.850
- **官方描述（原文）**：Tapflow is a self-hosted platform for streaming iOS and Android simulators. Prior to 0.33.0, the relay's POST /api/v1/auth/login calls readJson() before checking credentials, and readJson() buffers the complete request body without a byte limit. A remote unauthenticated client can therefore cause memory consumption proportional to the body size and terminate a memory-constrained relay when an intermediary does not enforce a smaller request-body limit, leaving the HTTP service unavailable until the process restarts. The password-reset handler uses the same unbounded reader before validating its reset token, but the advisory did not confirm an out-of-memory failure on that route. This issue is fixed in version 0.33.0.

### 12. CVE-2026-160949｜DRYTRIX / TimeTracker
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:25:10.653)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:25:10.653 / 2026-12-28T21:18:25.557
- **官方描述（原文）**：DRYTRIX TimeTracker 4.1.0 before 5.25.1 contains a missing authorization vulnerability in app/services/workflow_engine.py that executes workflow rule actions against any project or task ID without access checks. Authenticated low-privileged users can create rules via POST /api/workflows and run them through the test endpoint to modify projects, gain restricted project access, change task statuses, and log time as others.

### 13. CVE-2026-160946｜msgpack / msgpack-java
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:25:09.843)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:25:09.843 / 2026-12-28T21:18:25.400
- **官方描述（原文）**：msgpack-java jackson-dataformat-msgpack before 0.9.14 contains a resource exhaustion vulnerability in MessagePackParser.nextToken() that skips checking nesting depth against StreamReadConstraints maxNestingDepth. Remote attackers can supply MessagePack payloads with deeply nested arrays or maps to MessagePackMapper to exhaust heap memory, CPU, or cause unbounded databind recursion.

### 14. CVE-2026-160898｜teableio / teable
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:05.560)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:05.560 / 2026-12-28T17:25:07.483
- **官方描述（原文）**：Teable before 2026-12-27T12-44-51Z.4511 contains an authorization bypass vulnerability that allows authenticated users to control link field storage keys without base validation. Attackers can set fkHostTableName, selfKeyName and foreignKeyName to target public.users or other tenants' tables, reading password hashes, adding columns, and dropping tables.

### 15. CVE-2026-160889｜wangwanjie / gately
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:03.740)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:03.740 / 2026-12-28T17:25:07.033
- **官方描述（原文）**：Gately before 0.7.7 contains an allocation of resources without limits vulnerability in the STUN UDP forwarder that ignores the rule's MaxConnections setting. Unauthenticated attackers can send single datagrams from many source ports to a udp4 STUN traversal rule, exhausting file descriptors or memory and making Gately and fronted services unavailable.

### 16. CVE-2026-160883｜Taskosaur / Taskosaur
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:02.490)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:02.490 / 2026-12-28T17:25:06.650
- **官方描述（原文）**：Taskosaur before 0.1.3 contains a missing authorization vulnerability in AutomationController that allows any authenticated user to access other organizations' automation rules without membership checks. Attackers can call GET /automation/rules to list all rules with creator names and emails, and use PATCH or DELETE /automation/rules/:id to modify, disable, or delete them.

### 17. CVE-2026-160882｜m3ue / m3u-editor
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:02.293)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:02.293 / 2026-12-28T21:18:24.267
- **官方描述（原文）**：m3u-editor before 0.14.15 contains a local file read vulnerability that allows authenticated non-admin users to read server files by setting a file:// playlist URL via PATCH /playlist/{uuid}. Attackers can resync the playlist so lines of files such as .env containing APP_KEY are stored as channel URLs readable through GET /channel/get.

### 18. CVE-2026-160877｜xddxdd / bird-lg-go
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:01.297)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:01.297 / 2026-12-28T17:25:05.990
- **官方描述（原文）**：bird-lg-go before 1.5.0 contains an incomplete input restriction in isBirdCommandAllowed() that allows unauthenticated attackers to send arbitrary show route queries to the BIRD control socket. Attackers can submit inline filters with nested for loops through /route_generic/ or /api/ to stall BIRD and drop BGP sessions.

### 19. CVE-2026-160847｜NASA / CryptoLib
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:19:54.760)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:19:54.760 / 2026-12-28T18:19:48.510
- **官方描述（原文）**：NASA CryptoLib through 1.5.2 contains an out-of-bounds write vulnerability in Crypto_Key_OTAR() that allows attackers to overflow buffers by supplying an unbounded key count via the pdu_len field. Attackers can send an OTAR telecommand frame whose oversized key count makes AEAD decryption and key copying write past sdls_frame and packet.EKB, crashing flight software or corrupting memory.

### 20. CVE-2026-160846｜CellProfiler / CellProfiler
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:19:54.553)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:19:54.553 / 2026-12-28T21:18:22.180
- **官方描述（原文）**：CellProfiler through 4.2.9 contains an unsafe deserialization vulnerability in FilterObjects.load_classifier() that passes non-.txt classifier files to joblib.load() without verifying their format. Attackers can supply a crafted pipeline or classifier model file that, when validated or run in Classifiers mode, executes arbitrary Python code as the loading user.

### 21. CVE-2026-160840｜nemerald-voip / FS PBX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:19:53.313)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:19:53.313 / 2026-12-28T21:18:21.853
- **官方描述（原文）**：FS PBX before 2.4.0 contains a missing authorization vulnerability in DomainController::bulkDelete() that allows authenticated users to delete arbitrary domains without the domain_delete permission. Attackers can send POST requests to /api/domains/bulk-delete with an items array of domain UUIDs to delete other tenants' domains, destroying their PBX configuration and service.

### 22. CVE-2026-160838｜madong-code / madong-admin-saas
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:19:52.867)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:19:52.867 / 2026-12-28T18:19:48.030
- **官方描述（原文）**：madong-admin-saas through 5.2.1 contains a missing authorization vulnerability in MenuController::delete() that allows authenticated admin users to delete menus without the system:menu:delete permission. Attackers can send DELETE requests to /adminapi/system/menu/{id}, bypassing PermissionMiddleware checks, to remove any menu, its child menus, and associated role_menu grants.

### 23. CVE-2026-161356｜DRYTRIX / TimeTracker
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-29T02:25:34.437)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-29T02:25:34.437 / 2026-12-29T02:25:34.437
- **官方描述（原文）**：DRYTRIX TimeTracker 5.20.0 before 5.23.0 contains an authentication bypass vulnerability in the login() view of app/routes/auth.py when AUTH_METHOD is saml. Unauthenticated attackers can send POST /login with a valid username such as admin and no password to obtain an authenticated session for accounts without two-factor authentication.

### 24. CVE-2026-161355｜chrisbenincasa / tunarr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-29T02:25:34.220)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-29T02:25:34.220 / 2026-12-29T02:25:34.220
- **官方描述（原文）**：Tunarr before 2026.12.1 contains an insufficiently protected credentials vulnerability that allows unauthenticated attackers to change a media source uri without supplying a new accessToken. Attackers can send PUT requests to /api/media-sources/:id to rebind Plex, Jellyfin or Emby sources to their server, capturing the stored access token.

### 25. CVE-2026-161347｜cdevroe / unmark
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-29T02:25:32.563)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-29T02:25:32.563 / 2026-12-29T02:25:32.563
- **官方描述（原文）**：Unmark before 2026.2 contains an SQL injection vulnerability in Plain_Controller::getUserInfo() that allows unauthenticated attackers to inject SQL through the user_token parameter. Attackers can read any database data, including private bookmarks and password reset tokens, and use reset tokens to take over accounts.

### 26. CVE-2026-161281｜arangodb / arangodb
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T22:19:32.227)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T22:19:32.227 / 2026-12-28T22:19:32.380
- **官方描述（原文）**：ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.11, POST /_api/tasks accepts a client-controlled isSystem flag and uses it to select the unrestricted internal JavaScript security context without checking that the caller is internal. Any authenticated user with write access to one database can run a task with the arangod process's filesystem and outbound-network privileges, allowing host file access and server compromise. This issue is fixed in version 3.12.11.

### 27. CVE-2026-161273｜arangodb / arangodb
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T22:19:30.977)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T22:19:30.977 / 2026-12-28T22:19:31.127
- **官方描述（原文）**：ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.9, self-hosted deployments that do not explicitly configure JavaScript security allowlists permit server-side JavaScript, including user-defined functions, to access files, environment variables, startup options, and outbound network endpoints with the arangod process's permissions. An authenticated user able to register user-defined functions can expose secrets, modify files, or make server-side requests, while managed AMP deployments are not affected. This issue is fixed in version 3.12.9.

### 28. CVE-2026-161269｜arangodb / arangodb
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T22:19:30.467)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T22:19:30.467 / 2026-12-28T22:19:30.613
- **官方描述（原文）**：ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.8 until 3.12.11, ES256 JWT folder mode trusts the token's algorithm header and can use an EC public-key PEM as an HS256 HMAC key. The affected implementation is also present on the development and 4.0 branches, while 3.12.7.2 and earlier do not support this path. A remote unauthenticated attacker who knows the public key can create a token accepted as a superuser or existing user, bypassing authentication and gaining database-wide privileges. This issue is fixed in version 3.12.11.

### 29. CVE-2026-161268｜arangodb / arangodb
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T22:19:30.280)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T22:19:30.280 / 2026-12-28T22:19:30.437
- **官方描述（原文）**：ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.12, Foxx management actions under /_admin/foxx/ lack an authorization check for running service JavaScript in the unrestricted internal context. An authenticated user with database read access can invoke installed service code through the affected actions; installing service code requires database write access. Code invoked in this context can read or write host files with the privileges of the arangod process and make unrestricted outbound requests. This issue is fixed in version 3.12.12.

### 30. CVE-2026-161262｜arangodb / arangodb
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T22:19:29.247)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T22:19:29.247 / 2026-12-28T22:19:29.393
- **官方描述（原文）**：ArangoDB is a native multi-model database for documents, graphs, and key-values. From 3.12.0 until 3.12.10, requests under /_admin/aardvark/ receive an internal superuser context before authorization. An authenticated user can use AQL-capable routes under that prefix to read, modify, or delete data in databases and collections outside the user's granted permissions. ArangoDB also identifies affected releases in the end-of-life 3.10 and 3.11 lines without specifying exact version ranges. Version 3.12.10 fixes the 3.12 release line; the affected 3.10 and 3.11 releases will not receive fixes.

### 31. CVE-2026-161211｜validator / validator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T22:19:27.943)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T22:19:27.943 / 2026-12-29T05:20:03.260
- **官方描述（原文）**：The Nu Html Checker (vnu) checks HTML, CSS, and SVG documents for conformance. Prior to 26.12.22, web-service deployments using nu.validator.servlet.Main, vnu.war, or the Docker image accepted untrusted schema locations through the schema and preset request parameters. The checker fetched and compiled the referenced schemas. When processing Schematron schemas with bundled Saxon 9.1, an unauthenticated remote attacker could execute commands with the checker service account’s privileges or disclose local files readable by that account. The nu.validator:validator Maven artifact with its declared Saxon-HE dependency blocks command execution through Java extensions but remains affected by local-file disclosure. Standalone command-line use is not affected when only a trusted operator selects schemas, but services that pass untrusted schema locations to the command-line checker or SimpleDocumentValidator are affected. This issue is fixed in version 26.12.22.

### 32. CVE-2026-161178｜arkeep-io / arkeep
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T18:19:53.853)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T18:19:53.853 / 2026-12-28T21:18:27.013
- **官方描述（原文）**：Arkeep is a self-hosted backup management tool for multiple servers built on Restic and Rclone. Prior to 0.6.0, an authenticated user with the non-admin user role can execute arbitrary shell commands on any agent host by placing a restic command-line flag in a backup policy's sources list. The agent passed source paths to restic in buildBackupArgs in agent/internal/restic/wrapper.go without an end-of-options delimiter, so an entry such as --password-command was parsed by restic as a flag and its value was run through a shell, bypassing the restriction that only admins may configure pre/post-backup hooks. Both the server and every agent must be upgraded. This issue is fixed in version 0.6.0.

### 33. CVE-2026-160967｜TestLinkOpenSourceTRMS / TestLink
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:25:14.463)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:25:14.463 / 2026-12-28T21:18:26.450
- **官方描述（原文）**：TestLink version 1.9.20 and prior contains an unauthenticated code injection vulnerability in install/installNewDB.php that allows remote attackers to execute arbitrary PHP code. The installer remains reachable after installation and writes the tl_loginpassword value unescaped into the DB_PASS definition in config_db.inc.php, which is included on every page. Attackers can point the installer at a database server they control and supply a password containing a single quote to inject PHP code. This is an incomplete fix of CVE-2018-7466.

### 34. CVE-2026-160954｜Alinto / SOGo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:25:11.970)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:25:11.970 / 2026-12-28T17:25:12.210
- **官方描述（原文）**：SOGo 2.0.0 before 5.12.13 contains an sql injection vulnerability in recordForEntryWithID: in GCSSessionsFolder.m that allows unauthenticated attackers to inject SQL through an unescaped session key. Attackers can send a crafted authentication cookie processed by SOGoSession valueForSessionKey: to read or modify the SOGo database and authenticate as existing users.

### 35. CVE-2026-160938｜xwiki / oidc
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:06.263)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:06.263 / 2026-12-28T19:18:41.577
- **官方描述（原文）**：The XWiki OpenID Connect extension provides various tools to use the OAuth2 and OpenID Connect protocols in XWiki. It is not bundled with XWiki Standard by default and must be installed manually; only instances using OpenID Connect Authenticator to authenticate users are affected. The authenticator can accept an ID token received in the authentication response without verifying its signature. An unauthenticated attacker can use this to log in as any user, including administrators, and then execute arbitrary code on the server. The vulnerability has been patched in OpenID Connect 2.26.0. Version 2.25.3 only contains a partial fix. There is no known workaround other than upgrading.

### 36. CVE-2026-160913｜ikus-soft / rdiffweb
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:25:07.710)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:25:07.710 / 2026-12-28T18:19:50.513
- **官方描述（原文）**：Improper link resolution before file access ('link following') in RdiffRepo.fstat() in rdiffweb/core/librdiff.py in ikus-soft rdiffweb 7.2.2 and earlier (since 2.4.0) allows an authenticated user to read other users' backups and, as a Maintainer, delete other users' repositories or arbitrary files on the server via a symbolic link stored in the user's own backup repository and a crafted path in the restore, download, history and delete endpoints

### 37. CVE-2026-160891｜folbricht / routedns
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:04.127)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:04.127 / 2026-12-28T21:18:24.757
- **官方描述（原文）**：RouteDNS before 1.0.6 contains an improper certificate hostname verification vulnerability in NewDTLSClient() in dtlsclient.go that sets the DTLS ServerName only when a bootstrap address is configured. Man-in-the-middle attackers holding any trusted CA-signed certificate can impersonate DNS-over-DTLS resolvers lacking bootstrap-address to read DNS queries and forge responses.

### 38. CVE-2026-160890｜SenseUnit / dumbproxy
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:03.933)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:03.933 / 2026-12-28T20:19:45.563
- **官方描述（原文）**：dumbproxy before 1.52.5 contains an improper certificate validation vulnerability in TLSFactoryFromURL() that skips server certificate verification when upstream URLs combine utls-fp with sni or peername. Man-in-the-middle attackers can impersonate the upstream proxy because VerifyConnection is not copied into the uTLS configuration, allowing them to read and modify proxied traffic.

### 39. CVE-2026-160887｜fosrl / pangolin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:03.330)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:03.330 / 2026-12-28T20:19:45.363
- **官方描述（原文）**：Pangolin 1.0.0-beta.9 before 1.26.0 contains an authentication bypass vulnerability in verifyResourceSession() that caches validated sessions by token alone, skipping resource binding checks on cache hits. Attackers holding a password, PIN, or email-whitelist session for any resource can reuse it within 5 seconds to access another organization's protected resource.

### 40. CVE-2026-160873｜BYTEDz / PCLink
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:00.503)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:00.503 / 2026-12-28T21:18:23.793
- **官方描述（原文）**：PCLink before 5.2.1 contains a missing authentication vulnerability in the /ui/pairing routes that allows unauthenticated attackers to approve their own pairing requests. Attackers who can reach the PCLink port can obtain a valid API key and abuse default macros permission with command-type macro steps to execute shell commands on the host.

### 41. CVE-2026-160872｜outdoorbits / little-backup-box
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:00.273)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:00.273 / 2026-12-28T21:18:23.630
- **官方描述（原文）**：Little Backup Box through 1.0.0 contains an OS command injection vulnerability in exec_command() in scripts/cmd.php that allows unauthenticated attackers to run commands via PARAM2. Attackers can inject $() or backtick substitution that survives quoting inside sh -c, executing commands as root through www-data's passwordless sudo.

### 42. CVE-2026-160861｜engigu / baihu-panel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:19:57.873)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:19:57.873 / 2026-12-28T21:18:23.007
- **官方描述（原文）**：Baihu Panel 1.1.17 before 1.8.2 contains a missing authentication vulnerability in TravelProxyMiddleware that allows unauthenticated attackers to proxy requests to child nodes with stored admin tokens. Attackers can set the active_interconnect_node_id cookie to a known child node ID to act as administrator, managing and running its scripts and tasks.

### 43. CVE-2026-160829｜openwrt / luci
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:19:50.263)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:19:50.263 / 2026-12-28T18:19:47.563
- **官方描述（原文）**：LuCI luci-app-firewall through 25.12.7 contains a stored cross-site scripting vulnerability in rule_src_txt() that places unescaped DHCP host names into a data-tooltip attribute rendered as HTML. Adjacent network attackers can set a malicious DHCP client host name on a device matched by a source MAC rule to run script in administrators' LuCI sessions viewing Traffic Rules or Port Forwards.

### 44. CVE-2026-160826｜WonderCMS / wondercms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:19:49.577)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:19:49.577 / 2026-12-28T18:19:47.410
- **官方描述（原文）**：WonderCMS before 3.7.2 contains an improper restriction of excessive authentication attempts vulnerability in loginAction() in index.php that lacks throttling, delay, or lockout. Unauthenticated remote attackers can brute-force the single admin password at server response speed to gain administrative access when passwords are weak or reused.

### 45. CVE-2026-160819｜xwiki / xwiki-platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T14:19:42.610)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T14:19:42.610 / 2026-12-28T19:18:41.077
- **官方描述（原文）**：XWiki Platform is a generic wiki platform. Any user with view right on the page WikiManager.CreateWiki, which includes unauthenticated users by default, can execute arbitrary code on the server with the rights of the author of that page, through the wikiId URL parameter. This compromises the confidentiality, integrity and availability of the whole XWiki installation. The vulnerability has been patched in XWiki 16.10.18, 17.10.9 and 18.4.0-rc-1. As a workaround, the page WikiManager.CreateWiki can be deleted on instances that do not need to create wikis.

### 46. CVE-2026-160778｜Halo Service Solutions / HaloPSA
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T22:19:27.337)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T22:19:27.337 / 2026-12-28T22:19:27.337
- **官方描述（原文）**：HaloPSA prior to 2.250.115, and beta builds prior to 2.264.9, contains a missing authorization vulnerability in the anonymous /api/kbarticle/vote endpoint, where the ticket created from negative knowledge base article feedback accepts additional actions supplied in the request and processes them with permission checks skipped. Unauthenticated attackers can exploit this on instances with the required feedback configuration to perform privileged actions without authentication.

### 47. CVE-2026-160777｜Halo Service Solutions / HaloPSA
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T22:19:27.153)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T22:19:27.153 / 2026-12-28T22:19:27.153
- **官方描述（原文）**：HaloPSA prior to 2.250.115, and beta builds prior to 2.264.9, contains an authentication bypass vulnerability in the /api/Tickets endpoint, where setting the Slack import flags _isimport and _importtype to slack causes an anonymous request to be treated as a trusted import. Unauthenticated attackers can submit nested extra_actions, including asset records with caller-defined custom fields whose sqllookup value runs arbitrary SQL as the HaloPSA database login, to create an Administrator API application, reset administrator passwords, and delete tickets.

### 48. CVE-2026-160620｜PaperCut / PaperCut NG, PaperCut MF
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-29T00:18:45.910)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-29T00:18:45.910 / 2026-12-29T05:20:03.007
- **官方描述（原文）**：PaperCut MF/NG determines a user's access rights from a normalized form of their username rather than from the authenticated account. This allows an attacker to register a user, whose name normalizes to that of an administrator.

### 49. CVE-2026-160619｜PaperCut / NG, MF
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-29T00:18:45.793)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-29T00:18:45.793 / 2026-12-29T05:20:02.867
- **官方描述（原文）**：Under some circumstances, a PaperCut MF device integration will deserialize untrusted data. This allows an unauthenticated attacker with network access and the ability to write a crafted file into a sensitive location to execute arbitrary code with the privileges of the application server.

### 50. CVE-2026-160357｜Hitachi Vantara LLC / HCP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T20:19:29.793)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T20:19:29.793 / 2026-12-28T23:18:32.907
- **官方描述（原文）**：The issue involves the HCP metadata query (MQE Search) interface. The vulnerability results from the combined exploitation of an authentication bypass and the Apache Solr CoreAdmin functionality, which may allow an unauthorized party to place and execute malicious files on the affected system without presenting valid credentials.

### 51. CVE-2026-157948｜templaza.com / TZ Portfolio extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T14:19:25.910)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T14:19:25.910 / 2026-12-28T19:18:21.563
- **官方描述（原文）**：Joomla Extension - templaza.com - Unauthenticated SQL injection in the Date view in TZ Portfolio extension 4.0.0-5.0.1 - The char request value of the site Date view was concatenated into a database query without quoting. Unauthenticated users can execute arbitrary SQL statements. The issue is fixed in version 5.1.0.

### 52. CVE-2026-157923｜templaza.com / TZ Portfolio+ extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T14:19:25.167)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T14:19:25.167 / 2026-12-28T19:18:20.697
- **官方描述（原文）**：Joomla Extension - templaza.com - Unauthenticated SQL injection in the Date view in TZ Portfolio+ extension 1.0.0-2.7.5 - The char request value of the site Date view was concatenated into a database query without quoting. Unauthenticated users can execute arbitrary SQL statements. The issue is fixed in version 2.7.6.

### 53. CVE-2026-156984｜Rapid7 / Velociraptor
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-29T04:18:10.530)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-29T04:18:10.530 / 2026-12-29T04:18:10.680
- **官方描述（原文）**：The debug server under /debug/ is limited to root-org SERVER_ADMIN users. The server displays a number of debug "profile"s. The logs profile shows the server’s in-memory log ring. It is possible to inject unsanitized html into the server's log without authenticating, such that when viewed by the user XSS occurs.

### 54. CVE-2026-149663｜Wing Soft Technology / Wing FTP Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T11:18:10.497)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T11:18:10.497 / 2026-12-28T19:18:14.723
- **官方描述（原文）**：Wing FTP Server is vulnerable to Privilege Escalation. The web panel stores its session files in Lua format and loads them with the loadfile() function without escaping their contents, so any data written into a session file is executed as code. In addition, the session folders can be renamed and replaced by local, unprivileged users. An attacker with a regular (non-admin) service account can replace a session folder and inject a command into a session file. The injected command is executed with root privileges when a logged-in user or an administrator reloads the web panel, which allows the attacker to run arbitrary commands as root on the system. This issue was fixed in version 8.2.7.

### 55. CVE-2026-145722｜Systancia / CyberElements Gate
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T15:18:11.833)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T15:18:11.833 / 2026-12-28T20:19:11.093
- **官方描述（原文）**：Local file inclusion in Systancia CyberElements Gate (formerly IPdiva) through 8.9.1 and CyberElements Cleanroom through 4.6.1. A remote attacker could exploit it in order to execute arbitrary commands on the server. When chained with CVE-2026-145723, this leads to arbitrary command execution as root. This vulnerability has been exploited in the wild.

### 56. CVE-2026-140889｜HCL Software / Digital Experience
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T15:18:11.497)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T15:18:11.497 / 2026-12-28T19:18:13.063
- **官方描述（原文）**：In HCL Digital Experience and HCL Digital Experience Compose, Web Content Manager presentation templates are vulnerable to stored cross-site scripting (XSS).

### 57. CVE-2026-140888｜HCL Software / Digital Experience
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T15:18:11.340)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T15:18:11.340 / 2026-12-28T19:18:12.907
- **官方描述（原文）**：Insufficient encryption controls in HCL Digital Experience Compose could enable user impersonation, including of administrators, under specific conditions.

### 58. CVE-2026-161177｜jo-duchan / tapflow
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T18:19:53.670)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 4.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T18:19:53.670 / 2026-12-28T18:19:53.670
- **官方描述（原文）**：Tapflow is a self-hosted platform for streaming iOS and Android simulators. Prior to 0.33.0, handleUploadRecording permits any signed-in relay user, including the Viewer role, to use POST /api/v1/recordings/upload to send recordings without a file-size limit, while pipeUpload() writes the streams without reserving free space in <TAPFLOW_DATA_DIR>/recordings. In the default deployment, where the recordings directory and tapflow.db share a volume, repeated uploads can exhaust that volume and cause database and upload writes to fail until storage is freed, although reads and existing sessions remain available. This issue is fixed in version 0.33.0.

### 59. CVE-2026-160962｜LiveHelperChat / livehelperchat
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:25:14.043)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:25:14.043 / 2026-12-28T18:19:51.903
- **官方描述（原文）**：LiveHelperChat before 5.09v contains an authorization bypass vulnerability in lhc_web/modules/lhrestapi/surveychat.php that allows authenticated REST API users to access other departments' chat surveys. Attackers with the survey permission can iterate sequential chat_id values to read, overwrite, or delete survey responses because hasAccessToRead() and hasAccessToWrite() are never checked.

### 60. CVE-2026-160961｜LiveHelperChat / livehelperchat
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:25:13.840)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:25:13.840 / 2026-12-28T21:18:26.273
- **官方描述（原文）**：LiveHelperChat before 5.09v contains an authorization bypass vulnerability in translatevisitormessage.php that allows authenticated operators to modify messages in unauthorized chats via the msg_id parameter. Attackers with translation permission and access to one chat can supply a foreign msg_id to append translations to and alter stored messages in other departments' chats.

### 61. CVE-2026-160959｜hydropix / TranslateBooksWithLLMs
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:25:13.310)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:25:13.310 / 2026-12-28T18:19:51.743
- **官方描述（原文）**：TranslateBooksWithLLMs before 1.8.3 contains a server-side request forgery vulnerability in the /api/models route that allows network attackers to make the server fetch internal hosts via the api_endpoint parameter. Attackers can read the API token from the unauthenticated index page, then target loopback or private services and read response fragments returned in error messages and model-list fields.

### 62. CVE-2026-160958｜measure-sh / measure
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:25:13.050)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:25:13.050 / 2026-12-28T21:18:26.100
- **官方描述（原文）**：Measure before 0.16.0 contains a mass assignment vulnerability in the CreateApp handler that allows authenticated users to create apps in other teams by supplying a team_id in the request body. Attackers who own any team can POST to /teams/:id/apps with a victim team_id to obtain a working API key, injecting events and builds into the victim team and consuming its quota.

### 63. CVE-2026-160950｜DRYTRIX / TimeTracker
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:25:10.917)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:25:10.917 / 2026-12-28T18:19:51.263
- **官方描述（原文）**：DRYTRIX TimeTracker 4.0.0 before 5.25.1 contains a missing authorization vulnerability in get_deal_contacts() that allows low-privileged users to read client contacts without ownership checks. Attackers can create a deal with any client_id, then request its contacts endpoint to obtain names, emails, phone numbers, addresses and notes.

### 64. CVE-2026-160944｜jhuckaby / Cronicle
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:25:09.210)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:25:09.210 / 2026-12-28T18:19:50.953
- **官方描述（原文）**：Cronicle through 0.9.150 contains an incorrect authorization vulnerability in api_get_history() in lib/api/event.js that checks only category privileges and never calls hasGroupPrivilege(). Authenticated users or API keys restricted with grp_limit can call the get_history API to read hostnames, event titles, plugin titles and error text from denied server groups.

### 65. CVE-2026-160892｜PierreRambaud / gemirro
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:04.317)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:04.317 / 2026-12-28T17:25:07.270
- **官方描述（原文）**：gemirro 0.16.0 before 3.0.1 contains a stored cross-site scripting vulnerability in views/gem.erb that renders gem homepage metadata into the author link href without scheme restriction or HTML escaping. Attackers can publish a gem with a javascript: homepage on the upstream source to execute script in the mirror's origin when visitors click the author link.

### 66. CVE-2026-160879｜tomojitakasu / RTKLIB
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:01.730)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:01.730 / 2026-12-28T21:18:24.110
- **官方描述（原文）**：RTKLIB through 2.4.3 contains an out-of-bounds write vulnerability in decode_type1007() and decode_type1008() in src/rtcm3.c that uses unchecked 8-bit descriptor and serial number lengths. Attackers who inject crafted RTCM3 type 1007 or 1008 messages over NTRIP, TCP, or serial links can write up to 191 bytes past the 64-byte antdes and antsno fields, corrupting adjacent rtcm_t station metadata.

### 67. CVE-2026-160876｜StevenWeathers / thunderdome-planning-poker
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:01.093)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:01.093 / 2026-12-28T21:18:23.947
- **官方描述（原文）**：Thunderdome Planning Poker 2.28.0 before 5.36.0 contains an information exposure vulnerability in GetStories() and attachPreviousRounds() that ignores the hide_voter_identity setting, enforcing it only in the browser. Any game participant, including guests, can read votes from the voting_ended websocket event or GET /api/battles/{id} and map each vote and reason to voter names.

### 68. CVE-2026-160874｜mganss / HtmlSanitizer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:20:00.700)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:20:00.700 / 2026-12-28T18:19:49.833
- **官方描述（原文）**：HtmlSanitizer 11.0.88 before 11.0.112 omits random-item from the CssSubstitutionFunctions list, allowing attackers to bypass AllowedSchemes and FilterUrl checks via var() fallbacks. Attackers can embed disallowed URLs inside random-item() within style values such as image-set() to make browsers request them, disclosing viewer IP address, user agent and viewing time.

### 69. CVE-2026-160823｜krateng / maloja
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T16:19:48.830)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T16:19:48.830 / 2026-12-28T18:19:47.260
- **官方描述（原文）**：Maloja before 3.2.13 contains a weak pseudo-random number generator vulnerability in Audioscrobbler.generate_key() that allows unauthenticated attackers to predict session keys by recovering Mersenne Twister state. Attackers can collect artwork names returned by GET /image?artist_id=N redirects to predict the owner's next session key and submit forged scrobbles via track.scrobble.

### 70. CVE-2026-155835｜RsyncProject / rsync
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T20:19:15.637)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T20:19:15.637 / 2026-12-28T21:18:08.857
- **官方描述（原文）**：Rsync 3.1.0 before 3.2.9 and 3.3.0 before 3.5.3 contain an incorrect authorization vulnerability in the daemon's auth users rules, where @group rules are evaluated against the groups of the account resolved from the authenticated user's UID rather than the authenticated account itself. Authenticated attackers whose account shares a UID with another account can gain the access granted to the other account's groups or avoid deny and read-only rules applied to their own group.

### 71. CVE-2026-155482｜elixir-mint / mint
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:24:33.960)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:24:33.960 / 2026-12-28T19:18:16.257
- **官方描述（原文）**：Allocation of Resources Without Limits or Throttling vulnerability in elixir-mint mint allows a malicious HTTP server to consume CPU on the client host and cause a denial of service. Mint.HTTP1 and Mint.HTTP2 parse the content-length response header into an integer with no limit on the number of digits, so a value can have as many digits as fit in the header list limit, about 262,000 at the default. In HTTP/1 the client subtracts the size of every received body fragment from that value, which allocates and copies an integer of about 104 KB for each fragment, so a server that sends the body one byte per TCP segment makes each byte cost that copy. Parsing the value is also superlinear in its length, and a server can repeat it without a body: in HTTP/1 with 1xx informational responses on one request, and in HTTP/2 with pushed responses and PUSH_PROMISE frames. With max_header_list_size: :infinity, a value above the 1,262,611 decimal digits that Erlang/OTP converts raises SystemLimitError in the calling process. This issue affects mint: from 0.1.0 before 1.12.2.

### 72. CVE-2026-153957｜Wireshark Foundation / Wireshark
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T09:18:02.570)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.5 (MEDIUM)
- **EPSS**：0.00303 / percentile=0.2411
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T09:18:02.570 / 2026-12-28T20:19:15.127
- **官方描述（原文）**：The Capture File Properties dialog in 5.0.0 and 4.6.0 to 4.6.10 could leak NTLM credentials on Windows

### 73. CVE-2026-152845｜Wireshark Foundation / Wireshark
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T09:18:02.410)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.5 (MEDIUM)
- **EPSS**：0.00253 / percentile=0.17239
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T09:18:02.410 / 2026-12-28T20:19:14.940
- **官方描述（原文）**：XMPP protocol dissector memory leak in 5.0.0 and 4.6.0 to 4.6.10 allows denial of service

### 74. CVE-2026-152844｜Wireshark Foundation / Wireshark
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T09:18:02.253)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.5 (MEDIUM)
- **EPSS**：0.00253 / percentile=0.17239
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T09:18:02.253 / 2026-12-28T20:19:14.790
- **官方描述（原文）**：TCPCL protocol dissector crash in 5.0.0 and 4.6.0 to 4.6.10 allows denial of service

### 75. CVE-2026-151200｜ruslandoga / mua
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T17:24:30.720)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T17:24:30.720 / 2026-12-28T19:18:14.833
- **官方描述（原文）**：Improper Neutralization of CRLF Sequences ('CRLF Injection') vulnerability in ruslandoga mua allows SMTP command injection via the envelope sender and recipient addresses. Mua.mail_from/3 and Mua.rcpt_to/3 write the address into the MAIL FROM: and RCPT TO: commands without a check for \r or \n. An application that passes an attacker-controlled address to these functions or to Mua.easy_send/5 lets the attacker append SMTP commands to the session with the mail server, such as an additional RCPT TO: recipient. This issue affects mua: from 0.1.0 before 0.2.7.

### 76. CVE-2026-160040｜jamebal / jmal-cloud-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-28T09:18:04.150)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.0051 / percentile=0.44846
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-28T09:18:04.150 / 2026-12-28T13:18:12.520
- **官方描述（原文）**：A vulnerability was detected in jamebal jmal-cloud-server up to 2.16.10. This affects an unknown function of the file /api/upload of the component Multipart Upload. Performing a manipulation of the argument relativePath results in denial of service. It is possible to initiate the attack remotely. The exploit is now public and may be used. Upgrading to version 2.16.11 mitigates this issue. The patch is named b7aa8eb844867d51ccd242aa1cf4fc5c743ac686. It is advisable to upgrade the affected component. The vendor was contacted early, responded in a very professional manner and quickly released a fixed version of the affected product.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-152654｜SonicWall / SMA1000 Appliances
- **Title**：SonicWall SMA1000 Appliances Authentication Bypass Using an Alternate Path or Channel Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01991 / percentile=0.81857
- **CISA KEV**：listed=true / date_added=2026-12-28 / due_date=2026-12-31
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：SonicWall SMA1000 Appliances contain an authentication bypass using an alternate path or channel in the management console REST API vulnerability. A remote unauthenticated attacker with access to the management interface can read appliance configuration and modify security-relevant settings; when SSH is reachable, exploitation may enable takeover of the underlying operating system.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-139968｜Six Apart / Movable Type
- **Title**：Six Apart Movable Type Code Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02231 / percentile=0.83826
- **CISA KEV**：listed=true / date_added=2026-12-28 / due_date=2026-12-31
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Six Apart Movable Type contains a code injection vulnerability that may allow a remote unauthenticated attacker to execute arbitrary Perl code.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-155261｜Rocket Software / Rocket Terminal Emulator
- **Title**：Rocket Software Rocket Terminal Emulator Missing Authentication for Critical Function Vulnerability
- **Risk**：P1 / score 89；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00584 / percentile=0.49252
- **CISA KEV**：listed=true / date_added=2026-12-28 / due_date=2026-12-31
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Rocket Software Rocket Terminal Emulator Web Edition (RTE Web) contains a missing authentication for critical function vulnerability that could allow a remote, unauthenticated attacker to use the vulnerable application as a proxy to establish TCP connections via WebSocket to any address accessible by the application, including otherwise unreachable networks and hosts.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-160415 | P3 / 43 | volumio / Volumio | v4.0 9.3 (CRITICAL) | 0.05458 / percentile=0.93182 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-161180 | P3 / 38 | marcpope / borgbackupserver | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160897 | P3 / 38 | authorizerdev / authorizer | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160850 | P3 / 38 | gggeek / phpxmlrpc | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-159327 | WATCH / 12 | pandora-analysis / pandora | v4.0 7.8 (HIGH) | 0.00718 / percentile=0.55538 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-161201 | WATCH / 30 | smallvec / smallvec | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-161190 | WATCH / 30 | arangodb / python-arango | v3.1 8.8 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-161176 | WATCH / 30 | jo-duchan / tapflow | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160949 | WATCH / 30 | DRYTRIX / TimeTracker | v4.0 7.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160946 | WATCH / 30 | msgpack / msgpack-java | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160898 | WATCH / 30 | teableio / teable | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160889 | WATCH / 30 | wangwanjie / gately | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160883 | WATCH / 30 | Taskosaur / Taskosaur | v4.0 7.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160882 | WATCH / 30 | m3ue / m3u-editor | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160877 | WATCH / 30 | xddxdd / bird-lg-go | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160847 | WATCH / 30 | NASA / CryptoLib | v4.0 8.8 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160846 | WATCH / 30 | CellProfiler / CellProfiler | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160840 | WATCH / 30 | nemerald-voip / FS PBX | v4.0 7.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-160838 | WATCH / 30 | madong-code / madong-admin-saas | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-161356 | WATCH / 28 | DRYTRIX / TimeTracker | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-161355 | WATCH / 28 | chrisbenincasa / tunarr | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-161347 | WATCH / 28 | cdevroe / unmark | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-161281 | WATCH / 28 | arangodb / arangodb | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-161273 | WATCH / 28 | arangodb / arangodb | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-161269 | WATCH / 28 | arangodb / arangodb | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-161268 | WATCH / 28 | arangodb / arangodb | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-161262 | WATCH / 28 | arangodb / arangodb | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：27。
- EPSS 未確認：25；Exploitation status 未確認：8。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-29T07:49:10.435042+00:00`；Delta generated at：`2026-12-29T07:49:10.435042+00:00`。

---

## 可驗證資料來源

- **CVE-2026-152654** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152654) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152654) · [Vendor / Advisory (psirt.global.sonicwall.com)](https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-139968** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139968) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139968) · [Vendor / Advisory (sixapart.jp)](https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html) · [Vendor / Advisory (movabletype.org)](https://movabletype.org/news/2026/12/mt-933-released.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-155261** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155261) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-155261) · [Vendor / Advisory (community.rocketsoftware.com)](https://community.rocketsoftware.com/rocket-host-access-24/rocket-te-web-rte-web-and-rocket-web-deployment-manager-wdm-security-vulnerability-36712) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-160415** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160415) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-160415)
- **CVE-2026-159327** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159327) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-159327)
- **CVE-2026-161180** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161180)
- **CVE-2026-160897** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160897)
- **CVE-2026-160850** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160850)
- **CVE-2026-161201** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161201)
- **CVE-2026-161190** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161190)
- **CVE-2026-161176** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161176)
- **CVE-2026-160949** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160949)
- **CVE-2026-160946** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160946)
- **CVE-2026-160898** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160898)
- **CVE-2026-160889** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160889)
- **CVE-2026-160883** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160883)
- **CVE-2026-160882** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160882)
- **CVE-2026-160877** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160877)
- **CVE-2026-160847** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160847)
- **CVE-2026-160846** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160846)
- **CVE-2026-160840** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160840)
- **CVE-2026-160838** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160838)
- **CVE-2026-161356** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161356)
- **CVE-2026-161355** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161355)
- **CVE-2026-161347** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161347)
- **CVE-2026-161281** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161281)
- **CVE-2026-161273** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161273)
- **CVE-2026-161269** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161269)
- **CVE-2026-161268** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161268)
- **CVE-2026-161262** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161262)
- **CVE-2026-161211** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161211)
- **CVE-2026-161178** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161178)
- **CVE-2026-160967** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160967)
- **CVE-2026-160954** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160954)
- **CVE-2026-160938** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160938)
- **CVE-2026-160913** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160913)
- **CVE-2026-160891** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160891)
- **CVE-2026-160890** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160890)
- **CVE-2026-160887** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160887)
- **CVE-2026-160873** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160873)
- **CVE-2026-160872** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160872)
- **CVE-2026-160861** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160861)
- **CVE-2026-160829** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160829)
- **CVE-2026-160826** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160826)
- **CVE-2026-160819** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160819)
- **CVE-2026-160778** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160778)
- **CVE-2026-160777** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160777)
- **CVE-2026-160620** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160620)
- **CVE-2026-160619** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160619)
- **CVE-2026-160357** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160357)
- **CVE-2026-157948** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157948)
- **CVE-2026-157923** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-157923)
- **CVE-2026-156984** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156984)
- **CVE-2026-149663** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149663)
- **CVE-2026-145722** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145722)
- **CVE-2026-140889** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140889)
- **CVE-2026-140888** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140888)
- **CVE-2026-161177** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161177)
- **CVE-2026-160962** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160962)
- **CVE-2026-160961** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160961)
- **CVE-2026-160959** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160959)
- **CVE-2026-160958** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160958)
- **CVE-2026-160950** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160950)
- **CVE-2026-160944** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160944)
- **CVE-2026-160892** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160892)
- **CVE-2026-160879** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160879)
- **CVE-2026-160876** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160876)
- **CVE-2026-160874** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160874)
- **CVE-2026-160823** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160823)
- **CVE-2026-155835** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155835)
- **CVE-2026-155482** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155482)
- **CVE-2026-153957** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153957) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-153957)
- **CVE-2026-152845** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152845) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152845)
- **CVE-2026-152844** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152844) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-152844)
- **CVE-2026-151200** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151200)
- **CVE-2026-160040** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160040) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-160040)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
