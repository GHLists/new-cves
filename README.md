# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-02 22:18 UTC

New CVEs published between 2026-12-02 21:20 UTC and 2026-12-02 22:18 UTC.

[Full CSV](data/new-cves-2026-12-02T22-18-59-582398Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-02 22:18:29 | [CVE-2026-113367](https://nvd.nist.gov/vuln/detail/CVE-2026-113367) | High | 8.6 | Sonatype Nexus Repository 3 uses a single permission that is too broad to control the Default Role capability. A user w… |
| 2026-12-02 22:18:30 | [CVE-2026-136858](https://nvd.nist.gov/vuln/detail/CVE-2026-136858) | Critical | 9.1 | In JetBrains TeamCity before 2026.3, 2026.2.3, 2026.1.7 authentication bypass during agent registration allowed takeove… |
| 2026-12-02 22:18:30 | [CVE-2026-136952](https://nvd.nist.gov/vuln/detail/CVE-2026-136952) | High | 7.1 | Sonatype Nexus Repository 3 does not check permissions for additional tags that are supplied in an OCI manifest upload… |
| 2026-12-02 22:18:30 | [CVE-2026-136953](https://nvd.nist.gov/vuln/detail/CVE-2026-136953) | Medium | 5.1 | Sonatype Nexus Repository 3 builds some absolute URLs in REST API and repository browse responses from HTTP host header… |
| 2026-12-02 22:18:30 | [CVE-2026-136954](https://nvd.nist.gov/vuln/detail/CVE-2026-136954) | High | 8.7 | Sonatype Nexus Repository 3 has an incomplete fix for CVE-2026-10748. An account that holds the nx-licensing-create pri… |
| 2026-12-02 22:18:31 | [CVE-2026-136955](https://nvd.nist.gov/vuln/detail/CVE-2026-136955) | High | 7.7 | Sonatype Nexus Repository 3 CE/Pro contains an authorization vulnerability. A user who holds the nexus:tasks:start priv… |
| 2026-12-02 22:18:31 | [CVE-2026-136956](https://nvd.nist.gov/vuln/detail/CVE-2026-136956) | Medium | 6.9 | Nexus Repository 3 CE/Pro versions 3.88.0 through 3.98.x are vulnerable to Server-Side Request Forgery (SSRF) in Terraf… |
| 2026-12-02 22:18:31 | [CVE-2026-136957](https://nvd.nist.gov/vuln/detail/CVE-2026-136957) | High | 8.2 | Sonatype Nexus Repository 3 HuggingFace proxy repositories with XET support enabled do not verify that a download token… |
| 2026-12-02 22:18:31 | [CVE-2026-136958](https://nvd.nist.gov/vuln/detail/CVE-2026-136958) | Medium | 6.0 | Sonatype Nexus Repository 3 CocoaPods proxy repositories follow symbolic links when they build an archive for a pod tha… |
| 2026-12-02 22:18:31 | [CVE-2026-136959](https://nvd.nist.gov/vuln/detail/CVE-2026-136959) | High | 7.7 | Sonatype Nexus Repository 3 CE/Pro does not treat the Git submodules of a proxied CocoaPods package as untrusted. A cra… |
| 2026-12-02 22:18:31 | [CVE-2026-136960](https://nvd.nist.gov/vuln/detail/CVE-2026-136960) | Medium | 6.0 | Sonatype Nexus Repository 3 contains an incorrect authorization vulnerability in Terraform hosted repositories. An atta… |
| 2026-12-02 22:18:32 | [CVE-2026-136961](https://nvd.nist.gov/vuln/detail/CVE-2026-136961) | Medium | 6.3 | Sonatype Nexus Repository 3 CE/Pro CocoaPods proxy repositories do not apply the configured server-side request forgery… |
| 2026-12-02 22:18:33 | [CVE-2026-142043](https://nvd.nist.gov/vuln/detail/CVE-2026-142043) | High | 7.5 | In JetBrains Ktor before 3.6.2, 3.5.3 information disclosure was possible via servlet web resources |
| 2026-12-02 22:18:33 | [CVE-2026-142044](https://nvd.nist.gov/vuln/detail/CVE-2026-142044) | High | 7.4 | In JetBrains Ktor before 3.6.2, 3.5.3, 3.4.4 authentication bypass was possible in LDAP authentication |
| 2026-12-02 22:18:33 | [CVE-2026-142045](https://nvd.nist.gov/vuln/detail/CVE-2026-142045) | Medium | 5.9 | In JetBrains Ktor before 3.6.2 responses to authorized requests could be disclosed to other users via the shared client… |
| 2026-12-02 22:18:33 | [CVE-2026-142046](https://nvd.nist.gov/vuln/detail/CVE-2026-142046) | High | 8.1 | In JetBrains Ktor before 3.6.2 authentication bypass was possible via nested authentication blocks |
| 2026-12-02 22:18:33 | [CVE-2026-142047](https://nvd.nist.gov/vuln/detail/CVE-2026-142047) | Medium | 5.4 | In JetBrains Ktor before 3.6.2, 3.5.3, 3.4.4 improper issuer validation in JWT authentication allowed tokens from other… |
| 2026-12-02 22:18:34 | [CVE-2026-142048](https://nvd.nist.gov/vuln/detail/CVE-2026-142048) | Medium | 5.4 | In JetBrains Ktor before 3.6.2 authentication bypass was possible when several authentication providers were required |
| 2026-12-02 22:18:34 | [CVE-2026-142049](https://nvd.nist.gov/vuln/detail/CVE-2026-142049) | Medium | 5.3 | In JetBrains Ktor before 3.6.2 proxy credentials could be disclosed to HTTPS origin servers in the CIO engine |
| 2026-12-02 22:18:35 | [CVE-2026-142590](https://nvd.nist.gov/vuln/detail/CVE-2026-142590) | Medium | 4.8 | Rack is a modular Ruby web server interface. Prior to 2.2.26, 3.1.24, and 3.2.9, Rack::Multipart::Parser incompletely p… |
| 2026-12-02 22:18:36 | [CVE-2026-142591](https://nvd.nist.gov/vuln/detail/CVE-2026-142591) | Medium | 5.3 | Rack is a modular Ruby web server interface. Prior to 2.2.26, 3.1.24, and 3.2.9, Rack::QueryParser uses the quantified… |
| 2026-12-02 22:18:36 | [CVE-2026-142592](https://nvd.nist.gov/vuln/detail/CVE-2026-142592) | High | 7.5 | Rack is a modular Ruby web server interface. From 3.0.0 until 3.1.24 and 3.2.9, Rack::Multipart::Parser#tag_multipart_e… |
| 2026-12-02 22:18:36 | [CVE-2026-142593](https://nvd.nist.gov/vuln/detail/CVE-2026-142593) | Medium | 5.3 | Rack is a modular Ruby web server interface. From 2.2.0 until 2.2.26, 3.1.24, and 3.2.9, Rack::Directory#get checks a p… |
| 2026-12-02 22:18:36 | [CVE-2026-142594](https://nvd.nist.gov/vuln/detail/CVE-2026-142594) | Low | 3.7 | Rack is a modular Ruby web server interface. Prior to 2.2.26, 3.1.24, and 3.2.9, Rack::Multipart::Parser.parse_boundary… |
| 2026-12-02 22:18:36 | [CVE-2026-142595](https://nvd.nist.gov/vuln/detail/CVE-2026-142595) | Medium | 6.5 | Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment. From 6.0.0 until 6.13.13, 7… |
| 2026-12-02 22:18:37 | [CVE-2026-142596](https://nvd.nist.gov/vuln/detail/CVE-2026-142596) | High | 7.5 | Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment. From 8.5.0 until 8.24.10 an… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
