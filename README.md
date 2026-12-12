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
| Cache device | USB-connected Intel Optane (16 GB nominal) |
| USB enclosure bridge | JMicron JMS583 (USB ID 152d:0583), SuperSpeed 5 Gbit/s, USB mass-storage/BOT |
| Network | SMB Multichannel enabled on the DS418's dual Gigabit Ethernet interfaces |
| Mode | WRITE_AROUND |
| Usable cache | 13.375 GiB |
| Block size / associativity | 64 KiB / 512 |
| Cache format | Version 11, hash mapping 1, LRU |

Only this hardware/DSM combination was tested in production. The architecture may be applicable elsewhere, but other NAS models, kernel ABIs and volume layouts require independent validation.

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

## Safety and limitations

This modifies the live block-device path of a mounted filesystem. A mistake can cause data corruption, inaccessible volumes or a NAS-wide hang. Use an isolated test environment and a verified, independently restorable backup before considering any deployment.

The private reference implementation used explicit topology checks, identity and geometry validation, an exclusive operation lock, a durable command journal, and a fail-closed state machine. DUMMY attach/detach and version-10 cache disable/detach were tested on the live volume. Version-11 enable and data comparisons passed in production; version-11 disable was tested in the lab. SSD I/O error fallback and idle USB removal were tested in controlled labs, not all possible transport failures. Unexpected power loss, reboot recovery and long-term stability are not established.

No automatic startup or automatic recovery is provided. Restore the original mapping before planned DSM updates or storage reconfiguration. Do not assume that DSM's storage manager understands this extra layer.

## Reproduction with AI assistance

This implementation and its validation workflow were developed with AI assistance and human-operated hardware testing. If you wish to reproduce or adapt the approach, provide this README and the linked technical notes to an AI assistant together with your NAS model, DSM/kernel version, USB hardware and storage topology. Ask it to assess compatibility, explain the required changes and propose an isolated validation plan before any live-volume modification. Verify the generated instructions and actual device identities independently; do not blindly execute AI-generated storage commands.

## Further reading

See [technical notes](docs/technical-notes.md) for source provenance, implementation details, a non-turnkey reproduction outline, diagnostics and verification criteria.

Upstream sources: [Synology GPL source archive](https://archive.synology.com/download/ToolChain/Synology%20NAS%20GPL%20Source), [Synology toolchains](https://archive.synology.com/download/ToolChain/toolchain), and [Synology Open Source Project](https://sourceforge.net/projects/dsgpl/).

Independent research; not affiliated with or endorsed by Synology. Upstream software remains subject to its respective licenses. No modified driver or binary is distributed here. No compatibility or individual installation support is promised.
