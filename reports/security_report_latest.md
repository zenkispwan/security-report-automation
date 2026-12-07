# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**16** 筆符合目前門檻的重要變化；事件統計：CVSS_CHANGED=1、EPSS_INCREASED=1、NEW_CVE=14。
- Intelligence 候選：**30** 筆；P1 **15**、P2 **0**、P3 **0**、WATCH **15**。
- Baseline：state / generated_at=2026-12-06T08:23:52.035357+00:00 / available=true。
- 目前排序最前的 P1：CVE-2026-120705、CVE-2026-97229、CVE-2026-9586、CVE-2026-9198、CVE-2026-9082。此排序直接沿用 deterministic risk score，不由本報告重新評分。

## Daily Delta｜自上一份報告的重要變化

本次共有 **16** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-120705｜OSGeo / GeoServer
- **Delta event**：EPSS_INCREASED (from=0.22743; to=0.40193)
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 8.6 (HIGH)
- **EPSS**：0.40193 / percentile=0.98675
- **CISA KEV**：listed=true / date_added=2026-11-27 / due_date=2026-11-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **Published / Updated**：2026-11-30T18:18:29.670 / 2026-11-30T20:55:31.557
- **官方描述（原文）**：OsGeo GeoServer contains an XML injection vulnerability that allows an unauthenticated remote attacker to cause the server to read local text files accessible to the GeoServer process or fetch attacker-specified HTTP or HTTPS URLs via a crafted ID parameter in the WFS 2.0 GetFeatureById stored query. This vulnerability can be chained with CVE-2026-129244, CVE-2026-129243, CVE-2026-129245, and CVE-2026-129242 to achieve unauthenticated remote code execution on an affected GeoServer instance.

### 2. CVE-2026-145858｜Edimax / BR-6288ACL
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T04:17:15.530)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T04:17:15.530 / 2026-12-07T04:17:15.757
- **官方描述（原文）**：A flaw has been found in Edimax BR-6288ACL 1.12. Affected by this issue is the function mp of the file /goform/mp. Executing a manipulation of the argument command can lead to os command injection. It is possible to launch the attack remotely. The exploit has been published and may be used.

### 3. CVE-2026-145829｜edgelesssys / contrast
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T19:17:00.600)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T19:17:00.600 / 2026-12-06T19:17:00.777
- **官方描述（原文）**：Edgeless Systems Contrast through 1.28.1 contains an attestation binding weakness in attested TLS that binds evidence to the TLS public key but not the handshake. Attackers who extract an enclave's TLS private key via side-channel or TEE flaws can reuse evidence to impersonate the attested workload to relying parties.

### 4. CVE-2026-145826｜SERPRO / Assinador Serpro
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T19:17:00.037)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T19:17:00.037 / 2026-12-06T19:17:00.037
- **官方描述（原文）**：Assinador Serpro before 4.6.0 contains an improper certificate validation vulnerability that allows network-positioned attackers to intercept HTTPS traffic by exploiting disabled TLS certificate and hostname checks. Attackers can present self-signed certificates to impersonate update, CRL, OCSP and timestamp authority hosts, forging revocation status and timestamps or tampering with downloaded content.

### 5. CVE-2026-145825｜superstreamlabs / memphis
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T19:16:59.817)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T19:16:59.817 / 2026-12-06T19:16:59.817
- **官方描述（原文）**：Memphis through 1.4.4 contains a hardcoded default root password vulnerability that allows unauthenticated attackers to gain administrative access when ROOT_PASSWORD is unset. Attackers can log in as root via POST /api/usermgmt/login on the management API using the known password to control users, tenants, stations, and broker data.

### 6. CVE-2026-145814｜fit2cloud / MeterSphere
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T19:16:57.723)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T19:16:57.723 / 2026-12-06T19:16:57.723
- **官方描述（原文）**：MeterSphere 3.6.4-lts through 3.6.10-lts contains an authentication bypass vulnerability in ApiKeyHandler.getUser that allows unauthenticated attackers to log in using only a valid accessKey. Attackers can send a signature header lacking the '|' separator to skip secretKey, accessKey match, and timestamp checks, gaining the key owner's privileges, including administrator control.

### 7. CVE-2026-145810｜vesoft-inc / nebula
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T19:16:56.987)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T19:16:56.987 / 2026-12-06T19:16:56.987
- **官方描述（原文）**：NebulaGraph through 3.8.0 contains a missing authentication vulnerability in the metad Thrift MetaService that allows unauthenticated attackers to invoke user and role management RPCs. Attackers with network access to the metad port can list unsalted MD5 password hashes, create accounts, grant GOD roles, and reset passwords to take full control of all graph spaces.

### 8. CVE-2026-145771｜Edimax / BR-6288ACL
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T01:17:31.980)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T01:17:31.980 / 2026-12-07T01:17:32.237
- **官方描述（原文）**：A security flaw has been discovered in Edimax BR-6288ACL up to 1.12. This impacts the function wlgetHiddenSSIDinfo5g of the file /goform/formWlbasic5G. The manipulation of the argument repeaterSSID results in os command injection. The attack can be launched remotely. The exploit has been released to the public and may be used for attacks.

### 9. CVE-2026-145770｜Edimax / BR-6288ACL
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T01:17:31.663)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T01:17:31.663 / 2026-12-07T01:17:31.920
- **官方描述（原文）**：A vulnerability was identified in Edimax BR-6288ACL 1.12. This affects the function formWlbasic of the file /goform/formWlbasic of the component POST Request Handler. The manipulation of the argument repeaterSSID leads to command injection. The attack can be initiated remotely. The exploit is publicly available and might be used.

### 10. CVE-2026-145769｜Edimax / BR-6288ACL
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T01:17:31.363)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T01:17:31.363 / 2026-12-07T01:17:31.620
- **官方描述（原文）**：A vulnerability was determined in Edimax BR-6288ACL up to 1.12. The impacted element is an unknown function of the file /goform/formWlanMP. Executing a manipulation of the argument e2pTxFreqOffset can lead to os command injection. It is possible to launch the attack remotely. The exploit has been publicly disclosed and may be utilized.

### 11. CVE-2026-145768｜Edimax / BR-6288ACL
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T00:18:34.837)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T00:18:34.837 / 2026-12-07T00:18:35.057
- **官方描述（原文）**：A vulnerability was found in Edimax BR-6288ACL 1.12. The affected element is an unknown function of the file /goform/formAutoFWupgrade. Performing a manipulation of the argument tftpsIP results in os command injection. It is possible to initiate the attack remotely. The exploit has been made public and could be used.

### 12. CVE-2026-145767｜Edimax / BR-6288ACL
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T00:18:34.550)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T00:18:34.550 / 2026-12-07T00:18:34.787
- **官方描述（原文）**：A vulnerability has been found in Edimax BR-6288ACL 1.12. Impacted is the function formAccept of the file /goform/formAccept. Such manipulation of the argument submit-url leads to command injection. The attack may be performed from remote. The exploit has been disclosed to the public and may be used.

### 13. CVE-2026-145755｜Shibboleth / OpenSAML C++
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T09:18:37.660)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.00429 / percentile=0.39017
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T09:18:37.660 / 2026-12-06T09:18:37.660
- **官方描述（原文）**：The OpenSAML C++ library before 3.3.2, as used by the Shibboleth Service Provider (e.g., before 3.6.1 on Windows), combines message processing and security features in a way that lets an unauthenticated remote attacker submit forged SAML assertions to the SAML 2 Enhanced Client/Proxy (ECP) endpoint, which is enabled by default. The forged messages can appear to come from any trusted Identity Provider and contain any attacker-chosen data, letting the attacker create a session and bypass access controls on protected resources. A similar flaw in the SOAP endpoint(s) allows forged messages such as logout requests.

### 14. CVE-2026-145649｜jeecgboot / JeecgBoot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-06T15:16:42.500)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-06T15:16:42.500 / 2026-12-06T15:16:42.500
- **官方描述（原文）**：JeecgBoot before 3.9.6 fails to limit verification attempts for the 6-digit SMS code in the anonymous password-reset flow, allowing unauthenticated attackers to brute force reset codes. Attackers knowing a victim's username and phone number can submit unlimited smscode guesses to /sys/user/passwordChange within the 600-second window to reset passwords and take over administrator accounts.

### 15. CVE-2026-103639｜Genians / Genian ZTNA V6.0
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-07T02:18:13.197)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-07T02:18:13.197 / 2026-12-07T02:18:13.197
- **官方描述（原文）**：Improper input validation vulnerability in Genians Genian ZTNA V6.0 allows Authentication Bypass and Privilege Escalation. This issue affects Genian ZTNA V6.0: from Genian ZTNA 6.0.26 LTS Release(Revision 129270) before Genian ZTNA 6.0.26 LTS Release(Revision 151669), from Genian ZTNA 6.0.35 LTS Release(Revision 136993) before Genian ZTNA 6.0.35 LTS Release(Revision 151668), from Genian ZTNA 6.0.47 Release(Revision 150095) before Genian ZTNA 6.0.47 Release(Revision 151667), from Genian ZTNA 6.0.48 Release Stable(Revision 151185) before Genian ZTNA 6.0.48 Release Stable(Revision 151665), and from Genian ZTNA 6.0.49 Release(Revision 151188) before Genian ZTNA 6.0.49 Release(Revision 151664).

### 16. CVE-2026-145357｜Metorial / metorial-platform
- **Delta event**：CVSS_CHANGED (from=6.3; to=2.3)
- **Risk**：WATCH / score 10；reasons：POC_AVAILABLE(+10)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：0.00549 / percentile=0.47419
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-04T22:18:16.690 / 2026-12-07T03:18:25.103
- **官方描述（原文）**：Metorial Platform from commit 7d5d360 before 8cfba7b contains an egress policy bypass vulnerability that allows authenticated tenant users to send OAuth secrets to blocked hosts by abusing the direct-egress OAuth token handling in oauthUtils.ts. Attackers can create a remote OAuth connection whose refreshAccessToken calls skip assertUrlAllowedByEgressPolicy, or redirect exchangeCodeForTokens via cross-host 307/308 responses, exfiltrating client secrets, refresh tokens, and authorization codes.


## P1｜立即優先處理

以下為 deterministic risk engine 標記為 P1 的項目；不額外推論攻擊鏈、受影響版本或修補版本。

### 1. CVE-2026-120705｜OSGeo / GeoServer
- **Title**：OSGeo GeoServer XML Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)、DELTA_EPSS_JUMP(+15)
- **CVSS**：v3.1 8.6 (HIGH)
- **EPSS**：0.40193 / percentile=0.98675
- **CISA KEV**：listed=true / date_added=2026-11-27 / due_date=2026-11-30
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：OsGeo GeoServer contains an XML injection vulnerability that allows an unauthenticated remote attacker to cause the server to read local text files accessible to the GeoServer process or fetch attacker-specified HTTP or HTTPS URLs via a crafted ID parameter in the WFS 2.0 GetFeatureById stored query. This vulnerability can be chained with CVE-2026-129244, CVE-2026-129243, CVE-2026-129245, and CVE-2026-129242 to achieve unauthenticated remote code execution on an affected GeoServer instance.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 2. CVE-2026-97229｜GitLab / Community Edition and Enterprise Edition
- **Title**：GitLab Community Edition and Enterprise Edition Integer Overflow or Wraparound Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.76447 / percentile=0.99546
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
- **EPSS**：0.43607 / percentile=0.98775
- **CISA KEV**：listed=true / date_added=2026-09-02 / due_date=2026-09-05
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Sangoma Switchvox contains a SQL injection vulnerability which allows an unauthenticated remote attacker to execute arbitrary SQL statements against the backend PostgreSQL database using a single crafted request, including database operations and remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 4. CVE-2026-9198｜IBM / Langflow
- **Title**：IBM Langflow Code Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.70879 / percentile=0.99412
- **CISA KEV**：listed=true / date_added=2026-08-04 / due_date=2026-08-07
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Langflow contains a code injection vulnerability that allows unauthenticated attackers to achieve full remote code execution on default Langflow deployments.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 5. CVE-2026-9082｜Drupal / Core
- **Title**：Drupal Core SQL Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.90766 / percentile=0.99804
- **CISA KEV**：listed=true / date_added=2026-05-22 / due_date=2026-05-27
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Drupal Core contains a SQL injection vulnerability that could allow for privilege escalation and remote code execution via specially crafted requests sent with the database abstraction API.
- **CISA Required Action（原文）**：Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 6. CVE-2026-90817｜Vanderbilt University / Research Electronic Data Capture (REDCap)
- **Title**：Vanderbilt University Research Electronic Data Capture (REDCap) Code Injection Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_HIGH(+14)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.37584 / percentile=0.98576
- **CISA KEV**：listed=true / date_added=2026-11-18 / due_date=2026-11-21
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Vanderbilt University Research Electronic Data Capture (REDCap) contains a code injection vulnerability which could allow an unauthenticated attacker to execute arbitrary code on the server. An attacker could exploit this via crafted HTTP requests that access an unintended controller route from a public survey context and supply a crafted file-path or stream parameter during data import processing. Exploitation requires knowledge of a valid public survey hash.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 7. CVE-2026-61500｜Rejetto / HTTP File Server (HFS)
- **Title**：Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.5532 / percentile=0.99054
- **CISA KEV**：listed=true / date_added=2026-11-30 / due_date=2026-12-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Rejetto HTTP File Server (HFS) contains a use of cryptographically weak pseudo-random number generator vulnerability that allows an unauthenticated remote attacker to recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and execute arbitrary code via the server_code configuration feature.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 8. CVE-2026-48356｜Adobe / Commerce and Magento
- **Title**：Adobe Commerce and Magento Unrestricted Upload of File with Dangerous Type Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.76191 / percentile=0.9954
- **CISA KEV**：listed=true / date_added=2026-10-27 / due_date=2026-11-10
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Adobe Commerce and Magento contain an unrestricted upload of file with dangerous type vulnerability that could result in arbitrary code execution in the context of the current user, potentially gaining elevated access or control over the victim's account or session.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 9. CVE-2026-21510｜Microsoft / Windows
- **Title**：Microsoft Windows Shell Protection Mechanism Failure Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_HIGH(+12)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：0.61238 / percentile=0.99182
- **CISA KEV**：listed=true / date_added=2026-02-10 / due_date=2026-03-03
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Microsoft Windows Shell contains a protection mechanism failure vulnerability that could allow an unauthorized attacker to bypass a security feature over a network.
- **CISA Required Action（原文）**：Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。

### 10. CVE-2026-133968｜Project MONAI / MONAI Label
- **Title**：Project MONAI MONAI Label Path Traversal Vulnerability
- **Risk**：P1 / score 100；reasons：CISA_KEV(+45)、ACTIVE_OR_KNOWN_EXPLOITATION(+25)、CVSS_CRITICAL(+20)、EPSS_VERY_HIGH(+20)、EPSS_TOP_5_PERCENT(+5)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.62874 / percentile=0.99218
- **CISA KEV**：listed=true / date_added=2026-11-23 / due_date=2026-11-26
- **Exploitation status**：status=known_exploited / source=cisa_kev
- **Known ransomware campaign use**：Unknown
- **受影響版本**：未確認（compact intelligence 未提供結構化受影響版本）
- **官方描述（原文）**：Project MONAI MONAI Label contains a path traversal vulnerability that allows an unauthenticated remote attacker to write arbitrary files outside the intended datastore directory, potentially resulting in remote code execution.
- **CISA Required Action（原文）**：Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines.
- **處置原則（系統規則）**：先比對組織資產與適用版本，再依上方官方來源/required action 執行；本報告不自行推定 patch 名稱或版本。


### 其他 P1

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-133469 | P1 / 100 | Vates / Xen Orchestra | v3.1 9.8 (CRITICAL) | 0.33324 / percentile=0.98415 | listed=true / date_added=2026-11-25 / due_date=2026-11-28 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-133323 | P1 / 100 | Mitel / MiCollab | v3.1 9.8 (CRITICAL) | 0.12422 / percentile=0.96333 | listed=true / date_added=2026-11-25 / due_date=2026-11-28 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-132165 | P1 / 100 | Drupal / Core | v3.1 9.8 (CRITICAL) | 0.14952 / percentile=0.96814 | listed=true / date_added=2026-11-24 / due_date=2026-11-27 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-129448 | P1 / 100 | Apache / Roller | v3.1 9.8 (CRITICAL) | 0.51769 / percentile=0.98977 | listed=true / date_added=2026-11-20 / due_date=2026-11-23 | status=known_exploited / source=cisa_kev | Unknown |
| CVE-2026-129243 | P1 / 100 | OSGeo / GeoServer | v4.0 8.8 (HIGH) | 0.38507 / percentile=0.98615 | listed=true / date_added=2026-11-27 / due_date=2026-11-30 | status=known_exploited / source=cisa_kev | Unknown |

## P2 / P3｜排程處理與監控

目前沒有 P2 / P3 項目。

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-145858 | WATCH / 28 | Edimax / BR-6288ACL | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145829 | WATCH / 28 | edgelesssys / contrast | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145826 | WATCH / 28 | SERPRO / Assinador Serpro | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145825 | WATCH / 28 | superstreamlabs / memphis | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145814 | WATCH / 28 | fit2cloud / MeterSphere | v4.0 9.2 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145810 | WATCH / 28 | vesoft-inc / nebula | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145771 | WATCH / 28 | Edimax / BR-6288ACL | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145770 | WATCH / 28 | Edimax / BR-6288ACL | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145769 | WATCH / 28 | Edimax / BR-6288ACL | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145768 | WATCH / 28 | Edimax / BR-6288ACL | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145767 | WATCH / 28 | Edimax / BR-6288ACL | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145755 | WATCH / 28 | Shibboleth / OpenSAML C++ | v4.0 9.1 (CRITICAL) | 0.00429 / percentile=0.39017 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145649 | WATCH / 28 | jeecgboot / JeecgBoot | v4.0 9.1 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-103639 | WATCH / 28 | Genians / Genian ZTNA V6.0 | v4.0 9.3 (CRITICAL) | 未確認 | listed=false | status=unconfirmed / source=未確認 | 未確認 |
| CVE-2026-145357 | WATCH / 10 | Metorial / metorial-platform | v4.0 2.3 (LOW) | 0.00549 / percentile=0.47419 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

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

- Intelligence items：30；缺少 Vendor：0；缺少 Product：0；缺少 Title：15。
- EPSS 未確認：13；Exploitation status 未確認：14。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-07T09:15:24.163830+00:00`；Delta generated at：`2026-12-07T09:15:24.163830+00:00`。

---

## 可驗證資料來源

- **CVE-2026-120705** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120705) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-120705) · [Vendor / Advisory (geoserver.org)](https://geoserver.org/vulnerability/2026/11/23/cve-update.html) · [Vendor / Advisory (github.com)](https://github.com/geoserver/geoserver/security/advisories/GHSA-39mw-5chv-jh47) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-97229** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-97229) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-97229) · [Vendor / Advisory (ruby-lang.org)](https://www.ruby-lang.org/en/news/2026/10/23/regexp-fixes-for-gitlab-cves) · [Vendor / Advisory (docs.gitlab.com)](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-4-2-released/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9586** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9586) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9586) · [Vendor / Advisory (sangomakb.atlassian.net)](https://sangomakb.atlassian.net/wiki/spaces/Switchvox/pages/1802371073/Switchvox+-+Release+Notes+Version+8.4.0.2+July+14+2026) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9198** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9198) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9198) · [Vendor / Advisory (ibm.com)](https://www.ibm.com/support/pages/node/7278927) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-9082** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-9082) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-9082) · [Vendor / Advisory (drupal.org)](https://www.drupal.org/sa-core-2026-004)
- **CVE-2026-129243** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129243) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129243) · [Vendor / Advisory (geoserver.org)](https://geoserver.org/vulnerability/2026/11/23/cve-update.html) · [Vendor / Advisory (github.com)](https://github.com/geoserver/geoserver/security/advisories/GHSA-rv5g-g2r9-58rj) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-145858** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145858)
- **CVE-2026-145829** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145829)
- **CVE-2026-145826** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145826)
- **CVE-2026-145825** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145825)
- **CVE-2026-145814** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145814)
- **CVE-2026-145810** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145810)
- **CVE-2026-145771** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145771)
- **CVE-2026-145770** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145770)
- **CVE-2026-145769** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145769)
- **CVE-2026-145768** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145768)
- **CVE-2026-145767** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145767)
- **CVE-2026-145755** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145755) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145755)
- **CVE-2026-145649** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145649)
- **CVE-2026-103639** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-103639)
- **CVE-2026-145357** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145357) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-145357)
- **CVE-2026-90817** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-90817) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-90817) · [Vendor / Advisory (projectredcap.org)](https://projectredcap.org/resources/community) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-61500** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-61500) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-61500) · [Vendor / Advisory (github.com)](https://github.com/rejetto/hfs/releases/tag/v3.2.1) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-48356** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-48356) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-48356) · [Vendor / Advisory (adobe.com)](https://www.adobe.com/trust/security/products/commerce/apsb26-73.html) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-21510** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-21510) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-21510) · [Vendor / Advisory (msrc.microsoft.com)](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-21510)
- **CVE-2026-133968** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133968) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133968) · [Vendor / Advisory (github.com)](https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-qc22-rmgc-vg94) · [Vendor / Advisory (github.com)](https://github.com/Project-MONAI/MONAILabel/pull/1915) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-133469** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133469) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133469) · [Vendor / Advisory (docs.vates.tech)](https://docs.vates.tech/security-advisories/advisories/2026/vates-sa-2026-062/) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-133323** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133323) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133323) · [Vendor / Advisory (mitel.com)](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-132165** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132165) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-132165) · [Vendor / Advisory (drupal.org)](https://www.drupal.org/sa-core-2026-017) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CVE-2026-129448** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-129448) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-129448) · [Vendor / Advisory (lists.apache.org)](https://lists.apache.org/thread/cc0jck13nb9vvcmzxzwotr6n16mx28z9) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk) · [CISA](https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
