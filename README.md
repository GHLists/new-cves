# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-15 14:20 UTC

New CVEs published between 2026-12-15 13:18 UTC and 2026-12-15 14:20 UTC.

[Full CSV](data/new-cves-2026-12-15T14-20-03-214904Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-15 14:17:59 | [CVE-2026-103871](https://nvd.nist.gov/vuln/detail/CVE-2026-103871) | Medium | 5.4 | A flaw was found in pulp-python's PyPI simple index. Project names are written into the HTML index without escaping. A… |
| 2026-12-15 14:18:00 | [CVE-2026-118490](https://nvd.nist.gov/vuln/detail/CVE-2026-118490) | Medium | 4.3 | A flaw was found in QEMU's network backend layer. Several network backends (socket, dgram, vde) do not pad short ethern… |
| 2026-12-15 14:18:01 | [CVE-2026-133313](https://nvd.nist.gov/vuln/detail/CVE-2026-133313) | High | 8.1 | NVIDIA Isaac GR00T for Linux contains a vulnerability where an attacker could cause an untrusted pointer dereference. A… |
| 2026-12-15 14:18:02 | [CVE-2026-133314](https://nvd.nist.gov/vuln/detail/CVE-2026-133314) | High | 7.8 | NVIDIA Cosmos for Linux contains a vulnerability where an attacker could cause a deserialization of untrusted data. A s… |
| 2026-12-15 14:18:02 | [CVE-2026-133315](https://nvd.nist.gov/vuln/detail/CVE-2026-133315) | Critical | 9.8 | NVIDIA Cosmos for Linux contains a vulnerability where an attacker could cause a deserialization of untrusted data. A s… |
| 2026-12-15 14:18:02 | [CVE-2026-135219](https://nvd.nist.gov/vuln/detail/CVE-2026-135219) | High | 7.8 | In Eclipse Theia versions 1.65.0 up to but not including 1.78.0, the preference service does not enforce the declared s… |
| 2026-12-15 14:18:06 | [CVE-2026-147147](https://nvd.nist.gov/vuln/detail/CVE-2026-147147) | High | 8.7 | In Eclipse Serializer versions 1.0.0 through 4.3.0, deserializing data with Serializer or TypedSerializer allocates col… |
| 2026-12-15 14:18:06 | [CVE-2026-147405](https://nvd.nist.gov/vuln/detail/CVE-2026-147405) | Medium | 5.3 | Netty's `SslHandler` does not bound the queue of TLS 1.3 KeyUpdate replies. After a TLS 1.3 handshake, a client can rep… |
| 2026-12-15 14:18:07 | [CVE-2026-147413](https://nvd.nist.gov/vuln/detail/CVE-2026-147413) | Medium | 5.9 | The numeric getters of `ReadOnlyUnsafeDirectByteBuf` in `netty-buffer` perform no bounds check. `ReadOnlyByteBufferBuf.… |
| 2026-12-15 14:18:08 | [CVE-2026-147416](https://nvd.nist.gov/vuln/detail/CVE-2026-147416) | Medium | 5.9 | Netty's `AbstractByteBuf.toString(int index, int length, Charset charset)` does not check `index` and `length` against… |
| 2026-12-15 14:18:09 | [CVE-2026-147768](https://nvd.nist.gov/vuln/detail/CVE-2026-147768) | High | 7.8 | NVIDIA NeMo Automodel contains a vulnerability where an attacker could cause deserialization of untrusted data. A succe… |
| 2026-12-15 14:18:13 | [CVE-2026-151049](https://nvd.nist.gov/vuln/detail/CVE-2026-151049) |  |  | Invalid pointer in the Layout: Generated Content, Lists, and Counters component. This vulnerability was fixed in Firefo… |
| 2026-12-15 14:18:14 | [CVE-2026-151409](https://nvd.nist.gov/vuln/detail/CVE-2026-151409) | Medium | 5.4 | safe-json-to-csv before 1.0.8 for Node.js does not fully neutralize formula elements in generated CSV and XLSX files (C… |
| 2026-12-15 14:18:14 | [CVE-2026-151763](https://nvd.nist.gov/vuln/detail/CVE-2026-151763) | Medium | 5.9 | A flaw was found in the WildFly application server's control over which files may be deployed. A restriction intended t… |
| 2026-12-15 14:18:14 | [CVE-2026-152131](https://nvd.nist.gov/vuln/detail/CVE-2026-152131) | Medium | 6.5 | A flaw was found in eda-server (Event-Driven Ansible). A regular expression used to validate PEM-formatted private keys… |
| 2026-12-15 14:18:14 | [CVE-2026-152158](https://nvd.nist.gov/vuln/detail/CVE-2026-152158) | Critical | 9.3 | A vulnerability was detected in Netis NC63 3.0.0.3327. Affected is the function FUN_0040e460 of the file /bin/netis.cgi… |
| 2026-12-15 14:18:14 | [CVE-2026-15251](https://nvd.nist.gov/vuln/detail/CVE-2026-15251) | Medium | 6.1 | A flaw was found in QEMU's QXL display device emulation. The qxl_blit() function in hw/display/qxl-render.c uses the gu… |
| 2026-12-15 14:18:15 | [CVE-2026-15705](https://nvd.nist.gov/vuln/detail/CVE-2026-15705) | Low | 3.8 | A flaw was found in QEMU's usb-redir device (hw/usb/redirect.c). In buffered bulk-IN handling, when a multi-fragment bu… |
| 2026-12-15 14:18:15 | [CVE-2026-24256](https://nvd.nist.gov/vuln/detail/CVE-2026-24256) | High | 7.0 | NVIDIA Isaac Sim contains a vulnerability in how it processes user-controlled input. A successful exploit of this vulne… |
| 2026-12-15 14:18:15 | [CVE-2026-47446](https://nvd.nist.gov/vuln/detail/CVE-2026-47446) | Low | 3.3 | NVIDIA Isaac-GR00T for Linux contains a vulnerability where an attacker could cause a path traversal. A successful expl… |
| 2026-12-15 14:18:16 | [CVE-2026-63324](https://nvd.nist.gov/vuln/detail/CVE-2026-63324) | Medium | 6.5 | A flaw was found in QEMU's packed virtqueue descriptor processing. A malicious guest can submit a packed virtqueue desc… |
| 2026-12-15 14:18:17 | [CVE-2026-67464](https://nvd.nist.gov/vuln/detail/CVE-2026-67464) | High | 7.5 | NVIDIA Isaac Sim contains a vulnerability where an attacker could cause unsafe deserialization of untrusted data. A suc… |
| 2026-12-15 14:18:18 | [CVE-2026-6288](https://nvd.nist.gov/vuln/detail/CVE-2026-6288) | Medium | 5.3 | A flaw was found in QEMU's cryptodev-backend-lkcf implementation for virtio-crypto. Session objects lack proper lifetim… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
