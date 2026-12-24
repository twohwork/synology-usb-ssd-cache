# Unofficial USB SSD caching on Synology NAS

[日本語](README.ja.md) · [Technical notes and reproduction approach](docs/technical-notes.md)

An experimental, documentation-only project demonstrating read caching on a Synology NAS without native SSD cache support, using Synology's GPL-released Flashcache code and Linux Device Mapper. A USB-connected SSD is used directly as the cache device; no internal HDD bay is consumed.

**This is a technical case study, not an installer or a supported product.** There are no downloadable kernel modules, management scripts, or automatic installation tools in this repository.

## What was demonstrated

- Build Synology's Flashcache modules for the target NAS kernel.
- Insert a pass-through (DUMMY) target below an existing LVM volume without unmounting its filesystem.
- Enable and disable a USB SSD in WRITE_AROUND mode, and restore the original linear mapping.
- Keep persistent LVM metadata unchanged. The design does not rely on making DSM believe the USB SSD is an internal drive.
- Improve cache utilization by selecting the existing block-level hash mapping (cache format/version 11), without rebuilding the driver.
- Compare USB mass-storage transports and bridge chips, then reduce the BOT transfer-size bottleneck with an existing runtime SCSI queue control.

## Architecture

```text
Before:  Filesystem -> existing LVM volume -> RAID
After:   Filesystem -> existing LVM volume -> Flashcache
                                                |      |
                                         linear origin USB SSD
                                                |
                                               RAID
```

The original logical volume remains the filesystem-facing device. The additional origin mapping represents exactly the original sector range. In writearound mode, the origin remains authoritative for writes and SSD contents are disposable read copies. This does not eliminate risks from kernel bugs, wrong mappings, USB hangs, or storage-management operations.

## Reference environment

| Item | Tested configuration |
| --- | --- |
| NAS | Synology DS418, RTD1296 / AArch64 |
| DSM | 7.2.1-69057 Update 14 |
| Kernel | 4.4.302+ |
| Origin | Mounted Btrfs volume on LVM and RAID5, approximately 7 TiB |
| Cache device | USB-connected Intel Optane (16 GB nominal); since 2026-12-24, two SSDs in a Device Mapper stripe |
| USB enclosure bridge | Originally JMicron JMS583 (152d:0583); from 2026-12-16, Realtek RTL9210 (0bda:9210); since 2026-12-24, two RTL9210C enclosures via a GL3510 hub. SuperSpeed 5 Gbit/s, BOT, runtime 1024 KiB maximum transfer |
| Network | SMB Multichannel enabled on the DS418's dual Gigabit Ethernet interfaces |
| Mode | WRITE_AROUND |
| Usable cache | Originally 13.375 GiB; since 2026-12-24, 26.750 GiB |
| Block size / associativity | 64 KiB / 512 |
| Cache format | Version 11, hash mapping 1, LRU |

Only this NAS/DSM combination and the specific tested enclosures were used in production. The architecture may be applicable elsewhere, but other NAS models, kernel ABIs and volume layouts require independent validation.

## Results

### Controlled conflict test

Four distinct 32 MiB regions separated by one cache capacity were read twice using an isolated sparse loop-backed origin and the same USB SSD. All test-data comparisons passed.

| Second read of 128 MiB | Version 10 | Version 11 |
| --- | ---: | ---: |
| Cache hits / requests | 0 / 2,048 | 2,048 / 2,048 |
| Origin read requests | 2,048 | 0 |
| Replacements | 2,048 | 0 |

This is a deliberately constructed conflict workload, not a general throughput benchmark.

### Set utilization during real use

| Metric | Version 10 | Version 11 |
| --- | ---: | ---: |
| Occupancy | 27.01% | 27.32% |
| Valid blocks | 59,181 | 59,857 |
| Full sets (out of 428) | 43 | 0 |
| Empty sets | 36 | 0 |
| Standard deviation (blocks per set) | 151.27 | 8.97 |

At a similar cache occupancy, the standard deviation decreased by approximately 94%. Version 10 accumulated over 33,000 replacements; version 11 still reported zero replacements at 27.32% occupancy. These production observations were taken during different workloads and are not a matched A/B benchmark.

### Read performance and workload characteristics

In an earlier version-10 production test, an 8 MiB direct read went from 32.2 MB/s on the first pass to 120 MB/s on the second, with no additional origin reads on the second pass and identical data. The practical workload included repeated reads of many small, mixed files, including files on the order of several hundred KiB. The set-utilization and replacement statistics above are block-layer measurements; no application-level speedup is claimed. A generic SMB disk benchmark did not consistently improve. Cold cache misses, the USB bridge's I/O limits, network configuration, and RAM/client caching all matter. SMB Multichannel was enabled in the reference environment; the direct-I/O test was local to the NAS, not a network throughput measurement.

### USB transport and transfer-size follow-up (2026-12-16)

The Optane was moved from JMS583 to RTL9210 after safely disabling and detaching the live version-11 cache. UASP provided better queued random-read throughput, but both bridges experienced SCSI command timeouts during UAS initialization. The RTL9210 also encountered initialization failures on the other USB controller. BOT was retained for the new production configuration.

Local direct-read throughput (MiB/s):

| Workload | JMS583 BOT (120 KiB) | JMS583 UAS (512 KiB) | RTL9210 BOT (120 KiB) | RTL9210 UAS (512 KiB) | RTL9210 BOT (1024 KiB) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Sequential 1 MiB, QD1 | 231 | 286 | 246 | 292 | 307 |
| Random 4 KiB, QD1 | 30.6 | 42.3 | 30.7 | 41.9 | — |
| Random 64 KiB, QD1 | 180 | 180 | 198 | 205 | 199 |
| Random 4 KiB, QD8 | 31.1 | 128 | 31.0 | 135 | — |
| Random 64 KiB, QD8 | 190 | 285 | 213 | 309 | 212 |

Dash (—) = not retested at the tuned 1024 KiB limit. UAS results are retained as experimental performance references after initialization recovery, not as validated production configurations.

Compared with the original JMS583 BOT configuration, the tuned RTL9210 BOT sequential result increased by 32.9%. These were short raw SSD read tests (the tuned 64 KiB tests ran for 30 seconds), not SMB or application benchmarks. A subsequent full-device read sustained 304 MiB/s across 13.4 GiB with no reported I/O errors.

The existing runtime SCSI transfer limit was raised from 120 KiB to 1024 KiB without rebuilding the kernel. After the version-11 cache was recreated, both the cache mapping and the filesystem-facing LV reported 1024 KiB, compared with 120 KiB previously and 1280 KiB without the cache. This is an 8.53-fold increase in maximum request size, not throughput. The new configuration passed initial topology, RAID and error-counter checks; sustained cache use and long-term stability remain to be verified. The runtime adjustment is not persistent across reconnects/reboots.

See the [detailed USB transport and tuning results](docs/usb-transport-2026-12-16.md) for all workload results, IOPS, mean latency, P99/P99.9 completion latency, observed maximum latency, fio CPU utilization, initialization failure evidence and validation limits.

### Sequential bypass and repeated-read validation (2026-12-17)

A sequential-access bypass threshold of **1024 KiB** was adopted for the version-11 WRITE_AROUND cache. In separate cold-like sequential transfers, the origin read approximately 1045.3 MiB with nearly the same amount written to the SSD at a zero threshold; at 1024 KiB, approximately 786.3 MiB of origin reads produced only 2.9 MiB of SSD writes. The files and transfer sizes differed, so this is evidence of reduced cache population, not a matched throughput A/B test. In single-run 2 GiB SMB benchmarks, sequential 1 MiB Q8T1 read throughput was 159.13 MB/s at the zero threshold, 173.44 MB/s when detached, and 193.13 MB/s with the new threshold.

A local 4 KiB QD1 direct-I/O test repeated the same 8192 read requests on a 512 MiB test file. The first pass achieved 242 IOPS; the third reached 5914 IOPS (**24.4×**) with 100% interval cache hits and no additional origin reads. The first pass already included some hits; this is not a cache-disabled A/B test.

Separate read-only SMB random-read tests used approximately 1 GiB files, QD1, 30 seconds per pass, and five passes without explicitly dropping the server page cache:

| Request size | First pass (MiB/s) | Fifth pass (MiB/s) | Best pass (MiB/s) | Best / first IOPS |
| --- | ---: | ---: | ---: | ---: |
| 4 KiB, sample A | 0.53 | 3.60 | 3.60 | 6.82× |
| 4 KiB, sample B | 0.56 | 4.08 | 4.08 | 7.33× |
| 64 KiB | 5.94 | 30.25 | 30.25 | 5.10× |
| 256 KiB | 12.51 | 59.59 | 59.67 | 4.77× |
| 512 KiB | 21.35 | 63.38 | 71.46 | 3.35× |

The final measured intervals for 256 and 512 KiB recorded cache-layer hit rates of 99.52% and 96.38%, respectively. The SMB improvements include server RAM caching and other parts of the I/O path; they must not be attributed exclusively to the SSD. At the end of testing, occupancy was 68.02%, with zero replacements and reported HDD/SSD I/O errors. At that date, saturation, long-term stability and a real disable/re-enable cycle after the management-policy update remained to be validated; see the 2026-12-24 follow-up below.

See the [detailed validation record (Japanese)](docs/cache-performance-2026-12-17.ja.md) for all five passes, latency and counter results, policy changes, write-path observations, and limitations.

### Dual-Optane RAID0 backend and stripe-size selection (2026-12-24)

The reference configuration was expanded to **two 16 GB nominal Optane SSDs**, each in an RTL9210C enclosure, connected through a GL3510 SuperSpeed USB hub. Linux Device Mapper's `striped` target aggregates the two SSDs into one cache device; this is not hardware RAID or an mdadm array. The HDD RAID5 origin and filesystem-facing LV were unchanged. BOT was retained, with the runtime maximum transfer size of both USB devices verified at 1024 KiB.

The usable cache doubled from 13.375 to **26.750 GiB** (438,272 × 64 KiB, 856 sets), retaining WRITE_AROUND, version 11, hash mapping 1, associativity 512 and a 1024 KiB sequential bypass threshold. The selected stripe unit is **64 KiB per member** (128 KiB full stripe).

In NAS-local direct read tests at the initial 120 KiB transfer limit, 4 KiB QD32 throughput increased from 30.7 MiB/s on one SSD (7,854 IOPS) to 59.8 MiB/s on the striped device (approximately 15,300 IOPS). Single-outstanding 4 KiB read throughput remained close to the single SSD result. Raising the transfer limit to 1024 KiB subsequently improved sequential 1 MiB QD1 reads from 206 to 273 MiB/s on the single SSD and from 243 to 280 MiB/s on the stripe.

With the production cache disabled, the same two SSDs and test range were used to compare 64 KiB and 32 KiB stripe units at the 1024 KiB runtime limit. Each raw read test ran for 15 seconds with one job and direct I/O:

| Workload | 64 KiB stripe (MiB/s) | 32 KiB stripe (MiB/s) | 32 KiB change vs. 64 KiB |
| --- | ---: | ---: | ---: |
| Sequential 1 MiB QD1 | 283 | 279 | −1.4% |
| Random 4 KiB QD1 | 29.2 | 29.2 | 0.0% |
| Random 4 KiB QD32 | 60.1 | 60.0 | −0.2% |
| Random 64 KiB QD1 | 162 | 173 | +6.8% |
| Random 64 KiB QD16 | 284 | 246 | −13.4% |

**Why 64 KiB was retained:** an aligned full 64 KiB cache-block request fits in one member's stripe unit, while independent requests can be distributed across the two devices. At 32 KiB, aligned 64 KiB requests are split across both members; the modest QD1 benefit came with lower high-concurrency throughput and higher mean latency at QD16 (4.065 vs. 3.510 ms). Additional lower-level I/O and shared USB/host resources are plausible contributors, not proven individual bottlenecks. The measurements are single short runs at the raw device layer, not proof of a universal optimum or a matched SMB comparison.

Before deployment, a 30-minute 64 KiB QD16 mixed read/write stress test achieved 184 MiB/s read and 79.0 MiB/s write with zero reported errors; 4 GiB write/readback verification passed before and after. An isolated 32 GiB loop-backed origin was used to verify cache fills, repeated reads, writearound overwrite consistency, full occupancy, 86,016 replacements at saturation, 1024 KiB sequential bypass, and post-disable data consistency. A 32 MiB repeated-read test produced 512/512 hits on the second read with no additional origin reads. These tests are not a complete integrity scan or fault-injection test of the two-device cache.

Read-only SMB random reads on the production 64 KiB stripe configuration (one thread, QD1, 30 seconds per pass) produced the following results:

| Request size | Pass 1 (MiB/s) | Pass 2 (MiB/s) | Pass 5 (MiB/s) |
| --- | ---: | ---: | ---: |
| 4 KiB | 0.62 | 1.38 | — |
| 64 KiB | 5.81 | 9.77 | 38.67 |
| 256 KiB | 17.47 | 73.46 | — |
| 512 KiB | 21.12 | 66.85 | — |

Dash (—) = not measured. The 64 KiB fifth pass exceeded the previous single-device observation of 30.25 MiB/s, but the files, cache state and background workloads were not controlled across configurations. These results include server RAM caching and do not establish the RAID0-only speedup. A separate 4 KiB QD32 SMB read reached 2.36 MiB/s at 52.840 ms mean latency, illustrating that raw SSD throughput is not end-to-end SMB performance.

The updated private manager passed simulated RAID state-transition, invalid-state rejection and interruption tests. Production enable, disable and re-enable with the final 64 KiB stripe succeeded. The final snapshot reported both stripe members active (AA), the intended geometry and policies, zero reported Flashcache I/O errors or dirty writeback, zero Btrfs device error counters, and a healthy idle origin RAID5. The recreated cache was empty at that snapshot; no new hit rate was available yet.

There is no redundancy on the cache side; either SSD or the shared hub can fail, and WRITE_AROUND does not guarantee uninterrupted access on USB failure. Unexpected disconnects, power loss, reboot recovery and sustained production stability of this configuration remain unverified. No automatic startup or recovery is implemented.

See the [detailed RAID0 validation record (Japanese)](docs/raid0-validation-2026-12-24.ja.md) for the full measurements, test methodology, data checks, selection rationale and limitations.

## Safety and limitations

This modifies the live block-device path of a mounted filesystem. A mistake can cause data corruption, inaccessible volumes or a NAS-wide hang. Use an isolated test environment and a verified, independently restorable backup before considering any deployment.

The private reference implementation used explicit topology checks, identity and geometry validation, an exclusive operation lock, a durable command journal, and a fail-closed state machine. DUMMY attach/detach and version-10 and version-11 cache enable/disable/detach were tested on the live volume. Version-11 data comparisons passed in the earlier production configuration; the RTL9210/1024 KiB configuration passed the initial structural and counter checks on 2026-12-16, not a new full data-integrity test. SSD I/O error fallback and idle USB removal were tested in controlled labs, not all possible transport failures. Unexpected power loss, reboot recovery and long-term stability are not established.

No automatic startup or automatic recovery is provided. Restore the original mapping before planned DSM updates or storage reconfiguration. Do not assume that DSM's storage manager understands this extra layer.

## Reproduction with AI assistance

This implementation and its validation workflow were developed with AI assistance and human-operated hardware testing. If you wish to reproduce or adapt the approach, provide this README and the linked technical notes to an AI assistant together with your NAS model, DSM/kernel version, USB hardware and storage topology. Ask it to assess compatibility, explain the required changes and propose an isolated validation plan before any live-volume modification. Verify the generated instructions and actual device identities independently; do not blindly execute AI-generated storage commands.

## Further reading

See [technical notes](docs/technical-notes.md) for source provenance, implementation details, a non-turnkey reproduction outline, diagnostics and verification criteria.

Upstream sources: [Synology GPL source archive](https://archive.synology.com/download/ToolChain/Synology%20NAS%20GPL%20Source), [Synology toolchains](https://archive.synology.com/download/ToolChain/toolchain), and [Synology Open Source Project](https://sourceforge.net/projects/dsgpl/).

Independent research; not affiliated with or endorsed by Synology. Upstream software remains subject to its respective licenses. No modified driver or binary is distributed here. No compatibility or individual installation support is promised.
