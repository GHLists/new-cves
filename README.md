# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-10 11:21 UTC

New CVEs published between 2026-12-10 10:22 UTC and 2026-12-10 11:21 UTC.

[Full CSV](data/new-cves-2026-12-10T11-21-14-898004Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-10 11:17:45 | [CVE-2026-104173](https://nvd.nist.gov/vuln/detail/CVE-2026-104173) |  |  | In the device tree configuration, there is a possible bypass of hypervisor memory isolation due to an unrestricted Data… |
| 2026-12-10 11:17:46 | [CVE-2026-104174](https://nvd.nist.gov/vuln/detail/CVE-2026-104174) |  |  | In smmuv2_cbar_write of smmuv2_nesting.c, there is a possible bypass of hypervisor memory isolation due to an incomplet… |
| 2026-12-10 11:17:46 | [CVE-2026-104175](https://nvd.nist.gov/vuln/detail/CVE-2026-104175) |  |  | In smmuv2_s2cr_write of smmuv2_nesting.c, there is a possible bypass of hypervisor memory isolation due to a missing bo… |
| 2026-12-10 11:17:46 | [CVE-2026-104176](https://nvd.nist.gov/vuln/detail/CVE-2026-104176) |  |  | In smmuv2_write_global_region_0 of smmuv2_nesting.c, there is a possible bypass of hypervisor memory isolation due to i… |
| 2026-12-10 11:17:46 | [CVE-2026-104177](https://nvd.nist.gov/vuln/detail/CVE-2026-104177) |  |  | In arm_smmu_tlb_add_page_s2 and arm_smmu_tlb_inv_walk_s2 of smmuv2_nesting.c, there is a possible bypass of hypervisor… |
| 2026-12-10 11:17:46 | [CVE-2026-104178](https://nvd.nist.gov/vuln/detail/CVE-2026-104178) |  |  | In qcom_smmu_nesting_idmap of qcom_smmu_dispatcher.c, there is a possible bypass of hypervisor memory isolation due to… |
| 2026-12-10 11:17:46 | [CVE-2026-104179](https://nvd.nist.gov/vuln/detail/CVE-2026-104179) |  |  | In CryptSecretEncrypt of CryptUtil.c, there is a possible out of bounds stack write due to an incorrect buffer size cal… |
| 2026-12-10 11:17:46 | [CVE-2026-104180](https://nvd.nist.gov/vuln/detail/CVE-2026-104180) |  |  | In update_engine.rs, there is a possible bypass of firmware anti-rollback protection due to improper input validation o… |
| 2026-12-10 11:17:46 | [CVE-2026-104206](https://nvd.nist.gov/vuln/detail/CVE-2026-104206) |  |  | In fw_update_ep_impl.rs, there is a possible unauthorized execution of security chip vendor commands over the Universal… |
| 2026-12-10 11:17:47 | [CVE-2026-104207](https://nvd.nist.gov/vuln/detail/CVE-2026-104207) |  |  | In PCRComputeCurrentDigest of PCR.c and TPMS_PCR_SELECTION_Unmarshal of Marshal.c, there is a possible bypass of attest… |
| 2026-12-10 11:17:47 | [CVE-2026-104208](https://nvd.nist.gov/vuln/detail/CVE-2026-104208) |  |  | In rma_challenge.rs, there is a possible replay of a Return Merchandise Authorization unlock code due to a logic error… |
| 2026-12-10 11:17:47 | [CVE-2026-104209](https://nvd.nist.gov/vuln/detail/CVE-2026-104209) |  |  | In tpm_disable_and_wipe.rs, there is a possible retention of in-memory PinWeaver state and key material across a securi… |
| 2026-12-10 11:17:47 | [CVE-2026-104210](https://nvd.nist.gov/vuln/detail/CVE-2026-104210) |  |  | In tpm_disable_and_wipe.rs, there is a possible retention of platform owner entropy across a physical security wipe due… |
| 2026-12-10 11:17:47 | [CVE-2026-104211](https://nvd.nist.gov/vuln/detail/CVE-2026-104211) |  |  | In reset_factory.rs, there is a possible bypass of physical presence checks when enabling factory mode due to a missing… |
| 2026-12-10 11:17:47 | [CVE-2026-104212](https://nvd.nist.gov/vuln/detail/CVE-2026-104212) |  |  | In write of weaver.rs, there is a possible bypass of lock screen credential rate limiting due to a hardcoded, non-escal… |
| 2026-12-10 11:17:49 | [CVE-2026-133944](https://nvd.nist.gov/vuln/detail/CVE-2026-133944) | Medium | 6.5 | In lwIP (when LWIP_DNS is enabled), dns_compare_name() (src/core/dns.c) compares the question name of a DNS response wi… |
| 2026-12-10 11:17:51 | [CVE-2026-136713](https://nvd.nist.gov/vuln/detail/CVE-2026-136713) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-10 11:17:51 | [CVE-2026-136714](https://nvd.nist.gov/vuln/detail/CVE-2026-136714) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-10 11:17:52 | [CVE-2026-137800](https://nvd.nist.gov/vuln/detail/CVE-2026-137800) | Critical | 9.2 | An unauthenticated remote attacker in a man-in-the-middle position is able to read and modify OPC UA PubSub communicati… |
| 2026-12-10 11:17:53 | [CVE-2026-138171](https://nvd.nist.gov/vuln/detail/CVE-2026-138171) | Medium | 6.9 | Joomla Extension - joomboost.com - Log files accessible to unauthenticated users in JoomGrabber extension 1.0.0-6.1.7 -… |
| 2026-12-10 11:17:54 | [CVE-2026-141202](https://nvd.nist.gov/vuln/detail/CVE-2026-141202) | High | 8.9 | Joomla Extension - aimy-extensions.com - Update server over unencrypted HTTP allows code execution via man-in-the-middl… |
| 2026-12-10 11:17:54 | [CVE-2026-141210](https://nvd.nist.gov/vuln/detail/CVE-2026-141210) | Medium | 6.9 | Joomla Extension - joomboost.com - Unauthenticated execution of grab tasks in JoomGrabber extension 1.0.0-6.1.7 - The u… |
| 2026-12-10 11:17:54 | [CVE-2026-141216](https://nvd.nist.gov/vuln/detail/CVE-2026-141216) | Medium | 5.3 | Joomla Extension - joomunited.com - CSRF in file deletion and move actions in Dropfiles extension 1.0.0-6.5.13 - Deleti… |
| 2026-12-10 11:17:55 | [CVE-2026-141371](https://nvd.nist.gov/vuln/detail/CVE-2026-141371) | Medium | 5.3 | Joomla Extension - joomunited.com - Missing authorization and CSRF checks in preview generation actions in Dropfiles ex… |
| 2026-12-10 11:17:55 | [CVE-2026-141958](https://nvd.nist.gov/vuln/detail/CVE-2026-141958) | Medium | 4.8 | Joomla Extension - extensionsforjoomla.com - XSS in custom field popup link in VikAppointments extension 1.0.0-1.7.11 -… |
| 2026-12-10 11:17:55 | [CVE-2026-141961](https://nvd.nist.gov/vuln/detail/CVE-2026-141961) | Medium | 5.3 | Joomla Extension - extensionsforjoomla.com - Stored XSS in tel and mailto attributes in VikAppointments extension 1.0.0… |
| 2026-12-10 11:17:55 | [CVE-2026-141264](https://nvd.nist.gov/vuln/detail/CVE-2026-141264) | Medium | 6.0 | Deserialization of Untrusted Data vulnerability in shared secret device authentication in nerves-hub nerves_hub_web all… |
| 2026-12-10 11:17:56 | [CVE-2026-144044](https://nvd.nist.gov/vuln/detail/CVE-2026-144044) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in annastaa annasta… |
| 2026-12-10 11:17:56 | [CVE-2026-144065](https://nvd.nist.gov/vuln/detail/CVE-2026-144065) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Saiful Islam Prod… |
| 2026-12-10 11:17:56 | [CVE-2026-144113](https://nvd.nist.gov/vuln/detail/CVE-2026-144113) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Mamunur Rashid Sh… |
| 2026-12-10 11:17:56 | [CVE-2026-144156](https://nvd.nist.gov/vuln/detail/CVE-2026-144156) | High | 8.8 | Cross-Site Request Forgery (CSRF) vulnerability in Arraytics WP Event Solution wp-event-solution allows Cross Site Requ… |
| 2026-12-10 11:17:57 | [CVE-2026-145927](https://nvd.nist.gov/vuln/detail/CVE-2026-145927) |  |  | In the Linux kernel, the following vulnerability has been resolved: xen/blkback: avoid freeing xenbus-device before end… |
| 2026-12-10 11:17:57 | [CVE-2026-147165](https://nvd.nist.gov/vuln/detail/CVE-2026-147165) | Medium | 5.3 | In lwIP, dhcp_recv() (src/core/ipv4/dhcp.c) binds a RENEWING or REBINDING DHCP ACK without restarting Address Conflict… |
| 2026-12-10 11:17:57 | [CVE-2026-147166](https://nvd.nist.gov/vuln/detail/CVE-2026-147166) | High | 7.5 | In lwIP, tcp_receive() (src/core/tcp_in.c) queues an out-of-order TCP segment on the ooseq queue without trimming it to… |
| 2026-12-10 11:17:57 | [CVE-2026-148995](https://nvd.nist.gov/vuln/detail/CVE-2026-148995) | Medium | 6.5 | In the lwIP MQTT client (src/apps/mqtt/mqtt.c), two places call an application request callback and then keep using the… |
| 2026-12-10 11:17:58 | [CVE-2026-149241](https://nvd.nist.gov/vuln/detail/CVE-2026-149241) |  |  | A ZIP archive containing a symbolic-link entry followed by a regular-file entry with the same name causes zip4j to writ… |
| 2026-12-10 11:17:58 | [CVE-2026-149242](https://nvd.nist.gov/vuln/detail/CVE-2026-149242) |  |  | When reading a zip64 archive, zip4j allocates a buffer whose size is taken directly from a field in the archive, withou… |
| 2026-12-10 11:17:58 | [CVE-2026-149243](https://nvd.nist.gov/vuln/detail/CVE-2026-149243) |  |  | When extracting an entry marked as a symbolic link, zip4j allocates a buffer sized from the entry's declared uncompress… |
| 2026-12-10 11:17:58 | [CVE-2026-149244](https://nvd.nist.gov/vuln/detail/CVE-2026-149244) |  |  | zip4j does not check whether several central-directory entries point at the same local file header. An archive with one… |
| 2026-12-10 11:17:58 | [CVE-2026-149245](https://nvd.nist.gov/vuln/detail/CVE-2026-149245) |  |  | zip4j creates and keeps an object in memory for every extra-data record of every entry while reading an archive's heade… |
| 2026-12-10 11:17:58 | [CVE-2026-149246](https://nvd.nist.gov/vuln/detail/CVE-2026-149246) |  |  | zip4j keeps a decoded string for every entry name and comment, with no limit on individual or total length. Names made… |
| 2026-12-10 11:17:59 | [CVE-2026-149247](https://nvd.nist.gov/vuln/detail/CVE-2026-149247) |  |  | zip4j applies no limit to the directory depth of entry names before resolving them and creating directories, and the co… |
| 2026-12-10 11:17:59 | [CVE-2026-149321](https://nvd.nist.gov/vuln/detail/CVE-2026-149321) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-10 11:17:59 | [CVE-2026-149322](https://nvd.nist.gov/vuln/detail/CVE-2026-149322) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-10 11:17:59 | [CVE-2026-149323](https://nvd.nist.gov/vuln/detail/CVE-2026-149323) |  |  | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| 2026-12-10 11:17:59 | [CVE-2026-2574](https://nvd.nist.gov/vuln/detail/CVE-2026-2574) | Medium | 5.4 | A flaw was found in glib-networking. A malicious Transport Layer Security (TLS) server can exploit an out-of-bounds rea… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
