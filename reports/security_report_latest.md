# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**141** 筆符合目前門檻的重要變化；事件統計：NEW_CVE=141、NEW_KEV=1。
- Intelligence 候選：**30** 筆；P1 **1**、P2 **0**、P3 **8**、WATCH **21**。
- Baseline：state / generated_at=2026-12-07T09:15:24.163830+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-145693。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **141** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-145693｜Microsoft / Exchange Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T19:17:39.013)；NEW_KEV (from=false; to=true)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-07 / due_date=2026-12-10
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-12-07T19:17:39.013 / 2026-12-08T05:18:57.293
- **官方描述（原文）**：Microsoft Exchange Server contains an improper neutralization of input during web page generation vulnerability in Outlook on the web. An unauthenticated attacker can send a specially crafted email that, when viewed by a user in OWA, can execute attacker-controlled script in the user's session, allowing the attacker to read or send mail as that user.

### 2. CVE-2026-64854｜versity / versitygw
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T20:18:11.063)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T20:18:11.063 / 2026-12-07T22:19:04.330
- **官方描述（原文）**：Versity Gateway is an S3 object storage server for filesystems. Prior to 1.7.0, when LDAP IAM is configured through --iam-ldap-*, LdapIAMService.buildSearchFilter() in auth/iam_ldap.go interpolates an unescaped access-key ID into an LDAP filter before the request signature is verified. Presigned URL X-Amz-Credential and browser POST x-amz-credential values can inject filter syntax; the Authorization header path limits full sub-filter injection but permits wildcard enumeration. The different InvalidAccessKeyId and SignatureDoesNotMatch responses create a blind oracle that an unauthenticated network attacker can use to recover LDAP-backed users' S3 secrets and other attributes readable by the gateway bind account, then authenticate with the victim's privileges. The CLI-configured gateway root account and the internal, IPA, Vault, and S3 IAM backends are not affected. This issue is fixed in version 1.7.0.

### 3. CVE-2026-147170｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T11:17:39.710)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T11:17:39.710 / 2026-12-08T11:17:39.810
- **官方描述（原文）**：MISP decodes JSON request bodies using the simdjson PHP extension whenever a simdjson decoder function is present. The simdjson_plus build (1.0.0, shipped on stock misp-docker images) and the fork it derives from size an object's PHP table from simdjson's internal member count, which caps at 16,777,215, and then append keys without a capacity check. A compressed request body carrying a JSON object larger than that limit causes decoded values to be written past a heap-allocated table in the PHP-FPM worker, corrupting the heap or crashing the process. Request bodies reach the decoder, including anonymous ones per the commit message. An authenticated user could submit a crafted compressed request body to trigger the overflow; the reporter combined this with a separate address-disclosure issue to achieve command execution in core. Affected: MISP prior to 2.5.54

### 4. CVE-2026-147017｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:09.367)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:09.367 / 2026-12-08T10:17:09.480
- **官方描述（原文）**：MISP feed event fetching trusted the protection flag supplied by the incoming feed copy rather than the state of the locally stored event. When a feed delivered an event copy marked as unprotected, the signature check was skipped even if the corresponding local event was protected, allowing the local event to be rewritten and left unprotected without any cryptographic validation. Preconditions: - A feed is configured and fetches events that correspond to locally protected events - The feed source supplies an event copy with the protected flag cleared Security impact: - Integrity of locally protected events can be compromised, as their content can be overwritten by an unauthenticated feed copy - The protection status of a local event can be silently removed, weakening the assurance that protected events are only modified by authorized, signed sources Affected versions: MISP prior to 2.5.54.

### 5. CVE-2026-146996｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:04.740)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:04.740 / 2026-12-08T10:17:04.860
- **官方描述（原文）**：MISP contains a SQL injection vulnerability affecting several endpoints that accept JSON-encoded lists of identifiers. When JSON input is decoded without the associative flag, it produces PHP objects rather than arrays. If an attacker supplies a JSON object carrying a 'type' property (for example {"type":"expression","value":"..."}), the underlying database layer interprets such an object as a raw SQL fragment and splices it into the generated query unquoted, allowing arbitrary SQL execution. The affected request paths include the bulk proposal accept/discard actions, the bulk attribute edit action (tag and galaxy cluster id lists), and the tag attachment endpoints for events, attributes, event reports and tag collections. A malformed or empty tag list can also trigger a server error, and an empty list supplied to the tag collection endpoint can cause every visible tag to be added. Precondition: an authenticated user with ordinary (non-administrative) permissions able to submit the affected requests. Impact: an authenticated attacker may read, modify or delete database contents, potentially accessing data belonging to other organisations on the same instance. Affected versions: MISP < 2.5.54

### 6. CVE-2026-146430｜Lookyloo / lookyloo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T09:18:52.300)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.01053 / percentile=0.65549
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T09:18:52.300 / 2026-12-07T09:18:52.300
- **官方描述（原文）**：The CapturePrivate resource in website/web/genericapi.py handles POST requests to make a capture private and return an access seed. Prior to this patch, the handler unconditionally called lookyloo.change_visibility(capture_uuid, visibility='private') and returned the resulting seed to the caller, regardless of whether the capture was already private or whether the caller had any legitimate relationship to it. In Lookyloo's private-capture model the seed is the sole access token: possession of a valid seed grants full read access to the capture's HAR data, page HTML, screenshot, cookies, and storage state. Because the endpoint performed no authentication or ownership check, any unauthenticated party who knew a capture's UUID could obtain a valid seed and read the entire private capture, constituting a confidentiality bypass. The patch introduces a check on the capture's current privacy state before seed generation: when the capture is already private the handler now calls lookyloo.add_seed(capture_uuid, None) rather than change_visibility, and it initialises the cache lookup using session['known_private'] so that the session context influences the code path taken. Error responses are also sanitised to avoid leaking internal exception details to the client. The patch does not add an explicit authentication decorator or ownership check to the endpoint itself; the security improvement relies on the altered seed-generation logic and session-aware cache initialisation.

### 7. CVE-2026-145894｜D-Link / DCS-6501LH
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:42.330)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:42.330 / 2026-12-07T17:18:04.297
- **官方描述（原文）**：A flaw has been found in D-Link DCS-6501LH 3.03.02. This issue affects the function GetContentlen of the file aoni_ipc of the component mydlink StreamProxy. Executing a manipulation can lead to stack-based buffer overflow. The attack can be executed remotely. The exploit has been published and may be used.

### 8. CVE-2026-145892｜D-Link / DCS-6501LH
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:41.770)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:41.770 / 2026-12-07T15:22:41.997
- **官方描述（原文）**：A security vulnerability has been detected in D-Link DCS-6501LH 3.03.02. This affects the function ValidateAuthorizationHeader of the component RTSP Server. Such manipulation of the argument Username leads to stack-based buffer overflow. The attack may be launched remotely. The exploit has been disclosed publicly and may be used.

### 9. CVE-2026-119327｜astral-sh / uv
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T21:17:42.520)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T21:17:42.520 / 2026-12-07T21:17:42.520
- **官方描述（原文）**：uv is a Python package and project manager written in Rust. Prior to 0.13.4, the default bundled certificate store trusts emSign ECC Root CA - G3, which issued intermediate CA certificates whose private keys are compromised. An attacker using those keys can issue certificates and impersonate websites during HTTPS connections that rely on the affected trust chain, enabling man-in-the-middle attacks against connection authenticity and integrity. System or custom certificate stores are affected only if they independently trust the compromised intermediates or their root. This issue is fixed in version 0.13.4.

### 10. CVE-2026-96782｜dromara / MaxKey
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T22:19:05.473)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.4 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T22:19:05.473 / 2026-12-07T22:19:05.610
- **官方描述（原文）**：MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the user management endpoints of the MaxKey management API check only that the caller is an administrator and do not verify that the target user belongs to the caller's tenant. While the user list endpoint filters by the current tenant, GET /maxkey-mgt-api/users/getByUsername/{username} returns another tenant user's ID, tenant ownership, account status, and authentication method, and PUT /maxkey-mgt-api/users/updateAuthnType and GET /maxkey-mgt-api/users/updateStatus accept that user ID without a tenant ownership check. An administrator of one tenant who knows a username in another tenant can therefore read that user's account security state, change the user's login authentication method to force an unexpected second-factor flow, and set the account to inactive so that the user can no longer log in. The issue does not allow direct impersonation of the victim user. This issue is fixed in version 4.2.0.

### 11. CVE-2026-85281｜florianholzapfel / express-restify-mongoose
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T18:18:05.167)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T18:18:05.167 / 2026-12-07T19:17:46.980
- **官方描述（原文）**：express-restify-mongoose is a library for exposing Mongoose databases through REST APIs. Prior to 9.0.13, HTTP query parameters parsed by src/middleware/prepareQuery.ts can contain arbitrary MongoDB operators because src/getQuerySchema.ts checks $regex but does not filter other operators, and src/buildQuery.ts passes the query to Mongoose .where(). An attacker who can reach an endpoint can supply $where, or $function and $accumulator in aggregation contexts, to execute server-side JavaScript, potentially exhausting database resources or inferring data through boolean predicates. Applications may add their own authentication. This issue is fixed in version 9.0.13.

### 12. CVE-2026-84991｜Secreto31126 / whatsapp-api-js
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T18:18:04.853)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T18:18:04.853 / 2026-12-07T19:17:46.827
- **官方描述（原文）**：whatsapp-api-js is a TypeScript server agnostic Whatsapp's Official API framework. Prior to 6.2.2, the node:http and vercel webhook middlewares buffer an entire HTTP POST body before verifying the x-hub-signature-256 signature. The parseBody() function in src/middleware/node-http.ts accumulates request chunks without a size limit before verifyRequestSignature() in src/index.ts checks the signature. An unauthenticated remote attacker who can reach the webhook can send an oversized body that exhausts server memory and makes the server unavailable without valid credentials or a valid signature. This issue is fixed in version 6.2.2.

### 13. CVE-2026-81193｜nyaruka / phonenumbers
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T19:17:46.170)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T19:17:46.170 / 2026-12-07T19:17:46.170
- **官方描述（原文）**：phonenumbers is a Go port of Google's libphonenumber library. Prior to 1.8.1 and 2.0.4, Parse and related entry points can panic when an RFC3966-style input places tel: after a valid ;phone-context= parameter. In buildNationalNumberForParsing in phonenumberutil.go, the independent marker searches can produce a slice start after its end. The earlier fix for CVE-2025-10954 validated the context value but did not check marker ordering. An application parsing attacker-controlled input without panic recovery may terminate, causing denial of service. This issue is fixed in versions 1.8.1 and 2.0.4.

### 14. CVE-2026-64853｜versity / versitygw
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T20:18:10.853)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T20:18:10.853 / 2026-12-07T20:18:10.853
- **官方描述（原文）**：Versity Gateway is an S3 object storage server for filesystems. Prior to 1.7.0, the CopyObject and UploadPartCopy operations parse the X-Amz-Copy-Source header differently during validation and in the POSIX and ScoutFS backends. utils.ValidateCopySource decodes the header before splitting the ?versionId= suffix, while backend.ParseCopySource splits before decoding; an encoded separator can therefore make IsObjectNameValid validate a different key from the key used to construct the filesystem path. A principal with source-bucket read and destination-bucket write permissions can cause a file readable by the gateway process to be copied from outside the gateway root into a destination object and retrieve its contents. The described copy is limited by CopyObjectThreshold; S3-proxy and Azure backends are not affected. This issue is fixed in version 1.7.0.

### 15. CVE-2026-59972｜ZJONSSON / node-unzipper
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T19:17:45.030)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T19:17:45.030 / 2026-12-07T20:18:10.700
- **官方描述（原文）**：unzipper is a cross-platform Node.js ZIP extraction library using streams. Prior to 0.12.4, lib/extract.js and lib/Open/directory.js check extraction paths using a string prefix rather than a directory boundary. A crafted ZIP entry can escape into a sibling directory whose name shares the extraction root's prefix, allowing files to be written outside the intended directory. The bypass is distinct from classic traversal blocked by the earlier mitigation and can overwrite application files or affect later execution where those files are used. This vulnerability is fixed in 0.12.4.

### 16. CVE-2026-147022｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:10.440)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:10.440 / 2026-12-08T10:17:10.547
- **官方描述（原文）**：MISP's bundled galaxy update mechanism identified target galaxies by type rather than by UUID. When a user with galaxy editor permissions created a custom galaxy using the same type as a bundled galaxy, the update would write bundled clusters into that custom galaxy instead of the authoritative bundled galaxy. The vulnerable behavior: - The update mapped each bundled cluster file to a galaxy by type, selecting the newest galaxy of that type - A custom galaxy with a matching type could take over the bundled galaxy's clusters and updates - With distribution 3, every organisation's events showed the bundled cluster under the custom galaxy's name Security impact: - Data integrity of bundled galaxy data is compromised - A galaxy editor can cause bundled clusters to appear under their custom galaxy for all organisations - The authoritative bundled galaxy may stop receiving updates Affected version: MISP < 2.5.54

### 17. CVE-2026-147018｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:09.597)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:09.597 / 2026-12-08T10:17:09.707
- **官方描述（原文）**：MISP's REST API event editing endpoint performs authorization checks against the event identified in the URL path but uses the UUID from the request body to determine which event record to actually modify. This mismatch between the authorized object and the modified object allows authenticated users to bypass authorization controls. Preconditions: - The attacker must be an authenticated user with permissions to edit events - The attacker must supply the UUID of a target event they are not authorized to modify in the request body Security impact: - A sync user can rewrite or unprotect any locked event, including protected ones, without their cryptographic signature - A user restricted to modifying only their own events can edit a colleague's events Affected: MISP < 2.5.54

### 18. CVE-2026-147011｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:07.753)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:07.753 / 2026-12-08T10:17:07.870
- **官方描述（原文）**：MISP uses OpenPGP signatures to authenticate protected events and verify the identity of the submitting party. The underlying GnuPG verification path treated signatures produced by an expired key, by a key that has been revoked in OpenPGP, or by a signature that has itself expired as valid whenever the key fingerprint matched, because the library relied on a single validity indicator that GnuPG also emits for these non-good statuses. Preconditions: - The instance accepts signed submissions for protected events. - An attacker possesses a key that has since been revoked or has expired, or can cause a signature to be reported as expired. Security impact: - A protected event signed with a revoked or expired key can be accepted as authentic, weakening the authenticity and non-repudiation guarantees that protected events are meant to provide. - Downstream consumers that rely on the signature to trust the origin of an event may be misled about who supplied or modified the content. Affected: MISP versions prior to 2.5.54.

### 19. CVE-2026-146750｜GuppY Team / GuppY
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T18:18:03.060)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T18:18:03.060 / 2026-12-07T19:17:39.570
- **官方描述（原文）**：GuppY before 6.00.23 contains an authentication bypass vulnerability in admin/editors/upload/upload.php that allows unauthenticated attackers to use the administrator file manager by sending any non-empty GuppYAdmPref6 cookie. Attackers can abuse the unconfined rep parameter to list directories, upload non-script files, and rename or delete files including data/config/config.inc, taking the site down or tampering with content.

### 20. CVE-2026-146662｜danielhrisca / asammdf
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:54.493)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:54.493 / 2026-12-07T18:18:02.803
- **官方描述（原文）**：asammdf GUI before 8.8.34 contains a code execution vulnerability that allows local attackers to run code by supplying crafted .dspf display files whose user-defined functions bypass an incomplete import denylist. Attackers can embed __import__('os').system calls in functions or global_variables that generate_python_function passes to exec(), running code as the victim user when the file is opened.

### 21. CVE-2026-146661｜mdicio / chessimg2pos
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:54.307)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:54.307 / 2026-12-07T16:18:19.363
- **官方描述（原文）**：chessimg2pos from 0.2.0 before 0.2.1 contains an insecure deserialization vulnerability that allows attackers to execute code by supplying crafted PyTorch checkpoints loaded with torch.load(weights_only=False). Attackers can embed a pickle __reduce__ gadget in a .pt weights file loaded via load_predictor, predict_fen, CHESSIMG2POS_V2_WEIGHTS, or --weights to run code as the victim user.

### 22. CVE-2026-146655｜gramps-project / gramps-web-api
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:53.190)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:53.190 / 2026-12-07T16:18:19.060
- **官方描述（原文）**：Gramps Web API from 0.3.0 before 3.21.1 contains a path traversal vulnerability in upload_file_local() that allows authenticated Editors to write files outside the media directory. Attackers can set a traversal path on a media object via PUT /api/media/<handle> and upload matching content to overwrite the authentication database and escalate to administrator.

### 23. CVE-2026-146609｜kuaifan / DooTask
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:50.607)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:50.607 / 2026-12-07T16:18:18.890
- **官方描述（原文）**：DooTask 0.11.96 through 1.11.0 contains an information disclosure vulnerability in ReportController::store that allows authenticated users to obtain recipients' full User records via the receive array. Attackers can submit a report addressed to the administrator to retrieve the password hash, encrypt salt and last_at needed to reconstruct the session token.

### 24. CVE-2026-146601｜isomorphic-git / isomorphic-git
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:48.937)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:48.937 / 2026-12-07T18:18:02.020
- **官方描述（原文）**：isomorphic-git before 1.45.1 contains an arbitrary file deletion vulnerability in applyTreeChanges that allows attackers to remove files outside the repository by abusing symlinked directories. Attackers controlling repository content can trigger git.cherryPick() or stash apply, whose unchecked fs.rm and fs.rmdir calls follow symlinks to delete files writable by the process.

### 25. CVE-2026-146598｜warp-tech / Warpgate
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:48.307)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:48.307 / 2026-12-07T15:22:48.483
- **官方描述（原文）**：Warpgate before 0.31.1 contains a memory exhaustion vulnerability that allows authenticated RDP clients to exhaust gateway memory by declaring oversized dynamic virtual channel messages. Attackers can open a dynamic channel, declare a total size of up to about 4 GiB in DataFirst PDUs, and keep sending data fragments that the gateway retains, exhausting host memory.

### 26. CVE-2026-146578｜buggregator / trap
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:45.623)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:45.623 / 2026-12-07T15:22:45.623
- **官方描述（原文）**：Buggregator Trap before 1.26.0 contains a cross-site WebSocket hijacking vulnerability that allows remote attackers to access the trap --ui WebSocket server because it accepts handshakes from any origin without a token. Malicious websites visited by a developer can call the get:api/events, delete:api/events and pin RPC methods to read, subscribe to and delete captured events including cookies, API keys, emails and Xdebug sessions.

### 27. CVE-2026-146441｜Lookyloo / lookyloo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T09:18:52.987)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.3 (HIGH)
- **EPSS**：0.00353 / percentile=0.30986
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T09:18:52.987 / 2026-12-07T09:18:52.987
- **官方描述（原文）**：A Server-Side Request Forgery (SSRF) vulnerability exists in Lookyloo's web interface in the web_lookyloo_push_view route handler (website/web/__init__.py), accessible via POST to /tree/{tree_uuid}/lookyloo_push. The route accepts a user-supplied remote_lookyloo_url form parameter which is passed directly to the PyLookyloo client constructor without any destination validation. The PyLookyloo client performs outbound HTTP requests (HEAD request via the is_up property, POST request via upload_capture()) to the attacker-specified URL from the server's network position. No allowlist check, IP-range restriction, or URL scheme validation is applied to the destination. This allows an authenticated user to: (1) probe internal network services including loopback, RFC1918, link-local, and cloud metadata endpoints by observing whether is_up returns true; (2) exfiltrate full capture archives (containing HTML, HAR data, cookies, and storage state) to an attacker-controlled host via upload_capture(). The route previously lacked an explicit authentication check in the function body; the patch adds an is_authenticated guard but does not add destination URL validation, leaving the SSRF exploitable by any authenticated user. Lookyloo instances typically reside alongside internal tooling (MISP, TheHive, analyst workstations), making the server's network position particularly valuable for lateral movement.

### 28. CVE-2026-146432｜pandora-analysis / pandora
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T09:18:52.550)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.01057 / percentile=0.65662
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T09:18:52.550 / 2026-12-07T09:18:52.550
- **官方描述（原文）**：Pandora's web application fails to enforce authorization checks on several routes that serve submission data. The api_task_download route in website/web/__init__.py does not verify that the requesting user holds the read_analysis permission before serving file content, including the txt_preview source which renders the full extracted text of a submission as a PNG image. The html_observables and html_extracted routes similarly lack authorization checks for list_observables and read_analysis respectively. The application's before_request hook automatically logs in any unauthenticated visitor as a new User whose default role is RoleName.other. While the other role is documented as having minimal access.

### 29. CVE-2026-145890｜D-Link / DCS-6501LH
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:41.217)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.9 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:41.217 / 2026-12-07T17:18:04.067
- **官方描述（原文）**：A security flaw has been discovered in D-Link DCS-6501LH 3.03.02. Affected by this vulnerability is the function RTSPServerParseMessage of the file /mnt/mtd/aoni_ipc of the component RTSP Server. The manipulation results in out-of-bounds write. The attack can be launched remotely. The exploit has been released to the public and may be used for attacks.

### 30. CVE-2026-102355｜Phala-Network / dcap-qvl
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T19:17:27.023)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.3 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T19:17:27.023 / 2026-12-07T19:17:27.023
- **官方描述（原文）**：dcap-qvl implements the quote verification logic for DCAP (Data Center Attestation Primitives). Prior to 0.5.3, the pure-JavaScript verifier's checkSingleCertCrl in dcap-qvl-js/src/verify.js and checkCrlRevocation in dcap-qvl-js/src/utils.js decoded supplied certificate revocation lists and compared serial numbers without authenticating CRL signatures or issuers, consuming pck_crl_issuer_chain, checking thisUpdate and nextUpdate, or failing closed on malformed CRLs. When attacker-influenced collateral from an untrusted prover, compromised endpoint, or writable cache reached verify, an attacker could supply a CRL to control whether a target certificate was treated as revoked. Other signed collateral elements could not be substituted, and the Rust verifier was not affected by this JavaScript port gap. This issue is fixed in version 0.5.3.

### 31. CVE-2026-97388｜Sylius / PayPalPlugin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T18:18:06.230)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T18:18:06.230 / 2026-12-07T19:17:47.433
- **官方描述（原文）**：The Syliud PayPal Plugin is the Sylius Core Team’s plugin for the PayPal Commerce Platform. Prior to 1.7.9 and 2.0.11, the unauthenticated refund webhook POST /paypal-webhook/api/, route sylius_paypal_webhook_refund_order, accepts a resource URL from resource.links[rel="up"].href without verifying that the request originated from PayPal. The server fetches that URL with the merchant PayPal OAuth access token in the Authorization header, allowing an attacker-controlled server to capture the token and causing server-side request forgery. An attacker can use the token to perform PayPal API actions while it remains valid. An attacker-controlled response containing an existing PayPal order ID can also cause the corresponding local payment to transition to refunded, triggering a real refund and financial loss. This issue is fixed in versions 1.7.9 and 2.0.11.

### 32. CVE-2026-96784｜dromara / MaxKey
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T22:19:05.820)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T22:19:05.820 / 2026-12-07T22:19:05.927
- **官方描述（原文）**：MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the passkey registration interface, which is enabled by default, does not verify that the requester is logged in or is the owner of the target account. The registration start request accepts userId, username, and displayName from the request and generates a registration challenge from those values, and the registration finish request again accepts userId from the request and saves the submitted passkey under that user without binding the challenge to a logged-in session. An unauthenticated attacker who knows a target user ID can register an attacker-controlled passkey to that account and then log in with the passkey as the target user. Because the administrator account has user ID 1 in the official default initialization data, a deployment that keeps the default data and has not reached the passkey count limit allows pre-authentication takeover of the administrator account, which grants control over MaxKey users, applications, and authentication configuration and can affect integrated downstream systems. This issue is fixed in version 4.2.0.

### 33. CVE-2026-96783｜dromara / MaxKey
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T22:19:05.657)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T22:19:05.657 / 2026-12-07T22:19:05.777
- **官方描述（原文）**：MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. In 4.1.12 and earlier, the official MaxKey images ship a fixed loginjwkkeystore.jwks key store that contains the full default maxkey_rsa RSA private key rather than only the public key, and the key is not regenerated during deployment. The /sign/login/jwt endpoint verifies externally supplied JWTs with this built-in key, so an unauthenticated attacker who extracts the private key from the image can sign a JWT offline with the sub claim set to any existing and enabled username, such as admin, and obtain that user's session, ticket, and privileges. The same private key also signs some default application credentials, and the public JWKS published for the default application matches it. An attacker who impersonates an administrator can read and modify protected users, applications, and authentication configuration and can affect downstream systems integrated with MaxKey. No fixed version is available as of this review.

### 34. CVE-2026-96781｜dromara / MaxKey
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T22:19:05.317)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T22:19:05.317 / 2026-12-07T22:19:05.430
- **官方描述（原文）**：MaxKey is a single sign-on and identity and access management (IAM) product that supports standard protocols such as OAuth 2.x, OpenID Connect, SAML 2.0, CAS, JWT, and SCIM. Prior to 4.2.0, the OpenAPI password change endpoint POST /maxkey-open/api/idm/Users/changePassword only verifies that the caller presents valid OpenAPI credentials and does not check whether those credentials are authorized to manage the target user. The endpoint accepts username and password parameters, looks up the user by username, and changes that user's password without restricting the change to accounts belonging to the calling application, the current tenant, or another allowed scope. An attacker holding valid OpenAPI credentials, such as the OAuth client credentials included in the official initialization data, can set an attacker-chosen password for any known username, including the built-in admin account, and then log in to the MaxKey management console and authentication service as that user. Takeover of an administrator account allows management of users, applications, and authentication configuration and can affect downstream systems integrated with MaxKey. This issue is fixed in version 4.2.0.

### 35. CVE-2026-86558｜ZTE / SCP 1.0
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T11:17:41.360)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T11:17:41.360 / 2026-12-08T11:17:41.360
- **官方描述（原文）**：ZTE SCP1.0 contains an improper interface access control vulnerability, which may result in device token leakage and lead to unauthorized operations.

### 36. CVE-2026-82401｜gogs / gogs
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T21:17:51.883)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T21:17:51.883 / 2026-12-07T21:17:52.080
- **官方描述（原文）**：Gogs is an open source self-hosted Git service. Prior to 0.14.4-rc.1, an authenticated user with repository write access can push a crafted branch and create a pull request through /:owner/:repo/compare, where ParseCompareInfo obtains the branch reference. DiffBinary in git-module/repo_diff.go passes the branch name to git diff without an option terminator. Git can interpret the branch name as an output option and write diff content to an attacker-selected path writable by the Gogs process. The diff header limits the file format and the content is only partially attacker-controlled, but writable server files may be overwritten or corrupted, causing denial of service. The fix is included in 0.14.4-rc.1.

### 37. CVE-2026-58922｜Google / Android
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T19:17:43.387)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T19:17:43.387 / 2026-12-07T21:17:49.303
- **官方描述（原文）**：In multiple locations, there is a possible way to bypass mTLS authentication due to a parser asymmetry. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### 38. CVE-2026-146998｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:05.280)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:05.280 / 2026-12-08T10:17:05.390
- **官方描述（原文）**：MISP delegates JSON encoding to the simdjson_plus PHP extension (version 1.0.0) when it is installed. That extension's encoder contains a buffer overflow: it writes past its allocated buffer when encoding certain double-precision floating-point values. Request-supplied input reaches the encoding path without requiring authentication, allowing an unauthenticated remote attacker to trigger the overflow by submitting crafted input containing specific double values. The vulnerability affects MISP versions prior to 2.5.54.

### 39. CVE-2026-146758｜theonedev / OneDev
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T19:17:40.890)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T19:17:40.890 / 2026-12-07T20:18:10.470
- **官方描述（原文）**：OneDev before 17.2.5 contains an authentication bypass vulnerability that lets attackers holding a user's password skip enforced two-factor authentication through HTTP Basic logins. Attackers can send an Authorization: Basic header to the RESTful API, git smart HTTP, or Git LFS to act with the victim account's privileges.

### 40. CVE-2026-146756｜cminyard / ser2net
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T19:17:40.497)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T19:17:40.497 / 2026-12-07T19:17:40.497
- **官方描述（原文）**：ser2net from 4.2.1 before 4.6.10 contains a format string vulnerability that allows admin port clients to control controller_outputf() format arguments by sending YAML commands. Attackers can embed %p, %s, or %n conversions in command names or ids to leak memory addresses, crash ser2net, or overwrite return addresses to run commands as root on musl builds.

### 41. CVE-2026-146751｜GuppY Team / GuppY
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T18:18:03.360)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T18:18:03.360 / 2026-12-07T18:18:03.360
- **官方描述（原文）**：GuppY before 6.00.23 contains an authentication bypass vulnerability in isAdmin() in inc/func_boxes.php that compares visitor pseudos to configured administrator names using loose comparison. When data/config/config.inc is missing, an empty pseudo matches NULL, letting unauthenticated attackers access admin/admin.php and install PHP code through the plugin installer.

### 42. CVE-2026-146731｜D-Link / DCS-931L
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T02:18:51.130)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T02:18:51.130 / 2026-12-08T02:18:51.637
- **官方描述（原文）**：A vulnerability was detected in D-Link DCS-931L 1.12.03. Affected by this issue is the function setSystemWizard of the file alphapd of the component Web interface. The manipulation of the argument BonjourName results in os command injection. The attack may be performed from remote. The exploit is now public and may be used. This vulnerability only affects products that are no longer supported by the maintainer.

### 43. CVE-2026-146610｜kuaifan / DooTask
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:50.803)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:50.803 / 2026-12-07T17:18:06.380
- **官方描述（原文）**：DooTask 0.25.39 through 1.11.0 contains a session token forgery vulnerability that allows attackers to impersonate users because Doo::tokenEncode uses a hard-coded 3DES-ECB key without nonce or MAC. Attackers who know a target's userid, email, encrypt salt and last login time can compute the issued token and authenticate as that user, including administrators.

### 44. CVE-2026-146607｜iflytek / SkillHub
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:50.183)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:50.183 / 2026-12-07T15:22:50.350
- **官方描述（原文）**：iFlytek SkillHub 0.2.4 through 0.2.30 lacks brute-force protection on 6-digit password reset codes, allowing unauthenticated attackers to take over accounts. Attackers can rotate Forwarded, X-Forwarded-For or X-Real-IP headers to bypass per-IP rate limits on the password-reset confirm endpoint and enumerate codes to reset administrator passwords.

### 45. CVE-2026-146463｜Excellent Infotek / Electronic Bulletin Board System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T09:18:53.770)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00875 / percentile=0.60319
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T09:18:53.770 / 2026-12-08T02:18:42.383
- **官方描述（原文）**：The Electronic Bulletin Board System developed by Excellent Infotek has an Arbitrary File Upload vulnerability. Unauthenticated remote attackers can upload and execute web shell backdoors, thereby enabling arbitrary code execution on the server.

### 46. CVE-2026-146462｜Excellent Infotek / Electronic Bulletin Board System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T02:18:42.050)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T02:18:42.050 / 2026-12-08T02:18:42.050
- **官方描述（原文）**：The Electronic Bulletin Board System developed by Excellent Infotek has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete database contents.

### 47. CVE-2026-145893｜D-Link / DCS-6501LH
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:42.057)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:42.057 / 2026-12-07T15:22:42.283
- **官方描述（原文）**：A vulnerability was detected in D-Link DCS-6501LH 3.03.02. This vulnerability affects the function ExecuteOneAccept of the file aoni_ipc of the component mydlink StreamProxy. Performing a manipulation of the argument Content-Length results in stack-based buffer overflow. Remote exploitation of the attack is possible. The exploit is now public and may be used.

### 48. CVE-2026-145737｜Solace / PubSub+
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T04:17:44.727)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T04:17:44.727 / 2026-12-08T04:17:44.727
- **官方描述（原文）**：In Solace Event Brokers before 10.26.11.15216, a stack-based buffer overflow in the SMF XA transaction control request parser in the message engine allows remote attackers to execute arbitrary code within the message engine or cause a denial of service (broker shutdown) because of mishandling of a signed length value. This affects Solace Event Broker (software broker, appliance, and Solace Cloud) before 10.8.1.638, 10.25.0.435, 10.26.0.9280, and 10.26.11.15216.

### 49. CVE-2026-142372｜team-alembic / ash_authentication
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T03:17:58.710)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T03:17:58.710 / 2026-12-08T03:17:58.827
- **官方描述（原文）**：Authentication Bypass by Primary Weakness vulnerability in team-alembic ash_authentication allows an attacker who controls an identity provider account to be signed in as another local user. AshAuthentication.Strategy.OAuth2.UserResolver.resolve/3 decides which account an OAuth2 or OIDC sign-in belongs to before the register action's upsert runs. When one of its lookups returns no record, it lets the upsert proceed, and the upsert matches an existing account by the action's upsert_identity (usually the email) without the resolver's email_verified and on_untrusted_email_match checks. This happens for a known sub whose identity points at a user that can no longer be read, for example after a soft delete. It also happens for every lookup when the user resource's primary read requires pagination, because read_one/3 takes the page that Ash.read/2 returns to mean no match. An unverified email is enough, and the attacker receives a session token for the matched account. This issue affects ash_authentication: from 4.14.0 before 4.15.3 and from 5.0.0-rc.10 before 5.0.0-rc.20.

### 50. CVE-2026-142119｜OnlyOffice / OnlyOffice Workspace
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T09:18:45.063)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00911 / percentile=0.61333
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T09:18:45.063 / 2026-12-07T16:18:02.723
- **官方描述（原文）**：ONLYOFFICE Workspace versions 12.8 and earlier running on Mono do not validate the integrity of ViewState data on the affected authentication page. An unauthenticated remote attacker can exploit this weakness to execute arbitrary commands with the privileges of the ONLYOFFICE service account.

### 51. CVE-2026-142118｜OnlyOffice / OnlyOffice Workspace
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T09:18:44.847)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00706 / percentile=0.5486
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T09:18:44.847 / 2026-12-07T09:18:44.847
- **官方描述（原文）**：ONLYOFFICE Workspace versions 12.8.0 and earlier use a shared default key to sign authentication tokens. An unauthenticated remote attacker who knows this key can forge authentication tokens and obtain administrator-level access to the Workspace portal.

### 52. CVE-2026-141995｜eSSL Security / eSSL eTimeTrackLite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T11:17:33.147)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T11:17:33.147 / 2026-12-07T16:16:50.750
- **官方描述（原文）**：This vulnerability exists in the eSSL eTimeTrackLite due to insufficient validation and sanitization of user supplied input in the parameter of an API endpoint. An unauthenticated remote attacker could exploit this vulnerability by sending a specially crafted SQL query through the affected parameter to the targeted system. Successful exploitation of this vulnerability could allow the attacker to execute arbitrary SQL queries, access or manipulate sensitive database records and execute arbitrary operating system commands on the targeted system.

### 53. CVE-2026-137399｜joomboost.com / Easy Services Booking extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T20:17:58.733)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T20:17:58.733 / 2026-12-07T23:17:41.287
- **官方描述（原文）**：Joomla Extension - joomboost.com - SQL injection via synchronized Google event titles in Easy Services Booking extension 1.0.0-6.2.3 - Titles of events from a linked Google calendar were used in SQL queries without proper escaping, leading to SQL injection.

### 54. CVE-2026-136384｜joomboost.com / JoomMap extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T20:17:54.950)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T20:17:54.950 / 2026-12-07T23:17:39.857
- **官方描述（原文）**：Joomla Extension - joomboost.com - Unrestricted file upload in site form in JoomMap extension 1.0.0-6.0.1 - Image uploads from the site form did not validate file type, size and content, allowing upload of files with dangerous types.

### 55. CVE-2026-136379｜joomboost.com / JoomMap extension for Joomla
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T20:17:54.363)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T20:17:54.363 / 2026-12-07T23:17:39.310
- **官方描述（原文）**：Joomla Extension - joomboost.com - Unauthenticated SQL injection in JoomMap extension 1.0.0-6.0.1 - SEF URL segments and the location type list were not properly validated before being used in SQL queries, allowing unauthenticated SQL injection.

### 56. CVE-2026-133539｜Mogh Tech / Komodo Periphery
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:09.663)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:09.663 / 2026-12-07T18:17:51.947
- **官方描述（原文）**：Mogh Tech’s Komodo Periphery v1.19.5 does not require authentication on its HTTP JSON-RPC endpoint when no passkeys are configured, which is the shipped default (CWE-306). An unauthenticated remote attacker can run arbitrary commands as root inside Periphery, or open an interactive root terminal there. Where the Docker socket is mounted, the attacker may also be able to take control of the Docker host. This affects only end-of-life v1 releases. The endpoint was removed in Periphery v2.0.0. This record does not cover a separate authentication issue in v2 releases.

### 57. CVE-2026-133538｜Mogh Tech / Komodo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:09.463)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:09.463 / 2026-12-07T18:17:51.730
- **官方描述（原文）**：Mogh Tech's Komodo, versions 1.13.0 through 2.3.4, ships with a published default value for the secret used to sign login tokens (CWE-1392). If a deployment keeps that default, an unauthenticated attacker who knows the published value can create valid login tokens for any user, including Komodo's internal System user, and gain privileged access to the Komodo API without credentials. Deployments that set their own secret, or leave it empty so that Komodo generates a random one at startup, are not affected.

### 58. CVE-2026-133354｜Red Hat / Red Hat OpenShift Container Platform 4
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T11:17:35.690)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T11:17:35.690 / 2026-12-08T11:17:35.877
- **官方描述（原文）**：A privilege escalation flaw was found in OpenShift Operator Lifecycle Manager (OLMv0). When a ClusterServiceVersion lists a custom resource definition under customresourcedefinitions.owned, OLM generates a ClusterRole granting `admin`, `edit`, and `view` verbs on that CRD type. It labels the role to match Kubernetes’ aggregation rules for the built-in `admin` and `edit` ClusterRoles. Kubernetes’ RBAC aggregation controller folds the CRD’s permissions into those cluster-scoped `edit` and `admin` ClusterRoles. As a result, a tenant who already holds namespace-scoped `edit` or `admin` in one of those namespaces can therefore inherit the aggregated permissions, including rights over the operator’s custom resources. A namespace tenant could therefore leverage those aggregated permissions to provision Custom Resources (that could otherwise not reach) and, in specific operators scenarios, use those a privileges as a escalation mechanism to `cluster-admin`.

### 59. CVE-2026-130001｜mustache / mustache
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T19:17:30.770)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T19:17:30.770 / 2026-12-07T19:17:30.770
- **官方描述（原文）**：Mustache for Ruby is a logic-less template library for Ruby. Prior to 1.1.3, an attacker who controls a template string can chain built-in reflection and metaprogramming methods, including class, superclass and subclasses, to reach objects and functions not explicitly passed to the template. The advisory demonstrates arbitrary code execution in the Ruby application's context on Ruby 3.3 and later without additional dependencies or configuration, as well as file access and resource exhaustion. Additional methods provided by the application or installed gems can expand the attack surface. The advisory reports this issue fixed in version 1.1.3.

### 60. CVE-2026-129608｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T07:17:39.733)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T07:17:39.733 / 2026-12-08T07:17:39.733
- **官方描述（原文）**：Missing Authentication Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### 61. CVE-2026-129573｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T06:17:42.463)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T06:17:42.463 / 2026-12-08T06:17:42.463
- **官方描述（原文）**：SQL Injection Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### 62. CVE-2026-129572｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T06:17:42.303)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T06:17:42.303 / 2026-12-08T06:17:42.303
- **官方描述（原文）**：SQL Injection Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### 63. CVE-2026-129571｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:49.630)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:49.630 / 2026-12-08T05:18:49.630
- **官方描述（原文）**：Path Traversal Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### 64. CVE-2026-129570｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:49.410)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:49.410 / 2026-12-08T05:18:49.410
- **官方描述（原文）**：Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### 65. CVE-2026-129569｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:49.190)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:49.190 / 2026-12-08T05:18:49.190
- **官方描述（原文）**：Out-of-bounds Write Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### 66. CVE-2026-129568｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:48.950)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:48.950 / 2026-12-08T05:18:48.950
- **官方描述（原文）**：Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### 67. CVE-2026-129567｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:48.663)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:48.663 / 2026-12-08T05:18:48.663
- **官方描述（原文）**：SQL Injection Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### 68. CVE-2026-129566｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:48.170)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:48.170 / 2026-12-08T05:18:48.170
- **官方描述（原文）**：SQL Injection Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### 69. CVE-2026-129565｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T06:17:42.087)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T06:17:42.087 / 2026-12-08T06:17:42.087
- **官方描述（原文）**：Out-of-bounds Write Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11; JP1/IT Desktop Management - Manager: from 10-00 through 10-10-16; Job Management Partner 1/IT Desktop Management - Manager: from 10-01 through 10-10-16.

### 70. CVE-2026-129564｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:47.950)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:47.950 / 2026-12-08T05:18:47.950
- **官方描述（原文）**：Missing Authentication Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 12-10 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 12-10 before 13-50-07.

### 71. CVE-2026-129563｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:47.727)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:47.727 / 2026-12-08T05:18:47.727
- **官方描述（原文）**：Path Traversal Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 11-00 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07.

### 72. CVE-2026-129562｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:47.507)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:47.507 / 2026-12-08T05:18:47.507
- **官方描述（原文）**：Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### 73. CVE-2026-129561｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:47.260)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:47.260 / 2026-12-08T05:18:47.260
- **官方描述（原文）**：SQL Injection Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### 74. CVE-2026-129560｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:47.030)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:47.030 / 2026-12-08T05:18:47.030
- **官方描述（原文）**：External Control of File Name or Path Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### 75. CVE-2026-129559｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:46.740)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:46.740 / 2026-12-08T05:18:46.740
- **官方描述（原文）**：Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### 76. CVE-2026-129558｜Hitachi / JP1/IT Desktop Management 2 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T05:18:46.263)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T05:18:46.263 / 2026-12-08T05:18:46.263
- **官方描述（原文）**：Stack-based Buffer Overflow Vulnerability in JP1/IT Desktop Management 2. This issue affects JP1/IT Desktop Management 2 - Manager: from 10-50 before 13-50-07; JP1/IT Desktop Management 2 - Operations Director: from 11-01 before 13-50-07; Job Management Partner 1/IT Desktop Management 2 - Manager: from 10-50 through 10-50-11.

### 77. CVE-2026-125690｜TeamViewer / Full Client
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T10:17:23.153)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T10:17:23.153 / 2026-12-07T10:17:23.153
- **官方描述（原文）**：A chain of vulnerabilities in TeamViewer Remote, Tensor and ONE clients could allow an unauthenticated attacker to achieve remote code execution (RCE). Fixed versions are available for all affected products and platforms. Users are strongly advised to update immediately. Further technical details are withheld temporarily to reduce the risk of exploitation.

### 78. CVE-2026-124048｜Progress Software Corporation / WhatsUp Gold
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T17:17:39.063)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T17:17:39.063 / 2026-12-08T05:18:44.757
- **官方描述（原文）**：In Progress WhatsUp Gold versions prior to 26.1.0, an insecure deserialization vulnerability exists in a network service. An unauthenticated remote attacker can execute arbitrary code.

### 79. CVE-2026-120172｜SAP_SE / SAP HANA (network protocol handler)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T02:18:38.383)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T02:18:38.383 / 2026-12-08T02:18:38.383
- **官方描述（原文）**：SAP HANA allows an unauthenticated attacker with access to the SQL port(s) to leverage logical errors in memory management to cause a memory corruption. An unauthenticated attacker could exploit a crafted network request, resulting in an indexserver crash and could disclose up to 256 bytes from the network receive buffer causing high impact on confidentiality and availability. Integrity is not impacted.

### 80. CVE-2026-120171｜SAP_SE / SAP Commerce Cloud (yForms)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T02:18:38.223)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T02:18:38.223 / 2026-12-08T02:18:38.223
- **官方描述（原文）**：A configuration issue in affected SAP Commerce Cloud deployments resulted in unintended external access to a component within the environment. An unauthenticated attacker could use this access to perform unauthorized operations, including modifications to content, potentially resulting in a high impact on the Confidentiality, Integrity, and Availability of the application.

### 81. CVE-2026-120166｜SAP_SE / SAP Cloud SDK for JavaScript OpenAPI Generator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T02:18:37.567)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T02:18:37.567 / 2026-12-08T02:18:37.567
- **官方描述（原文）**：The SAP Cloud SDK for JavaScript OpenAPI Generator contains a code injection vulnerability when processing specially crafted OpenAPI specifications. The operation.pathPattern value is interpolated directly into a generated JavaScript string without escaping, allowing arbitrary JavaScript injection. This vulnerability can lead to OS command execution, access to environment variables and credentials, and modification of accessible files.

### 82. CVE-2026-120164｜SAP_SE / SAP Kyma API Gateway
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T07:17:38.337)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T07:17:38.337 / 2026-12-08T07:17:38.337
- **官方描述（原文）**：SAP Kyma API Gateway does not correctly enforce authorization rules when certain routing configurations overlap. An unauthenticated attacker could send specially crafted requests to reach protected functionality that should otherwise require authentication. Successful exploitation could allow the attacker to read sensitive backend data and modify records, resulting in a high impact on confidentiality and integrity. There is no impact on availability.

### 83. CVE-2026-120161｜SAP_SE / SAP Web Dispatcher (SAP Extended Passport (EPP) Processing)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T02:18:36.890)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T02:18:36.890 / 2026-12-08T05:18:42.740
- **官方描述（原文）**：A memory corruption vulnerability in the Extended Passport Protocol (EPP) processing library also exists in SAP Web Dispatcher. With a specific undocumented configuration, under specific conditions, an unauthenticated attacker could exploit a crafted network request containing a malformed EPP header, potentially resulting in undefined behavior and abnormal program termination. Successful exploitation may have a high impact on the confidentiality, integrity, and availability of the application.

### 84. CVE-2026-115666｜Hitachi / JP1/Automatic Job Management System 3 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T09:18:04.140)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T09:18:04.140 / 2026-12-08T09:18:04.140
- **官方描述（原文）**：Stack-based Buffer Overflow Vulnerability in JP1/Automatic Job Management System 3. This issue affects JP1/Automatic Job Management System 3 - Manager: from 11-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 11-00 before 13-50-32.

### 85. CVE-2026-115659｜Hitachi / JP1/Automatic Job Management System 3 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T06:17:41.820)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T06:17:41.820 / 2026-12-08T06:17:41.820
- **官方描述（原文）**：Stack-based Buffer Overflow Vulnerability in JP1/Automatic Job Management System 3. This issue affects JP1/Automatic Job Management System 3 - Manager: from 10-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 10-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent Minimal Edition: from 11-50 before 13-50-32.

### 86. CVE-2026-115306｜Hitachi / JP1/Integrated Management 3 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T09:18:02.563)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T09:18:02.563 / 2026-12-08T09:18:02.563
- **官方描述（原文）**：External Control of File Path Vulnerability in JP1 Products. This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Manager: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent: from 13-00 before 13-50-32; JP1/Automatic Job Management System 3 - Agent Minimal Edition: from 13-00 before 13-50-32; JP1/Base: from 11-00 before 12-50-71.

### 87. CVE-2026-114771｜Hitachi / Hitachi Advanced Database
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T09:18:00.920)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T09:18:00.920 / 2026-12-08T09:18:00.920
- **官方描述（原文）**：Authentication Bypass Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder. This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 02-01 before 05-10-/F.

### 88. CVE-2026-114766｜Hitachi / Hitachi Advanced Database
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T09:18:00.130)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T09:18:00.130 / 2026-12-08T09:18:00.130
- **官方描述（原文）**：Out-of-bounds Read Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder. This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 03-00 before 05-10-/F.

### 89. CVE-2026-114765｜Hitachi / Hitachi Advanced Database
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T09:17:59.973)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T09:17:59.973 / 2026-12-08T09:17:59.973
- **官方描述（原文）**：Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder. This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 02-02 before 05-10-/F.

### 90. CVE-2026-114748｜Hitachi / Hitachi Advanced Database
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T09:17:57.300)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T09:17:57.300 / 2026-12-08T09:17:57.300
- **官方描述（原文）**：Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder. This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 04-00 before 05-10-/F.

### 91. CVE-2026-114747｜Hitachi / Hitachi Advanced Database
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T09:17:57.140)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T09:17:57.140 / 2026-12-08T09:17:57.140
- **官方描述（原文）**：Out-of-bounds Write Vulnerability in Hitachi Advanced Database and Hitachi Advanced Data Binder. This issue affects Hitachi Advanced Database: from 06-00 before 06-03-/A; Hitachi Advanced Data Binder: from 04-00 before 05-10-/F.

### 92. CVE-2026-113479｜Metz / EWIO2-M
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T11:17:33.863)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T11:17:33.863 / 2026-12-08T11:17:33.863
- **官方描述（原文）**：The API compares an authentication hash using the loose equality operator instead of a strict, constant-time comparison. If the computed hash takes a specially formatted numeric-string form, which is not under the attacker's control, an unauthenticated remote attacker can bypass authentication, resulting in a total loss of confidentiality, integrity and availability.

### 93. CVE-2026-113476｜Metz / EWIO2-M
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T11:17:33.310)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T11:17:33.310 / 2026-12-08T11:17:33.310
- **官方描述（原文）**：The API accepts unencrypted HTTP connections and does not enforce HTTPS by default. An unauthenticated remote attacker in a man-in-the-middle position, e.g. via a mirror port of a network switch, can read and modify API traffic including authentication credentials, resulting in a high loss of confidentiality and integrity.

### 94. CVE-2026-113473｜Metz / EWIO2-M
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T11:17:32.597)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T11:17:32.597 / 2026-12-08T11:17:32.597
- **官方描述（原文）**：An SQL injection in the session-token validation of the websocket control back ends allows an unauthenticated remote attacker to bypass the session check with a crafted session token and inject authorization data. This results in unauthorized access to the control interfaces of the device and a total loss of confidentiality, integrity and availability.

### 95. CVE-2026-110389｜Hitachi / JP1/SNMP System Observer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T07:17:38.073)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T07:17:38.073 / 2026-12-08T07:17:38.073
- **官方描述（原文）**：Stack-based Buffer Overflow Vulnerability in JP1/SNMP System Observer. This issue affects JP1/SNMP System Observer: from 11-00 before 13-00-03.

### 96. CVE-2026-110388｜Hitachi / JP1/File Transmission Server/FTP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T07:17:37.823)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T07:17:37.823 / 2026-12-08T07:17:37.823
- **官方描述（原文）**：Path Traversal Vulnerability in JP1/File Transmission Server/FTP. This issue affects JP1/File Transmission Server/FTP: from 11-00 before 13-00-06.

### 97. CVE-2026-110387｜Hitachi / JP1/File Transmission Server/FTP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T07:17:37.520)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T07:17:37.520 / 2026-12-08T07:17:37.520
- **官方描述（原文）**：Improper Validation of Specified Quantity in Input Vulnerability in JP1/File Transmission Server/FTP. This issue affects JP1/File Transmission Server/FTP: from 11-00 before 13-00-06.

### 98. CVE-2026-110386｜Hitachi / JP1/SNMP System Observer - Agent for Process
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T07:17:37.247)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T07:17:37.247 / 2026-12-08T07:17:37.247
- **官方描述（原文）**：Heap-based Buffer Overflow Vulnerability in JP1/SNMP System Observer - Agent for Process. This issue affects JP1/SNMP System Observer - Agent for Process: from 11-00 before 12-00-03.

### 99. CVE-2026-109865｜Hitachi / JP1/Integrated Management 3 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T06:17:40.950)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T06:17:40.950 / 2026-12-08T06:17:40.950
- **官方描述（原文）**：Cross-Site Request Forgery Vulnerability in JP1/Integrated Management 3 - Manager and JP1/Integrated Management 2 - Manager. This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71.

### 100. CVE-2026-107475｜Hitachi / JP1/Integrated Management 3 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T06:17:40.793)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T06:17:40.793 / 2026-12-08T06:17:40.793
- **官方描述（原文）**：URL Redirection to Untrusted Site Vulnerability in JP1/Integrated Management 3 - Manager and JP1/Integrated Management 2 - Manager. This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71.

### 101. CVE-2026-107473｜Hitachi / JP1/Integrated Management 3 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T06:17:40.640)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T06:17:40.640 / 2026-12-08T06:17:40.640
- **官方描述（原文）**：Server-Side Request Forgery Vulnerability in JP1/Integrated Management 3 - Manager and JP1/Integrated Management 2 - Manager. This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-50 before 12-50-71.

### 102. CVE-2026-107440｜Hitachi / JP1/Integrated Management 3 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T07:17:35.460)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T07:17:35.460 / 2026-12-08T07:17:35.460
- **官方描述（原文）**：Path Traversal Vulnerability in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management - Manager. This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71; JP1/Integrated Management - Manager: from 11-00 before 11-50-51.

### 103. CVE-2026-107439｜Hitachi / JP1/Integrated Management 3 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T07:17:35.207)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T07:17:35.207 / 2026-12-08T07:17:35.207
- **官方描述（原文）**：Path Traversal Vulnerability in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management - Manager. This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71; JP1/Integrated Management - Manager: from 11-00 before 11-50-51.

### 104. CVE-2026-107438｜Hitachi / JP1/Integrated Management 3 - Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T07:17:34.933)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T07:17:34.933 / 2026-12-08T07:17:34.933
- **官方描述（原文）**：OS Command Injection Vulnerability in JP1/Integrated Management 3 - Manager, JP1/Integrated Management 2 - Manager and JP1/Integrated Management - Manager. This issue affects JP1/Integrated Management 3 - Manager: from 13-00 before 13-50-32; JP1/Integrated Management 2 - Manager: from 12-00 before 12-50-71; JP1/Integrated Management - Manager: from 11-00 before 11-50-51.

### 105. CVE-2026-104088｜openbao / openbao
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T19:17:27.190)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T19:17:27.190 / 2026-12-07T20:17:52.893
- **官方描述（原文）**：OpenBao is an open source identity-based secrets management system. Prior to 2.6.2, non-HTTP requests created through inline authentication or workflows did not validate the operation type. Certain internal operations handled as login requests could issue tokens, and identity entity resolution could attach policies to those tokens. Community-maintained plugins did not resolve policies for internal operations, limiting token scope by default. This issue is fixed in version 2.6.2.

### 106. CVE-2026-84362｜gogs / gogs
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T21:17:52.117)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 4.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T21:17:52.117 / 2026-12-07T22:19:04.843
- **官方描述（原文）**：Gogs is an open source self-hosted Git service. Prior to 0.14.4-rc.1, an authenticated user with read access to a repository can supply a crafted revision to repository API endpoints that reach CatFileCommit and RevParse. Affected endpoints include GET /api/v1/repos/:owner/:repo/contents, PUT /api/v1/repos/:owner/:repo/contents/*, GET /api/v1/repos/:owner/:repo/git/trees/:sha, GET /api/v1/repos/:owner/:repo/git/blobs/:sha, GET /api/v1/repos/:owner/:repo/commits/:sha, and GET /api/v1/repos/:owner/:repo/raw/*. RevParse passes the revision to git rev-parse, where a leading option can be interpreted as a Git command option rather than a revision. The resulting server-side error logs can reveal repository filesystem paths and configuration details; the API response is generic and reading the information requires access to the logs. Direct code execution or file writes are not established for this command. The fix is included in 0.14.4-rc.1.

### 107. CVE-2026-147168｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T11:17:39.443)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T11:17:39.443 / 2026-12-08T11:17:39.550
- **官方描述（原文）**：MISP contains an authorization bypass in the handling of galaxy cluster relations that allows an authenticated user with galaxy editor privileges to modify galaxy clusters belonging to other organisations. When creating a galaxy cluster relation, the application accepted a user-supplied cluster reference that could be a full record object rather than a simple identifier. The authorization logic trusted the organisation and cluster identifiers contained in that supplied object instead of verifying them against stored data, allowing the authorization check to be bypassed. Preconditions: - The attacker must be an authenticated user holding galaxy editor permissions. - The attacker must supply a crafted cluster reference containing another organisation's cluster identifier. Security impact: - An attacker can add relations to galaxy clusters owned by other organisations. - An attacker can bump the version of, and unpublish, arbitrary galaxy clusters. - The impact is on data integrity within the galaxy cluster subsystem; no confidentiality or availability impact is evidenced by the patch. Affected: MISP prior to 2.5.54.

### 108. CVE-2026-147021｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:10.230)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:10.230 / 2026-12-08T10:17:10.333
- **官方描述（原文）**：MISP is an open source platform for sharing threat intelligence. In affected versions the access-control configuration for the events controller marked the import-module and module-result-handling actions as open to every role and authentication key (wildcard rule). Because of this overly permissive rule, principals that should not be able to add data — read-only users and read-only API keys, whose permissions are zeroed at login — could still invoke these actions and, through freetext-format import modules, create event proposals (shadow attributes). The comparable freetext import actions already required the add permission, so this was an inconsistent authorization gap in the role-based access model rather than a missing framework. Impact: - Read-only users and read-only API keys can create event proposals they are not authorized to add, a privilege-boundary violation affecting integrity. Affected versions: MISP prior to 2.5.54.

### 109. CVE-2026-147020｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:10.020)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 4.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:10.020 / 2026-12-08T10:17:10.130
- **官方描述（原文）**：MISP contains a reflected cross-site scripting vulnerability in the object row retrieval endpoint. A user-supplied route parameter is embedded into an inline script block using only HTML escaping, which does not neutralize JavaScript-significant characters such as brackets and parentheses. An attacker can craft a malicious URL that, when followed by an authenticated user with permissions to add objects, causes arbitrary JavaScript to execute in the victim's browser context. This may allow session hijacking, unauthorized actions, or data exfiltration within the scope of the victim's privileges. Affected version: MISP < 2.5.54

### 110. CVE-2026-147019｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:09.800)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:09.800 / 2026-12-08T10:17:09.907
- **官方描述（原文）**：MISP's galaxy cluster and galaxy edit endpoints authorized the record identified in the request URL but then saved the record named by the UUID supplied in the request body. The body UUID was resolved by the underlying model without any visibility or authorization check, so the record that was actually modified could differ from the record that was authorized. An authenticated user holding sync or galaxy-editor privileges could therefore target an arbitrary galaxy cluster or galaxy by supplying its UUID in the request body. This allowed a sync account to rewrite, re-share, or empty any locked galaxy cluster, including clusters that were not visible to it, and to make equivalent unauthorized changes to galaxies. Affected versions: MISP prior to 2.5.54.

### 111. CVE-2026-147015｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:08.800)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:08.800 / 2026-12-08T10:17:08.923
- **官方描述（原文）**：MISP's bulk galaxy element deletion functionality improperly enforces authorization when processing user-supplied selections. When a bulk deletion request contains a nested list of element identifiers, the application authorizes the request based on the first identifier but then deletes every identifier contained in the submitted structure. Preconditions: - The attacker holds an authenticated MISP account with galaxy editor permissions. - The attacker can supply element identifiers belonging to other organisations. Impact: - An authenticated galaxy editor can delete galaxy elements owned by other organisations, resulting in unauthorised data deletion and cross-organisation integrity loss. Affected version: MISP prior to 2.5.54.

### 112. CVE-2026-147014｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:08.533)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:08.533 / 2026-12-08T10:17:08.673
- **官方描述（原文）**：The attributes/removeTag endpoint in MISP contains an authorization bypass that allows an authenticated user with tagger privileges to remove tags from attributes belonging to other organizations, including hidden attributes. The endpoint authorizes the attribute identified by the route parameter but then uses a different attribute identifier from the request body when the route parameter is not numeric. A route value such as "5x" passes the authorization check because the database interprets it as the leading integer, but the subsequent tag removal operation uses the attacker-controlled identifier from the request body. Preconditions: - The attacker must be an authenticated user with tagger permissions - The attacker must be able to send crafted requests to the endpoint Security impact: - An attacker can remove tags from any attribute, including those of other organizations and hidden attributes - Unauthorized tag removal does not trigger synchronization, making changes harder to detect - This constitutes a horizontal privilege escalation within the tagger role Affected version: MISP < 2.5.54

### 113. CVE-2026-147007｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:06.873)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:06.873 / 2026-12-08T10:17:06.987
- **官方描述（原文）**：MISP contained a vulnerability where form security (CSRF protection) and current-password confirmation were waived based on request characteristics that an attacker could control, rather than on whether an API key had actually authenticated the request. The vulnerable behavior: - The application checked whether a request "looked like" it carried an API key by examining header values for a 40-character alphanumeric pattern - A cross-origin page could control the Accept header (which is CORS-safelisted and does not trigger a preflight) and the URL suffix, making the request appear to be an API call - When this heuristic check passed, CSRF protection was disabled and current-password confirmation was skipped - This allowed a malicious cross-origin page to drive state changes on a victim's authenticated browser session Preconditions: - The victim must have an active authenticated session in MISP - The victim must visit a malicious cross-origin page controlled by the attacker - The attacker must be able to deliver the page to the victim (typical CSRF vector) Security impact: - An attacker could perform actions on behalf of an authenticated user without CSRF protection - Current-password confirmation could be bypassed, allowing password changes without knowing the current password - The impact depends on the privileges of the compromised session Affected versions: MISP < 2.5.54

### 114. CVE-2026-147006｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:06.643)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:06.643 / 2026-12-08T10:17:06.760
- **官方描述（原文）**：The servers/cspReport endpoint in MISP accepts Content Security Policy violation reports from unauthenticated clients. The endpoint decoded and pretty-printed the submitted JSON body before applying a 1 kB truncation to the logged output. A remote unauthenticated attacker could submit a deeply nested JSON structure that, when pretty-printed by the server, expanded approximately a thousandfold in memory before the truncation was applied. This memory amplification could be exploited to exhaust server memory and cause a denial of service. Preconditions: - The target MISP instance must have the servers/cspReport endpoint accessible (the endpoint is explicitly configured to work without authentication) - The attacker must be able to send HTTP POST requests to the endpoint Affected versions: MISP prior to 2.5.54

### 115. CVE-2026-147003｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:06.163)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:06.163 / 2026-12-08T10:17:06.280
- **官方描述（原文）**：MISP contains an authorization vulnerability in its sharing group access control. When a sharing group identifier is supplied as a fractional (floating-point) value in request data, the authorization cache is consulted using the truncated integer portion of the value, which can match a group the user is authorized for, while the database subsequently rounds the value into a different adjacent sharing group. This allows an authenticated user to place data into a sharing group they are not authorized to use. Additionally, module results processing did not verify that the user was authorized to use the specified sharing group, allowing any sharing group to be used without authorization checks. Affected versions: MISP prior to 2.5.54.

### 116. CVE-2026-147001｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:05.903)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:05.903 / 2026-12-08T10:17:06.033
- **官方描述（原文）**：MISP contains an authorization weakness in the check applied when an existing sharing group is updated. The check verified only that the acting user belonged to the organization that owns the sharing group, without requiring the dedicated sharing-group management permission. As a result, an authenticated user of the owning organization who lacks the sharing-group permission could rename a sharing group or widen its scope (adding organizations, altering roaming/releasability settings) by importing an event or element that carries a crafted sharing-group block. The import path reached the same update authorization check and therefore accepted the change. This is an authorization bypass that lets a lower-privileged organizational member modify sharing-group configuration they should not manage. Widening a sharing group can expose events to organizations that were not intended to receive them, creating a confidentiality impact. Affected versions: MISP before 2.5.54.

### 117. CVE-2026-147000｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:05.723)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:05.723 / 2026-12-08T10:17:05.843
- **官方描述（原文）**：MISP is an open-source threat intelligence platform. A vulnerability exists where a read-only API key is not restricted from modifying account recovery fields, specifically the email address, GPG public key, and S/MIME certificate. These fields control how password resets are delivered and how encrypted data is protected. An authenticated user holding a read-only API key could submit changes to these fields through the user profile editing functionality, potentially enabling account takeover through email redirection or interception of encrypted communications through key substitution. The remainder of the profile stays self-manageable for read-only key holders. Affected versions: MISP prior to 2.5.54.

### 118. CVE-2026-146999｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T10:17:05.490)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:05.490 / 2026-12-08T10:17:05.607
- **官方描述（原文）**：MISP contained an authorization bypass in its tag attachment mechanism for attributes. When tags were attached to attributes by numeric ID (through tag_ids, an AttributeTag list, or a Tag.id field in request data), the organization-level tag restriction checks were not applied. This allowed authenticated users with tagger permissions to attach tags that were restricted to other organizations, bypassing data segregation controls that are intended to limit tag usage to specific organizational scopes. The vulnerability affected attribute add, edit, object, and module-result save operations. Tags supplied by numeric ID were attached without verifying whether the requesting user was permitted to use them, while tags supplied by name correctly went through the restriction lookup. Affected: MISP prior to 2.5.54

### 119. CVE-2026-146753｜jgraph / draw.io
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T19:17:39.923)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T19:17:39.923 / 2026-12-07T20:18:10.260
- **官方描述（原文）**：draw.io before 31.3.1 contains an information disclosure vulnerability in Graph.isStyleAllowed that allows attackers to trigger external requests by using CSS image-set() in diagram label styles. Attackers can craft diagrams that leak viewer IP addresses and User-Agents, or leak CSRF and session tokens via conditional selectors when rendered through GraphViewer.

### 120. CVE-2026-146657｜hs-web / hsweb-framework
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:53.577)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:53.577 / 2026-12-07T18:18:02.540
- **官方描述（原文）**：hsweb-framework before 5.0.2 contains an unrestricted file upload vulnerability in FileUploadProperties.denied() that allows users with upload-static permission to bypass extension deny-lists using trailing path separators. Attackers can upload filenames like x.jsp/ through POST /file/static so java.io.File strips the separator, storing denied types that may execute if served by an executing engine.

### 121. CVE-2026-146653｜zalando / skipper
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:52.793)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:52.793 / 2026-12-07T18:18:02.280
- **官方描述（原文）**：Skipper before 0.29.0 contains a missing authentication vulnerability in its swim-based swarm gossip that allows unauthenticated attackers with access to the swarm port to forge shared state by joining the memberlist cluster without a SecretKey or Keyring. Attackers can inject sharedValue messages with forged Source, Key, and timestamp values to bypass cluster rate limits or deny legitimate requests.

### 122. CVE-2026-146630｜pandora-analysis / pandora
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:51.820)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:51.820 / 2026-12-07T15:22:51.820
- **官方描述（原文）**：Pandora exposes two unauthenticated credential-checking paths in its web interface: the admin login form handled by POST /admin (website/web/__init__.py) and the token endpoint GET /api/get_token (website/web/generic_api.py). Both validate credentials with the same expression: 'if username in users_table and check_password_hash(users_table[username]["password"], password)'. Because the logical AND short-circuits, a username that is absent from the users table never reaches check_password_hash, while a username that exists triggers a full password-hash verification. Stored passwords are produced by werkzeug's generate_password_hash() without an explicit method argument, so the default (scrypt) is used and verification is comparatively expensive; the cost difference between a dictionary membership test and a scrypt verification is large enough to be measured remotely. An unauthenticated attacker can therefore submit candidate usernames to either endpoint and separate existing accounts from non-existent ones by response latency, even though the response body and status code are identical for both failures (401 'User/Password invalid.'). Before this change neither path limited the number of failed attempts, so the same endpoints also permit unbounded online password guessing against the operator-defined accounts, including the 'admin' account that can read every task, every role and every observable. Preconditions: network access to the web interface, no credentials, no user interaction, and a users table configured in generic.json (Pandora has no self-registration, so the valid username set is small and worth confirming before a password attack). Security impact: unauthenticated confirmation of valid usernames (one bit of information per request, disclosed through timing rather than through the response body) and unthrottled credential guessing that can narrow or automate an attack against real accounts. The patch analysed here adds per-client-IP rate limiting for both paths, which raises the cost of large-scale guessing and enumeration, but it does not equalise the work performed for unknown versus known usernames, so the timing distinction remains observable below the configured threshold.

### 123. CVE-2026-146600｜warp-tech / Warpgate
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:48.737)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:48.737 / 2026-12-07T16:18:18.707
- **官方描述（原文）**：Warpgate before 0.31.1 contains a resource exhaustion vulnerability in _auth_publickey_offer that allows unauthenticated attackers to trigger database or LDAP lookups for every offered SSH public key. Attackers can send an unlimited stream of public-key offers, which bypass login protection and IP blocking, to exhaust backend database or LDAP resources.

### 124. CVE-2026-146594｜FreeRDP / FreeRDP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:47.447)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:47.447 / 2026-12-07T15:22:47.630
- **官方描述（原文）**：FreeRDP 2.0.0 before 3.34.0 contains a heap-based buffer overflow in freerdp_dsp_decode_mp3 that allows malicious RDP servers to corrupt client memory by sending oversized MP3 audio. Attackers can send an rdpsnd Wave PDU with roughly 30 KiB of low-bitrate MP3 so LAME writes attacker-chosen samples past the PCM heap buffer on clients with sound redirection enabled.

### 125. CVE-2026-146576｜teelur / budget-board
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:45.220)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:45.220 / 2026-12-07T17:18:05.060
- **官方描述（原文）**：Budget Board before 3.9.4 contains a server-side request forgery vulnerability that allows authenticated users to make the server request internal hosts by supplying a crafted base64-encoded setupToken to PUT /api/SimpleFin/UpdateAccessToken. Attackers can trigger blind POST and GET requests to loopback, private network, and cloud metadata addresses and enumerate internal hosts and ports through differing error responses.

### 126. CVE-2026-146575｜ellite / Wallos
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:45.010)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:45.010 / 2026-12-07T17:18:04.890
- **官方描述（原文）**：Wallos 5.10.0 before 5.13.1 contains an insecure direct object reference vulnerability in endpoints/subscription/add.php that allows authenticated users to modify other users' subscription links by supplying a foreign subscription id. Attackers can submit sequential subscription ids to replace or erase payer and category assignments in the subscription_payers and subscription_categories tables.

### 127. CVE-2026-146439｜pandora-analysis / pandora
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T09:18:52.777)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00719 / percentile=0.55336
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T09:18:52.777 / 2026-12-07T09:18:52.777
- **官方描述（原文）**：Pandora's web interface exposes two task-scoped routes, /observables/{task_id} and /extracted/{task_id}, that render sensitive analysis data without performing any authorization check. The html_observables handler renders every observable extracted from a submission (domains, URLs, IP addresses, mail addresses, hashes, and their matched warning lists), and the html_extracted handler renders every file carved out of a submission (original filename, size, sha256). Both handlers call update_user_role, which assigns the caller's role but does not enforce any capability check, and neither route carries a login_required decorator. Because the application's before_request hook logs in every unauthenticated request as a fresh User with the 'other' role, anonymous visitors can access these routes. The 'other' role in the shipped role table denies list_observables, read_analysis, and download_images — the exact capabilities that would have gated this data. Task identifiers are the file SHA-256 of the submission, so an attacker who knows or can enumerate a task UUID can retrieve the full investigative output and extracted file inventory via plain GET requests without authentication. The api_task_download route also lacked an authorization check before the patch, though it had a partial capability check for image downloads only.

### 128. CVE-2026-145882｜Zhouc02 / PHP_Library_Management_System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T11:17:33.690)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T11:17:33.690 / 2026-12-07T17:18:03.627
- **官方描述（原文）**：A weakness has been identified in Zhouc02 PHP_Library_Management_System up to aa983c2944e9aba29ef6184cd685d6424c4df491. This vulnerability affects unknown code of the file changeAct.php. Executing a manipulation can lead to sql injection. The attack may be launched remotely. The exploit has been made available to the public and could be used for attacks. The project was informed of the problem early through an issue report but has not responded yet.

### 129. CVE-2026-145881｜SourceCodester / Student Grading System with Report Card and Gwa
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T10:17:25.673)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T10:17:25.673 / 2026-12-07T16:18:17.640
- **官方描述（原文）**：A security flaw has been discovered in SourceCodester Student Grading System with Report Card and Gwa 1.0. This affects an unknown part of the file database.sql. Performing a manipulation results in information disclosure. The attack may be initiated remotely. The exploit has been released to the public and may be used for attacks.

### 130. CVE-2026-145879｜ngzxing / IntellectKindergarten_Managamenet_System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T10:17:25.113)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T10:17:25.113 / 2026-12-07T17:18:03.397
- **官方描述（原文）**：A vulnerability was determined in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. Affected by this vulnerability is an unknown functionality of the file loginTeacProcess.php. This manipulation of the argument ic causes sql injection. The attack can be initiated remotely. The exploit has been publicly disclosed and may be utilized. Continious delivery with rolling releases is used by this product. Therefore, no version details of affected nor updated releases are available. The project was informed of the problem early through an issue report but has not responded yet.

### 131. CVE-2026-145877｜D-Link / DIR-842R5
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T09:18:52.000)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.7 (MEDIUM)
- **EPSS**：0.00777 / percentile=0.57303
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T09:18:52.000 / 2026-12-07T15:22:40.790
- **官方描述（原文）**：A vulnerability has been found in D-Link DIR-842R5 4.5.1. This impacts the function GetSetDBValue of the file /sbin/tr069 of the component TR-069/CWMP. The manipulation of the argument Device.Services.TR069.ManagementServer.URL leads to null pointer dereference. It is possible to initiate the attack remotely. The exploit has been disclosed to the public and may be used.

### 132. CVE-2026-145867｜eosphoros-ai / DB-GPT
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T09:18:49.057)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.5 (MEDIUM)
- **EPSS**：0.004 / percentile=0.36394
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T09:18:49.057 / 2026-12-07T17:18:02.700
- **官方描述（原文）**：A flaw has been found in eosphoros-ai DB-GPT up to 0.8.2. Affected is the function get_db_list/update_db_info of the file packages/dbgpt-serve/src/dbgpt_serve/datasource/manages/connect_config_db.py of the component Datasource Registry Dao. This manipulation of the argument user_id/db_name causes sql injection. It is possible to initiate the attack remotely. The exploit has been published and may be used. Upgrading to version 0.8.3 is able to address this issue. Patch name: 697195d95c98ee74e5441a56f0c36a05329d5dad. Upgrading the affected component is recommended.

### 133. CVE-2026-142597｜Automattic / mongoose
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T21:17:46.190)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T21:17:46.190 / 2026-12-07T21:17:46.410
- **官方描述（原文）**：Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment. Prior to 6.13.14, 7.8.14, 8.24.10, and 9.12.2, applications that pass user-controlled projections to select(), find(filter, projection), or query projection options can expose fields when sanitizeProjection converts only strings and passes object or array expressions through to MongoDB. Expressions can copy protected field values under another key, including through nested objects and $slice, or reveal index and sort keys through $meta. A $function expression can execute server-side JavaScript and consume CPU when MongoDB permits it. Separately, an $elemMatch projection cast error can cause the entire projection to be dropped, returning fields excluded by select: false even when sanitizeProjection is not enabled. The vulnerability is fixed in versions 6.13.14, 7.8.14, 8.24.10, and 9.12.2.

### 134. CVE-2026-141401｜fb55 / css-what
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T21:17:45.970)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T21:17:45.970 / 2026-12-07T22:19:02.417
- **官方描述（原文）**：css-what is a CSS selector parser. From 3.0.0 until 8.1.0, applications that parse untrusted selectors and emit them into a stylesheet can allow attacker-controlled CSS rule boundaries to change rules outside the intended selector scope. The parser accepts raw rule delimiters in names, and stringify removes necessary escapes from names containing those characters. This issue is fixed in version 8.1.0.

### 135. CVE-2026-141398｜CarbonPHP / carbon
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T18:17:56.423)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T18:17:56.423 / 2026-12-07T19:17:32.710
- **官方描述（原文）**：Carbon is an international PHP extension for DateTime. From 2.0.0 until 3.15.2, Carbon::isoFormat() and Carbon::translatedFormat() in src/Carbon/Traits/Date.php process long user-controlled date format strings with quadratic work. Repeated multibyte string scans and, for format tokens and macros, repeated copying and splicing of the format can hold a PHP worker busy and cause denial of service. format() is also affected when an application configures either method as its format function. Fixed developer-defined formats, native formatting, and createFromIsoFormat() are not affected by this reported path. This issue is fixed in version 3.15.2.

### 136. CVE-2026-133543｜Mogh Tech / Komodo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T15:22:10.283)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T15:22:10.283 / 2026-12-07T15:22:10.413
- **官方描述（原文）**：Mogh Tech's Komodo v2.3.4 and earlier versions send login tokens in cleartext (CWE-319) when Core is exposed over plain HTTP without a proxy that enforces HTTPS. Komodo does not enforce TLS at the Core level itself, and the shipped example configuration permits plain-HTTP exposure. A network observer on the path between a client and Core could capture a login token and reuse it with that user's permissions until it expires, which by default is 24 hours.

### 137. CVE-2026-129298｜ihor-sokoliuk / mcp-searxng
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T21:17:44.343)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T21:17:44.343 / 2026-12-07T22:18:59.087
- **官方描述（原文）**：mcp-searxng is a Model Context Protocol server that gives AI assistants web search and URL-reading capabilities through SearXNG. Prior to 1.12.0, credentials embedded in SEARXNG_URL are included without redaction in stderr when the STDIO server starts and in MCP notifications/message logging notifications when a client connects. parseSearxngUrls() and getSearxngInstances() return raw values without applying redactSearxngInstanceUrl(). validateSearxngInstanceUrl() and validateEnvironment() construct and aggregate configuration errors that can expose the same values through logMessage() and JSON-RPC error responses. The affected code includes src/index.ts, src/searxng-instances.ts, src/logging.ts, src/error-handler.ts, and src/search.ts; .mcp/server.json marks the variable non-secret. A connected client or a party with access to captured server logs can obtain the Basic Authentication credentials and use them to access the configured SearXNG instance. This issue is fixed in version 1.12.0.

### 138. CVE-2026-146686｜Edimax / BR-6288ACL
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T22:19:02.910)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T22:19:02.910 / 2026-12-07T22:19:03.150
- **官方描述（原文）**：A vulnerability has been found in Edimax BR-6288ACL 1.12. This impacts an unknown function of the file /goform/formPortFw of the component Port Forwarding Page. The manipulation of the argument Comment leads to cross site scripting. The attack may be initiated remotely. The exploit has been disclosed to the public and may be used.

### 139. CVE-2026-145888｜Molunerfinn / PicGo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T12:18:29.207)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T12:18:29.207 / 2026-12-07T15:22:41.003
- **官方描述（原文）**：A vulnerability was determined in Molunerfinn PicGo up to 3.0.3. This impacts the function RemoteNoticeHandler.doActions of the file src/main/apis/app/remoteNotice/index.ts of the component Remote Notice Handler. Executing a manipulation can lead to open redirect. It is possible to launch the attack remotely. The exploit has been publicly disclosed and may be utilized. Upgrading to version 3.0.4 will fix this issue. This patch is called 01f86c175969f7a0a2cfbdcf3ad0634c47d009f0. Upgrading the affected component is recommended.

### 140. CVE-2026-145869｜itsourcecode / Restaurant Management System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T09:18:49.663)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00289 / percentile=0.22973
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T09:18:49.663 / 2026-12-07T16:18:17.157
- **官方描述（原文）**：A vulnerability was found in itsourcecode Restaurant Management System 1.0. Affected by this issue is some unknown functionality of the file admin/menu_update.php of the component Admin Menu Update Endpoint. Performing a manipulation of the argument ID results in sql injection. The attack can be initiated remotely. The exploit has been made public and could be used.

### 141. CVE-2026-145865｜eosphoros-ai / db-gpt
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T09:18:48.473)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：0.00287 / percentile=0.22736
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T09:18:48.473 / 2026-12-07T16:18:16.920
- **官方描述（原文）**：A security vulnerability has been detected in eosphoros-ai db-gpt up to 0.8.3. This affects the function resource_params_list of the file packages/dbgpt-app/src/dbgpt_app/openapi/api_v1/api_v1.py of the component OpenAPI v1 API. The manipulation leads to improper access controls. The attack is possible to be carried out remotely. The exploit has been disclosed publicly and may be used. The pull request to fix this issue awaits acceptance.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-145693｜Microsoft / Exchange Server
- **Title**：Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)、DELTA_NEW_KEV(+15)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=true / date_added=2026-12-07 / due_date=2026-12-10
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft Exchange Server contains an improper neutralization of input during web page generation vulnerability in Outlook on the web. An unauthenticated attacker can send a specially crafted email that, when viewed by a user in OWA, can execute attacker-controlled script in the user's session, allowing the attacker to read or send mail as that user.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-64854 | P3 / 38 | versity / versitygw | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147170 | P3 / 38 | MISP / MISP | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147017 | P3 / 38 | MISP / MISP | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-146996 | P3 / 38 | MISP / MISP | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-146430 | P3 / 38 | Lookyloo / lookyloo | v4.0 9.2 (CRITICAL) | 0.01053 / percentile=0.65549 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145894 | P3 / 38 | D-Link / DCS-6501LH | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145892 | P3 / 38 | D-Link / DCS-6501LH | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-119327 | P3 / 38 | astral-sh / uv | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-96782 | WATCH / 30 | dromara / MaxKey | v4.0 8.4 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-85281 | WATCH / 30 | florianholzapfel / express-restify-mongoose | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-84991 | WATCH / 30 | Secreto31126 / whatsapp-api-js | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-81193 | WATCH / 30 | nyaruka / phonenumbers | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-64853 | WATCH / 30 | versity / versitygw | v3.1 7.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-59972 | WATCH / 30 | ZJONSSON / node-unzipper | v3.1 8.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147022 | WATCH / 30 | MISP / MISP | v4.0 8.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147018 | WATCH / 30 | MISP / MISP | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147011 | WATCH / 30 | MISP / MISP | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-146750 | WATCH / 30 | GuppY Team / GuppY | v4.0 8.8 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-146662 | WATCH / 30 | danielhrisca / asammdf | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-146661 | WATCH / 30 | mdicio / chessimg2pos | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-146655 | WATCH / 30 | gramps-project / gramps-web-api | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-146609 | WATCH / 30 | kuaifan / DooTask | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-146601 | WATCH / 30 | isomorphic-git / isomorphic-git | v4.0 7.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-146598 | WATCH / 30 | warp-tech / Warpgate | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-146578 | WATCH / 30 | buggregator / trap | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-146441 | WATCH / 30 | Lookyloo / lookyloo | v4.0 8.3 (HIGH) | 0.00353 / percentile=0.30986 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-146432 | WATCH / 30 | pandora-analysis / pandora | v4.0 8.7 (HIGH) | 0.01057 / percentile=0.65662 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-145890 | WATCH / 30 | D-Link / DCS-6501LH | v4.0 8.9 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-102355 | WATCH / 30 | Phala-Network / dcap-qvl | v4.0 8.3 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：29。
- EPSS 未確認：27；Exploitation status 未確認：0。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-08T11:30:03.983257+00:00`；Delta generated at：`2026-12-08T11:30:03.983257+00:00`。

---

## 可驗證資料來源

- **CVE-2026-145693** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145693) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693) · [Vendor / Advisory (techcommunity.microsoft.com)](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588?utm_source=chatgpt.com) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-64854** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-64854)
- **CVE-2026-147170** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147170)
- **CVE-2026-147017** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147017)
- **CVE-2026-146996** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146996)
- **CVE-2026-146430** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146430) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-146430)
- **CVE-2026-145894** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145894)
- **CVE-2026-145892** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145892)
- **CVE-2026-119327** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119327)
- **CVE-2026-96782** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-96782)
- **CVE-2026-85281** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-85281)
- **CVE-2026-84991** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84991)
- **CVE-2026-81193** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-81193)
- **CVE-2026-64853** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-64853)
- **CVE-2026-59972** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-59972)
- **CVE-2026-147022** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147022)
- **CVE-2026-147018** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147018)
- **CVE-2026-147011** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147011)
- **CVE-2026-146750** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146750)
- **CVE-2026-146662** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146662)
- **CVE-2026-146661** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146661)
- **CVE-2026-146655** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146655)
- **CVE-2026-146609** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146609)
- **CVE-2026-146601** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146601)
- **CVE-2026-146598** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146598)
- **CVE-2026-146578** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146578)
- **CVE-2026-146441** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146441) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-146441)
- **CVE-2026-146432** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146432) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-146432)
- **CVE-2026-145890** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145890)
- **CVE-2026-102355** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102355)
- **CVE-2026-97388** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97388)
- **CVE-2026-96784** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-96784)
- **CVE-2026-96783** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-96783)
- **CVE-2026-96781** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-96781)
- **CVE-2026-86558** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-86558)
- **CVE-2026-82401** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82401)
- **CVE-2026-58922** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58922)
- **CVE-2026-146998** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146998)
- **CVE-2026-146758** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146758)
- **CVE-2026-146756** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146756)
- **CVE-2026-146751** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146751)
- **CVE-2026-146731** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146731)
- **CVE-2026-146610** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146610)
- **CVE-2026-146607** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146607)
- **CVE-2026-146463** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146463) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-146463)
- **CVE-2026-146462** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146462)
- **CVE-2026-145893** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145893)
- **CVE-2026-145737** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145737)
- **CVE-2026-142372** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142372)
- **CVE-2026-142119** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142119) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142119)
- **CVE-2026-142118** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142118) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142118)
- **CVE-2026-141995** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141995)
- **CVE-2026-137399** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137399)
- **CVE-2026-136384** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136384)
- **CVE-2026-136379** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136379)
- **CVE-2026-133539** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133539)
- **CVE-2026-133538** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133538)
- **CVE-2026-133354** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133354)
- **CVE-2026-130001** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130001)
- **CVE-2026-129608** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129608)
- **CVE-2026-129573** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129573)
- **CVE-2026-129572** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129572)
- **CVE-2026-129571** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129571)
- **CVE-2026-129570** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129570)
- **CVE-2026-129569** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129569)
- **CVE-2026-129568** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129568)
- **CVE-2026-129567** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129567)
- **CVE-2026-129566** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129566)
- **CVE-2026-129565** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129565)
- **CVE-2026-129564** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129564)
- **CVE-2026-129563** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129563)
- **CVE-2026-129562** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129562)
- **CVE-2026-129561** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129561)
- **CVE-2026-129560** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129560)
- **CVE-2026-129559** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129559)
- **CVE-2026-129558** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129558)
- **CVE-2026-125690** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125690)
- **CVE-2026-124048** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-124048)
- **CVE-2026-120172** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120172)
- **CVE-2026-120171** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120171)
- **CVE-2026-120166** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120166)
- **CVE-2026-120164** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120164)
- **CVE-2026-120161** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120161)
- **CVE-2026-115666** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115666)
- **CVE-2026-115659** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115659)
- **CVE-2026-115306** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115306)
- **CVE-2026-114771** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-114771)
- **CVE-2026-114766** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-114766)
- **CVE-2026-114765** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-114765)
- **CVE-2026-114748** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-114748)
- **CVE-2026-114747** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-114747)
- **CVE-2026-113479** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-113479)
- **CVE-2026-113476** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-113476)
- **CVE-2026-113473** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-113473)
- **CVE-2026-110389** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-110389)
- **CVE-2026-110388** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-110388)
- **CVE-2026-110387** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-110387)
- **CVE-2026-110386** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-110386)
- **CVE-2026-109865** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109865)
- **CVE-2026-107475** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107475)
- **CVE-2026-107473** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107473)
- **CVE-2026-107440** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107440)
- **CVE-2026-107439** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107439)
- **CVE-2026-107438** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107438)
- **CVE-2026-104088** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-104088)
- **CVE-2026-84362** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-84362)
- **CVE-2026-147168** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147168)
- **CVE-2026-147021** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147021)
- **CVE-2026-147020** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147020)
- **CVE-2026-147019** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147019)
- **CVE-2026-147015** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147015)
- **CVE-2026-147014** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147014)
- **CVE-2026-147007** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147007)
- **CVE-2026-147006** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147006)
- **CVE-2026-147003** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147003)
- **CVE-2026-147001** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147001)
- **CVE-2026-147000** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147000)
- **CVE-2026-146999** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146999)
- **CVE-2026-146753** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146753)
- **CVE-2026-146657** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146657)
- **CVE-2026-146653** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146653)
- **CVE-2026-146630** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146630)
- **CVE-2026-146600** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146600)
- **CVE-2026-146594** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146594)
- **CVE-2026-146576** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146576)
- **CVE-2026-146575** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146575)
- **CVE-2026-146439** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146439) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-146439)
- **CVE-2026-145882** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145882)
- **CVE-2026-145881** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145881)
- **CVE-2026-145879** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145879)
- **CVE-2026-145877** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145877) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145877)
- **CVE-2026-145867** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145867) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145867)
- **CVE-2026-142597** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142597)
- **CVE-2026-141401** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141401)
- **CVE-2026-141398** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141398)
- **CVE-2026-133543** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133543)
- **CVE-2026-129298** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129298)
- **CVE-2026-146686** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146686)
- **CVE-2026-145888** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145888)
- **CVE-2026-145869** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145869) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145869)
- **CVE-2026-145865** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145865) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145865)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
