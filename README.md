# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-18 16:20 UTC

New CVEs published between 2026-12-18 15:20 UTC and 2026-12-18 16:20 UTC.

[Full CSV](data/new-cves-2026-12-18T16-20-40-360045Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-18 16:17:53 | [CVE-2026-100410](https://nvd.nist.gov/vuln/detail/CVE-2026-100410) | Medium | 6.1 | Chimera Scan is a cross-platform file forensic triage tool. Versions prior to 1.0.1 insert filenames and other scan-der… |
| 2026-12-18 16:17:53 | [CVE-2026-103143](https://nvd.nist.gov/vuln/detail/CVE-2026-103143) | Medium | 5.9 | HCL AppScan MCP VSCode Extension is affected by a Vulnerable and Outdated Components vulnerability due to its use of th… |
| 2026-12-18 16:17:55 | [CVE-2026-127164](https://nvd.nist.gov/vuln/detail/CVE-2026-127164) | Critical | 9.9 | In LXD, a missing authorization vulnerability allows an authenticated attacker with edit permission on a profile in an… |
| 2026-12-18 16:17:56 | [CVE-2026-127165](https://nvd.nist.gov/vuln/detail/CVE-2026-127165) | High | 8.7 | In LXD, an argument injection vulnerability allows an authenticated attacker with backup or image creation permission t… |
| 2026-12-18 16:17:58 | [CVE-2026-135362](https://nvd.nist.gov/vuln/detail/CVE-2026-135362) | High | 7.5 | OS command injection in the Fish shell completion of the LXC command-line client in LXD allows an attacker operating a… |
| 2026-12-18 16:17:58 | [CVE-2026-135364](https://nvd.nist.gov/vuln/detail/CVE-2026-135364) | High | 8.3 | Improper certificate validation in the LXC client in LXD allows a remote attacker to capture an active certificate-add… |
| 2026-12-18 16:17:58 | [CVE-2026-135366](https://nvd.nist.gov/vuln/detail/CVE-2026-135366) | High | 7.5 | OS command injection in the PowerShell completion of the LXC command-line client in LXD allows an attacker operating a… |
| 2026-12-18 16:17:58 | [CVE-2026-135371](https://nvd.nist.gov/vuln/detail/CVE-2026-135371) | High | 8.3 | Improper certificate validation in the lxd-convert import tool in LXD allows an unauthenticated on-path attacker to cap… |
| 2026-12-18 16:18:00 | [CVE-2026-146857](https://nvd.nist.gov/vuln/detail/CVE-2026-146857) | High | 7.2 | A vulnerability in the Audio, Web and Video Conferencing (AWV) component of Mitel MiCollab through 10.3 (10.3.0.18) cou… |
| 2026-12-18 16:18:00 | [CVE-2026-146859](https://nvd.nist.gov/vuln/detail/CVE-2026-146859) | High | 7.2 | A command injection vulnerability in the Audio, Web, and Video Conferencing (AWV) component of Mitel MiCollab through 1… |
| 2026-12-18 16:18:00 | [CVE-2026-146879](https://nvd.nist.gov/vuln/detail/CVE-2026-146879) | Medium | 6.5 | A use of hard-coded credentials vulnerability in the Audio, Web and Video Conferencing (AWV) component of Mitel MiColla… |
| 2026-12-18 16:18:01 | [CVE-2026-146888](https://nvd.nist.gov/vuln/detail/CVE-2026-146888) | Critical | 9.0 | A command injection vulnerability in the Audio, Web, and Video (AWV) conferencing component of Mitel MiCollab through 1… |
| 2026-12-18 16:18:01 | [CVE-2026-150243](https://nvd.nist.gov/vuln/detail/CVE-2026-150243) | Medium | 6.9 | Melhor Envio (Cotação de Fretes) plugin for WordPress versions 3.2.0 and prior contains a missing authorization vulnera… |
| 2026-12-18 16:18:11 | [CVE-2026-153031](https://nvd.nist.gov/vuln/detail/CVE-2026-153031) | High | 7.2 | Authorization bypass through user-controlled key in instance snapshot deletion in LXD allows an authenticated user with… |
| 2026-12-18 16:18:11 | [CVE-2026-153033](https://nvd.nist.gov/vuln/detail/CVE-2026-153033) | Critical | 9.9 | Incorrect permission assignment for critical resource in the migration rsync receiver in LXD allows an authenticated us… |
| 2026-12-18 16:18:11 | [CVE-2026-153034](https://nvd.nist.gov/vuln/detail/CVE-2026-153034) | Critical | 9.9 | OS command injection in xtables firewall rule teardown in LXD allows an authenticated user with container creation perm… |
| 2026-12-18 16:18:11 | [CVE-2026-153038](https://nvd.nist.gov/vuln/detail/CVE-2026-153038) | High | 8.8 | Improper certificate validation in PKI client certificate verification in LXD allows a remote client with a revoked cer… |
| 2026-12-18 16:18:11 | [CVE-2026-153039](https://nvd.nist.gov/vuln/detail/CVE-2026-153039) | High | 8.1 | Authentication bypass by spoofing in bridge MAC filtering in LXD allows an instance on a shared bridge with `security.m… |
| 2026-12-18 16:18:12 | [CVE-2026-153040](https://nvd.nist.gov/vuln/detail/CVE-2026-153040) | High | 8.3 | Cross-site request forgery (CSRF) in API Sec-Fetch-Site header validation in LXD allows an unauthenticated remote attac… |
| 2026-12-18 16:18:12 | [CVE-2026-153047](https://nvd.nist.gov/vuln/detail/CVE-2026-153047) | Critical | 9.9 | Improper authorization in OVN network configuration in LXD allows an authenticated user in a restricted project to hija… |
| 2026-12-18 16:18:12 | [CVE-2026-153048](https://nvd.nist.gov/vuln/detail/CVE-2026-153048) | High | 8.8 | Improper privilege management and time-of-check time-of-use (TOCTOU) race conditions in root-privileged helper processe… |
| 2026-12-18 16:18:12 | [CVE-2026-153049](https://nvd.nist.gov/vuln/detail/CVE-2026-153049) | High | 7.7 | Allocation of resources without limits or throttling in project limit enforcement in LXD allows an authenticated user i… |
| 2026-12-18 16:18:12 | [CVE-2026-153050](https://nvd.nist.gov/vuln/detail/CVE-2026-153050) | Critical | 9.9 | Improper authorization in network device (NIC) handling in LXD allows an authenticated user in a restricted project to… |
| 2026-12-18 16:18:12 | [CVE-2026-153051](https://nvd.nist.gov/vuln/detail/CVE-2026-153051) | Critical | 9.9 | Improper privilege management and link following in disk devices and user namespace ID mapping in LXD allow an authenti… |
| 2026-12-18 16:18:13 | [CVE-2026-153053](https://nvd.nist.gov/vuln/detail/CVE-2026-153053) | Critical | 9.9 | Improper authentication, authorization, and certificate validation in LXD allow a restricted client to bypass project i… |
| 2026-12-18 16:18:13 | [CVE-2026-153054](https://nvd.nist.gov/vuln/detail/CVE-2026-153054) | Critical | 9.9 | Path traversal, symlink following, and race conditions in instance and volume imports, migrations, and refreshes in LXD… |
| 2026-12-18 16:18:13 | [CVE-2026-153055](https://nvd.nist.gov/vuln/detail/CVE-2026-153055) | High | 7.7 | Uncaught exception in request and instance configuration handling in LXD allows a user with access to a restricted proj… |
| 2026-12-18 16:18:13 | [CVE-2026-153056](https://nvd.nist.gov/vuln/detail/CVE-2026-153056) | Critical | 9.9 | Improper authorization and race conditions in restricted project validation in LXD allow an authenticated user in a res… |
| 2026-12-18 16:18:13 | [CVE-2026-153057](https://nvd.nist.gov/vuln/detail/CVE-2026-153057) | High | 7.7 | Uncontrolled resource consumption in request, image, and guest data handling in LXD allows a restricted-project user, l… |
| 2026-12-18 16:18:14 | [CVE-2026-154256](https://nvd.nist.gov/vuln/detail/CVE-2026-154256) | Low | 2.1 | When a ticket holder opens the ticket page of a ticket that allows the ticket holder to make changes to the composition… |
| 2026-12-18 16:18:14 | [CVE-2026-154257](https://nvd.nist.gov/vuln/detail/CVE-2026-154257) | Medium | 4.6 | Bank imports can be performed for one specific event or across all events of an organizer. In the backend, a user with… |
| 2026-12-18 16:18:14 | [CVE-2026-154258](https://nvd.nist.gov/vuln/detail/CVE-2026-154258) | Medium | 5.0 | When events use a different domain than the organizer page, customer account login is performed in a pop-up window on t… |
| 2026-12-18 16:18:14 | [CVE-2026-154259](https://nvd.nist.gov/vuln/detail/CVE-2026-154259) | Low | 2.7 | Our payment integration with Adyen did not properly validate webhook notifications. When only production mode is set up… |
| 2026-12-18 16:18:14 | [CVE-2026-154404](https://nvd.nist.gov/vuln/detail/CVE-2026-154404) | High | 7.1 | WarehousePG (WHPG) 7.2.1 through 7.6.2 are affected by an incorrect authorization vulnerability (CWE-863) in gp_exttabl… |
| 2026-12-18 16:18:14 | [CVE-2026-154405](https://nvd.nist.gov/vuln/detail/CVE-2026-154405) | High | 7.1 | WarehousePG (WHPG) 7.2.1 through 7.6.2 are affected by a NULL pointer dereference (CWE-476) in gp_exttable_fdw, the for… |
| 2026-12-18 16:18:15 | [CVE-2026-155104](https://nvd.nist.gov/vuln/detail/CVE-2026-155104) | Medium | 6.7 | A command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component of Mitel MiCollab through 10… |
| 2026-12-18 16:18:15 | [CVE-2026-155111](https://nvd.nist.gov/vuln/detail/CVE-2026-155111) | High | 8.1 | A vulnerability in the Audio, Web and Video Conferencing (AWV) component of Mitel MiCollab through 10.3 (10.3.0.18) cou… |
| 2026-12-18 16:18:15 | [CVE-2026-155112](https://nvd.nist.gov/vuln/detail/CVE-2026-155112) | High | 8.8 | A command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component of Mitel MiCollab through 10… |
| 2026-12-18 16:18:15 | [CVE-2026-155114](https://nvd.nist.gov/vuln/detail/CVE-2026-155114) | Critical | 9.1 | A command injection vulnerability in the Audio, Web and Video Conferencing (AWV) component of Mitel MiCollab through 10… |
| 2026-12-18 16:18:16 | [CVE-2026-155115](https://nvd.nist.gov/vuln/detail/CVE-2026-155115) | Medium | 5.3 | An arbitrary file upload vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.3… |
| 2026-12-18 16:18:16 | [CVE-2026-155116](https://nvd.nist.gov/vuln/detail/CVE-2026-155116) | High | 7.7 | An improper authentication vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel MiCollab through 10.… |
| 2026-12-18 16:18:19 | [CVE-2026-155335](https://nvd.nist.gov/vuln/detail/CVE-2026-155335) | Medium | 6.7 | Vim is an open source, command line text editor. Prior to 9.2.1542, a crafted spell file with a shared tree node refere… |
| 2026-12-18 16:18:23 | [CVE-2026-155722](https://nvd.nist.gov/vuln/detail/CVE-2026-155722) | High | 7.1 | WarehousePG (WHPG) 7.2.1 through 7.6.2 are affected by an incorrect authorization vulnerability (CWE-863) in gp_exttabl… |
| 2026-12-18 16:18:23 | [CVE-2026-155725](https://nvd.nist.gov/vuln/detail/CVE-2026-155725) | High | 7.5 | ### Summary `MultiPartParser` read the `charset` parameter from a `multipart/form-data` request's `Content-Type` header… |
| 2026-12-18 16:18:23 | [CVE-2026-155726](https://nvd.nist.gov/vuln/detail/CVE-2026-155726) | High | 8.6 | XWiki Platform is a generic wiki platform. The Icon Theme Application is bundled with XWiki Standard and installed by d… |
| 2026-12-18 16:18:24 | [CVE-2026-155732](https://nvd.nist.gov/vuln/detail/CVE-2026-155732) | High | 8.7 | XWiki Platform is a generic wiki platform. The User Mentions Application is bundled with XWiki Standard, so every XWiki… |
| 2026-12-18 16:18:25 | [CVE-2026-63629](https://nvd.nist.gov/vuln/detail/CVE-2026-63629) | High | 7.1 | Glutamate is the source code that powers the imageboard e621.net. Versions prior to 26.07.01-fix.1 accept API credentia… |
| 2026-12-18 16:18:26 | [CVE-2026-74028](https://nvd.nist.gov/vuln/detail/CVE-2026-74028) | Medium | 6.5 | A flaw was found in the image-customization-controller. A remote attacker, by sending concurrent requests to the image… |
| 2026-12-18 16:18:42 | [CVE-2026-94554](https://nvd.nist.gov/vuln/detail/CVE-2026-94554) | High | 7.5 | nfdump is a suite of tools for collecting, processing, and analyzing NetFlow, IPFIX, and sFlow data from network device… |
| 2026-12-18 16:18:42 | [CVE-2026-96621](https://nvd.nist.gov/vuln/detail/CVE-2026-96621) | High | 7.5 | Haraka is a Node.js mail server. Prior to version 1.4.2, Haraka's inbound email header parser uses an unanchored regula… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
