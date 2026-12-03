# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-03 18:19 UTC

New CVEs published between 2026-12-03 17:20 UTC and 2026-12-03 18:19 UTC.

[Full CSV](data/new-cves-2026-12-03T18-19-02-539543Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-03 18:17:22 | [CVE-2026-143857](https://nvd.nist.gov/vuln/detail/CVE-2026-143857) | Low | 2.1 | A weakness has been identified in kekingcn kkFileView up to 5.0.2. The impacted element is the function urlEncoderencod… |
| 2026-12-03 18:17:23 | [CVE-2026-143858](https://nvd.nist.gov/vuln/detail/CVE-2026-143858) | Low | 2.1 | A vulnerability was detected in PlayEdu up to 2.2. This impacts the function changeAvatar of the file frontend/UserCont… |
| 2026-12-03 18:17:23 | [CVE-2026-143859](https://nvd.nist.gov/vuln/detail/CVE-2026-143859) | Medium | 5.5 | A security vulnerability has been detected in PlayEdu up to 2.2. This affects the function loginByMailOrUid of the file… |
| 2026-12-03 18:17:24 | [CVE-2026-143860](https://nvd.nist.gov/vuln/detail/CVE-2026-143860) | Medium | 5.5 | A flaw has been found in macrozheng mall-swarm up to 1.0.3. Affected is the function MinioController.upload of the file… |
| 2026-12-03 18:17:24 | [CVE-2026-144264](https://nvd.nist.gov/vuln/detail/CVE-2026-144264) | Medium | 6.9 | Jelu before 0.89.0 contains a missing authentication vulnerability that allows unauthenticated attackers to modify or d… |
| 2026-12-03 18:17:24 | [CVE-2026-144265](https://nvd.nist.gov/vuln/detail/CVE-2026-144265) | Medium | 5.3 | Jelu before 0.89.0 contains an authorization bypass vulnerability in ReviewsController, BookQuoteController, ReadingEve… |
| 2026-12-03 18:17:24 | [CVE-2026-144266](https://nvd.nist.gov/vuln/detail/CVE-2026-144266) | Medium | 5.3 | CookTrace before 1.5.0-dev01 contains a missing authorization vulnerability in the POST /api/shopping/from-recipe/:id e… |
| 2026-12-03 18:17:25 | [CVE-2026-144267](https://nvd.nist.gov/vuln/detail/CVE-2026-144267) | High | 8.2 | Volmarg Personal Management System 2.0.0 through 3.0.0 contains a hardcoded AES-256 key in config/packages/config/encry… |
| 2026-12-03 18:17:25 | [CVE-2026-144268](https://nvd.nist.gov/vuln/detail/CVE-2026-144268) | High | 8.7 | Zealot 5.3.0 through 6.2.2 contains a missing authorization vulnerability in Api::CollaboratorsController#create that a… |
| 2026-12-03 18:17:25 | [CVE-2026-144269](https://nvd.nist.gov/vuln/detail/CVE-2026-144269) | Medium | 5.3 | Zealot 5.3.7 through 6.2.2 contains a missing authorization vulnerability in Api::ReleasesController that allows any au… |
| 2026-12-03 18:17:25 | [CVE-2026-144270](https://nvd.nist.gov/vuln/detail/CVE-2026-144270) | Medium | 5.3 | Zealot 5.3.0 through 6.2.2 contains an incorrect authorization vulnerability that allows authenticated users to read an… |
| 2026-12-03 18:17:25 | [CVE-2026-144271](https://nvd.nist.gov/vuln/detail/CVE-2026-144271) | Medium | 5.3 | Zealot 5.3.0 through 6.2.2 contains an incorrect authorization vulnerability in Api::AppsController#create that evaluat… |
| 2026-12-03 18:17:26 | [CVE-2026-144292](https://nvd.nist.gov/vuln/detail/CVE-2026-144292) | High | 7.6 | DOMPurify is a DOM-only cross-site scripting sanitizer for HTML, MathML, and SVG. Prior to 3.5.0, DOMPurify.sanitize()… |
| 2026-12-03 18:17:26 | [CVE-2026-144293](https://nvd.nist.gov/vuln/detail/CVE-2026-144293) | High | 7.5 | websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.9.2, a server created with… |
| 2026-12-03 18:17:26 | [CVE-2026-144294](https://nvd.nist.gov/vuln/detail/CVE-2026-144294) | High | 7.5 | websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.9.2, after a server calls… |
| 2026-12-03 18:17:26 | [CVE-2026-144295](https://nvd.nist.gov/vuln/detail/CVE-2026-144295) | High | 7.5 | websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.3, a server with allowDr… |
| 2026-12-03 18:17:26 | [CVE-2026-144302](https://nvd.nist.gov/vuln/detail/CVE-2026-144302) | High | 7.5 | websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.3, after a server calls… |
| 2026-12-03 18:17:26 | [CVE-2026-144303](https://nvd.nist.gov/vuln/detail/CVE-2026-144303) | High | 7.5 | websocket-driver is a WebSocket protocol handler with pluggable input and output. Prior to 0.8.3, an application follow… |
| 2026-12-03 18:17:27 | [CVE-2026-144304](https://nvd.nist.gov/vuln/detail/CVE-2026-144304) | Critical | 9.1 | Certifi is a curated collection of Root Certificates for validating the trustworthiness of SSL certificates while verif… |
| 2026-12-03 18:17:27 | [CVE-2026-144306](https://nvd.nist.gov/vuln/detail/CVE-2026-144306) | High | 7.5 | Socket.IO enables bidirectional and low-latency communication for every platform. Prior to 6.6.13, the Engine.IO server… |
| 2026-12-03 18:17:27 | [CVE-2026-144324](https://nvd.nist.gov/vuln/detail/CVE-2026-144324) | High | 7.0 | i18n is a lightweight translation module for Node.js and Express.js with dynamic JSON storage. Prior to 0.15.4, i18n.__… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
