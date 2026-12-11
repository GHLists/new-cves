# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-11 13:20 UTC

New CVEs published between 2026-12-11 12:21 UTC and 2026-12-11 13:20 UTC.

[Full CSV](data/new-cves-2026-12-11T13-20-01-395487Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-11 13:17:45 | [CVE-2026-116547](https://nvd.nist.gov/vuln/detail/CVE-2026-116547) | High | 7.2 | The NEX-Forms – Ultimate Forms Plugin for WordPress plugin for WordPress is vulnerable to Stored Cross-Site Scripting v… |
| 2026-12-11 13:17:46 | [CVE-2026-125674](https://nvd.nist.gov/vuln/detail/CVE-2026-125674) | Low | 3.1 | A use-after-free flaw was found in GStreamer's MPEG Transport Stream (MPEG-TS) parser (the tsparse element in the gst-p… |
| 2026-12-11 13:17:47 | [CVE-2026-133326](https://nvd.nist.gov/vuln/detail/CVE-2026-133326) | High | 7.5 | fastify is a fast and low overhead web framework for Node.js. In versions 5.0.0 through 5.12.8, when an async hook reje… |
| 2026-12-11 13:17:47 | [CVE-2026-135218](https://nvd.nist.gov/vuln/detail/CVE-2026-135218) | High | 7.5 | fastify is a fast and low overhead web framework for Node.js. In versions 5.0.0 through 5.12.8, fastify keeps every rec… |
| 2026-12-11 13:17:49 | [CVE-2026-141082](https://nvd.nist.gov/vuln/detail/CVE-2026-141082) | Critical | 9.8 | Deserialization of Untrusted Data vulnerability in Ruben Garcia AutomatorWP automatorwp allows Object Injection.This is… |
| 2026-12-11 13:17:51 | [CVE-2026-144046](https://nvd.nist.gov/vuln/detail/CVE-2026-144046) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in Dylan Kuhn Geo Ma… |
| 2026-12-11 13:17:51 | [CVE-2026-144092](https://nvd.nist.gov/vuln/detail/CVE-2026-144092) | Medium | 5.3 | Authentication Bypass by Primary Weakness vulnerability in RelyWP Simple Cloudflare Turnstile simple-cloudflare-turnsti… |
| 2026-12-11 13:17:52 | [CVE-2026-147299](https://nvd.nist.gov/vuln/detail/CVE-2026-147299) | High | 8.8 | Cross-Site Request Forgery (CSRF) vulnerability in Stéphane Bouey Falang multilanguage falang allows Cross Site Request… |
| 2026-12-11 13:17:57 | [CVE-2026-147697](https://nvd.nist.gov/vuln/detail/CVE-2026-147697) | Medium | 5.9 | fastify is a fast and low overhead web framework for Node.js. In versions 5.8.0 through 5.12.8, when fastify is configu… |
| 2026-12-11 13:17:57 | [CVE-2026-147708](https://nvd.nist.gov/vuln/detail/CVE-2026-147708) | Medium | 5.3 | fastify is a fast and low overhead web framework for Node.js. In versions through 5.12.8, when a route's headers schema… |
| 2026-12-11 13:17:57 | [CVE-2026-147723](https://nvd.nist.gov/vuln/detail/CVE-2026-147723) | Medium | 6.8 | @fastify/session is a session plugin for the Fastify web framework. In versions through 11.2.1, when the session cookie… |
| 2026-12-11 13:17:59 | [CVE-2026-148132](https://nvd.nist.gov/vuln/detail/CVE-2026-148132) | High | 7.1 | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') vulnerability in JS Morisset WPSSO… |
| 2026-12-11 13:18:03 | [CVE-2026-18033](https://nvd.nist.gov/vuln/detail/CVE-2026-18033) | Medium | 5.4 | Improper neutralization of input during web page generation ('cross-site scripting') vulnerability in Bizim Hesap Bilgi… |
| 2026-12-11 13:18:03 | [CVE-2026-18213](https://nvd.nist.gov/vuln/detail/CVE-2026-18213) | Medium | 5.4 | Missing Authorization vulnerability in Bizim Hesap Bilgi Sistemleri Sanayi Ticaret Anonim Şirketi Ön Muhasebe Programı… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
