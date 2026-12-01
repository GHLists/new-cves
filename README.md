# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 15:19 UTC

New CVEs published between 2026-12-01 14:21 UTC and 2026-12-01 15:19 UTC.

[Full CSV](data/new-cves-2026-12-01T15-19-03-831956Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-01 15:17:46 | [CVE-2026-105416](https://nvd.nist.gov/vuln/detail/CVE-2026-105416) | Medium | 4.2 | The ESP32 UART driver (drivers/serial/uart_esp32.c) arms the UART_INTR_RXFIFO_FULL and UART_INTR_RXFIFO_TOUT interrupts… |
| 2026-12-01 15:17:47 | [CVE-2026-105417](https://nvd.nist.gov/vuln/detail/CVE-2026-105417) | Medium | 4.4 | On ARMv8-R AArch64 (Cortex-R) targets using the MPU, arch_mem_domain_partition_remove() in arch/arm64/core/cortex_r/arm… |
| 2026-12-01 15:17:48 | [CVE-2026-130025](https://nvd.nist.gov/vuln/detail/CVE-2026-130025) | Medium | 4.3 | Postiz associates each post tag with the workspace that owns it. The backend limits tag listings to the caller’s worksp… |
| 2026-12-01 15:17:49 | [CVE-2026-135488](https://nvd.nist.gov/vuln/detail/CVE-2026-135488) | Medium | 5.1 | XenForo before 2.3.14 contains a reflected cross-site scripting vulnerability in the search form that allows unauthenti… |
| 2026-12-01 15:17:49 | [CVE-2026-135489](https://nvd.nist.gov/vuln/detail/CVE-2026-135489) | Medium | 6.9 | XenForo before 2.3.14 contains a local file disclosure vulnerability in LESS style compilation that allows administrato… |
| 2026-12-01 15:17:50 | [CVE-2026-135490](https://nvd.nist.gov/vuln/detail/CVE-2026-135490) | High | 8.6 | XenForo before 2.3.14 contains a stored SQL injection vulnerability in the trending-content weights option that allows… |
| 2026-12-01 15:17:50 | [CVE-2026-135491](https://nvd.nist.gov/vuln/detail/CVE-2026-135491) | Medium | 6.0 | XenForo before 2.3.14 contains a payment verification bypass in the payment callback handling that allows attackers to… |
| 2026-12-01 15:17:50 | [CVE-2026-135492](https://nvd.nist.gov/vuln/detail/CVE-2026-135492) | High | 7.6 | XenForo before 2.3.14 contains a missing authentication vulnerability in the passkey enrollment endpoint (account/passk… |
| 2026-12-01 15:17:50 | [CVE-2026-135493](https://nvd.nist.gov/vuln/detail/CVE-2026-135493) | Medium | 6.9 | Customer Reviews Collector for WooCommerce before 4.7.7 contains an authorization bypass vulnerability in its parse_req… |
| 2026-12-01 15:17:50 | [CVE-2026-135901](https://nvd.nist.gov/vuln/detail/CVE-2026-135901) | Medium | 4.4 | A flaw was found in shadow-utils. The newgidmap and newuidmap utilities validate that a caller-supplied file descriptor… |
| 2026-12-01 15:17:51 | [CVE-2026-138590](https://nvd.nist.gov/vuln/detail/CVE-2026-138590) | Low | 1.0 | ARTEX 0.7.0 before 0.7.1 contains a symlink following vulnerability in chatUpload that allows the unprivileged executor… |
| 2026-12-01 15:17:51 | [CVE-2026-138591](https://nvd.nist.gov/vuln/detail/CVE-2026-138591) | High | 8.2 | ARTEX 0.4.0 before 0.7.1 contains an information disclosure vulnerability in its go-mitmproxy based recording proxy tha… |
| 2026-12-01 15:17:56 | [CVE-2026-140348](https://nvd.nist.gov/vuln/detail/CVE-2026-140348) | Critical | 9.3 | PraisonAI before 0.3.155 contains an authentication bypass vulnerability that allows unauthenticated attackers to acces… |
| 2026-12-01 15:17:56 | [CVE-2026-140349](https://nvd.nist.gov/vuln/detail/CVE-2026-140349) | Medium | 6.9 | WWBN AVideo before 29.8.0 contains an information disclosure vulnerability that allows unauthenticated attackers to obt… |
| 2026-12-01 15:17:56 | [CVE-2026-140350](https://nvd.nist.gov/vuln/detail/CVE-2026-140350) | Medium | 6.9 | AVideo before 29.8.0 contains an information disclosure vulnerability that allows anonymous attackers to retrieve store… |
| 2026-12-01 15:17:56 | [CVE-2026-140351](https://nvd.nist.gov/vuln/detail/CVE-2026-140351) | Low | 2.1 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a heap-based buffer overflow in its pixel export handling… |
| 2026-12-01 15:17:56 | [CVE-2026-140352](https://nvd.nist.gov/vuln/detail/CVE-2026-140352) | Low | 2.1 | ImageMagick before 7.1.2-36 contains a use after free vulnerability in the ASHLAR encoder caused by multi-threading whe… |
| 2026-12-01 15:17:57 | [CVE-2026-140353](https://nvd.nist.gov/vuln/detail/CVE-2026-140353) | Low | 2.1 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a heap buffer over-read in the WandView component that oc… |
| 2026-12-01 15:17:57 | [CVE-2026-140354](https://nvd.nist.gov/vuln/detail/CVE-2026-140354) | Low | 2.1 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a use after free vulnerability in its splay tree implemen… |
| 2026-12-01 15:17:57 | [CVE-2026-140355](https://nvd.nist.gov/vuln/detail/CVE-2026-140355) | Medium | 6.3 | ImageMagick 7.x before 7.1.2-36 and 6.x before 6.9.13-61 contains a use after free in the DOT decoder caused by imprope… |
| 2026-12-01 15:17:57 | [CVE-2026-140356](https://nvd.nist.gov/vuln/detail/CVE-2026-140356) | Low | 2.1 | ImageMagick 7.x before 7.1.2-36 and 6.x before 6.9.13-61 contain a heap buffer over-read in a specific stream operation… |
| 2026-12-01 15:17:57 | [CVE-2026-140357](https://nvd.nist.gov/vuln/detail/CVE-2026-140357) | Low | 2.0 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a heap buffer over-read in the DPX encoder when it proces… |
| 2026-12-01 15:17:57 | [CVE-2026-140358](https://nvd.nist.gov/vuln/detail/CVE-2026-140358) | Low | 2.0 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a heap buffer over-read and a NULL pointer dereference in… |
| 2026-12-01 15:17:58 | [CVE-2026-140359](https://nvd.nist.gov/vuln/detail/CVE-2026-140359) | Low | 2.0 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a heap buffer overflow in the ShearRotateImage method, wh… |
| 2026-12-01 15:17:58 | [CVE-2026-140360](https://nvd.nist.gov/vuln/detail/CVE-2026-140360) | Medium | 6.3 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a policy bypass vulnerability in sub image search, where… |
| 2026-12-01 15:17:58 | [CVE-2026-140361](https://nvd.nist.gov/vuln/detail/CVE-2026-140361) | Medium | 6.3 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 has a missing check in the -splice operation that allows the confi… |
| 2026-12-01 15:17:58 | [CVE-2026-140362](https://nvd.nist.gov/vuln/detail/CVE-2026-140362) | Medium | 5.7 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains an infinite loop in the handling of the -rotational-blur… |
| 2026-12-01 15:17:59 | [CVE-2026-140363](https://nvd.nist.gov/vuln/detail/CVE-2026-140363) | Medium | 6.3 | ImageMagick before 7.1.2-36 contains a heap buffer overflow vulnerability in the EXR decoder that allows attackers to o… |
| 2026-12-01 15:17:59 | [CVE-2026-140364](https://nvd.nist.gov/vuln/detail/CVE-2026-140364) | Medium | 6.3 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a heap buffer over-write in the ICON decoder that occurs… |
| 2026-12-01 15:17:59 | [CVE-2026-140365](https://nvd.nist.gov/vuln/detail/CVE-2026-140365) | Critical | 9.2 | ARTEX 0.4.0 before 0.5.1 lacks rate limiting, lockout, or backoff on POST /api/auth/login and accepts 8-character admin… |
| 2026-12-01 15:17:59 | [CVE-2026-140366](https://nvd.nist.gov/vuln/detail/CVE-2026-140366) | Low | 2.0 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a heap buffer overflow in the C++ readImages and montage… |
| 2026-12-01 15:17:59 | [CVE-2026-140367](https://nvd.nist.gov/vuln/detail/CVE-2026-140367) | Medium | 6.9 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 expose uninitialized memory in the PGX and FITS image decoders. At… |
| 2026-12-01 15:17:59 | [CVE-2026-140368](https://nvd.nist.gov/vuln/detail/CVE-2026-140368) | Low | 2.0 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a heap buffer overflow in encoders that export pixels for… |
| 2026-12-01 15:18:00 | [CVE-2026-140369](https://nvd.nist.gov/vuln/detail/CVE-2026-140369) | Medium | 6.9 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains an information disclosure vulnerability in the MIFF decod… |
| 2026-12-01 15:18:00 | [CVE-2026-140370](https://nvd.nist.gov/vuln/detail/CVE-2026-140370) | Medium | 6.3 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a heap-based buffer overflow in the MAC image decoder, wh… |
| 2026-12-01 15:18:00 | [CVE-2026-140371](https://nvd.nist.gov/vuln/detail/CVE-2026-140371) | Medium | 6.3 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains an information disclosure vulnerability in the DJVU decod… |
| 2026-12-01 15:18:00 | [CVE-2026-140372](https://nvd.nist.gov/vuln/detail/CVE-2026-140372) | Medium | 6.9 | ImageMagick before 7.1.2-36 contains a heap buffer over-read vulnerability in the HEIC decoder that allows attackers to… |
| 2026-12-01 15:18:00 | [CVE-2026-140373](https://nvd.nist.gov/vuln/detail/CVE-2026-140373) | Medium | 6.9 | ImageMagick before 7.1.2-36 and 6.x before 6.9.13-61 contains a heap buffer overflow in the PCL, PDF, PS, and XPS decod… |
| 2026-12-01 15:18:01 | [CVE-2026-140374](https://nvd.nist.gov/vuln/detail/CVE-2026-140374) | Medium | 6.3 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains an uncontrolled resource consumption vulnerability in the… |
| 2026-12-01 15:18:01 | [CVE-2026-140375](https://nvd.nist.gov/vuln/detail/CVE-2026-140375) | Medium | 6.3 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a denial of service vulnerability in the FITS image decod… |
| 2026-12-01 15:18:01 | [CVE-2026-140376](https://nvd.nist.gov/vuln/detail/CVE-2026-140376) | Low | 2.1 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a use after free vulnerability in the MPC image decoder w… |
| 2026-12-01 15:18:01 | [CVE-2026-140377](https://nvd.nist.gov/vuln/detail/CVE-2026-140377) | Medium | 6.3 | ImageMagick before 6.9.13-61 and 7.x before 7.1.2-36 contains a use after free vulnerability in the image registry that… |
| 2026-12-01 15:18:01 | [CVE-2026-140378](https://nvd.nist.gov/vuln/detail/CVE-2026-140378) | Medium | 6.3 | ImageMagick before 7.1.2-36 contains an uninitialized pointer dereference vulnerability in the MSL decoder that allows… |
| 2026-12-01 15:18:01 | [CVE-2026-140379](https://nvd.nist.gov/vuln/detail/CVE-2026-140379) | Medium | 5.9 | Parse Server before 9.12.0-alpha.3 returns the stored user object without applying the user's read access when a user c… |
| 2026-12-01 15:18:02 | [CVE-2026-140380](https://nvd.nist.gov/vuln/detail/CVE-2026-140380) | Medium | 5.3 | SiYuan before 3.8.11 contains an information disclosure vulnerability that allows authenticated publish Reader users to… |
| 2026-12-01 15:18:02 | [CVE-2026-140381](https://nvd.nist.gov/vuln/detail/CVE-2026-140381) | Medium | 5.3 | SiYuan before 3.8.11 contains an information disclosure vulnerability that allows authenticated publish Readers to retr… |
| 2026-12-01 15:18:02 | [CVE-2026-140382](https://nvd.nist.gov/vuln/detail/CVE-2026-140382) | Medium | 5.3 | SiYuan before 3.8.11 contains a missing authorization vulnerability in getNotebookConf that allows authenticated publis… |
| 2026-12-01 15:18:02 | [CVE-2026-140383](https://nvd.nist.gov/vuln/detail/CVE-2026-140383) | High | 8.6 | phpMyFAQ from 4.2.0-alpha before 4.2.0-RC.2 contains an authentication bypass vulnerability in PasswordResetTokenServic… |
| 2026-12-01 15:18:02 | [CVE-2026-140384](https://nvd.nist.gov/vuln/detail/CVE-2026-140384) | High | 8.5 | phpMyFAQ before 4.1.12 contains an improper authorization vulnerability that allows delegated user managers to modify m… |
| 2026-12-01 15:18:03 | [CVE-2026-140385](https://nvd.nist.gov/vuln/detail/CVE-2026-140385) | Critical | 9.1 | phpMyFAQ from 4.1.7 before 4.1.12 contains an authentication bypass vulnerability that allows attackers holding a prior… |
| 2026-12-01 15:18:03 | [CVE-2026-140386](https://nvd.nist.gov/vuln/detail/CVE-2026-140386) | Medium | 5.3 | phpMyFAQ before 4.2.0-RC.2 contains an authorization bypass that allows category- or language-scoped FAQ editors to rea… |
| 2026-12-01 15:18:03 | [CVE-2026-140387](https://nvd.nist.gov/vuln/detail/CVE-2026-140387) | Medium | 5.3 | phpMyFAQ before 4.2.0-RC.2 contains an incorrect authorization vulnerability that allows authenticated category editors… |
| 2026-12-01 15:18:03 | [CVE-2026-140388](https://nvd.nist.gov/vuln/detail/CVE-2026-140388) | High | 8.7 | phpMyFAQ before 4.1.12 contains a stored cross-site scripting vulnerability that allows delegated admins with the CONFI… |
| 2026-12-01 15:18:03 | [CVE-2026-140389](https://nvd.nist.gov/vuln/detail/CVE-2026-140389) | High | 8.7 | phpMyFAQ 4.1.11 does not invalidate a user's previously issued pmf-remember-me cookie when the password is changed via… |
| 2026-12-01 15:18:03 | [CVE-2026-140390](https://nvd.nist.gov/vuln/detail/CVE-2026-140390) | Low | 2.3 | Admidio 4.1.0 through 5.0.8 contains an authorization flaw in messages_send.php that allows authenticated users to modi… |
| 2026-12-01 15:18:04 | [CVE-2026-140391](https://nvd.nist.gov/vuln/detail/CVE-2026-140391) | Medium | 5.1 | DOMPurify before 3.4.18 contains a SAFE_FOR_TEMPLATES bypass that allows attackers to smuggle template expressions past… |
| 2026-12-01 15:18:04 | [CVE-2026-140392](https://nvd.nist.gov/vuln/detail/CVE-2026-140392) | Medium | 6.3 | actix-http before 3.21.3 contains an HTTP/1.1 request smuggling vulnerability that allows unauthenticated remote attack… |
| 2026-12-01 15:18:04 | [CVE-2026-140393](https://nvd.nist.gov/vuln/detail/CVE-2026-140393) | Medium | 6.9 | actix-http before 3.21.2, the HTTP library underlying Actix Web, contains a denial of service vulnerability in its HTTP… |
| 2026-12-01 15:18:04 | [CVE-2026-140394](https://nvd.nist.gov/vuln/detail/CVE-2026-140394) | Medium | 5.1 | Hugo after 0.140.2 and before 0.170.0 contains a stored cross-site scripting vulnerability in the highlight shortcode a… |
| 2026-12-01 15:18:04 | [CVE-2026-140395](https://nvd.nist.gov/vuln/detail/CVE-2026-140395) | High | 8.7 | Hugo from 0.56.0 before 0.170.0 contains a path traversal vulnerability that allows malicious themes or modules to read… |
| 2026-12-01 15:18:05 | [CVE-2026-140396](https://nvd.nist.gov/vuln/detail/CVE-2026-140396) | High | 7.0 | Ghost from 1.0.0 before 6.76.0 contains a privilege escalation vulnerability that allows Administrators and import-capa… |
| 2026-12-01 15:18:05 | [CVE-2026-140397](https://nvd.nist.gov/vuln/detail/CVE-2026-140397) | Medium | 6.9 | Ghost from 6.62.0 before 6.72.0 contains an information disclosure vulnerability that allows unauthenticated attackers… |
| 2026-12-01 15:18:05 | [CVE-2026-140398](https://nvd.nist.gov/vuln/detail/CVE-2026-140398) | Low | 2.3 | Ghost from 5.70.0 before 6.76.0 downloads protocol-relative imported media URLs over plaintext HTTP, allowing network a… |
| 2026-12-01 15:18:05 | [CVE-2026-140399](https://nvd.nist.gov/vuln/detail/CVE-2026-140399) | High | 7.1 | Ghost from 5.26.0 before 6.76.0 contains a denial of service vulnerability in the Revue importer that keeps the Ghost p… |
| 2026-12-01 15:18:05 | [CVE-2026-140400](https://nvd.nist.gov/vuln/detail/CVE-2026-140400) | Medium | 6.9 | Ghost from 5.9.0 before 6.76.0 contains an information disclosure vulnerability that allows unauthenticated visitors to… |
| 2026-12-01 15:18:05 | [CVE-2026-140401](https://nvd.nist.gov/vuln/detail/CVE-2026-140401) | Medium | 5.3 | Ghost from 4.22.2 before 6.76.0 contains an improper authorization vulnerability that allows any staff user, including… |
| 2026-12-01 15:18:06 | [CVE-2026-140402](https://nvd.nist.gov/vuln/detail/CVE-2026-140402) | Medium | 5.3 | Ghost from 5.77.0 before 6.76.0 contains an improper authorization vulnerability that allows staff users without member… |
| 2026-12-01 15:18:06 | [CVE-2026-140403](https://nvd.nist.gov/vuln/detail/CVE-2026-140403) | High | 7.1 | Ghost before 6.77.0 contains a denial of service vulnerability in its bundled express-hbs theme renderer, where renderi… |
| 2026-12-01 15:18:06 | [CVE-2026-140404](https://nvd.nist.gov/vuln/detail/CVE-2026-140404) | Medium | 6.9 | Ghost before 6.77.0 contains a brute-force protection bypass vulnerability that allows unauthenticated visitors to gues… |
| 2026-12-01 15:18:06 | [CVE-2026-140405](https://nvd.nist.gov/vuln/detail/CVE-2026-140405) | Medium | 6.9 | Ghost from 5.109.0 before 6.77.0 contains an information disclosure vulnerability that allows unauthenticated visitors… |
| 2026-12-01 15:18:06 | [CVE-2026-140406](https://nvd.nist.gov/vuln/detail/CVE-2026-140406) | Critical | 9.2 | Ghost from 1.0.0-alpha.8 before 6.76.0 contains a brute-force protection bypass that lets unauthenticated attackers exc… |
| 2026-12-01 15:18:06 | [CVE-2026-140407](https://nvd.nist.gov/vuln/detail/CVE-2026-140407) | High | 8.6 | ZITADEL 4.0.0 before 4.20.3 contains an authentication bypass vulnerability in the hosted Login V1 UI that allows authe… |
| 2026-12-01 15:18:06 | [CVE-2026-140408](https://nvd.nist.gov/vuln/detail/CVE-2026-140408) | Medium | 5.3 | ZITADEL 4.5.0 before 4.20.3 contains an open redirect vulnerability in Login V2 external identity provider error pages… |
| 2026-12-01 15:18:07 | [CVE-2026-140409](https://nvd.nist.gov/vuln/detail/CVE-2026-140409) | Critical | 9.1 | ZITADEL from 4.0.0 before 4.20.3 contains a missing authentication vulnerability in Login V2 that allows unauthenticate… |
| 2026-12-01 15:18:07 | [CVE-2026-140410](https://nvd.nist.gov/vuln/detail/CVE-2026-140410) | Medium | 5.3 | ZITADEL from 4.0.0 before 4.20.3 contains a cross-site request forgery vulnerability in the hosted Login V2 UI that add… |
| 2026-12-01 15:18:07 | [CVE-2026-140411](https://nvd.nist.gov/vuln/detail/CVE-2026-140411) | Medium | 5.1 | ZITADEL from 4.0.0 before 4.20.3 contains a login cross-site request forgery vulnerability in Login V2 that allows atta… |
| 2026-12-01 15:18:07 | [CVE-2026-140412](https://nvd.nist.gov/vuln/detail/CVE-2026-140412) | Critical | 9.1 | ZITADEL 4.0.0 before 4.20.3 completes OIDC and SAML authorization requests without requiring a login client holding ses… |
| 2026-12-01 15:18:07 | [CVE-2026-140413](https://nvd.nist.gov/vuln/detail/CVE-2026-140413) | High | 7.1 | ZITADEL from 4.0.0 before 4.20.3 contains an authentication bypass vulnerability that allows attackers with a known use… |
| 2026-12-01 15:18:07 | [CVE-2026-140414](https://nvd.nist.gov/vuln/detail/CVE-2026-140414) | Low | 2.1 | Wasmtime 39.0.0 before 48.0.9, 49.0.0 before 49.0.6, and 50.0.0 before 50.0.2, when built without the threads cargo fea… |
| 2026-12-01 15:18:08 | [CVE-2026-140415](https://nvd.nist.gov/vuln/detail/CVE-2026-140415) | Medium | 6.0 | wasmtime-wasi-http in Wasmtime before 36.0.21, 37.0.0 before 48.0.9, 49.0.0 before 49.0.6, and 50.0.0 before 50.0.2 doe… |
| 2026-12-01 15:18:08 | [CVE-2026-140416](https://nvd.nist.gov/vuln/detail/CVE-2026-140416) | Low | 2.1 | Wasmtime 47.0.0 before 48.0.9, 49.0.0 before 49.0.6, and 50.0.0 before 50.0.2, when built without the gc Cargo feature,… |
| 2026-12-01 15:18:08 | [CVE-2026-140417](https://nvd.nist.gov/vuln/detail/CVE-2026-140417) | Low | 2.1 | Wasmtime before 36.0.21, 37.0.0 before 48.0.9, 49.0.0 before 49.0.6, and 50.0.0 before 50.0.2 panics in Caller::get_mod… |
| 2026-12-01 15:18:08 | [CVE-2026-140418](https://nvd.nist.gov/vuln/detail/CVE-2026-140418) | Low | 2.1 | Wasmtime 47.0.0 before 48.0.9, 49.0.0 before 49.0.6, and 50.0.0 before 50.0.2 lets a non-movable GC heap or linear memo… |
| 2026-12-01 15:18:08 | [CVE-2026-140419](https://nvd.nist.gov/vuln/detail/CVE-2026-140419) | Medium | 5.7 | Wasmtime 47.0.0 before 48.0.9, 49.0.0 before 49.0.6, and 50.0.0 before 50.0.2 does not set needs_gc_heap for collector-… |
| 2026-12-01 15:18:08 | [CVE-2026-140420](https://nvd.nist.gov/vuln/detail/CVE-2026-140420) | Medium | 6.9 | wasmtime-wasi in Wasmtime before 36.0.21, 37.0.0 before 48.0.9, 49.0.0 before 49.0.6, and 50.0.0 before 50.0.2 allows u… |
| 2026-12-01 15:18:09 | [CVE-2026-140421](https://nvd.nist.gov/vuln/detail/CVE-2026-140421) | Low | 2.3 | Wasmtime 46.0.0 before 48.0.9, 49.0.0 before 49.0.6, and 50.0.0 before 50.0.2 does not verify the end type when cancell… |
| 2026-12-01 15:18:09 | [CVE-2026-140422](https://nvd.nist.gov/vuln/detail/CVE-2026-140422) | Critical | 9.2 | ARTEX 0.4.0 before 0.5.0 contains an authentication bypass vulnerability that allows unauthenticated remote attackers t… |
| 2026-12-01 15:18:09 | [CVE-2026-141252](https://nvd.nist.gov/vuln/detail/CVE-2026-141252) | High | 7.1 | Crowi before v2.0.0-alpha.30 contains an authorization bypass vulnerability in its real-time collaboration functionalit… |
| 2026-12-01 15:18:09 | [CVE-2026-141281](https://nvd.nist.gov/vuln/detail/CVE-2026-141281) | High | 8.5 | When publishing to WordPress, Postiz sends the post to the site's REST API with the user name and application password… |
| 2026-12-01 15:18:09 | [CVE-2026-141283](https://nvd.nist.gov/vuln/detail/CVE-2026-141283) | High | 8.1 | When a person signs up with a social provider, Postiz redeems the authorization code with its own client credentials an… |
| 2026-12-01 15:18:09 | [CVE-2026-141285](https://nvd.nist.gov/vuln/detail/CVE-2026-141285) | Medium | 5.0 | All Telegram channels of an instance are published through one bot, and a connected Telegram channel is the id of a cha… |
| 2026-12-01 15:18:10 | [CVE-2026-141289](https://nvd.nist.gov/vuln/detail/CVE-2026-141289) | Medium | 6.9 | To preview a post, Postiz converts its content to the plain text that will be published, which strips tags and then dec… |
| 2026-12-01 15:18:10 | [CVE-2026-141291](https://nvd.nist.gov/vuln/detail/CVE-2026-141291) | High | 8.2 | When a sign-in or registration request failed, Postiz sent the error message back as the response body with the default… |
| 2026-12-01 15:18:10 | [CVE-2026-141294](https://nvd.nist.gov/vuln/detail/CVE-2026-141294) | High | 7.6 | Postiz sanitizes post content when it is saved and again when the public preview page renders it, keeping only an allow… |
| 2026-12-01 15:18:10 | [CVE-2026-141297](https://nvd.nist.gov/vuln/detail/CVE-2026-141297) | Low | 3.1 | Postiz checked an organization's remaining AI image credits separately from recording their use. Overlapping image gene… |
| 2026-12-01 15:18:10 | [CVE-2026-141287](https://nvd.nist.gov/vuln/detail/CVE-2026-141287) | Medium | 5.0 | A Discord channel in Postiz is a Discord server that the organization added the instance's bot to. When publishing a po… |
| 2026-12-01 15:18:11 | [CVE-2026-86086](https://nvd.nist.gov/vuln/detail/CVE-2026-86086) | Medium | 6.1 | The CONFIG_USERSPACE syscall verifier for getsockopt() in subsys/net/lib/sockets/sockets.c dereferenced the caller-supp… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
