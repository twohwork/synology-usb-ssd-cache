# Technical notes: USB SSD read caching via Synology Flashcache

[Back to overview](../README.md) · [日本語概要](../README.ja.md)

This document explains the method and the evidence from one reference implementation. It is intentionally not a copy-and-paste installation guide. Device names, offsets, UUIDs, kernel configuration, signatures and the USB identity must be established independently for each machine.

## 1. Source provenance and building

The reference build used Synology's GPL source release **7.2-72806** and its AArch64 GCC 12.2 toolchain for RTD1296. The target machine ran DSM 7.2.1-69057 Update 14 with kernel 4.4.302+.

- [GPL source release 7.2-72806](https://archive.synology.com/download/ToolChain/Synology%20NAS%20GPL%20Source/7.2-72806)
- [Toolchains 7.2-72806](https://archive.synology.com/download/ToolChain/toolchain/7.2-72806)

Relevant archives: the RTD1296 Linux 4.4 source, the RTD1296 ARMv8 toolchain, and `flashcache.txz` for the Gemini Lake platform. In this particular source release, the RTD1296 Flashcache variant did not build the required Synology-specific implementation successfully. The Gemini Lake **source**, not its compiled x86 binary, was cross-compiled against the RTD1296 kernel tree. Do not assume this cross-platform source choice is correct for other releases.

The two components are `syno-flashcache-control-driver` and `syno-mem-saving-driver`, yielding `syno_flashcache_control.ko` and `flashcache_syno.ko`. The latter registers the `flashcache-syno` Device Mapper target.

Build outline:

1. Prepare the matching kernel source/configuration (the reference used `synoconfigs/rtd1296`, `ARCH=arm64`, the matching AArch64 compiler prefix and `LOCALVERSION=+`). Run `olddefconfig` and `modules_prepare`; supply the correct kernel symbol versions when required.
2. Build the control driver first, then the memory-saving driver against the same prepared kernel tree. Use the first module's `Module.symvers` via `KBUILD_EXTRA_SYMBOLS`. Relevant build variables were `SYNO_FLASHCACHE=1`, `SYNO_CONTROL_DRIVER_NAME=syno_flashcache_control`, `SYNO_NEW_MODE_DRIVER_NAME=flashcache_syno` and `SUPPORT_4K_CACHE=1`. Inspect the actual Makefiles in the chosen source archive.
3. Review the Linux 4.4 FUA compatibility code. The reference changed `bio_has_fua_flags(bio)` from an exact comparison with `WRITE_FUA` to testing `REQ_FUA & bio_op_rw(bio)`. This avoids missing FUA when other request flags differ. The Btrfs synchronization/data regression tests passed; physical FUA propagation and power-loss durability were not directly verified.
4. Verify the target architecture, kernel release, vermagic, symbol compatibility, configuration, module dependencies and module-signature policy. A matching vermagic alone is insufficient. The recorded reference build used a signature-capable kernel configuration, but the locally built modules themselves were not signed. The signature information observed on a stock Synology module does not establish a signature on these modules. Verify the actual module and the target kernel's signature policy; do not disable signature enforcement or use a mismatched binary to make a module load.
5. Test module loading and target creation only on isolated devices first. Check the target registration and kernel log. Keep the original source and build details for reproduction.

## 2. USB device isolation

The original reference enclosure used a JMicron JMS583 USB-to-NVMe bridge (152d:0583), operating at USB SuperSpeed (5 Gbit/s) with the USB mass-storage/Bulk-Only Transport (BOT) driver. On 2026-12-16 it was replaced with a Realtek RTL9210 (0bda:9210), retaining BOT after testing UASP. Both bridges encountered UAS initialization timeouts in this environment. See [USB transport and transfer-size optimization](usb-transport-2026-12-16.md) for the measured comparison. Bridge firmware, host USB controller and kernel can affect compatibility and I/O limits; this is a tested configuration, not a recommendation that every enclosure using these chips will behave identically.

The SSD must be dedicated to cache use; do not use a mounted partition or a backup drive. Verify device identity, USB topology, capacity, sector sizes, mount namespaces, holders and partition boundaries.

DSM can automatically mount USB storage. The reference used a narrowly scoped udev rule override that prevented the vendor USB auto-mount action for the dedicated rear controller while retaining normal handling of the other USB port. The vendor rule itself was not edited. Rule paths and device topology are model-specific; a USB bridge serial alone may not uniquely identify an SSD. Automatic mounting must be prevented before the SSD is used as a cache device, including after reconnects.

Do not change global internal-drive detection flags, repurpose DSM system/swap RAID devices, or assume an unmounted device is safe to overwrite.

## 3. Live mapping and transaction design

Read the original mapping using read-only inspection of the Device Mapper table, sysfs dependencies, LVM identity, RAID health and filesystem device membership. This technique was tested for a single linear LV mapping of the form:

`0 LENGTH linear BACKING_MAJOR:MINOR OFFSET`

Here LENGTH and OFFSET are sector counts, not byte counts. A different layout (multiple targets, encryption, thin provisioning, RAID changes, etc.) is not covered by the reference.

The new origin is a separate linear map of exactly the same sector range. The filesystem-facing LV retains its identity and size. Neither the origin nor the cache alias may be mounted or scanned as a separate filesystem. In the reference, the Btrfs device membership stayed on the original upper LV and DSM did not register the aliases as additional volumes during the tests.

State transitions:

| Operation | Starting state | Ending state |
| --- | --- | --- |
| attach | Original linear mapping | DUMMY |
| enable | DUMMY | WRITE_AROUND |
| disable | WRITE_AROUND | DUMMY |
| detach | DUMMY | Original linear mapping |

The following describes the **reference target ABI**, not a portable shell script. Verify the argument parsing in the source before attempting it.

- DUMMY creation uses the origin, `none` as SSD, a unique cache name, mode 4, creation action 2, 128 sectors per block, zero cache size, associativity 512, metadata-block argument 8 and version 10.
- Attach: create the origin and DUMMY targets, suspend the upper LV, load a linear table pointing to the cache at offset zero, then resume the upper LV.
- Enable: suspend the upper LV, suspend the cache, issue the target's `enable` message, reload the cache for reuse (action 4), resume the cache, reload the unchanged upper linear mapping and resume the upper LV. Reloading the upper table updates its queue limits.
- The tested enable message argument order was origin, SSD, cache name, mode 3, creation action 2, block size in sectors, cache capacity in sectors, associativity, metadata-block argument, cache version. The reference used version 11.
- Disable uses the same suspension order, the target's normal `disable 0` message, cache reload with no SSD, cache resume, upper reload and upper resume.
- Detach: suspend the upper LV, reload the exact saved original linear table, resume it, then remove the now-unreferenced cache and origin maps in that order.

No persistent LVM metadata change is intended. This also means LVM/DSM operations may restore the on-disk mapping unexpectedly. Never reattach a stale cache if writes could have bypassed it.

The private manager recorded operation intent durably before each mutation, checked the actual topology against the expected state, recorded completion, and used an exclusive lock. Important distinctions: LIVE and INACTIVE tables can coexist; dependencies may include both. In this driver, the enable/disable message changes cache state and SSD dependencies **before** the subsequent reload. A mode string alone does not prove the transition is complete.

An interrupted transition needs an exact state-specific recovery plan. Do not blindly resume, force-remove, reboot, or rerun commands on an unknown state. The manager does not automatically recover or reconcile a journal from a different boot.

## 4. Cache geometry and hash mapping

Original single-SSD reference geometry: 13,696 MiB = 13.375 GiB, 64 KiB per block, 219,136 blocks, 512 ways per set, 428 sets. LRU was retained. The source's cache version is a configuration/format identifier, not the kernel module release number.

In `flashcache_main.c`, `hash_block()` implements these choices:

| Cache version | Mapping | Principle |
| --- | --- | --- |
| 10 | 0 | Consecutive groups of one set's capacity map to one set |
| 11 | 1 | Hash the origin block number before choosing a set |
| 12 | 2 | Region-based hashing, with an initial modulo by cache capacity |

Version 10 maps a 32 MiB aligned origin region into a single set in the reference geometry. Regions separated by 13.375 GiB compete for the same 512 entries. Version 11 instead hashes each 64 KiB block number using the existing 64-bit hash and selects a set by modulo. Version 12 was designed for region-local metadata updates on larger caches; it was not deployed or tested on this NAS.

The important result: the stock driver already supports version 11. No additional kernel modification was required for the hash optimization. The cache was disabled and recreated, not rehashed in place. All other geometry parameters were held constant.

## 5. Diagnostics and measurements

Read-only inspection examples (replace names with the actual validated names):

```sh
dmsetup ls --tree
dmsetup table CACHE_NAME
dmsetup status CACHE_NAME
btrfs device stats MOUNT_POINT
cat /proc/mdstat
```

The Synology-specific procfs directory contains `cache_info`, `hash_mapping`, `flashcache_stats`, `flashcache_errors` and `list_set_valid_block` among other interfaces. Use `cache_info` for routine occupancy counters. Its field named `capacity_byte` reported 13696 in this build; derive capacity from block count and block size rather than trusting its label.

The set-distribution reader scans the cache and emits batches of at most 20 sets with a final total. Its cursor and output buffer are static variables shared by readers. Use only one reader, read with a sufficiently large buffer (8192 bytes) to EOF, and verify that all set numbers appear exactly once and counts sum to the reported total. Do not poll it continuously or during a mode transition. Live I/O may change the counts during a scan. Do not use `occupied_blocks_info` as a measure of set distribution; it describes pinned/dirty/synced blocks.

Report interval hit rate as delta hits divided by delta reads, not an average of sampled percentages. A zero-read interval has no meaningful hit rate. Some hits represent requests waiting for a cache fill, so physical SSD reads can differ from the reported hit count. These are volume-wide block-layer counters, not per-file or SMB latency measurements. RAM and client-side cache hits can bypass this layer entirely.

The real-use workload included repeated reads of many small, mixed files, including files on the order of several hundred KiB. The reference NAS used SMB Multichannel over its dual Gigabit Ethernet interfaces. Local direct-I/O results do not measure network throughput, and no application-level speedup is claimed.

The original BOT configuration limited the upper LV's max_sectors_kb from 1280 to 120 in WRITE_AROUND mode; disable restored 1280. On 2026-12-16, testing identified the USB-storage SCSI runtime max_sectors attribute as an adjustable limit on this kernel. With the cache fully detached, the RTL9210 BOT configuration was tested at 256, 512 and 1024 KiB. After recreating the cache, both the Flashcache mapping and upper LV reported max_sectors_kb and max_hw_sectors_kb of 1024. Read-ahead remained 2048 KiB. This reduces fragmentation of large I/O requests independently of cache hit rate, but does not imply an equivalent throughput improvement. The setting is not persistent across reconnects or reboots. See [detailed measurements and constraints](usb-transport-2026-12-16.md). The tested driver rejected discard in WA despite advertised discard limits; check flush/FUA/discard behavior on each target kernel rather than inferring it from sysfs.

## 6. Test strategy and remaining risks

Before live deployment, the reference used isolated loop-backed origins, controlled read/write and overwrite checks, sparse high-LBA tests, mounted Btrfs regression tests, cache eviction tests, injected SSD read errors, and a controlled USB disconnect. An interrupted DUMMY attach/detach was tested in a lab with actual DM commands. The production progression was DUMMY attach, direct-I/O integrity checks, DUMMY detach, version-10 WA enable/disable/detach, followed by the isolated version-10/11 conflict comparison and version-11 deployment. On 2026-12-16, live version-11 disable/detach also succeeded; the bridge was changed and the BOT transfer limit tested while completely detached. The manager's device-identity registration and dependent hash references were updated without disabling identity checks; its simulation self-tests and fresh DUMMY attach/version-11 enable passed.

The observed SHA-256 comparisons and zero Btrfs error counters are useful regression evidence, **not** a complete filesystem scrub or proof of crash consistency. The data-inclusive backup integrity check and file access check preceded deployment; the backup disk was then disconnected. Keep a restorable independent backup.

Unresolved: long-term operation (including the new RTL9210/1024 KiB configuration), all USB failure modes (especially hangs under I/O), power loss, shutdown/reboot reconciliation, DSM updates, other NAS models and full-cache behavior. Live version-11 disable/detach passed on 2026-12-16; the initial checks after re-enabling the cache were not a complete data-integrity or long-duration test. Automatic startup is intentionally absent. A clean restart is intended to return to the standard mapping, not to reuse the previous cache; this was not yet verified after the final deployment.

### 2026-12-24: striped two-device backend

The cache backend was expanded to two USB-connected Optane SSDs through a GL3510 hub using the existing Device Mapper `striped` target. The cache target accepts the resulting logical block device as a single SSD backend; no mdadm array or Flashcache source change was needed. The original data RAID5/LVM and filesystem-facing range were unchanged. The new geometry is 27,392 MiB (26.750 GiB), 438,272 × 64 KiB blocks, 512 ways per set, 856 sets, version 11, hash mapping 1 and a 1024 KiB sequential bypass threshold. The selected stripe unit is 64 KiB per member (128 KiB full stripe).

The reference manager now validates both USB member identities and physical paths, exact striped geometry and DM dependencies, and includes creation/removal of the stripe in its journaled enable/disable transitions. Validate both devices' runtime queue limits after any reconnect. A duplicated USB bridge serial alone is not sufficient identity evidence. The stripe is removed only after the cache no longer holds it. A complete failure or unexpected disconnect of either member or the shared hub has not been tested in this configuration; RAID0 is not redundant, even when the original data resides on the WRITE_AROUND origin.

The isolated tests reached full cache occupancy and exercised replacements, data comparisons, overwrite consistency, sequential bypass and normal disable. Live enable, disable and re-enable passed structural checks; zero reported error counters are not proof of full integrity or crash tolerance. For the performance comparison, 64 KiB versus 32 KiB stripe selection, and validation limits, see the [2026-12-24 record (Japanese)](raid0-validation-2026-12-24.ja.md) and [English overview](../README.md#dual-optane-raid0-backend-and-stripe-size-selection-2026-12-24).

## 7. AI-assisted reproduction

The reference implementation, diagnostic tools and validation workflow were developed with AI assistance and human-operated hardware testing. Supply this document and the README to an AI assistant along with the target NAS model, DSM/kernel version, USB hardware and independently collected read-only storage topology. Ask for a compatibility assessment, a target-specific build approach and a staged isolated test plan. Do not treat AI-generated commands as authorization to alter a live volume: verify device identity, exact sector geometry, recovery options and a restorable backup before deployment.

This repository shares the method and observations. It does not distribute the private manager, modified module, signing keys, raw configuration or personal logs. Upstream software is available from the respective copyright holders and remains subject to its license terms.
