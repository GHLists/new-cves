# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-24 21:20 UTC

New CVEs published between 2026-12-24 20:18 UTC and 2026-12-24 21:20 UTC.

[Full CSV](data/new-cves-2026-12-24T21-20-25-411784Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-24 20:19:24 | [CVE-2026-124757](https://nvd.nist.gov/vuln/detail/CVE-2026-124757) | High | 7.8 | A flaw was found in needrestart. An unprivileged local attacker can exploit this vulnerability to achieve privilege esc… |
| 2026-12-24 20:19:29 | [CVE-2026-159275](https://nvd.nist.gov/vuln/detail/CVE-2026-159275) | Low | 2.1 | A vulnerability has been found in bwyxy xy-service-out up to 12da270da8358a5cf6caf64dd705342cfa979692. This affects the… |
| 2026-12-24 20:19:30 | [CVE-2026-159282](https://nvd.nist.gov/vuln/detail/CVE-2026-159282) | Medium | 5.5 | A vulnerability was determined in Canner WrenAI GenBI Classic up to 0.29.2. Affected is the function handler of the fil… |
| 2026-12-24 20:19:30 | [CVE-2026-159283](https://nvd.nist.gov/vuln/detail/CVE-2026-159283) | Medium | 5.5 | A vulnerability was identified in Canner WrenAI GenBI Classic up to 0.29.2. Affected by this vulnerability is the funct… |
| 2026-12-24 20:19:30 | [CVE-2026-159594](https://nvd.nist.gov/vuln/detail/CVE-2026-159594) | High | 7.4 | A flaw was found in bluez. An integer overflow exists in encode_pdu() within src/shared/att.c when calculating the outg… |
| 2026-12-24 20:19:30 | [CVE-2026-159595](https://nvd.nist.gov/vuln/detail/CVE-2026-159595) | Medium | 5.8 | A flaw was found in BlueZ's Service Discovery Protocol (SDP) record serializer (sdp_gen_record_pdu()). The two-pass ser… |
| 2026-12-24 20:19:31 | [CVE-2026-159600](https://nvd.nist.gov/vuln/detail/CVE-2026-159600) | Low | 2.3 | A missing authorization check in the Ops Manager Performance Advisor component may allow an authenticated user with rea… |
| 2026-12-24 21:17:59 | [CVE-2021-4483](https://nvd.nist.gov/vuln/detail/CVE-2021-4483) |  |  | Net::Netmask versions before 2.0000 for Perl accept IPv4 octets that are not decimal numbers in match, findNetblock and… |
| 2026-12-24 21:18:01 | [CVE-2026-157853](https://nvd.nist.gov/vuln/detail/CVE-2026-157853) |  |  | Net::Netmask versions from 1.9104 before 3.000 for Perl accept malformed IPv6 addresses and match them against network… |
| 2026-12-24 21:18:01 | [CVE-2026-157854](https://nvd.nist.gov/vuln/detail/CVE-2026-157854) |  |  | Net::Netmask versions from 1.9104 before 3.000 for Perl report IPv4 addresses as contained in IPv6 blocks, and the reve… |
| 2026-12-24 21:18:01 | [CVE-2026-157855](https://nvd.nist.gov/vuln/detail/CVE-2026-157855) |  |  | Net::Netmask versions from 1.9104 before 3.000 for Perl report uppercase IPv6 addresses as outside a block in contains,… |
| 2026-12-24 21:18:02 | [CVE-2026-157856](https://nvd.nist.gov/vuln/detail/CVE-2026-157856) |  |  | Net::Netmask versions from 1.9104 before 3.000 for Perl convert IPv6 addresses with a dotted-quad tail to a different a… |
| 2026-12-24 21:18:02 | [CVE-2026-158683](https://nvd.nist.gov/vuln/detail/CVE-2026-158683) |  |  | Net::Netmask versions from 2.0001 before 3.000 for Perl remove the 0.0.0.0/0 entry from a block table when deleteNetblo… |
| 2026-12-24 21:18:02 | [CVE-2026-158684](https://nvd.nist.gov/vuln/detail/CVE-2026-158684) |  |  | Net::Netmask versions before 3.000 for Perl allow memory exhaustion when enumerate is called on an invalid block. Net::… |
| 2026-12-24 21:18:02 | [CVE-2026-158685](https://nvd.nist.gov/vuln/detail/CVE-2026-158685) |  |  | Net::Netmask versions from 1.9104 before 3.000 for Perl accept malformed IPv6 addresses in range2cidrlist and return bl… |
| 2026-12-24 21:18:02 | [CVE-2026-158686](https://nvd.nist.gov/vuln/detail/CVE-2026-158686) |  |  | Net::Netmask versions from 1.9104 before 3.000 for Perl report stored IPv6 blocks as absent in checkNetblock, so a deny… |
| 2026-12-24 21:18:02 | [CVE-2026-158687](https://nvd.nist.gov/vuln/detail/CVE-2026-158687) |  |  | Net::Netmask versions before 3.000 for Perl allow memory exhaustion because checkNetblock adds a table entry for each b… |
| 2026-12-24 21:18:02 | [CVE-2026-158688](https://nvd.nist.gov/vuln/detail/CVE-2026-158688) |  |  | Net::Netmask versions before 3.000 for Perl create 0.0.0.0/0 from a malformed hexadecimal netmask. Net::Netmask parses,… |
| 2026-12-24 21:18:02 | [CVE-2026-158689](https://nvd.nist.gov/vuln/detail/CVE-2026-158689) |  |  | Net::Netmask versions before 3.000 for Perl accept addresses and network blocks with a trailing newline. Net::Netmask p… |
| 2026-12-24 21:18:02 | [CVE-2026-158691](https://nvd.nist.gov/vuln/detail/CVE-2026-158691) |  |  | Net::Netmask versions before 3.000 for Perl accept IPv4 addresses with trailing dots in match, findNetblock and range2c… |
| 2026-12-24 21:18:03 | [CVE-2026-159284](https://nvd.nist.gov/vuln/detail/CVE-2026-159284) | Low | 2.1 | A security flaw has been discovered in Canner WrenAI GenBI Classic up to 0.29.2. Affected by this issue is some unknown… |
| 2026-12-24 21:18:03 | [CVE-2026-159285](https://nvd.nist.gov/vuln/detail/CVE-2026-159285) | Medium | 5.5 | A weakness has been identified in Canner WrenAI GenBI Classic 0.29.2. This affects the function get_ask_result of the f… |
| 2026-12-24 21:18:03 | [CVE-2026-159286](https://nvd.nist.gov/vuln/detail/CVE-2026-159286) | Medium | 5.5 | A security vulnerability has been detected in Canner WrenAI GenBI Classic 0.29.2. This vulnerability affects the functi… |
| 2026-12-24 21:18:03 | [CVE-2026-159290](https://nvd.nist.gov/vuln/detail/CVE-2026-159290) | Low | 2.1 | A vulnerability was found in Tencent APIJSON up to 8.4.4. The impacted element is an unknown function of the file Abstr… |
| 2026-12-24 21:18:04 | [CVE-2026-159553](https://nvd.nist.gov/vuln/detail/CVE-2026-159553) | Medium | 5.3 | Argo Workflows 4.0.0 before 4.0.18 and 4.1.0 before 4.1.9 contains an authorization flaw in the cron controller, which… |
| 2026-12-24 21:18:04 | [CVE-2026-159554](https://nvd.nist.gov/vuln/detail/CVE-2026-159554) | Medium | 5.3 | Argo Workflows 4.0.0 before 4.0.18 and 4.1.0 before 4.1.9, when templateReferencing is Strict or Secure, does not valid… |
| 2026-12-24 21:18:04 | [CVE-2026-159555](https://nvd.nist.gov/vuln/detail/CVE-2026-159555) | High | 7.1 | Argo Workflows 4.0.0 before 4.0.17 and 4.1.0 before 4.1.8 contains a resource exhaustion vulnerability in ReceiveEvent,… |
| 2026-12-24 21:18:04 | [CVE-2026-159556](https://nvd.nist.gov/vuln/detail/CVE-2026-159556) | High | 7.1 | Argo Workflows 3.x from 3.0.0, 4.0.0 before 4.0.17, and 4.1.0 before 4.1.8 contains a nil pointer dereference in Workfl… |
| 2026-12-24 21:18:04 | [CVE-2026-159557](https://nvd.nist.gov/vuln/detail/CVE-2026-159557) | Medium | 6.3 | Argo Workflows 4.0.0 before 4.0.17 and 4.1.0 before 4.1.8 contains an information disclosure vulnerability in getArtifa… |
| 2026-12-24 21:18:05 | [CVE-2026-159558](https://nvd.nist.gov/vuln/detail/CVE-2026-159558) | Medium | 6.8 | Argo Workflows 3.4.0 through 3.7.18, 4.0.0 before 4.0.17, and 4.1.0 before 4.1.8 contains a path traversal vulnerabilit… |
| 2026-12-24 21:18:05 | [CVE-2026-159559](https://nvd.nist.gov/vuln/detail/CVE-2026-159559) | Medium | 5.3 | Argo Workflows 4.0.0 before 4.0.17 and 4.1.0 before 4.1.8 exposes sprig.getHostByName in workflow expressions, letting… |
| 2026-12-24 21:18:05 | [CVE-2026-159560](https://nvd.nist.gov/vuln/detail/CVE-2026-159560) | Medium | 5.3 | Argo Workflows 3.0.0 and later 3.x releases, 4.0.0 before 4.0.12, and 4.1.0 before 4.1.4 contain an information disclos… |
| 2026-12-24 21:18:05 | [CVE-2026-159561](https://nvd.nist.gov/vuln/detail/CVE-2026-159561) | Medium | 6.9 | Argo Workflows 3.0.0 and later 3.x, 4.0.0 before 4.0.12, and 4.1.0 before 4.1.4 do not verify client tokens in --auth-m… |
| 2026-12-24 21:18:05 | [CVE-2026-159562](https://nvd.nist.gov/vuln/detail/CVE-2026-159562) | Critical | 9.4 | Argo CD 1.8.0 before 3.4.19, 3.5.0 before 3.5.13, and 3.6.0 before 3.6.7 lets the repo-server, and the commit-server wh… |
| 2026-12-24 21:18:05 | [CVE-2026-159564](https://nvd.nist.gov/vuln/detail/CVE-2026-159564) | Critical | 9.4 | Argo CD from 2.1.0 before 3.4.19, 3.5.13, and 3.6.7 contains an argument injection vulnerability that allows authentica… |
| 2026-12-24 21:18:06 | [CVE-2026-159565](https://nvd.nist.gov/vuln/detail/CVE-2026-159565) | High | 7.1 | Argo CD from 1.5.0 before 3.4.15, 3.5.x before 3.5.9, and 3.6.x before 3.6.3 passes spec.source.helm.releaseName to Hel… |
| 2026-12-24 21:18:06 | [CVE-2026-159566](https://nvd.nist.gov/vuln/detail/CVE-2026-159566) | High | 8.7 | Argo CD from 0.5.0 before 3.4.15, 3.5.0 before 3.5.9, and 3.6.0 before 3.6.3 contains a nil pointer dereference in argo… |
| 2026-12-24 21:18:06 | [CVE-2026-159567](https://nvd.nist.gov/vuln/detail/CVE-2026-159567) | High | 7.0 | Argo CD 3.2.12 before 3.3.0, 3.3.10 before 3.3.14, 3.4.2 before 3.4.7, and 3.5.0 before 3.5.1 contains an information d… |
| 2026-12-24 21:18:06 | [CVE-2026-159568](https://nvd.nist.gov/vuln/detail/CVE-2026-159568) | Critical | 9.3 | Argo CD from 1.2.0 before 3.4.19, 3.5.x before 3.5.13, and 3.6.x before 3.6.7 contains a stored cross-site scripting vu… |
| 2026-12-24 21:18:06 | [CVE-2026-159569](https://nvd.nist.gov/vuln/detail/CVE-2026-159569) | High | 7.1 | Argo CD 3.1.0 before 3.3.15, 3.4.0 before 3.4.10, 3.5.0 before 3.5.4, and 3.6.0-rc1 before 3.6.0-rc2 reads OCI image ma… |
| 2026-12-24 21:18:07 | [CVE-2026-159570](https://nvd.nist.gov/vuln/detail/CVE-2026-159570) | High | 8.3 | Argo CD 2.x from 2.14.0, 3.x before 3.4.15, 3.5.x before 3.5.9, and 3.6.x before 3.6.3 contain an authorization flaw wh… |
| 2026-12-24 21:18:07 | [CVE-2026-159571](https://nvd.nist.gov/vuln/detail/CVE-2026-159571) | High | 8.8 | Argo CD from 2.9.0 before 3.4.19, 3.5.13, and 3.6.7 forwards client-supplied identity and target cluster headers to pro… |
| 2026-12-24 21:18:07 | [CVE-2026-159572](https://nvd.nist.gov/vuln/detail/CVE-2026-159572) | High | 8.4 | Argo CD 2.4.0 and later 2.x releases, 3.x before 3.3.16, 3.4.x before 3.4.11, 3.5.x before 3.5.5, and 3.6.0-rc1 and 3.6… |
| 2026-12-24 21:18:07 | [CVE-2026-159573](https://nvd.nist.gov/vuln/detail/CVE-2026-159573) | Low | 2.3 | Argo CD 2.7.0 before 3.3.15, 3.4.x before 3.4.10, 3.5.x before 3.5.4, and 3.6.0-rc1 has an incorrect authorization flaw… |
| 2026-12-24 21:18:07 | [CVE-2026-159574](https://nvd.nist.gov/vuln/detail/CVE-2026-159574) | High | 8.9 | Argo CD 3.1.0 before 3.4.15, 3.5.0 before 3.5.9, and 3.6.0 before 3.6.3 contains a credential exposure vulnerability th… |
| 2026-12-24 21:18:08 | [CVE-2026-159575](https://nvd.nist.gov/vuln/detail/CVE-2026-159575) | High | 8.2 | Argo CD 0.3.3 before 3.4.15, 3.5.0 before 3.5.9, and 3.6.0 before 3.6.3 writes the generated Dex configuration, with al… |
| 2026-12-24 21:18:08 | [CVE-2026-159576](https://nvd.nist.gov/vuln/detail/CVE-2026-159576) | High | 7.1 | Argo CD 2.8.0 before 3.4.15, 3.5.x before 3.5.9, and 3.6.x before 3.6.3 contains an authorization bypass because the AP… |
| 2026-12-24 21:18:08 | [CVE-2026-159577](https://nvd.nist.gov/vuln/detail/CVE-2026-159577) | High | 8.7 | Argo CD from 0.4.0 before 3.1.0 contains an improper array index validation in getURLRegex in util/webhook, which index… |
| 2026-12-24 21:18:08 | [CVE-2026-159578](https://nvd.nist.gov/vuln/detail/CVE-2026-159578) | Medium | 5.3 | Argo CD from 2.2.0 before 2.13.0 exposes unauthenticated Go pprof endpoints under /debug/pprof/ on the application cont… |
| 2026-12-24 21:18:08 | [CVE-2026-159579](https://nvd.nist.gov/vuln/detail/CVE-2026-159579) | High | 8.3 | Argo CD 2.4.0 and later 2.x versions, 3.x before 3.3.19, 3.4.x before 3.4.13, 3.5.x before 3.5.7, and 3.6.0 pre-release… |
| 2026-12-24 21:18:09 | [CVE-2026-159580](https://nvd.nist.gov/vuln/detail/CVE-2026-159580) | Critical | 9.0 | Argo CD from 2.8.0 before 2.10.0 fails to enforce the --allowed-scm-providers allowlist for Bitbucket Cloud and Azure D… |
| 2026-12-24 21:18:09 | [CVE-2026-159581](https://nvd.nist.gov/vuln/detail/CVE-2026-159581) | High | 7.1 | Argo CD from 1.3.0 before 2.6.13 and 2.7.0 before 2.7.8 adds every registered Helm repository to the Helm configuration… |
| 2026-12-24 21:18:09 | [CVE-2026-159582](https://nvd.nist.gov/vuln/detail/CVE-2026-159582) | Medium | 5.3 | Argo CD 1.8.0 before 2.5.0 contains an improper link resolution vulnerability in the repo-server, which reads parameter… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
