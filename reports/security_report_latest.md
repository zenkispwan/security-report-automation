# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**103** 筆符合目前門檻的重要變化；事件統計：NEW_CVE=100、NEW_KEV=6。
- Intelligence 候選：**30** 筆；P1 **6**、P2 **0**、P3 **3**、WATCH **21**。
- Baseline：state / generated_at=2026-12-09T12:11:15.848598+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-145717、CVE-2026-144435、CVE-2026-142748、CVE-2026-52910、CVE-2026-131530。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **103** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-145717｜F5 / BIG-IP APM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T15:56:16.117)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.04357 / percentile=0.91608
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-09T15:56:16.117 / 2026-12-10T12:33:47.393
- **官方描述（原文）**：F5 BIG-IP Access Policy Manager (APM) contains an improper neutralization of directives in dynamically evaluated code vulnerability when APM is provisioned and a Virtual Desktop Infrastructure (VDI) profile is configured. An unauthenticated remote attacker can send crafted requests that cause the Traffic Management Microkernel (TMM) to execute attacker-supplied code.

### 2. CVE-2026-144435｜F5 / AI Guardrails and Red Team
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T15:56:15.900)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.0249 / percentile=0.85346
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-23
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-09T15:56:15.900 / 2026-12-10T05:19:50.920
- **官方描述（原文）**：F5 AI Guardrails and F5 AI Red Team contains a server-side request forgery vulnerability. When configured with the non-default CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL setting enabled, an authenticated attacker with high-level administrative access may cause the affected system to send HTTP requests to services on the local network.

### 3. CVE-2026-142748｜Microsoft / .NET Framework
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.99064 / percentile=0.99933
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-08T18:23:30.160 / 2026-12-10T05:19:50.167
- **官方描述（原文）**：Microsoft .NET Framework contains a code injection vulnerability in the ASP.NET dynamic compilation pipeline that allows an unauthenticated attacker to execute arbitrary code via a specially crafted HTTP request path processed by an affected application.

### 4. CVE-2026-52910｜Linux / Kernel
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.8 (HIGH)
- **EPSS**：0.00407 / percentile=0.37046
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-06-19T15:16:35.487 / 2026-12-10T05:20:10.040
- **官方描述（原文）**：Linux Kernel contains a race condition in the BPF reuseport mechanism due to improper synchronization when a cBPF program is detached while existing readers may still access it. This condition can result in use-after-free and memory corruption. An attacker with local access may exploit the vulnerability to escalate privileges and potentially obtain root-level execution.

### 5. CVE-2026-131530｜Cisco / Secure Email Gateway
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:23:35.390)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：0.02379 / percentile=0.84616
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-09T20:23:35.390 / 2026-12-10T05:19:34.913
- **官方描述（原文）**：Cisco AsyncOS Software for Cisco Secure Email Gateway contains an improper neutralization of directives in dynamically evaluated code vulnerability in the Anti-Spam engine's email-header parsing logic. An unauthenticated remote attacker can send a crafted email containing arbitrary code in certain SMTP headers, which may result in root-level command execution on the underlying operating system.

### 6. CVE-2026-23871｜Meta Platforms / WhatsApp
- **Delta event**：NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 85；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 3.5 (LOW)
- **EPSS**：0.01474 / percentile=0.74997
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-23
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-20T17:18:25.933 / 2026-12-10T12:33:39.243
- **官方描述（原文）**：Meta Platforms WhatsApp contains an improper input validation that could have caused a target's device to reveal its IP information to an attacker if an attacker sent media from an attacker-controlled URL when a crafted Click to WhatsApp ad-reply message was rendered and displayed in a message thread.

### 7. CVE-2026-149073｜mikebrady / shairport-sync
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:56.307)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01043 / percentile=0.65527
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:56.307 / 2026-12-09T21:41:46.010
- **官方描述（原文）**：Shairport Sync before 5.8 with AirPlay 2 support contains a use-after-free vulnerability in handle_setup_2() in rtsp.c that allows unauthenticated attackers to orphan receiver threads. Attackers can send the streams SETUP twice, close the connection, then send a datagram to the first data port, causing reads from freed memory and CPU exhaustion.

### 8. CVE-2026-149029｜Coffee Stain Studios / Goat Simulator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:53.570)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00497 / percentile=0.44295
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:53.570 / 2026-12-09T21:41:45.163
- **官方描述（原文）**：Goat Simulator through build 1629888 on Windows contains an exposed dangerous method vulnerability that allows Steam Workshop mods to escape the UnrealScript sandbox. Attackers can publish a malicious mod that passes a file URL for a bundled batch file to Engine.LaunchURL(), executing code with the player's privileges.

### 9. CVE-2026-147792｜OpenL Tablets / OpenL Studio
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T15:18:44.053)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02201 / percentile=0.83333
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T15:18:44.053 / 2026-12-09T15:18:44.053
- **官方描述（原文）**：OpenL Studio from 5.26.0 before 7.0.0 contains a code injection vulnerability in the anonymous Excel comparison endpoint that allows unauthenticated remote attackers to execute arbitrary code by uploading a crafted workbook to POST /web/public/compare/xls. To build the comparison, XlsDiff2 runs the OpenL XlsBinder over each uploaded workbook, which evaluates Constants table cell values as Java expressions, and /web/public/** is served with authentication disabled, so attackers can run operating system commands as the OpenL service account.

### 10. CVE-2026-96630｜adminneo-org / adminneo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T21:41:54.000)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.2 (HIGH)
- **EPSS**：0.01573 / percentile=0.76535
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T21:41:54.000 / 2026-12-09T22:18:00.260
- **官方描述（原文）**：AdminNeo is a full-featured database management tool written in PHP. Prior to 5.5.1, the SQLite command filter in admin/sql.inc.php blocks ATTACH statements but omits the equivalent VACUUM INTO statement. An authenticated SQLite user can use VACUUM INTO to write a database containing attacker-controlled content to an arbitrary path and extension, including a PHP file under a web-accessible directory, resulting in server-side code execution. This issue is fixed in version 5.5.1.

### 11. CVE-2026-84468｜PicPeak / picpeak
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:30:48.227)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：0.01059 / percentile=0.65974
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:30:48.227 / 2026-12-09T21:41:51.770
- **官方描述（原文）**：PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.45.2 and 3.90.1-beta.0, the legacy /api/events router in backend/src/routes/events.js, mounted by backend/server.js, applies only adminAuth and omits the requirePermission and requireEventOwnership checks used by /api/admin/events. On multi-user instances, any authenticated staff role, including a read-only viewer or an editor who owns no galleries, can enumerate every gallery's password_hash, share_token, and client name and email. PUT /api/events/:id can reset another owner's gallery password, alter customer details and settings, and take over access to private photographs; DELETE /api/events/:id can deactivate another owner's gallery. The bypass defeats both role permissions and per-photographer isolation, enabling data disclosure, unauthorized modification, and loss of gallery availability without super_admin privileges. This issue is fixed in versions 3.45.2 and 3.90.1-beta.0.

### 12. CVE-2026-84453｜PicPeak / picpeak
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:30:47.527)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.01219 / percentile=0.69973
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:30:47.527 / 2026-12-09T21:41:51.653
- **官方描述（原文）**：PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.45.1 and 3.89.0-beta.0, an administrator with photos.upload permission can supply an unsanitized filename to POST /api/admin/photos/:eventId/chunked-upload/init in backend/src/routes/adminPhotos.js. The initializeUpload() function in backend/src/services/chunkedUploadService.js stores req.body.filename without sanitization. When POST /api/admin/photos/:eventId/chunked-upload/:uploadId/complete invokes completeUpload(), path.join(tempDir, uploadMeta.filename) permits traversal outside the temporary merge directory. Attacker-controlled upload contents can overwrite files writable by the application, including public logos or the .env configuration file, with credential exposure on restart or code execution possible in source deployments when route files are overwritten. This issue is fixed in versions 3.45.1 and 3.89.0-beta.0.

### 13. CVE-2026-82400｜opena2a-org / agent-identity-management
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:29:34.393)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：0.008 / percentile=0.58188
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:29:34.393 / 2026-12-09T21:41:51.133
- **官方描述（原文）**：OpenA2A AIM provides cryptographic identity, capability authorization, and audit trails for AI agents. From 1.0.0 to before 1.0.3, the verifyDelegation and verifyDelegationChain functions in the @opena2a/aim-sdk npm package checked a delegation's Ed25519 signature, delegator identity binding, and scope narrowing. They did not evaluate the signed createdAt and expiresAt validity window. As a result, expired delegations still verified as valid, and a chain could validate a child delegation after the parent delegation had expired. An actor holding a previously legitimate but expired delegation could keep passing verification indefinitely in applications that use these functions to authorize agent-to-agent actions. This issue is fixed in version 1.0.3.

### 14. CVE-2026-81191｜micronaut-projects / micronaut-grpc
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:29:25.803)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：0.01587 / percentile=0.76721
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:29:25.803 / 2026-12-09T21:41:50.980
- **官方描述（原文）**：Micronaut gRPC provides integration between Micronaut and gRPC. From 4.11.0 to before 4.13.0 and 5.0.1, the JSON-to-gRPC proxy in the protobuff-json-support module collects server-streaming responses in memory without any limit on message count or size before returning the HTTP response. GrpcProxyController exposes POST /{serviceName}/{methodName} under the configurable grpc-json path and forwards the caller-selected service, method, and JSON body to GrpcProxyService. GrpcProxyService appends every streamed message to a list, converts each message to a second list of JSON strings, and joins them into one JSON array. The proxy path performs no authentication, authorization, or quota checks before these allocations. A remote unauthenticated attacker who can reach an exposed proxy and invoke a method that emits many or large streaming messages can exhaust the JVM heap and cause a denial of service. This issue is fixed in versions 4.13.0 and 5.0.1.

### 15. CVE-2026-79757｜PKU-YuanGroup / OpenAI4S
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T16:16:51.117)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.3 (HIGH)
- **EPSS**：0.00421 / percentile=0.38372
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T16:16:51.117 / 2026-12-09T22:17:59.643
- **官方描述（原文）**：OpenAI4S is a pure-standard-library hybrid Code-as-Action scientific research agent. Prior to 0.1.0, the OpenAI4S daemon listens on 127.0.0.1:8760 by default, disables token authentication when running in loopback mode, and protects mutating endpoints only by comparing the Origin netloc with the raw Host header. An attacker who controls a DNS rebinding domain can exploit the issue when the victim visits an attacker-controlled web page while the daemon is running: the browser sends matching attacker-domain Origin and Host values over a connection rebound to 127.0.0.1, passes that comparison, and reaches POST /api/compute/jobs without credentials. The endpoint forwards the attacker-controlled command field to subprocess.Popen with bash -lc, allowing arbitrary operating-system commands to run with the daemon user's privileges and affecting the confidentiality, integrity, and availability of accessible data. This issue is fixed in version 0.1.0.

### 16. CVE-2026-77513｜Taskosaur / Taskosaur
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:29:12.687)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:29:12.687 / 2026-12-09T22:17:59.290
- **官方描述（原文）**：Taskosaur is an open source project management platform with conversational AI for task execution in-app. Prior to 0.1.1, POST /api/invitations in backend/src/modules/invitations/invitations.controller.ts and createInvitation in backend/src/modules/invitations/invitations.service.ts do not authorize the inviter's membership or administrative role in the target organizationId, workspaceId, or projectId. The controller relies on JwtAuthGuard without RolesGuard, and backend/src/modules/invitations/dto/create-invitation.dto.ts accepts role as an uncapped string. Any authenticated low-privilege user who knows a target scope UUID can invite the same account's email address with OWNER privileges and accept through PATCH /:token/accept. The acceptInvitation method applies the requested role and invokes OrganizationMembersService.create without requestUserId, bypassing its permission checks; inviting the attacker's own email satisfies the email-match check. When the invitee is already an organization member, addExistingOrgMemberDirectly instead creates the requested workspace or project membership synchronously, also without authorizing the inviter. Invitation creation requires NODE_ENV=development or SMTP configured with SMTP_HOST, SMTP_USER, and SMTP_PASS through database settings or the environment. No victim interaction is needed, and the resulting OWNER membership permits cross-tenant access to data, role changes, and member removal. This issue is fixed in version 0.1.1.

### 17. CVE-2026-77510｜Taskosaur / Taskosaur
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:29:12.230)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:29:12.230 / 2026-12-09T20:29:12.230
- **官方描述（原文）**：Taskosaur is an open source project management platform with conversational AI for task execution in-app. Prior to 0.1.1, workflow operations in backend/src/modules/workflows/workflows.controller.ts and backend/src/modules/workflows/workflows.service.ts rely on JwtAuthGuard for authentication but omit RolesGuard and organization-membership checks. Any authenticated user, including a self-registered account without membership in the target organization, can select another tenant using organizationId, a workflow identifier, or an organization slug to list workflows and statuses, read a workflow or default workflow, create, modify, set a default, or delete workflows. The organizationId and isDefault fields in backend/src/modules/workflows/dto/create-workflow.dto.ts allow creation to replace the target organization's default workflow. The PATCH /api/workflows/:id/set-default endpoint also trusts a body-supplied userId instead of the authenticated identity, enabling forged audit attribution. The flaws expose workflow and creator information and permit changes or deletion that corrupt or deny task-status management for the target tenant. This issue is fixed in version 0.1.1.

### 18. CVE-2026-63480｜l3montree-dev / devguard
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T16:16:49.657)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：0.01022 / percentile=0.64957
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T16:16:49.657 / 2026-12-09T20:25:56.320
- **官方描述（原文）**：DevGuard provides vulnerability management for the full software supply chain. Prior to version 1.8.0, the in-toto link upload endpoint accepts an attacker-controlled filename, stores it as models.InTotoLink.Filename without sanitization, and later uses it in services/intoto_service.go createDirWithLinkFiles to write the signed payload beneath a temporary directory. An authenticated project member can submit traversal components and a validly signed payload through POST /api/v1/organizations/{org}/projects/{project}/assets/{asset}/in-toto/. When supply-chain verification processes the stored link, either synchronously during creation when supplyChainOutputDigest is non-empty or through GET /api/v1/verify-supply-chain/, attacker-controlled bytes can be written to an arbitrary path writable by the DevGuard process. controllers/intoto_controller.go also places the stored filename into downloaded ZIP entries, creating a secondary Zip Slip risk for consumers. This issue is fixed in version 1.8.0.

### 19. CVE-2026-63013｜NationalSecurityAgency / skills-service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:25:55.680)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：0.0113 / percentile=0.67833
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:25:55.680 / 2026-12-09T22:17:59.107
- **官方描述（原文）**：SkillTree is a micro-learning gamification platform. Prior to 4.5.1, an authenticated user can gain object-level administrative privileges by creating an admin group through POST /app/admin-group-definitions/{id} and assigning another user's project, quiz or survey, or global badge to that group. The route guard for /admin/admin-group-definitions/** accepts the self-obtained ROLE_ADMIN_GROUP_OWNER authority, while addProjectToAdminGroup, addQuizToAdminGroup, and addGlobalBadgeToAdminGroup in service/src/main/java/skills/services/adminGroup/AdminGroupRoleService.groovy fail to require administration of the selected target. The corresponding POST /admin/admin-group-definitions/{id}/projects/{projectId}, POST /admin/admin-group-definitions/{id}/quizzes/{quizId}, and POST /admin/admin-group-definitions/{id}/badges/{badgeId} routes grant group members ROLE_PROJECT_ADMIN, ROLE_QUIZ_ADMIN, and ROLE_GLOBAL_BADGE_ADMIN respectively. Community restrictions do not supply the missing ownership checks. The resulting access permits reading and deleting target data, including quiz questions and correct answers and normally root-owned, instance-wide global badges. UserAuthService.shouldAddRole scopes the granted roles to the selected objects, so the vulnerability does not grant global root privileges or ROLE_SUPER_DUPER_USER. This issue is fixed in version 4.5.1.

### 20. CVE-2026-62980｜facelessuser / bracex
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:25:55.323)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:25:55.323 / 2026-12-09T20:25:55.323
- **官方描述（原文）**：Bracex is a Bash style brace expander for Python. Prior to 2.7, the literal-character parser in bracex/__init__.py builds a nested generator for every character, so a sufficiently long string containing no braces makes bracex.expand and bracex.iexpand recurse in proportion to input length. The same expansion behavior is reachable through the command-line interface. Applications passing attacker-controlled patterns, file names, configuration values or request fields to these entry points can suffer denial of service through RecursionError near the normal Python recursion limit. If the application raises the recursion limit, the nested generators can instead overflow the C stack and terminate the Python process with an uncatchable segmentation fault. The expansion limit, defaulting to 1000 and disabled with limit=0, does not bound literal-character depth because self.count is not incremented for that work. Confidentiality and integrity are not affected. This issue is fixed in 2.7.

### 21. CVE-2026-149094｜CodeLit / CourseLit
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:25:00.770)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.01124 / percentile=0.67678
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:25:00.770 / 2026-12-09T21:41:47.167
- **官方描述（原文）**：CourseLit 0.71.0 before 0.74.5 contains a path traversal vulnerability in the SCORM content route that allows enrolled users to read arbitrary files via unsanitized path segments. Attackers can supply '..' segments to /api/scorm/lesson/{lessonId}/content/ to read the environment file containing database URI, auth secrets, and other tenants' SCORM content.

### 22. CVE-2026-149091｜Kochava-Studios / witsy
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:59.993)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.01497 / percentile=0.75383
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:59.993 / 2026-12-09T21:41:47.010
- **官方描述（原文）**：Witsy through 3.5.2 contains a remote code execution vulnerability that allows attackers controlling model output to reach the preload API from rendered HTML artifacts. Attackers can use a malicious provider or indirect prompt injection to emit artifact HTML whose same-origin iframe script calls window.top api functions like interpreter.python, file.write, and mcp.editServer to execute code and read or write files.

### 23. CVE-2026-148940｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:51.093)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00571 / percentile=0.48772
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:51.093 / 2026-12-09T22:17:56.430
- **官方描述（原文）**：OpenEMR before 8.6.0 contains an authorization bypass vulnerability that allows authenticated users to access patients outside their assigned squads by setting the session patient through setpid() before authorization checks run. Attackers can request pages such as demographics.php or pnotes_full.php with set_pid, ignore the denial, then open pages like labdata.php to view restricted clinical data.

### 24. CVE-2026-148931｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:50.060)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.6 (HIGH)
- **EPSS**：0.00902 / percentile=0.61289
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:50.060 / 2026-12-09T22:17:56.263
- **官方描述（原文）**：OpenEMR before 8.6.0 contains an insecure direct object reference vulnerability in interface/forms/clinic_note/new.php that allows authenticated backend users to read and overwrite other patients' Clinic Notes by numeric ID. Attackers lacking Clinic Note write permission can supply another patient's note ID in the id parameter to modify signed and locked notes, bypassing patient ownership, form ACLs and the e-sign lock.

### 25. CVE-2026-148926｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:45.753)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.01284 / percentile=0.71419
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:45.753 / 2026-12-09T22:17:56.100
- **官方描述（原文）**：OpenEMR before 8.6.0 contains a privilege escalation vulnerability that allows non-superuser ACL administrators to gain superuser rights because adminacl_ajax.php omits the isGroupIncludeSuperuser() check. Attackers can add themselves to the Administrators group or assign the admin|super ACO to any group, and can tamper with document category aco_spec values to bypass document access controls.

### 26. CVE-2026-148922｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:44.450)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00753 / percentile=0.56681
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:44.450 / 2026-12-09T22:17:55.940
- **官方描述（原文）**：OpenEMR before 8.6.0 contains a server-side request forgery vulnerability in the FaxSMS RingCentral fetchTextMessage action that allows authenticated users to forward the RingCentral bearer token to arbitrary destinations. Attackers with the patients/demo module ACL can supply an absolute HTTP(S) uri parameter to leak the token, reach internal hosts, and read responses.

### 27. CVE-2026-148913｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:42.670)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.6 (HIGH)
- **EPSS**：0.0085 / percentile=0.59752
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:42.670 / 2026-12-09T22:17:55.623
- **官方描述（原文）**：OpenEMR before 8.6.0 contains an insecure direct object reference vulnerability that allows staff with amendment permission to access other patients' amendments by supplying arbitrary global amendment IDs. Attackers can request add_edit_amendments.php or print_amendments.php with foreign IDs to disclose amendment history, rewrite requests, change review status, and append history entries.

### 28. CVE-2026-148908｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:41.590)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00944 / percentile=0.62584
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:41.590 / 2026-12-09T22:17:55.443
- **官方描述（原文）**：OpenEMR before 8.6.0 contains a missing authorization vulnerability in portal/lib/doc_lib.php that allows any authenticated core user to create documents in arbitrary patient charts. Attackers can submit the chart handler with chosen cpid, catid, docid, and HTML content to store fabricated PDFs in medical records, bypassing portal, document-write, and squad restrictions.

### 29. CVE-2026-148903｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:40.553)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00868 / percentile=0.60292
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:40.553 / 2026-12-09T22:17:55.193
- **官方描述（原文）**：OpenEMR before 8.6.0 contains a missing authorization vulnerability in the Patient List Report that allows authenticated reporting users to view patients outside their authorized squads. Attackers with the patients/pat_rep ACL can POST date and provider criteria to patient_list.php to obtain restricted patients' names, IDs, addresses, and phone numbers.

### 30. CVE-2026-148889｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:37.380)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：0.00946 / percentile=0.62627
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:37.380 / 2026-12-09T21:41:44.107
- **官方描述（原文）**：OpenEMR before 8.6.0 contains a missing authorization vulnerability in custom/chart_tracker.php that allows authenticated users to bypass patient squad restrictions by supplying patient IDs directly. Attackers can submit form_newid or form_curpid requests to read restricted patients' name, DOB, SSN, and chart location, and forge check-in/check-out history.

### 31. CVE-2026-148879｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:35.727)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00777 / percentile=0.57458
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:35.727 / 2026-12-09T22:17:54.533
- **官方描述（原文）**：OpenEMR before 8.6.0 contains a missing authorization vulnerability in rules/patient_data.php and lists_touch.php that allows authenticated clinical users to write data without patient squad checks. Attackers with medical or issue write ACLs can submit requests for squad-restricted patients to create clinical-rule results or issue-list touch state, contaminating decision-support and issue history.

### 32. CVE-2026-148875｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:34.977)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00921 / percentile=0.61838
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:34.977 / 2026-12-09T22:17:54.377
- **官方描述（原文）**：OpenEMR before 8.6.0 contains a missing authorization vulnerability in the Patient Validation search module that allows authenticated users to view squad-restricted patients by bypassing object-level checks. Attackers with patients/demo access can query the patientvalidation endpoint by name, DOB, or public id to retrieve restricted patients' names, DOB, sex, and internal ids.

### 33. CVE-2026-148866｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:31.310)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00728 / percentile=0.558
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:31.310 / 2026-12-09T21:41:43.943
- **官方描述（原文）**：OpenEMR before 8.6.0 contains a missing authorization vulnerability in fax_dispatch.php that allows authenticated users to write documents to squad-restricted patients by supplying an arbitrary form_pid. Attackers can submit crafted dispatch requests that call createDocument() and addPnote() without patient_data.squad checks, inserting fabricated scanned documents and notes into restricted patient charts.

### 34. CVE-2026-148857｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:29.367)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00868 / percentile=0.60292
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:29.367 / 2026-12-09T21:41:43.627
- **官方描述（原文）**：OpenEMR before 8.6.0 contains a missing authorization vulnerability in multi_patients_finder_ajax.php and multi_patients_finder.php that lets authenticated low-privilege users access patient data. Attackers lacking the patients/demo ACL can enumerate the full roster via by-name or by-id searches, then retrieve each patient's SSN, DOB, and phone via patient-by-id.

### 35. CVE-2026-147497｜wazuh / wazuh
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:12.273)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：0.00431 / percentile=0.39176
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:12.273 / 2026-12-09T21:41:37.247
- **官方描述（原文）**：Wazuh Agent from 4.14.1 before 4.14.10 contains a symlink following vulnerability in wazuh-logcollector that allows local low-privileged users to read root-only files via glob-matched monitored log paths. Attackers can plant or swap a symlink in a monitored directory pointing at files like /etc/shadow, causing the root-run collector to forward their contents to the Wazuh manager.

### 36. CVE-2026-147492｜wazuh / wazuh
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:11.253)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00996 / percentile=0.64161
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:11.253 / 2026-12-09T21:41:37.090
- **官方描述（原文）**：Wazuh API from 4.14.0 before 4.14.10 contains an information disclosure vulnerability in the mask_sensitive_config decorator that allows authenticated read-only users to retrieve unmasked credentials because it redacts only authd.pass and cluster.key. Attackers holding only group:read can query manager, cluster, and group agent.conf configuration endpoints to obtain AWS, Azure, and GCP keys, integration API keys, hook URLs, and passwords.

### 37. CVE-2026-147488｜wazuh / wazuh
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:10.477)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.01134 / percentile=0.67891
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:10.477 / 2026-12-09T21:41:36.927
- **官方描述（原文）**：Wazuh Manager from 4.0.0 before 4.14.10 contains a memory leak vulnerability in parse_agent_update_msg() that allows enrolled agents to exhaust manager memory by sending repeated OS/version records. Attackers holding a valid agent key can send keepalives with many repeated uname lines to crash wazuh-remoted and interrupt event collection from all agents.

### 38. CVE-2026-130175｜grokability / snipe-it
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:23:34.937)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.5 (HIGH)
- **EPSS**：0.00878 / percentile=0.60595
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:23:34.937 / 2026-12-09T22:17:44.253
- **官方描述（原文）**：Snipe-IT is an IT asset/license management system. From 8.7.0 until 8.8.0, strict FMCS deployments with null_company_is_floater set to false allowed an authenticated actor with no company_user memberships to pass Company::isCurrentUserHasAccess() for another company's resources. An actor with the routine granular permissions needed for the report actions could then use ReportsController::currentUserCanAccessAcceptance(), allowing DELETE /reports/unaccepted_assets/{id}/delete to soft-delete another company's pending checkout acceptance and POST /reports/unaccepted_assets/sent_reminder to trigger reminder emails for another company's users. Lists remained company-scoped, so the unauthorized actions could occur without the target acceptance appearing in the normal user interface. This issue is fixed in version 8.8.0.

### 39. CVE-2026-95858｜CircleCI-Public / mcp-server-circleci
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T23:17:24.990)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.0034 / percentile=0.29324
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T23:17:24.990 / 2026-12-09T23:17:24.990
- **官方描述（原文）**：CircleCI MCP Server enables MCP-compatible clients to interact with CircleCI. From 0.16.1 until 0.19.2, the remote transport can run with REQUIRE_REQUEST_TOKEN=false while MCP_BIND_HOST selects a non-loopback interface, and its Host and Origin checks do not authenticate non-browser clients because those clients control the headers. A network-adjacent unauthenticated caller can invoke the /mcp tools with the server-held organization Personal API Token, including submitting arbitrary pipeline configuration, resulting in code execution in the organization CI environment with access to CI secrets and OIDC identity. This issue is fixed in version 0.19.2.

### 40. CVE-2026-95856｜CircleCI-Public / mcp-server-circleci
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T22:18:00.140)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：0.01169 / percentile=0.68779
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T22:18:00.140 / 2026-12-09T22:18:00.140
- **官方描述（原文）**：CircleCI MCP Server enables MCP-compatible clients to interact with CircleCI. Prior to 0.16.1, the run_evaluation_tests tool accepts promptFiles[].fileName as an unconstrained string and interpolates it without quoting into shell commands in a generated CircleCI pipeline configuration. In documented shared-token remote deployments, affected versions require no authentication when REQUIRE_REQUEST_TOKEN is unset, so an unauthenticated network caller can inject commands that execute in the CircleCI job under CIRCLE_TOKEN and can access context or environment secrets; authenticated callers can reach the same sink through other transports. This issue is fixed in version 0.16.1.

### 41. CVE-2026-95855｜CircleCI-Public / mcp-server-circleci
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T22:18:00.020)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.00389 / percentile=0.35135
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T22:18:00.020 / 2026-12-09T22:18:00.020
- **官方描述（原文）**：CircleCI MCP Server enables MCP-compatible clients to interact with CircleCI. Prior to 0.17.0, the local HTTP transport does not validate Host and Origin headers, allowing a malicious webpage to use DNS rebinding to reach a victim local MCP endpoint and invoke tools with the server-held CircleCI Personal Access Token after the victim visits the page. The attacker can run pipelines, rerun workflows, or initiate rollbacks with the victim token permissions. This issue is fixed in version 0.17.0.

### 42. CVE-2026-94303｜Janitza electronics / UMG 509-PRO
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T10:17:34.187)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00412 / percentile=0.37466
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T10:17:34.187 / 2026-12-10T10:17:34.187
- **官方描述（原文）**：The firmware update process checks a device-model identifier and an unkeyed MD5 checksum but does not verify a vendor signature. An unauthenticated remote attacker who can deliver an image through the update paths can modify the image and its checksum, causing the device to install and execute attacker-controlled firmware. The reported FTP and HTTP upload paths accept factory-default administrative credentials. In combination with CVE-2026-94302, unauthenticated configuration writes may permit firmware staging and installation without those credentials.

### 43. CVE-2026-94302｜Janitza electronics / UMG 509-PRO
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T10:17:33.997)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00746 / percentile=0.56449
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T10:17:33.997 / 2026-12-10T10:17:33.997
- **官方描述（原文）**：The device processes HTTP query parameters that write configuration variables before performing authentication and request routing. Unauthenticated clients can also write configuration through Modbus/TCP and RTU-over-TCP. An unauthenticated remote attacker can alter device and network settings, initiate firmware updates or trigger a device reset.

### 44. CVE-2026-94182｜PaperCut / PaperCut NG/MF
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T05:20:13.563)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00479 / percentile=0.43068
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T05:20:13.563 / 2026-12-10T05:20:13.563
- **官方描述（原文）**：A weak authentication vulnerability exists in PaperCut NG/MF’s XML-RPC system. Under some circumstances an attacker can obtain a valid token which may then be used to abuse restricted functionality.

### 45. CVE-2026-86402｜Forcepoint / NGFW Security Engine
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:31:38.223)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.01159 / percentile=0.68523
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:31:38.223 / 2026-12-09T20:31:38.223
- **官方描述（原文）**：An out-of-bounds write vulnerability in Forcepoint NGFW Security Engine allows an unauthenticated remote attacker to cause a denial of service or potentially execute arbitrary code by sending crafted network traffic through the engine. This issue affects Forcepoint NGFW Security Engine 6.10.0 before 6.10.22, 7.1.0 before 7.1.15, 7.3.0 before 7.3.5, 7.4.0 before 7.4.2, and 7.5.0 before 7.5.1. Not affected: * Engines running in Layer 2/IPS mode are not affected. * Security Management Center (SMC) is not affected.

### 46. CVE-2026-85099｜PaperCut / PaperCut NG/MF
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T05:20:11.437)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T05:20:11.437 / 2026-12-10T05:20:11.437
- **官方描述（原文）**：An authentication bypass vulnerability exists in PaperCut NG/MF multi-server synchronization components. Under specific multi-server configurations, an unauthenticated remote attacker with network access to both a Site Server and an Application Server can obtain internal server identifiers and impersonate a Site Server, leading to unauthorized access to database synchronization data.

### 47. CVE-2026-84454｜PicPeak / picpeak
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:30:47.707)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00788 / percentile=0.57826
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:30:47.707 / 2026-12-09T20:30:47.707
- **官方描述（原文）**：PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.45.1 and 3.89.0-beta.0, an authenticated administrator with backup.restore permission can restore a crafted .picpeak backup through /api/admin/picpeak/import to replace all administrator accounts. In backend/src/routes/adminBackup.js, the handler passes req.user.id as currentAdminId even though adminAuth supplies req.admin.id. The resulting undefined identifier prevents picpeakImportService from preserving the current operator through reinjectCurrentAdmin(), allowing the backup's admin_users table to replace legitimate accounts with attacker-controlled credentials. This permits elevation to super_admin, locks out legitimate administrators, and enables application data manipulation and deletion. This issue is fixed in versions 3.45.1 and 3.89.0-beta.0.

### 48. CVE-2026-83824｜inex / IXP-Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:30:12.033)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.01057 / percentile=0.65914
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:30:12.033 / 2026-12-09T20:30:12.033
- **官方描述（原文）**：IXP Manager is a full-stack web application for managing Internet Exchange Points. From 4.7.1 until 7.3.1, authenticated custom-email forms, including the Peering Manager subsystem, interpret PHP expressions supplied through the message field as executable template content. An authenticated superuser, or an authenticated customer user with access to Peering Manager, can cause server-side code execution as the PHP/web process user. The resulting application-environment compromise can disclose application secrets such as .env and database credentials, modify application data and write files accessible to the PHP/web process. Lateral movement depends on the server permissions available to that process. This issue is fixed in 7.3.1.

### 49. CVE-2026-83804｜magnussolution / magnusbilling7
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:30:11.620)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01518 / percentile=0.75712
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:30:11.620 / 2026-12-09T21:41:51.290
- **官方描述（原文）**：MagnusBilling is an open-source VoIP billing, routing, and management platform. In MagnusBilling 7 through 7.3.0 and later source builds, the call0800Web endpoint in Call0800WebController.php copies the request parameters number, user, callerid, and max_duration into a generated Asterisk call file without rejecting carriage return or line feed characters. Because Asterisk call files are line-oriented, an unauthenticated attacker who supplies a valid SIP account name can inject additional call-file directives and execute arbitrary commands on the server. No fixed version is available as of this review.

### 50. CVE-2026-77624｜akuity / kargo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:29:13.823)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00886 / percentile=0.60825
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:29:13.823 / 2026-12-09T20:29:13.927
- **官方描述（原文）**：Kargo manages and automates the promotion of software artifacts. From 0.1.0 until 1.9.10, 1.10.9, 1.11.12, and 1.12.0, the generic POST /v1beta1/resources and PUT /v1beta1/resources endpoints and legacy gRPC equivalents backing kargo create -f and kargo apply -f check only coarse resource-kind create or update permission, then write Kubernetes RBAC resources using the Kargo API server's broadly privileged credentials. Kubernetes escalation prevention consequently evaluates the server identity rather than the requester, and the dedicated Role-management checks introduced for GHSA-wp4p-hr79-q4g8 are not reached. An authenticated user with custom delegated RBAC-management rights can create or replace Role rules granting unavailable permissions, create or update a RoleBinding referring to a more powerful Role or ClusterRole, or create or update ServiceAccount OIDC claim annotations matching rbac.kargo.akuity.io/claim.* to map identities onto an already privileged account. The generic path does not require the resources to carry Kargo's manageable annotation. Project-scoped delegation permits Project-administrator access, including Secrets and credentials, but does not by itself grant cross-Project access. Exposed Git, container-registry or Helm-registry credentials can extend the impact to external systems. The same generic paths accept cluster-scoped ClusterRole and ClusterRoleBinding resources and claim mappings onto cluster-bound ServiceAccounts, allowing cluster-wide escalation only when cluster-scoped RBAC-management rights were granted outside Kargo; Kargo's role model never grants those rights. Default non-admin roles lack the required RBAC-management permissions and are unaffected. This issue is fixed in versions 1.9.10, 1.10.9, 1.11.12, and 1.12.0.

### 51. CVE-2026-77509｜Taskosaur / Taskosaur
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:29:12.063)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:29:12.063 / 2026-12-09T20:29:12.063
- **官方描述（原文）**：Taskosaur is an open source project management platform with conversational AI for task execution in-app. In 0.1.0 and earlier, Taskosaur applies authentication globally but does not consistently enforce tenant authorization. When the optional scope parameter is omitted, GET /time-entries, GET /organization-members, and GET /project-members return records from every organization, exposing other tenants' time-tracking data and member details, including emails, roles, and last-login metadata. GET /time-entries/:id performs no authorization check, and PATCH and DELETE /time-entries/:id authorize the request by comparing the entry owner against a caller-supplied requestUserId query parameter, so an attacker can modify or delete another organization's time entries using the owner ID exposed by the listing endpoints. Role restrictions on the task-status update and delete endpoints are not enforced, allowing any authenticated user to modify or delete other tenants' task statuses. This issue is fixed in version 0.1.1.

### 52. CVE-2026-77402｜spiral / framework
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T21:41:50.633)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T21:41:50.633 / 2026-12-09T21:41:50.633
- **官方描述（原文）**：Spiral Framework is a PHP framework. Prior to 3.13.1 and 3.17.1, the HTTP session component accepts an attacker-controlled sid cookie because Spiral\Session\Session::validID() compares the preg_match() result with !== false, accepting both a match and a non-match. Spiral\Session\Handler\FileHandler::getFilename() concatenates the chosen ID into a file path without containment. In the default HTTP stack, sid is passed through verbatim and excluded from cookie encryption, so an unauthenticated request can write serialized $_SESSION data and create missing parent directories outside runtime/session using path separators and parent-directory segments. The arbitrary file write does not require application cooperation. If an application stores attacker-influenced values in the session, part of the written contents is attacker-controlled; writing a .php file into a served directory or a location later included as PHP can then lead to remote code execution. Full attacker choice of session IDs also enables session fixation. This issue is fixed in 3.13.1 and 3.17.1.

### 53. CVE-2026-77039｜MBS / Single-A
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T12:17:24.843)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T12:17:24.843 / 2026-12-09T16:16:49.920
- **官方描述（原文）**：Because the web management interface sets session cookies without the Secure attribute, an unauthenticated remote attacker in a man-in-the-middle position can capture a session cookie from an unencrypted HTTP request and reuse it to hijack the authenticated session, resulting in full system compromise if the session belongs to an administrator.

### 54. CVE-2026-6894｜PaperCut / Print Deploy
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T05:20:10.690)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.00115 / percentile=0.01641
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T05:20:10.690 / 2026-12-10T05:20:10.690
- **官方描述（原文）**：An issue was identified in the update synchronization mechanism of the Print Deploy component of PaperCut NG/MF. The application’s update service automatically retrieves and processes update manifests from the management server to maintain software currency. The vulnerability exists because the service does not perform cryptographic signature verification on the update manifests or the resulting software packages. Although the service performs a basic integrity check via a checksum, it lacks a mechanism to verify the authenticity of the source. An attacker with the ability to intercept or redirect network traffic between the client and the server could provide a modified update manifest. This could allow the attacker to force the client to download and execute arbitrary code with elevated privileges. This issue affects Print Deploy installations on Windows, macOS, and Linux where the update component is active. It should be noted that the vulnerability mostly affects those who did not configure strict certificate validation as per the recommended configuration in the documentation.

### 55. CVE-2026-52881｜mantisbt / mantisbt
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:25:15.477)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.03219 / percentile=0.88759
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:25:15.477 / 2026-12-09T20:25:15.617
- **官方描述（原文）**：MantisBT is an open source bug tracker. Prior to 2.28.4, six reflected cross-site scripting injection points in admin/install.php include an unescaped printf output path that renders user-controlled parameters without HTML encoding. No authentication is required. Although the Content Security Policy script-src restriction blocks inline JavaScript, the policy lacks a form-action directive, so crafted installer responses can render credential-phishing forms, perform meta-based redirects, or manipulate the interface with attacker-controlled HTML and CSS. This issue is fixed in version 2.28.4.

### 56. CVE-2026-52847｜mantisbt / mantisbt
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:25:15.300)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01242 / percentile=0.7052
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:25:15.300 / 2026-12-09T22:17:58.743
- **官方描述（原文）**：MantisBT is an open source bug tracker. Prior to 2.28.4, six reflected cross-site scripting injection points in admin/install.php pass user-controlled parameters to print_test_result() without HTML encoding. No authentication is required. Although the Content Security Policy script-src restriction blocks inline JavaScript, the policy lacks a form-action directive, so crafted installer responses can render credential-phishing forms, perform meta-based redirects, or manipulate the interface with attacker-controlled HTML and CSS. This issue is fixed in version 2.28.4.

### 57. CVE-2026-149213｜webmin / webmin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T02:17:34.260)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00818 / percentile=0.58761
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T02:17:34.260 / 2026-12-10T02:17:34.430
- **官方描述（原文）**：Webmin before 2.680 and Usermin before 2.580 contain a CRLF injection vulnerability in validate_external_user in miniserv-lib.pl that allows unauthenticated remote attackers to log in as other users. Attackers can send HTTP Basic passwords containing newlines to desynchronize the shared extauth helper socket, then claim a queued OK reply as root to execute commands.

### 58. CVE-2026-149139｜AlchemyCMS / alchemy_cms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T23:17:19.517)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00584 / percentile=0.4947
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T23:17:19.517 / 2026-12-09T23:17:19.517
- **官方描述（原文）**：AlchemyCMS 8.4.0 before 8.4.8 contains a stored cross-site scripting vulnerability that allows Editor or Author users to inject markup through unescaped attachment and page names in admin select components. Attackers can store markup that executes when another admin opens a preselected select, such as a Link ingredient dialog, to perform admin actions as the victim.

### 59. CVE-2026-149138｜Fortinet / FortiAuthenticator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T22:17:57.980)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00683 / percentile=0.54136
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T22:17:57.980 / 2026-12-09T22:17:57.980
- **官方描述（原文）**：A weak password recovery mechanism for forgotten password vulnerability in Fortinet FortiAuthenticator 8.0.0 through 8.0.4, FortiAuthenticator 6.6.0 through 6.6.11 may allow an unauthenticated attacker to gain unauthorized access to user accounts.

### 60. CVE-2026-149137｜Fortinet / FortiAnalyzer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T22:17:57.750)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01031 / percentile=0.65189
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T22:17:57.750 / 2026-12-09T22:17:57.750
- **官方描述（原文）**：An improper limitation of a pathname to a restricted directory ('path traversal') vulnerability in Fortinet FortiAnalyzer 8.0.0 through 8.0.1, FortiAnalyzer 7.6.0 through 7.6.7, FortiAnalyzer 7.4.0 through 7.4.11, FortiAnalyzer 7.2.0 through 7.2.12, FortiAnalyzer Cloud 8.0.1, FortiAnalyzer Cloud 7.6.0 through 7.6.7, FortiAnalyzer Cloud 7.4.1 through 7.4.11, FortiAnalyzer Cloud 7.2.1 through 7.2.12, FortiManager 8.0.0 through 8.0.1, FortiManager 7.6.0 through 7.6.7, FortiManager 7.4.0 through 7.4.11, FortiManager 7.2.0 through 7.2.12, FortiManager Cloud 8.0.1, FortiManager Cloud 7.6.0 through 7.6.7, FortiManager Cloud 7.4.1 through 7.4.11, FortiManager Cloud 7.2.1 through 7.2.12 may allow an unauthenticated attacker to execute unauthorized code or commands via specially crafted packets

### 61. CVE-2026-149136｜Fortinet / FortiAnalyzer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T22:17:57.573)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00721 / percentile=0.5556
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T22:17:57.573 / 2026-12-09T22:17:57.573
- **官方描述（原文）**：An improper authentication vulnerability in Fortinet FortiAnalyzer 8.0.0, FortiAnalyzer 7.6.0 through 7.6.7, FortiAnalyzer 7.4.0 through 7.4.11, FortiAnalyzer 7.2.0 through 7.2.12, FortiManager 8.0.0, FortiManager 7.6.0 through 7.6.7, FortiManager 7.4.0 through 7.4.11, FortiManager 7.2.0 may allow an unauthenticated attacker to authenticate to the oftp port via crafted oftp requests.

### 62. CVE-2026-149132｜cheaper-inference / OmniRoute
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T22:17:56.793)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02525 / percentile=0.85569
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T22:17:56.793 / 2026-12-09T22:17:56.957
- **官方描述（原文）**：OmniRoute before v3.8.52 contains an OS command injection vulnerability in the ACP registry's tokenizeVersionCommand function, which allows attackers to bypass the version-probe argument restriction by using backslash-escaped sequences that fold multiple arguments into a single token. Attackers can submit a crafted versionCommand such as node\ -e\ require(...) to defeat the SAFE_VERSION_PROBE_ARG check and achieve remote command execution via execFileSync with shell:true on the server node.

### 63. CVE-2026-149030｜D-Link / DSL-224
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:53.777)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01208 / percentile=0.69702
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:53.777 / 2026-12-09T20:24:53.777
- **官方描述（原文）**：D-Link DSL-224 firmware 2.5.0 through 3.0.10 contains a stack-based buffer overflow in the /sbin/tr069 Connection Request Digest authentication handler on TCP port 8999. Unauthenticated attackers can send oversized nonce, nc, cnonce, or qop Authorization header fields to overflow a 200-byte stack buffer and execute code.

### 64. CVE-2026-148955｜D-Link / DIR-2150
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T01:17:37.587)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02466 / percentile=0.8519
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T01:17:37.587 / 2026-12-10T01:17:37.807
- **官方描述（原文）**：A security flaw has been discovered in D-Link DIR-2150 1.06B01. This affects the function wfaStaCliCommand of the file /sbin/wfa_dut. Performing a manipulation results in os command injection. The attack may be initiated remotely. The exploit has been released to the public and may be used for attacks.

### 65. CVE-2026-148947｜C-COM Satellite Systems Inc. / iNetVu 7715 Firmware
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:52.490)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:52.490 / 2026-12-09T20:24:52.490
- **官方描述（原文）**：C-COM Satellite Systems iNetVu 7715 Firmware before 9.11.1.1 contains an authentication bypass vulnerability that allows unauthenticated remote attackers to hijack administrator sessions because the web interface keeps one global session state. While an administrator is logged in, attackers reaching the management interface gain full administrative access without credentials, letting them change the admin password and command the antenna.

### 66. CVE-2026-148717｜xwiki / xwiki-platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T15:19:00.470)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01158 / percentile=0.6848
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T15:19:00.470 / 2026-12-09T15:19:00.470
- **官方描述（原文）**：XWiki Platform is a generic wiki platform. The Extension Repository Application is not bundled with XWiki Standard by default and must be installed manually: only instances where it is installed are affected. When the Extension Repository Application and the Extension Repository Server are installed on the instance, any guest user can perform remote code execution (RCE) with elevated rights. This vulnerability exists since XWiki 3.5M1. The vulnerability has been patched in XWiki 18.5.0RC1, 18.4.1, 17.10.10 and 16.10.18.

### 67. CVE-2026-147791｜OpenL Tablets / OpenL Studio
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T15:18:43.860)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.02034 / percentile=0.81954
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T15:18:43.860 / 2026-12-09T15:18:43.860
- **官方描述（原文）**：OpenL Studio before 7.0.0 contains an expression language injection vulnerability in TableEditorDispatcher that allows unauthenticated remote attackers to execute arbitrary code by sending a request to a path containing /tableEditor/ under /faces/pages/public/. The dispatcher matches any request URI containing /tableEditor/, concatenates the remaining path into a Jakarta EL method expression and evaluates it, and /faces/pages/public/** is served with authentication disabled, so attackers can invoke arbitrary Java methods and run operating system commands as the OpenL service account.

### 68. CVE-2026-147577｜Fortinet / FortiAnalyzer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T22:17:53.057)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00991 / percentile=0.64033
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T22:17:53.057 / 2026-12-09T22:17:53.057
- **官方描述（原文）**：An improper authentication vulnerability in Fortinet FortiAnalyzer 8.0.1 through 8.0.2, FortiAnalyzer 7.6.8, FortiAnalyzer Cloud 8.0.1 through 8.0.2, FortiAnalyzer Cloud 7.6.8, FortiManager 8.0.1 through 8.0.2, FortiManager 7.6.8, FortiManager Cloud 8.0.1 through 8.0.2, FortiManager Cloud 7.6.8 may allow an unauthenticated attacker to execute unauthorized code or commands via crafted HTTP or HTTPS requests.

### 69. CVE-2026-146629｜rnoakes3rd / Nav Menu Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T12:17:23.490)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01578 / percentile=0.76609
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T12:17:23.490 / 2026-12-09T21:41:35.387
- **官方描述（原文）**：The Nav Menu Manager plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 3.2.7.1 This is due to the `Noakes_Menu_Manager::shortcode()` handler forwarding all shortcode attributes except `walker` verbatim to `wp_nav_menu()` with no allowlist, allowing the attacker-controlled `fallback_cb` parameter to be dispatched via `call_user_func()` when a non-existent `theme_location` is supplied. This makes it possible for unauthenticated attackers to create a new administrator-level account by supplying `wp_insert_user` as the fallback callable alongside attacker-chosen `user_login`, `user_pass`, `user_email`, and `role=administrator` shortcode attributes. The shortcode payload is deliverable without authentication by reflecting the `[nmm_menu]` shortcode through the WordPress Search block's `?s` query parameter, as `do_shortcode()` processes widget block content via the `widget_block_content` filter and the plugin registers the shortcode unconditionally with no capability requirement. Successful exploitation causes the attacker's own account to receive the complete administrator role.

### 70. CVE-2026-144942｜addonsorg / PDF for Ninja Forms + Drag and Drop Template Builder
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T12:17:21.813)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.02368 / percentile=0.84545
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T12:17:21.813 / 2026-12-09T15:18:41.630
- **官方描述（原文）**：The PDF for Ninja Forms + Drag and Drop Template Builder plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 7.2.0 via deserialization of untrusted input supplied through Ninja Forms paragraph field values. The vulnerability exists because user-supplied form field values are copied verbatim into the mPDF rendering pipeline without stripping mPDF's internal OBJECT_IDENTIFIER byte sequence (`\xBB\xA4\xAC`), causing mPDF's `_getObjAttr()` function to call `unserialize()` on the attacker-controlled `objattr=` payload with no `allowed_classes` restriction, enabling arbitrary PHP object instantiation. The plugin ships a usable POP gadget chain — `simplehtmldom\HtmlNode::__toString()` → `outertext()` → `call_user_func_array()` → `Mpdf\Cache::clearOld()` — that makes it possible for unauthenticated attackers to delete arbitrary files on the server, including `wp-config.php`, which can facilitate remote code execution. The required display nonce is printed on any public page embedding the Ninja Form, the default auto-created "Ninja Form Default PDF" template renders `{all_fields_table}` with no special configuration needed, making this exploitable by any unauthenticated visitor against an out-of-the-box installation.

### 71. CVE-2026-144879｜Azul Payara / Payara Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T13:17:52.513)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T13:17:52.513 / 2026-12-10T13:17:52.513
- **官方描述（原文）**：A critical Remote Code Execution (RCE) vulnerability was identified in the server-side template rendering mechanism used by the gadget handler. The application processes .xml files and evaluates user-supplied values within a context where Expression Language (EL) “expressions” are processed without proper sanitization or escaping. By injecting expressions such as #{7*7}, the server returns 49, confirming server-side EL evaluation. This issue allows a remote attacker to fully compromise the underlying host, enabling capabilities as reading/modifying data, executing arbitrary commands, persistence, and lateral movement.

### 72. CVE-2026-144878｜Azul Payara / Payara Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T13:17:51.930)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T13:17:51.930 / 2026-12-10T13:17:51.930
- **官方描述（原文）**：An authenticated Remote Code Execution (RCE) vulnerability was identified in Administration Console. A user with access to the panel can send crafted requests that allow the execution of arbitrary operating system commands with the privileges of the application service user.

### 73. CVE-2026-144061｜Paul Ryan / Authorizer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T15:18:36.207)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00733 / percentile=0.55998
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T15:18:36.207 / 2026-12-09T16:16:45.357
- **官方描述（原文）**：Incorrect Privilege Assignment vulnerability in Paul Ryan Authorizer authorizer allows Privilege Escalation.This issue affects Authorizer: from n/a through 3.17.3.

### 74. CVE-2026-144060｜Pdfcrowd Dev Team / Save as PDF
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T15:18:35.990)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00938 / percentile=0.62414
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T15:18:35.990 / 2026-12-09T20:23:56.083
- **官方描述（原文）**：Unrestricted Upload of File with Dangerous Type vulnerability in Pdfcrowd Dev Team Save as PDF save-as-pdf-by-pdfcrowd allows Using Malicious Files.This issue affects Save as PDF: from n/a before 5.0.1.

### 75. CVE-2026-142540｜databasebackup / WP Database Backup – Unlimited Database & Files Backup by Backup for WP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T04:17:19.783)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.01061 / percentile=0.66016
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T04:17:19.783 / 2026-12-10T04:17:19.940
- **官方描述（原文）**：The WP Database Backup – Unlimited Database & Files Backup by Backup for WP plugin for WordPress is vulnerable to Arbitrary File Write leading to Remote Code Execution in all versions up to, and including, 7.16 via the migration upload/extract AJAX handlers ('wpdbbkp_upload_site_chunk' and 'wpdbbkp_extract_uploaded_site'). On a WordPress Multisite network these handlers authorize on the per-subsite 'manage_options' capability but write the extracted archive into the network-shared wp-content/themes directory, which should only be writable by a network Super Admin (is_super_admin()/manage_network). A subsite Administrator can overwrite shared theme/plugin PHP and execute arbitrary code as the web-server user against the entire network, including sites and data they have no authorization over. This requires a Multisite installation; on a single-site install an administrator writing files is intended behavior and not a vulnerability. Precondition lowering the entry point: on a network whose registration setting permits site creation ('blog' or 'all'), a primary-site Subscriber can self-register a subsite via wp-signup.php and automatically become its Administrator, satisfying the 'manage_options' check and reaching the same sink from a Subscriber account. On Multisite, core (map_meta_cap) denies subsite Administrators install_plugins/install_themes/edit_plugins/edit_themes and reserves these file-modifying capabilities for Super Admins, so this arbitrary file write grants code execution a subsite Administrator is specifically not authorized to have.

### 76. CVE-2026-142383｜Fortinet / FortiWeb
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T22:17:45.913)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.0166 / percentile=0.77749
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T22:17:45.913 / 2026-12-09T22:17:45.913
- **官方描述（原文）**：An improper limitation of a pathname to a restricted directory ('path traversal') vulnerability in Fortinet FortiWeb 8.0.2 through 8.0.5, FortiWeb 7.6.5 through 7.6.9, FortiWeb 7.4.10 through 7.4.12, FortiWeb 7.2.12 may allow a remote unauthenticated attacker to bypass the authentication and execute any requests as an administrator.

### 77. CVE-2026-142369｜bitcrowd / chromic_pdf
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T01:17:37.053)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00809 / percentile=0.58503
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T01:17:37.053 / 2026-12-10T01:17:37.053
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in ChromicPDF.Plug in bitcrowd chromic_pdf allows an unauthenticated remote attacker to execute code on the server via a crafted chromic_pdf_cookie request cookie. ChromicPDF.Plug.call/2 in lib/chromic_pdf/plug.ex decodes the cookie with Plug.Crypto.non_executable_binary_to_term/2 and only then verifies the signature of the token inside the decoded term. The decode step accepts maps that have a __struct__ key, so the client selects the struct that reaches Plug.Crypto.verify/4. With plug_crypto before 2.2.1, a struct in that position raises a FunctionClauseError, and the web server inspects the struct when it formats the error. A chain through Ecto.Query.DynamicExpr and DBConnection.Stream structs then calls a module, function and arguments taken from the cookie. This issue affects chromic_pdf: from 1.15.0 before 1.18.0.

### 78. CVE-2026-141960｜extensionsforjoomla.com / VikAppointments extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T10:17:30.917)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00401 / percentile=0.36347
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T10:17:30.917 / 2026-12-10T10:17:30.917
- **官方描述（原文）**：Joomla Extension - extensionsforjoomla.com - Unauthenticated SQL injection in rating filters in VikAppointments extension 1.0.0-1.7.9 - The front-end rating filters were not properly validated before being used in an SQL query, allowing unauthenticated SQL injection.

### 79. CVE-2026-141957｜extensionsforjoomla.com / VikAppointments extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T10:17:30.667)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：0.00465 / percentile=0.41953
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T10:17:30.667 / 2026-12-10T10:17:30.667
- **官方描述（原文）**：Joomla Extension - extensionsforjoomla.com - Unauthenticated unrestricted file upload in custom fields in VikAppointments extension 1.0.0-1.7.11 - The file upload custom field in the booking form and the order fields update task did not block dangerous file extensions, allowing unauthenticated users to upload executable files when the allowed extensions are configured permissively.

### 80. CVE-2026-141215｜joomunited.com / Dropfiles extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T10:17:30.430)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：0.00397 / percentile=0.35975
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T10:17:30.430 / 2026-12-10T10:17:30.430
- **官方描述（原文）**：Joomla Extension - joomunited.com - Unrestricted file upload in chunked upload handler in Dropfiles extension 1.0.0-6.5.15 - The chunked upload handler did not validate the file extension, allowing users with upload permission to upload files with dangerous types.

### 81. CVE-2026-141126｜Eclipse Foundation / Eclipse Hono
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T14:18:21.037)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T14:18:21.037 / 2026-12-10T14:18:21.037
- **官方描述（原文）**：In Eclipse Hono versions 2.0.0 through 2.7.0, the JDBC based Device Registry does not enforce authentication for its HTTP based Device Registry Management API even when authentication is required by configuration. The registry does not install an authentication handler for the management endpoint. A remote attacker with network access to the endpoint can invoke management operations without credentials, potentially reading, modifying, or deleting tenant, device registration, and credential data and disrupting device connectivity.

### 82. CVE-2026-137800｜Lenze / c430
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T11:17:52.120)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T11:17:52.120 / 2026-12-10T11:17:52.120
- **官方描述（原文）**：An unauthenticated remote attacker in a man-in-the-middle position is able to read and modify OPC UA PubSub communication between the affected devices.

### 83. CVE-2026-136772｜joomboost.com / JoomGrabber extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T10:17:28.237)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：0.00445 / percentile=0.40401
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T10:17:28.237 / 2026-12-10T10:17:28.237
- **官方描述（原文）**：Joomla Extension - joomboost.com - Unrestricted file upload via grabbed files in JoomGrabber extension 1.0.0-6.1.7 - Grabbed images, attachments, documents, email attachments and DOCman files were saved without restricting file extensions, image content and URL schemes, allowing files with dangerous types to be stored on the site.

### 84. CVE-2026-135499｜JSONPath-Plus / JSONPath
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T15:18:12.423)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01123 / percentile=0.6767
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T15:18:12.423 / 2026-12-09T22:17:45.410
- **官方描述（原文）**：JSONPath Plus (jsonpath-plus) before 11.0.1 contains a sandbox escape vulnerability in the default safe evaluator that allows attackers who can supply JSONPath expressions to execute arbitrary JavaScript in the embedding Node.js process. Attackers can use a nested filter expression to obtain the Object constructor, retrieve Function through a property descriptor, install it as the RegExp Symbol.match handler, and trigger it through native string matching to run arbitrary code with the privileges of the host process.

### 85. CVE-2026-133995｜LM Studio / LM Studio
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T22:17:45.030)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T22:17:45.030 / 2026-12-09T22:17:45.030
- **官方描述（原文）**：LM Studio MCP Tool Schema Code Injection Remote Code Execution Vulnerability. This vulnerability allows remote attackers to execute arbitrary code on affected installations of LM Studio. Authentication is not required to exploit this vulnerability. The specific flaw exists within the processing of MCP tool schemas. The issue results from the lack of proper validation of a user-supplied schema before using it to generate code. An attacker can leverage this vulnerability to execute code in the context of the service account. Was ZDI-CAN-31292.

### 86. CVE-2026-133994｜LM Studio / LM Studio
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T22:17:44.867)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T22:17:44.867 / 2026-12-09T22:17:44.867
- **官方描述（原文）**：LM Studio Plugin Sandbox Directory Traversal Arbitrary File Creation Vulnerability. This vulnerability allows remote attackers to create arbitrary files on affected installations of LM Studio. Authentication is required to exploit this vulnerability. The specific flaw exists within the plugin sandbox. The issue results from the lack of proper validation of a user-supplied path prior to using it in file operations. An attacker can leverage this vulnerability to execute arbitrary code in the context of the service account. Was ZDI-CAN-31436.

### 87. CVE-2026-133569｜NLnet Labs / Unbound
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T12:17:10.077)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00531 / percentile=0.46485
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T12:17:10.077 / 2026-12-09T12:17:10.167
- **官方描述（原文）**：In NLnet Labs Unbound, 1.22.0 up to and including version 1.26.2, during mesh query jostling, cleanup of a request belonging to one DNS-over-QUIC (DoQ) connection can perform a stream lookup through a different, currently executing connection. When the two connections use the same stream ID, Unbound can select and free the wrong connection's active stream. Subsequent processing writes through that stream's freed pointer enabling arbitrary code execution. This vulnerability needs Unbound to be compiled with DoQ support (``--with-libngtcp2``) and the ``quic-port`` to be configured for the listening interfaces.

### 88. CVE-2026-133557｜NLnet Labs / Unbound
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T12:17:09.863)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00531 / percentile=0.46486
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T12:17:09.863 / 2026-12-09T12:17:09.987
- **官方描述（原文）**：In NLnet Labs Unbound, 1.22.0 up to and including version 1.26.2, the DNS-over-QUIC (DoQ) client answer buffer is freed when Unbound acknowledges the buffer's content length. However, there are 2 extra bytes (2-byte length prefix) that Unbound does not account for resulting in freeing memory too early. The result is that the DoQ library still references the last 2 bytes that could use for retransmission. The retransmissions of freed/reused heap memory could be used to disclose heap contents and process/library addresses enabling arbitrary code execution. This vulnerability needs Unbound to be compiled with DoQ support (``--with-libngtcp2``) and the ``quic-port`` to be configured for the listening interfaces.

### 89. CVE-2026-131840｜properfraction / ProfilePress – Paid Membership, Online Courses (LMS), Ecommerce, User Registration & Login Form, User Profile & Restrict Content
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T05:19:35.590)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00662 / percentile=0.53265
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T05:19:35.590 / 2026-12-10T05:19:36.090
- **官方描述（原文）**：The ProfilePress – Paid Membership, Online Courses (LMS), Ecommerce, User Registration & Login Form, User Profile & Restrict Content plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 4.18.1. This is due to the plugin not properly verifying that a user is authorized to perform an action. This makes it possible for unauthenticated attackers to permanently delete every legacy WP User Avatar attachment site-wide, removing post rows, associated metadata, and the underlying files from disk. This is exploitable on any front-end URL that does not contain the profilepress-edit-profile shortcode, because the login redirect guard only fires on shortcode pages; a valid nonce for user_id=0 is freely obtainable by any unauthenticated visitor from a public ProfilePress registration form.

### 90. CVE-2026-130636｜laforgej / Infocob CRM Forms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T07:18:01.750)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01122 / percentile=0.67627
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T07:18:01.750 / 2026-12-10T07:18:01.990
- **官方描述（原文）**：The Infocob CRM Forms plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 2.7.0 via the persistOneFile function. This is due to missing file-type validation in the persistOneFile function, which copies every raw $_FILES entry without any field-name whitelist, extension check, or MIME-type validation, preserving the attacker-controlled file extension verbatim in the stored filename. This makes it possible for unauthenticated attackers to upload files that may be executable, which makes remote code execution possible. The plugin writes an Apache-specific .htaccess file blocking direct access to the upload directory, but this mitigation is ineffective on nginx, IIS, or Apache configured with AllowOverride None, leaving uploaded PHP files directly executable on those server configurations.

### 91. CVE-2026-129842｜Signum Teknoloji Tanıtım ve Eğitim / windesk.fm
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T09:17:34.917)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00404 / percentile=0.36702
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T09:17:34.917 / 2026-12-10T09:17:34.917
- **官方描述（原文）**：Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Signum Teknoloji Tanıtım ve Eğitim windesk.fm allows SQL Injection. This issue affects windesk.fm: from 2026-02-27 through 2026-12-01.

### 92. CVE-2026-129343｜Erlang / OTP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T15:18:10.383)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T15:18:10.383 / 2026-12-09T15:18:10.383
- **官方描述（原文）**：Improper Following of a Certificate's Chain of Trust vulnerability in Erlang OTP public_key (pubkey_cert module) allows a subordinate CA to issue certificates for names outside its nameConstraints, which path validation accepts. pubkey_cert:add_name_constraints/3 in lib/public_key/src/pubkey_cert.erl keeps one accumulated list of permitted subtrees for the chain. pubkey_cert:is_in_intersection/2 compares each permitted subtree of a subordinate CA only with the first accumulated subtree of the same name type. Later subtrees of that type stay permitted. When a CA permits several subtrees of one name type and a CA below it permits a subset, public_key:pkix_path_validation/3 can accept a leaf certificate for a name in one of the later subtrees, which the subordinate CA does not permit. This affects dNSName, uniformResourceIdentifier and rfc822Name constraints. The ssl application uses this function to verify TLS and DTLS peers. A TLS client also checks the hostname, so the attacker additionally needs a man-in-the-middle position. A server that verifies client certificates has no such check. This issue affects OTP from OTP 17.0 before OTP 27.3.4.21, OTP 28.5.0.10, and OTP 29.2, corresponding to public_key from 0.22 before 1.17.1.8, 1.20.3.8, and 1.21.10. Whether OTP before OTP 17.0, corresponding to public_key before 0.22, is affected is unknown.

### 93. CVE-2026-128875｜Erlang / OTP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T15:18:10.097)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01217 / percentile=0.69934
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T15:18:10.097 / 2026-12-09T15:18:10.097
- **官方描述（原文）**：Heap-based Buffer Overflow vulnerability in Erlang OTP erts (inet_drv) allows an unauthenticated remote attacker to crash the BEAM VM via a crafted byte stream sent to a TCP socket that uses {read_ahead, false}. With the packet type asn1, line, or an http variant, tcp_remain in erts/emulator/drivers/common/inet_drv.c returns the next read size from packet_header_length while the packet length is unknown, and does not check the space left in the receive buffer. A peer that never completes the packet header makes tcp_recv write attacker-chosen bytes past the end of the buffer. With any packet type and a buffer option smaller than the packet header, tcp_recv reads the header without expanding the buffer and writes the header bytes past its end. In the first case, when the packet length becomes known after the overflow, the driver reallocates the buffer and delivers a packet that contains a gap of stale heap data. If the application sends received data back to the peer, the peer learns heap and code addresses and can use the overflow to execute arbitrary code. Code execution is also possible if the emulator is a non-position-independent executable and runs with ASLR disabled. Without one of these conditions, the demonstrated effect is the out-of-bounds write and a VM crash. This issue affects OTP from OTP 26.2.5.3 before OTP 27.0, from OTP 27.1 before OTP 27.3.4.21, from OTP 28.0 before OTP 28.5.0.10, and from OTP 29.0 before OTP 29.2, corresponding to erts from 14.2.5.3 before 15.0, from 15.1 before 15.2.7.16, from 16.0 before 16.4.0.9, and from 17.0 before 17.1.3.

### 94. CVE-2026-122257｜PicPeak / picpeak
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T21:41:21.040)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.0093 / percentile=0.62136
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T21:41:21.040 / 2026-12-09T21:41:21.040
- **官方描述（原文）**：PicPeak is an open-source, self-hosted photo and video gallery platform for photographers and events. Prior to 3.133.3 and 3.135.2-beta.0, startup validation accepts the public JWT_SECRET assignment shipped in backend/.env.example. An installation that copies and retains this known value allows an unauthenticated attacker to sign valid administrator JWTs and impersonate an existing administrator. The weakness is conditional on use of the published example key and does not affect every installation or establish weakness in independently generated secrets. Changing JWT_SECRET invalidates existing sessions and may affect encrypted MFA, SSO, and recoverable-password values derived from the same key. This issue is fixed in versions 3.133.3 and 3.135.2-beta.0.

### 95. CVE-2026-116625｜dgamoni / LocateAndFilter
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T07:17:59.873)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.01182 / percentile=0.69119
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T07:17:59.873 / 2026-12-10T07:18:00.083
- **官方描述（原文）**：The LocateAndFilter plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 1.7.1 via the 'locate-anything-marker-symbol' parameter. This is due to missing authentication and nonce validation on both the directly accessible preview partial and the nopriv getMarkers AJAX handler, combined with unsanitized marker input written to a cache file that is subsequently executed via include. This makes it possible for unauthenticated attackers to execute code on the server. This is exploitable in two unauthenticated POST requests with no cookie or nonce required, as the only guards on both the preview partial and the getMarkers AJAX handler were commented out before release.

### 96. CVE-2026-10728｜Mbed TLS / Mbed TLS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-10T10:17:25.597)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.00344 / percentile=0.29786
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-10T10:17:25.597 / 2026-12-10T10:17:25.597
- **官方描述（原文）**：Incorrect interpretation of the BasicConstraints extension in certain X.509 certificates when the CA Boolean field is omitted and pathLenConstraint is included. Under specific conditions, the library might treat a certificate that is not a certificate authority as one and accept certificates signed by it. Exploitation of this vulnerability could allow for TLS service spoofing and compromise the confidentiality or integrity of communications. For this to occur, the tampered certificate must be accepted into a trusted store or retain its incorrect encoding during the issuance process.

### 97. CVE-2026-104071｜SPIP Contrib / ACS (Agence Composants SPIP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T15:18:06.670)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.01897 / percentile=0.80583
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T15:18:06.670 / 2026-12-09T20:20:59.273
- **官方描述（原文）**：ACS (Agence Composants SPIP) plugin for SPIP before 4.3.7, and the 5.1.0 development release, contains a PHP file inclusion vulnerability in the wrap action handler in action/wrap.php that allows unauthenticated remote attackers to read arbitrary files or execute arbitrary code. Attackers can send a GET request to spip.php?action=wrap with the cadre parameter set to a local file path, such as config/connect.php containing the database credentials, or to a php://filter chain, which the handler passes directly to include() without securiser_action(), autoriser() or path validation, resulting in code execution as the web server user.

### 98. CVE-2026-149100｜lowcoder-org / Lowcoder
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:25:03.083)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00786 / percentile=0.57751
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:25:03.083 / 2026-12-09T21:41:47.473
- **官方描述（原文）**：Lowcoder through 3.0.0 contains an authorization bypass vulnerability that allows authenticated users to read other organizations' datasource schemas by requesting the /api/datasources/{datasourceId}/structure route. Attackers who know a foreign datasource id can retrieve table names, columns, types, and keys, and with ignoreCache=true force live introspection connections using stored credentials.

### 99. CVE-2026-149085｜timothepoznanski / Poznote
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:58.693)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：0.00787 / percentile=0.57797
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:58.693 / 2026-12-09T21:41:46.670
- **官方描述（原文）**：Poznote before 7.2.0 contains an improper restriction of excessive authentication attempts vulnerability that allows unauthenticated attackers to brute-force public share passwords via unlimited guesses. Attackers holding a share link can submit parallel note_password or folder_password guesses to public_note.php or public_folder.php to read or edit protected notes and folders.

### 100. CVE-2026-149076｜mganss / HtmlSanitizer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:56.847)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00873 / percentile=0.60472
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:56.847 / 2026-12-09T21:41:46.173
- **官方描述（原文）**：HtmlSanitizer before 11.0.88 contains a URL policy bypass vulnerability that allows attackers to evade AllowedSchemes and FilterUrl checks by placing URLs in var() fallback strings inside CSS image-set(). Attackers can submit HTML with crafted style attributes or style sheets that pass sanitization, causing viewers' browsers to request attacker-chosen hosts and disclose IP address, user agent and viewing time.

### 101. CVE-2026-148894｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:38.413)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：0.00762 / percentile=0.56974
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:38.413 / 2026-12-09T22:17:54.857
- **官方描述（原文）**：OpenEMR before 8.6.0 contains an authorization bypass vulnerability that allows authenticated add-only accounts to bypass sports-squad restrictions by supplying another patient's ID to SDOH endpoints. Attackers can request history_sdoh.php, history_sdoh_list.php, and history_sdoh_health_concerns.php to read sensitive assessments and add confirmed health concerns to unauthorized patients' charts.

### 102. CVE-2026-148870｜openemr / openemr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:33.803)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：0.00694 / percentile=0.54575
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:33.803 / 2026-12-09T22:17:54.223
- **官方描述（原文）**：OpenEMR before 8.6.0 contains an improper authorization vulnerability in office_comments_full.php that lets view-only encounters/notes accounts create, edit, toggle, or delete global Office Notes. Authenticated attackers can submit edit, delete, or update modes with arbitrary note IDs to impersonate authors, suppress notices, or publish misleading practice-wide instructions.

### 103. CVE-2026-149067｜teableio / teable
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-09T20:24:55.177)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：0.0064 / percentile=0.52303
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:55.177 / 2026-12-09T21:41:45.630
- **官方描述（原文）**：Teable before 2026-12-08T14-03-22Z.4257 contains an authorization flaw in the node move-check endpoint that allows authenticated users to probe other bases by supplying an unauthorized targetBaseId. Attackers with update rights on their own base can infer foreign base existence, space membership, v2 flag, and named folder presence through returned blockers.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-145717｜F5 / BIG-IP APM
- **Title**：F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.04357 / percentile=0.91608
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：F5 BIG-IP Access Policy Manager (APM) contains an improper neutralization of directives in dynamically evaluated code vulnerability when APM is provisioned and a Virtual Desktop Infrastructure (VDI) profile is configured. An unauthenticated remote attacker can send crafted requests that cause the Traffic Management Microkernel (TMM) to execute attacker-supplied code.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-144435｜F5 / AI Guardrails and Red Team
- **Title**：F5 AI Guardrails and Red Team Server-Side Request Forgery Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.0249 / percentile=0.85346
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-23
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：F5 AI Guardrails and F5 AI Red Team contains a server-side request forgery vulnerability. When configured with the non-default CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL setting enabled, an authenticated attacker with high-level administrative access may cause the affected system to send HTTP requests to services on the local network.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-142748｜Microsoft / .NET Framework
- **Title**：Microsoft .NET Framework Code Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.99064 / percentile=0.99933
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft .NET Framework contains a code injection vulnerability in the ASP.NET dynamic compilation pipeline that allows an unauthenticated attacker to execute arbitrary code via a specially crafted HTTP request path processed by an affected application.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-52910｜Linux / Kernel
- **Title**：Linux Kernel BPF Reuseport Race Condition Vulnerability
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 7.8 (HIGH)
- **EPSS**：0.00407 / percentile=0.37046
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Linux Kernel contains a race condition in the BPF reuseport mechanism due to improper synchronization when a cBPF program is detached while existing readers may still access it. This condition can result in use-after-free and memory corruption. An attacker with local access may exploit the vulnerability to escalate privileges and potentially obtain root-level execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-131530｜Cisco / Secure Email Gateway
- **Title**：Cisco Secure Email Gateway Improper Neutralization of Directives in Dynamically Evaluated Code Vulnerability
- **Risk**：P1 / score 97；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：0.02379 / percentile=0.84616
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Cisco AsyncOS Software for Cisco Secure Email Gateway contains an improper neutralization of directives in dynamically evaluated code vulnerability in the Anti-Spam engine's email-header parsing logic. An unauthenticated remote attacker can send a crafted email containing arbitrary code in certain SMTP headers, which may result in root-level command execution on the underlying operating system.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-23871｜Meta Platforms / WhatsApp
- **Title**：Meta Platforms WhatsApp Improper Input Validation Vulnerability
- **Risk**：P1 / score 85；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 3.5 (LOW)
- **EPSS**：0.01474 / percentile=0.74997
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-23
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Meta Platforms WhatsApp contains an improper input validation that could have caused a target's device to reveal its IP information to an attacker if an attacker sent media from an attacker-controlled URL when a crafted Click to WhatsApp ad-reply message was rendered and displayed in a message thread.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-149073 | P3 / 38 | mikebrady / shairport-sync | v4.0 9.2 (CRITICAL) | 0.01043 / percentile=0.65527 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149029 | P3 / 38 | Coffee Stain Studios / Goat Simulator | v4.0 9.3 (CRITICAL) | 0.00497 / percentile=0.44295 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147792 | P3 / 38 | OpenL Tablets / OpenL Studio | v4.0 9.3 (CRITICAL) | 0.02201 / percentile=0.83333 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-96630 | WATCH / 30 | adminneo-org / adminneo | v3.1 7.2 (HIGH) | 0.01573 / percentile=0.76535 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-84468 | WATCH / 30 | PicPeak / picpeak | v3.1 8.8 (HIGH) | 0.01059 / percentile=0.65974 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-84453 | WATCH / 30 | PicPeak / picpeak | v4.0 8.7 (HIGH) | 0.01219 / percentile=0.69973 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-82400 | WATCH / 30 | opena2a-org / agent-identity-management | v3.1 8.1 (HIGH) | 0.008 / percentile=0.58188 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-81191 | WATCH / 30 | micronaut-projects / micronaut-grpc | v3.1 7.5 (HIGH) | 0.01587 / percentile=0.76721 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-79757 | WATCH / 30 | PKU-YuanGroup / OpenAI4S | v3.1 8.3 (HIGH) | 0.00421 / percentile=0.38372 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-77513 | WATCH / 30 | Taskosaur / Taskosaur | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-77510 | WATCH / 30 | Taskosaur / Taskosaur | v4.0 7.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-63480 | WATCH / 30 | l3montree-dev / devguard | v3.1 8.8 (HIGH) | 0.01022 / percentile=0.64957 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-63013 | WATCH / 30 | NationalSecurityAgency / skills-service | v3.1 8.8 (HIGH) | 0.0113 / percentile=0.67833 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-62980 | WATCH / 30 | facelessuser / bracex | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149094 | WATCH / 30 | CodeLit / CourseLit | v4.0 7.1 (HIGH) | 0.01124 / percentile=0.67678 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-149091 | WATCH / 30 | Kochava-Studios / witsy | v4.0 8.7 (HIGH) | 0.01497 / percentile=0.75383 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-148940 | WATCH / 30 | openemr / openemr | v4.0 7.1 (HIGH) | 0.00571 / percentile=0.48772 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-148931 | WATCH / 30 | openemr / openemr | v4.0 7.6 (HIGH) | 0.00902 / percentile=0.61289 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-148926 | WATCH / 30 | openemr / openemr | v4.0 8.6 (HIGH) | 0.01284 / percentile=0.71419 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-148922 | WATCH / 30 | openemr / openemr | v4.0 7.1 (HIGH) | 0.00753 / percentile=0.56681 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-148913 | WATCH / 30 | openemr / openemr | v4.0 7.6 (HIGH) | 0.0085 / percentile=0.59752 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-148908 | WATCH / 30 | openemr / openemr | v4.0 7.1 (HIGH) | 0.00944 / percentile=0.62584 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-148903 | WATCH / 30 | openemr / openemr | v4.0 7.1 (HIGH) | 0.00868 / percentile=0.60292 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-148889 | WATCH / 30 | openemr / openemr | v4.0 8.6 (HIGH) | 0.00946 / percentile=0.62627 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：24。
- EPSS 未確認：3；Exploitation status 未確認：0。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-10T14:56:47.304143+00:00`；Delta generated at：`2026-12-10T14:56:47.304143+00:00`。

---

## 可驗證資料來源

- **CVE-2026-145717** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145717) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145717) · [Vendor / Advisory (my.f5.com)](https://my.f5.com/manage/s/article/K000163963) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-144435** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144435) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144435) · [Vendor / Advisory (my.f5.com)](https://my.f5.com/manage/s/article/K000163962) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-142748** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142748) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142748) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-52910** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-52910) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-52910) · [Vendor / Advisory (git.kernel.org)](https://git.kernel.org/stable/c/08264d5bba0bdd3a79bc2984fee09286aba0c4eb) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-131530** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-131530) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-131530) · [Vendor / Advisory (sec.cloudapps.cisco.com)](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-23871** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-23871) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-23871) · [Vendor / Advisory (whatsapp.com)](https://www.whatsapp.com/security/advisories/2026) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-149073** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149073) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149073)
- **CVE-2026-149029** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149029) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149029)
- **CVE-2026-147792** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147792) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147792)
- **CVE-2026-96630** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-96630) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-96630)
- **CVE-2026-84468** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84468) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-84468)
- **CVE-2026-84453** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84453) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-84453)
- **CVE-2026-82400** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82400) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-82400)
- **CVE-2026-81191** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-81191) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-81191)
- **CVE-2026-79757** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-79757) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-79757)
- **CVE-2026-77513** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77513)
- **CVE-2026-77510** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77510)
- **CVE-2026-63480** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-63480) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-63480)
- **CVE-2026-63013** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-63013) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-63013)
- **CVE-2026-62980** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-62980)
- **CVE-2026-149094** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149094) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149094)
- **CVE-2026-149091** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149091) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149091)
- **CVE-2026-148940** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148940) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148940)
- **CVE-2026-148931** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148931) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148931)
- **CVE-2026-148926** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148926) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148926)
- **CVE-2026-148922** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148922) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148922)
- **CVE-2026-148913** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148913) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148913)
- **CVE-2026-148908** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148908) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148908)
- **CVE-2026-148903** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148903) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148903)
- **CVE-2026-148889** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148889) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148889)
- **CVE-2026-148879** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148879) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148879)
- **CVE-2026-148875** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148875) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148875)
- **CVE-2026-148866** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148866) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148866)
- **CVE-2026-148857** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148857) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148857)
- **CVE-2026-147497** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147497) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147497)
- **CVE-2026-147492** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147492) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147492)
- **CVE-2026-147488** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147488) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147488)
- **CVE-2026-130175** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130175) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-130175)
- **CVE-2026-95858** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-95858) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-95858)
- **CVE-2026-95856** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-95856) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-95856)
- **CVE-2026-95855** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-95855) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-95855)
- **CVE-2026-94303** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94303) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-94303)
- **CVE-2026-94302** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94302) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-94302)
- **CVE-2026-94182** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94182) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-94182)
- **CVE-2026-86402** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86402) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-86402)
- **CVE-2026-85099** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-85099)
- **CVE-2026-84454** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84454) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-84454)
- **CVE-2026-83824** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-83824) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-83824)
- **CVE-2026-83804** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-83804) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-83804)
- **CVE-2026-77624** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77624) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-77624)
- **CVE-2026-77509** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77509)
- **CVE-2026-77402** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77402)
- **CVE-2026-77039** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77039)
- **CVE-2026-6894** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-6894) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-6894)
- **CVE-2026-52881** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-52881) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-52881)
- **CVE-2026-52847** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-52847) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-52847)
- **CVE-2026-149213** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149213) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149213)
- **CVE-2026-149139** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149139) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149139)
- **CVE-2026-149138** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149138) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149138)
- **CVE-2026-149137** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149137) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149137)
- **CVE-2026-149136** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149136) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149136)
- **CVE-2026-149132** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149132) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149132)
- **CVE-2026-149030** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149030) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149030)
- **CVE-2026-148955** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148955) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148955)
- **CVE-2026-148947** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148947)
- **CVE-2026-148717** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148717) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148717)
- **CVE-2026-147791** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147791) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147791)
- **CVE-2026-147577** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147577)
- **CVE-2026-146629** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146629) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-146629)
- **CVE-2026-144942** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144942) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144942)
- **CVE-2026-144879** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144879)
- **CVE-2026-144878** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144878)
- **CVE-2026-144061** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144061) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144061)
- **CVE-2026-144060** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144060) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-144060)
- **CVE-2026-142540** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142540) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142540)
- **CVE-2026-142383** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142383) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142383)
- **CVE-2026-142369** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142369) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142369)
- **CVE-2026-141960** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141960) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141960)
- **CVE-2026-141957** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141957) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141957)
- **CVE-2026-141215** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141215) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141215)
- **CVE-2026-141126** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141126)
- **CVE-2026-137800** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137800)
- **CVE-2026-136772** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136772) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-136772)
- **CVE-2026-135499** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135499) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-135499)
- **CVE-2026-133995** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133995)
- **CVE-2026-133994** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133994)
- **CVE-2026-133569** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133569) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133569)
- **CVE-2026-133557** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133557) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133557)
- **CVE-2026-131840** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-131840) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-131840)
- **CVE-2026-130636** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130636) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-130636)
- **CVE-2026-129842** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129842) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129842)
- **CVE-2026-129343** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129343)
- **CVE-2026-128875** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128875) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-128875)
- **CVE-2026-122257** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-122257) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-122257)
- **CVE-2026-116625** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-116625) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-116625)
- **CVE-2026-10728** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-10728) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-10728)
- **CVE-2026-104071** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-104071) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-104071)
- **CVE-2026-149100** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149100) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149100)
- **CVE-2026-149085** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149085) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149085)
- **CVE-2026-149076** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149076) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149076)
- **CVE-2026-148894** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148894) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148894)
- **CVE-2026-148870** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148870) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148870)
- **CVE-2026-149067** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149067) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-149067)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
