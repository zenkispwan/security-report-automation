# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**131** 筆符合目前門檻的重要變化；事件統計：EXPLOITATION_CHANGED=13、NEW_CVE=118。
- Intelligence 候選：**30** 筆；P1 **0**、P2 **0**、P3 **2**、WATCH **28**。
- Baseline：state / generated_at=2026-12-08T11:30:03.983257+00:00 / available=true。
- 目前 compact intelligence 中沒有 P1 項目。

## Daily Delta｜自上一份報告的重要變化

本次共有 **131** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-147017｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:09.367 / 2026-12-08T18:24:16.057
- **官方描述（原文）**：MISP feed event fetching trusted the protection flag supplied by the incoming feed copy rather than the state of the locally stored event. When a feed delivered an event copy marked as unprotected, the signature check was skipped even if the corresponding local event was protected, allowing the local event to be rewritten and left unprotected without any cryptographic validation. Preconditions: - A feed is configured and fetches events that correspond to locally protected events - The feed source supplies an event copy with the protected flag cleared Security impact: - Integrity of locally protected events can be compromised, as their content can be overwritten by an unauthenticated feed copy - The protection status of a local event can be silently removed, weakening the assurance that protected events are only modified by authorized, signed sources Affected versions: MISP prior to 2.5.54.

### 2. CVE-2026-146996｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:04.740 / 2026-12-08T18:24:12.753
- **官方描述（原文）**：MISP contains a SQL injection vulnerability affecting several endpoints that accept JSON-encoded lists of identifiers. When JSON input is decoded without the associative flag, it produces PHP objects rather than arrays. If an attacker supplies a JSON object carrying a 'type' property (for example {"type":"expression","value":"..."}), the underlying database layer interprets such an object as a raw SQL fragment and splices it into the generated query unquoted, allowing arbitrary SQL execution. The affected request paths include the bulk proposal accept/discard actions, the bulk attribute edit action (tag and galaxy cluster id lists), and the tag attachment endpoints for events, attributes, event reports and tag collections. A malformed or empty tag list can also trigger a server error, and an empty list supplied to the tag collection endpoint can cause every visible tag to be added. Precondition: an authenticated user with ordinary (non-administrative) permissions able to submit the affected requests. Impact: an authenticated attacker may read, modify or delete database contents, potentially accessing data belonging to other organisations on the same instance. Affected versions: MISP < 2.5.54

### 3. CVE-2026-147018｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:09.597 / 2026-12-08T18:24:16.247
- **官方描述（原文）**：MISP's REST API event editing endpoint performs authorization checks against the event identified in the URL path but uses the UUID from the request body to determine which event record to actually modify. This mismatch between the authorized object and the modified object allows authenticated users to bypass authorization controls. Preconditions: - The attacker must be an authenticated user with permissions to edit events - The attacker must supply the UUID of a target event they are not authorized to modify in the request body Security impact: - A sync user can rewrite or unprotect any locked event, including protected ones, without their cryptographic signature - A user restricted to modifying only their own events can edit a colleague's events Affected: MISP < 2.5.54

### 4. CVE-2026-147011｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 20；reasons：CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:07.753 / 2026-12-08T18:24:14.767
- **官方描述（原文）**：MISP uses OpenPGP signatures to authenticate protected events and verify the identity of the submitting party. The underlying GnuPG verification path treated signatures produced by an expired key, by a key that has been revoked in OpenPGP, or by a signature that has itself expired as valid whenever the key fingerprint matched, because the library relied on a single validity indicator that GnuPG also emits for these non-good statuses. Preconditions: - The instance accepts signed submissions for protected events. - An attacker possesses a key that has since been revoked or has expired, or can cause a signature to be reported as expired. Security impact: - A protected event signed with a revoked or expired key can be accepted as authentic, weakening the authenticity and non-repudiation guarantees that protected events are meant to provide. - Downstream consumers that rely on the signature to trust the origin of an event may be misled about who supplied or modified the content. Affected: MISP versions prior to 2.5.54.

### 5. CVE-2026-147168｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 12；reasons：CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T11:17:39.443 / 2026-12-08T18:24:16.540
- **官方描述（原文）**：MISP contains an authorization bypass in the handling of galaxy cluster relations that allows an authenticated user with galaxy editor privileges to modify galaxy clusters belonging to other organisations. When creating a galaxy cluster relation, the application accepted a user-supplied cluster reference that could be a full record object rather than a simple identifier. The authorization logic trusted the organisation and cluster identifiers contained in that supplied object instead of verifying them against stored data, allowing the authorization check to be bypassed. Preconditions: - The attacker must be an authenticated user holding galaxy editor permissions. - The attacker must supply a crafted cluster reference containing another organisation's cluster identifier. Security impact: - An attacker can add relations to galaxy clusters owned by other organisations. - An attacker can bump the version of, and unpublish, arbitrary galaxy clusters. - The impact is on data integrity within the galaxy cluster subsystem; no confidentiality or availability impact is evidenced by the patch. Affected: MISP prior to 2.5.54.

### 6. CVE-2026-147015｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 12；reasons：CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:08.800 / 2026-12-08T18:24:15.560
- **官方描述（原文）**：MISP's bulk galaxy element deletion functionality improperly enforces authorization when processing user-supplied selections. When a bulk deletion request contains a nested list of element identifiers, the application authorizes the request based on the first identifier but then deletes every identifier contained in the submitted structure. Preconditions: - The attacker holds an authenticated MISP account with galaxy editor permissions. - The attacker can supply element identifiers belonging to other organisations. Impact: - An authenticated galaxy editor can delete galaxy elements owned by other organisations, resulting in unauthorised data deletion and cross-organisation integrity loss. Affected version: MISP prior to 2.5.54.

### 7. CVE-2026-147014｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 12；reasons：CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:08.533 / 2026-12-08T18:24:15.367
- **官方描述（原文）**：The attributes/removeTag endpoint in MISP contains an authorization bypass that allows an authenticated user with tagger privileges to remove tags from attributes belonging to other organizations, including hidden attributes. The endpoint authorizes the attribute identified by the route parameter but then uses a different attribute identifier from the request body when the route parameter is not numeric. A route value such as "5x" passes the authorization check because the database interprets it as the leading integer, but the subsequent tag removal operation uses the attacker-controlled identifier from the request body. Preconditions: - The attacker must be an authenticated user with tagger permissions - The attacker must be able to send crafted requests to the endpoint Security impact: - An attacker can remove tags from any attribute, including those of other organizations and hidden attributes - Unauthorized tag removal does not trigger synchronization, making changes harder to detect - This constitutes a horizontal privilege escalation within the tagger role Affected version: MISP < 2.5.54

### 8. CVE-2026-147007｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 12；reasons：CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:06.873 / 2026-12-08T18:24:14.437
- **官方描述（原文）**：MISP contained a vulnerability where form security (CSRF protection) and current-password confirmation were waived based on request characteristics that an attacker could control, rather than on whether an API key had actually authenticated the request. The vulnerable behavior: - The application checked whether a request "looked like" it carried an API key by examining header values for a 40-character alphanumeric pattern - A cross-origin page could control the Accept header (which is CORS-safelisted and does not trigger a preflight) and the URL suffix, making the request appear to be an API call - When this heuristic check passed, CSRF protection was disabled and current-password confirmation was skipped - This allowed a malicious cross-origin page to drive state changes on a victim's authenticated browser session Preconditions: - The victim must have an active authenticated session in MISP - The victim must visit a malicious cross-origin page controlled by the attacker - The attacker must be able to deliver the page to the victim (typical CSRF vector) Security impact: - An attacker could perform actions on behalf of an authenticated user without CSRF protection - Current-password confirmation could be bypassed, allowing password changes without knowing the current password - The impact depends on the privileges of the compromised session Affected versions: MISP < 2.5.54

### 9. CVE-2026-147006｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 12；reasons：CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:06.643 / 2026-12-08T18:24:14.233
- **官方描述（原文）**：The servers/cspReport endpoint in MISP accepts Content Security Policy violation reports from unauthenticated clients. The endpoint decoded and pretty-printed the submitted JSON body before applying a 1 kB truncation to the logged output. A remote unauthenticated attacker could submit a deeply nested JSON structure that, when pretty-printed by the server, expanded approximately a thousandfold in memory before the truncation was applied. This memory amplification could be exploited to exhaust server memory and cause a denial of service. Preconditions: - The target MISP instance must have the servers/cspReport endpoint accessible (the endpoint is explicitly configured to work without authentication) - The attacker must be able to send HTTP POST requests to the endpoint Affected versions: MISP prior to 2.5.54

### 10. CVE-2026-147003｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 12；reasons：CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:06.163 / 2026-12-08T18:24:13.870
- **官方描述（原文）**：MISP contains an authorization vulnerability in its sharing group access control. When a sharing group identifier is supplied as a fractional (floating-point) value in request data, the authorization cache is consulted using the truncated integer portion of the value, which can match a group the user is authorized for, while the database subsequently rounds the value into a different adjacent sharing group. This allows an authenticated user to place data into a sharing group they are not authorized to use. Additionally, module results processing did not verify that the user was authorized to use the specified sharing group, allowing any sharing group to be used without authorization checks. Affected versions: MISP prior to 2.5.54.

### 11. CVE-2026-147001｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 12；reasons：CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:05.903 / 2026-12-08T18:24:13.683
- **官方描述（原文）**：MISP contains an authorization weakness in the check applied when an existing sharing group is updated. The check verified only that the acting user belonged to the organization that owns the sharing group, without requiring the dedicated sharing-group management permission. As a result, an authenticated user of the owning organization who lacks the sharing-group permission could rename a sharing group or widen its scope (adding organizations, altering roaming/releasability settings) by importing an event or element that carries a crafted sharing-group block. The import path reached the same update authorization check and therefore accepted the change. This is an authorization bypass that lets a lower-privileged organizational member modify sharing-group configuration they should not manage. Widening a sharing group can expose events to organizations that were not intended to receive them, creating a confidentiality impact. Affected versions: MISP before 2.5.54.

### 12. CVE-2026-147000｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 12；reasons：CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:05.723 / 2026-12-08T18:24:13.557
- **官方描述（原文）**：MISP is an open-source threat intelligence platform. A vulnerability exists where a read-only API key is not restricted from modifying account recovery fields, specifically the email address, GPG public key, and S/MIME certificate. These fields control how password resets are delivered and how encrypted data is protected. An authenticated user holding a read-only API key could submit changes to these fields through the user profile editing functionality, potentially enabling account takeover through email redirection or interception of encrypted communications through key substitution. The remainder of the profile stays self-manageable for read-only key holders. Affected versions: MISP prior to 2.5.54.

### 13. CVE-2026-146999｜MISP / MISP
- **Delta event**：EXPLOITATION_CHANGED (from=poc; to=none)
- **Risk**：WATCH / score 12；reasons：CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T10:17:05.490 / 2026-12-08T18:24:13.377
- **官方描述（原文）**：MISP contained an authorization bypass in its tag attachment mechanism for attributes. When tags were attached to attributes by numeric ID (through tag_ids, an AttributeTag list, or a Tag.id field in request data), the organization-level tag restriction checks were not applied. This allowed authenticated users with tagger permissions to attach tags that were restricted to other organizations, bypassing data segregation controls that are intended to limit tag usage to specific organizational scopes. The vulnerability affected attribute add, edit, object, and module-result save operations. Tags supplied by numeric ID were attached without verifying whether the requesting user was permitted to use them, while tags supplied by name correctly went through the restriction lookup. Affected: MISP prior to 2.5.54

### 14. CVE-2026-48742｜coollabsio / coolify
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:18:54.483)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:18:54.483 / 2026-12-08T20:18:35.533
- **官方描述（原文）**：Coolify is an open-source and self-hostable tool for managing servers, applications, and databases. From 4.0.0 until 4.1.1, app/Livewire/Project/Service/Index.php, app/Livewire/Project/Service/DatabaseBackups.php, and app/Livewire/Project/Database/Import.php load service resources without current-team scoping, while app/Livewire/Project/Service/Heading.php performs service actions without effective authorization. An authenticated user with another team's service_uuid and stack_service_uuid can read or alter service application and database settings, regenerate deployment configuration, start or stop services, delete resources, or deploy an attacker-controlled container image on the victim's server. This issue is fixed in version 4.1.1.

### 15. CVE-2026-103934｜agentfront / enclave
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:22.657)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:22.657 / 2026-12-08T19:17:48.270
- **官方描述（原文）**：Enclave is a secure JavaScript sandbox designed for safe AI agent code execution. Prior to 2.15.1, two weaknesses in the sandbox could be combined to escape it. Property names computed at runtime, such as a constructor string built with String.fromCharCode, were not checked by the static property access rules, and the secure proxy that wraps host values returned the raw underlying object once its recursion depth exceeded 10. Starting from the then property of the promise returned by callTool, a script could read Function.prototype.bind repeatedly to exceed that depth, obtain an unwrapped host function, and read its constructor to reach the host Function constructor. This allows untrusted code to execute arbitrary code outside the sandbox, for example to read the environment of the host process. This issue is fixed in version 2.15.1.

### 16. CVE-2026-76637｜Diamond Key International / Omega 5000
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:42.370)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:42.370 / 2026-12-08T18:24:27.590
- **官方描述（原文）**：Diamond Key International Omega 5000 versions prior to 10.8.2, and versions prior to 10.10.0 on later release lines, contain an unrestricted file upload vulnerability in the api/pages/company/upload.php and api/pages/product_asset/upload.php endpoints that allows authenticated attackers to execute arbitrary code by uploading PHP files. The upload handlers retain client-supplied filenames without extension, MIME type or content validation and store files in a web-served directory where the global PHP handler executes them as the omega operating system user.

### 17. CVE-2026-63340｜eProsima / Fast-DDS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:24:24.683)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:24:24.683 / 2026-12-08T19:18:58.753
- **官方描述（原文）**：eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). In affected Fast DDS deployments, an unauthenticated peer can send an RTPS DATA_FRAG message containing a large sampleSize after discovery when DDS Security discovery protection is not configured. MessageReceiver.cpp accepts the size, StatefulReader reserves a cache, and BaseReader can derive the allocation size from the CDR payload without a deployment-level bound when fixed payload sizing is not used. A large value may be valid for legitimate traffic, but the resulting allocation can exhaust memory or terminate the process depending on runtime limits and deployment behavior. The default PREALLOCATED_WITH_REALLOC_MEMORY_MODE is relevant to the reported path; fixed-size PREALLOCATED deployments were not observed to be affected in the supplied reproduction. DDS Security with discovery_protection_kind set to SIGN or ENCRYPT discards the malicious discovery traffic in the reported scenario.

### 18. CVE-2026-53588｜eProsima / Fast-DDS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:18:55.080)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:18:55.080 / 2026-12-08T19:18:55.080
- **官方描述（原文）**：eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3, Fast DDS installations configured with TCPv4 or TCPv6 transport have a receive path where TCPTransportInterface::Receive() subtracts the 14-byte header size from an unvalidated network-supplied TCPHeader length. A length smaller than the header causes unsigned underflow and enters an oversized-message discard loop. If the unauthenticated peer then half-closes the connection, failed reads make no progress but the loop continues, pinning the receive thread and consuming CPU. Repeated connections can exhaust additional CPU capacity and cause denial of service. This issue is fixed in versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3.

### 19. CVE-2026-49863｜eProsima / Fast-DDS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:24:22.200)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:24:22.200 / 2026-12-08T19:18:54.900
- **官方描述（原文）**：eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3, deserialization of PID_TYPE_INFORMATION in SEDP reader or writer announcements can use attacker-controlled nested sequence counts to drive excessive cumulative memory allocation. The reported path passes through QosPoliciesSerializer<TypeInformationParameter>::read_content_from_cdr_message and deserialize<TypeIdentifierWithDependencies>. An unauthenticated remote peer can send a malformed discovery message that causes memory exhaustion and terminates the participant process. The affected path is present in the reported default configuration without DDS Security. This issue is fixed in versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3.

### 20. CVE-2026-49861｜eProsima / Fast-DDS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:24:21.770)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:24:21.770 / 2026-12-08T19:18:54.710
- **官方描述（原文）**：eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3, the DataRepresentationQosPolicy and DataSharingQosPolicy read_content_from_cdr_message() deserializers use attacker-controlled counts without checking that they fit the SEDP parameter length. Their loops continue adding elements after a buffer read fails; the data-sharing domain-count limit max_domains() is disabled in the reported default configuration. An unauthenticated remote peer can send a crafted SEDP reader or writer discovery message that causes excessive CPU and memory consumption, hanging or terminating the participant process. The repository advisory lists versions 2.6.12, 2.14.7, 3.2.5, and 3.6.3 as patched.

### 21. CVE-2026-48738｜coollabsio / coolify
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:18:53.850)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:18:53.850 / 2026-12-08T20:18:35.383
- **官方描述（原文）**：Coolify is an open-source and self-hostable tool for managing servers, applications, and databases. From 4.0.0 until 4.1.1, loadRepositories() in app/Livewire/Project/New/GithubPrivateRepository.php accepts a client-controlled github_app_id, loads another team's GithubApp record without current-team scoping, and serializes the generated installation credential through the public token property. An authenticated user can mint a short-lived GitHub App installation token for another team's app, enumerate and clone private repositories available to that app, and perform GitHub operations allowed by the app's scopes. This issue is fixed in version 4.1.1.

### 22. CVE-2026-147561｜HID Global / Mercury EP1502
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:39.477)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:39.477 / 2026-12-08T19:18:50.457
- **官方描述（原文）**：HID Global Mercury EP1502 door controller firmware through 1.24.1 contains a format string vulnerability that allows authenticated users to read and write memory via the comments parameter of ~hnotes_handler. Attackers can bypass client-side percent filtering with a crafted HTTP POST containing format specifiers to leak stack memory and potentially execute code on the controller.

### 23. CVE-2026-147285｜qpdf / qpdf
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T15:18:01.117)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T15:18:01.117 / 2026-12-08T17:17:33.340
- **官方描述（原文）**：qpdf before 12.4.3 contains a denial of service vulnerability in QPDF_linearization.cc that allows attackers to trigger huge memory allocations via unbounded shared object counts in hint tables. Attackers can supply a small crafted linearized PDF with large nshared_total or nshared_objects values and zero bit widths, causing multi-GiB allocations that crash qpdf --check or checkLinearization().

### 24. CVE-2026-147283｜Worklenz / worklenz
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T15:18:00.667)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T15:18:00.667 / 2026-12-08T17:17:33.097
- **官方描述（原文）**：Worklenz before 3.4.3 contains a missing authorization vulnerability that allows any authenticated user to delete arbitrary projects by supplying an unchecked targetProjectId to the imports API. Attackers can create an import job targeting a known project UUID and send a rejected ingest payload, triggering deleteTargetProject to permanently remove the project and its tasks.

### 25. CVE-2026-147269｜InternLM / lmdeploy
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T15:17:57.973)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T15:17:57.973 / 2026-12-08T17:17:31.927
- **官方描述（原文）**：InternLM LMDeploy 0.13.0 through 0.18.0 contains an uncontrolled resource consumption vulnerability that allows remote attackers to bypass configured image size limits by supplying mm_processor_kwargs min_pixels/max_pixels values. Attackers can send chat completion requests with huge pixel limits processed by get_override_size() to force massive image upscaling, exhausting host or accelerator memory and denying service.

### 26. CVE-2026-147264｜MISP / MISP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T13:19:13.380)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T13:19:13.380 / 2026-12-08T13:19:13.487
- **官方描述（原文）**：MISP contains a denial of service vulnerability caused by a memory safety bug in the simdjson_plus JSON decoder (version 1.0.0) and the fork it derives from (JakubOnderka/simdjson_php). The decoder resolves object keys using a hand-written hash chain walk that reads every entry's key as a string, while numeric keys are stored without one. When a JSON object contains numeric and string keys that collide in the hash chain, the decoder reads a NULL pointer and crashes the PHP-FPM worker. Preconditions: - The vulnerable decoder build (simdjson_plus or its fork) is installed and in use - The attacker can send JSON request bodies to MISP, including to anonymous endpoints such as the CSP report endpoint Impact: - An unauthenticated attacker can crash PHP-FPM workers by sending a small crafted JSON request - Repeated exploitation can exhaust the worker pool, causing a denial of service Affected versions: MISP before 2.5.54.

### 27. CVE-2026-137016｜rabbitmq / rabbitmq-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T20:17:55.403)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T20:17:55.403 / 2026-12-08T21:21:25.210
- **官方描述（原文）**：RabbitMQ is a messaging and streaming broker. From 4.0.0 until 4.0.25, 4.1.16, 4.2.10, and 4.3.5, RabbitMQ Web STOMP enables permessage-deflate before STOMP authentication while the unauthenticated frame-size limit in deps/rabbitmq_web_stomp/src/rabbit_web_stomp_handler.erl applies to each decompressed WebSocket message instead of the aggregate STOMP frame retained by rabbit_web_stomp_handler:handle_data1/2. An unauthenticated client can declare a large STOMP content-length and send many individually permitted compressed messages without completing the frame, causing the continuation in rabbit_stomp_frame.erl to retain decompressed body chunks. The retained reference-counted binaries are primarily off-heap, so the unauthenticated process max_heap_size limit does not terminate the connection. When rabbitmq_web_stomp is enabled and its listener negotiates permessage-deflate, a small number of connections can exhaust broker memory and terminate the RabbitMQ node before the login timeout closes them. This issue is fixed in 4.0.25, 4.1.16, 4.2.10, and 4.3.5.

### 28. CVE-2026-96240｜Microsoft / Microsoft Identity Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:24:30.970)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:24:30.970 / 2026-12-08T19:19:32.040
- **官方描述（原文）**：Incorrect authorization in Microsoft Identity Manager (MIM) allows an authorized attacker to elevate privileges over a network.

### 29. CVE-2026-93887｜WatchGuard / Fireware OS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:43.430)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:43.430 / 2026-12-08T19:19:10.953
- **官方描述（原文）**：A heap overflow vulnerability in Fireware OS's IKEv2 EAP-MSCHAPv2 authentication process allows a remote, unauthenticated attacker to execute arbitrary code by sending specially crafted network traffic.

### 30. CVE-2026-85283｜agentfront / enclave
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:43.103)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:43.103 / 2026-12-08T17:17:43.103
- **官方描述（原文）**：Enclave is a secure JavaScript sandbox designed for safe AI agent code execution. Prior to 2.15.0, sanitizeValue in libs/core/src/value-sanitizer.ts handled an array returned by sandboxed code by calling .map() on the untrusted value with a callback from the host realm. A script could return a Proxy over an empty array, which still passes Array.isArray, whose map trap receives the host callback and reads its constructor property to obtain the host Function constructor. Because the property name can be assembled at runtime, the static rule against constructor access does not block this. A sandboxed script can therefore execute arbitrary code in the host realm with the privileges of the Node.js process. This issue is fixed in version 2.15.0.

### 31. CVE-2026-85282｜agentfront / enclave
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:42.923)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:42.923 / 2026-12-08T17:17:42.923
- **官方描述（原文）**：Enclave is a secure JavaScript sandbox designed for safe AI agent code execution. Prior to 2.15.0, createSecureProxy in libs/core/src/double-vm/parent-vm-bootstrap.ts re-wrapped values obtained through its get trap but defined no apply trap, so the return value of a call to a wrapped function reached the sandbox without being wrapped. Calling .then() on the secure proxy returned by callTool() therefore yielded a raw host Promise. By walking the prototype chain of that object, with property names assembled at runtime to evade the static metaprogramming and constructor access rules, a sandboxed script could reach the host Function constructor and execute arbitrary code in the host realm with the privileges of the Node.js process. This issue is fixed in version 2.15.0.

### 32. CVE-2026-79765｜Termix-SSH / Termix
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T20:18:38.390)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T20:18:38.390 / 2026-12-08T20:18:38.390
- **官方描述（原文）**：Termix is a web-based server management platform with SSH, RDP, and VNC connectivity. From 1.7.0 until 2.5.1, ssh/tunnel/connect matched attacker-controlled endpointHost text against every user's hosts through host-internal-routes.ts and did not call canAccessHost for the matched endpoint. It then called resolveHostById with the matched owner's user ID, so an authenticated attacker with either an authorized stored source host or directly supplied credentials for an SSH server they control, and who knows a victim host name, can decrypt and use that host's working credentials through the S2S tunnel. This issue is fixed in version 2.5.1.

### 33. CVE-2026-77631｜isaacgounton / sqlite-mcp-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:39.310)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:39.310 / 2026-12-08T22:19:39.310
- **官方描述（原文）**：SQLite MCP Server is a Model Context Protocol server that provides SQLite database operations over stdio or Streamable HTTP. Prior to 1.1.0, the create_table tool passed user-supplied SQL to validateCreateTableQuery, which verified that the text started with CREATE TABLE but did not call queryHasMultipleStatements. An unauthenticated remote client of a Streamable HTTP deployment could append additional statements after a valid CREATE TABLE statement, allowing arbitrary SQL to read, modify, or destroy data in the configured SQLite database. This issue is fixed in version 1.1.0.

### 34. CVE-2026-76638｜Diamond Key International / Omega 5000
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:42.547)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:42.547 / 2026-12-08T17:42:09.913
- **官方描述（原文）**：Diamond Key International Omega 5000 versions prior to 10.8.2, and versions prior to 10.11.0 on later release lines, contain an OS command injection vulnerability in the api/session/fa_auth.php two-factor authentication endpoint that allows unauthenticated remote attackers to execute arbitrary commands when SMS two-factor authentication is configured. The endpoint performs no token or session check and passes the phone and two_factor_code JSON values to shell_exec() without sanitization, executing injected commands as the omega operating system user.

### 35. CVE-2026-76636｜Diamond Key International / Omega 5000
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:42.177)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:42.177 / 2026-12-08T17:42:09.913
- **官方描述（原文）**：Diamond Key International Omega 5000 versions prior to 10.8.2, and versions prior to 10.11.0 on later release lines, contain an authentication bypass vulnerability in the API getConnection() function that allows unauthenticated remote attackers to perform any application action by sending requests without a User-Agent header. The token and session check is skipped when the User-Agent header is absent, allowing attackers to read site configuration, create administrator accounts and roles, and alter fuel loading gantry parameters and safety interlocks.

### 36. CVE-2026-76112｜Dell / Container Storage Modules
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T16:18:15.137)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T16:18:15.137 / 2026-12-08T22:22:44.163
- **官方描述（原文）**：Dell ObjectScale, versions prior to ObjectScale 4.4.0.2, contains an Improper Authentication vulnerability. An unauthenticated attacker with remote access could potentially exploit this vulnerability, leading to Unauthorized access.

### 37. CVE-2026-59737｜coollabsio / coolify
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:18:57.933)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:18:57.933 / 2026-12-08T19:18:58.117
- **官方描述（原文）**：Coolify is an open-source and self-hostable tool for managing servers, applications, and databases. From 4.0.0-beta.436 until 4.2.0, Docker Compose resource creation is available to ordinary team members while validateDockerComposeForInjection() checks only service names and services[].volumes and accepts other host-sensitive directives. A team member can use privileged mode, host namespace sharing, secrets file paths, host filesystem mounts, or a /var/run/docker.sock mount to obtain root-equivalent control of the deployment host and cross-tenant access on the default single-node installation. This issue is fixed in version 4.2.0.

### 38. CVE-2026-48739｜coollabsio / coolify
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:18:54.050)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:18:54.050 / 2026-12-08T19:18:54.230
- **官方描述（原文）**：Coolify is an open-source and self-hostable tool for managing servers, applications, and databases. From 4.0.0 until 4.1.1, addServer() and promote() in app/Livewire/Project/Shared/Destination.php accept client-controlled network_id and server_id values and attach Docker networks or server records without current-team scoping or update authorization. An authenticated user can attach an application to another team's server or Docker network, causing a later deployment to run an attacker-controlled container on the foreign host with co-tenant network access and exposing foreign server configuration through the API when enabled. This issue is fixed in version 4.1.1.

### 39. CVE-2026-45493｜Microsoft / Microsoft Identity Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:24:21.383)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:24:21.383 / 2026-12-08T19:18:53.530
- **官方描述（原文）**：Deserialization of untrusted data in Microsoft Identity Manager (MIM) allows an authorized attacker to execute code over a network.

### 40. CVE-2026-44816｜Microsoft / Microsoft Identity Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:24:19.570)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:24:19.570 / 2026-12-08T19:18:53.060
- **官方描述（原文）**：Improper check for dropped privileges in Microsoft Identity Manager (MIM) allows an authorized attacker to elevate privileges over a network.

### 41. CVE-2026-24224｜NVIDIA / CUDA-Quantum
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T14:19:15.107)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T14:19:15.107 / 2026-12-08T18:24:18.837
- **官方描述（原文）**：NVIDIA CUDA-Quantum contains a vulnerability where an attacker could cause an OS command injection. A successful exploit of this vulnerability might lead to code execution, escalation of privileges, information disclosure, data tampering, or denial of service.

### 42. CVE-2026-147579｜bytedance / AIO Sandbox
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:24:18.313)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:24:18.313 / 2026-12-08T18:24:18.313
- **官方描述（原文）**：AIO Sandbox through 1.11.0 contains an authentication bypass vulnerability that allows unauthenticated remote attackers to skip API-key checks because the nginx static-file exemption regex matches $request_uri including the query string. Attackers can append ?x=.json to protected GET endpoints like /v1/file/download and /v1/shell/ws to read arbitrary files and obtain a gem user shell with passwordless sudo to root.

### 43. CVE-2026-147524｜marcopiovanello / yt-dlp-web-ui
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:38.490)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:38.490 / 2026-12-08T18:24:17.927
- **官方描述（原文）**：yt-dlp-web-ui through 4.0.0 contains an argument injection vulnerability in PlaylistDetect that allows unauthenticated attackers to inject yt-dlp options via the params array. Attackers can send crafted POST requests to /api/v1/execPlaylist, bypassing the argsSanitizer allowlist, to write files and execute OS commands as the server user.

### 44. CVE-2026-147502｜nfs-ganesha / NFS-Ganesha
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:36.600)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:36.600 / 2026-12-08T18:24:17.360
- **官方描述（原文）**：NFS-Ganesha V4.0 through V15.14 contains a heap buffer overflow vulnerability in xdr_setaclargs that allows unauthenticated remote clients to corrupt heap memory via mismatched ACL entry counts. Attackers can send a single AUTH_NONE NFSACL v3 SETACL request with acl_access_count zero and 4096 entries to crash ganesha.nfsd or potentially execute code.

### 45. CVE-2026-147374｜fujita / tgt
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T15:18:02.877)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T15:18:02.877 / 2026-12-08T16:18:49.300
- **官方描述（原文）**：tgt through 1.0.99 contains a heap buffer overflow in iscsi_rx_handler()/do_recv() in usr/iscsi/iscsid.c that allows logged-in initiators to overwrite heap memory. Attackers can send Logout, Task Management, or zero-length SCSI Command PDUs with oversized data segments to crash tgtd, alter served disk data, or hijack control flow as root.

### 46. CVE-2026-147359｜Edimax / BR-6208AC
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:36.953)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:36.953 / 2026-12-08T23:18:29.743
- **官方描述（原文）**：A vulnerability was detected in Edimax BR-6208AC 1.03/1.32. Impacted is the function formDNSProxyrules of the file /goform/formDNSProxyrules of the component POST Request Handler. The manipulation of the argument deleteSelProxyrules results in stack-based buffer overflow. The attack may be launched remotely.

### 47. CVE-2026-147358｜Edimax / BR-6478AC
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:36.697)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:36.697 / 2026-12-08T22:19:36.910
- **官方描述（原文）**：A security vulnerability has been detected in Edimax BR-6478AC 1.23. This issue affects the function formiNICbasic of the file /goform/formiNICbasic of the component POST Request Handler. The manipulation of the argument pskValue leads to stack-based buffer overflow. The attack may be initiated remotely.

### 48. CVE-2026-147357｜Edimax / BR-6478AC
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T21:22:19.713)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T21:22:19.713 / 2026-12-08T21:22:19.960
- **官方描述（原文）**：A weakness has been identified in Edimax BR-6478AC 1.23. This vulnerability affects the function formWlbasic of the file /goform/formWlbasic of the component POST Request Handler. Executing a manipulation of the argument pskValue can lead to stack-based buffer overflow. The attack can be launched remotely.

### 49. CVE-2026-147356｜Edimax / BR-6478AC
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T21:22:19.417)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T21:22:19.417 / 2026-12-08T21:22:19.660
- **官方描述（原文）**：A security flaw has been discovered in Edimax BR-6478AC 1.23. This affects the function setWAN of the file /bin/webs of the component goform. Performing a manipulation of the argument pptpIPAddr/pptpIPMaskAddr/pptpDfGateway/L2TPIPAddr/L2TPMaskAddr/L2TPDefGateway/dns1/dns2 results in stack-based buffer overflow. The attack can be initiated remotely.

### 50. CVE-2026-147279｜rush86999 / Atom
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T15:17:59.827)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T15:17:59.827 / 2026-12-08T16:18:49.300
- **官方描述（原文）**：Atom through 7.0 contains an authorization bypass vulnerability in the Custom Components API that allows attackers to access other users' private components by supplying a victim's ID in the user_id query parameter. Attackers who know a victim's user ID can read, enumerate, overwrite, roll back, delete, or create components under /api/components, injecting content rendered in the victim's canvases.

### 51. CVE-2026-147068｜Mozilla / Firefox
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T14:19:03.527)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T14:19:03.527 / 2026-12-08T20:18:25.433
- **官方描述（原文）**：Sandbox escape due to use-after-free in the IPC component. This vulnerability was fixed in Firefox 162, Firefox ESR 153.9, Thunderbird 162, and Thunderbird 153.9.

### 52. CVE-2026-147065｜Mozilla / Firefox
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T14:19:03.247)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T14:19:03.247 / 2026-12-08T20:18:25.017
- **官方描述（原文）**：Sandbox escape due to use-after-free in the Places component. This vulnerability was fixed in Firefox 162, Firefox ESR 153.9, Thunderbird 162, and Thunderbird 153.9.

### 53. CVE-2026-147030｜Mozilla / Firefox
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T14:18:58.973)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T14:18:58.973 / 2026-12-08T20:18:20.803
- **官方描述（原文）**：Sandbox escape due to use-after-free in the Networking: Cache component. This vulnerability was fixed in Firefox 162, Firefox ESR 115.47, Firefox ESR 153.9, Thunderbird 162, and Thunderbird 153.9.

### 54. CVE-2026-146765｜Flock / Flock Safety Platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T16:18:00.403)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T16:18:00.403 / 2026-12-08T16:18:00.403
- **官方描述（原文）**：OS command injection in data-preservation requests in the Flock Safety Platform, Flock's hosted platform, prior to 2026-11-03, allowed an authenticated user permitted to submit data-preservation requests to run operating system commands on Flock backend infrastructure that had access to license plate reader and legal-request data exports across agencies. Flock remediated the issue in the hosted service on 2026-11-03; no customer action is required.

### 55. CVE-2026-146764｜Flock / Flock Safety Platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T16:18:00.210)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T16:18:00.210 / 2026-12-08T19:18:49.837
- **官方描述（原文）**：Incorrect authorization in user role updates in the Flock Safety Platform, Flock's hosted platform, prior to 2026-11-04, allowed an authenticated user with permission to manage users to assign roles beyond their own authorization. For users in Flock's internal administration organization, this included administrator access across customer organizations. A customer administrator could do so only with a role identifier belonging to another organization. Flock remediated the issue in the hosted service on 2026-11-04; no customer action is required.

### 56. CVE-2026-146763｜Flock / Flock Safety Platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T16:18:00.010)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T16:18:00.010 / 2026-12-08T19:18:49.677
- **官方描述（原文）**：Incorrect authorization in user-account creation in the Flock Safety Platform, Flock's hosted platform, prior to 2026-11-16, allowed an authenticated user to request a permission reserved for Flock's internal services and, by sending crafted requests directly to the backend API, use it to create an account in another customer organization with any role, including administrative roles, and act within that organization with that account's permissions. This was not possible through the application's user interface. Flock remediated the issue in the hosted service on 2026-11-16; no customer action is required.

### 57. CVE-2026-145700｜Microsoft / Microsoft Tunnel VPN Gateway
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:24:04.760)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:24:04.760 / 2026-12-08T18:24:04.907
- **官方描述（原文）**：Heap-based buffer overflow in Microsoft Intune allows an unauthorized attacker to execute code over a network.

### 58. CVE-2026-144371｜Microsoft / Windows 10 Version 1607
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:23:37.300)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:23:37.300 / 2026-12-08T19:18:33.037
- **官方描述（原文）**：Use after free in Windows Hyper-V allows an unauthorized attacker to elevate privileges over a network.

### 59. CVE-2026-143944｜Harman International / HEOS firmware (AIOS-6)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T12:18:57.673)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T12:18:57.673 / 2026-12-08T12:18:57.673
- **官方描述（原文）**：HEOS (AIOS-6) firmware before 3.139.175 does not verify the authenticity of the root filesystem contained in firmware update packages. An unauthenticated attacker with network access to the device can install a modified firmware package and execute arbitrary code as root, persistently.

### 60. CVE-2026-142748｜Microsoft / Microsoft .NET Framework 3.5
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:23:30.160)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:23:30.160 / 2026-12-08T19:18:26.910
- **官方描述（原文）**：Improper control of generation of code ('code injection') in .NET Framework allows an unauthorized attacker to execute code over a network.

### 61. CVE-2026-142511｜WatchGuard / WatchGuard System Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:28.680)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:28.680 / 2026-12-08T19:18:14.897
- **官方描述（原文）**：A missing authentication vulnerability in WatchGuard System Manager's Management Server agent interface allows a remote, unauthenticated attacker to retrieve sensitive configuration data and modify server configuration or credential store entries through an exposed management endpoint.

### 62. CVE-2026-142510｜WatchGuard / Fireware OS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:28.497)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:28.497 / 2026-12-08T19:18:14.800
- **官方描述（原文）**：A stack-based buffer overflow vulnerability in Fireware OS's SIP proxy allows a remote, unauthenticated attacker to crash the proxy by sending a specially crafted SIP message through a policy that uses the SIP proxy.

### 63. CVE-2026-141666｜Microsoft / Microsoft Office for Android
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:23:17.867)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:23:17.867 / 2026-12-08T20:18:16.683
- **官方描述（原文）**：Heap-based buffer overflow in Windows Imaging Component allows an unauthorized attacker to execute code over a network.

### 64. CVE-2026-141501｜Adobe / Adobe Experience Manager as a Cloud Service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T20:18:06.177)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T20:18:06.177 / 2026-12-08T22:19:25.807
- **官方描述（原文）**：Adobe Experience Manager is affected by an Improper Control of Generation of Code ('Code Injection') vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### 65. CVE-2026-141500｜Adobe / Adobe Experience Manager as a Cloud Service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T20:18:06.000)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T20:18:06.000 / 2026-12-08T22:19:25.807
- **官方描述（原文）**：Adobe Experience Manager is affected by an Improper Restriction of XML External Entity Reference ('XXE') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploit depends on conditions beyond the attacker's control. Exploitation of this issue does not require user interaction. Scope is changed.

### 66. CVE-2026-141475｜Adobe / Dreamweaver Desktop
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:25.983)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:25.983 / 2026-12-08T22:21:54.583
- **官方描述（原文）**：Dreamweaver Desktop is affected by an Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### 67. CVE-2026-141373｜Red Hat / Red Hat OpenShift Container Platform 4
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:23:11.400)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:23:11.400 / 2026-12-08T20:18:04.007
- **官方描述（原文）**：A flaw was found in Red Hat OpenShift's Operator Lifecycle Manager. The k8s.io/client-go metadata client used by the OLM catalog-operator does not validate that referenced resource names are valid path segments before constructing API requests. An authenticated user who can create objects in a namespace may craft an object with a malicious owner reference that causes the catalog-operator to issue an authenticated request to an attacker-controlled endpoint, disclosing its privileged service account token. The catalog-operator's service account can create and modify cluster-scoped RBAC, potentially allowing complete cluster compromise.

### 68. CVE-2026-141275｜Ivanti / Virtual Traffic Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T16:17:57.803)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T16:17:57.803 / 2026-12-08T19:18:10.940
- **官方描述（原文）**：Missing authentication in Ivanti Virtual Traffic Manager before version 22.9R7 allows a remote unauthenticated attacker to bypass administrator authentication, resulting in full administrative access to the application.

### 69. CVE-2026-141168｜Adobe / Dreamweaver Desktop
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:25.203)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:25.203 / 2026-12-08T23:18:29.173
- **官方描述（原文）**：Dreamweaver Desktop is affected by an Improper Input Validation vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### 70. CVE-2026-141165｜Adobe / Dreamweaver Desktop
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:24.733)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:24.733 / 2026-12-08T22:21:54.583
- **官方描述（原文）**：Dreamweaver Desktop is affected by an OS Command Injection vulnerability that could result in arbitrary code execution. An attacker could exploit this vulnerability over the network. Exploitation of this issue requires user interaction. Scope is changed.

### 71. CVE-2026-138263｜WebPros / Plesk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T23:18:23.670)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T23:18:23.670 / 2026-12-08T23:18:23.670
- **官方描述（原文）**：Plesk for Windows up to 18.0.82.5 allows an authenticated hosting user to gain elevated privileges on the server.

### 72. CVE-2026-138008｜Adobe / ColdFusion 2025
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:18:09.783)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:18:09.783 / 2026-12-08T22:19:25.807
- **官方描述（原文）**：ColdFusion is affected by a reflected Cross-Site Scripting (XSS) vulnerability. An attacker could exploit this vulnerability to inject malicious scripts into a web page, potentially gaining elevated access or control over the victim's account or session. Exploitation of this issue requires user interaction in that a victim must visit a malicious URL. Scope is changed.

### 73. CVE-2026-137830｜Harman International / HEOS firmware (AIOS-6)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T12:18:55.500)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T12:18:55.500 / 2026-12-08T12:18:55.500
- **官方描述（原文）**：HEOS (AIOS-6) firmware before 3.139.175 exposes a firmware update interface that does not require authentication. An unauthenticated attacker with network access to the device can upload a firmware package without any password, PIN, pairing step or other credential.

### 74. CVE-2026-136805｜Arista Networks / DANZ Monitoring Fabric
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T21:21:22.603)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T21:21:22.603 / 2026-12-08T22:19:21.280
- **官方描述（原文）**：On affected versions of DANZ Monitoring Fabric (DMF) using any vendor integration (vCenter, CloudVision, NSX, or Nutanix), exposed internal API endpoints allow unauthorized access that can modify mirroring session configuration on the integrated vendor instance, or expose details about the network inventory and current mirroring session configuration on the integrated vendor instance.

### 75. CVE-2026-136790｜Adobe / ColdFusion 2025
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:18:08.110)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:18:08.110 / 2026-12-08T22:19:25.807
- **官方描述（原文）**：ColdFusion is affected by an Improper Input Validation vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploit depends on conditions beyond the attacker's control. Exploitation of this issue does not require user interaction. Scope is changed.

### 76. CVE-2026-136785｜Adobe / ColdFusion 2025
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:18:07.950)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:18:07.950 / 2026-12-08T22:19:25.807
- **官方描述（原文）**：ColdFusion is affected by an Improper Control of Generation of Code ('Code Injection') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploit depends on conditions beyond the attacker's control. Exploitation of this issue does not require user interaction. Scope is changed.

### 77. CVE-2026-136774｜Arista Networks / DANZ Monitoring Fabric
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T21:21:22.413)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T21:21:22.413 / 2026-12-08T22:19:20.980
- **官方描述（原文）**：On affected versions of DANZ Monitoring Fabric (DMF) Analytics Node, an unauthenticated remote attacker with network access to the appliance could abuse the ElasticSearch alert feature to trigger actions from pre-configured Kibana webhooks which sends emails, HTTP requests or syslog messages to any internal service or any remote server.

### 78. CVE-2026-136562｜Microsoft / Microsoft SharePoint Server Subscription Edition
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:22:37.450)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:22:37.450 / 2026-12-08T20:17:51.963
- **官方描述（原文）**：Heap-based buffer overflow in Microsoft Office SharePoint allows an unauthorized attacker to execute code over a network.

### 79. CVE-2026-136561｜Microsoft / Microsoft SharePoint Online
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:22:37.280)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:22:37.280 / 2026-12-08T20:17:51.810
- **官方描述（原文）**：Heap-based buffer overflow in Microsoft Office SharePoint allows an unauthorized attacker to execute code over a network.

### 80. CVE-2026-136558｜Microsoft / Azure Kubernetes Service
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:22:37.113)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:22:37.113 / 2026-12-08T20:17:51.653
- **官方描述（原文）**：Incorrect authorization in Microsoft Azure Kubernetes Service allows an authorized attacker to elevate privileges over a network.

### 81. CVE-2026-136470｜HP Inc. / HP Advance AC Prints & Scan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:20.617)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:20.617 / 2026-12-08T22:19:20.617
- **官方描述（原文）**：HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### 82. CVE-2026-136469｜HP Inc. / HP Advance AC Prints & Scan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:20.507)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:20.507 / 2026-12-08T22:19:20.507
- **官方描述（原文）**：HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### 83. CVE-2026-136468｜HP Inc. / HP Advance AC Prints & Scan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:20.397)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:20.397 / 2026-12-08T22:19:20.397
- **官方描述（原文）**：HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### 84. CVE-2026-136467｜HP Inc. / HP Advance AC Prints & Scan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:20.287)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:20.287 / 2026-12-08T22:19:20.287
- **官方描述（原文）**：HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### 85. CVE-2026-136466｜HP Inc. / HP Advance AC Prints & Scan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:20.173)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:20.173 / 2026-12-08T22:19:20.173
- **官方描述（原文）**：HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### 86. CVE-2026-136465｜HP Inc. / HP Advance AC Prints & Scan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:20.067)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:20.067 / 2026-12-08T22:19:20.067
- **官方描述（原文）**：HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### 87. CVE-2026-136464｜HP Inc. / HP Advance AC Prints & Scan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:19.950)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:19.950 / 2026-12-08T22:19:19.950
- **官方描述（原文）**：HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### 88. CVE-2026-136463｜HP Inc. / HP Advance AC Prints & Scan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:19.833)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:19.833 / 2026-12-08T22:19:19.833
- **官方描述（原文）**：HP has identified potential security vulnerabilities in the HP advance software that may enable elevation of privilege, denial of service, information disclosure and/or remote code execution, under certain conditions, impacting the HP Advance server hosting the software.

### 89. CVE-2026-135353｜Microsoft / Windows 10 Version 1607
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:22:35.770)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:22:35.770 / 2026-12-08T20:17:50.027
- **官方描述（原文）**：Out-of-bounds write in Windows OLE allows an unauthorized attacker to execute code over a network.

### 90. CVE-2026-135352｜Microsoft / .NET 10.0 installed on Windows
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:22:35.573)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:22:35.573 / 2026-12-08T20:17:49.860
- **官方描述（原文）**：Use after free in Microsoft QUIC allows an unauthorized attacker to execute code over a network.

### 91. CVE-2026-135332｜Microsoft / Windows Defender
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:22:32.307)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:22:32.307 / 2026-12-08T20:17:47.800
- **官方描述（原文）**：Heap-based buffer overflow in Microsoft Defender allows an unauthorized attacker to execute code over a network.

### 92. CVE-2026-133164｜WatchGuard / Fireware OS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:25.283)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:25.283 / 2026-12-08T19:17:54.243
- **官方描述（原文）**：A heap overflow vulnerability in WatchGuard Fireware OS's IKE daemon (iked) allows a remote, unauthenticated attacker to read out-of-bounds heap memory and potentially execute code by sending a specially crafted IKEv2 message.

### 93. CVE-2026-132874｜Adobe / AEM Forms JEE 6.5
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T23:18:20.900)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T23:18:20.900 / 2026-12-08T23:18:20.900
- **官方描述（原文）**：Adobe Experience Manager Forms JEE is affected by a Server-Side Request Forgery (SSRF) vulnerability that could result in privilege escalation. A low-privileged attacker could exploit this vulnerability to gain unauthorized read and write access to internal resources. Exploitation of this issue does not require user interaction. Scope is changed.

### 94. CVE-2026-132575｜Microsoft / Microsoft Exchange Server Subscription Edition RTM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:22:04.877)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:22:04.877 / 2026-12-08T21:20:47.850
- **官方描述（原文）**：Use after free in Microsoft Exchange Server allows an unauthorized attacker to execute code over a network.

### 95. CVE-2026-132573｜Microsoft / Microsoft Exchange Server Subscription Edition RTM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:22:04.710)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:22:04.710 / 2026-12-08T18:22:04.843
- **官方描述（原文）**：Improper neutralization of input during web page generation ('cross-site scripting') in Microsoft Exchange Server allows an unauthorized attacker to perform spoofing over a network.

### 96. CVE-2026-132566｜Microsoft / Windows 10 Version 1607
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:22:03.143)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:22:03.143 / 2026-12-08T21:20:46.813
- **官方描述（原文）**：Out-of-bounds write in Windows Kerberos allows an unauthorized attacker to execute code over a network.

### 97. CVE-2026-131664｜Microsoft / Microsoft Exchange Online
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:21:59.683)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:21:59.683 / 2026-12-08T21:20:43.797
- **官方描述（原文）**：Heap-based buffer overflow in Microsoft Exchange Online allows an unauthorized attacker to execute code over a network.

### 98. CVE-2026-130526｜Adobe / ColdFusion 2025
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:17:52.967)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:17:52.967 / 2026-12-08T22:19:25.807
- **官方描述（原文）**：ColdFusion is affected by an Improper Restriction of XML External Entity Reference ('XXE') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability to execute arbitrary code. Exploitation of this issue does not require user interaction. Scope is changed.

### 99. CVE-2026-130196｜Microsoft / Microsoft SharePoint Server Subscription Edition
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:21:40.003)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:21:40.003 / 2026-12-08T21:20:24.603
- **官方描述（原文）**：Deserialization of untrusted data in Microsoft Office SharePoint allows an unauthorized attacker to execute code over a network.

### 100. CVE-2026-130134｜Microsoft / Microsoft 365 Apps for Enterprise
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:21:22.893)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:21:22.893 / 2026-12-08T22:19:13.363
- **官方描述（原文）**：Incorrect type conversion or cast in Microsoft Office Visio allows an unauthorized attacker to execute code over a network.

### 101. CVE-2026-130098｜Microsoft / Microsoft 365 Apps for Enterprise
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:21:16.460)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:21:16.460 / 2026-12-08T22:19:08.823
- **官方描述（原文）**：Use after free in Microsoft Office Visio allows an unauthorized attacker to execute code over a network.

### 102. CVE-2026-130095｜Microsoft / Microsoft 365 Apps for Enterprise
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:21:15.947)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:21:15.947 / 2026-12-08T22:19:08.317
- **官方描述（原文）**：Use after free in Microsoft Office Visio allows an unauthorized attacker to execute code over a network.

### 103. CVE-2026-129311｜agentfront / enclave
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:24.043)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:24.043 / 2026-12-08T17:17:24.043
- **官方描述（原文）**：Enclave is a secure JavaScript sandbox designed for safe AI agent code execution. Prior to 2.19.0, in the default configuration and at every security level, a sandboxed script could obtain a function object of the host realm and from it reach a working Function constructor. The membrane, implemented by createSecureProxy in libs/core/src/double-vm/parent-vm-bootstrap.ts and by libs/core/src/secure-proxy.ts and libs/core/src/safe-runtime.ts for the single VM, proxied host functions directly and handed out methods as bound functions. Because the engine attributes such a callable to the realm of its innermost target, objects it creates on the callable's behalf, such as the resolving functions passed to then when a thenable is adopted and the fallback prototype of Reflect.construct, were host objects that never passed through the membrane. This applied to the then of the promise returned by callTool(), to functions passed in globals, and to methods read from host values. Two further defects made this reachable under validation: globals removed by security level were deleted from the sandbox object passed to vm.createContext rather than from the realm global object, leaving Function, eval, globalThis, Proxy and Reflect available, and the main function ran in sloppy mode, where this is the realm global object and the static rules did not refuse this as a value. Any script run by the enclave could therefore execute arbitrary code in the host process with its privileges. This issue is fixed in version 2.19.0.

### 104. CVE-2026-129245｜geoserver / geoserver
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T21:20:15.570)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T21:20:15.570 / 2026-12-08T21:20:15.570
- **官方描述（原文）**：GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.6, and 3.0.2, GeoServer's remember-me cookie signature used the key from the rememberMeService section of security/config.xml, and the release data directory supplied the predictable value geoserver. GeoServerTokenBasedRememberMeServices signed the user name, expiration time, and stored administrator password digest rather than requiring the password, so an unauthenticated attacker who obtains the digest and key through a file disclosure or data-directory copy can forge a cookie accepted as that administrator. Changing only the key does not prevent exploitation when the same disclosure reveals both values. This issue is fixed in versions 2.27.7, 2.28.6, and 3.0.2.

### 105. CVE-2026-129189｜WatchGuard / Fireware OS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:23.630)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:23.630 / 2026-12-08T19:17:52.590
- **官方描述（原文）**：A use-after-free vulnerability in Fireware OS's Management Server connection allows an unauthenticated attacker with an on-path network position between a managed Firebox and its Management Server to crash the management connection process and potentially execute arbitrary code with root privileges by sending a specially crafted response.

### 106. CVE-2026-129184｜WatchGuard / Fireware OS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:23.507)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:23.507 / 2026-12-08T19:17:52.477
- **官方描述（原文）**：An improper verification of cryptographic signature vulnerability in the Fireware OS IKE daemon (iked) allows a remote, unauthenticated attacker who has a copy of a trusted peer's certificate to bypass IKEv1 peer authentication and impersonate that peer by sending a specially crafted IKEv1 authentication message.

### 107. CVE-2026-129183｜WatchGuard / Fireware OS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:23.373)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:23.373 / 2026-12-08T19:17:52.357
- **官方描述（原文）**：A stack-based buffer overflow vulnerability in Fireware OS's Management Server connection allows an unauthenticated attacker with an on-path network position between a managed Firebox and its Management Server to crash the management connection process and potentially execute arbitrary code with root privileges by sending a specially crafted response.

### 108. CVE-2026-129112｜WatchGuard / WatchGuard System Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:23.237)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:23.237 / 2026-12-08T17:29:07.213
- **官方描述（原文）**：An injection vulnerability in the WatchGuard System Manager (WSM) Management Server allows a remote authenticated attacker with network access to the management server to create an account with the Super Administrator role by sending specially crafted requests.

### 109. CVE-2026-129093｜WatchGuard / WatchGuard System Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:22.970)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:22.970 / 2026-12-08T17:29:07.213
- **官方描述（原文）**：An improper authentication vulnerability in the WatchGuard System Manager (WSM) Management Server and other WSM servers allows a remote, unauthenticated attacker with network access to the server to modify logging and service settings, read stored Log Server encryption keys, and obtain CA-signed certificates with their private keys by sending specially crafted requests.

### 110. CVE-2026-128173｜Microsoft / Microsoft Exchange Online
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:20:59.810)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:20:59.810 / 2026-12-08T18:20:59.953
- **官方描述（原文）**：Heap-based buffer overflow in Microsoft Exchange Online allows an unauthorized attacker to execute code over a network.

### 111. CVE-2026-126260｜Fortinet / FortiAnalyzer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T15:17:44.220)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T15:17:44.220 / 2026-12-08T16:17:57.070
- **官方描述（原文）**：A server-side request forgery (ssrf) vulnerability in Fortinet FortiAnalyzer 8.0.0, FortiAnalyzer 7.6.0 through 7.6.7, FortiAnalyzer 7.4.0 through 7.4.11, FortiManager 8.0.0, FortiManager 7.6.0 through 7.6.7, FortiManager 7.4.0 through 7.4.11 may allow an attacker that can reach the oftp port to execute requests server side via crafted OFTP packets.

### 112. CVE-2026-126124｜Ivanti / IT Service Management
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T16:17:56.407)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T16:17:56.407 / 2026-12-08T16:17:56.407
- **官方描述（原文）**：Deserialization of untrusted data in Ivanti IT Service Management before version 2026.3.1.3, and Ivanti IT Service Management (On-Prem) before version 2025.3 Nov 2026 Security Patch, 2025.4 Nov 2026 Security Patch, 2026.1 Nov 2026 Security Patch, and 2026.2 Nov 2026 Security Patch allows a remote unauthenticated attacker to achieve remote code execution.

### 113. CVE-2026-125570｜Microsoft / Windows 10 Version 1809
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:20:35.943)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:20:35.943 / 2026-12-08T22:18:30.610
- **官方描述（原文）**：Stack-based buffer overflow in OpenSSH for Windows allows an unauthorized attacker to execute code over a network.

### 114. CVE-2026-122851｜Microsoft / Windows Server 2016
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:19:45.430)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:19:45.430 / 2026-12-08T23:17:44.900
- **官方描述（原文）**：Heap-based buffer overflow in Windows DNS allows an unauthorized attacker to elevate privileges over a network.

### 115. CVE-2026-121879｜Siemens / SICAM FCM Configurator
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T13:18:59.243)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T13:18:59.243 / 2026-12-08T17:18:50.077
- **官方描述（原文）**：A vulnerability has been identified in SICAM FCM Configurator (All versions). Directory Path Traversal that allows an attacker to overwrite local files, which subsequently can lead to arbitrary code execution.

### 116. CVE-2026-118158｜Microsoft / Microsoft Exchange Server Subscription Edition RTM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:18:48.563)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:18:48.563 / 2026-12-08T18:18:48.730
- **官方描述（原文）**：Use after free in Microsoft Exchange Server allows an unauthorized attacker to execute code over a network.

### 117. CVE-2026-110801｜zitadel / zitadel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T20:17:43.387)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T20:17:43.387 / 2026-12-08T20:17:43.540
- **官方描述（原文）**：ZITADEL is an open source identity management platform. From 3.0.0 until 3.4.14 and 4.16.2, ZITADEL Login V1 accepts forged external identity data through the external account not found registration flow without a completed IdP authentication callback. When manual account creation is enabled for an external IdP, the flow trusts attacker-supplied IDPConfigID, ExternalUserID, and verification flags, allowing an unauthenticated attacker to bind a new account to a known or guessable victim external identifier. The victim later enters the attacker-created account during a genuine first-time external login. Login V2 and automatic account creation with manual creation disabled are not affected. This issue is fixed in versions 3.4.14 and 4.16.2.

### 118. CVE-2026-110796｜zitadel / zitadel
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:17:49.513)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:17:49.513 / 2026-12-08T19:17:49.657
- **官方描述（原文）**：ZITADEL is an open source identity management platform. From 3.0.0 until 3.4.14 and 4.16.2, ZITADEL Login V1 and Login V2 accept authenticator enrollment on an identify-only session after a login name is submitted but before a password or other primary factor is verified. The affected passkey and other authenticator enrollment paths, including legacy Login V1 passwordless setup, can attach an attacker-controlled authenticator to a victim account, allowing an unauthenticated attacker who knows the victim login name to complete login without the victim password, existing passkey, second factor, or interaction. Legitimate enrollment through emailed initialization or registration codes remains unaffected. This issue is fixed in versions 3.4.14 and 4.16.2.

### 119. CVE-2026-109470｜Microsoft / Windows App Client for Windows Desktop
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:18:39.327)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:18:39.327 / 2026-12-08T18:18:39.477
- **官方描述（原文）**：Trust boundary violation in Remote Desktop Client allows an unauthorized attacker to execute code over a network.

### 120. CVE-2026-103596｜WatchGuard / Fireware OS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:22.040)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:22.040 / 2026-12-08T19:17:47.820
- **官方描述（原文）**：A server-side request forgery (SSRF) vulnerability in Fireware OS's WebFTP proxy allows a remote attacker operating a malicious FTP server to cause the Firebox to attempt connections to arbitrary internal network addresses by returning a specially crafted response when a user connects to the attacker's server through WebFTP.

### 121. CVE-2025-3274｜OpenText / Advanced Authentication
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T21:18:09.767)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T21:18:09.767 / 2026-12-08T21:18:09.933
- **官方描述（原文）**：An improper session invalidation vulnerability in OpenText Advanced Authentication allows a previously authenticated session cookie to remain valid after the user logs out until the cookie's administrator-configured expiration time. Exploitation requires an attacker to obtain a valid session cookie through a prior successful attack. The attacker can then impersonate the affected user and perform operations permitted by that user's privileges until the cookie expires. All versions of Advanced Authentication 6.4 and 6.5 are affected. Advanced Authentication 6.6 is the first fixed release, and all 6.6 releases include the correction.

### 122. CVE-2024-35233｜geoserver / geoserver
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T21:18:08.243)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T21:18:08.243 / 2026-12-08T21:18:08.243
- **官方描述（原文）**：GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.6 and 2.28.5, an administrator could create an ImageMosaic coverage store in any directory writable by the GeoServer process and use POST /rest/workspaces/{workspace}/coveragestores/{store}/file.{format}?filename={name} to write an arbitrary file name and content without a file-type check. Placing a JSP file in a servlet-container web application directory such as Tomcat webapps/ROOT could execute code with the operating-system privileges of the servlet container. GeoServer 2.24.1 limited the reachable location for some deployments, but Tomcat on Windows remained affected. This issue is fixed in versions 2.27.6, 2.28.5, and 3.0.0.

### 123. CVE-2026-77594｜mage-os / mageos-magento2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:19:06.760)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:19:06.760 / 2026-12-08T20:18:37.733
- **官方描述（原文）**：Mage-OS is an independent open-source distribution of Magento Open Source. From 3.0.0 until 3.2.0, the interactive bin/magento install workflow reaches backupExistingConfig() in setup/src/MageOS/Installer/Model/Stage/MagentoInstallationStage.php when app/etc/env.php already exists and the operator accepts the default Backup existing env.php prompt. The installer copies the 0600 configuration file to env.php.backup.TIMESTAMP with permissions derived from the process umask, commonly 0644, and without a PHP extension. Other local users on shared hosts can read crypt/key, database, Redis, and AMQP credentials from the backup, and a legacy deployment that exposes the repository root as the web document root can serve the backup as plaintext. The remote path additionally requires the root-as-document-root misconfiguration. This issue is fixed in version 3.2.0.

### 124. CVE-2026-64820｜NextLoop / Grow CRM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T16:18:11.603)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T16:18:11.603 / 2026-12-08T17:17:41.753
- **官方描述（原文）**：NextLoop Grow CRM 3.2 and prior contains a stored cross-site scripting vulnerability that allows unauthenticated attackers who self-register a client account, or authenticated staff users who edit their own profile, to execute arbitrary JavaScript in an administrator's browser by storing script payloads in the first name and last name fields. The payload executes when an administrator opens the user's record and clicks View Activity, which renders the stored names without output encoding.

### 125. CVE-2026-45093｜eProsima / Fast-DDS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T18:24:20.000)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T18:24:20.000 / 2026-12-08T19:18:53.223
- **官方描述（原文）**：eProsima Fast DDS is a C++ implementation of the DDS (Data Distribution Service) standard of the OMG (Object Management Group). Prior to versions 2.6.12, 2.14.7, 3.2.5, 3.4.3, and 3.6.2, RTCPMessageManager::readSerializedPayload() copies a size that includes a six-byte encapsulation and length header from data + 6, a position after that header. In the reported TCP RTCP message path, this can read six bytes beyond the logical payload source range. Depending on memory layout and runtime behavior, the out-of-bounds read could cause denial of service or expose adjacent memory; the advisory does not demonstrate remote disclosure or claim code execution. This issue is fixed in versions 2.6.12, 2.14.7, 3.2.5, 3.4.3, and 3.6.2.

### 126. CVE-2026-147586｜javers / javers-persistence-mongo
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:18:50.800)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:18:50.800 / 2026-12-08T19:18:50.800
- **官方描述（原文）**：JaVers javers-persistence-mongo 3.2.0 before 7.13.2 contains an authorization bypass vulnerability in MongoRepository.applyQueryParams() that discards the existing query scope when commit id filters are applied. Attackers who can supply commit ids to queries scoped with byInstanceId() can retrieve audited snapshots of other objects, including property values, author and commit properties.

### 127. CVE-2026-147447｜sabre-io / Baikal
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T16:18:08.060)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.1 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T16:18:08.060 / 2026-12-08T17:17:36.180
- **官方描述（原文）**：Baikal before 0.13.1 contains a stored cross-site scripting vulnerability that allows authenticated non-admin DAV users to inject script by creating calendars or address books with crafted URIs. Attackers can use MKCALENDAR or MKCOL with a URI containing a double quote and HTML markup that breaks out of the unescaped data-bs-content attribute, executing script when an administrator views the user's Calendars or Address Books page to act as the administrator.

### 128. CVE-2026-147271｜InternLM / lmdeploy
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T15:17:58.367)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T15:17:58.367 / 2026-12-08T16:18:02.760
- **官方描述（原文）**：InternLM LMDeploy through 0.18.0 contains a local file disclosure vulnerability that allows unauthenticated remote clients to read server-local media files by supplying file URLs or raw paths. Attackers can reference absolute paths in image_url, video_url, or audio_url chat request items, which load_from_url() opens without restriction, to have the model reveal file contents.

### 129. CVE-2026-134011｜notepad-plus-plus / notepad-plus-plus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T19:17:55.243)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.6 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T19:17:55.243 / 2026-12-08T20:17:45.600
- **官方描述（原文）**：Notepad++ is a free and open-source source code editor. Prior to 8.9.8, an attacker who can place or modify a session.xml file in a Notepad++ settings directory read by the victim can control backupFilePath consumed by NppParameters::getSessionFromXmlTree() in PowerEditor/src/Parameters.cpp. The function attempts to confine the path by applying PathCanonicalize() and requiring the result to begin with the configured backup-directory prefix. A crafted absolute path can place forward-slash dot-segment traversal after that valid prefix because PathCanonicalize() leaves forward slashes unresolved while later Windows file operations treat both slash forms as separators. This mismatch allows backupCurrentBuffer() in PowerEditor/src/ScintillaComponent/Buffer.cpp to resolve the path through GetFullPathName() and overwrite an existing file outside the backup directory, or allows deleteBufferBackup() to delete that file through DeleteFile(), limited to paths the Notepad++ process can modify or delete. Snapshot or periodic backup must be enabled, the victim must open and save or close the restored document, and a deletion target must already exist. An elevated Notepad++ process can amplify the impact to files accessible with elevated permissions. Overwrite content is limited because snapshot restore loads the buffer from the referenced backup file rather than accepting attacker-chosen replacement content. The advisory reports integrity and availability impact but no confidentiality impact. This issue is fixed in version 8.9.8.

### 130. CVE-2026-133457｜Significant-Gravitas / AutoGPT
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T22:19:17.287)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T22:19:17.287 / 2026-12-08T23:18:21.733
- **官方描述（原文）**：AutoGPT is a workflow automation platform for creating, deploying, and managing continuous artificial intelligence agents. From 0.6.50 until 0.9.0, BrowserNavigateTool in autogpt_platform/backend/backend/copilot/tools/agent_browser.py called validate_url_host only for the initial browser_navigate URL and then passed it to agent-browser, whose Chromium process independently followed redirects, later navigation, and subresource requests or performed a second DNS resolution without using the checked addresses. An authenticated user, or prompt-injected content steering AutoPilot, could use a public URL to reach loopback, private, or cloud metadata addresses and receive rendered internal content in the tool response. Direct blocked URLs remained rejected, and an IMDSv2-only metadata service additionally requires a token request the browser tool does not make. This issue is fixed in version 0.9.0.

### 131. CVE-2026-147509｜Yunion / Cloudpods
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-08T17:17:38.083)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-08T17:17:38.083 / 2026-12-08T18:24:17.743
- **官方描述（原文）**：Cloudpods through 4.1.0-rc.4 contains an insecure direct object reference vulnerability in SGuest.PerformAttachnetwork that allows authenticated project users to attach other tenants' private networks to their servers. Attackers can pass another tenant's network id to the attach-network action, obtaining an address in the victim's subnet and gaining layer-2 adjacency to victim hosts.


## P1｜立即優先處理

目前沒有 P1 項目。

## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-48742 | P3 / 38 | coollabsio / coolify | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-103934 | P3 / 38 | agentfront / enclave | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-147017 | WATCH / 28 | MISP / MISP | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-146996 | WATCH / 28 | MISP / MISP | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147018 | WATCH / 20 | MISP / MISP | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147011 | WATCH / 20 | MISP / MISP | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147168 | WATCH / 12 | MISP / MISP | v4.0 5.3 (MEDIUM) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147015 | WATCH / 12 | MISP / MISP | v4.0 5.3 (MEDIUM) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147014 | WATCH / 12 | MISP / MISP | v4.0 5.3 (MEDIUM) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147007 | WATCH / 12 | MISP / MISP | v4.0 5.3 (MEDIUM) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147006 | WATCH / 12 | MISP / MISP | v4.0 6.9 (MEDIUM) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147003 | WATCH / 12 | MISP / MISP | v4.0 5.3 (MEDIUM) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147001 | WATCH / 12 | MISP / MISP | v4.0 5.3 (MEDIUM) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-147000 | WATCH / 12 | MISP / MISP | v4.0 5.3 (MEDIUM) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-146999 | WATCH / 12 | MISP / MISP | v4.0 5.3 (MEDIUM) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-76637 | WATCH / 30 | Diamond Key International / Omega 5000 | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-63340 | WATCH / 30 | eProsima / Fast-DDS | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-53588 | WATCH / 30 | eProsima / Fast-DDS | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-49863 | WATCH / 30 | eProsima / Fast-DDS | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-49861 | WATCH / 30 | eProsima / Fast-DDS | v3.1 7.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-48738 | WATCH / 30 | coollabsio / coolify | v3.1 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147561 | WATCH / 30 | HID Global / Mercury EP1502 | v4.0 8.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147285 | WATCH / 30 | qpdf / qpdf | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147283 | WATCH / 30 | Worklenz / worklenz | v4.0 7.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147269 | WATCH / 30 | InternLM / lmdeploy | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147264 | WATCH / 30 | MISP / MISP | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-137016 | WATCH / 30 | rabbitmq / rabbitmq-server | v4.0 8.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-96240 | WATCH / 28 | Microsoft / Microsoft Identity Manager | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-93887 | WATCH / 28 | WatchGuard / Fireware OS | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-85283 | WATCH / 28 | agentfront / enclave | v3.1 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：30。
- EPSS 未確認：30；Exploitation status 未確認：1。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-09T12:11:15.848598+00:00`；Delta generated at：`2026-12-09T12:11:15.848598+00:00`。

---

## 可驗證資料來源

- **CVE-2026-147017** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147017)
- **CVE-2026-146996** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146996)
- **CVE-2026-147018** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147018)
- **CVE-2026-147011** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147011)
- **CVE-2026-147168** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147168)
- **CVE-2026-147015** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147015)
- **CVE-2026-147014** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147014)
- **CVE-2026-147007** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147007)
- **CVE-2026-147006** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147006)
- **CVE-2026-147003** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147003)
- **CVE-2026-147001** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147001)
- **CVE-2026-147000** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147000)
- **CVE-2026-146999** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146999)
- **CVE-2026-48742** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-48742)
- **CVE-2026-103934** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-103934)
- **CVE-2026-76637** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-76637)
- **CVE-2026-63340** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-63340)
- **CVE-2026-53588** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-53588)
- **CVE-2026-49863** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-49863)
- **CVE-2026-49861** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-49861)
- **CVE-2026-48738** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-48738)
- **CVE-2026-147561** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147561)
- **CVE-2026-147285** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147285)
- **CVE-2026-147283** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147283)
- **CVE-2026-147269** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147269)
- **CVE-2026-147264** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147264)
- **CVE-2026-137016** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137016)
- **CVE-2026-96240** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-96240)
- **CVE-2026-93887** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-93887)
- **CVE-2026-85283** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-85283)
- **CVE-2026-85282** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-85282)
- **CVE-2026-79765** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-79765)
- **CVE-2026-77631** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77631)
- **CVE-2026-76638** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-76638)
- **CVE-2026-76636** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-76636)
- **CVE-2026-76112** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-76112)
- **CVE-2026-59737** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-59737)
- **CVE-2026-48739** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-48739)
- **CVE-2026-45493** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-45493)
- **CVE-2026-44816** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-44816)
- **CVE-2026-24224** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-24224)
- **CVE-2026-147579** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147579)
- **CVE-2026-147524** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147524)
- **CVE-2026-147502** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147502)
- **CVE-2026-147374** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147374)
- **CVE-2026-147359** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147359)
- **CVE-2026-147358** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147358)
- **CVE-2026-147357** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147357)
- **CVE-2026-147356** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147356)
- **CVE-2026-147279** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147279)
- **CVE-2026-147068** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147068)
- **CVE-2026-147065** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147065)
- **CVE-2026-147030** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147030)
- **CVE-2026-146765** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146765)
- **CVE-2026-146764** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146764)
- **CVE-2026-146763** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146763)
- **CVE-2026-145700** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145700)
- **CVE-2026-144371** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144371)
- **CVE-2026-143944** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143944)
- **CVE-2026-142748** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142748)
- **CVE-2026-142511** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142511)
- **CVE-2026-142510** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142510)
- **CVE-2026-141666** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141666)
- **CVE-2026-141501** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141501)
- **CVE-2026-141500** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141500)
- **CVE-2026-141475** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141475)
- **CVE-2026-141373** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141373)
- **CVE-2026-141275** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141275)
- **CVE-2026-141168** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141168)
- **CVE-2026-141165** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141165)
- **CVE-2026-138263** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138263)
- **CVE-2026-138008** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138008)
- **CVE-2026-137830** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137830)
- **CVE-2026-136805** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136805)
- **CVE-2026-136790** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136790)
- **CVE-2026-136785** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136785)
- **CVE-2026-136774** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136774)
- **CVE-2026-136562** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136562)
- **CVE-2026-136561** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136561)
- **CVE-2026-136558** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136558)
- **CVE-2026-136470** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136470)
- **CVE-2026-136469** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136469)
- **CVE-2026-136468** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136468)
- **CVE-2026-136467** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136467)
- **CVE-2026-136466** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136466)
- **CVE-2026-136465** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136465)
- **CVE-2026-136464** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136464)
- **CVE-2026-136463** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136463)
- **CVE-2026-135353** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135353)
- **CVE-2026-135352** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135352)
- **CVE-2026-135332** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135332)
- **CVE-2026-133164** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133164)
- **CVE-2026-132874** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132874)
- **CVE-2026-132575** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132575)
- **CVE-2026-132573** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132573)
- **CVE-2026-132566** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132566)
- **CVE-2026-131664** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-131664)
- **CVE-2026-130526** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130526)
- **CVE-2026-130196** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130196)
- **CVE-2026-130134** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130134)
- **CVE-2026-130098** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130098)
- **CVE-2026-130095** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130095)
- **CVE-2026-129311** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129311)
- **CVE-2026-129245** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129245)
- **CVE-2026-129189** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129189)
- **CVE-2026-129184** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129184)
- **CVE-2026-129183** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129183)
- **CVE-2026-129112** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129112)
- **CVE-2026-129093** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129093)
- **CVE-2026-128173** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128173)
- **CVE-2026-126260** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-126260)
- **CVE-2026-126124** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-126124)
- **CVE-2026-125570** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125570)
- **CVE-2026-122851** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-122851)
- **CVE-2026-121879** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-121879)
- **CVE-2026-118158** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-118158)
- **CVE-2026-110801** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-110801)
- **CVE-2026-110796** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-110796)
- **CVE-2026-109470** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109470)
- **CVE-2026-103596** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-103596)
- **CVE-2025-3274** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2025-3274)
- **CVE-2024-35233** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-35233)
- **CVE-2026-77594** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77594)
- **CVE-2026-64820** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-64820)
- **CVE-2026-45093** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-45093)
- **CVE-2026-147586** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147586)
- **CVE-2026-147447** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147447)
- **CVE-2026-147271** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147271)
- **CVE-2026-134011** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-134011)
- **CVE-2026-133457** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133457)
- **CVE-2026-147509** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147509)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
