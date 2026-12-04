# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-04 18:18 UTC

New CVEs published between 2026-12-04 17:20 UTC and 2026-12-04 18:18 UTC.

[Full CSV](data/new-cves-2026-12-04T18-18-31-064683Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-04 18:17:29 | [CVE-2026-144337](https://nvd.nist.gov/vuln/detail/CVE-2026-144337) | High | 8.6 | osTicket before 1.17.9 and 1.18.0 before 1.18.5 contains an unauthenticated stored cross-site scripting vulnerability i… |
| 2026-12-04 18:17:29 | [CVE-2026-144410](https://nvd.nist.gov/vuln/detail/CVE-2026-144410) | High | 8.8 | Emby Server is a personal media server. Prior to 4.10.2.0 and beta 4.11.0.9, an authenticated user can supply an empty… |
| 2026-12-04 18:17:29 | [CVE-2026-144412](https://nvd.nist.gov/vuln/detail/CVE-2026-144412) | High | 7.5 | GotaTun is a userspace WireGuard implementation in Rust. Prior to 0.10.0, an unauthenticated sender can deliver a UDP d… |
| 2026-12-04 18:17:30 | [CVE-2026-144417](https://nvd.nist.gov/vuln/detail/CVE-2026-144417) | Medium | 6.9 | JimuReport is an open source reporting and business intelligence tool. Prior to 2.5.4, the dataset-preview endpoint POS… |
| 2026-12-04 18:17:32 | [CVE-2026-144777](https://nvd.nist.gov/vuln/detail/CVE-2026-144777) | Low | 2.1 | A weakness has been identified in itsourcecode Stock Management System 1.0. Affected by this issue is some unknown func… |
| 2026-12-04 18:17:32 | [CVE-2026-144778](https://nvd.nist.gov/vuln/detail/CVE-2026-144778) | Low | 2.1 | A security vulnerability has been detected in Simon OpenOBJ3D up to f5a522c409428de7bf68844cf8951522e3d09485. This affe… |
| 2026-12-04 18:17:33 | [CVE-2026-144811](https://nvd.nist.gov/vuln/detail/CVE-2026-144811) | Low | 1.9 | A vulnerability was identified in imamhs OpenOBJ3D up to f5a522c409428de7bf68844cf8951522e3d09485. This affects the fun… |
| 2026-12-04 18:17:33 | [CVE-2026-144812](https://nvd.nist.gov/vuln/detail/CVE-2026-144812) | Low | 0.9 | A security flaw has been discovered in imamhs OpenOBJ3D up to f5a522c409428de7bf68844cf8951522e3d09485. This impacts th… |
| 2026-12-04 18:17:38 | [CVE-2026-145249](https://nvd.nist.gov/vuln/detail/CVE-2026-145249) | Medium | 5.1 | vulnerability-lookup's API self-registration endpoint (POST /api/user/) returned the newly created account's API key in… |
| 2026-12-04 18:17:38 | [CVE-2026-45710](https://nvd.nist.gov/vuln/detail/CVE-2026-45710) | Low | 3.5 | FacturaScripts is an open source accounting and invoicing software. Prior to version 2026.2, WidgetVariante::renderVari… |
| 2026-12-04 18:17:38 | [CVE-2026-77461](https://nvd.nist.gov/vuln/detail/CVE-2026-77461) | Medium | 6.5 | ORAS is a tool for working with OCI Artifacts. Prior to version 0.6.0, the auth client blindly follows the realm URL fr… |
| 2026-12-04 18:17:39 | [CVE-2026-77526](https://nvd.nist.gov/vuln/detail/CVE-2026-77526) | Critical | 9.9 | FacturaScripts is an open source accounting and invoicing software. From version 2025 to before version 2026.3, Factura… |
| 2026-12-04 18:17:39 | [CVE-2026-77529](https://nvd.nist.gov/vuln/detail/CVE-2026-77529) | Medium | 4.8 | FacturaScripts is an open source accounting and invoicing software. Prior to version 2026.2, EditEmailSent::getHtmlActi… |
| 2026-12-04 18:17:39 | [CVE-2026-77530](https://nvd.nist.gov/vuln/detail/CVE-2026-77530) | Medium | 4.3 | FacturaScripts is an open source accounting and invoicing software. Prior to version 2026.5, the FacturaScripts ListCue… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
