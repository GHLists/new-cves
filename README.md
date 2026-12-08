# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-08 10:18 UTC

New CVEs published between 2026-12-08 09:20 UTC and 2026-12-08 10:18 UTC.

[Full CSV](data/new-cves-2026-12-08T10-18-41-809325Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-08 10:17:02 | [CVE-2026-141676](https://nvd.nist.gov/vuln/detail/CVE-2026-141676) | High | 8.7 | JMA Standard Receipt Software WebORCA On-Premises Edition provided by ORCA Management Organization Co., Ltd. contains a… |
| 2026-12-08 10:17:02 | [CVE-2026-144462](https://nvd.nist.gov/vuln/detail/CVE-2026-144462) | Medium | 5.3 | Hasura v3 Engine v2024.11.05 before v2026.07.15 contains an improper authorization vulnerability in the query planner's… |
| 2026-12-08 10:17:03 | [CVE-2026-144469](https://nvd.nist.gov/vuln/detail/CVE-2026-144469) | High | 7.2 | ESP-IDF 5.5 before 5.5.4 contains a nonce reuse vulnerability in the ESP-TEE secure storage AEAD service, where generat… |
| 2026-12-08 10:17:03 | [CVE-2026-144470](https://nvd.nist.gov/vuln/detail/CVE-2026-144470) | High | 7.1 | ESP-IDF 3.2 before 5.1.7, 5.2 before 5.2.7, 5.3 before 5.3.5, 5.4 before 5.4.4, and 5.5 before 5.5.3 contains a NULL po… |
| 2026-12-08 10:17:03 | [CVE-2026-144483](https://nvd.nist.gov/vuln/detail/CVE-2026-144483) | High | 7.1 | GLPI 10.0.0 before 11.0.12 contains an authorization bypass vulnerability in the update branch of front/ticket.form.php… |
| 2026-12-08 10:17:03 | [CVE-2026-144484](https://nvd.nist.gov/vuln/detail/CVE-2026-144484) | High | 7.0 | NocoDB 0.252.0 before 2026.10.1 contains a missing authorization vulnerability in SourcesService.baseCreate() in packag… |
| 2026-12-08 10:17:03 | [CVE-2026-144485](https://nvd.nist.gov/vuln/detail/CVE-2026-144485) | Medium | 6.9 | NocoDB before 2026.11.0 contains an information exposure vulnerability in the public shared-view relation endpoints pub… |
| 2026-12-08 10:17:04 | [CVE-2026-144486](https://nvd.nist.gov/vuln/detail/CVE-2026-144486) | Medium | 5.1 | Vendure before 3.6.5 contains an improper authorization vulnerability in the update() methods of PaymentMethodService,… |
| 2026-12-08 10:17:04 | [CVE-2026-144487](https://nvd.nist.gov/vuln/detail/CVE-2026-144487) | High | 8.6 | Vendure before 3.7.3 contains an information exposure vulnerability in RequestContext.serialize() in packages/core/src/… |
| 2026-12-08 10:17:04 | [CVE-2026-146995](https://nvd.nist.gov/vuln/detail/CVE-2026-146995) | Medium | 4.3 | Missing authorization in ChatController.CreateChat and SearchController in CervantesSec Cervantes version v1.3-beta cou… |
| 2026-12-08 10:17:04 | [CVE-2026-146996](https://nvd.nist.gov/vuln/detail/CVE-2026-146996) | Critical | 9.4 | MISP contains a SQL injection vulnerability affecting several endpoints that accept JSON-encoded lists of identifiers.… |
| 2026-12-08 10:17:05 | [CVE-2026-146997](https://nvd.nist.gov/vuln/detail/CVE-2026-146997) | Medium | 5.1 | MISP contains a server-side request forgery weakness in how it handles administrator-supplied outbound request destinat… |
| 2026-12-08 10:17:05 | [CVE-2026-146998](https://nvd.nist.gov/vuln/detail/CVE-2026-146998) | Critical | 10.0 | MISP delegates JSON encoding to the simdjson_plus PHP extension (version 1.0.0) when it is installed. That extension's… |
| 2026-12-08 10:17:05 | [CVE-2026-146999](https://nvd.nist.gov/vuln/detail/CVE-2026-146999) | Medium | 5.3 | MISP contained an authorization bypass in its tag attachment mechanism for attributes. When tags were attached to attri… |
| 2026-12-08 10:17:05 | [CVE-2026-147000](https://nvd.nist.gov/vuln/detail/CVE-2026-147000) | Medium | 5.3 | MISP is an open-source threat intelligence platform. A vulnerability exists where a read-only API key is not restricted… |
| 2026-12-08 10:17:05 | [CVE-2026-147001](https://nvd.nist.gov/vuln/detail/CVE-2026-147001) | Medium | 5.3 | MISP contains an authorization weakness in the check applied when an existing sharing group is updated. The check verif… |
| 2026-12-08 10:17:06 | [CVE-2026-147003](https://nvd.nist.gov/vuln/detail/CVE-2026-147003) | Medium | 5.3 | MISP contains an authorization vulnerability in its sharing group access control. When a sharing group identifier is su… |
| 2026-12-08 10:17:06 | [CVE-2026-147005](https://nvd.nist.gov/vuln/detail/CVE-2026-147005) | Medium | 5.3 | MISP's processing of module results data failed to validate that object identifiers supplied by the client or an enrich… |
| 2026-12-08 10:17:06 | [CVE-2026-147006](https://nvd.nist.gov/vuln/detail/CVE-2026-147006) | Medium | 6.9 | The servers/cspReport endpoint in MISP accepts Content Security Policy violation reports from unauthenticated clients.… |
| 2026-12-08 10:17:06 | [CVE-2026-147007](https://nvd.nist.gov/vuln/detail/CVE-2026-147007) | Medium | 5.3 | MISP contained a vulnerability where form security (CSRF protection) and current-password confirmation were waived base… |
| 2026-12-08 10:17:07 | [CVE-2026-147008](https://nvd.nist.gov/vuln/detail/CVE-2026-147008) | Medium | 5.1 | MISP contains a stored cross-site scripting vulnerability in the galaxy cluster fork form. When a user forks a galaxy c… |
| 2026-12-08 10:17:07 | [CVE-2026-147009](https://nvd.nist.gov/vuln/detail/CVE-2026-147009) | Medium | 5.3 | MISP does not consistently apply the requesting user's access control to the cluster that a galaxy cluster relation poi… |
| 2026-12-08 10:17:07 | [CVE-2026-147010](https://nvd.nist.gov/vuln/detail/CVE-2026-147010) | Medium | 6.9 | MISP marks certain events as protected and signs them with PGP to provide integrity and authenticity. The legacy signat… |
| 2026-12-08 10:17:07 | [CVE-2026-147011](https://nvd.nist.gov/vuln/detail/CVE-2026-147011) | High | 7.1 | MISP uses OpenPGP signatures to authenticate protected events and verify the identity of the submitting party. The unde… |
| 2026-12-08 10:17:08 | [CVE-2026-147013](https://nvd.nist.gov/vuln/detail/CVE-2026-147013) | Medium | 5.3 | MISP contains an authorization flaw in the object grouping workflow that allows an authenticated user with permission t… |
| 2026-12-08 10:17:08 | [CVE-2026-147014](https://nvd.nist.gov/vuln/detail/CVE-2026-147014) | Medium | 5.3 | The attributes/removeTag endpoint in MISP contains an authorization bypass that allows an authenticated user with tagge… |
| 2026-12-08 10:17:08 | [CVE-2026-147015](https://nvd.nist.gov/vuln/detail/CVE-2026-147015) | Medium | 5.3 | MISP's bulk galaxy element deletion functionality improperly enforces authorization when processing user-supplied selec… |
| 2026-12-08 10:17:08 | [CVE-2026-147012](https://nvd.nist.gov/vuln/detail/CVE-2026-147012) | High | 7.1 | MISP contains an authorization weakness in its audit log and legacy log viewing functionality that allows organisation… |
| 2026-12-08 10:17:09 | [CVE-2026-147016](https://nvd.nist.gov/vuln/detail/CVE-2026-147016) | Medium | 5.1 | MISP's event view filter builder copies query-string filter parameters into the page, including their array keys. When… |
| 2026-12-08 10:17:09 | [CVE-2026-147017](https://nvd.nist.gov/vuln/detail/CVE-2026-147017) | Critical | 9.2 | MISP feed event fetching trusted the protection flag supplied by the incoming feed copy rather than the state of the lo… |
| 2026-12-08 10:17:09 | [CVE-2026-147018](https://nvd.nist.gov/vuln/detail/CVE-2026-147018) | High | 8.6 | MISP's REST API event editing endpoint performs authorization checks against the event identified in the URL path but u… |
| 2026-12-08 10:17:09 | [CVE-2026-147019](https://nvd.nist.gov/vuln/detail/CVE-2026-147019) | Medium | 5.3 | MISP's galaxy cluster and galaxy edit endpoints authorized the record identified in the request URL but then saved the… |
| 2026-12-08 10:17:10 | [CVE-2026-147020](https://nvd.nist.gov/vuln/detail/CVE-2026-147020) | Medium | 4.8 | MISP contains a reflected cross-site scripting vulnerability in the object row retrieval endpoint. A user-supplied rout… |
| 2026-12-08 10:17:10 | [CVE-2026-147021](https://nvd.nist.gov/vuln/detail/CVE-2026-147021) | Medium | 5.3 | MISP is an open source platform for sharing threat intelligence. In affected versions the access-control configuration… |
| 2026-12-08 10:17:10 | [CVE-2026-147022](https://nvd.nist.gov/vuln/detail/CVE-2026-147022) | High | 8.2 | MISP's bundled galaxy update mechanism identified target galaxies by type rather than by UUID. When a user with galaxy… |
| 2026-12-08 10:17:10 | [CVE-2026-147023](https://nvd.nist.gov/vuln/detail/CVE-2026-147023) | Medium | 5.3 | MISP exposed several state-changing operations as HTTP GET endpoints, leaving them vulnerable to Cross-Site Request For… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
