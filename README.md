# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 18:21 UTC

New CVEs published between 2026-12-01 17:20 UTC and 2026-12-01 18:21 UTC.

[Full CSV](data/new-cves-2026-12-01T18-21-21-885598Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 18:17:26 | [CVE-2026-140044](https://nvd.nist.gov/vuln/detail/CVE-2026-140044) | High | 8.7 | Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox httpd without an explicit document root or reduced-privileg… |
| 2026-12-01 18:17:26 | [CVE-2026-140234](https://nvd.nist.gov/vuln/detail/CVE-2026-140234) | High | 7.1 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, /\0.*/ truncation stops at \n, \r, U+2028 a… |
| 2026-12-01 18:17:27 | [CVE-2026-140235](https://nvd.nist.gov/vuln/detail/CVE-2026-140235) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. From 7.5.0 until 8.0.0, parseKV splits length-delimited PAX… |
| 2026-12-01 18:17:27 | [CVE-2026-140236](https://nvd.nist.gov/vuln/detail/CVE-2026-140236) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, ReadEntry still applies PAX size values to… |
| 2026-12-01 18:17:27 | [CVE-2026-140237](https://nvd.nist.gov/vuln/detail/CVE-2026-140237) | Medium | 6.9 | node-tar is a tar archive manipulation library for Node.js. From 7.0.0 until 8.0.0, readEntry: pending PAX size reappli… |
| 2026-12-01 18:17:27 | [CVE-2026-140238](https://nvd.nist.gov/vuln/detail/CVE-2026-140238) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, newline splitting of PAX extended header re… |
| 2026-12-01 18:17:27 | [CVE-2026-140239](https://nvd.nist.gov/vuln/detail/CVE-2026-140239) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, a PAX Global Extended Header containing lin… |
| 2026-12-01 18:17:27 | [CVE-2026-140240](https://nvd.nist.gov/vuln/detail/CVE-2026-140240) | High | 7.1 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.2, a small crafted archive can exhaust memory… |
| 2026-12-01 18:17:28 | [CVE-2026-140241](https://nvd.nist.gov/vuln/detail/CVE-2026-140241) | High | 7.1 | node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, node-tar fails to handle an except… |
| 2026-12-01 18:17:28 | [CVE-2026-140242](https://nvd.nist.gov/vuln/detail/CVE-2026-140242) | High | 7.1 | node-tar is a tar archive manipulation library for Node.js. From 7.0.0 until 7.5.24, tar: non-finite PAX size (Infinity… |
| 2026-12-01 18:17:28 | [CVE-2026-140243](https://nvd.nist.gov/vuln/detail/CVE-2026-140243) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, there is a symlink escape from the… |
| 2026-12-01 18:17:28 | [CVE-2026-140244](https://nvd.nist.gov/vuln/detail/CVE-2026-140244) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, the STRIPABSOLUTEPATH linkpath containment… |
| 2026-12-01 18:17:28 | [CVE-2026-140245](https://nvd.nist.gov/vuln/detail/CVE-2026-140245) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, symlink linkpath containment bypass… |
| 2026-12-01 18:17:28 | [CVE-2026-140246](https://nvd.nist.gov/vuln/detail/CVE-2026-140246) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, on non-Windows hosts, SymbolicLink extracti… |
| 2026-12-01 18:17:29 | [CVE-2026-140247](https://nvd.nist.gov/vuln/detail/CVE-2026-140247) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. Prior to 8.0.0, a crafted archive can create a SymbolicLink… |
| 2026-12-01 18:17:29 | [CVE-2026-140248](https://nvd.nist.gov/vuln/detail/CVE-2026-140248) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. From 7.5.22 until 8.0.0, with preservePaths disabled, a cra… |
| 2026-12-01 18:17:29 | [CVE-2026-140249](https://nvd.nist.gov/vuln/detail/CVE-2026-140249) | High | 7.2 | node-tar is a tar archive manipulation library for Node.js. From 7.5.5 until 8.0.0, symlink target escapes the extracti… |
| 2026-12-01 18:17:29 | [CVE-2026-141382](https://nvd.nist.gov/vuln/detail/CVE-2026-141382) | High | 8.1 | Exim before 4.100.3 allows attackers to send SMTP traffic that triggers a heap out-of-bounds write in expansion code ru… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
