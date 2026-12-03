# New CVEs

Hourly lists of vulnerabilities newly published to the
[National Vulnerability Database](https://nvd.nist.gov/), taken from the
[NVD API](https://nvd.nist.gov/developers/vulnerabilities).
A GitHub Actions workflow runs every hour, fetches the CVEs published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-cves-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-03 10:19 UTC

New CVEs published between 2026-12-03 09:19 UTC and 2026-12-03 10:19 UTC.

[Full CSV](data/new-cves-2026-12-03T10-19-06-688618Z.csv)

| Published (UTC) | CVE | Severity | Score | Description |
| :-------------- | :-- | :------- | ----: | :---------- |
| 2026-12-03 10:17:08 | [CVE-2026-107561](https://nvd.nist.gov/vuln/detail/CVE-2026-107561) | High | 7.7 | A user with permission to test contact points but not to change their protected fields can send a contact point's store… |
| 2026-12-03 10:17:11 | [CVE-2026-108016](https://nvd.nist.gov/vuln/detail/CVE-2026-108016) | Low | 3.7 | HCL BigFix UI is affected by a cryptographic vulnerability where the HTTPS service uses a TLS certificate issued by a d… |
| 2026-12-03 10:17:11 | [CVE-2026-108017](https://nvd.nist.gov/vuln/detail/CVE-2026-108017) | Low | 3.1 | HCL BigFix UI is affected by a Missing Security Header vulnerability where the web interface does not return a Content-… |
| 2026-12-03 10:17:12 | [CVE-2026-137818](https://nvd.nist.gov/vuln/detail/CVE-2026-137818) | Medium | 5.3 | A flaw was found in corosync-qdevice. An unauthenticated remote attacker can cause a Denial of Service (DoS) by sending… |
| 2026-12-03 10:17:13 | [CVE-2026-13438](https://nvd.nist.gov/vuln/detail/CVE-2026-13438) | Medium | 5.4 | When the kubernetesShortURLs feature is enabled, any signed-in user, including one with no organization role, can list,… |
| 2026-12-03 10:17:13 | [CVE-2026-142949](https://nvd.nist.gov/vuln/detail/CVE-2026-142949) |  |  | In the Linux kernel, the following vulnerability has been resolved: tcp: fix NULL pointer dereference when restarting a… |
| 2026-12-03 10:17:14 | [CVE-2026-142950](https://nvd.nist.gov/vuln/detail/CVE-2026-142950) |  |  | In the Linux kernel, the following vulnerability has been resolved: nvme: fix deadlock on nvme_subsystems_lock in nvme_… |
| 2026-12-03 10:17:14 | [CVE-2026-142951](https://nvd.nist.gov/vuln/detail/CVE-2026-142951) |  |  | In the Linux kernel, the following vulnerability has been resolved: sctp: fix skb_over_panic when adding addresses with… |
| 2026-12-03 10:17:15 | [CVE-2026-142952](https://nvd.nist.gov/vuln/detail/CVE-2026-142952) |  |  | In the Linux kernel, the following vulnerability has been resolved: accel/ivpu: Defer recovery until probe completes An… |
| 2026-12-03 10:17:15 | [CVE-2026-142953](https://nvd.nist.gov/vuln/detail/CVE-2026-142953) |  |  | In the Linux kernel, the following vulnerability has been resolved: gpio: mpsse: reject bulk-in endpoints smaller than… |
| 2026-12-03 10:17:15 | [CVE-2026-142954](https://nvd.nist.gov/vuln/detail/CVE-2026-142954) |  |  | In the Linux kernel, the following vulnerability has been resolved: blk-mq: take quiesce_lock when removing a queue fro… |
| 2026-12-03 10:17:16 | [CVE-2026-142955](https://nvd.nist.gov/vuln/detail/CVE-2026-142955) |  |  | In the Linux kernel, the following vulnerability has been resolved: fou: reserve headroom before pushing the encap head… |
| 2026-12-03 10:17:16 | [CVE-2026-142956](https://nvd.nist.gov/vuln/detail/CVE-2026-142956) |  |  | In the Linux kernel, the following vulnerability has been resolved: iio: trigger: Return an error when the trigger has… |
| 2026-12-03 10:17:17 | [CVE-2026-142957](https://nvd.nist.gov/vuln/detail/CVE-2026-142957) |  |  | In the Linux kernel, the following vulnerability has been resolved: iio: temperature: hid-sensor-temperature: Use per-i… |
| 2026-12-03 10:17:17 | [CVE-2026-142958](https://nvd.nist.gov/vuln/detail/CVE-2026-142958) |  |  | In the Linux kernel, the following vulnerability has been resolved: iio: proximity: sx9500: ignore event config writes… |
| 2026-12-03 10:17:17 | [CVE-2026-142959](https://nvd.nist.gov/vuln/detail/CVE-2026-142959) |  |  | In the Linux kernel, the following vulnerability has been resolved: iio: light: tsl2591: don't divide by zero The TSL25… |
| 2026-12-03 10:17:18 | [CVE-2026-142960](https://nvd.nist.gov/vuln/detail/CVE-2026-142960) |  |  | In the Linux kernel, the following vulnerability has been resolved: iio: imu: kmx61: reject duplicate event disable The… |
| 2026-12-03 10:17:18 | [CVE-2026-142961](https://nvd.nist.gov/vuln/detail/CVE-2026-142961) |  |  | In the Linux kernel, the following vulnerability has been resolved: iio: humidity: hid-sensor-humidity: Use per-instanc… |
| 2026-12-03 10:17:18 | [CVE-2026-142962](https://nvd.nist.gov/vuln/detail/CVE-2026-142962) |  |  | In the Linux kernel, the following vulnerability has been resolved: iio: gyro: bmg160: reject duplicate event disable T… |
| 2026-12-03 10:17:18 | [CVE-2026-142963](https://nvd.nist.gov/vuln/detail/CVE-2026-142963) |  |  | In the Linux kernel, the following vulnerability has been resolved: iio: accel: kxsd9: Fix potential use-after-free on… |
| 2026-12-03 10:17:19 | [CVE-2026-142964](https://nvd.nist.gov/vuln/detail/CVE-2026-142964) |  |  | In the Linux kernel, the following vulnerability has been resolved: USB: serial: io_edgeport: fix potential use-after-f… |
| 2026-12-03 10:17:19 | [CVE-2026-142965](https://nvd.nist.gov/vuln/detail/CVE-2026-142965) |  |  | In the Linux kernel, the following vulnerability has been resolved: USB: serial: io_edgeport: fix potential fifo corrup… |
| 2026-12-03 10:17:19 | [CVE-2026-142966](https://nvd.nist.gov/vuln/detail/CVE-2026-142966) |  |  | In the Linux kernel, the following vulnerability has been resolved: USB: serial: io_edgeport: fix potential NULL-deref… |
| 2026-12-03 10:17:19 | [CVE-2026-142967](https://nvd.nist.gov/vuln/detail/CVE-2026-142967) |  |  | In the Linux kernel, the following vulnerability has been resolved: USB: serial: io_edgeport: fix potential close() use… |
| 2026-12-03 10:17:19 | [CVE-2026-142968](https://nvd.nist.gov/vuln/detail/CVE-2026-142968) |  |  | In the Linux kernel, the following vulnerability has been resolved: USB: serial: io_edgeport: fix NULL-deref on early s… |
| 2026-12-03 10:17:19 | [CVE-2026-142969](https://nvd.nist.gov/vuln/detail/CVE-2026-142969) |  |  | In the Linux kernel, the following vulnerability has been resolved: USB: serial: upd78f0730: fix NULL-deref on hangup T… |
| 2026-12-03 10:17:20 | [CVE-2026-142970](https://nvd.nist.gov/vuln/detail/CVE-2026-142970) |  |  | In the Linux kernel, the following vulnerability has been resolved: USB: serial: sierra: validate URB length in instat… |
| 2026-12-03 10:17:20 | [CVE-2026-142971](https://nvd.nist.gov/vuln/detail/CVE-2026-142971) |  |  | In the Linux kernel, the following vulnerability has been resolved: USB: serial: garmin_gps: validate packet data lengt… |
| 2026-12-03 10:17:20 | [CVE-2026-142972](https://nvd.nist.gov/vuln/detail/CVE-2026-142972) |  |  | In the Linux kernel, the following vulnerability has been resolved: drm/amdgpu: fix the error handling of amdgpu_vm_ini… |
| 2026-12-03 10:17:20 | [CVE-2026-142973](https://nvd.nist.gov/vuln/detail/CVE-2026-142973) |  |  | In the Linux kernel, the following vulnerability has been resolved: drm/amdkfd: skip GPUs without a VM when checkpointi… |
| 2026-12-03 10:17:20 | [CVE-2026-142974](https://nvd.nist.gov/vuln/detail/CVE-2026-142974) |  |  | In the Linux kernel, the following vulnerability has been resolved: w1: w1_therm: leave the slaves of other families al… |
| 2026-12-03 10:17:20 | [CVE-2026-142975](https://nvd.nist.gov/vuln/detail/CVE-2026-142975) |  |  | In the Linux kernel, the following vulnerability has been resolved: w1: use the bus mutex for the "rw" file Commit b02f… |
| 2026-12-03 10:17:21 | [CVE-2026-142976](https://nvd.nist.gov/vuln/detail/CVE-2026-142976) |  |  | In the Linux kernel, the following vulnerability has been resolved: w1: remove the master's files before taking its loc… |
| 2026-12-03 10:17:21 | [CVE-2026-142977](https://nvd.nist.gov/vuln/detail/CVE-2026-142977) |  |  | In the Linux kernel, the following vulnerability has been resolved: w1: netlink: drop the slave after the bus is unlock… |
| 2026-12-03 10:17:21 | [CVE-2026-142978](https://nvd.nist.gov/vuln/detail/CVE-2026-142978) |  |  | In the Linux kernel, the following vulnerability has been resolved: w1: ds28e04: use the bus mutex to talk on the bus S… |
| 2026-12-03 10:17:21 | [CVE-2026-142979](https://nvd.nist.gov/vuln/detail/CVE-2026-142979) |  |  | In the Linux kernel, the following vulnerability has been resolved: w1: ds2805: use the bus mutex to talk on the bus Si… |
| 2026-12-03 10:17:21 | [CVE-2026-142980](https://nvd.nist.gov/vuln/detail/CVE-2026-142980) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: dwc3: gadget: Track a timed out End Transfer I… |
| 2026-12-03 10:17:22 | [CVE-2026-142981](https://nvd.nist.gov/vuln/detail/CVE-2026-142981) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: dwc3: gadget: Reset endpoint flags on controll… |
| 2026-12-03 10:17:22 | [CVE-2026-142982](https://nvd.nist.gov/vuln/detail/CVE-2026-142982) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: dwc3: gadget: Reject requests to a disabled en… |
| 2026-12-03 10:17:22 | [CVE-2026-142983](https://nvd.nist.gov/vuln/detail/CVE-2026-142983) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: dwc3: gadget: Recover from End Transfer timeou… |
| 2026-12-03 10:17:22 | [CVE-2026-142984](https://nvd.nist.gov/vuln/detail/CVE-2026-142984) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: u_serial: pin ports while TTYs are ins… |
| 2026-12-03 10:17:22 | [CVE-2026-142985](https://nvd.nist.gov/vuln/detail/CVE-2026-142985) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: u_serial: fix NULL deref in gs_close()… |
| 2026-12-03 10:17:22 | [CVE-2026-142986](https://nvd.nist.gov/vuln/detail/CVE-2026-142986) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: f_midi: fix UAF race during IN request… |
| 2026-12-03 10:17:23 | [CVE-2026-142987](https://nvd.nist.gov/vuln/detail/CVE-2026-142987) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: gadget: f_mass_storage: take filesem in nofua… |
| 2026-12-03 10:17:23 | [CVE-2026-142988](https://nvd.nist.gov/vuln/detail/CVE-2026-142988) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: xhci: disable the correct slot on alloc_dev fa… |
| 2026-12-03 10:17:23 | [CVE-2026-142989](https://nvd.nist.gov/vuln/detail/CVE-2026-142989) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: typec: ucsi: Set ucsi->connector before enabli… |
| 2026-12-03 10:17:23 | [CVE-2026-142990](https://nvd.nist.gov/vuln/detail/CVE-2026-142990) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: usbtest: prevent divide by zero in simple_io()… |
| 2026-12-03 10:17:23 | [CVE-2026-142991](https://nvd.nist.gov/vuln/detail/CVE-2026-142991) |  |  | In the Linux kernel, the following vulnerability has been resolved: usb: typec: nb7vpq904m: Set client data in probe to… |
| 2026-12-03 10:17:24 | [CVE-2026-142993](https://nvd.nist.gov/vuln/detail/CVE-2026-142993) |  |  | In the Linux kernel, the following vulnerability has been resolved: USB: serial: garmin_gps: fix deadlock on reset requ… |
| 2026-12-03 10:17:24 | [CVE-2026-142994](https://nvd.nist.gov/vuln/detail/CVE-2026-142994) |  |  | In the Linux kernel, the following vulnerability has been resolved: thunderbolt: stream: Undo more if the start fails I… |
| 2026-12-03 10:17:24 | [CVE-2026-142995](https://nvd.nist.gov/vuln/detail/CVE-2026-142995) |  |  | In the Linux kernel, the following vulnerability has been resolved: serial: samsung: put the previous baud clock s3c24x… |
| 2026-12-03 10:17:24 | [CVE-2026-142996](https://nvd.nist.gov/vuln/detail/CVE-2026-142996) |  |  | In the Linux kernel, the following vulnerability has been resolved: serial: samsung: don't leak the tty on an RX IRQ s3… |
| 2026-12-03 10:17:24 | [CVE-2026-142997](https://nvd.nist.gov/vuln/detail/CVE-2026-142997) |  |  | In the Linux kernel, the following vulnerability has been resolved: serial: imx: fix the tty reference of the wakeup ev… |
| 2026-12-03 10:17:24 | [CVE-2026-142998](https://nvd.nist.gov/vuln/detail/CVE-2026-142998) |  |  | In the Linux kernel, the following vulnerability has been resolved: serial: fsl_lpuart: fix tty ref of wakeup event To… |
| 2026-12-03 10:17:24 | [CVE-2026-142992](https://nvd.nist.gov/vuln/detail/CVE-2026-142992) |  |  | In the Linux kernel, the following vulnerability has been resolved: USB: serial: oti6858: fix the teardown order in clo… |
| 2026-12-03 10:17:25 | [CVE-2026-142999](https://nvd.nist.gov/vuln/detail/CVE-2026-142999) |  |  | In the Linux kernel, the following vulnerability has been resolved: serial: core: respect runtime PM when sending x_cha… |
| 2026-12-03 10:17:25 | [CVE-2026-143000](https://nvd.nist.gov/vuln/detail/CVE-2026-143000) |  |  | In the Linux kernel, the following vulnerability has been resolved: serial: 8250_lpss: don't divide by 0 above 6.25 Mba… |
| 2026-12-03 10:17:25 | [CVE-2026-143001](https://nvd.nist.gov/vuln/detail/CVE-2026-143001) |  |  | In the Linux kernel, the following vulnerability has been resolved: serial: 8250_exar: check priv->gpio properly priv->… |
| 2026-12-03 10:17:26 | [CVE-2026-143002](https://nvd.nist.gov/vuln/detail/CVE-2026-143002) |  |  | In the Linux kernel, the following vulnerability has been resolved: misc: vmw_vmci: wait for callbacks in event unsubsc… |
| 2026-12-03 10:17:26 | [CVE-2026-143003](https://nvd.nist.gov/vuln/detail/CVE-2026-143003) |  |  | In the Linux kernel, the following vulnerability has been resolved: misc: bcm-vk: fix DMA allocation memory leak bcm_vk… |
| 2026-12-03 10:17:26 | [CVE-2026-143004](https://nvd.nist.gov/vuln/detail/CVE-2026-143004) |  |  | In the Linux kernel, the following vulnerability has been resolved: mei: lb: read the MTU once mei_cldev_mtu() returns… |
| 2026-12-03 10:17:26 | [CVE-2026-143005](https://nvd.nist.gov/vuln/detail/CVE-2026-143005) |  |  | In the Linux kernel, the following vulnerability has been resolved: iio: sx9310: use the data of the I2C table sx9310_c… |
| 2026-12-03 10:17:27 | [CVE-2026-143006](https://nvd.nist.gov/vuln/detail/CVE-2026-143006) |  |  | In the Linux kernel, the following vulnerability has been resolved: iio: hid-sensors: fix a division by zero convert_to… |
| 2026-12-03 10:17:27 | [CVE-2026-143007](https://nvd.nist.gov/vuln/detail/CVE-2026-143007) |  |  | In the Linux kernel, the following vulnerability has been resolved: comedi: ni_660x: don't poll without a DMA channel A… |
| 2026-12-03 10:17:27 | [CVE-2026-143008](https://nvd.nist.gov/vuln/detail/CVE-2026-143008) |  |  | In the Linux kernel, the following vulnerability has been resolved: comedi: fix endless recursion in comedi_event() Whe… |
| 2026-12-03 10:17:27 | [CVE-2026-143009](https://nvd.nist.gov/vuln/detail/CVE-2026-143009) |  |  | In the Linux kernel, the following vulnerability has been resolved: vt: serialise the producers of the flip buffer Typi… |
| 2026-12-03 10:17:27 | [CVE-2026-143010](https://nvd.nist.gov/vuln/detail/CVE-2026-143010) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm-thin: fix data corruption if discard races with… |
| 2026-12-03 10:17:27 | [CVE-2026-143011](https://nvd.nist.gov/vuln/detail/CVE-2026-143011) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm-raid: fix use-after-free in raid_dtr() raid_dtr(… |
| 2026-12-03 10:17:27 | [CVE-2026-143012](https://nvd.nist.gov/vuln/detail/CVE-2026-143012) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm-raid: bound array_position before indexing faile… |
| 2026-12-03 10:17:28 | [CVE-2026-143013](https://nvd.nist.gov/vuln/detail/CVE-2026-143013) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm-integrity: don't recalculate with HMAC because o… |
| 2026-12-03 10:17:28 | [CVE-2026-143014](https://nvd.nist.gov/vuln/detail/CVE-2026-143014) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm-crypt: defer async write submission to write thr… |
| 2026-12-03 10:17:28 | [CVE-2026-143015](https://nvd.nist.gov/vuln/detail/CVE-2026-143015) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm-crypt: reject integrity_key_size with non-authen… |
| 2026-12-03 10:17:28 | [CVE-2026-143016](https://nvd.nist.gov/vuln/detail/CVE-2026-143016) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm-cache: fix NULL pointer dereference on open fail… |
| 2026-12-03 10:17:28 | [CVE-2026-143017](https://nvd.nist.gov/vuln/detail/CVE-2026-143017) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm zoned: do not reclaim a random zone into another… |
| 2026-12-03 10:17:28 | [CVE-2026-143018](https://nvd.nist.gov/vuln/detail/CVE-2026-143018) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm zoned: back off when reclaim cannot make progres… |
| 2026-12-03 10:17:29 | [CVE-2026-143019](https://nvd.nist.gov/vuln/detail/CVE-2026-143019) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm snapshot: fix discard writing into the next COW… |
| 2026-12-03 10:17:29 | [CVE-2026-143020](https://nvd.nist.gov/vuln/detail/CVE-2026-143020) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm snapshot: split discards on chunk boundaries dm-… |
| 2026-12-03 10:17:29 | [CVE-2026-143021](https://nvd.nist.gov/vuln/detail/CVE-2026-143021) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm snapshot: fix discard_granularity unit in snapsh… |
| 2026-12-03 10:17:29 | [CVE-2026-143022](https://nvd.nist.gov/vuln/detail/CVE-2026-143022) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm persistent data: don't leak bufio buffer if find… |
| 2026-12-03 10:17:29 | [CVE-2026-143023](https://nvd.nist.gov/vuln/detail/CVE-2026-143023) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm persistent data: don't ignore writeback errors A… |
| 2026-12-03 10:17:29 | [CVE-2026-143024](https://nvd.nist.gov/vuln/detail/CVE-2026-143024) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm-sysfs: fix misbehavior if kobject_init_and_add f… |
| 2026-12-03 10:17:30 | [CVE-2026-143025](https://nvd.nist.gov/vuln/detail/CVE-2026-143025) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm-pcache: do not advance dirty_tail after backing… |
| 2026-12-03 10:17:30 | [CVE-2026-143026](https://nvd.nist.gov/vuln/detail/CVE-2026-143026) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm mpath: fix buffer overflow in parse_hw_handler()… |
| 2026-12-03 10:17:30 | [CVE-2026-143027](https://nvd.nist.gov/vuln/detail/CVE-2026-143027) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm cache: reject kcopyd client destory if it setup… |
| 2026-12-03 10:17:30 | [CVE-2026-143028](https://nvd.nist.gov/vuln/detail/CVE-2026-143028) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm: fix use-after-free when dm_get_device() widens… |
| 2026-12-03 10:17:30 | [CVE-2026-143029](https://nvd.nist.gov/vuln/detail/CVE-2026-143029) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm: fix infinite loop in dm_blk_do_report_zones() I… |
| 2026-12-03 10:17:30 | [CVE-2026-143030](https://nvd.nist.gov/vuln/detail/CVE-2026-143030) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm: avoid double-dropping the zone reset submission… |
| 2026-12-03 10:17:30 | [CVE-2026-143031](https://nvd.nist.gov/vuln/detail/CVE-2026-143031) |  |  | In the Linux kernel, the following vulnerability has been resolved: dm log userspace: drop the device reference on erro… |
| 2026-12-03 10:17:31 | [CVE-2026-143032](https://nvd.nist.gov/vuln/detail/CVE-2026-143032) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: don't write back through O_DIRECT hand… |
| 2026-12-03 10:17:31 | [CVE-2026-143033](https://nvd.nist.gov/vuln/detail/CVE-2026-143033) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: don't retry failed writes forever rega… |
| 2026-12-03 10:17:31 | [CVE-2026-143034](https://nvd.nist.gov/vuln/detail/CVE-2026-143034) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: don't give up writeback on the first r… |
| 2026-12-03 10:17:31 | [CVE-2026-143035](https://nvd.nist.gov/vuln/detail/CVE-2026-143035) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: validate descriptor headers before que… |
| 2026-12-03 10:17:31 | [CVE-2026-143036](https://nvd.nist.gov/vuln/detail/CVE-2026-143036) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: skip NULL channel in __cifs_put_smb_se… |
| 2026-12-03 10:17:31 | [CVE-2026-143037](https://nvd.nist.gov/vuln/detail/CVE-2026-143037) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: retry writes that couldn't be issued d… |
| 2026-12-03 10:17:31 | [CVE-2026-143038](https://nvd.nist.gov/vuln/detail/CVE-2026-143038) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: retry writeback on interrupts and allo… |
| 2026-12-03 10:17:32 | [CVE-2026-143039](https://nvd.nist.gov/vuln/detail/CVE-2026-143039) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: let umount -f abort retried reads and… |
| 2026-12-03 10:17:32 | [CVE-2026-143040](https://nvd.nist.gov/vuln/detail/CVE-2026-143040) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: issue writes from a worker if the task… |
| 2026-12-03 10:17:32 | [CVE-2026-143041](https://nvd.nist.gov/vuln/detail/CVE-2026-143041) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: hold the inode across cifs_oplock_brea… |
| 2026-12-03 10:17:32 | [CVE-2026-143042](https://nvd.nist.gov/vuln/detail/CVE-2026-143042) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: hold server ref while queueing reconne… |
| 2026-12-03 10:17:32 | [CVE-2026-143043](https://nvd.nist.gov/vuln/detail/CVE-2026-143043) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: fix out-of-bounds read in dfs_parse_ta… |
| 2026-12-03 10:17:32 | [CVE-2026-143044](https://nvd.nist.gov/vuln/detail/CVE-2026-143044) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: fix OOB write when compounding SMB2_IO… |
| 2026-12-03 10:17:32 | [CVE-2026-143045](https://nvd.nist.gov/vuln/detail/CVE-2026-143045) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: don't block dying tasks waiting for wr… |
| 2026-12-03 10:17:33 | [CVE-2026-143046](https://nvd.nist.gov/vuln/detail/CVE-2026-143046) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: compare owner and group SIDs using the… |
| 2026-12-03 10:17:33 | [CVE-2026-143047](https://nvd.nist.gov/vuln/detail/CVE-2026-143047) |  |  | In the Linux kernel, the following vulnerability has been resolved: smb: client: bound invalid NTLMSSP signature diagno… |
| 2026-12-03 10:17:33 | [CVE-2026-143048](https://nvd.nist.gov/vuln/detail/CVE-2026-143048) |  |  | In the Linux kernel, the following vulnerability has been resolved: ovl: do not allow nfs_export with data-only layers… |
| 2026-12-03 10:17:33 | [CVE-2026-143049](https://nvd.nist.gov/vuln/detail/CVE-2026-143049) |  |  | In the Linux kernel, the following vulnerability has been resolved: ovl: return EIO if the lowerdata is missing The dat… |
| 2026-12-03 10:17:33 | [CVE-2026-143050](https://nvd.nist.gov/vuln/detail/CVE-2026-143050) |  |  | In the Linux kernel, the following vulnerability has been resolved: ovl: reject different lower idmaps on the same fs O… |
| 2026-12-03 10:17:33 | [CVE-2026-143051](https://nvd.nist.gov/vuln/detail/CVE-2026-143051) |  |  | In the Linux kernel, the following vulnerability has been resolved: ovl: fix leak of lowerdata redirect on ovl_get_inod… |
| 2026-12-03 10:17:33 | [CVE-2026-143052](https://nvd.nist.gov/vuln/detail/CVE-2026-143052) |  |  | In the Linux kernel, the following vulnerability has been resolved: ovl: do not read the flags of a put upper dentry in… |
| 2026-12-03 10:17:34 | [CVE-2026-143053](https://nvd.nist.gov/vuln/detail/CVE-2026-143053) |  |  | In the Linux kernel, the following vulnerability has been resolved: gpiolib: synchronize updates of descriptor labels d… |
| 2026-12-03 10:17:34 | [CVE-2026-143054](https://nvd.nist.gov/vuln/detail/CVE-2026-143054) |  |  | In the Linux kernel, the following vulnerability has been resolved: gpio: virtuser: remove the debugfs files before fre… |
| 2026-12-03 10:17:34 | [CVE-2026-143055](https://nvd.nist.gov/vuln/detail/CVE-2026-143055) |  |  | In the Linux kernel, the following vulnerability has been resolved: gpio: virtuser: fix interrupt leak and UAF When con… |
| 2026-12-03 10:17:34 | [CVE-2026-143056](https://nvd.nist.gov/vuln/detail/CVE-2026-143056) |  |  | In the Linux kernel, the following vulnerability has been resolved: gpio: sodaville: fix use-after-free bug when regist… |
| 2026-12-03 10:17:34 | [CVE-2026-143057](https://nvd.nist.gov/vuln/detail/CVE-2026-143057) |  |  | In the Linux kernel, the following vulnerability has been resolved: gpio: shared: fix a race in shared desc release pat… |
| 2026-12-03 10:17:34 | [CVE-2026-143058](https://nvd.nist.gov/vuln/detail/CVE-2026-143058) |  |  | In the Linux kernel, the following vulnerability has been resolved: gpio: brcmstb: fix UAF after IRQ domain setup failu… |
| 2026-12-03 10:17:35 | [CVE-2026-143059](https://nvd.nist.gov/vuln/detail/CVE-2026-143059) |  |  | In the Linux kernel, the following vulnerability has been resolved: gpio: aspeed: Clear only the acked line's G4 interr… |
| 2026-12-03 10:17:35 | [CVE-2026-143060](https://nvd.nist.gov/vuln/detail/CVE-2026-143060) |  |  | In the Linux kernel, the following vulnerability has been resolved: ksmbd: evaluate the DACL in order for explicit acce… |
| 2026-12-03 10:17:35 | [CVE-2026-143061](https://nvd.nist.gov/vuln/detail/CVE-2026-143061) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: mac80211: bound pending OCB station allocatio… |
| 2026-12-03 10:17:35 | [CVE-2026-143062](https://nvd.nist.gov/vuln/detail/CVE-2026-143062) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: mac80211: bound pending IBSS station allocati… |
| 2026-12-03 10:17:35 | [CVE-2026-143063](https://nvd.nist.gov/vuln/detail/CVE-2026-143063) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: mac80211: fix use-after-free on TTLM disconne… |
| 2026-12-03 10:17:36 | [CVE-2026-143064](https://nvd.nist.gov/vuln/detail/CVE-2026-143064) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: mac80211: reject invalid EHT guard intervals… |
| 2026-12-03 10:17:36 | [CVE-2026-143065](https://nvd.nist.gov/vuln/detail/CVE-2026-143065) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: mac80211: recheck the OCB station limit befor… |
| 2026-12-03 10:17:36 | [CVE-2026-143066](https://nvd.nist.gov/vuln/detail/CVE-2026-143066) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: mac80211: recheck the IBSS station limit befo… |
| 2026-12-03 10:17:36 | [CVE-2026-143067](https://nvd.nist.gov/vuln/detail/CVE-2026-143067) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: mac80211: recheck injected headers after remo… |
| 2026-12-03 10:17:36 | [CVE-2026-143068](https://nvd.nist.gov/vuln/detail/CVE-2026-143068) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: mac80211: drain link readers before stopping… |
| 2026-12-03 10:17:36 | [CVE-2026-143069](https://nvd.nist.gov/vuln/detail/CVE-2026-143069) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: mac80211: fix use-after-free when MLO link se… |
| 2026-12-03 10:17:36 | [CVE-2026-143070](https://nvd.nist.gov/vuln/detail/CVE-2026-143070) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: cfg80211: preserve mesh A-MSDU lengths when a… |
| 2026-12-03 10:17:37 | [CVE-2026-143071](https://nvd.nist.gov/vuln/detail/CVE-2026-143071) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: cfg80211: release rejected nontransmitted BSS… |
| 2026-12-03 10:17:37 | [CVE-2026-143072](https://nvd.nist.gov/vuln/detail/CVE-2026-143072) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: nxpwifi: validate scan response TLV sizes bef… |
| 2026-12-03 10:17:37 | [CVE-2026-143073](https://nvd.nist.gov/vuln/detail/CVE-2026-143073) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: mac80211_hwsim: ignore non-generic netlink re… |
| 2026-12-03 10:17:37 | [CVE-2026-143074](https://nvd.nist.gov/vuln/detail/CVE-2026-143074) |  |  | In the Linux kernel, the following vulnerability has been resolved: wifi: ath9k_htc: do not start ANI before the first… |
| 2026-12-03 10:17:37 | [CVE-2026-143075](https://nvd.nist.gov/vuln/detail/CVE-2026-143075) |  |  | In the Linux kernel, the following vulnerability has been resolved: tracing/probes: Fix BTF bitfield parsing and out-of… |
| 2026-12-03 10:17:37 | [CVE-2026-143076](https://nvd.nist.gov/vuln/detail/CVE-2026-143076) |  |  | In the Linux kernel, the following vulnerability has been resolved: tracing/probes: Check enabled and busy state before… |
| 2026-12-03 10:17:38 | [CVE-2026-143077](https://nvd.nist.gov/vuln/detail/CVE-2026-143077) |  |  | In the Linux kernel, the following vulnerability has been resolved: LoongArch: KVM: Clear device pointer in irqchip des… |
| 2026-12-03 10:17:38 | [CVE-2026-143078](https://nvd.nist.gov/vuln/detail/CVE-2026-143078) |  |  | In the Linux kernel, the following vulnerability has been resolved: LoongArch: kexec_file: Fix elf_headers memory leak… |
| 2026-12-03 10:17:38 | [CVE-2026-143079](https://nvd.nist.gov/vuln/detail/CVE-2026-143079) |  |  | In the Linux kernel, the following vulnerability has been resolved: LoongArch: kexec_file: Fix a modified cmdline leak… |
| 2026-12-03 10:17:38 | [CVE-2026-143080](https://nvd.nist.gov/vuln/detail/CVE-2026-143080) |  |  | In the Linux kernel, the following vulnerability has been resolved: ksmbd: refuse reauthentication of an expired sessio… |
| 2026-12-03 10:17:38 | [CVE-2026-143081](https://nvd.nist.gov/vuln/detail/CVE-2026-143081) |  |  | In the Linux kernel, the following vulnerability has been resolved: sctp: reset stored flag for each association sctp_s… |
| 2026-12-03 10:17:38 | [CVE-2026-143082](https://nvd.nist.gov/vuln/detail/CVE-2026-143082) |  |  | In the Linux kernel, the following vulnerability has been resolved: sctp: fix I-FORWARD-TSN handling of fragments on ot… |
| 2026-12-03 10:17:38 | [CVE-2026-143083](https://nvd.nist.gov/vuln/detail/CVE-2026-143083) |  |  | In the Linux kernel, the following vulnerability has been resolved: sctp: avoid requeueing pending control chunks The T… |
| 2026-12-03 10:17:39 | [CVE-2026-143084](https://nvd.nist.gov/vuln/detail/CVE-2026-143084) |  |  | In the Linux kernel, the following vulnerability has been resolved: sctp: abort unordered partial delivery when its mes… |
| 2026-12-03 10:17:39 | [CVE-2026-143085](https://nvd.nist.gov/vuln/detail/CVE-2026-143085) |  |  | In the Linux kernel, the following vulnerability has been resolved: sched_ext: Fix stale pick when the donor changes du… |
| 2026-12-03 10:17:39 | [CVE-2026-143086](https://nvd.nist.gov/vuln/detail/CVE-2026-143086) |  |  | In the Linux kernel, the following vulnerability has been resolved: sched/core: Fix cpuset_mutex double unlock in __sch… |
| 2026-12-03 10:17:39 | [CVE-2026-143087](https://nvd.nist.gov/vuln/detail/CVE-2026-143087) |  |  | In the Linux kernel, the following vulnerability has been resolved: sched/uclamp: Reject clamp values above SCHED_CAPAC… |
| 2026-12-03 10:17:39 | [CVE-2026-143088](https://nvd.nist.gov/vuln/detail/CVE-2026-143088) |  |  | In the Linux kernel, the following vulnerability has been resolved: hwmon: (scmi) Check channel config allocation scmi_… |
| 2026-12-03 10:17:39 | [CVE-2026-143089](https://nvd.nist.gov/vuln/detail/CVE-2026-143089) |  |  | In the Linux kernel, the following vulnerability has been resolved: xen/pvcalls: destroy the per-socket workqueue on re… |
| 2026-12-03 10:17:40 | [CVE-2026-143090](https://nvd.nist.gov/vuln/detail/CVE-2026-143090) |  |  | In the Linux kernel, the following vulnerability has been resolved: xen/pvcalls: unwind pvcalls_new_active_socket() ste… |
| 2026-12-03 10:17:40 | [CVE-2026-143091](https://nvd.nist.gov/vuln/detail/CVE-2026-143091) |  |  | In the Linux kernel, the following vulnerability has been resolved: xen/privcmd: fix double free when an irqfd is shut… |
| 2026-12-03 10:17:40 | [CVE-2026-143092](https://nvd.nist.gov/vuln/detail/CVE-2026-143092) |  |  | In the Linux kernel, the following vulnerability has been resolved: xen/gntdev: fix deadlock between map ioctl and mmap… |
| 2026-12-03 10:17:40 | [CVE-2026-143093](https://nvd.nist.gov/vuln/detail/CVE-2026-143093) |  |  | In the Linux kernel, the following vulnerability has been resolved: x86/mm: Ensure write visibility during LDT installa… |
| 2026-12-03 10:17:40 | [CVE-2026-143094](https://nvd.nist.gov/vuln/detail/CVE-2026-143094) |  |  | In the Linux kernel, the following vulnerability has been resolved: spi: tegra210-quad: Unmap DMA buffers on transfer t… |
| 2026-12-03 10:17:40 | [CVE-2026-143095](https://nvd.nist.gov/vuln/detail/CVE-2026-143095) |  |  | In the Linux kernel, the following vulnerability has been resolved: spi: tegra210-quad: Track DMA mapping state tegra_q… |
| 2026-12-03 10:17:41 | [CVE-2026-143096](https://nvd.nist.gov/vuln/detail/CVE-2026-143096) |  |  | In the Linux kernel, the following vulnerability has been resolved: spi: axi-spi-engine: Start the program length at ze… |
| 2026-12-03 10:17:41 | [CVE-2026-143097](https://nvd.nist.gov/vuln/detail/CVE-2026-143097) |  |  | In the Linux kernel, the following vulnerability has been resolved: tpm: flush timeout work outside buffer_mutex to avo… |
| 2026-12-03 10:17:41 | [CVE-2026-143098](https://nvd.nist.gov/vuln/detail/CVE-2026-143098) |  |  | In the Linux kernel, the following vulnerability has been resolved: tpm: eventlog: check the payload size before readin… |
| 2026-12-03 10:17:41 | [CVE-2026-143099](https://nvd.nist.gov/vuln/detail/CVE-2026-143099) |  |  | In the Linux kernel, the following vulnerability has been resolved: SUNRPC: Fix TCP-with-TLS transport class identifica… |
| 2026-12-03 10:17:41 | [CVE-2026-143100](https://nvd.nist.gov/vuln/detail/CVE-2026-143100) |  |  | In the Linux kernel, the following vulnerability has been resolved: software node: only let the owner release a managed… |
| 2026-12-03 10:17:41 | [CVE-2026-143101](https://nvd.nist.gov/vuln/detail/CVE-2026-143101) |  |  | In the Linux kernel, the following vulnerability has been resolved: arm64: suspend: Save GCS state over suspend GCSCRE0… |
| 2026-12-03 10:17:41 | [CVE-2026-143102](https://nvd.nist.gov/vuln/detail/CVE-2026-143102) |  |  | In the Linux kernel, the following vulnerability has been resolved: arm64: kexec_file: Do not use CMA for images with a… |
| 2026-12-03 10:17:42 | [CVE-2026-143103](https://nvd.nist.gov/vuln/detail/CVE-2026-143103) |  |  | In the Linux kernel, the following vulnerability has been resolved: arm64: hugetlb: Prevent write fault livelocks on st… |
| 2026-12-03 10:17:42 | [CVE-2026-143104](https://nvd.nist.gov/vuln/detail/CVE-2026-143104) |  |  | In the Linux kernel, the following vulnerability has been resolved: arm64/gcs: Ignore attempts to change GCS mode durin… |
| 2026-12-03 10:17:42 | [CVE-2026-143105](https://nvd.nist.gov/vuln/detail/CVE-2026-143105) |  |  | In the Linux kernel, the following vulnerability has been resolved: fs: don't strand I_METADATA_WRITEBACK inodes outsid… |
| 2026-12-03 10:17:42 | [CVE-2026-143106](https://nvd.nist.gov/vuln/detail/CVE-2026-143106) |  |  | In the Linux kernel, the following vulnerability has been resolved: fs/splice: clamp an over-reported write_iter result… |
| 2026-12-03 10:17:42 | [CVE-2026-143107](https://nvd.nist.gov/vuln/detail/CVE-2026-143107) |  |  | In the Linux kernel, the following vulnerability has been resolved: fs/proc: fix the write length returned by proc_sys_… |
| 2026-12-03 10:17:42 | [CVE-2026-143108](https://nvd.nist.gov/vuln/detail/CVE-2026-143108) |  |  | In the Linux kernel, the following vulnerability has been resolved: fs/adfs: bound directory entry name length in adfs_… |
| 2026-12-03 10:17:42 | [CVE-2026-143109](https://nvd.nist.gov/vuln/detail/CVE-2026-143109) |  |  | In the Linux kernel, the following vulnerability has been resolved: dcache: let umount find a disconnected ex-mountpoin… |
| 2026-12-03 10:17:43 | [CVE-2026-143110](https://nvd.nist.gov/vuln/detail/CVE-2026-143110) |  |  | In the Linux kernel, the following vulnerability has been resolved: dcache: wait for a racing eviction of a secondary r… |
| 2026-12-03 10:17:43 | [CVE-2026-143111](https://nvd.nist.gov/vuln/detail/CVE-2026-143111) |  |  | In the Linux kernel, the following vulnerability has been resolved: dcache: let d_invalidate() wait for a d_set_mounted… |
| 2026-12-03 10:17:43 | [CVE-2026-143112](https://nvd.nist.gov/vuln/detail/CVE-2026-143112) |  |  | In the Linux kernel, the following vulnerability has been resolved: crypto: essiv - fix use-after-free in AEAD path The… |
| 2026-12-03 10:17:43 | [CVE-2026-143113](https://nvd.nist.gov/vuln/detail/CVE-2026-143113) |  |  | In the Linux kernel, the following vulnerability has been resolved: crypto: caam - reject overlong RSA CRT parameters c… |
| 2026-12-03 10:17:43 | [CVE-2026-143114](https://nvd.nist.gov/vuln/detail/CVE-2026-143114) |  |  | In the Linux kernel, the following vulnerability has been resolved: cgroup: arm the notify timer only while the file ex… |
| 2026-12-03 10:17:43 | [CVE-2026-143115](https://nvd.nist.gov/vuln/detail/CVE-2026-143115) |  |  | In the Linux kernel, the following vulnerability has been resolved: cgroup/freezer: Fix exiting tasks left frozen forev… |
| 2026-12-03 10:17:44 | [CVE-2026-143117](https://nvd.nist.gov/vuln/detail/CVE-2026-143117) |  |  | In the Linux kernel, the following vulnerability has been resolved: cgroup/cpuset: Don't revive invalid partition witho… |
| 2026-12-03 10:17:44 | [CVE-2026-143118](https://nvd.nist.gov/vuln/detail/CVE-2026-143118) |  |  | In the Linux kernel, the following vulnerability has been resolved: Bluetooth: L2CAP: Keep recvmsg from resuming a clos… |
| 2026-12-03 10:17:44 | [CVE-2026-143119](https://nvd.nist.gov/vuln/detail/CVE-2026-143119) |  |  | In the Linux kernel, the following vulnerability has been resolved: Bluetooth: hci_qca: fix use-after-free in ibs debug… |
| 2026-12-03 10:17:44 | [CVE-2026-143120](https://nvd.nist.gov/vuln/detail/CVE-2026-143120) |  |  | In the Linux kernel, the following vulnerability has been resolved: Bluetooth: btusb: fix use-after-free in force_poll_… |
| 2026-12-03 10:17:44 | [CVE-2026-143121](https://nvd.nist.gov/vuln/detail/CVE-2026-143121) |  |  | In the Linux kernel, the following vulnerability has been resolved: power: sequencing: pcie-m2: fix use-after-free in p… |
| 2026-12-03 10:17:44 | [CVE-2026-143122](https://nvd.nist.gov/vuln/detail/CVE-2026-143122) |  |  | In the Linux kernel, the following vulnerability has been resolved: perf/core: Do not resurrect cpuctx->cgrp after last… |
| 2026-12-03 10:17:44 | [CVE-2026-143116](https://nvd.nist.gov/vuln/detail/CVE-2026-143116) |  |  | In the Linux kernel, the following vulnerability has been resolved: cgroup/freezer: walk exiting tasks in the v1 freeze… |
| 2026-12-03 10:17:45 | [CVE-2026-143123](https://nvd.nist.gov/vuln/detail/CVE-2026-143123) |  |  | In the Linux kernel, the following vulnerability has been resolved: openvswitch: advance by the real header length in g… |
| 2026-12-03 10:17:45 | [CVE-2026-143124](https://nvd.nist.gov/vuln/detail/CVE-2026-143124) |  |  | In the Linux kernel, the following vulnerability has been resolved: ntfs: open the index allocation before reading or w… |
| 2026-12-03 10:17:45 | [CVE-2026-143125](https://nvd.nist.gov/vuln/detail/CVE-2026-143125) |  |  | In the Linux kernel, the following vulnerability has been resolved: ntfs: do not read an index block outside $INDEX_ALL… |
| 2026-12-03 10:17:45 | [CVE-2026-143126](https://nvd.nist.gov/vuln/detail/CVE-2026-143126) |  |  | In the Linux kernel, the following vulnerability has been resolved: ntfs: check the file name against the key length of… |
| 2026-12-03 10:17:45 | [CVE-2026-143127](https://nvd.nist.gov/vuln/detail/CVE-2026-143127) |  |  | In the Linux kernel, the following vulnerability has been resolved: NFSv4: Prevent indefinite waits for out-of-order OP… |
| 2026-12-03 10:17:45 | [CVE-2026-143128](https://nvd.nist.gov/vuln/detail/CVE-2026-143128) |  |  | In the Linux kernel, the following vulnerability has been resolved: net: wait for in-flight device unregistrations befo… |
| 2026-12-03 10:17:45 | [CVE-2026-143129](https://nvd.nist.gov/vuln/detail/CVE-2026-143129) |  |  | In the Linux kernel, the following vulnerability has been resolved: net/sched: act_ife: require a full Ethernet header… |
| 2026-12-03 10:17:46 | [CVE-2026-143130](https://nvd.nist.gov/vuln/detail/CVE-2026-143130) |  |  | In the Linux kernel, the following vulnerability has been resolved: net/sched: act_ife: encode configured zero metadata… |
| 2026-12-03 10:17:46 | [CVE-2026-143131](https://nvd.nist.gov/vuln/detail/CVE-2026-143131) |  |  | In the Linux kernel, the following vulnerability has been resolved: net/sched: sch_teql: reject qdiscs from another net… |
| 2026-12-03 10:17:46 | [CVE-2026-143132](https://nvd.nist.gov/vuln/detail/CVE-2026-143132) |  |  | In the Linux kernel, the following vulnerability has been resolved: netfs: don't hang a read whose retry is abandoned W… |
| 2026-12-03 10:17:46 | [CVE-2026-143133](https://nvd.nist.gov/vuln/detail/CVE-2026-143133) |  |  | In the Linux kernel, the following vulnerability has been resolved: netfs: preserve prepare_write errno on reissue prep… |
| 2026-12-03 10:17:46 | [CVE-2026-143134](https://nvd.nist.gov/vuln/detail/CVE-2026-143134) |  |  | In the Linux kernel, the following vulnerability has been resolved: netfilter: xt_recent: do not call remove_proc_entry… |
| 2026-12-03 10:17:47 | [CVE-2026-143135](https://nvd.nist.gov/vuln/detail/CVE-2026-143135) |  |  | In the Linux kernel, the following vulnerability has been resolved: netfilter: nf_dup: preserve guard across NFQUEUE re… |
| 2026-12-03 10:17:47 | [CVE-2026-143136](https://nvd.nist.gov/vuln/detail/CVE-2026-143136) |  |  | In the Linux kernel, the following vulnerability has been resolved: net: gro: invalidate frag0 after a pull Since commi… |
| 2026-12-03 10:17:47 | [CVE-2026-143137](https://nvd.nist.gov/vuln/detail/CVE-2026-143137) |  |  | In the Linux kernel, the following vulnerability has been resolved: net: gro: do not undo remote checksum offload on me… |
| 2026-12-03 10:17:47 | [CVE-2026-143138](https://nvd.nist.gov/vuln/detail/CVE-2026-143138) |  |  | In the Linux kernel, the following vulnerability has been resolved: net: gro: avoid parsing headers from shared fragmen… |
| 2026-12-03 10:17:47 | [CVE-2026-143139](https://nvd.nist.gov/vuln/detail/CVE-2026-143139) |  |  | In the Linux kernel, the following vulnerability has been resolved: hv_sock: Report no unread data before a channel is… |
| 2026-12-03 10:17:47 | [CVE-2026-143140](https://nvd.nist.gov/vuln/detail/CVE-2026-143140) |  |  | In the Linux kernel, the following vulnerability has been resolved: hv_netvsc: Stop PPI parsing on invalid metadata rnd… |
| 2026-12-03 10:17:48 | [CVE-2026-143141](https://nvd.nist.gov/vuln/detail/CVE-2026-143141) |  |  | In the Linux kernel, the following vulnerability has been resolved: gtp: free the skb after handling an echo response g… |
| 2026-12-03 10:17:48 | [CVE-2026-143142](https://nvd.nist.gov/vuln/detail/CVE-2026-143142) |  |  | In the Linux kernel, the following vulnerability has been resolved: ipvs: fix protocol data lifetime during namespace t… |
| 2026-12-03 10:17:48 | [CVE-2026-143143](https://nvd.nist.gov/vuln/detail/CVE-2026-143143) |  |  | In the Linux kernel, the following vulnerability has been resolved: ipvs: Defer application parent freeing until after… |

_Showing the first 200 of 461 CVEs; see the [full CSV](data/new-cves-2026-12-03T10-19-06-688618Z.csv)._

## Data source

Data comes from the [NVD API](https://nvd.nist.gov/developers/vulnerabilities),
provided by the National Institute of Standards and Technology (NIST). NVD data
is in the public domain. CVE identifiers are assigned by the
[CVE Program](https://www.cve.org/), operated by MITRE.

This product uses data from the NVD API but is not endorsed or certified by the NVD.
