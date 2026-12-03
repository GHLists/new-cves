# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-03 08:21 UTC

New CVEs published between 2026-12-03 07:20 UTC and 2026-12-03 08:21 UTC.

[Full CSV](data/new-cves-2026-12-03T08-21-42-141745Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-03 08:17:36 | [CVE-2026-142707](https://nvd.nist.gov/vuln/detail/CVE-2026-142707) | Medium | 5.5 | A vulnerability was detected in TRENDnet TEW-821DAP 1.12B01. Impacted is the function wlan_profile of the file /www/cgi… |
| 2026-12-03 08:17:36 | [CVE-2026-142708](https://nvd.nist.gov/vuln/detail/CVE-2026-142708) | High | 8.5 | A flaw has been found in TRENDnet TEW-821DAP 1.12B01. The affected element is the function icp_upload_img of the file /… |
| 2026-12-03 08:17:36 | [CVE-2026-142709](https://nvd.nist.gov/vuln/detail/CVE-2026-142709) | High | 8.5 | A vulnerability has been found in TRENDnet TEW-821DAP 1.12B01. The impacted element is an unknown function of the file… |
| 2026-12-03 08:17:37 | [CVE-2026-142710](https://nvd.nist.gov/vuln/detail/CVE-2026-142710) | High | 7.7 | A vulnerability was found in TRENDnet TEW-821DAP 1.12B01. This affects the function do_setkey_from_pd of the file /secm… |
| 2026-12-03 08:17:37 | [CVE-2026-41865](https://nvd.nist.gov/vuln/detail/CVE-2026-41865) | Medium | 6.5 | The salt-api event stream endpoints (/events and the websocket endpoints) only checked that an eauth token existed and… |
| 2026-12-03 08:17:37 | [CVE-2026-41866](https://nvd.nist.gov/vuln/detail/CVE-2026-41866) | High | 8.8 | Symlink entries in a ZIP archive were created by archive.unzip without validating that their targets stayed inside the… |
| 2026-12-03 08:17:37 | [CVE-2026-41867](https://nvd.nist.gov/vuln/detail/CVE-2026-41867) | High | 8.8 | clean_path() normalized paths before resolving symlinks, which let a symlink survive and bypass the directory boundary… |
| 2026-12-03 08:17:37 | [CVE-2026-41868](https://nvd.nist.gov/vuln/detail/CVE-2026-41868) | Medium | 6.5 | A request to the minionfs fileserver backend containing a double slash (for example salt://minionfs/<minion>//etc/shado… |
| 2026-12-03 08:17:38 | [CVE-2026-47797](https://nvd.nist.gov/vuln/detail/CVE-2026-47797) | High | 7.2 | rpm_lowpkg.diff interpolated the package_path and path parameters directly into a shell command without sanitization. A… |
| 2026-12-03 08:17:38 | [CVE-2026-47798](https://nvd.nist.gov/vuln/detail/CVE-2026-47798) | High | 8.8 | The eauth token directory was created world-listable (mode 0755). Each token file is named with the bearer token value,… |
| 2026-12-03 08:17:38 | [CVE-2026-47799](https://nvd.nist.gov/vuln/detail/CVE-2026-47799) | High | 7.2 | salt.utils.path.join normalized path components but did not verify that the joined path stayed within the intended root… |
| 2026-12-03 08:17:38 | [CVE-2026-47804](https://nvd.nist.gov/vuln/detail/CVE-2026-47804) | High | 8.8 | peer_run validated only the minion identity and function name. It did not restrict the arguments passed to the runner,… |
| 2026-12-03 08:17:38 | [CVE-2026-47805](https://nvd.nist.gov/vuln/detail/CVE-2026-47805) | High | 8.8 | The cache runner functions (store, fetch, list, flush) accepted caller-supplied bank and cachedir parameters with no pa… |
| 2026-12-03 08:17:38 | [CVE-2026-47806](https://nvd.nist.gov/vuln/detail/CVE-2026-47806) | High | 7.5 | The runner_check and wheel_check call sites in the master passed only keyword arguments to the ACL check, so positional… |
| 2026-12-03 08:17:38 | [CVE-2026-47808](https://nvd.nist.gov/vuln/detail/CVE-2026-47808) | High | 8.1 | wheel.key.gen_keys accepted a caller-supplied keydir with no validation that the resulting path stayed within the maste… |
| 2026-12-03 08:17:38 | [CVE-2026-47810](https://nvd.nist.gov/vuln/detail/CVE-2026-47810) | High | 8.8 | The CherryPy REST API reflected the request Origin header in Access-Control-Allow-Origin while also allowing credential… |
| 2026-12-03 08:17:38 | [CVE-2026-47796](https://nvd.nist.gov/vuln/detail/CVE-2026-47796) | High | 7.2 | network.get_route, network.get_bufsize, and network.mod_bufsize built shell commands by interpolating user-supplied arg… |
| 2026-12-03 08:17:39 | [CVE-2026-47811](https://nvd.nist.gov/vuln/detail/CVE-2026-47811) | High | 8.8 | The salt-ssh option filter that blocks ProxyCommand used a case-sensitive check, but OpenSSH treats option names case-i… |
| 2026-12-03 08:17:39 | [CVE-2026-47815](https://nvd.nist.gov/vuln/detail/CVE-2026-47815) | High | 8.8 | When SSDP master discovery is enabled, a minion accepted the first responder on the local network as its master without… |
| 2026-12-03 08:17:39 | [CVE-2026-47817](https://nvd.nist.gov/vuln/detail/CVE-2026-47817) | High | 8.8 | queue.insert_runner did not record who queued a job, and queue.process_runner ran queued jobs without checking the orig… |
| 2026-12-03 08:17:39 | [CVE-2026-47820](https://nvd.nist.gov/vuln/detail/CVE-2026-47820) | High | 7.5 | The Salt TCP transport created a msgpack unpacker with no size limits before any authentication took place. An unauthen… |
| 2026-12-03 08:17:39 | [CVE-2026-47824](https://nvd.nist.gov/vuln/detail/CVE-2026-47824) | High | 8.1 | The auth.del_token runner joined the token directory with a caller-supplied token value without validating that the res… |
| 2026-12-03 08:17:39 | [CVE-2026-47854](https://nvd.nist.gov/vuln/detail/CVE-2026-47854) | High | 7.8 | ssh.set_auth_key followed symlinks when writing a user's authorized_keys file and then changed ownership of the target.… |
| 2026-12-03 08:17:39 | [CVE-2026-47855](https://nvd.nist.gov/vuln/detail/CVE-2026-47855) | High | 7.8 | On Windows the minion uses TCP loopback for its local event bus, and any local process could connect and inject events… |
| 2026-12-03 08:17:39 | [CVE-2026-59325](https://nvd.nist.gov/vuln/detail/CVE-2026-59325) | High | 8.1 | pkg.installed and pkg.install skipped GPG signature verification for packages installed with the sources parameter on R… |
| 2026-12-03 08:17:39 | [CVE-2026-59384](https://nvd.nist.gov/vuln/detail/CVE-2026-59384) | High | 8.8 | During parallel state execution, the state compiler pickled the __context__ dictionary without validation. Objects with… |
| 2026-12-03 08:17:40 | [CVE-2026-60047](https://nvd.nist.gov/vuln/detail/CVE-2026-60047) | High | 8.6 | A high privileged remote attacker can perform a code injection in the devices backend CTM proxy parameter leading to co… |
| 2026-12-03 08:17:40 | [CVE-2026-60048](https://nvd.nist.gov/vuln/detail/CVE-2026-60048) | High | 8.6 | A high privileged remote attacker, that got a shell on the mbCONNECT24/mymbCONNECT24 instance the device is connected t… |
| 2026-12-03 08:17:40 | [CVE-2026-60049](https://nvd.nist.gov/vuln/detail/CVE-2026-60049) | High | 7.0 | A high privileged remote attacker can perform path traversal attack on the devices backend OpenVPN key upload functiona… |
| 2026-12-03 08:17:40 | [CVE-2026-60050](https://nvd.nist.gov/vuln/detail/CVE-2026-60050) | Medium | 6.9 | A high privileged remote attacker can read arbitrary files via an intended download function in the devices backend. Th… |
| 2026-12-03 08:17:40 | [CVE-2026-60051](https://nvd.nist.gov/vuln/detail/CVE-2026-60051) | Critical | 9.3 | An unauthenticated remote attacker can use static login data for the devices MQTT service allowing changing arbitrary d… |
| 2026-12-03 08:17:40 | [CVE-2026-60052](https://nvd.nist.gov/vuln/detail/CVE-2026-60052) | High | 7.1 | An unauthenticated remote attacker can perform a CSRF attack on a logged in user allowing them to reboot the device at… |
| 2026-12-03 08:17:40 | [CVE-2026-85519](https://nvd.nist.gov/vuln/detail/CVE-2026-85519) | Low | 2.8 | Information disclosure in telephony service while retrieving cell information due to a missing permission check. |
| 2026-12-03 08:17:41 | [CVE-2026-86548](https://nvd.nist.gov/vuln/detail/CVE-2026-86548) | Medium | 4.4 | Improper Access Control when modifying game display configuration settings due to a missing permission check. |
| 2026-12-03 08:17:41 | [CVE-2026-87725](https://nvd.nist.gov/vuln/detail/CVE-2026-87725) | High | 7.8 | Memory Corruption when writing to a sysfs interface due to a stack-based buffer overflow. |
| 2026-12-03 08:17:41 | [CVE-2026-88253](https://nvd.nist.gov/vuln/detail/CVE-2026-88253) | Critical | 9.8 | Memory Corruption when processing a malformed JPEG image due to a missing bounds check. |
| 2026-12-03 08:17:41 | [CVE-2026-88254](https://nvd.nist.gov/vuln/detail/CVE-2026-88254) | High | 7.5 | Memory Corruption when processing an H.264 video stream due to an integer overflow. |
| 2026-12-03 08:17:41 | [CVE-2026-88766](https://nvd.nist.gov/vuln/detail/CVE-2026-88766) | Critical | 9.3 | Out of Bounds Write when processing a crafted APDU command via the VSIM service due to a stack-based buffer overflow. |
| 2026-12-03 08:17:41 | [CVE-2026-88767](https://nvd.nist.gov/vuln/detail/CVE-2026-88767) | Medium | 5.5 | Memory Corruption when processing a callback response from an untrusted application due to a missing bounds check. |
| 2026-12-03 08:17:41 | [CVE-2026-88768](https://nvd.nist.gov/vuln/detail/CVE-2026-88768) | High | 8.8 | Information disclosure and improper access control when any local application binds to an exported telephony service du… |
| 2026-12-03 08:17:41 | [CVE-2026-89149](https://nvd.nist.gov/vuln/detail/CVE-2026-89149) | Medium | 6.6 | Denial of Service when registering a network callback with a forged package name due to a missing null check. |
| 2026-12-03 08:17:42 | [CVE-2026-89181](https://nvd.nist.gov/vuln/detail/CVE-2026-89181) | Medium | 5.5 | Use After Free when opening the TUI device node multiple times due to improper cleanup of a dangling pointer. |
| 2026-12-03 08:17:42 | [CVE-2026-89233](https://nvd.nist.gov/vuln/detail/CVE-2026-89233) | Medium | 5.5 | Denial of Service when writing an invalid CPU index to a sysfs interface due to a missing bounds check. |
| 2026-12-03 08:17:42 | [CVE-2026-90883](https://nvd.nist.gov/vuln/detail/CVE-2026-90883) | Medium | 6.2 | Denial of Service when executing the fastboot oem ddr_memtest command due to a missing bounds check. |
| 2026-12-03 08:17:42 | [CVE-2026-91823](https://nvd.nist.gov/vuln/detail/CVE-2026-91823) | Medium | 6.2 | Information Disclosure when executing fastboot OEM commands due to a missing permission check. |
| 2026-12-03 08:17:42 | [CVE-2026-92350](https://nvd.nist.gov/vuln/detail/CVE-2026-92350) | High | 7.5 | Transient DOS when processing a malformed sequence of messages after UE registration due to improper input validation. |
| 2026-12-03 08:17:42 | [CVE-2026-92351](https://nvd.nist.gov/vuln/detail/CVE-2026-92351) | High | 7.5 | Transient DOS when processing a malformed 5G NR RRC message due to improper input validation. |
| 2026-12-03 08:17:42 | [CVE-2026-92352](https://nvd.nist.gov/vuln/detail/CVE-2026-92352) | High | 7.5 | Transient DOS when processing a malformed 5G NR RRC setup message due to improper input validation. |
| 2026-12-03 08:17:42 | [CVE-2026-92353](https://nvd.nist.gov/vuln/detail/CVE-2026-92353) | High | 7.5 | Denial of Service when processing an RRC Reconfiguration message with an oversized NAS container due to improper input… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
