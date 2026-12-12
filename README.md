# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-12 01:18 UTC

New CVEs published between 2026-12-12 00:18 UTC and 2026-12-12 01:18 UTC.

[Full CSV](data/new-cves-2026-12-12T01-18-33-919625Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-12 01:17:08 | [CVE-2026-118866](https://nvd.nist.gov/vuln/detail/CVE-2026-118866) | Medium | 5.5 | A flaw was found in PackageKit when used with the classic DNF backend. An active local user can use UpdatePackages with… |
| 2026-12-12 01:17:09 | [CVE-2026-138058](https://nvd.nist.gov/vuln/detail/CVE-2026-138058) |  |  | Rejected reason: DO NOT USE THIS CANDIDATE NUMBER. ConsultIDs: none. Reason: This candidate was withdrawn by its CNA. I… |
| 2026-12-12 01:17:09 | [CVE-2026-150138](https://nvd.nist.gov/vuln/detail/CVE-2026-150138) | Medium | 6.5 | An out-of-bounds read flaw was found in GStreamer's MXF demuxer (mxfdemux) in gst-plugins-bad. When parsing a descripti… |
| 2026-12-12 01:17:10 | [CVE-2026-150139](https://nvd.nist.gov/vuln/detail/CVE-2026-150139) | High | 8.1 | An integer overflow flaw was found in GStreamer's IIR equalizer plugins (gst-plugins-good before 1.28.10). Processing a… |
| 2026-12-12 01:17:10 | [CVE-2026-150504](https://nvd.nist.gov/vuln/detail/CVE-2026-150504) | Critical | 9.2 | Wizarr 2025.7.5 before 2026.12.0 contains an authentication bypass vulnerability that allows attackers knowing an admin… |
| 2026-12-12 01:17:10 | [CVE-2026-150505](https://nvd.nist.gov/vuln/detail/CVE-2026-150505) | High | 8.7 | Cockpit CMS before 2.14.2 contains an unrestricted file upload vulnerability in modules/Assets/bootstrap.php that allow… |
| 2026-12-12 01:17:10 | [CVE-2026-150506](https://nvd.nist.gov/vuln/detail/CVE-2026-150506) | Medium | 5.1 | Cockpit CMS before 2.14.2 contains a stored cross-site scripting vulnerability in lib/SVGSanitizer.php that allows auth… |
| 2026-12-12 01:17:10 | [CVE-2026-150507](https://nvd.nist.gov/vuln/detail/CVE-2026-150507) | High | 7.0 | Leafmap 0.17.1 before 0.64.8 contains an insecure deserialization vulnerability in maxar_items() in leafmap/stac.py tha… |
| 2026-12-12 01:17:11 | [CVE-2026-150509](https://nvd.nist.gov/vuln/detail/CVE-2026-150509) | Medium | 5.3 | Komodo before 2.4.0 contains a missing authorization vulnerability that allows Read-level users to obtain resource webh… |
| 2026-12-12 01:17:11 | [CVE-2026-150510](https://nvd.nist.gov/vuln/detail/CVE-2026-150510) | Medium | 5.3 | OneDev 17.2.6 before 17.2.9 contains a missing authorization vulnerability in AccessTokenAuthorizationResource that let… |
| 2026-12-12 01:17:11 | [CVE-2026-150511](https://nvd.nist.gov/vuln/detail/CVE-2026-150511) | High | 8.7 | Wiki.js 3.0.0 before 3.3.1 contains a link following vulnerability in the Git storage module that allows attackers with… |
| 2026-12-12 01:17:11 | [CVE-2026-150512](https://nvd.nist.gov/vuln/detail/CVE-2026-150512) | Medium | 6.9 | Tandoor Recipes before 2.7.4 contains an information disclosure vulnerability in cookbook/serializer.py that allows una… |
| 2026-12-12 01:17:11 | [CVE-2026-150513](https://nvd.nist.gov/vuln/detail/CVE-2026-150513) | High | 8.6 | Luzifer nginx-sso before 0.27.8 contains an incorrect authorization vulnerability that allows authenticated users to by… |
| 2026-12-12 01:17:11 | [CVE-2026-150508](https://nvd.nist.gov/vuln/detail/CVE-2026-150508) | Medium | 6.9 | RapidChat before 1.0.1 contains an information exposure vulnerability in rapidchat_guest_conversations() in main/ajax-g… |
| 2026-12-12 01:17:12 | [CVE-2026-150514](https://nvd.nist.gov/vuln/detail/CVE-2026-150514) | Critical | 9.4 | Wollomatic socket-proxy 1.8.0 before 1.13.0 contains an incorrect authorization vulnerability that allows permitted cli… |
| 2026-12-12 01:17:12 | [CVE-2026-150515](https://nvd.nist.gov/vuln/detail/CVE-2026-150515) | High | 8.6 | Hacdias WebDAV before 5.14.2 contains an authorization bypass vulnerability that allows users to evade path rules becau… |
| 2026-12-12 01:17:12 | [CVE-2026-150516](https://nvd.nist.gov/vuln/detail/CVE-2026-150516) | High | 8.6 | Hacdias WebDAV 5.14.2 before 5.15.1 contains an incorrect authorization vulnerability in UserPermissions.allowedAt in l… |
| 2026-12-12 01:17:12 | [CVE-2026-3886](https://nvd.nist.gov/vuln/detail/CVE-2026-3886) | Medium | 6.5 | A flaw was found in QEMU's virtio-gpu device. The calc_image_hostmem() function computes image buffer size using 32-bit… |
| 2026-12-12 01:17:12 | [CVE-2026-96516](https://nvd.nist.gov/vuln/detail/CVE-2026-96516) | Medium | 6.6 | A flaw was found in scap-security-guide (ComplianceAsCode/content). Several bash remediation scripts that set file perm… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
