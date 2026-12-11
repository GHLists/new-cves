# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-11 18:19 UTC

New CVEs published between 2026-12-11 17:18 UTC and 2026-12-11 18:19 UTC.

[Full CSV](data/new-cves-2026-12-11T18-19-19-200087Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-11 17:20:28 | [CVE-2026-105819](https://nvd.nist.gov/vuln/detail/CVE-2026-105819) | High | 8.6 | Sunhillo Sureline devices ship with a hard-coded secret used to compute the expected response to a challenge in the tex… |
| 2026-12-11 17:20:32 | [CVE-2026-119676](https://nvd.nist.gov/vuln/detail/CVE-2026-119676) | High | 8.6 | An attacker can execute arbitrary commands as root by placing a malicious configuration file on the target device. The… |
| 2026-12-11 17:20:33 | [CVE-2026-121840](https://nvd.nist.gov/vuln/detail/CVE-2026-121840) | Critical | 9.1 | A flaw was found in the Quarkus HTTP security component, which is used to manage access controls for web applications.… |
| 2026-12-11 17:20:33 | [CVE-2026-121844](https://nvd.nist.gov/vuln/detail/CVE-2026-121844) | Critical | 9.1 | A flaw was found in the Quarkus HTTP security component, which is used to protect web applications and services. The is… |
| 2026-12-11 17:20:34 | [CVE-2026-125935](https://nvd.nist.gov/vuln/detail/CVE-2026-125935) | High | 8.4 | In Sungrow Logger1000A, an attacker with access to affected management interfaces may be able to authenticate using pub… |
| 2026-12-11 17:20:37 | [CVE-2026-137152](https://nvd.nist.gov/vuln/detail/CVE-2026-137152) | Medium | 6.9 | Allocation of Resources Without Limits or Throttling vulnerability in ericmj decimal allows Denial of Service. Decimal.… |
| 2026-12-11 17:20:40 | [CVE-2026-146866](https://nvd.nist.gov/vuln/detail/CVE-2026-146866) |  |  | In the Apache Airflow FAB auth manager, logout did not end the server-side session. Anyone holding a copy of a user's s… |
| 2026-12-11 17:20:42 | [CVE-2026-149051](https://nvd.nist.gov/vuln/detail/CVE-2026-149051) |  |  | The Amazon provider's AwsToAwsBaseOperator rendered its source connection id a second time as the unset dest_aws_conn_i… |
| 2026-12-11 17:20:42 | [CVE-2026-149052](https://nvd.nist.gov/vuln/detail/CVE-2026-149052) |  |  | The Google provider's BigQueryToMySqlOperator rendered its dataset_id and table_id template fields twice. When a Dag pa… |
| 2026-12-11 17:20:42 | [CVE-2026-149638](https://nvd.nist.gov/vuln/detail/CVE-2026-149638) | Medium | 6.0 | The request size, file size and file count limits that a Vaadin Flow application configures for an upload, on an Upload… |
| 2026-12-11 17:20:42 | [CVE-2026-149639](https://nvd.nist.gov/vuln/detail/CVE-2026-149639) | Low | 2.1 | Vaadin Flow did not prevent application data from using the reserved keys of JSON objects passed as parameters of Eleme… |
| 2026-12-11 17:20:45 | [CVE-2026-150002](https://nvd.nist.gov/vuln/detail/CVE-2026-150002) | High | 8.7 | Tinyhttp @tinyhttp/send before 2.2.13 contains an uncaught exception vulnerability in sendFile() that allows unauthenti… |
| 2026-12-11 17:20:45 | [CVE-2026-150003](https://nvd.nist.gov/vuln/detail/CVE-2026-150003) | Medium | 6.8 | FFmpeg 8.0 through 9.1 contains a NULL pointer dereference vulnerability in gamut_from_colorspace() in libswscale/cms.c… |
| 2026-12-11 17:20:45 | [CVE-2026-150004](https://nvd.nist.gov/vuln/detail/CVE-2026-150004) | Medium | 6.3 | Mews/pos through 2.0.0 contains an observable timing discrepancy vulnerability in check3DHash() that allows remote atta… |
| 2026-12-11 17:20:46 | [CVE-2026-150005](https://nvd.nist.gov/vuln/detail/CVE-2026-150005) | High | 8.5 | ITK itk-ioscanco 1.0.1 before 1.0.3 contains a heap-based buffer overflow in AIMHeaderIO::ReadHeader() that copies an u… |
| 2026-12-11 17:20:46 | [CVE-2026-150006](https://nvd.nist.gov/vuln/detail/CVE-2026-150006) | High | 8.6 | Webmin 2.003 before 2.660 contains an incorrect permission assignment vulnerability in syslog/save_log.cgi that allows… |
| 2026-12-11 17:20:46 | [CVE-2026-150007](https://nvd.nist.gov/vuln/detail/CVE-2026-150007) | High | 8.3 | Open5GS through 2.8.0 contains a use-after-free vulnerability in the AMF that allows an SBI network function peer to co… |
| 2026-12-11 17:20:46 | [CVE-2026-150008](https://nvd.nist.gov/vuln/detail/CVE-2026-150008) | High | 8.3 | Open5GS through 2.8.0 contains a use-after-free vulnerability in the PCF that allows SBI network function peers to corr… |
| 2026-12-11 17:20:47 | [CVE-2026-150128](https://nvd.nist.gov/vuln/detail/CVE-2026-150128) | High | 8.3 | Open5GS through 2.8.0 contains a use-after-free vulnerability in the UDM that allows a network function peer on the SBI… |
| 2026-12-11 17:20:47 | [CVE-2026-150129](https://nvd.nist.gov/vuln/detail/CVE-2026-150129) | High | 8.2 | faye-websocket 0.11.0 before 0.13.1 contains an improper certificate validation vulnerability in Faye::WebSocket::Clien… |
| 2026-12-11 17:20:47 | [CVE-2026-150130](https://nvd.nist.gov/vuln/detail/CVE-2026-150130) | Medium | 5.1 | Seafile Seahub 9.0.7 before 13.0.31 and 14.0.0 before 14.0.11 contains a stored cross-site scripting vulnerability in f… |
| 2026-12-11 17:20:47 | [CVE-2026-150131](https://nvd.nist.gov/vuln/detail/CVE-2026-150131) | Medium | 5.3 | GLPI 11.0.0 through 11.0.14 and 12.0.0 through 12.0.3 contains a missing authorization vulnerability in the form destin… |
| 2026-12-11 17:20:47 | [CVE-2026-150132](https://nvd.nist.gov/vuln/detail/CVE-2026-150132) | Medium | 6.9 | libcaca through 0.99.beta20 contains an integer overflow vulnerability in import_caca() in caca/codec/import.c that all… |
| 2026-12-11 17:20:48 | [CVE-2026-150133](https://nvd.nist.gov/vuln/detail/CVE-2026-150133) | Medium | 6.9 | libcaca through 0.99.beta20 contains an integer overflow vulnerability in import_caca() in caca/codec/import.c that all… |
| 2026-12-11 17:20:48 | [CVE-2026-150134](https://nvd.nist.gov/vuln/detail/CVE-2026-150134) | Medium | 4.8 | libcaca through 0.99.beta20 contains an out-of-bounds read vulnerability in caca_import_canvas_from_memory() BIN format… |
| 2026-12-11 17:20:48 | [CVE-2026-150135](https://nvd.nist.gov/vuln/detail/CVE-2026-150135) | High | 8.7 | Sudo 1.9.8 through 1.9.17p2 contains a NULL pointer dereference vulnerability in sudo_logsrvd that allows unauthenticat… |
| 2026-12-11 17:20:48 | [CVE-2026-150136](https://nvd.nist.gov/vuln/detail/CVE-2026-150136) | High | 7.1 | libnetconf2 3.5.1 through 4.6.4 contains an access of uninitialized pointer vulnerability in build_module_info_yl() tha… |
| 2026-12-11 17:20:49 | [CVE-2026-150137](https://nvd.nist.gov/vuln/detail/CVE-2026-150137) | High | 7.1 | CESNET libnetconf2 2.0.1 through 4.6.4 contains a type confusion vulnerability in nc_server_recv_hello_io() and nc_clie… |
| 2026-12-11 17:20:49 | [CVE-2026-150202](https://nvd.nist.gov/vuln/detail/CVE-2026-150202) | Medium | 5.3 | DokuWiki before 2026-07-14d contains a reflected cross-site scripting vulnerability that allows unauthenticated attacke… |
| 2026-12-11 17:20:49 | [CVE-2026-150203](https://nvd.nist.gov/vuln/detail/CVE-2026-150203) | High | 7.1 | Avo before 3.35.7 and 4.0.0.beta.1 before 4.5.11 contains an uncontrolled resource consumption vulnerability that allow… |
| 2026-12-11 17:20:49 | [CVE-2026-150204](https://nvd.nist.gov/vuln/detail/CVE-2026-150204) | High | 7.1 | Cyberduck through 9.6.0 contains an XML external entity injection vulnerability in SaxPropFindResponseHandler getMultis… |
| 2026-12-11 17:20:49 | [CVE-2026-150205](https://nvd.nist.gov/vuln/detail/CVE-2026-150205) | High | 8.7 | Tinyhttp @tinyhttp/res before 2.3.3 and @tinyhttp/app before 3.0.19 contain a path traversal vulnerability in res.downl… |
| 2026-12-11 17:20:50 | [CVE-2026-150206](https://nvd.nist.gov/vuln/detail/CVE-2026-150206) | High | 8.7 | Seafile Seafevents through 13.0.32 and 14.0.0 through 14.0.12 contains an SQL injection vulnerability in create_fileuui… |
| 2026-12-11 17:20:50 | [CVE-2026-150207](https://nvd.nist.gov/vuln/detail/CVE-2026-150207) | High | 8.7 | Strawberry GraphQL 0.78.0 before 0.343.3 contains an inefficient algorithmic complexity vulnerability in the QueryDepth… |
| 2026-12-11 17:20:50 | [CVE-2026-150208](https://nvd.nist.gov/vuln/detail/CVE-2026-150208) | High | 8.8 | NASA-AMMOS BSL main-branch commits 40d6ee6 before 8fab038 contain a heap out-of-bounds write vulnerability in BSLX_Cose… |
| 2026-12-11 17:20:50 | [CVE-2026-150257](https://nvd.nist.gov/vuln/detail/CVE-2026-150257) | Medium | 6.9 | Laravel-S from 3.7.22 before 3.7.45 and from 3.8.0 before 3.8.10 contains an improper output escaping vulnerability in… |
| 2026-12-11 17:20:50 | [CVE-2026-150258](https://nvd.nist.gov/vuln/detail/CVE-2026-150258) | Medium | 5.3 | f-ck_data_brokers from 1.0.0.post202612051237 before 1.0.0.post202612102153 contains a server-side request forgery vuln… |
| 2026-12-11 17:20:51 | [CVE-2026-150259](https://nvd.nist.gov/vuln/detail/CVE-2026-150259) | Low | 2.3 | ngx-cookie-service from 1.0.0 before 22.2.2 contains a cookie prefix bypass in CookieService.getAll() because it URL-de… |
| 2026-12-11 17:20:51 | [CVE-2026-150260](https://nvd.nist.gov/vuln/detail/CVE-2026-150260) | Medium | 5.3 | @mantine/form from 5.0.0 before 9.9.1 contains a prototype pollution vulnerability in the setPath function that allows… |
| 2026-12-11 17:20:51 | [CVE-2026-150261](https://nvd.nist.gov/vuln/detail/CVE-2026-150261) | Medium | 5.3 | Agenta from 0.119.0 before 0.133.3 contains a server-side request forgery vulnerability in the LLM gateway Vertex AI au… |
| 2026-12-11 17:20:51 | [CVE-2026-150262](https://nvd.nist.gov/vuln/detail/CVE-2026-150262) | Medium | 5.3 | Stoatchat before 0.16.6 contains an incorrect authorization vulnerability in the set_role_permissions handler that allo… |
| 2026-12-11 17:20:51 | [CVE-2026-150263](https://nvd.nist.gov/vuln/detail/CVE-2026-150263) | Medium | 6.0 | Concord-mcp from 0.3.0 before 0.7.2 contains an encryption downgrade vulnerability that allows a malicious Concord serv… |
| 2026-12-11 17:20:52 | [CVE-2026-150264](https://nvd.nist.gov/vuln/detail/CVE-2026-150264) | High | 8.7 | OpenSpout 3.4.0 before 5.15.5 contains a memory allocation with excessive size value vulnerability in the ODS reader's… |
| 2026-12-11 17:20:52 | [CVE-2026-150265](https://nvd.nist.gov/vuln/detail/CVE-2026-150265) | High | 8.7 | OpenSpout 3.4.0 before 5.15.5 contains an excessive iteration vulnerability in the ODS reader's RowIterator::processRow… |
| 2026-12-11 17:20:52 | [CVE-2026-150266](https://nvd.nist.gov/vuln/detail/CVE-2026-150266) | High | 8.6 | Bruno 3.3.0 before 4.4.0 contains an insufficiently protected credentials vulnerability in the renderer:clone-git-repos… |
| 2026-12-11 17:20:52 | [CVE-2026-24424](https://nvd.nist.gov/vuln/detail/CVE-2026-24424) | High | 7.1 | sane-airscan through 0.99.38 contains an out-of-bounds write vulnerability in wsdd_finding_get_metadata() that allows u… |
| 2026-12-11 17:20:54 | [CVE-2026-73520](https://nvd.nist.gov/vuln/detail/CVE-2026-73520) | Medium | 4.8 | SDL_image 3.4.0 through 3.4.10 contains an uninitialized memory use vulnerability in the ANI cursor loader in src/IMG_a… |
| 2026-12-11 17:20:55 | [CVE-2026-73521](https://nvd.nist.gov/vuln/detail/CVE-2026-73521) | High | 8.2 | gopcua opcua before 0.9.4 contains an uncontrolled recursion vulnerability in ReadStruct in ua/buffer.go that decodes n… |
| 2026-12-11 17:20:57 | [CVE-2026-91031](https://nvd.nist.gov/vuln/detail/CVE-2026-91031) | Critical | 9.3 | The affected product is vulnerable to command injection as root through a vulnerable Common Gateway Interface script. T… |
| 2026-12-11 17:20:59 | [CVE-2026-93553](https://nvd.nist.gov/vuln/detail/CVE-2026-93553) |  |  | Rejected reason: This CVE ID is a duplicate of CVE-2026-149638. All references and descriptions in this record have bee… |
| 2026-12-11 17:20:59 | [CVE-2026-96517](https://nvd.nist.gov/vuln/detail/CVE-2026-96517) | High | 7.3 | A flaw was found in scap-security-guide (ComplianceAsCode/content). The Ansible remediation playbooks for the accounts_… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
