# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-20 23:18 UTC

New CVEs published between 2026-12-20 22:20 UTC and 2026-12-20 23:18 UTC.

[Full CSV](data/new-cves-2026-12-20T23-18-57-3108Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-20 22:44:22 | [CVE-2026-72504](https://nvd.nist.gov/vuln/detail/CVE-2026-72504) |  |  | Gitea accepted a push mirror address with an `http:` scheme and no host name as a remote URL, but the LFS step of the m… |
| 2026-12-20 22:51:39 | [CVE-2026-78035](https://nvd.nist.gov/vuln/detail/CVE-2026-78035) |  |  | The Gitea Terraform state registry granted read access to a state to anyone who could see the state's owner. For public… |
| 2026-12-20 23:04:31 | [CVE-2026-85461](https://nvd.nist.gov/vuln/detail/CVE-2026-85461) | High | 7.5 | A flaw was found in quay-builder where a registration JSON Web Token (JWT), used for authenticating the builder, is log… |
| 2026-12-20 23:04:31 | [CVE-2026-85462](https://nvd.nist.gov/vuln/detail/CVE-2026-85462) | High | 8.7 | A flaw was found in quay-operator. When the operator is installed in AllNamespaces mode, its permissions are elevated t… |
| 2026-12-20 23:04:31 | [CVE-2026-85463](https://nvd.nist.gov/vuln/detail/CVE-2026-85463) | High | 7.6 | A flaw was found in the quay-operator. A low-privileged user, by creating a QuayRegistry, can manipulate the operator t… |
| 2026-12-20 23:04:32 | [CVE-2026-85470](https://nvd.nist.gov/vuln/detail/CVE-2026-85470) | High | 7.1 | A flaw was found in quay/quay-builder-qemu. The entrypoint script incorrectly enables shell xtrace (`set -x`), which ca… |
| 2026-12-20 23:04:32 | [CVE-2026-85472](https://nvd.nist.gov/vuln/detail/CVE-2026-85472) | High | 8.6 | A flaw was found in Quay. The proxy-cache client and repository mirror worker do not properly validate the WWW-Authenti… |
| 2026-12-20 23:04:59 | [CVE-2026-85754](https://nvd.nist.gov/vuln/detail/CVE-2026-85754) | High | 7.5 | Appcircle Cache Pull downloads cache from Appcircle and extracts files and folders to source locations. Prior to versio… |
| 2026-12-20 23:04:59 | [CVE-2026-85755](https://nvd.nist.gov/vuln/detail/CVE-2026-85755) | High | 7.5 | Appcircle Cache Pull downloads cache from Appcircle and extracts files and folders to source locations. Prior to versio… |
| 2026-12-20 23:05:27 | [CVE-2026-86036](https://nvd.nist.gov/vuln/detail/CVE-2026-86036) | Critical | 10.0 | WeeChat (Wee Enhanced Environment for Chat) is a free chat client. In versions 4.3.0 through 4.9.3, WeeChat's relay pas… |
| 2026-12-20 23:16:05 | [CVE-2026-91974](https://nvd.nist.gov/vuln/detail/CVE-2026-91974) | Critical | 9.3 | xoa-updater before 0.53.0, the Xen Orchestra Appliance update service, lacks authentication on the /api/updater WebSock… |
| 2026-12-20 23:16:05 | [CVE-2026-91975](https://nvd.nist.gov/vuln/detail/CVE-2026-91975) | High | 8.7 | xoa-updater before 0.53.0 in Xen Orchestra Appliance uses the vm-data/system-account-xoa-password XenStore entry to set… |
| 2026-12-20 23:16:05 | [CVE-2026-91976](https://nvd.nist.gov/vuln/detail/CVE-2026-91976) | Critical | 9.2 | Xen Orchestra xo-server-auth-ldap before 0.10.14 contains an authentication bypass vulnerability that allows remote att… |
| 2026-12-20 23:16:05 | [CVE-2026-91977](https://nvd.nist.gov/vuln/detail/CVE-2026-91977) | High | 7.1 | ZeroClaw through 0.9.0 contains a path traversal vulnerability in the shell tool's path check (SecurityPolicy::forbidde… |
| 2026-12-20 23:16:06 | [CVE-2026-91978](https://nvd.nist.gov/vuln/detail/CVE-2026-91978) | Medium | 6.0 | FreeRDP 3.0.0 before 3.34.0 contains a heap-based buffer overflow in freerdp_dsp_encode_ima_adpcm() because the IMA ADP… |
| 2026-12-20 23:16:29 | [CVE-2026-92292](https://nvd.nist.gov/vuln/detail/CVE-2026-92292) |  |  | Net::SSLeay::Handle versions before 2.00 for Perl allow CRLF injection into the proxy CONNECT request via the host name… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
