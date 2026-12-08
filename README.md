# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-08 22:18 UTC

New CVEs published between 2026-12-08 21:20 UTC and 2026-12-08 22:18 UTC.

[Full CSV](data/new-cves-2026-12-08T22-18-42-550277Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-08 21:20:15 | [CVE-2026-129245](https://nvd.nist.gov/vuln/detail/CVE-2026-129245) | Critical | 9.2 | GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.… |
| 2026-12-08 21:20:15 | [CVE-2026-129294](https://nvd.nist.gov/vuln/detail/CVE-2026-129294) | High | 8.3 | GeoServer is an open source server that allows users to share and edit geospatial data. Prior to versions 2.27.7, 2.28.… |
| 2026-12-08 21:20:15 | [CVE-2026-129988](https://nvd.nist.gov/vuln/detail/CVE-2026-129988) | Medium | 6.8 | Termix is a web-based server management platform with SSH terminal, tunneling, and file editing capabilities. From 26.1… |
| 2026-12-08 21:21:18 | [CVE-2026-135449](https://nvd.nist.gov/vuln/detail/CVE-2026-135449) | Medium | 5.3 | UserSpice before 6.1.7 accepts a GET request (with a valid CSRF token) to create a new account, even when new user regi… |
| 2026-12-08 21:21:22 | [CVE-2026-136773](https://nvd.nist.gov/vuln/detail/CVE-2026-136773) | High | 7.7 | On affected versions of DANZ Monitoring Fabric (DMF) Analytics Node, any authenticated Kibana user, regardless of their… |
| 2026-12-08 21:21:22 | [CVE-2026-136774](https://nvd.nist.gov/vuln/detail/CVE-2026-136774) | Critical | 9.3 | On affected versions of DANZ Monitoring Fabric (DMF) Analytics Node, an unauthenticated remote attacker with network ac… |
| 2026-12-08 21:21:22 | [CVE-2026-136805](https://nvd.nist.gov/vuln/detail/CVE-2026-136805) | Critical | 9.1 | On affected versions of DANZ Monitoring Fabric (DMF) using any vendor integration (vCenter, CloudVision, NSX, or Nutani… |
| 2026-12-08 21:21:22 | [CVE-2026-136806](https://nvd.nist.gov/vuln/detail/CVE-2026-136806) | High | 7.1 | On affected versions of the DMF Recorder Node, the packet recording process does not properly validate certain fields i… |
| 2026-12-08 21:21:22 | [CVE-2026-136807](https://nvd.nist.gov/vuln/detail/CVE-2026-136807) | High | 7.2 | The filter string input in the Floodlight (FL) RPCs for querying recorded packets directly on a recording device is not… |
| 2026-12-08 21:21:23 | [CVE-2026-136808](https://nvd.nist.gov/vuln/detail/CVE-2026-136808) | Medium | 5.3 | The sFlow module on the SN may not necessarily perform proper sFlow header verification for all fields. If an attacker… |
| 2026-12-08 21:21:23 | [CVE-2026-136809](https://nvd.nist.gov/vuln/detail/CVE-2026-136809) | High | 7.1 | The vulnerability affects both CloudVision Portal (CVP) on-premises and CloudVision Sensor. On affected products, Trans… |
| 2026-12-08 21:21:23 | [CVE-2026-136811](https://nvd.nist.gov/vuln/detail/CVE-2026-136811) | High | 8.7 | On affected VeloCloud Edge software, Remote Diagnostics does not correctly validate the input of certain remote diagnos… |
| 2026-12-08 21:21:23 | [CVE-2026-136812](https://nvd.nist.gov/vuln/detail/CVE-2026-136812) | High | 8.7 | A missing access-control check on the NGFW Reports RPC interface may allow a network-reachable, low-privileged authenti… |
| 2026-12-08 21:21:24 | [CVE-2026-136814](https://nvd.nist.gov/vuln/detail/CVE-2026-136814) | High | 7.0 | Improper Reports restore handling may let a NGFW administrator potentially expose or alter report data or disrupt the R… |
| 2026-12-08 21:21:24 | [CVE-2026-136815](https://nvd.nist.gov/vuln/detail/CVE-2026-136815) | Medium | 6.9 | A Captive Portal custom-handler flaw may let an unauthenticated remote attacker access or alter information or disrupt… |
| 2026-12-08 21:21:24 | [CVE-2026-136816](https://nvd.nist.gov/vuln/detail/CVE-2026-136816) | Medium | 5.1 | A DaemonManager API-handling flaw may let a NGFW administrator affect data or disrupt services on other systems. |
| 2026-12-08 21:21:24 | [CVE-2026-136817](https://nvd.nist.gov/vuln/detail/CVE-2026-136817) | High | 8.6 | On affected versions of the Arista Edge Threat Management - Arista Next Generation Firewall (NGFW), an authenticated ad… |
| 2026-12-08 21:21:24 | [CVE-2026-136813](https://nvd.nist.gov/vuln/detail/CVE-2026-136813) | High | 8.6 | Improper input validation in the NGFW DaemonManager interface may allow a network-reachable, highly privileged authenti… |
| 2026-12-08 21:21:25 | [CVE-2026-136818](https://nvd.nist.gov/vuln/detail/CVE-2026-136818) | Medium | 6.3 | A license-state handling vulnerability exists in Arista Edge Threat Management – Arista NG Firewall (NGFW). During a di… |
| 2026-12-08 21:21:36 | [CVE-2026-141604](https://nvd.nist.gov/vuln/detail/CVE-2026-141604) | High | 7.1 | A flaw in MongoDB's aggregation framework allows an authenticated user to cause unbounded server-side memory growth by… |
| 2026-12-08 21:21:36 | [CVE-2026-141605](https://nvd.nist.gov/vuln/detail/CVE-2026-141605) | Medium | 6.0 | A flaw in MongoDB Server's aggregation framework allows an authenticated user to bypass view definition filters when us… |
| 2026-12-08 21:21:36 | [CVE-2026-141606](https://nvd.nist.gov/vuln/detail/CVE-2026-141606) | Low | 2.1 | A flaw in MongoDB's $minMaxScaler window function serialization allows user-supplied numeric constants to bypass the li… |
| 2026-12-08 21:21:37 | [CVE-2026-141607](https://nvd.nist.gov/vuln/detail/CVE-2026-141607) | High | 7.1 | MongoDB Server contains a type confusion weakness in its embedded JavaScript engine's handling of method receiver valid… |
| 2026-12-08 21:21:37 | [CVE-2026-141609](https://nvd.nist.gov/vuln/detail/CVE-2026-141609) | High | 7.0 | A use-after-free flaw exists in the WiredTiger storage engine component of MongoDB Server. An authenticated user with a… |
| 2026-12-08 21:21:37 | [CVE-2026-141613](https://nvd.nist.gov/vuln/detail/CVE-2026-141613) | High | 7.1 | A missing resource-consumption limit in MongoDB Server's index key generation path allows an authenticated user with or… |
| 2026-12-08 21:21:37 | [CVE-2026-141615](https://nvd.nist.gov/vuln/detail/CVE-2026-141615) | High | 7.1 | An incorrect authorization weakness in MongoDB Server's sharding administration commands may allow an authenticated use… |
| 2026-12-08 21:21:38 | [CVE-2026-141617](https://nvd.nist.gov/vuln/detail/CVE-2026-141617) | High | 7.1 | A crafted BSON document containing a time-series bucket with a forged control.count field can cause a mongod process cr… |
| 2026-12-08 21:21:38 | [CVE-2026-141618](https://nvd.nist.gov/vuln/detail/CVE-2026-141618) | High | 8.6 | A logic flaw in the MongoDB Server authorization component can cause connection-source restrictions attached to a datab… |
| 2026-12-08 21:21:38 | [CVE-2026-141619](https://nvd.nist.gov/vuln/detail/CVE-2026-141619) | Low | 2.1 | A configured log-redaction setting is not applied to one portion of the records written by the server's slow-operation… |
| 2026-12-08 21:21:38 | [CVE-2026-141620](https://nvd.nist.gov/vuln/detail/CVE-2026-141620) | High | 7.0 | An incorrect authorization weakness in an administrative database command interface of MongoDB Server may permit a user… |
| 2026-12-08 21:21:38 | [CVE-2026-141616](https://nvd.nist.gov/vuln/detail/CVE-2026-141616) | Medium | 5.9 | MongoDB Server may not fully isolate the server-side JavaScript environment used by the aggregation framework between o… |
| 2026-12-08 21:21:39 | [CVE-2026-141621](https://nvd.nist.gov/vuln/detail/CVE-2026-141621) | High | 7.2 | A document containing repeated top-level field names can be stored by a user holding ordinary write privileges on a rep… |
| 2026-12-08 21:21:39 | [CVE-2026-141622](https://nvd.nist.gov/vuln/detail/CVE-2026-141622) | High | 7.7 | MongoDB Server does not mark authentication material carried inside the initial connection handshake as sensitive, so t… |
| 2026-12-08 21:21:39 | [CVE-2026-141625](https://nvd.nist.gov/vuln/detail/CVE-2026-141625) | High | 7.1 | An inconsistency in how an aggregation stage specification is read by the permission check and by the query execution p… |
| 2026-12-08 21:21:39 | [CVE-2026-141626](https://nvd.nist.gov/vuln/detail/CVE-2026-141626) | High | 7.1 | An inconsistent ordering comparison in the document update execution path of MongoDB Server can cause the same array el… |
| 2026-12-08 21:21:39 | [CVE-2026-141627](https://nvd.nist.gov/vuln/detail/CVE-2026-141627) | High | 7.1 | A flaw in the query engine's plan compilation for aggregation pipelines allows an unexpected value type to reach an int… |
| 2026-12-08 21:21:40 | [CVE-2026-141628](https://nvd.nist.gov/vuln/detail/CVE-2026-141628) | High | 7.1 | MongoDB Server may be subject to a null pointer dereference in its database profiling and slow-query filtering componen… |
| 2026-12-08 21:21:40 | [CVE-2026-141629](https://nvd.nist.gov/vuln/detail/CVE-2026-141629) | Medium | 5.3 | An inefficient algorithmic complexity issue in the query filter parsing path of MongoDB Server may allow a user authent… |
| 2026-12-08 21:21:40 | [CVE-2026-141630](https://nvd.nist.gov/vuln/detail/CVE-2026-141630) | Medium | 5.9 | MongoDB Server does not neutralize special elements in document values that are used to build the record-matching filte… |
| 2026-12-08 21:21:40 | [CVE-2026-141631](https://nvd.nist.gov/vuln/detail/CVE-2026-141631) | Low | 2.3 | A flaw in the ICU collation code included in MongoDB Server can cause bytes from adjacent heap memory to be stored in c… |
| 2026-12-08 21:21:40 | [CVE-2026-141633](https://nvd.nist.gov/vuln/detail/CVE-2026-141633) | Medium | 6.0 | A race condition in the MongoDB Server document validation and aggregation expression handling may allow a user with ba… |
| 2026-12-08 21:21:41 | [CVE-2026-141634](https://nvd.nist.gov/vuln/detail/CVE-2026-141634) | High | 7.1 | MongoDB Server may incorrectly compute the privileges required by certain aggregation pipelines, so that a read of coll… |
| 2026-12-08 21:21:41 | [CVE-2026-141635](https://nvd.nist.gov/vuln/detail/CVE-2026-141635) | Medium | 6.0 | An incorrect authorization weakness in the MongoDB Server query planner may allow a user who holds only read access to… |
| 2026-12-08 21:21:41 | [CVE-2026-141636](https://nvd.nist.gov/vuln/detail/CVE-2026-141636) | High | 7.1 | A missing limit on the size of client-supplied input to a server session management component may allow a user with bas… |
| 2026-12-08 21:21:41 | [CVE-2026-141637](https://nvd.nist.gov/vuln/detail/CVE-2026-141637) | Medium | 5.3 | A weakness in how MongoDB Server derives lookup keys for client-supplied session identifiers allows a user with only an… |
| 2026-12-08 21:21:41 | [CVE-2026-141638](https://nvd.nist.gov/vuln/detail/CVE-2026-141638) | Low | 2.1 | A logic error in the query analysis component used for automatic client-side field level encryption and Queryable Encry… |
| 2026-12-08 21:21:42 | [CVE-2026-141639](https://nvd.nist.gov/vuln/detail/CVE-2026-141639) | High | 7.1 | A combination of options accepted by a database maintenance command in MongoDB Server is not consistently checked again… |
| 2026-12-08 21:21:42 | [CVE-2026-141640](https://nvd.nist.gov/vuln/detail/CVE-2026-141640) | Medium | 6.0 | MongoDB Server may apply incorrect string comparison semantics when the query optimizer internally rewrites a filter, s… |
| 2026-12-08 21:21:42 | [CVE-2026-141641](https://nvd.nist.gov/vuln/detail/CVE-2026-141641) | High | 7.1 | An authorization flaw in the MongoDB Server aggregation framework can let an authenticated user who may read only a vie… |
| 2026-12-08 21:21:42 | [CVE-2026-141642](https://nvd.nist.gov/vuln/detail/CVE-2026-141642) | High | 7.1 | An incorrect authorization issue in the MongoDB Server aggregation engine can cause a view's filtering stages to be ski… |
| 2026-12-08 21:21:43 | [CVE-2026-141643](https://nvd.nist.gov/vuln/detail/CVE-2026-141643) | Medium | 6.0 | A use-after-free in the MongoDB Server aggregation pipeline lets an authenticated user with basic read privileges make… |
| 2026-12-08 21:21:43 | [CVE-2026-141644](https://nvd.nist.gov/vuln/detail/CVE-2026-141644) | High | 8.7 | An unchecked return value in the server's X.509 distinguished-name parsing, reached during X.509 certificate authentica… |
| 2026-12-08 21:21:43 | [CVE-2026-141645](https://nvd.nist.gov/vuln/detail/CVE-2026-141645) | High | 7.1 | A heap buffer overflow caused by integer wraparound in the MongoDB Server's decompression of compressed time-series col… |
| 2026-12-08 21:21:43 | [CVE-2026-141646](https://nvd.nist.gov/vuln/detail/CVE-2026-141646) | High | 7.1 | A NULL pointer dereference in the MongoDB Server time series collection creation path allows an authenticated user with… |
| 2026-12-08 21:21:43 | [CVE-2026-141647](https://nvd.nist.gov/vuln/detail/CVE-2026-141647) | Medium | 6.0 | A use-after-free in the search aggregation document lookup component of MongoDB Server may allow an authenticated user… |
| 2026-12-08 21:22:17 | [CVE-2026-146816](https://nvd.nist.gov/vuln/detail/CVE-2026-146816) | High | 8.7 | Adtran SmartOS contains a hardcoded SSH key for the root account. An attacker with network-adjacent access who is in po… |
| 2026-12-08 21:22:17 | [CVE-2026-146817](https://nvd.nist.gov/vuln/detail/CVE-2026-146817) | Medium | 5.3 | Adtran SmartOS Netdata monitoring service allows an unauthenticated attacker to read device performance metadata. Fixed… |
| 2026-12-08 21:22:19 | [CVE-2026-147355](https://nvd.nist.gov/vuln/detail/CVE-2026-147355) | Low | 2.0 | A vulnerability was identified in TedLiangHK/dushan1980 JQP-Admin up to 6b028c92b4a13501aea1052bf558bafccf0410ad. Affec… |
| 2026-12-08 21:22:19 | [CVE-2026-147356](https://nvd.nist.gov/vuln/detail/CVE-2026-147356) | Critical | 9.4 | A security flaw has been discovered in Edimax BR-6478AC 1.23. This affects the function setWAN of the file /bin/webs of… |
| 2026-12-08 21:22:19 | [CVE-2026-147357](https://nvd.nist.gov/vuln/detail/CVE-2026-147357) | Critical | 9.4 | A weakness has been identified in Edimax BR-6478AC 1.23. This vulnerability affects the function formWlbasic of the fil… |
| 2026-12-08 21:22:20 | [CVE-2026-147580](https://nvd.nist.gov/vuln/detail/CVE-2026-147580) | Medium | 6.0 | An incorrect authorization issue in the aggregation framework of MongoDB Server may allow a user holding only read acce… |
| 2026-12-08 21:22:20 | [CVE-2026-147581](https://nvd.nist.gov/vuln/detail/CVE-2026-147581) | High | 8.7 | A missing authentication check for a diagnostic command in MongoDB Server lets an unauthenticated party with network ac… |
| 2026-12-08 21:22:20 | [CVE-2026-147582](https://nvd.nist.gov/vuln/detail/CVE-2026-147582) | High | 8.7 | A missing authentication check in the sharding component of MongoDB Server lets an unauthenticated client set internal… |
| 2026-12-08 21:22:20 | [CVE-2026-147583](https://nvd.nist.gov/vuln/detail/CVE-2026-147583) | High | 8.7 | A NULL pointer dereference in the MongoDB Server command reply handling can be triggered by an unauthenticated network… |
| 2026-12-08 22:18:25 | [CVE-2026-118159](https://nvd.nist.gov/vuln/detail/CVE-2026-118159) | Medium | 5.1 | Improper neutralization of user-supplied input in notification emails in on-premises iManage Threat Manager, version 10… |
| 2026-12-08 22:18:25 | [CVE-2026-118160](https://nvd.nist.gov/vuln/detail/CVE-2026-118160) | Medium | 5.3 | Improper synchronization in on-premises iManage Threat Manager, version 10.3.9.3 and earlier, allows an authenticated a… |
| 2026-12-08 22:18:26 | [CVE-2026-121269](https://nvd.nist.gov/vuln/detail/CVE-2026-121269) | Medium | 6.5 | Acrobat for Edge is affected by an out-of-bounds read vulnerability that could lead to disclosure of sensitive memory.… |
| 2026-12-08 22:18:26 | [CVE-2026-121271](https://nvd.nist.gov/vuln/detail/CVE-2026-121271) | Medium | 6.5 | Acrobat for Edge is affected by an out-of-bounds read vulnerability that could lead to disclosure of sensitive memory.… |
| 2026-12-08 22:18:26 | [CVE-2026-121273](https://nvd.nist.gov/vuln/detail/CVE-2026-121273) | Medium | 6.5 | Acrobat for Edge is affected by an out-of-bounds read vulnerability that could lead to disclosure of sensitive memory.… |
| 2026-12-08 22:18:26 | [CVE-2026-121277](https://nvd.nist.gov/vuln/detail/CVE-2026-121277) | High | 8.8 | Acrobat for Edge is affected by a Use After Free vulnerability that could result in arbitrary code execution in the con… |
| 2026-12-08 22:18:26 | [CVE-2026-121279](https://nvd.nist.gov/vuln/detail/CVE-2026-121279) | High | 8.8 | Acrobat for Edge is affected by a Use After Free vulnerability that could result in arbitrary code execution in the con… |
| 2026-12-08 22:18:26 | [CVE-2026-121311](https://nvd.nist.gov/vuln/detail/CVE-2026-121311) | Medium | 5.5 | Illustrator is affected by a NULL Pointer Dereference vulnerability that could result in an application denial-of-servi… |
| 2026-12-08 22:18:27 | [CVE-2026-121312](https://nvd.nist.gov/vuln/detail/CVE-2026-121312) | Medium | 5.5 | Illustrator is affected by a NULL Pointer Dereference vulnerability that could result in an application denial-of-servi… |
| 2026-12-08 22:18:27 | [CVE-2026-121315](https://nvd.nist.gov/vuln/detail/CVE-2026-121315) | High | 7.8 | Illustrator is affected by a Heap-based Buffer Overflow vulnerability that could result in arbitrary code execution in… |
| 2026-12-08 22:18:27 | [CVE-2026-121317](https://nvd.nist.gov/vuln/detail/CVE-2026-121317) | High | 7.8 | Illustrator is affected by a Heap-based Buffer Overflow vulnerability that could result in arbitrary code execution in… |
| 2026-12-08 22:18:27 | [CVE-2026-121319](https://nvd.nist.gov/vuln/detail/CVE-2026-121319) | High | 7.8 | Illustrator is affected by a Heap-based Buffer Overflow vulnerability that could result in arbitrary code execution in… |
| 2026-12-08 22:18:27 | [CVE-2026-121321](https://nvd.nist.gov/vuln/detail/CVE-2026-121321) | Medium | 5.5 | Illustrator is affected by an out-of-bounds read vulnerability that could lead to disclosure of sensitive memory. An at… |
| 2026-12-08 22:18:27 | [CVE-2026-121323](https://nvd.nist.gov/vuln/detail/CVE-2026-121323) | High | 7.8 | Illustrator is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the co… |
| 2026-12-08 22:18:27 | [CVE-2026-121325](https://nvd.nist.gov/vuln/detail/CVE-2026-121325) | High | 7.8 | Illustrator is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the co… |
| 2026-12-08 22:18:28 | [CVE-2026-121327](https://nvd.nist.gov/vuln/detail/CVE-2026-121327) | High | 7.8 | Illustrator is affected by a Double Free vulnerability that could result in arbitrary code execution in the context of… |
| 2026-12-08 22:18:28 | [CVE-2026-121329](https://nvd.nist.gov/vuln/detail/CVE-2026-121329) | Medium | 5.5 | Illustrator is affected by a NULL Pointer Dereference vulnerability that could result in an application denial-of-servi… |
| 2026-12-08 22:18:28 | [CVE-2026-121331](https://nvd.nist.gov/vuln/detail/CVE-2026-121331) | High | 7.8 | Illustrator is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the co… |
| 2026-12-08 22:18:28 | [CVE-2026-122262](https://nvd.nist.gov/vuln/detail/CVE-2026-122262) | Medium | 4.3 | Kestra is an open-source control plane for workflows across data, infrastructure, and applications. In versions prior t… |
| 2026-12-08 22:18:29 | [CVE-2026-123349](https://nvd.nist.gov/vuln/detail/CVE-2026-123349) | Medium | 5.3 | Kestra is an open-source control plane for workflows across data, infrastructure, and applications. Prior to versions 1… |
| 2026-12-08 22:18:29 | [CVE-2026-123350](https://nvd.nist.gov/vuln/detail/CVE-2026-123350) | Medium | 5.4 | Kestra is an open-source control plane for workflows across data, infrastructure, and applications. Prior to 1.3.39, Ex… |
| 2026-12-08 22:18:29 | [CVE-2026-123442](https://nvd.nist.gov/vuln/detail/CVE-2026-123442) | Low | 3.1 | Inbound metadata in DCS for Windows may be recursively evaluated as template content during message rendering. A remote… |
| 2026-12-08 22:18:29 | [CVE-2026-123443](https://nvd.nist.gov/vuln/detail/CVE-2026-123443) | Medium | 4.2 | DCS for Windows contains a mail header injection vulnerability in the legacy v3 ReadWrite classification metadata workf… |
| 2026-12-08 22:18:29 | [CVE-2026-123445](https://nvd.nist.gov/vuln/detail/CVE-2026-123445) | Medium | 6.1 | An HTML injection vulnerability exists in Fortra DCS for Windows. Untrusted inbound metadata is written to diagnostic H… |
| 2026-12-08 22:18:29 | [CVE-2026-123451](https://nvd.nist.gov/vuln/detail/CVE-2026-123451) | High | 7.3 | Fortra DCS for Windows allows a local user to influence AutoDiscovery endpoint configuration and cause a LocalSystem se… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
