# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-11 19:18 UTC

New CVEs published between 2026-12-11 18:19 UTC and 2026-12-11 19:18 UTC.

[Full CSV](data/new-cves-2026-12-11T19-18-34-192464Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-11 18:22:07 | [CVE-2026-125936](https://nvd.nist.gov/vuln/detail/CVE-2026-125936) | Critical | 9.5 | In Sungrow Logger1000A, a privileged service account uses a predictable password-generation mechanism. If the account i… |
| 2026-12-11 18:22:07 | [CVE-2026-125937](https://nvd.nist.gov/vuln/detail/CVE-2026-125937) | Critical | 9.3 | In Sungrow Logger1000A, an authenticated attacker may be able to upload and install a malicious firmware package, resul… |
| 2026-12-11 18:22:07 | [CVE-2026-125938](https://nvd.nist.gov/vuln/detail/CVE-2026-125938) | Critical | 9.9 | In Sungrow Logger1000A, the password recovery mechanism relies on hardcoded cryptographic material and predictable inpu… |
| 2026-12-11 18:22:10 | [CVE-2026-126927](https://nvd.nist.gov/vuln/detail/CVE-2026-126927) | High | 7.3 | Dynon SkyView includes a privileged local command service that executes commands without authenticating the caller, whi… |
| 2026-12-11 18:22:10 | [CVE-2026-126928](https://nvd.nist.gov/vuln/detail/CVE-2026-126928) | High | 7.7 | Dynon SkyView exposes a network console that executes input through a scripting interpreter without authentication and… |
| 2026-12-11 18:22:10 | [CVE-2026-126929](https://nvd.nist.gov/vuln/detail/CVE-2026-126929) | High | 8.7 | Dynon SkyView runs a network file service that is enabled by default and performs no authentication, which could allow… |
| 2026-12-11 18:22:10 | [CVE-2026-126930](https://nvd.nist.gov/vuln/detail/CVE-2026-126930) | High | 8.4 | Dynon SkyView applies no software interlock on the autopilot servo command path, which could allow an attacker who has… |
| 2026-12-11 18:22:28 | [CVE-2026-129313](https://nvd.nist.gov/vuln/detail/CVE-2026-129313) | Medium | 6.3 | Enclave is a secure JavaScript sandbox designed for safe AI agent code execution. Prior to 2.19.0, when the reference s… |
| 2026-12-11 18:23:11 | [CVE-2026-136492](https://nvd.nist.gov/vuln/detail/CVE-2026-136492) | Medium | 6.5 | PostgreSQL Anonymizer contains a vulnerability that allows a masked role to read the authentic data when transparent dy… |
| 2026-12-11 18:23:11 | [CVE-2026-136493](https://nvd.nist.gov/vuln/detail/CVE-2026-136493) | Medium | 6.8 | PostgreSQL Anonymizer contains a vulnerability that allows a user who owns a table, or a database, to inject arbitrary… |
| 2026-12-11 18:23:11 | [CVE-2026-136494](https://nvd.nist.gov/vuln/detail/CVE-2026-136494) | Critical | 9.9 | PostgreSQL Anonymizer contains a vulnerability that allows any login role to execute arbitrary code with the privileges… |
| 2026-12-11 18:23:11 | [CVE-2026-136495](https://nvd.nist.gov/vuln/detail/CVE-2026-136495) | Medium | 4.3 | PostgreSQL Anonymizer contains a vulnerability that allows masked roles to run RESTRICTED functions, such as anon.hash(… |
| 2026-12-11 18:23:12 | [CVE-2026-136496](https://nvd.nist.gov/vuln/detail/CVE-2026-136496) | Medium | 5.7 | PostgreSQL Anonymizer contains a vulnerability that exposes the statistics of masked columns and the secret salt to mas… |
| 2026-12-11 18:23:12 | [CVE-2026-136498](https://nvd.nist.gov/vuln/detail/CVE-2026-136498) | Critical | 9.9 | PostgreSQL Anonymizer provides SECURITY DEFINER functions, owned by the role that installed the extension and executabl… |
| 2026-12-11 18:23:55 | [CVE-2026-144168](https://nvd.nist.gov/vuln/detail/CVE-2026-144168) | High | 8.8 | Incorrect Privilege Assignment vulnerability in axew3.com WP w3all phpBB wp-w3all-phpbb-integration allows Privilege Es… |
| 2026-12-11 18:24:11 | [CVE-2026-148128](https://nvd.nist.gov/vuln/detail/CVE-2026-148128) | High | 8.8 | Cross-Site Request Forgery (CSRF) vulnerability in Josh Kohlbach SaveTo Wishlist Lite saveto-wishlist-lite-for-woocomme… |
| 2026-12-11 18:24:11 | [CVE-2026-148129](https://nvd.nist.gov/vuln/detail/CVE-2026-148129) | High | 8.8 | Cross-Site Request Forgery (CSRF) vulnerability in tychesoftwares Order Delivery Date for WooCommerce order-delivery-da… |
| 2026-12-11 18:24:19 | [CVE-2026-81874](https://nvd.nist.gov/vuln/detail/CVE-2026-81874) | High | 7.2 | KeyGuard Express provides API key authentication, rate limiting, and abuse prevention as Express.js middleware. Prior t… |
| 2026-12-11 18:24:21 | [CVE-2026-85735](https://nvd.nist.gov/vuln/detail/CVE-2026-85735) | High | 7.7 | mcp-shell-server provides an MCP server for allowlisted shell command execution with argument validation and audit logg… |
| 2026-12-11 19:18:20 | [CVE-2026-72002](https://nvd.nist.gov/vuln/detail/CVE-2026-72002) | High | 8.7 | Homarr from 1.65.0 prior to 2.5.0 contains a cross-site request forgery vulnerability in the MCP OAuth authorization en… |
| 2026-12-11 19:18:21 | [CVE-2026-82534](https://nvd.nist.gov/vuln/detail/CVE-2026-82534) | Medium | 6.9 | OpenSign from 2.3.2 through 3.3.1 contains a missing authorization vulnerability in the declinedoc Parse cloud function… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
