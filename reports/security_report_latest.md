# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**16** 筆符合目前門檻的重要變化；事件統計：CVSS_CHANGED=2、NEW_CVE=14。
- Intelligence 候選：**30** 筆；P1 **14**、P2 **0**、P3 **0**、WATCH **16**。
- Baseline：state / generated_at=2026-12-12T15:13:16.231842+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-97229、CVE-2026-9586、CVE-2026-48356、CVE-2026-31431、CVE-2026-21510。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **16** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-150703｜GitroomHQ / postiz-new-support-bot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T19:19:47.927)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T19:19:47.927 / 2026-12-12T19:19:47.927
- **官方描述（原文）**：The Postiz support bot serves the Postiz community server on Discord. Its administrator commands, its web configuration panel and its billing commands decided who may use them only by asking whether the person held the Administrator permission in the server where the command was run. The bot did not check which server that was, registered its commands in every server it joined, kept one set of settings for all of them, and did not leave servers other than the Postiz one. Anyone who held the Administrator permission in another server the bot had joined could therefore use every administrator function: change the bot's integrations and settings, add themselves to the billing dashboard's allowed users, and use the billing commands that refund payments and cancel or change subscriptions of Postiz customers. Discord applications can be added to any server by anyone unless the application's owner turns off public installation, which is the default for a new application.

### 2. CVE-2026-150684｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T17:19:30.303)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T17:19:30.303 / 2026-12-12T17:19:30.457
- **官方描述（原文）**：Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted CA-issued clients to bypass project restrictions when core.trust_ca_certificates is enabled. Attackers can delete or re-key their trust entry, re-encode certificate signatures, abuse metrics certificates, or call /internal/sql during startup to gain unrestricted server control.

### 3. CVE-2026-150683｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T17:19:30.110)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T17:19:30.110 / 2026-12-12T17:19:30.267
- **官方描述（原文）**：Incus before 7.7.0 contains an authentication bypass vulnerability that allows restricted TLS certificate holders to impersonate other users by supplying X-Incus-forwarded-* headers on forwarded cluster requests. Attackers can send requests targeting instances on another member with headers claiming local administrator identity, passing permission checks and gaining unrestricted cluster access.

### 4. CVE-2026-150682｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T17:19:29.920)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T17:19:29.920 / 2026-12-12T17:19:30.077
- **官方描述（原文）**：Incus from 7.3.0 before 7.7.0 contains an authorization bypass vulnerability in Router.isRestrictedTLS that treats client certificate fingerprints missing from the certificate cache as unrestricted. Clients holding a restricted TLS certificate can renew it through the trust API while another request is in flight, gaining full access to the server and host root.

### 5. CVE-2026-150681｜lxc / incus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T17:19:29.733)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T17:19:29.733 / 2026-12-12T17:19:29.883
- **官方描述（原文）**：Incus before 7.7.0 contains a project restriction bypass vulnerability in AllowProfileUpdate and allowInstanceUpdate that allows restricted project users to store blocked configuration by exploiting a rename race. Attackers can rename a profile away and back around a PUT/PATCH to store raw.lxc keys, running commands as root on the host or crashing the daemon.

### 6. CVE-2026-150675｜better-auth / electron
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T17:19:28.610)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T17:19:28.610 / 2026-12-12T17:19:28.610
- **官方描述（原文）**：@better-auth/electron 1.5.0-beta.12 before 1.7.16 and 1.8.0-beta.0 before 1.8.0-beta.5 contains an authentication bypass vulnerability that lets attackers skip two-factor authentication using desktop authorization codes issued before the second factor. Attackers who know a user's password can complete the first factor in the desktop sign-in flow and exchange the code at the electron token endpoint for a full session.

### 7. CVE-2026-150674｜better-auth / better-auth
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T17:19:28.417)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T17:19:28.417 / 2026-12-12T17:19:28.577
- **官方描述（原文）**：better-auth 1.3.7 before 1.7.16 and 1.8.0-beta.0 before 1.8.0-beta.5 contains an authentication bypass vulnerability in the emailOTP plugin that allows unauthenticated attackers to reset victims' passwords. Attackers controlling an accent-variant email address can request a reset via requestPasswordResetEmailOTP or forgetPasswordEmailOTP on accent-insensitive databases, receiving the victim's OTP to take over the account.

### 8. CVE-2026-150649｜letta-ai / letta
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T17:19:23.550)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T17:19:23.550 / 2026-12-12T17:19:23.550
- **官方描述（原文）**：Letta through 0.16.8 contains an insecure default configuration in compose.yaml that exposes the letta_db PostgreSQL superuser on port 5432 with default letta/letta credentials. Remote unauthenticated attackers can log in to read and modify every tenant's agents, messages and secrets, and run OS commands via COPY FROM PROGRAM.

### 9. CVE-2026-150458｜BlackVue / K970X Plus
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-13T02:18:03.613)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-13T02:18:03.613 / 2026-12-13T02:18:03.827
- **官方描述（原文）**：A security flaw has been discovered in BlackVue K970X Plus 1.003. Impacted is the function main of the file /res/System/www/blackvue_gps.cgi. The manipulation of the argument del results in stack-based buffer overflow. It is possible to launch the attack remotely. The exploit has been released to the public and may be used for attacks. The vendor was contacted early about this disclosure but did not respond in any way.

### 10. CVE-2026-150454｜NASA / Core Flight System
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-13T02:18:02.543)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-13T02:18:02.543 / 2026-12-13T02:18:02.760
- **官方描述（原文）**：A vulnerability has been found in NASA Core Flight System up to 7.0.2-rc2-oss. Affected by this issue is the function TO_LAB_ProcessGroundCommand of the file apps/to_lab/fsw/src/to_lab_dispatch.c. Such manipulation leads to improper input validation. The attack can be executed remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 11. CVE-2026-150428｜ADSLR / HV MB4P
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T19:19:46.650)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T19:19:46.650 / 2026-12-12T19:19:46.870
- **官方描述（原文）**：A vulnerability has been found in ADSLR HV MB4P up to 20261112. The affected element is an unknown function of the file /var/html/webserver of the component Firmware Upload Handler. Such manipulation leads to os command injection. The attack may be launched remotely. The vendor was contacted early about this disclosure but did not respond in any way.

### 12. CVE-2026-150421｜WAVLINK / WL-WN570HA1-B
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T17:19:19.910)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T17:19:19.910 / 2026-12-12T17:19:20.140
- **官方描述（原文）**：A vulnerability was found in WAVLINK WL-WN570HA1-B and WL-WN570HA2 M_V260622. This impacts an unknown function of the file /protocol.csp of the component Login Handler. The manipulation results in missing authentication. The attack can be executed remotely. The exploit has been made public and could be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 13. CVE-2026-144982｜elixir-mint / mint
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T19:19:46.163)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T19:19:46.163 / 2026-12-12T19:19:46.163
- **官方描述（原文）**：Improper certificate validation vulnerability in elixir-mint mint allows a network attacker to impersonate any host to a client whose trust store contains an end-entity certificate, and read and modify its traffic. Mint installs a default partial_chain handler that returns as the trusted anchor any certificate in the server's chain whose public key matches a certificate in the trust store. When that certificate is the server's own end-entity certificate, OTP validates an empty path from it and doesn't check the hostname. A client that trusts an end-entity certificate, for example to pin one server, therefore accepts that server for every hostname, as long as the server sends its issuer's certificate after it. The holder of that certificate's key can also sign a new certificate for any hostname with it and send the new certificate followed by the trusted one, which the handler then returns as the anchor. This issue affects mint: from 0.1.0 before 1.12.0.

### 14. CVE-2026-130877｜Red Hat / External Secrets Operator for Red Hat OpenShift
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-12T19:19:44.563)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-12T19:19:44.563 / 2026-12-12T19:19:44.710
- **官方描述（原文）**：A flaw was found in external-secrets-operator. This issue allows privilege escalation when an authenticated user with permissions to manage secret resources configures provider settings that force the controller to send its internal service account token to an attacker-controlled destination. An attacker can use this intercepted credential to access sensitive cluster data and obtain full cluster administrator privileges.

### 15. CVE-2026-148855｜openemr / openemr
- **Delta event**：CVSS_CHANGED (from=7.1; to=7.2)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、DELTA_CVSS_INCREASE(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：0.01162 / percentile=0.68741
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T20:24:28.967 / 2026-12-12T17:19:19.217
- **官方描述（原文）**：OpenEMR before 8.6.0 contains a path traversal vulnerability in QrdaReportController::downloadQrdaIAsZip that allows authenticated users with send_to_hie permission to manipulate file paths via report_measures[] measure IDs. Attackers can POST ../ sequences to the QRDA download action to create directories, delete files in web-writable directories, and write PHI-containing XML to web-accessible locations.

### 16. CVE-2026-147644｜GitoxideLabs / gitoxide
- **Delta event**：CVSS_CHANGED (from=6.9; to=2.4)
- **Risk**：WATCH / score 10；reasons：POC_AVAILABLE(+10)
- **CVSS**：v4.0 2.4 (LOW)
- **EPSS**：0.00174 / percentile=0.06928
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-09T07:22:35.360 / 2026-12-12T17:19:18.840
- **官方描述（原文）**：gitoxide gix before 0.91.0 contains a trust bypass vulnerability that allows local attackers to override security-sensitive settings under Trust::Reduced by bypassing filter_config_section(). Attackers controlling a repository's .git/config can override core.symlinks, force submodules active, change fetch.recurseSubmodules, or set diff.ignoreSubmodules to hide modified submodule content from status.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-97229｜GitLab / Community Edition and Enterprise Edition
- **Title**：GitLab Community Edition and Enterprise Edition Integer Overflow or Wraparound Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.73405 / percentile=0.99502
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
- **EPSS**：0.43607 / percentile=0.98827
- **CISA KEV**：listed=true / date_added=2026-09-02 / due_date=2026-09-05
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Sangoma Switchvox contains a SQL injection vulnerability which allows an unauthenticated remote attacker to execute arbitrary SQL statements against the backend PostgreSQL database using a single crafted request, including database operations and remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 3. CVE-2026-48356｜Adobe / Commerce and Magento
- **Title**：Adobe Commerce and Magento Unrestricted Upload of File with Dangerous Type Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.759 / percentile=0.99557
- **CISA KEV**：listed=true / date_added=2026-10-27 / due_date=2026-11-10
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Adobe Commerce and Magento contain an unrestricted upload of file with dangerous type vulnerability that could result in arbitrary code execution in the context of the current user, potentially gaining elevated access or control over the victim's account or session.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-31431｜Linux / Kernel
- **Title**：Linux Kernel Incorrect Resource Transfer Between Spheres Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 7.8 (HIGH)
- **EPSS**：0.99999 / percentile=0.99998
- **CISA KEV**：listed=true / date_added=2026-05-01 / due_date=2026-05-15
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Linux Kernel contains an incorrect resource transfer between spheres vulnerability that could allow for privilege escalation.
- **CISA Required Action（原文）**："Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-21510｜Microsoft / Windows
- **Title**：Microsoft Windows Shell Protection Mechanism Failure Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：0.61238 / percentile=0.99219
- **CISA KEV**：listed=true / date_added=2026-02-10 / due_date=2026-03-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft Windows Shell contains a protection mechanism failure vulnerability that could allow an unauthorized attacker to bypass a security feature over a network.
- **CISA Required Action（原文）**：Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-145717｜F5 / BIG-IP APM
- **Title**：F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.1246 / percentile=0.9645
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：F5 BIG-IP Access Policy Manager (APM) contains an improper neutralization of directives in dynamically evaluated code vulnerability when APM is provisioned and a Virtual Desktop Infrastructure (VDI) profile is configured. An unauthenticated remote attacker can send crafted requests that cause the Traffic Management Microkernel (TMM) to execute attacker-supplied code.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 7. CVE-2026-145693｜Microsoft / Exchange Server
- **Title**：Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.23785 / percentile=0.97946
- **CISA KEV**：listed=true / date_added=2026-12-07 / due_date=2026-12-10
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft Exchange Server contains an improper neutralization of input during web page generation vulnerability in Outlook on the web. An unauthenticated attacker can send a specially crafted email that, when viewed by a user in OWA, can execute attacker-controlled script in the user's session, allowing the attacker to read or send mail as that user.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 8. CVE-2026-142748｜Microsoft / .NET Framework
- **Title**：Microsoft .NET Framework Code Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、KNOWN_RANSOMWARE_USE(+20)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.9999 / percentile=0.99987
- **CISA KEV**：listed=true / date_added=2026-12-09 / due_date=2026-12-12
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Known
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft .NET Framework contains a code injection vulnerability in the ASP.NET dynamic compilation pipeline that allows an unauthenticated attacker to execute arbitrary code via a specially crafted HTTP request path processed by an affected application.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 9. CVE-2026-136858｜JetBrains / TeamCity
- **Title**：JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.10789 / percentile=0.96083
- **CISA KEV**：listed=true / date_added=2026-12-10 / due_date=2026-12-13
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：JetBrains TeamCity On-Premises contains an authorization bypass through user-controlled key vulnerability in build-agent registration that allows an unauthenticated remote attacker to impersonate and take over an authorized build agent. Successful exploitation may allow an attacker to intercept builds, access build secrets, and tamper with build results and artifacts.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 10. CVE-2026-132165｜Drupal / Core
- **Title**：Drupal Core Remote Code Execution Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_ELEVATED(+8)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.16849 / percentile=0.97234
- **CISA KEV**：listed=true / date_added=2026-11-24 / due_date=2026-11-27
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Drupal Core contains a not failing securely vulnerability that could allow an unauthenticated attacker to take over an existing site or execute arbitrary code via the Drupal installer. Under specific conditions, the attacker can use install.php to attempt to reinstall Drupal on the site.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


### 其他 P1

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-129448 | P1 / 100 | Apache / Roller | v3.1 9.8 (CRITICAL) | 0.51769 / percentile=0.99023 | listed=true / date_added=2026-11-20 / due_date=2026-11-23 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-129243 | P1 / 100 | OSGeo / GeoServer | v4.0 8.8 (HIGH) | 0.3674 / percentile=0.98601 | listed=true / date_added=2026-11-27 / due_date=2026-11-30 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-120705 | P1 / 100 | OSGeo / GeoServer | v3.1 8.6 (HIGH) | 0.40193 / percentile=0.98731 | listed=true / date_added=2026-11-27 / due_date=2026-11-30 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-105519 | P1 / 100 | Microsoft / Windows | v3.1 8.1 (HIGH) | 0.55467 / percentile=0.99101 | listed=true / date_added=2026-12-10 / due_date=2026-12-13 | status=known_exploited / source=cisa_kev | Unknown |

## P2 / P3｜排程處理與監控

目前沒有 P2 / P3 項目。

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-150703 | WATCH / 28 | GitroomHQ / postiz-new-support-bot | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150684 | WATCH / 28 | lxc / incus | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150683 | WATCH / 28 | lxc / incus | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150682 | WATCH / 28 | lxc / incus | v4.0 9.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150681 | WATCH / 28 | lxc / incus | v4.0 9.0 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150675 | WATCH / 28 | better-auth / electron | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150674 | WATCH / 28 | better-auth / better-auth | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150649 | WATCH / 28 | letta-ai / letta | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150458 | WATCH / 28 | BlackVue / K970X Plus | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150454 | WATCH / 28 | NASA / Core Flight System | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150428 | WATCH / 28 | ADSLR / HV MB4P | v4.0 9.4 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-150421 | WATCH / 28 | WAVLINK / WL-WN570HA1-B | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-144982 | WATCH / 28 | elixir-mint / mint | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-130877 | WATCH / 28 | Red Hat / External Secrets Operator for Red Hat OpenShift | v3.1 9.9 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-148855 | WATCH / 30 | openemr / openemr | v4.0 7.2 (HIGH) | 0.01162 / percentile=0.68741 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-147644 | WATCH / 10 | GitoxideLabs / gitoxide | v4.0 2.4 (LOW) | 0.00174 / percentile=0.06928 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：16。
- EPSS 未確認：14；Exploitation status 未確認：14。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-13T13:59:40.739195+00:00`；Delta generated at：`2026-12-13T13:59:40.739195+00:00`。

---

## 可驗證資料來源

- **CVE-2026-97229** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97229) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-97229) · [Vendor / Advisory (ruby-lang.org)](https://www.ruby-lang.org/en/news/2026/10/23/regexp-fixes-for-gitlab-cves) · [Vendor / Advisory (docs.gitlab.com)](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-4-2-released/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9586** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9586) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9586) · [Vendor / Advisory (sangomakb.atlassian.net)](https://sangomakb.atlassian.net/wiki/spaces/Switchvox/pages/1802371073/Switchvox+-+Release+Notes+Version+8.4.0.2+July+14+2026) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-48356** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-48356) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-48356) · [Vendor / Advisory (adobe.com)](https://www.adobe.com/trust/security/products/commerce/apsb26-73.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-31431** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-31431) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-31431) · [Vendor / Advisory (lore.kernel.org)](https://lore.kernel.org/linux-cve-announce/2026042214-CVE-2026-31431-3d65@gregkh/) · [Vendor / Advisory (xint.io)](https://xint.io/blog/copy-fail-linux-distributions#the-fix-6) · [Vendor / Advisory (git.kernel.org)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/about/)
- **CVE-2026-21510** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-21510) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-21510) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-21510)
- **CVE-2026-150703** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150703)
- **CVE-2026-150684** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150684)
- **CVE-2026-150683** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150683)
- **CVE-2026-150682** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150682)
- **CVE-2026-150681** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150681)
- **CVE-2026-150675** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150675)
- **CVE-2026-150674** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150674)
- **CVE-2026-150649** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150649)
- **CVE-2026-150458** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150458)
- **CVE-2026-150454** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150454)
- **CVE-2026-150428** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150428)
- **CVE-2026-150421** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150421)
- **CVE-2026-144982** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-144982)
- **CVE-2026-130877** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130877)
- **CVE-2026-148855** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-148855) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-148855)
- **CVE-2026-147644** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147644) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-147644)
- **CVE-2026-145717** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145717) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145717) · [Vendor / Advisory (my.f5.com)](https://my.f5.com/manage/s/article/K000163963) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-145693** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145693) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145693) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693) · [Vendor / Advisory (techcommunity.microsoft.com)](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588?utm_source=chatgpt.com) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-142748** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142748) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-142748) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-136858** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136858) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-136858) · [Vendor / Advisory (blog.jetbrains.com)](https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-132165** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132165) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-132165) · [Vendor / Advisory (drupal.org)](https://www.drupal.org/sa-core-2026-017) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-129448** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129448) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129448) · [Vendor / Advisory (lists.apache.org)](https://lists.apache.org/thread/cc0jck13nb9vvcmzxzwotr6n16mx28z9) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-129243** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129243) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129243) · [Vendor / Advisory (geoserver.org)](https://geoserver.org/vulnerability/2026/11/23/cve-update.html) · [Vendor / Advisory (github.com)](https://github.com/geoserver/geoserver/security/advisories/GHSA-rv5g-g2r9-58rj) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-120705** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120705) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-120705) · [Vendor / Advisory (geoserver.org)](https://geoserver.org/vulnerability/2026/11/23/cve-update.html) · [Vendor / Advisory (github.com)](https://github.com/geoserver/geoserver/security/advisories/GHSA-39mw-5chv-jh47) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-105519** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-105519) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-105519) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519) · [Vendor / Advisory (microsoft.com)](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
