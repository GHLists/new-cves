# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-14 00:19 UTC

New CVEs published between 2026-12-13 23:21 UTC and 2026-12-14 00:19 UTC.

[Full CSV](data/new-cves-2026-12-14T00-19-45-519767Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-14 00:17:47 | [CVE-2026-124547](https://nvd.nist.gov/vuln/detail/CVE-2026-124547) |  |  | Date::Parse versions before 2.37 for Perl take quadratic time to strip nested parenthesised comments in str2time and st… |
| 2026-12-14 00:17:47 | [CVE-2026-124548](https://nvd.nist.gov/vuln/detail/CVE-2026-124548) |  |  | Date::Parse versions before 2.37 for Perl take quadratic time to parse a number followed by a long run of whitespace in… |
| 2026-12-14 00:17:47 | [CVE-2026-129847](https://nvd.nist.gov/vuln/detail/CVE-2026-129847) |  |  | Mail::DKIM2 versions from 0.22 before 0.35 for Perl allow a signed message to be altered without breaking its signature… |
| 2026-12-14 00:17:47 | [CVE-2026-129848](https://nvd.nist.gov/vuln/detail/CVE-2026-129848) |  |  | Mail::DKIM2 versions from 0.20 before 0.35 for Perl allow CPU exhaustion via long runs of white space inside DKIM2 tag… |
| 2026-12-14 00:17:47 | [CVE-2026-129849](https://nvd.nist.gov/vuln/detail/CVE-2026-129849) |  |  | Mail::DKIM2::Validate versions from 0.18 before 0.35 for Perl allow CPU exhaustion via many DKIM2-Signature fields in r… |
| 2026-12-14 00:17:47 | [CVE-2026-149260](https://nvd.nist.gov/vuln/detail/CVE-2026-149260) |  |  | ClearPress::authenticator::db versions before 2026.12.13 for Perl store passwords as unsalted single-iteration digests,… |
| 2026-12-14 00:17:47 | [CVE-2026-149261](https://nvd.nist.gov/vuln/detail/CVE-2026-149261) |  |  | ClearPress::authenticator::session versions before 2026.12.13 for Perl use a hard-coded default session key, allowing f… |
| 2026-12-14 00:17:47 | [CVE-2026-149263](https://nvd.nist.gov/vuln/detail/CVE-2026-149263) |  |  | ClearPress::authenticator::session versions before 2026.12.13 for Perl do not authenticate session tokens, allowing a u… |
| 2026-12-14 00:17:48 | [CVE-2026-149264](https://nvd.nist.gov/vuln/detail/CVE-2026-149264) |  |  | ClearPress::controller versions before 2026.12.13 for Perl skip request cleanup when a request is rejected, leaking a d… |
| 2026-12-14 00:17:48 | [CVE-2026-149265](https://nvd.nist.gov/vuln/detail/CVE-2026-149265) |  |  | ClearPress versions before 2026.12.13 for Perl generate a standalone server that allows path traversal by removing "../… |
| 2026-12-14 00:17:48 | [CVE-2026-149266](https://nvd.nist.gov/vuln/detail/CVE-2026-149266) |  |  | ClearPress::controller versions before 2026.12.13 for Perl interpolate the first URL path segment into a regular expres… |
| 2026-12-14 00:17:48 | [CVE-2026-149267](https://nvd.nist.gov/vuln/detail/CVE-2026-149267) |  |  | ClearPress versions before 2026.12.13 for Perl allow cross-site scripting via a percent-encoded id in the URL path. Cle… |
| 2026-12-14 00:17:48 | [CVE-2026-150772](https://nvd.nist.gov/vuln/detail/CVE-2026-150772) | Medium | 5.5 | A security vulnerability has been detected in whiteguo233 OpenBiliClaw up to 0.3.228. This affects the function update_… |
| 2026-12-14 00:17:48 | [CVE-2026-150773](https://nvd.nist.gov/vuln/detail/CVE-2026-150773) | Medium | 5.5 | A vulnerability was detected in oomol-lab open-connector up to 1.9.9. This impacts the function hasValidToken of the fi… |
| 2026-12-14 00:17:48 | [CVE-2026-150774](https://nvd.nist.gov/vuln/detail/CVE-2026-150774) | Medium | 5.5 | A flaw has been found in the-momentum open-wearables up to 0.10.0. Affected is the function seed_admin of the file back… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
