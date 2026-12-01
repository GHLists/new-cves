# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 00:20 UTC

New CVEs published between 2026-11-30 23:22 UTC and 2026-12-01 00:20 UTC.

[Full CSV](data/new-cves-2026-12-01T00-20-56-011254Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 00:17:11 | [CVE-2026-104931](https://nvd.nist.gov/vuln/detail/CVE-2026-104931) | Medium | 4.6 | Since the control-transfer rework in the device_next USB device stack, usbd_handle_ctrl_xfer() in subsys/usb/device_nex… |
| 2026-12-01 00:17:12 | [CVE-2026-120351](https://nvd.nist.gov/vuln/detail/CVE-2026-120351) |  |  | In Apache Airflow 2.4.0 through 3.3.x, an authenticated user who may read only some Dags could see Dag runs of other Da… |
| 2026-12-01 00:17:12 | [CVE-2026-121473](https://nvd.nist.gov/vuln/detail/CVE-2026-121473) | Medium | 5.3 | A flaw was found in sequoia-net. When retrieving certificates from an HTTP Keyserver Protocol (HKP) or Web Key Director… |
| 2026-12-01 00:17:13 | [CVE-2026-121478](https://nvd.nist.gov/vuln/detail/CVE-2026-121478) | Medium | 4.3 | A flaw was found in sequoia-sq. This flaw allows an attacker to spoof signature verification results displayed in termi… |
| 2026-12-01 00:17:13 | [CVE-2026-121479](https://nvd.nist.gov/vuln/detail/CVE-2026-121479) | Medium | 6.3 | A flaw was found in sequoia-sq. This vulnerability can lead to arbitrary code execution when the tool displays suggeste… |
| 2026-12-01 00:17:13 | [CVE-2026-129977](https://nvd.nist.gov/vuln/detail/CVE-2026-129977) |  |  | Net::PublicSuffixList versions before 0.99_01 for Perl return a public suffix one label too short for hosts under a wil… |
| 2026-12-01 00:17:13 | [CVE-2026-129978](https://nvd.nist.gov/vuln/detail/CVE-2026-129978) |  |  | Net::PublicSuffixList versions before 0.99_01 for Perl miss public suffixes in hosts that contain uppercase letters. Ne… |
| 2026-12-01 00:17:13 | [CVE-2026-129979](https://nvd.nist.gov/vuln/detail/CVE-2026-129979) |  |  | Net::PublicSuffixList versions before 0.99_01 for Perl miss internationalized public suffixes in hosts given in punycod… |
| 2026-12-01 00:17:13 | [CVE-2026-129980](https://nvd.nist.gov/vuln/detail/CVE-2026-129980) |  |  | Net::PublicSuffixList versions before 0.99_03 for Perl allow CPU and memory exhaustion via hosts with many labels in su… |
| 2026-12-01 00:17:14 | [CVE-2026-139887](https://nvd.nist.gov/vuln/detail/CVE-2026-139887) | Low | 1.9 | A vulnerability was found in nanocoai NanoClaw up to 2026.11.0. This affects the function readEnvFile of the file src/e… |
| 2026-12-01 00:17:14 | [CVE-2026-139888](https://nvd.nist.gov/vuln/detail/CVE-2026-139888) | Medium | 4.8 | A vulnerability was determined in Twigpine Zero up to 0.14.0. This impacts the function LoadConfig of the file internal… |
| 2026-12-01 00:17:14 | [CVE-2026-139889](https://nvd.nist.gov/vuln/detail/CVE-2026-139889) | Low | 1.9 | A vulnerability was identified in Moonshot AI Kimi Code up to 2.5.2. Affected is the function AgentToolPolicyService of… |
| 2026-12-01 00:17:14 | [CVE-2026-140121](https://nvd.nist.gov/vuln/detail/CVE-2026-140121) | Medium | 6.8 | GPAC through 26.07.0 contains a NULL pointer dereference vulnerability in mp4_mux_cenc_update() in src/filters/mux_isom… |
| 2026-12-01 00:17:14 | [CVE-2026-139844](https://nvd.nist.gov/vuln/detail/CVE-2026-139844) | Medium | 6.2 | A flaw was found in glib2. A local attacker can cause a Denial of Service (DoS) by exhausting file descriptors in an ap… |
| 2026-12-01 00:17:15 | [CVE-2026-140122](https://nvd.nist.gov/vuln/detail/CVE-2026-140122) | Medium | 6.9 | PDF & Print by BestWebSoft before 2.4.8 contains an information disclosure vulnerability in pdfprnt_print() that allows… |
| 2026-12-01 00:17:15 | [CVE-2026-140123](https://nvd.nist.gov/vuln/detail/CVE-2026-140123) | Medium | 6.3 | changedetection.io before 0.71.1 contains a missing authentication vulnerability in the static_content handler that all… |
| 2026-12-01 00:17:15 | [CVE-2026-140281](https://nvd.nist.gov/vuln/detail/CVE-2026-140281) | Critical | 9.2 | GPT-SoVITS through 20250606v2pro contains an unsafe deserialization vulnerability in the api.py /set_model endpoint tha… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
