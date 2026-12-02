# 每日資安威脅情報簡報

> **資料來源模式：Verified facts only（deterministic）。** Google Search grounding 不可用或已停用；本報告由程式直接從 CISA KEV、NVD、FIRST EPSS 與 deterministic delta/risk 資料產生，**沒有使用 LLM model memory 產生正文**。未確認資料維持「未確認」。

## 執行摘要

- Daily Delta：**126** 筆符合目前門檻的重要變化；事件統計：NEW_CVE=126。
- Intelligence 候選：**30** 筆；P1 **0**、P2 **0**、P3 **1**、WATCH **29**。
- Baseline：state / generated_at=2026-12-01T16:51:58.204006+00:00 / available=true。
- 目前 compact intelligence 中沒有 P1 項目。

## Daily Delta｜自上一份報告的重要變化

本次共有 **126** 筆 delta item；以下欄位直接取自 `data/delta.json`。

### 1. CVE-2026-77612｜tastyigniter / TastyIgniter
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T15:17:29.123)
- **Risk**：P3 / score 38；reasons：POC_AVAILABLE(+10)、CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T15:17:29.123 / 2026-12-02T21:11:35.623
- **官方描述（原文）**：TastyIgniter is an open-source online ordering, table reservation, and restaurant management system. From version 4.0.0 to before version 4.3.1, TastyIgniter's TemplateSandbox class, uses an incomplete blocklist of dangerous PHP functions. The blocklist explicitly forbids system(), exec(), shell_exec(), and similar functions by name, but does not restrict higher-order functions such as call_user_func, call_user_func_array, array_map, array_filter, and preg_replace_callback. These functions can invoke any PHP callable -- including all the blocked ones -- allowing an authenticated staff user with the Site.Themes permission to achieve Remote Code Execution (RCE) on the server. This issue has been patched in version 4.3.1.

### 2. CVE-2026-69181｜tastyigniter / TastyIgniter
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T15:17:28.980)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T15:17:28.980 / 2026-12-02T21:12:27.630
- **官方描述（原文）**：TastyIgniter is an open-source online ordering, table reservation, and restaurant management system. Prior to version 4.3.1, it is possible to perform Path Traversal in Media Manager file upload function as admin. This issue has been patched in version 4.3.1.

### 3. CVE-2026-67202｜AppFlowy-IO / AppFlowy-Cloud
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T19:17:16.577)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：0.00728 / percentile=0.55442
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T19:17:16.577 / 2026-12-01T23:17:43.273
- **官方描述（原文）**：AppFlowy-Cloud through 0.9.64 contains a missing authentication vulnerability in the file storage API that allows unauthenticated attackers to list, measure and download files stored in any workspace whose ID they know. The get_all_workspace_blob_metadata_handler, get_workspace_usage_handler and get_blob_handler handlers serving GET /api/file_storage/{workspace_id}/blobs, /usage and /blob/{file_id} take no user identity and perform no workspace permission check, unlike put_blob_handler on the same resource. Attackers who obtain a workspace ID can enumerate file IDs and sizes and retrieve the full contents of every file uploaded to that workspace. The AppFlowy-Cloud repository was archived without a fix.

### 4. CVE-2026-142501｜strukturag / libheif
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T18:19:02.697)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T18:19:02.697 / 2026-12-02T21:18:16.327
- **官方描述（原文）**：libheif 1.19.0 before 1.23.6 contains a CPU exhaustion vulnerability in the uncompressed (unci) codec that re-decompresses and re-reads the entire item for every tile when a cmpC box lacks an icef box. Attackers can supply a crafted few-kilobyte HEIF file with a large tile grid and highly compressed payload to occupy a CPU core for minutes, causing denial of service.

### 5. CVE-2026-142497｜strukturag / libheif
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T18:19:02.030)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T18:19:02.030 / 2026-12-02T21:18:16.197
- **官方描述（原文）**：libheif 1.22.0 before 1.23.4 contains a deadlock vulnerability in ImageItem::decode_image() that allows attackers to hang decoding by supplying a crafted HEIF grid file. Grid tiles referencing each other as alpha auxiliary images cause worker threads to acquire item mutexes in opposite order, blocking the process permanently.

### 6. CVE-2026-142496｜strukturag / libheif
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T18:19:01.863)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T18:19:01.863 / 2026-12-02T20:20:48.567
- **官方描述（原文）**：libheif 1.16.0 before 1.23.4 contains an uncontrolled recursion vulnerability in HeifFile::check_for_ref_cycle_recursion() that allows attackers to crash the process via crafted files. Attackers can supply a HEIF or AVIF file under 1 MB with a long linear chain of 'dimg' references to exhaust the stack during heif_context_read_from_file(), causing a segmentation fault.

### 7. CVE-2026-142488｜ltworf / weborf
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T18:19:00.570)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T18:19:00.570 / 2026-12-02T21:18:15.937
- **官方描述（原文）**：Weborf before 1.8 contains a missing authentication and path traversal vulnerability in the WebDAV copy_move() function that allows unauthenticated remote attackers to write files outside the share. Attackers can send COPY or MOVE requests with ../ sequences in the Destination header to overwrite or relocate files writable by the server, potentially enabling code execution.

### 8. CVE-2026-142098｜Datenstrom / Yellow
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T13:17:15.383)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T13:17:15.383 / 2026-12-02T15:17:25.440
- **官方描述（原文）**：Datenstrom Yellow 0.8.6 before 1.0.7 contains a CRLF injection vulnerability in the edit extension account action that allows authenticated editors to escalate to administrator. Attackers can embed line breaks in the language parameter to inject Access settings or forged account blocks into yellow-user.ini, gaining configure and update rights or taking over administrator accounts.

### 9. CVE-2026-142092｜ladisk / lvm_read
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T13:17:14.627)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T13:17:14.627 / 2026-12-02T16:17:54.050
- **官方描述（原文）**：lvm_read before 2.0 contains an unsafe deserialization vulnerability in read() that allows attackers to execute code by supplying a crafted .lvm.pkl sidecar file loaded via pickle.load() in _lvm_pickle(). Attackers can distribute a LabVIEW measurement folder containing a malicious pickle file to run code as the victim when the .lvm file is read, even with read_from_pickle=False.

### 10. CVE-2026-142091｜chinokikiss / GSV-TTS-Lite
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T13:17:14.467)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T13:17:14.467 / 2026-12-02T16:17:53.917
- **官方描述（原文）**：GSV-TTS-Lite before 0.4.8 contains an unsafe deserialization vulnerability in gsv_tts/Loader.py that allows attackers to execute code by supplying malicious voice model checkpoints. Attackers can distribute crafted .ckpt or .pth files that get_gpt_weights() and load_sovits() unpickle with weights_only=False, executing code as the victim user.

### 11. CVE-2026-142070｜FOGProject / fogproject
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T12:17:24.000)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.2 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T12:17:24.000 / 2026-12-02T18:06:49.407
- **官方描述（原文）**：FOG Project before 1.5.10.2149 and 1.6.0-alpha.980 before 1.6.0-beta.2726 contains a missing authorization vulnerability in the management dispatcher (management/index.php and FOGPageManager) that exempts the ipxe and schema nodes from the login check. Unauthenticated remote attackers can send POST requests to the schema updater and, on the 1.6 line, create or edit iPXE boot menu entries, making persistent changes to the boot configuration served to imaging clients.

### 12. CVE-2026-142068｜FOGProject / fogproject
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T12:17:23.690)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.1 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T12:17:23.690 / 2026-12-02T18:06:49.407
- **官方描述（原文）**：FOG Project 1.6.0-alpha.1328 before 1.6.0-beta.2341 contains a path traversal vulnerability in the filedeletequeue API and the FileDeleter service (filedeleter.class.php), which joins the queued path to the storage root without rejecting ../ sequences and deletes the result recursively over SSH. Authenticated API users can create file delete queue entries with traversal paths to delete files and directories outside the image and snapin storage roots on storage nodes.

### 13. CVE-2026-142067｜FOGProject / fogproject
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T12:17:23.547)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 7.6 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T12:17:23.547 / 2026-12-02T18:06:49.407
- **官方描述（原文）**：FOG Project before 1.5.10.2149 and 1.6.0-alpha.980 before 1.6.0-beta.2737 contains an authorization bypass through user-controlled key vulnerability in SnapinClient (snapinclient.class.php) that loads the snapin task named by the taskid parameter without verifying that it belongs to the host resolved from the mac parameter. Attackers on the imaging network who control a host with a queued snapin task can enumerate sequential task IDs through snapins.file.php and snapins.checkin.php to download every snapin package on the server and alter or spoof completion of other hosts' snapin tasks.

### 14. CVE-2026-142065｜FOGProject / fogproject
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T12:17:23.287)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 8.8 (HIGH)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T12:17:23.287 / 2026-12-02T18:06:49.407
- **官方描述（原文）**：FOG Project before 1.5.10.2149 and 1.6.0-alpha.980 before 1.6.0-beta.2765 contains an OS command injection vulnerability in MulticastTask::getCMD() in multicasttask.class.php, which interpolates the image path, image filenames, and multicast settings unescaped into the udp-sender command line that the root FOGMulticastManager service runs through proc_open(). Attackers on the imaging network can plant a filename containing shell metacharacters in an image directory through the world-writable NFS export, and authenticated users can supply a crafted image path or multicast setting, to execute arbitrary commands as root when the image is multicast.

### 15. CVE-2026-141594｜PhiLFitters / kafe2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T02:17:42.490)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00349 / percentile=0.30471
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T02:17:42.490 / 2026-12-02T16:17:51.620
- **官方描述（原文）**：kafe2 through 2.11.0 contains an unsafe deserialization vulnerability in YamlReaderMixin that allows attackers to execute Python code by supplying crafted YAML fit or data files. Attackers can embed python/object/apply tags parsed by yaml.load() via kafe2go or from_file() to run code with the victim's privileges.

### 16. CVE-2026-141593｜StingraySoftware / HENDRICS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T02:17:42.337)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.5 (HIGH)
- **EPSS**：0.00296 / percentile=0.23971
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T02:17:42.337 / 2026-12-02T16:17:51.400
- **官方描述（原文）**：HENDRICS 6.0 through 8.5.1 contains an eval injection vulnerability in read_from_netcdf() in hendrics/io.py that passes NetCDF boolean string values to eval(). Attackers can craft a .nc file whose variable value is "__bool__" followed by a Python expression to execute code when users load it via load_data(), load_events(), or HEN* tools.

### 17. CVE-2026-141472｜cesanta / mongoose
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T21:17:11.170)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.7 (HIGH)
- **EPSS**：0.00711 / percentile=0.54822
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T21:17:11.170 / 2026-12-02T15:17:23.947
- **官方描述（原文）**：Mongoose is an embedded web server and network library. Prior to 7.24, a remote unauthenticated TLS client can cause a heap out-of-bounds read in mg_tls_server_recv_hello() in src/tls_builtin.c and the generated mongoose.c when Mongoose uses MG_TLS_BUILTIN and a ClientHello extension block ends with fewer than four bytes. The parser reads the extension length before checking that the type and length header is complete, and related key-share length reads also lack minimum-structure validation, allowing a malformed handshake to terminate the worker or process. This issue is fixed in 7.24.

### 18. CVE-2026-141470｜cesanta / mongoose
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T21:17:10.833)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 8.2 (HIGH)
- **EPSS**：0.00961 / percentile=0.62638
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T21:17:10.833 / 2026-12-02T19:45:39.793
- **官方描述（原文）**：Mongoose is an embedded web server and network library. From 7.21 until 7.24, Mongoose's built-in TCP/IP stack with MG_ENABLE_TCPIP and MG_ENABLE_IPV6 enabled can dereference a null IPv4 header in getpeer() in src/net_builtin.c when rx_tcp() receives an IPv6/TCP packet whose source and destination ports match an established IPv4 connection. The cross-family lookup reaches pkt->ip->src even though only pkt->ip6 is present, allowing a network attacker able to deliver IPv6 packets to crash the process or networking task. This issue is fixed in 7.24.

### 19. CVE-2026-140252｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T19:17:15.080)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00668 / percentile=0.53212
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T19:17:15.080 / 2026-12-01T23:17:40.650
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, during synchronous stream extraction, UnpackSync performs entry work without calling PEND, but inherited nonfatal error handling calls UNPEND after an entry fails. The pending counter becomes negative, so the exactly-zero completion condition is never reached and the stream does not emit end, finish, or close. The default asynchronous API and file-based synchronous API are not affected. This issue is fixed in version 8.0.0.

### 20. CVE-2026-140251｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T19:17:14.920)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00587 / percentile=0.49427
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T19:17:14.920 / 2026-12-01T20:19:01.397
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, node-tar contains a path-reservation deadlock affecting asynchronous archive extraction on POSIX systems. An attacker who can supply a crafted archive containing an entry whose link target is an ancestor or descendant of its own path can cause extraction to stall indefinitely, resulting in denial of service. Synchronous extraction and extraction on Windows are unaffected. This issue is fixed in version 8.0.0.

### 21. CVE-2026-140249｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T18:17:29.427)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：0.00942 / percentile=0.62071
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T18:17:29.427 / 2026-12-01T19:17:14.637
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, symlink target escapes the extraction directory through an in-archive symlink chain. An attacker who supplies a tarball can make tar.x() with default options leave symlinks inside the extraction directory that point to any path on the system. tar itself does not write through them, but any later read or write of the extracted files by the application follows them: the demonstration overwrites a file outside the extraction directory and resolves a link to /etc/hostname. This gives arbitrary file read and write as the extracting user. This issue is fixed in version 8.0.0.

### 22. CVE-2026-140247｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T18:17:29.093)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：0.00942 / percentile=0.62071
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T18:17:29.093 / 2026-12-01T23:17:40.537
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, a crafted archive can create a SymbolicLink inside the extraction directory whose linkpath contains a previously created symlink component followed by a parent traversal. STRIPABSOLUTEPATH evaluates the target lexically, but the filesystem follows the earlier symlink first, so the planted link target resolves outside the extraction root. A later consumer that follows the link can read or write outside that root. This issue is fixed in version 8.0.0.

### 23. CVE-2026-140246｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T18:17:28.937)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：0.00942 / percentile=0.62071
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T18:17:28.937 / 2026-12-01T20:19:01.277
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, on non-Windows hosts, SymbolicLink extraction applies Windows-style backslash separator semantics during the linkpath containment check but passes the raw linkpath to the filesystem, where a backslash is an ordinary filename character. A crafted archive can therefore plant a link inside the extraction directory that resolves to a host path outside it. A later consumer can read through the link, but node-tar does not itself establish an arbitrary-write impact. This issue is fixed in version 8.0.0.

### 24. CVE-2026-140243｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T18:17:28.470)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：0.00917 / percentile=0.61307
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T18:17:28.470 / 2026-12-01T23:17:40.420
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, there is a symlink escape from the extraction directory via a trailing /. in the entry path. Any application that extracts attacker-supplied tarballs with tar.x() / tar.extract() and then reads, serves, copies or rewrites the extracted files can be pointed at an arbitrary file outside the extraction directory. This issue is fixed in version 8.0.0.

### 25. CVE-2026-140242｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T18:17:28.307)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00889 / percentile=0.60447
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T18:17:28.307 / 2026-12-01T20:19:01.073
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. From 7.0.0 until 7.5.24, tar: non-finite PAX size (Infinity) bypasses validation, causing extraction entry loss and an uncaught exception when re-packing. The affected security path includes tar, size, 17 size=Infinity\n. This issue is fixed in version 7.5.24.

### 26. CVE-2026-140238｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T18:17:27.547)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：0.01174 / percentile=0.68459
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T18:17:27.547 / 2026-12-01T23:17:40.307
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, newline splitting of PAX extended header records permits attacker-controlled entry attributes to be forged. Direct node-tar extraction without strip can overwrite a path within the extraction target. The npm execution chain additionally requires Windows strip:1 normalization, an overwrite of package.json, and later execution of the injected postinstall script; POSIX npm processing with strip:1 is not affected by that chain. This issue is fixed in version 8.0.0.

### 27. CVE-2026-140234｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T18:17:26.853)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00701 / percentile=0.54487
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T18:17:26.853 / 2026-12-01T23:17:40.190
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, /\0.*/ truncation stops at \n, \r, U+2028 and U+2029, so NUL bytes survive in ustar, GNU and PAX names: a name differential and an async crash. In async extraction, a name that still contains a NUL reaches fs and throws, which crashes a process that doesn't catch it. With strip, the surviving characters make node-tar's view of the name differ from other tools'. The affected security path includes /\0.*/, \n, \r. This issue is fixed in version 8.0.0.

### 28. CVE-2026-140233｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T17:17:36.077)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.2 (HIGH)
- **EPSS**：0.00821 / percentile=0.58468
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T17:17:36.077 / 2026-12-01T20:19:00.760
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, an application that repacks attacker-controlled tar input through the documented archive-file input feature route and relies on an entry filter or inspection can be bypassed by conflicting local and global PAX size values. ReadEntry.size can disagree with the body bytes copied to the output, allowing body bytes to become an additional output member that the filter never inspected. Ordinary extraction is not the claimed filter-bypass surface. This issue is fixed in version 8.0.0.

### 29. CVE-2026-140229｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T17:17:35.413)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.008 / percentile=0.57782
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T17:17:35.413 / 2026-12-01T23:17:40.060
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, when node-tar processes compressed attacker-controlled input, node zlib can materialize the inflated output before maxDecompressionRatio is evaluated. The guard therefore observes an allocation after it occurred rather than bounding it, allowing memory exhaustion despite the configured ratio limit. This issue is fixed in version 8.0.0.

### 30. CVE-2026-140119｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T17:17:35.237)
- **Risk**：WATCH / score 30；reasons：POC_AVAILABLE(+10)、CVSS_HIGH(+12)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 7.1 (HIGH)
- **EPSS**：0.00774 / percentile=0.5698
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T17:17:35.237 / 2026-12-01T17:17:35.367
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, on non-Windows hosts, asynchronous Unpack extraction of an attacker-controlled archive with a deeply nested linkpath reaches the quadratic PathReservations.getDirs() path. This can exhaust the Node.js heap and terminate the process. Synchronous extraction and the Windows reservation path are not affected by this vector. This issue is fixed in version 8.0.0.

### 31. CVE-2026-85259｜Google / Gemini CLI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T21:17:22.700)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：0.00497 / percentile=0.44233
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T21:17:22.700 / 2026-12-02T19:52:01.777
- **官方描述（原文）**：A Code Injection vulnerability in automated triage workflows in Google Gemini CLI and run-gemini-cli GitHub Action versions prior to 2026-05-12 on GitHub Actions allows an unauthenticated remote attacker to execute arbitrary commands or read sensitive files using crafted GitHub issue inputs.

### 32. CVE-2026-80326｜Ping Identity / PingIDM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T21:18:17.590)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T21:18:17.590 / 2026-12-02T21:18:17.590
- **官方描述（原文）**：Improper Preservation of Permissions vulnerability in PingIDM allows a lower privileged user to bypass field-level access controls through managed object copying. This could allow a user to obtain elevated privileges or gain unauthorized control over the application.

### 33. CVE-2026-80325｜Ping Identity / PingIDM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T21:18:17.430)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T21:18:17.430 / 2026-12-02T21:18:17.430
- **官方描述（原文）**：Incorrect Permission Assignment for Critical Resource vulnerability in PingIDM allows an authenticated user to use policy object validation to execute arbitrary scripts on the IDM server. This could allow a user to gain unauthorized control over the application. New installations of versions 8.1.2, 8.0.3, and 7.5.4 are unaffected by default, but upgrading to one of these versions requires a configuration update.

### 34. CVE-2026-76812｜ondata / ckan-mcp-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T18:19:05.223)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T18:19:05.223 / 2026-12-02T20:45:14.150
- **官方描述（原文）**：CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.110, on the project's shipped HTTP deployment, an unauthenticated remote attacker can make the server issue requests to internal-only addresses and read the responses. Pointing the sparql_query tool at an attacker-controlled endpoint that redirects to the cloud instance-metadata service (http://169.254.169.254/…) causes the server to follow the redirect (no re-validation), fetch the metadata, and return it — including, on IMDSv1, temporary IAM role credentials. This yields remote credential theft and lateral movement into the victim's cloud account. This issue has been patched in version 0.4.110.

### 35. CVE-2026-76099｜docker / mcp-gateway
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T16:17:58.113)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T16:17:58.113 / 2026-12-02T21:11:35.623
- **官方描述（原文）**：MCP Gateway allows easy and secure running and deployment of MCP servers. From version 0.9.3 to before version 0.43.1, the dynamic management tools mcp-add and mcp-config-set are exposed with no authorization gate, and config supplied to them is validated only against the catalog server's JSON schema — not against the values. At run time the catalog Spec.Volumes templates are expanded with that config and appended as docker -v bind mounts with no host-path allowlist, so an attacker-controlled value can mount a sensitive host path (e.g. the Docker socket) into a spawned container — yielding code execution as root on the host. This issue has been patched in version 0.43.1.

### 36. CVE-2026-76092｜docker / mcp-gateway
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T16:17:57.360)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T16:17:57.360 / 2026-12-02T21:11:35.623
- **官方描述（原文）**：MCP Gateway allows easy and secure running and deployment of MCP servers. From version 0.25.0 to before version 0.43.1, when the gateway runs in container mode, the bearer-token authentication middleware is never installed, so the HTTP MCP endpoints are served with no authentication. This issue has been patched in version 0.43.1.

### 37. CVE-2026-69179｜tastyigniter / TastyIgniter
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T15:17:28.697)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T15:17:28.697 / 2026-12-02T21:12:27.630
- **官方描述（原文）**：TastyIgniter is an open-source online ordering, table reservation, and restaurant management system. Prior to version 4.3.1, the file upload functionality from media manager somehow accepts .htaccess file. This file could be used to allow any extension to run PHP command. By doing so, it is possible to perform RCE. This issue has been patched in version 4.3.1.

### 38. CVE-2026-69178｜tastyigniter / TastyIgniter
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T15:17:28.553)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T15:17:28.553 / 2026-12-02T21:11:35.623
- **官方描述（原文）**：TastyIgniter is an open-source online ordering, table reservation, and restaurant management system. Prior to version 4.3.1, the Mail templates is vulnerable to SSTI and did not perform validation and sanitization. This issue has been patched in version 4.3.1.

### 39. CVE-2026-59417｜Spring / Spring AI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T08:17:45.660)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00576 / percentile=0.48903
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T08:17:45.660 / 2026-12-02T19:26:40.093
- **官方描述（原文）**：Applications using spring-ai-redis-semantic-cache with a SemanticCacheAdvisor shared by more than one end user are vulnerable to cross-user information disclosure and cache poisoning. Cached responses were isolated only by the hash of the system prompt, with no user, session, or tenant dimension, so all users shared a single cache pool. A cached response that contains one user's data can be served to any other user who asks a similar question. An attacker can also prime a cache entry with attacker-controlled content, which is then served to later users. Cached entries do not expire when written through the advisor. This issue is a residual isolation gap related to CVE-2026-59308, which addressed only isolation by system prompt.

### 40. CVE-2026-59414｜Spring / Spring Boot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T08:17:45.420)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00448 / percentile=0.40659
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T08:17:45.420 / 2026-12-02T19:26:40.093
- **官方描述（原文）**：Request matchers created by EndpointRequest and PathRequest may not correctly handle paths with trailing slashes. This may prevent security matching rules from having the intended effect and leave a path unintentionally unsecured.

### 41. CVE-2026-59411｜Spring / Spring Boot
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T08:17:45.067)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00448 / percentile=0.40659
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T08:17:45.067 / 2026-12-02T19:26:40.093
- **官方描述（原文）**：When a Servlet-based web application that uses Actuator is deployed to Cloud Foundry, Spring Boot's default web security is disabled. Reactive web applications or Servlet-based applications with custom security configuration are not affected.

### 42. CVE-2026-59367｜Spring / Spring LDAP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T08:17:41.130)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.4 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T08:17:41.130 / 2026-12-02T19:26:40.093
- **官方描述（原文）**：The embedded LDAP server provided by the spring-ldap-test artifact listens on every network interface of the host and accepts a fixed, publicly known administrative credential. EmbeddedLdapServer is intended as a test fixture for the machine that runs it. However, its listener is not restricted to the loopback interface, and its administrative bind credential is built into the library rather than supplied by the application. Anyone who can reach the listening port can therefore authenticate as the directory administrator. Preconditions : The application or test suite starts an EmbeddedLdapServer (directly or through Spring LDAP's test support) The host running it is reachable over the network by an untrusted party, for example a shared CI agent, a shared development network, or a container with a published port An attacker who can reach the port can read, add, modify, and delete entries in the embedded directory, and can disrupt tests that depend on its contents.

### 43. CVE-2026-59024｜Google / Android
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T21:17:19.707)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00627 / percentile=0.51439
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T21:17:19.707 / 2026-12-01T22:18:10.140
- **官方描述（原文）**：In impeg2d_dec_i_mb_params of impeg2d_i_pic.c, there is a possible out-of-bounds write due to a logic error in the code. This could lead to remote code execution with no additional execution privileges needed. User interaction is not needed for exploitation.

### 44. CVE-2026-58983｜Google / Android
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:19:10.777)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00652 / percentile=0.52569
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:19:10.777 / 2026-12-02T05:18:42.763
- **官方描述（原文）**：In isEapOnlySafeMethod of EapSessionConfig.java, there is a possible permission bypass due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### 45. CVE-2026-58982｜Google / Android
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:19:10.670)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00652 / percentile=0.52569
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:19:10.670 / 2026-12-02T05:18:42.543
- **官方描述（原文）**：In isEapOnlySafeMethod of EapSessionConfig.java, there is a possible permission bypass due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### 46. CVE-2026-58897｜Google / Android
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:19:09.357)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00652 / percentile=0.52569
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:19:09.357 / 2026-12-02T05:18:40.810
- **官方描述（原文）**：In multiple locations, there is a possible permission bypass due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### 47. CVE-2026-58896｜Google / Android
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:19:09.250)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00652 / percentile=0.52568
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:19:09.250 / 2026-12-02T05:18:40.620
- **官方描述（原文）**：In multiprecision_fast_mod_P256 of p_256_multprecision.cc, there is a possible permission bypass due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### 48. CVE-2026-58888｜Google / Android
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:19:08.820)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00614 / percentile=0.50811
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:19:08.820 / 2026-12-02T05:18:40.427
- **官方描述（原文）**：In wpa_bss_update of bss.c, there is a possible use-after-free due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### 49. CVE-2026-58831｜Google / Android
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:19:06.917)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00667 / percentile=0.53154
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:19:06.917 / 2026-12-02T05:18:38.727
- **官方描述（原文）**：In multiple locations, there is a possible use-after-free due to a logic error in the code. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### 50. CVE-2026-49929｜Google / Android
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:19:04.370)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:19:04.370 / 2026-12-02T05:18:37.050
- **官方描述（原文）**：In hostapd_process_ml_assoc_req of ieee802_11_eht.c, there is a possible out-of-bounds write due to an incorrect bounds check. This could lead to remote escalation of privilege with no additional execution privileges needed. User interaction is not needed for exploitation.

### 51. CVE-2026-18543｜Fortra / GoAnywhere MFT
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T19:18:05.880)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T19:18:05.880 / 2026-12-02T20:20:49.240
- **官方描述（原文）**：GoAnywhere MFT contains a stored cross-site scripting (XSS) vulnerability in the Recent Web User Logins dashboard gadget. An unauthenticated attacker can supply crafted input that is stored and later rendered to an administrator without proper neutralization, resulting in arbitrary JavaScript execution in the administrator's browser session.

### 52. CVE-2026-18377｜ABB / Ability™ Edgenius Gateway
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T19:17:15.833)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00609 / percentile=0.5055
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T19:17:15.833 / 2026-12-02T19:08:05.380
- **官方描述（原文）**：Authentication Bypass Using an Alternate Path or Channel vulnerability in ABB Ability™ Edgenius Gateway and ABB Ability™ Edgenius Server. This issue affects Ability™ Edgenius Gateway: through 3.2.4.1; Ability™ Edgenius Server: through 3.2.4.1.

### 53. CVE-2026-16010｜ABB / Ability™ Edgenius Gateway
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T19:17:15.393)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00398 / percentile=0.36073
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T19:17:15.393 / 2026-12-02T19:08:05.380
- **官方描述（原文）**：Improper neutralization of input during web page generation ('cross-site scripting') vulnerability in ABB Ability™ Edgenius Gateway, ABB Ability™ Edgenius Server, and ABB Ability™ APM Predict. This issue affects Ability™ Edgenius Gateway: through 3.2.4.1; Ability™ Edgenius Server: through 3.2.4.1; Ability™ APM Predict: through 25.2.1.

### 54. CVE-2026-142489｜ltworf / weborf
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T18:19:00.740)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T18:19:00.740 / 2026-12-02T18:19:00.740
- **官方描述（原文）**：Weborf before 1.8 contains a CRLF injection vulnerability in auth_check_request() in auth.c that allows unauthenticated remote attackers to bypass the external authentication provider. Attackers can embed percent-encoded CRLF sequences in the request URI to forge the client IP, method, username and password fields, gaining WebDAV write access and potentially remote code execution.

### 55. CVE-2026-142487｜joinly-ai / joinly
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T18:19:00.413)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T18:19:00.413 / 2026-12-02T20:20:48.440
- **官方描述（原文）**：Joinly 0.3.2 before 0.5.4 contains an unsafe reflection vulnerability in the MCP server that allows unauthenticated network clients to execute code via the joinly-settings HTTP header. Attackers can supply dotted module.class paths such as subprocess.Popen with chosen *_args, which _resolve() imports and instantiates to run commands on the host.

### 56. CVE-2026-142327｜ArtalkJS / Artalk
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:18:03.867)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:18:03.867 / 2026-12-02T17:18:03.867
- **官方描述（原文）**：Artalk through 2.10.1 contains an authentication bypass vulnerability that allows remote attackers to take over administrator accounts by social login with unverified emails. Attackers can register a provider account with the administrator's email, sign in via OAuth callback, then call /api/v2/auth/merge to inherit administrator rights.

### 57. CVE-2026-142319｜kyantech / Palmr
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:18:02.593)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:18:02.593 / 2026-12-02T20:20:44.877
- **官方描述（原文）**：Palmr through 3.3.2-beta contains a missing authentication vulnerability in the adminPreValidation hook that allows unauthenticated attackers to manage auth providers when one user exists. Attackers can create an OIDC provider with attacker-controlled endpoints returning the administrator's email to obtain an admin session and access stored files and settings.

### 58. CVE-2026-142254｜LimeSurvey / LimeSurvey
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:52.033)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:52.033 / 2026-12-02T17:17:52.180
- **官方描述（原文）**：LimeSurvey through 7.12.1+261125 contains an improper expiration check in Authentication::newPassword() that allows unauthenticated attackers to reuse expired password reset or invitation keys. Attackers holding an old unused key from a reset or invitation email can submit it during recurring monthly windows when DateTime::diff ignores months and years, setting a new password to take over the account.

### 59. CVE-2026-142245｜getkin / kin-openapi
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:48.740)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:48.740 / 2026-12-02T17:17:48.877
- **官方描述（原文）**：kin-openapi through 0.153.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to skip security requirements by sending percent-encoded request paths, due to an incomplete fix for CVE-2026-100351. Attackers can use encoded separators via Servers.MatchURL, requests through Validator.Middleware, or other encoded characters so validation matches a public operation while the router serves a protected handler without calling AuthenticationFunc.

### 60. CVE-2026-142243｜ncarlier / webhookd
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:48.433)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:48.433 / 2026-12-02T17:17:48.433
- **官方描述（原文）**：Ncarlier webhookd from 1.21.0 before 1.22.1 contains a path traversal vulnerability in ResolveScript() that allows remote attackers to execute programs outside the hook scripts directory by bypassing a strings.HasPrefix containment check. Attackers who satisfy configured hook authentication can send an encoded ../ path targeting a sibling directory sharing the scripts prefix, running executables with the request body as input as the webhookd user.

### 61. CVE-2026-142239｜simplesamlphp / saml2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:47.700)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:47.700 / 2026-12-02T17:17:47.700
- **官方描述（原文）**：SimpleSAMLphp SAML2 library before 5.0.14, 6.1.11, 6.2.9, 6.3.5, and 7.0.0-rc6 contains a signature verification bypass in HTTPRedirect::receive(), which checks signatures against a public test key. Remote unauthenticated attackers can sign SAMLRequest or SAMLResponse query strings with the publicly distributed private key to forge LogoutRequests or AuthnRequests attributed to trusted peers.

### 62. CVE-2026-142155｜codeigniter4 / CodeIgniter4
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T15:17:26.527)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T15:17:26.527 / 2026-12-02T16:17:54.713
- **官方描述（原文）**：CodeIgniter4 before 4.7.5 has an upload validation bypass: the is_image and mime_in rules accept filenames whose trailing dots conceal a PHP extension, and these rules and ext_in accept a PHP extension before the final image extension. Attackers can upload such files to achieve remote code execution when applications keep client-supplied filenames in a web directory that executes PHP.

### 63. CVE-2026-142150｜codeigniter4 / CodeIgniter4
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T15:17:25.760)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T15:17:25.760 / 2026-12-02T15:17:25.760
- **官方描述（原文）**：CodeIgniter4 before 4.7.6 contains an SQL injection vulnerability in Query::matchNamedBinds(), which substitutes named :name: bind placeholders across the entire SQL text, including values already escaped into string literals. Remote attackers who can inject a :name: placeholder into a subquery, union, escaped where()/having() string, deleteBatch() condition, or $db->query() fragment while controlling that bind's value can break out of the literal and execute arbitrary SQL.

### 64. CVE-2026-142041｜WatchGuard / Endpoint Security
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:35.707)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:35.707 / 2026-12-02T19:13:40.977
- **官方描述（原文）**：A stack-based out-of-bounds write vulnerability in WatchGuard Endpoint Security's malware scanning engine allows a remote, unauthenticated attacker to cause a denial of service by submitting a specially crafted signature file that is processed during content scanning.

### 65. CVE-2026-142005｜Wren Security / Wren:AM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T11:17:37.843)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T11:17:37.843 / 2026-12-02T16:17:52.320
- **官方描述（原文）**：Wren:AM up to and including 15.3.0 deserializes the jato.clientSession request parameter of the legacy JATO user interface without restricting the classes that may be deserialized. The parameter is processed whenever a legacy JATO page renders a form, including the legacy password reset pages under /ui/, which are reachable without authentication. An unauthenticated remote attacker can make the server deserialize arbitrary Java objects, which, depending on the classes available on the server's classpath, can lead to remote code execution. The issue is fixed in 15.3.1.

### 66. CVE-2026-141591｜zcaceres / mcp-fetch-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T02:17:42.013)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00497 / percentile=0.4421
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T02:17:42.013 / 2026-12-02T14:17:14.877
- **官方描述（原文）**：mcp-fetch-server 1.1.0 before 1.2.0 contains a server-side request forgery vulnerability in validateUrl and validateResolvedIp that fails to block IPv4-mapped IPv6 addresses. Attackers controlling URLs passed to fetch tools can use hex-form IPv6 literals, trailing-dot localhost, or *.localhost names to reach loopback services, internal hosts, and cloud metadata endpoints.

### 67. CVE-2026-141471｜cesanta / mongoose
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T21:17:11.010)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.00343 / percentile=0.2977
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T21:17:11.010 / 2026-12-01T21:17:11.130
- **官方描述（原文）**：Mongoose is an embedded web server and network library. From 7.17 until 7.24, Mongoose's MG_TLS_BUILTIN client in src/tls_builtin.c can accept an attacker-controlled server certificate chain when configured with a single DER CA certificate and processing a peer-provided chain, because mg_tls_verify_cert_signature() can return a negative issuer-key parsing result that callers negate as though verification succeeded. A crafted issuer with the trusted CA subject and public-key bytes but an unparseable RSA encoding can pair with an attacker-self-signed leaf that is not signed by the trusted CA, allowing a redirected client connection to complete a TLS 1.3 handshake and exchange application data without the trusted CA private key. This issue is fixed in 7.24.

### 68. CVE-2026-141353｜National Aeronautics and Space Administration (NASA) / Trick Simulation Environment
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T21:18:08.280)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T21:18:08.280 / 2026-12-02T21:18:08.280
- **官方描述（原文）**：NASA Trick Simulation Environment prior to version 25.1.0 enables the "variable server" function by default with no authentication or IP allowlisting. A remote, unauthenticated attacker who can secure a connection to a simulation with variable server enabled can execute arbitrary python commands on the simulation host as the user that started the simulation.

### 69. CVE-2026-140083｜Canonical / pylxd
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T21:17:08.810)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.00222 / percentile=0.13611
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T21:17:08.810 / 2026-12-01T21:17:08.810
- **官方描述（原文）**：Improper certificate validation in HTTPS session creation in Canonical pylxd before 2.4.3 allows an active network attacker to impersonate the LXD endpoint and read and alter API requests and responses, including credentials, secrets, and instance data, via man-in-the-middle interception of HTTPS traffic whose server certificate verification is disabled by default.

### 70. CVE-2026-139938｜Facebook / HHVM
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T22:17:58.550)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.004 / percentile=0.36341
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T22:17:58.550 / 2026-12-02T16:17:50.270
- **官方描述（原文）**：In HHVM prior to 69cfc9f046a3ac4720e9790686c5cc6adc04a3d9, SplDoublyLinkedList implemented Serializable and provided a custom unserialize method which would recursively unserialize and then iterate over provided data. That pattern potentially allowed an attacker with the ability to craft an input to unserialize to achieve code execution in the context of the running application, depending on the available classes / functions in the environment.

### 71. CVE-2026-138723｜WatchGuard / Endpoint Security
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:28.427)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:28.427 / 2026-12-02T19:13:40.977
- **官方描述（原文）**：An improper initialization vulnerability in WatchGuard Endpoint Security's policy translation component allows an attacker able to submit a policy for translation to corrupt the string values (such as group names, hostnames, URLs, or match patterns) of a subsequently compiled policy belonging to another translation request. Because the affected process retains leftover state from a prior translation that failed partway through, a later, unrelated translation can silently inherit stale data, resulting in a compiled policy whose contents do not match what was submitted, with no error or warning raised.

### 72. CVE-2026-138722｜WatchGuard / Endpoint Security
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:28.253)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:28.253 / 2026-12-02T19:13:40.977
- **官方描述（原文）**：An improper error handling vulnerability in WatchGuard Endpoint Security's rule translation component allows an attacker who can supply malformed rule or policy content to cause the scanner to suppress a fatal parsing error and continue execution in an undefined buffer state. This can result in out-of-bounds memory access, process crashes, or silently corrupted rule translations.

### 73. CVE-2026-138721｜WatchGuard / Endpoint Security
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:28.007)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:28.007 / 2026-12-02T19:13:40.977
- **官方描述（原文）**：A use-after-free vulnerability exists in WatchGuard Endpoint Security's rules translation component, where a cached reference to the current output expression is used after the object it points to has already been released. A remote, unauthenticated attacker able to supply or influence rule content processed by the translator could trigger an invalid memory access, resulting in a crash or potential further memory corruption.

### 74. CVE-2026-138720｜WatchGuard / Endpoint Security
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:27.840)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:27.840 / 2026-12-02T19:13:40.977
- **官方描述（原文）**：An integer overflow vulnerability in WatchGuard Endpoint Security's kernel-mode UNC path conversion allows an attacker to trigger a kernel memory pool overflow by supplying a specially crafted UNC-format path whose length approaches the maximum allowed value, potentially resulting in a system crash or arbitrary code execution. A related failure to validate the result of an internal buffer resize operation can allow processing to continue with a corrupted buffer even when memory allocation fails.

### 75. CVE-2026-138718｜WatchGuard / Endpoint Security
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:27.530)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:27.530 / 2026-12-02T19:13:40.977
- **官方描述（原文）**：A stack-based buffer overflow vulnerability in the POP3 proxy inspection driver in WatchGuard Endpoint Security allows a remote attacker able to influence a monitored POP3 session to corrupt kernel worker-thread stack memory by sending a POP3 TOP command with overly long arguments. Successful exploitation could crash the system or potentially lead to arbitrary code execution in kernel mode.

### 76. CVE-2026-138717｜WatchGuard / Endpoint Security
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:27.380)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:27.380 / 2026-12-02T19:13:40.977
- **官方描述（原文）**：A stack-based buffer overflow vulnerability in WatchGuard Endpoint Security's POP3 traffic inspection allows a remote, unauthenticated attacker controlling the POP3 server side of a monitored session to corrupt kernel memory by returning an oversized status response, potentially leading to kernel-mode code execution or a system crash.

### 77. CVE-2026-138716｜WatchGuard / Endpoint Security
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:27.237)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 10.0 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:27.237 / 2026-12-02T19:13:40.977
- **官方描述（原文）**：A stack-based buffer overflow vulnerability in the POP3 protocol parser used by WatchGuard Endpoint Security allows a remote, unauthenticated attacker to execute arbitrary code or crash the kernel driver by sending a specially crafted POP3 RETR command. Related unbounded-read and null-pointer dereference conditions in the same parsing routine can also be triggered by malformed POP3 commands, resulting in denial of service.

### 78. CVE-2026-138715｜WatchGuard / Endpoint Security
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:27.003)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:27.003 / 2026-12-02T19:13:40.977
- **官方描述（原文）**：A use-after-free vulnerability in WatchGuard Endpoint Security's POP3 traffic parser allows a remote, unauthenticated attacker to corrupt kernel memory and potentially execute arbitrary code by sending a POP3 command over a monitored connection and immediately closing it, causing the session object to be freed while a parsing worker thread still holds and uses a reference to it.

### 79. CVE-2026-138114｜Devolutions / Server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T21:18:06.900)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T21:18:06.900 / 2026-12-02T21:18:07.053
- **官方描述（原文）**：Improper authentication in the login feature in Devolutions Server 2026.3.15.0 and earlier allows an unauthenticated attacker to log in as a domain user via an invalid password.

### 80. CVE-2026-137330｜vBulletin / vBulletin
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:25.510)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:25.510 / 2026-12-02T17:17:25.640
- **官方描述（原文）**：vBulletin before 6.2.2 Patch Level 1, 6.2.3 Patch Level 1 and 6.2.4 Patch Level 1 contains a PHP object injection vulnerability in BBCode attachment settings parsed via the contententry_editor render endpoint. Unauthenticated attackers can send an [ATTACH=CONFIG] tag with a serialized object chain passed to unserialize() to call arbitrary PHP functions and execute operating system commands.

### 81. CVE-2026-137296｜Hewlett Packard Enterprise (HPE) / Central On-Premises (COP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:51.590)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.0 (CRITICAL)
- **EPSS**：0.00666 / percentile=0.53114
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:51.590 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：An authentication bypass vulnerability exists in the API of HPE Networking Central On-Premises (COP). Successful exploitation could allow an unauthenticated remote attacker to gain unauthorized access to the affected system.

### 82. CVE-2026-137295｜Hewlett Packard Enterprise (HPE) / Central On-Premises (COP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:51.450)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00678 / percentile=0.53624
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:51.450 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：Broken authentication controls in the affected interface of HPE Networking Central On-Premises (COP) could allow an unauthenticated remote attacker to gain unauthorized access to the affected system, impacting both confidentiality and integrity. Successful exploitation could allow an attacker to modify the configuration of managed devices.

### 83. CVE-2026-137294｜Hewlett Packard Enterprise (HPE) / Central On-Premises (COP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:51.320)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.00624 / percentile=0.51293
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:51.320 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：Hard-coded credentials exist in On-Premises deployments of HPE Networking Central On-Premises (COP). Successful exploitation could allow an unauthenticated remote attacker to gain unauthorized access to the affected system.

### 84. CVE-2026-137293｜Hewlett Packard Enterprise (HPE) / Central On-Premises (COP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:51.200)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.00593 / percentile=0.49734
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:51.200 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：An authentication bypass vulnerability exists in the API of HPE Networking Central On-Premises (COP). Successful exploitation could allow an unauthenticated remote attacker to send arbitrary email messages on behalf of the affected system.

### 85. CVE-2026-137292｜Hewlett Packard Enterprise (HPE) / Central On-Premises (COP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:51.083)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.00541 / percentile=0.46917
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:51.083 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：A cross-site request forgery (CSRF) vulnerability in the web-based management interface of HPE Networking Central On-Premises (COP) could allow an unauthenticated remote attacker to perform actions on behalf of an authenticated user, when certain preconditions are met.

### 86. CVE-2026-137291｜Hewlett Packard Enterprise (HPE) / Central On-Premises (COP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:50.963)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.3 (CRITICAL)
- **EPSS**：0.00593 / percentile=0.49734
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:50.963 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：An authentication bypass in the API of HPE Networking Central On-Premises (COP) allows an unauthenticated remote attacker to circumvent existing authentication controls. Successful exploitation could allow an attacker to gain unauthorized read-write access to the sensitive system information.

### 87. CVE-2026-137290｜Hewlett Packard Enterprise (HPE) / Central On-Premises (COP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:50.813)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.6 (CRITICAL)
- **EPSS**：0.00548 / percentile=0.47333
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:50.813 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：A server-side request forgery (SSRF) vulnerability exists in the API of HPE Networking Central On-Premises (COP). Successful exploitation could allow a remote attacker authenticated with low privileges to obtain and/or modify sensitive information from the affected system.

### 88. CVE-2026-137289｜Hewlett Packard Enterprise (HPE) / Central On-Premises (COP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:50.620)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：0.00659 / percentile=0.52854
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:50.620 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：Insecure deserialization vulnerabilities in an API endpoint of HPE Networking Central On-Premises (COP) allow an unauthenticated attacker to circumvent existing authentication controls. Successful exploitation of these vulnerabilities could allow an attacker to gain unauthorized access to sensitive information and resources on the affected system and adjacent hosts.

### 89. CVE-2026-137288｜Hewlett Packard Enterprise (HPE) / Central On-Premises (COP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:50.490)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.01077 / percentile=0.66057
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:50.490 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：Command injection vulnerabilities exist in the affected components of HPE Networking Central On-Premises (COP). Successful exploitation could allow a low-privilege authenticated attacker with network access to gain unauthorized access to an internal service, allowing them to view and modify the information it handles, and to disrupt the affected service.

### 90. CVE-2026-137287｜Hewlett Packard Enterprise (HPE) / Central On-Premises (COP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:50.377)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.9 (CRITICAL)
- **EPSS**：0.00636 / percentile=0.51841
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:50.377 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：A privilege escalation vulnerability exists in the API layer of HPE Networking Central On-Premises (COP). Successful exploitation could allow a low-privileged authenticated remote attacker to gain administrative access to the affected system.

### 91. CVE-2026-137286｜Hewlett Packard Enterprise (HPE) / Central On-Premises (COP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:50.263)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.00624 / percentile=0.51293
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:50.263 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：A vulnerability exists due to the use of hard-coded credentials in HPE Networking Central On-Premises (COP). Successful exploitation could allow an unauthenticated remote attacker to obtain and/or modify sensitive information from the affected system.

### 92. CVE-2026-137285｜Hewlett Packard Enterprise (HPE) / Central On-Premises (COP)
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:50.147)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 10.0 (CRITICAL)
- **EPSS**：0.00607 / percentile=0.50438
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:50.147 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：Hard-coded credentials in HPE Networking Central On-Premises (COP) could allow an unauthenticated attacker with network access to log in to the appliance over SSH. Successful exploitation could allow an attacker to gain full administrative control of the affected appliance.

### 93. CVE-2026-136936｜WebPros / SolusVM 2 WHMCS module
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T19:17:11.340)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.2 (CRITICAL)
- **EPSS**：0.00458 / percentile=0.41451
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T19:17:11.340 / 2026-12-01T19:17:11.340
- **官方描述（原文）**：Unverified ownership in WebPros SolusVM 2 WHMCS module before 1.0.75 allows WHMCS clients to take over SolusVM 2 accounts via an email address change.

### 94. CVE-2026-136666｜Wireless Tsukamoto CO., LTD. / WTW-NEKO
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T08:17:38.450)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.0056 / percentile=0.4799
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T08:17:38.450 / 2026-12-02T19:31:57.173
- **官方描述（原文）**：WTW-NEKO provided by Wireless Tsukamoto CO., LTD. uses hard-coded credentials, which may allow an attacker to obtain administrative privileges on the affected product.

### 95. CVE-2026-136043｜ShopApper / Mobile App for WooCommerce
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T13:17:13.330)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T13:17:13.330 / 2026-12-02T17:17:23.853
- **官方描述（原文）**：Incorrect Privilege Assignment vulnerability in ShopApper Mobile App for WooCommerce mobile-app-for-woocommerce allows Privilege Escalation.This issue affects Mobile App for WooCommerce: from n/a through 0.5.1.

### 96. CVE-2026-133347｜Joomla! Project / Joomla! CMS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T17:17:26.997)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.4 (CRITICAL)
- **EPSS**：0.00707 / percentile=0.54694
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T17:17:26.997 / 2026-12-02T20:28:32.320
- **官方描述（原文）**：Joomla! Core - [20261201] - Core - PHP object injection through file cache guard handling in Joomla 1.5.0-5.4.11, 6.0.0-6.2.1 - The file cache storage removed every occurrence of its protection header from cached data instead of only the leading one, leading to PHP object injection vectors.

### 97. CVE-2026-132092｜djangoproject / Django
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T14:17:12.123)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T14:17:12.123 / 2026-12-02T14:17:12.230
- **官方描述（原文）**：An issue was discovered in Django 6.1 before 6.1.4, 6.0 before 6.0.11, and 5.2 before 5.2.20. The `range` and `in` lookups are subject to SQL injection in a query involving aliases or key transforms containing percent signs. Earlier, unsupported Django series (such as 5.1.x, 5.0.x, and 4.2.x) were not evaluated and may also be affected. Django would like to thank Cristian Panaro for reporting this issue.

### 98. CVE-2026-131965｜Unknown / ActivityPub
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T06:17:25.700)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T06:17:25.700 / 2026-12-02T19:15:20.577
- **官方描述（原文）**：The ActivityPub WordPress plugin before 9.4.4 does not properly validate the remote media it caches when displaying comments, allowing unauthenticated users to get PHP files stored in the uploads directory, which could lead to RCE on servers executing PHP files from there.

### 99. CVE-2026-128050｜Nextgen Healthcare / Mirth Connect
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T20:18:08.283)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.3 (CRITICAL)
- **EPSS**：0.00858 / percentile=0.59578
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T20:18:08.283 / 2026-12-02T20:31:05.993
- **官方描述（原文）**：If a new instance of Mirth Connect, Open Integration Engine, or BridgeLink is installed but remains default admin password is not changed and its API port is left exposed on the network, and the Role Based Access Control extension (Mirth Connect only) is not installed or configured to limit API privileges. A potential attacker could login to that server with the default admin credentials and create channels that execute arbitrary scripts that will run on that local machine.

### 100. CVE-2026-126756｜webilia / Listdom: AI-powered Business Directory with Classifieds Ads Listings
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T12:17:18.453)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T12:17:18.453 / 2026-12-02T16:17:42.677
- **官方描述（原文）**：The Listdom: AI-powered Business Directory with Classifieds Ads Listings plugin for WordPress is vulnerable to Deserialization of Untrusted Data in all versions up to, and including, 6.4.0 via the `args[atts][lsd_display][<skin>][style]` parameter of the unauthenticated `lsd_ajax_search` AJAX handler. The vulnerability exists because the handler accepts an attacker-controlled numeric style value without a capability check, casts it to a post ID, loads the corresponding `WP_Post`, and passes its `post_content` to `maybe_unserialize()` inside `LSD_Skins::contains_map_link()` with no `allowed_classes` restriction. This makes it possible for unauthenticated attackers to achieve remote code execution by chaining four steps: injecting a `role` attribute via an unescaped `REQUEST_URI` interpolation in `templates/dashboard/auth.php` to obtain a plugin-signed role signature, self-registering a Publisher account using the nopriv-exposed `lsd_register` handler, uploading a polyglot JPEG containing embedded PHP as a listing image and storing a serialized gadget chain verbatim in `post_content`, then triggering deserialization via the search handler to cause the `Illuminate\View\View` gadget chain to invoke `PhpEngine::evaluatePath()` and `include` the uploaded JPEG, executing arbitrary PHP code on the server. Exploitation requires that an administrator has published a page containing the `[listdom-dashboard]` shortcode (the default setup step Listdom instructs operators to perform during installation) and that guest registration and profile image upload have not been disabled, both of which are enabled by default.

### 101. CVE-2026-119231｜pikocode / 3D Print Pricing Calculator FREE
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T10:17:12.220)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.1 (CRITICAL)
- **EPSS**：0.01089 / percentile=0.66352
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T10:17:12.220 / 2026-12-02T16:17:41.847
- **官方描述（原文）**：The 3D Print Pricing Calculator plugin for WordPress is vulnerable to limited file deletion due to insufficient file path validation in the ppc3d_handle_file_upload function in all versions up to, and including, 1.4.8.9. This makes it possible for unauthenticated attackers to delete arbitrary files in the wp_upload_dir on the server. The required nonce is emitted to unauthenticated front-end visitors via wp_localize_script, making it trivially obtainable; deletion is constrained to the current wp_upload_dir() year/month path by sanitize_file_name(), but an attacker need only know or guess the basename of a file present in that directory.

### 102. CVE-2026-118856｜Semtech / AirLink OS
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T23:17:38.810)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.1 (CRITICAL)
- **EPSS**：0.00251 / percentile=0.17576
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T23:17:38.810 / 2026-12-01T23:17:38.810
- **官方描述（原文）**：Semtech AOS trusts root certificates that chain to eight eMudhra intermediate certificate authority (CA) certificates whose private keys were generated with insufficient entropy and are publicly recoverable. An attacker able to intercept or redirect the router’s network traffic could impersonate servers used for software updates, telemetry, downloads, and container registry pulls, and interfere with those connections; on routers in AMM mode, the attacker could also access the router’s configuration. Software update packages are signed independently of the TLS connection, so an attacker impersonating an update server could block updates but could not install malicious software. Exploitation requires an adversary in the middle network position. The issue is fixed in AirLink OS 6.2.0 and backported to 6.1.0.39, which removes the root from the AMM CA bundle.

### 103. CVE-2026-113880｜illumos / illumos-gate
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T21:16:52.620)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 9.5 (CRITICAL)
- **EPSS**：0.01226 / percentile=0.69716
- **CISA KEV**：listed=false
- **Exploitation status**：status=none / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T21:16:52.620 / 2026-12-02T20:28:32.320
- **官方描述（原文）**：An out-of-bounds write in the illumos NFS server allows a remote attacker to corrupt kernel memory. xdr_inline_decode_nfs_fh3() in usr/src/uts/common/fs/nfs/nfs3_xdr.c checks the lengths of the two variable-length fields of an NFSv3 file handle against the total size of the handle. It does not check them against the 26-byte (NFS_FH3MAXDATA) arrays that they are copied into, so a crafted file handle overflows the decoded handle by up to 16 bytes. The arguments of requests such as LOOKUP are a file handle followed by a name. For these requests, the overflow overwrites the pointer to the buffer that receives the name. The name supplied in the same request is then copied to an address chosen by the attacker. Arguments are decoded before the request is authenticated or matched against an export. A remote, unauthenticated attacker who can send requests to the NFS server can therefore write chosen data to a chosen kernel address. This may lead to arbitrary code execution in the kernel. Where the NFS server runs in a non-global zone, the impact extends beyond that zone to the entire system. The NFSv4 file handle decoder, xdr_inline_decode_nfs_fh4(), lacks the same check. NFSv4 is much less affected, because its file handle is allocated separately and the overflow can only corrupt nearby kernel heap memory. The flaw has existed since 2006 (illumos-gate commit 27242a7c), and affects any illumos distribution prior to illumos-gate commit c440d1a5.

### 104. CVE-2026-104695｜3K Yazılım ve Bilişim Sistemleri / Smart Mite Web Konsol
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T14:17:09.957)
- **Risk**：WATCH / score 28；reasons：CVSS_CRITICAL(+20)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 9.8 (CRITICAL)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=unconfirmed / source=未確認
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T14:17:09.957 / 2026-12-02T18:14:30.573
- **官方描述（原文）**：Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in 3K Yazılım ve Bilişim Sistemleri Smart Mite Web Konsol allows SQL Injection. This issue affects Smart Mite Web Konsol: before v1.1.0.

### 105. CVE-2026-76895｜ondata / ckan-mcp-server
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T18:19:05.540)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.9 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T18:19:05.540 / 2026-12-02T21:18:17.307
- **官方描述（原文）**：CKAN MCP Server is a tool for querying CKAN open data portals. Prior to version 0.4.109, tool output is assembled from portal-controlled fields without any output-encoding step. ckan_package_show and the sibling renderers insert dataset title, notes, resource name/description/url and group titles verbatim into the result returned to the MCP client. These fields are free text controlled by whoever published the dataset, and server_url may point at any portal, including one the attacker operates. A single missing control — neutralization of untrusted content at the rendering boundary — lets an attacker fully determine the content of a tool result. This issue has been patched in version 0.4.109.

### 106. CVE-2026-69177｜tastyigniter / TastyIgniter
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T15:17:28.407)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.8 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T15:17:28.407 / 2026-12-02T21:12:27.630
- **官方描述（原文）**：TastyIgniter is an open-source online ordering, table reservation, and restaurant management system. Prior to version 4.3.1, it is possible to upload SVG files that contains XSS. This issue has been patched in version 4.3.1.

### 107. CVE-2026-58267｜shellhub-io / shellhub
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T16:17:54.967)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T16:17:54.967 / 2026-12-02T17:18:05.980
- **官方描述（原文）**：ShellHub is an SSH gateway. Prior to version 0.26.0-rc.1, UpdateNamespaceMember in api/services/member.go checks whether the caller has authority over the requested new role but never checks whether the caller has authority over the target member's current role. A namespace administrator can demote the namespace owner to observer with one authenticated PATCH request. The demotion cannot be reversed through the API: HasAuthority(RoleOwner) returns false unconditionally for all roles, including administrator. Restoring the owner role requires direct database access. This issue has been patched in version 0.26.0-rc.1.

### 108. CVE-2026-142138｜codeigniter4 / CodeIgniter4
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T15:17:25.580)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T15:17:25.580 / 2026-12-02T15:17:25.580
- **官方描述（原文）**：CodeIgniter4 through 4.7.6 contains a cross-site scripting vulnerability in parse_form_attributes() and related form helpers that escape only the value key. Attackers who influence values passed to form_input(), form_label(), form_dropdown() or form_datalist() can inject a double quote and event handlers to execute script in victims' browsers.

### 109. CVE-2026-142093｜aureuserp / aureuserp
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T13:17:14.780)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 5.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T13:17:14.780 / 2026-12-02T13:17:14.780
- **官方描述（原文）**：Aureus ERP through 1.8.0 contains an authorization bypass vulnerability in the products REST API that allows authenticated users to write products into companies they do not belong to. Attackers with product create or update permissions can submit a foreign company_id to the product or variant endpoints to insert or reassign records, breaking multi-company data segregation.

### 110. CVE-2026-142069｜FOGProject / fogproject
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T12:17:23.847)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.4 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T12:17:23.847 / 2026-12-02T18:06:49.407
- **官方描述（原文）**：FOG Project before 1.5.10.1870 and 1.6.0-alpha.980 before 1.6.0-beta.2356 contains a stored cross-site scripting vulnerability in the Hosts and Users report that renders the usertracking username without output encoding after usertrack.class.php stores it unescaped from the request. Attackers who can submit user tracking events for a managed host, using that host's MAC address and token, can inject a script payload in the user parameter that executes in the browser of a FOG user who opens the report.

### 111. CVE-2026-142066｜FOGProject / fogproject
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T12:17:23.420)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 6.5 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T12:17:23.420 / 2026-12-02T18:06:49.407
- **官方描述（原文）**：FOG Project 1.6.0-alpha.1385 before 1.6.0-beta.2726 contains an information disclosure vulnerability in BootMenu::generateIpxeItems() in bootmenu.class.php, which serializes host and inventory records into iPXE variables using a denylist that omits pub_key, sec_tok, and productKey. Unauthenticated attackers who know a registered host's MAC address can request service/ipxe/boot.php to obtain the host's AES-256 session key, its client authentication token, and its decrypted Windows product key, allowing them to decrypt that host's FOG Client traffic and impersonate it.

### 112. CVE-2026-141557｜davidjurgens / potato
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T21:18:11.457)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 4.3 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T21:18:11.457 / 2026-12-02T21:18:11.457
- **官方描述（原文）**：Potato is a portable annotation tool. From 2.4.0 until 2.14.1, deployments using the web_agent_trace or web_agent_recorder display type expose /api/web_agent/proxy/<url> to a logged-in annotator or a holder of a proxy token. In potato/web_proxy.py, _validate_url passes urlparse(url).hostname to _is_private_ip, which uses getaddrinfo once and allows a socket.gaierror lookup failure. The proxy follows redirects without checking the destination, allowing a public URL to redirect to a private or loopback service. A URL containing a backslash in its authority can also be interpreted differently by the validator and the HTTP client, causing a connection to an internal address after the failed hostname lookup is allowed. An annotator can read the internal response, and open enrollment with local registration can make an annotator account available to anyone who can reach the deployment. This issue is fixed in version 2.14.1.

### 113. CVE-2026-141546｜oaslananka / kicad-mcp-pro
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T19:18:01.403)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.0 (MEDIUM)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T19:18:01.403 / 2026-12-02T21:18:10.760
- **官方描述（原文）**：KiCad MCP Pro is an MCP server connecting AI agents to KiCad schematic and PCB workflows. Prior to 4.20.1, variant_export_bom, variant_export_schematic, and variant_export_manufacturing_package in src/kicad_mcp/tools/variants.py join unvalidated variant or output_name values to the output directory after the workspace check. A caller able to invoke these tools can use traversal or an absolute path to create directories or write and overwrite files outside KICAD_MCP_WORKSPACE_ROOT. Exploitation requires an active project and a schematic-capable profile; the tools are not in the default profile. No confidentiality impact is claimed. This issue is fixed in version 4.20.1.

### 114. CVE-2026-141469｜NaturalIntelligence / fast-xml-parser
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T21:17:10.530)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 5.3 (MEDIUM)
- **EPSS**：0.00912 / percentile=0.61117
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T21:17:10.530 / 2026-12-01T21:17:10.790
- **官方描述（原文）**：fast-xml-parser allows users to process XML from JS object without C/C++ based libraries or callbacks. Prior to version 5.12.1, scanAttributeTokens in src/validator.js resets its cursor to one position after the token start when a leading-whitespace run ends in a stray equals sign. Each loop iteration rescans most of the remaining whitespace, producing quadratic processing time for attacker-controlled XML. The default path is reachable through XMLValidator.validate(xml) and through new XMLParser().parse(xml, true) when validation is enabled, allowing a document of a few hundred kilobytes to block the Node.js event loop for tens of seconds and deny service. This issue affects availability only. This issue is fixed in version 5.12.1.

### 115. CVE-2026-140237｜isaacs / node-tar
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T18:17:27.360)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 6.9 (MEDIUM)
- **EPSS**：0.00332 / percentile=0.28397
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T18:17:27.360 / 2026-12-01T20:19:00.883
- **官方描述（原文）**：node-tar is a tar archive manipulation library for Node.js. From 7.0.0 until 8.0.0, readEntry: pending PAX size reapplication permits metadata-body file smuggling after the 7.5.16 fix. Applications that inspect attacker-controlled tar archives with a parser that correctly consumes the second PAX metadata body, then extract them with node-tar, can be affected. A member absent from the inspected member set is treated by node-tar as a real entry and can create or truncate a file inside the configured extraction directory. This can bypass archive member allowlists, malware scanning, or policy checks when the inspection and extraction layers use different tar implementations. This issue is fixed in version 8.0.0.

### 116. CVE-2026-115220｜Red Hat / Red Hat Enterprise Linux 9
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T07:17:16.970)
- **Risk**：WATCH / score 22；reasons：POC_AVAILABLE(+10)、CVSS_MEDIUM(+4)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 4.7 (MEDIUM)
- **EPSS**：0.00253 / percentile=0.17937
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T07:17:16.970 / 2026-12-02T20:19:42.137
- **官方描述（原文）**：A flaw was found in insights-core. This vulnerability allows information disclosure when the collection process improperly follows symbolic links in temporary directories. A local attacker with write access to the report upload directory can create a symbolic link pointing to sensitive system files. When a higher-privileged collection routine executes, the contents of the targeted file are copied into the collection archive, exposing restricted data.

### 117. CVE-2026-66023｜glpi-project / GLPI
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T19:17:16.400)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.3 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T19:17:16.400 / 2026-12-01T20:19:13.033
- **官方描述（原文）**：GLPI 11.0.0 through 12.0.2 contains an authorization bypass vulnerability in form destination entity resolution that allows authenticated users with access to a form to create tickets in entities outside their scope. When a form's ticket destination takes its entity from an answer, EntityFieldStrategy returns the entity ID supplied in the Entity item answer and EntityField only checks that the entity exists, without verifying that the submitter has access to it, before the ticket is created under Session::callAsSystem(). Attackers can submit the form with an arbitrary entity ID to place tickets in any entity, triggering that entity's notifications, SLAs and automation rules.

### 118. CVE-2026-142099｜FreeRDP / FreeRDP
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T13:17:15.537)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T13:17:15.537 / 2026-12-02T13:17:15.703
- **官方描述（原文）**：FreeRDP before 3.34.0 contains a use-after-free vulnerability in the Windows RDPDR drive hotplug worker in rdpdr_main.c that occurs during channel teardown. When a session disconnects while the hotplug thread is still starting, drive_hotplug_thread_func() writes the window handle into the freed rdpdrPlugin structure, causing heap corruption or client crashes.

### 119. CVE-2026-142025｜n8n-io / n8n
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T19:18:01.910)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 2.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T19:18:01.910 / 2026-12-02T21:18:11.767
- **官方描述（原文）**：A flaw has been found in n8n-io n8n up to 2.50.5. Impacted is the function publish of the file packages/cli/src/workflows/publication/workflow-publication-applier.ts of the component Webhook. Executing a manipulation can lead to time-of-check time-of-use. The attack may be launched remotely. The exploit has been published and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 120. CVE-2026-142012｜未確認 / OpenCart
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:34.430)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:34.430 / 2026-12-02T21:18:11.623
- **官方描述（原文）**：A vulnerability was determined in OpenCart up to 4.1.0.4. Affected is an unknown function of the file admin/view/template/design/translation_form.twig of the component Admin Language Editor. Executing a manipulation of the argument route can lead to cross site scripting. The attack may be performed from remote. The exploit has been publicly disclosed and may be utilized. The vendor was contacted early about this disclosure but did not respond in any way.

### 121. CVE-2026-142010｜未確認 / OpenCart
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T17:17:34.030)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v4.0 1.9 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T17:17:34.030 / 2026-12-02T20:20:40.760
- **官方描述（原文）**：A vulnerability has been found in OpenCart up to 4.1.0.4. This affects the function index of the file catalog/controller/product/product.php of the component Product Handler. Such manipulation leads to cross site scripting. The attack can be executed remotely. The exploit has been disclosed to the public and may be used. The vendor was contacted early about this disclosure but did not respond in any way.

### 122. CVE-2026-141554｜ag2ai / ag2
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-02T20:20:40.163)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 3.1 (LOW)
- **EPSS**：未確認
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-02T20:20:40.163 / 2026-12-02T21:18:10.940
- **官方描述（原文）**：AG2 is an open-source AgentOS. From 0.13.3 until 1.3.4, SandboxShellTool configured with readonly=True and ignore can return ignored files when an allowed recursive grep, egrep, fgrep, or diff opens files inside a directory, including the implicit current directory. ShellAdapter._filter() in ag2/tools/sandbox/adapter/shell.py calls check_ignore() in ag2/tools/sandbox/filter.py, which checks paths written in the command but not files discovered by the program. An agent processing attacker-controlled content may issue such a command and expose the files in the tool result; disclosure to the attacker additionally requires an output channel in the deployment. This issue is fixed in version 1.3.4.

### 123. CVE-2026-141537｜sporkmonger / addressable
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T22:18:03.893)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 3.7 (LOW)
- **EPSS**：0.00768 / percentile=0.56794
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T22:18:03.893 / 2026-12-01T23:17:43.130
- **官方描述（原文）**：Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.0.0 until 2.10.0, Addressable performs Unicode normalization on attacker-controlled input with quadratic complexity when it contains long runs of combining marks. URI normalization, comparison, display, routing, template operations, and host processing by the pure-Ruby IDNA implementation can consume excessive CPU time when they handle crafted input, resulting in denial of service. Starting with version 2.2.5, the issue affects only Ruby runtimes whose String#unicode_normalize implementation has quadratic complexity. This issue is fixed in version 2.10.0.

### 124. CVE-2026-141531｜sporkmonger / addressable
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T22:18:03.233)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 3.1 (LOW)
- **EPSS**：0.0053 / percentile=0.46313
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T22:18:03.233 / 2026-12-01T23:17:43.020
- **官方描述（原文）**：Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.0.0 until 2.10.0, Addressable::IDNA.to_unicode decodes an A-label whose Unicode form contains U+3002, and Addressable::URI#display_uri then shows a label boundary that is absent from the real host. With the native IDNA backend, re-parsing the displayed value can produce a different host. Labels to the right remain unchanged, so the display cannot impersonate a host outside the attacker's registrable domain unless a registry accepts a separator-containing registrable label. This issue is fixed in version 2.10.0.

### 125. CVE-2026-141530｜sporkmonger / addressable
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T22:18:03.043)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 3.1 (LOW)
- **EPSS**：0.0043 / percentile=0.3913
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T22:18:03.043 / 2026-12-02T14:17:14.623
- **官方描述（原文）**：Addressable is an alternative implementation to the URI implementation that is part of Ruby's standard library. From 2.0.0 until 2.10.0, the pure-Ruby Addressable::IDNA.to_unicode implementation omits the IDNA2003 nameprep bidirectional-label rule. Addressable::URI#display_uri can render an attacker-controlled host identically to a target host only when the target has a right-to-left label with digits beside a dot and the attacker's complementary domain completes that displayed name. A user who trusts the displayed host can therefore be misled about the actual domain. This issue is fixed in version 2.10.0.

### 126. CVE-2026-141514｜isaacs / minimatch
- **Delta event**：NEW_CVE (from=未確認; to=2026-12-01T21:17:11.673)
- **Risk**：WATCH / score 18；reasons：POC_AVAILABLE(+10)、RECENTLY_PUBLISHED(+8)
- **CVSS**：v3.1 3.7 (LOW)
- **EPSS**：0.00575 / percentile=0.48858
- **CISA KEV**：listed=false
- **Exploitation status**：status=poc / source=nvd_ssvc
- **Known ransomware campaign use**：未確認
- **Published / Updated**：2026-12-01T21:17:11.673 / 2026-12-01T23:17:42.807
- **官方描述（原文）**：minimatch is a minimal matching utility for converting glob expressions into JavaScript RegExp objects. From 11.0.6 until 11.0.10, minimatch's module-global matcher cache can be poisoned when an options object passed to minimatch() contains an own proto property. In src/index.ts, optionsKey() assigns that property no cache-key weight while copyOptions() copies it into a normal object, changing the copy's prototype, and cachedMinimatch() stores the resulting matcher in the cache slot used by default options. A later independent caller matching the same pattern without options can therefore receive attacker-influenced behavior, such as case-insensitive matching, which can alter security-relevant allow or deny decisions until the entry is evicted. The effect is scoped to the shared matcher cache and does not modify Object.prototype. This issue is fixed in version 11.0.10.


## P1｜立即優先處理

目前沒有 P1 項目。

## P2 / P3｜排程處理與監控

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-77612 | P3 / 38 | tastyigniter / TastyIgniter | v3.1 9.1 (CRITICAL) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

## WATCH｜新增或待觀察項目

| CVE | Priority / Score | Vendor / Product | CVSS | EPSS | KEV | Exploitation | Ransomware use |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE-2026-69181 | WATCH / 30 | tastyigniter / TastyIgniter | v3.1 7.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-67202 | WATCH / 30 | AppFlowy-IO / AppFlowy-Cloud | v4.0 8.2 (HIGH) | 0.00728 / percentile=0.55442 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142501 | WATCH / 30 | strukturag / libheif | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142497 | WATCH / 30 | strukturag / libheif | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142496 | WATCH / 30 | strukturag / libheif | v4.0 7.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142488 | WATCH / 30 | ltworf / weborf | v4.0 8.8 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142098 | WATCH / 30 | Datenstrom / Yellow | v4.0 8.7 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142092 | WATCH / 30 | ladisk / lvm_read | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142091 | WATCH / 30 | chinokikiss / GSV-TTS-Lite | v4.0 8.5 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142070 | WATCH / 30 | FOGProject / fogproject | v3.1 8.2 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142068 | WATCH / 30 | FOGProject / fogproject | v3.1 8.1 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142067 | WATCH / 30 | FOGProject / fogproject | v3.1 7.6 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-142065 | WATCH / 30 | FOGProject / fogproject | v3.1 8.8 (HIGH) | 未確認 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-141594 | WATCH / 30 | PhiLFitters / kafe2 | v4.0 8.5 (HIGH) | 0.00349 / percentile=0.30471 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-141593 | WATCH / 30 | StingraySoftware / HENDRICS | v4.0 8.5 (HIGH) | 0.00296 / percentile=0.23971 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-141472 | WATCH / 30 | cesanta / mongoose | v4.0 8.7 (HIGH) | 0.00711 / percentile=0.54822 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-141470 | WATCH / 30 | cesanta / mongoose | v4.0 8.2 (HIGH) | 0.00961 / percentile=0.62638 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140252 | WATCH / 30 | isaacs / node-tar | v4.0 7.1 (HIGH) | 0.00668 / percentile=0.53212 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140251 | WATCH / 30 | isaacs / node-tar | v4.0 7.1 (HIGH) | 0.00587 / percentile=0.49427 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140249 | WATCH / 30 | isaacs / node-tar | v4.0 7.2 (HIGH) | 0.00942 / percentile=0.62071 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140247 | WATCH / 30 | isaacs / node-tar | v4.0 7.2 (HIGH) | 0.00942 / percentile=0.62071 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140246 | WATCH / 30 | isaacs / node-tar | v4.0 7.2 (HIGH) | 0.00942 / percentile=0.62071 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140243 | WATCH / 30 | isaacs / node-tar | v4.0 7.2 (HIGH) | 0.00917 / percentile=0.61307 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140242 | WATCH / 30 | isaacs / node-tar | v4.0 7.1 (HIGH) | 0.00889 / percentile=0.60447 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140238 | WATCH / 30 | isaacs / node-tar | v4.0 7.2 (HIGH) | 0.01174 / percentile=0.68459 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140234 | WATCH / 30 | isaacs / node-tar | v4.0 7.1 (HIGH) | 0.00701 / percentile=0.54487 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140233 | WATCH / 30 | isaacs / node-tar | v4.0 7.2 (HIGH) | 0.00821 / percentile=0.58468 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140229 | WATCH / 30 | isaacs / node-tar | v4.0 7.1 (HIGH) | 0.008 / percentile=0.57782 | listed=false | status=poc / source=nvd_ssvc | 未確認 |
| CVE-2026-140119 | WATCH / 30 | isaacs / node-tar | v4.0 7.1 (HIGH) | 0.00774 / percentile=0.5698 | listed=false | status=poc / source=nvd_ssvc | 未確認 |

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
- EPSS 未確認：13；Exploitation status 未確認：0。
- 結構化受影響版本未提供：30。本 renderer **不會**從 description 自行解析或猜測版本。
- Google Search grounding：本次不可用或已停用，因此沒有 Search query / citation，也不會用模型既有知識補齊 vendor advisory 或攻擊背景。
- Intelligence generated at：`2026-12-02T22:15:20.083939+00:00`；Delta generated at：`2026-12-02T22:15:20.083939+00:00`。

---

## 可驗證資料來源

- **CVE-2026-77612** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-77612)
- **CVE-2026-69181** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-69181)
- **CVE-2026-67202** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-67202) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-67202)
- **CVE-2026-142501** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142501)
- **CVE-2026-142497** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142497)
- **CVE-2026-142496** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142496)
- **CVE-2026-142488** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142488)
- **CVE-2026-142098** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142098)
- **CVE-2026-142092** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142092)
- **CVE-2026-142091** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142091)
- **CVE-2026-142070** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142070)
- **CVE-2026-142068** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142068)
- **CVE-2026-142067** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142067)
- **CVE-2026-142065** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142065)
- **CVE-2026-141594** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141594) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141594)
- **CVE-2026-141593** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141593) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141593)
- **CVE-2026-141472** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141472) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141472)
- **CVE-2026-141470** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141470) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141470)
- **CVE-2026-140252** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140252) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140252)
- **CVE-2026-140251** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140251) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140251)
- **CVE-2026-140249** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140249) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140249)
- **CVE-2026-140247** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140247) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140247)
- **CVE-2026-140246** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140246) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140246)
- **CVE-2026-140243** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140243) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140243)
- **CVE-2026-140242** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140242) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140242)
- **CVE-2026-140238** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140238) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140238)
- **CVE-2026-140234** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140234) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140234)
- **CVE-2026-140233** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140233) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140233)
- **CVE-2026-140229** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140229) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140229)
- **CVE-2026-140119** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140119) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140119)
- **CVE-2026-85259** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-85259) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-85259)
- **CVE-2026-80326** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-80326)
- **CVE-2026-80325** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-80325)
- **CVE-2026-76812** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-76812)
- **CVE-2026-76099** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-76099)
- **CVE-2026-76092** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-76092)
- **CVE-2026-69179** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-69179)
- **CVE-2026-69178** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-69178)
- **CVE-2026-59417** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-59417) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-59417)
- **CVE-2026-59414** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-59414) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-59414)
- **CVE-2026-59411** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-59411) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-59411)
- **CVE-2026-59367** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-59367)
- **CVE-2026-59024** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-59024) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-59024)
- **CVE-2026-58983** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58983) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-58983)
- **CVE-2026-58982** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58982) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-58982)
- **CVE-2026-58897** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58897) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-58897)
- **CVE-2026-58896** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58896) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-58896)
- **CVE-2026-58888** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58888) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-58888)
- **CVE-2026-58831** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58831) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-58831)
- **CVE-2026-49929** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-49929)
- **CVE-2026-18543** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18543)
- **CVE-2026-18377** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-18377) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-18377)
- **CVE-2026-16010** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-16010) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-16010)
- **CVE-2026-142489** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142489)
- **CVE-2026-142487** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142487)
- **CVE-2026-142327** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142327)
- **CVE-2026-142319** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142319)
- **CVE-2026-142254** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142254)
- **CVE-2026-142245** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142245)
- **CVE-2026-142243** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142243)
- **CVE-2026-142239** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142239)
- **CVE-2026-142155** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142155)
- **CVE-2026-142150** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142150)
- **CVE-2026-142041** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142041)
- **CVE-2026-142005** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142005)
- **CVE-2026-141591** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141591) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141591)
- **CVE-2026-141471** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141471) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141471)
- **CVE-2026-141353** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141353)
- **CVE-2026-140083** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140083) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140083)
- **CVE-2026-139938** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139938) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-139938)
- **CVE-2026-138723** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138723)
- **CVE-2026-138722** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138722)
- **CVE-2026-138721** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138721)
- **CVE-2026-138720** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138720)
- **CVE-2026-138718** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138718)
- **CVE-2026-138717** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138717)
- **CVE-2026-138716** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138716)
- **CVE-2026-138715** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138715)
- **CVE-2026-138114** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-138114)
- **CVE-2026-137330** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137330)
- **CVE-2026-137296** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137296) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137296)
- **CVE-2026-137295** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137295) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137295)
- **CVE-2026-137294** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137294) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137294)
- **CVE-2026-137293** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137293) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137293)
- **CVE-2026-137292** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137292) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137292)
- **CVE-2026-137291** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137291) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137291)
- **CVE-2026-137290** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137290) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137290)
- **CVE-2026-137289** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137289) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137289)
- **CVE-2026-137288** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137288) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137288)
- **CVE-2026-137287** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137287) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137287)
- **CVE-2026-137286** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137286) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137286)
- **CVE-2026-137285** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137285) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-137285)
- **CVE-2026-136936** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136936) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-136936)
- **CVE-2026-136666** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136666) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-136666)
- **CVE-2026-136043** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136043)
- **CVE-2026-133347** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133347) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-133347)
- **CVE-2026-132092** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-132092)
- **CVE-2026-131965** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-131965)
- **CVE-2026-128050** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-128050) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-128050)
- **CVE-2026-126756** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-126756)
- **CVE-2026-119231** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-119231) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-119231)
- **CVE-2026-118856** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-118856) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-118856)
- **CVE-2026-113880** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-113880) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-113880)
- **CVE-2026-104695** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-104695)
- **CVE-2026-76895** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-76895)
- **CVE-2026-69177** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-69177)
- **CVE-2026-58267** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58267)
- **CVE-2026-142138** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142138)
- **CVE-2026-142093** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142093)
- **CVE-2026-142069** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142069)
- **CVE-2026-142066** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142066)
- **CVE-2026-141557** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141557)
- **CVE-2026-141546** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141546)
- **CVE-2026-141469** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141469) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141469)
- **CVE-2026-140237** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140237) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-140237)
- **CVE-2026-115220** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-115220) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-115220)
- **CVE-2026-66023** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-66023)
- **CVE-2026-142099** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142099)
- **CVE-2026-142025** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142025)
- **CVE-2026-142012** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142012)
- **CVE-2026-142010** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142010)
- **CVE-2026-141554** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141554)
- **CVE-2026-141537** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141537) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141537)
- **CVE-2026-141531** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141531) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141531)
- **CVE-2026-141530** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141530) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141530)
- **CVE-2026-141514** — [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-141514) · [FIRST EPSS](https://api.first.org/data/v1/epss?cve=CVE-2026-141514)

> 核心漏洞 Facts 來自 CISA KEV、NVD 與 FIRST EPSS；Google Search 僅用於補充即時背景與處置脈絡。未經確認的欄位應維持「未確認」。
