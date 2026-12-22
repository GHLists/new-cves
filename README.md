# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-22 14:21 UTC

New CVEs published between 2026-12-22 13:19 UTC and 2026-12-22 14:21 UTC.

[Full CSV](data/new-cves-2026-12-22T14-21-46-218305Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-22 14:19:24 | [CVE-2026-120664](https://nvd.nist.gov/vuln/detail/CVE-2026-120664) |  |  | Issue summary: Verifying a certificate chain whose leaf carries an invalid RFC 3779 IPAddrBlocks extension, one that li… |
| 2026-12-22 14:19:26 | [CVE-2026-128868](https://nvd.nist.gov/vuln/detail/CVE-2026-128868) | High | 7.8 | A flaw was found in QEMU's rtl8139 network device. In C+ mode with the loopback path enabled, a transmitted frame is wr… |
| 2026-12-22 14:19:26 | [CVE-2026-130409](https://nvd.nist.gov/vuln/detail/CVE-2026-130409) | High | 8.7 | Allocation of Resources Without Limits or Throttling vulnerability in Plug.Conn.Query in elixir-plug plug allows an una… |
| 2026-12-22 14:19:28 | [CVE-2026-135639](https://nvd.nist.gov/vuln/detail/CVE-2026-135639) | High | 8.7 | Allocation of Resources Without Limits or Throttling vulnerability in plug_multipart in elixir-plug plug allows an unau… |
| 2026-12-22 14:19:29 | [CVE-2026-144273](https://nvd.nist.gov/vuln/detail/CVE-2026-144273) |  |  | Rejected reason: ** REJECT ** DO NOT USE THIS CANDIDATE NUMBER. This candidate is a reservation duplicate of an unpubli… |
| 2026-12-22 14:19:29 | [CVE-2026-146242](https://nvd.nist.gov/vuln/detail/CVE-2026-146242) |  |  | In the Linux kernel, the following vulnerability has been resolved: can: bcm: do not remove the procfs entry in bcm_not… |
| 2026-12-22 14:19:29 | [CVE-2026-146243](https://nvd.nist.gov/vuln/detail/CVE-2026-146243) |  |  | In the Linux kernel, the following vulnerability has been resolved: lsm: don't call d_path() when current->fs is NULL W… |
| 2026-12-22 14:19:29 | [CVE-2026-146244](https://nvd.nist.gov/vuln/detail/CVE-2026-146244) |  |  | In the Linux kernel, the following vulnerability has been resolved: kprobes: Cool optprobe when dequeuing from optimizi… |
| 2026-12-22 14:19:30 | [CVE-2026-146245](https://nvd.nist.gov/vuln/detail/CVE-2026-146245) |  |  | In the Linux kernel, the following vulnerability has been resolved: fuse: refuse kernel-internal files as passthrough b… |
| 2026-12-22 14:19:30 | [CVE-2026-146246](https://nvd.nist.gov/vuln/detail/CVE-2026-146246) |  |  | In the Linux kernel, the following vulnerability has been resolved: erofs: validate fsoffset alignment and fix metadata… |
| 2026-12-22 14:19:30 | [CVE-2026-146247](https://nvd.nist.gov/vuln/detail/CVE-2026-146247) |  |  | In the Linux kernel, the following vulnerability has been resolved: thermal: sysfs: take the zone lock in the tzp attri… |
| 2026-12-22 14:19:30 | [CVE-2026-146248](https://nvd.nist.gov/vuln/detail/CVE-2026-146248) |  |  | In the Linux kernel, the following vulnerability has been resolved: drm/i915/gem: Count mapped pages in a folio Before… |
| 2026-12-22 14:19:30 | [CVE-2026-146249](https://nvd.nist.gov/vuln/detail/CVE-2026-146249) |  |  | In the Linux kernel, the following vulnerability has been resolved: drm/amdgpu: switch vm->tlb_seq to dma_fence_chain h… |
| 2026-12-22 14:19:30 | [CVE-2026-146250](https://nvd.nist.gov/vuln/detail/CVE-2026-146250) |  |  | In the Linux kernel, the following vulnerability has been resolved: gpio: arizona: Fix firmware node reference count un… |
| 2026-12-22 14:19:30 | [CVE-2026-146251](https://nvd.nist.gov/vuln/detail/CVE-2026-146251) |  |  | In the Linux kernel, the following vulnerability has been resolved: gpio: tps65910: Fix firmware node reference count u… |
| 2026-12-22 14:19:30 | [CVE-2026-146252](https://nvd.nist.gov/vuln/detail/CVE-2026-146252) |  |  | In the Linux kernel, the following vulnerability has been resolved: Bluetooth: hci_serdev: stop write_work before closi… |
| 2026-12-22 14:19:31 | [CVE-2026-146253](https://nvd.nist.gov/vuln/detail/CVE-2026-146253) |  |  | In the Linux kernel, the following vulnerability has been resolved: udp: only quit inuse scan early on identical SO_REU… |
| 2026-12-22 14:19:31 | [CVE-2026-146254](https://nvd.nist.gov/vuln/detail/CVE-2026-146254) |  |  | In the Linux kernel, the following vulnerability has been resolved: sched_ext: Don't enable or disable a task being for… |
| 2026-12-22 14:19:31 | [CVE-2026-146255](https://nvd.nist.gov/vuln/detail/CVE-2026-146255) |  |  | In the Linux kernel, the following vulnerability has been resolved: sched_ext: Fix ops_state and ops.dequeue() locking… |
| 2026-12-22 14:19:31 | [CVE-2026-146256](https://nvd.nist.gov/vuln/detail/CVE-2026-146256) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: set the listen backlog before calli… |
| 2026-12-22 14:19:31 | [CVE-2026-146257](https://nvd.nist.gov/vuln/detail/CVE-2026-146257) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: don't let MR work requests miss the… |
| 2026-12-22 14:19:31 | [CVE-2026-146258](https://nvd.nist.gov/vuln/detail/CVE-2026-146258) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: don't let INIT_[DELAYED_]WORK() und… |
| 2026-12-22 14:19:31 | [CVE-2026-146259](https://nvd.nist.gov/vuln/detail/CVE-2026-146259) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: don't post a partial PDU after a se… |
| 2026-12-22 14:19:31 | [CVE-2026-146260](https://nvd.nist.gov/vuln/detail/CVE-2026-146260) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: don't post sends on a torn-down con… |
| 2026-12-22 14:19:31 | [CVE-2026-146261](https://nvd.nist.gov/vuln/detail/CVE-2026-146261) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: don't register MRs on a torn-down c… |
| 2026-12-22 14:19:32 | [CVE-2026-146262](https://nvd.nist.gov/vuln/detail/CVE-2026-146262) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: give back granted receive credits i… |
| 2026-12-22 14:19:32 | [CVE-2026-146263](https://nvd.nist.gov/vuln/detail/CVE-2026-146263) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: don't expose DMA addresses as iova… |
| 2026-12-22 14:19:32 | [CVE-2026-146264](https://nvd.nist.gov/vuln/detail/CVE-2026-146264) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: don't deregister an MR before its r… |
| 2026-12-22 14:19:32 | [CVE-2026-146265](https://nvd.nist.gov/vuln/detail/CVE-2026-146265) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: wake up the credit waiters after a… |
| 2026-12-22 14:19:32 | [CVE-2026-146266](https://nvd.nist.gov/vuln/detail/CVE-2026-146266) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: use separate cqes for MR registrati… |
| 2026-12-22 14:19:32 | [CVE-2026-146267](https://nvd.nist.gov/vuln/detail/CVE-2026-146267) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: introduce smbdirect_connection_inva… |
| 2026-12-22 14:19:32 | [CVE-2026-146268](https://nvd.nist.gov/vuln/detail/CVE-2026-146268) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: smbdirect: give back the send credit if waitin… |
| 2026-12-22 14:19:32 | [CVE-2026-146269](https://nvd.nist.gov/vuln/detail/CVE-2026-146269) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: don't use server->smbd_conn without a… |
| 2026-12-22 14:19:32 | [CVE-2026-146270](https://nvd.nist.gov/vuln/detail/CVE-2026-146270) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: use clear_and_wake_up_bit() for the in… |
| 2026-12-22 14:19:33 | [CVE-2026-146271](https://nvd.nist.gov/vuln/detail/CVE-2026-146271) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: use a counter for the nonce of encrypt… |
| 2026-12-22 14:19:33 | [CVE-2026-146272](https://nvd.nist.gov/vuln/detail/CVE-2026-146272) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: fix shift of SID authority[0] in sid_t… |
| 2026-12-22 14:19:33 | [CVE-2026-146273](https://nvd.nist.gov/vuln/detail/CVE-2026-146273) |  |  | In the Linux kernel, the following vulnerability has been resolved: ksmbd: ignore the allocation size create context on… |
| 2026-12-22 14:19:33 | [CVE-2026-146274](https://nvd.nist.gov/vuln/detail/CVE-2026-146274) |  |  | In the Linux kernel, the following vulnerability has been resolved: ksmbd: fix out-of-bounds read in expired-session LO… |
| 2026-12-22 14:19:33 | [CVE-2026-146275](https://nvd.nist.gov/vuln/detail/CVE-2026-146275) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: compress: fix LZ77 match length on big-endian… |
| 2026-12-22 14:19:33 | [CVE-2026-146276](https://nvd.nist.gov/vuln/detail/CVE-2026-146276) |  |  | In the Linux kernel, the following vulnerability has been resolved: selinux: check FILE__MAP when rechecking remapped b… |
| 2026-12-22 14:19:33 | [CVE-2026-146277](https://nvd.nist.gov/vuln/detail/CVE-2026-146277) |  |  | In the Linux kernel, the following vulnerability has been resolved: selinux: fix uninit-value in selinux_socket_connect… |
| 2026-12-22 14:19:33 | [CVE-2026-146278](https://nvd.nist.gov/vuln/detail/CVE-2026-146278) |  |  | In the Linux kernel, the following vulnerability has been resolved: selinux: zero-initialize permission name array in m… |
| 2026-12-22 14:19:34 | [CVE-2026-146279](https://nvd.nist.gov/vuln/detail/CVE-2026-146279) |  |  | In the Linux kernel, the following vulnerability has been resolved: selinux: restore the context string on -ESTALE retr… |
| 2026-12-22 14:19:34 | [CVE-2026-146280](https://nvd.nist.gov/vuln/detail/CVE-2026-146280) |  |  | In the Linux kernel, the following vulnerability has been resolved: selinux: recheck backing files on remap_file_pages(… |
| 2026-12-22 14:19:34 | [CVE-2026-146281](https://nvd.nist.gov/vuln/detail/CVE-2026-146281) |  |  | In the Linux kernel, the following vulnerability has been resolved: selinux: read the inode SID once in selinux_inode_p… |
| 2026-12-22 14:19:34 | [CVE-2026-146282](https://nvd.nist.gov/vuln/detail/CVE-2026-146282) |  |  | In the Linux kernel, the following vulnerability has been resolved: selinux: prevent stale AVC insertions after policy… |
| 2026-12-22 14:19:34 | [CVE-2026-146283](https://nvd.nist.gov/vuln/detail/CVE-2026-146283) |  |  | In the Linux kernel, the following vulnerability has been resolved: selinux: do not cache permissive grants after enabl… |
| 2026-12-22 14:19:34 | [CVE-2026-146284](https://nvd.nist.gov/vuln/detail/CVE-2026-146284) |  |  | In the Linux kernel, the following vulnerability has been resolved: mptcp: wake up blocked senders when no sf left When… |
| 2026-12-22 14:19:34 | [CVE-2026-146285](https://nvd.nist.gov/vuln/detail/CVE-2026-146285) |  |  | In the Linux kernel, the following vulnerability has been resolved: mptcp: reclaim forward memory after coalescing skbs… |
| 2026-12-22 14:19:34 | [CVE-2026-146286](https://nvd.nist.gov/vuln/detail/CVE-2026-146286) |  |  | In the Linux kernel, the following vulnerability has been resolved: mptcp: don't charge the backlog twice at accept() a… |
| 2026-12-22 14:19:35 | [CVE-2026-146287](https://nvd.nist.gov/vuln/detail/CVE-2026-146287) |  |  | In the Linux kernel, the following vulnerability has been resolved: mptcp: don't charge a shared page twice at accept()… |
| 2026-12-22 14:19:35 | [CVE-2026-146288](https://nvd.nist.gov/vuln/detail/CVE-2026-146288) |  |  | In the Linux kernel, the following vulnerability has been resolved: mptcp: count orphans as TCP does The MPTCP sockets… |
| 2026-12-22 14:19:35 | [CVE-2026-146289](https://nvd.nist.gov/vuln/detail/CVE-2026-146289) |  |  | In the Linux kernel, the following vulnerability has been resolved: mptcp: limit an orphan probing a zero window Since… |
| 2026-12-22 14:19:35 | [CVE-2026-146290](https://nvd.nist.gov/vuln/detail/CVE-2026-146290) |  |  | In the Linux kernel, the following vulnerability has been resolved: pmdomain: rockchip: Roll back power-on when leaving… |
| 2026-12-22 14:19:35 | [CVE-2026-146291](https://nvd.nist.gov/vuln/detail/CVE-2026-146291) |  |  | In the Linux kernel, the following vulnerability has been resolved: pmdomain: imx8m-blk-ctrl: Remove the power notifier… |
| 2026-12-22 14:19:35 | [CVE-2026-146292](https://nvd.nist.gov/vuln/detail/CVE-2026-146292) |  |  | In the Linux kernel, the following vulnerability has been resolved: pmdomain: core: clear states after freeing them gen… |
| 2026-12-22 14:19:35 | [CVE-2026-146293](https://nvd.nist.gov/vuln/detail/CVE-2026-146293) |  |  | In the Linux kernel, the following vulnerability has been resolved: pmdomain: core: Wait for device link removals befor… |
| 2026-12-22 14:19:35 | [CVE-2026-146294](https://nvd.nist.gov/vuln/detail/CVE-2026-146294) |  |  | In the Linux kernel, the following vulnerability has been resolved: perf/core: Fix UAF from remove_on_exec with perf_ev… |
| 2026-12-22 14:19:36 | [CVE-2026-146295](https://nvd.nist.gov/vuln/detail/CVE-2026-146295) |  |  | In the Linux kernel, the following vulnerability has been resolved: perf/core: Fix perf_sample_data reuse across softwa… |
| 2026-12-22 14:19:36 | [CVE-2026-146296](https://nvd.nist.gov/vuln/detail/CVE-2026-146296) |  |  | In the Linux kernel, the following vulnerability has been resolved: perf/core: Fix perf_pmu_register() sysfs race Only… |
| 2026-12-22 14:19:36 | [CVE-2026-146297](https://nvd.nist.gov/vuln/detail/CVE-2026-146297) |  |  | In the Linux kernel, the following vulnerability has been resolved: perf/core: Drop css refcount on perf_cgroup_ensure_… |
| 2026-12-22 14:19:36 | [CVE-2026-146298](https://nvd.nist.gov/vuln/detail/CVE-2026-146298) |  |  | In the Linux kernel, the following vulnerability has been resolved: perf/core: Don't let BPF programs read an uninitial… |
| 2026-12-22 14:19:36 | [CVE-2026-146299](https://nvd.nist.gov/vuln/detail/CVE-2026-146299) |  |  | In the Linux kernel, the following vulnerability has been resolved: perf/core: Check perf_allow_kernel() in PERF_EVENT_… |
| 2026-12-22 14:19:36 | [CVE-2026-146300](https://nvd.nist.gov/vuln/detail/CVE-2026-146300) |  |  | In the Linux kernel, the following vulnerability has been resolved: perf/core: Cancel hrtimer on perf_pmu_unregister()… |
| 2026-12-22 14:19:36 | [CVE-2026-146301](https://nvd.nist.gov/vuln/detail/CVE-2026-146301) |  |  | In the Linux kernel, the following vulnerability has been resolved: misc: fastrpc: fix NULL rpdev dereference when sess… |
| 2026-12-22 14:19:36 | [CVE-2026-146302](https://nvd.nist.gov/vuln/detail/CVE-2026-146302) |  |  | In the Linux kernel, the following vulnerability has been resolved: misc: fastrpc: drop the DSP-response reference on c… |
| 2026-12-22 14:19:37 | [CVE-2026-146303](https://nvd.nist.gov/vuln/detail/CVE-2026-146303) |  |  | In the Linux kernel, the following vulnerability has been resolved: misc: fastrpc: avoid duplicate DMA mappings in fast… |
| 2026-12-22 14:19:37 | [CVE-2026-146304](https://nvd.nist.gov/vuln/detail/CVE-2026-146304) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: nxpwifi: validate tid in the RX reorder-table… |
| 2026-12-22 14:19:37 | [CVE-2026-146305](https://nvd.nist.gov/vuln/detail/CVE-2026-146305) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: nxpwifi: validate TID in ADDBA and DELBA comm… |
| 2026-12-22 14:19:37 | [CVE-2026-146306](https://nvd.nist.gov/vuln/detail/CVE-2026-146306) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: nxpwifi: validate ext_scan buf_size against e… |
| 2026-12-22 14:19:37 | [CVE-2026-146307](https://nvd.nist.gov/vuln/detail/CVE-2026-146307) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: nxpwifi: validate command response size again… |
| 2026-12-22 14:19:37 | [CVE-2026-146308](https://nvd.nist.gov/vuln/detail/CVE-2026-146308) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: nxpwifi: own beacon data used by channel swit… |
| 2026-12-22 14:19:37 | [CVE-2026-146309](https://nvd.nist.gov/vuln/detail/CVE-2026-146309) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: nxpwifi: cancel channel switch work on teardo… |
| 2026-12-22 14:19:37 | [CVE-2026-146310](https://nvd.nist.gov/vuln/detail/CVE-2026-146310) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: nxpwifi: bound the pairwise-cipher OUI walk t… |
| 2026-12-22 14:19:37 | [CVE-2026-146311](https://nvd.nist.gov/vuln/detail/CVE-2026-146311) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: nl80211: reject ADD_LINK for an already valid… |
| 2026-12-22 14:19:38 | [CVE-2026-146312](https://nvd.nist.gov/vuln/detail/CVE-2026-146312) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: mac80211: handle failure to re-add interface… |
| 2026-12-22 14:19:38 | [CVE-2026-146313](https://nvd.nist.gov/vuln/detail/CVE-2026-146313) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: cfg80211: don't parse the SNAP header of a to… |
| 2026-12-22 14:19:38 | [CVE-2026-146314](https://nvd.nist.gov/vuln/detail/CVE-2026-146314) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: cfg80211: initialize BSS nodes after failed r… |
| 2026-12-22 14:19:38 | [CVE-2026-146315](https://nvd.nist.gov/vuln/detail/CVE-2026-146315) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: brcmfmac: zero-pad SDIO write to 4-byte bound… |
| 2026-12-22 14:19:38 | [CVE-2026-146316](https://nvd.nist.gov/vuln/detail/CVE-2026-146316) |  |  | In the Linux kernel, the following vulnerability has been resolved: watchdog: dw_wdt: Stop ping worker on system suspen… |
| 2026-12-22 14:19:38 | [CVE-2026-146317](https://nvd.nist.gov/vuln/detail/CVE-2026-146317) |  |  | In the Linux kernel, the following vulnerability has been resolved: watchdog: aspeed: bound the pretimeout before scali… |
| 2026-12-22 14:19:38 | [CVE-2026-146318](https://nvd.nist.gov/vuln/detail/CVE-2026-146318) |  |  | In the Linux kernel, the following vulnerability has been resolved: virtiofs: fix potential unmount or device removal h… |
| 2026-12-22 14:19:38 | [CVE-2026-146319](https://nvd.nist.gov/vuln/detail/CVE-2026-146319) |  |  | In the Linux kernel, the following vulnerability has been resolved: virtiofs: fix lost wakeup on a full virtqueue virti… |
| 2026-12-22 14:19:39 | [CVE-2026-146320](https://nvd.nist.gov/vuln/detail/CVE-2026-146320) |  |  | In the Linux kernel, the following vulnerability has been resolved: parisc: unwind: Stop at interruptions from user spa… |
| 2026-12-22 14:19:39 | [CVE-2026-146321](https://nvd.nist.gov/vuln/detail/CVE-2026-146321) |  |  | In the Linux kernel, the following vulnerability has been resolved: parisc: uaccess: Avoid double evaluation of ptr in… |
| 2026-12-22 14:19:39 | [CVE-2026-146322](https://nvd.nist.gov/vuln/detail/CVE-2026-146322) |  |  | In the Linux kernel, the following vulnerability has been resolved: nvmem: layouts: onie-tlv: check both field header a… |
| 2026-12-22 14:19:39 | [CVE-2026-146323](https://nvd.nist.gov/vuln/detail/CVE-2026-146323) |  |  | In the Linux kernel, the following vulnerability has been resolved: nvmem: sprd: fix out-of-bounds read in sprd_efuse_r… |
| 2026-12-22 14:19:39 | [CVE-2026-146324](https://nvd.nist.gov/vuln/detail/CVE-2026-146324) |  |  | In the Linux kernel, the following vulnerability has been resolved: nvme: limit Write Zeroes to 65536 logical blocks Wi… |
| 2026-12-22 14:19:39 | [CVE-2026-146325](https://nvd.nist.gov/vuln/detail/CVE-2026-146325) |  |  | In the Linux kernel, the following vulnerability has been resolved: nvme: bound the reservation report retry loop nvme_… |
| 2026-12-22 14:19:39 | [CVE-2026-146326](https://nvd.nist.gov/vuln/detail/CVE-2026-146326) |  |  | In the Linux kernel, the following vulnerability has been resolved: nvme-tcp: avoid overflow in the R2T length check nv… |
| 2026-12-22 14:19:39 | [CVE-2026-146327](https://nvd.nist.gov/vuln/detail/CVE-2026-146327) |  |  | In the Linux kernel, the following vulnerability has been resolved: nvme-multipath: delete the ANATT timer after draini… |
| 2026-12-22 14:19:40 | [CVE-2026-146328](https://nvd.nist.gov/vuln/detail/CVE-2026-146328) |  |  | In the Linux kernel, the following vulnerability has been resolved: nvme-fcloop: initialize port structures before publ… |
| 2026-12-22 14:19:40 | [CVE-2026-146329](https://nvd.nist.gov/vuln/detail/CVE-2026-146329) |  |  | In the Linux kernel, the following vulnerability has been resolved: nvme-fc: initialize I/O queues added during reconne… |
| 2026-12-22 14:19:40 | [CVE-2026-146330](https://nvd.nist.gov/vuln/detail/CVE-2026-146330) |  |  | In the Linux kernel, the following vulnerability has been resolved: nvme-fc: fix use-after-free in nvme_fc_match_discon… |
| 2026-12-22 14:19:40 | [CVE-2026-146331](https://nvd.nist.gov/vuln/detail/CVE-2026-146331) |  |  | In the Linux kernel, the following vulnerability has been resolved: mmc: sh_mmcif: unmap DMA buffers only after the tra… |
| 2026-12-22 14:19:40 | [CVE-2026-146332](https://nvd.nist.gov/vuln/detail/CVE-2026-146332) |  |  | In the Linux kernel, the following vulnerability has been resolved: mmc: mmci: do not count a data CRC error as a compl… |
| 2026-12-22 14:19:40 | [CVE-2026-146333](https://nvd.nist.gov/vuln/detail/CVE-2026-146333) |  |  | In the Linux kernel, the following vulnerability has been resolved: mmc: core: use GFP_NOIO for SD cache flush buffers… |
| 2026-12-22 14:19:40 | [CVE-2026-146334](https://nvd.nist.gov/vuln/detail/CVE-2026-146334) |  |  | In the Linux kernel, the following vulnerability has been resolved: mmc: core: Mark the end of a truncated scatterlist… |
| 2026-12-22 14:19:40 | [CVE-2026-146335](https://nvd.nist.gov/vuln/detail/CVE-2026-146335) |  |  | In the Linux kernel, the following vulnerability has been resolved: mmc: dw_mmc: drain bh_work on host removal dw_mci_r… |
| 2026-12-22 14:19:41 | [CVE-2026-146336](https://nvd.nist.gov/vuln/detail/CVE-2026-146336) |  |  | In the Linux kernel, the following vulnerability has been resolved: memstick: ms_block: don't erase the old block of an… |
| 2026-12-22 14:19:41 | [CVE-2026-146337](https://nvd.nist.gov/vuln/detail/CVE-2026-146337) |  |  | In the Linux kernel, the following vulnerability has been resolved: memstick: ms_block: Fix potential block buffer leak… |
| 2026-12-22 14:19:41 | [CVE-2026-146338](https://nvd.nist.gov/vuln/detail/CVE-2026-146338) |  |  | In the Linux kernel, the following vulnerability has been resolved: memstick: ms_block: fix double free in msb_ftl_init… |
| 2026-12-22 14:19:41 | [CVE-2026-146339](https://nvd.nist.gov/vuln/detail/CVE-2026-146339) |  |  | In the Linux kernel, the following vulnerability has been resolved: memstick: mspro_block: wait for running dispatches… |
| 2026-12-22 14:19:41 | [CVE-2026-146340](https://nvd.nist.gov/vuln/detail/CVE-2026-146340) |  |  | In the Linux kernel, the following vulnerability has been resolved: memstick: mspro_block: don't hand a finished reques… |
| 2026-12-22 14:19:41 | [CVE-2026-146341](https://nvd.nist.gov/vuln/detail/CVE-2026-146341) |  |  | In the Linux kernel, the following vulnerability has been resolved: media: intel/ipu6: serialize vma_list accesses in t… |
| 2026-12-22 14:19:41 | [CVE-2026-146342](https://nvd.nist.gov/vuln/detail/CVE-2026-146342) |  |  | In the Linux kernel, the following vulnerability has been resolved: media: intel/ipu6: move busy check to ipu6_isys_vid… |
| 2026-12-22 14:19:41 | [CVE-2026-146343](https://nvd.nist.gov/vuln/detail/CVE-2026-146343) |  |  | In the Linux kernel, the following vulnerability has been resolved: media: videobuf2: publish buffers in bufs_bitmap un… |
| 2026-12-22 14:19:42 | [CVE-2026-146344](https://nvd.nist.gov/vuln/detail/CVE-2026-146344) |  |  | In the Linux kernel, the following vulnerability has been resolved: media: amd: isp4: fix self-deadlock in isp4sd_start… |
| 2026-12-22 14:19:42 | [CVE-2026-146345](https://nvd.nist.gov/vuln/detail/CVE-2026-146345) |  |  | In the Linux kernel, the following vulnerability has been resolved: KEYS: Reject keyring creation with overridden crede… |
| 2026-12-22 14:19:42 | [CVE-2026-146346](https://nvd.nist.gov/vuln/detail/CVE-2026-146346) |  |  | In the Linux kernel, the following vulnerability has been resolved: KEYS: Return user session keyring on lookup In look… |
| 2026-12-22 14:19:42 | [CVE-2026-146347](https://nvd.nist.gov/vuln/detail/CVE-2026-146347) |  |  | In the Linux kernel, the following vulnerability has been resolved: KEYS: trusted: Wait for RCU callbacks before module… |
| 2026-12-22 14:19:42 | [CVE-2026-146348](https://nvd.nist.gov/vuln/detail/CVE-2026-146348) |  |  | In the Linux kernel, the following vulnerability has been resolved: KEYS: encrypted: Wait for RCU callbacks before modu… |
| 2026-12-22 14:19:42 | [CVE-2026-146349](https://nvd.nist.gov/vuln/detail/CVE-2026-146349) |  |  | In the Linux kernel, the following vulnerability has been resolved: KEYS: Protect key instantiation and rejection again… |
| 2026-12-22 14:19:42 | [CVE-2026-146350](https://nvd.nist.gov/vuln/detail/CVE-2026-146350) |  |  | In the Linux kernel, the following vulnerability has been resolved: Input: xen-kbdfront - check info->ptr and info->kbd… |
| 2026-12-22 14:19:42 | [CVE-2026-146351](https://nvd.nist.gov/vuln/detail/CVE-2026-146351) |  |  | In the Linux kernel, the following vulnerability has been resolved: Input: xen-kbdfront - bound the backend-supplied ke… |
| 2026-12-22 14:19:43 | [CVE-2026-146352](https://nvd.nist.gov/vuln/detail/CVE-2026-146352) |  |  | In the Linux kernel, the following vulnerability has been resolved: Input: synaptics-rmi4 - check for NULL drvdata in r… |
| 2026-12-22 14:19:43 | [CVE-2026-146353](https://nvd.nist.gov/vuln/detail/CVE-2026-146353) |  |  | In the Linux kernel, the following vulnerability has been resolved: Input: stinger - zero-initialise driver state in st… |
| 2026-12-22 14:19:43 | [CVE-2026-146354](https://nvd.nist.gov/vuln/detail/CVE-2026-146354) |  |  | In the Linux kernel, the following vulnerability has been resolved: Input: raydium_i2c_ts - validate report parameters… |
| 2026-12-22 14:19:43 | [CVE-2026-146355](https://nvd.nist.gov/vuln/detail/CVE-2026-146355) |  |  | In the Linux kernel, the following vulnerability has been resolved: Input: matrix_keypad - only stop and start active d… |
| 2026-12-22 14:19:43 | [CVE-2026-146356](https://nvd.nist.gov/vuln/detail/CVE-2026-146356) |  |  | In the Linux kernel, the following vulnerability has been resolved: Input: cyapa - validate firmware image size in cyap… |
| 2026-12-22 14:19:43 | [CVE-2026-146357](https://nvd.nist.gov/vuln/detail/CVE-2026-146357) |  |  | In the Linux kernel, the following vulnerability has been resolved: Input: applespi - disable touchpad registration wor… |
| 2026-12-22 14:19:43 | [CVE-2026-146358](https://nvd.nist.gov/vuln/detail/CVE-2026-146358) |  |  | In the Linux kernel, the following vulnerability has been resolved: i2c: riic: Wait for bus free after bus recovery rii… |
| 2026-12-22 14:19:43 | [CVE-2026-146359](https://nvd.nist.gov/vuln/detail/CVE-2026-146359) |  |  | In the Linux kernel, the following vulnerability has been resolved: i2c: qcom-geni: Clear dma_buf pointer after releasi… |
| 2026-12-22 14:19:44 | [CVE-2026-146360](https://nvd.nist.gov/vuln/detail/CVE-2026-146360) |  |  | In the Linux kernel, the following vulnerability has been resolved: i2c: octeon: Fix infinite loop in clock divisor cal… |
| 2026-12-22 14:19:44 | [CVE-2026-146361](https://nvd.nist.gov/vuln/detail/CVE-2026-146361) |  |  | In the Linux kernel, the following vulnerability has been resolved: i2c: imx-lpi2c: Clear rx_cmd_buf pointer after free… |
| 2026-12-22 14:19:44 | [CVE-2026-146362](https://nvd.nist.gov/vuln/detail/CVE-2026-146362) |  |  | In the Linux kernel, the following vulnerability has been resolved: i2c: cgbc: Propagate hardware errors when polling r… |
| 2026-12-22 14:19:44 | [CVE-2026-146363](https://nvd.nist.gov/vuln/detail/CVE-2026-146363) |  |  | In the Linux kernel, the following vulnerability has been resolved: firewire: core: defer old_rom assignment until kmem… |
| 2026-12-22 14:19:44 | [CVE-2026-146364](https://nvd.nist.gov/vuln/detail/CVE-2026-146364) |  |  | In the Linux kernel, the following vulnerability has been resolved: EDAC/versalnet: Fix use-after-free in remove_one_mc… |
| 2026-12-22 14:19:44 | [CVE-2026-146365](https://nvd.nist.gov/vuln/detail/CVE-2026-146365) |  |  | In the Linux kernel, the following vulnerability has been resolved: EDAC/versalnet: Fix device_register() error handlin… |
| 2026-12-22 14:19:44 | [CVE-2026-146366](https://nvd.nist.gov/vuln/detail/CVE-2026-146366) |  |  | In the Linux kernel, the following vulnerability has been resolved: mm/rmap: avoid reusing batched TLB flush generation… |
| 2026-12-22 14:19:44 | [CVE-2026-146367](https://nvd.nist.gov/vuln/detail/CVE-2026-146367) |  |  | In the Linux kernel, the following vulnerability has been resolved: mm/hmm: account for subpage offsets in device-priva… |
| 2026-12-22 14:19:44 | [CVE-2026-146368](https://nvd.nist.gov/vuln/detail/CVE-2026-146368) |  |  | In the Linux kernel, the following vulnerability has been resolved: net: reset the mac header in __dev_direct_xmit() Co… |
| 2026-12-22 14:19:45 | [CVE-2026-146369](https://nvd.nist.gov/vuln/detail/CVE-2026-146369) |  |  | In the Linux kernel, the following vulnerability has been resolved: net: keep txq->trans_start on repeated netif_tx_sto… |
| 2026-12-22 14:19:45 | [CVE-2026-146370](https://nvd.nist.gov/vuln/detail/CVE-2026-146370) |  |  | In the Linux kernel, the following vulnerability has been resolved: net: fec: fix TSO DMA mapping failure handling The… |
| 2026-12-22 14:19:45 | [CVE-2026-146371](https://nvd.nist.gov/vuln/detail/CVE-2026-146371) |  |  | In the Linux kernel, the following vulnerability has been resolved: net: ethernet: mtk_eth_soc: reset dma_addr for ever… |
| 2026-12-22 14:19:45 | [CVE-2026-146372](https://nvd.nist.gov/vuln/detail/CVE-2026-146372) |  |  | In the Linux kernel, the following vulnerability has been resolved: net: dpaa2-eth: recycle the UMEM frame on XDP_PASS… |
| 2026-12-22 14:19:45 | [CVE-2026-146373](https://nvd.nist.gov/vuln/detail/CVE-2026-146373) |  |  | In the Linux kernel, the following vulnerability has been resolved: net: don't fragment decrypted skbs On transmit, skb… |
| 2026-12-22 14:19:45 | [CVE-2026-146374](https://nvd.nist.gov/vuln/detail/CVE-2026-146374) |  |  | In the Linux kernel, the following vulnerability has been resolved: net/x25: release the route on a nonblocking connect… |
| 2026-12-22 14:19:45 | [CVE-2026-146375](https://nvd.nist.gov/vuln/detail/CVE-2026-146375) |  |  | In the Linux kernel, the following vulnerability has been resolved: net/sched: act_gate: bound the cycle time and start… |
| 2026-12-22 14:19:46 | [CVE-2026-146376](https://nvd.nist.gov/vuln/detail/CVE-2026-146376) |  |  | In the Linux kernel, the following vulnerability has been resolved: net/rds: tcp: bound the memory held for an incoming… |
| 2026-12-22 14:19:46 | [CVE-2026-146377](https://nvd.nist.gov/vuln/detail/CVE-2026-146377) |  |  | In the Linux kernel, the following vulnerability has been resolved: net/mlx5e: ring the tx doorbell when an accel offlo… |
| 2026-12-22 14:19:46 | [CVE-2026-146378](https://nvd.nist.gov/vuln/detail/CVE-2026-146378) |  |  | In the Linux kernel, the following vulnerability has been resolved: slimbus: qcom-ngd-ctrl: Fix potential DMA buffer le… |
| 2026-12-22 14:19:46 | [CVE-2026-146379](https://nvd.nist.gov/vuln/detail/CVE-2026-146379) |  |  | In the Linux kernel, the following vulnerability has been resolved: serial: rp2: remove ports on IRQ request failure in… |
| 2026-12-22 14:19:46 | [CVE-2026-146380](https://nvd.nist.gov/vuln/detail/CVE-2026-146380) |  |  | In the Linux kernel, the following vulnerability has been resolved: phy: phy-bcm-ns2-usbdrd: cancel extcon work on unbi… |
| 2026-12-22 14:19:46 | [CVE-2026-146381](https://nvd.nist.gov/vuln/detail/CVE-2026-146381) |  |  | In the Linux kernel, the following vulnerability has been resolved: PCI/sysfs: Fix pci_write_legacy_io() lockdown check… |
| 2026-12-22 14:19:47 | [CVE-2026-146382](https://nvd.nist.gov/vuln/detail/CVE-2026-146382) |  |  | In the Linux kernel, the following vulnerability has been resolved: power: supply: core: fix use-after-free of supplier… |
| 2026-12-22 14:19:47 | [CVE-2026-146383](https://nvd.nist.gov/vuln/detail/CVE-2026-146383) |  |  | In the Linux kernel, the following vulnerability has been resolved: seg6: check segments_left in the pulled SRH to fix… |
| 2026-12-22 14:19:47 | [CVE-2026-146384](https://nvd.nist.gov/vuln/detail/CVE-2026-146384) |  |  | In the Linux kernel, the following vulnerability has been resolved: sctp: preserve the peer transport during INIT error… |
| 2026-12-22 14:19:47 | [CVE-2026-146385](https://nvd.nist.gov/vuln/detail/CVE-2026-146385) |  |  | In the Linux kernel, the following vulnerability has been resolved: uprobes: Skip remove_breakpoint() if UPROBE_COPY_IN… |
| 2026-12-22 14:19:47 | [CVE-2026-146386](https://nvd.nist.gov/vuln/detail/CVE-2026-146386) |  |  | In the Linux kernel, the following vulnerability has been resolved: tracing: Sync and disable fsnotify_work before remo… |
| 2026-12-22 14:19:47 | [CVE-2026-146387](https://nvd.nist.gov/vuln/detail/CVE-2026-146387) |  |  | In the Linux kernel, the following vulnerability has been resolved: tracing: Do not cache the event across trace_pipe s… |
| 2026-12-22 14:19:47 | [CVE-2026-146388](https://nvd.nist.gov/vuln/detail/CVE-2026-146388) |  |  | In the Linux kernel, the following vulnerability has been resolved: tun: clear the socket file pointer on release to fi… |
| 2026-12-22 14:19:47 | [CVE-2026-146389](https://nvd.nist.gov/vuln/detail/CVE-2026-146389) |  |  | In the Linux kernel, the following vulnerability has been resolved: tcp: Skip congestion control updates for the same i… |
| 2026-12-22 14:19:48 | [CVE-2026-146390](https://nvd.nist.gov/vuln/detail/CVE-2026-146390) |  |  | In the Linux kernel, the following vulnerability has been resolved: tcp: avoid table_perturb overflow on single node ho… |
| 2026-12-22 14:19:48 | [CVE-2026-146391](https://nvd.nist.gov/vuln/detail/CVE-2026-146391) |  |  | In the Linux kernel, the following vulnerability has been resolved: tap: clear the socket file pointer on release to fi… |
| 2026-12-22 14:19:48 | [CVE-2026-146392](https://nvd.nist.gov/vuln/detail/CVE-2026-146392) |  |  | In the Linux kernel, the following vulnerability has been resolved: mac802154: validate pinned interface before beacon… |
| 2026-12-22 14:19:48 | [CVE-2026-146393](https://nvd.nist.gov/vuln/detail/CVE-2026-146393) |  |  | In the Linux kernel, the following vulnerability has been resolved: mac802154: fix uninit-value in ieee802154_header_cr… |
| 2026-12-22 14:19:48 | [CVE-2026-146394](https://nvd.nist.gov/vuln/detail/CVE-2026-146394) |  |  | In the Linux kernel, the following vulnerability has been resolved: mac802154: avoid extra skb references in RX queues… |
| 2026-12-22 14:19:48 | [CVE-2026-146395](https://nvd.nist.gov/vuln/detail/CVE-2026-146395) |  |  | In the Linux kernel, the following vulnerability has been resolved: ipc/msg: serialize receive permission checks with I… |
| 2026-12-22 14:19:52 | [CVE-2026-152851](https://nvd.nist.gov/vuln/detail/CVE-2026-152851) |  |  | Rejected reason: ** REJECT ** DO NOT USE THIS CANDIDATE NUMBER. ConsultIDs: CVE-2026-150940. Reason: This candidate is… |
| 2026-12-22 14:20:02 | [CVE-2026-156251](https://nvd.nist.gov/vuln/detail/CVE-2026-156251) | Low | 2.1 | A vulnerability was determined in lakernote EasyAdmin up to bafac5afa544f0f6357f7f576bb28ece1b0412d8. Impacted is the f… |
| 2026-12-22 14:20:02 | [CVE-2026-156254](https://nvd.nist.gov/vuln/detail/CVE-2026-156254) | High | 8.5 | A weakness has been identified in Linksys Velop LN1100 1.0.9.216616. This affects the function ExecSysCommand of the co… |
| 2026-12-22 14:20:03 | [CVE-2026-156708](https://nvd.nist.gov/vuln/detail/CVE-2026-156708) |  |  | In the Linux kernel, the following vulnerability has been resolved: ipc/msg: keep expelled receivers from taking new me… |
| 2026-12-22 14:20:03 | [CVE-2026-156709](https://nvd.nist.gov/vuln/detail/CVE-2026-156709) |  |  | In the Linux kernel, the following vulnerability has been resolved: ieee802154: look up the wpan_phy dump ifindex in th… |
| 2026-12-22 14:20:03 | [CVE-2026-156710](https://nvd.nist.gov/vuln/detail/CVE-2026-156710) |  |  | In the Linux kernel, the following vulnerability has been resolved: ice: Fix page fault on XDP_PASS skb allocation fail… |
| 2026-12-22 14:20:03 | [CVE-2026-156711](https://nvd.nist.gov/vuln/detail/CVE-2026-156711) |  |  | In the Linux kernel, the following vulnerability has been resolved: fuse: make readdir requests big enough for the larg… |
| 2026-12-22 14:20:03 | [CVE-2026-156712](https://nvd.nist.gov/vuln/detail/CVE-2026-156712) |  |  | In the Linux kernel, the following vulnerability has been resolved: fuse: don't truncate under a shared inode lock in f… |
| 2026-12-22 14:20:04 | [CVE-2026-156713](https://nvd.nist.gov/vuln/detail/CVE-2026-156713) |  |  | In the Linux kernel, the following vulnerability has been resolved: fprobe: Use unique IDs to tell fprobes apart fprobe… |
| 2026-12-22 14:20:04 | [CVE-2026-156714](https://nvd.nist.gov/vuln/detail/CVE-2026-156714) |  |  | In the Linux kernel, the following vulnerability has been resolved: crypto: aes - Flush dcache in CBC-CTS and XTS linea… |
| 2026-12-22 14:20:04 | [CVE-2026-156715](https://nvd.nist.gov/vuln/detail/CVE-2026-156715) |  |  | In the Linux kernel, the following vulnerability has been resolved: cgroup: don't lose a task in css_task_iter when a m… |
| 2026-12-22 14:20:04 | [CVE-2026-156716](https://nvd.nist.gov/vuln/detail/CVE-2026-156716) |  |  | In the Linux kernel, the following vulnerability has been resolved: cgroup/freezer: check own tasks and descendants for… |
| 2026-12-22 14:20:04 | [CVE-2026-156717](https://nvd.nist.gov/vuln/detail/CVE-2026-156717) |  |  | In the Linux kernel, the following vulnerability has been resolved: 6lowpan: fix netdev_priv() type confusion in lowpan… |
| 2026-12-22 14:20:04 | [CVE-2026-156718](https://nvd.nist.gov/vuln/detail/CVE-2026-156718) |  |  | In the Linux kernel, the following vulnerability has been resolved: tty: reset ldisc to N_TTY on reopen after hangup Li… |
| 2026-12-22 14:20:04 | [CVE-2026-156719](https://nvd.nist.gov/vuln/detail/CVE-2026-156719) |  |  | In the Linux kernel, the following vulnerability has been resolved: ring-buffer: Let the reader spin on head page updat… |
| 2026-12-22 14:20:04 | [CVE-2026-156720](https://nvd.nist.gov/vuln/detail/CVE-2026-156720) |  |  | In the Linux kernel, the following vulnerability has been resolved: safesetid: use real GID for GID policy lookup SafeS… |
| 2026-12-22 14:20:04 | [CVE-2026-156721](https://nvd.nist.gov/vuln/detail/CVE-2026-156721) |  |  | In the Linux kernel, the following vulnerability has been resolved: spi: omap2-mcspi: lock the DMA request bit updates… |
| 2026-12-22 14:20:05 | [CVE-2026-156722](https://nvd.nist.gov/vuln/detail/CVE-2026-156722) |  |  | In the Linux kernel, the following vulnerability has been resolved: thunderbolt: Keep the USB4 port when component_add(… |
| 2026-12-22 14:20:05 | [CVE-2026-156723](https://nvd.nist.gov/vuln/detail/CVE-2026-156723) |  |  | In the Linux kernel, the following vulnerability has been resolved: thunderbolt: Return -ETIMEDOUT if XDomain peer retu… |
| 2026-12-22 14:20:05 | [CVE-2026-156724](https://nvd.nist.gov/vuln/detail/CVE-2026-156724) |  |  | In the Linux kernel, the following vulnerability has been resolved: phy: rockchip: inno-hdmi: Fix potential stale clock… |
| 2026-12-22 14:20:05 | [CVE-2026-156725](https://nvd.nist.gov/vuln/detail/CVE-2026-156725) |  |  | In the Linux kernel, the following vulnerability has been resolved: thermal: intel: hfi: Guard against uninitialised hf… |
| 2026-12-22 14:20:05 | [CVE-2026-156726](https://nvd.nist.gov/vuln/detail/CVE-2026-156726) |  |  | In the Linux kernel, the following vulnerability has been resolved: thermal: intel: hfi: Pass byte size to alloc_pages_… |
| 2026-12-22 14:20:05 | [CVE-2026-156727](https://nvd.nist.gov/vuln/detail/CVE-2026-156727) |  |  | In the Linux kernel, the following vulnerability has been resolved: thermal: int3400: Clean up ODVP attributes after un… |
| 2026-12-22 14:20:05 | [CVE-2026-156728](https://nvd.nist.gov/vuln/detail/CVE-2026-156728) |  |  | In the Linux kernel, the following vulnerability has been resolved: xhci: sideband: check virt device under xhci lock w… |
| 2026-12-22 14:20:05 | [CVE-2026-156729](https://nvd.nist.gov/vuln/detail/CVE-2026-156729) |  |  | In the Linux kernel, the following vulnerability has been resolved: xhci: sideband: avoid use-after-free of stale virt… |
| 2026-12-22 14:20:06 | [CVE-2026-156731](https://nvd.nist.gov/vuln/detail/CVE-2026-156731) |  |  | In the Linux kernel, the following vulnerability has been resolved: xhci: fix NULL pointer dereference of rhub_port in… |
| 2026-12-22 14:20:06 | [CVE-2026-156732](https://nvd.nist.gov/vuln/detail/CVE-2026-156732) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: xhci: Demote isoch buffer overrun message to d… |
| 2026-12-22 14:20:06 | [CVE-2026-156733](https://nvd.nist.gov/vuln/detail/CVE-2026-156733) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: xhci: Fix ep0 maxpacket update on enabled slot… |
| 2026-12-22 14:20:06 | [CVE-2026-156734](https://nvd.nist.gov/vuln/detail/CVE-2026-156734) |  |  | In the Linux kernel, the following vulnerability has been resolved: xhci: Give back URB under lock in xhci_urb_dequeue(… |
| 2026-12-22 14:20:06 | [CVE-2026-156735](https://nvd.nist.gov/vuln/detail/CVE-2026-156735) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: f_printer: clamp GET_DEVICE_ID pnp_str… |
| 2026-12-22 14:20:06 | [CVE-2026-156736](https://nvd.nist.gov/vuln/detail/CVE-2026-156736) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: f_printer: fix pnp_string use-after-fr… |
| 2026-12-22 14:20:06 | [CVE-2026-156737](https://nvd.nist.gov/vuln/detail/CVE-2026-156737) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: f_fs: Fix mmgrab()/mmdrop() balance. T… |
| 2026-12-22 14:20:06 | [CVE-2026-156730](https://nvd.nist.gov/vuln/detail/CVE-2026-156730) |  |  | In the Linux kernel, the following vulnerability has been resolved: xhci: fix use-after-free for errors mid TD on empty… |
| 2026-12-22 14:20:07 | [CVE-2026-156738](https://nvd.nist.gov/vuln/detail/CVE-2026-156738) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: f_ncm: prevent double-free of OS descr… |
| 2026-12-22 14:20:07 | [CVE-2026-156739](https://nvd.nist.gov/vuln/detail/CVE-2026-156739) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: f_ncm: Fix use-after-free in ncm_wrap_… |
| 2026-12-22 14:20:07 | [CVE-2026-156740](https://nvd.nist.gov/vuln/detail/CVE-2026-156740) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: f_hid: avoid copy_from_user() under ge… |
| 2026-12-22 14:20:07 | [CVE-2026-156741](https://nvd.nist.gov/vuln/detail/CVE-2026-156741) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: f_hid: keep GET_REPORT request across… |
| 2026-12-22 14:20:07 | [CVE-2026-156742](https://nvd.nist.gov/vuln/detail/CVE-2026-156742) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: r8a66597: fix NULL dereference for unm… |
| 2026-12-22 14:20:07 | [CVE-2026-156743](https://nvd.nist.gov/vuln/detail/CVE-2026-156743) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: pch_udc: Disable VBUS work before remo… |
| 2026-12-22 14:20:07 | [CVE-2026-156744](https://nvd.nist.gov/vuln/detail/CVE-2026-156744) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: ncm: validate the NDP chain before par… |
| 2026-12-22 14:20:07 | [CVE-2026-156745](https://nvd.nist.gov/vuln/detail/CVE-2026-156745) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: midi2: copy configfs strings for live… |

_Showing the first 200 of 649 CVEs; see the [full CSV](data/new-cves-2026-12-22T14-21-46-218305Z.csv)._

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
