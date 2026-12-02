# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-02 21:20 UTC

New CVEs published between 2026-12-02 20:21 UTC and 2026-12-02 21:20 UTC.

[Full CSV](data/new-cves-2026-12-02T21-20-33-235874Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-02 21:18:05 | [CVE-2026-136612](https://nvd.nist.gov/vuln/detail/CVE-2026-136612) | High | 8.8 | A flaw was found in Kiali. The /api/tracing/check endpoint accepts a caller-supplied tracing configuration, including t… |
| 2026-12-02 21:18:05 | [CVE-2026-137601](https://nvd.nist.gov/vuln/detail/CVE-2026-137601) | High | 8.1 | Improper authentication in the external identity provider (Microsoft Entra ID) sign-in flow in Devolutions Server 2026.… |
| 2026-12-02 21:18:06 | [CVE-2026-138001](https://nvd.nist.gov/vuln/detail/CVE-2026-138001) | Medium | 5.9 | Docker Sandboxes versions since 0.27.0, before 0.55.0 substituted custom-secret placeholders in arbitrary outbound requ… |
| 2026-12-02 21:18:06 | [CVE-2026-138114](https://nvd.nist.gov/vuln/detail/CVE-2026-138114) | Critical | 9.1 | Improper authentication in the login feature in Devolutions Server 2026.3.15.0 and earlier allows an unauthenticated at… |
| 2026-12-02 21:18:07 | [CVE-2026-140045](https://nvd.nist.gov/vuln/detail/CVE-2026-140045) | High | 8.7 | Binalyze AIR contains an endpoint that allows an unauthenticated, remote attacker to obtain an authorization token that… |
| 2026-12-02 21:18:07 | [CVE-2026-140046](https://nvd.nist.gov/vuln/detail/CVE-2026-140046) | Medium | 6.7 | Binalyze AIR contains a CLI flag that allows for protected uninstallation without validating the token scope. A local,… |
| 2026-12-02 21:18:07 | [CVE-2026-140047](https://nvd.nist.gov/vuln/detail/CVE-2026-140047) | High | 7.1 | Binalyze AIR inherits the permissions of the installation directory and stores active credentials in cleartext in 'conf… |
| 2026-12-02 21:18:07 | [CVE-2026-140048](https://nvd.nist.gov/vuln/detail/CVE-2026-140048) | Medium | 6.9 | Binalyze AIR for Windows logs an organization's deployment token in cleartext in 'AIR.Log.txt' during endpoint registra… |
| 2026-12-02 21:18:07 | [CVE-2026-140049](https://nvd.nist.gov/vuln/detail/CVE-2026-140049) | High | 8.5 | Binalyze AIR for Windows creates three log files (AIR.Log.txt, AIR.Process.Log.txt, TACTICAL-Legacy.Log.txt) with a NUL… |
| 2026-12-02 21:18:08 | [CVE-2026-141353](https://nvd.nist.gov/vuln/detail/CVE-2026-141353) | Critical | 10.0 | NASA Trick Simulation Environment prior to version 25.1.0 enables the "variable server" function by default with no aut… |
| 2026-12-02 21:18:08 | [CVE-2026-141441](https://nvd.nist.gov/vuln/detail/CVE-2026-141441) | Medium | 5.4 | Path traversal in the Synchronizer entry configuration in Devolutions Server 2026.3.15.0 and earlier allows an authenti… |
| 2026-12-02 21:18:08 | [CVE-2026-141442](https://nvd.nist.gov/vuln/detail/CVE-2026-141442) | Medium | 6.5 | Insecure direct object reference in the connection entry duplication feature in Devolutions Server 2026.3.15.0 and earl… |
| 2026-12-02 21:18:08 | [CVE-2026-141443](https://nvd.nist.gov/vuln/detail/CVE-2026-141443) |  |  | Path traversal in the backup job configuration in Devolutions Server 2026.3.15.0 and earlier allows an authenticated at… |
| 2026-12-02 21:18:08 | [CVE-2026-141444](https://nvd.nist.gov/vuln/detail/CVE-2026-141444) | Low | 3.5 | Improper input validation in the document entry feature in Devolutions Server 2026.3.15.0 and earlier allows an authent… |
| 2026-12-02 21:18:09 | [CVE-2026-141445](https://nvd.nist.gov/vuln/detail/CVE-2026-141445) | Medium | 5.4 | Path traversal in the session recording feature in Devolutions Server 2026.3.15.0 and earlier allows an authenticated a… |
| 2026-12-02 21:18:09 | [CVE-2026-141446](https://nvd.nist.gov/vuln/detail/CVE-2026-141446) | Low | 2.7 | Improper removal of sensitive information before transfer in the backup job feature in Devolutions Server 2026.3.15.0 a… |
| 2026-12-02 21:18:09 | [CVE-2026-141447](https://nvd.nist.gov/vuln/detail/CVE-2026-141447) | Medium | 5.4 | Improper access control in the vault entry management feature in Devolutions Server 2026.3.15.0 and earlier allows an a… |
| 2026-12-02 21:18:09 | [CVE-2026-141451](https://nvd.nist.gov/vuln/detail/CVE-2026-141451) | Medium | 5.4 | Authorization bypass through a user-controlled key in the dashboard layout feature in Devolutions Server 2026.3.15.0 an… |
| 2026-12-02 21:18:09 | [CVE-2026-141454](https://nvd.nist.gov/vuln/detail/CVE-2026-141454) |  |  | Improper access control in the Synchronizer entry template feature in Devolutions Server 2026.3.15.0 and earlier allows… |
| 2026-12-02 21:18:09 | [CVE-2026-141456](https://nvd.nist.gov/vuln/detail/CVE-2026-141456) | Medium | 5.3 | Open redirect in the login page in Devolutions Server 2026.3.15.0 and earlier allows a remote attacker to redirect user… |
| 2026-12-02 21:18:10 | [CVE-2026-141457](https://nvd.nist.gov/vuln/detail/CVE-2026-141457) | Medium | 6.5 | Improper access control in the password reset feature in Devolutions Server 2026.3.15.0 and earlier allows an authentic… |
| 2026-12-02 21:18:10 | [CVE-2026-141459](https://nvd.nist.gov/vuln/detail/CVE-2026-141459) |  |  | Server-side request forgery in the PingOne groups feature in Devolutions Server 2026.3.15.0 and earlier allows an authe… |
| 2026-12-02 21:18:10 | [CVE-2026-141460](https://nvd.nist.gov/vuln/detail/CVE-2026-141460) | Low | 3.5 | Cross-site request forgery through client-side path traversal in the generated API path parameters of the web interface… |
| 2026-12-02 21:18:11 | [CVE-2026-141555](https://nvd.nist.gov/vuln/detail/CVE-2026-141555) | Medium | 4.7 | lxml-html-clean is an HTML cleaning library for Python. Prior to 0.4.7, Cleaner in lxml_html_clean/clean.py configured… |
| 2026-12-02 21:18:11 | [CVE-2026-141556](https://nvd.nist.gov/vuln/detail/CVE-2026-141556) | Medium | 4.7 | lxml-html-clean is an HTML cleaning library for Python. In versions through 0.4.6, Cleaner in lxml_html_clean/clean.py… |
| 2026-12-02 21:18:11 | [CVE-2026-141557](https://nvd.nist.gov/vuln/detail/CVE-2026-141557) | Medium | 4.3 | Potato is a portable annotation tool. From 2.4.0 until 2.14.1, deployments using the web_agent_trace or web_agent_recor… |
| 2026-12-02 21:18:11 | [CVE-2026-142134](https://nvd.nist.gov/vuln/detail/CVE-2026-142134) | High | 8.4 | Uncontrolled search path element in the workflow linting tools in AWS HealthOmics MCP Server (aws-healthomics-mcp-serve… |
| 2026-12-02 21:18:16 | [CVE-2026-142549](https://nvd.nist.gov/vuln/detail/CVE-2026-142549) | Medium | 4.9 | JWTKit is a Swift library for signing and verifying JSON Web Tokens. Prior to 5.8.0, X5CVerifier.verifyJWS() in Sources… |
| 2026-12-02 21:18:16 | [CVE-2026-142550](https://nvd.nist.gov/vuln/detail/CVE-2026-142550) | High | 7.5 | JWTKit is a Swift library for signing and verifying JSON Web Tokens. Prior to 5.8.0, JWTKeyCollection.verify() in Sourc… |
| 2026-12-02 21:18:16 | [CVE-2026-142551](https://nvd.nist.gov/vuln/detail/CVE-2026-142551) | High | 8.1 | JWTKit is a Swift library for signing and verifying JSON Web Tokens. From 4.0.0 until 5.8.0, JWTSigner.verify() in Sour… |
| 2026-12-02 21:18:17 | [CVE-2026-80325](https://nvd.nist.gov/vuln/detail/CVE-2026-80325) | Critical | 9.3 | Incorrect Permission Assignment for Critical Resource vulnerability in PingIDM allows an authenticated user to use poli… |
| 2026-12-02 21:18:17 | [CVE-2026-80326](https://nvd.nist.gov/vuln/detail/CVE-2026-80326) | Critical | 9.3 | Improper Preservation of Permissions vulnerability in PingIDM allows a lower privileged user to bypass field-level acce… |
| 2026-12-02 21:18:17 | [CVE-2026-95800](https://nvd.nist.gov/vuln/detail/CVE-2026-95800) | High | 8.1 | A vulnerability in the HPE Networking SSE agent for Windows could allow an unauthenticated remote attacker to execute a… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
