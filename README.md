# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-23 01:19 UTC

New CVEs published between 2026-12-23 00:19 UTC and 2026-12-23 01:19 UTC.

[Full CSV](data/new-cves-2026-12-23T01-19-46-899291Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-23 01:18:02 | [CVE-2026-102750](https://nvd.nist.gov/vuln/detail/CVE-2026-102750) | Medium | 6.6 | Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.3 and earlier, and version 4.6.0-beta1, when T… |
| 2026-12-23 01:18:02 | [CVE-2026-102751](https://nvd.nist.gov/vuln/detail/CVE-2026-102751) | Medium | 4.6 | Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.3 and earlier, the options-saving code in bund… |
| 2026-12-23 01:18:02 | [CVE-2026-102754](https://nvd.nist.gov/vuln/detail/CVE-2026-102754) | Medium | 4.6 | Tcpreplay is a suite of pcap tools for *NIX and Windows. In versions 4.5.3 and earlier, and version 4.6.0-beta1, Tcprew… |
| 2026-12-23 01:18:04 | [CVE-2026-140322](https://nvd.nist.gov/vuln/detail/CVE-2026-140322) |  |  | CHI::Driver::File versions before 0.62 for Perl can return another key's cached value when forked processes write to th… |
| 2026-12-23 01:18:04 | [CVE-2026-140323](https://nvd.nist.gov/vuln/detail/CVE-2026-140323) |  |  | CHI::Driver versions before 0.62 for Perl leave cache entries valid after expire when the key is a reference, contains… |
| 2026-12-23 01:18:04 | [CVE-2026-140324](https://nvd.nist.gov/vuln/detail/CVE-2026-140324) |  |  | CHI::Driver::Memory versions before 0.62 for Perl allow memory exhaustion via lookups of missing keys in a size-limited… |
| 2026-12-23 01:18:04 | [CVE-2026-140325](https://nvd.nist.gov/vuln/detail/CVE-2026-140325) |  |  | CHI::Driver::File versions before 0.62 for Perl allow local users to read or plant cached values via a shared default d… |
| 2026-12-23 01:18:04 | [CVE-2026-140326](https://nvd.nist.gov/vuln/detail/CVE-2026-140326) |  |  | CHI::Driver versions before 0.63 for Perl allow different keys to share a cache entry via inconsistent UTF-8 encoding i… |
| 2026-12-23 01:18:05 | [CVE-2026-149784](https://nvd.nist.gov/vuln/detail/CVE-2026-149784) |  |  | Mail::Make versions from 0.23.0 before 0.24.0 for Perl attach local files and internal URLs named in HTML to outgoing m… |
| 2026-12-23 01:18:06 | [CVE-2026-149785](https://nvd.nist.gov/vuln/detail/CVE-2026-149785) |  |  | Mail::Make versions before 0.24.0 for Perl send mail to addresses hidden in a display name in smtpsend. Mail::Make is a… |
| 2026-12-23 01:18:06 | [CVE-2026-149786](https://nvd.nist.gov/vuln/detail/CVE-2026-149786) |  |  | Mail::Make versions before 0.24.0 for Perl disclose the Bcc list to all recipients of mail signed or encrypted with smi… |
| 2026-12-23 01:18:06 | [CVE-2026-149787](https://nvd.nist.gov/vuln/detail/CVE-2026-149787) |  |  | Mail::Make::GPG versions before 0.24.0 for Perl pass recipients starting with a dash to gpg as options when fetching ke… |
| 2026-12-23 01:18:06 | [CVE-2026-149788](https://nvd.nist.gov/vuln/detail/CVE-2026-149788) |  |  | Mail::Make versions before 0.24.0 for Perl disclose the Bcc list in a nested MIME part when a single-part message is re… |
| 2026-12-23 01:18:06 | [CVE-2026-149789](https://nvd.nist.gov/vuln/detail/CVE-2026-149789) |  |  | Mail::Make::Entity versions before 0.24.0 for Perl leave an encoded copy of every file attachment in the shared tempora… |
| 2026-12-23 01:18:06 | [CVE-2026-149790](https://nvd.nist.gov/vuln/detail/CVE-2026-149790) |  |  | Mail::Make::Entity versions before 0.24.0 for Perl allow an attachment filename to add Content-Type parameters. Mail::M… |
| 2026-12-23 01:18:06 | [CVE-2026-151777](https://nvd.nist.gov/vuln/detail/CVE-2026-151777) |  |  | CryptX versions before 0.092_001 for Perl allow CPU exhaustion via an RSA public key modulus with all-ones low digits i… |
| 2026-12-23 01:18:06 | [CVE-2026-156512](https://nvd.nist.gov/vuln/detail/CVE-2026-156512) |  |  | CryptX versions before 0.092_001 for Perl allow CPU exhaustion via an oversized RSA modulus in a DER, PEM or certificat… |
| 2026-12-23 01:18:06 | [CVE-2026-157170](https://nvd.nist.gov/vuln/detail/CVE-2026-157170) | Medium | 5.5 | A vulnerability was detected in WeEngine up to 1.7.7. The impacted element is an unknown function of the file web/sourc… |
| 2026-12-23 01:18:07 | [CVE-2026-157171](https://nvd.nist.gov/vuln/detail/CVE-2026-157171) | Medium | 5.5 | A flaw has been found in NASA CryptoLib up to 1.5.1. This affects the function Crypto_AOS_ProcessSecurity of the file s… |
| 2026-12-23 01:18:07 | [CVE-2026-157172](https://nvd.nist.gov/vuln/detail/CVE-2026-157172) | Medium | 5.5 | A vulnerability has been found in NASA CryptoLib up to 1.5.1. This impacts the function Crypto_TM_Do_Decrypt of the fil… |
| 2026-12-23 01:18:07 | [CVE-2026-157173](https://nvd.nist.gov/vuln/detail/CVE-2026-157173) | Low | 2.9 | A vulnerability was found in DrayTek Vigor2960 1.5.1.9. Affected is an unknown function. Performing a manipulation resu… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
