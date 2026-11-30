# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-30 21:20 UTC

New CVEs published between 2026-11-30 20:19 UTC and 2026-11-30 21:20 UTC.

[Full CSV](data/new-cves-2026-11-30T21-20-36-037002Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-30 21:17:16 | [CVE-2026-125019](https://nvd.nist.gov/vuln/detail/CVE-2026-125019) | High | 8.6 | Improper privilege management in the Admins API of Kong Gateway Enterprise and Kong AI Gateway allows a delegated, non-… |
| 2026-11-30 21:17:16 | [CVE-2026-125083](https://nvd.nist.gov/vuln/detail/CVE-2026-125083) | High | 7.6 | The vault-auth plugin in Kong Gateway Enterprise and Kong AI Gateway does not escape the access token in the HashiCorp… |
| 2026-11-30 21:17:17 | [CVE-2026-125088](https://nvd.nist.gov/vuln/detail/CVE-2026-125088) | High | 8.6 | Incorrect authorization in the Admins API of Kong Gateway Enterprise and Kong AI Gateway allows a workspace-scoped admi… |
| 2026-11-30 21:17:17 | [CVE-2026-125089](https://nvd.nist.gov/vuln/detail/CVE-2026-125089) | High | 8.3 | The graphql-proxy-cache-advanced plugin in Kong Gateway Enterprise and Kong AI Gateway can serve a cached response to a… |
| 2026-11-30 21:17:17 | [CVE-2026-125092](https://nvd.nist.gov/vuln/detail/CVE-2026-125092) | High | 7.0 | Kong Gateway Enterprise and Kong AI Gateway match Routes using the raw request target including a URI fragment, allowin… |
| 2026-11-30 21:17:18 | [CVE-2026-128967](https://nvd.nist.gov/vuln/detail/CVE-2026-128967) | High | 7.0 | The ldap-auth and ldap-auth-advanced plugins in Kong Gateway Enterprise and Kong AI Gateway key their credential cache… |
| 2026-11-30 21:17:24 | [CVE-2026-137190](https://nvd.nist.gov/vuln/detail/CVE-2026-137190) | High | 7.0 | Vite+ is a unified toolchain and entry point for web development. From 0.3.3 until 1.5.1, the global vp command line in… |
| 2026-11-30 21:17:24 | [CVE-2026-137191](https://nvd.nist.gov/vuln/detail/CVE-2026-137191) | High | 7.8 | Vite+ is a unified toolchain and entry point for web development. From 0.2.9 until 1.5.1, the global vp setup path down… |
| 2026-11-30 21:17:25 | [CVE-2026-137196](https://nvd.nist.gov/vuln/detail/CVE-2026-137196) | Medium | 6.3 | Glob matches files using patterns the shell uses. From 13.0.5 until 14.0.6, the Ignore class in src/ignore.ts does not… |
| 2026-11-30 21:17:25 | [CVE-2026-137197](https://nvd.nist.gov/vuln/detail/CVE-2026-137197) | High | 8.1 | cross-spawn is a cross-platform solution for Node.js spawn and spawnSync. Prior to 6.0.8 and 7.1.1, applications runnin… |
| 2026-11-30 21:17:25 | [CVE-2026-137198](https://nvd.nist.gov/vuln/detail/CVE-2026-137198) | High | 8.3 | cross-spawn is a cross-platform solution for Node.js spawn and spawnSync. From 6.0.6 until 6.0.7 and from 7.0.4 until 7… |
| 2026-11-30 21:17:25 | [CVE-2026-137199](https://nvd.nist.gov/vuln/detail/CVE-2026-137199) | Critical | 9.2 | cross-spawn is a cross-platform solution for Node.js spawn and spawnSync. Prior to 6.0.7 and 7.1.0, Windows application… |
| 2026-11-30 21:17:25 | [CVE-2026-137200](https://nvd.nist.gov/vuln/detail/CVE-2026-137200) | High | 7.5 | Socket.IO enables bidirectional and low-latency communication for every platform. Prior to Engine.IO 6.6.12, a remote u… |
| 2026-11-30 21:17:26 | [CVE-2026-137930](https://nvd.nist.gov/vuln/detail/CVE-2026-137930) | Medium | 5.9 | Improper removal of sensitive information before transfer in the redirect handling of the http_request tool in Strands… |
| 2026-11-30 21:17:30 | [CVE-2026-139856](https://nvd.nist.gov/vuln/detail/CVE-2026-139856) | Medium | 5.5 | A security vulnerability has been detected in Dromara Jpom up to 2.11.13. Impacted is the function listPage of the file… |
| 2026-11-30 21:17:30 | [CVE-2026-139857](https://nvd.nist.gov/vuln/detail/CVE-2026-139857) | Low | 2.1 | A vulnerability was detected in Dromara Jpom up to 2.11.14. The affected element is the function toIndex of the file mo… |
| 2026-11-30 21:17:30 | [CVE-2026-139994](https://nvd.nist.gov/vuln/detail/CVE-2026-139994) | Medium | 4.7 | React Router is a router for React. From 7.11.0 until 7.18.4 and 8.4.0, react Router's unstable RSC Data mode and RSC F… |
| 2026-11-30 21:17:31 | [CVE-2026-139996](https://nvd.nist.gov/vuln/detail/CVE-2026-139996) | High | 7.4 | React Router is a router for React. From 7.0.0 until 7.18.5 and 8.5.1, React Router Framework mode contains a prototype… |
| 2026-11-30 21:17:33 | [CVE-2026-92440](https://nvd.nist.gov/vuln/detail/CVE-2026-92440) | High | 7.0 | Incorrect route priority calculation in Kong Gateway Enterprise and Kong AI Gateway, when route_match_calculation is or… |
| 2026-11-30 21:17:33 | [CVE-2026-93329](https://nvd.nist.gov/vuln/detail/CVE-2026-93329) | High | 8.7 | A Confused Deputy and Server-Side Request Forgery (SSRF) vulnerability in the /api-proxy endpoint in Google Cloud Gemin… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
