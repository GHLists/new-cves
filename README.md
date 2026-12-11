# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-11 16:20 UTC

New CVEs published between 2026-12-11 15:18 UTC and 2026-12-11 16:20 UTC.

[Full CSV](data/new-cves-2026-12-11T16-20-46-824723Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-11 15:19:06 | [CVE-2026-110175](https://nvd.nist.gov/vuln/detail/CVE-2026-110175) | Medium | 5.3 | When send_buf() fails in the Bluetooth host's bt_conn_tx_processor() (subsys/bluetooth/host/conn.c), the TX processor c… |
| 2026-12-11 15:19:07 | [CVE-2026-120972](https://nvd.nist.gov/vuln/detail/CVE-2026-120972) | High | 8.3 | A **missing check** of the session user during SMB reauthentication has been found in the smbd_smb2_reauth_generic_retu… |
| 2026-12-11 15:19:08 | [CVE-2026-137331](https://nvd.nist.gov/vuln/detail/CVE-2026-137331) | High | 8.8 | vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a type juggling vulnerabilit… |
| 2026-12-11 15:19:08 | [CVE-2026-143989](https://nvd.nist.gov/vuln/detail/CVE-2026-143989) | Critical | 9.8 | Incorrect Privilege Assignment vulnerability in Jonathan Daggerhart OpenID Connect Generic Client daggerhart-openid-con… |
| 2026-12-11 15:19:09 | [CVE-2026-147483](https://nvd.nist.gov/vuln/detail/CVE-2026-147483) | Medium | 6.9 | When http.client parsed a server response with multiple Content-Length headers, it arbitrarily chose one to accept. Thi… |
| 2026-12-11 15:19:09 | [CVE-2026-147820](https://nvd.nist.gov/vuln/detail/CVE-2026-147820) | High | 7.2 | chibisafe from 6.3.0 prior to 7.0.0 contains a missing authorization vulnerability in the bulk file delete endpoint tha… |
| 2026-12-11 15:19:43 | [CVE-2026-149781](https://nvd.nist.gov/vuln/detail/CVE-2026-149781) | Medium | 6.8 | Two paths in Pydantic AI converted data back into its file types by its shape. A mapping that a tool returned as data,… |
| 2026-12-11 15:19:48 | [CVE-2026-149999](https://nvd.nist.gov/vuln/detail/CVE-2026-149999) | High | 7.1 | vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a server-side request forger… |
| 2026-12-11 15:19:48 | [CVE-2026-150000](https://nvd.nist.gov/vuln/detail/CVE-2026-150000) | High | 7.2 | vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a cross-site request forgery… |
| 2026-12-11 15:19:48 | [CVE-2026-150001](https://nvd.nist.gov/vuln/detail/CVE-2026-150001) | High | 8.6 | vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a stored cross-site scriptin… |
| 2026-12-11 15:19:48 | [CVE-2026-150108](https://nvd.nist.gov/vuln/detail/CVE-2026-150108) | Medium | 5.9 | A flaw was found in 389 Directory Server. Failed authentication attempts made using Simple Authentication and Security… |
| 2026-12-11 15:19:48 | [CVE-2026-22667](https://nvd.nist.gov/vuln/detail/CVE-2026-22667) | High | 8.7 | Iocharger firmware before 20261027 contains an unauthenticated OS command injection vulnerability in the Bluetooth LE u… |
| 2026-12-11 15:19:49 | [CVE-2026-22668](https://nvd.nist.gov/vuln/detail/CVE-2026-22668) | High | 8.6 | Iocharger firmware before 20261027 contains a remote code execution vulnerability that allows authenticated Bluetooth L… |
| 2026-12-11 15:19:49 | [CVE-2026-22669](https://nvd.nist.gov/vuln/detail/CVE-2026-22669) | High | 8.6 | Iocharger firmware before 20261027 contains an OS command injection vulnerability in a Bluetooth LE transaction record… |
| 2026-12-11 15:19:49 | [CVE-2026-22670](https://nvd.nist.gov/vuln/detail/CVE-2026-22670) | High | 8.6 | Iocharger firmware before 20261027 contains a remote code execution vulnerability that allows authenticated Bluetooth L… |
| 2026-12-11 15:19:49 | [CVE-2026-22671](https://nvd.nist.gov/vuln/detail/CVE-2026-22671) | High | 8.6 | Iocharger firmware before 20261027 contains a path traversal vulnerability that allows authenticated Bluetooth users to… |
| 2026-12-11 15:19:49 | [CVE-2026-35017](https://nvd.nist.gov/vuln/detail/CVE-2026-35017) | High | 8.6 | Iocharger firmware before 20261027 contains an OS command injection vulnerability that allows authenticated users to ex… |
| 2026-12-11 15:19:50 | [CVE-2026-56105](https://nvd.nist.gov/vuln/detail/CVE-2026-56105) | Critical | 9.2 | Iocharger firmware before 20261027 contains an OS command injection vulnerability that allows a malicious OCPP backend… |
| 2026-12-11 15:19:50 | [CVE-2026-56106](https://nvd.nist.gov/vuln/detail/CVE-2026-56106) | High | 7.2 | Iocharger firmware before 20261027 contains a missing authentication vulnerability in the ctrl202 driver board control… |
| 2026-12-11 15:19:50 | [CVE-2026-56107](https://nvd.nist.gov/vuln/detail/CVE-2026-56107) | High | 7.2 | Iocharger firmware before 20261027 contains a missing authentication vulnerability that allows unauthenticated network… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
