# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-28 21:21 UTC

New CVEs published between 2026-12-28 20:18 UTC and 2026-12-28 21:21 UTC.

[Full CSV](data/new-cves-2026-12-28T21-21-23-428107Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-28 20:19:07 | [CVE-2026-120020](https://nvd.nist.gov/vuln/detail/CVE-2026-120020) | Medium | 5.9 | zsock_recv_stream_timed() in subsys/net/lib/sockets/sockets_inet.c mishandles a stream recv()/recvmsg() that uses MSG_W… |
| 2026-12-28 20:19:07 | [CVE-2026-120021](https://nvd.nist.gov/vuln/detail/CVE-2026-120021) | Low | 2.5 | The Zephyr shell provides an obscured input mode (shell_obscure_set(), CONFIG_SHELL_START_OBSCURED) intended for login… |
| 2026-12-28 20:19:07 | [CVE-2026-120022](https://nvd.nist.gov/vuln/detail/CVE-2026-120022) | Low | 3.6 | With CONFIG_XTENSA_LAZY_HIFI_SHARING enabled, the Xtensa architecture port relies on clearing the HiFi (AudioEngineLX)… |
| 2026-12-28 20:19:08 | [CVE-2026-120023](https://nvd.nist.gov/vuln/detail/CVE-2026-120023) | Medium | 5.3 | The Bluetooth H:4 UART HCI transport (drivers/bluetooth/hci/h4.c) did not keep rx_thread() and the UART interrupt handl… |
| 2026-12-28 20:19:08 | [CVE-2026-120024](https://nvd.nist.gov/vuln/detail/CVE-2026-120024) | Low | 3.7 | net_calc_chksum_ipv4() in subsys/net/ip/utils.c computed the IPv4 header checksum with a flat calc_chksum() over pkt->b… |
| 2026-12-28 20:19:08 | [CVE-2026-120025](https://nvd.nist.gov/vuln/detail/CVE-2026-120025) | Medium | 5.3 | In the Bluetooth Classic L2CAP signaling code (subsys/bluetooth/host/classic/l2cap_br.c), bt_l2cap_br_echo_req() used t… |
| 2026-12-28 20:19:08 | [CVE-2026-120026](https://nvd.nist.gov/vuln/detail/CVE-2026-120026) | Medium | 5.0 | The Zephyr DHCPv4 client applies the options in a received reply before checking whether the client's current state acc… |
| 2026-12-28 20:19:08 | [CVE-2026-120027](https://nvd.nist.gov/vuln/detail/CVE-2026-120027) | Medium | 4.8 | The H:4 UART HCI transport driver (drivers/bluetooth/hci/h4.c) writes past the end of a receive buffer when an incoming… |
| 2026-12-28 20:19:09 | [CVE-2026-120028](https://nvd.nist.gov/vuln/detail/CVE-2026-120028) | High | 7.0 | The eSPI syscall verification handlers in drivers/espi/espi_handlers.c copied the caller's packet structure into a kern… |
| 2026-12-28 20:19:09 | [CVE-2026-120029](https://nvd.nist.gov/vuln/detail/CVE-2026-120029) | High | 8.8 | The k_pipe_init() system call verifier z_vrfy_k_pipe_init() in kernel/pipe.c checks only that the calling thread can wr… |
| 2026-12-28 20:19:09 | [CVE-2026-120030](https://nvd.nist.gov/vuln/detail/CVE-2026-120030) | High | 7.8 | On arm64, private_map() in arch/arm64/core/mmu.c builds a memory domain's private mapping for a memory partition (arch_… |
| 2026-12-28 20:19:09 | [CVE-2026-120031](https://nvd.nist.gov/vuln/detail/CVE-2026-120031) | Medium | 4.8 | The NXP MCUX USB device controller drivers (drivers/usb/udc/udc_mcux_ehci.c and drivers/usb/udc/udc_mcux_ip3511.c) link… |
| 2026-12-28 20:19:15 | [CVE-2026-155834](https://nvd.nist.gov/vuln/detail/CVE-2026-155834) | Medium | 5.3 | Rsync 3.1.0 before 3.2.9 and 3.3.0 before 3.5.3 contain an authorization bypass vulnerability in the daemon's auth user… |
| 2026-12-28 20:19:15 | [CVE-2026-155835](https://nvd.nist.gov/vuln/detail/CVE-2026-155835) | Medium | 5.3 | Rsync 3.1.0 before 3.2.9 and 3.3.0 before 3.5.3 contain an incorrect authorization vulnerability in the daemon's auth u… |
| 2026-12-28 20:19:29 | [CVE-2026-160357](https://nvd.nist.gov/vuln/detail/CVE-2026-160357) | Critical | 9.3 | The issue involves the HCP metadata query (MQE Search) interface. The vulnerability results from the combined exploitat… |
| 2026-12-28 20:19:42 | [CVE-2026-160782](https://nvd.nist.gov/vuln/detail/CVE-2026-160782) | High | 8.2 | NXDNGateway prior to commit 8923086, including 1.0, contains an integer underflow vulnerability in CKenwoodNetwork::rea… |
| 2026-12-28 20:19:42 | [CVE-2026-160783](https://nvd.nist.gov/vuln/detail/CVE-2026-160783) | Medium | 6.0 | NXDNGateway prior to commit 8923086, including 1.0, contains a heap-based buffer overflow vulnerability in CGPSHandler:… |
| 2026-12-28 20:19:42 | [CVE-2026-160784](https://nvd.nist.gov/vuln/detail/CVE-2026-160784) | Medium | 6.0 | NXDNGateway prior to commit 8923086, including 1.0, contains a stack-based buffer overflow vulnerability in CGPSHandler… |
| 2026-12-28 20:19:42 | [CVE-2026-160785](https://nvd.nist.gov/vuln/detail/CVE-2026-160785) | High | 8.7 | DStarRepeater prior to commit 0a6760d contains an infinite loop vulnerability in the repeater threads' network frame pr… |
| 2026-12-28 20:19:46 | [CVE-2026-161218](https://nvd.nist.gov/vuln/detail/CVE-2026-161218) | Low | 3.1 | sh in OpenSSH before 10.7 proceeds unsafely in certain StrictHostKeyChecking=no scenarios such as -O proxy. |
| 2026-12-28 20:19:46 | [CVE-2026-161229](https://nvd.nist.gov/vuln/detail/CVE-2026-161229) | Low | 2.6 | ssh in OpenSSH before 10.7, in certain ambiguous configurations, can encounter a ControlPath multiplexing collision bec… |
| 2026-12-28 20:19:46 | [CVE-2026-161230](https://nvd.nist.gov/vuln/detail/CVE-2026-161230) | Low | 3.1 | sshd in OpenSSH before 10.7 allows forwarding permissions to persist after a failed dynamic remote forward (with -R). |
| 2026-12-28 20:19:46 | [CVE-2026-161231](https://nvd.nist.gov/vuln/detail/CVE-2026-161231) | Low | 3.1 | AddKeysToAgent in ssh in OpenSSH before 10.7 can overwrite key data for a constrained key that is already in an agent. |
| 2026-12-28 20:19:46 | [CVE-2026-161234](https://nvd.nist.gov/vuln/detail/CVE-2026-161234) | Medium | 4.2 | xauth in ssh in OpenSSH before 10.7 can sometimes exhibit fail-open behavior because ForwardX11Timeout=0 is mishandled. |
| 2026-12-28 20:19:47 | [CVE-2026-161235](https://nvd.nist.gov/vuln/detail/CVE-2026-161235) | Low | 3.1 | sshd in OpenSSH before 10.7 allows use of unexpected hostname case to evade a CNAME pattern that should have denied a h… |
| 2026-12-28 20:19:47 | [CVE-2026-161236](https://nvd.nist.gov/vuln/detail/CVE-2026-161236) | Low | 3.7 | OpenSSH before 10.7 can insert unexpected characters, for example newlines, into certain string data such as log entrie… |
| 2026-12-28 20:19:47 | [CVE-2026-161238](https://nvd.nist.gov/vuln/detail/CVE-2026-161238) | Low | 3.1 | scp in OpenSSH before 10.7 mishandles ~user expansion and related escaping. |
| 2026-12-28 20:19:47 | [CVE-2026-161239](https://nvd.nist.gov/vuln/detail/CVE-2026-161239) | Low | 3.1 | scp in OpenSSH before 10.7, when -O is used, sometimes does not keep protocol control records intact in the case of a n… |
| 2026-12-28 20:19:47 | [CVE-2026-161240](https://nvd.nist.gov/vuln/detail/CVE-2026-161240) | Low | 3.1 | scp in OpenSSH before 10.7 mishandles recursive filename filtering at the top level. |
| 2026-12-28 20:19:48 | [CVE-2026-161241](https://nvd.nist.gov/vuln/detail/CVE-2026-161241) | Low | 3.7 | scp in OpenSSH before 10.7 on the Cygwin platform mishandles a backslash character in a received filename. |
| 2026-12-28 20:19:48 | [CVE-2026-161242](https://nvd.nist.gov/vuln/detail/CVE-2026-161242) | Medium | 6.0 | makeargv in sftp in OpenSSH before 10.7, when tab completion is used, has a stack-based buffer overflow. |
| 2026-12-28 20:19:48 | [CVE-2026-161243](https://nvd.nist.gov/vuln/detail/CVE-2026-161243) | Low | 3.1 | sftp in OpenSSH before 10.7 omits escaping of certain characters such as { and } in the globbing and tab-completion imp… |
| 2026-12-28 20:19:48 | [CVE-2026-161244](https://nvd.nist.gov/vuln/detail/CVE-2026-161244) | Low | 3.7 | In sftp in OpenSSH before 10.7, process_get is passed the server-expanded pathname instead of the client filename. |
| 2026-12-28 21:18:07 | [CVE-2026-110271](https://nvd.nist.gov/vuln/detail/CVE-2026-110271) |  |  | Mojo::Server::Daemon versions before 9.51 for Perl do not emit the finish event of WebSockets when data is sent togethe… |
| 2026-12-28 21:18:07 | [CVE-2026-110274](https://nvd.nist.gov/vuln/detail/CVE-2026-110274) |  |  | Mojolicious::Static versions before 9.51 for Perl send more data than the declared Content-Length for range requests th… |
| 2026-12-28 21:18:07 | [CVE-2026-110276](https://nvd.nist.gov/vuln/detail/CVE-2026-110276) |  |  | Mojo::DOM versions before 9.51 for Perl write the content of style and script elements unescaped where browsers read it… |
| 2026-12-28 21:18:07 | [CVE-2026-110277](https://nvd.nist.gov/vuln/detail/CVE-2026-110277) |  |  | Mojo::DOM versions before 9.51 for Perl do not end CDATA sections, processing instructions and DOCTYPE declarations whe… |
| 2026-12-28 21:18:07 | [CVE-2026-136273](https://nvd.nist.gov/vuln/detail/CVE-2026-136273) |  |  | Mojo::UserAgent versions before 9.54 for Perl accept truncated responses as complete when the connection is closed earl… |
| 2026-12-28 21:18:07 | [CVE-2026-146559](https://nvd.nist.gov/vuln/detail/CVE-2026-146559) |  |  | Mojo::DOM versions from 9.51 before 9.55 for Perl allow CPU exhaustion via script, style, title and textarea elements i… |
| 2026-12-28 21:18:07 | [CVE-2026-146560](https://nvd.nist.gov/vuln/detail/CVE-2026-146560) |  |  | Mojo::DOM versions before 9.55 for Perl allow CPU exhaustion via deeply nested block elements. Mojo::DOM is an HTML and… |
| 2026-12-28 21:18:08 | [CVE-2026-146562](https://nvd.nist.gov/vuln/detail/CVE-2026-146562) |  |  | Mojo::Content::MultiPart versions before 9.55 for Perl allow memory exhaustion via multipart bodies with many small par… |
| 2026-12-28 21:18:08 | [CVE-2026-146563](https://nvd.nist.gov/vuln/detail/CVE-2026-146563) |  |  | Mojo::DOM versions before 9.55 for Perl allow CPU exhaustion via large documents matched against :nth-child, :has and s… |
| 2026-12-28 21:18:08 | [CVE-2026-146564](https://nvd.nist.gov/vuln/detail/CVE-2026-146564) |  |  | Mojo::DOM versions before 9.55 for Perl allow CPU exhaustion via list items and table cells in deeply nested HTML. Mojo… |
| 2026-12-28 21:18:18 | [CVE-2026-160284](https://nvd.nist.gov/vuln/detail/CVE-2026-160284) |  |  | Mojo::DOM versions before 9.53 for Perl allow CPU exhaustion via HTML with many unterminated comments or processing ins… |
| 2026-12-28 21:18:18 | [CVE-2026-160285](https://nvd.nist.gov/vuln/detail/CVE-2026-160285) |  |  | Mojo::DOM versions from 4.90 before 9.50 for Perl do not escape the content of title and textarea elements, allowing cr… |
| 2026-12-28 21:18:20 | [CVE-2026-160786](https://nvd.nist.gov/vuln/detail/CVE-2026-160786) | Medium | 6.3 | Typebot versions 2.26.0 prior to 3.21.0 contain a filter injection vulnerability in the NocoDB block's Search Records a… |
| 2026-12-28 21:18:27 | [CVE-2026-161203](https://nvd.nist.gov/vuln/detail/CVE-2026-161203) | High | 7.5 | ArangoDB is a native multi-model database for documents, graphs, and key-values. Prior to 3.12.12, the HTTP/2 request p… |
| 2026-12-28 21:18:30 | [CVE-2026-161245](https://nvd.nist.gov/vuln/detail/CVE-2026-161245) | Low | 3.1 | In OpenSSH before 10.7, scp and sftp allow the server to specify whether a directory-only path shall be treated as a di… |
| 2026-12-28 21:18:30 | [CVE-2026-161246](https://nvd.nist.gov/vuln/detail/CVE-2026-161246) | Low | 2.2 | In OpenSSH before 10.7, scp and sftp can use weak directory permissions for a recursive download, upload, or crossload. |
| 2026-12-28 21:18:30 | [CVE-2026-161247](https://nvd.nist.gov/vuln/detail/CVE-2026-161247) | Medium | 4.2 | In OpenSSH before 10.7, a recursive upload (with scp or sftp) can experience a race condition in which "stat" file meta… |
| 2026-12-28 21:18:31 | [CVE-2026-161248](https://nvd.nist.gov/vuln/detail/CVE-2026-161248) | Medium | 6.5 | In OpenSSH before 10.7, scp and sftp, when -p is used, can produce world-writable files (mode 0666) if a server respons… |
| 2026-12-28 21:18:31 | [CVE-2026-161249](https://nvd.nist.gov/vuln/detail/CVE-2026-161249) | Low | 2.2 | ssh-agent in OpenSSH before 10.7 can lose destination constraints when a second PKCS#11 provider with an identical key… |
| 2026-12-28 21:18:31 | [CVE-2026-161250](https://nvd.nist.gov/vuln/detail/CVE-2026-161250) | Medium | 4.2 | ssh-agent in OpenSSH before 10.7 incorrectly allows destination constraints to remain intact after a failed session-bin… |
| 2026-12-28 21:18:31 | [CVE-2026-161251](https://nvd.nist.gov/vuln/detail/CVE-2026-161251) | Low | 3.6 | ssh-agent in OpenSSH before 10.7 does not have a check, before each request, for whether a key has expired or has been… |
| 2026-12-28 21:18:31 | [CVE-2026-161252](https://nvd.nist.gov/vuln/detail/CVE-2026-161252) | Low | 3.7 | ssh-add in OpenSSH before 10.7 fails to consider revocation during loading of known_hosts entries for the destination c… |
| 2026-12-28 21:18:31 | [CVE-2026-161253](https://nvd.nist.gov/vuln/detail/CVE-2026-161253) | Low | 2.2 | ssh-keygen in OpenSSH before 10.7 mishandles principal data in certain situations involving a comma, control character,… |
| 2026-12-28 21:18:32 | [CVE-2026-161255](https://nvd.nist.gov/vuln/detail/CVE-2026-161255) | Low | 3.6 | ssh-keygen in OpenSSH before 10.7 has a chmod race condition related to the -R and -H options. |
| 2026-12-28 21:18:32 | [CVE-2026-161256](https://nvd.nist.gov/vuln/detail/CVE-2026-161256) | Low | 3.6 | ssh-keygen in OpenSSH before 10.7 has a chmod race condition related to the -R and -H options. |
| 2026-12-28 21:18:32 | [CVE-2026-161257](https://nvd.nist.gov/vuln/detail/CVE-2026-161257) | Low | 2.2 | ssh-keygen in OpenSSH before 10.7 proceeds to use a FIDO resident key (i.e., one stored in a hardware authenticator's m… |
| 2026-12-28 21:18:32 | [CVE-2026-161258](https://nvd.nist.gov/vuln/detail/CVE-2026-161258) | Low | 2.5 | ssh-keysign in OpenSSH before 10.7 does not ensure that the local address of a socket (supplied by a caller) belongs to… |
| 2026-12-28 21:18:32 | [CVE-2026-161260](https://nvd.nist.gov/vuln/detail/CVE-2026-161260) | Low | 2.5 | ssh-keysign in OpenSSH before 10.7 incorrectly proceeds with use of a FIDO host key. |

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
