# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-10 21:18 UTC

New CVEs published between 2026-12-10 20:19 UTC and 2026-12-10 21:18 UTC.

[Full CSV](data/new-cves-2026-12-10T21-18-33-694818Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-10 20:21:23 | [CVE-2026-149819](https://nvd.nist.gov/vuln/detail/CVE-2026-149819) | High | 8.1 | An authentication bypass vulnerability exists in multiple versions of OpenNMS Meridian and Horizon when Kerberos LDAP l… |
| 2026-12-10 20:21:23 | [CVE-2026-149822](https://nvd.nist.gov/vuln/detail/CVE-2026-149822) | Medium | 5.4 | A missing authorization vulnerability exists in multiple versions of OpenNMS Meridian and Horizon. Several state-changi… |
| 2026-12-10 20:21:23 | [CVE-2026-149826](https://nvd.nist.gov/vuln/detail/CVE-2026-149826) | Medium | 6.8 | DjVuLibre through 3.5.30.1 contains a memory allocation with excessive size vulnerability in JPEGDecoder::decode() that… |
| 2026-12-10 20:21:23 | [CVE-2026-149827](https://nvd.nist.gov/vuln/detail/CVE-2026-149827) | Medium | 4.8 | DjVuLibre through 3.5.30.1 contains a memory allocation with excessive size vulnerability in the IW44 wavelet decoder i… |
| 2026-12-10 20:21:24 | [CVE-2026-149828](https://nvd.nist.gov/vuln/detail/CVE-2026-149828) | Medium | 6.8 | DjVuLibre through 3.5.30.1 contains an allocation of resources without limits vulnerability in DjVuTXT::Zone::decode()… |
| 2026-12-10 20:21:24 | [CVE-2026-149829](https://nvd.nist.gov/vuln/detail/CVE-2026-149829) | Medium | 4.8 | DjVuLibre through 3.5.30.1 contains a path traversal vulnerability that allows attackers to read local files by supplyi… |
| 2026-12-10 20:21:24 | [CVE-2026-149830](https://nvd.nist.gov/vuln/detail/CVE-2026-149830) | High | 8.5 | Kima before 6.4.3 contains an uncontrolled search path element vulnerability in KimaResults.load() that allows attacker… |
| 2026-12-10 20:21:24 | [CVE-2026-149831](https://nvd.nist.gov/vuln/detail/CVE-2026-149831) | High | 8.5 | PyMeasure 0.8.0 through 0.16.0 contains an eval injection vulnerability in SequenceHandler.eval_string() that allows at… |
| 2026-12-10 20:21:24 | [CVE-2026-149832](https://nvd.nist.gov/vuln/detail/CVE-2026-149832) | High | 8.5 | RouteE-Powertrain 1.2.0 before 2.1.0 contains an unsafe deserialization vulnerability in NGBoostEstimator.from_bytes()… |
| 2026-12-10 20:21:25 | [CVE-2026-149833](https://nvd.nist.gov/vuln/detail/CVE-2026-149833) | High | 7.7 | gptme before 0.39.0 contains an incomplete disallowed input check in the shell tool's auto-approval hook that lets atta… |
| 2026-12-10 20:21:25 | [CVE-2026-149834](https://nvd.nist.gov/vuln/detail/CVE-2026-149834) | High | 8.5 | LibreYOLO through 1.8.0 contains an unsafe deserialization vulnerability in per-family model classes such as LibreUNet… |
| 2026-12-10 20:21:25 | [CVE-2026-149835](https://nvd.nist.gov/vuln/detail/CVE-2026-149835) | High | 8.5 | ScopeFoundry through 2.4.0 contains a code injection vulnerability in generate_loaders() that writes unescaped HDF5 dat… |
| 2026-12-10 20:21:25 | [CVE-2026-149836](https://nvd.nist.gov/vuln/detail/CVE-2026-149836) | High | 8.5 | DSI through 1.2.8 contains an eval injection vulnerability in Sqlite.find_cell() that allows attackers to execute Pytho… |
| 2026-12-10 20:21:25 | [CVE-2026-149837](https://nvd.nist.gov/vuln/detail/CVE-2026-149837) | High | 8.5 | pynapple 0.3.5 through 0.11.4 contains an unsafe deserialization vulnerability in its NPZ loader that unpickles object… |
| 2026-12-10 20:21:26 | [CVE-2026-149838](https://nvd.nist.gov/vuln/detail/CVE-2026-149838) | High | 8.5 | CellProfiler through 4.2.9 contains an eval injection vulnerability in Joiner.parse() that allows attackers to execute… |
| 2026-12-10 20:21:26 | [CVE-2026-149839](https://nvd.nist.gov/vuln/detail/CVE-2026-149839) | High | 8.5 | OCELOT through 26.6.1 contains a code injection vulnerability in read_lattice_elegant() in ocelot/adaptors/elegant2ocel… |
| 2026-12-10 20:21:26 | [CVE-2026-149840](https://nvd.nist.gov/vuln/detail/CVE-2026-149840) | High | 8.5 | OCELOT through 26.6.1 contains a code injection vulnerability in the MAD-X lattice importer that allows attackers to ex… |
| 2026-12-10 20:21:26 | [CVE-2026-149841](https://nvd.nist.gov/vuln/detail/CVE-2026-149841) | High | 8.1 | Postiz accepted a mobile sign-in credential on web pages outside the handoff it was meant for. Some authenticated reque… |
| 2026-12-10 20:21:26 | [CVE-2026-149842](https://nvd.nist.gov/vuln/detail/CVE-2026-149842) | Medium | 4.3 | The consent screen needed only the app image path, but Postiz returned the broader media record. Approved-app responses… |
| 2026-12-10 20:21:27 | [CVE-2026-39913](https://nvd.nist.gov/vuln/detail/CVE-2026-39913) | High | 8.7 | IRAD Inteli RIS contains a missing authentication vulnerability in its web portal that allows unauthenticated remote at… |
| 2026-12-10 20:21:27 | [CVE-2026-149843](https://nvd.nist.gov/vuln/detail/CVE-2026-149843) | High | 7.4 | Postiz did not reliably invalidate earlier session tokens when a password changed through account recovery. The fix rej… |
| 2026-12-10 20:21:28 | [CVE-2026-55492](https://nvd.nist.gov/vuln/detail/CVE-2026-55492) | Medium | 6.5 | OpenWrt mdnsd is a multicast DNS daemon used by OpenWrt. Prior to commit 1b5e7bf1cec775b89f1a6068dc0b9df3593b5986, umdn… |
| 2026-12-10 20:21:30 | [CVE-2026-62678](https://nvd.nist.gov/vuln/detail/CVE-2026-62678) | High | 7.7 | Kanban is a local web application for running CLI agents in parallel. Prior to 0.1.66, the localhost runtime server did… |
| 2026-12-10 20:21:32 | [CVE-2026-71431](https://nvd.nist.gov/vuln/detail/CVE-2026-71431) | High | 7.2 | SamWaf is a lightweight, open-source web application firewall. Prior to 1.3.21-beta.8, the authenticated SQL query API… |
| 2026-12-10 20:21:32 | [CVE-2026-71432](https://nvd.nist.gov/vuln/detail/CVE-2026-71432) | Medium | 4.4 | SamWaf is a lightweight, open-source web application firewall. Prior to 1.3.21-beta.8, the management console hashes ad… |
| 2026-12-10 20:21:33 | [CVE-2026-75515](https://nvd.nist.gov/vuln/detail/CVE-2026-75515) | Low | 3.1 | async-upnp-client is an asynchronous UPnP client library for Python. Prior to 0.47.1, automatic UPnP discovery accepts… |
| 2026-12-10 20:21:34 | [CVE-2026-85273](https://nvd.nist.gov/vuln/detail/CVE-2026-85273) | High | 7.7 | Braintrust is a JavaScript tracing and evaluation library. From 0.4.0 until 3.23.1, Claude Agent SDK instrumentation ad… |
| 2026-12-10 20:21:34 | [CVE-2026-85276](https://nvd.nist.gov/vuln/detail/CVE-2026-85276) | High | 7.7 | Braintrust is a platform and SDK for tracing, evaluating, and improving AI applications. From 0.2.0 until 0.28.0, Brain… |
| 2026-12-10 20:21:34 | [CVE-2026-85722](https://nvd.nist.gov/vuln/detail/CVE-2026-85722) | Medium | 5.9 | tinyhttp is a minimal, fast web framework for Node.js intended as an Express alternative. Prior to 2.2.6, the @tinyhttp… |
| 2026-12-10 20:21:34 | [CVE-2026-85989](https://nvd.nist.gov/vuln/detail/CVE-2026-85989) | Medium | 4.3 | tinyhttp is a minimal, fast web framework for Node.js intended as an Express alternative. From 2.2.11 until 2.2.13, the… |
| 2026-12-10 20:21:34 | [CVE-2026-85991](https://nvd.nist.gov/vuln/detail/CVE-2026-85991) | Medium | 6.7 | deja-vu is a local memory and search tool for coding-agent session histories. Prior to 0.13.0, backupOnce and writeIfCh… |
| 2026-12-10 20:21:35 | [CVE-2026-92264](https://nvd.nist.gov/vuln/detail/CVE-2026-92264) | High | 7.5 | Lutece Blobstore is a filesystem-backed blob storage plugin for Lutece applications. Prior to 2.1.3, the unauthenticate… |
| 2026-12-10 20:21:36 | [CVE-2026-92691](https://nvd.nist.gov/vuln/detail/CVE-2026-92691) | Medium | 6.9 | FromChat is a messaging platform with a Python backend service. Prior to 1.1.1, when YANDEX_OAUTH_REQUIRED is enabled,… |
| 2026-12-10 20:21:36 | [CVE-2026-92696](https://nvd.nist.gov/vuln/detail/CVE-2026-92696) | High | 8.2 | HAProxy OpenManager is a web-based platform for centrally managing and monitoring HAProxy environments. Prior to 1.8.10… |
| 2026-12-10 20:21:36 | [CVE-2026-93415](https://nvd.nist.gov/vuln/detail/CVE-2026-93415) | Critical | 9.9 | HAProxy OpenManager is a web-based platform for centrally managing and monitoring HAProxy environments. Prior to 1.8.10… |
| 2026-12-10 20:21:36 | [CVE-2026-93416](https://nvd.nist.gov/vuln/detail/CVE-2026-93416) | Medium | 6.1 | HAProxy OpenManager is a web-based platform for centrally managing and monitoring HAProxy environments. Prior to 1.8.10… |
| 2026-12-10 21:17:28 | [CVE-2026-137352](https://nvd.nist.gov/vuln/detail/CVE-2026-137352) | High | 7.4 | LimeSurvey Community Edition versions 7.12.1 through 7.13.1 contain a stored cross-site scripting vulnerability in Map… |
| 2026-12-10 21:17:36 | [CVE-2026-149867](https://nvd.nist.gov/vuln/detail/CVE-2026-149867) | Medium | 5.4 | Postiz did not prevent other sites from framing its OAuth consent screen. A signed-in user could be misled about an aut… |
| 2026-12-10 21:17:36 | [CVE-2026-149870](https://nvd.nist.gov/vuln/detail/CVE-2026-149870) | High | 7.4 | Postiz did not invalidate earlier reset links after a successful password reset. The fix gives new reset links a 20-min… |
| 2026-12-10 21:17:36 | [CVE-2026-149876](https://nvd.nist.gov/vuln/detail/CVE-2026-149876) | Medium | 6.5 | Postiz exposed the organization API key to administrators without distinguishing a platform-super-admin-owned organizat… |
| 2026-12-10 21:17:37 | [CVE-2026-149877](https://nvd.nist.gov/vuln/detail/CVE-2026-149877) | Medium | 6.1 | The extension did not bind every refresh destination to the Postiz web origin that configured it and did not revalidate… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
