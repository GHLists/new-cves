# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-06 19:21 UTC

New CVEs published between 2026-12-06 18:20 UTC and 2026-12-06 19:21 UTC.

[Full CSV](data/new-cves-2026-12-06T19-21-23-059721Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-06 19:16:56 | [CVE-2026-145805](https://nvd.nist.gov/vuln/detail/CVE-2026-145805) | High | 8.7 | FiftyOne through 1.22.1 contains a cross-site request forgery vulnerability in the POST /operators/execute endpoint, wh… |
| 2026-12-06 19:16:56 | [CVE-2026-145806](https://nvd.nist.gov/vuln/detail/CVE-2026-145806) | Low | 2.3 | Synapse through 1.166.0 contains an open redirect vulnerability that allows unauthenticated attackers to bypass next_li… |
| 2026-12-06 19:16:56 | [CVE-2026-145807](https://nvd.nist.gov/vuln/detail/CVE-2026-145807) | Medium | 5.3 | Dub through commit d491d09 contains an improper authorization vulnerability in its link import endpoints that lets work… |
| 2026-12-06 19:16:56 | [CVE-2026-145808](https://nvd.nist.gov/vuln/detail/CVE-2026-145808) | High | 8.7 | Hugging Face Transformers before 5.25.0 fails to enforce the force_model pin in the serve command's /load_model and /v1… |
| 2026-12-06 19:16:56 | [CVE-2026-145809](https://nvd.nist.gov/vuln/detail/CVE-2026-145809) | Medium | 6.3 | Rocket.Chat through 9.0.1 contains an information disclosure vulnerability that allows unauthenticated livechat visitor… |
| 2026-12-06 19:16:56 | [CVE-2026-145810](https://nvd.nist.gov/vuln/detail/CVE-2026-145810) | Critical | 9.3 | NebulaGraph through 3.8.0 contains a missing authentication vulnerability in the metad Thrift MetaService that allows u… |
| 2026-12-06 19:16:57 | [CVE-2026-145811](https://nvd.nist.gov/vuln/detail/CVE-2026-145811) | High | 8.8 | Mycodo before 8.18.0 contains a missing authentication vulnerability in the Pyro5 RPC server of mycodo_daemon.py, which… |
| 2026-12-06 19:16:57 | [CVE-2026-145812](https://nvd.nist.gov/vuln/detail/CVE-2026-145812) | High | 7.1 | Tencent WeKnora through 0.9.1 contains an incorrect authorization vulnerability in the database_query agent tool that a… |
| 2026-12-06 19:16:57 | [CVE-2026-145813](https://nvd.nist.gov/vuln/detail/CVE-2026-145813) | High | 8.7 | Aptos Go SDK through 1.14.0 and 2.0.0 through 2.3.0 contains an unbounded allocation vulnerability in MultiKey.Unmarsha… |
| 2026-12-06 19:16:57 | [CVE-2026-145814](https://nvd.nist.gov/vuln/detail/CVE-2026-145814) | Critical | 9.2 | MeterSphere 3.6.4-lts through 3.6.10-lts contains an authentication bypass vulnerability in ApiKeyHandler.getUser that… |
| 2026-12-06 19:16:57 | [CVE-2026-145815](https://nvd.nist.gov/vuln/detail/CVE-2026-145815) | High | 7.2 | xxl-job through 3.5.0 contains a missing authorization vulnerability in the /jobinfo/update endpoint that allows authen… |
| 2026-12-06 19:16:58 | [CVE-2026-145816](https://nvd.nist.gov/vuln/detail/CVE-2026-145816) | High | 7.1 | plv8 through 3.2.5 contains an out-of-bounds read vulnerability that allows low-privileged roles to crash the database… |
| 2026-12-06 19:16:58 | [CVE-2026-145817](https://nvd.nist.gov/vuln/detail/CVE-2026-145817) | Medium | 5.7 | Setuptools through 84.2.1 contains an exclusion bypass vulnerability in build_py.exclude_data_files and discovery._Filt… |
| 2026-12-06 19:16:58 | [CVE-2026-145818](https://nvd.nist.gov/vuln/detail/CVE-2026-145818) | Medium | 5.3 | GitBucket through 4.48.0 contains an incorrect authorization vulnerability in ApiRepositoryWebhookControllerBase that a… |
| 2026-12-06 19:16:58 | [CVE-2026-145819](https://nvd.nist.gov/vuln/detail/CVE-2026-145819) | Medium | 5.9 | Remark42 through 1.18.0 contains a path traversal vulnerability that allows authenticated commenters to touch, probe, a… |
| 2026-12-06 19:16:58 | [CVE-2026-145820](https://nvd.nist.gov/vuln/detail/CVE-2026-145820) | High | 8.7 | Dragonfly through 2.1.0 contains a memory exhaustion vulnerability in RespSrvParser::ParseArg that allows remote unauth… |
| 2026-12-06 19:16:59 | [CVE-2026-145821](https://nvd.nist.gov/vuln/detail/CVE-2026-145821) | High | 8.2 | Sim before 0.9.65 contains a path traversal vulnerability that allows unauthenticated attackers to read private Azure B… |
| 2026-12-06 19:16:59 | [CVE-2026-145822](https://nvd.nist.gov/vuln/detail/CVE-2026-145822) | High | 8.5 | Red Star OS 3.0 contains an os command injection vulnerability in the imagemount binary that allows local users to esca… |
| 2026-12-06 19:16:59 | [CVE-2026-145823](https://nvd.nist.gov/vuln/detail/CVE-2026-145823) | High | 8.5 | Red Star OS 3.0 contains an os command injection vulnerability in the duid root daemon via a world-writable System V sh… |
| 2026-12-06 19:16:59 | [CVE-2026-145824](https://nvd.nist.gov/vuln/detail/CVE-2026-145824) | High | 8.5 | Red Star OS 3.0 contains a privilege escalation vulnerability in securityd, which listens on a world-writable Unix sock… |
| 2026-12-06 19:16:59 | [CVE-2026-145825](https://nvd.nist.gov/vuln/detail/CVE-2026-145825) | Critical | 9.3 | Memphis through 1.4.4 contains a hardcoded default root password vulnerability that allows unauthenticated attackers to… |
| 2026-12-06 19:17:00 | [CVE-2026-145826](https://nvd.nist.gov/vuln/detail/CVE-2026-145826) | Critical | 9.1 | Assinador Serpro before 4.6.0 contains an improper certificate validation vulnerability that allows network-positioned… |
| 2026-12-06 19:17:00 | [CVE-2026-145827](https://nvd.nist.gov/vuln/detail/CVE-2026-145827) | Medium | 5.3 | Assinador Serpro before 4.6.0 contains a CORS misconfiguration vulnerability that allows malicious websites to access t… |
| 2026-12-06 19:17:00 | [CVE-2026-145828](https://nvd.nist.gov/vuln/detail/CVE-2026-145828) | Medium | 6.0 | Assinador Serpro before 4.6.0 contains a missing origin validation vulnerability in its WebSocket signing bridge that a… |
| 2026-12-06 19:17:00 | [CVE-2026-145829](https://nvd.nist.gov/vuln/detail/CVE-2026-145829) | Critical | 9.1 | Edgeless Systems Contrast through 1.28.1 contains an attestation binding weakness in attested TLS that binds evidence t… |
| 2026-12-06 19:17:00 | [CVE-2026-145830](https://nvd.nist.gov/vuln/detail/CVE-2026-145830) | High | 7.1 | Jupyter nbconvert 7.17.1 through 7.17.2 contains a path traversal vulnerability that allows attackers to read files by… |
| 2026-12-06 19:17:01 | [CVE-2026-145831](https://nvd.nist.gov/vuln/detail/CVE-2026-145831) | High | 8.8 | Tbed through 20240319 contains a path traversal vulnerability in SetFiles.changeFile_new that allows unauthenticated at… |
| 2026-12-06 19:17:01 | [CVE-2026-145832](https://nvd.nist.gov/vuln/detail/CVE-2026-145832) | High | 8.7 | Team Fortress 2 before build 26876676 contains a heap buffer overflow vulnerability that allows malicious VScripts to w… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
