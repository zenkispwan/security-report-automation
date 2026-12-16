# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**49** 筆符合目前門檻的重要變化；事件統計：NEW_CVE=49。
- Intelligence 候選：**30** 筆；P1 **0**、P2 **0**、P3 **0**、WATCH **30**。
- Baseline：state / generated_at=2026-12-15T19:56:02.554321+00:00 / available=true。
- 目前 compact intelligence 中沒有 P1 項目。

## Daily Delta｜自上一份報告的重要變化

本次共有 **49** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-152969｜sooperset / mcp-atlassian
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:20:16.360)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.0 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:20:16.360 / 2026-12-15T23:18:38.123
- **官方描述（原文）**：mcp-atlassian before 0.24.1 binds its OAuth setup callback server to all network interfaces even when the redirect URI is a loopback address. Its CallbackHandler accepts code and state values from any client without origin or state checks. A network-adjacent attacker can send a forged callback request to abort OAuth setup. If the state value is known, the attacker can inject their own authorization code, which the victim exchanges and stores, causing OAuth session fixation.

### 2. CVE-2026-95505｜ABB / WelcomeIP (China)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T11:18:10.620)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T11:18:10.620 / 2026-12-16T11:18:10.620
- **官方描述（原文）**：Use of Hard-coded Credentials vulnerability in ABB WelcomeIP (China). This issue affects WelcomeIP (China): 1.0, 1.08, 2.14, 2.2+, and 2.3+.

### 3. CVE-2026-153349｜Tenda / AC6
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T11:18:04.760)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T11:18:04.760 / 2026-12-16T11:18:05.197
- **官方描述（原文）**：A security vulnerability has been detected in Tenda AC6 15.03.05.16. Affected by this issue is some unknown functionality of the file /goform/fast_setting_internet_set of the component httpd. Such manipulation of the argument mac/staticIp leads to os command injection. The attack may be performed from remote. The exploit has been disclosed publicly and may be used.

### 4. CVE-2026-153274｜Google / Chrome
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T00:23:54.027)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T00:23:54.027 / 2026-12-16T11:18:02.663
- **官方描述（原文）**：Use after free in Input in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### 5. CVE-2026-153175｜Google / Chrome
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T00:23:41.833)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T00:23:41.833 / 2026-12-16T11:18:01.353
- **官方描述（原文）**：Use after free in Model in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### 6. CVE-2026-153152｜Google / Chrome
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T00:23:39.063)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T00:23:39.063 / 2026-12-16T11:18:01.013
- **官方描述（原文）**：Use after free in Views in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to potentially execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### 7. CVE-2026-153140｜Google / Chrome
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T00:23:37.627)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T00:23:37.627 / 2026-12-16T11:18:00.640
- **官方描述（原文）**：Use after free in Safebrowsing in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: Low)

### 8. CVE-2026-153120｜Google / Chrome
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T00:23:35.160)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T00:23:35.160 / 2026-12-16T11:18:00.443
- **官方描述（原文）**：Use after free in Downloads in Google Chrome prior to 159.0.8154.107 allowed a remote attacker leveraging social engineering to execute arbitrary code outside the sandbox via a crafted HTML page. (Chromium security severity: High)

### 9. CVE-2026-152982｜dinhvh / libetpan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T00:23:32.097)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T00:23:32.097 / 2026-12-16T00:23:32.097
- **官方描述（原文）**：libEtPan through 2.0.1 contains an improper certificate validation vulnerability in the GnuTLS backend that accepts any server certificate because ssl_data_new() performs gnutls_handshake() without verifying the peer. On-path attackers can present a self-signed certificate for an unrelated host to intercept IMAP, POP3 and SMTP sessions, capturing passwords, OAuth2 tokens and messages.

### 10. CVE-2026-152981｜dinhvh / libetpan
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T00:23:31.920)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T00:23:31.920 / 2026-12-16T00:23:31.920
- **官方描述（原文）**：libEtPan through 2.0.1 contains an improper certificate validation vulnerability in mailstream_openssl.c that fails to verify server hostnames and skips certificate verification unless mailstream_ssl_set_server_certicate() is called. On-path attackers can present any certificate to intercept IMAP, POP3 and SMTP sessions and capture passwords, OAuth2 tokens and message contents.

### 11. CVE-2026-152979｜sooperset / mcp-atlassian
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:20:17.220)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:20:17.220 / 2026-12-15T22:20:17.220
- **官方描述（原文）**：mcp-atlassian from 0.22.0 before 0.23.1 contains an authentication bypass vulnerability that allows unauthenticated attackers to execute tools because UserTokenMiddleware never matches the /sse and /messages paths under SSE transport. With ALLOW_GLOBAL_CRED_FALLBACK enabled, attackers can call tools like jira_search over SSE sessions to read, create, and delete Jira and Confluence content using the operator's credentials.

### 12. CVE-2026-152952｜sooperset / mcp-atlassian
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:20:10.807)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:20:10.807 / 2026-12-15T22:20:10.807
- **官方描述（原文）**：mcp-atlassian before 0.24.1 contains a path injection and SSRF vulnerability that allows tool callers to make authenticated requests by supplying an unvalidated attachment_id to confluence_download_attachment. Attackers can use ../ sequences to read arbitrary Confluence REST paths bypassing READ_ONLY_MODE, and absolute _links.download URLs forward the Bearer token to external hosts.

### 13. CVE-2026-152871｜SAML-Toolkits / python3-saml
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T20:21:24.973)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T20:21:24.973 / 2026-12-15T20:21:24.973
- **官方描述（原文）**：python3-saml through 1.16.0 contains a metadata signature wrapping vulnerability in OneLogin_Saml2_Utils.validate_metadata_sign() that fails to verify the signature Reference URI targets the trusted root element. Attackers who can supply or alter SAML metadata can nest a genuinely signed descriptor inside a forged root EntityDescriptor with attacker-chosen entityID, SSO endpoint and certificate to impersonate the identity provider and log in as any user.

### 14. CVE-2026-152803｜AWS / media-resource-manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T20:21:22.340)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T20:21:22.340 / 2026-12-15T22:20:05.017
- **官方描述（原文）**：Improper verification of cryptographic signature in the API authorizer in Media Resource Manager before 1.0.4 might allow a remote unauthenticated actor to obtain administrator access to the deployment and its managed workstations via a forged identity token sent to the deployment's API. To remediate this issue, users should upgrade to version 1.0.4 or later and review their deployment for unexpected activity.

### 15. CVE-2026-150559｜Pixar Labs / Master Addons for Elementor
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T09:17:54.537)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T09:17:54.537 / 2026-12-16T09:17:54.710
- **官方描述（原文）**：Unrestricted Upload of File with Dangerous Type vulnerability in Pixar Labs Master Addons for Elementor master-addons allows Upload a Web Shell to a Web Server.This issue affects Master Addons for Elementor: from n/a before 3.2.9.

### 16. CVE-2026-149647｜Symfony / symfony/psr-http-message-bridge
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T09:17:52.927)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T09:17:52.927 / 2026-12-16T09:17:52.927
- **官方描述（原文）**：PSR-7 doesn't keep the query params of a server request in sync with its URI. HttpFoundationFactory::createRequest() took the QUERY_STRING server parameter from the URI, and the query bag from the params. With RoadRunner and runtime/roadrunner-symfony-nyholm, a # in the request target ends the query of the URI, but not the query params. nginx, Caddy and Traefik forward such a # with their default configuration. UriSigner and the cache key of HttpCache then read other values than FragmentListener and the controllers. A client can add parameters after a # to a signed URL, and the signature still matches: - A signed /_fragment URL, like the URL of a hinclude fragment in a page, runs another controller with chosen arguments. On 6.4, the controller resolver only triggers a deprecation when the callable isn't an allowed controller. So adding #&_path=... lets the client call any PHP callable, like system(). On 7.4 and later, the client can only call the controllers of the application. - A signed link accepts parameters chosen by the client. - HttpCache stores a page under the URL of another page. Applications that don't use the PSR-7 bridge aren't affected. Versions 1.x and 2.x of the standalone symfony/psr-http-message-bridge package have the same code. They aren't maintained anymore. QUERY_STRING is now built from the query params when they differ from the query of the URI. It's kept as is when the params are empty, since some implementations don't fill them. PsrHttpFactory also encodes a # of the query string, instead of letting it start a fragment of the URI.

### 17. CVE-2026-145201｜e4jvikwp / VikAppointments Services Booking Calendar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T04:17:47.283)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T04:17:47.283 / 2026-12-16T04:17:47.447
- **官方描述（原文）**：The VikAppointments Services Booking Calendar plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 1.2.24 via the getTemplate function. This is due to missing capability checks on the media.dropupload and configuration.mailpreview AJAX tasks, combined with a bypassable pre-dispatch hook and a publicly leaked nonce. This makes it possible for unauthenticated attackers to upload files that may be executable, which makes remote code execution possible. A valid nonce is publicly emitted on any page rendering the [vikappointments view="employeeslist"] shortcode, and the capability-check callback can be silently skipped by setting option=other in the request, which rewrites the pre-dispatch hook name to an unregistered hook.

### 18. CVE-2026-143980｜DDVTECH / mistserver
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T20:20:40.933)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T20:20:40.933 / 2026-12-15T20:20:40.933
- **官方描述（原文）**：MistServer before 3.13.1 contains a server-side request forgery vulnerability in the RTMP output handler that allows unauthenticated viewers to make the server issue HEAD and GET requests to attacker-chosen URLs by supplying the audio parameter in the play stream name, which is passed directly to HTTP::URIReader::open without validation. Attackers can target the local controller API on port 4242, which trusts requests lacking X-Forwarded-For or X-Real-IP headers as local and authorized, to add a stream with a ts-exec source and achieve remote code execution as the MistServer process user (root in the official image).

### 19. CVE-2026-141463｜browsefyi / LocalFonts
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T08:19:17.497)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T08:19:17.497 / 2026-12-16T08:19:17.667
- **官方描述（原文）**：The LocalFonts plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 2.0.1 via the lgfl_process_google_font function. This is due to substring-only URL validation that checks only for the literal string 'fonts.googleapis.com/css' anywhere in the URL, combined with no host allowlist, extension allowlist, MIME type check, or scheme restriction on the fetched content written to disk. This makes it possible for unauthenticated attackers to upload files that may be executable, which makes remote code execution possible. An unauthenticated attacker can inject a malicious URL into the frontend HTML output by reflecting a crafted value through the ?s= search parameter; the plugin's output-buffer scanner detects the spoofed Google Fonts URL and schedules its download via WP-Cron, requiring no authentication, nonce, victim interaction, or non-default configuration.

### 20. CVE-2026-140311｜CISA / Malcolm
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:44.413)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:44.413 / 2026-12-15T22:19:44.413
- **官方描述（原文）**：An authenticated user with upload access submits an HTML file containing an inline script through FilePond’s process step and receives a transfer ID in the response. They then direct a target, such as another logged-in Malcolm user, to open a URL serving that file back, such as /server/php/?restore=<id> or one of the static transfer-directory paths. The script executes on the Malcolm origin in the victim’s session, can call any Malcolm API endpoint the victim is authorized for, and can exfiltrate the results to an external

### 21. CVE-2026-137554｜Red Hat / Red Hat Enterprise Linux 10
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T11:17:47.590)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T11:17:47.590 / 2026-12-16T11:17:47.813
- **官方描述（原文）**：The dynamic-certificate backend does not perform authorization checks on LDAP operations that modify the server's NSS certificate trust store, allowing an unauthenticated network client to insert an untrusted certificate authority, alter or remove existing certificate trust entries, and modify the encryption configuration container's own access-control instructions. Where certificate-to-identity mapping is configured, this may additionally allow authentication as an existing identity without credentials.

### 22. CVE-2026-135648｜wedevs / User Frontend – Membership, User Registration, User Profile, User Directory & Content Restriction with Frontend Post Submission
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T04:17:45.887)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T04:17:45.887 / 2026-12-16T04:17:46.067
- **官方描述（原文）**：The User Frontend – Membership, User Registration, User Profile, User Directory & Content Restriction with Frontend Post Submission plugin for WordPress is vulnerable to Privilege Escalation via Account Takeover in all versions up to, and including, 4.3.15 This is due to an asymmetry between the protected-shortcode guard in the `submit_post` function — which uses `wpuf_normalize_for_shortcode_check()` to perform a literal `stripos()` search for `[wpuf-registration` — and the save path, which additionally calls `strip_shortcodes()` before persisting content via `wp_insert_post()`; a nested `post_content` payload such as `[wpuf-reg[caption]istration role="editor"]` bypasses the guard's literal match, whereupon `strip_shortcodes()` collapses it into a live `[wpuf-registration role="editor"]` shortcode that is stored and rendered unimpeded because the render-time safety net `wpuf_modify_shortcodes()` is never triggered (the frontend submission path does not write the `_edit_last` post meta it requires), and `is_role_allowed_for_registration()` accepts the Editor role by design since its forbidden-capability list omits `unfiltered_html`, `edit_others_posts`, `publish_pages`, `moderate_comments`, and other editor-level capabilities. This makes it possible for unauthenticated attackers to create a publicly accessible registration form that grants any registrant a full Editor account — with capabilities including `unfiltered_html`, `edit_others_posts`, `delete_others_posts`, `publish_pages`, and `moderate_comments` — by publishing a post that renders the attacker-controlled shortcode and completing the resulting registration. Authentication of Subscriber-level or above is required only when the targeted WPUF form does not have guest posting enabled. Successful exploitation gives the attacker control of a distinct, already-privileged editor account; it does not promote the attacker's original account. Exploitation by unauthenticated attackers requires that a WPUF submission form is configured with post_permission='guest_post' (non-default). On a default installation, where that is not configured, the vulnerability requires attackers with subscriber-level access and above.

### 23. CVE-2026-133427｜hwk-fr / WP Steam Auth
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T09:17:45.570)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T09:17:45.570 / 2026-12-16T09:17:45.750
- **官方描述（原文）**：The WP Steam Auth plugin for WordPress is vulnerable to Authentication Bypass in all versions up to, and including, 0.6.4. This is due to the plugin's OpenID login callback trusting any OpenID provider named in the request's 'openid.claimed_id' parameter, and not stopping when the returned identity is not a Steam identity: the Steam ID is then empty, the user lookup drops its value filter, and the first user who has linked a Steam account is logged in. This makes it possible for unauthenticated attackers to log in as that user, which is an administrator when an administrator has linked their Steam account. The vulnerability can only be exploited if at least one user has linked a Steam account; the attacker cannot choose which account is taken over.

### 24. CVE-2026-127583｜Oracle Corporation / Oracle Hyperion Calculation Manager
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:36.800)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:36.800 / 2026-12-15T22:19:36.800
- **官方描述（原文）**：Vulnerability in the Oracle Hyperion Calculation Manager product of Oracle Hyperion (component: Rules). The supported version that is affected is 11.2.26. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Hyperion Calculation Manager. While the vulnerability is in Oracle Hyperion Calculation Manager, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in takeover of Oracle Hyperion Calculation Manager. CVSS 3.1 Base Score 9.9 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H).

### 25. CVE-2026-127581｜Oracle Corporation / Oracle Hospitality OPERA 5 Property Services
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:36.483)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:36.483 / 2026-12-15T22:19:36.483
- **官方描述（原文）**：Vulnerability in the Oracle Hospitality OPERA 5 Property Services product of Oracle Hospitality Applications (component: Opera Servlet). Supported versions that are affected are 5.6.27.0-5.6.27.9 and 5.6.28.0-5.6.28.3. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Hospitality OPERA 5 Property Services. Successful attacks require human interaction from a person other than the attacker and while the vulnerability is in Oracle Hospitality OPERA 5 Property Services, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in takeover of Oracle Hospitality OPERA 5 Property Services. CVSS 3.1 Base Score 9.0 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:H/I:H/A:H).

### 26. CVE-2026-127566｜Oracle Corporation / Oracle Business Intelligence Enterprise Edition
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:34.217)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:34.217 / 2026-12-16T05:18:47.563
- **官方描述（原文）**：Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: BI Platform Security). Supported versions that are affected are 8.2.0.0.0, 12.2.1.4.0 and 26.01.0.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via TLS to compromise Oracle Business Intelligence Enterprise Edition. Successful attacks of this vulnerability can result in unauthorized creation, deletion or modification access to critical data or all Oracle Business Intelligence Enterprise Edition accessible data as well as unauthorized access to critical data or complete access to all Oracle Business Intelligence Enterprise Edition accessible data. CVSS 3.1 Base Score 9.1 (Confidentiality and Integrity impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N).

### 27. CVE-2026-127507｜Oracle Corporation / Oracle Database Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:24.710)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:24.710 / 2026-12-16T05:18:47.350
- **官方描述（原文）**：Vulnerability in the XML Database component of Oracle Database Server. Supported versions that are affected are 19.3-19.32, 21.3-21.24 and 23.4.0-23.26.3. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTPS to compromise XML Database. Successful attacks of this vulnerability can result in takeover of XML Database. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### 28. CVE-2026-127506｜Oracle Corporation / Oracle Text
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:24.523)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:24.523 / 2026-12-15T22:19:24.523
- **官方描述（原文）**：Vulnerability in the Oracle Text component of Oracle Database Server. Supported versions that are affected are 19.3-19.33, 21.3-21.24 and 23.4.0-23.26.4. Easily exploitable vulnerability allows low privileged attacker having Create Session privilege with network access via Oracle Net to compromise Oracle Text. While the vulnerability is in Oracle Text, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in takeover of Oracle Text. CVSS 3.1 Base Score 9.9 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H).

### 29. CVE-2026-127505｜Oracle Corporation / Oracle Autonomous Database Serverless
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:24.353)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:24.353 / 2026-12-15T22:19:24.353
- **官方描述（原文）**：Vulnerability in the Oracle Autonomous Database Serverless product of Oracle Autonomous Database Serverless (component: ADBS Docker Image). Supported versions that are affected are 26.9.4.1-26ai and 26.9.4.2. Easily exploitable vulnerability allows high privileged attacker with network access via Oracle Net to compromise Oracle Autonomous Database Serverless. While the vulnerability is in Oracle Autonomous Database Serverless, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in takeover of Oracle Autonomous Database Serverless. CVSS 3.1 Base Score 9.1 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H).

### 30. CVE-2026-127470｜Oracle Corporation / Oracle Forms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:19.413)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:19.413 / 2026-12-15T22:19:19.413
- **官方描述（原文）**：Vulnerability in the Oracle Forms product of Oracle Fusion Middleware (component: Forms Services, C/S, Charmode). Supported versions that are affected are 12.2.1.19.0 and 14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via HTTP to compromise Oracle Forms. While the vulnerability is in Oracle Forms, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in takeover of Oracle Forms. CVSS 3.1 Base Score 9.9 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H).

### 31. CVE-2026-127468｜Oracle Corporation / Oracle Forms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:19.117)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:19.117 / 2026-12-16T05:18:47.160
- **官方描述（原文）**：Vulnerability in the Oracle Forms product of Oracle Fusion Middleware (component: Forms Services, C/S, Charmode). Supported versions that are affected are 12.2.1.19.0 and 14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via HTTP to compromise Oracle Forms. Successful attacks of this vulnerability can result in takeover of Oracle Forms. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### 32. CVE-2026-127463｜Oracle Corporation / Oracle Internet Directory
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:18.790)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:18.790 / 2026-12-16T05:18:46.967
- **官方描述（原文）**：Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory. Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### 33. CVE-2026-127457｜Oracle Corporation / Oracle Internet Directory
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:17.867)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:17.867 / 2026-12-15T22:19:17.867
- **官方描述（原文）**：Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID Replication Server). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.1.0. Easily exploitable vulnerability allows high privileged attacker with network access via LDAP to compromise Oracle Internet Directory. While the vulnerability is in Oracle Internet Directory, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 9.1 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:H/I:H/A:H).

### 34. CVE-2026-127454｜Oracle Corporation / Oracle Internet Directory
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:17.390)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:17.390 / 2026-12-16T05:18:46.803
- **官方描述（原文）**：Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory. Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### 35. CVE-2026-127451｜Oracle Corporation / Oracle Internet Directory
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:16.930)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:16.930 / 2026-12-16T05:18:46.640
- **官方描述（原文）**：Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory. Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### 36. CVE-2026-127448｜Oracle Corporation / Oracle Internet Directory
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:16.387)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:16.387 / 2026-12-16T05:18:46.450
- **官方描述（原文）**：Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.1.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via LDAP to compromise Oracle Internet Directory. Successful attacks of this vulnerability can result in takeover of Oracle Internet Directory. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### 37. CVE-2026-127438｜Oracle Corporation / Oracle Managed File Transfer
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:14.800)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:14.800 / 2026-12-16T05:18:46.270
- **官方描述（原文）**：Vulnerability in the Oracle Managed File Transfer product of Oracle Fusion Middleware (component: MFT Runtime Server). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with network access via SOAP to compromise Oracle Managed File Transfer. Successful attacks of this vulnerability can result in takeover of Oracle Managed File Transfer. CVSS 3.1 Base Score 9.8 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H).

### 38. CVE-2026-127436｜Oracle Corporation / Oracle Business Process Management Suite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:14.460)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:14.460 / 2026-12-15T22:19:14.460
- **官方描述（原文）**：Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: BPM Composer). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.0.0. Easily exploitable vulnerability allows unauthenticated attacker with logon to the infrastructure where Oracle Business Process Management Suite executes to compromise Oracle Business Process Management Suite. While the vulnerability is in Oracle Business Process Management Suite, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in unauthorized creation, deletion or modification access to critical data or all Oracle Business Process Management Suite accessible data as well as unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data. CVSS 3.1 Base Score 9.0 (Confidentiality and Integrity impacts). CVSS Vector: (CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:N).

### 39. CVE-2026-127434｜Oracle Corporation / Oracle Business Process Management Suite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:14.147)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:14.147 / 2026-12-15T22:19:14.147
- **官方描述（原文）**：Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via SOAP to compromise Oracle Business Process Management Suite. While the vulnerability is in Oracle Business Process Management Suite, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in unauthorized creation, deletion or modification access to critical data or all Oracle Business Process Management Suite accessible data as well as unauthorized access to critical data or complete access to all Oracle Business Process Management Suite accessible data. CVSS 3.1 Base Score 9.6 (Confidentiality and Integrity impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N).

### 40. CVE-2026-127430｜Oracle Corporation / Service Delivery Platform
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:13.520)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:13.520 / 2026-12-15T22:19:13.520
- **官方描述（原文）**：Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler). Supported versions that are affected are 12.2.1.4.0 and 14.1.2.0.0. Easily exploitable vulnerability allows low privileged attacker with network access via T3, IIOP to compromise Service Delivery Platform. While the vulnerability is in Service Delivery Platform, attacks may significantly impact additional products (scope change). Successful attacks of this vulnerability can result in takeover of Service Delivery Platform. CVSS 3.1 Base Score 9.9 (Confidentiality, Integrity and Availability impacts). CVSS Vector: (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H).

### 41. CVE-2026-125284｜e4jvikwp / VikAppointments Services Booking Calendar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T09:17:45.367)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T09:17:45.367 / 2026-12-16T09:17:45.533
- **官方描述（原文）**：The VikAppointments Services Booking Calendar plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 1.2.23 via the upload function. This is due to missing executable-extension validation in the upload function, which bypasses WordPress file upload APIs entirely by calling move_uploaded_file() directly without wp_handle_upload(), wp_check_filetype_and_ext(), or any deny-list for executable extensions. This makes it possible for unauthenticated attackers to upload files that may be executable, which makes remote code execution possible. Exploitation requires the administrator to have enabled Editable Fields and configured a File custom field with a wildcard or permissive extension filter, which is the default behavior.

### 42. CVE-2026-121566｜Gravity Forms / Gravity Forms
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-16T10:17:48.090)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-16T10:17:48.090 / 2026-12-16T10:17:48.243
- **官方描述（原文）**：The Gravity Forms plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 3.2.2 via the copy_post_image function. This is due to insufficient authorization and input validation in the REST API v1 key derivation, a wp_hash() oracle exposed via an unauthenticated admin-ajax handler, and missing path canonicalization in copy_post_image allowing extension bypass and directory traversal. This makes it possible for unauthenticated attackers to execute code on the server. Exploitation requires the administrator to have enabled the legacy v1 REST API and saved its auto-generated default keys unchanged running it as an admin user (default), and a Gravity Form must be publicly embedded on the front end so the attacker can reach the wp_hash() oracle via the freely obtainable gform_ajax_submission nonce.

### 43. CVE-2023-54427｜songquanpeng / one-api
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:05.963)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:05.963 / 2026-12-15T22:19:07.067
- **官方描述（原文）**：One-api through 0.6.11-preview.7 contains a use of default credentials vulnerability that allows unauthenticated remote attackers to log in as root because CreateRootAccountIfNeed() sets the fixed password 123456. Attackers can authenticate via POST /api/user/login on unchanged instances to control users, tokens, quotas and channels, including stored upstream provider API keys.

### 44. CVE-2026-152964｜sooperset / mcp-atlassian
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:20:14.363)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:20:14.363 / 2026-12-15T23:18:37.960
- **官方描述（原文）**：mcp-atlassian from 0.13.1 before 0.24.1 contains a server-side request forgery vulnerability in FormsApiMixin._make_forms_api_request that bypasses SSRF redirect and DNS-pinning protections for PAT and basic authentication. Attackers controlling the Atlassian endpoint response can return 3xx redirects to internal or cloud metadata addresses, exfiltrating credentials through update_proforma_form_answers.

### 45. CVE-2026-152960｜sooperset / mcp-atlassian
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:20:11.243)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:20:11.243 / 2026-12-15T23:18:37.797
- **官方描述（原文）**：mcp-atlassian before 0.24.1 contains a reflected cross-site scripting vulnerability in scripts/oauth_authorize.py that allows attackers to inject script by supplying an unescaped error query parameter. Attackers can deliver a crafted /callback link or directly reach the all-interface callback server to execute JavaScript, read authorization codes, or present fake credential prompts.

### 46. CVE-2026-142548｜FasterXML / jackson-databind
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:45.117)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.6 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:45.117 / 2026-12-15T22:19:45.290
- **官方描述（原文）**：In jackson-databind 2.11.0 through 2.18.12, 2.19.0 through 2.21.8, and 2.22.0 through 2.23.0, MapperFeature.BLOCK_UNSAFE_POLYMORPHIC_BASE_TYPES is not applied to Default Typing. The feature is meant to replace the default LaissezFaireSubTypeValidator with DefaultBaseTypeLimitingValidator, which blocks unsafe base types such as java.lang.Object. It is honored for annotation-based polymorphic handling, but Default Typing enabled through the legacy ObjectMapper.enableDefaultTyping() methods, or through activateDefaultTyping() with the default validator, keeps using LaissezFaireSubTypeValidator, because ObjectMapper.DefaultTypeResolverBuilder returns the validator it stored without checking the feature. An application that enables the feature as its hardening and deserializes untrusted JSON into Object or other non-concrete types can therefore be made to instantiate attacker-chosen classes, limited only by the built-in class-name deny-list and the classes on the classpath. This affects com.fasterxml.jackson.core:jackson-databind and is fixed in 2.18.13, 2.21.9 and 2.23.1. Jackson 3.x is not affected, as it has neither the legacy enableDefaultTyping() methods nor this feature.

### 47. CVE-2026-142547｜FasterXML / jackson-core
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:19:44.910)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:19:44.910 / 2026-12-15T22:19:44.910
- **官方描述（原文）**：In jackson-core 2.6.0 through 2.21.9, 2.22.0 through 2.23.0, 3.0.0 through 3.1.9, and 3.2.0 through 3.3.0, ByteQuadsCanonicalizer.calcHash(int[], int), which hashes property names of 13 bytes or more read from byte input, mixes the per-table seed only into the first three 4-byte quads and adds every later quad with a seed-independent sum. Any permutation of the tail quads of a long property name therefore produces the same hash for every seed. With byte-based input (InputStream or byte[]) and default settings, an attacker can grow the symbol table to its maximum size and then fill its spill-over area with thousands of colliding names without triggering the collision guard, which only fires when that area is full. Every lookup of those names then scans the spill-over area linearly, so a JSON document costs far more CPU to parse than its size suggests, causing denial of service. Reader or String input is not affected the same way. This affects com.fasterxml.jackson.core:jackson-core, fixed in 2.21.10 and 2.23.1, and tools.jackson.core:jackson-core, fixed in 3.1.10 and 3.3.1.

### 48. CVE-2026-152978｜sooperset / mcp-atlassian
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:20:17.040)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:20:17.040 / 2026-12-15T23:18:38.263
- **官方描述（原文）**：mcp-atlassian from 0.17.0 before 0.24.1 contains a server-side request forgery vulnerability that allows authenticated attackers to bypass the SSRF guard by supplying NAT64-encoded (64:ff9b::/96) internal IPv4 addresses. Attackers can set the X-Atlassian-Jira-Url or X-Atlassian-Confluence-Url header to reach cloud metadata endpoints through NAT64 egress and steal IAM credentials.

### 49. CVE-2026-152752｜AstrBotDevs / AstrBot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-15T22:20:04.680)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-15T22:20:04.680 / 2026-12-15T23:18:35.880
- **官方描述（原文）**：A weakness has been identified in AstrBotDevs AstrBot up to 4.30.4. Affected by this issue is the function _resolve_using_provider of the file astrbot/core/provider/manager.py of the component Provider Manager. Executing a manipulation can lead to not failing securely. The attack requires local access. Attacks of this nature are highly complex. The exploitation is known to be difficult. The exploit has been made available to the public and could be used for attacks. The vendor explains, that agent.config.model.provider_id is a documented default-with-fallback rather than an approval or data-residency control and that the defect is "not an authorization bypass, and not remotely triggerable", while confirming the fail-open behaviour itself is real.


## P1｜立即優先處理

目前沒有 P1 項目。

## P2 / P3｜排程處理與監控

目前沒有 P2 / P3 項目。

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-152969 | WATCH / 30 | sooperset / mcp-atlassian | v4.0 7.0 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-95505 | WATCH / 28 | ABB / WelcomeIP (China) | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-153349 | WATCH / 28 | Tenda / AC6 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-153274 | WATCH / 28 | Google / Chrome | v3.1 9.6 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-153175 | WATCH / 28 | Google / Chrome | v3.1 9.6 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-153152 | WATCH / 28 | Google / Chrome | v3.1 9.6 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-153140 | WATCH / 28 | Google / Chrome | v3.1 9.6 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-153120 | WATCH / 28 | Google / Chrome | v3.1 9.6 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-152982 | WATCH / 28 | dinhvh / libetpan | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-152981 | WATCH / 28 | dinhvh / libetpan | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-152979 | WATCH / 28 | sooperset / mcp-atlassian | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-152952 | WATCH / 28 | sooperset / mcp-atlassian | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-152871 | WATCH / 28 | SAML-Toolkits / python3-saml | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-152803 | WATCH / 28 | AWS / media-resource-manager | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-150559 | WATCH / 28 | Pixar Labs / Master Addons for Elementor | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-149647 | WATCH / 28 | Symfony / symfony/psr-http-message-bridge | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145201 | WATCH / 28 | e4jvikwp / VikAppointments Services Booking Calendar | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-143980 | WATCH / 28 | DDVTECH / mistserver | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-141463 | WATCH / 28 | browsefyi / LocalFonts | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-140311 | WATCH / 28 | CISA / Malcolm | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-137554 | WATCH / 28 | Red Hat / Red Hat Enterprise Linux 10 | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-135648 | WATCH / 28 | wedevs / User Frontend – Membership, User Registration, User Profile, User Directory & Content Restriction with Frontend Post Submission | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-133427 | WATCH / 28 | hwk-fr / WP Steam Auth | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-127583 | WATCH / 28 | Oracle Corporation / Oracle Hyperion Calculation Manager | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-127581 | WATCH / 28 | Oracle Corporation / Oracle Hospitality OPERA 5 Property Services | v3.1 9.0 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-127566 | WATCH / 28 | Oracle Corporation / Oracle Business Intelligence Enterprise Edition | v3.1 9.1 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-127507 | WATCH / 28 | Oracle Corporation / Oracle Database Server | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-127506 | WATCH / 28 | Oracle Corporation / Oracle Text | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-127505 | WATCH / 28 | Oracle Corporation / Oracle Autonomous Database Serverless | v3.1 9.1 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-127470 | WATCH / 28 | Oracle Corporation / Oracle Forms | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |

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
- EPSS 未確認：30；Exploitation status 未確認：15。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-16T11:59:11.894785+00:00`；Delta generated at：`2026-12-16T11:59:11.894785+00:00`。

---

## 可驗證資料來源

- **CVE-2026-152969** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152969)
- **CVE-2026-95505** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-95505)
- **CVE-2026-153349** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153349)
- **CVE-2026-153274** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153274)
- **CVE-2026-153175** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153175)
- **CVE-2026-153152** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153152)
- **CVE-2026-153140** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153140)
- **CVE-2026-153120** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-153120)
- **CVE-2026-152982** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152982)
- **CVE-2026-152981** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152981)
- **CVE-2026-152979** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152979)
- **CVE-2026-152952** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152952)
- **CVE-2026-152871** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152871)
- **CVE-2026-152803** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152803)
- **CVE-2026-150559** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150559)
- **CVE-2026-149647** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149647)
- **CVE-2026-145201** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145201)
- **CVE-2026-143980** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143980)
- **CVE-2026-141463** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141463)
- **CVE-2026-140311** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140311)
- **CVE-2026-137554** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137554)
- **CVE-2026-135648** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-135648)
- **CVE-2026-133427** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133427)
- **CVE-2026-127583** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127583)
- **CVE-2026-127581** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127581)
- **CVE-2026-127566** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127566)
- **CVE-2026-127507** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127507)
- **CVE-2026-127506** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127506)
- **CVE-2026-127505** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127505)
- **CVE-2026-127470** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127470)
- **CVE-2026-127468** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127468)
- **CVE-2026-127463** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127463)
- **CVE-2026-127457** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127457)
- **CVE-2026-127454** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127454)
- **CVE-2026-127451** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127451)
- **CVE-2026-127448** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127448)
- **CVE-2026-127438** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127438)
- **CVE-2026-127436** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127436)
- **CVE-2026-127434** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127434)
- **CVE-2026-127430** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-127430)
- **CVE-2026-125284** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125284)
- **CVE-2026-121566** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-121566)
- **CVE-2023-54427** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2023-54427)
- **CVE-2026-152964** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152964)
- **CVE-2026-152960** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152960)
- **CVE-2026-142548** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142548)
- **CVE-2026-142547** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142547)
- **CVE-2026-152978** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152978)
- **CVE-2026-152752** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152752)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
