# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-03 17:20 UTC

New CVEs published between 2026-12-03 16:19 UTC and 2026-12-03 17:20 UTC.

[Full CSV](data/new-cves-2026-12-03T17-20-46-543081Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-03 17:17:29 | [CVE-2026-102498](https://nvd.nist.gov/vuln/detail/CVE-2026-102498) | High | 8.1 | A flaw was found in FreeIPA. The VLV feature entry's ACI grants the proxy right to unauthenticated clients. An unauthen… |
| 2026-12-03 17:17:31 | [CVE-2026-106473](https://nvd.nist.gov/vuln/detail/CVE-2026-106473) | High | 7.7 | A user with query access to an Azure Data Explorer data source can override its cluster URL in a query or resource requ… |
| 2026-12-03 17:17:31 | [CVE-2026-106474](https://nvd.nist.gov/vuln/detail/CVE-2026-106474) | High | 7.1 | A user with query access to an OpenSearch data source can use its resource proxy to send requests with arbitrary method… |
| 2026-12-03 17:17:31 | [CVE-2026-106476](https://nvd.nist.gov/vuln/detail/CVE-2026-106476) | High | 7.1 | A user with query access to an Amazon Managed Service for Prometheus data source can use its resource proxy to call arb… |
| 2026-12-03 17:17:31 | [CVE-2026-106477](https://nvd.nist.gov/vuln/detail/CVE-2026-106477) | High | 7.1 | A user with query access to an Azure Monitor Managed Service for Prometheus data source can use its resource proxy to c… |
| 2026-12-03 17:17:31 | [CVE-2026-106478](https://nvd.nist.gov/vuln/detail/CVE-2026-106478) | High | 7.7 | A user with query access to a Datadog data source can use its resource proxy to send GET requests to other Datadog API… |
| 2026-12-03 17:17:31 | [CVE-2026-106479](https://nvd.nist.gov/vuln/detail/CVE-2026-106479) | Medium | 4.3 | A user with query access to a Splunk data source can make the plugin send GET requests to arbitrary Splunk REST API pat… |
| 2026-12-03 17:17:31 | [CVE-2026-106480](https://nvd.nist.gov/vuln/detail/CVE-2026-106480) | High | 7.7 | A user with query access to a Dynatrace data source can use its resource proxy to send GET requests to any path on the… |
| 2026-12-03 17:17:32 | [CVE-2026-106481](https://nvd.nist.gov/vuln/detail/CVE-2026-106481) | High | 7.7 | A user with query access to a Wavefront data source can use its resource proxy to send GET requests to any path on the… |
| 2026-12-03 17:17:32 | [CVE-2026-108289](https://nvd.nist.gov/vuln/detail/CVE-2026-108289) | Medium | 4.3 | An Editor with write access to a folder synced through Git Sync can move a provisioned dashboard into a folder where th… |
| 2026-12-03 17:17:33 | [CVE-2026-110338](https://nvd.nist.gov/vuln/detail/CVE-2026-110338) | High | 8.2 | A user with query access to a Zabbix data source can use its resource proxy to call Zabbix API methods with the data so… |
| 2026-12-03 17:17:34 | [CVE-2026-118474](https://nvd.nist.gov/vuln/detail/CVE-2026-118474) | Medium | 4.3 | A flaw was found in 389 Directory Server. The Simple Paged Results control's result-set size estimate is computed from… |
| 2026-12-03 17:17:35 | [CVE-2026-11574](https://nvd.nist.gov/vuln/detail/CVE-2026-11574) | Medium | 6.1 | An administrator can point a Git Sync repository at an internal address or an external host, causing Grafana to send re… |
| 2026-12-03 17:17:36 | [CVE-2026-121847](https://nvd.nist.gov/vuln/detail/CVE-2026-121847) | High | 7.2 | A flaw was found in 389-ds-base. After a client authenticated as a replication bind DN establishes a replication sessio… |
| 2026-12-03 17:17:40 | [CVE-2026-125286](https://nvd.nist.gov/vuln/detail/CVE-2026-125286) | Medium | 6.0 | In the Silicon Labs OpenThread SDK v3.0.2 and earlier, a packet that uses the KEK before it is initialized can result i… |
| 2026-12-03 17:17:55 | [CVE-2026-142122](https://nvd.nist.gov/vuln/detail/CVE-2026-142122) | Medium | 6.9 | Joomla Extension - joodb.feenders.de - SQL injection in administrator table field lookup in JooDatabase extension 1.0.0… |
| 2026-12-03 17:17:56 | [CVE-2026-142123](https://nvd.nist.gov/vuln/detail/CVE-2026-142123) | Medium | 5.9 | Joomla Extension - joodb.feenders.de - CSRF in datasource and menu item creation in JooDatabase extension 1.0.0-5.3.0 -… |
| 2026-12-03 17:17:56 | [CVE-2026-142141](https://nvd.nist.gov/vuln/detail/CVE-2026-142141) | High | 8.7 | Joomla Extension - joodb.feenders.de - Unauthenticated SQL injection in catalog search and ordering in JooDatabase exte… |
| 2026-12-03 17:18:06 | [CVE-2026-142651](https://nvd.nist.gov/vuln/detail/CVE-2026-142651) | High | 8.6 | WhoDB is an open source database management tool. From 0.47.0 until 0.134.0, legacy Bearer and Token cookie credentials… |
| 2026-12-03 17:18:06 | [CVE-2026-142652](https://nvd.nist.gov/vuln/detail/CVE-2026-142652) | High | 7.7 | Agenta is an open-source LLMOps platform. Prior to 0.122.5, the full-text content filter accepted by POST /api/spans/qu… |
| 2026-12-03 17:18:06 | [CVE-2026-142653](https://nvd.nist.gov/vuln/detail/CVE-2026-142653) | High | 7.5 | CloudBeaver is a cloud database manager. Prior to 26.1.3, the LDAP authentication provider does not safely neutralize i… |
| 2026-12-03 17:18:07 | [CVE-2026-143827](https://nvd.nist.gov/vuln/detail/CVE-2026-143827) | Low | 2.1 | A weakness has been identified in Ignite Realtime Openfire up to 5.1.2. This impacts the function handleIQ of the file… |
| 2026-12-03 17:18:07 | [CVE-2026-143828](https://nvd.nist.gov/vuln/detail/CVE-2026-143828) | Low | 2.1 | A security vulnerability has been detected in Ignite Realtime Openfire up to 5.1.2. Affected is the function processAut… |
| 2026-12-03 17:18:08 | [CVE-2026-143829](https://nvd.nist.gov/vuln/detail/CVE-2026-143829) | Low | 2.1 | A vulnerability was detected in FanRuan FineDataLink 4.2.4.2. Affected by this vulnerability is the function DataDevDat… |
| 2026-12-03 17:18:08 | [CVE-2026-143830](https://nvd.nist.gov/vuln/detail/CVE-2026-143830) | Low | 2.0 | A flaw has been found in jetlinks jetlinks-community up to 2.11. Affected by this issue is the function read of the fil… |
| 2026-12-03 17:18:08 | [CVE-2026-143831](https://nvd.nist.gov/vuln/detail/CVE-2026-143831) | Low | 2.1 | A vulnerability was found in jetlinks jetlinks-community up to 2.11. This vulnerability affects the function Load of th… |
| 2026-12-03 17:18:11 | [CVE-2026-144291](https://nvd.nist.gov/vuln/detail/CVE-2026-144291) | Medium | 6.3 | Glob matches files using patterns the shell uses. Prior to 14.0.6, the glob ignore option composes absolute ignore patt… |
| 2026-12-03 17:18:11 | [CVE-2026-19551](https://nvd.nist.gov/vuln/detail/CVE-2026-19551) | Medium | 5.9 | An authenticated user who belongs to more than one organization can read and modify dashboards and annotations in anoth… |
| 2026-12-03 17:18:15 | [CVE-2026-96433](https://nvd.nist.gov/vuln/detail/CVE-2026-96433) | High | 8.7 | A user with query access to a Snowflake data source can wrap PUT or GET commands in a SQL macro to get past the file-tr… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
