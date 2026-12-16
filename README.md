# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-16 10:18 UTC

New CVEs published between 2026-12-16 09:19 UTC and 2026-12-16 10:18 UTC.

[Full CSV](data/new-cves-2026-12-16T10-18-42-44915Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-16 10:17:47 | [CVE-2026-119784](https://nvd.nist.gov/vuln/detail/CVE-2026-119784) |  |  | The init-dom0less helper is used to write Xenstore entries related to domUs which have been started via the dom0less fe… |
| 2026-12-16 10:17:47 | [CVE-2026-119785](https://nvd.nist.gov/vuln/detail/CVE-2026-119785) |  |  | Xenstore-stubdom uses xen-9pfsd as a file backend during live update. For writing data, xen-9pfsd is using memcpy() to… |
| 2026-12-16 10:17:47 | [CVE-2026-119786](https://nvd.nist.gov/vuln/detail/CVE-2026-119786) |  |  | For HVM and PVH guests, Xen defers the IOMMU TLB flush done in xenmem_add_to_physmap_one() to its caller xenmem_add_to_… |
| 2026-12-16 10:17:47 | [CVE-2026-119787](https://nvd.nist.gov/vuln/detail/CVE-2026-119787) |  |  | When descending NPT page tables, truncation of the incoming GFN can occur, as it is expected that the upper bits are al… |
| 2026-12-16 10:17:47 | [CVE-2026-119788](https://nvd.nist.gov/vuln/detail/CVE-2026-119788) |  |  | The VM Generation ID lives at a fixed position in guest memory chosen by hvmloader, but the HVM_PARAM which hvmloader u… |
| 2026-12-16 10:17:48 | [CVE-2026-121566](https://nvd.nist.gov/vuln/detail/CVE-2026-121566) | Critical | 9.8 | The Gravity Forms plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 3.2… |
| 2026-12-16 10:17:48 | [CVE-2026-132135](https://nvd.nist.gov/vuln/detail/CVE-2026-132135) | Medium | 5.1 | Stored cross-site scripting (XSS) in the Maven AGI chatbot integrated into the Clio dashboard. An attacker with an auth… |
| 2026-12-16 10:17:48 | [CVE-2026-142016](https://nvd.nist.gov/vuln/detail/CVE-2026-142016) | Medium | 5.6 | A use-after-free vulnerability was found in QEMU's KVM split-irqchip resamplefd handling. The kvm_resample_fd_list is a… |
| 2026-12-16 10:17:48 | [CVE-2026-142560](https://nvd.nist.gov/vuln/detail/CVE-2026-142560) |  |  | Grant tables come in two versions, and domains are permitted to freely change between them (subject to certain constrai… |
| 2026-12-16 10:17:48 | [CVE-2026-142561](https://nvd.nist.gov/vuln/detail/CVE-2026-142561) |  |  | Xen Page Table Isolation (XPTI) was introduced to mitigate the Meltdown vulnerability (XSA-254, CVE-2017-5754). When XP… |
| 2026-12-16 10:17:49 | [CVE-2026-142562](https://nvd.nist.gov/vuln/detail/CVE-2026-142562) |  |  | On Arm, Xen does not check that the address given to GNTTABOP_unmap_grant_ref is where the grant is mapped. This allows… |
| 2026-12-16 10:17:49 | [CVE-2026-142565](https://nvd.nist.gov/vuln/detail/CVE-2026-142565) |  |  | The shared info page of a domain belongs to Xen, and is only freed on domain destruction. An HVM or PVH guest can map t… |
| 2026-12-16 10:17:49 | [CVE-2026-142566](https://nvd.nist.gov/vuln/detail/CVE-2026-142566) |  |  | Guest accesses starting within the emulated virtual IO-APIC MMIO window but extending past its end will result in a NUL… |
| 2026-12-16 10:17:49 | [CVE-2026-142567](https://nvd.nist.gov/vuln/detail/CVE-2026-142567) |  |  | Logic in compat_memory_op() takes the guest 32bit data format, converts it to the 64bit format to pass to the native do… |
| 2026-12-16 10:17:49 | [CVE-2026-142568](https://nvd.nist.gov/vuln/detail/CVE-2026-142568) |  |  | Xen uses the x86 emulator for various cases when a PV guest hits a fault. Two paths did not set up the input state for… |
| 2026-12-16 10:17:49 | [CVE-2026-142569](https://nvd.nist.gov/vuln/detail/CVE-2026-142569) |  |  | x86 guests can register, for each vCPU, an area of their memory which Xen keeps updated with time information. A guest… |
| 2026-12-16 10:17:50 | [CVE-2026-150970](https://nvd.nist.gov/vuln/detail/CVE-2026-150970) | Medium | 6.5 | Missing Authorization vulnerability in Wp Directory Kit WP Directory Kit wpdirectorykit allows Exploiting Incorrectly C… |
| 2026-12-16 10:17:50 | [CVE-2026-153343](https://nvd.nist.gov/vuln/detail/CVE-2026-153343) | Low | 2.1 | A vulnerability has been found in code-projects Hospital Management System 1.0. The affected element is an unknown func… |
| 2026-12-16 10:17:50 | [CVE-2026-153344](https://nvd.nist.gov/vuln/detail/CVE-2026-153344) | Medium | 5.5 | A vulnerability was found in code-projects Hospital Management System 1.0. The impacted element is an unknown function… |
| 2026-12-16 10:17:51 | [CVE-2026-153345](https://nvd.nist.gov/vuln/detail/CVE-2026-153345) | Medium | 5.5 | A vulnerability was determined in code-projects Hospital Management System 1.0. This affects an unknown function of the… |
| 2026-12-16 10:17:51 | [CVE-2026-153346](https://nvd.nist.gov/vuln/detail/CVE-2026-153346) | Low | 2.1 | A vulnerability was identified in code-projects Hospital Management System 1.0. This impacts an unknown function of the… |
| 2026-12-16 10:17:51 | [CVE-2026-15264](https://nvd.nist.gov/vuln/detail/CVE-2026-15264) | Medium | 6.4 | A heap out-of-bounds write vulnerability was found in QEMU's contributed vhost-user-gpu backend. The mem_alloc_bo() fun… |
| 2026-12-16 10:17:52 | [CVE-2026-17588](https://nvd.nist.gov/vuln/detail/CVE-2026-17588) | Medium | 5.6 | A use-after-free vulnerability was found in QEMU's xHCI USB controller emulation. The timer callback functions process… |
| 2026-12-16 10:17:52 | [CVE-2026-61475](https://nvd.nist.gov/vuln/detail/CVE-2026-61475) | Medium | 6.5 | An out-of-bounds write vulnerability was found in QEMU's VNC server. When lossy updates are enabled and the display sur… |
| 2026-12-16 10:17:52 | [CVE-2026-63323](https://nvd.nist.gov/vuln/detail/CVE-2026-63323) | Medium | 5.6 | A use-after-free vulnerability was found in QEMU's virtio-pmem device. A guest can submit a flush request and then trig… |
| 2026-12-16 10:17:53 | [CVE-2026-89226](https://nvd.nist.gov/vuln/detail/CVE-2026-89226) | High | 8.5 | vivo Quick Apps contain an improper authentication vulnerability, allowing malicious applications to perform unauthoriz… |
| 2026-12-16 10:17:53 | [CVE-2026-89227](https://nvd.nist.gov/vuln/detail/CVE-2026-89227) | Medium | 5.1 | A service component of BlueLM has an improper export control vulnerability, allowing a local malicious app to inject ar… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
