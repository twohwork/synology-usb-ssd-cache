# USB transport and transfer-size optimization — 2026-12-16

[English overview](../README.md) · [日本語概要](../README.ja.md) · [Technical notes](technical-notes.md)

## Summary

The original USB cache used a JMicron JMS583 in Bulk-Only Transport (BOT) mode with a 120 KiB maximum transfer. On the same DS418, a Realtek RTL9210 in BOT mode and a runtime SCSI maximum transfer of 1024 KiB delivered **307 MiB/s** in a local direct sequential read (up from 231 MiB/s), while removing most of the queue-size restriction imposed on the existing volume by the cache. The cache was disabled, detached and recreated using the existing version-11 hash mapping. No kernel rebuild or persistent DSM UASP setting change was needed for this follow-up.

UASP was tested but not adopted: both tested enclosures experienced command timeouts during UAS initialization, even though short benchmarks subsequently completed. The new BOT configuration passed raw read testing and initial live mapping/counter checks. This is not evidence of long-term reliability, write-path integrity, or a universal configuration for other devices.

## Environment and pre-test state

- Synology DS418 (RTD1296, AArch64), DSM 7.2.1-69057 Update 14, kernel 4.4.302+.
- Same Intel Optane SSD (16 GB nominal, 28,131,328 logical 512-byte sectors) in each enclosure; same SuperSpeed 5 Gbit/s port/controller for the primary comparisons.
- Original bridge: JMicron JMS583 (152d:0583, device revision 0214); alternate bridge: Realtek RTL9210 (0bda:9210, device revision f001).
- Existing LVM/RAID5/Btrfs volume, Flashcache WRITE_AROUND, 13.375 GiB capacity, 64 KiB blocks, 512-way associativity, version 11 / hash mapping 1.
- Before detachment, a cumulative hit rate of 88.66%, 70.14% occupancy (9.382 GiB used), zero replacements and zero reported HDD/SSD I/O errors were observed. Approximately 1.51 million read requests and 2.73 million write requests had been recorded. These reflect the earlier workload with a warm cache, not a controlled comparison of the two enclosures.

The existing cache was disabled to DUMMY and fully detached before handling the USB device or modifying its queue limits. The original live volume mapping, filesystem device membership and RAID health were verified; the cache device was neither mounted nor used as swap, and no DM holders remained. Cache contents were deliberately discarded before recreating the cache.

## Why UASP was not selected

The USB descriptors expose both BOT (interface protocol 0x50, alternate setting 0) and UAS (0x62, alternate setting 1). The kernel had an available UAS module, but the Synology-specific `support_uasp` setting was disabled and its running `/sys/bus/usb/syno_all_usb_uas_enabled` flag was 0. The GPL source's USB storage probe gates the UAS selection through that flag. Temporarily enabling the flag and reconnecting the detached SSD allowed the UAS driver to bind without modifying kernel code or persistent configuration. Switching the flag back and reconnecting restored BOT.

| Observed parameter | BOT (both bridges, default) | UAS (both bridges) |
| --- | ---: | ---: |
| USB link | 5 Gbit/s | 5 Gbit/s |
| SCSI device queue depth | 1 | 30 |
| Maximum transfer | 120 KiB | 512 KiB |
| Discard advertised by raw SSD queue | 0 | 0 |

Initialization observations (not short benchmark failures):

| Bridge / USB controller | Observation |
| --- | --- |
| JMS583, primary controller | READ CAPACITY(16), opcode 0x9e / service action 0x10, timed out; UAS bus reset, disk attached after about 63 s |
| RTL9210, primary controller | READ(10), opcode 0x28, timed out; UAS bus reset, disk attached after about 64 s |
| RTL9210, other controller | INQUIRY (VPD), cache information and capacity-related failures, recovery and a further READ(10) timeout; disk eventually attached after about 80 s |
| RTL9210, primary controller, BOT | Normal disk attachment in about 1.51 s, no new initialization errors |

These observations make a common interaction with the NAS's UAS/host stack plausible; they do not establish its root cause or exclude enclosure firmware and other compatibility factors. A successful driver bind or a six-second benchmark does not establish reliable UASP operation. The original UASP-disabled state was restored. These tests do not establish why Synology chose the default on this model.

The RTL9210 reported a 512-byte physical sector size, while the JMS583 reported 4096 bytes with the same logical sector size and capacity. The bridge's report is not proof of a change to the internal SSD's physical geometry. In this snapshot, RTL9210 also reported device write cache enabled under UAS and disabled under BOT; no write-cache settings were changed. No discard support was advertised by the raw SSD queue in either mode.

## Matched short read benchmarks

All four columns below used `fio` 3.33, local raw-device read-only direct I/O, a 512 MiB region starting 1 GiB into the SSD, one job, six seconds per test. QD1 used psync; QD8 used libaio. The cache was detached. Values are MiB/s, rounded as reported by fio; QD is the requested application I/O depth, not necessarily the number of commands in flight at the SSD.

| Workload | JMS583 BOT (120 KiB) | JMS583 UAS (512 KiB) | RTL9210 BOT (120 KiB) | RTL9210 UAS (512 KiB) |
| --- | ---: | ---: | ---: | ---: |
| Sequential 1 MiB, QD1 | 231 | 286 | 246 | 292 |
| Random 4 KiB, QD1 | 30.6 | 42.3 | 30.7 | 41.9 |
| Random 64 KiB, QD1 | 180 | 180 | 198 | 205 |
| Random 4 KiB, QD8 | 31.1 | 128 | 31.0 | 135 |
| Random 64 KiB, QD8 | 190 | 285 | 213 | 309 |

### Detailed latency, IOPS and CPU telemetry (all 20 short tests)

The following table retains the individual reported results, including the UAS tests as performance references following recovery from initialization timeouts. fio's mean and maximum **total latency** (`lat`) include submission and completion; the P99 and P99.9 values are **completion latency** (`clat`), as printed by fio, not percentiles of total latency. All latencies are in microseconds. CPU is the sum of fio's reported user and system percentages for its single job, not total NAS utilization. Headline bandwidth and IOPS are retained at their reported precision.

| Mode | Workload | MiB/s | IOPS | Mean lat (µs) | P99 clat (µs) | P99.9 clat (µs) | Max lat (µs) | fio CPU (%) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| JMS583 BOT 120 KiB | Seq 1 MiB QD1 | 231 | 231 | 4319.88 | 4621 | 5342 | 6944 | 4.33 |
| JMS583 UAS 512 KiB | Seq 1 MiB QD1 | 286 | 285 | 3492.75 | 3785 | 4178 | 4195 | 9.66 |
| RTL9210 BOT 120 KiB | Seq 1 MiB QD1 | 246 | 245 | 4063.11 | 4424 | 6390 | 6509 | 4.50 |
| RTL9210 UAS 512 KiB | Seq 1 MiB QD1 | 292 | 291 | 3420.65 | 3687 | 3851 | 4117 | 9.83 |
| JMS583 BOT 120 KiB | Rand 4 KiB QD1 | 30.6 | 7841 | 123.66 | 137 | 223 | 7140 | 17.67 |
| JMS583 UAS 512 KiB | Rand 4 KiB QD1 | 42.3 | 10.8k | 88.57 | 102 | 137 | 4192 | 32.00 |
| RTL9210 BOT 120 KiB | Rand 4 KiB QD1 | 30.7 | 7853 | 123.50 | 137 | 221 | 6852 | 17.67 |
| RTL9210 UAS 512 KiB | Rand 4 KiB QD1 | 41.9 | 10.7k | 89.25 | 124 | 137 | 5515 | 31.67 |
| JMS583 BOT 120 KiB | Rand 64 KiB QD1 | 180 | 2881 | 343.03 | 396 | 478 | 6181 | 9.00 |
| JMS583 UAS 512 KiB | Rand 64 KiB QD1 | 180 | 2879 | 343.23 | 396 | 445 | 2024 | 13.67 |
| RTL9210 BOT 120 KiB | Rand 64 KiB QD1 | 198 | 3168 | 311.53 | 343 | 553 | 4923 | 10.17 |
| RTL9210 UAS 512 KiB | Rand 64 KiB QD1 | 205 | 3279 | 300.93 | 326 | 383 | 2416 | 15.50 |
| JMS583 BOT 120 KiB | Rand 4 KiB QD8 | 31.1 | 7952 | 1001.86 | 1991 | 2474 | 8487 | 15.50 |
| JMS583 UAS 512 KiB | Rand 4 KiB QD8 | 128 | 32.8k | 239.90 | 297 | 537 | 18116 | 97.83 |
| RTL9210 BOT 120 KiB | Rand 4 KiB QD8 | 31.0 | 7942 | 1003.21 | 2008 | 2704 | 10386 | 15.50 |
| RTL9210 UAS 512 KiB | Rand 4 KiB QD8 | 135 | 34.5k | 228.40 | 262 | 347 | 1169 | 99.83 |
| JMS583 BOT 120 KiB | Rand 64 KiB QD8 | 190 | 3040 | 2626.83 | 5276 | 6259 | 7308 | 8.16 |
| JMS583 UAS 512 KiB | Rand 64 KiB QD8 | 285 | 4563 | 1748.64 | 1942 | 2278 | 2938 | 22.33 |
| RTL9210 BOT 120 KiB | Rand 64 KiB QD8 | 213 | 3411 | 2340.31 | 4686 | 5538 | 6720 | 9.17 |
| RTL9210 UAS 512 KiB | Rand 64 KiB QD8 | 309 | 4936 | 1616.10 | 1598 | 2769 | 4800 | 25.17 |

These single runs do not establish repeatability or a causal explanation for isolated tail-latency spikes. In particular, a six-second result is not a long-duration stability or worst-case latency test. Both UAS configurations are useful comparative data, not recommended production configurations on this NAS.

All short read tests reported zero fio errors. UAS raised queued random-read throughput substantially; BOT at QD8 still has an underlying device queue depth of one, and increasing application depth mostly adds waiting. For example, RTL9210 4 KiB QD8 achieved about 7,942 IOPS and a mean latency of 1003 µs under BOT versus about 34,500 IOPS and 228 µs under UAS. In the latter test, fio's user + system CPU utilization was about 99.8% for the job, not for the whole NAS. This is not proof of an exclusive CPU bottleneck.

## BOT transfer-size limit

Source inspection of the target kernel's USB-storage code found a default SCSI host limit of 240 sectors (120 KiB). The SuperSpeed increase to 2048 sectors in this Synology tree was guarded for a different SoC configuration. The existing writable SCSI device attribute `/sys/block/<verified-disk>/device/max_sectors` uses sector units (512 bytes here) and updates the queue limit in this build; the queue's `max_sectors_kb` and `max_hw_sectors_kb` use KiB. Changing only the software limit cannot raise it beyond the hardware-limit attribute.

The limit was raised incrementally on the verified, detached RTL9210 SSD, with read-only testing and checks of both queue fields and the kernel log. The following values are observations from that device and kernel, not a guarantee that other bridges can safely accept the same request sizes.

| SCSI limit (sectors) | Transfer limit (KiB) | MiB/s | IOPS | Mean lat (µs) | P99 clat (µs) | P99.9 clat (µs) | Max lat (µs) | fio CPU (%) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 240 | 120 | 246 | 245 | 4063.11 | 4424 | 6390 | 6509 | 4.50 |
| 512 | 256 | 272 | 272 | 3664.14 | 4293 | 12518 | 19700 | 5.67 |
| 1024 | 512 | 301 | 301 | 3315.24 | 3654 | 3884 | 3988 | 5.17 |
| 2048 | 1024 | 307 | 307 | 3250.27 | 3490 | 3720 | 3937 | 4.83 |

Observed underlying block-device request counts:

| Transfer limit (KiB) | Application reads issued | SSD block-device read I/Os reported by fio | Approximate ratio (device / application) |
| ---: | ---: | ---: | ---: |
| 120 | 1475 | 13001 | 8.81 |
| 256 | 1633 | 6393 | 3.91 |
| 512 | 1807 | 3538 | 1.96 |
| 1024 | 1843 | 1805 | 0.98 |

The counts are collected over slightly different accounting windows, so their ratio is approximate, not an exact count of transport commands per application request. The 256 KiB run contained a larger observed latency spike despite improved throughput; there were no reported I/O errors.

The short sequential tests used the same region, runtime, job count and direct-read settings as the preceding comparison. The 1024 KiB case increased sequential throughput 24.8% relative to RTL9210 BOT at its default limit and 32.9% relative to the original JMS583 BOT setup. It was also about 5.1% above the short RTL9210 UAS sequential result (292 MiB/s); UAS remained substantially faster in the queued small/random tests. Fewer block-layer requests were observed for the same application I/O size as the limit increased. The BOT device queue depth remained one.

A subsequent verification at 1024 KiB produced:

| Read test at 1024 KiB limit | Duration | MiB/s | IOPS | Mean lat (µs) | P99 clat (µs) | P99.9 clat (µs) | Max lat (µs) | fio CPU (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Entire SSD, sequential 1 MiB QD1 | 45.115 s | 304 | 304 | 3277.60 | 3589 | 4015 | 7488 | 5.18 |
| Random 64 KiB QD1 | 30.001 s | 199 | 3176 | 310.94 | 334 | 510 | 9789 | 10.13 |
| Random 64 KiB QD8 | 30.003 s | 212 | 3397 | 2350.67 | 4948 | 8455 | 41301 | 9.43 |

The full-device pass read all 13.4 GiB (13,736 application reads). All three tests reported zero fio errors. The longer 64 KiB trials can capture more infrequent latency spikes than the six-second reference tests; the larger maximum value in the QD8 run is an observation, not proof that the transfer-limit setting caused it. No new 4 KiB runs were performed at the 1024 KiB limit.

No new USB reset, transport timeout or I/O error was observed in the kernel log during the BOT reads. These tests did not overwrite data, validate a new write pattern, or prove that existing stored contents were correct. The 64 KiB results are similar to RTL9210's default BOT results; an increased transfer ceiling is not expected to substantially accelerate individual I/Os already below 120 KiB.

## Return to the live volume

The private manager's exact USB identity check correctly rejected the replacement bridge before altering the live volume. With the volume still in the original detached state, only the registered USB identity and corresponding dependency hashes in the local management tools were updated. The strict identity, geometry, mount/holder, backup and journal checks were retained; the original management files were backed up. Simulation self-tests passed, including version-11 transition and interruption tests, before proceeding. They did not execute live DM commands.

The live DUMMY attach and version-11 WRITE_AROUND enable then committed successfully. The origin and upper volume identity, sector ranges, Btrfs membership and RAID5 topology were preserved. Cache geometry remained unchanged (219,136 × 64 KiB, 428 sets × 512 ways), and hash mapping 1 was confirmed.

| Queue | Earlier JMS583 BOT with cache | New RTL9210 BOT with cache |
| --- | ---: | ---: |
| Raw USB SSD | 120 KiB | 1024 KiB |
| Flashcache mapping | 120 KiB | 1024 KiB |
| Filesystem-facing LV | 120 KiB | 1024 KiB |
| RAID5 / linear origin | 1280 KiB | 1280 KiB |

The new cache and upper-LV queues both reported `max_sectors_kb=1024` and `max_hw_sectors_kb=1024`. The upper LV's read-ahead remained 2048 KiB. The maximum request size is 8.53 times the earlier cache-limited value and 80% of the uncached 1280 KiB software limit; this is not a throughput multiplier.

At the initial post-enable snapshot the cache was empty (0.00% occupancy, no reads yet), 135 origin write requests were recorded, Btrfs's five error counters and the Flashcache HDD/SSD error counters were zero, and dirty writeback was zero. These are initial observations only. Actual cache fills/hits and ongoing write-around behavior with the changed bridge and transfer limit require continued monitoring.

## Reproduction boundaries

- These are measurements from a single small Optane SSD, two specific enclosures and one NAS. Not all enclosures, firmware revisions or storage devices support the same transport or large transfer sizes reliably.
- The transfer tuning is a temporary runtime setting. It is lost on USB reconnection or reboot; it was applied only with the cache fully detached, before recreating the mappings. No automatic application or recovery was added.
- Local direct-I/O throughput is not SMB/network or application performance. A warm cache, cold cache, RAID I/O and client caching may produce very different results.
- Cache-disable/detach and mapping changes on a mounted volume remain high-risk. Verify an independently restorable backup and perform isolated trials; never detach a live cache device, bypass identity checks, or retry an interrupted transition blindly.
- The new configuration passed initialization, read-side testing, and initial structural/counter checks, not a complete filesystem scrub, end-to-end data integrity test, crash-recovery test or long-duration run. Unexpected USB hangs, power loss, DSM changes and other NAS models remain unverified.

This is documentation only. No manager source, private identifiers, raw configuration, kernel binaries or turnkey installer is distributed.
