# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-30 06:18 UTC

New CVEs published between 2026-12-30 05:19 UTC and 2026-12-30 06:18 UTC.

[Full CSV](data/new-cves-2026-12-30T06-18-35-193934Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-30 05:19:36 | [CVE-2026-160199](https://nvd.nist.gov/vuln/detail/CVE-2026-160199) | High | 8.6 | iTerm2 from 3.5.0beta6 before 3.7.11 accepts SSH Integration connection arguments from terminal output without verifyin… |
| 2026-12-30 05:19:36 | [CVE-2026-161852](https://nvd.nist.gov/vuln/detail/CVE-2026-161852) | Low | 2.0 | A vulnerability has been found in JohnCMS 9.x. Affected is an unknown function of the file system/src/Comments.php of t… |
| 2026-12-30 05:19:37 | [CVE-2026-162033](https://nvd.nist.gov/vuln/detail/CVE-2026-162033) | Low | 2.1 | A weakness has been identified in ScadaBR 1.2. The impacted element is the function restoreFiles of the file ZIPProject… |
| 2026-12-30 05:19:37 | [CVE-2026-162034](https://nvd.nist.gov/vuln/detail/CVE-2026-162034) | Medium | 5.5 | A security vulnerability has been detected in Gurux GuruxDLMS.c 9.0.2611.3001. This affects the function cosem_setPushS… |
| 2026-12-30 05:19:38 | [CVE-2026-162035](https://nvd.nist.gov/vuln/detail/CVE-2026-162035) | Medium | 5.5 | A vulnerability was detected in CatchAdmin 1.2.0/1.2.1. This impacts the function install of the file src/Support/Compo… |
| 2026-12-30 05:19:38 | [CVE-2026-162324](https://nvd.nist.gov/vuln/detail/CVE-2026-162324) | High | 8.1 | musl libc before 1.2.7, when an untrusted regular expression is used with regcomp, has multiple integer overflows, poss… |
| 2026-12-30 05:19:38 | [CVE-2026-162325](https://nvd.nist.gov/vuln/detail/CVE-2026-162325) | Medium | 6.6 | musl libc before 1.2.7 accepts Netlink packets without performing nl_pid and MSG_TRUNC checks, which may (for example)… |
| 2026-12-30 06:18:07 | [CVE-2026-119090](https://nvd.nist.gov/vuln/detail/CVE-2026-119090) |  |  | The WP Maps WordPress plugin before 5.0.5 does not sanitise and escape the custom CSS of a map before outputting it on… |
| 2026-12-30 06:18:09 | [CVE-2026-119092](https://nvd.nist.gov/vuln/detail/CVE-2026-119092) |  |  | The WP Maps WordPress plugin before 5.0.5 does not perform any nonce validation when processing record deletions on sev… |
| 2026-12-30 06:18:09 | [CVE-2026-119093](https://nvd.nist.gov/vuln/detail/CVE-2026-119093) |  |  | The WP Maps WordPress plugin before 5.0.5 does not sanitise or escape one of its settings before storing it and later o… |
| 2026-12-30 06:18:09 | [CVE-2026-123067](https://nvd.nist.gov/vuln/detail/CVE-2026-123067) |  |  | The Form print pay WordPress plugin through 1.0.0 does not perform any capability or nonce checks on an unauthenticated… |
| 2026-12-30 06:18:09 | [CVE-2026-123138](https://nvd.nist.gov/vuln/detail/CVE-2026-123138) |  |  | The GemBooking WordPress plugin before 2.1.0 does not check that the requester may view a requested post before returni… |
| 2026-12-30 06:18:09 | [CVE-2026-123673](https://nvd.nist.gov/vuln/detail/CVE-2026-123673) |  |  | The All Signs Options Free WordPress plugin through 1.2 does not restrict the destination of a user-supplied image URL… |
| 2026-12-30 06:18:09 | [CVE-2026-127004](https://nvd.nist.gov/vuln/detail/CVE-2026-127004) |  |  | The User Verification by PickPlugins WordPress plugin before 2.0.51 does not invalidate its magic login token after use… |
| 2026-12-30 06:18:09 | [CVE-2026-135421](https://nvd.nist.gov/vuln/detail/CVE-2026-135421) |  |  | The SV Proven Expert WordPress plugin through 2.0.06 does not perform any capability check in one of its settings-savin… |
| 2026-12-30 06:18:09 | [CVE-2026-141409](https://nvd.nist.gov/vuln/detail/CVE-2026-141409) |  |  | The Masteriyo LMS WordPress plugin before 3.5.3 does not check that the requesting user is allowed to view a given quiz… |
| 2026-12-30 06:18:09 | [CVE-2026-141410](https://nvd.nist.gov/vuln/detail/CVE-2026-141410) |  |  | The Masteriyo LMS WordPress plugin before 3.5.3 does not check that the requesting user is allowed to view a given comm… |
| 2026-12-30 06:18:10 | [CVE-2026-14228](https://nvd.nist.gov/vuln/detail/CVE-2026-14228) |  |  | The Variation Images Gallery for WooCommerce WordPress plugin before 2.4.8 does not check that a product, or the parent… |
| 2026-12-30 06:18:10 | [CVE-2026-152612](https://nvd.nist.gov/vuln/detail/CVE-2026-152612) |  |  | The App Builder WordPress plugin before 5.7.3 does not check that the user is allowed to delete a specific post before… |
| 2026-12-30 06:18:10 | [CVE-2026-152613](https://nvd.nist.gov/vuln/detail/CVE-2026-152613) |  |  | The App Builder WordPress plugin before 5.7.3 does not perform any authorization check before submitting WCFM Marketpla… |
| 2026-12-30 06:18:10 | [CVE-2026-152614](https://nvd.nist.gov/vuln/detail/CVE-2026-152614) |  |  | The App Builder WordPress plugin before 5.7.3 does not check the status, password protection or access rights of a post… |
| 2026-12-30 06:18:10 | [CVE-2026-152616](https://nvd.nist.gov/vuln/detail/CVE-2026-152616) |  |  | The App Builder WordPress plugin before 5.7.3 does not perform any authorization check before creating WooCommerce prod… |
| 2026-12-30 06:18:10 | [CVE-2026-152615](https://nvd.nist.gov/vuln/detail/CVE-2026-152615) |  |  | The App Builder WordPress plugin before 5.7.3 does not verify that the requester owns a WooCommerce order before return… |
| 2026-12-30 06:18:10 | [CVE-2026-152668](https://nvd.nist.gov/vuln/detail/CVE-2026-152668) |  |  | The App Builder WordPress plugin before 5.7.3 does not verify that a marketplace message belongs to the requesting user… |
| 2026-12-30 06:18:10 | [CVE-2026-155232](https://nvd.nist.gov/vuln/detail/CVE-2026-155232) |  |  | The Ngcareers WordPress plugin through 1.13 does not restrict its settings page to administrators, does not protect it… |
| 2026-12-30 06:18:10 | [CVE-2026-158203](https://nvd.nist.gov/vuln/detail/CVE-2026-158203) |  |  | The Salon Booking System WordPress plugin before 10.31.20 does not properly restrict access to its booking calendar, al… |
| 2026-12-30 06:18:10 | [CVE-2026-158204](https://nvd.nist.gov/vuln/detail/CVE-2026-158204) |  |  | The Salon Booking System WordPress plugin before 10.31.11 does not have authorisation and CSRF checks when deleting use… |
| 2026-12-30 06:18:10 | [CVE-2026-158205](https://nvd.nist.gov/vuln/detail/CVE-2026-158205) |  |  | The Salon Booking System WordPress plugin before 10.31.9 does not keep users' API access tokens out of a publicly acces… |
| 2026-12-30 06:18:11 | [CVE-2026-158207](https://nvd.nist.gov/vuln/detail/CVE-2026-158207) |  |  | The Hummingbird Performance WordPress plugin before 4.0.0 does not restrict a network-wide setting to network administr… |
| 2026-12-30 06:18:11 | [CVE-2026-158210](https://nvd.nist.gov/vuln/detail/CVE-2026-158210) |  |  | The Salon Booking System WordPress plugin before 10.31.11 does not properly restrict access to some of its REST API rou… |
| 2026-12-30 06:18:11 | [CVE-2026-158213](https://nvd.nist.gov/vuln/detail/CVE-2026-158213) |  |  | The Hummingbird Performance WordPress plugin before 4.0.2 does not restrict a network-wide setting to network administr… |
| 2026-12-30 06:18:11 | [CVE-2026-158216](https://nvd.nist.gov/vuln/detail/CVE-2026-158216) |  |  | The Hummingbird Performance WordPress plugin before 4.1.0 does not have proper authorisation in some of its actions, al… |
| 2026-12-30 06:18:11 | [CVE-2026-158218](https://nvd.nist.gov/vuln/detail/CVE-2026-158218) |  |  | The Salon Booking System WordPress plugin before 10.33.1 does not verify that a visitor knows a coupon's code when a di… |
| 2026-12-30 06:18:11 | [CVE-2026-158219](https://nvd.nist.gov/vuln/detail/CVE-2026-158219) |  |  | The Salon Booking System WordPress plugin before 10.33.1 does not properly sanitise and escape a value before using it… |
| 2026-12-30 06:18:11 | [CVE-2026-158220](https://nvd.nist.gov/vuln/detail/CVE-2026-158220) |  |  | The Salon Booking System WordPress plugin before 10.33.1 does not verify that a visitor is allowed to access a booking… |
| 2026-12-30 06:18:11 | [CVE-2026-158221](https://nvd.nist.gov/vuln/detail/CVE-2026-158221) |  |  | The Salon Booking System WordPress plugin before 10.33.1 does not check that a user is allowed to act on the targeted a… |
| 2026-12-30 06:18:11 | [CVE-2026-158304](https://nvd.nist.gov/vuln/detail/CVE-2026-158304) |  |  | The Salon Booking System WordPress plugin before 10.31.22 does not properly restrict access to one of its bundled diagn… |
| 2026-12-30 06:18:11 | [CVE-2026-159598](https://nvd.nist.gov/vuln/detail/CVE-2026-159598) |  |  | The CSS JS Manager, Async JavaScript, Defer Render Blocking CSS WordPress plugin before 2.4.49.79 does not sanitise and… |
| 2026-12-30 06:18:11 | [CVE-2026-159619](https://nvd.nist.gov/vuln/detail/CVE-2026-159619) |  |  | The MotoPress Appointment Booking WordPress plugin before 2.4.13 does not properly restrict access to booking data in i… |
| 2026-12-30 06:18:12 | [CVE-2026-159620](https://nvd.nist.gov/vuln/detail/CVE-2026-159620) |  |  | The MotoPress Appointment Booking WordPress plugin before 2.4.13 does not restrict a WordPress core post status to its… |
| 2026-12-30 06:18:12 | [CVE-2026-159692](https://nvd.nist.gov/vuln/detail/CVE-2026-159692) |  |  | The MotoPress Hotel Booking WordPress plugin before 6.6.0 does not use a unique name for one of its booking statuses an… |
| 2026-12-30 06:18:12 | [CVE-2026-160042](https://nvd.nist.gov/vuln/detail/CVE-2026-160042) |  |  | The ACF Frontend Admin by DynamiApps WordPress plugin before 3.30.2 does not check that a visitor is allowed to edit th… |
| 2026-12-30 06:18:12 | [CVE-2026-162036](https://nvd.nist.gov/vuln/detail/CVE-2026-162036) | Low | 2.1 | A flaw has been found in Codeholic yii2-ecommerce-website up to 11e6f2c1b010a67c28f9c46e5df951d9c5aea07d. Affected is t… |
| 2026-12-30 06:18:12 | [CVE-2026-162037](https://nvd.nist.gov/vuln/detail/CVE-2026-162037) | Low | 2.0 | A vulnerability has been found in JaguarJack catch-admin 5.4.1. Affected by this vulnerability is the function isAllowe… |
| 2026-12-30 06:18:12 | [CVE-2026-162038](https://nvd.nist.gov/vuln/detail/CVE-2026-162038) | Low | 2.1 | A vulnerability was found in JaguarJack catch-admin up to 5.4.1. Affected by this issue is the function get of the file… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
