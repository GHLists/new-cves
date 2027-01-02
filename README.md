# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2027-01-02 09:19 UTC

New CVEs published between 2027-01-02 08:19 UTC and 2027-01-02 09:19 UTC.

[Full CSV](data/new-cves-2027-01-02T09-19-24-280898Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2027-01-02 09:18:32 | [CVE-2026-103608](https://nvd.nist.gov/vuln/detail/CVE-2026-103608) | High | 8.2 | In Bouncy Castle for Java before 1.87, PGPPublicKey.join, used by PGPPublicKeyRing.join and OpenPGPCertificate.join to… |
| 2027-01-02 09:18:32 | [CVE-2026-103609](https://nvd.nist.gov/vuln/detail/CVE-2026-103609) | Medium | 5.3 | In Bouncy Castle for Java FIPS (BC-FJA) bc-fips 2.0.0 through 2.0.2 and 2.1.0 before 2.1.4, the PKCS12 and PKCS12-3DES-… |
| 2027-01-02 09:18:32 | [CVE-2026-103616](https://nvd.nist.gov/vuln/detail/CVE-2026-103616) | Medium | 4.6 | In Bouncy Castle for Java from 1.84 before 1.87, NTRUPlusKEMExtractor discarded the failure code of NTRU+ decapsulation… |
| 2027-01-02 09:18:32 | [CVE-2026-103617](https://nvd.nist.gov/vuln/detail/CVE-2026-103617) | Medium | 6.9 | In Bouncy Castle for Java before 1.87, both PKIXCertPathReviewer classes selected the CRLs for a certificate without re… |
| 2027-01-02 09:18:32 | [CVE-2026-163818](https://nvd.nist.gov/vuln/detail/CVE-2026-163818) | Medium | 5.5 | A vulnerability has been found in TRENDnet TEW-751DR 1.03B03. Impacted is an unknown function of the file /htdocs/webin… |
| 2027-01-02 09:18:33 | [CVE-2026-163819](https://nvd.nist.gov/vuln/detail/CVE-2026-163819) | Low | 2.1 | A vulnerability was detected in projectworlds Smart Gallery 1.0. Affected by this issue is the function Upload of the f… |
| 2027-01-02 09:18:33 | [CVE-2026-163820](https://nvd.nist.gov/vuln/detail/CVE-2026-163820) | Low | 2.1 | A flaw has been found in koala-framework up to 5.4. This affects the function trlStaticExecute of the file Kwf/Trl.php.… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
