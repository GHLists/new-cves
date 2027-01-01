# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2027-01-01 10:19 UTC

New CVEs published between 2027-01-01 09:18 UTC and 2027-01-01 10:19 UTC.

[Full CSV](data/new-cves-2027-01-01T10-19-38-599647Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2027-01-01 10:17:23 | [CVE-2027-1972](https://nvd.nist.gov/vuln/detail/CVE-2027-1972) | Medium | 5.4 | Postiz offers an MCP server that accepts the same API key as the public API and exposes the Postiz tools and the AI age… |
| 2027-01-01 10:17:24 | [CVE-2027-1973](https://nvd.nist.gov/vuln/detail/CVE-2027-1973) | Medium | 6.5 | Postiz offers an AI chat assistant. The library behind it validates the request body with a schema and keeps an error f… |
| 2027-01-01 10:17:25 | [CVE-2027-1974](https://nvd.nist.gov/vuln/detail/CVE-2027-1974) | Medium | 4.3 | Postiz limits the number of webhooks an organization can have by its subscription plan. The backend checked that limit… |
| 2027-01-01 10:17:25 | [CVE-2027-1975](https://nvd.nist.gov/vuln/detail/CVE-2027-1975) | Medium | 5.4 | Postiz can split a long post into a thread with the help of a language model. The request carries the post and the maxi… |
| 2027-01-01 10:17:25 | [CVE-2027-1976](https://nvd.nist.gov/vuln/detail/CVE-2027-1976) | Medium | 5.4 | Postiz includes an AI assistant in the post editor and an AI agent, both offered on paid plans only. The backend checke… |
| 2027-01-01 10:17:25 | [CVE-2027-1977](https://nvd.nist.gov/vuln/detail/CVE-2027-1977) | Medium | 6.8 | The Postiz backend lists the origins whose pages may call it with the user's session cookie and read the responses. Bes… |
| 2027-01-01 10:17:25 | [CVE-2027-1978](https://nvd.nist.gov/vuln/detail/CVE-2027-1978) | Medium | 4.6 | Postiz connects a social channel by sending the user to the platform to approve access and then completing the connecti… |
| 2027-01-01 10:17:25 | [CVE-2027-1979](https://nvd.nist.gov/vuln/detail/CVE-2027-1979) | High | 8.1 | Postiz identifies a signed-in user by a session cookie. On installations served over HTTPS the cookie was marked to be… |
| 2027-01-01 10:17:26 | [CVE-2027-1980](https://nvd.nist.gov/vuln/detail/CVE-2027-1980) | High | 8.1 | Postiz uploads large media files to Cloudflare R2 in parts. The browser asks the backend to start an upload, to sign ea… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
