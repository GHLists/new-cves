# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-30 20:19 UTC

New CVEs published between 2026-11-30 19:19 UTC and 2026-11-30 20:19 UTC.

[Full CSV](data/new-cves-2026-11-30T20-19-10-423528Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-11-30 20:17:43 | [CVE-2026-104815](https://nvd.nist.gov/vuln/detail/CVE-2026-104815) | Medium | 6.7 | LibreOffice Calc can take the data of a pivot table or a database range from a database that the document names by addr… |
| 2026-11-30 20:17:45 | [CVE-2026-116770](https://nvd.nist.gov/vuln/detail/CVE-2026-116770) | Critical | 9.0 | The Host Group Updater, a standalone tool available with Secure Access prior to 14.10, has a security vulnerability tha… |
| 2026-11-30 20:17:45 | [CVE-2026-125628](https://nvd.nist.gov/vuln/detail/CVE-2026-125628) | High | 7.5 | A **type confusion** has been found in the ldapsrv_do_call() function in ldap_backend.c of the LDAP server in the **Sam… |
| 2026-11-30 20:17:46 | [CVE-2026-126796](https://nvd.nist.gov/vuln/detail/CVE-2026-126796) | Medium | 6.7 | A LibreOffice Writer document can contain its own database. When the document was opened, that database was registered… |
| 2026-11-30 20:17:56 | [CVE-2026-139855](https://nvd.nist.gov/vuln/detail/CVE-2026-139855) | Low | 2.1 | A weakness has been identified in SourceCodester Student Grading System 1.0. This issue affects some unknown processing… |
| 2026-11-30 20:17:56 | [CVE-2026-140025](https://nvd.nist.gov/vuln/detail/CVE-2026-140025) | Medium | 4.6 | Improper Resolution of Path Equivalence (CWE-41) in the active content confirmation of PeaZip from 10.5.0 before 11.3.0… |
| 2026-11-30 20:17:56 | [CVE-2026-140033](https://nvd.nist.gov/vuln/detail/CVE-2026-140033) | High | 8.6 | Shift Crypto BitBox02 firmware before 9.26.2 and bootloader before 1.2.0 contain an out-of-bounds write in hid_req() th… |
| 2026-11-30 20:17:57 | [CVE-2026-140034](https://nvd.nist.gov/vuln/detail/CVE-2026-140034) | Medium | 6.8 | Fraunhofer HHI VVdeC 3.3.0 contains a NULL pointer dereference vulnerability in DecLibParser::xDecodeSliceHead() that a… |
| 2026-11-30 20:17:57 | [CVE-2026-140035](https://nvd.nist.gov/vuln/detail/CVE-2026-140035) | Medium | 6.8 | Fraunhofer HHI VVdeC 3.3.0 contains a NULL pointer dereference vulnerability in Picture::getSubPicBuf() that allows att… |
| 2026-11-30 20:17:57 | [CVE-2026-140036](https://nvd.nist.gov/vuln/detail/CVE-2026-140036) | Medium | 6.8 | GPAC through 26.07.0 contains a NULL pointer dereference vulnerability in gf_scene_ns_new() in src/compositor/scene_ns.… |
| 2026-11-30 20:17:57 | [CVE-2026-140037](https://nvd.nist.gov/vuln/detail/CVE-2026-140037) | High | 7.1 | GPAC through 26.07.0 contains a stack-based buffer overflow in SDP_IsDynamicPayload() in src/ietf/sdp.c that allows att… |
| 2026-11-30 20:17:58 | [CVE-2026-5202](https://nvd.nist.gov/vuln/detail/CVE-2026-5202) | Medium | 6.7 | LibreOffice documents can link to external content, such as images, objects, sounds and database data, and ask the user… |
| 2026-11-30 20:17:58 | [CVE-2026-63271](https://nvd.nist.gov/vuln/detail/CVE-2026-63271) | Medium | 6.7 | LibreOffice presentations can link to sounds, and SVG images and XHTML documents can link to images and objects. A craf… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
