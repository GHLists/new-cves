# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-15 20:18 UTC

New CVEs published between 2026-12-15 19:18 UTC and 2026-12-15 20:18 UTC.

[Full CSV](data/new-cves-2026-12-15T20-18-44-67031Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-15 19:19:15 | [CVE-2026-150230](https://nvd.nist.gov/vuln/detail/CVE-2026-150230) | High | 7.1 | Nagios XI before 2026R2 contains an SQL injection vulnerability in the dashboards_v2 API endpoint where the get() metho… |
| 2026-12-15 19:19:34 | [CVE-2026-151562](https://nvd.nist.gov/vuln/detail/CVE-2026-151562) | High | 8.7 | Improperly controlled modification of user attributes in the Cognito user pool configuration in Media Resource Manager… |
| 2026-12-15 19:19:35 | [CVE-2026-152234](https://nvd.nist.gov/vuln/detail/CVE-2026-152234) | Medium | 5.3 | Out-of-bounds read vulnerability in Microchip MLA (USB Host module) allows Overread Buffers. This issue affects MLA. |
| 2026-12-15 19:19:35 | [CVE-2026-152606](https://nvd.nist.gov/vuln/detail/CVE-2026-152606) | Low | 2.9 | A vulnerability was found in SourceCodester Food Ordering System 1.0. The impacted element is an unknown function of th… |
| 2026-12-15 19:19:36 | [CVE-2026-152663](https://nvd.nist.gov/vuln/detail/CVE-2026-152663) | Medium | 6.8 | A flaw was found in org.jgroups.kubernetes:jgroups-kubernetes where KUBE_PING falls back to an insecure trust manager w… |
| 2026-12-15 19:19:36 | [CVE-2026-152697](https://nvd.nist.gov/vuln/detail/CVE-2026-152697) | Critical | 9.9 | A privilege escalation flaw was found in the Compliance Operator. A user with permission to create or modify certain Co… |
| 2026-12-15 19:19:36 | [CVE-2026-152760](https://nvd.nist.gov/vuln/detail/CVE-2026-152760) | High | 7.7 | A flaw was found in org.jgroups:jgroups. The X509Token authentication protocol uses a shared Cipher instance without sy… |
| 2026-12-15 19:19:42 | [CVE-2026-61404](https://nvd.nist.gov/vuln/detail/CVE-2026-61404) | Low | 2.5 | A flaw was found in QEMU's uefi-vars device migration handling. The post-load processing of migrated variable policy en… |
| 2026-12-15 19:19:42 | [CVE-2026-61405](https://nvd.nist.gov/vuln/detail/CVE-2026-61405) | Medium | 6.0 | A resource exhaustion vulnerability was found in QEMU's uefi-vars device. Variable policy entries are not accounted aga… |
| 2026-12-15 19:19:42 | [CVE-2026-61406](https://nvd.nist.gov/vuln/detail/CVE-2026-61406) | Medium | 6.5 | An infinite loop vulnerability was found in QEMU's uefi-vars device. A malformed EFI_SIGNATURE_LIST with SignatureListS… |
| 2026-12-15 19:19:42 | [CVE-2026-61476](https://nvd.nist.gov/vuln/detail/CVE-2026-61476) | Medium | 4.4 | A flaw was found in QEMU's virtio-scsi device. A malformed command batch causes SCSIRequest objects to be leaked due to… |
| 2026-12-15 19:19:42 | [CVE-2026-65928](https://nvd.nist.gov/vuln/detail/CVE-2026-65928) | Medium | 4.4 | A flaw was found in QEMU's DMG disk image driver. Missing validation of UDRW chunk metadata consistency allows a crafte… |
| 2026-12-15 19:19:43 | [CVE-2026-65929](https://nvd.nist.gov/vuln/detail/CVE-2026-65929) | Low | 3.3 | A flaw was found in QEMU's DMG disk image driver. The search_chunk() binary search uses an incorrect upper bound, allow… |
| 2026-12-15 19:19:43 | [CVE-2026-66019](https://nvd.nist.gov/vuln/detail/CVE-2026-66019) | Low | 2.3 | A flaw was found in QEMU's virtio-gpu device. The virtio_gpu_scanout_blob_to_fb() function computes the framebuffer off… |
| 2026-12-15 19:19:43 | [CVE-2026-66020](https://nvd.nist.gov/vuln/detail/CVE-2026-66020) | Low | 2.8 | A use-after-free vulnerability was found in QEMU's virtio-gpu device. When a blob resource's backing storage is detache… |
| 2026-12-15 19:19:44 | [CVE-2026-66900](https://nvd.nist.gov/vuln/detail/CVE-2026-66900) | Medium | 5.6 | A heap out-of-bounds write vulnerability was found in QEMU's virtio-net RSC (Receive Segment Coalescing) implementation… |
| 2026-12-15 19:19:44 | [CVE-2026-83811](https://nvd.nist.gov/vuln/detail/CVE-2026-83811) | Medium | 5.3 | ChurchCRM is an open-source church management system. In versions up to and including 7.4.0, ChurchCRM's public states… |
| 2026-12-15 19:19:45 | [CVE-2026-8334](https://nvd.nist.gov/vuln/detail/CVE-2026-8334) | Medium | 4.8 | A vulnerability in Microchip TimePictra. This issue affects TimePictra: through 12.0. |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
