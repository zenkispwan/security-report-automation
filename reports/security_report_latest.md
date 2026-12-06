# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**26** 筆符合目前門檻的重要變化；事件統計：NEW_CVE=26。
- Intelligence 候選：**30** 筆；P1 **4**、P2 **0**、P3 **0**、WATCH **26**。
- Baseline：state / generated_at=2026-12-05T08:38:09.133400+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-97229、CVE-2026-9586、CVE-2026-9198、CVE-2026-9082。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **26** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-145672｜BerriAI / litellm
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T01:18:30.943)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T01:18:30.943 / 2026-12-06T01:18:30.943
- **官方描述（原文）**：BerriAI LiteLLM before 1.103.10, 1.104.x before 1.104.8, 1.105.x before 1.105.6, and 1.106.x before 1.106.5 contains an unauthenticated file read vulnerability on Enterprise-licensed proxies, where callback parameters such as gcs_path_service_account in requests to LLM routes control a local file path that the proxy reads and sends to an attacker-chosen URL. Remote attackers can exfiltrate /proc/self/environ to obtain LITELLM_MASTER_KEY and provider API keys, gaining full admin access to the proxy.

### 2. CVE-2026-145659｜BaaRai / ARTEX
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T01:18:28.877)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T01:18:28.877 / 2026-12-06T01:18:28.877
- **官方描述（原文）**：ARTEX from 0.6.0 before 0.7.0 contains an IP pinning bypass vulnerability that lets proxy-routed requests skip the target gate's approved-address check. Requests routed through the recording proxy or a per-tool proxy bypass intercept.PinnedDialer, so DNS rebinding or a misdirecting proxy can reach unapproved addresses.

### 3. CVE-2026-145654｜obot-platform / obot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T01:18:27.903)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T01:18:27.903 / 2026-12-06T01:18:28.053
- **官方描述（原文）**：Obot from 0.21.1 before 0.28.2 contains an authorization bypass vulnerability that allows authenticated users to skip MCP server access checks by renaming themselves to anonymous. Attackers who know a target MCP server ID can connect and call its tools, bypassing ownership, access rules, virtual server profiles, and API key scopes.

### 4. CVE-2026-145653｜obot-platform / obot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T01:18:27.697)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T01:18:27.697 / 2026-12-06T01:18:27.857
- **官方描述（原文）**：Obot 0.8.0 before 0.28.2 does not verify that the user completing an OAuth sign-in to a remote MCP server is the user who started it, so the upstream token is stored for the initiator. An authenticated attacker can start a sign-in and send the authorization link to a signed-in Obot user, then run MCP tool calls as the victim at the upstream service.

### 5. CVE-2026-145650｜pnpm / pnpm
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T01:18:27.100)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T01:18:27.100 / 2026-12-06T01:18:27.100
- **官方描述（原文）**：pnpm from 12.0.0 before 12.10.0 contains a path traversal vulnerability that allows malicious dependencies to write files outside the store via a crafted manifest version string. When enable-global-virtual-store is enabled, fresh or resolving installs build slot paths from the unvalidated version, letting attackers overwrite files such as git hooks for code execution.

### 6. CVE-2026-145627｜grokability / snipe-it
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T01:18:19.123)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T01:18:19.123 / 2026-12-06T01:18:19.280
- **官方描述（原文）**：Snipe-IT from 8.7.0 before 8.8.0 contains a CSS injection vulnerability that allows superusers to bypass the Custom CSS sanitizer by using CSS-escaped at-keywords. Attackers can save escaped @import rules in branding settings to load external stylesheets in other users' browsers and exfiltrate CSRF tokens via attribute selectors.

### 7. CVE-2026-145620｜grokability / snipe-it
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T01:18:17.767)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T01:18:17.767 / 2026-12-06T01:18:17.920
- **官方描述（原文）**：Snipe-IT before 8.8.0 contains a stored cross-site scripting vulnerability because uploaded-file notes are HTML-encoded once but parsed twice, via the gallery lightbox anchor's data-footer attribute and the ekko-lightbox modal footer. Authenticated users with a {resource}.files permission can store a crafted note that executes JavaScript in an administrator's session when the file is opened in the gallery lightbox.

### 8. CVE-2026-145606｜edgelesssys / contrast
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T01:18:15.000)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T01:18:15.000 / 2026-12-06T01:18:15.157
- **官方描述（原文）**：Contrast before 1.26.2 ships guest images with systemd-gpt-auto-generator enabled, which at boot mounts or activates plaintext, unverified swap, home, srv, var, and var/tmp partitions found on the root disk. A malicious host can append such partitions to inject filesystem content into the guest, or add swap and induce memory pressure to read guest memory, including workload secrets.

### 9. CVE-2026-144994｜TOTOLINK / CA1200-PoE
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T18:17:13.453)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T18:17:13.453 / 2026-12-05T18:17:13.840
- **官方描述（原文）**：A security flaw has been discovered in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. Affected by this issue is some unknown functionality of the file web_cste/cgi-bin/downloadFlile.cgi. Performing a manipulation of the argument QUERY_STRING results in os command injection. It is possible to initiate the attack remotely. The exploit has been released to the public and may be used for attacks.

### 10. CVE-2026-144990｜TOTOLINK / CA1200-PoE
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T16:18:28.053)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T16:18:28.053 / 2026-12-05T16:18:28.267
- **官方描述（原文）**：A vulnerability was found in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. This impacts the function NTPSyncWithHost in the library lib/cste_modules/system.so. The manipulation of the argument hostTime results in os command injection. The attack can be executed remotely. The exploit has been made public and could be used.

### 11. CVE-2026-144988｜TOTOLINK / CA1200-PoE
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T16:18:27.787)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T16:18:27.787 / 2026-12-05T16:18:28.003
- **官方描述（原文）**：A vulnerability has been found in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. This affects the function Form_Login of the file /bin/lighttpd. The manipulation of the argument authCode leads to improper authentication. Remote exploitation of the attack is possible. The exploit has been disclosed to the public and may be used.

### 12. CVE-2026-144937｜Tenda / AC5
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T15:17:33.103)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T15:17:33.103 / 2026-12-05T15:17:33.323
- **官方描述（原文）**：A vulnerability has been found in Tenda AC5 03.03.14.11. Affected is the function app_set_ucloud_info_manage_en of the component ucloud. Such manipulation leads to stack-based buffer overflow. The attack can be executed remotely.

### 13. CVE-2026-142685｜catchthemes / Essential Widgets
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T10:17:34.993)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T10:17:34.993 / 2026-12-05T10:17:35.157
- **官方描述（原文）**：The Essential Widgets plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 3.2.1 This is due to the `ew_tags_render_shortcode()` function in `includes/ew-block/blocks/ew-tags/index.php` copying the attacker-supplied `topic_count_scale_callback` shortcode attribute directly into the argument array passed to `wp_tag_cloud()` without any `function_exists()`, `is_callable()`, or allowlist check — a validation step that is present in the widget's own `update()` method in `class-ew-tags.php` but was omitted from the shortcode handler. WordPress core's `wp_generate_tag_cloud()` then executes `call_user_func($args['topic_count_scale_callback'], $tag->count)`, invoking any named PHP function with a taxonomy term's post count as the first integer argument. This makes it possible for unauthenticated attackers to supply `topic_count_scale_callback=wp_set_auth_cookie` and arrange for a taxonomy term whose count matches a target user's ID — such as user ID 1 for the default administrator — causing WordPress to mint and set valid authentication cookies for that account, granting the attacker full administrative access. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account.

### 14. CVE-2026-142640｜fireplugins / FireBox – WooCommerce Popup Builder, Exit Intent Popup, Email Optin & Cart Abandonment
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T10:17:34.797)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T10:17:34.797 / 2026-12-05T10:17:34.960
- **官方描述（原文）**：The FireBox – WooCommerce Popup Builder, Exit Intent Popup, Email Optin & Cart Abandonment plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 3.1.17 This is due to the `[fboxNavigationMenu]` and `[firebox.navigationMenu]` shortcode handler, `Shortcodes::NavigationMenu()`, applying only `sanitize_text_field()` to the attacker-supplied `fallback_cb` attribute — which strips HTML tags but preserves bare WordPress function names — before passing the value directly to `wp_nav_menu()`, which invokes it via `call_user_func()` when no matching menu is found, with no capability check, allowlist, or callable validation applied at any point in the execution path. This makes it possible for unauthenticated attackers to gain control of an Administrator-level account by supplying arbitrary WordPress function names such as `wp_maybe_auto_update` or `edit_user` as the `fallback_cb` attribute value and chaining multiple shortcode invocations to load privileged administrative functions and modify account credentials. Exploitation requires `do_shortcode()` to process attacker-supplied text, which WordPress core does wherever it renders the core Search block: the search term is written into the block's markup before shortcodes in that markup are processed. Successful exploitation gives the attacker control of a distinct, already-privileged Administrator account; it does not promote the attacker's original account. Exploitation by unauthenticated attackers requires that the core Search block is displayed in a widget area (one of the default widgets on classic themes) or in post or page content. Where no such Search block is displayed, the vulnerability requires attackers with contributor-level access and above, who can place the shortcode in a post.

### 15. CVE-2026-141060｜OnTheGoSystems / WooCommerce Multilingual & Multicurrency
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T13:18:21.190)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T13:18:21.190 / 2026-12-05T16:18:24.867
- **官方描述（原文）**：Improper Control of Generation of Code ('Code Injection') vulnerability in OnTheGoSystems WooCommerce Multilingual & Multicurrency woocommerce-multilingual allows Code Injection.This issue affects WooCommerce Multilingual & Multicurrency: from n/a before 5.9.2.

### 16. CVE-2026-141056｜ExpressTech / Quiz And Survey Master
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T16:18:24.240)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T16:18:24.240 / 2026-12-05T23:18:33.450
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in ExpressTech Quiz And Survey Master quiz-master-next allows Object Injection.This issue affects Quiz And Survey Master: from n/a before 11.3.3.

### 17. CVE-2026-141050｜Tangible Inc. / Loops & Logic
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T13:18:20.490)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T13:18:20.490 / 2026-12-05T16:18:23.957
- **官方描述（原文）**：Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion') vulnerability in Tangible Inc. Loops & Logic tangible-loops-and-logic allows PHP Local File Inclusion.This issue affects Loops & Logic: from n/a before 4.3.4.

### 18. CVE-2026-141047｜Tribulant Software / Newsletters
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T13:18:20.303)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T13:18:20.303 / 2026-12-05T16:18:23.680
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in Tribulant Software Newsletters newsletters-lite allows Object Injection.This issue affects Newsletters: from n/a before 4.18.3.

### 19. CVE-2026-140992｜ThemeREX / Flexify
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T13:18:17.807)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T13:18:17.807 / 2026-12-05T16:18:21.600
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in ThemeREX Flexify flexify allows Object Injection.This issue affects Flexify: from n/a before 1.0.8.

### 20. CVE-2026-138545｜CRM Perks / Contact Form Entries
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T13:18:17.293)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T13:18:17.293 / 2026-12-05T16:18:21.460
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in CRM Perks Contact Form Entries contact-form-entries allows Blind SQL Injection.This issue affects Contact Form Entries: from n/a through 1.5.7.

### 21. CVE-2026-138540｜Gravity Wiz / GP Populate Anything
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T13:18:16.767)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T13:18:16.767 / 2026-12-05T16:18:21.320
- **官方描述（原文）**：Deserialization of Untrusted Data vulnerability in Gravity Wiz GP Populate Anything gp-populate-anything allows Object Injection.This issue affects GP Populate Anything: from 2.1.40 through 2.1.83.

### 22. CVE-2026-138520｜e4jvikwp / VikBooking Hotel Booking Engine & PMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T13:18:16.047)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T13:18:16.047 / 2026-12-05T16:18:20.193
- **官方描述（原文）**：Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File Inclusion') vulnerability in e4jvikwp VikBooking Hotel Booking Engine & PMS vikbooking allows PHP Local File Inclusion.This issue affects VikBooking Hotel Booking Engine & PMS: from n/a before 1.8.23.

### 23. CVE-2026-138480｜Booknetic / Booknetic
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T13:18:14.463)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T13:18:14.463 / 2026-12-05T16:18:18.037
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Booknetic Booknetic booknetic allows SQL Injection.This issue affects Booknetic: from n/a before 6.2.0.

### 24. CVE-2026-136071｜Tim's Solutions / Tim’s Nextcloud SSO OAuth2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T14:17:13.117)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T14:17:13.117 / 2026-12-05T16:18:12.980
- **官方描述（原文）**：Incorrect Privilege Assignment vulnerability in Tim's Solutions Tim’s Nextcloud SSO OAuth2 tims-nextcloud-sso-oauth2 allows Privilege Escalation.This issue affects Tim’s Nextcloud SSO OAuth2: from n/a before 2.1.0.

### 25. CVE-2026-136049｜ShopApper / Mobile App for WooCommerce
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T14:17:12.770)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T14:17:12.770 / 2026-12-05T16:18:12.523
- **官方描述（原文）**：Weak Authentication vulnerability in ShopApper Mobile App for WooCommerce mobile-app-for-woocommerce allows Authentication Abuse.This issue affects Mobile App for WooCommerce: from n/a before 0.5.2.

### 26. CVE-2026-136037｜Evgeny Viner / EvoLve
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-05T13:18:08.040)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-05T13:18:08.040 / 2026-12-05T16:18:11.830
- **官方描述（原文）**：Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') vulnerability in Evgeny Viner EvoLve evolve allows Blind SQL Injection.This issue affects EvoLve: from n/a through 4.3.8.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-97229｜GitLab / Community Edition and Enterprise Edition
- **Title**：GitLab Community Edition and Enterprise Edition Integer Overflow or Wraparound Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.76447 / percentile=0.99545
- **CISA KEV**：listed=true / date_added=2026-10-29 / due_date=2026-11-01
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：GitLab Community Edition and Enterprise Edition contain a integer overflow or wraparound vulnerability that could allow an unauthenticated user to execute arbitrary code on the GitLab server via a specially crafted regular expression in a CI/CD configuration, due to insufficient regular expression validation.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-9586｜Sangoma / Switchvox
- **Title**：Sangoma Switchvox SQL Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.43607 / percentile=0.98771
- **CISA KEV**：listed=true / date_added=2026-09-02 / due_date=2026-09-05
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Sangoma Switchvox contains a SQL injection vulnerability which allows an unauthenticated remote attacker to execute arbitrary SQL statements against the backend PostgreSQL database using a single crafted request, including database operations and remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-9198｜IBM / Langflow
- **Title**：IBM Langflow Code Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.70879 / percentile=0.99411
- **CISA KEV**：listed=true / date_added=2026-08-04 / due_date=2026-08-07
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Langflow contains a code injection vulnerability that allows unauthenticated attackers to achieve full remote code execution on default Langflow deployments.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-9082｜Drupal / Core
- **Title**：Drupal Core SQL Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.90766 / percentile=0.99803
- **CISA KEV**：listed=true / date_added=2026-05-22 / due_date=2026-05-27
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Drupal Core contains a SQL injection vulnerability that could allow for privilege escalation and remote code execution via specially crafted requests sent with the database abstraction API.
- **CISA Required Action（原文）**：Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


## P2 / P3｜排程處理與監控

目前沒有 P2 / P3 項目。

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-145672 | WATCH / 28 | BerriAI / litellm | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145659 | WATCH / 28 | BaaRai / ARTEX | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145654 | WATCH / 28 | obot-platform / obot | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145653 | WATCH / 28 | obot-platform / obot | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145650 | WATCH / 28 | pnpm / pnpm | v4.0 10.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145627 | WATCH / 28 | grokability / snipe-it | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145620 | WATCH / 28 | grokability / snipe-it | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145606 | WATCH / 28 | edgelesssys / contrast | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-144994 | WATCH / 28 | TOTOLINK / CA1200-PoE | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-144990 | WATCH / 28 | TOTOLINK / CA1200-PoE | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-144988 | WATCH / 28 | TOTOLINK / CA1200-PoE | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-144937 | WATCH / 28 | Tenda / AC5 | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-142685 | WATCH / 28 | catchthemes / Essential Widgets | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-142640 | WATCH / 28 | fireplugins / FireBox – WooCommerce Popup Builder, Exit Intent Popup, Email Optin & Cart Abandonment | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-141060 | WATCH / 28 | OnTheGoSystems / WooCommerce Multilingual & Multicurrency | v3.1 9.4 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-141056 | WATCH / 28 | ExpressTech / Quiz And Survey Master | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-141050 | WATCH / 28 | Tangible Inc. / Loops & Logic | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-141047 | WATCH / 28 | Tribulant Software / Newsletters | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-140992 | WATCH / 28 | ThemeREX / Flexify | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-138545 | WATCH / 28 | CRM Perks / Contact Form Entries | v3.1 9.3 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-138540 | WATCH / 28 | Gravity Wiz / GP Populate Anything | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-138520 | WATCH / 28 | e4jvikwp / VikBooking Hotel Booking Engine & PMS | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-138480 | WATCH / 28 | Booknetic / Booknetic | v3.1 9.3 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-136071 | WATCH / 28 | Tim's Solutions / Tim’s Nextcloud SSO OAuth2 | v3.1 9.8 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-136049 | WATCH / 28 | ShopApper / Mobile App for WooCommerce | v3.1 9.1 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |
| CVE-2026-136037 | WATCH / 28 | Evgeny Viner / EvoLve | v3.1 9.3 (CRITICAL) | 未確認 | listed=false | status=none / source=nvd_ssvc | 未確認 |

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
- EPSS 未確認：26；Exploitation status 未確認：14。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-06T08:23:52.035357+00:00`；Delta generated at：`2026-12-06T08:23:52.035357+00:00`。

---

## 可驗證資料來源

- **CVE-2026-97229** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97229) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-97229) · [Vendor / Advisory (ruby-lang.org)](https://www.ruby-lang.org/en/news/2026/10/23/regexp-fixes-for-gitlab-cves) · [Vendor / Advisory (docs.gitlab.com)](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-4-2-released/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9586** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9586) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9586) · [Vendor / Advisory (sangomakb.atlassian.net)](https://sangomakb.atlassian.net/wiki/spaces/Switchvox/pages/1802371073/Switchvox+-+Release+Notes+Version+8.4.0.2+July+14+2026) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9198** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9198) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9198) · [Vendor / Advisory (ibm.com)](https://www.ibm.com/support/pages/node/7278927) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9082** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9082) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9082) · [Vendor / Advisory (drupal.org)](https://www.drupal.org/sa-core-2026-004)
- **CVE-2026-145672** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145672)
- **CVE-2026-145659** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145659)
- **CVE-2026-145654** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145654)
- **CVE-2026-145653** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145653)
- **CVE-2026-145650** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145650)
- **CVE-2026-145627** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145627)
- **CVE-2026-145620** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145620)
- **CVE-2026-145606** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145606)
- **CVE-2026-144994** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144994)
- **CVE-2026-144990** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144990)
- **CVE-2026-144988** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144988)
- **CVE-2026-144937** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144937)
- **CVE-2026-142685** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142685)
- **CVE-2026-142640** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142640)
- **CVE-2026-141060** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141060)
- **CVE-2026-141056** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141056)
- **CVE-2026-141050** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141050)
- **CVE-2026-141047** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141047)
- **CVE-2026-140992** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140992)
- **CVE-2026-138545** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138545)
- **CVE-2026-138540** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138540)
- **CVE-2026-138520** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138520)
- **CVE-2026-138480** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138480)
- **CVE-2026-136071** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136071)
- **CVE-2026-136049** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136049)
- **CVE-2026-136037** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136037)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
