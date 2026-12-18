# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-18 01:18 UTC

New CVEs published between 2026-12-18 00:18 UTC and 2026-12-18 01:18 UTC.

[Full CSV](data/new-cves-2026-12-18T01-18-41-401577Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-18 01:17:45 | [CVE-2026-134590](https://nvd.nist.gov/vuln/detail/CVE-2026-134590) | High | 7.0 | DPS Telecom NetGuardian 832A G5 contains stack based buffer overflows in its SSH transport and key exchange processing.… |
| 2026-12-18 01:17:46 | [CVE-2026-134906](https://nvd.nist.gov/vuln/detail/CVE-2026-134906) | High | 8.7 | DPS Telecom NetGuardian 832A G5 uses non-unique default administrative and SNMP credentials, stores and displays the ad… |
| 2026-12-18 01:17:46 | [CVE-2026-134911](https://nvd.nist.gov/vuln/detail/CVE-2026-134911) | Critical | 9.3 | DPS Telecom NetGuardian 832A G5 associates web administrative authorization with the apparent source network address ra… |
| 2026-12-18 01:17:46 | [CVE-2026-140328](https://nvd.nist.gov/vuln/detail/CVE-2026-140328) | High | 8.8 | DPS Telecom NetGuardian 832A G5 contains an out-of-bounds write in DCP message processing. An unauthenticated remote at… |
| 2026-12-18 01:17:46 | [CVE-2026-140438](https://nvd.nist.gov/vuln/detail/CVE-2026-140438) | High | 8.8 | DPS Telecom NetGuardian 832A G5 does not authenticate DCP messages before processing critical device operations. An una… |
| 2026-12-18 01:17:46 | [CVE-2026-140439](https://nvd.nist.gov/vuln/detail/CVE-2026-140439) | Medium | 5.3 | DPS Telecom NetGuardian 832A G5 uses an insufficiently sized index while processing uploaded configuration data. An aut… |
| 2026-12-18 01:17:47 | [CVE-2026-141678](https://nvd.nist.gov/vuln/detail/CVE-2026-141678) | High | 8.7 | DPS Telecom NetGuardian 832A G5 permits administrative credentials to be transmitted over an unencrypted HTTP connectio… |
| 2026-12-18 01:17:47 | [CVE-2026-142704](https://nvd.nist.gov/vuln/detail/CVE-2026-142704) | High | 8.7 | The VQL function collect_client() accepts org_id. When set, it calls SwitchDefaultOrg() on the query's shared ServerACL… |
| 2026-12-18 01:17:47 | [CVE-2026-144494](https://nvd.nist.gov/vuln/detail/CVE-2026-144494) | High | 7.1 | DPS Telecom NetGuardian 832A G5 does not adequately restrict memory access through certain management functions. An aut… |
| 2026-12-18 01:17:47 | [CVE-2026-144495](https://nvd.nist.gov/vuln/detail/CVE-2026-144495) | High | 8.8 | DPS Telecom NetGuardian 832A G5 contains a stack based buffer overflow in its HTTP request processing. An unauthenticat… |
| 2026-12-18 01:17:47 | [CVE-2026-146742](https://nvd.nist.gov/vuln/detail/CVE-2026-146742) | High | 8.7 | DPS Telecom NetGuardian 832A G5 uses reversible XOR based obfuscation to protect stored configuration data. An attacker… |
| 2026-12-18 01:17:48 | [CVE-2026-146745](https://nvd.nist.gov/vuln/detail/CVE-2026-146745) | High | 8.7 | DPS Telecom NetGuardian 832A G5 firmware contains a nonunique TLS private key shared across multiple devices. An attack… |
| 2026-12-18 01:17:48 | [CVE-2026-146833](https://nvd.nist.gov/vuln/detail/CVE-2026-146833) | High | 7.1 | Ignition does not correctly enforce the Legacy Database Access client permission on certain database operations. An aut… |
| 2026-12-18 01:17:48 | [CVE-2026-146852](https://nvd.nist.gov/vuln/detail/CVE-2026-146852) | Medium | 6.9 | DPS Telecom NetGuardian 832A G5 uses non-unique SSH host keys across multiple devices. An on path attacker who obtains… |
| 2026-12-18 01:17:48 | [CVE-2026-147462](https://nvd.nist.gov/vuln/detail/CVE-2026-147462) | Medium | 6.9 | DPS Telecom NetGuardian 832A G5 does not adequately limit resources consumed while processing repeated web requests. An… |
| 2026-12-18 01:17:48 | [CVE-2026-147468](https://nvd.nist.gov/vuln/detail/CVE-2026-147468) | Medium | 6.9 | When DNP3 is enabled, DPS Telecom NetGuardian 832A G5 does not authenticate incoming DNP3 requests. An unauthenticated… |
| 2026-12-18 01:17:49 | [CVE-2026-147469](https://nvd.nist.gov/vuln/detail/CVE-2026-147469) | High | 8.7 | DPS Telecom NetGuardian 832A G5 firmware contains a hard coded cryptographic key shared across devices for the optional… |
| 2026-12-18 01:17:49 | [CVE-2026-147838](https://nvd.nist.gov/vuln/detail/CVE-2026-147838) | High | 7.7 | The fs and fs_sparse accessors need only READ_RESULTS. A deny list keeps VQL users out of /acl, /backups, /config, /org… |
| 2026-12-18 01:17:49 | [CVE-2026-149190](https://nvd.nist.gov/vuln/detail/CVE-2026-149190) | High | 8.7 | DPS Telecom NetGuardian 832A G5 does not cryptographically verify the authenticity of firmware images before installati… |
| 2026-12-18 01:17:49 | [CVE-2026-155034](https://nvd.nist.gov/vuln/detail/CVE-2026-155034) |  |  | Template::Stash::XS versions before 3.107 for Perl read freed memory when code run during a variable lookup frees the v… |
| 2026-12-18 01:17:49 | [CVE-2026-155035](https://nvd.nist.gov/vuln/detail/CVE-2026-155035) |  |  | Template::Provider versions before 3.107 for Perl write and load compiled templates outside COMPILE_DIR via parent-dire… |
| 2026-12-18 01:17:49 | [CVE-2026-155036](https://nvd.nist.gov/vuln/detail/CVE-2026-155036) |  |  | Template::Plugin::String versions before 3.107 for Perl allow request data passed to String() to select output filters… |
| 2026-12-18 01:17:49 | [CVE-2026-155037](https://nvd.nist.gov/vuln/detail/CVE-2026-155037) |  |  | Template::App::ttree versions before 3.107 for Perl keep the setuid bit after a failed chown with --preserve and write… |
| 2026-12-18 01:17:50 | [CVE-2026-155039](https://nvd.nist.gov/vuln/detail/CVE-2026-155039) |  |  | Template::Plugin::Image versions before 3.107 for Perl allow cross-site scripting via an unescaped image name in tag().… |
| 2026-12-18 01:17:50 | [CVE-2026-155040](https://nvd.nist.gov/vuln/detail/CVE-2026-155040) |  |  | Template::Directive versions before 3.107 for Perl allow request data to run Perl through a list value in an interpolat… |
| 2026-12-18 01:17:50 | [CVE-2026-155041](https://nvd.nist.gov/vuln/detail/CVE-2026-155041) |  |  | Template::Stash versions before 3.107 for Perl allow templates to call any loaded Perl function through package-qualifi… |
| 2026-12-18 01:17:50 | [CVE-2026-155042](https://nvd.nist.gov/vuln/detail/CVE-2026-155042) |  |  | Template::Parser versions before 3.107 for Perl allow templates to run Perl with EVAL_PERL disabled via a single-quoted… |
| 2026-12-18 01:17:50 | [CVE-2026-155043](https://nvd.nist.gov/vuln/detail/CVE-2026-155043) |  |  | Template::Document versions before 3.107 for Perl allow templates to run Perl and write files with EVAL_PERL disabled v… |
| 2026-12-18 01:17:50 | [CVE-2026-155044](https://nvd.nist.gov/vuln/detail/CVE-2026-155044) |  |  | Template::VMethods versions before 3.107 for Perl expose private object members to templates via hash virtual methods.… |
| 2026-12-18 01:17:50 | [CVE-2026-155045](https://nvd.nist.gov/vuln/detail/CVE-2026-155045) |  |  | Template::Context versions before 3.107 for Perl let a filter alias defined by one template replace the html filter in… |
| 2026-12-18 01:17:50 | [CVE-2026-155046](https://nvd.nist.gov/vuln/detail/CVE-2026-155046) |  |  | Template::Stash::XS versions before 3.107 for Perl write below the Perl argument stack when method calls fail during a… |
| 2026-12-18 01:17:50 | [CVE-2026-155181](https://nvd.nist.gov/vuln/detail/CVE-2026-155181) | High | 8.6 | A vulnerability was identified in DrayTek Vigor2960 1.5.1.6. Impacted is the function doAPMUpload of the file mainfunct… |
| 2026-12-18 01:17:51 | [CVE-2026-155182](https://nvd.nist.gov/vuln/detail/CVE-2026-155182) | High | 8.6 | A security flaw has been discovered in DrayTek Vigor2960 1.5.1.6. The affected element is an unknown function of the fi… |
| 2026-12-18 01:17:51 | [CVE-2026-155183](https://nvd.nist.gov/vuln/detail/CVE-2026-155183) | High | 8.5 | A weakness has been identified in DrayTek Vigor2960 up to 1.5.1.6. The impacted element is the function sub_14914 of th… |
| 2026-12-18 01:17:51 | [CVE-2026-97389](https://nvd.nist.gov/vuln/detail/CVE-2026-97389) | High | 7.9 | Dense-Evolution is a dense statevector quantum simulator. Starting in version 8.0.0 and prior to version 8.1.19, Dense-… |
| 2026-12-18 01:17:52 | [CVE-2026-97392](https://nvd.nist.gov/vuln/detail/CVE-2026-97392) | Critical | 9.4 | Prism Coder provides persistent session memory for AI coding agents. Prior to version 19.2.5, the HTTP bridge forwards… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
