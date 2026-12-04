# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-04 00:21 UTC

New CVEs published between 2026-12-03 23:20 UTC and 2026-12-04 00:21 UTC.

[Full CSV](data/new-cves-2026-12-04T00-21-59-250107Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-04 00:19:09 | [CVE-2025-71478](https://nvd.nist.gov/vuln/detail/CVE-2025-71478) | Medium | 4.8 | Zipware for Windows through 1.6 contains a Mark-of-the-Web bypass vulnerability because it does not propagate the Zone.… |
| 2026-12-04 00:19:10 | [CVE-2026-118743](https://nvd.nist.gov/vuln/detail/CVE-2026-118743) | Critical | 9.6 | Server-side request forgery in Microsoft Copilot allows an authorized attacker to elevate privileges over a network. |
| 2026-12-04 00:19:10 | [CVE-2026-126604](https://nvd.nist.gov/vuln/detail/CVE-2026-126604) | High | 7.4 | sanitize-filename (PyPI) < 1.2.1 is vulnerable to path traversal attacks. sanitize() removed blacklisted characters bef… |
| 2026-12-04 00:19:11 | [CVE-2026-133300](https://nvd.nist.gov/vuln/detail/CVE-2026-133300) | Critical | 10.0 | Incorrect authorization in Azure Center for SAP Solutions allows an unauthorized attacker to execute code over a networ… |
| 2026-12-04 00:19:11 | [CVE-2026-139934](https://nvd.nist.gov/vuln/detail/CVE-2026-139934) | Critical | 9.8 | Incorrect authorization in Azure API Management allows an unauthorized attacker to elevate privileges over a network. |
| 2026-12-04 00:19:11 | [CVE-2026-144446](https://nvd.nist.gov/vuln/detail/CVE-2026-144446) | High | 8.5 | bitproto before 1.3.3 contains a code injection vulnerability that allows attackers to inject code into generated sourc… |
| 2026-12-04 00:19:11 | [CVE-2026-144447](https://nvd.nist.gov/vuln/detail/CVE-2026-144447) | High | 8.5 | MassCube before 1.2.23 contains an insecure deserialization vulnerability that allows attackers to execute code by supp… |
| 2026-12-04 00:19:12 | [CVE-2026-144448](https://nvd.nist.gov/vuln/detail/CVE-2026-144448) | High | 8.5 | Cell-ACDC through 1.9.0 contains a code injection vulnerability that allows attackers to execute code by supplying mali… |
| 2026-12-04 00:19:12 | [CVE-2026-144449](https://nvd.nist.gov/vuln/detail/CVE-2026-144449) | High | 8.5 | NNPDF EKO through 0.15.8 contains a path traversal vulnerability in EKO.read that allows attackers to write files outsi… |
| 2026-12-04 00:19:12 | [CVE-2026-144450](https://nvd.nist.gov/vuln/detail/CVE-2026-144450) | High | 8.5 | galpy through 1.12.2 contains an insecure deserialization vulnerability that allows attackers to execute code by supply… |
| 2026-12-04 00:19:12 | [CVE-2026-144451](https://nvd.nist.gov/vuln/detail/CVE-2026-144451) | High | 8.5 | VIP (vip-hci) through 2.1.2 contains an unsafe deserialization vulnerability in Saveable.load that allows attackers to… |
| 2026-12-04 00:19:12 | [CVE-2026-144452](https://nvd.nist.gov/vuln/detail/CVE-2026-144452) | Medium | 6.1 | greptimedb-mcp-server before 0.6.2 contains a read-only mode bypass vulnerability in security_gate that allows attacker… |
| 2026-12-04 00:19:13 | [CVE-2026-144453](https://nvd.nist.gov/vuln/detail/CVE-2026-144453) | High | 7.1 | AgentCrew before 0.25.1 contains a server-side request forgery and local file read vulnerability that allows malicious… |
| 2026-12-04 00:19:13 | [CVE-2026-144454](https://nvd.nist.gov/vuln/detail/CVE-2026-144454) | Medium | 4.6 | Signal-Android 4.71.0 before 7.56.5 contains an uncontrolled memory allocation vulnerability in its APNG decoder, where… |
| 2026-12-04 00:19:13 | [CVE-2026-144455](https://nvd.nist.gov/vuln/detail/CVE-2026-144455) | Medium | 5.8 | FFmpeg 6.0 before 6.1.7, 7.0 before 7.1.5, and 8.0 before 8.0.3 contains an out-of-bounds write vulnerability in the Lo… |
| 2026-12-04 00:19:13 | [CVE-2026-144456](https://nvd.nist.gov/vuln/detail/CVE-2026-144456) | Medium | 6.8 | FFmpeg 4.0 before 4.4.9, 5.0 before 6.1.7, 7.0 before 7.1.6, 8.0 before 8.0.4, and 8.1 before 8.1.3 contains a NULL poi… |
| 2026-12-04 00:19:13 | [CVE-2026-144457](https://nvd.nist.gov/vuln/detail/CVE-2026-144457) | High | 7.7 | CERN ROOT before 6.40.00 contains a stack-based buffer overflow vulnerability in TAuthenticate::SecureRecv() in net/aut… |
| 2026-12-04 00:19:13 | [CVE-2026-144458](https://nvd.nist.gov/vuln/detail/CVE-2026-144458) | High | 8.5 | CERN ROOT before 6.40.00 contains a heap-based buffer overflow vulnerability in the loops that decompress multi-block p… |
| 2026-12-04 00:19:14 | [CVE-2026-144459](https://nvd.nist.gov/vuln/detail/CVE-2026-144459) | Low | 2.0 | Orthanc 1.11.0 before 1.12.11 contains an HTTP response header injection vulnerability in OrthancFramework/Sources/Http… |
| 2026-12-04 00:19:14 | [CVE-2026-144460](https://nvd.nist.gov/vuln/detail/CVE-2026-144460) | Low | 2.3 | OPNsense 25.1 before 25.7.3 contains a cross-site request forgery vulnerability in HasyncStatusController::restartAllAc… |
| 2026-12-04 00:19:14 | [CVE-2026-144461](https://nvd.nist.gov/vuln/detail/CVE-2026-144461) | Medium | 5.3 | OPNsense 24.7 before 25.7.3 contains a DOM-based cross-site scripting vulnerability in the LiveLog dashboard widget (sr… |
| 2026-12-04 00:19:14 | [CVE-2026-144464](https://nvd.nist.gov/vuln/detail/CVE-2026-144464) | High | 7.1 | Appwrite 1.4.0 before 1.9.10 and 2.6.0 before 2.6.2 contains a path traversal vulnerability in the builds worker (src/A… |
| 2026-12-04 00:19:15 | [CVE-2026-144468](https://nvd.nist.gov/vuln/detail/CVE-2026-144468) | High | 7.0 | NGINX Unit 1.29.0 through 1.35.0 and the FreeUnit fork before 1.37.2 contain an OS command injection vulnerability in t… |
| 2026-12-04 00:19:15 | [CVE-2026-144472](https://nvd.nist.gov/vuln/detail/CVE-2026-144472) | Medium | 6.8 | Blender 2.49 before 5.2.1 contains a heap out-of-bounds read vulnerability in imb_load_jp2_stream() in source/blender/i… |
| 2026-12-04 00:19:15 | [CVE-2026-144473](https://nvd.nist.gov/vuln/detail/CVE-2026-144473) | High | 7.3 | Knot DNS 3.4.1 before 3.5.9 and 3.6.x before 3.6.1 contain a link following vulnerability in self_key() in src/libknot/… |
| 2026-12-04 00:19:15 | [CVE-2026-144474](https://nvd.nist.gov/vuln/detail/CVE-2026-144474) | High | 8.7 | Knot Resolver 6.0.9 before 6.5.1 contains a loop with unreachable exit condition in validate_keyset() in lib/layer/vali… |
| 2026-12-04 00:19:15 | [CVE-2026-144475](https://nvd.nist.gov/vuln/detail/CVE-2026-144475) | High | 8.2 | readsb before 3.16.8 contains a NULL pointer dereference vulnerability in readProxy() in net_io.c that searches a PROXY… |
| 2026-12-04 00:19:16 | [CVE-2026-144476](https://nvd.nist.gov/vuln/detail/CVE-2026-144476) | High | 8.2 | readsb 3.14.1607 before 3.16.8 contains an improper length validation vulnerability in readAsterix() in net_io.c that t… |
| 2026-12-04 00:19:16 | [CVE-2026-144477](https://nvd.nist.gov/vuln/detail/CVE-2026-144477) | High | 8.3 | readsb 3.14.1607 before 3.16.8 contains a heap-based buffer overflow vulnerability in readFspec() in net_io.c that copi… |
| 2026-12-04 00:19:16 | [CVE-2026-144478](https://nvd.nist.gov/vuln/detail/CVE-2026-144478) | Medium | 6.3 | readsb before 3.16.8 contains an out-of-bounds read vulnerability in apiReadRequest() in api.c that, when searching new… |
| 2026-12-04 00:19:16 | [CVE-2026-144479](https://nvd.nist.gov/vuln/detail/CVE-2026-144479) | Medium | 6.8 | VLC media player 3.0.0 before 3.0.22 contains an out-of-bounds read vulnerability in DecodePacket() in modules/codec/og… |
| 2026-12-04 00:19:16 | [CVE-2026-144480](https://nvd.nist.gov/vuln/detail/CVE-2026-144480) | Medium | 6.9 | VLC media player 3.0.0 before 3.0.22 contains a heap-based buffer overflow vulnerability in CEA708_Window_Scroll() in m… |
| 2026-12-04 00:19:16 | [CVE-2026-144481](https://nvd.nist.gov/vuln/detail/CVE-2026-144481) | Medium | 6.9 | VLC media player 3.0.0 before 3.0.22 contains a heap buffer underwrite vulnerability in CEA708_Window_Scroll() in modul… |
| 2026-12-04 00:19:17 | [CVE-2026-144490](https://nvd.nist.gov/vuln/detail/CVE-2026-144490) | Medium | 6.9 | NodeBB before 4.16.9 contains an incorrect authorization vulnerability in topicsController.teaser that allows users wit… |
| 2026-12-04 00:19:17 | [CVE-2026-144491](https://nvd.nist.gov/vuln/detail/CVE-2026-144491) | Medium | 6.9 | NodeBB before 4.16.9 contains an incorrect authorization vulnerability in postsAPI.getReplies that allows users with ca… |
| 2026-12-04 00:19:17 | [CVE-2026-144499](https://nvd.nist.gov/vuln/detail/CVE-2026-144499) | Critical | 9.2 | ASN1SCC before 4.7.0.1 contains an out-of-bounds write vulnerability in the SequenceOf_decode template in StgC/xer_c.st… |
| 2026-12-04 00:19:17 | [CVE-2026-144500](https://nvd.nist.gov/vuln/detail/CVE-2026-144500) | Critical | 9.2 | ASN1SCC before 4.7.0.1 contains a buffer overflow vulnerability in Xer_DecodePrimitiveElement() in asn1crt/asn1crt_enco… |
| 2026-12-04 00:19:17 | [CVE-2026-144501](https://nvd.nist.gov/vuln/detail/CVE-2026-144501) | High | 8.8 | Improperly controlled model selection in the license and generic JSON import of Hermine before 0.7.1 allows an authenti… |
| 2026-12-04 00:19:18 | [CVE-2026-144503](https://nvd.nist.gov/vuln/detail/CVE-2026-144503) | Medium | 6.1 | Jirafeau 4.7.1 allows an unauthenticated attacker to abuse the asynchronous upload workflow to write attacker-controlle… |
| 2026-12-04 00:19:18 | [CVE-2026-61706](https://nvd.nist.gov/vuln/detail/CVE-2026-61706) | High | 7.4 | Infracost helps see cloud cost estimates for Terraform in pull requests. From version 4.0.0 to before version 4.2.0, th… |
| 2026-12-04 00:19:18 | [CVE-2026-69515](https://nvd.nist.gov/vuln/detail/CVE-2026-69515) | Medium | 6.8 | Improper input validation in Azure Portal allows an authorized attacker to elevate privileges over a network. |
| 2026-12-04 00:19:18 | [CVE-2026-77302](https://nvd.nist.gov/vuln/detail/CVE-2026-77302) | High | 7.0 | go-witness and witness are Go modules for generating attestations. Prior to version 0.12.0, a signature-verification by… |
| 2026-12-04 00:19:18 | [CVE-2026-77303](https://nvd.nist.gov/vuln/detail/CVE-2026-77303) | Medium | 5.6 | go-witness and witness are Go modules for generating attestations. Prior to version 0.12.0, the cross-step artifact che… |
| 2026-12-04 00:19:19 | [CVE-2026-77305](https://nvd.nist.gov/vuln/detail/CVE-2026-77305) | Medium | 5.6 | go-witness and witness are Go modules for generating attestations. Prior to version 0.12.0, artifact equality silently… |
| 2026-12-04 00:19:19 | [CVE-2026-77306](https://nvd.nist.gov/vuln/detail/CVE-2026-77306) | Medium | 4.8 | go-witness and witness are Go modules for generating attestations. Prior to version 0.12.0, RecordArtifacts resolves a… |
| 2026-12-04 00:19:19 | [CVE-2026-77308](https://nvd.nist.gov/vuln/detail/CVE-2026-77308) | Critical | 9.3 | Witness is a pluggable framework for software supply chain risk management. Prior to version 0.11.0, the witness CLI au… |
| 2026-12-04 00:19:19 | [CVE-2026-77398](https://nvd.nist.gov/vuln/detail/CVE-2026-77398) | Medium | 6.5 | LabelU is a data annotation platform designed for handling multimodal data. Prior to version 1.5.3, the sort value was… |
| 2026-12-04 00:19:19 | [CVE-2026-77417](https://nvd.nist.gov/vuln/detail/CVE-2026-77417) | High | 8.8 | Local CI is a ground-up rewrite of the GitHub Actions orchestration layer that runs entirely on a personal machine. Fro… |
| 2026-12-04 00:19:20 | [CVE-2026-77418](https://nvd.nist.gov/vuln/detail/CVE-2026-77418) | High | 8.8 | Local CI is a ground-up rewrite of the GitHub Actions orchestration layer that runs entirely on a personal machine. Fro… |
| 2026-12-04 00:19:21 | [CVE-2026-85785](https://nvd.nist.gov/vuln/detail/CVE-2026-85785) | High | 8.5 | An OS command injection vulnerability in the internal management API of TP-Link Deco BE68 v1 allows an adjacent, authen… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
