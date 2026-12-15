# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-15 07:20 UTC

New CVEs published between 2026-12-15 06:18 UTC and 2026-12-15 07:20 UTC.

[Full CSV](data/new-cves-2026-12-15T07-20-41-789159Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-15 06:20:14 | [CVE-2025-57736](https://nvd.nist.gov/vuln/detail/CVE-2025-57736) | Low | 3.1 | In MIT krb5 (aka Kerberos 5) before 1.22.1, GSS MIC verification is mishandled. |
| 2026-12-15 06:20:16 | [CVE-2026-107364](https://nvd.nist.gov/vuln/detail/CVE-2026-107364) | Medium | 6.8 | In MIT krb5 (aka Kerberos 5) before 1.22.3, an unauthenticated attacker can cause a KDC crash via an out-of-bounds memo… |
| 2026-12-15 06:20:16 | [CVE-2026-107884](https://nvd.nist.gov/vuln/detail/CVE-2026-107884) | Medium | 4.1 | In MIT krb5 (aka Kerberos 5) 1.15 through 1.22.x before 1.22.3, a client with administrative privileges in kadmin can b… |
| 2026-12-15 06:20:16 | [CVE-2026-111423](https://nvd.nist.gov/vuln/detail/CVE-2026-111423) | High | 8.2 | MIT krb5 (aka Kerberos 5) 1.21 through 1.22.x before 1.22.3 can improperly treat PACs as verified due to a logic error… |
| 2026-12-15 06:20:17 | [CVE-2026-116549](https://nvd.nist.gov/vuln/detail/CVE-2026-116549) | Medium | 6.5 | The Advanced Custom Fields: Extended plugin for WordPress is vulnerable to Privilege Escalation in versions up to, and… |
| 2026-12-15 06:20:17 | [CVE-2026-118380](https://nvd.nist.gov/vuln/detail/CVE-2026-118380) | Medium | 4.7 | In MIT krb5 (aka Kerberos 5) 1.4 through 1.22.x before 1.22.3, an active network attacker can alter the arguments sent… |
| 2026-12-15 06:20:19 | [CVE-2026-131910](https://nvd.nist.gov/vuln/detail/CVE-2026-131910) | High | 7.1 | Improper Neutralization of Directives in Dynamically Evaluated Code (Eval Injection) vulnerability in ktn_code in inaka… |
| 2026-12-15 06:20:19 | [CVE-2026-131917](https://nvd.nist.gov/vuln/detail/CVE-2026-131917) | Medium | 5.3 | MIT krb5 (aka Kerberos 5) before 1.22.4 is vulnerable to a ping-pong denial of service attack against kadmind via the p… |
| 2026-12-15 06:20:19 | [CVE-2026-131918](https://nvd.nist.gov/vuln/detail/CVE-2026-131918) | Medium | 5.3 | In MIT krb5 (aka Kerberos 5) before 1.22.4, the KDC skips the TGS authenticator checksum validation if the request cann… |
| 2026-12-15 06:20:20 | [CVE-2026-133412](https://nvd.nist.gov/vuln/detail/CVE-2026-133412) | Medium | 5.4 | The Extra Product Options for WooCommerce plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting v… |
| 2026-12-15 06:20:20 | [CVE-2026-133564](https://nvd.nist.gov/vuln/detail/CVE-2026-133564) | High | 7.6 | Authorization Bypass Through User-Controlled Key vulnerability in ash-project ash_admin allows an AshAdmin user to read… |
| 2026-12-15 06:20:21 | [CVE-2026-135702](https://nvd.nist.gov/vuln/detail/CVE-2026-135702) | Critical | 9.1 | Use of Less Trusted Source vulnerability in Ueberauth.Strategy.Apple in ueberauth ueberauth_apple allows an attacker wi… |
| 2026-12-15 06:20:21 | [CVE-2026-136216](https://nvd.nist.gov/vuln/detail/CVE-2026-136216) | Medium | 6.4 | The Advanced Custom Fields: Extended plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'descrip… |
| 2026-12-15 06:20:22 | [CVE-2026-137151](https://nvd.nist.gov/vuln/detail/CVE-2026-137151) | High | 7.4 | Missing Authorization vulnerability in ash-project ash allows an actor to update or destroy, and with return_records?:… |
| 2026-12-15 06:20:22 | [CVE-2026-137156](https://nvd.nist.gov/vuln/detail/CVE-2026-137156) | Medium | 5.9 | Missing Authorization vulnerability in ash-project ash allows an actor to update records that the update policies of a… |
| 2026-12-15 06:20:22 | [CVE-2026-137158](https://nvd.nist.gov/vuln/detail/CVE-2026-137158) | High | 7.4 | Incorrect Authorization vulnerability in ash-project ash allows an actor to destroy records that their read policy hide… |
| 2026-12-15 06:20:23 | [CVE-2026-137353](https://nvd.nist.gov/vuln/detail/CVE-2026-137353) | Medium | 4.3 | The Elessi - WooCommerce AJAX WordPress Theme - RTL support theme for WordPress is vulnerable to authorization bypass i… |
| 2026-12-15 06:20:23 | [CVE-2026-137354](https://nvd.nist.gov/vuln/detail/CVE-2026-137354) | Low | 3.1 | The Elessi - WooCommerce AJAX WordPress Theme - RTL support theme for WordPress is vulnerable to authorization bypass i… |
| 2026-12-15 06:20:23 | [CVE-2026-137717](https://nvd.nist.gov/vuln/detail/CVE-2026-137717) | High | 8.6 | In MIT krb5 (aka Kerberos 5) 1.10 through 1.22.x before 1.22.4, an unauthenticated attacker can crash the KDC by exhaus… |
| 2026-12-15 06:20:23 | [CVE-2026-139940](https://nvd.nist.gov/vuln/detail/CVE-2026-139940) | Medium | 5.3 | The Events Manager – Calendar, Bookings, Tickets, Appointments and more! plugin for WordPress is vulnerable to Sensitiv… |
| 2026-12-15 06:20:23 | [CVE-2026-140442](https://nvd.nist.gov/vuln/detail/CVE-2026-140442) | Medium | 5.9 | Incorrect Authorization vulnerability in ash-project ash allows an actor to update, and with return_records?: true to r… |
| 2026-12-15 06:20:24 | [CVE-2026-141257](https://nvd.nist.gov/vuln/detail/CVE-2026-141257) | High | 7.4 | Missing Authorization vulnerability in ash-project ash allows an actor to read, create, update and destroy records that… |
| 2026-12-15 06:20:25 | [CVE-2026-141368](https://nvd.nist.gov/vuln/detail/CVE-2026-141368) | High | 7.2 | The Advanced Product Fields (Product Addons) for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Sc… |
| 2026-12-15 06:20:25 | [CVE-2026-142130](https://nvd.nist.gov/vuln/detail/CVE-2026-142130) | Medium | 6.4 | The Extensions for Leaflet Map plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'groups' param… |
| 2026-12-15 06:20:25 | [CVE-2026-142483](https://nvd.nist.gov/vuln/detail/CVE-2026-142483) | Medium | 5.4 | The Kargo Takip, Kargo SMS, İlçe Mahalle Sözleşme by Hezarfen plugin for WordPress is vulnerable to Stored Cross-Site S… |
| 2026-12-15 06:20:25 | [CVE-2026-143876](https://nvd.nist.gov/vuln/detail/CVE-2026-143876) | Medium | 6.3 | Insufficient Logging vulnerability in team-alembic ash_authentication allows an unauthenticated attacker to keep authen… |
| 2026-12-15 06:20:26 | [CVE-2026-144258](https://nvd.nist.gov/vuln/detail/CVE-2026-144258) | High | 7.2 | The WowAddons – Product Addons and Product Options With Custom Fields plugin for WordPress is vulnerable to Stored Cros… |
| 2026-12-15 06:20:26 | [CVE-2026-144713](https://nvd.nist.gov/vuln/detail/CVE-2026-144713) | High | 8.2 | In MIT krb5 (aka Kerberos 5) 1.8 through 1.22.x before 1.22.4, an attacker with control of a Kerberos realm connected t… |
| 2026-12-15 06:20:26 | [CVE-2026-144714](https://nvd.nist.gov/vuln/detail/CVE-2026-144714) | High | 8.6 | In MIT krb5 (aka Kerberos 5) before 1.22.4, an authenticated attacker can exhaust the memory resources of a KDC via a s… |
| 2026-12-15 06:20:26 | [CVE-2026-144716](https://nvd.nist.gov/vuln/detail/CVE-2026-144716) | Medium | 6.3 | In MIT krb5 (aka Kerberos 5) 1.7 through 1.22.x before 1.22.4, an attacker in possession of a two-component principal w… |
| 2026-12-15 06:20:26 | [CVE-2026-145150](https://nvd.nist.gov/vuln/detail/CVE-2026-145150) | Medium | 6.1 | The Realtyna Organic IDX plugin + WPL Real Estate plugin for WordPress is vulnerable to Reflected Cross-Site Scripting… |
| 2026-12-15 06:20:26 | [CVE-2026-145346](https://nvd.nist.gov/vuln/detail/CVE-2026-145346) | Medium | 5.4 | The Events Manager – Calendar, Bookings, Tickets, Appointments and more! plugin for WordPress is vulnerable to Stored C… |
| 2026-12-15 06:20:27 | [CVE-2026-146411](https://nvd.nist.gov/vuln/detail/CVE-2026-146411) | Medium | 5.9 | Incorrect Authorization vulnerability in ash-project ash allows an actor to read records that the read policies hide fr… |
| 2026-12-15 06:20:27 | [CVE-2026-146632](https://nvd.nist.gov/vuln/detail/CVE-2026-146632) | High | 7.1 | The WP All Export – User Export Add-On plugin for WordPress is vulnerable to Remote Code Execution in all versions up t… |
| 2026-12-15 06:20:27 | [CVE-2026-146736](https://nvd.nist.gov/vuln/detail/CVE-2026-146736) | High | 7.5 | The KiviCare – Clinic & Patient Management System (EHR) plugin for WordPress is vulnerable to generic SQL Injection via… |
| 2026-12-15 06:20:28 | [CVE-2026-146747](https://nvd.nist.gov/vuln/detail/CVE-2026-146747) | Medium | 5.9 | Incorrect Authorization vulnerability in ash-project ash allows an actor to update or destroy records that a runtime po… |
| 2026-12-15 06:20:28 | [CVE-2026-146940](https://nvd.nist.gov/vuln/detail/CVE-2026-146940) | Low | 2.1 | Incorrect Authorization vulnerability in ash-project ash allows an actor to run the around_transaction hooks of a read… |
| 2026-12-15 06:20:28 | [CVE-2026-147458](https://nvd.nist.gov/vuln/detail/CVE-2026-147458) | Medium | 6.0 | Incorrect Authorization vulnerability in phoenixframework phoenix_live_view allows a user who holds a token pair for a… |
| 2026-12-15 06:20:29 | [CVE-2026-147573](https://nvd.nist.gov/vuln/detail/CVE-2026-147573) | Medium | 6.4 | The Extensions for Leaflet Map plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'file' paramet… |
| 2026-12-15 06:20:29 | [CVE-2026-147764](https://nvd.nist.gov/vuln/detail/CVE-2026-147764) | Medium | 6.1 | The Smart Slider 3 plugin for WordPress is vulnerable to Reflected DOM-Based Cross-Site Scripting via the 'customize_ch… |
| 2026-12-15 06:20:29 | [CVE-2026-149191](https://nvd.nist.gov/vuln/detail/CVE-2026-149191) | Medium | 6.0 | Incorrect Authorization vulnerability in ash-project ash_graphql allows an authenticated GraphQL client to read fields… |
| 2026-12-15 06:20:29 | [CVE-2026-149518](https://nvd.nist.gov/vuln/detail/CVE-2026-149518) | High | 7.4 | Incorrect Authorization vulnerability in ash-project ash allows an actor to read, create, update and destroy records th… |
| 2026-12-15 06:20:30 | [CVE-2026-149544](https://nvd.nist.gov/vuln/detail/CVE-2026-149544) | High | 8.8 | The Master Addons for Elementor – Elementor Addons, Widgets, Mega Menu Builder, Popup Builder, Widget Builder & Templat… |
| 2026-12-15 06:20:30 | [CVE-2026-149550](https://nvd.nist.gov/vuln/detail/CVE-2026-149550) | Medium | 5.9 | The Classified Listing – AI-Powered Business Directory & Classified Ads plugin for WordPress is vulnerable to unauthori… |
| 2026-12-15 06:20:30 | [CVE-2026-149586](https://nvd.nist.gov/vuln/detail/CVE-2026-149586) | High | 7.5 | The Groundhogg — AI CRM, Newsletters, and Marketing Automation plugin for WordPress is vulnerable to Authentication Byp… |
| 2026-12-15 06:20:30 | [CVE-2026-149587](https://nvd.nist.gov/vuln/detail/CVE-2026-149587) | High | 7.5 | The PixelYourSite – Your smart PIXEL (TAG) & API Manager plugin for WordPress is vulnerable to unauthorized modificatio… |
| 2026-12-15 06:20:30 | [CVE-2026-149591](https://nvd.nist.gov/vuln/detail/CVE-2026-149591) | Medium | 6.4 | The Master Addons for Elementor – Elementor Addons, Widgets, Mega Menu Builder, Popup Builder, Widget Builder & Templat… |
| 2026-12-15 06:20:30 | [CVE-2026-149698](https://nvd.nist.gov/vuln/detail/CVE-2026-149698) | High | 8.8 | The Post Type Transfer plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including,… |
| 2026-12-15 06:20:31 | [CVE-2026-149745](https://nvd.nist.gov/vuln/detail/CVE-2026-149745) | Medium | 4.4 | The Easy Optimizer – Speed, Cache & Core Web Vitals for PageSpeed (Unused CSS, Delay JS) plugin for WordPress is vulner… |
| 2026-12-15 06:20:31 | [CVE-2026-149755](https://nvd.nist.gov/vuln/detail/CVE-2026-149755) | Medium | 5.9 | Incorrect Authorization vulnerability in ash-project ash allows an actor to read, through a calculation marked authoriz… |
| 2026-12-15 06:20:31 | [CVE-2026-149760](https://nvd.nist.gov/vuln/detail/CVE-2026-149760) | Medium | 6.4 | The WP Travel Engine – Elementor Widgets \| Create Travel Booking Website Using WordPress and Elementor plugin for WordP… |
| 2026-12-15 06:20:31 | [CVE-2026-149807](https://nvd.nist.gov/vuln/detail/CVE-2026-149807) | Medium | 6.4 | The Post Export Import with Media plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'post_title… |
| 2026-12-15 06:20:31 | [CVE-2026-149888](https://nvd.nist.gov/vuln/detail/CVE-2026-149888) | Medium | 6.5 | The Groundhogg — AI CRM, Newsletters, and Marketing Automation plugin for WordPress is vulnerable to Missing Authorizat… |
| 2026-12-15 06:20:32 | [CVE-2026-150448](https://nvd.nist.gov/vuln/detail/CVE-2026-150448) | Medium | 4.3 | The Appointment Hour Booking – Booking Calendar plugin for WordPress is vulnerable to authorization bypass in all versi… |
| 2026-12-15 06:20:32 | [CVE-2026-150449](https://nvd.nist.gov/vuln/detail/CVE-2026-150449) | High | 8.1 | The Location Weather plugin for WordPress is vulnerable to Missing Authorization in versions up to, and including, 3.1.… |
| 2026-12-15 06:20:32 | [CVE-2026-150450](https://nvd.nist.gov/vuln/detail/CVE-2026-150450) | Medium | 4.3 | The Appointment Hour Booking – Booking Calendar plugin for WordPress is vulnerable to authorization bypass in all versi… |
| 2026-12-15 06:20:33 | [CVE-2026-151471](https://nvd.nist.gov/vuln/detail/CVE-2026-151471) | Low | 2.1 | A vulnerability was found in oretnom23 php-travel-agency-system up to 4e28b8f84d72420373dd15c3ae32900beb7e0635. This vu… |
| 2026-12-15 06:20:33 | [CVE-2026-151472](https://nvd.nist.gov/vuln/detail/CVE-2026-151472) | Low | 2.1 | A vulnerability was determined in oretnom23 php-travel-agency-system up to 4e28b8f84d72420373dd15c3ae32900beb7e0635. Th… |
| 2026-12-15 06:20:33 | [CVE-2026-151473](https://nvd.nist.gov/vuln/detail/CVE-2026-151473) | Low | 2.1 | A vulnerability was identified in oretnom23 php-travel-agency-system up to 4e28b8f84d72420373dd15c3ae32900beb7e0635. Im… |
| 2026-12-15 06:20:33 | [CVE-2026-151536](https://nvd.nist.gov/vuln/detail/CVE-2026-151536) | Medium | 5.5 | A flaw has been found in vraj404 Criminal-Management-System up to 2808d057e7ddc5295519a487365b0cacfd0ba8c4. This issue… |
| 2026-12-15 06:20:34 | [CVE-2026-151537](https://nvd.nist.gov/vuln/detail/CVE-2026-151537) | Low | 2.1 | A vulnerability has been found in vraj404 Criminal-Management-System up to 2808d057e7ddc5295519a487365b0cacfd0ba8c4. Im… |
| 2026-12-15 06:20:34 | [CVE-2026-151538](https://nvd.nist.gov/vuln/detail/CVE-2026-151538) | Low | 2.1 | A vulnerability was found in CodeIgniter up to 4.7.6. The affected element is the function img/script_tag of the file s… |
| 2026-12-15 06:20:34 | [CVE-2026-151539](https://nvd.nist.gov/vuln/detail/CVE-2026-151539) | Low | 2.1 | A vulnerability was determined in CodeIgniter up to 4.7.6. The impacted element is the function form_open of the file s… |
| 2026-12-15 06:20:34 | [CVE-2026-151540](https://nvd.nist.gov/vuln/detail/CVE-2026-151540) | High | 7.7 | A vulnerability was identified in D-Link R15 1.22.01. This affects an unknown function of the file /bin/httpd of the co… |
| 2026-12-15 06:20:35 | [CVE-2026-151542](https://nvd.nist.gov/vuln/detail/CVE-2026-151542) | Low | 2.1 | A security flaw has been discovered in FlowiseAI Flowise up to 3.1.4. This impacts the function OrganizationService.upd… |
| 2026-12-15 06:20:35 | [CVE-2026-151557](https://nvd.nist.gov/vuln/detail/CVE-2026-151557) | Medium | 5.5 | A vulnerability was detected in AllskyTeam Allsky up to 2026.10.01_01. Affected by this issue is the function DisplayAl… |
| 2026-12-15 06:20:35 | [CVE-2026-151558](https://nvd.nist.gov/vuln/detail/CVE-2026-151558) | Medium | 5.5 | A flaw has been found in AllskyTeam Allsky up to 2026.10.01_01. This affects the function initialize_variables of the f… |
| 2026-12-15 06:20:36 | [CVE-2026-151559](https://nvd.nist.gov/vuln/detail/CVE-2026-151559) | Medium | 5.5 | A vulnerability has been found in AllskyTeam Allsky up to 2026.10.01_01. This vulnerability affects the function quoteI… |
| 2026-12-15 06:20:36 | [CVE-2026-151668](https://nvd.nist.gov/vuln/detail/CVE-2026-151668) | Critical | 9.3 | XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be ins… |
| 2026-12-15 06:20:37 | [CVE-2026-16803](https://nvd.nist.gov/vuln/detail/CVE-2026-16803) | Medium | 6.4 | The Custom Twitter Feeds – A Tweets Widget or X Feed Widget plugin for WordPress is vulnerable to Stored Cross-Site Scr… |
| 2026-12-15 06:20:37 | [CVE-2026-17174](https://nvd.nist.gov/vuln/detail/CVE-2026-17174) | Medium | 6.4 | The Smash Balloon Social Post Feed – Simple Social Feeds for WordPress plugin for WordPress is vulnerable to Stored Cro… |
| 2026-12-15 06:20:37 | [CVE-2026-35384](https://nvd.nist.gov/vuln/detail/CVE-2026-35384) | Medium | 6.9 | In devpoll in illumos illumos-gate before 0de9a40, poll(4D) mishandles numfds. This affects versions starting from a5eb… |
| 2026-12-15 06:20:37 | [CVE-2026-71199](https://nvd.nist.gov/vuln/detail/CVE-2026-71199) | Medium | 5.3 | MIT krb5 (aka Kerberos 5) 1.14 through 1.22.x before 1.22.3 is vulnerable to an authentication indicator bypass due to… |
| 2026-12-15 06:20:38 | [CVE-2026-71200](https://nvd.nist.gov/vuln/detail/CVE-2026-71200) | Medium | 6.3 | MIT krb5 (aka Kerberos 5) 1.10 through 1.22.x before 1.22.3 is vulnerable to a KDC denial of service attack (via NULL p… |
| 2026-12-15 06:20:38 | [CVE-2026-77796](https://nvd.nist.gov/vuln/detail/CVE-2026-77796) | Medium | 6.5 | The Cornerstone Site Builder by Themeco for WordPress is vulnerable to Directory Traversal in all versions up to, and i… |
| 2026-12-15 06:20:38 | [CVE-2026-83529](https://nvd.nist.gov/vuln/detail/CVE-2026-83529) | Critical | 9.8 | The Front End Users plugin for WordPress is vulnerable to privilege escalation via account takeover in all versions up… |
| 2026-12-15 07:17:49 | [CVE-2025-12179](https://nvd.nist.gov/vuln/detail/CVE-2025-12179) | High | 8.1 | The Roneous - Creative Multi-Purpose WordPress Theme theme for WordPress is vulnerable to Local File Inclusion in all v… |
| 2026-12-15 07:17:50 | [CVE-2026-118058](https://nvd.nist.gov/vuln/detail/CVE-2026-118058) | High | 7.2 | The Testimonial – Testimonial Slider and Showcase Plugin plugin for WordPress is vulnerable to Stored DOM-Based Cross-S… |
| 2026-12-15 07:17:51 | [CVE-2026-120523](https://nvd.nist.gov/vuln/detail/CVE-2026-120523) | Critical | 9.8 | The UserPro - Community and User Profile WordPress Plugin plugin for WordPress is vulnerable to Privilege Escalation in… |
| 2026-12-15 07:17:51 | [CVE-2026-125002](https://nvd.nist.gov/vuln/detail/CVE-2026-125002) | High | 7.2 | The Simply Static – The Static Site Generator plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the… |
| 2026-12-15 07:17:51 | [CVE-2026-128787](https://nvd.nist.gov/vuln/detail/CVE-2026-128787) | Critical | 9.3 | Authentication Bypass Using an Alternate Path or Channel vulnerability in Mitsubishi Electric GX Works3 allows a local… |
| 2026-12-15 07:17:51 | [CVE-2026-131689](https://nvd.nist.gov/vuln/detail/CVE-2026-131689) | Medium | 5.4 | The WP Fastest Cache – WordPress Cache Plugin plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the… |
| 2026-12-15 07:17:52 | [CVE-2026-135662](https://nvd.nist.gov/vuln/detail/CVE-2026-135662) | High | 7.2 | The wpuntexturize plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all… |
| 2026-12-15 07:17:52 | [CVE-2026-136491](https://nvd.nist.gov/vuln/detail/CVE-2026-136491) | Medium | 5.4 | The SyntaxHighlighter Evolved plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' param… |
| 2026-12-15 07:17:52 | [CVE-2026-136532](https://nvd.nist.gov/vuln/detail/CVE-2026-136532) | High | 7.2 | The Checkout Field Manager (Checkout Manager) for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site S… |
| 2026-12-15 07:17:52 | [CVE-2026-137121](https://nvd.nist.gov/vuln/detail/CVE-2026-137121) | High | 7.2 | The Testimonial – Testimonial Slider and Showcase Plugin plugin for WordPress is vulnerable to Stored Cross-Site Script… |
| 2026-12-15 07:17:53 | [CVE-2026-137267](https://nvd.nist.gov/vuln/detail/CVE-2026-137267) | Low | 3.7 | The WP Fastest Cache – WordPress Cache Plugin plugin for WordPress is vulnerable to Sensitive Information Exposure in a… |
| 2026-12-15 07:17:53 | [CVE-2026-142461](https://nvd.nist.gov/vuln/detail/CVE-2026-142461) | High | 7.5 | The Sunshine Photo Cart – Client Photo Gallery & Photo Proofing for Photographers plugin for WordPress is vulnerable to… |
| 2026-12-15 07:17:54 | [CVE-2026-147713](https://nvd.nist.gov/vuln/detail/CVE-2026-147713) | Medium | 5.4 | The Accept Stripe Payments plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'asp_item_url' par… |
| 2026-12-15 07:17:54 | [CVE-2026-151564](https://nvd.nist.gov/vuln/detail/CVE-2026-151564) | Medium | 6.9 | A vulnerability was identified in Tencent RapidJSON 1.1.0. The affected element is the function GenericSchemaValidator:… |
| 2026-12-15 07:17:55 | [CVE-2026-151565](https://nvd.nist.gov/vuln/detail/CVE-2026-151565) | Medium | 4.8 | A security flaw has been discovered in Biosig libbiosig up to 4.0.2. The impacted element is the function sopen_medilog… |
| 2026-12-15 07:17:56 | [CVE-2026-151566](https://nvd.nist.gov/vuln/detail/CVE-2026-151566) | Low | 2.1 | A weakness has been identified in e-m-b-a emba up to 2.0.5-ice-edt. This affects the function radare_decompilation of t… |
| 2026-12-15 07:17:56 | [CVE-2026-151567](https://nvd.nist.gov/vuln/detail/CVE-2026-151567) | Medium | 6.9 | A vulnerability was detected in Linksys E2500 2.0.00.001/3.0.02. Affected is an unknown function of the component httpd… |
| 2026-12-15 07:17:57 | [CVE-2026-152115](https://nvd.nist.gov/vuln/detail/CVE-2026-152115) | High | 8.7 | XWiki Pro Macros is a set of macros for XWiki. Pro Macros is not bundled with XWiki Standard by default and must be ins… |
| 2026-12-15 07:17:57 | [CVE-2026-152117](https://nvd.nist.gov/vuln/detail/CVE-2026-152117) | High | 7.5 | In the Zephyr TCP stack, tcp_queue_recv_data() trims overlapping data from the out-of-order reassembly queue using an o… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
