# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-08 11:22 UTC

New CVEs published between 2026-12-08 10:18 UTC and 2026-12-08 11:22 UTC.

[Full CSV](data/new-cves-2026-12-08T11-22-13-707561Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-08 11:17:32 | [CVE-2026-113473](https://nvd.nist.gov/vuln/detail/CVE-2026-113473) | Critical | 9.3 | An SQL injection in the session-token validation of the websocket control back ends allows an unauthenticated remote at… |
| 2026-12-08 11:17:32 | [CVE-2026-113474](https://nvd.nist.gov/vuln/detail/CVE-2026-113474) | Medium | 5.3 | The API uses an unsalted MD5 hash of the user's password as authentication credential instead of the password itself. A… |
| 2026-12-08 11:17:33 | [CVE-2026-113475](https://nvd.nist.gov/vuln/detail/CVE-2026-113475) | Medium | 5.3 | The API transmits the authentication credential in the query string of HTTP GET requests, which is recorded in the web… |
| 2026-12-08 11:17:33 | [CVE-2026-113476](https://nvd.nist.gov/vuln/detail/CVE-2026-113476) | Critical | 9.1 | The API accepts unencrypted HTTP connections and does not enforce HTTPS by default. An unauthenticated remote attacker… |
| 2026-12-08 11:17:33 | [CVE-2026-113477](https://nvd.nist.gov/vuln/detail/CVE-2026-113477) | High | 8.7 | The device database stores user passwords in a recoverable format encrypted with AES-128-ECB in addition to an unsalted… |
| 2026-12-08 11:17:33 | [CVE-2026-113478](https://nvd.nist.gov/vuln/detail/CVE-2026-113478) | Medium | 6.3 | The API generates authentication TAN values with mt_rand(), a non-cryptographic pseudo-random number generator, with a… |
| 2026-12-08 11:17:33 | [CVE-2026-113479](https://nvd.nist.gov/vuln/detail/CVE-2026-113479) | Critical | 9.2 | The API compares an authentication hash using the loose equality operator instead of a strict, constant-time comparison… |
| 2026-12-08 11:17:35 | [CVE-2026-133166](https://nvd.nist.gov/vuln/detail/CVE-2026-133166) | Medium | 6.1 | A flaw was found in mod_auth_mellon. An unauthenticated remote attacker can exploit an open redirect vulnerability to r… |
| 2026-12-08 11:17:35 | [CVE-2026-133354](https://nvd.nist.gov/vuln/detail/CVE-2026-133354) | Critical | 9.9 | A privilege escalation flaw was found in OpenShift Operator Lifecycle Manager (OLMv0). When a ClusterServiceVersion lis… |
| 2026-12-08 11:17:35 | [CVE-2026-144689](https://nvd.nist.gov/vuln/detail/CVE-2026-144689) | High | 7.5 | A heap-based buffer overflow exists in the DSA signature verification of RNP when it is built with the OpenSSL backend… |
| 2026-12-08 11:17:36 | [CVE-2026-144690](https://nvd.nist.gov/vuln/detail/CVE-2026-144690) | High | 7.5 | When RNP decrypts a message whose session key is encrypted to a public key (a version 3 PKESK packet) and whose data us… |
| 2026-12-08 11:17:36 | [CVE-2026-144691](https://nvd.nist.gov/vuln/detail/CVE-2026-144691) | Medium | 5.3 | RNP derives the validity of a key, of its user IDs and of its subkeys from the signatures stored on the key (`src/lib/k… |
| 2026-12-08 11:17:36 | [CVE-2026-144692](https://nvd.nist.gov/vuln/detail/CVE-2026-144692) | Medium | 5.3 | In `encrypted_try_key()` in `src/librepgp/stream-parse.cpp`, RNP uses the session key decrypted from a Public-Key Encry… |
| 2026-12-08 11:17:36 | [CVE-2026-144693](https://nvd.nist.gov/vuln/detail/CVE-2026-144693) | Medium | 5.3 | In development versions of RNP after 0.18.1, `encrypted_src_read_aead_part()` in `src/librepgp/stream-parse.cpp` sizes… |
| 2026-12-08 11:17:36 | [CVE-2026-144694](https://nvd.nist.gov/vuln/detail/CVE-2026-144694) | Medium | 5.3 | The OpenPGP signature parser of RNP does not limit the nesting depth of EmbeddedSignature subpackets (subpacket type 32… |
| 2026-12-08 11:17:37 | [CVE-2026-144695](https://nvd.nist.gov/vuln/detail/CVE-2026-144695) | Low | 2.5 | RNP frees heap buffers that hold cleartext secret key material without wiping them. The packet body type `pgp_packet_bo… |
| 2026-12-08 11:17:37 | [CVE-2026-144696](https://nvd.nist.gov/vuln/detail/CVE-2026-144696) | Low | 2.5 | Three further paths in RNP free heap buffers that hold cleartext secret key material without wiping them, besides the o… |
| 2026-12-08 11:17:37 | [CVE-2026-144697](https://nvd.nist.gov/vuln/detail/CVE-2026-144697) | High | 7.5 | The streaming decompressor `compressed_src_read()` in `src/librepgp/stream-parse.cpp` inflates Compressed Data packets… |
| 2026-12-08 11:17:37 | [CVE-2026-144698](https://nvd.nist.gov/vuln/detail/CVE-2026-144698) | Medium | 5.3 | The function `base64_read_padding()` in `src/librepgp/stream-armor.cpp` skips the whitespace that follows the Base64 pa… |
| 2026-12-08 11:17:37 | [CVE-2026-144702](https://nvd.nist.gov/vuln/detail/CVE-2026-144702) | Medium | 5.3 | RNP decides whether the binding signature of a subkey must carry a primary-key binding (back-)signature by reading the… |
| 2026-12-08 11:17:38 | [CVE-2026-144704](https://nvd.nist.gov/vuln/detail/CVE-2026-144704) | Low | 3.7 | The function `rnp::parse_photo_attribute()` in `src/lib/userid.cpp` walks the subpackets of a User Attribute and bounds… |
| 2026-12-08 11:17:38 | [CVE-2026-144705](https://nvd.nist.gov/vuln/detail/CVE-2026-144705) | Low | 3.7 | The function `signature_validate()` in `src/lib/crypto/signatures.cpp` checks the result of parsing the signature mater… |
| 2026-12-08 11:17:38 | [CVE-2026-144706](https://nvd.nist.gov/vuln/detail/CVE-2026-144706) | Medium | 5.3 | When RNP processes the body of a cleartext signed message, `cleartext_process_line()` in `src/librepgp/stream-parse.cpp… |
| 2026-12-08 11:17:38 | [CVE-2026-145535](https://nvd.nist.gov/vuln/detail/CVE-2026-145535) | Medium | 5.3 | A heap-based buffer overflow exists in the ElGamal encryption of RNP when it is built with the OpenSSL backend. The fun… |
| 2026-12-08 11:17:38 | [CVE-2026-146401](https://nvd.nist.gov/vuln/detail/CVE-2026-146401) | Medium | 5.3 | In `pgp::ecdh::unpad_pkcs7()` (`src/lib/crypto/ecdh_utils.cpp`), RNP takes the PKCS#7 padding length from the last octe… |
| 2026-12-08 11:17:38 | [CVE-2026-144703](https://nvd.nist.gov/vuln/detail/CVE-2026-144703) | Low | 2.5 | The OpenSSL backend of RNP releases buffers that hold secret key material to the heap without clearing them: decrypted… |
| 2026-12-08 11:17:39 | [CVE-2026-146938](https://nvd.nist.gov/vuln/detail/CVE-2026-146938) | Medium | 6.5 | A missing authorization check was found in Katello when publishing a content view with environment_ids. That publish pa… |
| 2026-12-08 11:17:39 | [CVE-2026-147156](https://nvd.nist.gov/vuln/detail/CVE-2026-147156) | High | 8.7 | XWiki Platform is a generic wiki platform. Impact It's possible for anyone, including guest users, to access users' pas… |
| 2026-12-08 11:17:39 | [CVE-2026-147168](https://nvd.nist.gov/vuln/detail/CVE-2026-147168) | Medium | 5.3 | MISP contains an authorization bypass in the handling of galaxy cluster relations that allows an authenticated user wit… |
| 2026-12-08 11:17:39 | [CVE-2026-147170](https://nvd.nist.gov/vuln/detail/CVE-2026-147170) | Critical | 9.4 | MISP decodes JSON request bodies using the simdjson PHP extension whenever a simdjson decoder function is present. The… |
| 2026-12-08 11:17:39 | [CVE-2026-67167](https://nvd.nist.gov/vuln/detail/CVE-2026-67167) | Medium | 5.3 | HCL BigFix UI is affected by a security misconfiguration vulnerability where the config.json file of the frontend appli… |
| 2026-12-08 11:17:39 | [CVE-2026-146573](https://nvd.nist.gov/vuln/detail/CVE-2026-146573) | Medium | 6.2 | In Eclipse BaSyx AAS Web UI versions from v2-250305 up to but excluding v2-261208, the Download File action can open an… |
| 2026-12-08 11:17:41 | [CVE-2026-86558](https://nvd.nist.gov/vuln/detail/CVE-2026-86558) | Critical | 9.0 | ZTE SCP1.0 contains an improper interface access control vulnerability, which may result in device token leakage and le… |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
