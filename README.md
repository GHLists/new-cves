# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-04 21:19 UTC

New CVEs published between 2026-12-04 20:21 UTC and 2026-12-04 21:19 UTC.

[Full CSV](data/new-cves-2026-12-04T21-19-29-355624Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-04 21:17:42 | [CVE-2026-115980](https://nvd.nist.gov/vuln/detail/CVE-2026-115980) | High | 7.4 | Three issues in dotCMS versions prior to 26.10.22-01, and 25.07.10 LTS prior to v23, were reported together. (1) Server… |
| 2026-12-04 21:17:42 | [CVE-2026-120106](https://nvd.nist.gov/vuln/detail/CVE-2026-120106) | Medium | 5.1 | Stored cross-site scripting in the legacy content preview popup (view_contentlet_popup_inc.jsp, opened from the legacy… |
| 2026-12-04 21:17:42 | [CVE-2026-120107](https://nvd.nist.gov/vuln/detail/CVE-2026-120107) | High | 7.5 | Deserialization of untrusted data in the Apps secrets import (POST /api/v1/apps/import, and the dotAuth import that sha… |
| 2026-12-04 21:17:43 | [CVE-2026-120108](https://nvd.nist.gov/vuln/detail/CVE-2026-120108) | High | 7.1 | Improper authorization in the legacy content type editor action (EditStructureAction) in dotCMS through 26.10.28-03 all… |
| 2026-12-04 21:17:43 | [CVE-2026-120109](https://nvd.nist.gov/vuln/detail/CVE-2026-120109) | High | 7.1 | Uncontrolled resource consumption in a request-draining test REST resource (/api/v1/system/request-draining-test) that… |
| 2026-12-04 21:17:43 | [CVE-2026-120110](https://nvd.nist.gov/vuln/detail/CVE-2026-120110) | High | 7.2 | Authorization bypass through a user-controlled key in Site Variable saving (the HostVariableAjax DWR endpoint and the /… |
| 2026-12-04 21:17:43 | [CVE-2026-120112](https://nvd.nist.gov/vuln/detail/CVE-2026-120112) | Medium | 5.6 | Plaintext storage of a password in the user REST API (PUT /api/v1/users and POST /api/v1/users, also used by the Users… |
| 2026-12-04 21:17:43 | [CVE-2026-120762](https://nvd.nist.gov/vuln/detail/CVE-2026-120762) | High | 8.7 | Improper authorization in the push-publish bundle receiver (user import handler) in dotCMS versions before 26.11.02-01,… |
| 2026-12-04 21:17:43 | [CVE-2026-120764](https://nvd.nist.gov/vuln/detail/CVE-2026-120764) | Medium | 5.3 | Improper authorization in content save handling (workflow action firing through the REST API, the legacy content editor… |
| 2026-12-04 21:17:43 | [CVE-2026-120765](https://nvd.nist.gov/vuln/detail/CVE-2026-120765) | High | 7.7 | Deserialization of untrusted data in the Redis cache and pub/sub codecs in dotCMS versions before 26.11.02-01 allows an… |
| 2026-12-04 21:17:43 | [CVE-2026-120766](https://nvd.nist.gov/vuln/detail/CVE-2026-120766) | High | 7.1 | Missing authorization in the legacy menu link and container publishing actions and the shared web-asset publishing path… |
| 2026-12-04 21:17:44 | [CVE-2026-120767](https://nvd.nist.gov/vuln/detail/CVE-2026-120767) | High | 7.1 | Missing authorization in the legacy content save (ContentletAjax DWR endpoint) in dotCMS versions before 26.11.02-01 al… |
| 2026-12-04 21:17:44 | [CVE-2026-120768](https://nvd.nist.gov/vuln/detail/CVE-2026-120768) | High | 7.1 | Improper authorization in the legacy content edit action (new-translation flow) in dotCMS versions before 26.10.29-01 a… |
| 2026-12-04 21:17:44 | [CVE-2026-120770](https://nvd.nist.gov/vuln/detail/CVE-2026-120770) | High | 7.2 | Missing authorization in the cache (/api/v1/caches), Redis (/api/v1/redis) and JVM information (/api/v1/jvm) REST endpo… |
| 2026-12-04 21:17:44 | [CVE-2026-120771](https://nvd.nist.gov/vuln/detail/CVE-2026-120771) | Medium | 5.1 | Stored cross-site scripting in several back-end views of dotCMS through 26.10.23-01, including the Search All content l… |
| 2026-12-04 21:17:44 | [CVE-2026-120772](https://nvd.nist.gov/vuln/detail/CVE-2026-120772) | Medium | 6.3 | Insufficient session expiration in back-end login in dotCMS 25.03.12 through 26.10.28-03 (remember-me logins since 5.1.… |
| 2026-12-04 21:17:44 | [CVE-2026-120774](https://nvd.nist.gov/vuln/detail/CVE-2026-120774) | Medium | 5.3 | Missing authorization in the workflow REST API (WorkflowResource and WorkflowHelper) in dotCMS through 26.10.28-03 allo… |
| 2026-12-04 21:17:44 | [CVE-2026-121979](https://nvd.nist.gov/vuln/detail/CVE-2026-121979) | Medium | 6.9 | Improper neutralization of log output in dotCMS versions before 26.11.17-01 allows an anonymous user to write forged, w… |
| 2026-12-04 21:17:44 | [CVE-2026-121980](https://nvd.nist.gov/vuln/detail/CVE-2026-121980) | Medium | 5.3 | Missing authorization in the role check REST endpoint (GET /api/v1/roles/checkuserroles/userid/{userId}/roleids/{roleId… |
| 2026-12-04 21:17:45 | [CVE-2026-121981](https://nvd.nist.gov/vuln/detail/CVE-2026-121981) | Medium | 5.3 | Missing authorization in the container content render endpoint (GET /api/v1/containers/{containerId}/content/{contentle… |
| 2026-12-04 21:17:45 | [CVE-2026-121982](https://nvd.nist.gov/vuln/detail/CVE-2026-121982) | Medium | 5.3 | Two authorization weaknesses in the container REST API (ContainerResource) in dotCMS before 26.11.03-01. (1) The contai… |
| 2026-12-04 21:17:45 | [CVE-2026-121984](https://nvd.nist.gov/vuln/detail/CVE-2026-121984) | Low | 2.3 | Incomplete validation of uploaded file names in dotCMS before 26.11.03-01, and in 25.07.10 LTS before v26, allows an au… |
| 2026-12-04 21:17:45 | [CVE-2026-121987](https://nvd.nist.gov/vuln/detail/CVE-2026-121987) | High | 7.1 | Improper authorization in Story Block (Block Editor) field rendering in dotCMS through 26.11.02-01 (and the 25.07 LTS l… |
| 2026-12-04 21:17:45 | [CVE-2026-121988](https://nvd.nist.gov/vuln/detail/CVE-2026-121988) | Medium | 5.1 | Stored cross-site scripting in the legacy custom field page (legacy-custom-field.jsp) that the content editor loads in… |
| 2026-12-04 21:17:45 | [CVE-2026-121989](https://nvd.nist.gov/vuln/detail/CVE-2026-121989) | Medium | 5.1 | Stored cross-site scripting in the legacy Content Search (ES Search) and Query Tool developer pages in dotCMS through 2… |
| 2026-12-04 21:17:46 | [CVE-2026-126094](https://nvd.nist.gov/vuln/detail/CVE-2026-126094) | Medium | 6.9 | An authentication bypass in the request filters of dotCMS through 26.11.03-01 allows unauthenticated users to reach int… |
| 2026-12-04 21:17:46 | [CVE-2026-126096](https://nvd.nist.gov/vuln/detail/CVE-2026-126096) | Medium | 6.9 | Exposure of personal information in the legacy Content API (/api/content, ContentResource) in dotCMS versions before 26… |
| 2026-12-04 21:17:47 | [CVE-2026-126098](https://nvd.nist.gov/vuln/detail/CVE-2026-126098) | High | 8.7 | Missing authorization in the API token REST endpoint GET /api/v1/apitoken/{tokenId}/jwt in dotCMS through 26.10.29-01,… |
| 2026-12-04 21:17:47 | [CVE-2026-126099](https://nvd.nist.gov/vuln/detail/CVE-2026-126099) | Critical | 9.4 | The Velocity template sandbox (SecureIntrospectorImpl) in dotCMS through 26.11.03-01, and in the 25.07 LTS line, did no… |
| 2026-12-04 21:17:47 | [CVE-2026-126100](https://nvd.nist.gov/vuln/detail/CVE-2026-126100) | Medium | 5.3 | Two flaws in dotCMS through 26.11.09-01, and in the 25.07 LTS line. First, the notifications REST endpoint (/api/v1/not… |
| 2026-12-04 21:17:47 | [CVE-2026-126102](https://nvd.nist.gov/vuln/detail/CVE-2026-126102) | Medium | 5.3 | Missing authorization in five Integrity Checker REST endpoints under /api/integrity (checkintegrity, checkIntegrityProc… |
| 2026-12-04 21:17:47 | [CVE-2026-126103](https://nvd.nist.gov/vuln/detail/CVE-2026-126103) | Medium | 5.3 | Missing ownership checks in the background job REST endpoints (/api/v1/jobs and /api/v1/content/_import) in dotCMS thro… |
| 2026-12-04 21:17:47 | [CVE-2026-126104](https://nvd.nist.gov/vuln/detail/CVE-2026-126104) | Medium | 5.1 | Improper neutralization of input in the legacy Containers portlet's delete dependency check (the ContainerAjax.checkDep… |
| 2026-12-04 21:17:47 | [CVE-2026-126105](https://nvd.nist.gov/vuln/detail/CVE-2026-126105) | High | 7.1 | Incorrect authorization in the legacy category edit action (EditCategoryAction, delete command) in dotCMS versions thro… |
| 2026-12-04 21:17:48 | [CVE-2026-126106](https://nvd.nist.gov/vuln/detail/CVE-2026-126106) | Critical | 9.2 | An authentication bypass in the native password check (LoginFactory.passwordMatch) in dotCMS versions before 26.11.09-0… |
| 2026-12-04 21:17:48 | [CVE-2026-126107](https://nvd.nist.gov/vuln/detail/CVE-2026-126107) | Medium | 6.3 | An observable timing difference in username and password authentication (UserManagerImpl) in dotCMS versions before 26.… |
| 2026-12-04 21:17:48 | [CVE-2026-126109](https://nvd.nist.gov/vuln/detail/CVE-2026-126109) | Medium | 4.8 | Stored cross-site scripting in the workflow step edit dialog and the legacy Content Search portlet in dotCMS versions b… |
| 2026-12-04 21:17:48 | [CVE-2026-126110](https://nvd.nist.gov/vuln/detail/CVE-2026-126110) | Medium | 5.3 | Two weaknesses in the legacy content type delete dependency check (the StructureAjax.checkDependencies DWR method and t… |
| 2026-12-04 21:17:48 | [CVE-2026-126111](https://nvd.nist.gov/vuln/detail/CVE-2026-126111) | Critical | 9.0 | Missing secure processing in the XSLT transformer of the Velocity $xslttool view tool in dotCMS allows a back-end user… |
| 2026-12-04 21:17:48 | [CVE-2026-126113](https://nvd.nist.gov/vuln/detail/CVE-2026-126113) | High | 7.1 | Improper privilege management in the Job Scheduler in dotCMS allows a back-end user who can save scheduled jobs to sche… |
| 2026-12-04 21:17:48 | [CVE-2026-126114](https://nvd.nist.gov/vuln/detail/CVE-2026-126114) | High | 8.2 | Use of a shared cache containing sensitive information in the content REST API in dotCMS through 26.11.03-01 allows lat… |
| 2026-12-04 21:17:48 | [CVE-2026-126115](https://nvd.nist.gov/vuln/detail/CVE-2026-126115) | Medium | 6.3 | Inclusion of sensitive information in the starter export (Maintenance, Download Starter, /api/v1/maintenance/_downloadS… |
| 2026-12-04 21:17:49 | [CVE-2026-126116](https://nvd.nist.gov/vuln/detail/CVE-2026-126116) | Medium | 5.3 | Incorrect authorization in the module loader of the server-side JavaScript engine (/api/js) in dotCMS through 26.11.09-… |
| 2026-12-04 21:17:49 | [CVE-2026-126117](https://nvd.nist.gov/vuln/detail/CVE-2026-126117) | Medium | 4.9 | Server-side request forgery in the Edit Mode Anywhere (EMA) proxy (EMAWebInterceptor) in dotCMS versions before 26.11.0… |
| 2026-12-04 21:17:49 | [CVE-2026-129921](https://nvd.nist.gov/vuln/detail/CVE-2026-129921) | Low | 2.3 | When creating or updating a table or namespace, the default (list-based) sibling check skipped any sibling whose name e… |
| 2026-12-04 21:17:49 | [CVE-2026-129962](https://nvd.nist.gov/vuln/detail/CVE-2026-129962) | Low | 2.1 | When a catalog is created or updated, Polaris rejects allowed locations that overlap those of another catalog, comparin… |
| 2026-12-04 21:17:49 | [CVE-2026-129974](https://nvd.nist.gov/vuln/detail/CVE-2026-129974) | High | 7.7 | When a table was renamed into a different namespace, Polaris did not validate the table's stored locations against the… |
| 2026-12-04 21:17:50 | [CVE-2026-130015](https://nvd.nist.gov/vuln/detail/CVE-2026-130015) | Low | 2.3 | An Iceberg table may keep data or metadata outside its base location through the write.data.path and write.metadata.pat… |
| 2026-12-04 21:17:50 | [CVE-2026-130017](https://nvd.nist.gov/vuln/detail/CVE-2026-130017) | Medium | 6.1 | When a table is dropped with purge, and when old metadata files are deleted after a commit (write.metadata.delete-after… |
| 2026-12-04 21:17:51 | [CVE-2026-130019](https://nvd.nist.gov/vuln/detail/CVE-2026-130019) | High | 8.7 | When a table is loaded or committed, Polaris read the table metadata file from the table's own storage and used the loc… |
| 2026-12-04 21:17:51 | [CVE-2026-132094](https://nvd.nist.gov/vuln/detail/CVE-2026-132094) | Medium | 6.9 | Improper access control in the content search and asset delivery paths (GraphQL search and collection queries, the REST… |
| 2026-12-04 21:17:51 | [CVE-2026-132095](https://nvd.nist.gov/vuln/detail/CVE-2026-132095) | Medium | 5.3 | Weak authentication in WebDAV (DotWebdavHelper) in dotCMS versions before 26.11.06-03 and the 25.07 LTS line before v27… |
| 2026-12-04 21:17:51 | [CVE-2026-132096](https://nvd.nist.gov/vuln/detail/CVE-2026-132096) | Medium | 6.1 | Path traversal in the legacy DWR methods CalendarAjax.saveEvent and ContentletAjax.saveContent in dotCMS versions befor… |
| 2026-12-04 21:17:51 | [CVE-2026-132097](https://nvd.nist.gov/vuln/detail/CVE-2026-132097) | Medium | 6.9 | Server-side request forgery in the outbound address guard (IPUtils, CircuitBreakerUrl) used by downloads by URL (/api/v… |
| 2026-12-04 21:17:51 | [CVE-2026-132098](https://nvd.nist.gov/vuln/detail/CVE-2026-132098) | High | 8.7 | Deserialization of untrusted data in the XStream reader used for push publishing bundles (XStreamHandler) in dotCMS ver… |
| 2026-12-04 21:17:51 | [CVE-2026-132099](https://nvd.nist.gov/vuln/detail/CVE-2026-132099) | Medium | 5.3 | Missing authorization in the legacy DWR tag service (TagAjax) and the REST tag endpoints (/api/v1/tags, /api/v2/tags) i… |
| 2026-12-04 21:17:52 | [CVE-2026-132101](https://nvd.nist.gov/vuln/detail/CVE-2026-132101) | High | 7.1 | Missing authorization in content creation (ESContentletAPIImpl.checkPermission) and in the Variants REST API (/api/v1/v… |
| 2026-12-04 21:17:52 | [CVE-2026-132104](https://nvd.nist.gov/vuln/detail/CVE-2026-132104) | Medium | 6.3 | Observable timing discrepancy in the forgot password REST endpoint (POST /api/v1/forgotpassword) in dotCMS versions bef… |
| 2026-12-04 21:17:52 | [CVE-2026-132105](https://nvd.nist.gov/vuln/detail/CVE-2026-132105) | Medium | 6.0 | Missing authorization in the $crypt Velocity view tool (CryptWebAPI) in dotCMS versions before 26.11.17-01 allows any b… |
| 2026-12-04 21:17:52 | [CVE-2026-132106](https://nvd.nist.gov/vuln/detail/CVE-2026-132106) | Medium | 5.3 | Incorrect authorization in the $macro Velocity view tool (DotCMSMacroWebAPI methods getMediaGalleryFolderFiles and getE… |
| 2026-12-04 21:17:52 | [CVE-2026-132107](https://nvd.nist.gov/vuln/detail/CVE-2026-132107) | Medium | 5.3 | Missing authorization in the publishing bundle API (BundleAPI.deleteAssetFromBundleAndAuditStatus and the bundle asset… |
| 2026-12-04 21:17:52 | [CVE-2026-132109](https://nvd.nist.gov/vuln/detail/CVE-2026-132109) | High | 7.6 | Incorrect authorization in the binary exporter servlet (BinaryExporterServlet, /contentAsset) and in legacy content edi… |
| 2026-12-04 21:17:52 | [CVE-2026-132110](https://nvd.nist.gov/vuln/detail/CVE-2026-132110) | High | 7.1 | Improper authorization in the Scripting Developer check of the restricted Velocity view tools ($dotsecrets, $sql, $xslt… |
| 2026-12-04 21:17:52 | [CVE-2026-132111](https://nvd.nist.gov/vuln/detail/CVE-2026-132111) | High | 7.7 | Improper authentication in the legacy login path (LoginFactory.doLogin) in dotCMS versions before 26.11.11-01 allows an… |
| 2026-12-04 21:17:53 | [CVE-2026-132113](https://nvd.nist.gov/vuln/detail/CVE-2026-132113) | Medium | 5.3 | Missing authorization in the legacy content import action (ImportContentletsAction, CSV template download command) in d… |
| 2026-12-04 21:17:53 | [CVE-2026-132114](https://nvd.nist.gov/vuln/detail/CVE-2026-132114) | Medium | 6.3 | Exposure of sensitive information in the workflow Velocity context (VelocityUtil.getWorkflowContext) in dotCMS versions… |
| 2026-12-04 21:17:53 | [CVE-2026-132115](https://nvd.nist.gov/vuln/detail/CVE-2026-132115) | High | 8.6 | Missing authorization in legacy DWR role management methods (RoleAjax: addNewRole, updateRole, deleteRole, lockRole, un… |
| 2026-12-04 21:17:53 | [CVE-2026-132116](https://nvd.nist.gov/vuln/detail/CVE-2026-132116) | High | 8.5 | SQL injection in the Integrity Checker conflict-fix logic (POST /api/integrity/_fixconflictsfromremote and the role, co… |
| 2026-12-04 21:17:53 | [CVE-2026-132780](https://nvd.nist.gov/vuln/detail/CVE-2026-132780) | Medium | 5.3 | Improper logging in the Login As REST endpoint (POST /api/v1/users/loginas, UserResource) in dotCMS versions before 26.… |
| 2026-12-04 21:17:53 | [CVE-2026-132112](https://nvd.nist.gov/vuln/detail/CVE-2026-132112) | Medium | 5.3 | Missing authorization in the legacy workflow task screen (EditWorkflowTaskAction, view command) in dotCMS versions befo… |
| 2026-12-04 21:17:54 | [CVE-2026-135642](https://nvd.nist.gov/vuln/detail/CVE-2026-135642) |  |  | Rejected reason: ** REJECT ** DO NOT USE THIS CANDIDATE NUMBER. ConsultIDs: CVE-2026-129017. Reason: This candidate is… |
| 2026-12-04 21:17:54 | [CVE-2026-144418](https://nvd.nist.gov/vuln/detail/CVE-2026-144418) | Medium | 6.8 | Istio is an open platform to connect, manage, and secure microservices. From 1.29.0 until 1.29.7, 1.30.4, and 1.31.1, B… |
| 2026-12-04 21:17:55 | [CVE-2026-144419](https://nvd.nist.gov/vuln/detail/CVE-2026-144419) | High | 7.4 | Istio is an open platform to connect, manage, and secure microservices. From 1.29.0 until 1.29.9, 1.30.6, and 1.31.2, A… |
| 2026-12-04 21:17:55 | [CVE-2026-144420](https://nvd.nist.gov/vuln/detail/CVE-2026-144420) | High | 7.7 | Istio is an open platform to connect, manage, and secure microservices. From 1.29.0 until 1.29.9, 1.30.6, and 1.31.2, i… |
| 2026-12-04 21:17:55 | [CVE-2026-144421](https://nvd.nist.gov/vuln/detail/CVE-2026-144421) | Medium | 6.3 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, in ambient… |
| 2026-12-04 21:17:55 | [CVE-2026-144427](https://nvd.nist.gov/vuln/detail/CVE-2026-144427) |  |  | Note: CVE-2026-144427 corrects the affected versions in the original advisory for CVE-2026-39304. That advisory incorre… |
| 2026-12-04 21:17:55 | [CVE-2026-144823](https://nvd.nist.gov/vuln/detail/CVE-2026-144823) | Low | 1.3 | A weakness has been identified in gz-yami mall4j up to 4.0. This issue affects the function cancelOrders of the file Or… |
| 2026-12-04 21:17:56 | [CVE-2026-144884](https://nvd.nist.gov/vuln/detail/CVE-2026-144884) | Critical | 9.3 | A vulnerability was determined in D-Link DIR-505 1.10B02. The affected element is the function get_input_entries of the… |
| 2026-12-04 21:17:56 | [CVE-2026-144885](https://nvd.nist.gov/vuln/detail/CVE-2026-144885) | Medium | 5.5 | A vulnerability was identified in SourceCodester Secured E-Voting System 1.0. The impacted element is an unknown functi… |
| 2026-12-04 21:17:56 | [CVE-2026-144886](https://nvd.nist.gov/vuln/detail/CVE-2026-144886) | Medium | 5.5 | A security flaw has been discovered in Kinkando Dormitory-Management-System fec1a4d56880483124294772e42369cb319ae99b/4a… |
| 2026-12-04 21:17:57 | [CVE-2026-145236](https://nvd.nist.gov/vuln/detail/CVE-2026-145236) | Medium | 6.5 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, Authorizat… |
| 2026-12-04 21:17:57 | [CVE-2026-145237](https://nvd.nist.gov/vuln/detail/CVE-2026-145237) | Medium | 6.3 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, istiod val… |
| 2026-12-04 21:17:57 | [CVE-2026-145238](https://nvd.nist.gov/vuln/detail/CVE-2026-145238) | High | 7.7 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, parseAndVa… |
| 2026-12-04 21:17:57 | [CVE-2026-145239](https://nvd.nist.gov/vuln/detail/CVE-2026-145239) | Medium | 5.6 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, Authorizat… |
| 2026-12-04 21:17:57 | [CVE-2026-145240](https://nvd.nist.gov/vuln/detail/CVE-2026-145240) | High | 7.4 | Istio is an open platform to connect, manage, and secure microservices. From 1.30.0 until 1.30.8 and 1.31.4, sidecar TP… |
| 2026-12-04 21:17:58 | [CVE-2026-55109](https://nvd.nist.gov/vuln/detail/CVE-2026-55109) |  |  | Missing Authorization vulnerability in Apache Ozone Recon. Recon exposes a state-changing administrative endpoint, PUT… |
| 2026-12-04 21:17:59 | [CVE-2026-8146](https://nvd.nist.gov/vuln/detail/CVE-2026-8146) | Medium | 5.8 | Thermaltake TT RGB PLUS installs CtiIo64.sys version 1.1, which exposes a Windows device object without an effective re… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
