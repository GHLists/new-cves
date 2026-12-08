# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-08 21:20 UTC

New CVEs published between 2026-12-08 20:18 UTC and 2026-12-08 21:20 UTC.

[Full CSV](data/new-cves-2026-12-08T21-20-02-500477Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-08 20:18:33 | [CVE-2026-147354](https://nvd.nist.gov/vuln/detail/CVE-2026-147354) | Medium | 5.5 | A vulnerability was determined in eosphoros-ai DB-GPT up to 0.8.3. Affected by this vulnerability is the function get_u… |
| 2026-12-08 20:18:34 | [CVE-2026-147702](https://nvd.nist.gov/vuln/detail/CVE-2026-147702) |  |  | When the adaptive junk mail filter was in use, a crafted email with a very long word of punctuation characters could ex… |
| 2026-12-08 20:18:34 | [CVE-2026-147703](https://nvd.nist.gov/vuln/detail/CVE-2026-147703) |  |  | Thunderbird treated a bare carriage return (CR) inside an email header as a line break. A sender could use this to hide… |
| 2026-12-08 20:18:34 | [CVE-2026-147704](https://nvd.nist.gov/vuln/detail/CVE-2026-147704) |  |  | Thunderbird treated e-mail addresses in parts of an S/MIME certificate that name constraints do not cover as belonging… |
| 2026-12-08 20:18:34 | [CVE-2026-147705](https://nvd.nist.gov/vuln/detail/CVE-2026-147705) |  |  | When Thunderbird wrote a message with LF line endings to a local mbox folder, for example during folder compaction, a b… |
| 2026-12-08 20:18:34 | [CVE-2026-147706](https://nvd.nist.gov/vuln/detail/CVE-2026-147706) | Medium | 4.3 | When the user responded to a calendar invitation received in an OpenPGP or S/MIME encrypted email, Thunderbird sent the… |
| 2026-12-08 20:18:34 | [CVE-2026-147707](https://nvd.nist.gov/vuln/detail/CVE-2026-147707) |  |  | A calendar invitation could use a quoted VALUE parameter to inject iCalendar content lines, which were written into the… |
| 2026-12-08 20:18:34 | [CVE-2026-147717](https://nvd.nist.gov/vuln/detail/CVE-2026-147717) |  |  | Processing a malformed S/MIME message whose multipart/signed body contained no child parts caused a null pointer derefe… |
| 2026-12-08 20:18:37 | [CVE-2026-59824](https://nvd.nist.gov/vuln/detail/CVE-2026-59824) | Low | 3.1 | DBeaver is a free universal database tool and SQL client. Prior to 26.1.0, DBeaver's XMLPanelEditor can parse specially… |
| 2026-12-08 20:18:37 | [CVE-2026-77595](https://nvd.nist.gov/vuln/detail/CVE-2026-77595) | High | 7.5 | ElyraSQL is a robust, MySQL-compatible SQL server written in Rust. Prior to 1.1.3, ElyraSQL can abort the entire single… |
| 2026-12-08 20:18:38 | [CVE-2026-77613](https://nvd.nist.gov/vuln/detail/CVE-2026-77613) | Medium | 6.5 | OpenSearch Dashboards is an open-source data visualization tool designed to work with OpenSearch. From 1.0.0 until 2.19… |
| 2026-12-08 20:18:38 | [CVE-2026-77625](https://nvd.nist.gov/vuln/detail/CVE-2026-77625) | High | 7.7 | auth-fetch-mcp is an MCP server that lets AI assistants fetch content from authenticated web pages. Prior to 3.0.3, the… |
| 2026-12-08 20:18:38 | [CVE-2026-79765](https://nvd.nist.gov/vuln/detail/CVE-2026-79765) | Critical | 9.9 | Termix is a web-based server management platform with SSH, RDP, and VNC connectivity. From 1.7.0 until 2.5.1, ssh/tunne… |
| 2026-12-08 20:18:38 | [CVE-2026-81173](https://nvd.nist.gov/vuln/detail/CVE-2026-81173) | High | 8.2 | matrix-hookshot is a Matrix bot for connecting to external services like GitHub, GitLab, JIRA, and more. Prior to 7.4.3… |
| 2026-12-08 20:18:40 | [CVE-2026-95801](https://nvd.nist.gov/vuln/detail/CVE-2026-95801) | Medium | 6.5 | A vulnerability in the Atmos Security Client and Agent for Windows could allow an unauthenticated attacker to abuse aut… |
| 2026-12-08 21:18:08 | [CVE-2024-35233](https://nvd.nist.gov/vuln/detail/CVE-2024-35233) | Critical | 9.1 | GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.6 and 2.… |
| 2026-12-08 21:18:09 | [CVE-2025-3274](https://nvd.nist.gov/vuln/detail/CVE-2025-3274) | Critical | 9.1 | An improper session invalidation vulnerability in OpenText Advanced Authentication allows a previously authenticated se… |
| 2026-12-08 21:18:11 | [CVE-2026-108394](https://nvd.nist.gov/vuln/detail/CVE-2026-108394) | High | 8.5 | Misskey is an open source, federated social media platform. From 13.0.0 to before 2026.7.0, the admin/reset-password en… |
| 2026-12-08 21:18:15 | [CVE-2026-120701](https://nvd.nist.gov/vuln/detail/CVE-2026-120701) | High | 7.5 | GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.… |
| 2026-12-08 21:18:15 | [CVE-2026-120702](https://nvd.nist.gov/vuln/detail/CVE-2026-120702) | High | 8.7 | GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.… |
| 2026-12-08 21:18:16 | [CVE-2026-120703](https://nvd.nist.gov/vuln/detail/CVE-2026-120703) | High | 7.6 | GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.… |
| 2026-12-08 21:18:16 | [CVE-2026-120704](https://nvd.nist.gov/vuln/detail/CVE-2026-120704) | High | 7.2 | GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.… |
| 2026-12-08 21:18:16 | [CVE-2026-120706](https://nvd.nist.gov/vuln/detail/CVE-2026-120706) | High | 8.2 | GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.… |
| 2026-12-08 21:18:16 | [CVE-2026-120707](https://nvd.nist.gov/vuln/detail/CVE-2026-120707) | High | 8.2 | GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.… |
| 2026-12-08 21:18:16 | [CVE-2026-120708](https://nvd.nist.gov/vuln/detail/CVE-2026-120708) | High | 8.7 | GeoServer is an open source server that allows users to share and edit geospatial data. Prior to GeoServer versions 2.2… |
| 2026-12-08 21:18:16 | [CVE-2026-120709](https://nvd.nist.gov/vuln/detail/CVE-2026-120709) | Medium | 4.0 | MapFish Print allows printing maps as PDFs Prior to versions 2.3.7, 2.4.2, and 2.5.1, the LegendsBlock renderer in mapf… |
| 2026-12-08 21:18:58 | [CVE-2026-123421](https://nvd.nist.gov/vuln/detail/CVE-2026-123421) | Medium | 4.2 | DCS for Windows does not properly validate ZIP entry paths during attachment processing. A crafted ZIP attachment can c… |
| 2026-12-08 21:18:58 | [CVE-2026-123422](https://nvd.nist.gov/vuln/detail/CVE-2026-123422) | High | 7.1 | DCS for Windows improperly validates inbound classification metadata. Forged inbound labels may be propagated and re-si… |
| 2026-12-08 21:18:58 | [CVE-2026-123441](https://nvd.nist.gov/vuln/detail/CVE-2026-123441) | Medium | 4.8 | DCS for Windows does not properly escape sender-controlled values before constructing LDAP search filters. Specially cr… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
